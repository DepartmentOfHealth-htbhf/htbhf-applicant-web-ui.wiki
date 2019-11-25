Flow based user journeys are defined in the [journey definitions file](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/blob/master/src/web/routes/application/journey-definitions.js). To register a journey, add a [journey object](#schema) to the exported array.

## Schema

Journeys are defined as javascript objects that implement the following schema: 

| Property | Type | Description |
| -------- | ---- | ----------- |
| `name` | string | The name of the journey. A unique identifier that is used internally by the application |
| `endpoint` | string | The endpoint on the claimant service that is used when a POST request is made at the end of the journey. Must start with `/` |
| `pathPrefix` _optional_ | string | A URL segment that will prefix all paths when the journey routes are registered. Must start with `/` |
| `steps` | [step](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Creating-a-step#schema)[] | an ordered array of step objects |