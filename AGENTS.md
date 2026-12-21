# NewsSample

Smart wearable (HarmonyOS watch) news app built on seeded local data. A first-run onboarding picks topics (Top News, Sports, Economics, Sky News); the home hub shows a personalized For You feed, topic chips, library shortcuts, a refresh button and offline/stale banners; a headline swipe flow allows quick save; the article detail shows summary bullets and tags with save/remove; Saved and History pages keep the reading library; a daily briefing page and settings schedule a daily reminder and send a test notification. Key actions give haptic feedback. There is no news backend: "refresh" reorders the seeded feed and checks connectivity only. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`routerMap` in `module.json5`) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`preferences`), Notification Kit (`notificationManager`), Background Tasks Kit (`reminderAgentManager`), Network Kit (`connection`, connectivity check only), Sensor Service Kit (`vibrator`), ArkUI, Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Initializes Preferences, hydrates settings and reading state into `AppStorage`, then sets `news.app.storageHydrated` |
| `pages/Index.ets` | Root `Navigation`; once storage is hydrated pushes `HomePage`, then `OnboardingPage` if onboarding is not done |
| `pages/RouteBuilders.ets`, `pages/Pages.ets` | Builder functions and route names referenced by `resources/base/profile/router_map.json` |
| `pages/HomePage.ets` | For You feed, topics, library shortcuts, refresh, offline and stale (3 h) banners |
| `pages/OnboardingPage.ets`, `HeadlineFlow.ets`, `ArticleDetailPage.ets`, `SavedPage.ets`, `HistoryPage.ets`, `BriefingPage.ets`, `SettingsPage.ets` | The other screens |
| `data/seed/SeedNewsData.ets` | `SEEDED_TOPICS` and `SEEDED_ARTICLES` (images `image1`-`image3` in `resources/base/media/`) |
| `services/NewsRepository.ets` | Feeds (category, personalized, saved), digest cards, article lookup |
| `services/PreferencesService.ets` | Preferences store `news_sample_store`; all keys in `PreferenceKeys` |
| `services/ReadingStateService.ets` | Saved items and read history (capped at 40) as JSON in Preferences and `AppStorage` |
| `services/ReminderService.ets` | Notification permission and settings, daily `REMINDER_TYPE_ALARM` reminder, test notification |
| `services/ConnectivityService.ets`, `services/HapticService.ets` | Default-network validation check; preset vibration effects |
| `store/AppSettingsStore.ets` | Topic, onboarding and reminder settings, written to both `AppStorage` and Preferences |
| `components/` | `ArticleListItem`, `StatePanel`, `StatusBanner` |

## State and persistence

- Preferences is the source of truth; `AppStorage` mirrors it for the UI. Pages must not read state before `news.app.storageHydrated` is true (see `Index.ets`).
- The daily reminder id is kept under `news.settings.scheduledReminderId`; it is cancelled before a new one is published. Reminders are only scheduled when notifications are enabled.
- User-visible text lives in `resources/base/element/string.json`; dark-theme colors in `resources/dark/element/color.json`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator; allow notifications to test the briefing reminder. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings (including seeded articles) and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep user-visible copy in string resources, not hard-coded.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
