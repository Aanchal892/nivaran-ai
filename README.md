# NivaranAI — Grievance Root-Cause Intelligence & Repeat-Complaint Prevention

A lightweight, static civic-analytics prototype for the Madhya Pradesh CM Helpline 181 / Public Service Management Department context.

## Run locally
No build step, API key, server, or package installation is required.

1. Download/extract the project.
2. Open `index.html` in a modern browser, or serve this folder with any static host.
3. Deploy the folder to GitHub Pages, Netlify, or Vercel.

The Tailwind CSS and Chart.js libraries are loaded from public CDNs; an internet connection is needed for those presentation dependencies. The application itself has no backend calls.

## What's included
- Executive KPI overview, trend banner, monthly trend and resolution-quality charts.
- Six explainable operational root-cause clusters.
- District hotspot intensity matrix and district/department charts.
- Officer intervention workbench with approve, in-progress, and field-outcome feedback controls.
- Client-side grievance similarity demo with Hindi, Hinglish and English sample presets.
- 10-week pilot blueprint for Water Supply/PHE and Electricity/MPMKVVCL across Bhopal, Indore and Jabalpur.
- 54 synthetic, de-identified grievance records.

## Architecture
- `index.html` — semantic HTML shell, responsive layout, Tailwind CDN, Chart.js CDN.
- `data.js` — preloaded synthetic records in `window.NIVARAN_RECORDS`.
- `clusters.js` — explainable cluster catalogue in `window.NIVARAN_CLUSTERS`.
- `app.js` — navigation, filtering, metrics, charts, keyword similarity, and local officer-demo state.

The browser holds the demo state in memory only. Refreshing the page resets simulated interventions and feedback.

## Problem alignment
The prototype shifts the unit of analysis from an individual ticket to a recurring service-delivery failure. It makes root-cause groupings inspectable, surfaces repeated/reopened complaints and weak resolution-quality signals, and connects each cluster to a concrete preventive action. The analyzer shows nearest sample tickets and a cluster match so an officer can validate the recommendation.

## Synthetic-data and analytics caveats
**This is a demonstration, not an official MP Government system.** All 54 records, ticket IDs, timestamps, sample texts, trend alert values, KPI values, locations, quality scores, and pilot targets are synthetic/illustrative. No live CM Helpline 181, PHE, MPMKVVCL, municipal, PDS, or PWD data is accessed. The +180% alert is a fixed demo scenario, not a measured live spike.

The current analyzer uses lightweight token overlap/Jaccard similarity plus bilingual keyword rules. It is not a production multilingual embedding model, cannot establish that two complaints concern the same asset/household, and may miss paraphrases or transliteration variants. Cluster assignment and recommended action are decision-support suggestions and require officer validation.

## Production hardening checklist
Before any government deployment:
1. Obtain lawful authority, data-sharing agreements, purpose limitation, retention rules, and a documented privacy impact assessment.
2. Integrate only through approved CM Helpline / departmental APIs; use least-privilege role-based access, MFA, audit logs, encryption in transit/at rest, and district-level data controls.
3. Replace synthetic data with quality-checked, de-identified records; keep direct identifiers out of model features and demo exports.
4. Establish a governed taxonomy and field-verified asset/location master (ward, feeder, transformer, pipeline segment, FPS, road stretch).
5. Validate multilingual matching on representative Hindi, Hinglish, and English test sets; measure precision/recall, false duplicate rates, drift, and subgroup performance.
6. Use human-in-the-loop review, evidence-backed closure, appeal/correction workflows, and safeguards against automatic denial or closure of citizen grievances.
7. Move any LLM integration behind a secured server-side proxy. **Never put a Gemini or other provider secret in browser JavaScript or a static HTML file.** This prototype's optional key field is intentionally inert and sends/stores nothing.
8. Define baseline and comparison wards before the pilot; report measured outcomes with confidence intervals rather than treating proposed targets as achieved results.

## Proposed 10-week pilot
- Weeks 1–2: data governance, baseline, data dictionary, access and nodal officers.
- Weeks 3–4: validate five highest-volume root causes with field teams.
- Weeks 5–7: run interventions in Bhopal, Indore and Jabalpur for water and electricity services.
- Weeks 8–9: compare repeat rate, reopen rate, SLA compliance and evidence-backed closure against baseline/comparison wards.
- Week 10: independent review and scale/no-scale decision.

Proposed targets: 20% relative reduction in repeat complaints, 25% relative reduction in reopen rate, +10 percentage-point SLA compliance, and at least 90% evidence-backed closure. These are hypotheses for evaluation, not promises.

## License / reuse
Prototype source is provided for evaluation and adaptation. Confirm applicable government procurement, security, accessibility, and data-governance requirements before operational use.
