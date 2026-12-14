<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img alt="Kuliberda Labs. Systems engineering for AI agents. Deterministic gates, local ML, human control. Trace: context, local / edge, verify gate, human gate, ship." src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p>
  <a href="https://kuliberda.ai"><strong>kuliberda.ai</strong></a> ·
  <a href="https://www.youtube.com/@KuliberdaLabs"><strong>YouTube</strong></a> ·
  <a href="https://www.linkedin.com/in/dawid-kuliberda"><strong>LinkedIn</strong></a> ·
  <a href="https://substack.com/@kuliberda"><strong>Substack</strong></a> ·
  Kraków, Poland
</p>

**Kuliberda Labs** is an independent AI systems and local ML engineering studio in Kraków, Poland, led by **Dawid Kuliberda**. We build production agent harnesses, deterministic verification gates, local Apple Silicon model pipelines, and hardened back-office automations for Polish businesses. Agents prepare drafts, run checks, and track deadlines; a person at the firm approves consequential actions.

Po polsku: wdrożenia i kontakt na [kuliberda.ai](https://kuliberda.ai), materiały wideo na [YouTube (@KuliberdaLabs)](https://www.youtube.com/@KuliberdaLabs) oraz eseje techniczno-biznesowe na [Substacku](https://substack.com/@kuliberda).

## Engineering focus

- **Deterministic agent harnesses and verification gates**: layered operating rules, sandboxed permission tiers, acceptance checks with negative controls, and crash-safe execution loops.
- **Local ML on Apple Silicon and Polish B2B benchmarks**: Mixture-of-Experts quantization, LoRA adapter fusion, and reproducible evaluation suites for Polish legal, finance, and PII-redaction workloads.
- **Truthful AI and mechanical quality scanners**: source-linked factual claims ledgers and zero-API-cost linters for copy, tailored documents, and FFmpeg video renders.
- **Hardened back-office workflows**: idempotent invoicing, bank reconciliation, Polish KSeF e-invoicing exception handling, and human-gated approvals.

## Selected repositories

| Repository | What it does | Verification |
|---|---|---|
| [onemanarmy-ai-agents](https://github.com/kuliberdalabs/onemanarmy-ai-agents) | Operating rules, acceptance gates with negative controls, sandboxed permission tiers, and recorded worker evaluations. | 319 unit tests and 6 shell pitfall reproducers (Python 3.11+, stdlib only), plus behavioral tier hold-tests. |
| [n8n-sme-workflows](https://github.com/kuliberdalabs/n8n-sme-workflows) | Back-office workflow templates for SMEs: invoicing, bank reconciliation, KSeF e-invoicing exceptions, lead intake, and SLA tracking. | 14 templates accepted through human review on [n8n Creators](https://n8n.io/creators/klabs/), hardened across [19 closed issues](https://github.com/kuliberdalabs/n8n-sme-workflows/issues?q=is%3Aissue+is%3Aclosed). |
| [honestcv-job-match](https://github.com/kuliberdalabs/honestcv-job-match) | Local job-offer matching and a deterministic claims ledger that flags unsupported statements in tailored CVs and cover letters. | 1,017 test cases, CI across Linux, macOS, and Windows; local execution, zero model calls. |
| [brand-writing-os](https://github.com/kuliberdalabs/brand-writing-os) | Portable Agent Skill combining brand voice guidelines with a factual claims ledger and a mechanical copy scanner (English and Polish packs). | Dependency-free Python scanner and skill validator with reproducible before/after fixtures. |

<details>
<summary>All 14 accepted n8n Creators workflow templates (live listings and source)</summary>

**Finance**

- `02` Invoice dunning: idempotent invoices and payment reminders. [n8n](https://n8n.io/workflows/18054-send-idempotent-invoices-and-payment-reminders-with-gmail-and-n8n-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/02-invoice-dunning)
- `06` Bank reconciliation: matches bank payments to invoices. [n8n](https://n8n.io/workflows/18420-reconcile-bank-payments-to-invoices-with-webhooks-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/06-bank-reconciliation)
- `07` KSeF exception desk: handles exceptions from Poland's e-invoicing system. [n8n](https://n8n.io/workflows/18704-handle-ksef-e-invoice-exceptions-with-webhooks-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/07-ksef-exception-desk)
- `14` CRM and invoicing reconciliation: keeps owner fields in sync across both systems. [n8n](https://n8n.io/workflows/19412-reconcile-crm-and-invoicing-owner-fields-with-https-apis-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/14-crm-invoicing-reconciliation)

**Client lifecycle**

- `01` Lead intake: qualifies and routes inbound leads. [n8n](https://n8n.io/workflows/17741-qualify-and-route-consulting-leads-with-openai-airtable-and-gmail/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/01-lead-intake)
- `08` Client onboarding saga: coordinates a multi-step onboarding. [n8n](https://n8n.io/workflows/18626-coordinate-client-onboarding-sagas-via-webhook-data-tables-and-gmail/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/08-client-onboarding-saga)
- `09` Booking lifecycle: replay-safe kickoff bookings in Google Calendar. [n8n](https://n8n.io/workflows/18741-create-replay-safe-client-kickoff-bookings-with-google-calendar-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/09-booking-lifecycle)
- `11` Quote and offer: fixed-price quotes with automatic delivery for eligible requests and human review for exceptions. [n8n](https://n8n.io/workflows/18873-send-fixed-price-client-quotes-with-approvals-using-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/11-quote-offer)
- `12` Client report: prepares report drafts in Gmail for review. [n8n](https://n8n.io/workflows/19006-create-replay-safe-client-report-gmail-drafts-with-webhooks-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/12-client-report-engine)

**Operations**

- `03` Document intake: classifies inbound documents and records target archive paths. [n8n](https://n8n.io/workflows/18351-classify-and-file-inbound-documents-with-gpt-4o-mini-and-gmail/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/03-document-intake)
- `04` Support triage: sorts tickets and drafts replies for a person to check. [n8n](https://n8n.io/workflows/17988-triage-support-tickets-and-draft-safe-replies-with-openai-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/04-support-triage)
- `05` Ops digest: a daily digest plus alerts on items left open too long. [n8n](https://n8n.io/workflows/18148-send-daily-ops-digests-and-age-based-anomaly-alerts-with-openai-and-gmail/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/05-ops-digest-alert)
- `10` Order status: order tracking with email alerts. [n8n](https://n8n.io/workflows/18823-track-secure-order-status-and-email-alerts-with-webhooks-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/10-order-status-tracker)
- `13` Complaint SLA: tracks complaint deadlines and escalations. [n8n](https://n8n.io/workflows/19315-track-complaint-slas-and-escalation-alerts-with-gmail-and-data-tables/) · [source](https://github.com/kuliberdalabs/n8n-sme-workflows/tree/main/workflows/13-complaint-sla-intake)

</details>

## Additional tooling

- **[video-agent-skills](https://github.com/kuliberdalabs/video-agent-skills)**: video inspection, scene and transition analysis, and render quality-control checks for FFmpeg workflows.

---

<img src="assets/OpenAI_Select_Partner_Badge.svg" alt="OpenAI Select Partner" width="120" align="right">

[kuliberda.ai](https://kuliberda.ai) · [YouTube](https://www.youtube.com/@KuliberdaLabs) · [LinkedIn](https://www.linkedin.com/in/dawid-kuliberda) · [Substack](https://substack.com/@kuliberda) · Kraków, Poland
