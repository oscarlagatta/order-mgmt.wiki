The key building blocks of Angular.

1. The Planning of the Architecture like reorganising your folders, we have a method when tracking when data has been changed who's changed it and how's been changed and for small projects we can get away with this, but for large ones takes a little more planning, even if you are extremely agile there's still some planning we can do.
2. Organising Features and Modules, as we plan our application even if we don't know all the features upfront that we follow some guidance from the angular style guide
3. Structuring components, and this is all about when it comes to loading our components through a route for example; if it's just one component it's pretty straight forward but a lot of times you may have a container component that needs to communicate with children components or in this case we call it presentational components.  It's pretty easy outside of the box but it gets tricky the more nested the components gets.
4. Components communication, how we can talk when we are three levels deeper in the hierarchy and we need to talk all the way up to the NAVBAR, how would you do that? because this can be very tricky unless you know few techniques. 
5. State Management, do we need to jump to Redux or not ?
6. Interfaces or Classes ?

To start off, since this is an Architecture post so... KEEP IT SIMPLE. If you are new to this, keep it simple as possible do not over complicate.

PLANNING YOUR ARCHITECTURE

The developer is not always that excited, because it may involve meetings. But when it comes to organising the application we know that we have modules, Routes, Components and Data Binding (HTML template, Code), Directives/Components, Services and all that fun stuff, AND we are going to have OTHER MODULES. 
If we jump into this without thinking too much we will end up spending too much time refactoring. 
So we start taking the time to plan one single aspect of the application, so probably the best approach is to talk with the team and we go through these main items: 

1. App Overview
2. App Features
3. Domain Security
4. Business Rules (client side - server side)
5. Logging (from auditing to security to error logging)
6. Services/Communication (how we handle our data, our state management, services ...)
7. Data Models (are they going to be interfaces or classes)
8. Feature Components
9. Shared Functionality

We will end up doing a google document with a presentation with slides with each of the topics, to flush out the key features of the application.

