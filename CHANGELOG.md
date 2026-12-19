# Changelog

## 3.2.0 (2026-12-19)

- Add support for Rollup 5 (peer dependency is now `^1.0.0 || ^2.0.0 || ^3.0.0 || ^4.0.0 || ^5.0.0`).
- Remove all runtime dependencies (`q` and the `lodash.*` packages are no longer needed).
- Dependency upgrades.

## 3.1.0 (2023-10-15)

- Add support for Rollup 4.
- Dependency upgrades.

## 3.0.0 (2022-10-26)

- Add support for Rollup 3.
- **Breaking change:** drop support for Node < 14.
- Dependency upgrades.

## 2.1.0 (2022-10-26)

- Fix the Babel configuration used to build the published bundle, and export the plugin explicitly as the default export of the CommonJS bundle.
- Dependency upgrades.

## 2.0.1 (2020-03-22)

- Restore support for Rollup 1 (peer dependency is now `^1.0.0 || ^2.0.0`).
- Add an `engines` field to `package.json` (Node >= 10).

## 2.0.0 (2020-03-21)

- Add support for Rollup 2.
- **Breaking change:** drop support for Rollup 1 (restored in 2.0.1) and for Node < 10.

## 1.0.1 (2020-03-22)

- Add an `engines` field to `package.json` (Node >= 6).

## 1.0.0 (2020-03-21)

- **Breaking change:** require Rollup 1 (drop support for Rollup < 1).
- **Breaking change:** drop support for Node < 6.
- Remove unused runtime dependencies.

## 0.6.0 (2020-03-21)

- The published package is now a single bundle built with Rollup.
- Declare `rollup` as a peer dependency.
- Replace the full `lodash` dependency with individual `lodash.*` packages.
- Fix unit tests on Windows.
- Dependency upgrades.

## 0.5.0 (2017-10-11)

- Fix imports of a file inside a Bower package (e.g. `import 'underscore/dist/underscore.js'`).
- Dependency upgrades.

## 0.4.0 (2017-05-01)

- Add the `cwd` option, to set the directory where `bower.json` is located.
- Add the `offline` option, and fix offline mode (Bower runs offline by default).
- Resolve transitive dependencies (dependencies of your Bower dependencies).
- Replace `underscore` with `lodash`.
- Dependency upgrades.

## 0.3.0 (2017-03-02)

- Add the `module` option, to use the `module` entry of a package.
- Add the `jsnext` option, to use the `jsnext:main` entry of a package.
- Dependency upgrades.

## 0.2.0 (2016-08-29)

- List Bower dependencies only once, offline, instead of on every import.

## 0.1.1 (2016-06-07)

- Fix the release tasks (no change to the plugin).

## 0.1.0 (2016-06-07)

- Initial release: resolve imports against installed Bower components.
- Add the `skip` option, to ignore some dependencies.
- Add the `override` option, to override the path of a package's main file.
- Support packages whose `main` entry is an array.
