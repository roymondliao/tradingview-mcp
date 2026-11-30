# Set up the TradingView CLI

Use the agent's own terminal to check the entry point in [SKILL.md](../SKILL.md). When `scripts.tv` exists, inspect it and diagnose failures in its configured runtime or checkout. If it works, report the version and continue with it. When the script is absent or remains unusable, check the `tv` executable on `PATH`. If using it in place of a configured script, report the script failure and which executable you verified. Edit the project script only when the requested setup includes that change.

## Install a released version

When installation is in scope and no working entry point is available, use the user's requested release or the release below. Check the selected version's `package.json` `engines.node` against the Node used by npm. TradingView CLI 1.8.2 supports Node 22.23.4+, 24.22.1+, or 26.12.1+ within those major versions. Use the user's existing Node version manager when a supported version is already installed.

Run this from a user-writable tools directory with an unused `tradingview-mcp` destination. If the user supplies a checkout of the selected release, use that checkout and start with the dependency step. Before linking, check the npm global prefix for an existing `tv` entry.

```sh
git clone --depth 1 --branch v1.8.2 https://github.com/roymondliao/tradingview-mcp.git
cd tradingview-mcp
npm ci --omit=dev
npm link --omit=dev
```

Run `npm prefix -g` to find the link destination. If the prefix is unwritable or already has a conflicting `tv`, set `npm_config_prefix` in the environment for `npm link` to a separate user-owned directory. The executable directory is `bin` under that prefix on macOS and Linux and the prefix itself on Windows. If the agent shell cannot resolve the new binary, use its full path or add its directory to the agent shell's `PATH` through the host configuration.

### Use an installed Node version with fnm

If `fnm` is available, use `fnm list` to find an installed Node version that satisfies the release's `engines.node`. Use `fnm exec --using=<version>` for the Node-backed commands. For example, from the CLI checkout with Node 24.22.1 installed, check that version's link destination before linking.

```sh
fnm exec --using=24 npm prefix -g
fnm exec --using=24 npm ci --omit=dev
fnm exec --using=24 npm link --omit=dev
```

## Verify from the task directory

Return to the task project and use a fresh shell invocation through the agent to verify the same entry point it will use for work. If using `tv` directly, confirm that it resolves to the expected executable.

```sh
tv --version
tv --help
```

For the project's npm entry point, use `npm run tv -- --version` and `npm run tv -- --help`.

If setup used `fnm`, keep the same `--using` version for verification and later commands. Use the matching form for the selected entry point.

```sh
fnm exec --using=24 tv --version
fnm exec --using=24 npm run tv -- --version
```

A project script that selects its own Node version can be run as configured. If no working launcher is available, report the failed command and the runtime, executable path, or installation step that needs attention.

When the task needs Desktop, check `tv status` through that entry point. Report CLI availability and Desktop connection status separately. Check both `cdp_connected` and `api_available` in a successful response. For a connection error, follow the guidance in [SKILL.md](../SKILL.md) to check that TradingView Desktop is running with CDP enabled. Start Desktop when the user's request includes starting it.
