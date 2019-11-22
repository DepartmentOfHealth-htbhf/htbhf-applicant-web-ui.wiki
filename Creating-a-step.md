Flow based user journeys are composed of a number of **steps**. All steps are located in the [`steps` directory](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/routes/application/steps).

## Schema

Steps are implemented as javascript objects and registered as part of a journey. To create a step, export a javascript object from the `steps` directory that implements the following schema:

| Property  | Type             | Description                                                                     |
| --------- | ---------------- | ------------------------------------------------------------------------------- |
| path | string | path for the last segment of the URL (prefix with `/`) |
| template | string | name of the template to render the step |
| next | (req) => string | [optional] a function that takes an Express JS request object and returns the path for the next step in the journey |
| sanitize | (config, journey, step) => Express middleware | [optional] middleware for sanitizing the incoming request | 
| validate | (config, journey, step) => Express middleware | [optional] middleware for validating the incoming request |
| pageContent | ({ translate }) => {} | function that takes a translation function and returns an object containing. All properties in the object are exposed to the step template | 


