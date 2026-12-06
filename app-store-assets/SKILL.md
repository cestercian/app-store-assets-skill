---
name: app-store-assets
description: Apple App Store media specs and rules for screenshots, app previews (video), product page header and search results creative assets (iOS 27+), and the Asset Library. Use before designing, exporting, checking or uploading any App Store image or video, when an upload is rejected for size, or when reviewing App Store art against Apple's safe areas and content rules.
---

# App Store assets: specs and rules

Sources (read 6 Dec 2026). Re-read them if a number here is rejected, because Apple changes them:
- https://developer.apple.com/app-store/asset-best-practices/
- https://developer.apple.com/help/app-store-connect/reference/app-information/creative-assets-specifications
- https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications
- https://developer.apple.com/help/app-store-connect/reference/app-information/app-preview-specifications
- https://developer.apple.com/help/app-store-connect/manage-app-information/manage-your-app-store-assets
- https://developer.apple.com/app-store/app-previews/ and https://developer.apple.com/app-store/product-page/

Values marked ✓ were also confirmed in the App Store Connect upload UI during a real upload.

Full tables (all devices, Watch, Mac, TV, older iPads, statuses) are in `reference.md` next to this file.

## 1. Creative assets: header and search results (iOS 27 / iPadOS 27 and later)

Optional. Shown on the product page, in search results and when the app is featured.

| Placement | Ratio | Size (px) | Art safe area (w×h at x,y from top-left) | Image format |
|---|---|---|---|---|
| Product page header | 21:9 | 3840×1646 ✓ | 1646×661 at (1097, 493) ✓ | PNG only |
| Search results | 3:2 | 1920×1280 min to 3840×2560 max ✓ | 2168×1030 at (836, 765) ✓ (max size) | JPEG or PNG |
| Universal (header + search) | 16:9 | 5244×2950 ✓ | 1402×962 at (1921, 660) | PNG only |

- No alpha channel or transparency.
- Video versions: same ratio and size, 5–30 s, 30 or 60 fps, .mov/.m4v/.mp4, loop continuously, muted by default. Header video can be unmuted; search video can't.
- **Safe area is the rule that matters most.** iPhone portrait shows only a centre slice of the header. Keep every word and the focal point inside the safe-area box; let only background art run outside it.
- The search safe area above is for the 3840×2560 size. For 1920×1280, halve it: about 1084×515 at (418, 383). This is derived, not published.
- A universal asset can fill both slots via "Use header asset in search results". Only universal assets have that option.
- With no search asset, App Store search shows In-App Events, app previews or screenshots instead.

## 2. Screenshots

- JPEG or PNG, no alpha or transparency. 1–10 per device size and language.
- **Required:** iPhone with Dynamic Island (medium) and, if the app runs on iPad, iPad 13". Smaller sizes scale down from these when the UI is the same.
- Up to 3 appear in search results when there's no app preview.
- Use the app's real UI. Removing a screenshot also removes it from every size that uses a scaled copy.

| Display | Portrait sizes (px) | Notes |
|---|---|---|
| iPhone Dynamic Island (medium) | 1179×2556, 1206×2622 ✓ | **Required** |
| iPhone Dynamic Island (large) | 1260×2736, 1290×2796, 1320×2868 ✓ | Falls back to Face ID (large) |
| iPhone Face ID (large) | 1242×2688, 1284×2778 ✓ | |
| iPhone Face ID (medium) | 1080×2340, 1125×2436 ✓, 1170×2532 | |
| iPhone Duo inner | 2007×2853 (landscape 2853×2007 ✓) | Required from Apr 2027 for apps built with the iOS 27.1 SDK; adds the "made for iPhone Duo" badge |
| iPhone Duo outer | 1398×2034 | |
| iPad 13" | 2064×2752 ✓, 2048×2732 | **Required if the app runs on iPad** |

