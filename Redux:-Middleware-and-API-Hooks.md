**Middleware** provides a third-party extension point between dispatching an action, and the moment it reaches the reducer. People use Redux middleware for logging, crash reporting, talking to an asynchronous API, routing, and more. Middleware in Redux is, at its base, any function that you want to call whenever you dispatch an action. 

One of the benefits of Redux is that it makes state changes predictable and transparent. Every time an action is dispatched, the new state is computed and saved. The state cannot change by itself, it can only change as a consequence of a specific action.

**API Hooks**
As with connect(), you should start by wrapping your entire application in a <Provider> component to make the store available throughout the component tree. From there, you may import any of the listed React Redux hooks APIs and use them within your function components
