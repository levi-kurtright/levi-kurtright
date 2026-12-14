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

What should a sales agent be allowed to do with a customer’s money? I built **Summit Office Supply**, a fictional distributor, to test that question in a sandbox. The agents handle conversations. Business systems calculate the prices and enforce approval rules.

| Inside the build | What you can explore |
| --- | --- |
| [Quinn, Riley and Dana](https://levi-kurtright.github.io/ai-lab/#agents) | Quinn quotes orders. Riley resolves billing questions. Dana plays the buyer so I can test how the agents handle a new order or discount request. |
| [System architecture](https://levi-kurtright.github.io/ai-lab/#architecture) | Follow the TypeScript service on Cloudflare Workers from an ElevenLabs voice call or MCP request through Salesforce Revenue Cloud and Stripe. |
| [Purchasing with MCP](https://levi-kurtright.github.io/ai-lab/#mcp) | A buyer’s agent can research, price, request and track a quote. Only the dealer can accept it. |
| [AI usage billing](https://levi-kurtright.github.io/ai-lab/#usage) | My Apex integration sends negotiated rates to Metronome. The Worker sends Claude token usage separately. Stripe bills the dealer. |
| [Testing and controls](https://levi-kurtright.github.io/ai-lab/#quality) | All 18 automated voice tests passed with simulated billing writes before I added Revenue Cloud. I check actual billing records separately in Stripe test mode. |

[Try the pricing demo](https://levi-kurtright.github.io/ai-lab/#pricing) · [Read the illustrated build guide](https://levi-kurtright.github.io/ai-lab/commerce-and-billing.pdf) · [Request a live demo](mailto:levi.michael@gmail.com?subject=Summit%20Office%20Supply%20demo)

The project uses synthetic dealer data. Source code is private and available on request.
