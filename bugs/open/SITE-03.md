<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 28 of the site's own links redirect before they arrive

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://www.logicgate.ai/platform: 301 to /platform/
- https://www.logicgate.ai/platform/frameworks/ccpa/: 301 to /solutions/frameworks/ccpa/
- https://www.logicgate.ai/platform/frameworks/gdpr/: 301 to /solutions/frameworks/gdpr/
- https://www.logicgate.ai/platform/frameworks/cis/: 301 to /solutions/frameworks/cis/
- https://www.logicgate.ai/resources/customer-stories/: 301 to /explore/customer-stories/
- https://www.logicgate.ai/platform/frameworks/hipaa/: 301 to /solutions/frameworks/hipaa/
- https://www.logicgate.ai/resources/reports/: 301 to /explore/reports
- https://www.logicgate.ai/transfer-mechanisms-site: 301 to /transfer-mechanisms-site/
- https://www.logicgate.ai/LogicGate-GRC-KPI-Playbook: 301 to /explore/resources/col/resource/the-strategic-role-o
- https://www.logicgate.ai/The-AI-Governance-Blueprint: 301, 301 to /resources/ebook/the-ai-governance-blueprint/
- https://www.logicgate.ai/information-security-overview/: 301 to /information-security-measures/
- https://www.logicgate.ai/platform/security/: 301 to /trust/
- https://www.logicgate.ai/contact-us/: 301 to /company/contact-us/
- https://www.logicgate.ai/logicgate-and-team-select: 301 to /explore/customer-stories/col/customer-story/case-study-team-sele
- https://www.logicgate.ai/internal-audit-case-study: 301 to /explore/customer-stories/col/customer-story/internal-audit-findi
- https://www.logicgate.ai/platform/frameworks/: 301 to /solutions/frameworks/
- https://www.logicgate.ai/resources/reports/logicgate-named-a-strong-performer-in-the-forrester-wave-third-party-risk-management/: 301, 301 to /resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/
- https://www.logicgate.ai/LogicGate_UCB-GRC-Maturity-Case-Study: 301 to /explore/customer-stories/col/customer-story/building-a-roadmap-f
- https://www.logicgate.ai/about-us/join-the-team/: 301 to /company/careers/
- https://www.logicgate.ai/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders: 301, 301 to /resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/
- https://www.logicgate.ai/TODO-request-demo: 301 to /TODO-request-demo/
- https://www.logicgate.ai/TODO-grc-agents: 301 to /TODO-grc-agents/
- https://www.logicgate.ai/platform/risk-cloud-quantify/: 301 to /resources/brochures/risk-cloud-quantify/
- https://www.logicgate.ai/api-troubleshooting-guide/: 301 to /developer/api-troubleshooting-guide/
- https://www.logicgate.ai/developer/riskrecon-risk-cloud-connector/: 301 to /platform/integrations/riskrecon/
- https://www.logicgate.ai/platform/applications/data-subject-consumer-rights-requests/: 301 to /platform/applications/data-subject-consumer-rights-requests-application/
- https://www.logicgate.ai/developer/kotlin-at-logicgate/: 301 to /developer/
- https://www.logicgate.ai/Framework-Compliance-Is-the-Backbone-of-Your-Business: 301, 301 to /resources/ebook/framework-compliance-is-the-backbone-of-your-business/

## Items expected open

