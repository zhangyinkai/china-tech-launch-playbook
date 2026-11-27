# Checklist 02: China Payments — Cross-Border vs. Partner / ISV Architecture

Use this checklist to choose a PBOC-compliant payment model and prevent production checkout discrepancies across POS terminals, web portals, and Mini Programs.

> **Full Guides:** [WeChat Pay Partner & Alipay ISV Guide](https://wechatdevpro.com/guides/wechat-pay-alipay-saas-pos-integration-guide/) · [Cross-Border WeChat Pay Guide](https://wechatdevpro.com/guides/wechat-pay-cross-border-guide/)

---

## 1. Choose the Right Compliant Model

| Business Scenario | Recommended Payment Architecture | Key Compliance Rule |
|---|---|---|
| **Overseas brand selling to Chinese consumers (no China entity)** | **Cross-Border WeChat Pay / Alipay+** via licensed overseas PSP | Charge RMB, settle into overseas USD/EUR/GBP/HKD account; respect customs declaration rules for physical goods |
| **Single Mainland entity (1 legal company)** | **Direct Mainland Merchant Mode** | Standard API v3 / Alipay merchant setup under your China subsidiary |
| **SaaS, POS, or franchise serving multiple China venues** | **WeChat Pay Partner Mode + Alipay ISV Proxy Mode** | **Zero funds custody**: 100% of funds settle directly to each venue's bank account (avoids illegal PBOC secondary clearing / *"Erqing"*) |

---

## 2. Multi-Merchant SaaS / POS Pre-Launch Checklist

- [ ] **Separate platform credentials from tenant routing**: Maintain one centralized platform signing identity and map each venue to its own sub-merchant ID (WeChat) and OAuth authorization token (Alipay).
- [ ] **Verify sub-merchant refund permissions before go-live**: Payment collection authorization does **not** automatically grant Partner API refund permission on WeChat Pay—enforce a pre-flight check during store onboarding.
- [ ] **Normalize currency units inside your gateway**: WeChat Pay expects integer cents (*Fen*), whereas Alipay expects decimal Yuan strings—isolate conversion behind one internal order ledger.
- [ ] **Implement unified POS barcode auto-routing**: Let cashiers scan with one scanner without manually toggling "WeChat" vs. "Alipay" by inspecting standard barcode prefix ranges automatically.
- [ ] **Attach ISV rebate tracking identifiers**: Ensure partner/ISV tracking fields are consistently injected so eligible transaction rebates are credited properly.

---

## 3. Asynchronous State Machine & Edge-Case Protection

- [ ] **Handle "User Entering PIN" pending states**: Large POS scans return an in-progress status while the guest confirms Face ID/PIN on their phone. Lock the POS order into a bounded polling loop rather than letting the cashier re-scan and double-charge.
- [ ] **Implement automatic timeout reversal**: If a pending scan exceeds the timeout window without confirmation, trigger a safe cancel/reverse call so no phantom charge settles later.
- [ ] **Enforce idempotency on refunds and webhooks**: Deduplicate duplicate webhook deliveries and enforce unique refund request IDs across network retries.
- [ ] **Automate T+1 financial reconciliation**: Schedule a daily job to fetch official settlement statements from both payment networks, verify file integrity, and flag any penny-level mismatch against your internal order ledger.

---

## 4. Production Smoke Testing

- [ ] Run controlled **0.01 RMB live production transactions** on physical iOS/Android devices and physical POS barcode scanners (sandboxes rarely mirror full multi-tenant clearing rules).
- [ ] Verify end-to-end: charge -> webhook confirmation -> receipt print / order close -> partial refund -> full refund -> T+1 settlement bill match.
