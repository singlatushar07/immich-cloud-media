# Fork notes (singlatushar07)

Personal fork of [Dreaming-Codes/immich-cloud-media](https://github.com/Dreaming-Codes/immich-cloud-media),
patched for Immich server v3. The general fixes were offered upstream in
[PR #15](https://github.com/Dreaming-Codes/immich-cloud-media/pull/15); this branch adds
personal packaging on top.

## What differs from upstream

- All Immich v3 API compatibility fixes (see the `fix/immich-v3-api-compat` branch /
  upstream PR #15 for the full list: album search, AssetsV2 sync with V1 fallback,
  duration in milliseconds, visibility filtering, people pagination, EXIF orientation
  mapping, page-size clamps, streamed video playback, namespaced people category).
- `applicationId` is `dev.tusharsingla.immich_cloudmedia` so this build coexists with /
  replaces the upstream app without signature conflicts.
- Release builds are signed with a personal keystore, configured via gradle properties
  (`IMMICH_CM_STORE_FILE`, `IMMICH_CM_STORE_PASSWORD`, `IMMICH_CM_KEY_ALIAS`,
  `IMMICH_CM_KEY_PASSWORD` in `~/.gradle/gradle.properties` — never committed). Builds
  without these properties are unsigned, same as upstream.

## Build & install

```bash
# JDK 17 + Android SDK 36 required
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

## Device setup

The Photo Picker only surfaces allowlisted cloud media providers. This value replaces
the whole list, so include Google Photos if you want both:

```bash
adb shell device_config override mediaprovider allowed_cloud_providers "com.google.android.apps.photos,com.google.android.apps.photos.cloudpicker,dev.tusharsingla.immich_cloudmedia,dev.tusharsingla.immich_cloudmedia.cloudmedia"
```

- The override survives reboots; undo with
  `adb shell device_config clear_override mediaprovider allowed_cloud_providers`.
- Don't use the in-app Shizuku "enable" button if you want to keep other providers —
  it overwrites the allowlist with only this app's package.
- Then select the provider in the picker's settings ("Cloud media app") and log in
  with Immich server URL + credentials (credential login is required for live sync on
  v3 — API-key auth cannot use `/sync/stream`).

## Debugging findings worth remembering

- Immich v3 rejects `SyncRequestType.AssetsV1` at runtime even though the OpenAPI enum
  still lists it — spec presence is not enough, check server validation.
- v3 ends every `/sync/stream` with an acked `SyncCompleteV1`; treating any ack as a
  change makes the picker re-crawl the entire library on every open.
- Assets with `visibility='hidden'` are mostly motion-photo companion videos; Immich
  deliberately never generates thumbnails for them, so leaking them into the feed
  produces permanently-blank tiles (thumbnail endpoint 404s by design).
- The Android picker's `media_sets` cache table is
  `UNIQUE(category_id, media_set_id, mime_type_filter)` **without** the provider
  authority, while reads/deletes filter by authority — two providers (or a release +
  debug build) sharing a category id like `immich_people` permanently block each
  other's people rows. Hence the category id is namespaced with the applicationId.
- Picker-side sync behavior is easiest to debug via
  `adb logcat --pid=$(adb shell pidof com.google.android.providers.media.module)` —
  look for `PickerSyncController`, `MediaSetsSyncWorker`, `MediaResetWorker`.
