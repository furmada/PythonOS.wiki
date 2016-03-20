###TimedTask class
The `TimedTask` class is a subclass of [Task](https://github.com/furmada/PythonOS/wiki/Task) that executes at a specific time. Like `Task`, it does not support event triggers. To run, the TimedTask must be added to a `Controller`. Once the specified time has passed, the specified method will execute (with additional data being passed as requested), and the TimedTask will terminate itself.

`TimedTask ( datetime executeOn, method, *additionalData )`

Object Variables
* Inherited
* `datetime.datetime executionTime` The time at which to execute the TimedTask. if the time has already occurred, the method will run immediately.

Methods
* Inherited
* `run ()` Calculates the time delta between the `executionTime` and the current time, and runs the method.