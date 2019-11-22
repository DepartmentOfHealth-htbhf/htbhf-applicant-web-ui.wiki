Flow based user journeys are composed of a number of **steps**. All steps are located in the [`steps` directory](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/routes/application/steps).

## Schema

Steps are implemented as javascript objects and registered as part of a journey. To create a step, export a javascript object from the `steps` directory that implements the following schema:

| Property  | Type    | Description                                                      |
| --------- | ------- | ---------------------------------------------------------------- |
| path      | string  | path for the last segment of the URL (prefix with `/`            |
| template  | string  | name of a template in the views directory for rendering the step |


