# Mesura payment system: touchpoints, pricing and mockups

Mockups (design canvas): https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY

This proposal covers where people pay in Mesura, the plans and prices, the rules behind them, and how the design maps onto the billing code that already sits, switched off, in the staging build. Every price is a proposal to review. Figures in the mockups are examples: "Coral Bay Resorts", 48 people.

## 1. Summary

- **Free stays generous.** Anyone who takes the survey gets their AI Readiness Score, band and comparison with their sector, free. An organisation can run its first round free and see its headline score once 5 people answer.
- **People pay for depth.** The paid things are the full reports, repeat rounds and trends over time.
- **Two buyers, two price styles.** Individuals pay small consumer prices with VAT included. Organisations pay per person, excluding VAT, per round (Diagnostic) or per year (Monitor).
- **Ten touchpoints** (section 3): one on the pricing page, seven for the organisation buyer, two for individuals and one for invited participants.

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

| # | Where | Who | What happens | Mockup |
|---|---|---|---|---|
| 1 | Marketing site, Pricing | Everyone | Compare plans. "Start free", "Choose Monitor", "Talk to us". A cost estimator for organisations. | [Pricing](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-Pricing) |
| 2 | Onboarding, after teams | Organisation buyer | "Choose how you'll measure": Free pilot (default), Diagnostic or Monitor, priced for their headcount. No card asked. | [OrgPlanStep](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgPlanStep) |
| 3 | Dashboard, Organisation report | Organisation buyer | The headline score is free once 5 people answer. Everything else is locked, with an unlock bar, then checkout: plan, billing details, VAT number, card, SEPA or invoice. | [OrgReportLocked](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgReportLocked), [OrgCheckout](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgCheckout) |
| 4 | Dashboard, People, Add people | Paying organisation | A seat top-up, prorated for the rest of the term, with graduated rates. Swapping a leaver for a new person is free. | [OrgAddPeople](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgAddPeople) |
| 5 | Dashboard, Measurements | Diagnostic customer | Each new round is bought before it opens, with a countdown, and Monitor offered as the cheaper way to measure every quarter, with the paid round credited. | [OrgNextRound](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgNextRound) |
| 6 | Dashboard, report, "Over time" | Diagnostic customer from round 2 | The headline change stays free. Trends, divergence and the Sector Baseline lead to a Monitor upgrade, with the paid round credited. | [OrgTrendsUpsell](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgTrendsUpsell) |
| 7 | Dashboard, Billing | Owners and billing admins | Plan, renewal, payment method and invoices, plus the failed-payment state with a grace period. | [OrgBilling](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-OrgBilling) |
| 8 | App, Home (result) | Individual | The score, band and next band are free. The Personal AI Report is shown locked, with what is inside. | [IndivReport](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-IndivReport) |
| 9 | App, checkout dialog | Individual | One report for €19, or Standing Score for €39 a year. Apple Pay, Google Pay or card, with the EU digital-content consent. | [IndivCheckout](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-IndivCheckout) |
| 10 | App, Home (result) | Invited participant | The score is free. The report waits on the organisation: "Ask Coral Bay Resorts to unlock" (which feeds touchpoint 3) or "Buy it myself" for €19. | [ParticipantReport](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-ParticipantReport) |

