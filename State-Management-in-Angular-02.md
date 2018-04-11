**Three Principles of Redux;** it's necessary to understand before we actually move into something like NGRX/Store and the ideas behind it. 

So we call the three principles of Redux;

**- Single Source of truth**

**- State is readonly**

**- Pure functions update the State**

_Single source of truth;_ the idea behind this is that we have one state tree inside our store. We don't have multiple areas where State is actually located; for instance you may have created some kind of service that also access some kind of data layer which holds some kind of application state and we end up injecting the service across multiple components to access the same state. 
The idea behind of using the store is the state for the entire application can live in a single place; the benefit of using the Store or single source of truth is that is PREDICTABLE, a predictable state container and is easy to maintain. And the way that NGRX/Store is written is using TypeScript which makes the way we can use and maintain the Store much easier than having different types of state distributed accross multiple MODULES and potentially multiple services.
Another key benefit is when it comes to Universal Applications that are called SSR which stands for SERVER SIDE RENDERING. On the server we can create this initial state object of the Store and we can actually pass the representation of the state tree down from the server on the initial load. 
Which means we don't have to run our application and perhaps make multiple HTTP requests as we can populate the store; which is just a single object; on the Server so the whole reflection of the current view for example will be fully ready on the client.
We cam also make using of testing and debugging there are great developing tools such as time travel debugging which we will see as we explore the NGRX tooling.

The second principle of Redux is that _state is Read Only_; the fact that our state is readonly means that we can ONLY access our state; we are not allowed to mutate it; we are not allowed to access a property and overwrite a property. So the idea that the state is readonly we just derive properties from the state. E.G. you can imagine we have a giant state tree that represents our application and let's assume for example we have a "list of TODO items"; this list of TODOS may live somewhere down nested inside our application state and we want to derive properties from that state and ship them off to a component where they can for example render that list of todos. 

What happens when we want to change the state is that we actually DISPATCH an action; and all this is a simple function where we instruct the store to call the function and then in turn update the state based on the code we've provided. 
The way we update the state is we use an immutable update pattern, you may have seen this using an array.map() which is a good example of an immutable operation because it will actually return a new array instead of mutating an existing array.

_Pure Functions Update the State_; this is really key because a pure function is easy to test, it has an input and given the same input it will always return the same output. You can think of this in a very simple way; something like a function that adds two numbers together; we may have a function call SUM that accepts two parameters (A, B) and it just return A+B. This is a very simplistic example of what a pure function does; it doesn't mutate properties or access properties outside of the given function. 

A pure function in this sense is called a REDUCER which allows us to essentially respond to different actions; now let's just assume we have our TODOS list and we want to add a new TODO. We might actually dispatch an ACTION that says ADD TODO. The PURE function will actually respond to an ACTION'S type. 
In this example the pure function may have logic inside that deals with adding a TODO in an IMMUTABLE WAY. 
A typcial example of how the REDUCER may respond is that it may take the existing state of the TODO Array; and let's say we want to add a new one to it. The easiest way to do it would be to create a new array and add all TODOS in and we can simply add the NEW TODO at the end or beginnig of the array.
THIS IS THE POINT WHEN THE REDUCER RETURNS THE NEW STATE. After we've done the manipulation of our data structure using an immutable update pattern we can say the REDUCER can finally return the NEW STATE. At which point the state is rebound to the Store and any component that are subscribed to it will be notified right away with the new data.