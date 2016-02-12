###Application Design
Learn the basics of writing, designing, and packaging a Python OS application.
***
An application should contain at least two files.
* A Python source, usually `__init__.py`, containing your application.
* An `app.json` file, containing manifest data.

***

`app.json`

This file contains JSON data. It is read by Python OS and is used to determine application properties. It can contain any data, which is loaded into an `Application` object's `parameters` variable. Below is a list of all the supported (meaningful) entries. Those marked with a * are required to build the object.
* `name`*: The name (package name) of the application.
* `title`* The title of the app. Appears in the launcher.
