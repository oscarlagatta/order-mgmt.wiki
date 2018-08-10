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
So people say if I can't click the button I'll go and fix it why would I write a test for that? but if we have a change to work in a code base that has a front end where we can have a lot of front-end tests we get a chance to make a decision for ourselves as well because is arbitrary until then. But there's a few main reasons that people like to test:

* It guards against regression, e.g. we've written our code, then now we need to extend the code add a new feature, and what do you do with all the other stuff that it interacted with? DO YOU GO AND MANUALLY TEST ALL THAT AGAIN ? CROSS YOUR FINGERS ? So being able to know that our code base is being run every time we change something it can help with that regression a lot.
* Document Intent, writing tests that it documents our intent; if you can open an Angular component that describes part of a page and some of the UI and we can read the tests and we go OKAY "these are the things is meant to do", it's like documentation. There are then tests that this page should be able to do, to load a list of users and should be able to submit a form, and the form should not be valid in a certain state, and so forth...
* Reveals mistakes in de* sign and implementation, testing bad code is harder than testing good code. So it shines a harsh light on the way we're writing code and encourages us to write much more testable code, which ends up being more loosely coupled and much better design. 

### Testing Tools

Unit Test:
* Karma; comes from Google and basically runs your test.
* Jasmine; which is the testing framework. So Jasmine is the syntax we use to write our tests but there are also a bunch of helpers for spying and faking, etc...
* Angular, there's a log of Angular testing helpers like async and fakeAsync and others...
