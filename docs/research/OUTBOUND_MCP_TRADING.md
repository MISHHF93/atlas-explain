# Outbound MCP calls, trading and "calling back" users — research report

*Research only, written 23 November 2026 to inform a decision. Nothing here has been built, no account was opened and no trade was placed. This is not legal advice and not investment advice. Rules change; have a lawyer in each country check anything before you act on it.*

## Summary (read this first)

**The question:** can our machine-learning model call other platforms over MCP (including trading platforms), trade while learning from live data, and then call back the people who use ATLAS Explain?

**Short answers:**

1. **Outbound MCP calls — technically yes.** Any program can be an MCP *client* and call another MCP *server*. Since the 2026-07-28 MCP spec there is no "handshake" any more: each call carries its own version and capabilities, which makes a small, stateless caller easy to write. The hard parts are keys, permissions and safety limits, not the protocol.
2. **Trading over MCP — technically yes, today.** Alpaca ships an official MCP server that defaults to **paper (pretend-money) trading**. Kraken has an open-source CLI with a built-in MCP server and paper mode, and a free futures demo environment. Coinbase has a sandbox and an agent product. Interactive Brokers has a free paper account (whether it has an official trading MCP server is unclear — check). All the paper options are free, so a prototype fits the zero budget.
3. **"Learning while trading" is the risky part, not the plumbing.** A model that keeps adjusting itself on live prices very easily learns noise (overfitting), and good backtests are routinely misleading. Paper results also look better than real fills. Expect a prototype to teach *us* things, not to make money.
4. **Calling back users — mostly no, not the way it sounds.** MCP servers *answer* requests. There is no way for a server to start a conversation or drop an unprompted message into someone's Claude/ChatGPT chat. The realistic options are: the user asks again; a long-lived subscription while the client is connected; long-running *tasks* the client polls; or plain email/web notifications that the user signed up for.
5. **Legal — the line is "whose money, and who hears the signal".** Trading **only the owner's own money**, privately, is generally just personal trading. Sending **buy/sell signals to the public**, or trading **other people's money**, can make us an investment adviser, commodity trading advisor, portfolio manager or dealer in the US, Canada, UK and EU, each needing registration, capital and compliance staff. That is far outside a zero budget.
6. **It collides head-on with ATLAS Explain's promises** (education only, never buy/sell advice, never reads accounts) and with Anthropic's directory policy, which does not list software that executes financial transactions. If pursued at all, it must be a **separate, private project** with no shared code paths, branding, keys or users.

**Recommendation:** It is reasonable to build a *private paper-trading research sandbox* on the owner's own free paper account, with no public output. Talk to a securities lawyer before anything touches real money or anyone else. Do not add trading, signals or account access to ATLAS Explain.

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

Note on our constraints: memory records that GitHub Actions is the preferred free runner. Actions is a poor fit for a continuous trading loop (jobs are scheduled, minutes apart, and the account is currently billing-locked). A prototype would more realistically run on the owner's own computer.

## 2. Trading through MCP

### Who offers MCP servers or APIs (as found November 2026 — verify before use)

| Platform | MCP? | Paper / sandbox | Cost | Notes |
|---|---|---|---|---|
| **Alpaca** (US stocks, crypto) | **Official** open-source MCP server, run locally | Paper trading **by default**; live needs a deliberate setting change and live keys | Free account and paper trading | Alpaca does not host a remote MCP server. Its own docs say to review AI-suggested orders. |
| **Kraken** (crypto, futures) | Official open-source **Kraken CLI** with built-in MCP server (MIT licence) | Paper mode reported; separate **futures demo** at demo-futures.kraken.com that needs no live account | Free | Kraken says the demo API differs from live only by its base URL. |
| **Coinbase** (crypto) | "Coinbase for Agents" (hosted) and a separate wallet MCP | Advanced Trade **static sandbox** — good for testing request formats, not realistic fills | Free sandbox | Third-party sources date the agent product to mid-2026; check Coinbase's own docs. |
| **Interactive Brokers** (global) | Unclear: a listing exists in Claude's connector directory; sources disagree on whether it can trade | **Paper trading account** with API access | Paper free | IBKR's docs warn paper execution is more simulated than live. |

Third-party directories (see Sources) list many more community-built broker MCP servers. Community servers are unofficial code that would hold trading keys — treat them as untrusted.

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

### Cost under the zero-budget rule

Prototyping is free: paper accounts at Alpaca, IBKR and Kraken's demo, plus free/delayed data and the owner's own computer. What would cost money: real-time data feeds, hosting a 24/7 process, and — by far the biggest — legal and compliance costs if anything is offered to the public.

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

