# Levi Kurtright

**Enterprise technology director and hands-on AI builder**

I help executives decide where to invest, build working prototypes with their teams and lead delivery through launch. I’ve worked in enterprise technology since 2007 and consulting since 2014, delivering more than **$95M in enterprise work**.

[Portfolio](https://www.levikurtright.com/) · [Client work](https://www.levikurtright.com/work/) · [AI Lab](https://www.levikurtright.com/ai-lab/) · [Demos](https://www.levikurtright.com/demos/) · [About](https://www.levikurtright.com/about/) · [Contact](https://www.levikurtright.com/contact/) · [LinkedIn](https://www.linkedin.com/in/levikurtright/)

## Selected client work

- **Production AI.** I built a 24/7 aviation support agent that checks coverage against live records and routes exceptions to specialists. Routine wait times fell [from minutes to seconds](https://www.levikurtright.com/work/aviation/).
- **Technology investment.** In four weeks I built a prototype that reproduced a manufacturer’s pricing rules with its own data. It helped executives [select a platform for a $2.8M program](https://www.levikurtright.com/work/platform/).
- **Enterprise architecture.** I led solution architecture for a sales platform serving about 9,000 sellers. Contract validation time [fell by more than 83%](https://www.levikurtright.com/work/contracts/), from 30 minutes to under five.
- **Delivery leadership.** I owned staffing, budget and delivery for a $27M program across seven workstreams. I also wrote AI delivery playbooks and trained approximately 40 architects through a separate development program.

## AI Lab · Agents for commerce and billing

**When should a sales agent talk a customer out of an upgrade?** I built [Summit Office Supply](https://www.levikurtright.com/ai-lab/), a fictional distributor, to put that question to a working system. At 9,466 pages, the estimated bill is $102.59 including overages. The upgrade costs $199. [Change the volume](https://www.levikurtright.com/demos/#handoff) and watch the recommendation change.

I connected [ElevenLabs voice agents](https://www.levikurtright.com/ai-lab/voice-agents/), a Shopify storefront and a remote Model Context Protocol (MCP) server to a TypeScript service on Cloudflare Workers. The business systems calculate prices, record approvals and issue invoices. The agents explain the options.

| Decision | How I built it |
| --- | --- |
| [Who can commit to a purchase?](https://www.levikurtright.com/ai-lab/commerce/#mcp) | An AI buyer can browse, price, request and track a quote. Salesforce Revenue Cloud routes exceptions to a manager. The dealer accepts the offer. |
| [Who can issue a credit?](https://www.levikurtright.com/demos/#invoice-credit) | Riley previews the balance and asks for consent. The service checks previous credits, enforces a $100 limit per invoice and recognizes repeat requests. |
| [What does one AI question cost?](https://www.levikurtright.com/ai-lab/monetization/#usage) | I built Summit Assist with Claude. Apex sends negotiated terms to Metronome. The Worker meters input and output separately. Stripe bills the dealer. |
| [What happens when a payment fails?](https://www.levikurtright.com/ai-lab/governance/#controls) | Stripe events drive Salesforce follow-up. A paid invoice triggers a check for other failed payments before the case closes. |

I built [Dana, an independent buyer advisor](https://www.levikurtright.com/ai-lab/voice-agents/#dana), to compare supplier offers, flag missing fees and protect the buyer’s budget. I moved 11 specialized tasks into ElevenLabs procedures and kept permission checks in each agent’s main instructions. [All 18 automated voice tests passed](https://www.levikurtright.com/ai-lab/governance/#quality) with simulated billing writes before I added Revenue Cloud. [See how I tested a plan comparison followed by a billing question](https://www.levikurtright.com/ai-lab/governance/#routing).

[Explore four architecture diagrams](https://www.levikurtright.com/ai-lab/architecture/) · [Read the illustrated build guide](https://www.levikurtright.com/ai-lab/commerce-and-billing.pdf) · [Request a live demo](mailto:levi.michael@gmail.com?subject=Summit%20Office%20Supply%20demo)

This independent sandbox uses synthetic dealer data. The [seven interactive demos](https://www.levikurtright.com/demos/) include four read-only checks with Salesforce Revenue Cloud, Stripe and Metronome. Walk through an [MCP quote request](https://www.levikurtright.com/demos/#purchasing), [payment recovery](https://www.levikurtright.com/demos/#recovery) or [agent evaluation](https://www.levikurtright.com/demos/#testing) using local simulations. Source code is private and available on request.