Landscape is the same pair swapped. Mac is 16:10 (1280×800 up to 2880×1800). Apple TV is 1920×1080 or 3840×2160. Vision Pro is 3840×2160.

## 3. App previews (video)

- Optional. Up to 3 per device size and language. They always play before screenshots.
- 15–30 s, ≤ 500 MB, ≤ 30 fps.
- H.264: 10–12 Mbps, .mov/.m4v/.mp4. ProRes 422 HQ: .mov.
- Audio: stereo, 256 kbps AAC (ProRes also allows PCM), 44.1 or 48 kHz.
- Poster frame defaults to 5 s. It can't be edited after the preview is approved.
- **Use the accepted resolution, not the device resolution:**
  - All modern iPhones, including Duo: 886×1920 ✓ portrait or 1920×886 landscape.
  - iPad 11" and 13": 1200×1600 or 1600×1200.
  - Mac, Apple TV: 1920×1080, landscape only. Vision Pro: 3840×2160.
- Show only in-app footage: no hands, no filming of a device. Don't imply features that don't exist (straightforward dissolves and fades).
- Disclose in-app purchases, subscriptions or required login. The text can sit in the footage or the end frame.
- Autoplay is muted, so the first seconds must work with no sound.

## 4. Content rules for all creative assets

Don't include:
- Prices, discounts, website URLs or the © symbol (no prices in previews or the description either).
- Logos or references to other platforms or marketplaces.
- Apple recognitions (Editor's Choice, App/Game of the Day, Apple Design Award) or any unverifiable claim or award.
- Seasonal or dated references ("new for spring") in previews.

Do:
- Meet a **4+ age rating**, even if the app is rated higher. No profanity, drugs, self-harm, hate, sexual content, inflammatory religious commentary, or **inaccurate or misleading quotes of religious texts**.
- For games: action is fine, but no gore and no weapons pointed at a person or the viewer.
- Keep one clear idea and a centred focal point; dense or cluttered art loses impact.
- Use short text that adds to the image rather than describing it, legible at small size.
- Localise text for every App Store language you ship.
- Make videos loop cleanly, avoid quick cuts, and work silently.

## 5. Uploading and review (App Store Connect)

- Roles: Account Holder, Admin, App Manager or Marketing.
- Path: app → version → Product Page Information → **Header and Search Results** → Header or Search Results → drop the file, or **Browse Assets** → Save. Screenshots and previews are under **App Previews and Screenshots**. Use **View All Sizes in Media Manager** for scaled sizes.
- Assets are reviewed. For a new app they go in with the version. Once the app has an approved version, an asset can be submitted alone from the **Asset Library**. Approved assets can be swapped onto a live version with Next → Publish, without a new version.
- An asset can be deleted only while it's "Prepare for Submission". Removing it from a placement keeps it in the Asset Library.
- Use **Preview** to check iPhone and iPad, both orientations and every language, before submitting.

## 6. Checklist before uploading

1. Exact pixel size for the slot (run `sips -g pixelWidth -g pixelHeight file`).
2. Correct format (header and universal are PNG only) and no alpha (`sips -g hasAlpha file` must say `no`).
3. All text and the focal point inside the safe-area box. Overlay the box and look.
4. No price, URL, ©, logos, other platforms, Apple awards or unverifiable claims.
5. 4+ safe, and any scripture or quotes accurate.
6. Required slots filled: iPhone Dynamic Island (medium), plus iPad 13" if the app runs on iPad.
7. Videos: duration, fps, accepted resolution, a sensible poster frame, and it works muted.
8. Check in App Store Connect's Preview tool.

## Gotchas from real uploads

- In the upload UI, find each slot by its "Supported sizes include …" text, not by position. Positions shift after each upload.
- iPhone Duo previews use the iPhone 886×1920 preview size, not the Duo screen size.
- Text placed outside the header safe area looks fine at full size but is cut on iPhone. This is the most common mistake.
