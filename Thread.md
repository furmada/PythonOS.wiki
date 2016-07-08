### Thread class

The `Thread` class is used to create new Thread objects that can be run by a `Controller`. 
When the Thread is added to a Controller, it will trigger the Thread's `run` method repeatedly, running the specified method. The optional event triggers will be activated if the thread's state is changed.

`Thread ( method, **data )`

Data

* `onStart = ( <method> or None )`
* `onStop = ( <method> or None )`
* `onPause = ( <method> or None )`
* `onResume = ( <method> or None )`
* `onCustom = ( <method> or None )`

Object Variables

* `dict eventBindings` Event bindings from `**data` are stored here.
* `bool pause` Indicates the pause state.
* `bool stop` Indicates the stop state.
* `bool firstRun` Indicates whether the thread's method is yet to be run.
* `method` The method to run repeatedly.

Methods

* `Thread.__defaultEvtMethod ( *args )`
* `execEvent ( evtKey, *params )` Execute the method stored under `evtKey` with the specified args.
* `setPause ( state="toggle" )` Sets the pause state. Acts as a switch by default.
* `setStop ()` Stops the thread.
* `run ()` Runs the method specified.
