# Outbound MCP calls, trading and "calling back" users — research report

*Research only. Written 23 November 2026 and fact-checked 24 November 2026 to inform a decision. Nothing here has been built, no account was opened and no trade was placed. This is not legal advice and not investment advice. Rules change; have a lawyer in each country check anything before you act on it.*

*Section 7 says which facts were confirmed, corrected or could not be confirmed. The first version of this report took many statements from search summaries; some were wrong and are corrected here.*

## Summary (read this first)

**The question:** can our machine-learning model call other platforms over MCP (including trading platforms), trade while learning from live data, and then call back the people who use ATLAS Explain?

**Short answers:**

1. **Outbound MCP calls — technically yes.** Any program can be an MCP *client* and call another MCP *server*. Since the 2026-07-28 MCP spec there is no "handshake" any more: each call carries its own version and capabilities, which makes a small, stateless caller easy to write. The hard parts are keys, permissions and safety limits, not the protocol.
2. **Trading over MCP — technically yes, today, including with real money.** Alpaca (official server, **paper trading by default**) and Kraken CLI (maintained by Kraken, with paper mode and a built-in MCP server) are the clearest free practice routes. Interactive Brokers has an official MCP connector: in its Claude listing it drafts orders for a person to approve, and IBKR's own pages also describe a separate mode where the AI trades by itself. Coinbase for Agents trades real accounts; no paper mode was found for it.
3. **"Learning while trading" has two problems, and the second is new.** A model that keeps adjusting itself on live prices easily learns noise (overfitting), and paper results can look better than real fills. And **no free real-time price source was confirmed to allow training a model on its data**: FRED forbids machine-learning use outright, CoinGecko restricts storing and deriving, and the Alpaca, Kraken and Coinbase terms could not be confirmed. ATLAS Explain's own data files are ruled out by its own published promise (section 2).
4. **Calling back users — mostly no, not the way it sounds.** MCP servers *answer* requests. There is no way for a server to start a conversation or drop an unprompted message into someone's Claude/ChatGPT chat. The realistic options are: the user asks again; a long-lived subscription while the client is connected; long-running *tasks* the client polls; or plain email/web notifications that the user signed up for.
5. **Legal — the line is "whose money, and who hears the signal".** Trading **only the owner's own money**, privately, is the lowest-risk case. Sending **buy/sell signals to the public**, or trading **other people's money**, can bring us inside adviser, trading-advisor, portfolio-manager or dealer rules. There are real exemptions for genuine, general, untailored publications (stronger than the first version said, in the US and Canada), but they are narrow and fact-specific, so they need a lawyer.
6. **It collides head-on with ATLAS Explain's promises** (education only, never buy/sell advice, never reads accounts) and, if trading ran on its own, with Anthropic's directory policy (which bars software that moves money, or that executes financial transactions autonomously without human-in-the-loop safeguards, and generally does not allow cryptocurrency software). If pursued at all, it must be a **separate, private project** with no shared code paths, branding, keys or users.

**Recommendation:** A *private paper-trading sandbox* is still the only step worth considering, with no public output, **but settle the data rights first**: until a price source's terms are confirmed to allow it, a prototype may use fixed rules or openly licensed official data, not a model trained on broker prices. Talk to a securities lawyer before anything touches real money or anyone else. Do not add trading, signals or account access to ATLAS Explain.

---

## 1. Outbound versus inbound MCP

### What happens today (inbound)

```
Person → Claude / ChatGPT (MCP client) → ATLAS Explain (MCP server, Cloudflare Worker) → official data
```

ATLAS Explain is a **server**. An assistant calls one of its ~25 read-only tools, gets an answer, and the conversation carries on. ATLAS never starts anything; it only responds.

### What the owner is asking about (outbound)

```
Our ML model (MCP client) → Broker's MCP server (e.g. Alpaca) → broker's trading system
```

Here *our* program is the **client**. It decides when to call, which tool to call (e.g. "get latest quote", "place order") and what to do with the answer. This is a separate program from the ATLAS connector: a server does not become a client just by wanting to.

### What the 2026-07-28 MCP spec changes

