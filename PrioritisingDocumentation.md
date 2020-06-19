# Prioritising your documentation

If you came to this page expecting it to say "you should make documentation a priority" the message is a bit more nuanced than that.

We recognise that there is often pressure on a project and you may have to make compromises.  One of the areas often compromised whether we want it to be or not is documentation.

Therefore there are some general guides about what to prioritise when doing documentation.

The most important thing to document is basic information for someone else to work on it (location of code base, servers in the stack, database names etc.).

After that your focus should be on documenting things in the order of:

1. **WHY** - Aim for the next developer understanding why the approach was taken, what the business problem was, what the point of the solution is meant to be etc.

2. **WHAT** - Explain what you have made and what it does so that the next developer can get a head start on knowing what to expect looking at the code.

3. **HOW** - Leave documentation covering the specifics of how things were done in detail.  Generally this isn't necessary for anything other than the most complex of code solutions as other developers will be able to easily figure it out if you've structured your code well.

It is most useful to know the underlying reasoning for something rather than how it was implemented.  The next developer can figure out how it was done by reading your code, but they cannot understand why a feature was included without that context.