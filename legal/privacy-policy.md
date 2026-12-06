---
title: Privacy Policy
---

# Introduction

**Last updated:** 07 Dec 2026 \
**Company:** Help Nearby Pty Ltd (ACN 692 636 963 / ABN 97 692 636 963) \
**Address:** Unit 2201, 10 Atchison Street, St Leonards NSW 2065, Australia \
**Email:** [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au)

Help Nearby Pty Ltd ("Help Nearby", "we", "us", "our") is committed to protecting your privacy and managing Personal Information in an open and transparent way.

We comply with the **Australian Privacy Principles (APPs)** contained in the *Privacy Act 1988* (Cth) (**Privacy Act**), including the Automated Decision-Making transparency obligations (APPs 1.7–1.9) introduced by the *Privacy and Other Legislation Amendment Act 2024* (Cth). A copy of the Australian Privacy Principles may be obtained from the Office of the Australian Information Commissioner (OAIC) at [https://www.oaic.gov.au/](https://www.oaic.gov.au/).

This Privacy Policy applies to all individuals whose Personal Information is handled in connection with our website ([https://www.helpnearby.com.au/](https://www.helpnearby.com.au/)), **Provider Studio** CRM and invoicing software, **Quote Links** (`/e/...`), **Invoice Links** (`/i/...`), **Public Provider Pages** (`/@handle`, `/providers/...`, and curated Unclaimed Listings), **AI Assistant / MCP integrations**, and our iOS, Android, and progressive web applications (together, the **Platform**), including:

* **Service Providers** (sole traders, company directors, and account owners);
* **Team Members** (managers, dispatchers, workers, and accountants invited to a Business Workspace);
* **Customers and Direct Clients** (homeowners, tenants, landlords, property managers, and commercial clients whose enquiries, quotes, jobs, properties, or invoices are managed through Provider Studio);
* **Business owners** whose publicly available business details appear on an Unclaimed Listing; and
* **Visitors** browsing our public website pages.

This Privacy Policy should be read together with our **Terms of Service** and **Cancellation & Refund Policy**. Where an inconsistency arises regarding the handling of Personal Information, this Privacy Policy prevails.

## Summary of Our APP Compliance

* **APP 1 (Open and transparent management):** Set out across this Policy, including our Automated Decision-Making disclosures in the section titled *"Automated Decision-Making & AI Transparency"*.
* **APP 2 (Anonymity and pseudonymity):** Visitors may browse public pages without identifying themselves (and may opt out of public-page analytics via our privacy banner). However, creating an Account, onboarding for Stripe payouts, or approving a Quote Link / paying an Invoice Link requires real identity and contact details for contract formation, tax invoicing, fraud prevention, and legal compliance (APP 2.2).
* **APP 3 & APP 4 (Collection of solicited and unsolicited information):** Set out in *"Information We Collect"* and *"Publicly Sourced Information & Unclaimed Listings"*.
* **APP 5 (Notification of collection):** Set out in *"How We Collect Personal Information"* and *"CRM Client Data & Data Imports"*.
* **APP 6 (Use or disclosure):** Set out in *"Why We Collect & Use Personal Information"* and *"When We Disclose Personal Information & Overseas Transfers"*.
* **APP 7 (Direct marketing):** Set out in *"Direct Marketing & Spam Act Compliance"* (including our **5-business-day** opt-out rule and one-click unsubscribe mechanism).
* **APP 8 (Cross-border disclosure):** Set out in *"Overseas Disclosures & Third-Party Processors"*.
* **APP 9 (Government-related identifiers):** While we record Australian Business Numbers (ABNs) and optional contractor/trade licence numbers for tax invoicing and business verification, we do not adopt any government-related identifier of an individual as our own system identifier.
* **APP 10 & APP 11 (Quality, security, and retention):** Set out in *"Security & Data Breach Notification"* and *"Data Retention & De-identification"*.
* **APP 12 & APP 13 (Access and correction):** Set out in *"Accessing, Correcting & Deleting Your Personal Information"*.

---

# Information We Collect

"Personal Information" has the meaning given in the Privacy Act: information or an opinion about an identified individual, or an individual who is reasonably identifiable. Depending on how you interact with the Platform, we collect the following categories of information.

## Service Providers & Team Members

* **Account & Contact Details:** Full name, email address, mobile phone number, login credentials (hashed), OAuth sign-in identifiers (Google or Sign in with Apple), and notification preferences.
* **Business & Tax Details:** Trading name(s), legal entity name, 11-digit Australian Business Number (ABN) and ABR entity status/type, GST registration status (synchronised across workspaces sharing the same ABN), optional contractor/trade licence number (displayed on Public Provider Pages, Quote Links, Invoice Links, and PDF receipts when entered), business address, service radius, and custom Provider Terms.
* **Team, Scheduling & Costing Details:** Team Member names, email addresses, phone numbers, assigned workspace roles (`owner`, `manager`, `dispatcher`, `worker`, `accountant`), shift availability, job assignments, external calendar sync links, and internal job costing metadata (such as hourly labour rates, job durations, worker counts, travel distances, and fee breakdowns).
* **Worker Field & GPS Location Data:** When a Service Provider or Team Member triggers **Clock In**, **Clock Out**, or an **"On My Way"** arrival alert in our mobile App or web browser, we collect the timestamp and the **device's point-in-time GPS coordinates** (`latitude` and `longitude`) to log job attendance and calculate live driving ETA via Mapbox. We do **not** continuously track worker GPS location in the background when the app is idle.
* **Payout, Expense & Accounting Records:** Stripe Connected Account ID, payout readiness status, bank account last-4 digits/summary metadata returned by Stripe, weekly payout batch records, uploaded business expense records and receipt images/PDFs (`expense-receipts`), financial summaries, and Tax & BAS ledger exports. *(Full identity verification documents and full bank account credentials for payouts are collected and stored directly by Stripe Connect, not on Help Nearby's servers.)*
* **Claim Verification Documents:** Where a business owner claims an Unclaimed Listing via manual review rather than instant email verification, we collect the supporting ownership proof document uploaded to our private `claim-documents` storage bucket.
* **AI Configuration & Audit Logs:** Brand voice presets, sample message exemplars, business rules/policies, scoped OAuth/MCP client names, permission scopes and token hashes, Standing Rule configurations, and command approval/undo history.

## Customers & Direct Clients

* **Contact & Identity Details:** Name, email address, phone number (normalised to E.164 format where applicable), company/agency name, additional linked contacts, and (for commercial clients or tax invoices of AUD \$1,000 or more) Customer ABN.
* **Property, Enquiry & Site Access Details:** Service property address(es), suburb, postcode, coordinates, contact roles (e.g., homeowner, tenant, landlord, property manager), structured enquiry intake details (such as service type, frequency, property room counts, and special requests), and site access instructions (such as parking notes or lockbox/gate codes entered by you or your Service Provider).
* **Quote, Job, Recurring Series & Invoice Records:** Quote packages and add-ons viewed or selected, decline reasons (if provided), typed full-name electronic signature, timestamped confirmation of agreement to Terms & Conditions together with a frozen snapshot of the Provider Terms text/URL (`approval_snapshot`), recurring job schedules, job checklists, arrival/before and completion/after job verification photos, tax invoices, credit notes (labelled as **Adjustment Notes** where GST-registered), payment method type (`Card`, `Bank transfer`, `Cash`), Stripe PaymentIntent references, receipt dispatch timestamps, and PDF receipts.
* **Saved Cards (Registered Customer Accounts Only):** Stripe Customer ID and tokenised payment method references (`stripe_pm_id`). **Help Nearby never sees or stores raw credit/debit card numbers or CVV codes**—all card credentials are handled directly by Stripe.
* **Reviews & Support Enquiries:** Verified customer ratings and review comments, dispute evidence uploads, and messages submitted via `/contact` or support email.

## Sensitive Information

We do **not** intentionally collect Sensitive Information (such as racial or ethnic origin, political opinions, religious beliefs, sexual orientation, health or biometric data, or criminal records). Service Providers must not enter Sensitive Information about Customers into CRM notes or upload job photos depicting sensitive personal/medical items. If a business ownership document uploaded during a profile claim incidentally displays a government ID photo, access is restricted to authorised admin reviewers and deleted in accordance with our 90-day claim-document retention rule below.

## Analytics, Cookies & Zero Tracking on Client Links

* **Zero Tracking on Client Links (`/e/*`, `/i/*`, `/b/*`, `/jobs/t/*`, and `/quote-requests/t/*`):** Help Nearby **completely blocks** PostHog analytics and session recording, Google Tag Manager, Vercel Analytics, and marketing event beacons on Customer Quote Links (`/e/...`), Invoice Links (`/i/...`), booking links (`/b/...`), job tracking links (`/jobs/t/...`), and quote request links (`/quote-requests/t/...`). Only strictly necessary technical functionality required to render the page and process Stripe payments runs on those links.
* **Public Marketing & Provider Pages (With Opt-Out Banner):** On our public marketing and Public Provider Pages (excluding the zero-tracking client links above and authenticated Studio/account/admin pages), we use analytics tools—including **PostHog** (with input masking enabled: `maskAllInputs: true`), **Google Tag Manager**, and **Vercel Analytics**—to measure page performance, feature interest, and usability. Visitors on public pages are presented with an **analytics opt-out banner** that stores their preference locally (`hn_analytics_consent` in browser storage) and immediately disables PostHog capturing/session replay, Google Tag Manager, and Vercel Analytics when opted out.
* **Essential Cookies:** Authenticated routes use strictly necessary `httpOnly` session and workspace cookies (such as Supabase auth session cookies, `hn-provider-user`, active business selection, and guest verification tokens where applicable) to keep your session secure.

---

# CRM Client Data & Data Imports

## Our Role When Service Providers Upload Client Information

Provider Studio functions as a B2B cloud CRM for independent Service Providers. Service Providers may enter Customer, enquiry, job, and property records manually or import existing records in bulk (via CSV, Excel `.xlsx`, JSON, or exports from ServiceM8, Tradify, Jobber, Xero, or Google Contacts), including multi-contact client records (homeowners, tenants, landlords, property managers), enquiries, historical jobs with invoice/payment status, services, checklists, policies, and expenses.

When Help Nearby stores and processes **Provider Client Data** on behalf of a Service Provider:

* we act strictly as a software service provider on the Service Provider's instructions;
* we **never** sell Provider Client Data, combine it into a public lead-resale database, or use it to advertise competing Service Providers to those Customers; and
* we require the Service Provider (under our Terms of Service) to ensure they have lawful authority and have given any collection notices required under APP 5 before uploading a Customer's or tenant's details or triggering SMS/email notifications.

If a Service Provider sends you a Quote Link or Invoice Link through Help Nearby and you later choose to sign in or create a Help Nearby Customer Account using the same email address, your past quotes, jobs, and GST receipts associated with that email will be accessible in your Customer Account history.

---

# Publicly Sourced Information & Unclaimed Listings

Help Nearby maintains a curated set of informational **Unclaimed Listings** on Public Provider Pages compiled from publicly available business sources (such as Google Business Profiles / Google Places API, public business websites respecting `robots.txt`, and the Australian Business Register). Automated scraping ingestion crons and unsolicited unclaimed-listing quote outreach emails are currently paused by default while consumer marketplace discovery is paused.

* **What public data is displayed:** Public business/trading name, general suburb/address, publicly listed business phone/email/website, summarised service descriptions, and attributed public rating counts (excluding third-party review text). Quote-request forms are hidden on Unclaimed Listings.
* **How we comply with APP 3 & APP 4:** We filter out non-relevant businesses, discard raw crawled webpage text (`crawl_page_contents`) once structured service facts are extracted, and never use scraped contact details to send unsolicited marketing blasts.
* **Your rights (Free Claim, Correction, or 7-Day Removal):** If your business appears on an Unclaimed Listing, you may **claim it for free** to edit or control the page, or email [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au) with *"Business Removal Request"* in the subject line to have the listing corrected or **permanently removed within 7 days**. Removed businesses are added to an internal suppression ("do not re-scrape") list so they are not re-published in future refreshes.

---

# How We Collect Personal Information

We collect Personal Information:

* **Directly from you** when you sign up, configure a Business Workspace, verify your ABN, connect Stripe, approve a Quote Link, pay an Invoice Link, submit a review, or contact support;
* **From your Service Provider or Business Workspace administrator** when a Service Provider adds or imports you as a CRM Client, enquiry, property contact, or Team Member;
* **From your authorised External AI Client** when a Business Workspace owner uses a connected MCP AI assistant to propose or execute CRM, scheduling, invoicing, or expense actions;
* **Automatically from your device** when you trigger field GPS actions (`Clock In`, `Clock Out`, `On My Way`) or browse public pages where analytics have not been opted out; and
* **From third-party verification and public sources**, including Stripe Connect (payout readiness/payment status), the Australian Business Register (ABN status and legal entity name), and public business directories/websites (for curated Unclaimed Listings only).

Where Personal Information is mandatory to provide a feature (such as an ABN for payouts or your full name to sign a Quote Link), failing to provide it means we cannot complete that transaction or onboarding step.

---

# Why We Collect & Use Personal Information

We collect, hold, and use Personal Information for the following purposes:

* **Operating Provider Studio & Public Pages:** Creating and managing Accounts and multi-business workspaces, generating Quote Links and Invoice Links, recording quote approvals (including frozen Provider Terms snapshots) and deposits, scheduling single and recurring jobs, managing team assignments and calendar links, capturing field checklists/timers/job costing/before-and-after photos, generating ATO-formatted tax invoices/adjustment notes/PDF receipts, and compiling financial summaries and Tax & BAS exports.
* **Transactional Notifications:** Sending quote links, single or batch invoice links, payment receipts, overdue reminders, booking updates, push notifications, and live Twilio *"On My Way"* arrival ETA SMS messages.
* **Payments, 7-Day Payouts & Fraud Prevention:** Facilitating online card/wallet payments, executing weekly Wednesday payout batches via Stripe Connect, reconciling transfers, investigating chargebacks or payment disputes, and preventing fraud or unauthorised access.
* **AI Workflow Context & Scoped Execution (Where Enabled by a Business):** Compiling structured Business World Model context, enforcing risk-tier approval queues and Standing Rules, and executing scoped operational MCP tools authorised by the Business Workspace owner.
* **Platform Security, Analytics & Legal Compliance:** Debugging errors, improving public website usability (subject to opt-out and excluding client links), maintaining append-only security/command audit logs, and complying with Australian tax and regulatory obligations.

## Direct Marketing & Spam Act Compliance (5-Business-Day Opt-Out)

Help Nearby will only send you Help Nearby marketing emails (such as product updates, new Studio features, or tips) where you have **expressly opted in** (for example, via our unchecked marketing consent checkbox during sign-up or in Account settings) or where otherwise permitted under APP 7 and the *Spam Act 2003* (Cth).

Every marketing email sent by Help Nearby includes:

* clear sender identification (**Help Nearby Pty Ltd**, ABN 97 692 636 963 / ACN 692 636 963, Unit 2201, 10 Atchison Street, St Leonards NSW 2065, Australia); and
* a functional, free, **no-login HMAC-signed unsubscribe link** (`/unsubscribe`) and RFC 8058 one-click `List-Unsubscribe` email header.

You can opt out at any time by clicking the unsubscribe link in any marketing email, using your email client's one-click unsubscribe button, toggling marketing preferences in Account settings, or emailing [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au). **All unsubscribe requests are actioned immediately (and always within 5 business days).** Opting out of marketing does not stop essential transactional emails (such as security codes, payment receipts, or material policy notices).

---

# Automated Decision-Making & AI Transparency

In compliance with **Australian Privacy Principles 1.7–1.9** (*Privacy Act 1988* (Cth), effective 10 December 2026), this section sets out how Help Nearby uses computer programs, rules engines, and artificial intelligence involving Personal Information in ways that may affect individuals' rights or interests.

## Kinds of Personal Information Used by Automated Programs

Depending on the workflow, our automated programs process:

* Service Provider business details, ABN/GST settings, optional contractor licence numbers, service catalogue prices, brand voice rules, and Standing Rule thresholds;
* Customer names, contact details, property addresses, enquiry intake details, quote expiry timestamps, and invoice due dates/balances;
* payment authorisation, failure counts, and Stripe verification flags; and
* publicly available business website excerpts and Google Place metadata (for Unclaimed Listings only).

## Decisions Made Solely by Computer Programs

The following operational actions occur automatically based on deterministic software rules when their conditions are met:

* **Quote Link Expiration:** Automatically transitioning unapproved Quote Links to `expired` once their stated expiry timestamp passes, preventing late acceptance at outdated prices.
* **Standing-Rule Auto-Execution (Opt-In Only):** Where a Business Workspace owner has explicitly enabled a **Standing Rule** (for example, auto-drafting quotes or sending polite overdue invoice reminders below a specified AUD dollar limit), our command governance engine automatically executes matching untainted commands within those owner-set limits and logs a reversible audit entry.
* **Recurring Schedule & Card Failure Safeguards:** Automatically pausing a recurring job payment series after **3 consecutive failed card authorisation attempts** to prevent repeated dishonour fees, and blocking payouts automatically until `stripe_payouts_enabled` is confirmed by Stripe.
* **Account Deletion Pre-Checks:** Automatically blocking self-service Account deletion while active/disputed bookings, active jobs, unpaid issued invoices, or pending/processing payouts exist, and automatically suppressing secondary trading-name profiles upon completed owner Account deletion.
* **Legacy Booking Timers (Where Applicable):** Auto-expiring unaccepted legacy booking requests after 24 hours (releasing any card hold) and auto-completing undisputed legacy bookings 3 days after completion confirmation is requested.

## Decisions Substantially and Directly Assisted by Computer Programs (With Human Oversight)

* **External AI Assistant Integrations (Remote MCP):** When a Service Provider connects an External AI Client (such as Claude or ChatGPT) via `/api/mcp`:
  * **Deterministic Quote & Compliance Checks:** Our platform compiles business and client context to calculate deterministic quote totals, GST splits, ATO \$1,000 buyer-ABN checks, and non-blocking residential building/liability compliance warnings.
  * **Approval-Queued Proposals:** Proposal tools (drafting/sending quotes, converting enquiries, drafting variations/invoices, rescheduling visits, recording offline payments, sending overdue reminders, proposing governed rules, and bulk imports) queue in **Activity & Approvals** for human owner confirmation by default (unless covered by an explicit untainted Standing Rule).
  * **Owner-Scoped Direct Operational Tools:** Where a Business Workspace owner grants write scopes (`write:clients`, `write:jobs`, `write:invoices`, `write:business`, `write:rules`) to their External AI Client, designated operational MCP tools (such as creating/updating CRM clients, enquiries, jobs, recurring series, team assignments, calendar pushes, expenses, service templates, public profile settings, or sending single/batch invoices and receipts) execute directly under the Business Workspace owner's delegated session and scope permissions, subject to human oversight within the External AI Client and Workspace audit history.
* **Public Business Profile Enrichment (When Enabled):** For curated Unclaimed Listings, Google Gemini models (`generativelanguage.googleapis.com`) have been used to summarise publicly crawled business service information with source citations, subject to quality-gate validation and administrative takedown controls (automated ingestion crons are currently paused by default).
* **Service & Context Matching:** Lexical matching and local vector embeddings (`gte-small`) may be used to match relevant services and context slices within Provider Studio and public profiles.

## Requesting Human Review or Explanation

You may contact [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au) at any time to request further information about how an automated workflow operated on your Account or to request **human review** of any automated restriction, hold, or decision affecting you.

---

# When We Disclose Personal Information & Overseas Transfers

## Disclosures Needed to Operate the Platform

We disclose Personal Information only as reasonably necessary for the purposes set out in this Policy, including:

* between a **Service Provider** (and authorised Team Members) and their **Customer** in connection with an Enquiry, Quote, Job, or Invoice;
* to **tokenised link recipients**: please note that Quote Links (`/e/<token>`) and Invoice Links (`/i/<token>`) are bearer-style URLs designed for zero-login convenience, meaning anyone with whom you or your Service Provider share that unique URL can view the quote/invoice summary, client display name, property address, optional provider licence number, and downloadable PDF receipt URL;
* to our infrastructure, payment, communications, mapping, and analytics **sub-processors** listed below;
* to **External AI Clients** (such as Anthropic Claude or OpenAI ChatGPT) **only where** a Service Provider explicitly authorises that AI client via OAuth 2.1 or an MCP connection key for their Business Workspace; and
* where required or authorised by Australian law, court order, or to prevent a serious threat to life, health, or safety.

## Overseas Disclosures & Third-Party Processors (APP 8)

To deliver a reliable cloud platform, we use reputable technology providers—several of which process or store data in overseas jurisdictions (primarily the **United States**, **Ireland/European Union**, and global CDN regions):

* **Supabase Inc.** (United States / AWS cloud regions) — Postgres database hosting, authentication, file storage buckets, and edge runtime embeddings; [https://supabase.com/privacy](https://supabase.com/privacy)
* **Vercel Inc.** (United States & global edge network) — web application hosting, serverless execution, and Vercel Analytics (disabled on zero-tracking client links and when opted out); [https://vercel.com/legal/privacy-policy](https://vercel.com/legal/privacy-policy)
* **Stripe Payments Australia Pty Ltd & Stripe Inc.** (Australia, United States, Ireland) — online card/wallet payments, Stripe Connect KYC, weekly payouts, and BECS bank debits; [https://stripe.com/au/privacy](https://stripe.com/au/privacy)
* **Resend Inc.** (United States) — transactional and opt-in marketing email delivery; [https://resend.com/legal/privacy-policy](https://resend.com/legal/privacy-policy)
* **Twilio Inc.** (United States) — transactional *"On My Way"* arrival ETA SMS delivery; [https://www.twilio.com/en-us/legal/privacy](https://www.twilio.com/en-us/legal/privacy)
* **Mapbox Inc.** (United States / EU) — address geocoding, static map rendering, and driving ETA calculations; [https://www.mapbox.com/legal/privacy](https://www.mapbox.com/legal/privacy)
* **LocationIQ (Unwired Labs)** (United States — `us1.locationiq.com`) — Australian address autocomplete; [https://locationiq.com/privacy](https://locationiq.com/privacy)
* **PostHog Inc.** (United States — `us.i.posthog.com`) — public-page product analytics and input-masked session replay (completely blocked on `/e/*`, `/i/*`, `/b/*`, `/jobs/t/*`, and `/quote-requests/t/*`, with an opt-out banner on public pages); [https://posthog.com/privacy](https://posthog.com/privacy)
* **Google LLC** (United States & global) — Google OAuth sign-in, Google Tag Manager on public pages (blocked on client links and when opted out), Google Places API, and Google Gemini API (used only on publicly sourced Unclaimed Listing text); [https://policies.google.com/privacy](https://policies.google.com/privacy)
* **Apple Inc.** (United States & global) — Sign in with Apple on our iOS App; [https://www.apple.com/au/legal/privacy/](https://www.apple.com/au/legal/privacy/)
* **Expo (650 Industries Inc.)** (United States — `exp.host`) — mobile push notification routing; [https://expo.dev/privacy](https://expo.dev/privacy)
* **Australian Business Register (ABR)** (Australia — `abr.business.gov.au`) — Australian government ABN verification (domestic disclosure).

**How we protect overseas disclosures:** Under APP 8.1, we take reasonable steps to ensure our overseas sub-processors handle Personal Information consistently with the APPs—including executing data processing terms, requiring TLS encryption in transit and AES-256 encryption at rest, scoping data to the minimum needed, and selecting vendors subject to robust binding frameworks (such as EU Standard Contractual Clauses, GDPR adequacy, or the EU-US Data Privacy Framework).

**User-Connected External AI Clients & Calendars:** Where a Business Workspace owner chooses to connect an External AI Client (e.g., Anthropic, OpenAI) via MCP/OAuth or links an external calendar (Google, Apple, Outlook), data transmitted to that external service is disclosed at the Business Workspace owner's explicit direction and governed by that external provider's terms and overseas data practices.

---

# Security & Data Breach Notification

## Technical and Organisational Safeguards

We implement technical, administrative, and access controls to protect Personal Information from misuse, interference, loss, and unauthorised access, modification, or disclosure (APP 11.1), including:

* TLS 1.2+ encryption for all data in transit and AES-256 encryption at rest;
* Postgres Row-Level Security (RLS), tenant-isolated business schemas, HMAC-signed session cookies and unsubscribe tokens, and SHA-256 hashed public quote/invoice and MCP tokens;
* least-privilege role-based access (`owner`, `manager`, `dispatcher`, `worker`, `accountant`) and append-only command audit logs; and
* SSRF protections and constant-time service-role authentication on internal backend functions.

## Notifiable Data Breaches (NDB Scheme)

Under Part IIIC of the *Privacy Act 1988* (Cth), if we suspect an eligible data breach has occurred, we will promptly contain the incident, complete a reasonable and expeditious assessment within **30 days**, and—where the breach is likely to result in serious harm to any individual—notify affected individuals and the **OAIC** with clear details of the breach, the kinds of information involved, our remedial actions, and recommended protective steps.

---

# Data Retention & De-identification

We retain Personal Information only for as long as reasonably necessary for the purposes described in this Policy or as required by Australian law (APP 11.2), after which we securely delete or de-identify it:

* **Invoices, Adjustment Notes, Receipts, Payouts, Job Records & Expenses:** **7 years** from transaction or financial year end to satisfy Australian Taxation Office (ATO) and *Corporations Act 2001* (Cth) financial record-keeping obligations (including supporting job photos and quote approval snapshots).
* **Profile Claim Proof Uploads (`claim-documents`):** Deleted within **90 days** after claim verification or rejection is finalised (unless required for an active legal dispute).
* **Account & CRM Workspace Profiles:** Retained for the life of the active Account/Business Workspace, and deleted or de-identified within **90 days** of Account deletion (except records subject to the 7-year statutory tax/financial retention period above).
* **Security, Audit & Technical Logs:** Up to **2 years** for security monitoring, audit integrity, and fraud prevention.
* **Marketing Consent & Unsubscribe Suppression Logs:** Retained as needed to prove historical consent and permanently honour opt-out and do-not-rescrape requests.
* **Disaster Recovery Backups:** Encrypted database backups automatically roll off within **90 days**.

---

# Children & Minors

The Platform is intended strictly for individuals aged **18 years and older**. We do not knowingly collect Personal Information from anyone under 18. If a parent or guardian believes a child under 18 has provided Personal Information to us, please email [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au) and we will promptly delete it.

---

# Accessing, Correcting & Deleting Your Personal Information

## Access (APP 12) & Correction (APP 13)

You have the right to request access to the Personal Information we hold about you and to request correction of any inaccurate, out-of-date, incomplete, irrelevant, or misleading information:

* **Self-service:** Account holders can view and update their profile, business details, marketing preferences, and accounting/context exports directly in Account or Provider Studio settings.
* **Written requests:** Email [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au) with *"Privacy Access Request"* or *"Privacy Correction Request"* in the subject line. We may verify your identity before releasing records.
* **Timeframe & cost:** We respond within **30 days** at **no charge** for making a request or correcting information. If we lawfully refuse access or correction under APP 12.3 or APP 13, we will give you written reasons, offer to attach a statement of disputed accuracy under APP 13.4 where applicable, and explain how to complain to the OAIC.

## Account Deletion

Registered Users may delete their Account via **Profile / Account Settings -> Delete Account** (on web or mobile) or by emailing [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au). Self-service deletion is paused only while any owned workspace or Customer Account has **active, held, or disputed bookings**, **active or in-progress jobs**, **unpaid issued invoices**, or **pending/processing weekly payouts**. Upon deletion, your login is removed, any secondary trading-name profiles under your ownership are automatically suppressed, and Personal Information is deleted or de-identified in accordance with the *"Data Retention & De-identification"* schedule above.

---

# Updates to This Privacy Policy

We may update this Privacy Policy to reflect changes in our Platform, sub-processors, or Australian privacy law. For material changes (such as new collection purposes, new categories of Personal Information, or new overseas disclosures), we will update the *"Last updated"* date above and provide Account holders with at least **30 days' advance notice** via email and/or prominent in-app notice (unless an immediate update is required by law or urgent security needs). Prior versions remain viewable in our public `/legal/privacy-policy` version timeline.

---

# Privacy Enquiries & Complaints

If you have any questions about this Privacy Policy, wish to exercise your APP rights, or believe we have breached the Australian Privacy Principles, please contact our Privacy Officer:

**Privacy Officer — Help Nearby Pty Ltd** \
Unit 2201, 10 Atchison Street \
St Leonards NSW 2065, Australia \
Email: [contact@helpnearby.com.au](mailto:contact@helpnearby.com.au)

**How we handle complaints:**

1. We will acknowledge receipt of your written privacy complaint within **7 business days**.
2. We will investigate the matter and provide a written decision (including reasons and any remedial steps) within **30 days** (or notify you if a complex investigation reasonably requires additional time).
3. There is **no fee** for lodging or investigating a privacy complaint.

**External Escalation to the OAIC:** If you are dissatisfied with our response, or do not receive a response within 30 days, you may lodge a complaint with the **Office of the Australian Information Commissioner (OAIC)**:

* **Website:** [https://www.oaic.gov.au/privacy/privacy-complaints](https://www.oaic.gov.au/privacy/privacy-complaints)
* **Phone:** 1300 363 992
* **Email:** [enquiries@oaic.gov.au](mailto:enquiries@oaic.gov.au)

*(Note: Statutory civil claims for serious invasions of privacy under Schedule 2 to the Privacy Act are pursued through the courts rather than the OAIC.)*

---

*End of Privacy Policy*
