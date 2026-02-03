# OpenClaw Repository Guidelines

This document provides comprehensive guidance for AI assistants working with the OpenClaw codebase.

- **Repository:** https://github.com/openclaw/openclaw
- **Docs:** https://docs.openclaw.ai
- **Current Version:** 2026.2.2 (see `package.json`)

## Project Overview

OpenClaw is a WhatsApp gateway CLI built on Baileys web with a Pi RPC agent. It provides:
- Multi-channel messaging gateway (WhatsApp, Telegram, Discord, Slack, Signal, iMessage, Matrix, and more)
- AI agent integration with multiple model providers (Anthropic, OpenAI, Google, Bedrock, OpenRouter, etc.)
- Native apps for macOS, iOS, and Android
- Web UI control interface
- Plugin/extension architecture

## Project Structure

```
openclaw/
├── src/                    # Core TypeScript source code
│   ├── acp/               # Agent Client Protocol implementation
│   ├── agents/            # AI agent logic, auth profiles, tools, sessions
│   ├── auto-reply/        # Auto-reply message handling
│   ├── browser/           # Browser automation (Playwright)
│   ├── canvas-host/       # Canvas/A2UI hosting
│   ├── channels/          # Channel abstraction layer
│   ├── cli/               # CLI wiring and utilities
│   ├── commands/          # CLI command implementations
│   ├── config/            # Configuration management
│   ├── cron/              # Scheduled job handling
│   ├── daemon/            # Background daemon processes
│   ├── discord/           # Discord channel integration
│   ├── gateway/           # Gateway server (HTTP/WebSocket/mDNS)
│   ├── hooks/             # Hook system for extensibility
│   ├── imessage/          # iMessage channel integration
│   ├── infra/             # Infrastructure utilities (HTTP, SSRF, etc.)
│   ├── line/              # LINE channel integration
│   ├── media/             # Media processing pipeline
│   ├── media-understanding/ # Media analysis (vision, audio, PDF)
│   ├── memory/            # Workspace memory (QMD backend)
│   ├── pairing/           # Device pairing logic
│   ├── plugin-sdk/        # Plugin SDK exports
│   ├── plugins/           # Plugin loading and management
│   ├── providers/         # Model provider integrations
│   ├── routing/           # Message routing logic
│   ├── sessions/          # Session management
│   ├── signal/            # Signal channel integration
│   ├── slack/             # Slack channel integration
│   ├── telegram/          # Telegram channel integration
│   ├── terminal/          # Terminal utilities (tables, colors, palette)
│   └── ...
├── apps/                   # Native applications
│   ├── android/           # Android app (Kotlin/Jetpack Compose)
│   ├── ios/               # iOS app (SwiftUI)
│   ├── macos/             # macOS menubar app (SwiftUI)
│   └── shared/            # Shared Swift code (OpenClawKit)
├── extensions/            # Plugin extensions (workspace packages)
│   ├── bluebubbles/       # BlueBubbles iMessage bridge
│   ├── discord/           # Discord channel plugin
│   ├── googlechat/        # Google Chat integration
│   ├── line/              # LINE messaging
│   ├── lobster/           # Lobster tool
│   ├── matrix/            # Matrix protocol
│   ├── mattermost/        # Mattermost integration
│   ├── msteams/           # Microsoft Teams
│   ├── nextcloud-talk/    # Nextcloud Talk
│   ├── nostr/             # Nostr protocol
│   ├── signal/            # Signal messenger
│   ├── slack/             # Slack workspace
│   ├── telegram/          # Telegram bot
│   ├── tlon/              # Tlon/Urbit
│   ├── twitch/            # Twitch chat
│   ├── voice-call/        # Voice call (Telnyx/Twilio)
│   ├── whatsapp/          # WhatsApp Web
│   ├── zalo/              # Zalo OA
│   ├── zalouser/          # Zalo user
│   └── ...                # Auth plugins, memory backends, diagnostics
├── ui/                     # Web UI (Lit + TypeScript)
│   ├── src/ui/            # UI components and controllers
│   └── src/styles/        # CSS styles
├── docs/                   # Mintlify documentation
├── scripts/               # Build/dev/release scripts
├── Swabble/               # Voice wake word Swift library (submodule)
├── skills/                # Built-in agent skills
└── dist/                  # Build output
```

## Development Commands

### Setup
```bash
pnpm install              # Install dependencies (preferred)
bun install               # Alternative: Bun install
prek install              # Install pre-commit hooks (runs CI checks)
```

