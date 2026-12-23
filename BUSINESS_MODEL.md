# Business and sustainability model

## Purpose and assumptions

FUTMinna Campus Transit OSS is planned as an open-source shuttle tracking API and mobile client for Nigerian universities. The software is not yet implemented, so the options and figures below are planning assumptions for pilot validation, not current prices, revenue, or service commitments.

The model should fund reliable operations without making basic transit information inaccessible. Universities differ in fleet size, connectivity, procurement processes, and ability to operate software; a pilot should validate willingness to pay and actual support costs before any price is published.

## Strategies evaluated

| Consideration | Open-core | Managed service built on an open core |
| --- | --- | --- |
| What remains freely available | Core API and client; some advanced capabilities are reserved for a paid edition | The complete core platform remains available for self-hosting |
| Revenue | Commercial licenses for separately defined enterprise features, plus support and integration work | Hosting, onboarding, support plans, training, and custom integrations |
| University trade-off | Customers that need reserved features may depend on the vendor or pay to use them | Universities can choose vendor-operated hosting or operate the same core themselves |
| Main advantage | Potentially higher-value enterprise contracts | Lower adoption friction and a direct way to fund operations without withholding core features |
| Main risk | Community may see artificial feature restrictions; dual licensing requires clear rights to all relevant code | Hosting is operationally demanding and margins depend on connectivity, support, and infrastructure costs |

### Option A — Open-core

Release route, stop, timetable, and basic vehicle-status functionality under a clearly selected open-source license. Sell a separately maintained enterprise edition with capabilities such as SSO, audit logs, high-availability deployment tooling, and advanced fleet administration.

This model can fit institutions with formal procurement and security requirements, but only if the paid boundary is useful, sustainable, and documented. Do not move existing community features behind a paywall or make the free edition unreliable to create upgrade pressure. Publish a feature matrix and keep security fixes available to every edition.

### Option B — Managed service and support

Make the same core platform available for self-hosting and offer universities an optional vendor-operated deployment. Charge for the work and service around the software: deployment and migration, monitoring, backups, updates, support response commitments, operator training, and approved integrations.

This approach makes the value exchange visible and leaves universities with an exit path: they can export their data and self-host the published software. It requires local operational capacity, dependable hosting and connectivity, and clear contracts. A managed service must not be advertised as an SLA-backed service until staffing, monitoring, incident response, and service targets have been validated.

## Recommendation

Start with **Option B**, keeping the complete core open and charging for managed hosting and support. For early Nigerian university deployments, reducing procurement and operations effort is likely to be a clearer value proposition than withholding core features. It also allows student contributors and university teams to inspect, improve, and self-host the same software.

Use pilots to measure hosting and support costs, the effect of unreliable connectivity, procurement timelines, and willingness to pay. Consider a hybrid open-core offer only if several universities request distinct enterprise features and the project can explain, maintain, and secure a stable free core without weakening community participation.

## Initial pricing hypotheses

Validate prices in interviews and paid pilots; do not treat these illustrative ranges as market research or binding offers:

- **Pilot onboarding:** ₦500,000–₦2,000,000 per campus, depending on fleet setup, data migration, and operator training.
- **Managed hosting and standard support:** ₦1,500,000–₦4,000,000 per campus per year, scaled by fleet size, uptime needs, and support hours.
- **Optional services:** custom integrations, on-site training, and extended support quoted separately after scoping.
- **Connectivity and messaging:** disclose third-party charges separately or pass them through at cost; never imply SMS, mobile data, or cellular coverage is included without confirming it.

Before publishing a price list, build a per-campus cost model including hosting, backups, monitoring, support hours, connectivity, taxes, payment fees, and incident response. Offer a transparent self-hosting route so a university can compare service fees with its own operating costs.

## Intellectual property and licensing

Select and publish an explicit software license before accepting code intended for redistribution. The project should favor a single, clearly documented license for the core; an AGPLv3-or-later license is one candidate to evaluate because it addresses modified network services, but its obligations and suitability for the mobile client require legal review.

Contributors retain rights in their contributions and grant the permissions provided by the selected contribution terms. Do not promise commercial relicensing or claim ownership of community contributions unless the project has obtained the necessary rights through an explicit, reviewed agreement. If open-core is considered later, define the boundary prospectively, preserve the license of already released code, and document contributor rights before accepting code for dual licensing.

Protect project names and logos as branding, not as a way to restrict lawful use of the software. Publish third-party dependency notices and respect their licenses. A university's route, timetable, and operational data should remain under terms agreed with that university; the project should not claim ownership of customer data.

## Community trust, privacy, and accountability

- Keep core route and service information accessible without a paid account wherever practical.
- Publish a roadmap, release notes, feature matrix, service terms, and any pricing changes.
- Do not sell passenger data, expose individual travel histories, or use personal data for advertising.
- Collect the minimum data required; define retention, access controls, deletion, and incident procedures before a pilot.
- Make offline behavior and data freshness visible so users are not misled by stale vehicle positions.
- Let a university export its data in a documented format and end a managed-service agreement without losing access to the open-source code.
- Disclose when a feature, integration, or deployment is proprietary and avoid presenting it as part of the open-source core.

## Sustainability and rollout

1. Interview campus transport teams, shuttle operators, students, and accessibility stakeholders; validate workflows, connectivity, privacy expectations, and procurement constraints.
2. Run a small pilot with a written scope, data-protection responsibilities, incident contacts, success measures, and an exit/export plan.
3. Measure availability, position freshness, task completion, support effort, deployment cost, and adoption; publish aggregate results with the university's permission.
4. Revisit pricing and service capacity based on observed costs rather than speculative user or vehicle counts.
5. Use service revenue to fund maintenance, documentation, security reviews, contributor support, and infrastructure; publish a periodic summary of these priorities.

The project should only offer guaranteed service levels when it has the staffing, infrastructure, monitoring, and incident response needed to meet them.
