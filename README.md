# App Store Assets: a Claude Code skill

Every size, safe area and content rule your AI agent needs to make App Store screenshots, app previews and the new iOS 27 product page header and search art. It gets them right the first time, without the rejected uploads.

![App Store sizes at a glance](assets/sizes-at-a-glance.png)

## Why

App Store Connect rejects anything that is a few pixels off. The new **creative assets** (product page header and search results art, iOS 27 / iPadOS 27) add *safe areas*: on iPhone, the App Store shows only the middle of your header. Put your headline outside the box and it gets cut. Apple spreads these rules over half a dozen pages. This skill puts them in one place that Claude Code (or any agent that reads skills) loads the moment you ask for App Store art.

## What's inside

| File | What it holds |
|---|---|
| [`app-store-assets/SKILL.md`](app-store-assets/SKILL.md) | Creative asset sizes and safe areas, required screenshot sizes, app preview video specs, Apple's content do's and don'ts, how upload and review work, an 8-step pre-upload checklist, and gotchas from a real submission |
| [`app-store-assets/reference.md`](app-store-assets/reference.md) | Full tables: every iPhone, iPad, iPhone Duo, Mac, Apple TV, Vision Pro and Apple Watch screenshot size, every app preview resolution and codec, In-App Event media, text limits and asset statuses |

### Safe areas, drawn to scale

![Product page header safe area](assets/header-safe-area.png)
![Search results safe area](assets/search-safe-area.png)
![Universal asset safe area](assets/universal-safe-area.png)

## Install

**Claude Code (personal, all projects)**

```bash
git clone https://github.com/cestercian/app-store-assets-skill.git
cp -R app-store-assets-skill/app-store-assets ~/.claude/skills/
```

**One project only:** copy the `app-store-assets` folder into that project's `.claude/skills/`.

Then ask your agent something like *"make my App Store header"* or *"check these screenshots before I upload them"*, and it loads the skill automatically.

## Where the information comes from

All specs come from Apple's own public documentation, read on 6 December 2026, and are restated here in our own words:

- [App Store asset best practices](https://developer.apple.com/app-store/asset-best-practices/)
- [Creative assets specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/creative-assets-specifications)
- [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications)
- [App preview specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/app-preview-specifications)
- [Manage your App Store assets](https://developer.apple.com/help/app-store-connect/manage-app-information/manage-your-app-store-assets)
- [Upload app previews and screenshots](https://developer.apple.com/help/app-store-connect/manage-app-information/upload-app-previews-and-screenshots)
- [App previews](https://developer.apple.com/app-store/app-previews/) and [Product page](https://developer.apple.com/app-store/product-page/)

Values marked ✓ in the skill were also confirmed in App Store Connect's own upload screens during a real app submission. One value, the safe area for the smaller 1920×1280 search image, is derived by halving the published one. The skill says so where it appears.

Apple updates these pages. If App Store Connect rejects a size listed here, trust the error message and please open an issue.

## Contributing

Spot a changed number? Open an issue or a pull request with a link to the Apple page that shows it.

## License

[MIT](LICENSE). The diagrams in `assets/` are original work, released under the same license.

## Disclaimer

This is an independent, community project. It is not affiliated with, endorsed by or sponsored by Apple Inc. Apple, App Store, App Store Connect, iPhone, iPad, Apple TV, Apple Watch and Apple Vision Pro are trademarks of Apple Inc., registered in the U.S. and other countries. Always check Apple's current documentation before submitting.
