<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-18: 4 addresses go through a chain of redirects

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Each redirect is another round trip before the page starts to load, and search engines may give up on a long chain.

**Likely fix:** Redirect each old address straight to the final one, and link to the final address.

**Where:**

- https://www.logicgate.ai/resources/ebook/the-ai-governance-blueprint/: /The-AI-Governance-Blueprint → /The-AI-Governance-Blueprint/ → /resources/ebook/the-ai-governance-blueprint/ (301, 301)
- https://www.logicgate.ai/resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/: /resources/reports/logicgate-named-a-strong-performer-in-the-forrester-wave-third-party-risk-management/ → /resources/reports/the-third-party-risk-management-platforms-landscape-q3-2025/ → /resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/ (301, 301)
- https://www.logicgate.ai/resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/: /5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders → /5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/ → /resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/ (301, 301)
- https://www.logicgate.ai/resources/ebook/framework-compliance-is-the-backbone-of-your-business/: /Framework-Compliance-Is-the-Backbone-of-Your-Business → /Framework-Compliance-Is-the-Backbone-of-Your-Business/ → /resources/ebook/framework-compliance-is-the-backbone-of-your-business/ (301, 301)

## Items expected open

- `SITE-18-000d2f4e` /The-AI-Governance-Blueprint: goes through 2 redirects (since 2026-12-18)
- `SITE-18-27c680d1` /5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders: goes through 2 redirects (since 2026-12-18)
- `SITE-18-31746890` /resources/reports/logicgate-named-a-strong-performer-in-the-forrester-wave-third-party-risk-management/: goes through 2 redirects (since 2026-12-18)
- `SITE-18-a8754065` /Framework-Compliance-Is-the-Backbone-of-Your-Business: goes through 2 redirects (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
