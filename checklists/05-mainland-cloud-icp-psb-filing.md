# Checklist 05: Mainland China Cloud, ICP & PSB Filing Readiness

Use this checklist when deciding where to host web portals, APIs, static assets, and transactional email for users in Mainland China.

> **Interactive Diagnostic:** [60-Second China Launch Readiness Checker](https://wechatdevpro.com/tools/china-launch-checker/)

---

## 1. Hosting Region Decision: Mainland China vs. Hong Kong / Singapore

- [ ] **Do you hold a registered Mainland China legal entity?**
  - **Yes -> Mainland Hosting Eligible**: You can host on Alibaba Cloud or Tencent Cloud Mainland (OSS, ECS, CDN) for sub-50ms domestic load times, subject to ICP and PSB filings.
  - **No (Overseas Entity Only) -> Near-China Edge Hosting**: Deploy static frontends and API proxies in Hong Kong or Singapore with China-friendly routing; do not purchase Mainland servers that require an ICP license you cannot obtain.
- [ ] **Audit external third-party scripts**: Remove or replace blocked/slow overseas browser dependencies (Google Fonts, reCAPTCHA, Facebook/Twitter pixels, unproxied US CDNs) that silently stall page loads for Mainland users.

---

## 2. Domain, ICP & Public Security Bureau (PSB) Filings (Mainland Hosting)

- [ ] **Register/transfer the domain with a MIIT-accredited registrar** (such as Alibaba Cloud) and complete domain real-name verification under the exact Chinese legal entity name.
- [ ] **Budget 2–3 weeks for MIIT ICP Filing (*ICP 备案*)**: Domain cannot serve public web traffic on Mainland servers until ICP approval is issued.
- [ ] **Complete Public Security Bureau Filing (*公安联网备案*)** within 30 days of launch.
- [ ] **Display compliant footer disclosures**: Render the approved ICP number (linking to the official MIIT registry) and PSB badge/number cleanly in the footer of Mainland web pages.

---

## 3. Infrastructure, Email & CI/CD Best Practices

- [ ] **Automate DNS and OSS/CDN deployments**: Manage DNS records and static/container builds via repeatable scripts and CI/CD (e.g., GitHub Actions) rather than manual console uploads.
- [ ] **Use reliable domestic transactional email delivery**: Overseas mail relays frequently hit latency or spam-filtering issues with Chinese corporate inboxes and QQ/163 mail—configure SPF/DKIM/DMARC properly on a China-friendly service (such as Alibaba Cloud DirectMail).
- [ ] **Separate production secrets & audit cross-border data flows**: Keep Mainland entity credentials scoped to Mainland cloud vaults and confirm personal/tax data handling aligns with local legal counsel before scaling.

---

## 4. Launch-Day Network QA

- [ ] Test page load speed, asset rendering, and API latency from **real Mainland China mobile networks (China Mobile / Unicom / Telecom 4G/5G)**—not just overseas Wi-Fi or VPNs.
- [ ] Test the same flows from **Hong Kong and an overseas network** to ensure cross-border stakeholders and travelers experience zero geo-blocks.