- **No handshake, no sessions.** The old `initialize` handshake and the `Mcp-Session-Id` header are gone. Every request carries its protocol version and the client's capabilities. Servers must answer a new `server/discover` call. Anything that has to survive between calls is passed as a "handle" the server hands out. For us this means an outbound caller can be a short script that wakes up, makes a call, and exits.
- **Server-initiated requests are replaced by "multi round-trip requests":** if a server needs more input, it replies "input required" and the client calls again with the answer.
- **Sampling, Roots and Logging are deprecated** (still work, being phased out).
- **Tasks** (long jobs) moved to an official extension, `io.modelcontextprotocol/tasks`: the server hands back a task handle and the client polls with `tasks/get`.
- **Subscriptions** now use one long-lived stream, `subscriptions/listen`, which only exists while the client keeps it open.

### What an outbound client would need

| Need | What it means in plain words |
|---|---|
| **Authentication** | Remote MCP servers use OAuth (the spec now prefers "Client ID Metadata Documents" for identifying the client; dynamic registration is deprecated; tokens are tied to the issuer and must not be reused elsewhere). Many broker MCP servers today are run *locally* and take API keys in environment variables instead (Alpaca's does). |
| **Per-user keys** | If it ever acted for more than one person, each person's key would have to be stored and kept apart. That is custody of credentials for trading accounts — a security and legal burden. For a private prototype: one owner, one **paper** key, never committed to git. |
| **Statelessness** | Good fit with the new spec and with Cloudflare/GitHub Actions. But a trading loop needs memory (positions, open orders, model state), so you need somewhere to keep it — on a zero budget that is a file or free-tier storage. |
| **Rate limits** | Brokers cap requests per minute; free market data is often delayed or limited. The client must back off and never retry an *order* blindly (a retry can double a trade). |
| **Hard safety limits** | Maximum order size, maximum daily loss, a kill switch, and a rule that live trading is impossible unless a separate setting is deliberately turned on. |

A scheduled free runner is a poor fit for a continuous trading loop. A prototype would more realistically run on the owner's own computer.

## 2. Trading through MCP

### Who offers MCP servers or APIs (checked 24 November 2026)

| Platform | MCP? | Paper / sandbox | Notes |
|---|---|---|---|
| **Alpaca** | **Official** MCP server, run on your own computer; docs list 65 tools | **Paper by default**; live needs a deliberate setting | Confirmed in Alpaca's docs and README. No Alpaca-hosted remote server was found. Availability in the owner's country was not checked. |
| **Kraken CLI** | **Official** ("maintained by Kraken", per kraken.com), MIT licence, built-in MCP server with up to 152 tools | **Confirmed:** paper trading at live prices with no account, for spot; the README also documents futures paper | It can also place real orders, and the command line itself places them **without asking**. Kraken labels it experimental. The MCP server's "guarded mode" was seen only in an extracted summary. |
| **Kraken futures demo** | — | **Do not count on it** | Kraken's help page contradicts itself: it says demo-futures.kraken.com was decommissioned and that testing is for qualified clients after onboarding, yet still tells readers to sign up there. |
| **Coinbase for Agents** | **Official**: a command-line tool with MCP (developer changelog, 12 June 2026) and a remote connector for Claude and ChatGPT (19 June 2026) | **None found.** The separate Advanced Trade sandbox returns fixed, mocked answers only, so nothing can be learned from it | Trades real accounts: crypto, and later futures and US shares. Coinbase's launch post is dated 11 June 2026 and it added user-set trading limits on 11 November 2026 (both seen as search extracts; the blog refuses automated reading). |
| **Interactive Brokers** | **Official**: listed in Claude's directory as made by Interactive Brokers, 10 tools, reads balances and positions | Paper account exists, but needs at least an **approved** account; IBKR's own pages disagree on whether it must also be **funded** | In the Claude listing it **cannot submit orders**: it drafts them for the client to approve. IBKR's FAQ (search extract) also describes an opt-in **autonomous** mode in a separate, capped, cash-only partition, with eligibility conditions; its pages disagree on UK availability. Whether the connector works with a paper account could not be confirmed. |

Third-party directories list many more community-built broker servers. These are unofficial code that would hold trading keys — treat them as untrusted.

### What "learning while trading" means technically

- **Backtesting:** run a strategy over past data to see what *would* have happened. Cheap and fast, but very easy to fool yourself: try enough variants and one will look great by luck. Bailey and López de Prado's work on the *probability of backtest overfitting* and the *deflated Sharpe ratio* exists precisely because this is so common.
- **Paper trading ("forward testing"):** run the strategy on live prices with pretend money. Better evidence than backtests, but fills are simulated and optimistic (no real queue, no market impact).
- **Online learning:** the model updates itself as each new price arrives. **Reinforcement learning** goes further: it learns from the rewards of its own trades.
- **The main risks:**
  - *Overfitting:* learning patterns that were noise.
  - *Non-stationarity:* markets change; what worked last month stops working.
  - *Feedback loops:* the model learns from outcomes it caused, or from data it already trained on, and convinces itself it is right.
  - *Look-ahead bias:* accidentally using information that wasn't available at the time.
  - *Runaway behaviour:* a bug or bad update places many orders quickly. In live trading this loses real money in minutes.
  - *Data quality:* free data feeds are often delayed or patchy.

### Data rights: what may a private model learn from?

Being able to *see* data for free is not permission to *train* on it. "Silent" below means the page read does not mention machine learning; silence is not permission, and a lawyer should confirm before anything beyond private experiments.

| Source | What its terms say | Private model use |
|---|---|---|
| **US Treasury Fiscal Data** | Free, without restriction; may be copied, adapted and used commercially. Silent on ML | **Clearest yes** |
| **SEC EDGAR** | Free access; may be copied and redistributed; 10 requests a second. Silent on ML | Broadly open; respect the limit and bot rules |
| **Statistics Canada** | Use, reproduce, publish or sell, with the source named; no linking data to identify people or businesses. Silent on ML | Broadly open |
| **Bank of Canada** | Free to use, copy and distribute with credit; third-party content excluded; rates not meant as a trading benchmark. Silent on ML | Broadly open; Valet API terms not read |
| **ONS (UK)** | Most content under the Open Government Licence. Licence text itself could not be opened | Likely open; licence text **not confirmed** |
| **ECB statistics** | Free reuse with the source quoted and the statistics unmodified; third-party data excluded (extracted summary only) | **Could not confirm** whether derived model features count as modification |
| **Bank of England** | Personal, internal or non-commercial use; database under the Open Government Licence; exchange rates excluded | Non-commercial only, pending a closer read |
| **FRED** | **Prohibits** use in connection with developing or training software or machine learning, including for personal, educational and non-commercial use; also bars storing without consent | **No** |
| **CoinGecko** | Bars copying, storing or deriving from the data except limited caching refreshed at least every 24 hours | **No** for a training archive |
| **Alpaca** | Older customer agreements (search extracts) allow personal use and bar redistribution and commercial exploitation; the current data agreement was not read. Silent on ML in the pages read | **Could not confirm** |
| **Kraken's own feed** | The help and API pages read contain no data licence; the API-terms page gives an error | **Could not confirm** |
| **Coinbase market data** | Page refused | **Could not confirm** |
| **ATLAS Explain's own files** | `docs/legal/DATA_SOURCES.md` states publicly that these feeds are **never used to train a model** | **No — any of them** |

On ATLAS's own files: `src/mcp/data-index.ts` marks the **Kraken** copy not to be republished commercially or used to feed automated trading. The **CoinGecko** copy carries a different note (terms under legal review; attribution, and a paid plan for commercial use). The "never used to train a model" promise is wider than either note and covers every feed. A separate experiment could still use an official agency's data **directly from the agency**, on the agency's terms.

**What this means:** the openly licensed sources are daily, monthly or per-filing figures. They can support a slow research exercise but not learning from real-time prices. Before any price-trained model, get the provider's current data terms and, if they are silent, written permission. Synthetic (invented, clearly labelled) prices are a safe way to test the plumbing only.

### Cost under the zero-budget rule

Paper trading at Alpaca and in Kraken CLI is free. What would cost money: real-time or licensed data, a 24/7 process, and — by far the biggest — legal and compliance costs if anything is offered to the public. Any account must be opened by the owner, and Interactive Brokers' paper account may need a funded live one.

## 3. "Calling back" users

### What MCP allows

An MCP server **answers** the client that called it. It cannot:

- start a conversation with a person,
- send an unprompted message into someone's Claude or ChatGPT chat,
- reach a user whose assistant is not currently connected.

### What does exist

| Mechanism | What it does | Realistic for us? |
|---|---|---|
| **The user asks again** | The person returns and asks "what's changed?" (ATLAS already has `whats_changed`). | Yes — simplest and already fits the product. |
| **`subscriptions/listen`** (2026-07-28) | While a client holds the stream open, the server can say "this resource changed" or "my tool list changed". | Only while connected; chat apps don't keep these open for long. Not a way to reach people. |
| **Tasks extension** | Long jobs: server returns a handle, client polls until done. | Fine for slow reports; still the client asking, not us pushing. |
| **MCP Apps `ui/update-model-context`** | An interactive view inside the chat can hand updated context to the model; hosts usually hold it until the user's next message. | Only refreshes a view the user is already looking at. |
| **Progress notifications** | Updates on the *same* request while it is running. | Only within one call. |
| **Email / web push / RSS** | Outside MCP entirely; the user explicitly signs up. | Technically yes, but needs consent, an unsubscribe, privacy rules and (for anything trading-related) the legal analysis in section 4. |

**Conclusion:** there is no MCP "call back". Any outbound message to people would be a newsletter or notification service — and once it contains trading results or signals, it is regulated content (next section).

## 4. Legal and regulatory picture

*Plain-language summary of public sources; not legal advice. The three questions regulators ask are: (a) whose money is traded, (b) is anyone told what to buy or sell, and (c) is anyone paying or being solicited.*

### Owner's own money only, privately

This is the lowest-risk case, but it was not confirmed country by country. Confirmed for the EU: MiFID II Article 2(1)(d) exempts persons dealing on own account, **unless** (among other things) they are market makers, are members or participants of a trading venue, apply a high-frequency algorithmic technique, or deal on own account when executing client orders. Broker terms, tax and market-abuse rules apply everywhere.

### United States

- **Investment Advisers Act:** advising others on securities for compensation, including through publications, makes one an adviser unless an exclusion applies. The **publisher exclusion** (15 U.S.C. 80b-2(a)(11)(D)) covers genuine publications of general and regular circulation. *Lowe v. SEC* turned on advice not being personalised, and the Court noted there was no sign the newsletters were timed to specific market activity. A 2024 ruling for Seeking Alpha treated email alerts and breaking-news updates as still covered, but it was an early-stage ruling, read here through a law firm's summary.
- *Correction:* the first version said trading ahead of one's own picks ("scalping") falls outside the exclusion. The opinion discusses scalping as a **fraud** concern; that the exclusion excludes it was not confirmed. A bot sending signals timed to market moves remains an unsafe fit for *Lowe*.
- **Futures and swaps (CFTC/NFA):** a Commodity Trading Advisor is someone who, for compensation or profit, is in the business of advising others, including through publications or electronic media. The publisher exclusion in the statute applies only if the advice is **solely incidental** to the business. Registration exemptions in 17 CFR 4.14(a) are alternatives and include:
  - (a)(8): certain registered or exempt securities advisers advising listed kinds of funds; needs a notice filed.
  - (a)(9): **not directing client accounts and not tailoring** advice to particular clients. This is the one closest to a general signal publication.
  - (a)(10): **15 or fewer persons** in 12 months **and** not holding oneself out to the public as a CTA. A public service would not fit.
- The regulation states a filing only for (a)(8). NFA's page says relief must be claimed through its system. Whether (a)(9) and (a)(10) need a filing is **not confirmed**, nor is what other duties still apply to an exempt person.
- **Enforcement is real:** the CFTC announced in 2023 a $100,000 court-ordered penalty over *SignalPush*, an unregistered service offering trade signals and automated trading on binary options. The claim that paid crypto perpetual-swap channels are in scope came from a law firm and was **not confirmed** in a CFTC source.
- **FINRA Notice 16-21** applies to persons associated with a **FINRA member firm** who design algorithmic strategies in equities, preferred or convertible debt. It does not reach a private individual.

### Canada

Registration is generally needed to be in the business of advising or trading. NI 31-103 section 8.25 exempts advice **not tailored** to the recipient; the companion policy gives general newsletters and websites as examples, requires disclosing any interest in a recommended security, and warns that soliciting specific trades can remove the exemption. This was read as search extracts of official consolidations (one dated 1 January 2026), not the instrument itself. *Correction:* the first version said signal services are "likely advising" without mentioning this exemption. The CSA/CIRO crypto-platform notices cited concern **platforms**, not signal sellers; the CSA release could not be opened.

### United Kingdom

- **Advising on investments** (Regulated Activities Order, article 53; FCA PERG 8.24): for an **unauthorised** person, advice on the merits of buying or selling a particular investment is covered **whether or not it is personal**. The "personal recommendation" narrowing helps only appropriately authorised firms. *Correction:* the first version left out this distinction.
- **Exclusion (article 54):** written advice in a periodical or a regularly updated news service is excluded if the publication's principal purpose is neither giving such advice nor leading people to deal. A feed whose purpose is buy/sell signals would struggle to meet that.
- **Financial promotions** (FSMA section 21): an invitation or inducement made in the course of business must come from, or be approved by, an authorised person, unless exempt. The FCA says this reaches cryptoasset promotions, including from overseas (search extract).
- **Algorithmic trading** (FCA MAR 7A, read directly): binds UK MiFID investment firms, and third-country firms with a UK establishment. They need resilient systems, limits, controls against erroneous orders, testing, monitoring and records, and trading-venue members must notify the FCA. The UK text of RTS 6 requires, among other things, testing (Art. 5), yearly self-assessment (Art. 9), a kill function (Art. 12) and real-time monitoring (Art. 16). Its revocation is listed as pending with no date; no 2026 replacement was found. These bind firms, not a private individual, but are a good checklist.

### European Union

- **MiFID II:** Article 4(1)(39) defines algorithmic trading; Article 17 requires investment firms to have effective controls, tested and monitored systems, and to notify regulators. Article 17 itself does not mention a kill switch; RTS 6 does. *Not confirmed:* EUR-Lex returned an empty page, so RTS 6 was read only in its **UK** version, and the current EU wording may differ.
- **MiCA:** ESMA's Q&A 2882 (18 June 2026, ESMA's own answer) says the perimeter of crypto advice is broader than under MiFID II.

