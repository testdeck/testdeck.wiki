# Package Script Targets

## Root Package

### changelog

Runs `lerna-changelog`.

### build

Recursively runs the `build` target in all packages using `lerna`.

Use

```
npm run build -- --scope=<package>
```

to build specific package[s] only.

### clean

Recursively runs the `clean` target in all packages using `lerna`.

Use

```
npm run clean -- --scope=<package>
```

to clean specific package[s] only.

### clean-all

Recursively runs the `clean-all` target in all packages using `lerna`.

Do not scope this.

### postclean-all

Deletes `node_modules` from the root package.

### postinstall

Bootstraps `lerna` and all packages after that `npm install` was run.

### prelerna-publish

Runs `clean-all`, `install`, and `build` prior to `lerna-publish`.

### lerna-publish

Runs `lerna-publish`.

### lint

Recursively runs the `lint` target in all packages using `lerna`.

Use

```
npm run lint -- --scope=<package>
```

to lint specific package[s] only.

### lint-fix

Recursively runs the `lint-fix` target in all packages using `lerna`.

Use

```
npm run lint-fix -- --scope=<package>
```

to fix linter issues for specific package[s] only.

### test

Recursively runs the `test` target in all packages using `lerna`.

Use

```
npm run test -- --scope=<package>
```

to test specific package[s] only.

## @testdeck/core (packages/core)

### build

Runs `tsc`.

### clean

Deletes the `.nyc_output`, `coverage` and `dist` folders from the package.

### clean-all

Runs `clean` and also deletes `node_modules` from the package.

### lint

Runs `eslint`.

### lint-fix

Runs `eslint --fix`.

### test

## @testdeck/di-typedi (packages/di-typedi)

### build

Runs `tsc`.

### clean

Deletes the `.nyc_output`, `coverage` and `dist` folders from the package.

### clean-all

Runs `clean` and also deletes `node_modules` from the package.

### lint

Runs `eslint`.

### lint-fix

Runs `eslint --fix`.

### test

## @testdeck/jasmine (packages/jasmine)

### build

Runs `tsc`.

### clean

Deletes the `.nyc_output`, `coverage` and `dist` folders from the package.

### clean-all

Runs `clean` and also deletes `node_modules` from the package.

### lint

Runs `eslint`.

### lint-fix

Runs `eslint --fix`.

### test

### test:standard

### test:focus

### test:coverage

## @testdeck/jest (packages/jest)

### build

Runs `tsc`.

### clean

Deletes the `.nyc_output`, `coverage` and `dist` folders from the package.

### clean-all

Runs `clean` and also deletes `node_modules` from the package.

### lint

Runs `eslint`.

### lint-fix

Runs `eslint --fix`.

### pretest

### test

## @testdeck/mocha (packages/mocha)

### build

Runs `tsc`.

### clean

Deletes the `.nyc_output`, `coverage` and `dist` folders from the package.

### clean-all

Runs `clean` and also deletes `node_modules` from the package.

### lint

Runs `eslint`.

### lint-fix

Runs `eslint --fix`.

### pretest

### test

Runs `test:standard`, `test:focus` and `test:coverage`.

### test:standard

Runs `nyc mocha` for all tests in `test/`.

### test:focus

Runs `nyc mocha` for all tests in `test/focus` without cleaning the coverage data.

### test:coverage

Runs a `nyc report` coverage check.

## @testdeck/vitest (packages/vitest)

### build

Runs `tsc`.

### clean

Deletes the `.nyc_output`, `coverage` and `dist` folders from the package.

### clean-all

Runs `clean` and also deletes `node_modules` from the package.

### lint

Runs `eslint`.

### lint-fix

Runs `eslint --fix`.

### pretest

Runs `clean`, `lint` and `build` before `test`.

### test

Runs `vitest` with coverage check.
