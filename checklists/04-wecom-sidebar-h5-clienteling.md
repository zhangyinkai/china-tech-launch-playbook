# Checklist 04: WeCom (Enterprise WeChat) Sidebar H5 & Clienteling

Use this checklist when building a staff-facing WeCom Chat Sidebar H5 app connected to an overseas CRM, hospitality PMS, or retail platform.

> **Full Guide:** [WeCom Sidebar H5 & CRM Integration Guide for SaaS (2026)](https://wechatdevpro.com/guides/wecom-sidebar-h5-crm-integration-guide/)

---

## 1. App Architecture & Environment Setup

- [ ] **Choose Self-Built vs. Third-Party Service Provider model**: Use Self-Built only for a single corporate workspace; choose the Third-Party App / Template model for multi-tenant SaaS or multi-entity franchise rollouts.
- [ ] **Separate Dev / Staging and Production templates**: Never test new card formats or bookings against a live venue's WeCom workspace.
- [ ] **Configure trusted HTTPS domains & verification files**: Upload domain verification files to your exact sidebar origin and confirm valid SSL certificates reachable cleanly from Mainland China.
- [ ] **Centralize ticket & token caching on the backend**: Cache enterprise access tokens and JS-SDK signing tickets with proper TTL handling—never request fresh tokens per frontend page load.

---

## 2. Staff & External Guest Identity Resolution

- [ ] **Implement seamless staff binding**: Map authenticated WeCom staff IDs to existing user roles inside your global SaaS/CRM with minimal setup friction.
- [ ] **Build a 3-tier guest matching workflow**:
  1. Direct lookup via your persistent WeCom external contact <-> CRM guest ID mapping table;
  2. Multi-signal auto-suggestions (staff remarks, phone, email, booking ID);
  3. Manual fuzzy search with 1-click bind and unbind so front-desk teams are never blocked by nickname mismatches.
- [ ] **Handle context switches cleanly**: Confirm the sidebar refreshes context accurately when staff switch between single-guest external chats, group chats, and non-external internal chats.

---

## 3. Multilingual Cards & Mobile WebView Hardening

- [ ] **Support multilingual confirmation/product card previews**: Allow staff to switch card language (e.g., EN / Simplified / Traditional / JP) before pushing a 1-click card into the chat.
- [ ] **Harden SPA routing for dual-layer JS-SDK auth**: Verify enterprise + app-level JS-SDK authorization remains valid across route transitions on **both iOS and Android** WeCom clients.
- [ ] **Fix iOS WeCom WebView keyboard & safe-area issues**: Test search bars, dropdowns, and sticky footer buttons on a physical iPhone inside WeCom—confirm no blank gap or clipped buttons after dismissing the soft keyboard.
- [ ] **Add a hidden support diagnostics gesture**: Provide a subtle, support-only trigger (e.g., multi-tap version badge) displaying sanitized environment and auth state so remote engineers can troubleshoot field issues quickly.

---

## 4. Client Rollout & Operations

- [ ] Deliver a **bilingual (EN / CN) screenshot-backed installation guide** covering admin authorization, visible staff scope assignment, and pinning the app to the WeCom chat sidebar toolbar.
- [ ] Run a 5-minute end-to-end smoke test on both desktop (macOS/Windows) and mobile (iOS/Android) clients with each new venue before handover.
