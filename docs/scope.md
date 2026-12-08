# Scope

**Status: agreed by the owner on 2026-12-08 as a first version, expected to be revisited.**

## Purpose

To test, with an agent-based model of the Lloyd's market, whether the supply of and demand for capital drive the underwriting cycle, and which levers on that capital shape it. The cycle is measured by risk-adjusted rate change and the combined ratio.

## What a hypothesis means here

- The model is a **substrate**, plus a set of **hypotheses** tested on it.
  - The substrate is the mechanical operations each type of agent can perform, such as pricing. It is assumed, not tested.
  - In time, agents of one type may have heterogeneous parameters or traits.
- **The model is built with one hypothesis in mind for each set of changes.** The hypotheses are taken in order, and fidelity grows only once a hypothesis is confirmed. Each build adds only the mechanics its hypothesis needs.
  - Building a high-fidelity model before the basic hypotheses are confirmed is the trap this project exists to avoid.
- A build either **confirms** its hypothesis or **cannot confirm** it.
  - It **confirms** when the hypothesis's required phenomena emerge from the substrate run faithfully.
  - A hypothesis is never confirmed by switching a mechanism off. That would mean the phenomena are built into how the system works.
  - It **cannot confirm** when the phenomena don't emerge. That says the model can't confirm the hypothesis. It does not refute the hypothesis about Lloyd's.
- **A required phenomenon is one a hypothesis needs.** Anything else the model shows is observed and reported, not chased.
- **When a required phenomenon doesn't appear, that is a finding.** Adding a mechanism to produce it is a change of scope, and the owner's to make.
- **The project is complete when each hypothesis has been confirmed or found unconfirmable.** Under the order above, a later hypothesis is taken up only when the one before it is confirmed.

## The substrate

- **Losses come from outside the market:** attritional claims plus catastrophes.
- **Capital is defined in three parts, for each syndicate:**
  - **Premium**, which pays claims and expenses. Paying claims from it is normal business, not erosion.
  - **Member capital**, a stock. Only the underwriting result (including reserves that later prove too low), and capital entering, leaving or being released, change it. A negative result is erosion.
  - **Required capital**, set by the business the syndicate plans to write. Planned business must keep required capital within member capital.
- **Demand for capital** is the cover demanded at the going price, times the capital each unit of cover requires.
  - In total, demand for cover barely responds to price.
  - For any one syndicate, it responds a lot.
  - It rises after a catastrophe.
  - A market is hard when the capital needed to write the cover demanded, at the technical price, exceeds the member capital available.
- **Pricing is a mechanical operation, cycle-neutral at first:** actuarial pricing from experience.
- **Risks are homogeneous at first**, so the change in rate per unit of exposure is the risk-adjusted rate change.

Syndication, exposure management, a competitive layer of underwriting judgement on top of the actuarial price, and the allocation of capacity within and across lines are **extensions**. Each may enter later, as part of the substrate or as a hypothesis of its own.

## Hypotheses, in order

Each hypothesis is listed with what its build adds to the substrate and the phenomena that must emerge to confirm it.

**1. Main hypothesis: capital drives the cycle.**
- **Claim:** capital dynamics alone, with cycle-neutral pricing, produce runs of risk-adjusted rate change that persist and then reverse, with the combined ratio moving with them.
- **The build adds:** losses, the three parts of capital, the limit that required capital puts on what each syndicate writes, demand for cover, and cycle-neutral pricing.
- **Required phenomena:**
  - rate change that persists, then reverses;
  - the combined ratio within Lloyd's range, moving with the rate cycle;
  - capacity moving opposite to price.

**2. Capital entry and turning points.**
- **Claim:** a large loss turns the market only if it is large relative to the capital able to enter before the next planning round. The faster capital enters, the shorter and weaker the hard phases, and the more often a loss fails to turn the market.
- **The build adds:** capital entering and leaving, at a speed set by frictions.
- **Required phenomena:**
  - price up and quantity down after a large loss;
  - some large losses that fail to turn the market;
  - capital returning at varying speeds.

