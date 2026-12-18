<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-02: 3 broken links: the site links to addresses that answer an error

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix:** Point each link at a page that exists, or bring the page back (or redirect its old address to where it went).

**Where:**

- https://www.logicgate.ai/privacy-policy-10-23/: answered 404; linked from /privacy-policy/, /privacy-policy-2024-6-27/
- https://www.logicgate.ai/TODO-request-demo/: answered 404; linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/
- https://www.logicgate.ai/TODO-grc-agents/: answered 404; linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/

## Items expected open

- `SITE-02-1912babe` /TODO-grc-agents/: answers 404 (linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/) (since 2026-12-18)
- `SITE-02-2735de22` /TODO-request-demo/: answers 404 (linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/) (since 2026-12-18)
- `SITE-02-3c88da84` /privacy-policy-10-23/: answers 404 (linked from /privacy-policy/, /privacy-policy-2024-6-27/) (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
