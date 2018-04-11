**State Management**

**Application state:** What is application state. On the server we have some kind of state; a database but in the client eg. the browser we can have a big application with various types of state.

What can we consider state: 
- Server response data
- User information
- User input
- UI State
- Router/location state 

Server response data, we perform (get, post, put, delete) and loading some sort of collection and we might want to put this in our store. This in fact is what we call
state; the state typically lives inside the store and the store is a container that holds our state and actually have everything in a centralized location. 
We might also have user information; a name, an email address, any roles or access levels for a particular user.
We've also got User Input and this is when we deal with things like forms and we actually consider this application state. 
We also have UI state; for instance we may have a drop down; we may have a navigation or particular toggles that we can consider UI state rather than application state.
Maybe we'd like to put some UI state in our store so the different components can access or respond to things in the UI. 
We also have the URL by which you can consider the source of truth in our application so the Router and the location state is actually one of the most important things when thinking about state management.

**WE COMPOSE APPLICATION STATE IN OUR STORE.**

When we talk about our STORE you may have heard the workd "we use a store, we use a state" and might be confusing what's the difference between the two. 

The State is the representation of our application; this representation just lives inside of the STORE. 
The Store then allows us to access that application state, we can instruct the Store to update the State and we can read new values when we actually compose new application state. 

Now that we understood what the state is we want to consider using a state management library and this is when NGRX/store and NGRX/Effects come into play. 

**Few characteristics of the state management library**

- _Model our application state_; is up to us how we want to model data just like we would in the backend perhaps with NodeJs for example when using something like MongoDB or Firebase, is completely up to you how to manage a model of the application state.
When we thinking in terms of the client side we want to model our data in a way that is fast, is efficient and is easy to share that state should we need to and compose new state. 

- _Update application State_; state management library allows us to update the application state when something changes; could be from the get request perhaps from the server or a submit event that come backs from a form.

- _Read state values_; so when we have initial state; we might have state that updates continuously throughout the application and we want to be able to keep reading those new values and respond to them in our component. 

- _A state management library allows us to monitor/observe changes to state_

These is are the main characteristics. 