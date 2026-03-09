# EAS Local Build Skill for Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that builds Expo apps locally using `eas build --local`, with automatic version and build number management.

**No more waiting in EAS cloud build queues.** Build instantly on your local machine while keeping version numbers in sync.

## Features

- **Auto-detect EAS build numbers** — Automatically fetches the latest build numbers from EAS when migrating from remote to local builds
- **Version management** — Bump patch, minor, or major versions with a single command
- **Build number handling** — iOS `buildNumber` and Android `versionCode` auto-incremented
- **Store submission** — Submit to App Store / Google Play after build via `eas submit`
- **No queue waiting** — Build instantly on your local machine

## Installation

```bash
git clone https://github.com/seungmanchoi/eas-local-build-skill.git ~/.claude/skills/eas-local-build
```

After cloning, restart Claude Code. The skill will be available as `/local-build` or `/eas-local-build`.

## Commands

| Command | Description |
|---------|-------------|
| `/local-build ios` | iOS production build |
| `/local-build android` | Android production build |
| `/local-build both` | Build both platforms |
| `/local-build ios --patch` | Bump patch version + build (1.0.0 → 1.0.1) |
| `/local-build ios --minor` | Bump minor version + build (1.0.0 → 1.1.0) |
| `/local-build ios --major` | Bump major version + build (1.0.0 → 2.0.0) |
| `/local-build --version-only` | Bump version without building |
| `/local-build ios --submit` | Build and submit to store |

## How It Works

### First-time Migration from EAS Cloud Builds

When you first use this skill, if `buildNumber` or `versionCode` is not set in `app.json`, the skill will:

1. Query EAS for the latest finished build numbers
   ```bash
   eas build:list --platform ios --status finished --limit 1 --json --non-interactive
   eas build:list --platform android --status finished --limit 1 --json --non-interactive
   ```
2. Extract the current build numbers from the response
3. Set the next build numbers (current + 1) in `app.json`
4. Switch `eas.json` from `appVersionSource: "remote"` to `"local"`
5. Remove `autoIncrement` from `eas.json` (no longer needed)

If no previous builds exist (new app), it starts from `buildNumber: "1"` / `versionCode: 1`.

### Version & Build Number Rules

#### When version changes (e.g., 1.0.0 → 1.0.1):
- **iOS `buildNumber`**: Resets to `"1"` (allowed by Apple)
- **Android `versionCode`**: Increments by 1 (never resets — Google Play requires it to always increase)

#### When version stays the same:
- **iOS `buildNumber`**: Increments by 1
- **Android `versionCode`**: Increments by 1

### Build Output

Builds are executed locally via `eas build --local`, producing:
- **iOS**: `.ipa` file in project root
- **Android**: `.aab` file in project root

### Store Submission

With `--submit`, the skill runs `eas submit` to upload:
- **iOS**: `.ipa` → App Store Connect
- **Android**: `.aab` → Google Play Console

## Example Workflow

```
> /local-build ios --patch --submit

[Auto-detect] Fetched EAS remote build numbers:
  - iOS latest buildNumber: "7"

Switching to local management:
  - eas.json appVersionSource: "remote" → "local"

Version bump: 1.0.0 → 1.0.1
  - iOS buildNumber: "1" (reset on version change)
  - Android versionCode: 8 (previous + 1)

Updated app.json ✓
Building iOS... (eas build --local --platform ios --profile production)
Build complete: build-1741234567890.ipa ✓
Submitting to App Store Connect... (eas submit --platform ios)
Submitted ✓
```

## Requirements

- **macOS** (required for iOS builds)
- **Xcode** (for iOS builds)
- **Android SDK** (for Android builds)
- **EAS CLI** — `npm install -g eas-cli`
- **Expo project** with `app.json` and `eas.json`

## Platform-Specific Notes

### iOS
- `buildNumber` is a string (`"1"`, `"2"`, etc.)
- Must be unique within the same `version`
- Can reset to `"1"` when `version` changes

### Android
- `versionCode` is an integer (`1`, `2`, etc.)
- **Must always increase** — Google Play rejects lower values
- Never resets, even when `version` changes
- Example: version 1.0.0 (versionCode 5) → version 1.1.0 (versionCode 6)

## Uninstall

```bash
rm -rf ~/.claude/skills/eas-local-build
```

## License

MIT