### Build & Check
```bash
pnpm build                # Type-check + build (tsdown)
pnpm check                # Run tsgo + lint + format checks
pnpm lint                 # Oxlint type-aware linting
pnpm format               # Oxfmt format check
pnpm lint:fix             # Auto-fix lint + format issues
```

### Testing
```bash
pnpm test                 # Run unit tests (vitest, parallel)
pnpm test:coverage        # Run tests with V8 coverage
pnpm test:watch           # Watch mode
pnpm test:e2e             # End-to-end tests
pnpm test:live            # Live tests (requires API keys)
pnpm test:docker:all      # All Docker-based tests
```

### Development
```bash
pnpm openclaw ...         # Run CLI in dev mode
pnpm dev                  # Alternative dev runner
pnpm gateway:dev          # Run gateway in dev mode
pnpm tui                  # Run terminal UI
pnpm ui:dev               # Run web UI dev server
```

### Native Apps
```bash
pnpm mac:package          # Build macOS app
pnpm mac:open             # Open built macOS app
pnpm ios:build            # Build iOS app
pnpm ios:open             # Open iOS Xcode project
pnpm android:run          # Build and run Android app
```

## Runtime Requirements

- **Node.js:** 22+ (required)
- **Package Manager:** pnpm 10.23.0 (corepack managed)
- **Alternative Runtime:** Bun supported for dev/test execution
- **Production:** Node runs built output (`dist/*`)

## Coding Conventions

### TypeScript
- ESM modules (`"type": "module"`)
- Strict mode enabled
- Prefer strict typing; avoid `any`
- Target: ES2023
- Module resolution: NodeNext

### File Organization
- Tests colocated as `*.test.ts`
- E2E tests as `*.e2e.test.ts`
- Live tests as `*.live.test.ts`
- Keep files under ~500-700 LOC; split when improving clarity

### Naming
- **Product/Docs:** OpenClaw (capitalized)
- **CLI/Package/Paths:** openclaw (lowercase)
- Config keys: `openclaw.*` prefix

### Code Style
- Formatting: Oxfmt (`.oxfmtrc.jsonc`)
- Linting: Oxlint type-aware (`.oxlintrc.json`)
- Add brief comments for tricky/non-obvious logic
- Use existing patterns for CLI options via `createDefaultDeps`

## Testing Guidelines

- **Framework:** Vitest with V8 coverage
- **Thresholds:** 70% lines/functions/statements, 55% branches
- **Workers:** Max 16 locally; 2-3 in CI
- **Timeout:** 120s test, 120-180s hooks

### Test Types
```bash
OPENCLAW_LIVE_TEST=1 pnpm test:live   # OpenClaw live tests
LIVE=1 pnpm test:live                  # Include provider live tests
```

### Device Testing
- Prefer connected real devices over simulators
- Check `adb devices` / Xcode devices before simulator use

## Plugin/Extension Development

### Structure
Extensions live under `extensions/*` as workspace packages:
```
extensions/my-plugin/
├── package.json           # Plugin deps (runtime in dependencies)
├── openclaw.plugin.json   # Plugin manifest
├── index.ts               # Entry point
└── src/                   # Source files
```

### Key Rules
- Plugin-only deps stay in extension `package.json`
- Runtime deps must be in `dependencies` (not `devDependencies`)
- Avoid `workspace:*` in `dependencies` (breaks npm install)
- Put `openclaw` in `devDependencies` or `peerDependencies`
- Runtime resolves `openclaw/plugin-sdk` via jiti alias

## Git & PR Workflow

### Commits
```bash
scripts/committer "<msg>" <file...>   # Scoped commits
```
- Concise, action-oriented messages (e.g., `CLI: add verbose flag`)
- Group related changes; avoid bundling unrelated refactors

### PR Review (read-only)
```bash
gh pr view <number>                    # View PR details
gh pr diff <number>                    # View diff
```
- Do NOT switch branches during review
- Do NOT modify code during review

