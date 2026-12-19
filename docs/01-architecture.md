# 01 — Application Architecture

## 1. Framework & Build Identity

| Field | Observed Value | Evidence |
|---|---|---|
| Framework | Flutter (`flutterEmbedding=2`) | `base/AndroidManifest.xml` |
| Renderer | Skia (`io.flutter.embedding.android.EnableImpeller="false"`) | `base/AndroidManifest.xml` |
| Dart SDK | `3.13.2 (stable) (Tue Aug 25 01:01:12 2026 -0700) on "android_arm64"` | `ev_8cc33c0c...` (`identify_flutter_build`) |
| AOT Snapshot Profile | Unified (`FullAOT kind 2`), hash `0451907c2eaa8467e848c0067bfe8ed4` | `ev_26b83fb8...` (`inspect_dart_aot`) |
| Flutter Engine Build ID | `fdf0a0a6f673cdcfc6c0e5f8dc7c8828d63fb3b6` | `ev_8cc33c0c...` (`identify_flutter_build`) |
| C/C++ Toolchain | Android Clang `19.0.1` (`r530567e`, `+pgo +bolt +lto +mlgo`) | `ev_8cc33c0c...` (`identify_flutter_build`) |
| Build System | Gradle `8.14.5`, Kotlin Android Plugin `2.2.20` | `base/kotlin-tooling-metadata.json` |
| JVM Target | Java `17` (`sourceCompatibility` / `targetCompatibility`) | `base/kotlin-tooling-metadata.json` |
| Integrity / Licensing | Google Play Pairip (`com.pairip.application.Application`, 35 classes in `com.pairip.licensecheck`) | `base/AndroidManifest.xml`, `classes.dex` |

## 2. Native Libraries (`split_config.arm64_v8a.apk`)

| Library | Size (bytes) | SHA-256 | Role |
|---|---:|---|---|
| `libflutter.so` | 11,747,864 | `d70bbedc2b157630f90123a32ca894a6fa1816ec10cda9f335bada0692b376ee` | Flutter engine runtime |
| `libapp.so` | 6,947,720 | `82920667364b2386983979664cde9aa21a2b2990eb4b9a2c9ab770ba9ae1e1e8` | Compiled Dart AOT snapshot (`_kDartSnapshotText`: 4.95 MB, `_kDartSnapshotData`: 1.90 MB) |
| `libsticker_webp.so` | 4,693,240 | `91ea4864f0855216aa6fe25f4b7250e6e72677f2021a7c17d5865beae2ef5bdb` | Custom native `libwebp` animated sticker encoder/transcoder (498 exports) |
| `libdartjni.so` | 131,248 | `d60ed35a4b7eeeb2aebf65edfaf9f56c706051b6019f446d94ed5b341effc88f` | Dart `jni` / `jnigen` FFI bridge |
| `libdatastore_shared_counter.so` | 7,112 | *(split inventory)* | AndroidX DataStore multi-process counter |

### `libsticker_webp.so` Dependencies & JNI Surface
- **DT_NEEDED** (`ev_6b3146f2...`): `liblog.so`, `libdl.so`, `libm.so`, `libc.so`
- **JNI Exports** (`ev_0f116d11...`):
  - `Java_com_quivly_app_StickerContentProvider_nativeEncodeWebPAnimation` (addr `0x2e070`, size `1488`)
  - `Java_com_quivly_app_StickerContentProvider_nativeTranscodeAnimatedWebP` (addr `0x2e67c`, size `3112`)
  - `Java_com_quivly_app_StickerContentProvider_00024Companion_nativeEncodeWebPAnimation` (addr `0x2e670`, size `12`)
  - `Java_com_quivly_app_StickerContentProvider_00024Companion_nativeTranscodeAnimatedWebP` (addr `0x2f358`, size `20`)
- Also exports standard `libwebp` / `libwebpdemux` / `libwebpmux` / `libsharpyuv` symbols (e.g., `WebPAnimDecoderNewInternal`, `WebPAnimEncoderGetError`, `WebPEncodeLosslessRGB`, `SharpYuvConvert`).

## 3. Custom Android Host Classes (`classes.dex`)

Only **3 application-specific classes** exist under `Lcom/quivly/app/`:
1. `com.quivly.app.MainActivity` — Flutter launcher activity (`singleTop`, `taskAffinity=""`, `hardwareAccelerated=true`, `configChanges=0x40003fb4`, `windowSoftInputMode=0x10`).
2. `com.quivly.app.StickerContentProvider` — Exported WhatsApp-compatible sticker pack provider (`authorities="com.quivly.app.stickercontentprovider"`, `readPermission="com.whatsapp.sticker.READ"`).
3. `com.quivly.app.StickerSyncForegroundService` — Non-exported foreground service (`foregroundServiceType="0x1"` / `dataSync`).

*(Note: `classes.dex` has 11,933 classes, `classes2.dex` has 37 classes, and `classes3.dex` has 2,507 classes — the vast majority are Google Play Services, Unity Ads, AndroidX, Protobuf, OkHttp, and Flutter plugins.)*

