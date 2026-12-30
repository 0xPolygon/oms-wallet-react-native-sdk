# AGENTS.md

Instructions for coding agents. `CLAUDE.md` imports this file. It holds only what applies across the repo: rules about
one feature belong beside its code, as a comment or a test.

`@polygonlabs/oms-wallet-react-native` is a Turbo Module that bridges the OMS Wallet Swift and Kotlin SDKs to React
Native and Expo. Wallet logic belongs in those SDKs; this repo maps types, errors and lifecycle. It handles
credentials and money movement, so ask before making a public API, security or release trade-off that the request does
not settle. Otherwise state the assumption and carry on.

## Where things are

| Path | What |
|---|---|
| `src/index.tsx` | Public API. The Turbo Module spec and client are beside it |
| `ios/`, `android/` | Native modules. A bridge change usually needs `src/`, `ios/` and `android/` together |
| `lib/` | Build output, gitignored |
| `examples/sdk-example/`, `examples/trails-actions-example/` | React Native CLI apps, in the Yarn workspace |
| `examples/expo-example/` | Current Expo app. **Not in the workspace**; uses npm |
| `compatibility-tests/expo-min/` | Build-only app on the oldest supported Expo. **Not in the workspace**; uses npm |

## Commands

| Task | Command |
|---|---|
| Quick check | `yarn lint && yarn typecheck` |
| Unit tests (builds `lib/` first) | `yarn test` |
| Full JS check before handing off | `yarn verify` |
| Regenerate `API.md` | `yarn generate:api` |
| Rebuild a stale `lib/` | `yarn clean && yarn prepare` |
| Set up and run the Expo example | `yarn expo-example:install`, then `yarn expo-example` |

- Tests run against built `lib/`, not `src/`. Rebuild before trusting a direct `node --test`.
- CI also runs `yarn check:package` and typechecks the Expo example; [TESTING.md](TESTING.md) has the commands.
- A new option usually needs support in the pinned Swift and Kotlin SDKs. Check those versions before exposing it.
- JS checks don't compile native code. For `ios/`, `android/` or podspec changes, build a native example (see
  [TESTING.md](TESTING.md)) or say that only CI will cover it.
- Never run `yarn` inside `examples/expo-example` or `compatibility-tests/expo-min`. Use the root scripts.
- If a Turbo build looks wrongly cached, pass `--force`.

## Rules

- **Generated files.** Never hand-edit `API.md` or `lib/`. After changing public exports or their doc comments, run
  `yarn generate:api`; CI fails if it is stale. If you can't run it, leave `API.md`
  unchanged and say so.
- **Native SDK versions** are exact pins: Swift in `OmsWalletReactNativeSdk.podspec`, Kotlin in
  `android/build.gradle`. They are independent of each other and of the npm version. Change only the one that moves.
- **Unit tests** mock `NativeOmsWalletReactNativeSdk` at the module boundary. New exported functions and bug fixes need
  a test.
- **Dependencies.** Yarn refuses registry releases under 24 hours old (first-party scopes are exempt), third-party install scripts and Git
  dependencies. Don't work around it; an exception needs the user's approval.
- **Publishing** is CI-only ([PUBLISHING.md](PUBLISHING.md)). Never version, stage or publish locally.

## Supported versions

- The exact pins in `compatibility-tests/expo-min` define the supported minimum of Expo, React Native and React.
  Raising it is its own deliberate pull request. Only patch updates there are routine.
- `examples/expo-example` tracks the latest Expo. Expo pins `react`, `react-native` and `@babel/core`, so move them
  with an Expo upgrade (`npx expo install --fix`), not one by one.
- Don't add pull request gates that require dependencies to be the latest version.

## Conventions

- Commit messages and PR titles follow Conventional Commits. Commits must be signed.
- Every pull request needs a changeset: `yarn changeset` for consumer-facing changes, `yarn changeset add --empty` for
  docs, CI, tooling or examples.
- Keep the diff to what was asked.

## Also update

| When this changes… | Also update… |
|---|---|
| Public API | `API.md` (generated), `README.md` |
| A breaking change | `MIGRATION.md` |
| Supported minimum | `compatibility-tests/expo-min` pins, prebuild template and lockfile; `package.json#peerDependencies`; `README.md`; the Dependabot ignore rule; `wallets/sdk/react-native/quickstart.md` in new-polygon-docs; the Expo fixture in `0xsequence/kotlin-sdk`. `yarn check:supported-versions` checks the parts in this repo |
| Scripts or test commands | `TESTING.md`, `.github/workflows/verification.yml` |
| Release behaviour | `PUBLISHING.md`, `.changeset/config.json`, the release workflow |
