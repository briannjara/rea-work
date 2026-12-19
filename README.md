# Quivly (`com.quivly.app`) — Reverse Engineering & Architecture Investigation

Comprehensive static and runtime technical investigation of **Quivly** (`com.quivly.app` v1.7.28, build `44`), performed as the foundation for a clean-room understanding and recreation of its functionality, UI, navigation, and behavior.

> [!IMPORTANT]
> **Redaction & Ethics Notice**
> - No proprietary APKs, `.dex`, `.so`, or private assets are committed to this repository (excluded via [`.gitignore`](.gitignore)).
> - No API keys, bot tokens, ad unit IDs, game IDs, test device IDs, device serial numbers, or personal user screenshots/data are included.
> - Runtime observations were strictly read-only/non-destructive: no purchases, account changes, destructive actions, or authentication bypasses were performed. The in-app TikTok Messages WebView tab was intentionally skipped to avoid capturing personal messages.

---

## Target Application

| Property | Value |
|---|---|
| **Application Name** | Quivly |
| **Package Name** | `com.quivly.app` |
| **Version** | `1.7.28` (`versionCode: 44`) |
| **SDK Levels** | `minSdkVersion: 24` / `targetSdkVersion: 36` / `compileSdkVersion: 36` (Android 16) |
| **Distribution Splits** | `base.apk`, `split_config.arm64_v8a.apk`, `split_config.en.apk`, `split_config.xxhdpi.apk` |
| **Framework** | **Flutter** (Dart `3.13.2` AOT, Skia renderer — `EnableImpeller=false`) |
| **Build Toolchain** | Gradle `8.14.5`, Kotlin Android Plugin `2.2.20`, Java `17` |
| **Integrity Wrapper** | Google Play Pairip (`com.pairip.application.Application`, `CHECK_LICENSE`) |
| **Installer (test device)** | `com.android.vending` (Google Play Store) |

## What Quivly Does

Quivly is a sticker extraction, management, and WhatsApp-export utility built around five core capabilities:

1. **TikTok Sticker Extraction**: Embeds `https://www.tiktok.com` / `/login` / `/messages` inside `flutter_inappwebview` and matches sticker media from TikTok CDNs (`ibyteimg`, `tiktokcdn`, `muscdn`, `byteoversea`, `byteimg`).
2. **Local WebP Transcoding & Library**: Converts static and animated media to 512×512 WebP on-device using a custom native C/C++ library (`libsticker_webp.so` wrapping `libwebp`), tracked via a foreground service (`StickerSyncForegroundService`) and stored in SQLite.
3. **WhatsApp Export & Sharing**: Exposes an exported `StickerContentProvider` guarded by `com.whatsapp.sticker.READ` and queries WhatsApp plus 8 WhatsApp forks/variants. Also imports/exports portable `.quivlypack` and `.quivlybackup` archives.
4. **Cloud Backup (Pro)**: Uses Google Sign-In + Google Drive API v3 (`drive.appdata` scope) and WorkManager periodic jobs to keep the latest 5 automated backups in the user's isolated AppData folder.
5. **Freemium Monetization**: Uses RevenueCat (`purchases_flutter`) over Google Play Billing `8.3.0`, alongside AdMob (`25.4.0`), Unity Ads (`4.12.5`), and Google UMP (`4.0.0`).

---

## High-Level Architecture

```mermaid
flowchart TB
    subgraph Flutter["Flutter UI & Dart AOT (libapp.so, Dart 3.13.2)"]
        UI["5-Tab Navigation Shell<br/>(TikTok | Synced | Packs | Favorites | Settings)"]
        Services["Dart Services<br/>(Ad, Billing, Crashlytics, GoogleAuth,<br/>PromoCode, RemoteConfig, UserTier)"]
        DB[("SQLite (sqflite)<br/>sticker_packs | local_stickers | pack_stickers")]
        Prefs[("SharedPreferences / DataStore")]
        WM["WorkManager<br/>(gdriveAutoBackupTask)"]
    end

    subgraph Android["Thin Android Host Shell (com.quivly.app)"]
        Main["MainActivity<br/>(VIEW/SEND .quivlypack & zip)"]
        Sync["StickerSyncForegroundService<br/>(dataSync)"]
        Provider["StickerContentProvider<br/>(perm: com.whatsapp.sticker.READ)"]
        Native["libsticker_webp.so<br/>(libwebp animation encoder/transcoder)"]
    end

    subgraph External["External Apps & Remote Services"]
        WA["WhatsApp & 8 Forks/Variants"]
        TT["TikTok Web (InAppWebView)"]
        FB["Firebase (Core, App Check,<br/>Crashlytics, Remote Config, Firestore)"]
        GD["Google Drive API v3<br/>(drive.appdata)"]
        Ads["RevenueCat / Play Billing 8.3<br/>AdMob 25.4 / Unity Ads 4.12.5"]
    end

    UI --> Services
    UI --> DB
    UI --> Prefs
    UI --> TT
    Services --> FB
    Services --> GD
    Services --> Ads
    WM --> GD
    Services -->|"com.quivly.app/whatsapp_exporter"| Provider
    Services -->|"com.quivly.app/native_sync_progress"| Sync
    Services -->|"com.quivly.app/database_events"| DB
    Provider --> Native
    Provider --> WA
    Main --> UI
```

