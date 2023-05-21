Create and edit the order of global scripts in `mapping.py`.

## Game Class
To start defining a game, subclass the `Game` class and override the `_build` method. Inside the `_build` method, two fields should be modified: `entity_scripts` and `scripts`

```py
class TowerDefense(Game):
    def _build(self):
        self.entity_scripts = []
        self.scripts = []
```

### Entity Scripts
The `entity_scripts` field accepts a list of entity scripts defined in your [`entity_scripts.py`](https://github.com/jeff5343/pymodd/wiki/entity_scripts.py) file. Only the included `EntityScript` objects will modify the data of their corresponding entity types during compilation.

```py
self.entity_scripts = [Human(), Tower(), Enemy()]
```

### Scripts
The `scripts` field defines the directory structure of your global scripts. It accepts an ordered list of global scripts defined in your [`scripts.py`](https://github.com/jeff5343/pymodd/wiki/scripts.py) file and `Folder` objects. The `Folder` object accepts a name and a list of more global scripts and folders.

```py
self.scripts = [
    initialize(),
    every_second(),
    player_joins(),
    player_leaves(),
    Folder('utils', [
        restart_game(),
        spawn_enemies(),
    ]),
]
```