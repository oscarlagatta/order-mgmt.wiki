## Testing Overview
In this section we're going to talk about automated testing in general. There are three types of automated tests. Unit testing, which is what we're going to be dealing with, end-to-end testing, and integration or functional, testing. Unit testing and end-to-end testing are fairly well defined, integration or functional testing tends to be a little bit more of a vague concept that can mean one thing to one person and something different to somebody else. Let's take a look at each of these types of tests. First we have end-to-end testing. End-to-end testing is the kind of testing that is done against a live, running application. This means the full application with a live database, live server, live front-end. Then we write tests that exercise that live application. This is generally done through automating the browser. Tests are written to manipulate the browser in an automated way, to do things like click buttons, type values into forms, navigate around, and similar tasks. The benefit of end-to-end testing is you can validate that your application works as a whole. There are plenty of drawbacks to end-to-end testing, which have to do with speed and difficulty of writing tests, and generally end-to-end testing tends to be less reliable than other types of automated tests. 
Next we go to the other end of the spectrum, which is unit testing. 
Unit testing is done against a single unit of code. Notice how I put the word unit in quotes. That's because the word unit can mean different things to different people. Generally, the accepted unit of code is a single class. Although, in some cases, you may define a unit as more than a single class. 

Next we have everything in between, integration and functional testing. Integration and functional testing is defined as more than a unit, but less than the complete application. So it's at least two units working together; oftentimes, these types of tests are used to check that a certain part of the application works with another part of the application. 

What is an integration or functional test? It's somewhat of a vague concept that can mean a lot of things to a lot of different people. 

In Summary::::: 
Here we're looking at end-to-end tests. We've got our live application, which includes our front-end, our web server, and our database, all working together. With end-to-end tests we create tests that automate that front-end. We write tests that manipulate the browser and exercise our application to prove that it's working. 

With integrational and functional testing we've zoomed in. In this case we've gone into our front-end and now we're using two different pieces of our front-end that are related and work together, but not necessarily the same unit. In our case it's our user component and our user service. In an integration or functional test we might test that those two components work together correctly. 
To do that we write integration tests that use the user component, which also uses the live user service, and then we might check and see what kind of HTTP calls the user service is making or what values it returns back to the user component. 

Finally, we have unit testing. In this case we just take a single unit of code, again our user component, and we write tests against that one unit of code. Unit testing is usually the most talked about kind of testing, and generally, in development, we write more unit tests than we write of any other kind of test. Again, there can be a little bit or argument about what is a unit. For example, if we had a user helper class we might consider that and the user component to be a single unit of code and we might test those together. 

Although we are talking about unit testing, what we are going to cover will actually bleed a little bit into the integration or functional testing bin than we talked about previously. The reason for this is the nature of how Angular components work. 
Components in Angular have templates. So Angular has tooling that allows for a special kind of test, which they call an integration test. 
It uses the template and the component together to make sure that those two pieces are working correctly together. Now again, is this truly an integration test, or is it just another kind of unit test where we have two different pieces that are really just the same unit of code? That's up for you to decide, but the name of this type of testing is officially called integration tests. That is used by the Angular team itself. So we will be calling these integration tests, even though there is some debate as to whether or not this is traditional unit test.

## Mocking
One of the very important concepts in the unit testing is mocking. Mocking allows us to make sure that we are only testing a single unit of code at a time. For the most part, a class doesn't operate in isolation, most classes or components have dependencies. In this example a user component like this probably doesn't work by itself, it likely would use something like a user service, which is injected into the component. But when we write our unit tests we don't want to use the real user service, there are a lot of reasons for this. 
First, we're just trying to test the user component. It's a unit test. We don't want to test the user service as well, we'll write separate unit tests for that. Also, this user service might make HTTP calls, which we don't want in a unit test. So we need to draw a boundary around the unit that we're testing. 
Again, in this case, that's the user component. So we will do that with mocks. Instead of using the real user service we're going to provide a mock user service. 
WHAT IS A MOCK
A mock is a class that looks like the real class, but we can control what it does, what its methods return, and we can ask it questions about what methods were called during a test.
Although most people just use the generic term mock, there are actually several types of objects that do various things related to mocking. 

The simplest kind is a dummy: Dummies are just objects that fill a place. They generally don't do much interesting, they're just used in place of a real object, like if a method call requires a parameter that's an object, but it doesn't care what that object is then a dummy is the perfect thing for that. 

A stub is an object that has controllable behavior. If we call a certain method on a stub we can decide in our test what value that method call will return. 

A spy is an object that keeps track of which of its methods were called, and how many times they were called, and what parameters were used for each call. 

Most of the time, these are the types of objects that we use when we need a mock, and many times the boundaries between these three can be a little blurred. We might use objects that have the behavior of both stubs and spies for example. 

But there is one other type of object that we can use, a true mock. These are more complex objects that verify that they were used in exactly a specific way. For example, they can check that only a specific method was called, and that is was called only once, and it had some very specific parameters, and they're able to do this to themselves. They a bit more difficult to work with and are usually overkill for what most unit tests need, but we will see an example of a kind of true mock when we get into testing components that use HTTP.

## Unit Tests in Angular
Angular actually has several different kinds of unit tests, and it's important to know what each of them are and how they differ from each other. 

The basic unit test is an isolated test. This is what we think of when we think of a unit test. In an isolated test we simply exercise a single unit of code, either the class of a component, or the class of a service, or a pipe, we construct that class by hand, and we give it its construction parameters ourselves. An integration test is a bit more complex. In an Angular integration test we actually create a module in which we put just the code that we're going to test, generally just one component, but we actually test that in the context of an Angular module. This is used so that we can test the component with its template. There are two types of integration tests supported in Angular, 
shallow integration tests where we only test a single component, 
and deep integration tests, the difference being that many components actually have child components. Sometimes, we want to test both the parent component and the child component and how they work together. That is a deep integration test.

## Tools of Unit Testing with Angular

Let's go over the various tools that are used when unit testing Angular. The CLI sets up testing for you and it uses two different tools, Karma, which is the test runner, this is what actually executes our tests in a browser, and Jasmine. Jasmine is the tool we use to create mocks, and it's the tool that we use to make sure that the tests work the way that we want them to using expectations. There are quite a few other unit testing tools that are available for unit with Angular. 
That's really popular with other frameworks, but can be used with Angular. There's Mocha and Chai, those are replacements for Jasmine. They are somewhat popular and they're easy to drop in and replace Jasmine with. 
There's Sinon, which is a specialized mocking library. If we find that the mocking capabilities in Jasmine aren't good enough then we can use something like Sinon. 
There's TestDouble, which is a competitor to Sinon, that's gaining some popularity, but is still far less popular than Sinon. 

There's a tool called Wallaby, this is a paid tool that allows you to see the code coverage of your tests right in your IDE. It's very convenient and it's getting to be a popular tool. 

Cypress is traditionally considered to be an end-to-end testing tool, but they are developing capabilities to do more integration types of testing, so in the future we may see Cypress become more popular with Angular. 

Finally, there are tons of end-to-end testing tools, again, this is not about end-to-end tests, so we won't be dealing with them, but it is important to know that if you are going to write end-to-end tests with Angular you have a lot of choices.

