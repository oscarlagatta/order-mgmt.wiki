# Angular Testing

## Agenda

* Why and what you could test
* Angular testing tools
* How to write unit tests
* Mocking Angular dependencies
* How to configure TestBed
* Async and FakeAsync Angular helpers
* Writing End to End Tests

* Why and what you could test
In reality I believe that probably be less a third of the teams that I get to work which actually are writing tests. But the truth is I've seen more people testing the backend for sure because I think they go, well, it's my business logic and I need to add Payment X and Y together. 
So people say if I can't click the button I'll go and fix it why would I write a test for that? but if we have a chance to work in a code base that has a front end where we can have a lot of front-end tests we get a chance to make a decision for ourselves as well because is arbitrary until then. But there's a few main reasons that people like to test:

* It guards against regression, e.g. we've written our code, then now we need to extend the code add a new feature, and what do you do with all the other stuff that it interacted with? DO YOU GO AND MANUALLY TEST ALL THAT AGAIN ? CROSS YOUR FINGERS ? So being able to know that our code base is being run every time we change something it can help with that regression a lot.
* Document Intent, writing tests that it documents our intent; if you can open an Angular component that describes part of a page and some of the UI and we can read the tests and we go OKAY "these are the things is meant to do", it's like documentation. There are then tests that this page should be able to do, to load a list of users and should be able to submit a form, and the form should not be valid in a certain state, and so forth...
* Reveals mistakes in de* sign and implementation, testing bad code is harder than testing good code. So it shines a harsh light on the way we're writing code and encourages us to write much more testable code, which ends up being more loosely coupled and much better design. 

### Testing Tools

### Unit Test:
* Karma; comes from Google and basically runs your test.
* Jasmine; which is the testing framework. So Jasmine is the syntax we use to write our tests but there are also a bunch of helpers for spying and faking, etc...
* Angular, there's a lot of Angular testing helpers like async and fakeAsync and others...

One of the choices and I struggle with this a little bit myself is that there's another testing tool. So these testing tools come out of the box with the Angular CLI, and it's what almost most of the teams I see are using, but if you are on the other side of the fence and you're doing React, then there's another testing tool from **Facebook** called **Jest**.

* Jest is a little bit more faster and something called snapshot tests where we can take a snapshot of the HTML and just assert against that. e.g. we do the test SETUP and execute the test, we expect the HTML to look as what is expected (like pixel by pixel in the HTML), and that's what we get, and if it changes the the test fails.

### End to End test:
* Protractor; is an angular tool that sits on top of Selenium web driver, very similar to Selenium expect that Protractor allows us to get some hooks into Angular where we can wait for Angular to be ready or select an element via a directive, an Angular Directive, navigate with Angular and so forth, etc.. 
* Jasmine, Protractor uses Jasmine as the syntax and the language that we write so it feels comfortable across the two types of tests.

The ANGULAR CLI is also a testing tool in my mind because one of the hard bit of testing is setting up all of our frameworks to pick up all our test files because we actually need to build the Angular application and the pass it off to Karma and run and pick up all our test and run them. 
All of this is done out of the box when we use the angular CLI and runs our test with no much work so great for learning and saves us a lot of time.

* Wallaby and there's another called Quokka. Wallaby is paid but if we are writing tests more frequently than every month or the team's is doing a lot of testing (gives live feedback right inside of the IDE, rather than being in the console we can console.log in the screen and it superimposes it over the screen). DO WE NEED IT, well now probably no, it's perfectly fine to run Karma and Jasmine just straight into the terminal of our machines. Having said that Wallaby won't run in continuous integration is just for the developer to write the tests.

## Types of tests in Angular

* Isolated tests, no HTML template where we are testing a component class or a service's class with no HTML; we've got methods and properties and we want to test those.
* Shallow tests, HTML template but no child components; which means testing the HTML template and the component because they live together each component and template are married but we are not testing the child components that are inside the component. AND WE MOSTLY WANT TESTS LIKE THIS because we don't want to cross across concerns we want to test this one component.
* Integrated tests, multiple components we could potentially pass our test the whole Angular app and say test against it, but we tend to write lots of small unit tests, and when we get to that point we write an END TO END test.

 






