# Package Script Targets

## Root Package

### `changelog`

Runs `lerna-changelog`.

### `build`

Recursively runs the `build` target in all packages.

### `clean`

Recursively runs the `clean` target in all packages.

### `clean-all`

Recursively runs the `clean-all` target in all packages.

### `postclean-all`

Deletes `node_modules` from the root package.

### `postinstall`

Bootstraps `lerna` and all packages.

### `prelerna-publish`

Runs `clean-all`, `install`, and `build` prior to `lerna-publish`.

### `lerna-publish`

### `lint`

Recursively runs the `lint` target in all packages.

### `lint-fix`

Recursively runs the `lint-fix` target in all packages.

### `test`

Recursively runs the `test` target in all packages.

## core

### `build`

### `clean`

### `clean-all`

### `lint`

### `lint-fix`

### `test`

## di-typedi

### `build`

### `clean`

### `clean-all`

### `lint`

### `lint-fix`

### `test`

## jasmine

### `build`

### `clean`

### `clean-all`

### `lint`

### `lint-fix`

### `test`

### `test:standard`

### `test:focus`

### `test:coverage`

## jest

### `build`

### `clean`

### `clean-all`

### `lint`

### `lint-fix`

### `pretest`

### `test`

## mocha

### `build`

### `clean`

### `clean-all`

### `lint`

### `lint-fix`

### `pretest`

### `test`

### `test:standard`

### `test:focus`

### `test:coverage`

## vitest

### `build`

### `clean`

### `clean-all`

### `lint`

### `lint-fix`

### `pretest`

### `test`
