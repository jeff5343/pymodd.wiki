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

Actions in pymodd are defined as functions and are `snake_cased`. Actions should be called in the `_build` function of a script and be separated by a new line.


## Functions
> The functions currently implemented in pymodd are located at [github.com/jeff5343/pymodd/blob/main/pymodd/functions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/functions.py)

Functions in pymodd are defined as classes and are `PascalCased`. Functions can be called in arguments of actions and functions.


## Arguments
Arguments of actions and functions can be numbers, strings, booleans, or functions

Operations can be used between arguments:

Conditions -
* `==`, `!=`, `>`, `<`, `>=`, `<=`
* `and` and `or` for nested conditions
> ex: 

Calculations -
* `+`, `-`, `*`, `/`
* `**` for exponents
> ex:

Concatenations -
* `+` between strings
> ex:




## Statements
> if a statement was disabled in modd.io, that statement would be generated commented out in a pymodd project. This means that statment **will not** be included in the compiled json file since it is a comment. Just in case, a backup of your original game’s json file will always be located in your pymodd project’s utils folder

if statment in python use and and or keywords show example

for loops
repeat
for var in range
for type in function group or variable group

while loops