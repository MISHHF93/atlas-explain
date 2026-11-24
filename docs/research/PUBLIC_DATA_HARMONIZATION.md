# Can free public data be harmonized? — offline test

*24 November 2026. Research only; no product code changed, no model trained, nothing traded. Run offline on official responses already saved in this repo (`test/fixtures/`, saved 16–23 November 2026) and on `src/data/price-levels.json`. Those are small samples kept for tests, not full histories. Not investment advice.*

*Follows [OUTBOUND_MCP_TRADING.md](OUTBOUND_MCP_TRADING.md), which found no free real-time price source confirmed to allow model training.*

## Summary

- **Yes, it harmonizes.** Policy rate, inflation and unemployment for the US, euro area, Canada and UK fit one monthly table. Leaving out the US policy rate, December 2025 – September 2026 is complete: 110 of 110 values. Monthly share-price indices cover the same months.
- **Merging the published files as they are does not work:** 74 of 192 cells were empty (over all 16 months present). Most of that was how the data is stored, not missing data.
- **The same name is not always the same thing.** Two sources for "UK inflation" differ by up to 1.13 percentage points in a year.
- **It is slow data.** Monthly figures, published weeks later. Good for explaining economies side by side; not "real-time", and far too few rows here to train anything.
- **Best use:** a harmonized, education-only view inside ATLAS Explain. A private model would be a separate project, taking data straight from the agencies, because ATLAS promises its feeds are never used to train a model.

## What was lined up

| Measure | US | Euro area | Canada | UK |
|---|---|---|---|---|
| Policy rate | NY Fed (effective rate) | ECB (deposit facility) | Bank of Canada | Bank of England |
| Inflation, 12-month | BLS | ECB (HICP) | Statistics Canada | ONS |
| Unemployment | BLS | Eurostat | Statistics Canada | ONS |
| Share prices, monthly index | OECD | OECD (Germany, France, Italy; no euro-area total) | OECD | OECD |

Twelve columns plus shares. Method: daily rates → the last published value in each month; monthly figures → kept as published, or worked out as a 12-month change from the index; nothing filled in.

## Result, October 2025 – September 2026 (144 cells)

130 filled, **14 empty**:

| Empty cells | Why | Fixable? |
|---|---|---|
| 10 — US policy rate, Oct 2025 – Jul 2026 | The saved response holds only 60 business days | Probably: ask the same source for more history (not tested) |
| 2 — Canada and UK policy rate, Oct 2025 | The saved responses start in November 2025 | Probably, same way |
| 2 — US inflation and unemployment, Oct 2025 | BLS published no figure ("-") | **No.** A real gap; leave it empty |

## What has to be handled

1. **Rates stored as steps.** ATLAS's parsed policy-rate series keep points only where the rate changes. Reading gaps as "missing" is wrong; carrying the rate forward is right for a policy rate, and wrong for inflation or unemployment.
2. **A gap echoes.** With no October 2025 CPI, the US 12-month rate for **October 2026** cannot be worked out either.
3. **Different rates.** The US figure is a market rate inside a target range; the other three are set by the central bank. Label them, do not call them identical.
4. **Different definitions.** UK unemployment is a three-month average (the ONS file labels it by the middle month; ATLAS shifts it to the last). Euro-area inflation is HICP; the others are national CPIs.
5. **Changing membership.** The euro-area unemployment response is for "EA21" (21 members). A longer history needs care when the membership changes.
6. **Part-months.** November 2026 was only part-way through; drop or flag the current month.
7. **Publication lag.** Canada's October 2026 unemployment came out on 6 November and its CPI on 16 November; the UK files were released on 17–18 November. A model that uses October's figure in October is cheating (look-ahead).
8. **Revisions.** These files hold the latest version only. ATLAS has recorded when it first saw each figure since 23 November 2026, but not older versions.
9. **Share index, not prices.** Monthly, 2015 = 100, 17 countries, 24 months. Useful for context; nothing tradable in it.

## Cross-check: two sources, same question

Yearly inflation worked out from the agencies' own price indices, against the World Bank figure:

| Country | Years | Largest gap (percentage points) |
|---|---|---|
| US | 2018–2024 | 0.00 (to two decimals) |
| Canada | 2018–2025 | 0.04 |
| UK | 2018–2025 | **1.13** (2022: 9.05 vs 7.92) |

The US and Canada agree. The UK does not: the likely reason is that the World Bank uses a UK index that includes owner-occupiers' housing costs (CPIH) rather than CPI. That is an inference and was **not confirmed**. ATLAS shows both families of numbers (`economy_snapshot` from the ONS; `compare_countries` from the World Bank), so a reader comparing them could see two different UK inflation rates. Worth a label.

Euro area: not compared, because the World Bank file here has the EU, not the euro area.

## Licences

As recorded in `docs/legal/DATA_SOURCES.md` (not re-read online for this test): BLS and US Treasury public domain; Statistics Canada and ONS open licences; Eurostat, ECB and OECD reuse with credit; World Bank CC BY 4.0. Still flagged there for legal review: NY Fed, Bank of Canada and Bank of England. No FRED, Kraken or CoinGecko data was used.

## Recommendation

1. **Fits ATLAS now (needs the owner's go-ahead to build):** one harmonized monthly table for four economies, with each cell's source, definition, period and release date, real gaps shown as gaps, and no forecasts.
2. **Small fix worth making either way:** say on the UK figures that the ONS and World Bank measures differ, after confirming why.
3. **Not supported by this data:** real-time trading or signals. Twelve months × four economies is far too little to learn from, and longer histories bring the revision and look-ahead problems above.
4. **If a private model is still wanted:** a separate project, using longer histories directly from the agencies, with release dates so it only ever sees what was known at the time. Decide first whether that is worth it; the likely result is a learning exercise.
