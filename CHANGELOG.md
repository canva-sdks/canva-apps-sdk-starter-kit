# Changelog

## 2026-12-16

### 🐞 Fixed

- Named the `DataSourceRef` passed to `updateDataRef` in the `data_connector_intent` example and explained how Canva passes it back to `getDataTable` and `renderSelectionUi`.

### 📦 Dependencies

- Upgraded `@canva/app-scripts` from `1.2.0` to `1.2.1`.

## 2026-12-09

### 🔧 Changed

- Replaced nested ternaries with early returns in the `authentication`, `multi_provider_authentication` and `autofill` examples, so they are easier to read.
- Updated the `url_expander_intent` example description to refer to Cora, the new name for Canva AI.
- Updated the TypeScript configuration to ES2021, in line with the browsers Canva supports and Node.js 22 and later. Apps can now use ES2021 features such as `String.prototype.replaceAll` and `Promise.any`.

### 🐞 Fixed

- Merged duplicate imports in the `content_publisher_intent`, `implement_multiple_intents` and `intent_navigation` examples.
- Fixed React hook violations in the `authentication`, `multi_provider_authentication`, `design_token`, `table_elements` and `content_publisher_intent` examples, so callbacks and effects no longer close over stale state.

### 📦 Dependencies

- Upgraded `@canva/app-ui-kit` from `5.16.1` to `5.16.2`.
- Upgraded `@canva/design` from `2.14.0` to `3.0.0`.
- Upgraded `@canva/app-hooks` from `0.0.0-beta.4` to `0.0.0-beta.5`.
- Upgraded `@canva/app-components` from `2.9.0` to `2.10.0`.

## 2026-12-02

### 📦 Dependencies

- Upgraded preview version of `@canva/intents` from `2.8.1-beta.0` to `2.8.1-beta.3`.
- Upgraded `@canva/intents` from `2.8.0` to `2.9.0`.

## 2026-11-23

### 🔧 Changed

- Removed the `@rspack/core` dev dependency and override from the starter-kit and templates, so `@rspack/core` now always matches the version `@canva/app-scripts` expects.

### 🐞 Fixed

- Fixed the broken documentation link in the `implement_multiple_intents` example README.

### 📦 Dependencies

- Upgraded `react` from `^19.2.7` to `^19.3.0`.
- Upgraded `react-dom` from `^19.2.7` to `^19.3.0`.
- Upgraded `@canva/app-ui-kit` from `5.15.0` to `5.16.1`.

## 2026-11-11

### 🔧 Changed

- Upgraded preview version of `@canva/intents` to `2.8.1-beta.0`.

## 2026-11-10

### 🧰 Added

- Added Node.js `v26` as a supported version. Node.js `v24` remains the recommended version, and Node.js `v22` is still supported.

### 🔧 Changed

- Upgraded `@canva/app-scripts` to `1.2.0`.

## 2026-11-09

### 🔧 Changed

- Upgraded `@canva/design` to `2.14.0`.
- Upgraded `@canva/intents` to `2.8.0`.
- Removed the `nwsapi` `2.2.24` pin from starter-kit templates now that the latest `nwsapi` no longer causes Jest timeouts.
- Upgraded `@canva/app-eslint-plugin` to `1.1.0` and removed the ESLint plugin dev dependencies that package now provides.
- Upgraded preview version of `@canva/design` to `2.14.1-beta.0`.
- Upgraded `@canva/asset` to `2.4.0`.
- Upgraded `@canva/app-components` to `2.9.0`.
- Dependencies audit bringing modules up to date:

```text
@swc/core                                1.16.20   ->   1.16.21
postcss                                   8.5.31   ->   8.5.32
@tanstack/react-query                    5.104.5   ->   5.105.1
react-router-dom                          7.18.4   ->   7.18.5
```

### 🐞 Fixed

- Corrected the mls app template to have @types/react-infinite-scoller as a devDependency instead of a dependency
- Fixed an unsatisfied `eslint` peer dependency when installing app templates with npm.

## 2026-10-28

### 🔧 Changed

- Upgraded preview version of `@canva/design` to `2.13.2-beta.0`.
- Dependencies audit bringing modules up to date:

```text
@eslint/eslintrc                           3.3.5   ->   3.3.7
@formatjs/ts-transformer                  3.14.0   ->   3.14.2
@swc/core                                 1.15.1   ->   1.16.20
@swc/plugin-formatjs                       8.0.0   ->   14.0.0
@tanstack/react-query                     5.87.1   ->   5.104.5
@testing-library/dom                      10.4.1   ->   10.4.2
@testing-library/jest-dom                  6.8.0   ->   6.9.1
@testing-library/react                    16.3.0   ->   16.3.3
@testing-library/user-event               14.6.1   ->   14.6.8
@types/cookie-parser                       1.4.9   ->   1.4.10
@types/debug                              4.1.12   ->   4.1.13
@types/express-serve-static-core          4.19.8   ->   4.19.9
@types/node                             22.19.17   ->   22.20.5
@types/react                              19.2.2   ->   19.3.0
@types/react-dom                          19.2.1   ->   19.3.0
@types/yargs                             17.0.33   ->   17.0.35
ajv-cmd                                   0.16.1   ->   0.17.2
cors                                       2.8.5   ->   2.8.6
debug                                      4.4.1   ->   4.4.3
dotenv                                    16.6.0   ->   16.6.1
eslint                                    9.34.0   ->   9.39.5
eslint-plugin-import-x                    4.16.1   ->   4.17.1
eslint-plugin-testing-library             7.13.3   ->   7.16.2
exponential-backoff                        3.1.2   ->   3.1.3
globals                                   16.3.0   ->   16.5.0
html-react-parser                          5.2.6   ->   5.2.17
jest                                      30.2.0   ->   30.5.2
jest-environment-jsdom                    30.2.0   ->   30.5.2
jwks-rsa                                   3.2.0   ->   3.2.2
obscenity                                  0.4.4   ->   0.4.6
postcss                                   8.5.26   ->   8.5.31
prettier                                   3.6.2   ->   3.9.10
react-error-boundary                       6.0.0   ->   6.1.6
react-hook-form                           7.66.0   ->   7.91.0
react-router-dom                          7.18.2   ->   7.18.4
ts-jest                                   29.4.1   ->   29.4.15
tsx                                       4.22.4   ->   4.23.15
typescript                                 5.9.2   ->   5.9.3
typescript-eslint                         8.57.1   ->   8.72.0
webpack                                  5.105.2   ->   5.112.2
webpack-dev-server                         5.2.6   ->   5.2.7
```

## 2026-10-21

### 🔧 Changed

- Modifying the example to use the new preview version of `@canva/asset`.

## 2026-10-14

### 🔧 Changed

- Upgraded `@canva/app-components` to `2.8.1`.
- Upgraded preview version of `@canva/app-middleware` to `0.0.0-beta.10`.

### 🐞 Fixed

