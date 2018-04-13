Now we've seen the core principles of redux, we are going to dive into the core concepts.

Redux core concepts:

Single state tree
Actions
Reducers
Store
One-way dataflow

Single State Tree:
is just one big plain JavaScript object, isn't a mystical thing that we need be too concern about; the idea is everything is kept as one big object and is composed by Reducers. 
Let's assume that we have some sort of data structure and when we want to run an initial state full of that data structure or we want to update part of our data structure we can then do this via our reducers. 
We have the state tree; we have the reducers and the only way to update the state tree is via a Reducer.  
But let's hava a look in plain JavaScript what this state tree might look like. As a real basic example 

const state = {

  todos: []

};

We can do const state equal to a new object which has a new property called "todos" which is just an empty array, this is an easy example because is just one property which holds an array. 
Now you can imagine the application that you build day by day have a more complex data strcuture than an array. However the idea is that we just have all of the properties that we want to contain our data structure on this ONE STATE OBJECT.

How the process of Redux works? 

We've got just the state with the "todo" property and it holds an empty array so that we can keep hold of that knowledge to know that any collection and data strcutures all live in this single state tree.

Actions: 
Let's assume we want to add a "todo" item to our state object we need to go ahead and dispatch an action; so this is where perhaps the component will indicate to the store; "OKAY WE HAVE A NEW TODO WE NEED TO GO AND ADD THIS TO OUR STATE OBJECT"

The Action has two properties 
- type: string, describes the event that is happening; this could be "ADD_TODO" 
- payload: the only one that is required when dispatching an action is the type property; we always need the type and the payload is OPTIONAL. 
There may be some cases when we don't need a payload; that's why is considered optional. So if you think for an initial payload we might have "LOAD_TODOS" action and we don't need to pass a payload is just going off to our backend make a request and bring back the actual data. 
If we want to add a TODO we need to attach some properties to the payload, we need to attache the New TODO objet that we want to actually add. 
The idea is that we dispatch an action and this action is handled by the Store and pass down into our Reducer. As you remember the Reducer is just a pure function which accepts the STATE, and also accepts the ACTIONS.

This is what an Action may look like:

`const action = {`

    `type: 'ADD_TODO',`

    `payload: {`

      `label: 'contribute with the Order project',`
      `complete: false`

    `}`

`}`

We have const action equal to a new Object, we have a type that says ADD_TODO; and it's describing what is about to happen in our application; we want to add a TODO.
We've also attached the payload property and we have an object with a label and the complete property; and this is essentially a representation of the New TODO Object we want to add in our STATE Array. 
When it comes to the type we should always keep these different because we don't want to interfere with other actions that meybe dispatched and with the payload we can compose we can send the data the way you want as the payload; so this is completely up to you, the payload can be string, can be an object; could be an array, can be anything that you'd like. 

Reducers:
We know already that a reducer is a pure function and we talked about adding two numbers together; where we add A + B and we return A + B. Ant that's a pure function that adds two numbers. 
The Reducer is same as this idea but allows to test it easier and also allows us to have one representation of STATE at a particular point in time. 

The Flow that happens when we have a reducer is as follows:

When we dispatch an action the STORE passes that action into our reducer; we are given the dispatched action and inside the reducer we can responde to the "action.type" like in the previous example "ADD_TODO". Essentially we want to detect what type of action in our function at which point we have access to the "action.payload"; we then compose the new state and we RETURN that new STATE.

Here we've got an actual reducer:

`function reducer(state, action) {`
  `switch(action.type) {`
    `case 'ADD_TODO': {`
      `const todo = action.payload;`
      `const todos = { ...state.todos, todo};`
      `return { todos };`
    `}`
  `}`
  `return state;`
`}`

The Store invokes this reducer and says "here is the current state" and here is the action that you just dispatched; then we have the "switch" statement with few cases inside and we can respond to the action.type. So in this case 'ADD_TODO'; we want to create a new variable called "todo", and we bind that as a result of the action.payload; you can then start to build a picture of how we are passing data from the "action" through to the "reducer"; the action contains the type it contains the payload and we simply access its properties which are given to us by the actual reducer function; then we can compose a new state and return it. 
We can see also that we've got const todos = {...state.todos, todo } "new array" which merges in the state (...state.todos) actually merges in all the current TODOS into this new array and we simply comma separated and add a new TODO at the end of the array. This in fact with the completel empty array merge nothing in and just have one TODO in our final "const todos".
The interesting piece is the RETURN block we actually need to RETURN in every case to make sure we are returning that NEW STATE.  
When we have returned Object todos "{ todos }" is actually returning the property with the value of const todos "const todos = { ...state.todos, todo};"; essentially an object, we have a "todo" property with an array of items.
This returned object is a representation of the NEW STATE, the new state is then returned to the Store and bound to our single source of truth which is our gigantic State Object.

We can also see that we have the final "return state;"  and this is in the case we don't have any action.type which actually match; we don't want to cause any errors we just return the state if nothing has actually happened.
This also applies to setup some initial state and will make sense as we read the code written for the documets module. Is important to remember to always return the STATE so we can setup an initial state as well as returned if no action.type is matched in our switch statement.

This is basically the process and when it finilises we found ourselves with a NEW STATE OBJECT that looks little bit like this 

`const state = {`
  `todos: [`
    `{ label: 'contribute with the Order project', complete: false}`
  `]`
`};`

This time we have now a label and a complete with the new todo we just added to our state.


What is the STORE

The Store is a state container, in Angular our components interact with the Store; they can inject the Store; subscribe to pieces of the State for example we might have a TODO LIST component and we are only interested in the array of TODOS. Whereas in our data structure we might have 10 of hundreds of other properties nested somewhere in our data structure; a component can then dispatch an action to the Store; for instance we might have an ADD_TODO form and when we get our result back from our Form we can say that we want to dispatch this particular action and here is the new TODO. 
And the process we walked through is exactly what happened the Store then passes the "previous" State and the Action into the Reducer; invokes the function. The Reducer composes the new state and the Store is updated as a result of that. 
After the Store has been updated our components in some way subscribe to those slices of data or the whole state object if we want; so any time the Store is updated we are immediately notified when we are asking to be notified. 