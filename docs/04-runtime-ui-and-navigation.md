# 04 — Runtime UI, Navigation & Behavior (ADB)

## 1. Test Environment & Launch Metrics

- **Device**: Infinix X6873 (`arm64-v8a`, `ro.debuggable=0`), Android 16 (API 36), security patch `2026-10-05` *(serial & build fingerprint intentionally redacted)*
- **Display**: `1224×2720`, physical density `480` dpi (`xxhdpi`)
- **Installed Build**: `com.quivly.app` `1.7.28` (`versionCode: 44`), installed from `com.android.vending`
- **Cold Launch** (`am start -W -n com.quivly.app/.MainActivity`):
  - `LaunchState: COLD`
  - `TotalTime: 506 ms`, `WaitTime: 513 ms`, `Status: ok`

---

## 2. Visual Design System (Observed)

- **Theme**: Dark mode default (`System`, `Light`, `Dark` options available in Settings)
- **Palette (approximated visually)**:
  - Primary background: Deep charcoal/near-black
  - Card surfaces: Elevated dark slate-charcoal with subtle rounded corners and hairline border
  - Primary accent: Vibrant WhatsApp-style emerald green (active tab icon/label, `+` FAB, primary CTAs, `GIF` badges, conversion progress bar, pack subtitles)
  - Secondary CTA accent: Blue (`Share` button in Pack Detail)
  - Pro/Upsell accent: Amber/gold (banner border, star badge, `PRO` pill, Favorites upgrade CTA)
  - Destructive accent: Red (Delete trash icon in Pack Detail)
- **Typography**: System sans-serif (no bundled custom display font; `MaterialIcons` + `CupertinoIcons`)
- **Bottom Navigation**: Material 3 pill-indicator bar with 5 tabs; hidden on pushed sub-pages (`Pack Detail`, `Backup & Restore`, `App Info & Support`)

---

## 3. Navigation Structure

| Tab # | Label | Default | Summary |
|---|---|---|---|
| 1 | `TikTok` | No | In-app TikTok WebView extractor *(not opened to protect personal DMs)* |
| 2 | `Synced` | No | Date-grouped library of all locally converted stickers |
| 3 | **`Packs`** | **Yes** | Primary list of sticker packs |
| 4 | `Favorites` | No | Pro-gated list of favorited packs |
| 5 | `Settings` | No | Plan/quota, conversion progress, backup, theme, language, info |

---

## 4. Screen-by-Screen Specifications

### 4.1 Packs Tab (Default Landing Screen)
- **AppBar**: Title `"Quivly"` (left); 3 actions (right):
  1. `Select All` (checklist icon)
  2. `Import Shared Pack (.quivlypack)` (tray download icon)
  3. `Search` (magnifying glass icon)
- **Body**: Vertical list of rounded pack cards:
  - Left: Rounded-square tray thumbnail
  - Center: Bold pack title + green subtitle (`"<N> stickers • Animated Stickers"`)
  - Right: Heart (Favorite) toggle button
- **FAB**: Bottom-right rounded-square green `+` button
  - *Observed behavior at 5/5 free packs*: Directly opens the **Unlock Quivly Pro** contextual bottom sheet.

### 4.2 Synced Tab (Sticker Library)
- **AppBar**: `"Quivly"` + `Select All` button
- **Segmented Filter Pill Bar**: 3 sub-tabs with live counts (observed: `All 32`, `Animated 13`, `Static 19`); active tab uses white pill with green text
- **Body**: Date-grouped **5-column thumbnail grid** (e.g., `December 16, 2026 [2]`, `November 18, 2026 [1]`, `October 26, 2026 [4]`, `October 24, 2026 [10]`)
- **Badges**: Animated stickers display a green **`GIF`** pill badge in the top-right corner

### 4.3 Favorites Tab (Pro-Gated)
- **AppBar**: `"Quivly"` + Search icon
- **Upsell Banner**: Amber bordered card — `"Favorites is a Pro feature"` / `"Upgrade to Quivly Pro to favorite unlimited sticker packs."` + gold `"Upgrade"` pill button
- **Empty State**: Centered heart outline icon, `"No Favorites Yet"`, gold CTA `"★ Unlock Favorites with Pro"`

### 4.4 Pack Detail Screen *(pushed, no bottom bar)*
- **AppBar**: Back arrow `←`, `"Quivly"`, 4 action icons: Share, Rename/Edit (pencil), Favorite (heart), Delete (red trash)
- **Header**: Pack title
- **Action Buttons**:
  - Row 1 (2 equal-width pills): Green **`Add`** | Blue **`Share`**
  - Row 2 (full-width green pill): **`Export to WA`**
- **Meta Row**: `"<N> / 30 Stickers"` (left) | `"Animated Pack"` (right)
- **Grid**: **4-column** rounded-square sticker grid; each thumbnail has an `×` remove badge in the top-right corner

### 4.5 Settings Tab
Scrollable sections:
1. **Subscription & Plan**:
   - Badge: `"Free Tier"`
   - Quota text: `"<remaining> of 5 free exports remaining this month"` *(observed: `3 of 5`)*
   - Filled green button: `"Upgrade to Quivly Pro"`
   - Text button: `"Restore Purchases"`
2. **Conversion Progress**:
   - Header: `"Synced <N> sticker(s) successfully!"`, counter `<done>/<total>`, `"Clear History"` pill button
   - Linear green progress bar
   - **6-column** thumbnail grid of recently converted stickers with green checkmark badges
3. **Data & Storage**:
   - Card row: `"Backup & Restore — Export or restore your full sticker library"` (`>`)
