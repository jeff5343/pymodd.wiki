Create and edit properties of environment variables in `game_variables.py`.

## Variable Category Classes
Each class in `game_variables.py` represents a different category of variables.

Currently, the names of all the variable category classes are `ItemType`, `ProjectileType`, `UnitType`, `PlayerType`, `ItemTypeGroup`, `UnitTypeGroup`, `Variable`, `EntityVariable`, `PlayerVariable`, `Region`, `Shop`, `Dialogue`, `Music`, `Sound`, `State`, `AnimationType`, and `AttributeType`.

### Category Class Variables
The class variables of each variable category are defined as variable objects. The type of variable objects are determined by the class name of their variable category followed by the word `Base`.

```py
class ItemType:
    KNIFE = ItemTypeBase('bMDJQyFACm', name='Knife')
    GRENADE = ItemTypeBase('tmAlzggQX4', name='Grenade')
```

The `ItemTypeGroup`, `UnitTypeGroup`, and `Region` variable categories are exceptions and accept `VariableBase` objects.

```py
class Region:
    SPAWN = VariableBase(name='spawn', data_type=DataType.REGION)
```

Removing a class variable will remove that variable's data from the compiled JSON file while inserting a new class variable will insert that variable's data to the compiled JSON file.

### Modifying Variable Objects

For most variable categories, only the `id` and `name` arguments of variable objects can be modified. If the `id` argument is not provided, the id and data for that variable will be generated automatically during compilation.

> if the id of a variable is removed, the old data of that variable will be overwritten with default data

```py
class UnitType:
    ENEMY = UnitTypeBase(name='Enemy') # random id and default data will be generated
```

### Variable Objects with Datatypes

The variable objects of the `Variable`, `EntityVariable`, `PlayerVariable`, `UnitTypeGroup`, `PlayerTypeGroup`, and `Region` categories can have their names, datatypes, and default values modified.

Default values of variables can hold numbers, strings, booleans, and lists of entity types depending on the variable's data type.

```py
class Variable:
    TIMER = VariableBase(name='timer', data_type=DataType.NUMBER, default_value=0)
    SPECIAL_UNIT_TYPES = VariableBase(
        name='special unit types', 
        data_type=DataType.UNIT_TYPE_GROUP, 
        default_value=[UnitType.FIRE_BOSS, UnitType.OGRE, UnitType.SHARK]
    )
```

Variables with `ItemGroup`, `UnitGroup`, `PlayerGroup`, or `Region` datatypes do not accept default values.

```py
class Variable:
    ITEMS = VariableBase(name='items', data_type=DataType.ITEM_GROUP)
```