Global scripts are edited and created in the `scripts.py` file. Here is an overview of the components of scripting in pymodd:

## Scripts
Scripts are defined as `snake_cased` functions with the [`script`](https://github.com/jeff5343/pymodd/blob/main/pymodd/script.py#L60) decorator

```py
@script(triggers=[Trigger.EVERY_SECOND])
def every_second():
    ...
```

The [`script`](https://github.com/jeff5343/pymodd/blob/main/pymodd/script.py#L60) decorator accepts two arguments:
* `triggers`: a list of [`Trigger`](https://github.com/jeff5343/pymodd/blob/main/pymodd/script.py#L294) enums. If not provided it defaults to an empty list

* `name`: a string. If not provided it defaults to the function's name with underscores removed 
  > `every_second` -> `every second`

## Actions
> the actions currently implemented in pymodd are located at [pymodd/actions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/actions.py)

Actions in pymodd are defined as functions and are `snake_cased`. Actions should be called in the body of a script's function and separated by a new line.

```py
@script(triggers=[Trigger.EVERY_SECOND])
def every_second():
    send_chat_message('shutting down')
    stop_music_for_everyone()
```

## Functions
> the functions currently implemented in pymodd are located at [pymodd/functions.py](https://github.com/jeff5343/pymodd/blob/main/pymodd/functions.py)

Functions in pymodd are defined as classes and are `PascalCased`. Functions can be called in the arguments of actions and functions.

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
> ⚠️ if a statement was disabled in modd.io, the statement will be generated commented out in a pymodd project. During compilation, unless the statement is uncommented, the statement **will not** be included in the JSON file. A backup of your original game’s json file will always be available in your project’s `utils` folder.

### If Statements
> the `and`, `or`, `==`, `!=`, `>`, `<`, `>=`, `<=` operators are used for comparisons

If statement actions are represented as python if statements:

* with `then` and `else` actions

  ```py
  if (NumberOfPlayers() < 5 and NumbersOfItems() < 10) or NumberOfUnitsOfUnitType(UnitTypes.FROG) <= 2:
      send_chat_message_to_everyone('there are not many entities in the game')
  else:
      send_chat_message_to_everyone('wow, lots of entities in the game')
  ```

* with `then` actions

  ```py
  if NumberOfPlayers() < 5 and NumbersOfItems() < 10:
      send_chat_message_to_everyone('there are not many entities in the game')
  ```

* with no actions

  ```py
  if NumberOfPlayers() < 5:
      pass
  ```

### While Loops
While loop actions are represented as python while loops

```py
while NumberOfPlayers < 2:
    send_chat_message_to_everyone('invite your friends!')
```

### For Loops
The following actions are represented as python for loops:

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
Set timeout actions are represented as python with statements:

```py
with after_timeout(1000):
    send_chat_message_to_everyone('timeout is over')
```
