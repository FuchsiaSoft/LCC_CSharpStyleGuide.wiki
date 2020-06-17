# Our approach to testing

## Overarching principles

As a rule we do not dogmatically subscribe to any particular testing methodology.

We do not seek 100% code coverage for unit tests, as this leads to test bloat and an unmaintainable number of small tests.

In general when you're looking at implementing testing (anything other than manual tests) consider that it should be doing the following:

1. Tests should be adding value in terms of helping to understand the code base and core functions
2. Tests should be reducing the amount of time taken in development iterations (by finding bugs in advance, automating UI testing etc.)

If you are looking at a test that does not meet one of the above then consider removing it.