---

## Navigation Map (Observed at Runtime)

```mermaid
flowchart LR
    Launch["Cold Launch (~506 ms)"] --> Packs["Packs Tab (Default)"]
    Packs --> TikTok["TikTok Tab"]
    Packs --> Synced["Synced Tab<br/>(All | Animated | Static)"]
    Packs --> Favorites["Favorites Tab<br/>(Pro Gate)"]
    Packs --> Settings["Settings Tab"]

    Packs -->|"Tap pack card"| PackDetail["Pack Detail Screen<br/>(Add | Share | Export to WA)"]
    Packs -->|"Tap + (when 5/5 packs)"| Paywall["Unlock Quivly Pro<br/>(Bottom Sheet)"]
    Favorites -->|"Tap Upgrade / CTA"| Paywall
    Settings -->|"Upgrade to Quivly Pro"| Paywall
    Settings -->|"Backup & Restore"| Backup["Backup & Restore<br/>(GDrive Auto + .quivlybackup)"]
    Settings -->|"App Info & Support"| Info["App Info & Support<br/>(Support, FAQ, Privacy, Terms, Rate)"]
```

---

## Investigation Status

| Area | Status | Documentation |
|---|---|---|
| A. Application Architecture | **Complete (static)** | [docs/01-architecture.md](docs/01-architecture.md) |
| B. Android Manifest | **Complete (static)** | [docs/02-manifest-and-resources.md](docs/02-manifest-and-resources.md) |
| C. APK Structure & Resources | **Complete (static)** | [docs/02-manifest-and-resources.md](docs/02-manifest-and-resources.md) |
| D. Dependencies & SDKs | **Complete (static)** | [docs/03-dependencies-and-backend.md](docs/03-dependencies-and-backend.md) |
| E. Runtime UI via ADB | **Complete (non-destructive)** | [docs/04-runtime-ui-and-navigation.md](docs/04-runtime-ui-and-navigation.md) |
| F. Backend Investigation | **Partial (static + startup logcat)** | [docs/03-dependencies-and-backend.md](docs/03-dependencies-and-backend.md) |

---

## Documentation Index

- **[docs/01-architecture.md](docs/01-architecture.md)** — Flutter/Dart build facts, native libraries, JNI bindings, host classes, platform channels, Dart service layer, SQLite schema, SharedPreferences keys, APK signing posture.
- **[docs/02-manifest-and-resources.md](docs/02-manifest-and-resources.md)** — Manifest breakdown (permissions, `<queries>`, intent filters, exported/non-exported components), split APK inventory & SHA-256 digests, `flutter_assets/`, `ad-viewer/`, XML configs, localization.
- **[docs/03-dependencies-and-backend.md](docs/03-dependencies-and-backend.md)** — Full third-party SDK/library inventory (`NOTICES.Z`, `*.properties`, `META-INF/*.version`, DEX package prefixes), publicly observable backend endpoints (redacted), and security notes.
- **[docs/04-runtime-ui-and-navigation.md](docs/04-runtime-ui-and-navigation.md)** — Live ADB observations on Android 16: launch metrics, visual design tokens, detailed breakdown of all 8 observed screens/sheets, widget keys, freemium quotas/pricing, startup logcat summary, and unknowns.

---

## Tooling & Methodology

- **Analysis Environment**: REA (`inspect_artifact`, `inspect_apk_signature`, `identify_flutter_build`, `inspect_dart_aot`, `inspect_native_exports`, `inspect_elf_dependencies`, `list_adb_devices`, `inspect_adb_device`, `inspect_adb_package`, `inspect_adb_display`, `inspect_adb_window`, `start_adb_app`, `capture_adb_screen`, `read_adb_logcat`) + read-only Node.js binary parsers for AXML, ARSC, DEX headers, `AssetManifest.bin`, and `NOTICES.Z`.
- **Host Limitations**: `REA_JADX_MCP_JAR` and `apktool` were not configured during this session, so Kotlin/Java source decompilation of `StickerContentProvider` and `StickerSyncForegroundService` was not performed.

## Key Open Unknowns

1. Exact Kotlin implementation of `StickerContentProvider` / `StickerSyncForegroundService` (requires JADX MCP JAR + JDK 17+).
2. Exact injected JavaScript DOM selector logic inside the TikTok WebView (`tiktok_dom_selector_regex` and extraction script).
3. Remote Config key names and server-side default limits (e.g., weekly rewarded ad caps, interstitial cooldowns).
4. Runtime UI of the **TikTok** tab (intentionally skipped to preserve privacy), the **Create Pack** modal (when `< 5` packs), the **WhatsApp Export selector modal**, and the **Promo Code** redemption trigger (`PromoCodeService` / `settings_app_version_gesture_detector`).
5. Purpose of the redacted embedded Telegram Bot API endpoint (`api.telegram.org`) observed in `libapp.so`.
