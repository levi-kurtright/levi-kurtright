# Levi Kurtright

**Enterprise technology director and hands-on AI builder**

I help executives decide where to invest, build working prototypes with their teams and lead delivery through launch. I’ve worked in enterprise technology since 2007 and consulting since 2014, delivering more than **$95M in enterprise work**.

[Portfolio](https://levi-kurtright.github.io/) · [Client work](https://levi-kurtright.github.io/#work) · [AI Lab](https://levi-kurtright.github.io/ai-lab/) · [LinkedIn](https://www.linkedin.com/in/levikurtright/)

## Selected client work

- **Production AI.** I built a 24/7 aviation support agent that checks coverage against live records and routes exceptions to specialists. Routine wait times fell [from minutes to seconds](https://levi-kurtright.github.io/#aviation).
- **Technology investment.** In four weeks I built a prototype that reproduced a manufacturer’s pricing rules with its own data. It helped executives [select a platform for a $2.8M program](https://levi-kurtright.github.io/#platform).
- **Enterprise architecture.** I led solution architecture for a sales platform serving about 9,000 sellers. Contract validation time [fell by more than 83%](https://levi-kurtright.github.io/#contracts), from 30 minutes to under five.
- **Delivery leadership.** I owned staffing, budget and delivery for a $27M program across seven workstreams. I also wrote AI delivery playbooks and trained approximately 40 architects through a separate development program.

## AI Lab · Agents for commerce and billing

**When should a sales agent talk a customer out of an upgrade?** I built [Summit Office Supply](https://levi-kurtright.github.io/ai-lab/), a fictional distributor, to put that question to a working system. At 9,466 pages, the estimated bill is $102.59 including overages. The upgrade costs $199. [Change the volume](https://levi-kurtright.github.io/ai-lab/#handoff) and watch the recommendation change.

I connected ElevenLabs voice agents, a Shopify storefront and a remote Model Context Protocol (MCP) server to a TypeScript service on Cloudflare Workers. The business systems calculate prices, record approvals and issue invoices. The agents explain the options.

| Decision | How I built it |
| --- | --- |
| [Who can commit to a purchase?](https://levi-kurtright.github.io/ai-lab/#mcp) | An AI buyer can browse, price, request and track a quote. Salesforce Revenue Cloud routes exceptions to a manager. The dealer accepts the offer. |
| [Who can issue a credit?](https://levi-kurtright.github.io/ai-lab/#invoice-credit) | Riley previews the balance and asks for consent. The service checks previous credits, enforces a $100 limit per invoice and recognizes repeat requests. |
| [What does one AI question cost?](https://levi-kurtright.github.io/ai-lab/#usage) | I built Summit Assist with Claude. Apex sends negotiated terms to Metronome. The Worker meters input and output separately. Stripe bills the dealer. |
| [What happens when a payment fails?](https://levi-kurtright.github.io/ai-lab/#controls) | Stripe events drive Salesforce follow-up. A paid invoice triggers a check for other failed payments before the case closes. |

I also built [Dana, an AI test buyer](https://levi-kurtright.github.io/ai-lab/#dana), to put Quinn through a sales conversation. I compare what the agent says with the transaction records. [All 18 automated voice tests passed](https://levi-kurtright.github.io/ai-lab/#quality) with simulated billing writes before I added Revenue Cloud. [See how I fixed and tested a handoff loop](https://levi-kurtright.github.io/ai-lab/#routing).

[Explore four architecture diagrams](https://levi-kurtright.github.io/ai-lab/#architecture) · [Read the illustrated build guide](https://levi-kurtright.github.io/ai-lab/commerce-and-billing.pdf) · [Request a live demo](mailto:levi.michael@gmail.com?subject=Summit%20Office%20Supply%20demo)

This independent sandbox uses synthetic dealer data. The interactive examples run in your browser. Source code is private and available on request.