4. **Appearance**:
   - `"App Theme Preference"` — 3 selectable cards: `System`, `Light`, `Dark`
5. **Language**:
   - `"Language Preference"` — 5 pill chips: `System Default`, `English (UK)`, `English (US)`, `Español`, `Português`
6. **App Info & Support**:
   - Card row: `"App Info & Support — Contact support, FAQ, privacy policy & terms"` (`>`)

### 4.6 Backup & Restore Sub-Page *(pushed, no bottom bar)*
1. **Google Drive Auto-Backup (`PRO` badge)**:
   - Status card (`"Google Drive Not Connected"` — *"Keeps the latest 5 backups in your isolated Google Drive AppData folder."*)
   - Outlined green button: `"Connect Google Drive"`
   - Toggle switch: `"Enable Automatic Backup"`
   - Label: `"Last Backup: Never"`
   - Filled green button: `"Back Up Now to Google Drive"`
2. **Manual Backup**:
   - `"Export Sticker Library Backup"` — bundles all packs, images, favorites, and unassigned stickers into a single **`.quivlybackup`** file
   - Filled green button: `"Export Backup (.quivlybackup)"`
3. **Manual Restore**:
   - `"Restore Sticker Library Backup"` — restores from `.quivlybackup` and updates existing packs with identical IDs
   - Outlined green button: `"Select Backup File & Restore"`

### 4.7 App Info & Support Sub-Page *(pushed, no bottom bar)*
Single rounded card list:
- `Contact Support` (`support@quivly.app`)
- `Tell a Friend` (system share sheet)
- `Help & FAQ` (external link `https://quivly.app/faq`)
- `Privacy Policy` (external link `https://quivly.app/privacy`)
- `Terms of Service` (external link `https://quivly.app/terms`)
- `Rate Quivly` (Google Play Store)
- Footer: `Quivly Version 44 (1.7.28)`

### 4.8 Unlock Quivly Pro Paywall (Bottom Sheet)
- **Pill Badge**: `"QUIVLY PRO"`
- **Headline**: `"Unlock Quivly Pro"` — *"Get unlimited exports, extra pack space, and an ad-free experience."*
- **Contextual Limit Banner** (when triggered from 5/5 packs): `"Pack Limit Reached (5/5) — Free tier is limited to 5 sticker packs. Upgrade to Quivly Pro for unlimited packs!"`
- **8 Pro Benefits**:
  1. Unlimited Sticker Packs
  2. Up to 30 Stickers per Pack
  3. Unlimited WhatsApp Exports
  4. 100% Ad-Free Experience
  5. Unlimited Favorites Access
  6. Batch Import up to 30 Stickers
  7. Scheduled Google Drive Cloud Backups
  8. Multi-WhatsApp & Dual App Export
- **Localized Subscription Plans** (observed via RevenueCat / Play Billing):
  - `Annual Plan (Save 16%)` — `Ksh 4,300.00` *(default selected)*
  - `Monthly Plan` — `Ksh 400.00`
- **Footer Actions**:
  - Filled green button: `"Upgrade to Quivly Pro"`
  - Text link: `"Restore Purchases"`
  - Dismiss link: `"Maybe Later"`
- *(No promo code field is visible on this sheet; `PromoCodeService` may be accessed via another trigger such as `settings_app_version_gesture_detector`.)*

---

## 5. Observed Flutter Widget Keys (`libapp.so`)

Useful for test automation and clean-room component mapping:
- **Packs / Library**: `pack_loading_view`, `pack_empty_view`, `pack_search_field`, `pack_stickers_grid`, `sticker_pack_tile_`, `pack_selected_check_`, `sticker_selected_check_`, `sticker_modal_check_`, `sticker_preview_dialog`
- **TikTok Importer**: `tiktok_messages_button`, `tiktok_reload_button`, `tiktok_login_help_button`, `tiktok_login_help_dialog`, `tiktok_logout_button`, `tiktok_logout_dialog`, `tiktok_logout_confirm_button`, `tiktok_logout_cancel_button`, `tiktok_banner_clear_button`
- **Import / Export**: `import_pack_button`, `export_to_wa_button`, `whatsapp_export_dialog`, `export_confirm_button`, `export_cancel_button`
- **Settings**: `settings_app_version_text`, `settings_app_version_gesture_detector`

---

## 6. Startup Network Activity (Logcat Summary — PID Filtered)

- **Unity Ads `4.12.5` (`41205`)** initialized at cold launch in production mode, fetched `https://configv2.unityads.unity3d.com/webview/4.12.5/release/config.json`, loaded its cached WebView ad player, and emitted repeated warnings that network type could not be determined due to missing permission.
- **Google Mobile Ads (AdMob)** initialized at cold launch, loaded `https://googleads.g.doubleclick.net/mads/static/sdk/native/sdk-core-v40.html`, initialized `ExoPlayerAdapter` (video ads), returned `Ad failed to load : 3` (`ERROR_CODE_NO_FILL`) on two preload calls, and logged that Firebase/AdMob integration was inactive.
- No crashes or fatal exceptions occurred during the observation session.

---

## 7. Remaining Runtime Unknowns

- **TikTok tab WebView UI** — intentionally not opened/captured to avoid exposing personal account/messages.
- **Create Pack dialog** (when `< 5` packs) and **WhatsApp Export selector modal** — not triggered to avoid modifying local data or consuming monthly export quota.
- **Promo Code redemption dialog** — not visibly exposed in the paywall or Settings cards inspected.
- **Rewarded/interstitial ad playback** and **offline/error states** — not exercised.
