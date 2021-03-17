## Our approach to testing

As a rule we do not dogmatically subscribe to any particular testing methodology.  We try to take a sensible approach and automate the testing that makes sense.

**We do not seek 100% code coverage for unit tests**, as this leads to test bloat and an unmaintainable number of small tests.

In general when you're looking at implementing testing (anything other than manual tests) consider that it should be doing the following:

1. Tests should be adding value in terms of proving correctness of complex functions or helping developers to understand the code base and core functions (for example unit tests against core business logic)
2. Tests should be reducing the amount of time taken in development iterations (by finding bugs in advance, automating UI testing etc.)

If you are looking at a test that does not meet one of the above then consider removing it, and likewise if you see some code that could benefit from having tests consider adding them.

## Unit testing code

Developers should generally include some unit tests with their code.

For simple unit test projects we just use MSTest out of the box.

Tests should be grouped sensibly into classes.  E.g. if you were writing some code that handles 3 types of customer and each type of customer can do a few different things, you should probably have a test class per customer type and test methods per thing they can do.  There aren't hard and fast rules about this though, just be sensible and think of the next person coming along and whether it would make sense to them.

## Selenium testing functionality

All web applications should use SpecFlow and Selenium