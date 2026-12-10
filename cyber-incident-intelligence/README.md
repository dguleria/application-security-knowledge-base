# Australian Cyber Exposure Intelligence

An evidence-led, static HTML research workspace for investigating publicly reported Australian cyber incidents.

## Open locally
Open [index.html](index.html) in a modern browser. No build step, backend, external JavaScript library or API key is required.

## Features
- Executive top-to-bottom incident model: threat → entry → trust boundary → asset → impact.
- JSON-importable incident register with search and sector filters.
- Attack-path reconstruction and explicit unknowns.
- Ten-Whys causal interrogation.
- Cross-incident pattern hypotheses and evidence completeness.
- Control-to-risk solution lab and 90-day implementation roadmap.
- Local-only research notes; no telemetry.

## Data quality and publication rules
The repository intentionally ships with an empty incident register. Populate it only with incidents that have been checked against primary disclosures. Keep confirmed facts, unknowns and analyst hypotheses separate. Record both incident and disclosure dates. Do not infer actor linkage or technical root cause from social posts, headlines or timing alone.

Recommended evidence order:
1. Company statements, ASX announcements, regulators, courts and government reports.
2. Reputable independent reporting and named incident-response analysis.
3. LinkedIn, Reddit, forums and threat-actor claims as leads only; independently corroborate before use.

## Incident JSON schema
Use `data/incidents.json` as the structured data template, or use the dashboard's **Download JSON template** action. Import JSON through the Incident Register tab.

## GitHub Pages
In repository settings, open **Pages**, select **Deploy from a branch**, choose `main` and `/ (root)` if publishing from the repository root. This dashboard currently lives in a subdirectory, so either configure a Pages workflow to publish this folder or move/copy the contents to the root when ready. No Pages setting has been changed by this commit.

## Research sources
- [Australian Cyber Security Centre](https://www.cyber.gov.au/)
- [OAIC Notifiable Data Breaches](https://www.oaic.gov.au/privacy/notifiable-data-breaches)
- [ASX](https://www.asx.com.au/)
- [Cyber Daily](https://www.cyberdaily.au/)
- [Reddit r/cybersecurity](https://www.reddit.com/r/cybersecurity/)
- [LinkedIn incident discussion search](https://www.linkedin.com/search/results/content/?keywords=Australia%20cyber%20incident)

## Disclaimer
This is an analyst research aid, not an official incident register or legal/forensic finding. Verify dates, scope, affected assets and causal claims before sharing externally.
