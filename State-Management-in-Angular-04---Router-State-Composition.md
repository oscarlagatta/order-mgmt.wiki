# NGRX/Router Store

What allows us to do is bind the representation of the route and the router state to the actual NRGX/Store. This give us much more power when it comes to composing selectors. For instance when we click in a particular Order we know we will have the order number in the URL (localhost:4200/orders/1) which correspond the id of this Order. 
What we'd like to do is to bind this router state (localhost:4200/orders/1) to our application state, so we can treat this as one source of truth (everything is a single source of truth) EVEN THE URL.
What can now do is to introduce NGRX/Router-Store and it will automatically bind the state to our Store for us.
We then create few selectors to allows us to select via our Store the current Order we are on a page.

