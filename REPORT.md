# 2026 Focus & Distraction Blocker Comparison & Permission Audit

**Last Verified:** December 25, 2026
**Dataset:** `CHROME_PERMISSION_AUDIT_2026.csv`
**Disclosure:** Published by NoDopa AI. We explicitly document where competitors offer narrower permissions, open-source licensing, Firefox support, or OS-level/mobile blocking that NoDopa AI does not provide.

## Purpose

Users installing focus software grant browser extensions meaningful access to active tabs and page layouts. This audit compares **9 widely used focus tools** across:

1. Pricing and free-tier limits
2. Supported browsers and operating systems
3. Multi-platform in-page surface cleaning vs. full domain blocking
4. Account requirements and privacy/ownership posture
5. Permission scope notes

## Key Findings (Summary)

- **Narrowest browser host permissions (YouTube-only):** **Unhook** requests YouTube-scoped access on browsers like Firefox (`youtube.com`, `m.youtube.com`) rather than `<all_urls>`, making it the best choice for users who only want YouTube cleanup and minimal permissions.
- **Open-source local-only domain blocking:** **LeechBlock NG** (MPL 2.0) is completely free, open-source, supports up to 30 regex/time-budget block sets, and runs across Chromium and Firefox without external telemetry.
- **Strictest OS-level & desktop app locking:** **Cold Turkey Blocker** ($45 one-time Pro) enforces blocks outside the browser on Windows and macOS (apps, games, Frozen Turkey mode).
- **Strongest mobile + cross-device syncing:** **Freedom** (iOS/Android/Mac/Windows/browsers), **one sec** (mindful breathing pauses), and **ScreenZen** (generous freemium screen-time goals) outperform browser-only extensions when smartphone scrolling is the main problem.
- **Broadest multi-platform in-browser surface cleaning (free core):** **NoDopa AI** (`v1.0.2`, MV3) combines granular feed controls across **6 platforms** (YouTube 28+ toggles, Instagram 7, Reddit 5, X 5, Facebook 5, LinkedIn 3) with a 15m to 90m Focus Lock timer, calm 10-second Rescue Page, and Learning Queue with Focus Notes. It requires `<all_urls>` to apply multi-site rules and explicitly excludes 10 payment processor domains (`dodopayments.com`, `stripe.com`, `paypal.com`, `razorpay.com`, `paddle.com`, `lemonsqueezy.com`, `checkout.com`, `cashfree.com`, `payu.in`, `paytm.com`) from its content script.
- **Legacy MV3 caveat:** Older builds of **DF Tube** were disrupted by Chrome's Manifest V3 transition; users should verify the maintainer and permissions of any community MV3 port before installing.
- **Corporate ownership note:** **StayFocusd** remains free and effective for daily time caps, though privacy-sensitive users commonly review its ownership by analytics firm Sensor Tower before installing.

## Methodology & Limitations

- NoDopa AI values were audited directly from `lockout2/public/manifest.json` (`v1.0.2`) and `lockout2/src/lib/types.ts` on 2026-12-25.
- Competitor pricing, browser availability, and high-level permission behavior were verified from official web store listings, vendor pricing pages, and documentation in December 2026.
- Because browser extensions update frequently, verify the live Chrome Web Store / Firefox Add-ons / Edge Add-ons permission prompt immediately before installing any extension.
- Corrections or PRs with updated official links are welcome.
