## Why are we using NGRX?

### How do we get here? to a place where we need extra state management in our front ends?

There are a couple of ways that we can manage state in an Angular applications. So if we think about state we talk about everything, so whether or not you decide menus open or close, whether or not we show two lists of (e.g.) companies on the same screen in sync, that's state. Whether or not the user is logged in or logged out, that's state. 
Managing state across a large front-end application implementing Angular can get quite tricky because we can have a lot of state to keep in sync and there are some patterns that are helping.

The first big pattern we see people following to manage state in Angular apps is to have a container component, presentation component relationship. 

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-pattern-01.png)

Imagine you have a component and you are injecting a Service A, and Service A had some user information in it and on the container component, (and it's a container component because it has an injected Service) but it doesn't really render the view per se, it's more like a smart component; it may have the CRUD operations, injected dependencies and do work, but really that's where its job ends and the job of displaying that information is the job of a presentational component. 
In Angular we will end up in this component tree, a component with nested components underneath it and nested components underneath those. So we end up in this position where we've got this container component and this presentational component and we can share data from the parent component (the container component) with the lower components in the tree with these things called inputs and outputs. So really their ways of inputting data like a list of companies and outputting messages like a "delete company message". 
These presentational components don't actually know how to do anything, they are what you'd call a dumb component; and there shouldn't be any logic in a presentational component because if we want to reuse it, then we want to try and keep them as simple as possible; otherwise we are going to have too much logic in there and the first time you want to use it somewhere else it won't fit the scenario anymore and you'll have the duplicate code. 

In any case this pattern is a best practice of doing it and we can still keep this pattern when we want to implement the NGRX library; is then when we will add another presentational component and then maybe another presentational component and we end up having to pass data down the component tree three levels and emit values up three levels or events three levels up, so the smart component or container component can do the work. And now we can see the second patter that people follow for state management. 

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-pattern-02.png)

Now as developers we start asking ourselves, two levels down it's fine, but three levels, is this correct ? Am I passing down dependencies and going down through the rabbit hole? Also we may discover again that there's another component down the component tree we weren't aware of. Do we add another component ? 

Then it comes the third pattern, sharing STATE through a service, so instead we select another container component and we put the Service A for the user information so we have that information and sharing it that way; and we make that other component a Container component, and rather than having to go UP and DOWN the component tree, we go out to the Service A and then Service A can share the information with these other components. 

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-pattern-03.png)

**But this is good for small apps where we don't have much state to manage, this actually is best practice and works!!**

Then things start to grow and we have another component.

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-pattern-04-00.png)

Imagine a menu bar and that menu bar needs to display the user is logged in or logged out and so forth. Things aren't too bad at this point, but then you add a couple of more services; but isn't that bad, is quite manageable and if we found ourselves in this position; this is not something necessarily where we go "this is bad", but we can be in a tough place where we don't know who's changing state because lots of people could change state at the same time and all these people can push back to the service and update that state, then we can get race conditions or just be able to track down "who got in first or who actually changed it".

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-pattern-04-01.png)

As developer on a team we will found ourselves trying to hunt down this pattern, and this is quite simple scenario; but if we time by 10 it can get quite complex.

> LET'S HAVE A STORE

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-pattern-05.png)

One of the big benefits here is to be able to have a single source of truth to manage all this state; LET'S HAVE A STORE. And we will see straightaway how we can simplify this, but just injecting one thing into all these components and this one thing has all the state for the application and it's the ONLY place where we update all that information as well.
This STORE is just a JavaScript Object and has all those values, like a singleton.

One of the benefits of this is, if we turn on change detection strategy onPush; and the container component can say "Hey Angular I now know you are following this pattern of only passing things through inputs and outputs through these presentational components; I now know if they've changed. So only check these presentational components if something went IN or OUT; which is a more efficient way of doing it. 

> Redux Workflow 

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-store-01.png)

> Redux Workflow & Effects

![](https://github.com/oscarlagatta/order-mgmt/blob/master/src/assets/img/ngrx-solving/state-management-effects-01.png)

