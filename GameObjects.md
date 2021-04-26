# Working with [GameObjects](https://aggie-coding-club.github.io/AggiEngine/gameobject.html)
GameObjects represent any object you can interact with in AggiEngine. They provide tons of useful events and help separate code for the player from enemies code, for example. They also provide tons of useful events and functions you'll need for creating any game.

The following script shows how to get started.
```python
import AggiEngine as ag


class ExampleGameObject(ag.GameObject):

    def __init__(self):
        ag.GameObject.__init__(self)
        
    def start(self):
        print('ExampleGameObject created!')


class ExampleState(ag.State):

    def __init__(self, ui_path):
        ag.State.__init__(self, ui_path)

    def start(self):
        print("Started!")
        self.gameObjectHandler.add(ExampleGameObject())

    def update(self):
        print("Updated!")


state = ag.State("test.ui")
app = ag.Application(state)
app.run()
```
In the above script, you can see an example of the start event and one of AggiEngine's game loops. Start is called whenever the GameObject is created. Whereas update every time a frame is rendered.