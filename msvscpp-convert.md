# Introduction
msvscpp-convert is a Python script to convert source directory (autoconf and automake files) into Visual Studio express solution and project files. It is also possible to convert from one version of Visual Studio to another.

**Note that the primary purpose of msvscpp-convert to be used by [libyal-build](https://github.com/libyal/libyal/wiki/libyal-build).**

# Getting the script
```
git clone https://github.com/libyal/libyal.git
```

## Generating Visual Studio 2010 files from 2008 files
```
python msvscpp-convert.py --to 2010 msvscpp\solution.sln
```

This will create a sub directory vs2010 that contains the Visual Studio 2010 solution and project files.

## Generating Visual Studio 2008 files from source
```
python msvscpp-convert.py --to 2008 .
```

This will create a sub directory vs2008 that contains the Visual Studio 2008 solution and project files.

**Note that this will probably only work for libyal source directories.**