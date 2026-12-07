# -.and-

Two standalone, **100% offline** React Native (Expo) mobile applications built for the Islamic dars series taught by **Abu Zakariyya Muhammad Al-Wolqitiy (`አቡ ዘከሪያ ሙሀመድ አል-ወልቂጢይ`, `@selefiacom`)**. Each Kitab lives in its own completely independent app with bundled MP3 audio lessons, bundled high-resolution Kitab page images + original PDF export/share, bookmarks, completion tracking, listening stats, Paper/Sepia/Night reading themes, font sizing (`Compact` / `Normal` / `Large`), Amharic, Arabic & English UI localization with RTL support, and smooth touch-drag audio scrubbing.

## Standalone Applications

| # | App Folder | Title (Amharic / Arabic) | Package ID | Bundled Lessons | Bundled Kitab Pages |
|---|---|---|---|---|---|
| 1 | [`qawaid-al-arba-app`](./qawaid-al-arba-app) | **ቀዋዒዱል አርበዕ** (`القواعد الأربع`) | `com.ummahtech.qawaidalarba` | 3 MP3s (`1h 07m`) | 8 Pages + PDF |
| 2 | [`usul-al-iman-app`](./usul-al-iman-app) | **ኡሱሉል ኢማን** (`كتاب أصول الإيمان`) | `com.ummahtech.usulaliman` | 26 MP3s (`10h 32m`) | 68 Pages + PDF |

## Features
- **100% Offline Execution**: Every MP3 audio lesson and every Kitab page is packaged directly inside each standalone APK — zero internet access required after installation.
- **Modern Gradient UI/UX**: Custom multi-stop gradient hero cards, themed color palettes (Royal Indigo & Cyan for *Al-Qawa'id Al-Arba'*, Jewel Emerald & Teal for *Usul Al-Iman*), floating mini-player, colorful bento progress stats, and custom geometric Islamic cover & icon artwork.
- **Audio Learning Suite**: Background playback with lock-screen controls, floating mini-player, full-screen player with smooth tap & drag scrubber, `-15s` / `+15s` skip, `0.75x`–`2.0x` playback speed, sleep timer, Up Next preview, saved playback position per lesson, favorites, and search/status filters.
- **Integrated Offline Kitab Reader**: Fast vertical page viewer with automatic last-page restore, zoom (`1.0x` / `1.4x` / `1.8x`), Paper / Sepia / Night reading palettes, quick numeric page jump + page grid, floating page stepper (`< Page / Total >`), plus Open External PDF & Share PDF actions.
- **Trilingual Interface (`am` / `ar` / `en`)**: Instant Amharic, Arabic (full RTL), and English switching, Light & Dark modes, and persistent offline progress storage.

## Local Development

Inside either app directory (for example `qawaid-al-arba-app`):

```bash
cd qawaid-al-arba-app
npm install
npx expo start --offline
```

## Automated Android APK Releases

GitHub Actions (`.github/workflows/build-apks.yml`) automatically runs `npx expo prebuild --platform android --non-interactive`, compiles standalone Android Release APKs for both apps in parallel, and publishes them together to **GitHub Releases**:

- `Al-Qawaid-Al-Arba-Wolkite-v1.0.0.apk`
- `Usul-Al-Iman-Wolkite-v1.0.0.apk`

## Teacher & Developer Contact
- **Teacher / Ustaz**: Abu Zakariyya Muhammad Al-Wolqitiy (`@selefiacom`)
- **Developer**: Abdilkerim Juhar (`አብዱልከሪም` / `@Abdu_1_dev`)
- **Channel**: https://t.me/UmmahTechEthiopia
