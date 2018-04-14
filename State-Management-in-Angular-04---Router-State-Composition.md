# NGRX/Router Store

What allows us to do is bind the representation of the route and the router state to the actual NRGX/Store. This gives us much more power when it comes to composing selectors. For instance when we click in a particular Order we know we will have the order number in the URL (localhost:4200/orders/1) which correspond the id of this Order. 
What we'd like to do is to bind this router state (localhost:4200/orders/1) to our application state, so we can treat this as one source of truth (everything is a single source of truth) EVEN THE URL.
What can now do is to introduce NGRX/Router-Store and it will automatically bind the state to our Store for us.
We then create few selectors to allows us to select via our Store the current Order we are on a page.

1. In the Angular application if we go to the app folder we again setup up a store folder where we can manage things like reducers, actions and the effects, and we keep things consistent in both folders, app folder and documents folder. We have store folder in the app folder and store folder in the documents folder. We keep the patterns the same; WE KEEP THINGS PREDICTABLE.
2. We create a new folder (store); and then a new folder inside (store) called (reducers)
3. Inside the (reducers) folder we create an index.ts file.
4. One level up at the (store) folder we also create an index.ts file, and we export everything from the reducers file. (export * from './reducers')
5. We initialise our store module, creating a State interface with a property routerReducer
6. We need to import a package "import * as fromRouter from '@ngrx/router-store' package which give us the state representation. fromRouter.RouterReducerState. Which means we can actually export some new reducers creating a new object as follows.

`export const reducers = {
    routerReducer: fromRouter.routerReducer
}`

In summary the router-store package give us all of this for free. We just simply import it and bind it to our ROOT reducers; and called Root reducers because is going to live inside our app.module at the ROOT of our project, and includes a routerReducer.
7. We define how the router state is going to look like as follows;

`export interface RouterStateUrl {`

    url: string;

    queryParams: Params; // @angular/router

    params: Params;

`}`

8. The RouterReducerState accepts a generic type where we can use our router state, fromRouter.RouterReduerState<RouterStateUrl>, this is in fact typing saying the RouterReducer which is being given (fromRouter.routerReducer) is going to be conforming the interface RouterStateUrl, meaning we are only going to supply the (url, queryParams, and params).
9. We need also to type the reducers (type = establish what data type are explicitly), and these are ActionReducerMap, so we need to import { ActionReducerMap } from '@ngrx/store' so the reducers constant will be as follows now

`export const reducers: ActionReducerMap<State> = {
    routerReducer: fromRouter.routerReducer,
}`

ActionReducerMap<State>, State because is the state of our application, and the State Interface and the constant reducers are matching up, they work in tandem and we are safety checking that when we are adding the ActionReducerMap<State> as a type. 

10. Much like the other reducers we need to create a SELECTOR so we can ask for this particular piece of state, so this will allows us to add the following (export const getRouterState) to another selector inside our "**documents**" **folder**. We use the **CreateFeatureSelector** imported from '@ngrx/store'. We now can create our feature selector that we call this as a **function**, '_**routerReducer**_'

`export const getRouterState = createFeatureSelector('routerReducer');`

11. We can add more TypeScript to the previous line, createFeatureSelector accepts a generic type that will be **fromRouter.RouterReducerState** which accepts another generic type of in our case **RouterStateUrl**. This is making sure we type things correctly. We don't have to add this but we are making sure that we can only tell the createFeatureSelector that it can access some of these properties on the '**routerReducer**'.

12. We jump now to the app.module.ts to register this reducer by adding an import under the store and effects imports, `import { reducers } from './store'`. 

13. Once we imported the reducers we can go to the StoreModule.forRoot and add it to the reducers 

`StoreModule.forRoot( reducers ); `

14. How now we take the router state, the router-store package give us the capability to do this but we need to supply a function which we call a **CUSTOM SERIALIZER**. 



