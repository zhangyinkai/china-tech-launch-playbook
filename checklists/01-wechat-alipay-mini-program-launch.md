# Checklist 01: WeChat & Alipay Mini Program Launch

Use this checklist before writing production frontend code or submitting an overseas/Mainland Mini Program for official platform review.

> **Full Guides:** [Overseas Registration Guide](https://wechatdevpro.com/guides/mini-program-registration-overseas/) · [Overseas Service Categories](https://wechatdevpro.com/guides/overseas-entity-service-categories/) · [60-Second Checker](https://wechatdevpro.com/tools/china-launch-checker/)

---

## 1. Entity & Service Category Validation (Week 1)

- [ ] **Confirm operating entity type**: Overseas entity (US/EU/UK/HK/SG/AU) vs. registered Mainland China entity (WFOE / local subsidiary).
- [ ] **Select the narrowest eligible service category**: Avoid broad umbrella categories that trigger unnecessary licensing reviews (e.g., use *Restaurant Line Up* or *Tools -> Appointment* if you do not process dine-in food delivery).
- [ ] **Check closed-beta & restricted categories early**:
  - Overseas entities **cannot** register in Social Networking/UGC, Live Streaming, Generative AI, Finance, or Healthcare.
  - Milk Powder, Health Products, Show Ticketing, and Tourist Tax Refund require closed-beta pre-approval.
- [ ] **Prepare original + translated qualifications**: Any required local license, trademark certificate, or authorization chain must include an English or Chinese translation matching the registered entity name.
- [ ] **Confirm filing obligations**: Domestic Mainland WeChat Mini Programs must complete WeChat Mini Program ICP filing inside the admin console before production release.

---

## 2. Single-Codebase Dual-Platform Architecture (WeChat + Alipay)

If you plan to reach Chinese users across both WeChat and Alipay without doubling maintenance costs:

- [ ] **Adopt a unified codebase** (e.g., Vue 3 / TypeScript via `uni-app`) for shared UI, state, and business logic.
- [ ] **Isolate platform adapters**: Keep login handshakes, subscribe-message prompts, QR code / short-link entry routing, and payment invocation behind clean platform wrapper modules.
- [ ] **Design HK / Mainland multi-region API routing**: Avoid calling US/EU origins directly from Mainland mobile clients; route Mainland traffic through Hong Kong or Mainland edge nodes with valid HTTPS certificates.
- [ ] **Whitelist every API and media domain**: Register all production REST API, WebSocket, upload, and CDN download domains inside both WeChat and Alipay developer consoles before QA.

---

## 3. Bilingual UX & Platform Policy Compliance

- [ ] **Bilingual copy & formatting**: Support clean EN / Simplified Chinese toggling, RMB currency formatting, and China phone/date formats.
- [ ] **Privacy policy & consent gates**: Present explicit user privacy consent prior to requesting phone numbers, location, or profile identifiers (mandatory for both WeChat and Alipay reviews).
- [ ] **No dead buttons or placeholder copy**: Review teams reject submissions containing "Coming Soon" tabs, broken links, or untranslated lorem ipsum.
- [ ] **Provide a working reviewer demo account**: If login is gated behind invite codes or existing memberships, supply a pre-seeded test credential in the submission notes.

---

## 4. Pre-Submission Real-Device QA

- [ ] Test cold-start QR code entry (scanning an external QR code directly into a deep page with parameters).
- [ ] Verify subscribe-message opt-in and live notification delivery on both iOS and Android physical devices.
- [ ] Verify token refresh and session expiry recovery after backgrounding the Mini Program.
- [ ] Confirm smooth fallback behavior if the user denies location, notification, or profile permissions.
