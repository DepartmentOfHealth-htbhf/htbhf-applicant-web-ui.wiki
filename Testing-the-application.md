* [Linting](#linting)
* [Unit tests](#unit-tests)

## Linting

The application uses Javascript Standard Style. Visit the project website [https://standardjs.com](https://standardjs.com) for more information and documentation. Plugins are available for various text editors.

## Unit tests

The application uses Tape for unit testing, visit [https://github.com/substack/tape](https://github.com/substack/tape) for documentation.

Unit tests can be started with the command `npm run test:unit`. The application will look for tests in these locations:

- `./src/config/**/*.test.js`
- `./src/web/**/*.test.js`

Files containing unit tests must use the naming convention `*.test.js`.