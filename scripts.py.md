The `scripts.py` file consists of definitions of global scripts. This page will cover basic scripting in pymodd.

Here is a quick example of a script:
```py
@script(triggers=[Trigger.EVERY_SECOND])
class EverySecond():
    def _build(self):
        if NumberOfUnitsOfUnitType(UnitTypes.FROG) < 5:
            create_unit_for_player_at_position_with_rotation(UnitTypes.FROG, Variables.AI, RandomPositionInRegion(EntireMapRegion()), 0)
        else:
            send_chat_message_to_everyone('reached max limit of frogs!')
```

## Actions
> The actions currently implemented in pymodd are located at [github.com/jeff5343/pymodd/blob/main/pymodd/actions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/actions.py)

Actions in pymodd are defined as functions and are `snake_cased`. Actions should be called in the `_build` function of a script class and separated by a new line.

```py
stop_music_for_everyone()
```

## Functions
> The functions currently implemented in pymodd are located at [github.com/jeff5343/pymodd/blob/main/pymodd/functions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/functions.py)

Functions in pymodd are defined as classes and are `PascalCased`. Functions can be called in arguments of actions and functions.

```py
OwnerOfEntity(LastTriggeringUnit())
```

## Statements
> if a statement was disabled in modd.io, that statement would be generated commented out in a pymodd project. This means that statment **will not** be included in the compiled JSON file since it is a comment. A backup of your original game’s json file will always be available in your project’s `utils` folder just in case.

### If Statements
The condition of if statements statement uses the `==`, `!=`, `>`, `<`, `>=`, `<=`, `and`, and `or` operators for equality.
```py
if NumberOfPlayers() < 5 and NumbersOfItems() < 10:
    send_chat_message_to_everyone('there are not many entities in the game')
else:
    send_chat_message_to_everyone('wow, lots of entities in the game')
```

or, without actions in `else`:

```py
if NumberOfPlayers() < 5 and NumbersOfItems() < 10:
    send_chat_message_to_everyone('there are not many entities in the game')
```

or, without any actions:

```py
if NumberOfPlayers() < 5 and NumbersOfItems() < 10:
    pass
```

### While Loops
While loops are defined similarly to if statements.
```py
while NumberOfPlayers < 2:
    send_chat_message_to_everyone('invite your friends!')
```

### For Loops
for var in range(start, end)
```py
for Variables.I in range(0, 5):
    send_chat_message('i: ' + Variables.I)
```

repeat action
```py
for _ in repeat(5):
    send_chat_message('hi!')
```

for type in function group or variable group
```py
for unit in AllUnitsInTheGame():
    destroy_entity(unit)
```
or
```py
for item_type in ItemTypes.SPECIAL_ITEM_TYPES:
    i'll find some action to put here
```

## Operations

### Calculations
* `+`, `-`, `*`, `/`
* `**` for exponents
> ex:

### Concatenations
* `+` between strings
> ex:



