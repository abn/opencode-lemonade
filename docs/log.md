---
type: Log
title: Knowledge base log
description: Evolution of this documentation bundle.
status: active
---

# Knowledge log

## 2026-12-21

- Discovery now ignores non-positive `recipe_options.ctx_size` values (such as `-1` for automatic sizing) and falls back to `context_length`.
- Replaced the README DeepWiki badge image with an equivalent shields.io static badge. `deepwiki.com/badge.svg` now returns a Vercel 429 challenge to GitHub's image proxy, so the badge rendered as broken alt text; the link still points to the DeepWiki page.

## 2026-09-20

- Rewrote the bundle for the OpenCode v2 plugin API: the architecture page now describes `Plugin.define` / `setup` and `ctx.provider.transform` in place of the v1 `config` hook, and records the `opencode-lemonade` plugin id.
- Updated the options reference and usage guide to the v2 config forms (`plugins` with `{ package, options }`) and to v2 `Model.Info` field names for per-model overrides (`capabilities`, `limit`, `modelID`).
- Documented the v2 reasoning mechanism: the Lemonade `reasoning` label maps to `compatibility.reasoningField: "reasoning_content"`, replacing the removed v1 `reasoning` and `interleaved` fields. Recorded the one feature with no v2 equivalent, the `small_model` option.
- Recorded provider-preservation behavior: an existing configured provider keeps its settings and defined models, and only new discovered model ids are added.
- Refreshed the README install and configuration instructions for v2 (`plugins` config key, `opencode plugin add`, `.opencode/plugins/` discovery).
- Added a v1 to v2 migration guide (`usage/migration-v2.md`) covering the config key, provider shape, override field renames, and removed features, linked from the README and the bundle index.
- Added a reasoning and thinking effort guide (`usage/reasoning.md`) covering the capability flag, variant-based effort, and the Lemonade backend support caveats, linked from the README, index, usage guide, and options reference.

## 2026-09-13

- Initial bundle created: overview, design rationale, architecture, usage guide, options reference, server API contract, and contribution guide.
- Documented the Lemonade MCP gateway in the architecture page, with the decision and rationale for keeping it external to the plugin.
- Documented release-please on the built-in `GITHUB_TOKEN` with explicit workflow permissions and the "Allow GitHub Actions to create and approve pull requests" repository setting, so no repository secret is required; npm publishing uses trusted publishing (OIDC).
- Simplified the README configuration example: custom host and API key are plugin options, so the provider block is only needed for settings the plugin does not manage.
- Removed the legacy `provider.<id>.options.discovery` configuration nesting; the plugin reads options only from plugin options.
- Swapped the API key environment fallback to prefer `LEMONADE_API_KEY` over `LEMONADE_ADMIN_API_KEY`.
- Added the `servers` option: additional named Lemonade servers register as their own OpenCode providers, merging over the top-level options; provider display names are configurable via `name`.
- Bumped dev toolchain to TypeScript 7 (native compiler) and `@types/node` 26.
- Published `opencode-lemonade@0.1.0` as the initial npm release; raised the release-please baseline to `0.2.0` for the first automated release.
