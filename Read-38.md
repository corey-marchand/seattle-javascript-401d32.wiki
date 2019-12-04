## What is React Suspense?
* Suspense is a new React feature that was announced recently at the JSConf Conference in Iceland. It aims to help 
  with handling async operations respectively in regard to CPU power and data fetching.
* Suspense allows you to defer rendering part of your application tree until some condition is met (for example, 
  data from an endpoint or a resource is loaded).
* In this article, we’ll explore Suspense and see what potential impact this feature will have on the way React 
  apps are built.

## Basic Usage
* The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or 
  save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external 
  API.
* For instance, given the common example of a todo app, creating a new todo item normally involves first 
  dispatching an action to indicate that a todo item creation as started, then, if the todo item is successfully 
  created and returned by the external server, dispatching another action with the new todo item. In the case 
  where there’s an error and the todo fails to be saved on the server, an action with the error can be dispatched 
  instead.
* Let’s see how this would be done using Redux Thunk. In your container component, the action can be dispatched as 
  usual: