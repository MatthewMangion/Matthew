# Mesura payment system: touchpoints, pricing and mockups

Mockups (design canvas): https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY

This proposal covers where people pay in Mesura, the plans and prices, the rules behind them, and how the design maps onto the billing code that already sits, switched off, in the staging build. Every price is a proposal to review. Figures in the mockups are examples: "Coral Bay Resorts", 48 people.

Revised on 3 December 2026 after a review of the first version, and on 4 December 2026 after a second review. Section 9 lists what changed and why.

## 1. Summary

- **Free stays generous.** Anyone who takes the survey gets their AI Readiness Score, band and comparison with their sector, free. An organisation can run its first round free, for up to 100 people, and see its headline score once 5 people answer.
- **Organisations pay for depth, by size band.** The paid things are the full organisation report, repeat rounds and trends over time. Prices are flat for each size band (up to 50, 100, 150, 250 or 500 people, each with 10% spare room), so admins can invite everyone without watching the price rise with each invite. Monitor is yearly only.
- **Reports unlock only on payments that are hard to reverse.** Card and wallet payments unlock at once, and a quote paid by bank transfer unlocks when the money arrives. Direct debit, which the payer's bank refunds on request for 8 weeks, is only for renewals and upgrades once an organisation has paid once.
- **Individuals pay nothing in phase 1.** Their score and Personal AI Report are free, as a way in for their organisations. Paid individual plans wait for phase 2, and only if individual traffic justifies the extra VAT and consumer-law work.
- **Two phases** (section 8). Phase 1 ships the screens that bring in organisation revenue: the pricing page, the locked organisation report, checkout, adding people, billing and the participant report. Phase 2 adds paying for later Diagnostic rounds, the trends upsell and, if justified, individual payments.

## 2. What the platform does today (staging, December 2026)

- **Apps.** `staging.mesura.ai` is the marketing site and onboarding. `app.staging.mesura.ai` is the individual app. `dashboard.staging.mesura.ai` is the organisation dashboard. `console.staging.mesura.ai` is the admin console, not reviewed here. One sign-in works across the apps.
- **Survey.** About ten minutes and 38 answers. It scores six weighted dimensions: Awareness 15, Adoption 20, Confidence 10, Organisation 10, Affinity for Technology 10, Demonstrated 35. Band boundaries sit at 40, 55, 70 and 85; for example, 47 is "Curious Explorer" and 55 or more is "Steady Adopter". Results compare with the person's sector and with everyone on Mesura. Group results need at least 5 respondents.
- **Journeys.**
  - Organisation: sign up, organisation details, teams, account, then invite people.
  - Individual: "Start for myself", then the survey, then the score and report.
  - Participant: an employee invited by their organisation.
- **Billing is already scaffolded but hidden.** The front-end bundles call `/api/v1/billing/*` and use Stripe Embedded Checkout.
  - The endpoints are `products`, `checkout-session`, `checkout-status`, `quote`, `overview`, invoice PDF and pay, `setup-intent`, `payment-method`, and subscription `cancel`, `resume`, `switch-preview` and `switch`.
  - Four products exist, each with a mode of off, free or live: `personal_report` (one-off, VAT included), `standing_score` (monthly subscription), `org_diagnostic` (per seat, per round) and `org_monitor` (per seat, monthly or yearly).
  - The dashboard knows four tiers: free, unclaimed, diagnostic and monitor.
  - A report unlocks when the tier is monitor, when Diagnostic is unlocked, or when that round's report was bought.
  - Seats count everyone added, co-admins included, except the creator.
  - A Diagnostic customer must buy the next round before it starts.
  - Seat top-ups and VAT rules exist: consumers pay VAT-inclusive prices; businesses pay excluding VAT, at Malta's 18% or under the EU reverse charge.
  - The Billing menu item only appears for paying customers, and the `/pricing` route redirects to the home page.

## 3. Payment touchpoints

