# Working with [States](https://aggie-coding-club.github.io/AggiEngine/state.html)
States are at the core of AggiEngine. They provide tons of useful events and help organize your game's code. They also provide tons of useful events and functions you'll need for creating any game.

The following script shows how to get started.
```python
import AggiEngine as ag


class ExampleState(ag.State):

    def __init__(self, ui_path):
        ag.State.__init__(self, ui_path)

    def start(self):
        print("Started!")

    def update(self):
        print("Updated!")


state = ExampleState("test.ui")
app = ag.Application(state)
app.run()
```
In the above script, you can see an example of the start event and one of AggiEngine's game loops. Start is called whenever the State begins running. Whereas update every time a frame is rendered.