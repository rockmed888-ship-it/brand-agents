# Brand Agents site

**Website for Brand Agents** (the business and product).

| | |
|--|--|
| **Business name** | Brand Agents |
| **Product** | A named agent on your desk. It clicks. You stay on Send. |
| **SKU** | Starter · 3-day trial · then $29/mo |
| **Domain** | https://brandbyagents.com |

> This folder is the **website only**.  
> It does **not** modify the Windows desktop app at `Desktop\DaleRay`.

## Open locally

Double-click `index.html`, or:

```powershell
cd "$env:USERPROFILE\OneDrive\Desktop\brandbyagents.com"
Start-Process index.html
```

## Site map

| Page | File |
|------|------|
| Home | `index.html` |
| How it works | `how-it-works.html` |
| Trust & control | `trust.html` |
| Compare | `compare.html` |
| Pricing | `pricing.html` |
| Download | `download.html` |
| Agents | `agents.html` |
| About | `about.html` |
| Roadmap | `roadmap.html` |
| Legal | `legal/*` |
| Spec | `docs/PRODUCT_SPEC.md` |

## Deploy

Live: https://brandbyagents.com  
GitHub Pages fallback: https://rockmed888-ship-it.github.io/brand-agents/

```powershell
cd "$env:USERPROFILE\OneDrive\Desktop\brandbyagents.com"
npx netlify-cli deploy --prod --dir .
```

## Phone APKs

The Android APKs are not kept in the git tree. Download them from this release:

https://github.com/rockmed888-ship-it/brand-agents/releases/tag/apks-from-repo-2026-11-29

- [BeeDee.apk](https://github.com/rockmed888-ship-it/brand-agents/releases/download/apks-from-repo-2026-11-29/BeeDee.apk)
- [DD.apk](https://github.com/rockmed888-ship-it/brand-agents/releases/download/apks-from-repo-2026-11-29/DD.apk)

The Windows installer stays on the earlier `click-1` release:

https://github.com/rockmed888-ship-it/brand-agents/releases/tag/click-1
