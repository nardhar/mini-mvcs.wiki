This framework was built following concepts like:

* MVC pattern
* MVC + Service Layer
* Functional programming
* Asynchronous programming

And its architecture is basically this:

```
              ┌────────────┐      ┌────────────┐      ┌─────────┐      ┌───────┐
 Request ───> │ Middleware │ ───> │ Controller │ ───> │ Service │ ───> │ Model │
              └────────────┘      └────────────┘      └─────────┘      └───────┘
```

This has (IMHO) really good advantages:

- The **Middleware** layer is responsible only for modifying or managing a group of controller actions.
- The **Controller** layer is responsible only for receiving the request and show the result of the operation.
- The **Model** layer is responsible for defining how is defined the data model.
- The **Service** layer holds all the functionality that compounds the core of the application otherwise known as the Business Layer, making it highly reusable for controllers and services themselves.
- And last, it helps my code to be really functional, short and simple.

Another consideration is to have the minimum dependencies required to run a common REST application and be as functional as it can (so I avoid async/await, but it can work with them).

If you think that your app does not need such complexity or maybe it would overload your application, then this mini-framework is not for you, but maybe you can get some good ideas from here.