**3. The planning cycle.**
- **Claim:** syndicates plan in advance, on rating assumptions up to 18 months old, and the plan is a ceiling on what they write. So the market softens faster than it hardens, hard phases after a loss last longer, and a loss's effect depends on when it lands relative to the planning round.
- **The build adds:** an annual plan, set in advance on the rating environment of its time, acting as a ceiling on what each syndicate writes.
- **Required phenomena:**
  - syndicates writing below the ceiling in soft markets;
  - hard phases shorter than soft ones;
  - the effect of a large loss depending on when it lands relative to the planning round.

**4. Profit assumed in capital.** This needs the plan from hypothesis 3.
- **Claim:** crediting planned profit in required capital lets that requirement fall as rates soften. That keeps capacity in the market and prolongs the soft phase.
- **The build adds:** planned profit credited in required capital.
- **Required phenomena:**
  - required capital falling while rates soften;
  - capacity staying in the market while rates are below the technical price.

The order of hypotheses 2 and 3 can be swapped.

## Out of scope

- **Risky debt and the Central Fund.** Default risk at Lloyd's is low and shared across the market, so the demand for capital comes from writing cover, not from policyholders' demand for safety.
- **Year-of-account accounting and the mechanics of plan approval.** These are implementation detail. The plan matters only as the ceiling in hypothesis 3.

## Prior work (pointers)

Sources were read in parts, with the passages relied on checked against the text, unless marked otherwise.

- **Cycle explanations and evidence:**
  - Feldblum, *Underwriting cycles and business strategies* (CAS).
  - Weiss 2007, *Underwriting Cycles: A Synthesis and Further Directions*.
  - Doherty & Garven, *Insurance Cycles: Interest Rates and the Capacity Constraint Model*. Autocorrelated prices are predicted by most explanations, so they don't tell the explanations apart.
  - Boyer & Jacquier 2012, *Are Underwriting Cycles Real and Forecastable?*, JRI 79(4).
  - Boyer 2013, *Underwriting Apophenia and Cryptids*.
  - Venezian 1985 and Brockett & Witt 1982, on pricing from experience producing autocorrelation. **Not read**; cited via Doherty & Garven and Weiss.
- **Capital and capacity:**
  - Cummins & Danzon 1997, JFI 6.
  - Gron & Lucas 1998.
  - Froot & O'Connell 1999, in *The Financing of Catastrophe Risk* (NBER).
  - Winter 1991. **Abstract only.**
- **Agent-based and system models of the cycle:**
  - Owadally, Zhou & Wright 2018, JASSS 21(4) 2.
  - Zhou 2013 (PhD thesis, City University).
  - Heinrich, Sabuco & Farmer, *A simulation of the insurance industry: the problem of risk model homogeneity* (arXiv 1907.05954).
  - Olmez et al., *Exploring the Dynamics of the Specialty Insurance Market … A Lloyd's of London Case Study*, JASSS 27(2) 7.
  - Pierson 2013, *Cycles in Casualty* (System Dynamics).
- **Planning and institutional lags:** Leng & Venezian 2003, *Underwriting Profits: Are the Data Consistent with "Rationally Priced" Insurance Cycles?*
- **Reserving and the cycle:**
  - GIRO working party 2003, *The Cycle Survival Kit*.
  - EIOPA 2024, *Non-life underwriting risk comparative study in internal models*.
- **Lloyd's:**
  - Annual Reports 2005, 2006, 2009, 2014, 2019 and 2024. These cover the chain of security; the 2014 report gives a risk-adjusted rate change of −3.3%.
  - *Managing the Cycle* 2006.
  - PMDR price-change monitoring 2011, for the definition of risk-adjusted rate change.
  - Capital Guidance 2026, covering the ultimate SCR, the economic uplift and the quarterly corridor test.
  - Capital Briefing 2026 and Market Messages Q2 2026. Plans under-call rate change in both directions. The rate-change charts in these are labelled hypothetical, so they are not data.
- **Regulators:**
  - PRA speeches by Rule, 2016 to 2018.
  - PRA priorities letters, 2025 and 2026.
  - HMRC Lloyd's Manual (LLM).

The research texts behind these pointers are not yet in the repo. Committing the research is tracked in the repo's issues.