In all four regions, trading your own account through a broker's API is generally personal trading. The broker's own rules, API terms and suitability checks apply; market-abuse rules (no spoofing, no manipulation) always apply, even to bots. No registration is normally needed *as long as nobody else's money is involved and no signals are published*.

### United States

- **Investment Advisers Act (SEC):** advising others about securities for compensation generally needs adviser registration. The **publisher exclusion** (Supreme Court, *Lowe v. SEC*, 1985) covers bona fide, impersonal publications of general and regular circulation; a 2024 court applied it to Seeking Alpha. But personalised or timed signals, or trading ahead of your own picks ("scalping"), fall outside it. A bot pushing timely buy/sell calls to individuals is not a safe fit.
- **Broker-dealer rules / FINRA:** handling other people's orders or accounts needs broker-dealer registration. Inside registered firms, people primarily responsible for designing algorithmic trading strategies must register as **Securities Traders** (FINRA Regulatory Notice 16-21).
- **CFTC / NFA (futures, many crypto derivatives):** advising others on futures or swaps for compensation can make you a **Commodity Trading Advisor**; law-firm commentary says paid signal channels for crypto perpetual swaps fall in scope, and the CFTC has brought cases against unregistered signal sellers.
- **Marketing:** publishing performance (especially hypothetical or paper results) to attract users is tightly regulated for advisers and can be fraud for anyone if misleading.

### Canada

- Provincial securities commissions (coordinated by the CSA) require registration for anyone in the business of **advising** on securities or **trading** for others; dealers must also join **CIRO**. Crypto trading platforms are expected to register as investment dealers and join CIRO (CSA/CIRO notices 21-329, 21-332, and the August 2024 reminder). Signal services are likely "advising" — confirm with counsel in the relevant province.

### United Kingdom

- **FCA:** "advising on investments" is a regulated activity, and the FCA's guidance notes it does not matter whether the advice is a personal recommendation. Communicating an invitation or inducement to invest is a **financial promotion** that must be made or approved by an authorised firm — this includes cryptoasset promotions. A public signal feed or bot performance marketing to UK users is very likely caught.
- Firms doing algorithmic trading have specific systems-and-controls rules.

### European Union

- **MiFID II:** investment advice means a personal recommendation; portfolio management (trading for others at your discretion) is a licensed activity. Firms engaged in algorithmic trading must meet strict testing, kill-switch and monitoring standards (RTS 6).
- **MiCA (crypto):** advice on crypto-assets and portfolio management of crypto-assets need authorisation as a crypto-asset service provider; ESMA's June 2026 Q&A suggests the crypto advice perimeter may be *broader* than MiFID's.

### What changes with users' money

| Scenario | Rough consequence |
|---|---|
| Owner's money, private, paper only | No financial licence issue. |
| Owner's money, real, private | Personal trading; broker terms, tax and market-abuse rules. |
| Publishing the bot's trades or signals to the public | Possible adviser / CTA / financial-promotion rules; at minimum disclosures; lawyer first. |
| Personalised signals to users (based on their situation) | Investment advice → registration in all four regions. |
| Trading users' accounts or pooling their money | Portfolio manager / broker-dealer / fund rules → registration, capital, audits, insurance. Not feasible on zero budget. |

### Disclosures that would be expected for anything public

Not a recommendation; past and paper results do not predict future results; how results were calculated (paper versus real, fees, slippage); conflicts (does the owner trade the same thing?); that an algorithm produced it; the risk of losing money. Disclosures reduce risk but **do not** replace registration where registration is required.

## 5. Collision with ATLAS Explain's promises

ATLAS Explain today promises: education only; never buy/sell or trade advice; never reads account balances; no made-up data; zero budget. Its directory listing depends on that.

| Proposed capability | Conflicts with |
|---|---|
| Model places trades | "Education only"; Anthropic's Software Directory Policy, which lists software that "executes financial transactions on behalf of users" as unsupported |
| Model reads positions/balances | "Never reads account balances" |
| Sending results or signals to users | "Never buy/sell advice"; the regulatory analysis above |
| Paper/hypothetical returns shown in ATLAS | Risk of looking like performance marketing; blurs "no made-up data" |
| Storing broker keys | Raises the connector's security risk profile; any leak harms the trusted brand |

### How to keep it separate, if pursued

- **Separate project:** own repository, own name and branding, no mention from ATLAS Explain's site, tools or listing.
- **No shared infrastructure:** different Cloudflare account/Worker, different secrets, no shared databases, no ATLAS tool ever calling the trading code.
- **No shared users:** ATLAS users are never enrolled, emailed or shown its results.
- **ATLAS keeps teaching the concepts:** ATLAS can go on explaining what paper trading, backtesting or overfitting are, in general and educational terms, with no link to the private experiment.
- **Write it down:** a short note in the ATLAS repo stating that it has no trading features and is unrelated to any experiment, so a future change doesn't drift across the line.

