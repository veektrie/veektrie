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

Small labelled builds that show the logic in isolation, all on dummy data, none of it client work:

- **[GEO, the Strata Engine](https://github.com/veektrie/GEO)**: the flagship build above.
- **Signal to sequencer gate**: eight checks between a buying signal and a sequencer enrolment, fail closed.
- **HubSpot RevOps field map**: lifecycle, scoring and routing fields as a tested spec.
- **Outbound draft validator**: blocks agent-written drafts that invent signals, numbers, verified emails or prices, by checking every claim against the source row.
- **Clay enrichment waterfall helper**: provider order, verified-only writes, held pattern guesses and a cost log.
- **Inbound routing table**: segment and region territory routing with SLA clocks, existing-owner precedence, and fail-closed handling for personal domains and duplicates.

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

Also sole-authored pieces in Vanguard and TechCabal on fintech, payments and growth.

## Speaking

Stellar West Africa, Mantle Meetup, and a Web3 Lagos keynote, on growth, payments and building in public markets. That Web3 chapter is background now; the current practice is B2B SaaS and fintech GTM engineering.

## Background

GTM Engineer at Strata since January 2026. Before that: Orokii (February 2023 to September 2024), Cohorte (May 2024 to March 2025), OneDosh (June to August 2025), consulting for Gado Wallet (September to December 2025), and advisory work with AudaCity from September 2025. The through line is commercial growth systems: outbound, payments and B2B revenue, built as systems with owners, metrics and failure handling.

Earlier repos on this profile are learning projects from 2022 onward, mostly JavaScript. They stay up because the path matters, but the pinned work above is the current practice.

## Contact

Strata: aeostrata.com
