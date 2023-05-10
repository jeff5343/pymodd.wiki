### Generating a Pymodd Project

> If you want to start from scratch, run the following command to generate a game from the “New Game” template and skip down to [Compiling a Pymodd Project](https://github.com/jeff5343/pymodd/wiki/Brief-Tutorial#compiling-a-pymodd-project)
> ```sh
> pymodd generate-project default-template
> ```

To generate a pymodd project you first need to download your modd.io game’s json file.

![Screen Shot 2023-05-02 at 8 29 03 PM](https://user-images.githubusercontent.com/90739298/235828896-16839825-e9a4-4d86-a764-e1f33c9ba7fc.png)

After you have downloaded the json file, feed in the path of the json file to the `pymodd generate-project` command: 
```sh
pymodd generate-project PATH_TO_JSON_FILE
```

Here is a guide on how to get the path of a file: put link here later!


### Compiling a Pymodd Project
To compile a pymodd project, travel inside the pymodd project then run the `pymodd compile` command:
```sh
cd ~/Documents/PymoddProjects/tower_defense
pymodd compile
```

> if you are using VSCode, left click the pymodd project folder in the project structure sidebar and select the `Open in Integrated Terminal` option. Once inside the newly opened terminal, run `pymodd compile`

insert picture here?