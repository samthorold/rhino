# Research from the scope session (2026-12-08): where it stands

**Status: a record of research in progress, not settled domain knowledge.** It is what the scope session read and what we take from it, so nothing is lost before issue #1 lands it in the domain layer. Once that happens, this file is cut down to what is still open, or deleted.

**Evidence notes.**
- Unless a source is marked otherwise, it was read in parts by the session or by a delegated researcher, and every quote or figure relied on below was checked against the extracted text.
- "Read in full" and "abstract only" are marked where they apply.
- "Not read" means the source is known only through another source's citation of it.

**Where the source texts are.** The extracted texts sit locally in `research-sources/`, which is git-ignored because they are copies of published papers and reports. Each source can be fetched again from its citation. The session's running list is `research-sources/rhino-scope-session.md`.

## 1. Is there a cycle, and is there one at Lloyd's?

**Opinion:**
- That a cycle exists is a widely held belief, but statistically contested.
- At Lloyd's, the evidence is practitioners' belief and Lloyd's own description. No source read tests for a cycle on Lloyd's data.
- Which series is called "the cycle" matters. In specialty lines, the cycle shows in prices and capacity more than in loss ratios.

**Sources:**
- Boyer, Jacquier & Van Norden 2012, *Are Underwriting Cycles Real and Forecastable?*, JRI 79(4). Read in full.
  - The literature "agrees that there have been seven such cycles in the United States since 1950".
  - Properly applied time-series methods find no evidence of cyclicality or predictability.
  - A cycle needs complex roots (runs that reverse), not just persistence.
- Boyer 2013, *Underwriting Apophenia and Cryptids* (CIRANO WP 2013s-07). Read to its conclusion.
  - Random AR coefficients produce series a human would read as cycles.
  - Boyer & Owadally 2015 (Geneva Papers 40(2)), its successor, is not read.
- Manikowski & Weiss 2013, *The Satellite Insurance Market and Underwriting Cycles*, GRIR 38. Read in full.
  - Satellite insurance is a London-centred specialty line.
  - It shows cycles in rate-on-line and capacity, and none in loss ratio.
- Lloyd's underwriter surveys 2005 to 2007: managing the cycle ranked the top challenge.
- Lloyd's/EIU, *Managing the Cycle* (2006, via the Internet Archive).
  - The cycle is "largely a market phenomenon, driven by supply and demand rather than by the actual cost of coverage".
  - "The chief input for insurers is capital".
  - Its own figures are US data.
- Heinrich, Sabuco & Farmer, *A simulation of the insurance industry: the problem of risk model homogeneity* (arXiv 1907.05954). Read in full.
  - "There is no consensus about the cause".
  - The cycle "does not track [catastrophes] as closely as one might expect, and depends also on other factors, such as available capital".

## 2. What drives it: explanations of the cycle

**Opinion:**
- Capital is the best-supported driver for short-tail and catastrophe lines.
  - After large losses, prices rise and quantities fall.
  - Capital is rebuilt mostly from retained earnings.
  - The speed of its return is set by frictions.
- The main rival is updated loss expectations (and interest rates).
- Capital may amplify a cycle rather than originate it. That is the finding the main hypothesis must face.
- Most explanations predict autocorrelated prices, so autocorrelation on its own doesn't tell them apart.

**Sources:**
- Feldblum, *Underwriting Cycles and Business Strategies* (CAS). Read in full (OCR; figures lost).
  - The downswing comes from entry and share-seeking.
  - The upswing comes from accumulated losses, firms signalling restraint and following market leaders.
  - Endnote 20 assumes no capacity constraint in personal lines and small commercial. Citing Stone 1973, it says capacity constraints apply to large commercial risks.
- *Managing the Cycle* 2006.
  - It agrees with Feldblum on the downswing.
  - Its upswing is a major event drawing down capital, plus "increased demand for insurance against the risk associated with the event".
- Froot & O'Connell 1999, in *The Financing of Catastrophe Risk* (NBER).
  - After a $10bn catastrophe loss, catastrophe reinsurance prices rose 19–40% and quantity fell 5–16%.
  - They attribute this to the supply of capital, after testing it against probability updating.
- Gron & Lucas 1998: capital is rebuilt mainly from retained earnings.
- Froot 2001 (WP): after Hurricane Andrew, about six years passed before prices fell.
- Cummins & Danzon 1997, JFI 6.
  - Capital flows and price.
  - A positive price–capital sign, 1980–88, which fits the risky-debt account. That account was dropped for Lloyd's: see section 3.
- Doherty & Garven, *Insurance Cycles: Interest Rates and the Capacity Constraint Model*.
  - Feedback and lag models' "main prediction is simply that insurance prices are autocorrelated; thus tests have little discriminatory power".
- Weiss 2007, *Underwriting Cycles: A Synthesis and Further Directions*.
- Also read, in part:
  - Dicks & Garven 2018 (WP): information asymmetry over who was hit.
  - Born & Viscusi 2006 (WP): updated expectations.
  - Browne, Hoyt & Marais 2022 (WP): US supply shifts.
  - Keys & Mulder (NBER WP 32579).
  - Priest 1987.
