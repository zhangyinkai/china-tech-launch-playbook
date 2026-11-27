# Checklist 03: China Golden Tax IV e-Fapiao Readiness

Use this checklist before integrating China's Fully Digitalized E-Invoice (**数电票**) with an overseas SaaS platform, restaurant/hotel POS, or global ERP (NetSuite / SAP).

> **Full Guide:** [China e-Fapiao (Golden Tax IV) Integration Guide for SaaS & ERP (2026)](https://wechatdevpro.com/guides/china-efapiao-golden-tax-iv-integration-guide/)

---

## 1. Legal Entity & Tax Governance Sign-Off

- [ ] **Confirm a Mainland tax-registered legal entity exists**: Golden Tax IV VAT e-Fapiaos require a registered Chinese company with an 18-digit Unified Social Credit Code (USCC) and active STA digital tax enrollment.
- [ ] **Map single-entity vs. multi-entity routing**:
  - Multiple venues under **one** Chinese legal entity can share tax middleware credentials while isolating front-end branding and venue tax rules.
  - Franchises or multi-subsidiary groups require strict per-venue tenant credential isolation.
- [ ] **Lock down least-privilege finance onboarding**: Never ask client finance teams to email government tax passwords to developers. Provision the merchant profile using business-license info only, then have the client's local accountant bind their digital tax account directly inside the provider's official portal.
- [ ] **Sign off standardized commodity tax classification codes**: Confirm exact VAT rates (e.g., 6% hospitality/catering vs. 13% retail goods) and official 19-digit STA tax classification codes with the client's local tax advisor—note that distinct product categories sharing the same VAT rate still require distinct classification codes.

---

## 2. Guest Claim Experience & Cross-Border Delivery

- [ ] **Build a branded bilingual QR claim portal**: Replace ad-heavy Chinese-only vendor hosted pages with a clean EN/CN web or Mini Program claim screen hosted on your own China domain (e.g., `yourdomain.cn/fapiao/{order-token}`).
- [ ] **Plan practical company title / Tax ID lookup**: Combine an independent public-HTTPS China company lookup API (where needed), saved guest tax titles in your own database, and full manual entry fallback.
- [ ] **Fix Hong Kong & overseas PDF blocking**: Turn off default tax-vendor automated emails whose domestic download links frequently fail outside Mainland China. Fetch the cleared PDF on your Mainland bridge upon callback and email the **PDF directly as an attachment** (with the official tax bureau verification link as backup).

---

## 3. Reliability, Tax Sessions & ERP Reconciliation

- [ ] **Build a durable retry queue for digital tax session timeouts**: Under Golden Tax IV, real-name finance tax sessions periodically expire and require re-authentication—during which middleware typically rejects and drops requests. Persist every request (`PENDING` -> `AUTH_REQUIRED` -> `ISSUED`), alert finance immediately, and replay queued items once re-authenticated.
- [ ] **Enforce a Single Source of Truth with ERP / NetSuite**:
  - All POS-originated orders must be invoiced through your POS/SaaS pipeline—never manually inside the tax vendor back office (which breaks Order ID sync and risks duplicate invoicing).
  - Build a staff lookup screen to reprint or share a lost receipt's official e-Fapiao QR link.
  - Keep non-POS offline revenue (such as manual corporate contracts) explicitly separated unless dedicated sync endpoints are scoped.
- [ ] **Define Red-Letter Credit Memo ownership**: Align whether refunds/corrections (**Red-Letter Invoices / 红字发票**) are initiated in your SaaS console or finance back office, and verify status sync back to your ERP.

---

## 4. Production QA Before Go-Live

- [ ] Issue live test invoices for every active VAT rate (e.g., 6% service and 13% retail) and verify PDF line items with local finance.
- [ ] Open the delivered email and PDF attachment from **Hong Kong and an overseas network** (without a Mainland VPN).
- [ ] Run a controlled live **Red-Letter reversal** and verify ERP journal alignment end-to-end.