- Send a Retry-After header when token verification is temporarily unavailable.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
express                                   4.22.2   ->   4.22.3
```

## 2026-10-07

### 🔧 Changed

- Upgraded `@canva/user` to `2.3.0`.
- Upgraded `@canva/app-ui-kit` to `5.15.0`.

## 2026-10-01

### 🔧 Changed

- Upgraded `@canva/app-components` to `2.8.0`.
- Upgraded `@canva/app-scripts` to `1.1.2`.

## 2026-09-23

### 🔧 Changed

- Upgraded preview version of `@canva/design` to `2.13.1-beta.2`.
- Upgraded `@canva/error` to `2.2.2`.
- Upgraded `@canva/intents` to `2.7.1`.
- Upgraded `@canva/platform` to `2.2.3`.
- Upgraded `@canva/user` to `2.2.1`.
- Upgraded `@canva/asset` to `2.3.1`.
- Upgraded preview version of `@canva/intents` to `2.7.2-beta.0`.
- Upgraded `@canva/design` to `2.13.1`.
- Upgraded `@canva/app-eslint-plugin` to `1.0.1`.
- Updated all templates `eslint.config.mjs` to no longer explicitly ignore `**/*.config.ts` files since `@canva/app-eslint-plugin` now includes this config by default.

## 2026-09-09

### 🔧 Changed

- Upgraded preview version of `@canva/design` to `2.13.1-beta.1`.

## 2026-09-03

### 🔧 Changed

- Upgraded `@canva/app-scripts` to `1.1.1`.
- Upgraded `@canva/design` to `2.13.0`.
- Upgraded preview version of `@canva/design` to `2.13.1-beta.0`.
- Upgraded `@canva/app-ui-kit` to `5.14.3`.

### 🐞 Fixed

- Pinned `nwsapi` to `2.2.24` in starter-kit templates to avoid Jest timeouts from a jsdom selector-engine regression.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
react-router                              6.30.4   ->   6.30.6
react-router-dom                          6.30.4   ->   6.30.6
postcss                                   8.5.23   ->   8.5.26
```

## 2026-08-26

### 🔧 Changed

- Linked the `@canva/app-scripts` migration guide from the README, for apps created from an older starter-kit snapshot.
- Upgraded `@canva/intents` to `2.7.0`.
- Updated the digital asset management example setup instructions to describe authentication in a new browser tab.
- Upgraded `@canva/app-scripts` to `1.1.0`.

### 🐞 Fixed

- Updated the start command for several examples.

## 2026-08-19

### 🔧 Changed

- Migrated the starter-kit and all templates to the new build tools in [`@canva/app-scripts`](https://www.npmjs.com/package/@canva/app-scripts). `npm start`, `npm run start:preview`, and `npm run build` now run through the Canva CLI's `apps start` / `apps build` commands for faster performance and a better developer experience. For more information, see the [Canva App Scripts documentation page](https://www.canva.dev/docs/apps/canva-app-scripts/) and for a guide on migrating your own apps, see the [@canva/app-scripts migration guide](https://www.canva.dev/docs/apps/upgrades-and-migrations/app-scripts-migration-guide/).
- Replaced ts-jest with @swc/jest as the Jest transformer.
- Upgraded `@canva/design` to `2.12.0`.
- Upgraded preview version of `@canva/design` to `2.12.1-beta.0`.

### 🗑️ Removed

- Removed leftover ts-node config now that scripts and webpack loading use tsx and esbuild-register.
- Removed the webpack config and build `scripts/` from the starter-kit root and every app template - they have been replaced by using `@canva/app-scripts`.
- Removed 33 dependencies that are replaced by using `@canva/app-scripts` across the starter-kit root and every app template: `@canva/cli`, `@formatjs/cli`, `@ngrok/ngrok`, `@pmmmwh/react-refresh-webpack-plugin`, `@svgr/webpack`, `@types/node-forge`, `@types/nodemon`, `@types/prompts`, `@types/webpack`, `@types/yargs`, `chalk`, `cli-table3`, `css-loader`, `css-modules-typescript-loader`, `cssnano`, `dotenv`, `esbuild-register`, `exponential-backoff`, `mini-css-extract-plugin`, `node-forge`, `nodemon`, `open`, `postcss-loader`, `prompts`, `react-refresh`, `style-loader`, `terser-webpack-plugin`, `ts-loader`, `url-loader`, `webpack`, `webpack-cli`, `webpack-dev-server`, and `yargs`.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
react-router-dom                          7.18.1   ->   7.18.2
```

## 2026-08-13

### 🧰 Added

- Added .manifest.json file to hold some repository metadata that can be used by the @canva/cli. This file is not required for the starter kit to run Canva Apps and may be deleted.

### 🔧 Changed

- Updated example app for richtext elements to include new formatting attributes
- Replace `tree-kill` in start-script tests with Node.js native process teardown.
- Extended GitHub Actions CI to run on macOS and Windows in addition to Ubuntu.
- Upgraded `@canva/app-components` to `2.7.0`.
- Upgraded `@canva/design` to `2.11.0`.

## 2026-08-06

### 🔧 Changed

- Updated the Gen AI app template to match the [Monetization status guidelines](https://www.canva.dev/docs/apps/design-guidelines/monetization-status/) (credit attribution, low-credit alert, purchase flow)
- Upgraded `@canva/app-eslint-plugin` to `1.0.0`.
- Upgraded preview version of `@canva/design` to `2.10.2-beta.2`.
- Upgraded preview version of `@canva/design` to `2.10.2-beta.3`.

## 2026-07-30

### 🧰 Added

- Added `examples/design_interaction/design_colors` to demonstrate how to retrieve and access design colors with the preview `getDesignColors` API.
- Added a new example for the `requestDataTable` API available now in preview under the intents package.
- Added a new Autofill example demonstrating how to match data fields and autofill the current design using a hardcoded data table.
- Added a new example app for the Brand Template APIs workflow.

### 🔧 Changed

- Updated `examples/design_interaction/design_audit` and `examples/design_interaction/design_template_metadata` to use the latest `@canva/design` API, as their preview APIs are now Generally Available.
- Upgraded preview version of `@canva/design` to `2.10.2-beta.0`.
- Upgraded preview version of `@canva/intents` to `2.6.1-beta.1`.
- Upgraded preview version of `@canva/app-middleware` to `0.0.0-beta.8`.
- Upgraded preview version of `@canva/design` to `2.10.2-beta.1`.
- Upgraded `@canva/app-i18n-kit` to `1.3.0`.
- Upgraded `@canva/app-ui-kit` to `5.14.0`.

### 🛡️ Security

- Dependencies audit bringing modules up to date:

```text
postcss                                   8.5.16   ->   8.5.23
webpack-dev-server                         5.2.5   ->   5.2.6
react-router                              6.30.3   ->   6.30.4
react-router-dom                          6.30.3   ->   6.30.4
react-router-dom                          7.17.0   ->   7.18.1
```

## 2026-07-23

### 🔧 Changed

- Upgraded `@canva/design` to `2.10.1`.
- Upgraded preview version of `@canva/app-eslint-plugin` to `1.0.0-beta.11`.

## 2026-07-20

### 🔧 Changed

- Upgraded `@canva/design` to `2.10.0`.
- Upgraded `react` and `react-dom` to `19.2.7`, and `react-refresh` to `0.18.0`.
- Upgraded `@canva/app-ui-kit` to `5.13.0`.
- Upgraded preview version of `@canva/design` to `2.10.1-beta.2`.
- Upgraded preview version of `@canva/app-eslint-plugin` to `1.0.0-beta.10`.

### 🐞 Fixed

- Fixed the `*.svg` type declaration to match the webpack configuration, and added a `*.svg?react` module declaration for importing SVGs as React components.
- Fixed strict lint violations in the app templates.

## 2026-07-02

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to `5.12.0`.

## 2026-06-25

### 🔧 Changed

- Changed imports of node packages to use the node: protocol across build and backend scripts. This is now enforced by the eslint config.
- Upgraded `@canva/app-eslint-plugin` to `1.0.0-beta.8`.
- Update all templates for coding agent compatibility: add .prettierignore, update ESLint and Jest configs to exclude agent directories (.agents, .claude, .codex), fix format:check script, add lint:check and --passWithNoTests
- Update Jest to match `*.spec` and `*.test` files and add test helpers for rendering components with UI kit providers

## 2026-06-22

### 🔧 Changed

- Enabled `isolatedModules` in TypeScript configs across the starter kit.
- Upgraded `@canva/app-ui-kit` to `5.11.0`.
- Replaced deprecated `Box` `className` usage in examples and templates with native elements and App UI Kit design tokens.
- Upgraded preview version of `@canva/intents` to `2.6.1-beta.0`.
- Dependencies audit bringing modules up to date:

```text
@types/express                           4.17.21   ->   4.17.25
express                                   4.22.1   ->   4.22.2
tsx                                       4.20.5   ->   4.22.4
webpack-dev-server                         5.2.2   ->   5.2.5
```

## 2026-06-11

### 🔧 Changed

- Updated templates descriptions in their package.json
- Upgraded `@canva/intents` to `2.6.0`.

## 2026-06-04

### 🔧 Changed

- Upgraded `@canva/design` to `2.9.0`.
- Upgraded preview version of `@canva/intents` to `2.5.1-beta.2`.
- Upgraded `@canva/app-ui-kit` to `5.10.0`.

## 2026-05-21

### 🔧 Changed

- Upgraded `@canva/app-components` to `2.5.0`.
- Upgraded `@canva/app-ui-kit` to `5.9.0`.

## 2026-05-14

### 🔧 Changed

- Upgraded `@canva/cli` to `^2.0.0`.
- Upgraded preview version of `@canva/design` to `2.8.1-beta.0`.
- Upgraded preview version of `@canva/intents` to `2.5.1-beta.1`.

## 2026-05-05

### 🔧 Changed

- Upgraded GitHub Actions workflows to use `actions/checkout` and `actions/setup-node` v6.
- Upgraded `@canva/app-ui-kit` to `5.8.0`.
- Dependencies audit bringing modules up to date:

```text
node-forge                                 1.3.2   ->   1.4.0
```

## 2026-04-23

### 🔧 Changed

- Updated the multi-account authentication example to use `OauthAccountSwitcher` from `@canva/app-components`, added `@canva/app-components` as a dependency, and updated `@canva/user` to `^2.2.0` to satisfy peer dependency requirements.

## 2026-04-21

### 🔧 Changed

- Upgraded `@canva/app-components` to `2.3.0`.
- Upgraded `@canva/intents` to `2.5.0`.
- Upgraded preview version of `@canva/intents` to `2.5.1-beta.0`.
- Upgraded `@canva/app-components` to `2.4.0`.

### 🗑️ Removed

- Dropped support for Node.js 20. The minimum supported version is now Node.js 22.

## 2026-04-09

### 🧰 Added

- Added automated start script tests to all templates and reference apps, bringing them in line with the root starter kit. These proactive health checks verify the development server starts correctly for all environments.

### 🔧 Changed

- Updated backend example READMEs to document the `CANVA_APP_ID` .env requirement, and improved server error messages when the app ID is misconfigured.
- Replaced `ts-node` with `esbuild-register` for TypeScript webpack config loading.
- Upgraded `@canva/intents` to `2.4.0`.
- Upgraded preview version of `@canva/intents` to `2.4.1-beta.0`.

## 2026-03-23

### 🔧 Changed

- Updated supported Node.js versions to `^20 || ^22 || ^24`, dropping Node.js 18.
- Updated `start` and `postinstall` scripts to run with `tsx`.

## 2026-03-19

### 🔧 Changed

- Upgraded `@canva/user` to `2.2.0`.
- Renamed MCP server config from `canva` to `canva-dev`.
- Upgraded `@canva/app-components` to `2.2.0`.
- Dependencies audit bringing modules up to date:

```text
@types/jest                              29.5.14   ->   30.0.0
jest                                      29.7.0   ->   30.2.0
jest-environment-jsdom                    29.7.0   ->   30.2.0
terser-webpack-plugin                     5.3.14   ->   5.4.0
```

## 2026-03-12

### 🧰 Added

- Added bulk create and publishing capabilities to the Real Estate MLS reference app
- Add example for invocationContext
- Updated the `content_publisher` template to use the new invocationContext prop, for more information on the invocationContext refer to [prepareContentPublisher docs](https://www.canva.dev/docs/apps/api/latest/intents-content-prepare-content-publisher/)

### 🔧 Changed

- Removed barrel files from gen_ai and data_connector templates
- Upgraded preview version of `@canva/intents` to `2.2.1-beta.1`.
- Upgraded `@canva/app-ui-kit` to `5.7.0`.

## 2026-02-26

### 🔧 Changed

- Upgraded preview version of `@canva/intents` to `2.2.1-beta.0`.

## 2026-02-23

### 🔧 Changed

- Upgraded `@canva/user` to `2.1.3`.
- Upgraded `@canva/app-ui-kit` to `5.6.0`.
- Dependencies audit bringing modules up to date:

```
webpack                            5.99.9  →   5.105.2
```

### 🐞 Fixed

- The DAM template showed a React peer dependency warning on install.

## 2026-02-19

### 🔧 Changed

- Upgraded `@canva/error` to `2.2.1`.
- Upgraded `@canva/platform` to `2.2.2`.

### 🐞 Fixed

- Removed unused backend utility files from the gen_ai template and fixed READMEs for content_publisher, data_connector, and gen_ai templates.

## 2026-02-12

### 🔧 Changed

- Upgraded `@canva/design` to `2.8.0`.
- Updated intent_navigation example to use current versions of @canva/design and @canva/intents
- Upgraded preview `@canva/intents` to `2.1.3-beta.0`.
- Upgraded `@canva/intents` to `2.2.0`.
- Updated preview package versions to be exact versions, without caret (^), to resolve an issue where during installs npm would resolve the stable release instead of the prerelease version.

## 2026-02-05

### 🔧 Changed

- Upgraded preview version of `@canva/design` to `2.7.6-beta.2`.
- Upgraded `@canva/intents` to `2.1.2`.

## 2026-02-03

### 🧰 Added

- Added mocking for `@canva/intents` package in `jest.setup.ts`

### 🔧 Changed

- Updated Content Publisher intent examples to use `@canva/intents` `2.1.0`

## 2026-02-02

### 🧰 Added

- Added `examples/design_interaction/template_metadata` to demonstrate the functionality of the preview getDesignTemplateMetadata API.
- Added the content_publisher template

### 🔧 Changed

- Updated `content_publisher_intent` example to use helper function to propagate changes to canva from the app rather than a useEffect
- Upgraded `@canva/intents` to `2.1.0`.

## 2026-01-29

### 🔧 Changed

- Updated examples and templates to use `@canva/app-ui-kit` component props instead of CSS classes for layout styling.
- Upgraded `@canva/design` to `2.7.6-beta.1`.
- Upgraded `@canva/user` to `2.1.3-beta.0`.

## 2026-01-22

### 🔧 Changed

- Upgraded `@canva/platform` to `2.2.1`.
- Upgraded `@canva/error` to `2.2.0`.

### 🗑️ Removed

- Removed `jwt_middleware` and custom design token verification code, in favour of the brand new `@canva/app-middleware` SDK.

## 2026-01-14

### 🧰 Added

- Templates from the Canva CLI are now available in the starter kit in the /templates directory

### 🔧 Changed

- Moved `/assets` directory into `/examples`, since they're only used as sample data.
- Upgraded `@canva/app-ui-kit` to `5.5.0`.
- Upgraded `@canva/cli` to `1.14.0`.
- Dependencies audit bringing modules up to date:

```text
jsonwebtoken                               9.0.2   ->   9.0.3
react-router-dom                           7.8.2   ->   7.12.0
```

### 🐞 Fixed

- Fixed the case in the titles of the "Multi-account authentication" and "Multi-provider authentication" example apps to be consistent with the other examples.

## 2026-01-08

### 🧰 Added

- Added `examples/fundamentals/multi_provider_authentication` to demonstrate multi-provider OAuth authentication.

### 🔧 Changed

- Upgraded `@canva/user` to `2.1.2`.
- Upgraded `@canva/app-ui-kit` to `5.4.0`.
- Upgraded `react` and `react-dom` to `19.2.3`.
- Upgraded `@canva/asset` to `2.3.0`.

## 2025-12-18

### 🧰 Added

- Add `reference-apps` directory containing the Real Estate MLS reference app. Reference apps are complete, working examples that demonstrate how to build apps for specific industries or use cases.
- Add example app for URL Expander Intent.

### 🔧 Changed

- Upgraded `@canva/asset` to `2.2.2`.
- Updated `examples/intents/content_publisher_intent` to use correct localization patterns.

### 🗑️ Removed

- Cleanup unnecessary `utils` alias in webpack config.

### 🐞 Fixed

- Renamed some intent example apps to improve documentation consistency.
- Fixed broken infinite scroll in `examples/masonry`.
- Added missing JWT verification middleware in digital asset example.

## 2025-12-11

### 🧰 Added

- Add `examples/intents/intent_navigation` to demonstrate launching bulk create and publish actions from within an app

### 🔧 Changed

- Upgraded `@canva/design` to `v2.7.5` and beta examples to use `v2.7.6-beta.0`.
- Updated `react` and `react-dom` to `19.2.1`.
- Upgraded `@canva/user` to `2.1.2-beta.1` for the `multi_account_authentication` example.
- Upgraded `@canva/app-i18n-kit` to `1.2.0`.
- Upgraded `@canva/app-ui-kit` to `5.3.0`.

## 2025-12-08

### 🧰 Added

- Added `examples/intents/implement_multiple_intents` to demonstrate how an app can implement multiple intents together.
- Added `examples/fundamentals/multi_account_authentication` as a basic implementation of the multi-account authentication

### 🔧 Changed

- Updated examples to use the Design Editor intent (now recommended). See the [Design Editor Intent Migration Guide](https://www.canva.dev/docs/apps/upgrades-and-migrations/design-editor-migration-guide/) to migrate existing apps.
- Updated `body-parser`, `express`, `js-yaml` and `node-forge` dev/transitive dependencies
- Moved `use_table_hook.ts` to `utils/use_table_hook.ts`
- Upgraded `@canva/intents` to `2.0.2-beta.3`.

### 🗑️ Removed

- Removed `use_add_element` hook in favour of a more accurate inline implementation.
- Removed the React utility hooks from `/utils` in favour of our brand new [@canva/app-hooks](https://www.npmjs.com/package/@canva/app-hooks) SDK.

### 🐞 Fixed

- Updated `caniuse-lite` to version `1.0.30001757` to suppress a warning shown when starting a development server.

## 2025-11-20

### 🔧 Changed

- Make `tsconfig` stricter to increase runtime type safety.
- Upgraded `@canva/design` for `examples/design_interaction/design_audit` to `2.7.4-beta.2`.

### 🐞 Fixed

- Removed incorrect `node_modules/@types/` include from tsconfig.json.

## 2025-11-13

### 🧰 Added

- Added `examples/intents/content_publisher_intent` as a basic implementation of the content publisher intent.

### 🔧 Changed

- Set `moduleResolution` to `bundler`, enabled `esModuleInterop`, and updated necessary import statements.
- Updated `@canva/app-ui-kit` to version `5.2.1`.

## 2025-11-06

### 🔧 Changed

- Clarified preview app link text to indicate clear CTA

### 🐞 Fixed

- Updated `copy_env.ts` script to not throw if a template .env file does not exist

## 2025-10-23

### 🔧 Changed

- Updated `@canva/app-ui-kit` to `v5.2.0`.

### 🐞 Fixed

- Fixed some UI issues in the digital_asset_management example by updating `@canva/app-components` to `v2.1.0`.

## 2025-10-16

### 🔧 Changed

- Updated @canva/app-ui-kit to 5.1.0 and React to 19.2.0.

### 🐞 Fixed

- Updated `react` dependencies to use ^ (compatible with) to reduce the impact of `@canva package` updates with react peer dependencies.

## 2025-10-13

### 🧰 Added

- Added `examples/design_interaction/design_audit` to demonstrate the preview multi-page Design Editing API functionality.

### 🔧 Changed

- Update `testRegex` in jest config to include `__tests__`
- Upgraded @canva/app-eslint-plugin to 1.0.0-beta.7.
- Updated `@canva/design` from `2.7.2` to `2.7.3`, fixing minor inaccuracies in type definitions.

### 🐞 Fixed

- Fixed a bug that causes app build to break when `BACKEND_HOST` is undefined.

## 2025-10-09

### 🐞 Fixed

- Updated @canva/app-ui-kit to v5.0.2 to incorporate a bug fix and updated tokens.

## 2025-10-01

### 🔧 Changed

- Refactored the `drag_and_drop/drag_and_drop_text` example to improve readability and better showcase the API.
- Updated React to v19 and `@canva/app-ui-kit` to v5.0.0
- Upgraded @canva/app-components to from `1.3.0` to `1.4.0`.
- Upgraded @canva/app-ui-kit from `4.10.0` to `5.0.0`. See the App UI Kit changelog for full details https://www.canva.dev/docs/apps/app-ui-kit/changelog/

## 2025-09-16

### 🔧 Changed

- Updated example apps comments and READMEs based on the AGENTS.md file.
- Refactored the `assets_and_media/image_editing_overlay` example slightly to improve readability and better showcase the API.

## 2025-09-03

### 🔧 Changed

- Updated `@canva/app-eslint-plugin` to `1.0.0-beta.4`
- Updated `typescript` to `5.9.2`
- Dependencies audit bringing modules up to date:

```text
  @ngrok/ngrok                               1.5.1   ->   1.5.2
  @testing-library/dom                      10.4.0   ->   10.4.1
  @types/node-fetch                         2.6.12   ->   2.6.13
  @types/node-forge                         1.3.11   ->   1.3.14
  cssnano                                    7.0.7   ->   7.1.1
  eslint                                    9.30.0   ->   9.34.0
  globals                                   16.2.0   ->   16.3.0
  mini-css-extract-plugin                    2.9.2   ->   2.9.4
  ts-jest                                   29.4.0   ->   29.4.1
  ts-loader                                  9.5.2   ->   9.5.4
  typescript                                 5.8.2   ->   5.9.2
  webpack                                   5.99.9   ->   5.101.3
```

### 🐞 Fixed

- Upgraded `@canva/app-eslint-plugin` to version `1.0.0-beta.5` to fix a bug where the types were not being referenced correctly.

## 2025-08-21

### 🧰 Added

- Added an optional step to setup the [Canva Dev MCP Server](https://www.canva.dev/docs/apps/mcp-server/) in `README.md`.
- Added an `AGENTS.md` file to the project to provide instructions for AI agents such as Amp, Codex, Jules, etc...

### 🐞 Fixed

- Replaced a broken YouTube video used for demonstrating embeds in the example apps.
- Updated the `README.md` and other documentation to reflect the new location of `CANVA_APP_ID` and `CANVA_APP_ORIGIN` environment variables in the Developer Portal.

### 🔧 Changed

- `examples`
  - Grouped `/examples` by functionality to help with discoverability. Updated directory structure and updated the start script for the change.
  - All examples now have README file that explains the example and provides usage information.
  - Renamed `/text_translate` example to `text_translation`.
  - Updated `examples/design_token` and `examples/page_addition` to use `design.getDesignMetadata` as `design.getDefaultPageDimensions` is deprecated.
  - Updated the intro wording for the `app_elements` examples with a minor text edit.
  - Updated the `design_interaction/page_addition` example's YouTube video to replaced it with a more appropriate one.
  - Updated the `/design_interaction/page_addition/` example to not use the deprecated `title` property, and use `ariaLabel` instead.
  - Updated the `ui/masonry` example to replace the Picsum API with some static images from <https://www.canva.dev/example-assets/images/>.
- Upgraded `@canva/app-components` to version `1.3.1`.

### ⛔️ Deprecated

- `@canva/design`
  - Deprecate `design.getDefaultPageDimensions`, use `design.getDesignMetadata` instead. [See the documentation](https://www.canva.dev/docs/apps/api/latest/design-get-design-metadata/).

## 2025-07-23

### 🐞 Fixed

- Fixed the `eslint.config.mjs` file to use the correct `apps_i18n` config.

### 🔧 Changed

- Upgraded `@canva/design` to version `2.7.0`, [`getDesignMetadata`](https://www.canva.dev/docs/apps/api/latest/design-get-design-metadata/) method is now generally available.
- Upgraded `@canva/asset` to version `2.2.1`, changes includes TSDoc improvements.
- Upgraded `@canva/user` to version `2.1.1`, changes includes TSDoc improvements.
- Upgraded `@canva/app-i18n-kit` to version `1.0.3`.
- Improved code organization by sorting imports consistently across all files.
- `examples`
  - Simplify `examples/data_connector_intent` by refactoring to use static data structure.
- Dependencies audit bringing modules up to date:

```text
  @formatjs/cli                             6.3.15   ->   6.7.2
  @formatjs/ts-transformer                 3.13.27   ->   3.14.0
  @ngrok/ngrok                               1.4.1   ->   1.5.1
  @testing-library/react                    16.1.0   ->   16.3.0
  @types/jsonwebtoken                        9.0.7   ->   9.0.10
  @types/node                              20.10.0   ->   20.19.2
  @types/webpack-env                        1.18.5   ->   1.18.8
  cssnano                                    7.0.6   ->   7.0.7
  debug                                      4.4.0   ->   4.4.1
  dotenv                                    16.4.7   ->   16.6.0
  eslint                                    9.23.0   ->   9.29.0
  exponential-backoff                        3.1.1   ->   3.1.2
  globals                                  15.14.0   ->   16.2.0
  jwks-rsa                                   3.1.0   ->   3.2.0
  prettier                                   3.4.2   ->   3.6.1
  terser-webpack-plugin                     5.3.11   ->   5.3.14
  ts-jest                                   29.2.5   ->   29.4.0
  typescript                                 5.5.4   ->   5.8.2
  webpack                                   5.97.1   ->   5.99.9
  webpack-cli                                5.1.4   ->   6.0.1
```

## 2025-06-26

### 🧰 Added

- `@canva/design`
  - `openDesign`:
    - `helpers`: New async helper methods `group` and `ungroup`. See the documentation on [PageHelpers](https://www.canva.dev/docs/apps/api/latest/design-types-page-helpers/) for more information.
- `@canva/design@beta`
  - Added the [`getDesignMetadata`](https://www.canva.dev/docs/apps/api/preview/design-get-design-metadata/) method, which allows apps to get information about the design.
  - Added a new content type to the [`EditContent`](https://www.canva.dev/docs/apps/api/preview/design-edit-content/) method, enabling apps to edit image and video fill content within a page.
- `@canva/platform` updated to version `2.2.0`.
  - Added the `notification.addToast`: [Notification API](https://www.canva.dev/docs/apps/api/latest/platform-notification-add-toast/) which allows apps to display lightweight toast messages in the Canva editor.
- `examples`
  - Added `examples/notification` as a basic implementation of the new `@canva/platform` [`notification.addToast()`](https://www.canva.dev/docs/apps/api/latest/platform-notification-add-toast/) API.
  - Added `examples/design_metadata` as a basic implementation to demonstrate the new [`getDesignMetadata`](https://www.canva.dev/docs/apps/api/preview/design-get-design-metadata/) method.

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.10.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Upgraded `webpack-dev-server` to version `5.2.2` from `5.2.0` and adjusted the webpack configuration to work with the new version.
- `@canva/design` updated to version `2.6.0`.
  - `openDesign`: [Design Editing API](https://www.canva.dev/docs/apps/api/latest/design-open-design/) is out of preview and Generally Available!
    - `openDesign` function signature change:
      - Before: `openDesign({ type: 'current_page' }, (draft: { page, save }, helpers) => {})`.
      - After: `openDesign({ type: 'current_page' }, (session: { page, sync, helpers }) => {})`.
        - `save` is superseded by `sync`. Unlike `save`, `sync` can be called multiple times as needed.
    - `page`:
      - Renamed page type: `fixed` → `absolute`.
      - New page type: `unsupported`, which represents pages that are not `absolute` (previously `fixed`).
    - `helpers`:
      - Renamed `elementBuilder` to `elementStateBuilder`.
        - `cloneElement` was removed as part of the refactor.
    - Fills:
      - `media` and `color` are superseded by `mediaContainer` and `colorContainer`.
        - Read: `xxxContainer.ref`.
        - Write: `xxxContainer.set(...)`.
      - For shape path fills, `isMediaEditable` introduced to indicate editability.
- `examples`:
  - Updated `examples/authentication` to better align with the API spec.
  - Updated `examples/design_editing` to reflect the latest `@canva/design` changes.

## 2025-06-12

### 🧰 Added

- [Canva Dev MCP](https://www.canva.dev/blog/developers/canva-dev-mcp-server/) config in `.cursor/mcp.json` `.vscode/mcp.json`.

### 🔧 Changed

- Added the new `@canva/intents` package at version `2.0.0` and updated `examples/data_connector_intent` to match

## 2025-05-19

### 🧰 Added

- Added `examples/data_connector_intent` as a basic implementation of the data connector intent.

## 2025-04-30

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.9.0` Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Updated `eslint`, `eslint-plugin-unicorn`, and `typescript-eslint`.
- Updated `@canva/app-eslint-plugin` to `1.0.0-beta.3`
- `examples/digital_asset_management`:
  - Upgraded `@canva/app-components` to version `1.3.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-components/changelog/) for the list of changes.
  - Reinforce i18n eslint rules on `digital_asset_management` app example.
- Upgraded `@canva/asset` to version `2.2.0` from `2.1.0`
  - Now supporting `video/x-msvideo` as an allowed MIME type
- Updated `@canva/design` to version `2.4.1` from `2.4.0` to fix a bug affecting unit tests without mocks.

## 2025-03-24

### 🧰 Added

- Added the newly created `@canva/app-eslint-plugin` [library](https://www.npmjs.com/package/@canva/app-eslint-plugin).

### 🗑️ Removed

- Removed local eslint configs and rules in favour of `@canva/app-eslint-plugin`.

## 2025-02-20

### 🧰 Added

- Added functionality to the start script:
  - the `preview` flag controls launching the app preview in Canva. Use `npm run start:preview` to automatically open the `PreviewUrl` when you start your app.
  - the `override-frontend-port` can specify the port number that the frontend server runs on, overriding the `.env` file config.
  - `scripts/start/tests/start.tests.ts` tests that the script launches correctly
- `@canva/design`:
  - Latest version of the App Element API is out of preview and Generally Available. This version enables atomic and predictable operations that are no longer tied current selection. To learn more, see [App Elements](https://www.canva.dev/docs/apps/creating-app-elements/).
- `examples`
  - Updated all example apps that use app element API to use the latest version:
    - `examples/app_element_children`
    - `examples/app_embed_elements`
    - `examples/app_image_elements`
    - `examples/app_shape_elements`
    - `examples/app_text_elements`
    - `examples/app_video_elements`
    - `examples/positioning_elements`
  - Removed `examples/beta_app_image_elements` as the updated App Element API is now Generally Available and `examples/app_image_elements` has been updated to use the latest API.

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.8.0` Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.

## 2025-02-05

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.7.1` Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Introduced a new `eslint` rule to prevent using `localStorage` or `sessionStorage` for storing keys or other sensitive information. If these APIs are used for non-sensitive data, the rule can be ignored using an eslint-disable comment.

## 2025-01-22

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.7.0` Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Moved `webpack.config.cjs` to `webpack.config.ts` for type checking.
- Updated file name casing to be consistent, and added an eslint rule to enforce this
- Dependencies audit bringing modules up to date:

```text
  @eslint/js                                9.16.0   →   9.18.0
  @formatjs/cli                             6.3.14   →   6.3.15
  @formatjs/ts-transformer                 3.13.26   →  3.13.27
  @typescript-eslint/eslint-plugin          8.18.0   →   8.20.0
  @typescript-eslint/parser                 8.18.0   →   8.20.0
  eslint                                    9.16.0   →   9.18.0
  eslint-plugin-formatjs                     5.2.8   →    5.2.9
  eslint-plugin-jest                        28.9.0   →  28.11.0
  eslint-plugin-react                       7.37.2   →   7.37.4
  globals                                  15.13.0   →  15.14.0
  terser-webpack-plugin                     5.3.10   →   5.3.11
  ts-loader                                  9.5.1   →    9.5.2
  webpack-dev-server                         5.1.0   →    5.2.0
```

## 2024-12-19

### 🎁 [Developer Christmas](https://community.canva.dev/t/developer-christmas-2024/5492)

- Exciting new API updates, GA releases and localized DAM apps!

### 🧰 Added

- `@canva/design@beta`
  - Updated App Element API to enable atomic and predictable operations that are no longer tied current selection. To learn more, see [App Elements](https://www.canva.dev/docs/apps/creating-app-elements/).

### 🔧 Changed

- `@canva/design`:
  - [Content Query API](https://www.canva.dev/docs/apps/querying/) is out of preview and Generally Available!
- `examples`
  - Added a new `beta_app_image_elements` example to demonstrate how to use the new beta App Element API.
  - `examples/digital_asset_management`:
    - Upgraded `@canva/app-components` to version `1.1.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-components/changelog/) for the list of changes.
    - Added localization.
    - Updated example backend code structure to be consistent with the Digital Asset Management app generated by `@canva/cli`.

### 🗑️ Removed

- The existing `text_query` example app in favour of the more comprehensive `text_translate` example app

## 2024-12-18

### 🎁 [Developer Christmas](https://community.canva.dev/t/developer-christmas-2024/5492)

- Our latest release today is brimming with enhancements, featuring new props added to your favorite components. 🎨 These updates will bring even more sparkle to your Canva Apps!

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.5.0` Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.

## 2024-12-17

### 🎁 [Developer Christmas](https://community.canva.dev/t/developer-christmas-2024/5492)

- Previewing is now easier than ever with the `@canva/cli`! Running `npm start` will generate and open a Preview URL in your browser!

### 🧰 Added

- `scripts/start/app_runner.ts`
  - Generate a Preview URL on app start to preview an app directly within the Canva Editor.

## 2024-12-16

### 🎁 [Developer Christmas](https://community.canva.dev/t/developer-christmas-2024/5492)

- We’re excited to announce that unit testing with the Canva Apps SDK is now simple and straightforward! To learn more, see [Testing apps](https://www.canva.dev/docs/apps/testing/)
- Added `examples/unit_testing` and updated jest config to demonstrate how to unit test Apps SDK functions with mocks

### 🧰 Added

- Added `.gitattributes` file to enforce consistent LF line endings for text files across all environments. This change ensures cross-platform compatibility and resolves issues with tools like Prettier failing on Windows due to line-ending mismatches.

  The following file types are now normalized to LF line endings `*.css`, `*.ts`, `*.tsx`, `*.json`, `*.js`, and `*.mjs`

- `examples`
  - Added multiline examples to the `i18n` example to demonstrate how to handle multiline messages.
  - Added a link to the Apps SDK docs for the hello world example
  - Added an example app that uses the [Content Query API](https://www.canva.dev/docs/apps/querying) to translate page content.

- `conf`
  - Added local ESLint rule to flag untranslated user-facing strings in object properties, e.g. `{label: "foo"}`.

### 🔨 Breaking changes

- `@canva/design@beta`
  - Changed `readContent` method name to `editContent` and updated the options it can accept in order to make the API more intuitive. To learn more, see [Querying Content](https://www.canva.dev/docs/apps/querying).

### 🔧 Changed

- Upgraded `@canva/asset` to version `2.1.0`
- Upgraded `@canva/design` to version `2.3.0`
- Upgraded `@canva/error` to version `2.1.0`
- Upgraded `@canva/platform` to version `2.1.0`
- Upgraded `@canva/user` to version `2.1.0`
- Renamed `webpack.config.js` to `webpack.config.cjs`
- Upgraded `@canva/app-i18n-kit` to version `1.0.2`
- Dependencies audit bringing modules up to date:

```text
  @eslint/eslintrc                           3.1.0   →    3.2.0
  @eslint/js                                9.14.0   →   9.16.0
  @formatjs/cli                              6.3.8   →   6.3.14
  @formatjs/ts-transformer                 3.13.22   →  3.13.26
  @testing-library/react                    16.0.1   →   16.1.0
  @types/node-fetch                         2.6.11   →   2.6.12
  @typescript-eslint/eslint-plugin          8.13.0   →   8.18.0
  @typescript-eslint/parser                 8.13.0   →   8.18.0
  debug                                      4.3.7   →    4.4.0
  dotenv                                    16.4.5   →   16.4.7
  eslint                                    9.14.0   →   9.16.0
  eslint-plugin-formatjs                     5.2.2   →    5.2.8
  express                                   4.21.1   →   4.21.2
  globals                                  15.12.0   →  15.13.0
  prettier                                   3.3.3   →    3.4.2
  webpack                                   5.96.1   →   5.97.1
```

## 2024-11-28

### 🔧 Changed

- Upgraded `@canva/app-ui-kit` to version `4.4.0` Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Upgraded `@canva/app-i18n-kit` to version `1.0.1`
- Upgraded `react-intl` to version `6.8.7`

## 2024-11-13

### 🧰 Added

- Added tests for the `TableWrapper` sdk, `utils/tests/table_wrapper.tests.ts`.
- `eslint`
  - Added arguments to formatjs eslint rules to require string literals for defaultMessage and description.
    Having variables for defaultMessage and description should not be used because it means formatjs can't generate message ids, and can't extract messages.

    ```jsx
    // ❌ Not recommended, messages cannot be extracted, and cannot have ids auto-generated.
    <FormattedMessage defaultMessage={myMessage} .../>
    //                               ~~~~~~~~~~~
    // error: "defaultMessage" must be:
    // - a string literal or
    // - template literal without variable  eslintformatjs/enforce-default-message

    // ✅ Recommended, messages can be extracted, and have ids auto-generated.
    <FormattedMessage defaultMessage="My static message" description="My static description"/>
    ```

    NOTE: If your `FormattedMessage` text should change based on the value of some data,
    see [this docs section for an example](https://www.canva.dev/docs/apps/localization/#preferred-frontend-localization).

### 🐞 Fixed

- Update `package.json` extract script to use a better file path pattern (`\"src/**/*.{ts,tsx}\"`). The previous path pattern (`src/**/*.{ts,tsx}`) would miss some files.

