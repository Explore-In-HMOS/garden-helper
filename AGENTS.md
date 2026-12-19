# GardenHelper

Offline HarmonyOS smart watch app for plant care: create gardens, add plants to each garden with an icon, indoor/outdoor location and a watering interval in days, mark plants as watered, and see at a glance which plants are healthy, due soon or overdue. Data is kept on the watch in a single-version KV store; there is no network use. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI state management V2 (`@ComponentV2`, `@ObservedV2`, `@Trace`, `@Computed`; some shared components are still V1 `@Component`), Stage model, `Navigation` with a `navDestination` builder in `Index.ets`, `ArcList` for the round screen |
| SDK | Target HarmonyOS 6.0.1(21), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | ArkData (`distributedKVStore`, local only, `autoSync: false`), ArkUI, Ability Kit, Core File Kit (backup extension) |
| Permissions | None declared |
| Bundle | `com.hmosdemos.wearable.garden_helper` |
| Tested on | Huawei Watch 5, DevEco Studio emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, initializes storage, shows the gardens list, maps `GardenDetail`, `CreateGarden`, `CreatePlant` |
| `entry/src/main/ets/pages/Gardens.ets` | Garden list (`ArcList`) |
| `entry/src/main/ets/pages/GardenDetail.ets` | Plants of one garden with status, mark watered |
| `entry/src/main/ets/pages/CreateGarden.ets`, `CreatePlant.ets` | Forms; params classes carry the store and a callback |
| `entry/src/main/ets/viewmodels/GardenBookViewModel.ets` | Root store (`gardens`, loading flags), load and save through the service |
| `entry/src/main/ets/viewmodels/GardenViewModel.ets`, `PlantViewModel.ets` | Observed models; plant status and "Next in Nd" text are `@Computed` from `waterEveryDays` and `lastWateredAt` |
| `entry/src/main/ets/services/GardenStorageService.ets` | Singleton KV store `GardenHelperStore`, all gardens saved as one JSON value under `all_gardens` |
| `entry/src/main/ets/components/Themed*.ets`, `constants/UIConstants.ets` | Shared UI pieces and theme values |
| `entry/src/main/ets/utils/MediaUtils.ets` | `MediaKey` to icon resource mapping |

## Data model

- A plant is overdue when `waterEveryDays - daysSinceWatered < 0`, due soon at 0 days left (or 1 day left for intervals over one day), otherwise healthy; never-watered plants count as overdue.
- Every change rewrites the whole `all_gardens` JSON; keep the serialized shape backward compatible or existing data will not load.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Use state management V2 decorators in new pages and models; do not mix V1 state decorators into V2 components.
- New pages: add a branch in `Index.PageMap` and a params class.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
