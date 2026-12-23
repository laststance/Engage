# Dependency compatibility

## December 23, 2026

Expo SDK 58.1.4 runs with React Native 0.88.2, the version SDK 58 supports; React Native 0.89 and React Native Web 0.22 wait for the next SDK. Tailwind CSS is back at 3.4.19: the November 25 refresh moved it to 4.3.5, which NativeWind 4.2.7 rejects, and every scheduled iOS E2E build failed from then on. `pnpm exec expo export --platform ios` passes again.

## November 19, 2026

Expo SDK 58.0.26 runs with React Native 0.88.1 and React 19.3.1 in this project. The refresh uses Node 26.13.1, pnpm 12.21.0, and Maestro 2.12.1. The 24-hour release-age policy applies to the regenerated lockfile.

NativeWind 4.2.7 requires Tailwind CSS 3.4.19. Its Metro integration rejects Tailwind CSS 4 when exporting the iOS bundle. The Expo compatibility check also reports six existing version differences for AsyncStorage, React, React DOM, Gesture Handler, SVG, and Worklets. These packages retain the versions already used by the app.

## October 2026 verification history

`pnpm upgrade --latest` was applied for the October 2026 refresh. The newest stable
Expo release is SDK 57, which targets React Native 0.86 and React 19.2. The app
keeps Expo's supported runtime versions for React, React Native, AsyncStorage,
Gesture Handler, Safe Area Context, Screens, SVG, and Worklets. Reanimated 4.5.5
is the newest compatible patch in its Expo-supported minor line. The October 4
baseline passed its iOS Release build and all 12 production Maestro flows; the
October 15 refresh adds a thirteenth flow for the journal viewport regression.

The October 15 refresh keeps SDK 57 and the repository's 24-hour
`minimumReleaseAge` policy. Expo 57.0.28 and expo-build-properties 57.0.21 are the
newest eligible versions at validation time; newer patches published within the
waiting period are intentionally retained for a later refresh. The unrestricted
`--latest` attempt also selected the SDK 58 preview line, so the final update uses
the supported SDK 57 ranges for Expo and its native runtime dependencies.

The October 22 Duo update installs eight compatible patches, including Expo
57.0.31 and expo-build-properties 57.0.22. Fourteen exact-version exceptions
(eight direct and six required transitive versions) retain the 24-hour policy
for future Expo releases. The patched build passed 14 Duo production Maestro
flows and three compact-iPhone regressions. See [iPhone Duo readiness](iphone-duo-readiness.md)
for the complete version table and the separate pre-patch fold/rotation evidence.

The October 23 release preflight advances only `expo-notifications` to 57.0.24,
the patch now required by Expo's compatibility check. Its exact-version
minimum-age exception replaces 57.0.23; future versions remain age-gated.

For builds made with Xcode 27, `ios.enableSceneSupport` enables Expo's official
SDK 57 UIKit scene-lifecycle backport. Without it, the app terminates before the
calendar appears on iOS 27. See the [Expo migration guide](https://github.com/expo/fyi/blob/main/ios-scene-lifecycle.md#staying-on-sdk-57-with-xcode-27).
Maestro CLI 2.11.0 is pinned in CI so the journal viewport regression uses the same
runner as local verification.

NativeWind 4.2.7 still uses Tailwind CSS 3. Tailwind CSS 4 requires the NativeWind
5 release candidate and a styling migration. Expo's current ESLint plugins do not
support ESLint 10, so this project retains ESLint 9.39.5. React Test Renderer and
React type definitions stay on the React 19.2 line used by Expo.

TypeScript uses the [official side-by-side setup](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/):
`@typescript/native` provides the TypeScript 7.0.2 `tsc` binary, while the
`typescript` alias exposes TypeScript 6's JavaScript API to `ts-jest` and
`typescript-eslint`. The alias pins `@typescript/typescript6@6.0.2`; its
`pnpm exec tsc6 --version` binary reports 6.0.3.

The `expo.install.exclude` entries are intentional exceptions to Expo's exact
version suggestions: Jest 30 and its types passed the full unit suite; Reanimated
4.5.5 passed native iOS QA; and the TypeScript alias is required for the native
compiler transition. Revisit these exceptions when Expo or its tooling updates.

The security overrides select patched `brace-expansion`, `js-yaml`,
`postcss-selector-parser` (7.1.6), and `shell-quote` (1.11.0) releases. The October
15 refresh removes the selector parser's moderate advisory and shell-quote's
critical advisory. `pnpm audit --audit-level=moderate` still reports two high-severity
transitive advisories: [`braces`](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm)
through Metro/Tailwind tooling and [`node-forge`](https://github.com/advisories/GHSA-86w9-cpqp-85rv)
through Expo CLI. Their currently published latest releases are 3.0.3 and
1.4.0, respectively; the advisory-fixed 3.0.4 and 1.4.1 releases are not
published yet. The October 23 release preflight confirmed both fixed versions
remain unavailable in the npm registry; this is a known tooling advisory, not a
clean audit result. Recheck these before the next Store build.
