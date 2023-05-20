In order to store your pymodd projects, it is recommended to create a new folder in your Documents directory or any other location of your choice. After creating the folder, open it in a code editor.


## Generating a Pymodd Project
> want to get started right away? Run this command in your editor's terminal to generate a default game and head down to [Compiling a Pymodd Project](https://github.com/jeff5343/pymodd/wiki/Generating-and-Compiling-a-Pymodd-Project#compiling-a-pymodd-project)
> ```sh
> pymodd generate-project default-template
> ```

To generate a pymodd project from a modd.io game, first export the game's json file.

![export JSON](https://github.com/jeff5343/pymodd/assets/90739298/bb8f14e4-60c9-4dc8-83a2-4393b4762bc5)

After downloading, open your editor's terminal and feed in the path of the exported json file to the project generator command:
 
```sh
pymodd generate-project PATH_TO_JSON_FILE
```

> 💡 VSCode tip: toggle the terminal panel using the `` Ctrl + ` `` shortcut.

From here you can start to edit your project with the [Pymodd Project Structure](https://github.com/jeff5343/pymodd/wiki/Pymodd-Project-Structure) guide as a reference or try compiling your project right away.

## Compiling a Pymodd Project
To compile a pymodd project, travel inside your pymodd project's directory and then run the `pymodd compile` command:
```sh
cd project_folder_name
pymodd compile
```

> 💡 VSCode tip: if you are having issues, left click the pymodd project folder in the primary sidebar, select the `Open in Integrated Terminal` option, and then run the `pymodd compile` command

Head back to your game and import the compiled json file located in the `output` folder of your pymodd project.

![import JSON](https://github.com/jeff5343/pymodd/assets/90739298/5e014436-679c-45ca-9a2b-0f7b2dae4fcc)
