### Recommendations
An IDE is strongly recommended. If you are a beginner, Visual Studio Code is an easy to use code editor. A guide for installing and setting up Visual Studio Code for python is located at [code.visualstudio.com/docs/python/python-tutorial](https://code.visualstudio.com/docs/python/python-tutorial#_install-visual-studio-code-and-the-python-extension).

### Prerequisites
Pymodd works with Python 3.8 or higher.
Download the latest version of Python at [www.python.org/downloads/](https://www.python.org/downloads/).

Run `python3 -V` in your shell and verify that Python is successfully installed.

### Installing
Run the following command to download pymodd directly from PyPI
```sh
python3 -m pip install -U pymodd
```
If you're using windows, use this command instead
```
py -3 -m pip install -U pymodd
```

***

Run `pymodd generate-project` in your shell and pymodd should output a similar error message
```sh
usage: pymodd generate-project [-h] json_file_path
pymodd generate-project: error: the following arguments are required: json_file_path
```