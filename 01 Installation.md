#Installation notes
This page will help you to install kmasker.
## Precompiled Version (recommended)
Sorry, we do not have released a precompiled version, yet!

##Compile from Source [GIT]
Please note, that the Master branch is not stable, yet. The tool is still in early development! 
When a precompiled version will be released the stable code will be in master. The further development will be done in the development branch (still not available) untill this version gets stable.
### Intructions to compile and install
To make the c++ component of kmasker (the part which creates an occ-file) you need the same requirements on your machine as for the compilation of [Jellyfish](https://github.com/gmarcais/Jellyfish).
#### Compile buildocc++
The c++ component is located in the folder buildocc++ (this will change to a more standardized location in the future). 
Please compile it with the following instructions:

```
g++ -std=c++0x -Wall -O3 -ljellyfish-2.0 -L/path/to/jellyfish/libs -I/path/to/jellyfish/includes -lpthread -Wl,--rpath=/path/to/jellyfish/libs buildocc.cc -o makeocc
```
#### Install Perl Scripts
Just make sure that the files in the lib directory are in your PERL5LIB path. You can add them with 
```
export PERL5LIB=$PERL5LIB:/path/to/kmasker/lib
```
These instructions will be extended in the future!