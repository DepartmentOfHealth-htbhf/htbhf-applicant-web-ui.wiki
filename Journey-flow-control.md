Each user [journey](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Creating-a-journey) is subject to strict flow control rules that determine how a user can move through the application.

The application has three components that govern flow control:

* [Journey definition](#journey-definition)
* [Journey middleware](journey-middleware)
* State machine

## Journey definition

[Registering a journey](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Creating-a-journey) defines a sequence of path that forms the basis of the journey's flow control. The order of steps defined on the journey dictates the order that a user must follow to progress through the application.

The flow control of each journey is independent of any other registered journey.

### Constant journey paths

Three routes are defined by default when a journey definition is registered:

* `/check-answers`
* `/terms-and-conditions`
* `/confirm`

These paths are also prefixed using the journey [`pathPrefix`](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Defining-a-journey#pathPrefix) property when a journey is registered.

## Journey middleware

A [series of middleware](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/tree/master/src/web/routes/application/flow-control/middleware) is applied to each route registered for a journey. Every time a journey route is requested the request is piped through this middleware.

The application uses `POST -> REDIRECT -> GET` for handling requests to journey routes. The registered middleware is slightly different for `GET` and `POST` requests.

The journey middleware uses the [state machine](#state-machine), and data stored in the session and on the request, to determine the redirect.

There are two types of journey middleware:

### Constant middleware

This middleware is not configurable and always applied to every route.

### Optional middleware

This middleware is defined when a step is registered and enables unique behaviour for each step. This middleware is optional for each step. See [defining a step](https://github.com/DepartmentOfHealth-htbhf/htbhf-applicant-web-ui/wiki/Defining-a-step) for more information.
