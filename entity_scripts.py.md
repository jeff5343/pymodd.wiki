Scripts and keybindings of entity types are edited in the `entity_scripts.py` file.

## Entity Scripts Class
> after defining your class, don't forget to append it to the `entity_scripts` field in your [`Game`](https://github.com/jeff5343/pymodd/wiki/mapping.py#game) class

To start editing the properties of an entity type, subclass the [`EntityScripts`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L8) class and override its `_build` method. Inside the `_build` method three fields can be modified: `entity_type`, `keybindings`, `scripts`

```py
class Human(EntityScripts):
    def _build(self):
        self.entity_type = UnitType.HUMAN
        self.keybindings = {}
        self.scripts = []
```

### Entity Type
The `entity_type` field accepts a `UnitType`, `ItemType`, or a `ProjectileType`. This determines which entity type the settings of the class will correspond to.


### Keybindings
The `keybindings` field only works for `UnitType` entity types. It accepts a dictionary of [`Key`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L56) enums to [`KeyBehavior`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L19) objects.

> `key_down_script` and `key_up_script` arguments of [`KeyBehavior`](https://github.com/jeff5343/pymodd/blob/main/pymodd/entity_script.py#L19) objects can be either global scripts or entity scripts

```py
self.keybindings = {
    Key.LEFT_CLICK: KeyBehavior(self.use_item(), self.stop_using_item()),
    Key.B: KeyBehavior(open_shop(), None),
}
```

### Scripts
The `scripts` field accepts a list of `script` function calls
```py
self.scripts = [
    self.use_item(),
    self.stop_using_item(),
]
```

Scripts of entity types must be defined inside the `EntityScripts` subclass:
```py
class Pooper(EntityScripts):
    def _build(self):
        ...

    @script(triggers=[])
    def use_item():
        ...

    @script(triggers=[])
    def stop_using_item():
        ...
```
