###Task class
The `Task` class is a subclass of [Thread](https://github.com/furmada/PythonOS/wiki/Thread) that only runs its method once, and supports getting the returned value. It does not support any event triggers such as `onStart`. After being added to a `Controller`, the Task will execute its method once, passing it the optional `additionalData` as arguments, and store the returned result. It will then deactivate itself.

`Task ( method, *additionalData )`

Object Variables

* Inherited
* `returnedData` The data returned from running the method. Default is `None`.
* `tuple additionalData` Passed to the method as args.

Methods

* Inherited
* `run ()` Runs the method specified and stores the result.
* `getReturn ()` Gets the data returned from running the method.
