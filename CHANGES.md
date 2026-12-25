# Changes from LeviLaunchroid

Base commit: `b2be0e4bf9c44631a24d595f4c900ffed12e637c` (`LiteLDev/LeviLaunchroid`)
Branch: `vanta/main`

## Fase 0 - Baseline
- Added `NOTICE` and `CHANGES.md` (Apache 2.0 fork attribution and licensing notes).
- `app/build.gradle`: guarded optional `libs/discord_partner_sdk.aar` and gated Crashlytics uploads on a non-placeholder `app/google-services.json`.
- `app/src/main/java/org/levimc/launcher/core/discord/DiscordPresence.java`: invoked `DiscordSocialSdkInit.setEngineActivity(Activity)` via reflection so baseline compiled without the private AAR.
- `.github/workflows/android.yml`: skipped missing private Discord SDK with warning and ran `assembleDebug` + `:app:testDebugUnitTest` on CI.

## Fase 1 - Rebrand
- `app/build.gradle`: rebranded `applicationId` to `com.kyyinfinite.vanta`, kept `namespace 'org.levimc.launcher'` and `:minecraft` untouched, beta label `Vanta Launcher Beta`, `SKIP_PLAY_STORE_CHECK = false`, renamed APK outputs, removed Firebase/Crashlytics/Google Services/Discord/Play Games/CurseForge fallback key.
- Removed Discord, News, ChangelogManager, Play Games `APP_ID`, `FirebaseInitProvider`, `curseforge-debug-apikey.bin`, 320 unused strings, and 5 orphaned drawables.
- Added `CurseForgeClient.isConfigured()` guard, rebranded icons/splash/about/User-Agent/backup path/PlayAccountStore alias/PackageEngine message/PreloaderSignatureRulesManager URL (`Kyydiw/vanta-launcher`), and 70 locale XML files.

## Fase 2 - Redesign, Portrait (Mobile First)
- Accent color selected: **Electric Cobalt (`#3D7AF5`)** on **dark graphite (`#111316` / `#181B20` / `#20242B`)**, sharp radii (`2dp`–`6dp`–`8dp`), `48dp` minimum touch targets, condensed/monospace typography.
- Added token/style/string resources: `vanta_tokens.xml`, `styles_vanta.xml`, `strings_vanta.xml`, and sharp Vanta shape drawables (`bg_vanta_*.xml`).
- Remapped `values/colors.xml`, `values-night/colors.xml`, `values/styles_ui.xml`, `values/theme.xml`, `ThemePalette.java`, and `PersonalizationManager.java` fallback color to Vanta tokens.
- `AndroidManifest.xml`: set 24 launcher UI activities to `portrait` while keeping `IntentHandler` (`android.app.lib_name=preloader`), `MinecraftLoadingActivity`, `MinecraftActivity` (`android.app.lib_name=preloader`), and `LauncherRestartActivity` in `sensorLandscape`.
- `CutoutAvoider.java`, `shell_navbar.xml`, `shell_account_cluster.xml`, `BaseActivity.java`: rebuilt shell as portrait top header + 4-tab bottom navigation (`Play`, `Instances`, `Mods`, `Settings`) with Electric Cobalt top indicator bar and top/bottom/side notch & gesture bar insets.
- `MinecraftLoadingActivity.kt`: kept immersive fullscreen via `shouldUseImmersiveFullscreen() = true`.
- Redesigned `activity_splash.xml` / `SplashActivity.java`, `activity_main.xml` / `MainActivity.java` (mobile-first active instance card, pinned thumb-zone `PLAY` CTA, `BottomSheetDialog` version selector, quick access to Downloads/Packages/About/Content), `activity_instances.xml`, `activity_instance_settings.xml`, `activity_mods_fullscreen.xml` / `ModsFullscreenActivity.java`, `activity_settings.xml` / `SettingsActivity.java` / `SettingsNavigationView.java` (single-column portrait with horizontal scrollable category tabs), and updated secondary layouts/styles (`styles_about.xml`, `activity_about.xml`, `activity_msft_login.xml`, `activity_game_download.xml`, `activity_content_management.xml`, `activity_content_list.xml`, `activity_curseforge.xml`, `activity_quick_launch.xml`).
- `.github/workflows/android.yml`: added best-effort Android 34 emulator screenshot job at `360dp` and `412dp`.
