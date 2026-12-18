<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-17: 48 pages have no description for search results; 37 pages share a description with pages that differ

Filed from the crawl of 2026-12-18, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix:** Give each page a <meta name="description"> of a sentence or two saying what it offers.

**Where:**

- https://www.logicgate.ai/information-security-measures/: no meta description
- https://www.logicgate.ai/privacy-policy/: no meta description
- https://www.logicgate.ai/platform/applications/enterprise-risk-management-application/: no meta description
- https://www.logicgate.ai/platform/applications/cyber-risk-management-application/: no meta description
- https://www.logicgate.ai/resources/webinar/: no meta description
- https://www.logicgate.ai/author/matt-kunkel/: no meta description
- https://www.logicgate.ai/explore/customer-stories/: no meta description
- https://www.logicgate.ai/news/: no meta description
- https://www.logicgate.ai/explore/reports: no meta description
- https://www.logicgate.ai/developer/v2025-9-1-release-notes/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-webhook-urls/: no meta description
- https://www.logicgate.ai/services-description/: no meta description
- https://www.logicgate.ai/company/leadership/: no meta description
- https://www.logicgate.ai/transfer-mechanisms-site/: no meta description
- https://www.logicgate.ai/explore/resources/col/resource/logicgate-provision-29-application-overview?pflpid=83790&pfsid=9OEaOGP29k: no meta description
- https://www.logicgate.ai/explore/resources/col/resource/logicgate-pwc-provision-29?pflpid=83790&pfsid=9OEaOGP29k: no meta description
- https://www.logicgate.ai/explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k: no meta description
- https://www.logicgate.ai/explore/resources/col/resource/logicgate-ai-skills-overview-one-pager?pflpid=83790&pfsid=9OEaOGP29k: no meta description
- https://www.logicgate.ai/resources/ebook/: no meta description
- https://www.logicgate.ai/privacy-policy-2024-6-27/: no meta description
- https://www.logicgate.ai/author/elise-chan/: no meta description
- https://www.logicgate.ai/company/partners/pwc/: no meta description
- https://www.logicgate.ai/vulnerability-disclosure/: no meta description
- https://www.logicgate.ai/company/: no meta description
- https://www.logicgate.ai/subscription-services-agreement-uk/: no meta description
- https://www.logicgate.ai/event-terms-and-conditions/: no meta description
- https://www.logicgate.ai/subprocessors/: no meta description
- https://www.logicgate.ai/author/michaela-scampoli/: no meta description
- https://www.logicgate.ai/resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-viewing-fields/: no meta description
- https://www.logicgate.ai/explore/tprm-content-playlist/tprm-agentic-application-one-pager: no meta description
- https://www.logicgate.ai/explore/tprm-content-playlist/logicgate-agent-and-ai-overview: no meta description
- https://www.logicgate.ai/explore/tprm-content-playlist/config-newton-agentic-grc-engineer: no meta description
- https://www.logicgate.ai/explore/tprm-content-playlist/workflow-agents-demo: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-record-search/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-data-repositories/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-getting-started/: no meta description
- https://www.logicgate.ai/developer/api-troubleshooting-guide/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-viewing-user-access-audits/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-update-records/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-webhook-delivery-attempts/: no meta description
- https://www.logicgate.ai/blog/15-years-in-healthcare-lessons-from-the-ciso-seat/: no meta description
- https://www.logicgate.ai/news/logicgate-advances-agentic-grc-capabilities-with-its-summer-2026-release/: no meta description
- https://www.logicgate.ai/news/a-founder-ceos-hardest-call-when-to-step-back-not-away/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-upload-attachments/: no meta description
- https://www.logicgate.ai/developer/risk-cloud-api-create-user-groups/: no meta description
- https://www.logicgate.ai/platform/applications/exceptions-management/: no meta description
- https://www.logicgate.ai/developer/v2025-9-0-release-notes/: no meta description
- https://www.logicgate.ai/resources/reports/gartner-magic-quadrant-for-grc-tools-assurance-leaders/: shares `LogicGate is the AI-powered GRC platform leader, recogniz...`
- https://www.logicgate.ai/explore/reports/col/report/gartners-quick-answe?pflpid=87207&pfsid=9OEaOGP29k: shares `LogicGate is the AI-powered GRC platform leader, recogniz...`
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k: shares `Learn how the internal audit team strengthened their data...`
- https://www.logicgate.ai/resources/customer-stories/internal-audit-finding-efficiencies-through-analytics/: shares `Learn how the internal audit team strengthened their data...`
- https://www.logicgate.ai/resources/ebook/the-strategic-role-of-kpis-in-governance-risk-and-compliance/: shares `Download this eBook to explore the critical role KPIs pla...`
- https://www.logicgate.ai/explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k: shares `Download this eBook to explore the critical role KPIs pla...`
- https://www.logicgate.ai/developer/v2026-3-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-1-1-release-notes-copy/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-8-1-release-notes-copy/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2023-5-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-12-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2023-8-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-4-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2025-12-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2026-5-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2025-3-2-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2023-9-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-5-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2026-1-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-8-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2021-2-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2023-11-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2025-8-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2025-1-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2023-7-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-4-2-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2026-2-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2026-3-2-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2024-9-1-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2021-4-1/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/developer/v2023-12-0-release-notes/: shares `Review the latest changes to the Risk Cloud Open RESTful...`
- https://www.logicgate.ai/data-processing-addendum/: shares `This Data Processing Addendum (“DPA”) sets out the terms...`
- https://www.logicgate.ai/data-processing-addendum-2023-8/: shares `This Data Processing Addendum (“DPA”) sets out the terms...`
- https://www.logicgate.ai/explore/resources/col/resource/forrester-wave-third?pflpid=83790&pfsid=9OEaOGP29k: shares `We’re thrilled to announce that LogicGate has been ranked...`
- https://www.logicgate.ai/resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/: shares `We’re thrilled to announce that LogicGate has been ranked...`
- https://www.logicgate.ai/resources/customer-stories/building-a-roadmap-for-grc-maturity-at-united-community-bank/: shares `United Community Bank wanted to take their risk program f...`
- https://www.logicgate.ai/explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k: shares `United Community Bank wanted to take their risk program f...`