## 6. Staged recommendation

### Stage 0 — safe now (no lawyer needed)

- Read and learn: backtesting pitfalls, paper trading, broker API docs.
- A **private paper-trading sandbox** on the owner's own computer, using one free paper account opened *by the owner* (e.g. Alpaca paper, or Kraken's futures demo).
  - Paper keys only; live trading disabled in code *and* never configured.
  - Hard limits: order size cap, daily trade cap, kill switch, logs of every decision.
  - Judge results with out-of-sample tests and the deflated Sharpe ratio, not raw paper profit.
  - No public output: no posts, no emails, no dashboards anyone else can see.
- Keep it entirely outside ATLAS Explain.

### Stage 1 — lawyer first

- Any real money, even the owner's own (also check broker terms on automated trading, and tax).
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

---

## Sources

### MCP specification and extensions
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
- Anthropic Software Directory Policy: https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy
- Earlier Anthropic MCP Directory Policy: https://support.anthropic.com/en/articles/11697096-anthropic-mcp-directory-policy
- Interactive Brokers connector listing: https://claude.com/marketplace/connectors/interactive-brokers

### Brokers, exchanges and sandboxes
- Alpaca MCP server docs: https://docs.alpaca.markets/docs/alpaca-mcp-server
- Alpaca MCP server (GitHub): https://github.com/alpacahq/alpaca-mcp-server
- Interactive Brokers paper trading limitations: https://www.interactivebrokers.com/docs/tws-api/doc/notes-limitations/limitations/paper-trading
- IBKR — signing up for a paper account: https://www.interactivebrokers.com/campus/ibkr-quant-news/how-to-sign-up-for-an-interactive-brokers-paper-trading-account/
- Coinbase Advanced Trade sandbox: https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/sandbox
- Kraken derivatives API testing environment: https://support.kraken.com/articles/360024809011
- Community directory of broker MCP servers (unofficial): https://github.com/mphinance/awesome-broker-mcp
- Fensory — MCP servers for trading compared (third-party): https://fensory.com/best/mcp-servers-for-trading

### Learning, backtesting and overfitting
- Bailey, Borwein, López de Prado, Zhu — The Probability of Backtest Overfitting: https://papers.ssrn.com/abstract=2326253
- Bailey & López de Prado — The Deflated Sharpe Ratio: https://papers.ssrn.com/abstract=2460551
- Implementation risk in portfolio backtesting (arXiv 2026): https://arxiv.org/pdf/2603.20319

### Regulation
- *Lowe v. SEC*, 472 U.S. 181 (1985): https://www.law.cornell.edu/supremecourt/text/472/181
- Greenberg Traurig — Seeking Alpha and the publisher exclusion (2024): https://www.gtlaw.com/en/insights/2024/8/no-need-for-seeking-alpha-to-seek-registration
- FINRA Regulatory Notice 16-21 (algorithmic strategy developers): https://www.finra.org/rules-guidance/notices/16-21
- NFA — Commodity Trading Advisor registration: https://www.nfa.futures.org/registration-membership/who-has-to-register/cta.html
- NFA — CTA exemptions: https://www.nfa.futures.org/members/cta/cta-exemptions.html
- Barnes & Thornburg — do trading screens/technology providers need to register as CTAs (2023): https://btlaw.com/insights/alerts/2023/does-the-cftc-require-trading-screens-and-technology-providers-to-register-as-ctas
- OSC — crypto businesses: https://www.osc.ca/en/industry/registration-and-compliance/crypto-businesses
- CIRO — crypto asset trading platforms: https://www.ciro.ca/firms/becoming-crypto-asset-trading-platform
- CSA/CIRO August 2024 release on crypto platform registration: https://www.securities-administrators.ca/?p=21671
- FCA Handbook PERG 8 (financial promotion and advising): https://www.handbook.fca.org.uk/handbook/PERG/8/
- ESMA — supervisory briefing on the definition of advice under MiFID II: https://www.esma.europa.eu/document/supervisory-briefing-understanding-definition-advice-under-mifid-ii
- ESMA Q&A 2882 (MiCA advice perimeter): https://www.esma.europa.eu/publications-data/questions-answers/2882
- Osborne Clarke — MiCA scope of services: https://www.osborneclarke.com/insights/micar-esma-defines-scope-services-covered-regulation

### Caveats on sources
Several facts came from third-party summaries rather than primary text: Coinbase's agent product and its launch date, Kraken CLI's paper mode, whether Interactive Brokers has an official trading MCP server, and the exact scope of CFTC exemptions. Check these against the vendor's or regulator's own pages before relying on them. The EU algorithmic-trading standard (RTS 6) and the UK algorithmic-trading rules are described from general knowledge, not from a source read for this report.
