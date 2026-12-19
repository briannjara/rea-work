# 02 — Android Manifest, Split APKs & Resources

## 1. Split APK Inventory

Inspected with REA `inspect_artifact` (0 integrity contradictions across all 4 files):

| File | Size (bytes) | SHA-256 | Entries | `hasCode` | Notes |
|---|---:|---|---:|---|---|
| `base.apk` | 14,331,841 | `dc54b205daa90c3786413dafa1b82e922277d0c8a5325c436b05b6fe9663b6bb` | 459 | `true` | DEX (`classes.dex`–`classes3.dex`), `assets/`, `res/`, `resources.arsc`, `gatewayprotocol/`, protos |
| `split_config.arm64_v8a.apk` | 23,642,844 | `d08423a8f8ba8aba6f1b516114fb9f7edce544fb65fc4189a21bf9c045ad5a58` | 11 | `false` | `splitTypes="base__abi"`, 5 `arm64-v8a` `.so` libraries |
| `split_config.en.apk` | 74,137 | `9d6d47dd4a12db39331b0e14b9f21173568ab0526ad6696ae375e9f31f4981ea` | 7 | `false` | `en-AU`, `en-CA`, `en-GB`, `en-IN`, `en-XC` string tables |
| `split_config.xxhdpi.apk` | 198,456 | `99aefc777e88ff57228943bf14a9049ce4b89e231151527a21b21957185f22e3` | 60 | `false` | `splitTypes="base__density"`, `xxhdpi`/`xhdpi` drawables |

---

## 2. Android Manifest Summary (`base/AndroidManifest.xml`)

### Package Declaration
- `package="com.quivly.app"`
- `android:versionName="1.7.28"`, `android:versionCode="44"`
- `android:minSdkVersion="24"`, `android:targetSdkVersion="36"`, `android:compileSdkVersion="36"` (Android 16)
- `android:requiredSplitTypes="base__abi,base__density"`
- `android:extractNativeLibs="false"`
- `<application android:label="Quivly" android:name="com.pairip.application.Application" android:appComponentFactory="androidx.core.app.CoreComponentFactory">`

### Permissions
| Category | Permissions |
|---|---|
| **Network** | `android.permission.INTERNET`, `android.permission.ACCESS_NETWORK_STATE` |
| **Billing & Licensing** | `com.android.vending.BILLING`, `com.android.vending.CHECK_LICENSE` |
| **Foreground Services & Notifications** | `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_SHORT_SERVICE`, `POST_NOTIFICATIONS`, `WAKE_LOCK` |
| **Ads & Privacy Sandbox** | `com.google.android.gms.permission.AD_ID`, `ACCESS_ADSERVICES_TOPICS`, `ACCESS_ADSERVICES_ATTRIBUTION`, `ACCESS_ADSERVICES_AD_ID` |
| **Biometric / SDK-merged** | `USE_BIOMETRIC`, `USE_FINGERPRINT`, `com.google.android.providers.gsf.permission.READ_GSERVICES` |
| **App-private** | `com.quivly.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (`signature`) |
| **Legacy Storage** | **None** — relies on SAF (`file_picker`), `content://` URIs, and app-private storage |

### `<queries>` Package Visibility
- **WhatsApp & Forks (9 packages)**: `com.whatsapp`, `com.whatsapp.w4b`, `com.gbwhatsapp`, `com.whatsapp.plus`, `com.yowhatsapp`, `com.fmwhatsapp`, `com.aero`, `com.ogwhatsapp`, `com.whatsapp.dual`
- **Store**: `com.android.vending`
- **Intents**:
  - `com.whatsapp.intent.action.ENABLE_STICKER_PACK`
  - `android.intent.action.PROCESS_TEXT` (`text/plain`)
  - `android.intent.action.GET_CONTENT` (`*/*`)
  - `android.support.customtabs.action.CustomTabsService`
  - `android.intent.action.VIEW` (`https`, `sms`)
  - `android.intent.action.INSERT` (`vnd.android.cursor.dir/event`)
  - `android.intent.action.DIAL` (`tel:`)
  - `com.android.vending.billing.InAppBillingService.BIND`
  - `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND`

