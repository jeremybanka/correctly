# Repository commands

Run from the repository root with `pnpm run <command>`. `mise.toml` selects Node 26.12.1 and pnpm 12.15.0. Published runtime code targets Node 22.18 or later.

| Command             | Contract                                                                                                                                                                    |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fmt`               | Apply dprint formatting and rustfmt to the Zed WASM launcher.                                                                                                               |
| `check`             | Run all `check:*` static validators.                                                                                                                                        |
| `check:fmt`         | Check dprint and Zed launcher Rust formatting without rewriting.                                                                                                            |
| `check:vp`          | Run Vite Plus lint and TypeScript checks.                                                                                                                                   |
| `check:correctly`   | Validate repository JSON/JSONC using Correctly's configuration.                                                                                                             |
| `test`              | Run public and private source tests once.                                                                                                                                   |
| `test:watch`        | Run interactive test suites.                                                                                                                                                |
| `test:public`       | Run each package's public tests once.                                                                                                                                       |
| `test:breakage`     | Replay each package's latest released public tests through breakage.                                                                                                        |
| `build`             | Build ESM CLI, LSP, and typed shared-core entries.                                                                                                                          |
| `build:vsix`        | Bundle the VS Code client/server and write a universal VSIX to `artifacts`.                                                                                                 |
| `build:zed`         | Build precompiled Zed WASM embedding the bundled server/worker; write a sideload directory and `.tar.gz` archive to `artifacts`. Run `mise install` for Rust prerequisites. |
| `test:schemars`     | Reproduce all pinned Schemars releases and review the Renovate probe; set `SCHEMARS_BASE_REF=origin/main` locally to include PR policy checks.                              |
| `test:distribution` | Verify built CLI, VSIX, and precompiled Zed artifacts after all three builds.                                                                                               |
| `change`            | Author release notes; bodies stay on one line.                                                                                                                              |
| `release:version`   | Prepare versions and release metadata without publishing.                                                                                                                   |

Run `pnpm run workflows:update` to refresh pinned GitHub Actions and mise versions. Pass `--dry-run` to preview the updates.

CI runs `check`, `test:schemars`, `test`, `test:breakage`, `build`, `build:vsix`, `build:zed`, and `test:distribution`. Source tests and builds run independently. Distribution checks run after building the artifacts they inspect. The release workflow versions and publishes with Changesets. Each new stable Schemars release requires an explicit compatibility review and its own `@correctlyjs/schemars` changeset and release. Before 1.0, features/fixes use patches and breaking changes use minors.

## Unused code

Run `pnpm run check:unused` to check workspace files, exports, types, and dependencies. Run `pnpm run check:unused:production` to check production entrypoints without tests, examples, or contributor scripts keeping source code reachable. Both commands participate in `check` and run sequentially in a dedicated Knip CI job alongside the other static checks. Findings fail the check; neither command deletes code.

`knip.ts` preserves published entrypoint exports and accounts for executable configuration, workers, examples, and fixture projects. Review findings against public API and dynamically loaded inputs before removing code; source reachability does not measure final bundle size.