- Not read:
  - Venezian 1985 and Brockett & Witt 1982, on pricing from experience producing autocorrelation; cited via Doherty & Garven and Weiss.
  - Winter 1988 and 1994, Gron 1994, Niehaus & Terry 1993, Lamm-Tennant & Weiss 1997.

## 3. Lloyd's: capital, plans and flows

**Opinion:**
- Lloyd's sets capital centrally from each syndicate's planned business, and approves the plans.
- Premiums pay claims, and member capital takes only losses beyond them.
- Capital has returned fast after some losses (2005) and not after others (2017).
- Default risk is low and shared across the market, so buyers' demand for financial strength doesn't distinguish between syndicates.

**Sources:**
- Lloyd's Annual Reports 2005, 2006, 2009, 2014, 2019 and 2024. Figures checked:
  - **Chain of security** (2006): "All premiums received by a syndicate are held in premiums trust funds, and are the first resource for paying policyholder claims". Members' Funds at Lloyd's are the second link. The Central Fund is the third, paid at the Council's discretion (2024).
  - **Capital uplift** (2024): member capital is the SCR "to ultimate" plus an uplift that "for 2024 was 35% (2023: 35%)".
  - **Combined ratio:**
    - 111.8% in 2005 and 83.1% in 2006 (2006 report);
    - 114.0% in 2017 (2019 report);
    - 88.1% in 2014, with 86.8% in 2013 (2014 report).

    The scope's "Lloyd's range" of about 83–114% rests on these. The full annual series for 2002–2025 is in the reports on disk, but hasn't been tabulated.
  - **Risk-adjusted rate change** (2014): −3.3% on renewal business. That year also saw a "surplus of industry capital".
- **Capital flows:**
  - Losses of £8.7bn over 1988–92; capacity fell 22% by 1993; corporate capital was admitted in 1994.
  - After the 2005 hurricanes, £1.2bn of new money came in and capacity rose 7% for 2006, against an expected 10–15% fall.
  - After the 2017–19 losses, the response was remediation and exits, not new capital.
  - These figures come from a delegated researcher's report on the annual reports and *Managing the Cycle*. They were checked by grep in the session.
- Lloyd's Capital Guidance 2026.
  - Member capital is set from the ultimate SCR plus an "economic uplift".
  - The SCR covers "the planned underwriting for the prospective year of account".
  - The model opens on "net nil basic own funds".
  - Quarterly corridor test: a member below 90% of its adjusted ECA must add capital, and one above 110% may release some.
  - Coming-into-Line takes place each June.
  - Underwriting restrictions may apply "until capital is lodged".
- Lloyd's Capital Briefing 2026 and Market Messages Q2 2026.
  - "Rate change validation identified that syndicates tend to understate both reductions in soft markets and increases in hard market".
  - "Modelled loss ratios have increased by less than pure RARC would indicate".
  - Their rate-change charts are labelled hypothetical or fictional, so they are not data.
- PMDR price-change monitoring (2011). Risk-adjusted rate change is the pure rate change left after adjusting for exposure, deductible and breadth of cover, shown with a worked +10% example.
- Market Bulletin Y2981 (capacity transfer, 2002).
- Long 1997 (PhD thesis, City University).
- Bain (Glasgow WP, c.1999).
  - Policyholders "have the implicit guarantee of the Lloyd's policy", so syndicates "are not subject to the discipline of counterparty credit risk assessment".
  - The flat Central Fund guarantee fed underpricing in 1970–90.
- HMRC Lloyd's Manual (LLM): in soft markets, premiums "fall short of a syndicate's capacity".
- Not reached:
  - a Lloyd's risk price index series;
  - capacity figures after 2007;
  - annual reports for 1997–2004.

## 4. Pricing practice

**Opinion:**
- The technical price is an experience and exposure rating blended by credibility, with loadings that include the cost of capital.
- Lloyd's requires a technical price that is independent of the cycle, and a benchmark price tied to the plan.
- At Lloyd's, pricing is led by underwriters, with actuaries in support.
  - Departures from the technical price are judgement, governed by authority limits, walk-away prices and writing less.
- Prices are updated by annual rebasing.

**Sources:**
- Lloyd's Minimum Standards MS3 (2021), *Principles for Doing Business* (2021), and Performance Management guidance (2024).
- IFoA GRIP 2007; IFoA response to the FRC; the IFoA demand-modelling working party (c.2008).
- PRA letters of 2018 and 2023 (two).
  - Updating is slow and optimistic.
  - The 2017 catastrophes had "limited impact on pricing".
- NAIC on price optimisation (2015); FCA PS21/5.
- On Owadally's mark-up:
  - The two-stage structure matches practice.
  - The elasticity-driven mark-up doesn't: it is a personal-lines technique.
  - There is no option to decline business.

## 5. Exposure management (an extension, not in the first build)

**Opinion:**
- Lloyd's manages exposure through line-size limits, aggregate limits, realistic disaster scenarios and probabilistic measures against capital.
- Reinsurance is the lever between gross and net exposure.
- Capacity by peril region is set annually in the approved plan.

