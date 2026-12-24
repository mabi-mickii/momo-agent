# Earning Project: Agent Handoff

**Purpose:** This file contains confirmed project goals, requirements, constraints, and approval rules. It is not the source of latest progress. Read the Build Log for the latest verified checkpoint and next step. This handoff is not permission to start a build, change settings, publish, spend, or contact anyone.

## The goal

One command starts a cloud-only automation for **digital products only**. The same workflow coordinates research, product selection, building, testing, approval, launch, marketing, payment and delivery. It does **not** use the same builder or tests for every product. The product chosen after research determines how it is built and sold.

## Agreed checkpoints

1. **Research first.** Deep-research current trends in India and international markets. Present at least five digital products with verified demand signals, dated sources, and an evidence-backed profit estimate. Separate observed sales or buyer activity from weaker signals such as listings. Show price, fees and other expected costs, and label unknowns or assumptions. Rank on market evidence, not Addu’s skills, anyone else’s skills, or what a preselected builder happens to support.
2. **Addu selects the products.** Pause at the shortlist. Addu can choose any number, including all. Do not build or narrow his choices automatically.
3. **Write a separate plan for each selection.** Use market and customer evidence for requirements, and authoritative technical sources for implementation. Define what the customer should receive, what must work, and how it will be tested before building. Map the resources, tools, integrations, permissions and owners; separate resource gathering, building and independent QA. Do not silently swap a product if a needed tool or permission is missing.
4. **Build, test, and show the product.** Generate the actual digital product within the automation where practical. Connect front end and back end when applicable. Run end-to-end tests, including failures and retries. A spreadsheet needs formula and edge-case checks; a web automation agent needs permission, session-expiry and changed-page checks. Show Addu a working preview and concrete test results, not just a plan. Fix defects and retest before resubmitting for approval.
5. **Launch only after Addu approves the preview.** Choose storefront, listings, integrations and marketing channels to fit the product and buyer. Facebook and Instagram are candidates, not defaults. Prepare and manage the approved posts and campaigns within that scope. Paid ads need a separate approved budget; product approval is not ad-spend approval.
6. **Deliver after confirmed payment.** Verify payment from the payment provider, then grant the download or activate access as appropriate. Retried or duplicate events must not deliver or grant access twice. Verify the buyer journey with a safe test before relying on it. Count only real, verified transactions as revenue.

## Build constraints

- **Cloud only, ₹0 upfront.** Prototype with free quotas and a manual command trigger. Check plan and quota limits before relying on a service. Paid AI or cloud plans can be considered after earnings begin. ₹2,000–₹4,000 was discussed as a rough milestone, not a hard gate or permission to spend.
- **No stack has been selected.** n8n and GitHub/Codespaces are candidates. For each chosen integration, explain the account needed, minimum permissions, exact action and a simple test. If a dependency blocks a stage, name the blocker and what would unblock it.
- **Keep the work easy to steer.** Record requirements, decisions, sources, what actually ran, proof, approval and next step. Compare each result with the agreed requirement before moving on. Tell Addu about changes that affect the outcome, cost or launch, in everyday language. Keep walkthroughs short and step by step. Handle routine technical choices without bouncing them back to him. Silence is not approval.

## Next required workflow step

When earlier projects are available, inspect them read-only and map their useful pieces to this workflow. Start with the existing research workflow. Verify what runs and what is only a draft; identify what can be reused, what needs repair and what is missing. Do not assume access or edit earlier projects. Record actual reuse and its destination in the Build Log. Bring Addu one concrete checkpoint at a time so he can correct the direction before work moves on.