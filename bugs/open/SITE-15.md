<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-15: 28 pages have no main heading; 1 page has several main headings (h1)

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix:** Give each page one h1 naming what it shows; the site's name in the header is not it.

**Where:**

- https://www.logicgate.ai/events/ai-governance-cpe-workshop/: no h1 with words shown
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/bcu?pflpid=87208&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/grc-me-vendor-risk-m?pflpid=87208&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/resources/reports/logicgate-introduces-config-newton-the-first-agentic-grc-engineer/: no h1 with words shown
- https://www.logicgate.ai/explore/reports/col/report/gartners-quick-answe?pflpid=87207&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/reports/col/report/logicgate-recognized?pflpid=87207&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/reports/col/report/logicgate-introduces-config-newton-idc-link?pflpid=87207&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/request-a-demo/: no h1 with words shown
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/how-dignity-used-ris?pflpid=87208&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/resources/col/resource/logicgate-provision-29-application-overview?pflpid=83790&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/resources/col/resource/logicgate-pwc-provision-29?pflpid=83790&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/resources/col/resource/logicgate-ai-skills-overview-one-pager?pflpid=83790&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/resources/col/resource/forrester-wave-third?pflpid=83790&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/case-study-team-sele?pflpid=87208&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/platform/pricing/: no h1 with words shown
- https://www.logicgate.ai/company/: no h1 with words shown
- https://www.logicgate.ai/company/contact-us/: no h1 with words shown
- https://www.logicgate.ai/events/cyber-at-the-speed-of-ai/: no h1 with words shown
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k: no h1 with words shown
- https://www.logicgate.ai/explore/tprm-content-playlist/tprm-agentic-application-one-pager: no h1 with words shown
- https://www.logicgate.ai/explore/tprm-content-playlist/logicgate-agent-and-ai-overview: no h1 with words shown
- https://www.logicgate.ai/explore/tprm-content-playlist/config-newton-agentic-grc-engineer: no h1 with words shown
- https://www.logicgate.ai/explore/tprm-content-playlist/bcu: no h1 with words shown
- https://www.logicgate.ai/explore/tprm-content-playlist/workflow-agents-demo: no h1 with words shown
- https://www.logicgate.ai/developer/risk-cloud-api-getting-started/: 2 h1: `Risk Cloud API: Getting Started`, `Getting Started`
- https://www.logicgate.ai/platform-old/: no h1 with words shown

## Items expected open

- `SITE-15-042b90d5` /company/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-0588a60f` /explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-0cf79be6` /explore/reports/col/report/logicgate-introduces-config-newton-idc-link?pflpid=87207&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-1080fc0c` /explore/tprm-content-playlist/tprm-agentic-application-one-pager: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-1411b061` /explore/reports/col/report/gartners-quick-answe?pflpid=87207&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-172f1fa8` /events/cyber-at-the-speed-of-ai/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-1d9b760f` /events/ai-governance-cpe-workshop/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-29bb2781` /resources/reports/logicgate-introduces-config-newton-the-first-agentic-grc-engineer/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-3094fcf5` /explore/customer-stories/col/customer-story/how-dignity-used-ris?pflpid=87208&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-3cebcc14` /explore/tprm-content-playlist/config-newton-agentic-grc-engineer: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-43a0bb8f` /explore/resources/col/resource/logicgate-pwc-provision-29?pflpid=83790&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-4b668fbd` /developer/risk-cloud-api-getting-started/: has 2 main headings (h1) (since 2026-12-18)
- `SITE-15-58afd7ee` /explore/customer-stories/col/customer-story/bcu?pflpid=87208&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-728eec72` /explore/tprm-content-playlist/logicgate-agent-and-ai-overview: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-743ceca4` /explore/resources/col/resource/logicgate-provision-29-application-overview?pflpid=83790&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-75e5fbad` /company/contact-us/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-7a347a64` /explore/customer-stories/col/customer-story/grc-me-vendor-risk-m?pflpid=87208&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-7a40fdfe` /explore/resources/col/resource/logicgate-ai-skills-overview-one-pager?pflpid=83790&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-7f1a491f` /explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-8cb7d4b0` /request-a-demo/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-8fef707d` /explore/tprm-content-playlist/bcu: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-92f3a3b2` /explore/customer-stories/col/customer-story/case-study-team-sele?pflpid=87208&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-9738b9b3` /explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-974b79b6` /explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-af92d69b` /platform/pricing/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-be86e94b` /platform-old/: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-c38ed755` /explore/resources/col/resource/forrester-wave-third?pflpid=83790&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-d93944b4` /explore/reports/col/report/logicgate-recognized?pflpid=87207&pfsid=9OEaOGP29k: has no main heading (h1) with words (since 2026-12-18)
- `SITE-15-e8c174d3` /explore/tprm-content-playlist/workflow-agents-demo: has no main heading (h1) with words (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