- `SITE-03-011f5049` /platform/frameworks/: redirects (301) to https://www.logicgate.ai/solutions/frameworks/ (since 2026-12-18)
- `SITE-03-09ab2323` /information-security-overview/: redirects (301) to https://www.logicgate.ai/information-security-measures/ (since 2026-12-18)
- `SITE-03-0d1dbedd` /platform/frameworks/hipaa/: redirects (301) to https://www.logicgate.ai/solutions/frameworks/hipaa/ (since 2026-12-18)
- `SITE-03-1fa906cc` /resources/customer-stories/: redirects (301) to https://www.logicgate.ai/explore/customer-stories/ (since 2026-12-18)
- `SITE-03-2462c951` /resources/reports/logicgate-named-a-strong-performer-in-the-forrester-wave-third-party-risk-management/: redirects (301) to https://www.logicgate.ai/resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/ (since 2026-12-18)
- `SITE-03-2d1eaf74` /platform/security/: redirects (301) to https://www.logicgate.ai/trust/ (since 2026-12-18)
- `SITE-03-39f2e087` /TODO-grc-agents: redirects (301) to https://www.logicgate.ai/TODO-grc-agents/ (since 2026-12-18)
- `SITE-03-5991ce3f` /internal-audit-case-study: redirects (301) to https://www.logicgate.ai/explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k (since 2026-12-18)
- `SITE-03-7e79d09e` /The-AI-Governance-Blueprint: redirects (301) to https://www.logicgate.ai/resources/ebook/the-ai-governance-blueprint/ (since 2026-12-18)
- `SITE-03-8220d51e` /platform: redirects (301) to https://www.logicgate.ai/platform/ (since 2026-12-18)
- `SITE-03-87215610` /platform/risk-cloud-quantify/: redirects (301) to https://www.logicgate.ai/resources/brochures/risk-cloud-quantify/ (since 2026-12-18)
- `SITE-03-91a8c634` /platform/frameworks/cis/: redirects (301) to https://www.logicgate.ai/solutions/frameworks/cis/ (since 2026-12-18)
- `SITE-03-94deeebf` /contact-us/: redirects (301) to https://www.logicgate.ai/company/contact-us/ (since 2026-12-18)
- `SITE-03-ab5e4012` /platform/frameworks/ccpa/: redirects (301) to https://www.logicgate.ai/solutions/frameworks/ccpa/ (since 2026-12-18)
- `SITE-03-ad7041a4` /TODO-request-demo: redirects (301) to https://www.logicgate.ai/TODO-request-demo/ (since 2026-12-18)
- `SITE-03-af643d56` /Framework-Compliance-Is-the-Backbone-of-Your-Business: redirects (301) to https://www.logicgate.ai/resources/ebook/framework-compliance-is-the-backbone-of-your-business/ (since 2026-12-18)
- `SITE-03-b7d574df` /LogicGate-GRC-KPI-Playbook: redirects (301) to https://www.logicgate.ai/explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k (since 2026-12-18)
- `SITE-03-b93502a0` /logicgate-and-team-select: redirects (301) to https://www.logicgate.ai/explore/customer-stories/col/customer-story/case-study-team-sele?pflpid=87208&pfsid=9OEaOGP29k (since 2026-12-18)
- `SITE-03-ba442597` /LogicGate_UCB-GRC-Maturity-Case-Study: redirects (301) to https://www.logicgate.ai/explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k (since 2026-12-18)
- `SITE-03-cfa49f64` /developer/kotlin-at-logicgate/: redirects (301) to https://www.logicgate.ai/developer/ (since 2026-12-18)
- `SITE-03-d4f57be1` /api-troubleshooting-guide/: redirects (301) to https://www.logicgate.ai/developer/api-troubleshooting-guide/ (since 2026-12-18)
- `SITE-03-d591008f` /events/agility-2026/: redirects (301) to https://www.logicgate.ai/events/agility-2027/ (since 2026-12-18)
- `SITE-03-e13be638` /platform/frameworks/gdpr/: redirects (301) to https://www.logicgate.ai/solutions/frameworks/gdpr/ (since 2026-12-18)
- `SITE-03-e42d1471` /platform/applications/data-subject-consumer-rights-requests/: redirects (301) to https://www.logicgate.ai/platform/applications/data-subject-consumer-rights-requests-application/ (since 2026-12-18)
- `SITE-03-e53350a8` /5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders: redirects (301) to https://www.logicgate.ai/resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/ (since 2026-12-18)
- `SITE-03-eb534d51` /developer/riskrecon-risk-cloud-connector/: redirects (301) to https://www.logicgate.ai/platform/integrations/riskrecon/ (since 2026-12-18)
- `SITE-03-eca0eb90` /transfer-mechanisms-site: redirects (301) to https://www.logicgate.ai/transfer-mechanisms-site/ (since 2026-12-18)
- `SITE-03-f597b080` /resources/reports/: redirects (301) to https://www.logicgate.ai/explore/reports (since 2026-12-18)
- `SITE-03-fee84864` /about-us/join-the-team/: redirects (301) to https://www.logicgate.ai/company/careers/ (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
