# Build a fictional new-hire onboarding page

[Employee onboarding automation](https://noca.ai/solutions/employee-onboarding/) is the Noca solution this demo belongs to. This repository holds a short prompt for a public page with fictional data. It does not connect to a live system.

## What the demo does

The page shows new hire Maya Cohen, a 6 April 2026 start date, the role Operations Coordinator, and a laptop. It shows a manager approval status. The Download button saves the record. It does not sign in to an HR system.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  page[Public page] --> change[Change the approval status]
  change --> file[Download onboarding record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change the approval status and download the onboarding record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=employee-onboarding-demo).

## The exact prompt

```text
Create a public employee onboarding page. Prefill new hire Maya Cohen, start date 6 April 2026, role Operations Coordinator, and equipment laptop. Show a manager approval status and a Download button for the record. No login and no HR system.
```

## How it works

The prompt asks for the page and the fictional records. Noca builds the page. This repository stores the prompt and the product links. It does not call an outside API. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live HR system?

No. Harbor Analytics GmbH, Northwind Labs, and Maya Cohen are fictional. Do not add a live HR system connection to this sample.

### What should happen when the approval status changes?

The page should download an updated onboarding record. A dialog with only Done is not enough for this demo.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, once a real connection exists. Do not paste a workspace URL into this repo.

### Why is there no local script?

A local script would not show the Noca solution. The published page is the demo.

### How is this different from the vendor onboarding demo?

The vendor demo is a supplier record. This demo is a new hire, with a start date, a role, and equipment.

## Related Noca products

- [Employee onboarding automation](https://noca.ai/solutions/employee-onboarding/)
- [AI Form Builder](https://noca.ai/ai-form-builder/)
- [E-Signature](https://noca.ai/e-signature/)
- [Document Generation](https://noca.ai/document-generation/)
- Solution: [Employee onboarding automation](https://noca.ai/solutions/employee-onboarding/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
