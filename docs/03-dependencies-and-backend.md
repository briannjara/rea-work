# 03 — Dependencies, Third-Party SDKs & Backend Clues

## 1. Root SDK Versions (`base/*.properties`)

| Library | Version |
|---|---|
| `billing` (Google Play Billing) | `8.3.0` |
| `play-services-ads` / `play-services-ads-api` | `25.4.0` |
| `play-services-ads-identifier` | `18.0.0` |
| `user-messaging-platform` (Google UMP) | `4.0.0` |
| `play-services-auth` | `21.6.0` |
| `play-services-auth-base` | `18.0.10` |
| `play-services-auth-api-phone` | `18.0.2` |
| `play-services-auth-blockstore` | `16.4.0` |
| `play-services-identity-credentials` | `16.0.0-alpha08` |
| `play-services-fido` | `21.0.0` |
| `googleid` | `1.2.0` |
| `integrity` (Play Integrity) | `1.4.0` |
| `recaptcha` | `18.7.1` |
| `play-services-recaptchabase` | `16.1.0` |
| `play-services-cronet` | `18.0.1` |
| `play-services-base` / `basement` | `18.9.0` |
| `play-services-tasks` | `18.4.0` |
| `play-services-appset` | `16.0.1` |
| `play-services-location` | `19.0.0` |
| `play-services-places-placereport` | `17.0.0` |
| `play-services-measurement-base` / `sdk-api` | `20.1.2` |
| `firebase-encoders` / `encoders-proto` | `17.0.0` / `16.0.0` |
| `firebase-measurement-connector` | `20.0.1` |
| `core-common` | `2.0.4` |
| `hsdp` | `2.1.0` |

## 2. Notable AndroidX / Kotlin Versions (`META-INF/*.version`)

| Artifact | Version |
|---|---|
| `androidx.core` / `core-ktx` | `1.18.0` |
| `androidx.activity` / `activity-ktx` | `1.9.0` |
| `androidx.appcompat` | `1.6.1` |
| `androidx.biometric` | `1.1.0` |
| `androidx.browser` | `1.9.0` |
| `androidx.constraintlayout` | `2.2.1` |
| `androidx.credentials` / `play-services-auth` | `1.6.0` |
| `androidx.datastore` / `preferences` | `1.1.7` |
| `androidx.exifinterface` | `1.4.1` |
| `androidx.fragment` / `fragment-ktx` | `1.7.1` |
| `androidx.lifecycle` | `2.10.0` |
| `androidx.preference` | `1.2.1` |
| `androidx.profileinstaller` | `1.4.0` |
| `androidx.room` | `2.5.0` |
| `androidx.savedstate` | `1.4.0` |
| `androidx.security:security-crypto` | `1.1.0-alpha03` |
| `androidx.sqlite` | `2.3.0` |
| `androidx.startup` | `1.1.1` |
| `androidx.swiperefreshlayout` | `1.1.0` |
| `androidx.webkit` | `1.15.0` |
| `androidx.window` | `1.2.0` |
| `androidx.work:work-runtime` / `ktx` | `2.9.1` |
| `com.google.dagger:dagger` | `2.57.2` |
| `kotlinx-coroutines` (`core`, `android`, `play-services`) | `1.11.0` |
| **Unity Ads SDK** *(observed at runtime logcat)* | **`4.12.5` (`41205`)** |

## 3. Flutter / Dart / Native Packages (`NOTICES.Z` & DEX)

### Key Dart & Flutter Plugins
- **Core / State / Utils**: `flutter`, `cupertino_icons`, `equatable`, `intl`, `uuid`, `fixnum`, `json_annotation`, `checked_yaml`, `yaml`, `args`, `glob`, `file`, `posix`, `process`, `synchronized`, `spring_animation`, `universal_io`, `material_color_utilities`
- **Web & Networking**: `flutter_inappwebview` (`com.pichillilorenzo.flutter_inappwebview_android`, 308 DEX classes), `webview_flutter_android`, `url_launcher`, `html`, `xml`, `http`/OkHttp3, Cronet
- **Media & Archives**: `image`, `archive`, `libwebp` (via `libsticker_webp.so`), `libpng`, `libjpeg-turbo`, `libjxl`, `zlib`, `brotli`, `xxhash`
- **Storage & Background**: `sqflite` / `sqlite3`, `shared_preferences` (DataStore), `file_picker` / `android_file_picker`, `share_plus`, `device_info_plus`, `package_info_plus`, `workmanager` / `workmanager_android`, `jni` / `jni_flutter`
- **Auth & Cloud**: `google_sign_in`, `extension_google_sign_in_as_googleapis_auth`, `googleapis`, `_discoveryapis_commons`, `google_cloud`
- **Firebase**: `firebase_core`, `_flutterfire_internals`, `firebase_app_check`, `firebase_crashlytics`, `firebase_remote_config`
- **Monetization**: `purchases_flutter` (RevenueCat), `google_mobile_ads` (AdMob + UMP), Unity Ads (`com.unity3d.ads`: 795 classes, `com.unity3d.services`: 952 classes, `com.unity3d.scar`: 8 classes)
- **Build-time tooling listed in notices**: `flutter_launcher_icons`, `flutter_native_splash`, `mocktail`, `lints`

