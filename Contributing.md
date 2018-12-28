## Overview

This project is maintained as a [Lerna](https://lernajs.io/) monorepo and consists of the following packages, which are published on `npm`:

- [karma-typescript](https://github.com/monounity/karma-typescript/tree/master/packages/karma-typescript)
- [karma-typescript-angular2-transform](https://github.com/monounity/karma-typescript/tree/master/packages/karma-typescript-angular2-transform)
- [karma-typescript-cssmodules-transform](https://github.com/monounity/karma-typescript/tree/master/packages/karma-typescript-cssmodules-transform)
- [karma-typescript-es6-transform](https://github.com/monounity/karma-typescript/tree/master/packages/karma-typescript-es6-transform)
- [karma-typescript-postcss-transform](https://github.com/monounity/karma-typescript/tree/master/packages/karma-typescript-postcss-transform)

The source repository also contains [example projects](https://github.com/monounity/karma-typescript/tree/master/examples) and [integration test projects](https://github.com/monounity/karma-typescript/tree/master/tests) (not published on `npm`) and all of the integration projects and a couple of the example projects are run as a part of the build/test process on the CI servers.

## Installation

```bash
cd karma-typescript
npm run setup
```

## Developing

```bash
npm run ci
```

This will lint, build and run all tests.

## Code quality

To make sure the source code is consistently formatted and follows the same coding style everywhere, this project uses `tslint` which can be run on the command line or as a plugin in lots of editors. It also has an `autoFixOnSave` feature which fixes formatting errors and even syntax errors automatically when saving.

## Pull requests

### Development
Keep it small, try to only fix one issue or add one feature within the pull request.
If possible, document bugs with a unit test or an integration test that fails without the bug fix.

### Target branch
When creating the request, use the `master` branch as the target.

## Pushing to the repository
Before pushing, run:

```bash
npm run setup
npm run ci
```

to make sure that:
- The source code compiles without warnings or errors.
- The source code passes the linter.
- The unit tests pass.
- The example projects and integration test projects run the latest `karma-typescript` build
- The example projects pass
- The integration tests pass.

## Build servers
- The project has two build servers, [Travis CI](https://travis-ci.org/monounity/karma-typescript) (unix) and [AppVeyor](https://ci.appveyor.com/project/monounity/karma-typescript) (windows).
Both build servers will:
  - lint the source code
  - build the source code
  - run the unit tests
  - run the example projects and the integration test projects

The build servers run every time someone pushes to the repository and if anything breaks, the latest commit is flagged as broken with a red X.

A pull request that breaks the build won't get merged until it's been fixed.

Happy contributing :relaxed: :rocket: