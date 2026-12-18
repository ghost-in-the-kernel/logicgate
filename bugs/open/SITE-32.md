<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-32: 1 of the site's own links sends visitors from https to http: the page arrives unencrypted

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** On http, what a visitor sends and reads can be seen and changed on the way; browsers mark the page "Not secure", and some refuse a form on it. The suite cannot test these pages either: the crawl keeps to the site's https address, so it read none of them.

**Likely fix:** Redirect each to its https:// address (most often a rule that builds the redirect from the request's own scheme, or a proxy that does not pass it on).

**Where:**

- https://www.logicgate.ai/resources/: 301, 301 to http://www.logicgate.ai/explore/; it answered 200

## Items expected open

- `SITE-32-c5626fd2` /resources/: redirects to http://www.logicgate.ai/explore/, leaving https (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