**Sources:**
- Lloyd's MS6 (2021).
- Performance Management guidance 2020 (read in full) and 2024.
- CPG 2026 Catastrophe Risk; LCM forecast returns 2025.
- Realistic Disaster Scenario specifications for 2015 and 2026: 20 compulsory scenarios; gross at most 80%, and net at most 30%, of ECA plus profit.
- Market Bulletins Y3286, Y3539 and Y5147.
- Lloyd's non-nat-cat best practice (2024); PRA SS4/17 (superseded); LMA catastrophe modelling guidance (2013).
- Comparison with prior models:
  - Heinrich uses single-event VaR per region.
  - Olmez's premium-based exposure management adjusts price, which no source describes.
  - Neither has realistic disaster scenarios, net-of-reinsurance limits or line limits.

## 6. What regulators weigh

**Opinion, ranked by relevance to the scope's hypotheses:**
1. Profit in capital: highest.
2. The planning cycle: high. Regulators frame it as optimistic plans in soft markets, and the asymmetry on the hard side is absent from their texts.
3. Capital entry: medium.
4. The main hypothesis: background.

Regulators can't see or control prices or the position in the cycle. Reserving and delegated authority (about 45% of GWP) are regulator concerns the scope doesn't cover.

**Sources:**
- PRA speeches by Rule (2016–18); PRA priorities letters 2025 and 2026; PRA approach 2023; PRA–Lloyd's cooperation 2025.
  - "this risk increases as the underwriting cycle weakens" (PRA 2026, on underwriting profit assumed in capital).
- Lloyd's Market Oversight Plan 2026.
- Market Bulletin Y3085.
- EIOPA JWG 2011; ESRB 2015 and 2020; IAIS GIMAR 2025.
- Owadally et al. 2019, ESWA 123. Read in full.
  - Beyond a point, a higher mandated safety loading raises loss ratios and volatility.
  - Regulators "should monitor not just the capital held by insurers but also the level and dispersion of prices".
- On regulation becoming counterproductive, there is only theory:
  - Owadally 2019;
  - Heinrich, on homogeneous certified models lengthening the cycle;
  - Bain, historically.

  No regulator states a threshold.

## 7. Prior models of the cycle

**Opinion:**
- No prior model tests capital as the driver at Lloyd's.
- Owadally's models produce cycle-like loss ratios with no shocks, from cost-plus pricing plus customer affinity.
- Olmez's cycles come from catastrophe shocks decaying under experience pricing. It is uncalibrated, and its cycles are judged by eye.
- Zhou finds capital amplifies an AR(2) cycle rather than originating it.

**Sources:**
- Owadally, Zhou & Wright 2018, JASSS 21(4) 2. Read in full.
- Owadally et al., auto-insurance preprint (2015) and NAAJ 23(3) 2019. Both read in full.
- Zhou 2013, PhD thesis (City University). It calibrates to lag-1 autocorrelation of loss ratios, and finds capital "not the original source of cycle motion".
- Heinrich, Sabuco & Farmer. The code is public at github.com/INET-Complexity/isle (Python, no licence).
- Olmez et al. 2024, JASSS 27(2) 7. Read in full.
  - Two of its three citations for "catastrophes are the primary cause of cyclicality" don't support that claim; the third, Venezian, is unread.
  - Its "Fitzpatrick 2004" reference is a public-health paper.
  - Only the HADES framework is published, not the model.
- Pierson 2013, *Cycles in Casualty* (System Dynamics conference).
  - The severity of the cycle is set by the capital level and the "salience of the signals about capital adequacy".
  - A capital-reactive scope raises variability by 89%.
- Pang 2025: costlier recapitalisation lengthens both phases (theory).

## 8. How new each hypothesis is

- **Main hypothesis:** nearby forms exist (Zhou, Pierson, Pang, Browne et al.), but nothing tests it for Lloyd's.
- **Capital entry:** descriptive accounts and theory only.
  - Lloyd's 2018 after-storms report: easy capital "could potentially serve to dampen rate changes".
  - Long 1997, on Bermuda in 1993.
  - Pang 2025.
- **Planning cycle:**
  - The generic institutional-lag model was tested and rejected on data outside Lloyd's: Leng & Venezian 2003, *Underwriting Profits: Are the Data Consistent with "Rationally Priced" Insurance Cycles?*
  - Chung et al. 1993 can't discriminate between explanations.
  - The ceiling asymmetry, the timing of a loss against the planning round, and synchrony from a common timetable were not found anywhere.
  - Winter 1991, read as **abstract only**: a revenue-to-net-worth cap gives "a catastrophe process for price dynamics".
- **Profit in capital:** the mechanism is documented, and the reserving cycle has been shown, but the full chain is untested.
  - EIOPA 2024, *Non-life underwriting risk comparative study in internal models*: expected profit lowers the SCR and can make it negative. No drift was found over 2016–20.
  - The reserving cycle: GIRO working party 2003, *The Cycle Survival Kit*; Brown 1994 (Canada); Wang et al. 2011 (US).

## Still open

The questions are in issue #2. Two have partial answers above:
- the 35% uplift;
- the combined ratio range, with years in the range of 83.1% to 114.0%.