## Items expected open

- `SITE-17-02bbab53` `/resources/customer-stories/internal-audit-finding-efficiencies-through-analytics/: Learn how the internal audit team strengthened their data analytics capab...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-0670769f` /transfer-mechanisms-site/: has no description for search results (since 2026-12-18)
- `SITE-17-0965036d` `/developer/v2025-3-2-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-09f629ba` /author/elise-chan/: has no description for search results (since 2026-12-18)
- `SITE-17-0a1f02c0` `/explore/resources/col/resource/the-strategic-role-o?pflpid=83790&pfsid=9OEaOGP29k: Download this eBook to explore the critical role KPIs play in GRC, and ho...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-0cf5f01d` `/developer/v2023-8-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-11297369` `/data-processing-addendum/: This Data Processing Addendum (“DPA”) sets out the terms that apply when Personal Data is processed by LogicGate, Inc. and/or its...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-1313cda9` `/developer/v2026-3-2-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-15b6aa56` /blog/15-years-in-healthcare-lessons-from-the-ciso-seat/: has no description for search results (since 2026-12-18)
- `SITE-17-18d40dea` /services-description/: has no description for search results (since 2026-12-18)
- `SITE-17-19512141` `/developer/v2024-9-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-1a56a84a` /company/leadership/: has no description for search results (since 2026-12-18)
- `SITE-17-1c41a8d3` /developer/risk-cloud-api-webhook-urls/: has no description for search results (since 2026-12-18)
- `SITE-17-1f114395` /explore/tprm-content-playlist/tprm-agentic-application-one-pager: has no description for search results (since 2026-12-18)
- `SITE-17-20732c90` `/developer/v2025-12-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpo...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-2411c6b5` /event-terms-and-conditions/: has no description for search results (since 2026-12-18)
- `SITE-17-26d5672d` /developer/risk-cloud-api-record-search/: has no description for search results (since 2026-12-18)
- `SITE-17-29a9f2f8` /explore/tprm-content-playlist/logicgate-agent-and-ai-overview: has no description for search results (since 2026-12-18)
- `SITE-17-2a06a560` `/explore/customer-stories/col/customer-story/building-a-roadmap-f?pflpid=87208&pfsid=9OEaOGP29k: United Community Bank wanted to take their risk program from...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-2b1d39c8` `/developer/v2025-8-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-2c04da9c` /explore/tprm-content-playlist/workflow-agents-demo: has no description for search results (since 2026-12-18)
- `SITE-17-35c95e92` `/developer/v2024-8-1-release-notes-copy/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API e...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-3820f5c0` /developer/v2025-9-0-release-notes/: has no description for search results (since 2026-12-18)
- `SITE-17-39259368` `/explore/resources/col/resource/forrester-wave-third?pflpid=83790&pfsid=9OEaOGP29k: We’re thrilled to announce that LogicGate has been ranked as a Leader in...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-3f7eed0a` /developer/risk-cloud-api-webhook-delivery-attempts/: has no description for search results (since 2026-12-18)
- `SITE-17-46af522b` /resources/webinar/: has no description for search results (since 2026-12-18)
- `SITE-17-47707ace` /news/a-founder-ceos-hardest-call-when-to-step-back-not-away/: has no description for search results (since 2026-12-18)
- `SITE-17-48b49407` /developer/risk-cloud-api-upload-attachments/: has no description for search results (since 2026-12-18)
- `SITE-17-4e1e14f1` /explore/resources/col/resource/config-newton-agentic-grc-engineer?pflpid=83790&pfsid=9OEaOGP29k: has no description for search results (since 2026-12-18)
- `SITE-17-4f307d99` /company/partners/pwc/: has no description for search results (since 2026-12-18)
- `SITE-17-525fc421` `/developer/v2021-4-1/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoints.`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-5dc0cb0a` `/developer/v2026-1-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-5fa12212` /developer/risk-cloud-api-data-repositories/: has no description for search results (since 2026-12-18)
- `SITE-17-60e3b2ef` /platform/applications/cyber-risk-management-application/: has no description for search results (since 2026-12-18)
- `SITE-17-61966c64` `/developer/v2024-8-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-63bb555a` /developer/risk-cloud-api-viewing-user-access-audits/: has no description for search results (since 2026-12-18)
- `SITE-17-6626a521` /author/michaela-scampoli/: has no description for search results (since 2026-12-18)
- `SITE-17-67ce9398` /developer/api-troubleshooting-guide/: has no description for search results (since 2026-12-18)
- `SITE-17-6c352f60` `/developer/v2024-4-2-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-6c3b2179` `/developer/v2023-5-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-6c72ad8c` `/developer/v2024-5-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-718693ab` /privacy-policy-2024-6-27/: has no description for search results (since 2026-12-18)
- `SITE-17-72e76fb4` /developer/risk-cloud-api-update-records/: has no description for search results (since 2026-12-18)
- `SITE-17-74e659f5` /vulnerability-disclosure/: has no description for search results (since 2026-12-18)
- `SITE-17-76382852` /resources/whitepapers/5-board-questions-on-emerging-risks-and-grc-strategy-for-risk-leaders/: has no description for search results (since 2026-12-18)
- `SITE-17-772295c4` `/explore/customer-stories/col/customer-story/internal-audit-findi?pflpid=87208&pfsid=9OEaOGP29k: Learn how the internal audit team strengthened their data an...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-78aa3294` `/developer/v2021-2-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-88e9469c` `/developer/v2024-1-1-release-notes-copy/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API e...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-89d9016e` /privacy-policy/: has no description for search results (since 2026-12-18)
- `SITE-17-8b7b7283` /platform/applications/exceptions-management/: has no description for search results (since 2026-12-18)
- `SITE-17-8bba07ef` /resources/ebook/: has no description for search results (since 2026-12-18)
- `SITE-17-8d6cf35e` /developer/risk-cloud-api-viewing-fields/: has no description for search results (since 2026-12-18)
- `SITE-17-9c1125c4` `/developer/v2026-5-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-9d9435e6` /author/matt-kunkel/: has no description for search results (since 2026-12-18)
- `SITE-17-a4847299` `/developer/v2025-1-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-a7013290` /developer/risk-cloud-api-create-user-groups/: has no description for search results (since 2026-12-18)
- `SITE-17-ab4d3a99` `/data-processing-addendum-2023-8/: This Data Processing Addendum (“DPA”) sets out the terms that apply when Personal Data is processed by LogicGate, Inc. and...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-b21b4a57` `/developer/v2023-7-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-b52ed0d1` /subprocessors/: has no description for search results (since 2026-12-18)
- `SITE-17-b628c932` /explore/resources/col/resource/logicgate-provision-29-application-overview?pflpid=83790&pfsid=9OEaOGP29k: has no description for search results (since 2026-12-18)
- `SITE-17-bad12b4b` /platform/applications/enterprise-risk-management-application/: has no description for search results (since 2026-12-18)
- `SITE-17-bb5c42bb` /subscription-services-agreement-uk/: has no description for search results (since 2026-12-18)
- `SITE-17-bbd87b5a` `/resources/ebook/the-strategic-role-of-kpis-in-governance-risk-and-compliance/: Download this eBook to explore the critical role KPIs play in GRC, and how or...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-bd8178b0` `/resources/reports/forrester-wave-third-party-risk-management-platforms-q1-2026/: We’re thrilled to announce that LogicGate has been ranked as a Leader in Th...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-c0051cfe` `/developer/v2023-9-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-c39ef332` `/developer/v2023-11-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpo...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-c3ea9a88` `/explore/reports/col/report/gartners-quick-answe?pflpid=87207&pfsid=9OEaOGP29k: LogicGate is the AI-powered GRC platform leader, recognized by Gartner®. Work...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-c5776315` /developer/risk-cloud-api-getting-started/: has no description for search results (since 2026-12-18)
- `SITE-17-c6a70d71` /explore/resources/col/resource/logicgate-pwc-provision-29?pflpid=83790&pfsid=9OEaOGP29k: has no description for search results (since 2026-12-18)
- `SITE-17-cbc308de` `/developer/v2023-12-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpo...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-cd082bcd` `/developer/v2026-2-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-d451392c` `/developer/v2026-3-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-d5d3c149` `/developer/v2024-12-0-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpo...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-d634d493` `/developer/v2024-4-1-release-notes/: Review the latest changes to the Risk Cloud Open RESTful API, including new, deleted, deprecated, and changed API endpoi...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-d743c2f5` /news/logicgate-advances-agentic-grc-capabilities-with-its-summer-2026-release/: has no description for search results (since 2026-12-18)
- `SITE-17-dc8e421e` /explore/customer-stories/: has no description for search results (since 2026-12-18)
- `SITE-17-dd116b8f` /information-security-measures/: has no description for search results (since 2026-12-18)
- `SITE-17-de7df6bc` /explore/resources/col/resource/logicgate-ai-skills-overview-one-pager?pflpid=83790&pfsid=9OEaOGP29k: has no description for search results (since 2026-12-18)
- `SITE-17-e555a9ac` /explore/reports: has no description for search results (since 2026-12-18)
- `SITE-17-e8c2d43d` /developer/v2025-9-1-release-notes/: has no description for search results (since 2026-12-18)
- `SITE-17-eeb642a3` `/resources/reports/gartner-magic-quadrant-for-grc-tools-assurance-leaders/: LogicGate is the AI-powered GRC platform leader, recognized by Gartner®. Work sma...`: shares its description with pages that differ (since 2026-12-18)
- `SITE-17-f2c35a09` /news/: has no description for search results (since 2026-12-18)
- `SITE-17-f844adca` /company/: has no description for search results (since 2026-12-18)
- `SITE-17-f9c18449` /explore/tprm-content-playlist/config-newton-agentic-grc-engineer: has no description for search results (since 2026-12-18)
- `SITE-17-ff3b72b8` `/resources/customer-stories/building-a-roadmap-for-grc-maturity-at-united-community-bank/: United Community Bank wanted to take their risk program from under...`: shares its description with pages that differ (since 2026-12-18)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