### Top DEX Package Prefixes (by class count)
`com.google.android` (4,591), `com.unity3d.services` (952), `com.unity3d.ads` (795), `io.flutter.plugins` (475), `com.google.protobuf` (445), `com.pichillilorenzo.flutter_inappwebview_android` (308), `io.flutter.embedding` (290), `com.amazon.a` (189), `com.amazon.device` (172), `io.flutter.plugin` (116), `androidx.fragment.app` (83), `androidx.datastore.preferences` (67), `org.chromium.support_lib_boundary` (58), `io.flutter.view` (55), `okhttp3.internal.*` (~110), `org.chromium.net` (41), `com.pairip.licensecheck` (35), `com.amazon.d` (34), `com.google.ads` (29), `androidx.work.impl` (23), `com.google.firebase` (22).

---

## 4. Publicly Observable Backend & Remote Services

No custom dedicated Quivly REST API backend hostname was observed. Quivly relies on **BaaS / serverless + direct third-party client integrations**:

| Hostname / Identifier | Source | Purpose (Observed / Inferred) |
|---|---|---|
| `quivly.app` (`/faq`, `/privacy`, `/terms`) | `libapp.so`, Runtime UI | Legal, FAQ, and support pages |
| `support@quivly.app` | `libapp.so`, Runtime UI | Support contact email |
| `firestore.googleapis.com` (`/v1/projects/.../databases/(default)/documents/promo_codes/`) | `libapp.so` | **Cloud Firestore REST API** queried by `PromoCodeService` for promo code validation/redemption |
| `quivly-app-drive-backup` / `quivly-app-drive-backup.firebasestorage.app` | `base/resources.arsc` | Firebase project ID & Storage bucket (also backs App Check, Crashlytics, Remote Config) |
| `www.googleapis.com` (`/auth/drive.appdata`, `/upload/drive/v3/files`) | `libapp.so` | **Google Drive API v3** isolated AppData folder for manual & scheduled backups |
| `www.tiktok.com` (`/login`, `/messages`) + CDN regex `ibyteimg\|tiktokcdn\|muscdn\|byteoversea\|byteimg` | `libapp.so` | In-app WebView target & sticker media URL matching |
| `configv2.unityads.unity3d.com` (`/webview/4.12.5/release/config.json`) | Runtime logcat | Unity Ads SDK config fetch |
| `googleads.g.doubleclick.net` (`/mads/static/sdk/native/sdk-core-v40.html`) | Runtime logcat | AdMob SDK web runtime |
| `api.telegram.org` (`.../sendMessage`) | `libapp.so` | **Embedded credential redacted** — a hardcoded Telegram Bot API `sendMessage` URL pattern exists in the client binary *(inferred: likely feedback/alerting; should never be copied into a recreation)* |
| `play.google.com` (`/store/apps/details?id=com.quivly.app`, `/store/account/subscriptions`) | `libapp.so` | Rating & subscription management links |
| `fonts.gstatic.com` | `libapp.so` | Runtime Google Fonts fetching |

---

## 5. Security & Design Notes for Clean-Room Recreation

1. **Avoid embedding bot/webhook tokens in client binaries**: If a feedback/reporting feature is desired, route it through an authenticated server endpoint rather than embedding a direct `api.telegram.org` bot URL in client code.
2. **Server-side entitlement & promo validation**: Moving promo code checks behind a backend/Cloud Function avoids requiring broad Firestore client REST rules on `promo_codes`.
3. **AdMob/Firebase alignment**: Startup logcat showed AdMob warning that the Firebase Analytics SDK jar was missing/out of date (`Invoke Firebase method getInstance error`), disabling automatic AdMob↔Firebase event integration.
4. **Network-type permission warning**: Unity Ads logged repeated warnings that it could not read the current network type due to missing permission (`READ_PHONE_STATE`).
