### State class

The `State` class is one of the core components of Python OS. It links together all of the various parts of the UI and system and makes it accessible via the `state` global variable. Using this variable, an application can access any of the parts of the system, including the thread controller, notification queue, application list, color palette, and more.

It is initialized automatically by the system. You should never start a new State.

The `state` variable is passed to your application's `onStart` method along with its app object.

Static Methods

* `exit ()` Exits Python OS.
* `rescue ()` Enters the rescue screen. This is a recovery tool that allows the user to close misbehaving apps or exit Python OS.
* `error_recovery ( str message="Unknown", data=None )` This method is called by many parts of Python OS if an error is detected. The message will be displayed on the screen, and the data will be saved in `temp/last_error.txt`.
* `main ()` The main Python OS loop.
* `state_shell ()` This is a text-based version of the State Shell app. You can enter commands to debug Python OS.

Object Variables

* `Application activeApplication` The object of the current app.
* `ColorPalette colorPalette` The color palette object.