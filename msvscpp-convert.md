# Introduction
msvscpp-convert is a Python script to create Microsoft Visual Studio solution and project files based on other versions of Visual Studio or the libyal source.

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

## Generating Visual Studio 2008 files form source
```
python msvscpp-convert.py --to 2008 .
```

This will create a sub directory vs2008 that contains the Visual Studio 2008 solution and project files.

**Note that this will probably only work for libyal source directories.**