Global scripts are edited and created in the `scripts.py` file.

## Scripts
To create a new script, define a function with the [`script`](https://github.com/jeff5343/pymodd/blob/main/pymodd/script.py#L60) decorator. 

```py
@script(triggers=[Trigger.EVERY_SECOND])
def every_second():
    ...
```

The [`script`](https://github.com/jeff5343/pymodd/blob/main/pymodd/script.py#L60) decorator accepts two arguments:

* the `triggers` field accepts a list of [`Trigger`](https://github.com/jeff5343/pymodd/blob/main/pymodd/script.py#L294) enums. If it is not provided it defaults to an empty list.

* the `name` field accepts a string. If it is not provided it defaults to the function's name with underscores removed.
  > ex: `every_second` -> `every second`

## Actions
> the actions currently implemented in pymodd are located at [pymodd/actions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/actions.py)

In the body of a script, actions can be called and should each be separated by a new line.
Actions are defined as `snake_cased` functions.

```py
@script(triggers=[Trigger.EVERY_SECOND])
def every_second():
    send_chat_message('shutting down')
    stop_music_for_everyone()
```

## Functions
> the functions currently implemented in pymodd are located at [pymodd/functions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/functions.py)

Functions can be called in the arguments of actions and functions. Functions are defined as `PascalCased` classes.

```py
play_ad_for_player(OwnerOfEntity(LastTriggeringUnit()))
```


## Operations

### Calculations
> use the `+`, `-`, `*`, `/`, `%` operators for basic arithmetic and the `**` operator for exponents

<img height="45" alt="concat" src="https://github.com/jeff5343/pymodd/assets/90739298/bff44188-73b7-4744-b1f2-cc0748685df3">

```py
(5 * (NumberOfPlayers() - 2)) + (5 ** 2)
```

### Concatenations
> use the `+` operator to concatenate objects
<img height="45" alt="concat" src="https://github.com/jeff5343/pymodd/assets/90739298/382ac601-7002-4694-8ee6-baaf3e27ce2d">

```py
NameOfPlayer(LastTriggeringPlayer()) + ': ' + LastCustomInputOfPlayer(LastTriggeringPlayer())
```


## Statements
> ⚠️ if a statement was disabled in modd.io, the statement will be generated commented out in a pymodd project. During compilation, unless the statement is uncommented, the statement **will not** be included in the compiled JSON file. A backup of your original game’s JSON file will always be available in your project’s `utils` folder.

### If Statements
> the `and`, `or`, `==`, `!=`, `>`, `<`, `>=`, `<=` operators are used for comparisons

If statement actions are represented as if statements:

* with `then` and `else` actions

  ```py
  if (NumberOfPlayers() < 5 and NumbersOfItems() < 10) or NumberOfUnitsOfUnitType(UnitTypes.FROG) <= 2:
      send_chat_message_to_everyone('there are not many entities in the game')
  else:
      send_chat_message_to_everyone('wow, lots of entities in the game')
  ```

* with only `then` actions

  ```py
  if NumberOfPlayers() < 5 and NumbersOfItems() < 10:
      send_chat_message_to_everyone('there are not many entities in the game')
  ```

* with no actions at all

  ```py
  if NumberOfPlayers() < 5:
      pass
  ```

### While Loops
While loop actions are represented as while loops

```py
while NumberOfPlayers < 2:
    send_chat_message_to_everyone('invite your friends!')
```

### For Loops
The following actions are represented as for loops:

* repeat: `for _ in repeat(TIMES)`

  ```py
  for _ in repeat(5):
      make_unit_drop_all_items(LastTriggeringUnit())
  ```

* for loop: `for VARIABLE in range(START, END)`

  ```py
  for Variable.I in range(0, 5):
      create_item_at_position(ItemType.KNIFE, XyCoordinate(Variable.I * 25, 100))
  ```

* for type in a group:

  * `for TYPE in GROUP_FUNCTION`

    > the value of the `TYPE` variable is determined during compilation. In this case the `unit` variable will be represented as a `SelectedUnit()`
    ```py
    for unit in AllUnitsInTheGame():
        destroy_entity(unit)
    ```

  * `for TYPE in GROUP_VARIABLE`

    > the value of the `TYPE` variable is determined during compilation. In this case the `item_type` variable will be represented as a `SelectedItemType()`

    ```py
    for item_type in ItemTypes.SPECIAL_ITEM_TYPES:
        give_new_item_to_unit(item_type, LastTriggeringUnit())
    ```

### With Statements
Set timeout actions are represented as with statements:

```py
with after_timeout(1000):
    send_chat_message_to_everyone('timeout is over')
```
