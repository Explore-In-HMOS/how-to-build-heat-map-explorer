# How To Build Heat Map Explorer

HarmonyOS smart watch codelab for Map Kit: a full-screen `MapComponent` centered on the wearer's current location, with a "n/8 ›" chip that cycles through eight overlay modes (each switch calls `mapController.clear()`): heat map of 500 random weighted points, three titled point markers, bubble circles, concentric circles, a polygon, a marker with an `AnimationSet` (translate, scale, rotate), a marker with an `AlphaAnimation` fade-in, and a track page that records distance (haversine between `locationChange` fixes) and duration. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page `pages/Index` (struct `MapKitDemo`) with child components per mode |
| SDK | HarmonyOS 5.0.1(13), target and compatible (`build-profile.json5`); `modelVersion` 5.0.1 |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon`), Location Kit (`geoLocationManager`), Ability Kit (`abilityAccessCtrl`, `bundleManager`), Crypto Architecture Kit (`cryptoFramework.createRandom` for heat map points), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (both location ones requested at runtime) |
| Bundle | `com.hmosdemos.wearable.how_to_build_heat_map_explorer` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Map setup, permission check and request, `getCurrentLocation` then `moveCamera` (zoom 15), mode switcher |
| `entry/src/main/ets/components/HeatmapPage.ets` | `addHeatmap` with `WeightedLatLng` data |
| `entry/src/main/ets/components/PointAnnotationPage.ets` | Three `addMarker` calls |
| `entry/src/main/ets/components/BubblePage.ets`, `MapCirclePage.ets` | `addCircle` overlays |
| `entry/src/main/ets/components/MapPolygonPage.ets` | `addPolygon` |
| `entry/src/main/ets/components/AnimationPage.ets`, `AlphaAnimationPage.ets` | Marker animations |
| `entry/src/main/ets/components/TrackPage.ets` | Start/stop tracking with `geoLocationManager.on/off('locationChange')`, distance and timer; no route is drawn on the map |

## Before it runs

- Map Kit needs the app registered in AppGallery Connect with Map Kit enabled and a signing certificate fingerprint matching the build; the bundle name must match the AGC app. `module.json5` has no `client_id` metadata, so add it (from AGC) if your setup requires it.
- Overlay pages render only after a location fix: if location permission is denied or `getCurrentLocation` fails (10 s timeout), `userLocation` stays undefined and only the bare map shows.
- The track page needs GPS fixes; test outdoors on a watch.

## Build and run

1. Open the repository root in DevEco Studio 5.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a manual signing profile whose certificate fingerprint is registered in AppGallery Connect (Map Kit checks it); automatic signing works only if its fingerprint is added there too.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Unsubscribe `locationChange` when a page disappears (`TrackPage.aboutToDisappear` calls `stop()`).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json` with real values.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