### What changes with users' money

| Scenario | Rough consequence |
|---|---|
| Owner's money, private, paper only | No financial licence issue. |
| Owner's money, real, private | Personal trading; broker terms, tax and market-abuse rules. |
| Publishing the bot's trades or signals to the public | Adviser, CTA and financial-promotion rules in play; untailored-publication exemptions may or may not fit; lawyer first. |
| Personalised signals to users (based on their situation) | Likely regulated advice; lawyer first (not confirmed country by country). |
| Trading users' accounts or pooling their money | Portfolio manager / broker-dealer / fund rules → registration, capital, audits, insurance. Not feasible on zero budget. |

### Disclosures that would be expected for anything public

Not a recommendation; past and paper results do not predict future results; how results were calculated (paper versus real, fees, slippage); conflicts (does the owner trade the same thing?); that an algorithm produced it; the risk of losing money. Disclosures reduce risk but **do not** replace registration where registration is required.

## 5. Collision with ATLAS Explain's promises

ATLAS Explain today promises: education only; never buy/sell or trade advice; never reads account balances; no made-up data; zero budget. Its directory listing depends on that.

| Proposed capability | Conflicts with |
|---|---|
| Model places trades | "Education only"; Anthropic's Software Directory Policy, which (unless permitted in writing) bars software that moves money or financial assets, or that executes financial transactions autonomously without human-in-the-loop safeguards |
| Model reads positions/balances | "Never reads account balances" |
| Sending results or signals to users | "Never buy/sell advice"; the regulatory analysis above |
| Paper/hypothetical returns shown in ATLAS | Risk of looking like performance marketing; blurs "no made-up data" |
| Training a model on ATLAS feeds | The public promise in `docs/legal/DATA_SOURCES.md` that the feeds are never used to train a model |
| Storing broker keys | Raises the connector's security risk profile; any leak harms the trusted brand |

