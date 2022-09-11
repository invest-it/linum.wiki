The core of the new navigations system is the MainRouterDelegate class.
It is instantiated once at the app's setup and then passed to the app's main router.

To be able to access the delegate, it is stored via the Get-Dependency management library.

## Usage
### Accessing the delegate-instance
To access the delegate further down the tree use `Get.find<MainRouterDelegate>()` or the function `getRouterDelegate()`.

### Define a new route
Routes used within the delegate must be part of the `MainRoute` enumeration in the `main_routes.dart` file.
A new route that was added to the enumeration has to be configured in the map `mainRoutes`.
This is done using a `RouteConfiguration` which takes in a path for the route and a builder.
The builder needs to return a MaterialPage.
For examples see the routes already configured in `main_routes.dart`.

### Pushing and popping routes
To push a route simply call `getRouterDelegate().pushRoute(route)`, where route is a value of the enum type `MainRoutes`.
A pushed route lands on top of the route-stack.

If you simply want to replace the top-most route of the stack with another route, 
call `getRouterDelegate().replaceRoute(route)`.

To remove a route from the route-stack, call `getRouterDelegate().popRoute()`

## Action Dialogs
Action Dialogs live in the root-router of the application.
To pop (dismiss) a dialog, you will need to use the old navigation method:
`Navigator.of(context, rootNavigator: true).pop()`