## 4. Flutter Platform Channels & Background Tasks

Observed in `libapp.so`:

### Custom App Channels
- `com.quivly.app/whatsapp_exporter`
  - Observed method names: `isWhatsAppInstalled`, `addStickerPack`
- `com.quivly.app/native_sync_progress` — Likely EventChannel/MethodChannel streaming conversion progress from `StickerSyncForegroundService`
- `com.quivly.app/database_events` — Likely notifying Flutter UI when native/background sync mutates sticker data

### WorkManager Background Task
- Task name: `com.quivly.app.gdriveAutoBackupTask`
- Entry library URI: `package:quivly/services/background_backup_worker.dart`

### Standard Plugin / Pigeon Channels Observed
- `dev.flutter.pigeon.firebase_core_platform_interface.FirebaseCoreHostApi.*`
- `dev.flutter.pigeon.firebase_app_check_platform_interface.FirebaseAppCheckHostApi.activate`
- `dev.flutter.pigeon.firebase_crashlytics_platform_interface.FirebaseCrashlyticsHostApi.*`
- `dev.flutter.pigeon.firebase_remote_config_platform_interface.FirebaseRemoteConfigHostApi.*`
- `dev.flutter.pigeon.google_sign_in_android.GoogleSignInApi.*`
- `dev.flutter.pigeon.shared_preferences_android.SharedPreferencesApi.*`
- `dev.flutter.pigeon.url_launcher_android.UrlLauncherApi.*`
- `dev.flutter.pigeon.workmanager_platform_interface.WorkmanagerHostApi.*` / `WorkmanagerFlutterApi.*`
- `plugins.flutter.io/google_mobile_ads` & `/ump`
- `plugins.flutter.io/firebase_app_check`, `firebase_crashlytics`, `firebase_remote_config`, `firebase_remote_config_updated`
- `plugins.flutter.io/path_provider`, `shared_preferences`, `url_launcher`
- `dev.fluttercommunity.plus/device_info`, `package_info`, `share`

## 5. Observed Dart Service Layer

Class/log identifiers observed in `libapp.so`:
- `AdService` — Banner, interstitial, and rewarded ads + weekly rewarded export tracking
- `BillingService` — RevenueCat entitlement checks (`checkEntitlementStatus`) & offerings (`fetchOfferings`)
- `CrashlyticsService` — Global error handlers with corrupted-image-frame interception and local fallback logging
- `GoogleAuthService` — Google Sign-In / Drive AppData authorization
- `PromoCodeService` — Queries Cloud Firestore REST API `promo_codes` collection
- `RemoteConfigService` — Firebase App Check + over-the-air Remote Config fetch/activate & live stream updates with local fallback defaults
- `UserTierService` — Free vs. Pro tier gating (pack cap, export quota, favorites, backups, ads)

## 6. Local Persistence Schema

### SQLite Tables (`sqflite`, observed verbatim in `libapp.so`)

```sql
CREATE TABLE sticker_packs (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  identifier TEXT NOT NULL UNIQUE,
  name TEXT NOT NULL,
  trayIconPath TEXT NOT NULL,
  isAnimated INTEGER NOT NULL,
  isFavourite INTEGER NOT NULL DEFAULT 0,
  createdAt TEXT NOT NULL
);

CREATE TABLE local_stickers (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  filePath TEXT NOT NULL UNIQUE,
  packIdentifier TEXT,
  isAnimated INTEGER NOT NULL,
  addedAt TEXT NOT NULL
);

CREATE TABLE pack_stickers (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  packIdentifier TEXT NOT NULL,
  stickerFilePath TEXT NOT NULL,
  addedAt TEXT NOT NULL,
  UNIQUE(packIdentifier, stickerFilePath)
);
```

*(Schema migration observed: `ALTER TABLE sticker_packs ADD COLUMN isFavourite INTEGER NOT NULL DEFAULT 0`.)*

### SharedPreferences Keys Observed
- `quivly_language_mode`
- `quivly_gdrive_auto_backup`
- `gdrive_auto_backup_enabled`
- `gdrive_auto_backup_schedule`
- `gdrive_cached_cloud_backups`
- `gdrive_last_backup_time`
- `gdrive_wifi_only`
- `weekly_ad_exports_` (key prefix)
- `tiktok_dom_selector_regex` (Remote Config or cached selector key)

### Archive Formats
- **`.quivlypack`** (`application/x-quivlypack`): Portable single-pack share/import archive (contains `pack_manifest`).
- **`.quivlybackup`**: Full library backup archive (contains `backup_manifest`, packs, images, favorites, and unassigned stickers).

## 7. APK Signing Posture (`ev_2d89078c...`)

- **v1 (JAR signing)**: Absent
- **v2 & v3**: Present (`schemes_agree_on_signer: true`, `strongest_scheme: v3`, `self_consistent: true`)
- **v3.1 / rotation lineage**: Absent
- **Source Stamp**: Present (`STAMP_TYPE_DISTRIBUTION_APK`, `https://play.google.com/store`)
- **Limitation**: Structural inspection only — cryptographic signature verification was not performed by REA.
