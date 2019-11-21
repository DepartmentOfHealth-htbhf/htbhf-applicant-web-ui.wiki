## Environment variables

Before starting the application or running tests, ensure that the correct environment variables have been set. A list of required environment variables can be found in [`sample.env`](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/blob/master/sample.env).

To run the app locally, duplicate `sample.env` and rename to `.env`. [`dotenv`](https://www.npmjs.com/package/dotenv) will then use the `.env` file to set local environment variables. It is important that `.env` is never committed to the code repository as it may contain sensitive data.

## Installing dependencies

The application requires Node and NPM to be installed. To install the project dependencies run the following command from the project root:
```
npm install
```

## Installing Redis

The application uses Redis for session storage. To run the application locally a local instance of Redis is required to be running.

## Running the application

To start the application run the following command:
```
// Build the application
npm run build

// Start the application
npm start
```

Alternatively the application can be built and run using a single command that uses [`nodemon`](https://www.npmjs.com/package/nodemon) to watch for changes:
```
npm run start:dev
```