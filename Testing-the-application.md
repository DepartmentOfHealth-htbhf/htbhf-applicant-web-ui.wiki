* [Linting](#linting)
* [Unit tests](#unit-tests)
* [Acceptance and compatibility tests](#acceptance-and-compatibility-tests)
* [Performance tests](#performance-tests)

## Linting

The application uses Javascript Standard Style. Visit the project website [https://standardjs.com](https://standardjs.com) for more information and documentation. Plugins are available for various text editors.

## Unit tests

The application uses (Tape)[https://github.com/substack/tape], (Sinon)[https://sinonjs.org/] and (Proxyquire)[https://github.com/thlorenz/proxyquire] for unit testing.

Unit tests are located adjacent to the code that they are testing. All unit tests can be started by running the command:
```
npm run test:unit
```
The application will look for tests in these locations:

- `./src/config/**/*.test.js`
- `./src/web/**/*.test.js`

Files containing unit tests must use the naming convention `*.test.js`.

## Acceptance and compatibility tests

Acceptance & compatibility tests are provided by a separate repository [`htbhf-acceptance-tests`](https://github.com/DepartmentOfHealth-htbhf/htbhf-acceptance-tests). The tests consume `features.json` to enable feature toggling. 

### Setting the acceptance tests version number

The application can be configured to run a certain version of `htbhf-acceptance-tests` by setting a version number in [`test_versions.properties`](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/blob/master/test_versions.properties).

### Running acceptance tests locally

To run a local version of local `htbhf-acceptance-tests`, create a `local_acceptance_tests.properties` file at the root level of the application and specify the version of chromedriver and the location of `htbhf-acceptance-tests`:
```
// local_acceptance_tests.properties

CHROMEDRIVER_VERSION=76.0.3809.68
# if you're not using chromedriver_linux64, also specify CHROMEDRIVER_URL:
CHROMEDRIVER_URL=https://chromedriver.storage.googleapis.com/76.0.3809.68/chromedriver_linux64.zip
# if you want to use a local copy of the acceptance tests:
USE_LOCAL_ACCEPTANCE_TESTS=true
ACCEPTANCE_TESTS_DIR=../htbhf-acceptance-tests
```

## Performance tests

Performance tests are provided by a separate repository [`htbhf-performance-tests`](https://github.com/DepartmentOfHealth-htbhf/htbhf-performance-tests). The tests consume `features.json` to enable feature toggling.

### Setting the performance tests version number

The application can be configured to run a certain version of `htbhf-performance-tests` by setting a version number in [`test_versions.properties`](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/blob/master/test_versions.properties).