*Correction:* the first version said the directory bars all software that executes transactions. The current text is narrower on trading (autonomous, without human safeguards), which is consistent with IBKR's draft-and-approve listing. **Separate point for ATLAS itself:** the same clause says cryptocurrency software is generally not allowed. It does not say whether information-only tools such as crypto price lookups count. ATLAS has such tools, so it is worth asking Anthropic.

### How to keep it separate, if pursued

- **Separate project:** own repository, own name and branding, no mention from ATLAS Explain's site, tools or listing.
- **No shared infrastructure:** different Cloudflare account/Worker, different secrets, no shared databases, no ATLAS tool ever calling the trading code.
- **No shared users:** ATLAS users are never enrolled, emailed or shown its results.
- **ATLAS keeps teaching the concepts:** ATLAS can go on explaining what paper trading, backtesting or overfitting are, in general and educational terms, with no link to the private experiment.
- **Write it down:** a short note in the ATLAS repo stating that it has no trading features and is unrelated to any experiment, so a future change doesn't drift across the line.

## 6. Staged recommendation

### Stage 0 — lowest risk

- **First, settle data rights:** read the provider's current market-data terms and ask in writing if they are silent on machine learning. Do not use ATLAS feeds, FRED or a CoinGecko archive.
- **Plumbing test:** a private sandbox on the owner's own computer with **Kraken CLI paper mode** (no account needed) or **Alpaca paper** (account opened by the owner, if available where they live), using fixed rules or synthetic data rather than a price-trained model. Installing anything is the owner's decision.
  - Use paper only, and keep live keys off the machine. Kraken CLI can place real orders without asking.
  - Hard limits: order size cap, daily trade cap, kill switch, and a log of every decision.
  - No public output: no posts, emails or shared dashboards.
- **Learning experiment:** only on data whose terms are confirmed. Judge it out of sample and with the deflated Sharpe ratio, not raw paper profit.
- Keep it entirely outside ATLAS Explain.

### Stage 1 — lawyer first

- Any real money, even the owner's own (also check broker terms on automated trading, and tax), including IBKR's autonomous mode or Coinbase for Agents.
- Training on any data source marked "could not confirm" in section 2, beyond asking the provider.
- Publishing anything about the bot's trades or performance, anywhere.
- Any newsletter, alert, email or notification about markets that could read as "buy/sell".
- Anything involving crypto derivatives or futures signals (CFTC/NFA, MiCA).
- Using any community MCP server with real keys.

### Stage 2 — do not do (on this budget, and not under the ATLAS brand)

- Trading other people's money or connecting to users' brokerage accounts.
- Personalised trade signals or copy-trading for users.
- Adding any trading, order or account-reading tool to ATLAS Explain.
- Marketing paper or backtest returns to attract users.
- Letting the model learn and trade live without a human able to stop it instantly.

## 7. Fact-check record (24 November 2026)

*"Read" means the page was opened. "Extract" means a search engine's extract of the official page, which was not opened (in several cases because the site refuses automated reading; those blocks were not worked around). Long pages were sometimes read only in part.*