### PR Landing
1. Create temp branch from `main`
2. Merge PR (prefer rebase; squash if messy history)
3. Apply fixes, add changelog entry (PR # + thanks)
4. Run full gate: `pnpm build && pnpm check && pnpm test`
5. Commit and merge back to `main`
6. Delete temp branch, stay on `main`
7. Add new contributors to README clawtributors list

### Changelog
- Keep latest released version at top (no "Unreleased" section)
- After publishing: bump version, start new section
- Pure test changes don't need changelog unless user-facing

## Documentation (Mintlify)

- Hosted at: https://docs.openclaw.ai
- Source: `docs/` directory

### Link Formats
- **Internal (docs):** Root-relative, no extension: `[Config](/configuration)`
- **Anchors:** `[Hooks](/configuration#hooks)`
- **README/External:** Full URL: `https://docs.openclaw.ai/...`

### Style
- Avoid em dashes and apostrophes in headings (breaks anchors)
- Use generic placeholders (no personal device names/paths)
- End replies with full URLs when touching docs

## Security Guidelines

- Guard against SSRF (block private/localhost, DNS pinning)
- Validate file paths against sandbox root
- Sanitize user input to prevent path traversal
- Block LD*/DYLD* env overrides for host exec
- Never commit real phone numbers, credentials, or live config values
- Use obviously fake placeholders in docs/tests

## Channel Development

When adding or modifying channels, update ALL surfaces:
- Core channel code: `src/telegram`, `src/discord`, etc.
- Extension plugins: `extensions/*`
- Docs: `docs/channels/`
- Onboarding flows
- macOS/iOS/Android apps (if applicable)
- Web UI channel list
- `.github/labeler.yml` for PR labels

## Version Locations

When updating versions, check all locations:
- `package.json` (CLI version)
- `apps/android/app/build.gradle.kts` (versionName/versionCode)
- `apps/ios/Sources/Info.plist` (CFBundleShortVersionString/CFBundleVersion)
- `apps/macos/Sources/OpenClaw/Resources/Info.plist`
- `docs/install/updating.md` (pinned npm version)

## Agent-Specific Notes

### Safety
- Never edit `node_modules` (any install method)
- Never update the Carbon dependency
- Patched dependencies must use exact versions (no `^`/`~`)
- Patching deps requires explicit approval

### Multi-Agent Safety
- Do NOT create/apply/drop git stash entries
- Do NOT switch branches unless explicitly requested
- Do NOT modify git worktrees unless explicitly requested
- When "push": may `git pull --rebase` to integrate
- When "commit": scope to your changes only
- Focus on your edits; note "other files present" only if relevant

### macOS Development
- Gateway runs as menubar app (no separate LaunchAgent)
- Restart via OpenClaw app or `scripts/restart-mac.sh`
- Logs: `./scripts/clawlog.sh`
- Do NOT rebuild macOS app over SSH

### SwiftUI Guidelines
- Prefer `Observation` framework (`@Observable`, `@Bindable`)
- Avoid introducing new `ObservableObject`/`@StateObject`
- Migrate existing usages when touching related code

### Tool Schema Guidelines
- Avoid `Type.Union` in tool input schemas
- No `anyOf`/`oneOf`/`allOf`
- Use `stringEnum`/`optionalStringEnum` for string lists
- Use `Type.Optional(...)` instead of `... | null`
- Avoid raw `format` property names (reserved keyword)

### CLI Development
- Progress: use `src/cli/progress.ts` (osc-progress + @clack/prompts)
- Tables: use `src/terminal/table.ts` (ANSI-safe wrapping)
- Colors: use `src/terminal/palette.ts` (shared CLI palette)

### Release Flow
- Read `docs/reference/RELEASING.md` and `docs/platforms/mac/release.md`
- Do NOT change version numbers without explicit consent
- Always ask permission before npm publish/release steps

## Troubleshooting

- Migration/rebrand issues: `openclaw doctor`
- Gateway logs: `tail /tmp/openclaw-gateway.log`
- macOS logs: `./scripts/clawlog.sh`
- Verify gateway: `openclaw channels status --probe`

## NPM Publishing (1Password)

```bash
# Run in fresh tmux session
eval "$(op signin --account my.1password.com)"
op read 'op://Private/Npmjs/one-time password?attribute=otp'
npm publish --access public --otp="<otp>"
npm view <pkg> version --userconfig "$(mktemp)"  # Verify
```

## GitHub CLI Patterns

```bash
# Issues/PRs with multiline content
gh issue create -F - <<'EOF'
Multiline content here.
No \\n escaping needed.
EOF

# PR comments
gh pr comment <number> -F - <<'EOF'
Comment content.
EOF
```

## Key Dependencies

| Package | Purpose |
|---------|---------|
| @whiskeysockets/baileys | WhatsApp Web protocol |
| grammy | Telegram bot framework |
| @buape/carbon | Discord bot framework |
| @slack/bolt | Slack app framework |
| @mariozechner/pi-* | Pi agent core/TUI |
| hono | HTTP server framework |
| playwright-core | Browser automation |
| sharp | Image processing |
| vitest | Test framework |
| oxlint/oxfmt | Linting/formatting |
| tsdown | TypeScript bundler |
