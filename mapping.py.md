Create and edit the order of global scripts in `mapping.py`

## Game Class
Define games by subclassing the `Game` class and overriding the `_build` method. Once inside the method, two fields can be modified: `entity_scripts` and `scripts`
```py
quick example
```

### Entity Scripts
Declare entity scripts that are part of your game by appending them to this field

code example

### Scripts
Declare global scripts that are part of your game by inserting them to this field. To create folders, use the `Folder` class and add scripts to that folder with a list.

code example