**Confirmed**
- Alpaca: official server, paper by default, 65 tools (read).
- Kraken CLI: maintained by Kraken, paper mode without an account, built-in MCP (read).
- Coinbase for Agents: official; CLI/MCP 12 June and remote connector 19 June 2026 (changelog read); launch post dated 11 June 2026 (extract). The dates for US shares differ: 21 August in the changelog, 22 September in a launch post (extract).
- Interactive Brokers: official MCP connector, draft-only in Claude's listing (read).
- 17 CFR 4.14(a)(8)–(10), 7 U.S.C. 1a(12) and 6m(1); CFTC action on an unregistered signal service (read).
- FINRA 16-21, UK MAR 7A, UK RTS 6, RAO articles 53 and 54, MiFID II Articles 2, 4 and 17, ESMA Q&A 2882, the *Lowe* passages (read).

**Corrected**
- IBKR ("unclear") → official, draft-only connector, with a separate autonomous mode described by IBKR (extract).
- IBKR paper account ("free") → needs at least an approved account; possibly funded.
- Kraken futures demo ("free, no live account") → contradictory, partly decommissioned; dropped from the plan.
- Anthropic directory policy → narrower on trading, but generally excludes cryptocurrency software.
- US scalping, UK advice, Canadian advice and FINRA scope → restated in section 4.
- "Free and fits the plan" for learning → no real-time source confirmed for training.
- CoinGecko's note in ATLAS's data index → differs from Kraken's; the automated-trading note is on Kraken only.

