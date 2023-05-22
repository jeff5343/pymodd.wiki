## Recommendations
A code editor. If you are a beginner Visual Studio Code is a strongly recommended choice for its ease of use. The Visual Studio Code install page is located at [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download).

## Prerequisites
> If you are using Visual Studio Code, follow this guide to set up Visual Studio Code with Python: [code.visualstudio.com/docs/python/python-tutorial](https://code.visualstudio.com/docs/python/python-tutorial#_install-visual-studio-code-and-the-python-extension)

Pymodd works with Python 3.8 or higher. Download the latest version of Python at [www.python.org/downloads/](https://www.python.org/downloads/)

Run `python3 --version`, or `py -3 --version` for windows, in a terminal to verify that Python is installed.

## Installing
Next, run the following command to download pymodd directly from PyPI
```sh
python3 -m pip install -U pymodd
```
If you are using windows, use this command instead
```
py -3 -m pip install -U pymodd
```

> if the install failed, try installing [rust](https://www.rust-lang.org/tools/install)

***

Run `pymodd generate-project` in your terminal and pymodd should output a similar error message
```sh
usage: pymodd generate-project [-h] json_file_path
pymodd generate-project: error: the following arguments are required: json_file_path
```