Create and edit properties of environment variables in `game_variables.py`.

## Variable Category Classes
Each class in game_variables.py represents a different category of variables. Currently the following variable categories are: list the classes

### Class Variables
The class variables of each category class corresponds to a variable base object that can be used anywhere in a project like so:

code example

Some variable attributes of variable base objects can be modified.

For most variable categories, only the id and name can be modified as of now. If an id is not provided, an id for that specific variable will be generated during compilation

For `VariableBase` objects their name, datatype, and default value can be modified. Most default types are single value strings, booleans, or numbers. Group type data types hold lists with entity types for their default values. 

code example

The `PlayerGroup`, `ItemGroup`, and `UnitGroup` datatypes do not accept default values as they do not require one. Regions also do not accept any default values.