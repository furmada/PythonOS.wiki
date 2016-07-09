### Font class

The `Font` class preloads a given font in a size range, making it faster to use in applications. Python OS preloads two such fonts, the regular `state.font` used in apps and the UI, and `state.typingFont` used when entering text. You can initialize your own font in your app if you need it.

`GUI.Font ( path="res/RobotoCondensed-Regular.ttf", minSize=10, maxSize=30 )`

Accessible via `state.getFont()` and `state.getTypingFont()`.

Object Variables

* `str path` The path to the font file. This can be `None` to use the default Pygame font.
* `dict sizes` A dict in which the keys are integers from `minSize` to `maxSize` (inclusively) and the values are `pygame.font.Font` objects loaded from `path` in that size.

Methods

* `get ( size=14 )` Get the preloaded font for a given size. If it is not loaded, it will be on demand.