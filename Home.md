<h1 align="center">
pymodd
</h1> 
<p align="center">
create and edit modd.io games with python
</p>

## Quick install guide

### Prerequisites
pymodd works with Python 3.8 or higher

download the latest version of python at [https://www.python.org/downloads/](https://www.python.org/downloads/)

run `python3 -V` in your shell and verify that python is successfully installed

### Installing
download pymodd directly from pypi
```sh
python3 -m pip install -U pymodd
```
if you're using windows, use this command instead
```
py -3 -m pip install -U pymodd
```

now run `pymodd generate-project` and you should get a similar error message:
```sh
usage: pymodd generate-project [-h] json_file_path
pymodd generate-project: error: the following arguments are required: json_file_path
```