| # | Where | Who | What happens | Phase | Mockup |
|---|---|---|---|---|---|
| 1 | Marketing site, Pricing | Everyone | Compare plans by size band. "Start free", "Choose Monitor", "Talk to us". A price finder for organisations. Individuals see that their score and report are free. | 1 | [Pricing](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-Pricing) |
| 2 | Onboarding | Organisation buyer | Dropped. Every organisation starts on the free pilot, and the plan is chosen at checkout (3). A plan picked on the pricing page arrives preselected there. | — | — |
| 3 | Dashboard, Organisation report | Organisation buyer | The headline score is free once 5 people answer, with a one-page summary PDF to pass to whoever approves the spend. Everything else is locked, with an unlock bar, then checkout: plan, billing details, VAT number, then card or wallet, or a quote paid by bank transfer. | 1 | [OrgReportLocked](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgReportLocked), [OrgCheckout](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgCheckout) |
| 4 | Dashboard, People, Add people | Paying organisation | Adding people past the band and its 10% spare room moves the plan up a band, charged as the difference for the rest of the term. A join link stops when the spare room is used up. Swapping a leaver for a new person is free. | 1 | [OrgAddPeople](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgAddPeople) |
| 5 | Dashboard, Measurements | Diagnostic customer | Each new round is bought before it opens, with a countdown, and Monitor offered as the cheaper way to measure every quarter, with the paid round credited. | 2 | [OrgNextRound](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgNextRound) |
| 6 | Dashboard, report, "Over time" | Diagnostic customer from round 2 | The headline change stays free. Trends, divergence and the Sector Baseline lead to a Monitor upgrade whose year starts from round 2, with that round credited. | 2 | [OrgTrendsUpsell](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgTrendsUpsell) |
| 7 | Dashboard, Billing | Owners and billing admins | Plan and band, renewal, payment method and invoices, plus the failed-payment state with a grace period. | 1 | [OrgBilling](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgBilling) |
| 8 | App, Home (result) | Individual | Free in phase 1. If individual payments come in phase 2: the score, band and next band stay free and the Personal AI Report is shown locked. | 2, if justified | [IndivReport](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-IndivReport) |
| 9 | App, checkout dialog | Individual | Phase 2, if justified: one report for €19, or Standing Score for €39 a year, with the EU digital-content consent. | 2, if justified | [IndivCheckout](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-IndivCheckout) |
| 10 | App, Home (result) | Invited participant | The score is free. The report waits on the organisation: "Ask Coral Bay Resorts to unlock", which feeds touchpoint 3. Participants can't buy it themselves. | 1 | [ParticipantReport](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-ParticipantReport) |

The map of all three journeys is on the canvas: [Main](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-Main).

## 4. Plans and prices

### Organisations (by size band, excluding VAT)

| Plan | Price | Includes |
|---|---|---|
| Free pilot | €0, one round, up to 100 people | Everyone gets their own score; the headline organisation score once 5 people answer; the headline against the sector |
| Diagnostic | From €750 a round (up to 50 people) | The full organisation report (six dimensions, teams, three priorities), a Personal AI Report for every participant, team snapshot, PDF export |
| Monitor | From €1,800 a year (up to 50 people), yearly only | Everything in Diagnostic for up to four rounds a year, trends, team divergence, the quarterly Sector Baseline, an AI literacy record |
| Enterprise and public sector | Custom, over 500 people or by tender | Purchase orders and invoicing on 30-day terms, e-invoicing if asked, SSO, DPA, sector and country reports |

| Size band | Diagnostic, a round | Monitor, a year |
|---|---|---|
| Up to 50 people | €750 | €1,800 |
| Up to 100 people | €1,300 | €3,200 |
| Up to 150 people | €1,850 | €4,500 |
| Up to 250 people | €2,900 | €6,900 |
| Up to 500 people | €4,900 | €12,000 |
| Over 500 people | Enterprise, custom | Enterprise, custom |

