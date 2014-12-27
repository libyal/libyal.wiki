# Introduction
generate-bcc32 is a Unix shell script to create Borland's C++ Compiler 5.5 Makefiles for the libyal projects.

[Borland's C++ Compiler 5.5](http://forms.embarcadero.com/BCC32CompilerDownload) is a freely available stand-alone build environment of Borland's C++ suite.

**Note that the usage of Borland's C++ Compiler 5.5 is discouraged for modern systems but might be the only option for some use cases.**

# Getting the script
```
git clone https://github.com/libyal/libyal.git
```

## Generating Borland's C++ Compiler 5.5 Makefiles
```
sh generate-bcc32.sh
```

This will create:

* a Makefile.bcc file in every sub directory;
* make.bat, to run run "make" in every sub directory;
* make_clean.bat, to run run "make clean" in every sub directory.

**Note that the script assumes the .c (source) and .h (header) file for .l (lex) and .y (yacc) files have been generated.**