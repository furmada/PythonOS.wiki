###StagedTask class
The `StagedTask` class serves to create a [Task](https://github.com/furmada/PythonOS/wiki/Task) that can be split up into several small operations, such as a file copy or a large download. After being added to a Controller, its method will be called repeatedly with the current iteration number as an argument.

`StagedTask ( method, maxStage=10 )`

Arguments

* `method` The method to call repeatedly.
* `int maxStage=10` The number of iterations.

Object Variables

* Inherited
* `int stage` The current iteration. Starts at 1, goes up to and including `maxStage`
* `int maxStage` The number if iterations.

Methods

* Inherited
* `run ()` Runs the method specified with the current iteration as an argument.