### Deep Links & Intent Filters (`com.quivly.app.MainActivity`)
1. **Launcher**: `MAIN` + `LAUNCHER`
2. **Import Quivly Sticker Pack (broad)**: `VIEW` & `SEND`, categories `DEFAULT` + `BROWSABLE`, schemes `file` & `content`, MIME `*/*`
3. **Import Quivly Sticker Pack (typed)**: `VIEW` & `SEND`, categories `DEFAULT` + `BROWSABLE`, schemes `file` & `content`, MIME types:
   - `application/octet-stream`
   - `application/zip`
   - `application/x-zip-compressed`
   - **`application/x-quivlypack`** (custom pack format)
4. **No `https://` App Links** are declared.

### Exported Components
| Component | Type | Permission / Guard | Purpose |
|---|---|---|---|
| `com.quivly.app.MainActivity` | Activity | None | Entry point & `.quivlypack`/zip receiver |
| `com.quivly.app.StickerContentProvider` | Provider | `readPermission="com.whatsapp.sticker.READ"` | WhatsApp sticker pack API (`com.quivly.app.stickercontentprovider`) |
| `androidx.work.impl.background.systemjob.SystemJobService` | Service | `BIND_JOB_SERVICE` | WorkManager scheduler |
| `com.google.android.gms.auth.api.signin.RevocationBoundService` | Service | `REVOCATION_NOTIFICATION` | Google Sign-In revocation |
| `com.amazon.device.iap.ResponseReceiver` | Receiver | `com.amazon.inapp.purchasing.Permission.NOTIFY` | Bundled by RevenueCat SDK |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | Receiver | `DUMP` | WorkManager diagnostics |
| `androidx.profileinstaller.ProfileInstallReceiver` | Receiver | `DUMP` | ART baseline profile install |

### Notable Non-Exported Components
- `com.quivly.app.StickerSyncForegroundService` (`foregroundServiceType="0x1"` / `dataSync`)
- `com.pichillilorenzo.flutter_inappwebview_android.*` (`InAppBrowserActivity`, `ChromeCustomTabsActivity`, `TrustedWebActivity`, `ActionBroadcastReceiver`)
- `dev.fluttercommunity.plus.share.ShareFileProvider` (`com.quivly.app.flutter.share_provider`) & `SharePlusPendingIntent`
- `io.flutter.plugins.urllauncher.WebViewActivity`
- `com.unity3d.services.ads.adunit.*` & `com.unity3d.ads.adplayer.FullScreenWebViewDisplay`
- `com.google.android.gms.ads.*` (`AdActivity`, `MobileAdsInitProvider`, `AdService`, `OutOfContextTestingActivity`, `NotificationHandlerActivity`)
- `com.android.billingclient.api.ProxyBillingActivity` & `ProxyBillingActivityV2`
- `com.revenuecat.purchases.amazon.purchasing.ProxyAmazonBillingActivity` & `SimulatedStoreErrorDialogActivity`
- `androidx.credentials.playservices.*` (`CredentialProviderMetadataHolder`, `HiddenActivity`, `IdentityCredentialApiHiddenActivity`)
- `com.google.firebase.components.ComponentDiscoveryService` (registrars for Core, App Check [Play Integrity, reCAPTCHA, Debug], Crashlytics, Remote Config, Sessions, Installations, ABT, DataTransport)
- `com.google.firebase.provider.FirebaseInitProvider`
- `androidx.room.MultiInstanceInvalidationService`
- `com.pairip.licensecheck.LicenseActivity`

> **Push Notification Observation**: Manifest sets `com.google.firebase.messaging.default_notification_icon` metadata, but **no `FirebaseMessagingService`** is declared.

### Notable Application `<meta-data>`
- `flutterEmbedding = 2`
- `io.flutter.embedding.android.EnableImpeller = false`
- `io.flutter.embedded_views_preview = true`
- `com.google.android.gms.ads.APPLICATION_ID` = *(redacted)*
- `com.google.android.gms.ads.flag.OPTIMIZE_AD_LOADING = true`
- `com.google.android.gms.ads.flag.OPTIMIZE_INITIALIZATION = true`
- `com.google.android.play.billingclient.version = 8.3.0`
- `com.android.vending.splits.required = true`, `derived.apk.id = 3`

---

## 3. APK Structure & Assets

