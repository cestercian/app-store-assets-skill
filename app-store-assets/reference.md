# Full reference tables

Read 6 Dec 2026 from Apple's App Store Connect Help. Portrait is listed first; landscape is the same numbers swapped.

## Screenshots: every size

### iPhone
| Display | Devices | Portrait (px) | Falls back to |
|---|---|---|---|
| Duo outer | iPhone Duo | 1398×2034 | – |
| Duo inner | iPhone Duo | 2007×2853 | – |
| Dynamic Island (large) | Air, 18/17/16/15 Pro Max, 16/15 Plus, 14 Pro Max | 1260×2736, 1290×2796, 1320×2868 | Face ID (large) |
| Face ID (large) | 14 Plus, 13/12/11 Pro Max, 11, XS Max, XR | 1242×2688, 1284×2778 | Dynamic Island (large) |
| Dynamic Island (medium), **required** | 18 Pro, 17 Pro, 17, 16 Pro, 16, 15 Pro, 15, 14 Pro | 1179×2556, 1206×2622 | Face ID (large) |
| Face ID (medium) | 17e, 16e, 14, 13 Pro/13/13 mini, 12 Pro/12/12 mini, 11 Pro, XS, X | 1080×2340, 1125×2436, 1170×2532 | Dynamic Island (medium) |
| Home Button (large) | 8/7/6S/6 Plus | 1242×2208 | Face ID (medium) |
| Home Button (medium) | SE 2nd/3rd, 8, 7, 6S, 6 | 750×1334 | Home Button (large) |
| Home Button 4" | SE 1st, 5S, 5C, 5 | 640×1096 (no status bar) or 640×1136 | Home Button (medium) |
| Home Button 3.5" | 4S, 4 | 640×920 or 640×960 | Home Button 4" |

### iPad
| Display | Portrait (px) | Falls back to |
|---|---|---|
| 13", **required if the app runs on iPad** | 2064×2752, 2048×2732 | – |
| 12.9" (2nd gen Pro) | 2048×2732 | 13" |
| 11" | 1488×2266, 1512×2316, 1668×2420, 1668×2388, 1640×2360 | 13" |
| 10.5" | 1668×2224 | 12.9" |
| 9.7" | 1536×2008/2048, 768×1004/1024 | 10.5" |

### Other platforms
- Mac: 1280×800, 1440×900, 2560×1600 or 2880×1800.
- Apple TV: 1920×1080 or 3840×2160.
- Vision Pro: 3840×2160.
- Apple Watch (same size across all languages):
  - 422×514 (Ultra 4/3)
  - 410×502 (Ultra 2/1)
  - 416×496 (Series 12/11/10)
  - 396×484 (Series 9/8/7)
  - 368×448 (Series 6/5/4, SE)
  - 312×390 (Series 3/2/1)

## App preview: accepted resolutions
| Display | Portrait | Landscape |
|---|---|---|
| iPhone Duo, Dynamic Island L/M, Face ID L/M | 886×1920 | 1920×886 |
| Home Button 5.5" and 4" | 1080×1920 | 1920×1080 |
| Home Button 4.7" | 750×1334 | 1334×750 |
| Home Button 3.5" | not supported | – |
| iPad 13", 12.9", 11", 10.5" | 1200×1600 | 1600×1200 |
| iPad 9.7" (and 12.9" alt) | 900×1200 | 1200×900 |
| Mac, Apple TV | – | 1920×1080 |
| Vision Pro | – | 3840×2160 |

### Encoding
| | H.264 | ProRes 422 HQ |
|---|---|---|
| Bitrate | 10–12 Mbps | VBR ~220 Mbps |
| Profile | Progressive, up to High Profile Level 4.0 | Progressive |
| Max fps | 30 | 30 |
| Container | .mov / .m4v / .mp4 | .mov |

- Audio: stereo (1 track with 2 channels, or 2 mono tracks L/R), 256 kbps AAC (or PCM 16/24/32-bit), 44.1 or 48 kHz, all tracks enabled.
- Length 15–30 s. Size ≤ 500 MB. Up to 3 per size and language.
- Processing can take up to 24 h.

## In-App Event media
- Card: 16:9, 1920×1080 to 3840×2160.
- Details: 9:16, 1080×1920 to 2160×3840.
- Images: JPEG/PNG, ≤ 500 MB. Video: 5–30 s, 30/60 fps, .mov/.m4v/.mp4.

## Text limits (product page)
- Name 30 characters.
- Subtitle 30 characters.
- Promotional text 170 characters (editable without review, not indexed for search).
- Keywords 100 characters, comma-separated, no spaces. No trademarks, competitor names, "app" or category names.
- In-app purchase name 35 characters, description 55 characters. Up to 20 promoted in-app purchases.

## Asset statuses
Uploading → Processing → Prepare for Submission → Ready for Review → Waiting for Review → In Review → Accepted / Approved / Rejected. Archived assets are hidden unless you filter for them.

## Reliability note
Apple's Help pages load their spec tables after a long navigation block; these numbers were extracted from the full page text and cross-checked between two separate reads. The header, search, universal, iPhone, iPad and Duo-preview sizes and the header/search safe areas also match what App Store Connect's own upload UI showed during a real upload. If App Store Connect rejects a size, trust the error message and re-read the source page.