**Could not confirm**
- IBKR: UK availability of the autonomous mode, funding rule for paper accounts, connector with a paper account.
- Coinbase for Agents: any paper mode, and which countries.
- Kraken: "guarded mode" wording, current futures testing access, data licence.
- CTA: whether (a)(9)/(a)(10) need a filing; law-firm claim on crypto perpetual swaps.
- EU RTS 6 in its current EU text; any 2026 replacement of the UK rules.
- Canada: section 8.25 in the instrument itself; the CSA/CIRO release; whether a signal service meets the exemption.
- ML permission at Alpaca, Kraken, Coinbase; Open Government Licence text; exact ECB wording.
- Not checked in this pass: performance-marketing rules, tax, MiCA licensing detail, and the general claims about managing other people's money.

---

## Sources

### MCP specification and extensions (changelog read; others found by search)
- MCP 2026-07-28 changelog (official): https://modelcontextprotocol.io/specification/2026-07-28/changelog.md
- The 2026-07-28 Specification (MCP blog): https://blog.modelcontextprotocol.io/posts/2026-07-28/
- 2026-07-28 Release Candidate (MCP blog): https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/
- Bringing MCP 2026-07-28 to Claude: https://claude.com/blog/bringing-mcp-2026-07-28-to-claude
- AAIF — what's changing and how to migrate: https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate
- WorkOS — stateless spec: https://workos.com/blog/mcp-stateless-spec-2026-07-28
- MCP Apps overview: https://modelcontextprotocol.io/extensions/apps/overview.md
- MCP Apps patterns (update-model-context): https://apps.extensions.modelcontextprotocol.io/api/documents/patterns.html
- MCP Apps announcement: https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/

### Directory policy
- Anthropic Software Directory Policy (read): https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy

### Brokers, exchanges and sandboxes
- Alpaca MCP server docs (read): https://docs.alpaca.markets/docs/alpaca-mcp-server
- Alpaca MCP server on GitHub (read): https://github.com/alpacahq/alpaca-mcp-server
- Kraken CLI, Kraken's page (read): https://www.kraken.com/kraken-cli
- Kraken CLI on GitHub (read): https://github.com/krakenfx/kraken-cli
- Kraken futures testing environment (read): https://support.kraken.com/articles/360024809011
- Coinbase developer changelog (read): https://docs.cdp.coinbase.com/get-started/changelog
- Coinbase for Agents launch post (extract): https://www.coinbase.com/blog/coinbase-for-agents
- Coinbase Agent Controls (extract): https://www.coinbase.com/blog/agent-controls
- Coinbase equities and x402 post (extract): https://www.coinbase.com/developer-platform/discover/launches/c4a-equities-x402
- Coinbase Advanced Trade sandbox (read): https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/sandbox
- IBKR connector in Claude's directory (read): https://claude.com/marketplace/connectors/interactive-brokers
- IBKR FAQ on AI platforms (extract): https://www.interactivebrokers.com/support/faq/content/connecting-ibkr-account-ai-platform-1437187133
- IBKR press release on MCP (extract): https://www.interactivebrokers.com/en/general/about/mediaRelations/7-28-26.php
- IBKR AI integrations page (extract): https://www.interactivebrokers.com/en/trading/ai-integrations.php
- IBKR paper account lesson (extract): https://www.interactivebrokers.com/campus/trading-lessons/how-to-open-an-ibkr-paper-trading-account/
- IBKR paper account FAQ (extract): https://www.interactivebrokers.com/support/faq/content/open-paper-trading-account-37128282