### `base.apk` Top-Level Layout
- `AndroidManifest.xml`, `resources.arsc`, `stamp-cert-sha256`, `kotlin-tooling-metadata.json`, `DebugProbesKt.bin`
- `classes.dex` (11,933 classes), `classes2.dex` (37 classes), `classes3.dex` (2,507 classes)
- `assets/` (48 files)
- `res/` (229 files)
- `gatewayprotocol/` (35 Unity Ads v1 `.proto` definitions)
- `google/` (10 files), `kotlin/` (8 files), `META-INF/` (86 files), `okhttp3/` (1 file)
- Root `.proto` files: `byte_string_store.proto`, `client_analytics.proto`, `universal_request_store.proto`, `webview_configuration_store.proto`
- 29 root `*.properties` SDK descriptors (see [docs/03-dependencies-and-backend.md](03-dependencies-and-backend.md))

### `base/assets/flutter_assets/`
- **Branding & Icons**: `app_icon.png`, `app_icon_512.png`, `app_icon_foreground.png`, `splash_logo.png`, `logo_horizontal_dark.png`, `logo_horizontal_white.png`
- **Fonts (`FontManifest.json`)**:
  - `fonts/MaterialIcons-Regular.otf` (15,188 bytes)
  - `packages/cupertino_icons/assets/CupertinoIcons.ttf` (257,628 bytes)
  - No custom display font bundled (runtime font fetching via `fonts.gstatic.com` / `google_fonts`)
- **Shaders**: `ink_sparkle.frag`, `stretch_effect.frag`
- **Plugin Web Assets**: `packages/flutter_inappwebview/assets/t_rex_runner/t-rex.{css,html}`, `packages/flutter_inappwebview_web/assets/web/web_support.js`
- **Manifests & Notices**: `AssetManifest.bin`, `FontManifest.json`, `NativeAssetsManifest.json` (`native-assets: {}`), `NOTICES.Z` (119,301 bytes compressed / 1,445,904 bytes uncompressed, 1,659 license blocks)

### Non-Flutter Assets (`base/assets/`)
- `ad-viewer/` (29 files): Unity Ads HTML/JS ad viewer v1.37.1 (`adViewer.*.js`, `ad-viewer-vendors.*.js`, `mraid.0.0.6.js`, `omsdk-v1.js`, `omid-session-client-v1.js`, `config.ad-viewer.json`, localized JS bundles)
- `dexopt/baseline.prof` & `baseline.profm`

### `base/res/` & `split_config.xxhdpi.apk`
- `base/res/` contains: `anim` (18), `anim-v21` (1), `animator` (6), `color` (10), `color-v23` (7), `drawable` (81), `drawable-anydpi-v23` (1), `drawable-hdpi-v4` (1), `drawable-v21` (8, incl. `background.png`, `launch_background.xml`), `drawable-v23` (1), `drawable-watch-v20` (4), `interpolator` (7), `layout` (68 standard AndroidX/AppCompat/AdMob/HSDP/Preference layouts), `layout-v26` (1), `layout-watch-v20` (2), `menu` (1), `mipmap-*` (6), `raw` (2: `firebase_common_keep.xml`, `firebase_crashlytics_keep.xml`), `xml` (4).
- `base/res/xml/`:
  - `flutter_share_file_paths.xml` (`cache-path`: `share_plus/`)
  - `image_share_filepaths.xml` (`files-path`: `image_provider/`)
  - `provider_paths.xml` (`external-path`: `.`)
  - `splits0.xml` (lists 75 Play Store language splits; only `en` split installed in this bundle)
- `split_config.xxhdpi.apk/res/` contains: `drawable-xxhdpi-v4` (43), `drawable-xhdpi-v4` (6), `drawable-anydpi-v21/24` (2), `drawable-ldrtl-xxhdpi-v17` (1), `drawable-night-xxhdpi-v8` (1), including `splash.png`, `android12splash.png`, `ic_launcher_foreground.png`, `ic_launcher_monochrome.png`, `ic_stat_name.xml`, and AppCompat / Google Sign-In drawables.

### Localization
- **In-app strings** (inside `libapp.so` & verified at runtime in Settings): **English (UK)**, **English (US)**, **Español**, **Português**, plus **System Default** (`quivly_language_mode`).
- **Android ARSC strings** (`base/resources.arsc`, 364 strings): Contains native notification copy (`Quivly Sticker Sync`, `Starting sticker sync...`, `Syncing %1$d stickers...`, `Synced %1$d stickers successfully!`) and Firebase project identifiers (`quivly-app-drive-backup`, `quivly-app-drive-backup.firebasestorage.app`).
- **`en/resources.arsc`**: 153 strings across `en-AU`, `en-CA`, `en-GB`, `en-IN`, `en-XC`.