Now let's assume we have already planned our application what are other things we need to keep in mind from the architectural stand point and one of the big ones is the FEATURES AND MODULES. If we do our application following the the Agile mode we may not know all the features up front we may know a high level but not every single thing during the single spring, so this is more about when you DO KNOW a given feature and we need to organise it follow some best practices and how we would like to structure our modules:
1. Avoid deeply nested folders
2. Flatten feature hierarchies, so when we start to create folders and nested folders when we start doing our imports we start struggling writing the paths for the dependencies, ../ and ../ and ../ and ../ to finally reach the component/directive/service etc. https://angular.io/guide/styleguide#flat
And the reason minimize the number or dots to an import, we can give to one person in the team that can just work in a folder that doesn't have to have a dependency on a parent folder and also it's tedious to get to things when all is too nested. So try to avoid NESTED FOLDERS 
3. When we work with out features we can't just put a service in a feature folder and call it a day and then call these services and components at the root component level; for small app it's okay, but for a bigger application we do not want our root module to know how to do everything, because if we have a larger team working in the project we want to divide up the features (Alam and Guillermo they may take feature 1, and Moshe and Oscar take feature 2) and we want them to be self responsible evertthing that feature needs is in that bucket and be self responsible including also the routes and any providers that are unique to that feature. Sometimes you are going to have service providers or stores that are application wide but you might have something specific to the feature so ...
4. Support lazy loading (https://angular.io/guide/styleguide#feature-modules) each feature should have its own module and assuming that feature has routing the we want a routing module as well; the benefit of every feature of having its own module and routing module, 1.- we are organising things nicely 2.- now we can independently have individual team members work on that feature and me as a team lead have the responsability to put all those module together and import them in the root module which I don't have to know how to load that module in the root module or I might do doing lazy loding.
e.g. Customer (Feature Routing Module / Feature Module), Orders (Feature Rouring Module / Feature Module) and as a team leader I might import those and eager load those feature, meaning that they both load half a download the script right when the application loads BUT by setting up these modules let's say we determine these features we don't need to load them up front and by doing that we are slowing down the loading time of the home page the WHY NOT LAZY LOAD THEM ? So we can lazy load on the background or lazy load on demand. But the point is if we don't plan every feature having its own module then we can't lazy load them we have to eager load them, import them which means all the scripts have to be downloaded right when the application loads. So we make a rule that EVERY FEATURE (and when we say feature we don't mean a small little thing, we mean a feature of the application, as long as it has that module then we can lazy load them now and it's much more powerful) And this is also in the style guide.
5. Core folder should contain singleton services shared throughout the application, If we do have a lot of applicaton services we can create a SERVICES folder under CORE folder, ROUTE GUARDS we can create GUARDS folder under CORE if they are reusable, recommendation says about 7 files in a folder then if more we should start doing sub folders.  (https://angular.io/guide/styleguide#core-feature-module) CORE/SERVICES, CORE/GUARDS etc. for everything that might be a singleton.
6. Shared folder should contain reusable components, pipes, directives that can be instantiated more than one time we put it in the shared folder, like a calendar, a map, a data grid, a pager, things that many components will use.  SHARED/COMPONENTS, SHARED/PIPES, SHARED/DIRECTIVES  (https://angular.io/guide/styleguide#shared-feature-module)
7. Services that are specific to a feature can go in the feature's folder 


STRUCTURING COMPONENTS

STURCTURING CONTAINER COMPONENTS 

1. Some scenarios can beneift from a container component with one or more presentation components; and is used when maybe the route loads the component and we don't that one component render everthing because there are several different parts to the screen so what we do is we create this container component and relies on presentation components *(child components) to do rendering. So the container component is responsible for retrieving whatever state this application needs. That means it knows how to talk to a service or using NGRX the presentation components don't need to know where the data is coming from or even how to get it. The container component will be responsible for getting the data and will pass the data down using using property binding, and if the presentational component needs to communicate back up uses an OUTPUT property. The way that this works is that the container is the one that manages the state and intercat with SERVICE/STORE and the presentational PRESENTS STATE IN THE UI. 

1. Pass state from container -> presentation using input properties
2. Communicate from presentation -> container using output properties
3. Set change detection strategy to OnPush in presentational components
4. Presentation component's UI won't change and ngOnChanges() won't fire unlesss input property reference changes. Consider cloning complex types. 

As a recommendation when you have a presentational component that's not suppose to be modifying the data in other words it always get the data through an input property and then if it needs to communicate with the parent it just raises an event or emits an event to the parent using an OUTPUT property. So one thing we can do is change in the presentational component decorator the change detection strategy to OnPush which means the screen is not going to update on the presentational component unless an event fires, the input property gets new data in. What it does it kind of makes it so that the developer don't accidentally modify data from the presentational component; we are relying a 100% on that parent to pass the data in and by doing this OnPush it will make sure if the INPUT property does change then the UI changes; but if we are manually doing something in the presentational component to change the data that it won't update the UI. It's not only a good safe card for developer for preventing of doing something that we shouldn't if working on the presentational but also is a good guide line in general if we have this container / presentation kind of architecture.   

THERE ARE A COUPLE OF ISSUES WITH THIS: with presentational components when they get data coming in, let's say it;s a string or an integer or a boolean this will always work, the parent can pass that in to an INPUT property and the presentational component gets updated because "strings" are immutable so every time we assing a new string to the parent it loads down to the presentational component then that's A CHANGE IN MEMORY LOCATION, THE REFERENCE TO THE MEMORY THEN it works. 
But we can have a scenario when we have a CUSTOMER object and something inside the customer object changes an all of the suddden changes in the presentational components are not changed, because THE REFERENCE TO THE OUTER SHELL OF THE CUSTOMER DIDN'T CHANGE; something inside change but not the outer reference, and what happen in that case is ngOnChanges() won't even fire. So if we are monitoring when that customer property changes then we will see that ngOnChanges won't be called.
Another example is an array, if we add a new item in the array in the parent component like we have a CUSTOMER ARRAY and then pass down to the presentational component, and nothing happens in the UI. That's is because the OUTER ARRAY REFERENCE DIDNT CHANGE, therefore ngOnChanges won't fire. 
The solution would be when we do pass types between container down to presentation, every time they change in the container we CLONE that we literally make a true copy of that because now we have a new reference in memory; kind of the immutable approach.


COMPONENT COMMUNICATION 

As the project grows bigger and bigger we run into challenges like the following: 
1. How do we communicate between components that don't know about each other ?
2. How do you know if a service changes or if a specific action fired ?

Let's say we have a App component that has a navBar component and that NavBar component probably through routing it loads the child feature module and component, and when something happens in that component we need to update the navBar, maybe show a message like a message area in the navBar to keep it updated; so how do we communicate between components that they don't know each other. 
Another example might be a dashboard which they normally have a bunch of widgets and you'll never know what the user added if it's personalizable one of those widgets; so what if one widget is a component and changes (maybe is a dropdown) which will trigger another widget that'll show a graph that actually change that graph data; how we would do that if they don't know each other.
One solutoin we already mentioned using INPUT/OUTPUT properties with a container component which adds a bit of complexity. 

Another issue is how do we know if a service changes how do we know if a customer was added what if another component that didn't trigger the add want's to be notified when that add occurs? 

There are few things we need to worry about architecturally; one way we can do this is using an EventBus like a mediator pattern, the child component doesn't know about the NAVBAR and the NAVBAR component doesn't know about the child component. 
We can use then an Event Bus and is a very loosely coupled communication type:

1. Event Bus - Loosely cuoupled option (mediator patter)
2. BehaviorSubject - Provide a way for components to subscribe to changes in a service (observer pattern)

Because with Angular we have Dependency Injection is easy to do this and using also RX/JS. The concept here is the child component can notify the EventBus that sone event just happened and the NavBar can subscribe and say "on this event" from the EventBus notify me; and ignore other events.


