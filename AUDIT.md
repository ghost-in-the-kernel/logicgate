# Automated site review: `www.logicgate.ai`

234 pages of `https://www.logicgate.ai` (and 3 addresses that answered an error), read on 2026-12-18 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (4)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `/privacy-policy-10-23/` answered 404; linked from /privacy-policy/, /privacy-policy-2024-6-27/; broken (SITE-02)
- `/TODO-request-demo/` answered 404; linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/; broken (SITE-02)
- `/TODO-grc-agents/` answered 404; linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/; broken (SITE-02)
- `https://help.logicgate.com/en/articles/1516843-obtaining-an-api-access-token` answered 404; linked from /developer/risk-cloud-api-viewing-fields/, /developer/risk-cloud-api-upload-attachments/; broken (SITE-33)

**6 major, 7 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 38 ran on this crawl; 3 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 610 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere: 100 of the 396 addresses seen were asked, the most linked first
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler: 100 of the 396 addresses seen were asked, the most linked first
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (5 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 246 addresses. 189 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/blog/*` 246 listed, 19 read, 38 linked but not read, 189 not seen; e.g. `/blog/cybersecurity-awareness-month-3-ways-to-improve-awareness-at-your-organization/`, `/blog/the-language-of-risk/`, `/blog/i-was-a-logicgate-intern/`, `/blog/take-me-out-ups-and-downs-of-working-from-home/`, `/blog/grc-me-season-2-has-arrived/`

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-02 3 broken links: the site links to addresses that answer an error

**Why it matters.** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix.** Point each link at a page that exists, or bring the page back \(or redirect its old address to where it went\).

<details open>
<summary>3 links</summary>

- `/privacy-policy-10-23/` answered 404; linked from /privacy-policy/, /privacy-policy-2024-6-27/
- `/TODO-request-demo/` answered 404; linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/
- `/TODO-grc-agents/` answered 404; linked from /blog/auditable-ai-in-grc-explainability-audit-trails-and-human-review/

</details>

## major SITE-07 5 links and buttons on 77 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>5 links and buttons</summary>

- `/blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/` \`\<a href="\#"\>\`, on 75 pages: /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/, /blog/what-is-agentic-ai-a-new-frontier-in-artificial-intelligence/, /blog/how-an-integrated-risk-management-program-could-have-prevented-it-all-for-wells-fargo/ and 72 more
- `/blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/` \`\<a `` href="https://www.linkedin.com/sharing/share-offsite/?ur…` ``, on 75 pages: /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/, /blog/what-is-agentic-ai-a-new-frontier-in-artificial-intelligence/, /blog/how-an-integrated-risk-management-program-could-have-prevented-it-all-for-wells-fargo/ and 72 more
- `/blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/` \`\<a `` href="https://x.com/intent/tweet?url=https%3A%2F%2Fwww.l…` ``, on 75 pages: /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/, /blog/what-is-agentic-ai-a-new-frontier-in-artificial-intelligence/, /blog/how-an-integrated-risk-management-program-could-have-prevented-it-all-for-wells-fargo/ and 72 more
- `/customer-support-policy/` \`\<button type="button"\>\`, on 2 pages: /customer-support-policy/, /developer/accessibility-improvements-at-logicgate/
- `/blog/what-cyber-claim-data-tells-us-about-cyber-incident-prevention-and-response/` \`\<a `` href="https://www.google.com/url?q=https://logicgate.wis…` ``

Each line stands for every one alike on a page: /developer/accessibility-improvements-at-logicgate/ has 6 like the one listed; /blog/what-cyber-claim-data-tells-us-about-cyber-incident-prevention-and-response/ has 5 like its 4 listed; /blog/your-grc-agents-are-live-whats-inside-logicgates-summer-2026-release/ has 4 like its 3 listed; and 39 more pages.

</details>

## major SITE-32 1 of the site's own links sends visitors from https to http: the page arrives unencrypted

**Why it matters.** On http, what a visitor sends and reads can be seen and changed on the way; browsers mark the page "Not secure", and some refuse a form on it. The suite cannot test these pages either: the crawl keeps to the site's https address, so it read none of them.

**Likely fix.** Redirect each to its `https://` address \(most often a rule that builds the redirect from the request's own scheme, or a proxy that does not pass it on\).

<details open>
<summary>1 link</summary>

- `/resources/` 301, 301 to `http://www.logicgate.ai/explore/`; it answered 200

</details>

## major SITE-33 1 link to another site leads nowhere: the page is gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>1 link</summary>

- `https://help.logicgate.com/en/articles/1516843-obtaining-an-api-access-token` answered 404; linked from /developer/risk-cloud-api-viewing-fields/, /developer/risk-cloud-api-upload-attachments/

</details>

## major SITE-10 Text left from building the site shows on 1 page \(1 place\)

**Why it matters.** Lorem ipsum, TODO notes or test entries on a live site show a visitor a page that is not finished, and can look like a security test left behind.

**Likely fix.** Replace or remove the text; test entries belong in a test copy of the site, not the live one.

<details open>
<summary>1 place</summary>

- `/developer/accessibility-improvements-at-logicgate/` \`y decided to remove placeholder text from text inputs as\`

</details>

## major SITE-21 The site's own scripts throw 1 error on 2 pages

**Why it matters.** An error nothing catches stops the script that threw it: whatever it was doing \(a form's checks, a cart, tracking\) is left undone. Visitors never report it; it is seen only in the browser's console.

**Likely fix.** Open the page with the browser's developer tools, read the console, and fix each error where its stack points.

<details open>
<summary>1 error</summary>

- `/explore/customer-stories/` Cannot read properties of null \(reading 'style'\), on 2 pages: /explore/customer-stories/, /explore/reports

</details>

## minor SITE-17 48 pages have no description for search results; 37 pages share a description with pages that differ

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details>
<summary>85 pages</summary>

- `/information-security-measures/` no meta description
- `/privacy-policy/` no meta description
- `/platform/applications/enterprise-risk-management-application/` no meta description
- `/platform/applications/cyber-risk-management-application/` no meta description
- `/resources/webinar/` no meta description
- `/author/matt-kunkel/` no meta description
- `/explore/customer-stories/` no meta description
- `/news/` no meta description
- `/explore/reports` no meta description
- `/developer/v2025-9-1-release-notes/` no meta description
- `/developer/risk-cloud-api-webhook-urls/` no meta description
- `/services-description/` no meta description
- `/company/leadership/` no meta description
- `/transfer-mechanisms-site/` no meta description
- `/explore/resources/col/resource/logicgate-provision-29-application-overview?pflpid=83790&pfsid=9OEaOGP29k` no meta description
- `/explore/resources/col/resource/logicgate-pwc-provision-29?pflpid=83790&pfsid=9OEaOGP29k` no meta description
- `/explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k` no meta description
- `/explore/resources/col/resource/logicgate-ai-skills-overview-one-pager?pflpid=83790&pfsid=9OEaOGP29k` no meta description
- `/resources/ebook/` no meta description
- `/privacy-policy-2024-6-27/` no meta description
- `/author/elise-chan/` no meta description
- `/company/partners/pwc/` no meta description
- `/vulnerability-disclosure/` no meta description
- `/company/` no meta description
- `/subscription-services-agreement-uk/` no meta description
- `/event-terms-and-conditions/` no meta description
- `/subprocessors/` no meta description
- `/author/michaela-scampoli/` no meta description
- `/resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/` no meta description
- `/developer/risk-cloud-api-viewing-fields/` no meta description
- `/explore/tprm-content-playlist/tprm-agentic-application-one-pager` no meta description
- `/explore/tprm-content-playlist/logicgate-agent-and-ai-overview` no meta description
- `/explore/tprm-content-playlist/config-newton-agentic-grc-engineer` no meta description
- `/explore/tprm-content-playlist/workflow-agents-demo` no meta description
- `/developer/risk-cloud-api-record-search/` no meta description
- `/developer/risk-cloud-api-data-repositories/` no meta description
- `/developer/risk-cloud-api-getting-started/` no meta description
- `/developer/api-troubleshooting-guide/` no meta description
- `/developer/risk-cloud-api-viewing-user-access-audits/` no meta description
- `/developer/risk-cloud-api-update-records/` no meta description
- `/developer/risk-cloud-api-webhook-delivery-attempts/` no meta description
- `/blog/15-years-in-healthcare-lessons-from-the-ciso-seat/` no meta description
- `/news/logicgate-advances-agentic-grc-capabilities-with-its-summer-2026-release/` no meta description
- `/news/a-founder-ceos-hardest-call-when-to-step-back-not-away/` no meta description
- `/developer/risk-cloud-api-upload-attachments/` no meta description
- `/developer/risk-cloud-api-create-user-groups/` no meta description
- `/platform/applications/exceptions-management/` no meta description
- `/developer/v2025-9-0-release-notes/` no meta description
- `/resources/reports/gartner-magic-quadrant-for-grc-tools-assurance-leaders/` shares \`LogicGate is the AI-powered GRC platform leader, recogniz...\`
- `/explore/reports/col/report/gartners-quick-answe?pflpid=87207&pfsid=9OEaOGP29k` shares \`LogicGate is the AI-powered GRC platform leader, recogniz...\`
- `/explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k` shares \`Learn how the internal audit team strengthened their data...\`
- `/resources/customer-stories/internal-audit-finding-efficiencies-through-analytics/` shares \`Learn how the internal audit team strengthened their data...\`
- `/resources/ebook/the-strategic-role-of-kpis-in-governance-risk-and-compliance/` shares \`Download this eBook to explore the critical role KPIs pla...\`
- `/explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k` shares \`Download this eBook to explore the critical role KPIs pla...\`
- `/developer/v2026-3-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-1-1-release-notes-copy/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-8-1-release-notes-copy/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2023-5-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-12-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2023-8-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-4-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2025-12-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2026-5-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2025-3-2-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2023-9-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-5-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2026-1-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-8-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2021-2-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2023-11-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2025-8-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2025-1-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2023-7-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-4-2-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2026-2-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2026-3-2-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2024-9-1-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2021-4-1/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/developer/v2023-12-0-release-notes/` shares \`Review the latest changes to the Risk Cloud Open RESTful...\`
- `/data-processing-addendum/` shares \`This Data Processing Addendum \(“DPA”\) sets out the terms...\`
- `/data-processing-addendum-2023-8/` shares \`This Data Processing Addendum \(“DPA”\) sets out the terms...\`
- `/explore/resources/col/resource/forrester-wave-third?pflpid=83790&pfsid=9OEaOGP29k` shares \`We’re thrilled to announce that LogicGate has been ranked...\`
- `/resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/` shares \`We’re thrilled to announce that LogicGate has been ranked...\`
- `/resources/customer-stories/building-a-roadmap-for-grc-maturity-at-united-community-bank/` shares \`United Community Bank wanted to take their risk program f...\`
- `/explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k` shares \`United Community Bank wanted to take their risk program f...\`

</details>

## minor SITE-15 28 pages have no main heading; 1 page has several main headings \(h1\)

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details>
<summary>29 pages</summary>

- `/events/ai-governance-cpe-workshop/` no h1 with words shown
- `/explore/customer-stories/col/customer-story/bcu?pflpid=87208&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/customer-stories/col/customer-story/grc-me-vendor-risk-m?pflpid=87208&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k` no h1 with words shown
- `/resources/reports/logicgate-introduces-config-newton-the-first-agentic-grc-engineer/` no h1 with words shown
- `/explore/reports/col/report/gartners-quick-answe?pflpid=87207&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/reports/col/report/logicgate-recognized?pflpid=87207&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/reports/col/report/logicgate-introduces-config-newton-idc-link?pflpid=87207&pfsid=9OEaOGP29k` no h1 with words shown
- `/request-a-demo/` no h1 with words shown
- `/explore/customer-stories/col/customer-story/how-dignity-used-ris?pflpid=87208&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/resources/col/resource/logicgate-provision-29-application-overview?pflpid=83790&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/resources/col/resource/logicgate-pwc-provision-29?pflpid=83790&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/resources/col/resource/logicgate-ai-skills-overview-one-pager?pflpid=83790&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/resources/col/resource/forrester-wave-third?pflpid=83790&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/customer-stories/col/customer-story/case-study-team-sele?pflpid=87208&pfsid=9OEaOGP29k` no h1 with words shown
- `/platform/pricing/` no h1 with words shown
- `/company/` no h1 with words shown
- `/company/contact-us/` no h1 with words shown
- `/events/cyber-at-the-speed-of-ai/` no h1 with words shown
- `/explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k` no h1 with words shown
- `/explore/tprm-content-playlist/tprm-agentic-application-one-pager` no h1 with words shown
- `/explore/tprm-content-playlist/logicgate-agent-and-ai-overview` no h1 with words shown
- `/explore/tprm-content-playlist/config-newton-agentic-grc-engineer` no h1 with words shown
- `/explore/tprm-content-playlist/bcu` no h1 with words shown
- `/explore/tprm-content-playlist/workflow-agents-demo` no h1 with words shown
- `/developer/risk-cloud-api-getting-started/` 2 h1: \`Risk Cloud API: Getting Started\`, \`Getting Started\`
- `/platform-old/` no h1 with words shown

</details>

## minor SITE-03 28 of the site's own links redirect before they arrive

**Why it matters.** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details>
<summary>28 links</summary>

- `/platform` 301 to /platform/
- `/platform/frameworks/ccpa/` 301 to /solutions/frameworks/ccpa/
- `/platform/frameworks/gdpr/` 301 to /solutions/frameworks/gdpr/
- `/platform/frameworks/cis/` 301 to /solutions/frameworks/cis/
- `/resources/customer-stories/` 301 to /explore/customer-stories/
- `/platform/frameworks/hipaa/` 301 to /solutions/frameworks/hipaa/
- `/resources/reports/` 301 to /explore/reports
- `/transfer-mechanisms-site` 301 to /transfer-mechanisms-site/
- `/LogicGate-GRC-KPI-Playbook` 301 to /explore/resources/col/resource/the-strategic-role-o
- `/The-AI-Governance-Blueprint` 301, 301 to /resources/ebook/the-ai-governance-blueprint/
- `/information-security-overview/` 301 to /information-security-measures/
- `/platform/security/` 301 to /trust/
- `/contact-us/` 301 to /company/contact-us/
- `/logicgate-and-team-select` 301 to /explore/customer-stories/col/customer-story/case-study-team-sele
- `/internal-audit-case-study` 301 to /explore/customer-stories/col/customer-story/internal-audit-findi
- `/platform/frameworks/` 301 to /solutions/frameworks/
- `/resources/reports/logicgate-named-a-strong-performer-in-the-forrester-wave-third-party-risk-management/` 301, 301 to /resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/
- `/LogicGate_UCB-GRC-Maturity-Case-Study` 301 to /explore/customer-stories/col/customer-story/building-a-roadmap-f
- `/about-us/join-the-team/` 301 to /company/careers/
- `/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders` 301, 301 to /resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/
- `/TODO-request-demo` 301 to /TODO-request-demo/
- `/TODO-grc-agents` 301 to /TODO-grc-agents/
- `/platform/risk-cloud-quantify/` 301 to /resources/brochures/risk-cloud-quantify/
- `/api-troubleshooting-guide/` 301 to /developer/api-troubleshooting-guide/
- `/developer/riskrecon-risk-cloud-connector/` 301 to /platform/integrations/riskrecon/
- `/platform/applications/data-subject-consumer-rights-requests/` 301 to /platform/applications/data-subject-consumer-rights-requests-application/
- `/developer/kotlin-at-logicgate/` 301 to /developer/
- `/Framework-Compliance-Is-the-Backbone-of-Your-Business` 301, 301 to /resources/ebook/framework-compliance-is-the-backbone-of-your-business/

</details>

## minor SITE-04 6 different pages share 3 titles

**Why it matters.** Search results, bookmarks and browser tabs show the title: pages that share one can't be told apart, and a page without one shows its address.

**Likely fix.** Give each page a title of its own that names what it shows \(in a single-page app, set it on each route\).

<details open>
<summary>6 pages</summary>

- `/platform/` titled \`Risk Cloud Platform \| LogiGate\`, shows \`One Agentic Platform. Every Risk. Connected GRC Delivered.\`
- `/platform-old/` titled \`Risk Cloud Platform \| LogiGate\`, shows \`One Integrated Platform. Unlimited Potential. No Coding Required.\`
- `/resources/customer-stories/case-study-team-select-home-care/` titled \`Team Select and LogicGate: Managing Change\`, shows \`Team Select and LogicGate: Managing Change\`
- `/explore/customer-stories/col/customer-story/case-study-team-sele?pflpid=87208&pfsid=9OEaOGP29k` titled \`Team Select and LogicGate: Managing Change\`, shows \` \`
- `/resources/reports/logicgate-introduces-config-newton-the-first-agentic-grc-engineer/` titled \`LogicGate Introduces Config Newton: The First Agentic GRC Engineer \| LogicGate Risk Cloud\`, shows \`Config Newton: The First Agentic GRC Engineer\`
- `/explore/reports/col/report/logicgate-introduces-config-newton-idc-link?pflpid=87207&pfsid=9OEaOGP29k` titled \`LogicGate Introduces Config Newton: The First Agentic GRC Engineer \| LogicGate Risk Cloud\`, shows \` \`

</details>

## minor SITE-18 4 addresses go through a chain of redirects

**Why it matters.** Each redirect is another round trip before the page starts to load, and search engines may give up on a long chain.

**Likely fix.** Redirect each old address straight to the final one, and link to the final address.

<details open>
<summary>4 addresses</summary>

- `/resources/ebook/the-ai-governance-blueprint/` /The-AI-Governance-Blueprint → /The-AI-Governance-Blueprint/ → /resources/ebook/the-ai-governance-blueprint/ \(301, 301\)
- `/resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/` /resources/reports/logicgate-named-a-strong-performer-in-the-forrester-wave-third-party-risk-management/ → /resources/reports/the-third-party-risk-management-platforms-landscape-q3-2025/ → /resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/ \(301, 301\)
- `/resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/` /5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders → /5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/ → /resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/ \(301, 301\)
- `/resources/ebook/framework-compliance-is-the-backbone-of-your-business/` /Framework-Compliance-Is-the-Backbone-of-Your-Business → /Framework-Compliance-Is-the-Backbone-of-Your-Business/ → /resources/ebook/framework-compliance-is-the-backbone-of-your-business/ \(301, 301\)

</details>

## minor SITE-03 1 of the site's own links in a closed part of the page redirects before it arrives

**Why it matters.** Each is linked only from a part of the page that is closed when it loads \(a menu, a tab, an answer that opens on a click, a link shown on hover\): the crawler cannot tell whether a visitor opens it, so these are said apart, and as minor. Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details open>
<summary>1 link</summary>

- `/events/agility-2026/` 301 to /events/agility-2027/

</details>

## minor SITE-16 1 link on 1 page points to a part of the page that is not there

**Why it matters.** A visitor clicks and nothing happens: the link names a \#part no element on the page has.

**Likely fix.** Give the part it means the id the link names, or point the link at the right one.

<details open>
<summary>1 link</summary>

- `/developer/risk-cloud-api-bulk-link-records/` \`\<a `` href="#1.2">` ``

</details>

## info SITE-40 8 scripts and style sheets from other sites' hosts did not load, their scripts threw 9 errors, and 6 errors came from a source the crawl could not tell, on 12 pages, as seen by an automated visitor: unconfirmed \(other sites may block automated visitors\); check in a browser

**Why it matters.** Another site's script or style sheet \(a video player, a widget, an analytics tag\) failed while the crawler read the page. Many such services refuse or slow an automated visitor while they serve a person, so this is not said as a fact about the site; when it also fails in a browser, the part of the page that uses it does not work. An error whose stack names no script cannot be traced to the site or to another site: "A network error occurred." is the browser's own word for a request that failed, a…

**Likely fix.** Open the page in an ordinary browser with the developer tools' network tab and console. If the request fails there too, check the embed's address and the account with that service, or remove the embed. An error that shows in the console there too names its script there: fix it at that line.

<details open>
<summary>12 pages</summary>

- `/explore/customer-stories/` 4 errors: piAId is not defined, Cannot set properties of undefined \(setting 'updatePageElementsList'\) and 2 more
- `/explore/customer-stories/col/customer-story/bcu?pflpid=87208&pfsid=9OEaOGP29k` 1 request: browser.sentry-cdn.com/9.6.1/bundle.min.js \(csp\)
- `/explore/reports` 4 errors: piAId is not defined, Cannot set properties of undefined \(setting 'updatePageElementsList'\) and 2 more
- `/request-a-demo/` 1 error: Cannot read properties of null \(reading 'parentElement'\)
- `/customer-support-policy/` 3 errors of no known source: Unexpected token ':', Failed to resolve module specifier `"@wordpress/interactivity"`. Relative references must start with either "/", "./", or
- `/explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k` 1 request: browser.sentry-cdn.com/9.6.1/bundle.min.js \(csp\)
- `/explore/tprm-content-playlist/config-newton-agentic-grc-engineer` 1 request: browser.sentry-cdn.com/9.6.1/bundle.min.js \(csp\)
- `/explore/tprm-content-playlist/bcu` 1 request: browser.sentry-cdn.com/9.6.1/bundle.min.js \(csp\)
- `/explore/tprm-content-playlist/workflow-agents-demo` 1 request: browser.sentry-cdn.com/9.6.1/bundle.min.js \(csp\)
- `/developer/accessibility-improvements-at-logicgate/` 3 errors of no known source: Unexpected token ':', Failed to resolve module specifier `"@wordpress/interactivity"`. Relative references must start with either "/", "./", or
- `/developer/risk-cloud-api-getting-started/` 1 request: run.pstmn.io/button.js \(csp\)
- `/blog/introducing-logicgates-cyber-risk-management-agents/` 2 requests: browser.sentry-cdn.com/9.6.1/bundle.min.js \(csp\) and 1 more

</details>

## info SITE-39 1 link to another site did not answer the crawler: unconfirmed \(many sites block automated visitors\); open it in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>1 link</summary>

- `http://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?division=3.&part=4.&lawCode=CIV&title=1.81.5` no answer in time, asked twice; linked from /privacy-policy/, /privacy-policy-2024-6-27/

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
