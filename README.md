# Is bolt.new legit? Who owns it, what Pro's $25 actually buys, whether your code stays private, and why its reviews split so hard (full plan comparison)

Yes. bolt.new is a real product from StackBlitz, Inc., a San Francisco company with a public terms of service, a help centre, a pricing page, and a $105.5 million Series B raised in January 2025. The builder has been live since October 2024, and its pricing page names Accenture, Shopify and Google among customers. That last item is a company claim rather than an audited fact, but the company, the contracts and the billing entity all exist and can be checked.

Whether it is safe for your work is a separate question, and three defaults decide most of it:

- **Published sites are public unless you pay.** On Free, every published site can be viewed by anyone and indexed by search engines. Projects can be private on any plan, but the published site on a Free account cannot be. Private sharing is a Pro feature, and a site on a custom domain can only be published publicly.
- **Model training is on by default.** Since 7 October 2026, individual accounts outside the EU, UK and Switzerland have prompts, code and project files used to train StackBlitz models and licensed as de-identified datasets to third parties, including for payment, unless you switch it off in settings. Teams and Enterprise workspaces are excluded.
- **Payments do not come back.** The terms make subscription fees and metered AI usage non-refundable except where the law requires otherwise. Annual billing is paid up front.

The rest of this page covers the four plans, what a build really costs in tokens, the settings worth changing before you paste anything confidential into the chat box, and where a 2.0 Trustpilot score and a 4.3 G2 score come from for the same product.

