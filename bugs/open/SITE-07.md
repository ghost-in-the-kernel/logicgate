<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-07: 5 links and buttons on 77 pages have nothing for a screen reader to say

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 (Name, Role, Value), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix:** Give each one words: visible text, an aria-label, or an alt on the image inside it (an icon link to a cart: aria-label="Cart").

**Where:**

- https://www.logicgate.ai/blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/: `<a href="#">`, on 75 pages: /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/, /blog/what-is-agentic-ai-a-new-frontier-in-artificial-intelligence/, /blog/how-an-integrated-risk-management-program-could-have-prevented-it-all-for-wells-fargo/ and 72 more
- https://www.logicgate.ai/blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/: `<a href="https://www.linkedin.com/sharing/share-offsite/?ur…`, on 75 pages: /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/, /blog/what-is-agentic-ai-a-new-frontier-in-artificial-intelligence/, /blog/how-an-integrated-risk-management-program-could-have-prevented-it-all-for-wells-fargo/ and 72 more
- https://www.logicgate.ai/blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/: `<a href="https://x.com/intent/tweet?url=https%3A%2F%2Fwww.l…`, on 75 pages: /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/, /blog/what-is-agentic-ai-a-new-frontier-in-artificial-intelligence/, /blog/how-an-integrated-risk-management-program-could-have-prevented-it-all-for-wells-fargo/ and 72 more
- https://www.logicgate.ai/customer-support-policy/: `<button type="button">`, on 2 pages: /customer-support-policy/, /developer/accessibility-improvements-at-logicgate/
- https://www.logicgate.ai/blog/what-cyber-claim-data-tells-us-about-cyber-incident-prevention-and-response/: `<a href="https://www.google.com/url?q=https://logicgate.wis…`

## Items expected open

- `SITE-07-5c5b4307` `<a href="https://www.linkedin.com/sharing/share-offsite/?*`: has nothing for a screen reader to say (on 75 pages) (since 2026-12-18)
- `SITE-07-7e5f1616` `<a href="https://x.com/intent/tweet?*`: has nothing for a screen reader to say (on 75 pages) (since 2026-12-18)
- `SITE-07-86a56f65` `<a href="https://www.google.com/url?*`: has nothing for a screen reader to say (since 2026-12-18)
- `SITE-07-c44cd472` `<button type="button">`: has nothing for a screen reader to say (on 2 pages) (since 2026-12-18)
- `SITE-07-e034fcaa` `<a href="#">`: has nothing for a screen reader to say (on 75 pages) (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
