Create and edit properties of environment variables in `game_variables.py`.

## Variable Category Classes
Each class in `game_variables.py` represents a different category of variables.

Currently, the variable category classes generated include: `UnitType`, `PlayerType`, `ItemType`, `ProjectileType`, `Region`, `Variable`, `EntityVariable`, `PlayerVariable`, `AnimationType`, `AttributeType`, `ItemTypeGroup`, `UnitTypeGroup`, `State`, `Shop`, `Dialogue`, `Music`, `Sound`


## Class Variables
The class variables of each category class are defined as variable objects.

```py
class ItemType:
    STICK = ItemTypeBase('BBCDO38dr7', name='Stick')
    KNIFE = ItemTypeBase('bMDJQyFACm', name='Knife')
    GRENADE = ItemTypeBase('tmAlzggQX4', name='Grenade')
```

category class to variable class
> put dropdown here with all the stuff? make the above thing a dropdown

`UnitType` -> `UnitTypeBase`
`PlayerType` -> `PlayerTypeBase`
`ItemType`
`ProjectileType`
`Region`
`Variable`
`EntityVariable`
`PlayerVariable`
`AnimationType`
`AttributeType`
`ItemTypeGroup`
`UnitTypeGroup`
`State`
`Shop`
`Dialogue`
`Music`
`Sound`


### Modifying Variable Base Objects

For most variable categories, only the `id` and `name` arguments of variable objects are modified. If the `id` argument is not provided, the id and data for that variable will be generated automatically during compilation.

> if the id of a variable is deleted, the old data of that variable will be overwritten with template data

```py
ENEMY = UnitTypeBase(name='Enemy') # random id and template data will be generated
```

The variable base objects of `Variable`, `EntityVariable`, `PlayerVariable`, `UnitTypeGroup`, `PlayerTypeGroup`, and `Region` categories can have their names, datatypes, and default values modified. Most default types are single value strings, booleans, or numbers. Group type data types hold lists with entity types for their default values. 

```py
TIMER = VariableBase(name='spawn', data_type=DataType.NUMBER, default_value=0)
SPECIAL_UNIT_TYPES = VariableBase(name='special unit types', data_type=DataType.UNIT_TYPE_GROUP, default_value=[UnitType.FIRE_BOSS, UnitType.OGRE, UnitType.SHARK])
```

Variables with the `PlayerGroup`, `ItemGroup`, and `UnitGroup` datatypes do not accept default values as they do not require one. Regions also do not accept any default values.

```py
SPAWN = VariableBase(name='spawn')
```