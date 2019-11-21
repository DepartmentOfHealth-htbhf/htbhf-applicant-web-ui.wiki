## Environment variables

Before starting the application or running tests, ensure that the correct environment variables have been set. A list of required environment variables can be found in [the sample environment variables file](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/blob/master/sample.env).

To run the app locally, duplicate `sample.env` and rename to `.env`. [`dotenv`](https://www.npmjs.com/package/dotenv) will then use the `.env` file to set local environment variables. It is important that `.env` is never committed to the code repository as it may contain sensitive data.