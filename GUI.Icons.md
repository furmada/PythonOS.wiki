### Icons class

The `Icons` class preloads the system icon set.

`GUI.Icons ()`

Accessible via `state.getIcons()`.

Static Methods

* `loadFromFile ( path )` Load the icon set from a file. Not working in v1.0.

Object Variables

* `str rootPath` The folder in which the icons are located. `res/icons/` is the default value.
* `dict icons` A dict with the name of the icon as the key and the filename as the value. Used to look up icons.

Methods

* `getIcons ()` Returns the `icons` dict.
* `getRootPath ()` Returns `rootPath`.
* `getLoadedIcon ( str name, folder="" )` Loads an icon at all costs. It will first attempt to find the name in the dict, failing that, it will load from the specified folder, or from an absolute or relative path. If no suitable file is found, it will return the "unknown" icon.