###Controller class
The `Controller` class manages and runs instances of Thread and its subclasses including Task and ParallelTask. This class is automatically initialized and accessible via the `state` global.

`Controller ()`

Accessible via `state.getThreadController()`

Object Variables

* `list threads` The list of Threads that is serviced by the Controller.
* `dict dataRequests` Contains the current data requests. See `getRequestedData(...)` and `requestData(...)`.

Methods

* `requestData ( fromThread, default=None )` Files a data request for the specified thread.
* `getRequestedData ( fromThread )` Gets the returned data from a previous data request on a thread.
* `addThread ( thread )` Adds a thread to the Controller.
* `removeThread ( thread )` Removes a thread from the Controller. Prints an error if unsuccessful.
* `stopAllThreads ()` Calls `setStop` on all threads.
* `run ()` Runs all threads. Automatically removes all those that have stopped.