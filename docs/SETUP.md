# ZIKRA Stallion staging setup

## Before changing ZIKRA

- Work from a separate staging branch/worktree of the ZIKRA app.
- Confirm the app still builds without Stallion first.
- Create a dedicated Stallion project named `ZIKRA-STAGING`.
- Do not reuse production credentials.
- Do not change Supabase schema, data, or project settings for this integration.

## 1. Pin the packages

Merge the entries from [package.dependencies.json](../package.dependencies.json) into the existing ZIKRA `package.json`; do not replace the app's existing dependency manifest. Install with the repository's existing package manager and preserve its lockfile workflow.

Expected versions:

- `react-native-stallion: 2.3.0`
- `expo-stallion-plugin: 1.0.4`

## 2. Add the Expo config plugin

Merge the plugin entry from [app.plugin.example.json](../app.plugin.example.json) into the existing `expo.plugins` array.

Use the real staging `projectId` and `appToken` from the Stallion console. The App Token is expected to start with `spb_`. Never commit real credentials. If the app uses a dynamic `app.config.js`, inject credentials from the secure build environment instead of hardcoding them.

If bundle signing is enabled, add the base64-encoded **public** signing key as `publicSigningKey`. Keep the private key in a secure secret store and never commit it.

## 3. Integrate the SDK entry point

The Stallion SDK installation guide documents wrapping the app's root component with `withStallion`:

```tsx
import { withStallion } from "react-native-stallion";

// Apply this to the actual root component exported by the app.
// For Expo Router, first verify the installed SDK 2.3.0 guidance
// for the root route/layout before changing app/_layout.tsx.
export default withStallion(RootComponent);
```

**Do not paste this example blindly into an Expo Router layout.** ZIKRA uses Expo Router; confirm the exact root integration for SDK 2.3.0 against the current app entry point before modifying it. This integration-only repository intentionally does not guess or rewrite ZIKRA's entry file.

## 4. Generate native projects and build

After reviewing the config diff, run:

```bash
npx expo config --type prebuild
npx expo prebuild
```

Review the generated Android/iOS changes. Then make a new staging native build (EAS Build or the existing approved native build workflow). A pre-existing ZIKRA binary without Stallion's native integration cannot receive Stallion OTA updates.

## 5. Validate before any rollout

Test on a non-production device/build:

- App launches normally with no update available.
- A small JS-only staging update downloads and applies.
- Assets referenced by the update load correctly.
- An intentionally bad staging release is detected and rollback behavior is verified.
- Android and iOS are tested independently.
- A native dependency/configuration change is confirmed to require a new native build.

Do not publish to production until Expo 51 + RN 0.74.5 + Stallion 2.3.0 has passed actual builds and device tests on both platforms.

## 6. Publishing bundles

Follow Stallion's current Expo guide for `expo export:embed` and `stallion publish-bundle`. Verify the CLI version and exact commands in the official docs before running them; do not publish from this guide without confirming the target staging project, platform, bucket, and release channel.

## Rollback and recovery

Use Stallion's documented rollback controls for the staging release. Keep the last known-good native app build available. If native integration breaks startup, install the previous store/native build; OTA rollback cannot repair a binary whose native layer is broken.

## Platform-policy boundary

Use OTA only for JavaScript and app assets within platform rules. Do not use it to download executable native code or bypass store review for native functionality changes. Review the current Apple App Review Guidelines and Google Play policy before production use.

## Official docs

- https://www.stalliontech.io/learn/docs/expo-integration-with-stallion
- https://www.stalliontech.io/learn/docs/sdk/installation
- https://www.stalliontech.io/learn/docs/bundle-signing
- https://github.com/stallion-tech/expo-stallion-plugin
