# Code commenting

When talking about commenting it is helpful to split the discussion into two types of comments.

### XML Comments
The most useful thing about these is the automatic inclusion in intellisense for Visual Studio.

Comments written as XML documentation should be included on all parts of a project that are intended to be re-used.  

For anyone not familiar with them, they look like this your project:
``` csharp
/// <summary>
/// This method does something with the provided parameter
/// </summary>
/// <param name="parameter">The parameter to do something with</param>
private static void DoSomething(int parameter)
{
    //Do something with parameter here
}
```

These types of comments should focus on **WHAT** the code does, not why or how.

An example of where you should use these sorts of comments is in classes that are meant to be re-used throughout your application or any project where you're making a re-usable library that will be referenced by another project.

An example of where you should not use these comments is the Index method of a MVC controller.  Having an index method return a view named the same as the controller is idiomatic in .Net, adding comments to it is just unnecessary.


### Inline or block comments

These types of comments are added throughout your code to provide context.  It's the sort of thing that in college or university the tutors insisted was everywhere and might look something like this:
``` csharp
private static void DoSomething(int parameter)
{
    int a = 1; //set a to 1
    parameter += 1; //add 1 to the parameter
}
```

We generally do not want these sorts of inline comments as they should be unnecessary, instead you should write self-documenting code.

Inline comments can still be very useful though, as long as they are adding some genuine context that is important to the next developer.

For instance this would be a very helpful comment to explain an otherwise out of context piece of code:
``` csharp
private void CleanUp()
{
    //This folder path isn't anything to do with our application really,
    //it's another application that we invoke to do some work but there
    //is a bug in it that doesn't clean up temp files.  That application
    //is out of support though so we've just got it cleaning up here 
    //instead otherwise the server's disk will get full within a couple
    //of days
    string tempFolder = "C:\\MyTempFolder\\";

    foreach (var filePath in Directory.EnumerateFiles(tempFolder))
    {
        File.Delete(filePath);
    }
}
```

Inline comments should generally focus on **WHY** a piece of code is written rather than what or how.