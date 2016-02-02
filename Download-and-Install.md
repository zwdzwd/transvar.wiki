## Dependency

requires just Python 2.7 and a reasonably modern C compiler such as gcc.

## Download the program

current stable version: [v2.1.18.20151216](https://bitbucket.org/wanding/transvar/get/v2.1.18.20151216.zip)

For all previous versions, see [TAGS](https://bitbucket.org/wanding/transvar/overview#tags).

For also stable 2.0.x version:
[v2.0.12.20150626](https://bitbucket.org/wanding/transvar/get/v2.0.12.20150626.zip)

For older 1.x version:
[v1.40](https://bitbucket.org/wanding/transvar/get/v1.40.zip)

## Install

### System-wise install (need root)
```
#!bash
sudo python setup.py install
```

### Local install
```
#!bash
python setup.py install --prefix [folder]
```
The installation will create two subfolders of `[folder]`: `[folder]/lib` (which would contain libraries) and `[folder]/bin` (which would contain transvar executable).
When you run transvar, make sure `[folder]/lib/python2.7/site-packages` is in your PYTHONPATH. In some occasions, you need to `mkdir -p [folder]/lib/python2.7/site-packages` to make sure it exists before you could run `setup.py`.
You can add it by putting
`export PYTHONPATH=$PYTHONPATH:[folder]/lib/python-2.7/site-packages/` to your `.bashrc` (or `.profile` depending on your OS).

The installed executable is `[folder]/bin/transvar`.
