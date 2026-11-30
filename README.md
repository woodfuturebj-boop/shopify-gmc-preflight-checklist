# Google Merchant Center Shopify Pre-Appeal Checklist 2026 (22-Rule Cooldown Guard)

Complete all **5 phases** below before clicking **Request Review** in Google Merchant Center to avoid burning a 7-day appeal cooldown on preventable storefront contradictions.

- **Interactive 1-Click Auto-Scan & Checklist (GitHub Pages)**: [https://woodfuturebj-boop.github.io/shopify-gmc-preflight-checklist/](https://woodfuturebj-boop.github.io/shopify-gmc-preflight-checklist/)
- **1-Click Read-Only Storefront Audit (`$0` if clean)**: [https://storepolicycheck.com/?utm_source=github_pages_en](https://storepolicycheck.com/?utm_source=github_pages_en)
- **GMC Misrepresentation Appeal Change-Log Generator**: [https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator](https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator)
- **Live Google Chrome Web Store Extension**: [https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb](https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb)
- **Read-Only MCP Server (Remote HTTP + `npx`)**: [https://github.com/woodfuturebj-boop/storepolicycheck-mcp](https://github.com/woodfuturebj-boop/storepolicycheck-mcp)

---

## Phase 1: Business Identity, Street Address & Support Email MX
- [ ] Identical physical street address across `/pages/contact`, Footer, Terms of Service, and Privacy Policy (verify shared registered-agent addresses like `30 N Gould St` do not contradict warehouse headers)
- [ ] Custom-domain support email publishes valid DNS MX records (emails do not bounce) -> [Free MX & Entity Checker](https://storepolicycheck.com/tools/shopify-trust-email-address-checker?utm_source=github_pages_en)
- [ ] Zero leftover template emails, `Lorem ipsum` placeholders, fake "Est. 2015" claims on newly registered domains, or HTTP 404 footer links
- [ ] Clear corporate registration vs. 3PL warehouse fulfillment disclosure

## Phase 2: Shipping & Return Policy Verbatim Cross-Page Parity
- [ ] Homepage announcement bar free-shipping threshold matches `/policies/shipping-policy` to the exact dollar/pound/euro
- [ ] Order cutoff, handling days (e.g. `1–2 business days`), and transit days stated explicitly
- [ ] `/policies/refund-policy` states exact return window (`14+ days` statutory minimum for UK/EU)
- [ ] Explicit clause stating **who pays return shipping postage** and exact restocking fee (`$0` or amount) -> [Free 22-Rule Verbatim Audit](https://storepolicycheck.com/?utm_source=github_pages_en)

## Phase 3: `?variant=` JSON-LD Price, Dawn Schema & Bundle/Subscription App Overrides
- [ ] Every `?variant=` visible buy-box price equals `Offer.price` in `application/ld+json` -> [Free Variant JSON-LD & Plugin Checker](https://storepolicycheck.com/tools/shopify-variant-json-ld-price-checker?utm_source=github_pages_en)
- [ ] Kaching Bundles / WideBundle defaults to the **1-unit single pack** on initial page load
- [ ] Recharge / Seal / Appstle defaults to **One-Time Purchase** (not Subscribe & Save)
- [ ] Shopify Dawn `{{ product | structured_data }}` checked for conflicting SEO app `hasMerchantReturnPolicy` days -> [Dawn Copy-Paste Liquid Guide](https://storepolicycheck.com/guides/shopify-dawn-missing-hasmerchantreturnpolicy-gmc-impact?utm_source=github_pages_en)
- [ ] Adding 1 item to `/cart/add.js` injects zero auto-checked paid shipping protection or hidden handling fees

## Phase 4: Jan 31, 2027 `500×500 px` Product Images & `robots.txt` Crawl Access
- [ ] All primary (`image_link`) and gallery (`additional_image_link`) photos measure **≥ 500 × 500 px** with clean aspect ratios (mandatory Jan 31, 2027) -> [Free 5,000-SKU 500×500 Image Checker](https://storepolicycheck.com/tools/gmc-image-size-checker?utm_source=github_pages_en)
- [ ] Zero promotional text (`FREE SHIPPING`, `50% OFF`) in product titles or `0g` physical weights
- [ ] `robots.txt` permits `Googlebot`, `Googlebot-Image`, and `Storebot-Google` -> [Free robots.txt Tester](https://storepolicycheck.com/tools/shopify-robots-txt-googlebot-tester?utm_source=github_pages_en)

## Phase 5: Timestamped Re-Review Appeal Change-Log & Private GMC Sync
- [ ] Generate a timestamped English GMC Re-Review Appeal Change-Log documenting exact fixed URLs -> [GMC Appeal Letter & Change-Log Generator](https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator?utm_source=github_pages_en)
- [ ] GMC **Business Information** legal name, street address, and verified phone match storefront footer
- [ ] GMC **Shipping & Returns** settings match storefront thresholds, handling/transit days, and return fees
- [ ] Real Incognito guest checkout tested: shipping & tax match policy with zero surprise fees

---

## Companion Ecosystem Tools (Zero Shopify Admin Write Access)
- **Chrome Web Store Extension**: [https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb](https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb)
- **GMC Misrepresentation Appeal Letter Generator**: [https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator](https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator)
- **Read-Only MCP Server for Claude / Cursor (0 Credentials)**: [https://github.com/woodfuturebj-boop/storepolicycheck-mcp](https://github.com/woodfuturebj-boop/storepolicycheck-mcp) · Remote Streamable HTTP: `https://storepolicycheck.com/api/mcp`
- **13-Tool Public Pricing & MCP Matrix (Verified 2026-11-30: `$29` One-Time Pass vs. ShopSniff `$99`, GMC Scanner `500-SKU cap`, ShieldKit/GMC Scout/ClearCheck/AdNabu/Markifact)**: [https://storepolicycheck.com/compare/shopify-gmc-audit-tools](https://storepolicycheck.com/compare/shopify-gmc-audit-tools)
- **Kaching Bundles + Recharge Price Mismatch Guide (2026)**: [https://storepolicycheck.com/guides/shopify-kaching-bundles-recharge-gmc-price-mismatch-fix?utm_source=github_pages_en](https://storepolicycheck.com/guides/shopify-kaching-bundles-recharge-gmc-price-mismatch-fix?utm_source=github_pages_en)
- **GMC 3–5 Min Uncut Video Verification & 3PL/Dropshipping Pre-Review Guide (2026)**: [https://storepolicycheck.com/guides/google-merchant-center-video-verification-shopify-checklist?utm_source=github_pages_en](https://storepolicycheck.com/guides/google-merchant-center-video-verification-shopify-checklist?utm_source=github_pages_en)
- **Why 5,000-SKU Automated 500×500 Sweeps Beat Manual `/products.json?limit=250` Checks (Jan 31, 2027 Rule)**: [https://storepolicycheck.com/tools/gmc-image-size-checker?utm_source=github_pages_en](https://storepolicycheck.com/tools/gmc-image-size-checker?utm_source=github_pages_en)
