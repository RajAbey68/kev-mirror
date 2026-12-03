# CISA KEV mirror

Machine-generated mirror of the CISA Known Exploited Vulnerabilities catalog.

- Source: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- Refreshed every 6 hours by `.github/workflows/update-kev.yml` (falls back to r.jina.ai when the runner IP is blocked by Akamai).
- Why: Hetzner datacenter IP ranges get HTTP 403 from www.cisa.gov, so FleetDM cannot sync the KEV feed directly.
- Raw URL: https://raw.githubusercontent.com/RajAbey68/kev-mirror/main/known_exploited_vulnerabilities.json
