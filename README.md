# China Tech Launch Playbook (2026)

> Practical, English-language architecture checklists for overseas SaaS teams, hospitality groups, retail brands, and agencies launching production software in Mainland China.

Most international engineering teams already have strong developers and can build polished UI quickly. Where China launches actually stall is **local platform compliance and infrastructure**: WeChat/Alipay review rules, multi-merchant payment clearing regulations, Golden Tax IV e-Fapiao clearance, WeCom enterprise authorization, Mainland cloud hosting, and ICP/PSB filings.

This repository collects concise, field-tested pre-launch checklists distilled from real China market rollouts—written in plain English without vendor fluff.

---

## Quick Start: 60-Second Interactive Diagnostic

Not sure whether you need a Chinese legal entity (WFOE), cross-border vs. domestic payments, ICP filing, or Golden Tax IV e-Fapiao?

- **Interactive Tool:** [China Tech Launch & WeChat Readiness Checker](https://wechatdevpro.com/tools/china-launch-checker/) *(Free, 5 questions, generates a copyable Markdown blueprint)*

---

## Playbook Checklists

| # | Checklist | Best For | Full Deep-Dive Guide |
|---|---|---|---|
| **01** | [WeChat & Alipay Mini Program Launch](./checklists/01-wechat-alipay-mini-program-launch.md) | Overseas entities & Mainland WFOEs building single-codebase Mini Programs | [Overseas Registration Guide](https://wechatdevpro.com/guides/mini-program-registration-overseas/) · [Service Categories](https://wechatdevpro.com/guides/overseas-entity-service-categories/) |
| **02** | [China Payments: Cross-Border vs. Partner / ISV](./checklists/02-china-payments-partner-isv-vs-cross-border.md) | E-commerce brands, POS vendors & multi-venue SaaS avoiding illegal secondary clearing | [Partner & ISV Guide](https://wechatdevpro.com/guides/wechat-pay-alipay-saas-pos-integration-guide/) · [Cross-Border Pay Guide](https://wechatdevpro.com/guides/wechat-pay-cross-border-guide/) |
| **03** | [Golden Tax IV e-Fapiao Readiness](./checklists/03-golden-tax-iv-efapiao-readiness.md) | Hospitality, retail & ERP (NetSuite/SAP) teams launching Mainland digital tax invoicing | [Golden Tax IV e-Fapiao Guide](https://wechatdevpro.com/guides/china-efapiao-golden-tax-iv-integration-guide/) |
| **04** | [WeCom (Enterprise WeChat) Sidebar H5](./checklists/04-wecom-sidebar-h5-clienteling.md) | Global CRM, hospitality & retail teams building staff-to-WeChat clienteling sidebars | [WeCom Sidebar H5 Guide](https://wechatdevpro.com/guides/wecom-sidebar-h5-crm-integration-guide/) |
| **05** | [Mainland Cloud, ICP & PSB Filing](./checklists/05-mainland-cloud-icp-psb-filing.md) | Engineering leads hosting web portals, DNS, email, and CI/CD for Mainland users | [Cross-Border E-Commerce Guide](https://wechatdevpro.com/guides/cross-border-ecommerce-wechat/) |

---

## High-Level Decision Matrix: Overseas Entity vs. Mainland Entity (WFOE)

| Capability | Overseas Entity Only (No China WFOE) | Mainland China Entity (WFOE / Subsidiary) |
|---|---|---|
| **WeChat Mini Program** | Supported for approved categories (Cross-Border E-Commerce, Tools, Tourism, Restaurant Line-Up, etc.) | Full access to domestic categories (subject to industry permits) |
| **Restricted Categories** *(Social, Live Video, GenAI, Finance, Healthcare)* | Not supported | Supported only with required Chinese industry licenses |
| **WeChat Pay / Alipay** | Cross-Border via licensed overseas PSP (charge RMB, settle USD/EUR/HKD) | Domestic RMB Direct Mode, or Multi-Merchant Partner / ISV Mode |
| **Golden Tax IV e-Fapiao** | Not supported (issue standard commercial receipts) | Full automated digital VAT e-Fapiao via certified tax middleware |
| **Mainland Web Hosting (ICP + PSB)** | Not eligible (host in HK/SG with China-optimized edge routing) | Eligible for Mainland Alibaba Cloud / Tencent Cloud ECS, OSS & CDN |
| **WeCom External Clienteling** | Requires a registered Mainland entity or local operating partner | Full enterprise workspace, external WeChat chats, and sidebar H5 apps |

---

## Core Architectural Principles for Foreign Teams

1. **Keep Your Global Core Clean**: Host your primary global SaaS, ERP, or PMS where your engineering team operates (AWS/GCP/Azure), and isolate China-specific payment, tax, and WeCom adapters inside a lightweight **Mainland or Hong Kong localization bridge**.
2. **Validate Categories Before Writing UI**: A polished app built under a restricted or misclassified WeChat category will be rejected at platform review. Confirm entity type, sub-category, and translated qualification documents in Week 1.
3. **Always Test on Physical Devices & Live Networks**: Desktop simulators hide iOS WeCom WebView keyboard quirks, real-device QR short-link routing, 0.01 RMB live payment polling, and Hong Kong/overseas geo-blocking on domestic PDF links.
4. **Separate Operational Ownership Early**: Keep finance tax credentials, merchant refund authorizations, and production WeCom admin scopes owned directly by the client's local entity—never hardcoded under a developer's personal account.

---

## Maintainer & Technical Support

Maintained by **York** ([WeChatDev Pro](https://wechatdevpro.com/)) — a Shenzhen-based senior full-stack engineer (10+ years experience) helping overseas SaaS teams, hospitality groups, and brands ship China-market integrations asynchronously in clear written English.

- **Website & Case Studies:** https://wechatdevpro.com/
- **Free 60-Second Readiness Checker:** https://wechatdevpro.com/tools/china-launch-checker/
- **Need a 24-Hour Feasibility Review?** https://wechatdevpro.com/contact/

---

## License

MIT — feel free to fork, adapt for internal architecture reviews, or open an issue if you notice a China platform policy update.
