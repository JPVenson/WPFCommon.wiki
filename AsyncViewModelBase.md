# MVVM the Async way
## Concept

The AsyncViewModelBase builds upon the VMB and extends its with several methods to start actions as new Tasks. The AVMB contains also a list of all currently running tasks "Tasks" and a property that indicates if any task is currently running IsWorking and IsNotWorking. It allows to start an Task by simply calling "SimpleWork" or if its an async/await operation "SimpleWorkAsync". With that it is super easy to separate long running tasks from a ViewModel action (such as an execution from an UICommand) and avoid the blocking of the whole application while updating the UI with the IsWorking property of the changes.

## Exception Handling
All exceptions that are thrown in any of the Tasks created by AVMB should be handled with the OnTaskException method. Otherwise if not handled, they will be bubbled into the callers Thread and will be rethrown there!

## Awaiting Tasks
You can also schedule multiple tasks and await them by using the BeginScope method. This method returns an AwaitMultiple object that gathers all Tasks running until it is disposed. You can call GetAwaiter to await all currently running tasks.