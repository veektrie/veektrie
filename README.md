# Victory Adugbo

**GTM Engineer at Strata. I run outbound campaigns that turn buying signals into qualified pipeline for B2B SaaS, fintech and cross-border payments teams.**

Most GTM work is outbound, and outbound is a commercial system before it is a creative one. Someone has to decide which accounts are worth money, prove the data before it reaches a sending tool, keep domains and inboxes healthy enough to land, write first lines that survive a fact check, wire replies into the CRM, and kill the variants that do not pay. That is the work I do, end to end, and I measure it the way a commercial team should: positive reply rate, qualified meetings booked, cost per qualified account, and pipeline created.

Based in Lagos, Nigeria, working with teams selling into global markets.

## Flagship build: GEO, the Strata Engine

[GEO](https://github.com/veektrie/GEO) is the largest system I have built at Strata: a multi-tenant AI content production and deployment engine with a Python core and a Next.js dashboard. Research pipeline, knowledge graph in PostgreSQL with pgvector, brief generation from graph centrality, an editorial gate, CMS adapters for WordPress, Webflow, Sanity and TinaCMS, Google Search Console self-healing loops, and a credit billing ledger. 31 API routes, 83 test functions, documented module by module.

It is a content authority engine, not an outbound system, and I do not claim otherwise. It is pinned first because it proves the engineering depth behind the commercial work: when a pipeline problem needs a system, I build the system. The outbound proof sits beside it in the smaller repos below.

## The campaign operating system

How a campaign runs when I own it:

1. **Start at the commercial claim.** What pipeline outcome, from which accounts, at what acceptable cost per qualified account. If that sentence is not clear, no list gets built.
2. **Data before copy.** A verified list with a real signal beats clever writing aimed at the wrong accounts. Unverified pattern guesses do not get written; if the waterfall cannot prove a field, the field stays empty.
3. **Infrastructure before volume.** Domains authenticated, inboxes warmed, bounce and complaint thresholds set, reply handling staffed. Volume on weak infrastructure is how domains die.
4. **Fail closed.** Missing fields, unverified emails and unmatched domains stop the record instead of guessing. A held lead is cheaper than a wrong-person send.
5. **One system of record.** HubSpot holds the truth, Smartlead and Instantly hold the activity, attribution connects the two, GA4 and Microsoft Clarity cover the web side.
6. **Write the result down.** Every experiment, routing rule and waterfall decision gets documented so the next operator can run it without archaeology.

## Proof artefacts

Small labelled builds that show the logic in isolation, all on dummy data, none of it client work. Tested Python, 201 tests across the five smaller repos:

- **[GEO, the Strata Engine](https://github.com/veektrie/GEO)**: the flagship build above.
- **[signal-to-sequencer-gate](https://github.com/veektrie/signal-to-sequencer-gate)**: eight checks between a buying signal and a sequencer enrolment, fail closed. 30 tests, dummy data.
- **[outbound-draft-validator](https://github.com/veektrie/outbound-draft-validator)**: blocks agent-written drafts that invent signals, numbers, verified emails or prices, by checking every claim against the source row. 50 tests, dummy data.
- **[clay-enrichment-waterfall-helper](https://github.com/veektrie/clay-enrichment-waterfall-helper)**: provider order, verified-only writes, held pattern guesses and a cost log. 20 tests, dummy data.
- **[hubspot-revops-field-map](https://github.com/veektrie/hubspot-revops-field-map)**: lifecycle, scoring and routing fields as a tested spec. 49 tests, dummy data.
- **[inbound-routing-table](https://github.com/veektrie/inbound-routing-table)**: segment and region territory routing with SLA clocks, existing-owner precedence, and fail-closed handling for personal domains and duplicates. 52 tests, dummy data.

Each repo says dummy on the label where the data is dummy, because honest proof beats inflated proof.

## Stack

| Layer | Tools |
| --- | --- |
| Data and enrichment | Clay, Apollo, LinkedIn Sales Navigator |
| Sending and infrastructure | Smartlead, Instantly, SPF, DKIM, DMARC |
| CRM and RevOps | HubSpot |
| Automation | n8n, Zapier, REST APIs |
| Code | Python, JavaScript |
| Analytics | GA4, Microsoft Clarity |

Clay for two years, HubSpot for four. Python and JavaScript are not decoration: validation, routing, enrichment QA, reply classification and reporting are code in my systems, not manual checks.

## Selected writing

LinkedIn articles on how I run outbound:

- [The Stack Behind the System](https://www.linkedin.com/pulse/stack-behind-system-clay-apollo-n8n-ai-native-setup-victory-adugbo-mdhie)
- [How I'd Run a Live Cold Email Campaign](https://www.linkedin.com/pulse/how-id-run-live-cold-email-campaign-guide-breaking-gtm-victory-adugbo-aumse)
- [Signals In, Pipeline Out](https://www.linkedin.com/pulse/signals-pipeline-out-my-approach-building-target-account-adugbo-jiuae)

Systems around outbound, written as tested templates on labelled dummy proof:

- [Inbound lead routing: owner, clock and fallback](https://www.linkedin.com/pulse/owner-clock-fallback-how-id-test-inbound-lead-routing-victory-adugbo-uazfc/)
- [HubSpot and Salesforce field mapping: same record, two CRMs](https://www.linkedin.com/pulse/same-record-two-crms-hubspot-salesforce-field-mapping-victory-adugbo-4369c/)
- [GTM data pipelines: refresh, log, fail loudly](https://www.linkedin.com/pulse/refresh-log-fail-loudly-how-id-test-gtm-data-pipeline-victory-adugbo-4opuc/)
- [PLG signals: defining product qualified leads](https://www.linkedin.com/pulse/sign-up-signal-how-id-define-product-qualified-leads-plg-adugbo-tyknc/)
- [Closed-won handoff from sales to customer success](https://www.linkedin.com/pulse/closed-won-handoff-sales-customer-success-template-id-victory-adugbo-wupsc/)

Sole-authored pieces on stablecoins and payments infrastructure:

- [TechCabal, September 2025: Stablecoins without dollarisation: Adopting the US GENIUS Act for Africa](https://techcabal.com/2025/09/05/stablecoins-in-africa-us-genius-act/)
- [Vanguard, July 2025: Digital dollars gaining ground as stablecoins reshape global finance](https://www.vanguardngr.com/2025/07/digital-dollars-gaining-ground-as-stablecoins-reshape-global-finance-challenge-central-banks/)

Featured in coverage of speaking and mentoring work:

- [THISDAY, August 2025: Mantle Developer Meetup](https://www.thisdaylive.com/2025/08/02/mantle-developer-meetup-spurs-momentum-for-nigerias-web3-ecosystem/)
- [Vanguard, July 2025: Stellar West Africa Conference](https://www.vanguardngr.com/2025/07/nigeria-sets-pace-for-african-web3-adoption-as-stellar-west-africa-conference-rings-bell/)
- [Independent Nigeria, August 2025: Web3 Lagos Conference](https://independent.ng/one-dollar-many-chains-lagos-pushes-africas-cross-border-money-beyond-bridges/)
- [THISDAY, October 2025: SAIL Innovation Lab blockchain programme](https://www.thisdaylive.com/2025/10/17/sail-innovation-labs-blockchain-program-empowers-youth-bridges-global-tech-hiring-gap/)

## Speaking

Stellar West Africa, Mantle Meetup, and a Web3 Lagos keynote, on growth, payments and building in public markets. That Web3 chapter is background now; the current practice is B2B SaaS and fintech GTM engineering.

## Background

GTM Engineer at Strata since January 2026. Before that: Orokii (February 2023 to September 2024), Cohorte (May 2024 to March 2025), OneDosh (June to August 2025), consulting for Gado Wallet (September to December 2025), and advisory work with AudaCity from September 2025. The through line is commercial growth systems: outbound, payments and B2B revenue, built as systems with owners, metrics and failure handling.

Earlier repos on this profile are learning projects from 2022 onward, mostly JavaScript. They stay up because the path matters, but the pinned work above is the current practice.

## Contact

Strata: aeostrata.com
