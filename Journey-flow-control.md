Each user [journey](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Creating-a-journey) is subject to strict flow control rules that determine how a user can move through the application.

The application has three components that govern flow control:

* Journey definition
* [Journey middleware](journey-middleware)
* State machine

## Journey middleware

A [series of middleware](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/routes/application/flow-control/middleware) is applied to each route registered for a journey. Every time a journey route is requested the request is piped through this middleware.

The application uses `POST -> REDIRECT -> GET` for handling requests to journey routes. The registered middleware is slightly different for `GET` and `POST` requests.

The journey middleware uses the [state machine](#state-machine), and data stored in the session and on the request, to determine the redirect.

There are two types of journey middleware:

### Constant middleware

This middleware is not configurable and always applied to every route.

### Optional middleware

This middleware is defined when a step is registered and enables unique behaviour for each step. This middleware is optional for each step. See [defining a step](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Defining-a-step) for more information.