### Data rights
- US Treasury Fiscal Data (read): https://fiscaldata.treasury.gov/api-documentation/
- SEC EDGAR access (read): https://www.sec.gov/os/accessing-edgar-data and https://www.sec.gov/privacy
- Statistics Canada licence (read): https://www.statcan.gc.ca/en/reference/licence
- Bank of Canada terms (read): https://www.bankofcanada.ca/terms/
- ONS terms (read): https://www.ons.gov.uk/help/termsandconditions
- ECB statistics usage policy (extracted summary): https://www.ecb.europa.eu/stats/ecb_statistics/governance_and_quality_framework/html/usage_policy.en.html
- Bank of England legal page (read): https://www.bankofengland.co.uk/legal
- FRED legal terms (read, first part): https://fred.stlouisfed.org/legal/
- CoinGecko API terms (read): https://www.coingecko.com/en/api_terms
- Alpaca customer agreement (extract): https://files.alpaca.markets/disclosures/alpaca_customer_agreement.pdf
- ATLAS Explain: `docs/legal/DATA_SOURCES.md`, `src/mcp/data-index.ts`

### Learning, backtesting and overfitting (abstract pages, found by search; papers not read)
- The Probability of Backtest Overfitting: https://papers.ssrn.com/abstract=2326253
- The Deflated Sharpe Ratio: https://papers.ssrn.com/abstract=2460551

### Regulation
- 15 U.S.C. 80b-2 (read): https://www.law.cornell.edu/uscode/text/15/80b-2
- *Lowe v. SEC* (relevant passages read): https://www.law.cornell.edu/supremecourt/text/472/181
- Greenberg Traurig on Seeking Alpha (read): https://www.gtlaw.com/en/insights/2024/8/no-need-for-seeking-alpha-to-seek-registration
- 17 CFR 4.14 (read): https://www.law.cornell.edu/cfr/text/17/4.14
- 7 U.S.C. 1a and 6m (read): https://www.law.cornell.edu/uscode/text/7/1a and https://www.law.cornell.edu/uscode/text/7/6m
- NFA on CTA registration and exemptions (read): https://www.nfa.futures.org/registration-membership/who-has-to-register/cta.html and https://www.nfa.futures.org/members/cta/cta-exemptions.html
- CFTC release 8770-23 (read): https://www.cftc.gov/PressRoom/PressReleases/8770-23
- FINRA Notice 16-21 (read): https://www.finra.org/rules-guidance/notices/16-21
- NI 31-103 companion policy, consolidated to 1 January 2026 (extract): https://fcnb.ca/sites/default/files/2026-01/31-103-CONS-CP-2026-01-01_0.pdf
- Regulated Activities Order, articles 53 and 54 (read): https://www.legislation.gov.uk/uksi/2001/544/article/53 and https://www.legislation.gov.uk/uksi/2001/544/article/54
- FCA PERG 8.24 (read): https://handbook.fca.org.uk/handbook/perg8/perg8s25
- FSMA section 21 (read): https://www.legislation.gov.uk/ukpga/2000/8/section/21
- FCA on marketing cryptoassets to UK consumers (extract): https://www.fca.org.uk/firms/cryptoassets/marketing-uk-consumers
- FCA MAR 7A (read): https://handbook.fca.org.uk/handbook/mar7a
- RTS 6, UK version (articles 1, 5, 9, 12, 16 read): https://www.legislation.gov.uk/eur/2017/589/contents
- MiFID II Articles 2, 4, 17 (read): https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-2-exemptions and https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-4-definitions and https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-17-algorithmic-trading
- ESMA Q&A 2882 (read): https://www.esma.europa.eu/publications-data/questions-answers/2882