- **The band is the number of people who can take part.** It covers everyone added to a round, co-admins included; the account owner is never counted. Every band has 10% spare room, so up to 50 covers 55 people and up to 500 covers 550. Within that, inviting one more person costs nothing.
- **Monitor or Diagnostic?** In every band, Monitor costs less than three Diagnostic rounds, so Monitor is cheaper from the third round in a year. Coral Bay's 48 people sit in the 50-person band: €750 a round, or €1,800 a year, so measuring every quarter costs €3,000 on Diagnostic and €1,800 on Monitor.
- **The smallest band is the minimum order.** A 10-person company pays €750 for a Diagnostic round, enough to cover onboarding and support.
- **Band prices stay under round numbers that trigger approvals.** The 150-person Monitor band is €4,500 a year and a 500-person Diagnostic round is €4,900, both under €5,000, a common sign-off limit. Per-person pricing put 150 people at €5,192. Whether €5,000 is also the limit for a Maltese public body to buy without a tender isn't confirmed (see the open questions).
- **Moving up a band is a big step.** The steepest are 50 to 100 people (+73% on Diagnostic, +78% on Monitor) and 250 to 500 (+69% and +74%). The spare room means an organisation of 52 doesn't pay for 100, but real growth still does: Coral Bay's 12 extra people cost €1,166.67 for the 10 months left, and buy room for 50 more.
- **Add-on: results debrief.** €1,500 for a 90-minute session with a Mesura analyst, including preparation and a review of the data.
- **Discount.** 30% off Diagnostic and Monitor for registered charities and education providers.

### Individuals (VAT included)

| Plan | Phase 1 | Phase 2, if justified |
|---|---|---|
| AI Readiness Score | Free | Free |
| Personal AI Report | Free | €19, once per survey |
| Standing Score | Not offered | €39 a year: a report after every survey, progress over time, a verified score to share. €19 credited if a report was bought in the last 30 days |

### Why these numbers

- **Bands, not a price per person.** Mesura's results get better as more of the organisation takes part: teams need 5 answers to be shown, and every answer feeds the sector benchmarks. A price per invite pushes admins to invite only a few managers. A flat band price lets them invite everyone, and gives join links and QR codes a natural limit. Employee survey platforms such as Culture Amp also price by organisation size.
- **The floor.** At €15 a person with a minimum of 10, the old smallest order was €150, less than the cost of onboarding one customer. The 50-person band sets the floor at €750 a round, or €1,800 a year.
- **Individuals free for now.** One 48-person Monitor contract brings in as much as about 112 individual reports at €19, which is €16.10 each after Maltese VAT. Charging individuals means EU consumer-law work (the digital-content consent, and the withdrawal button required since 19 June 2026) and OSS VAT returns once cross-border sales to consumers pass €10,000 a year. A free report is a better way in for organisations until organisation revenue is steady.
- **AI literacy.** Monitor's AI literacy record is a reason to keep measuring. Article 4 of the EU AI Act has applied since February 2025. The Commission's November 2025 Digital Omnibus proposes to soften it. So describe the record as evidence that supports compliance, never as compliance itself.

## 5. What is free and what is paid

| Feature | Free pilot | Diagnostic | Monitor |
|---|---|---|---|
| Run a round, everyone sees their own score | One round, up to 100 people | Yes | Up to 4 a year |
| Headline organisation score (5+ responses) | Yes | Yes | Yes |
| Six dimensions, teams, three priorities | — | Yes | Yes |
| Personal AI Report for every participant | — | Yes | Yes |
| PDF export, team snapshot | — | Yes | Yes |
| Headline change between rounds | — | Yes | Yes |
| Trends, divergence, Sector Baseline over time | — | — | Yes |
| AI literacy record | — | — | Yes |

Individuals: the score and, in phase 1, the Personal AI Report are free. Invited participants get their report free when their organisation is on Diagnostic or Monitor; during a free pilot they can ask the organisation to unlock it.

## 6. Billing rules

