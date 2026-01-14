# VIV Travel - Public Assets

Public CDN for VIV Travel static assets including icons, images, and Anima design exports.

## 📁 Folder Structure

```
public-assets/
├── anima/           # 177 files - Anima/Figma exported UI components
├── images/          # 93 files - Trip previews, backgrounds, placeholders
├── icons/           # 35 files - App icons, PWA icons
├── svg/             # 89 files - Vector icons and illustrations
└── figma-exports/   # Reserved for future Figma exports
```

## 🔗 Usage

Access assets via GitHub raw URLs:

```
https://raw.githubusercontent.com/VivAITravel/public-assets/main/anima/viv-icon.svg
https://raw.githubusercontent.com/VivAITravel/public-assets/main/images/trip-overview.png
https://raw.githubusercontent.com/VivAITravel/public-assets/main/icons/icon-192x192.png
```

## 🎨 Anima Assets Reference

Key UI components from VIV Design Core Figma:

| Asset | Description | Figma Node |
|-------|-------------|------------|
| `viv-icon.svg` | Primary VIV logo | 8397:30876 |
| `plan-trip-icon.svg` | Plan Trip action | 8526-31684 |
| `mappin.svg` | Location marker | - |
| `chatcircle.svg` | Chat indicator | - |
| `heart.svg` | Favorites/likes | - |

## 📱 PWA Icons

Located in `/icons/`:
- `icon-72x72.png` through `icon-512x512.png`
- `maskable-icon.png` for adaptive icons

## 🔄 Sync with Mobile Repo

Assets are mirrored from `VivAITravel/mobile/public/assets/`

```bash
# Update from mobile repo
Copy-Item -Path ../mobile/public/assets/anima/* -Destination ./anima/ -Recurse -Force
Copy-Item -Path ../mobile/public/assets/images/* -Destination ./images/ -Recurse -Force
Copy-Item -Path ../mobile/public/assets/icons/* -Destination ./icons/ -Recurse -Force
Copy-Item -Path ../mobile/public/assets/svg/* -Destination ./svg/ -Recurse -Force
```

## 📊 Asset Count

- **Anima**: 177 files
- **Images**: 93 files
- **Icons**: 35 files
- **SVG**: 89 files
- **Total**: 394 files

---

**Last Updated**: January 2026
