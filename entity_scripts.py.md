Scripts and keybindings of entity types are edited in the `entity_scripts.py` file.

## Entity Scripts Class
To start editing the properties of an entity type, subclass the [`EntityScripts`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L8) class and override the `_build` method. Inside the `_build` method three fields can be modified: `entity_type`, `keybindings`, and `scripts`

```py
class Human(EntityScripts):
    def _build(self):
        self.entity_type = UnitType.HUMAN
        self.keybindings = {}
        self.scripts = []
```

> after defining your class, don't forget to append it to the `entity_scripts` field in your [`Game`](https://github.com/jeff5343/pymodd/wiki/mapping.py#game) class

### Entity Type
The `entity_type` field determines what entity type the settings of the class will modify. The field accepts a `UnitType`, `ItemType`, or a `ProjectileType`.

```py
self.entity_type = ItemType.SWORD
```


### Keybindings
The `keybindings` field is only required for unit types. The field accepts a dictionary of [`Key`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L56) enums to [`KeyBehavior`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L19) objects.

> the [`KeyBehavior`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L19) arguments `key_down_script` and `key_up_script` can be set as global scripts, entity scripts, or `None`

```py
self.keybindings = {
    Key.LEFT_CLICK: KeyBehavior(self.use_item(), self.stop_using_item()),
    Key.B: KeyBehavior(open_shop(), None),
}
```

### Scripts
The scripts field defines the structure of your entity scripts directory. It accepts an ordered list of entity scripts defined in your class and `Folder` objects. The `Folder` objects accepts a name and a list of more entity scripts and folders.
```py
self.scripts = [
    self.respawn(),
    Folder('abilities', [
        self.use_item(),
        self.stop_using_item(),
    ]),
]
```

An example of the structure of an `EntityScripts` class:
```py
class Pooper(EntityScripts):
    def _build(self):
        ...

    @script(triggers=[])
    def respawn():
        ...

    @script(triggers=[])
    def use_item():
        ...

    @script(triggers=[])
    def stop_using_item():
        ...
```