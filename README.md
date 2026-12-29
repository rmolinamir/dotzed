# dotzed

This repo contains user-level configuration for the Zed editor: a VS Code–style keymap baseline, a VS Code inspired theme, language server preferences, and productivity-focused defaults. Repository-specific formatting and linting live in `.zed/`.

## Init (New Zed Install)

1. Back up any existing `~/.config/zed` directory.
2. Clone this repo into `~/.config/zed` so the files sit at the root.
3. Run `pnpm install` to install the local Biome binary for the global JSON sorting task and this repository’s tooling.
4. Launch Zed, then restart once to ensure settings and themes reload.

## What’s here

- `settings.json`: Main Zed settings (editor behavior, language tooling, UI, themes, agent config).
- `keymap.json`: Custom key bindings on top of the base keymap.
- `.zed/settings.json`: Repository-specific Biome formatting and code actions.
- `tasks.json`: Global [Zed Tasks](https://zed.dev/docs/tasks), including manual JSON sorting via Biome.
- `biome.json`: Biome formatter/linter configuration used by tasks and LSP.
- `package.json` + `pnpm-lock.yaml`: Pin Biome tooling via pnpm.

### Editor + UI + Theme
- Base keymap: **VSCode**.
- Fonts: UI font size 16; buffer font size 15.
- Tab size set to 2.

### Language tooling
- User settings keep TypeScript and Tailwind CSS language server preferences but do not select a formatter or code actions.
- Biome is the formatter for JavaScript, TypeScript, TSX, JSON, and JSONC in this repository. On format, Biome fixes are applied via `source.fixAll.biome`.
- The global Biome LSP guard requires a config file so the installed extension does not lint projects without a Biome config.
- Other repositories can configure their own formatters and code actions in `.zed/settings.json`. Zed’s default formatter selection remains available when no formatter is configured.
- Global file scan exclusions retain common dependency, cache, and build directories; individual projects can override them in `.zed/settings.json`.

### Tasks
- “Sort JSON (current file)” task runs Biome with `--write --unsafe` on the current file and uses the repo’s `biome.json`. It is available globally and runs only when explicitly invoked. Automatic Biome formatting remains repository-specific.

### Biome formatting rules
- Sorted keys enabled via assist actions.
- JSON parser allows comments and trailing commas (JSONC support).
- Formatter uses 2-space indentation and no trailing commas.
- Linting enabled; VCS integration disabled.

## Notes
- `keymap.json` and `settings.json` use comments (JSONC style), so JSON tooling must allow comments to parse them.
- The global task runs Biome via pnpm in `~/.config/zed`, so `node_modules` needs to be installed there on each machine.
- SSH hosts are configured per machine in `~/.ssh/config`. User settings explicitly enable `read_ssh_config` and omit `ssh_connections` so personal and work machines can use different hosts.
- Zed may write `ssh_connections` when connecting to or saving remote projects. Do not commit that property; Git cannot ignore individual JSON properties natively. Review changes to `settings.json` before staging.