- **Size bands.**
  - The band covers everyone added to a round, co-admins included; the owner is not counted, as the code does today. People removed before a round starts don't count. Swapping a leaver for a new person costs nothing.
  - Every band has 10% spare room: up to 50 covers 55 people, 100 covers 110, 150 covers 165, 250 covers 275 and 500 covers 550. The room is permanent, not a grace period, so an organisation of 53 renews on the 50-person band. The free pilot's 100-person limit has no spare room.
  - Adding people past the band and its spare room moves the plan up a band. On Monitor, the difference between the two yearly prices is charged now, prorated by month for the rest of the term. On Diagnostic, the round in progress moves up a band and the difference for that round is charged.
  - The admin is told when the organisation starts using its spare room. A join link or QR code stops admitting people when the spare room is used up; people who try to join after that are asked to wait, and the admin is told so they can move up a band.
  - Moving down a band takes effect at the next renewal or round.
- **Free pilot.**
  - One round for up to 100 people. Larger organisations start with a paid plan or talk to us.
  - Answers are kept for 90 days after the round closes, and the report can be unlocked at any point in that time.
  - Unlocking after the round closes carries every answer over.
- **Diagnostic rounds.**
  - Each round is paid before it opens; invitations go out once it is paid.
  - Reminders go out 7 days and 1 day before the round opens.
  - If a round is still unpaid on the day before it opens, it moves back a week and the buyer is told.
- **Upgrades and credit.**
  - Diagnostic to Monitor: the Monitor year starts from the last paid round, which counts as one of its four rounds, and that round's price comes off the first year. This applies when the upgrade happens before the next round opens and within 90 days of the paid round closing. Only the last paid round is credited.
  - For example, Coral Bay switching after round 1 pays €1,800 − €750 = €1,050 + VAT, and rounds 2 to 4 are included. Switching after round 2 also pays €1,050 + VAT, and the year starts from round 2, so rounds 3 to 5 are included.
- **Renewals and failed payments.**
  - Monitor renews yearly. Reminders go out 30 and 7 days before renewal.
  - If a payment fails, Stripe retries it and the account has a 14-day grace period. During the grace period, owners see a banner and an "Unpaid" invoice.
  - After the grace period, new rounds pause and existing reports stay readable.
  - A direct debit that fails, or that the payer's bank refunds within the 8 weeks SEPA allows, is handled the same way.
- **Payment methods.**
  - Self-serve, through Stripe Embedded Checkout (already integrated): card, Apple Pay and Google Pay. The report unlocks as soon as the payment is accepted.
  - A quote, downloaded at checkout for finance teams, is paid later from Billing by card or bank transfer. Nothing unlocks until the payment arrives.
  - SEPA Direct Debit isn't offered for a first payment. Stripe takes at least 6 business days to confirm one, and for 8 weeks after, the payer's bank refunds it on request with no reason and no appeal. An unlock paid that way could be reversed after the report was downloaded, even if it only unlocked once the payment cleared. After a first payment by card or bank transfer, owners can move renewals and band upgrades to direct debit in Billing.
  - Invoices on 30-day terms that unlock straight away are only for verified public bodies and institutions, or against a signed purchase order, and are set up by Mesura's team through "Talk to us". Self-serve checkout doesn't offer them, so a new account can't unlock reports against an invoice it never pays.
  - Public bodies buy through the Enterprise and public sector route. Maltese public bodies must be able to receive e-invoices (EN 16931, through Peppol), but Malta's finance ministry says suppliers aren't required to send them yet. Decide whether to send them when the first public body buys.
- **Participants and individuals.**
  - During a free pilot, participants can only ask their organisation to unlock their report. They can't buy it themselves, so no refunds are needed when the organisation pays.
  - Someone invited to an organisation's round gets their report through that organisation. The free individual report is for people who start for themselves, so it can't be used to get around an organisation's unlock.
- **VAT.**
  - Organisations: prices exclude VAT. Maltese businesses pay 18%. EU businesses outside Malta with a VAT number confirmed by VIES pay nothing under the reverse charge.
  - Individuals (phase 2): prices include VAT at the buyer's country's rate.
- **Consumer law (phase 2 only).** If individual payments come, checkout needs the digital-content consent (the buyer accepts losing the 14-day withdrawal right once the report opens) and, for Standing Score, the withdrawal button and an easy way to cancel.

## 7. Building it on the existing code