### 🔧 Changed

- Dependencies audit bringing modules up to date:

```text
  @canva/design                             2.1.0   →    2.2.1
  @eslint/js                               9.12.0   →   9.14.0
  @formatjs/cli                            6.2.12   →    6.3.8
  @formatjs/ts-transformer                3.13.14   →  3.13.22
  @types/jest                             29.5.13   →  29.5.14
  @types/react                            18.3.11   →  18.3.12
  @typescript-eslint/eslint-plugin          8.9.0   →   8.13.0
  @typescript-eslint/parser                 8.9.0   →   8.13.0
  eslint                                   9.12.0   →   9.14.0
  eslint-plugin-formatjs                    5.0.0   →    5.2.2
  eslint-plugin-jest                       28.8.3   →   28.9.0
  eslint-plugin-react                      7.37.1   →   7.37.2
  globals                                 15.11.0   →  15.12.0
  mini-css-extract-plugin                   2.9.1   →    2.9.2
  ts-jest                                  29.2.4   →   29.2.5
  webpack                                  5.95.0   →   5.96.1
```

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `4.3.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
  - Updated snapshots in `examples/ui_test`.

## 2024-10-30

### 🔧 Changed

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `4.2.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.

## 2024-10-22

### 🧰 Added

- `examples`
  - Added an example to demonstrate [adding videos](https://www.canva.dev/docs/apps/creating-videos/) in `examples/video_elements`.
  - Added an example to demonstrate [adding an app-controlled videos](https://www.canva.dev/docs/apps/creating-app-elements/) in `examples/app_video_elements`.
- Added a `.prettierrc` config file to introduce some consistency across the Starter Kit repo, for developers who have forked this repo for their own projects are welcome to adjust to their own liking and preferences.
- `eslint`
  - Added arguments to the `formatjs/no-literal-string-in-jsx` rule to include App UI Kit props that should be localized (e.g. ariaLabel now is highlighted if developers are not using the recommend `react-intl` messaging pattern).

    ```jsx
    // ❌ Not recommended, messages will not be localized.
    <Button ariaLabel="Click me">..</Button>
    //      ~~~~~~~~~~~~~~~~~~~~
    // error: Cannot have untranslated text in JSX eslintformatjs/no-literal-string-in-jsx


    // ✅ Recommended, messages will be localized.
    const intl = useIntl();
    <Button .. ariaLabel={intl.formatMessage({..})} >..</Button>
    ```

  - Added a new rule to lint against inlining large assets, such as videos, images or audio in apps, which leads to larger and slower apps.

### 🐞 Fixed

- Fixed an issue where running `npm start` on an Ubuntu system would result in `Error: Cannot find module '@ngrok/ngrok-linux-x64-gnu`.
- Fixed an issue where running `npm run extract` on Windows systems would generate an empty `messages_en.json` ([Github issue](https://github.com/formatjs/formatjs/issues/3854)).

### 🔧 Changed

- `@canva/app-i18n-kit`
  - Upgraded `app-i18n-kit` to version `1.0.0`.
- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `4.1.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Added instructions to the [README](README.md) for running an example.
- Dependencies audit, upgrading all modules where possible:

  ```text
  @eslint/js                                9.9.0   →   9.12.0
  @testing-library/react                   16.0.0   →   16.0.1
  @types/jest                             29.5.12   →  29.5.13
  @types/jsonwebtoken                       9.0.6   →    9.0.7
  @types/react                             18.3.4   →  18.3.11
  @types/react-dom                         18.0.11  →   18.3.1
  @typescript-eslint/eslint-plugin          8.2.0   →    8.9.0
  @typescript-eslint/parser                 8.2.0   →    8.9.0
  cssnano                                   7.0.5   →    7.0.6
  debug                                     4.3.6   →    4.3.7
  eslint                                   8.57.1   →   9.12.0
  eslint-plugin-formatjs                   4.13.3   →    5.0.0
  eslint-plugin-jest                       28.8.0   →   28.8.3
  eslint-plugin-react                      7.35.0   →   7.37.1
  express                                  4.21.0   →   4.21.1
  globals                                  15.9.0   →  15.11.0
  ts-jest                                  29.2.4   →   29.2.5
  webpack                                  5.94.0   →   5.95.0
  webpack-dev-server                        5.0.4   →    5.1.0
  ```

- Moved `.env` to a `.env.template` and added to the `.gitignore`, a postinstall script now copies this locally.
- Other minor improvements, cleanup and fixes of stale config.

## 2024-09-25

### 🔨 Breaking changes

- Upgraded Apps SDK dependencies to v2.0.0 (design 2.1.0)

### 🧰 Added

- Updated the starter kit with internationalization tooling including `react-intl` and `formatjs`.
  See the docs on the [Canva app localization process](https://www.canva.dev/docs/apps/localization/) to learn more.
- Added [/examples/i18n](/examples/i18n) to demonstrate how to internationalize your app using `react-intl`
- Added [/examples/i18n/tests](/examples/i18n/tests) to demonstrate how to unit test an app using localization
- Added `.vscode` recommended extensions, helps to enforce eslint rules more uniformly by default.
- Added `.pr-train.yml` to `.gitignore`
- Added `use_feature_support` utils.
- Added [/examples/feature_support](/examples/feature_support) to demonstrate usage of the Feature Support API.
- Added `use_add_element` hook utils
- `@canva/design@beta`
  - Added `openDesign` method, which allows apps to read the current page of the user's design. To learn more, see [Design Editing](https://canva.dev/docs/apps/traversal).
- Added a new example [/examples/design_editing](/examples/design_editing) to demonstrate how to use the Design Editing API.

### 🔧 Changed

- Added `alt` attributes where they were missing from `ImageCard` usage in examples.
- `examples`
  - Update `dnd` example apps to use feature supports to ensure they work correctly in different design types.
  - Change TableWrapper and `native_table_element` example to work with new Table API.
  - Updated @canva/asset examples to be compatible with 2.0.
  - Update relevant example apps to:
    - use new lowercase element type as part of upgraded `@canva/design` to version `2.0.0`.
    - use `altText`
    - use `use_add_element` hook to ensure they work correctly in different design types.
  - Drop all `native_*` prefix from example apps' name.
- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `4.0.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Upgraded `express` to `4.21.0`.
- Update manual authentication example to use OAuth
- Temporarily downgraded `eslint` to version `8.57.0` while formatjs lint rules are updated to be made compatible with v9.

### 🗑️ Removed

- Removed authentication from `examples/digital_asset_management` pending migration to `auth.requestAuthorization`.

## 2024-08-27

### 🔨 Breaking changes

- Upgraded the `css-loader` package to version `7.1.2`, requiring a css modules import syntax change across all examples. A breaking change was introduced in version `7.0.0`, [see css-loader changelog](https://github.com/webpack-contrib/css-loader/blob/master/CHANGELOG.md#700-2024-04-04) and below for before and after:

  ```diff
  -  import style from "./style.css";
  +  import * as style from "./style.css";
  ```

### 🧰 Added

- `@canva/design@beta`
  - Added `readContent` method, which allows apps to read all of the text content on the current page of the user's design. To learn more, see [Querying](https://www.canva.dev/docs/apps/querying).
- Added tests for `table_wrapper.ts`

### 🐞 Fixed

- Added explanation on how to test app backends on Safari
- Resolved npm audit vulnerabilities - `micromatch: ">=4.0.8"`

### 🔧 Changed

- `@canva/asset`
  - Upgraded `@canva/asset` to version `1.7.1` which has the following changes:
    - Upgraded [`asset.upload`](https://www.canva.dev/docs/apps/api/asset-upload/#uploading-images) to allow larger image uploads (25 MB -> 50 MB).
- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.8.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Updated the `typescript` package to version `5.5.4` and adjusted tsconfig to suit. [See the release notes](https://devblogs.microsoft.com/typescript/announcing-typescript-5-5/).
- Dependencies audit, upgrading all modules where possible and locking versions to ensure future stability:

  ```text
    @eslint/js                          ^9.6.0  →  9.9.0
    @ngrok/ngrok                        ^1.1.0  →  1.4.1
    @svgr/webpack                       ^8.0.1  →  8.1.0
    @testing-library/dom               ^10.2.0  →  10.4.0
    @types/debug                        ^4.1.7  →  4.1.12
    @types/express                    ^4.17.13  →  4.17.21
    @types/jest                        ^29.4.0  →  29.5.12
    @types/jsonwebtoken                 ^9.0.1  →  9.0.6
    @types/node                       ^20.10.0  →  20.10.0
    @types/node-fetch                   ^2.6.2  →  2.6.11
    @types/node-forge                   ^1.3.1  →  1.3.11
    @types/nodemon                     ^1.19.2  →  1.19.6
    @types/prompts                      ^2.4.2  →  2.4.9
    @types/webpack-env                 ^1.18.0  →  1.18.5
    @typescript-eslint/eslint-plugin    ^7.6.0  →  8.2.0
    @typescript-eslint/parser           ^7.6.0  →  8.2.0
    chalk                                4.1.2  →  4.1.2
    cli-table3                          ^0.6.2  →  0.6.5
    css-loader                          ^6.7.1  →  7.1.2
    cssnano                             ^6.0.1  →  7.0.5
    debug                               ^4.3.4  →  4.3.6
    dotenv                             ^16.0.1  →  16.4.5
    eslint                             ^8.57.0  →  9.9.0
    eslint-plugin-jest                 ^27.9.0  →  28.8.0
    eslint-plugin-react                ^7.34.1  →  7.35.0
    eslint-plugin-react-hooks           ^4.6.0  →  x
    exponential-backoff                 ^3.1.0  →  3.1.1
    express                            ^4.18.1  →  4.19.2
    jsonwebtoken                        ^9.0.0  →  9.0.2
    jwks-rsa                            ^3.0.1  →  3.1.0
    mini-css-extract-plugin             ^2.6.1  →  2.9.1
    node-fetch                          ^2.6.7  →  3.3.2
    nodemon                              3.0.1  →  3.0.1
    postcss-loader                      ^7.3.3  →  8.1.1
    prettier                            ^2.7.1  →  3.3.3
    style-loader                        ^3.3.1  →  4.0.0
    terser-webpack-plugin               ^5.3.5  →  5.3.10
    ts-jest                            ^29.0.5  →  29.2.4
    ts-loader                           ^9.3.1  →  9.5.1
    ts-node                            ^10.9.1  →  10.9.2
    webpack                            ^5.74.0  →  5.94.0
    webpack-cli                        ^4.10.0  →  5.1.4
    webpack-dev-server                 ^4.10.0  →  5.0.4
    yargs                              ^17.5.1  →  17.7.2
  ```

- Migrating eslint config to the new `9.9.0` flat config format, after doing so additional lint rule disabling was needed in a few places.
- Moved `utils/table_wrapper.ts` closer to example referencing it, given it's still in preview.
- Dependencies audit to all workspaces/examples, upgrading all modules where possible and locking versions to ensure future stability:

  ```bash
  # examples/app_image_elements/package.json
  clsx  ^2.1.0  →  2.1.1

  # examples/authentication/package.json
  @types/cookie-parser   ^1.4.6  →   1.4.7
  express               ^4.18.2  →  4.19.2

  # examples/digital_asset_management/package.json
  @canva/app-components  ^1.0.0-beta.17  →  ^1.0.0-beta.22
  express                       ^4.18.2  →         4.19.2

  # examples/fetch/package.json
  express  ^4.18.2  →  4.19.2

  # examples/native_image_elements/package.json
  clsx  ^2.1.0  →  2.1.1

  # examples/positioning_elements/package.json
  clsx  ^2.1.0  →  2.1.1
  ```

### 🗑️ Removed

- `@canva/preview`:
  - Removed `/sdk/preview`, as all of our preview SDKs are now published to NPM with an `@beta` tag. e.g. to install the preview `@canva/design` SDK, run the following command

    ```bash
    npm install @canva/design@beta
    ```

  - Note that not every SDK is guaranteed to have a preview version released.

- `@canva/preview/data`:
  - The Preview Data APIs have been removed, and are no longer available as a preview SDK.
  - The `data_provider_basic` and `data_provider_options` examples have also been removed.

## 2024-07-24

### 🧰 Added

- `examples`
  - Added a new example [/examples/ui_test](/examples/ui_test) to demonstrate how to test your app's UI.

### 🔧 Changed

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.7.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- `examples/fonts`
  - Updated font preview img to be a non-interactive ImageCard.

## 2024-07-23

### 🧰 Added

- `@canva/asset`
  - Upgraded to version `1.7.0` which has the following changes:
    - Added [asset.openColorSelector](https://www.canva.dev/docs/apps/using-color-selectors) which was previously in beta.
    - Added selectedColor prop to [asset.openColorSelector](https://www.canva.dev/docs/apps/using-color-selectors/#optional-step-5-handle-multiple-colors)

- `@canva/preview/asset`
  - Added selectedColor prop to [asset.openColorSelector](https://www.canva.dev/docs/apps/using-color-selectors)

### 🔧 Changed

- `@canva/preview/asset`
  - Updated [asset.openColorSelector](https://www.canva.dev/docs/apps/using-color-selectors) and some related types to be public.
- Updated color example to use `@canva/asset` instead of `@canva/preview/asset`

## 2024-07-18

### 🔨 Breaking changes

- `@canva/preview`
  - `RichtextRange`
    - `formatText`, `appendText` and `replaceText` only accept attributes defined as `InlineFormatting`.
    - `formatParagraph` has been introduced to explicitly apply formatting attributes to entire paragraphs. `formatParagraph` takes `RichtextFormatting`, which includes the entire set of formatting attributes
    - See the documentation on [Richtext API](https://www.canva.dev/docs/apps/design-guidelines/rich-text) for more information.

### 🧰 Added

- `@canva/preview`
  - Added the ability to add a new Richtext element via `design.addNativeElement`. See the [documentation](https://www.canva.dev/docs/apps/api/design-create-richtext-range).
- `examples`
  - Added an example to demonstrate the new Richtext element in [`/examples/native_richtext_elements`](/examples/native_richtext_elements).
- ESLint to the repo, by adding required dependencies and a config in [eslintrc.json](./.eslintrc.json).
- Added an `npm run lint` step in `ci.yml`.

### 🐞 Fixed

- A number of changes to various files to fix or suppress various eslint errors and warnings.

## 2024-07-03

### 🧰 Added

- An `npm run test` step in `ci.yml`.

### 🐞 Fixed

- Fix of date test in `utils/backend/jwt_middleware`.
- Updated some dependencies by running `npm audit fix`.

### 🔧 Changed

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.6.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
- Upgraded `react`, `react-dom` and their type packages to version `18.3.1`.
- Removed unnecessary react imports by switching to `jsx-react`

## 2024-06-20

### 🔧 Changed

- `@canva/asset`
  - Upgraded to version `1.6.0` which has the following changes:
    - Added the ability to filter by fontRefs in [findFonts API](https://www.canva.dev/docs/apps/api/asset-find-fonts/#filtering).

## 2024-06-04

### 🧰 Added

- `examples`
  - Added an example to demonstrate the new [Video Selection API](https://www.canva.dev/docs/apps/api/design-selection-register-on-change/) in `examples/video_replacement`.
- `@canva/preview/asset`
  - Added the ability to filter by fontRefs in `findFonts` API.

### 🐞 Fixed

- `examples`
  - Continue removing `dataUrl` usages in `examples/native_image_elements`.
- Fixed a number of instances of stale info in our `README.md` files.

### 🔧 Changed

- Update Hot Module Replacement warnings to a avoid using the HMR acronym.
- Pinned `nodemon` version to `3.0.1`.
- `@canva/design`
  - Upgraded to version `1.9.0` which has the following changes:
    - Added the ability to read/write video via the selection API.

## 2024-05-09

### 🧰 Added

- `@canva/design`
  - Added the ability to edit richtext via the Selection API.
- `examples`
  - Added an example to demonstrate the new [Richtext Selection API](https://www.canva.dev/docs/apps/api/design-selection-register-on-change/) in `examples/richtext_replacement`.

### 🔧 Changed

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.5.1`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.

## 2024-05-06

### 🧰 Added

- `@canva/design`
  - Added [design.overlay.registerOnCanOpen](http://canva.dev/docs/apps/api/design-overlay-register-on-can-open/) which was previously in beta.
- `@canva/platform`
  - Added [appProcess](https://www.canva.dev/docs/apps/api/platform-app-process/) under `@canva/platform` which was previously in beta.

### 🔧 Changed

- `examples`
  - Remove `dataUrl` usages in all examples. We recommend [Upload API](https://www.canva.dev/docs/apps/api/asset-upload/#uploading-images) before adding images to the design.
  - Updated [/examples/image_editing_overlay](/examples/image_editing_overlay) to use `@canva/design` and `@canva/platform` instead of `@canva/preview`.
- `utils/backend`
  - Fixed a number of minor linting and typing related warnings.
- `examples/digital_asset_management`
  - Updated `@canva/app-components` to version `1.0.0-beta.17` in `digital_asset_management` example.
- `README.md`
  - Minor ordering changes of content in the repository [README.md](/README.md).

## 2024-04-23

### 🧰 Added

- `@canva/preview`
  - Added [asset.openColorSelector](https://www.canva.dev/docs/apps/using-color-selectors) under `@canva/preview/asset` to open a selector to pick Document, Brand, and custom colors.
  - Added [/examples/color](/examples/color) to demonstrate usage of the Colors API.

### 🔧 Changed

- The HMR warning printed to the console on app run is now an info warning instead.
- `examples`
  - Update [/examples/image_editing_overlay](/examples/image_editing_overlay) to reflect current recommended practices when working with overlay api.

### 🗑️ Removed

- `@canva/preview`
  - Removed `AppProcessInfo.context` for selected_image_overlay surface due to stale selection, which results in wrong imageUrl passing to the overlay surface. Image url should not be requested outside of overlay code since it can be stale as users can change selection during opening overlay.
- `examples`
  - Removed `OverlayLoadingIndicator` React component to [/examples/image_editing_overlay](/examples/image_editing_overlay) due to issue with cropped and flipped image.

## 2024-04-16

### 🧰 Added

- `@canva/preview`
  - Added `AppProcessInfo.context` for selected_image_overlay surface, allow apps to get additional context data about the surface where the overlay is opened on.
  - Added `NativeTableElement` to addNativeElement, allows apps to insert a table to a design. [See the documentation](https://www.canva.dev/docs/apps/creating-tables/).
  - Added `table_wrapper` utils, which helps to create a table element.
- `examples`
  - Added [/examples/native_table_elements](/examples/native_table_elements) to demonstrate usage of Table API.
  - Added `OverlayLoadingIndicator` React component to [/examples/image_editing_overlay](/examples/image_editing_overlay) to align loading overlay loading experience with native experience.

### 🔧 Changed

- `@canva/preview`
  - Update typings to [appProcess](http://canva.dev/docs/apps/api/platform-app-process/) API methods including `setOnDispose`, `registerOnMessage` and `requestClose`.

- Updated `@canva/app-components` version in digital_asset_management example.

## 2024-04-10

### 🧰 Added

- `@canva/design`
  - Added [design.getDesignToken](https://www.canva.dev/docs/apps/using-design-ids) under `@canva/design` which was previously in beta. See the documentation.

### Updated

- `examples`
  - Updated [/examples/design_token](/examples/design_token) to use `@canva/design` instead of `@canva/preview/design`
- `@canva/design`
  - NativeVideoElement is now supported in app elements. [See the documentation](https://www.canva.dev/docs/apps/creating-app-elements/)

### 🔧 Fixed

- `examples`
  - Fixed some authentication examples using a deprecated parameter instead of the JWT middleware

## 2024-04-02

### 🧰 Added

- `@canva/asset`
  - Added support for TIFF in `upload`

### 🔧 Changed

- Minor fix in [README.md](./README.md) Step 2: Preview the app to reflect the latest instructions.
- `examples`
  - Updated the [/examples/design_token](/examples/design_token) example to include more checks against important JWT claims.
  - Downgraded ExpressJS module used in [/examples/design_token](/examples/design_token) from v5 to v4 to be consistent with other examples.

## 2024-03-21

### 🧰 Added

- `@canva/preview`
  - Added [design.getDesignToken](https://www.canva.dev/docs/apps/using-design-ids) under `@canva/preview/design` to retrieve a signed JWT that contains the Design ID.
- `examples`
  - Added [/examples/design_token](/examples/design_token) to demonstrate usage of [Design Token](https://www.canva.dev/docs/apps/using-design-ids) API.

### 🗑️ Removed

- Removed the `.devcontainer` directory.

## 2024-03-20

### 🧰 Added

- `@canva/preview`
  - Added [design.overlay.registerOnCanOpen](http://canva.dev/docs/apps/api/design-overlay-register-on-can-open/) under `@canva/preview/design`, to register a callback that runs when an overlay canOpen status changed on a particular target. If canOpen, the app can open an overlay on top of the specified target.
  - Added [appProcess](http://canva.dev/docs/apps/api/platform-app-process/) API under `@canva/preview/platform`, which allows app runtime lifecycle management.
  - Added `use_overlay_hook` utils
- `examples`
  - Added [/examples/image_editing_overlay](/examples/image_editing_overlay) to demonstrate [appProcess](http://canva.dev/docs/apps/api/platform-app-process/) API and [design.overlay.registerOnCanOpen](http://canva.dev/docs/apps/api/design-overlay-register-on-can-open/)

### 🔧 Changed

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.4.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of changes.
  - Updated examples to use the `ImageCard` component over local styles.
- Minor markdown formatting changes in [README.md](./README.md)
- Add npm workspaces so that individual examples can manage their own dependencies.

## 2024-03-13

### 🧰 Added

- Basic CI github actions steps to format, type-check and ensure `package-lock.json` is up-to-date.

### 🐞 Fixed

- `examples`
  - Replaced previewUrl with thumbnail image in [/examples/drag_and_drop_image](/examples/drag_and_drop_image).
- `webpack.config.js`
  - Fixed a few incorrectly types and missing config property JSDocs.

### 🔧 Changed

- Moved styles from `styles/components.css` that were only used in examples, into the example folders.
- `@canva/asset`
  - Upgraded `asset` to version `1.4.0`. Which transitions the `id` field to optional from required.
  - Updated example apps to remove usages of the `id` field.
- Updated `@canva/app-components` to version `1.0.0-beta.10` in `digital_asset_management` example.

## 2024-02-29

### 🧰 Added

- The Canva Developer Portal now provides the apps origin under the `Configure your app` tab, to simplify
  configuring HMR for your app we have added the `CANVA_APP_ORIGIN` to the environment configuration. Please
  see the updated README.md for how to configure your app for HMR

- Added a [digital asset management app](./examples/digital_asset_management/README.md) example, which
  helps developers create a digital asset management app within Canva.

### 🐞 Fixed

- ngrok now requires an account and `authtoken`. To address this, updated the authentication example's [readme](/examples/authentication/README.md) to describe the ngrok configuration process.

### 🔧 Changed

- `examples`
  - Updated example app [/examples/fonts](examples/fonts/) to align with design guidelines.
- `@canva/preview/design`
  - Updated `fontRef` of `TextAttributes` to `public`.
- `@canva/preview/asset`
  - Updated `requestFontSelection` and `findFonts` to `public`.
- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.3.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/).

- Swapped out the community maintained `ngrok` package with the official `@ngrok/ngrok` SDK.
- Minor refactor to the start app script:
  - Improve error messaging when ngrok forward fails.
  - Improved logging readability by utilizing colored messaged more.

### 🗑️ Removed

- Removed the `components` directory, and all of the `Draggable*` components which were `deprecated` in favour of new components from the [App UI Kit](https://www.npmjs.com/package/@canva/app-ui-kit):

  | Deprecated Component   | New Component                                                                                                                  |
  | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
  | `DraggableVideo`       | [VideoCard](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-card-videocard--docs)            |
  | `DraggableText`        | [TypographyCard](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-card-typographycard--docs)  |
  | `DraggableImage`       | [ImageCard](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-card-imagecard--docs)            |
  | `DraggableEmbed`       | [EmbedCard](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-card-embedcard--docs)            |
  | `DraggableAudio`       | [AudioCard](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-card-audiocard--docs)            |
  | `AudioContextProvider` | [AudioContextProvider](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-card-audiocard--docs) |

  For more information, refer to our docs on [Supporting drag-and-drop](https://www.canva.dev/docs/apps/supporting-drag-drop/).

- Removed references to the now deleted `components` directory from the following files:
  - `tsconfig.json`
  - `webpack.config.js`
  - `package.json`

  > If you've added new components in `/components`, you'll have to re-add the config changes mentioned above.

## 2024-02-19

### 🔨 Breaking changes

- Increased the right padding in the `.scrollContainer` class from `--ui-kit-space-1` to `--ui-kit-space-2`

### 🧰 Added

- `examples`
  - Added an app examples explorer which can be run via `npm start examples`.
  - Added an example app [/examples/fonts](examples/fonts/) to demonstrate [requestFontSelection](https://www.canva.dev/docs/apps/api/asset-request-font-selection/) and [findFonts](https://www.canva.dev/docs/apps/api/asset-find-fonts/).
  - Added two examples that use [selection.registerOnChange](https://www.canva.dev/docs/apps/api/design-selection-register-on-change/) in [/examples/image_replacement](examples/image_replacement/) and [/examples/text_replacement](examples/text_replacement/).
  - Added an example to show how to use the [Masonry](https://www.canva.dev/docs/apps/app-ui-kit/storybook/?path=/docs/canva-app-ui-kit-layout-masonry--docs) component from the App UI Kit.

### 🐞 Fixed

- Updated the [webpack config](/webpack.config.js) to always output at most a single JS bundle.
  - At times, when using certain libraries, multiple chunks will be outputted, but given our apps platform doesn't support lazy loading, we must always output at most 1 chunk.

### 🔧 Changed

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.2.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of new components added.
- `@canva/design`
  - Upgraded to version `1.5.0` which has the following changes:
    - Updated `fontWeight` of `startDrag` to allow more values.
    - Exported some additional types, such as `FontWeight` and `TextAttributes`.
- `@canva/preview/design`
  - Updated `startDrag` to support `fontRef` for text drag.
- `@canva/preview/asset`
  - Updated `requestFontSelection` to accept a `FontSelectionRequest` object.
- examples:
  - Updated [drag_and_drop_text](examples/drag_and_drop_text), [app_text_elements](examples/app_text_elements), [native_text_elements](examples/native_text_elements) example apps to use more `fontWeight` values.
- Refactored the app start script in `/scripts` to use typescript, and better organized the code.

## 2023-12-14

### 🧰 Added

- `@canva/design`
  - Added a `background` property in the options for [addPage](https://www.canva.dev/docs/apps/api/design-add-page/), which was previously available in preview mode.
  - Added [setCurrentPageBackground](https://www.canva.dev/docs/apps/api/design-set-current-page-background/) which was previously in preview mode.
  - Added an example for using `setCurrentPageBackground` in [/examples/page_background](examples/page_background/).
  - Added the ability to [read plaintext and images](https://www.canva.dev/docs/apps/reading-elements/) from the user's selection, and [edit it too](https://www.canva.dev/docs/apps/replacing-elements/). This was previously available in preview mode. Please note that there have been some changes from the preview API.
- `@canva/asset`
  - Added [getTemporaryUrl](https://www.canva.dev/docs/apps/api/asset-get-temporary-url/) to get URL of an asset, which was previously available in preview mode.
  - Added [parentRef](https://www.canva.dev/docs/apps/api/asset-upload/#parameters) in `ImageUploadOptions` and `VideoUploadOptions` to a reference to the original asset, which was previously available in preview mode.
- `@canva/preview/asset`
  - Added [findFonts](https://www.canva.dev/docs/apps/api/asset-find-fonts/) method for listing available fonts within Canva.
  - Added [requestFontSelection](https://www.canva.dev/docs/apps/api/asset-request-font-selection/) to support font selection through font family panel.

### 🐞 Fixed

- `@canva/design`
  - Excluded `undefined` in `Array` type, and removed `bigint`, `Set`, and `Map` types from `AppElementData` to align with existing internal validation.

### 🔧 Changed

- `@canva/design`
  - Updated `fontWeight` to allow more values.
- `@canva/preview/design`
  - Updated `NativeTextElement` to support the `fontRef` property.
- Migration of SDKs to NPM
  - The following SDKs are now available as NPM packages:
    - [@canva/asset](https://www.npmjs.com/package/@canva/asset)
    - [@canva/design](https://www.npmjs.com/package/@canva/design)
    - [@canva/error](https://www.npmjs.com/package/@canva/error)
    - [@canva/platform](https://www.npmjs.com/package/@canva/platform)
    - [@canva/user](https://www.npmjs.com/package/@canva/user)
  - Dependencies in [package.json](./package.json) were changed to use the NPM registry accordingly.
- Updated node version in [.nvmrc](.nvmrc) to LTS version of [v20.10.0](https://nodejs.org/en/blog/release/v20.10.0)
  - Run the below command at the repo root to upgrade via [nvm](https://github.com/nvm-sh/nvm#intro)

    ```bash
    nvm install
    ```

### 🗑️ Removed

- [/sdk](/sdk)
  - Bundled source directories for the SDKs published to NPM have been removed.

## 2023-12-13

### 🧰 Added

- `@canva/app-ui-kit`
  - Upgraded `app-ui-kit` to version `3.1.0`. Please see the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/) for the list of new components added.
- `@canva/platform`
  - Added an example in [/examples/open_external_link](/examples/open_external_link)

### 🗑️ Removed

- `/storybook`
  - App UI Kit stories are now published on [canva.dev](https://www.canva.dev/docs/apps/app-ui-kit/storybook/) 🎉 therefore its source code is removed from the starter kit.

### ⛔️ Deprecated

- The following components in [/components](/components/) have been deprecated in favor of new ones from `app-ui-kit`:

  | Deprecated Component   | New Component          |
  | ---------------------- | ---------------------- |
  | `DraggableVideo`       | `VideoCard`            |
  | `DraggableText`        | `TypographyCard`       |
  | `DraggableImage`       | `ImageCard`            |
  | `DraggableEmbed`       | `EmbedCard`            |
  | `DraggableAudio`       | `AudioCard`            |
  | `AudioContextProvider` | `AudioContextProvider` |

  The drag and drop example apps have been updated to use the new components accordingly.

## 2023-12-12

### 🧰 Added

- `@canva/platform`
  - A new SDK which contains the [requestOpenExternalUrl](https://www.canva.dev/docs/apps/api/platform-request-open-external-url) and [getPlatformInfo](https://www.canva.dev/docs/apps/api/platform-get-platform-info/) methods.

### 🔧 Changed

- Updated `nodemon` to version `3.0.1`. [Changelog](https://github.com/remy/nodemon/releases).

## 2023-11-09

### 🔨 Breaking changes

- `@canva/preview/design`
  - Updated the `design.getDefaultPageDimensions` to return `Promise<undefined>` when in an unbounded document. [See the documentation](https://www.canva.dev/docs/apps/api/design-get-default-page-dimensions/).

### 🧰 Added

- `@canva/design`
  - Added `addPage` which was previously in preview mode. [See the documentation](https://www.canva.dev/docs/apps/api/design-add-page/).
    - Added a `title` option, which sets the title for the new page being added.
  - Added `getDefaultPageDimensions` which was previously in preview mode. [See the documentation](https://www.canva.dev/docs/apps/api/design-get-default-page-dimensions/).
- `@canva/preview`
  - Added a `background` option in the `design.addPage` API, which sets the background for the new page being added.
  - Added `design.setCurrentPageBackground`, which sets the background for the currently opened page.

### 🐞 Fixed

- Made `ColorSelector` component story stateful, such that the component is updated whenever the color changes

### 🔧 Changed

- Grouped stories in `/storybook/stories` by functionality

## 2023-11-02

### 🔨 Breaking changes

- Upgraded `app-ui-kit` to version `3.0.0`. Please see the `api-ui-kit` [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog) for the list of new components added, and any breaking changes
- Updated the `typescript` package to version 5.2.2. [See the release notes](https://devblogs.microsoft.com/typescript/announcing-typescript-5-2/).

### 🧰 Added

- `@canva/design`
  - Added `ui.startDrag`, which handles the `dragStart` event for drag-and-drop. [See the documentation](https://www.canva.dev/docs/apps/api/design-ui-start-drag/).
- Added `DraggableEmbed` component
- Added an example app `drag_and_drop_embed` demonstrating how to make embeds draggable

### 🔧 Changed

- Marked `ui.makeDraggable` as `@deprecated`.
- Formatted SDK `*.d.ts` files
- Minor TSDoc fixes and improvements
- Updated all references to legacy icons, with ones from the `app-ui-kit`
- Upgraded examples to use new `app-ui-kit` components where applicable
- Various changes and improvements in the `/storybook` folder, per the latest version of `app-ui-kit`
- Updated any references to old `app-ui-kit` color tokens according to the [changelog](https://www.canva.dev/docs/apps/app-ui-kit/changelog/#200-2023-09-14)

### 🗑️ Removed

- `assets/icons`
  - Removed all the icons from `assets/icons`, in favour of curated set of icons included in v3 of `@canva/app-ui-kit`
  - Removed custom webpack loader for these icons
- Removed `.thumbnailGrid` class from `styles/components.css`. Please use the `<Grid />` component from `app-ui-kit` instead

## 2023-10-18

### 🔨 Breaking changes

#### Authentication flow

- Updated the authentication flow for Canva Apps. This change impacts the app's backend, so there are no frontend changes required. To learn how to update the backend, see [the migration guide](https://www.canva.dev/docs/apps/authentication-migration-guide).
- Updated [the authentication example](https://github.com/canva-sdks/canva-apps-sdk-starter-kit/blob/main/examples/authentication/backend/server.ts) to demonstrate the new authentication flow.

### 🐞 Fixed

- Corrected CORS documentation in the authentication example as it incorrectly stated that the policy should be set to your backends domain rather than the domain of your app in Canva.

## 2023-09-18

### 🧰 Added

- Added an `open-in-new-tab` icon
- `@canva/preview`
  - Added `design.addPage`, which allows adding a page with pre-populated elements. See docs [here](https://www.canva.dev/docs/apps/api/design-add-page).
  - Added `design.getDefaultPageDimensions` which retrieves the default dimensions of a new page in the design. See docs [here](https://www.canva.dev/docs/apps/api/design-get-default-page-dimensions).

### 🐞 Fixed

- Fixed a number of occurrences where some icons had inconsistent dimensions and fill color.
- Fixed an issue where draggable images did not have the correct opacity.

## 2023-08-24

### 🧰 Added

- `@canva/asset`
  - Added support for Lottie in `upload`
  - Added support for WebP in `upload`

## 2023-08-17

### 🧰 Added

- `@canva/design`
  - Added a `title` property to the response payload of `requestExport`, which represents the title of a successful export.
  - Support shape element with image or video fill.
- `@canva/preview`
  - Added `ui.startDrag` method for drag and drop behaviour.
- Added `rotate` and `reload` icon. Shout out to [NoahDavey](https://github.com/canva-sdks/canva-apps-sdk-starter-kit/pull/6) for submitting a PR to add the rotate icon.

### 🐞 Fixed

- Fixed an issue where the `DraggableVideo` component would ignore onClick events.
- Community shout out:
  - [srelbo](https://github.com/canva-sdks/canva-apps-sdk-starter-kit/pull/4) submitted a fix to an issue with the video badge where text would not be vertically centered.

### 🔧 Changed

- Updated draggable example apps to include click to insert functionality by default.

## 2023-07-27

### 💥 Breaking changes

- `@canva/preview`
  - Data Provider SDK can now be found at `@canva/preview/data` instead of `@canva/preview/data-provider`
  - Renamed `DataProviderColumnType` to `DataColumnType`
  - Removed `getDataProvider` method in favour of importing its methods directly

### 🐞 Fixed

- Fixed type import bug causing import paths to end in "/index"
- Fixed missing `devServer.host` setting when running in non-HMR mode
- Fixed issue in Safari based browsers where example backends were unable to make fetch calls with https enabled

### 🔧 Changed

- NPM version and Node Engine versions are now enforced
- Reorganized the components folder for ease of readability
- Updated Data Provider examples in line with the SDK changes
- Updated code formatter command to check css files and check files in the `storybook` folder
- Updated `@canva/app-ui-kit` to `1.0.0`. There are no changes from `1.0.0-beta.2`.

## 2023-06-14

### 🐞 Fixed

- Replaced legacy CSS and TS tokens with App UI Kit counterparts

### 🗑️ Removed

- Removed unused legacy token files

## 2023-06-13

Initial public release
