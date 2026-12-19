---
name: run-dev
description: Build and launch Arbor in Debug on My Mac (Designed for iPad) or an iPhone or iPad simulator.
---

# Run Arbor in Debug

Use the Arbor scheme from the current checkout. Find the requested destination with
`xcodebuild -project Arbor.xcodeproj -scheme Arbor -showdestinations`.

## My Mac (Designed for iPad)

Choose the macOS destination labeled `Designed for [iPad,iPhone]`.
Use Xcode’s Run action to build and launch Arbor inside its Mac wrapper.
Opening the iOS app bundle directly can fail with “incorrect executable format”.

For automation, once Xcode has loaded the project, use its AppleScript debug action
with the Mac destination ID.

```applescript
tell application "Xcode" to debug workspace document "Arbor.xcodeproj" scheme "Arbor" run destination specifier "id=DESTINATION_ID"
```

## iOS Simulator

Use `xcrun simctl list devices available` and prefer a booted device matching
the requested model and OS. Use its UDID for both the build and launch.

```sh
xcrun simctl bootstatus "$udid" -b
open -a Simulator
xcodebuild -project Arbor.xcodeproj -scheme Arbor -configuration Debug -destination "id=$udid" build
```

Get the app path and bundle ID from the Arbor target’s build settings
(`TARGET_BUILD_DIR/FULL_PRODUCT_NAME` and `PRODUCT_BUNDLE_IDENTIFIER`).

```sh
xcrun simctl install "$udid" "$app"
xcrun simctl launch --terminate-running-process "$udid" "$bundle"
```

## Verify

Confirm Arbor opens and stays running on the requested destination. For a relaunch,
check that a new instance started. Xcode can return before startup completes.
If the app exits, inspect the build and launch logs.