- `org_diagnostic` and `org_monitor`: replace the per-seat prices with size-band prices. In Stripe, a volume-tiered price with a flat amount for each tier does this while the subscription quantity stays the number of people. Set the tier limits to 55, 110, 165, 275 and 550, which builds in the spare room. Stripe then prorates a move up a band.
- `org_monitor`: yearly only; remove the monthly price.
- `personal_report`: set to free for individuals in phase 1. Check that free mode applies only to people's own surveys, not to participants in an organisation's round. Leave `standing_score` off.
- Map the `free` and `unclaimed` tiers to the Free pilot, add the 100-person limit, and keep the existing unlock logic: per round for Diagnostic, everything for Monitor.
- Checkout: offer card and wallets only. Keep the `quote` endpoint for quotes paid later from Billing by card or bank transfer. Offer SEPA Direct Debit (`setup-intent`, `payment-method`) in Billing only once a first payment has succeeded. Remove self-serve pay-by-invoice.
- The locked report's "Download summary": a one-page PDF with the headline score, the sector comparison and the price to unlock for the organisation's size. The full PDF export stays locked until the report is paid for.
- Re-enable the `/pricing` route. Don't add an onboarding plan step: the plan is chosen at checkout, preselected from the pricing page if one was picked there.
- Show Billing to owners and billing admins from the first purchase.
- Add these events:
  - a participant's "Ask to unlock" request, which notifies the organiser and shows a count on the organisation report;
  - an organisation starting to use its spare room, and running out of it when someone tries to join through a link or QR code, both of which notify the admin;
  - a reminder before the next round opens;
  - dunning emails for failed payments.
- Onboarding changes from the review, outside billing: a "Try it yourself" preview (sample questions and the privacy brief) before adding people, and adding people by domain-locked join link and team QR code as well as by email list. The band limits in section 6 apply to all three.
- One mismatch to settle first: the dashboard's existing feature map and this proposal put the team snapshot in different tiers. This proposal puts it in Diagnostic.

## 8. Build phases

- **Phase 1, ship now (organisation revenue):**
  - Screens 1, 3a, 3b, 4, 7 and 10.
  - Size bands with spare room, the 100-person pilot limit, yearly-only Monitor, card, wallets and quotes at checkout, and direct debit in Billing after a first payment.
  - The participant report with "Ask to unlock" only. Individuals get their score and report free.
- **Phase 2, after about 10 paying organisations:**
  - Screens 5 and 6. No Diagnostic customer reaches a second round for 60 to 90 days, so they aren't needed sooner.
  - Screens 8 and 9 only if individual traffic is strong enough to justify consumer VAT and consumer-law work.

## 9. Decisions after the reviews

| Question | Decision | Why |
|---|---|---|
| Pay by invoice at checkout | Removed from self-serve. Quotes unlock once paid; instant 30-day invoicing only for verified institutions or a signed purchase order, through the team | A new account could unlock every report and never pay the invoice |
| Price per person | Replaced by size bands, with €750 a round and €1,800 a year as the smallest | Ends the €150 floor and the price per invite, which pushed admins to invite fewer people; keeps the 150-person Monitor band under €5,000 |
| Charge per invited person or per answer | Per size band, which counts everyone who can take part | Bills stay predictable, and weak reminders don't cut the price |
| Participants buying during a pilot | No; "Ask to unlock" only | Asking staff to pay while their employer trials Mesura can look like going behind the buyer's back, and it needed refunds |
| Free pilot size | Up to 100 people | Stops a large organisation running a full benchmark free |
| Monthly Monitor | Removed; yearly only | Twelve chances for a card to fail, with no real flexibility for the buyer |
| Individual payments | Deferred to phase 2, if justified; score and report free meanwhile | Little revenue against consumer-law and OSS VAT work |
| Onboarding plan step (screen 2) | Dropped; the plan is chosen at checkout | It asked admins to choose a plan after loading their staff, before they understood the survey |
| Debrief add-on | €1,500 | €650 didn't cover an analyst's preparation, data review and the session |
| Charity and education discount | 30% off | A goodwill wedge into Maltese and EU education and NGOs |
| Credit on upgrade to Monitor | The last paid round only, before the next round opens and within 90 days of it closing | Crediting more rounds would make staying on Diagnostic risk-free |