> **Quick pick:** if you plan to ship something real, take **Pro at $25/month, or $18/month billed annually ($216/year)**. It removes the daily token cap, adds private sharing and a custom domain, strips Bolt branding, and unlocks the Max agent. Free is a test drive with a 300K daily token ceiling. 👉 [See Pro pricing and start a build](https://bolt.cello.so/1jCAVtlxjfe)

## All four plans, compared

Prices below are as listed on Bolt's official pricing page, read in late October and mid-November 2026.

| Plan | Price and billing | What you get | Best for | Start |
| --- | --- | --- | --- | --- |
| **Free** | $0, no card | 1M tokens/month with a 300K daily cap, 333K web requests, 10MB uploads, Standard agent only, Bolt branding on published sites, no custom domain, no token rollover | One small build to see how the agent behaves | [See plan](https://bolt.cello.so/1jCAVtlxjfe) |
| **Pro** | $25/month monthly; $18/month annual ($216/year) | From 10M tokens/month with rollover, no daily cap, 1M web requests, 100MB uploads, custom domain, branding removed, private sharing, Max agent, connectors and MCPs, SEO boost, choice of database provider, unlimited collaborators | Most people who are actually shipping | [See plan](https://bolt.cello.so/1jCAVtlxjfe) |
| **Teams** | $30 per member/month; $27 per member/month annual ($324 per member/year) | Everything in Pro per seat, from 10M tokens per member, centralised billing, admin controls and user provisioning, private NPM registries, design-system knowledge, priority support, SSO | Small teams with a shared bill and house components | [See plan](https://bolt.cello.so/1jCAVtlxjfe) |
| **Enterprise** | Custom, consumption-based, annual contract | SSO, audit logs, advanced security reviews, dedicated infrastructure, data governance and retention controls, 24/7 support, dedicated account manager, MSA and procurement support | Companies whose legal team needs paperwork | [See plan](https://bolt.cello.so/1jCAVtlxjfe) |

Two things the table flattens. First, Pro has higher token tiers behind a slider on the pricing page; the help centre gives Pro 50 and Pro 100 at $50 and $100 a month as examples. Second, SSO appears on both the Teams and Enterprise tiers, so treat it as a team-level capability rather than an enterprise-only one. Audit logs and advanced security reviews sit on Enterprise alone.

Bolt also moved billing onto Link (by Stripe) from 1 November 2026, which matters if your finance team sees a new payee on the statement. A $9/month "Bolt Lite" tier appeared as a waitlist in mid-September 2026 and had not launched as of the pricing pages read in late October.

## Who is behind bolt.new, and is it the same Bolt as the ride-hailing app?

No. The ride-hailing company Bolt (formerly Taxify) is an Estonian mobility business with no connection to this product. The confusion is common enough that Trustpilot's profile for bolt.new carries reviews written about the taxi app; those were excluded when the ratings below were compiled. If you arrived here after a bad experience with a driver, you are on the wrong page.

bolt.new is built by StackBlitz, Inc., based in San Francisco, with Eric Simons as CEO. StackBlitz ran browser-based development environments before this product and shipped bolt.new in October 2024. The B round in January 2025 is reported at $105.5 million by Sacra, a funding-data provider.

On ownership, Bolt's help centre says the code you create belongs to you and can be used for any lawful purpose, including commercial use, and that projects can be synced to your own GitHub repository, including an organisation's. That is the vendor's own wording, and it is the wording that matters when you are deciding whether to build a client project on it.

## Is bolt.new safe? What the defaults actually do

Legitimacy and safety are different questions. The company is real; the risk sits in settings that ship in a permissive state and in the fact that an AI agent writes your database access rules.

| Default | What it means in practice | What to change |
| --- | --- | --- |
| Published sites are public | On Free, anyone can view a published site and search engines can list it. Custom-domain sites can only be published publicly | Publish on Pro if the site is not for the open web; keep client work off Free entirely |
| Model training is on | From 7 October 2026, individual accounts outside the EU, UK and Switzerland feed prompts, code and project files into training, and de-identified datasets can be licensed to third parties for payment. Opting out takes up to 15 days and does not unwind processing already completed | Switch off Model training before your first prompt. Put company work in a Teams or Enterprise workspace, which is excluded. Bolt Forge has no opt-out while you use it |
| Row-level security is written by the agent | Bolt's database check flags a missing row-level security (RLS) policy or an over-broad permission, but you have to ask it to fix what it finds. The full project audit is a paid feature and only a recommendation before publishing | Run the database check and the audit, then read every table's rules and every storage bucket yourself |
| Share links expose code | A shared link can let people view both the preview and the code, and anyone with editor access can see environment variables | Keep link access at viewer or off. Never send an editor link to someone outside the build |
| Version history restores code, not data | Rolling a project back does not bring rows back | Export your data regularly. There is no point-and-click database restore here |
| Deleting a project does not take the site down | A Netlify-hosted site stays live on the internet after the project is deleted | Unpublish, then take the site down at Netlify as well |
| Project instructions run automatically | An `agents.md` file found in the project is adopted, and project skills are always on | Only import skills and agent files you have actually read |

The environment-variable story is inconsistent on Bolt's own pages. One page says environment variables keep values private; another admits there is no way to run the project in the browser while keeping those values hidden. Treat anything in the browser preview as visible and keep real secrets in test mode until you deploy.

There is no public security contact, bug bounty or advisory feed that could be found, and the acceptable use policy forbids users from probing, scanning or testing the vulnerability of the service. That combination means you cannot independently verify claims and cannot report what you find through a formal channel. StackBlitz's terms also state that AI output "may be inaccurate, incomplete, insecure, outdated, or infringing of third-party rights," and the CEO has written publicly that raw AI-sourced coding is far from secure.

Some protections are on by default and worth knowing: server-side keys are not exposed to you and Bolt prompts you to add them when needed, uploaded files go into a private storage bucket with RLS, databases created by Bolt have leaked-password protection enabled, new GitHub repositories are created private, and Teams and Enterprise admins can force private sites and turn integrations off. Enterprise customers can run inside their own AWS or Azure tenant. A security audit on publish was announced on the Bolt blog in July 2026.

If you are handing Bolt a client project, 👉 [compare the plans first](https://bolt.cello.so/1jCAVtlxjfe), because private sharing and the team-level controls are the difference between a demo and something you can put in a contract.

## What building with it is actually like

The most useful public evidence is a full build log from an independent reviewer who bought the $25 Pro plan and built a Pilates studio booking app: class timetable, member bookings, coaches who see only their own classes, an admin role, and a $95 five-class pass.

The first version went live about 12 minutes after a single message, and it was broken. Five fix messages later, roughly 800,000 tokens had been spent and 23 of 24 checks passed after 1 hour 25 minutes. The one that failed matters: the password reset link pointed at localhost, so nobody could set a new password on the published site. In the security pass, attempts to read other members' bookings, profiles, credits and orders were blocked, but a single request that set the tester's own role to admin was accepted. Logins and security scored 3 out of 5.

The parts that worked well are worth weighing too. Twelve separate changes (a phone number field, a renamed role, new colours, an About page, a filter, a waiting list, dark mode, and a deliberately planted bug) each completed in one message, with no breakage across three user types. Publishing took under two minutes with no extra charge. Data survived all twelve changes and exported to CSV and JSON. The code download produced 66 files, a Vite and React project with database migrations and three server functions, containing no Bolt-specific code; it installed and built in 3 seconds on the reviewer's own machine, though running it elsewhere needs your own Supabase project, applied migrations, deployed functions and two configured values. Overall score: 4.0 out of 5, third of ten builders tested.

That account also flags something the marketing pages do not: Bolt does not configure Stripe or email for you. You supply your own Stripe secret key, webhook secret and email key, which is why six payment and email checks were excluded from that test.

Now the ratings, which look like they describe two different products.

| Platform | Score | Reviews | Date |
| --- | --- | --- | --- |
| Trustpilot | 2.0 / 5 | 218 (78% one-star, 9% five-star) | 21 November 2026 |
| G2 | 4.3 / 5 | 95 | 28 October 2026 |
| Product Hunt | 4.4 / 5 | 47 | November 2026 |

Trustpilot's own note on the profile says the company has not invited reviews recently, so the sample may not be representative, and the platform does not verify reviewers. Of the 39 most recent one-star reviews read between February and November 2026, about 13 were about tokens drained by failed or repeated attempts or by changes that should have been small, about 9 about crashes and lost work, about 6 about output quality, and about 4 about support that never replied.

The split makes sense once you separate first impressions from month three. G2 and Product Hunt reviewers mostly describe a first build that came together fast. Trustpilot reviewers mostly describe the debugging phase, where a large project makes every message more expensive and a failed attempt still costs tokens. If you are evaluating Bolt, decide which of those two experiences you are buying.

## Where the money goes: tokens, rollover and refunds

Bolt meters work in tokens: the AI spends them reading your prompt and your project files, planning, and writing code. The help centre gives no per-message figure and says most usage comes from reading and syncing project files, so the bigger the project gets, the more each message costs. Publishing itself is free of tokens.

The Pilates build used roughly half of the 10M monthly allowance, so about 5 million tokens for a small app with auth, roles, a database and a payment flow. That is the useful benchmark: one small app fits inside Pro's base tier. Debugging is where budgets die, and it is the most common one-star complaint for a reason.

The real annual cost is straightforward. Pro at $25/month is $300 a year; annual billing is $216, a saving of $84, paid as a single non-refundable charge. If you are unsure whether the tool suits your workflow, a month at $25 buys that answer more cheaply than a year at $216.

Other billing details that catch people:

- **Cancelling:** Subscription → Billing and usage → Cancel subscription. The plan and its tokens stay active to the end of the paid period, then the account drops to Free and the allocated tokens are gone.
- **Rollover:** paid tokens stay valid for two months from the start of the cycle they were issued in. Free tokens do not roll over at all.
- **Reloads:** extra token packs never expire, but they are only available on the top monthly Pro tier or an annual Pro plan, not on a mid-tier monthly subscription.
- **Price changes:** Bolt can change prices, but a change reaches an existing subscription only from a later billing period after notice.

If you have read this far and the plan choice is the only open question, 👉 [start on Pro for a month](https://bolt.cello.so/1jCAVtlxjfe) and keep the first project small enough to finish inside the base 10M tokens.

## When Bolt is the wrong tool

Bolt is strongest at getting a working first version of a small app with a database and login, fast, in a browser, with the code exportable. It is weaker when costs need to be predictable on a growing codebase, when you need a security review you can hand to a client, or when you want the tool to also handle payments and email configuration.

Three alternatives, with verified pricing only:

- **Lovable** gives 5 build credits a day (capped at 30 a month) plus 20 Cloud credits and 4 AI credits on Free, with paid plans from $21/month annual or $25/month monthly, and does not charge per seat. It suits throwaway prototypes and design-heavy work.
- **Replit** is a full code workspace with an AI agent rather than a chat-first builder; its Pro plan is $100/month, or $90/month billed annually, with $100 of credits included.
- **Totalum** starts at $29/month on paid plans, gives each project its own SQL database (development and live), hosts on Cloudflare, and sends Stripe payments into your own account; code download and GitHub push come with every paid plan.

None of these remove the underlying trade-off. A token- or credit-metered builder is cheap to start and unpredictable to finish, whichever logo is on the tab.

## FAQ

**Is the free plan enough to judge it?**
For a single small page or a throwaway prototype, yes. The 300K daily cap and 1M monthly allowance will not carry an app with authentication, a database and a debugging cycle, and everything you publish carries Bolt branding and is public.

**Can I get a refund?**
The terms say subscription fees and metered AI usage are non-refundable except where the law requires otherwise. There is no trial period on Pro, which is the argument for paying monthly first. Billing questions go to support@bolt.new from the paid account's email address.

**Who owns the code?**
You do, according to Bolt's help centre, including for commercial use, and projects can be synced to your own GitHub repository or organisation.

**Will Bolt train on my code?**
By default, yes, for individual accounts outside the EU, UK and Switzerland, since 7 October 2026. Turn off Model training in settings, keep confidential work in a Teams or Enterprise workspace, and stay out of Bolt Forge if the code is sensitive, because Forge has no opt-out while you use it. StackBlitz has put an internal value on a participating user's data at roughly $6.50 a month, which tells you how the trade is priced.

**Is this the same company as the Bolt taxi app?**
No. Different company, different country, different product. Reviews about the ride-hailing service get mixed into bolt.new's Trustpilot profile and are best ignored when you are assessing the builder.

## Before you enter a card

Match the plan to what you are actually doing:

- **One page, one prototype, curiosity** → Free, and accept that the result is public and branded.
- **A small app you intend to keep** → Pro monthly at $25, so you can leave after a month if the debugging experience does not suit you.
- **A small app you are sure about** → Pro annual at $18/month ($216/year), which saves $84 but is not refundable.
- **Several people, one invoice, house components** → Teams at $30 per member monthly or $27 annual.
- **Procurement, audit logs, your own cloud tenant** → Enterprise, and expect a sales conversation.

Two things to do before your first prompt. Open settings and turn off Model training, because the opt-out takes up to 15 days and does not unwind anything already processed. Then decide whether the site can be public, since private sharing starts at Pro and a custom domain forces public publishing regardless of plan.

👉 [Start with Pro at $25/month, or $18/month on annual billing](https://bolt.cello.so/1jCAVtlxjfe), and keep the first project small enough that the base 10M tokens covers the build and the fixes.
