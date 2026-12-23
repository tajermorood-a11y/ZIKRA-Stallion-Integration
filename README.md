# ZIKRA — Stallion OTA integration (staging)

This repository contains an **integration-only staging guide** for the ZIKRA app. It does not contain the ZIKRA application source, database migrations, Supabase credentials, or production configuration.

## Target stack

- Expo SDK: `~51.0.39`
- React Native: `0.74.5`
- React: `18.2.0`
- React Native Stallion: **`2.3.0`** (pinned)
- Expo config plugin: `expo-stallion-plugin@1.0.4`

> **Compatibility gate:** Stallion's Expo guide says Expo support requires SDK 2.3.0+, and the plugin README declares Expo SDK 47+ / React Native 0.71+. However, the currently published core SDK documentation has had differing Expo minimum-version statements. ZIKRA's exact Expo 51 + RN 0.74.5 combination has **not** been built or device-tested with Stallion 2.3.0. Treat this as a staging integration, not production approval.

## Files

- `package.dependencies.json` — exact dependency versions to merge into ZIKRA's existing `package.json`.
- `app.plugin.example.json` — the Expo plugin entry to merge into the existing `expo.plugins` array. Do not replace the whole ZIKRA app config with this fragment.
- `.env.stallion.example` — names/placeholders only; never commit real credentials.
- `docs/SETUP.md` — setup, validation, and rollback checklist.

## Important safety boundaries

1. Do not modify the production ZIKRA repository or its Supabase database as part of this staging setup.
2. Create a separate Stallion project for staging (for example, `ZIKRA-STAGING`).
3. Keep the real Stallion App Token and signing private key out of Git. The App Token must be supplied to the native app configuration only through a secure local/CI secret process.
4. A Stallion-enabled native binary must be built and installed before it can receive Stallion OTA updates.
5. OTA releases must contain JavaScript and app assets only; native changes still require a new store/native build and must comply with Apple App Store and Google Play policies.

## Official references

- [Stallion Expo integration guide](https://www.stalliontech.io/learn/docs/expo-integration-with-stallion)
- [Stallion SDK installation](https://www.stalliontech.io/learn/docs/sdk/installation)
- [Expo config plugin](https://github.com/stallion-tech/expo-stallion-plugin)
- [React Native Stallion on npm](https://www.npmjs.com/package/react-native-stallion)

No native build, OTA publication, rollback, or runtime compatibility test has been performed by committing these guide files.
