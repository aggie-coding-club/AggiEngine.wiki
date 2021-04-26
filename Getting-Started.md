# Getting started with AggiEngine

## Installation

To install AggiEngine simply run the following command.
```bash
$ pip install AggiEngine
```
It is possible that you may still experience issues following the pip installation. If this is the case, first try installing C++ Build Tools 2015. If you're on windows chocolatey should be an easy solution for you.

Once this is installed download [Qt Designer](https://build-system.fman.io/qt-designer-download).
This is for creating .ui files which AggiEngine will use for UI creation

After that is complete install [Tiled](https://www.mapeditor.org/).
And that's it you're ready to start making games with AggiEngine!

## Creating the simplest application

First, create a widget base .ui file using Qt Designer and save it in the project.

![Qt Designer](https://i.imgur.com/V2z31Fh.png)

Now let's make sure your install is working with this basic script.
```python
import AggiEngine as ag
ag.Application(ag.State('test.ui')).run()
```
_Note "test.ui" is what I called my .ui file you just replace this with the path to your file._

If everything went smoothly you should a window appear!
