# BuildBase self hosted pricing: what a self-hosted install costs, how per-installation licensing works, and when the $19 plan beats it

BuildBase self hosted pricing is not published. Self-hosting is priced per installation and arranged by talking to the company, and there is no free self-hosted tier. Since 1 November 2026 the hosted product has had a public price list: Free at $0 up to 10,000 monthly active users, and paid plans from $19 a month or $190 a year, each after a 7-day trial that does not ask for a card.

That gap between a published price list and a quote-only installation is the whole decision. Below is what the hosted plans include, what the self-hosted route actually requires in machines and process, and the cases where self-hosting is the wrong purchase for reasons that have nothing to do with money.

## Quick verdict

- Just want the lowest-cost start: **Free**, $0, 10,000 monthly active users, 50 workspaces, no card and no trial clock.
- Need up to 25,000 MAU and can pay monthly: **Launch**, $19 a month or $190 a year, which is ten months' worth of billing for twelve.
- Need the same software on your own servers: talk to sales first. Budget 2 vCPU and 2 GB RAM minimum, Docker Engine 20+ with Compose v2, a MongoDB and Redis you own, a public domain on ports 80/443, and accept that the installation checks in with BuildBase every five minutes. Air-gapped deployment is not offered.

👉 [Start on the Free plan and see the current plan picker](https://buildbase.app?via=cash20)

## All four BuildBase plans, verified against the live price list

The plan structure changed on 1 November 2026, when Free was added beneath Launch, Grow and Scale. These are the figures as last checked against the pricing page on 31 October 2026, with Free confirmed in the 1 November changelog.

| Plan | Price and billing | Monthly active users | Workspaces | Storage and team seats | Get started |
| --- | --- | --- | --- | --- | --- |
| Free | $0, no card, no trial period | 10,000 | 50 | 1 GB, 2 team seats | [Start on the Free plan](https://buildbase.app?via=cash20) |
| Launch | $19/mo, or $190/yr | 25,000 | 1,000 | 10 GB, 3 team seats | [Open the Launch plan signup](https://buildbase.app?via=cash20) |
| Grow | $49/mo | 100,000 | Not published | Not published | [See the Grow plan details](https://buildbase.app?via=cash20) |
| Scale | $99/mo | 500,000 | Not published | Not published | [See the Scale plan details](https://buildbase.app?via=cash20) |

Two rows say "Not published" because the plan cards give MAU and price for Grow and Scale and nothing else. Ask before you buy if storage or seat count is a constraint at that level; do not scale up from Launch's 10 GB and 3 seats and assume the ratio holds.

The overage rules differ between Free and the paid tiers. Free stops at its allowance and is never billed for usage past it, so a spike in traffic produces a wall rather than an invoice. On paid plans only three quotas bill past the allowance:

- Workflow runs: $0.25 per 1,000 on Launch, $0.15 on Grow, $0.10 on Scale.
- Web analytics events: $2 per 100,000 events.
- Storage: $0.10 per GB-month.

Every other allowance on a paid plan is a hard limit. You cannot exceed it at any price; the request fails instead.

Yearly billing is ten months for twelve across the paid plans. Launch at $190 a year saves $38 against twelve monthly payments of $19. The equivalent annual figures for Grow and Scale are not published, so there is no honest number to quote for those two.

## How self-hosted licensing actually works

There is no price list, no starting figure and no free tier. Self-hosting is priced per installation and arranged by talking to the company, and that price is not on sale anywhere on the site. Anyone quoting you a number for BuildBase self-hosting is making it up.

What you get for that negotiated price is your own Docker containers and your own database, running the same 20 modules as the hosted product, licensed according to your deployment rather than according to a public plan. The architecture splits into a central server the company runs and three pieces you run:

- **Tenant server** (yours): stores and processes your organisation's data, including users, emails, workflows and subscriptions, in your MongoDB.
- **Client app** (yours): the dashboard your team uses.
- **Auth portal** (yours): the login, signup and password-reset pages your end users see.

BuildBase keeps the central server, which handles organisation management, admin authentication through Google OAuth, installation licensing and ES256 signing keys. You never host that part, and you cannot run without it.

The setup sequence is short but gated. Once terms are agreed, you create the installation in the dashboard, deploy the compose file with the supplied environment template, and the installation checks in. Missing `INSTALLATION_ID` or `INSTALLATION_API_KEY` and the tenant server simply refuses to start and tells you which variable is absent. A wrong or regenerated key leaves your end users unaffected but disconnects the console from BuildBase, and the fix is to put the current key in `.env.selfhost` and restart. Keys are shown once, and an old key keeps working for up to 60 minutes while you update the file.

The check-in runs every five minutes. The central server signs your team into the console, manages your organisations, receives that status check-in and is told about plan changes. If BuildBase cannot be reached, your end users can still sign in and your app keeps working, and existing console sessions survive; only a fresh console sign-in has to wait. If the self-hosting plan lapses, end users are again unaffected, but opening the organisation in the console can be refused with a message to renew.

Hardware minimums are modest: Linux, Ubuntu 20.04 or later recommended, 2 GB RAM and 2 vCPU, on x86-64 or 64-bit ARM. Docker Engine 20+ and Docker Compose v2, MongoDB 7+ and Redis 7+ (both included in the quick start or bring your own), and a public IP or domain with ports 80 and 443 for production. A small VM covers the floor comfortably, which makes the server bill the least interesting line in the budget.

Two constraints decide more deals than the licence fee does. There is no air-gapped deployment on offer, and the installation phones home every five minutes by design. Defence, health and other regulated buyers who need an isolated network are out before pricing is discussed.

## The cost arithmetic, and the variable that is missing

The hosted side is easy to compute. Launch is $228 a year on monthly billing, $190 on annual billing, a saving of $38. Free is $0 with no card and no trial expiry, which makes it the cheapest possible entry to the product by a wide margin.

The self-hosted side has three components: the licence, the infrastructure and the labour. Infrastructure you can estimate from the published minimums: one 2 vCPU / 2 GB instance, a domain, TLS, backups, and optionally a managed MongoDB if you do not want to operate your own. Labour is the ongoing cost of patching, monitoring, key rotation and the upgrade path, plus the fact that you own backups and security for the tenant server, the client app and the auth portal.

The licence is the missing variable, and it is missing on purpose. No public figure exists. That means no honest total-cost comparison can be produced, and any article that hands you one has invented the largest line item. The useful move is to get the quote first, then compare it against the hosted plan whose MAU band you actually sit in.

## Who should self-host, and who should not

Self-host BuildBase if your data has to sit in your own MongoDB under your own backups and access controls, you already run Docker and Compose in production, you have someone who owns patching and monitoring, and you do not need an isolated network.

Do not self-host if any of these is true:

- **Your backend is not JavaScript.** The SDK is TypeScript and JavaScript only. Vue, Svelte, React Native and native mobile are not supported. A Django, Go or .NET API, or a native app, cannot adopt this product.
- **You need air-gapped operation.** Not offered, and the installation is designed to check in.
- **You are self-hosting to save money.** You will pay a negotiated licence plus infrastructure plus hours, against a hosted Launch plan at $19 a month. The hosted plan wins on cost at small scale almost every time.

That first point eliminates more readers than price does. If your stack is TypeScript on the web, the constraint does not bite and the rest of the evaluation is about plans and quotas.

👉 [Check which BuildBase plan fits your MAU count](https://buildbase.app?via=cash20)

One more thing worth knowing before you assume "self-hosted" means "open source": the SDK is MIT-licensed, but the platform itself is proprietary whether you run it hosted or on your own hardware. If your reason for self-hosting is a licence nobody can revoke, this is not that product.

## BuildBase vs FusionAuth on the self-hosting question

FusionAuth is the obvious comparison because it also sells a self-hosted edition, and its shape is different in ways that matter more than price.

|  | BuildBase | FusionAuth |
| --- | --- | --- |
| Free self-hosted tier | None; per installation, by negotiation | Community, free, self-hosted, no user cap published |
| Published entry price | Free hosted; paid plans from $19/mo | Starter from $162/mo, billed annually; Essentials and Enterprise listed as starting at $2,970/mo |
| Licence | MIT SDK, proprietary platform | FusionAuth Customer License Agreement v2, dated 4 May 2026; free tier bound by downloading |
| Notable licence terms | — | No modification or derivative works, no service-bureau use, no competing product |
| SAML single sign-on | Enterprise plan, through your own WorkOS account | General SAML v2 in the free tier; IdP-initiated from Starter |
| Directory sync (SCIM) | Enterprise plan, through your own WorkOS account | Enterprise plan |
| SDK languages | TypeScript and JavaScript only | Client libraries for Go, Java, .NET Core, PHP, Python, Ruby, TypeScript; Android and iOS SDKs |
| Air-gapped deployment | Not offered | Air-gapped licence by arrangement |

The FusionAuth licence deserves a minute because the free tier is often described as open source and is not. Version 2 of the Customer License Agreement, dated 4 May 2026, binds free-tier licensees by the act of downloading, prohibits modification and derivative works, prohibits service-bureau and time-sharing use, and at section 3(g) prohibits using the software to build a competing product. It also carries an "AS IS" disclaimer with no warranty. None of that makes it a bad buy; it makes "free" a different promise from "open".

Three situations point at FusionAuth clearly. A non-JavaScript backend, because it publishes client libraries for seven languages plus mobile SDKs. An air-gapped requirement, because it sells a licence for that and BuildBase does not. A zero-licence-fee self-hosted start, because Community has no published user cap and BuildBase has no free self-hosted tier at all.

BuildBase's counterweight is scope. The 20 modules include billing, email and workflows, so plans, subscription state, entitlements, usage counters, invoices and dunning come from the same records as the signed-in user. FusionAuth does not do any of that; you build or buy it separately. If the workspace that signs in is also the record that gets billed, the bundle removes a mapping you would otherwise maintain for the life of the product.

For a genuinely open-source reference point: SuperTokens self-hosts free at any user count, prices its hosted cloud at $0.02 per MAU with 5,000 free, and charges for MFA, account linking and multi-tenancy as add-ons from $100 a month, including on self-hosted deployments. Different product, different licence posture, useful as a sanity check on what "free self-hosting" usually means in practice.

## FAQ

**Is there a free BuildBase self-hosted tier?**
No. Self-hosting is priced per installation and arranged by talking to the company. The free tier is the hosted Free plan at $0 with 10,000 MAU.

**How much does BuildBase self-hosting cost?**
There is no published figure. The price depends on your installation and is agreed in a sales conversation. Treat any specific number you see elsewhere as unverified.

**Can a self-hosted installation run fully offline?**
No. The installation checks in with the BuildBase dashboard every five minutes, and air-gapped deployment is not offered. Your end users keep working through an outage, but the console needs BuildBase for a fresh sign-in.

**Will the Free plan ever bill me for going over?**
No. Free stops at its allowances. Overage billing applies only to workflow runs, web analytics events and storage on paid plans.

**How does annual billing work?**
Ten months for twelve. Launch is $190 a year against $228 on monthly billing. Annual prices for Grow and Scale are not published.

**How many workspaces, storage and seats do Grow and Scale include?**
Not published. The plan cards show MAU and price only for those two tiers, so confirm the rest with sales before committing.

## Before you decide

Match the plan to your MAU band first, because that is the only number that changes the price. Under 10,000 MAU and not yet sure: Free, no card, no expiry, and it stops rather than bills. Between 10,000 and 25,000: Launch, and take the $190 annual price if you expect to stay there twelve months, since it saves $38 and the 7-day trial needs no card either way. At 100,000 or 500,000: Grow or Scale, but ask for the storage and seat figures in writing.

If you must run it yourself, get the installation quote before you size the server, confirm the five-minute check-in is acceptable to whoever signs off your security review, and rule out air-gapped requirements early rather than late.

Two checks at checkout: whether the three metered quotas on your chosen paid plan sit inside your expected usage, and whether annual billing locks you into a tier you might outgrow. Both are cheaper to answer now than to migrate later.

👉 [Compare the BuildBase plans and start on Free](https://buildbase.app?via=cash20)