After the second review:

| Question | Decision | Why |
|---|---|---|
| SEPA Direct Debit at checkout | Not for a first payment; offered in Billing for renewals and band upgrades after one payment has succeeded | It takes at least 6 business days to confirm and can be refunded for any reason for 8 weeks, so an unlock paid by it can be reversed after the report is downloaded. Waiting for it to clear doesn't remove the refund |
| Band edges | Every band has 10% spare room, permanently | An organisation of 52 no longer pays the 100-person price; real growth still moves it up a band |
| Up to 500 people, Diagnostic | €4,900 a round, down from €5,200 | Under €5,000, a common sign-off limit. Monitor stays cheaper from the third round: 3 × €4,900 = €14,700 against €12,000 |
| Download on the locked report | A one-page summary: the headline score and the price to unlock | Gives the buyer something to forward to whoever approves the spend, without giving the report away |

## 10. Open questions

1. **Band jumps.** The spare room covers organisations just over a band, but real growth still costs a lot at the 50 to 100 and 250 to 500 steps. Add "up to 75" and "up to 350" bands if buyers push back there?
2. **Micro businesses.** Is €750 a round right for a 10-person company, or should there be an "up to 25" band?
3. **Launch offer.** Is there a founding-customer offer for the launch quarter, and what is it?
4. **E-invoicing.** Send Peppol e-invoices to public bodies through a provider from the first public customer, or only when asked?
5. **Public-sector limits.** Confirm how much a Maltese public body can spend without a tender before using €5,000 in sales. Sources disagree: a January 2026 submission quoting the procurement regulations (S.L. 601.03) gives €500 without ministerial approval, and Circular 2 of 2026 lowered the procurement thresholds for 2026 and 2027.

## Sources

- Culture Amp pricing:
  - https://www.vendr.com/marketplace/culture-amp
  - https://www.compono.com/articles/culture-amp-pricing-guide-2026
  - https://www.capterra.com/p/154170/Employee-Effectiveness/pricing/
  - https://www.spendhound.com/marketplace/culture-amp-pricing
- CliftonStrengths:
  - https://store.gallup.com/c/en-us/assessments
  - https://www.gallup.com/file/cliftonstrengths/en/266789/CliftonStrengths%2034%20and%20Top%205%20Comparison%20(1).pdf
- EU AI Act, Article 4:
  - https://cms.law/en/int/legal-updates/european-commission-clarifies-literacy-requirements-under-the-ai-act
  - https://www.ropesgray.com/en/insights/viewpoints/102kbn5/five-takeaways-from-the-eu-commissions-ai-literacy-qas
  - https://secureprivacy.ai/blog/eu-ai-act-article-4-ai-literacy-what-sufficient-means-before-the-2026-deadline
  - https://iapp.org/news/a/eu-ai-act-literacy-changes-may-complicate-more-than-simplify-compliance
- SEPA Direct Debit timing and refunds:
  - https://docs.stripe.com/payments/sepa-debit
  - https://support.stripe.com/questions/sepa-direct-debit-payment-disputes
- Maltese procurement limits:
  - https://www.daphne.foundation/documents/submissions/eu-public-procurement-directive-malta-january-2026.pdf
  - https://webiis10.mondaq.com/government-contracts-procurement-ppp/1731994/department-of-contracts-announces-lowered-procurement-thresholds-circular-2-of-2026
- E-invoicing for Maltese public bodies:
  - https://finance.gov.mt/resources/einvoicing/
  - https://ecosio.com/en/compliance/malta/e-invoicing/
- EU withdrawal button (Directive 2023/2673, from 19 June 2026):
  - https://www.hoganlovells.com/en/publications/eu-consumer-protection-law-update-new-mandatory-withdrawal-button-what-online-traders-need-to-know
  - https://www.iubenda.com/en/blog/online-withdrawal-function-eu-directive-2023-2673/
