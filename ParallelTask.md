###ParallelTask class
The `ParallelTask` class is a [Task](https://github.com/furmada/PythonOS/wiki/Task) that instantiates a parallel thread from the method specified. This is ideal for operations that require control over loop speed. However, it comes with the disadvantage of not supporting value returns and stop control. Use with caution.

`ParallelTask ( method, *additionalData )`

Object Variables

* Inherited
* `returnedData` Not supported, always `None`.
* `tuple additionalData` Passed to the method as args.

Methods

* Inherited
* `run ()` Runs the method specified and stores the result.