The map of all three journeys is on the canvas: [Main](https://claude.ai/artifact/3epCpqHrJ1aamYWVDLrhQY#artboard-Main).

## 4. Plans and prices

### Individuals (VAT included)

| Plan | Price | Includes |
|---|---|---|
| AI Readiness Score | Free | Score out of 100, band, comparison with sector and everyone on Mesura, strongest dimension and focus area |
| Personal AI Report | €19, once per survey | All six dimensions and the answers behind them, three priorities, a 90-day learning plan, PDF and certificate |
| Standing Score | €39 a year | A report after every survey (up to quarterly), progress over time, a verified score to share. €19 credited if a report was bought in the last 30 days |

### Organisations (per person, excluding VAT)

| Plan | Price | Includes |
|---|---|---|
| Free pilot | €0, one round | Everyone gets their own score; the headline organisation score once 5 people answer; the headline against the sector |
| Diagnostic | €15 per person per round; €12 from the 50th person, €9 from the 250th; minimum 10 people | The full organisation report (six dimensions, teams, three priorities), a Personal AI Report for every participant, team snapshot, PDF export |
| Monitor | €40 per person per year, or €4 per person a month on a 12-month term; €32 from the 50th person, €24 from the 250th | Everything in Diagnostic for up to four rounds a year, trends, team divergence, the quarterly Sector Baseline, an AI literacy record, add people any time |
| Enterprise and public sector | Custom, from 1,000 people or by tender | Invoice and purchase order, SEPA or bank transfer, SSO, DPA, results debriefs, sector and country reports |

- **Rates are graduated, not volume.** Each band's rate applies only to the people in that band, so adding the 50th person never makes the bill drop. Example: 60 people on Monitor cost 49 × €40 + 11 × €32 = €2,312 a year.
- **Monitor or Diagnostic?** Diagnostic costs €15 a round and Monitor €40 a year, so Monitor is cheaper from the third round in a year. The estimator and the next-round screen both say so.
- **Add-ons and discounts to decide on.**
  - A results debrief with a Mesura analyst, from €650.
  - 30% off for charities and education.
  - A founding-customer offer for the launch quarter.

### Why these numbers

- **Individuals.** The free score is the hook and costs little to serve. Gallup sells CliftonStrengths as one-off personal reports at two depths. €19 sits in impulse range for a single deeper report, and €39 a year rewards people who come back each quarter.
- **Organisations.** Employee survey platforms such as Culture Amp sell per employee, per year, on annual contracts. Mesura is narrower, so it starts lower and lets a buyer pay for one round before committing to a year.
- **AI literacy.** Monitor's AI literacy record is a reason to keep measuring. Article 4 of the EU AI Act has applied since February 2025. The Commission's November 2025 Digital Omnibus proposes to soften it. So describe the record as evidence that supports compliance, never as compliance itself.

## 5. What is free and what is paid

| Feature | Free pilot | Diagnostic | Monitor |
|---|---|---|---|
| Run a round, everyone sees their own score | Yes (one round) | Yes | Up to 4 a year |
| Headline organisation score (5+ responses) | Yes | Yes | Yes |
| Six dimensions, teams, three priorities | — | Yes | Yes |
| Personal AI Report for every participant | — | Yes | Yes |
| PDF export, team snapshot | — | Yes | Yes |
| Headline change between rounds | — | Yes | Yes |
| Trends, divergence, Sector Baseline over time | — | — | Yes |
| AI literacy record | — | — | Yes |

Individuals: the score is always free. The report is €19 per survey, or included in Standing Score. Invited participants get their report free when their organisation is on Diagnostic or Monitor.

## 6. Billing rules

- **Who counts.** A person is anyone added to a round, co-admins included; the owner is not counted, as the code does today. People removed before a round starts are not charged. Swapping a leaver for a new person costs nothing.
- **Free pilot.**
  - Answers are kept for 90 days after the round closes, and the report can be unlocked at any point in that time.
  - Unlocking after the round closes carries every answer over.
  - Consider a cap on pilot size, for example 250 people, to limit abuse.
- **Diagnostic rounds.**
  - Each round is paid before it opens; invitations go out once it is paid.
  - Reminders go out 7 days and 1 day before the round opens.
  - If a round is still unpaid on the day before it opens, it moves back a week and the buyer is told.
- **Upgrades and credit.**
  - Diagnostic to Monitor: the Monitor year starts from the last paid round, which counts as one of its four rounds, and that round's price comes off the first year. This applies when the upgrade happens before the next round opens. For example, Coral Bay switching after round 1 pays €1,920 − €720 = €1,200 + VAT, and rounds 2 to 4 are included.
  - Personal AI Report to Standing Score within 30 days: the €19 is credited.
- **Adding people mid-term.** Charged now, prorated by month for the rest of the term, at the graduated rate for each person's position.
- **Renewals and failed payments.**
  - Reminders go out 30 and 7 days before renewal.
  - If a payment fails, Stripe retries it and the account has a 14-day grace period. During the grace period, owners see a banner and an "Unpaid" invoice.
  - After the grace period, new rounds pause and existing reports stay readable.
- **Refunds and consumer law.**
  - At checkout, individuals tick that they want the report straight away and accept losing the 14-day withdrawal right once it opens. EU rules for digital content require this.
  - A participant who bought their own report is refunded if their organisation unlocks within 14 days.
- **VAT.**
  - Individuals: prices include VAT.
  - Organisations: prices exclude VAT. Maltese businesses pay 18%. EU businesses outside Malta with a VAT number confirmed by VIES pay nothing under the reverse charge.
- **Payment methods.**
  - Stripe Embedded Checkout (already integrated): card, Apple Pay, Google Pay and SEPA Direct Debit.
  - Invoice with 30-day terms for yearly plans from €1,500.
  - Purchase orders for Enterprise and public sector.
  - A downloadable quote at checkout, for finance teams.

## 7. Building it on the existing code

- `personal_report`: set it live at €19, VAT included, one per survey.
- `standing_score`: change the monthly price to €39 a year, yearly only.
- `org_diagnostic`: €15, €12 and €9 graduated tiers per seat per round, with a minimum of 10 seats.
- `org_monitor`: €40, €32 and €24 yearly tiers per seat, plus a monthly price of €4 per seat on a 12-month commitment.
- Map the `free` and `unclaimed` tiers to the Free pilot, and keep the existing unlock logic: per round for Diagnostic, everything for Monitor.
- Re-enable the `/pricing` route and add the onboarding plan step after Teams.
- Show Billing to owners and billing admins from the first purchase.
- Add these events:
  - a participant's "Ask to unlock" request, which notifies the organiser and shows a count on the organisation report;
  - a reminder before the next round opens;
  - dunning emails for failed payments.
- One mismatch to settle first: the dashboard's existing feature map and this proposal put the team snapshot in different tiers. This proposal puts it in Diagnostic.

## 8. Open questions

1. Charge per person invited, as now, or per person who answers? Per invited person is simpler and matches the code. Per answer feels fairer to buyers.
2. Should participants be able to buy their own report while their organisation is on the free pilot? It earns revenue and puts pressure on the buyer to unlock, but it can annoy them.
3. How large can a free pilot be?
4. Is the 20% premium for monthly Monitor right, or should Monitor be yearly only?
5. Debrief add-on price, the launch offer, and the charity and education discount.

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
