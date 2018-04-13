## Dependencies

JXXON code is focussing on object mapping. Processing of JSON documents is delegated to either [JsonCpp](https://github.com/open-source-parsers/jsoncpp) or [Poco](https://pocoproject.org), depending on your choice when building the JXXON library:

 * **either** Poco >= 1.6.0
 * **or** JsonCpp >= 1.7.4

See also [Build dependencies](Build-dependencies.md).

## Configure and build

Building the JXXON library requires **CMake** >= 3.0.0.

Building a static library is as of now tested with g++ on Linux x86_64 and Visual Studio 2013 on Windows 7. In the long run it's *supposed* to be portable to any standard conformant C++11 environment also supported by Poco.

### Linux

Inside the project root directory run

```
make distclean
./configure --jxxon-impl=poco
make
sudo make install
```

to build the JXXON Poco implementation, or

```
make distclean
./configure --jxxon-impl=jsoncpp
make
sudo make install
```

to build the JXXON JsonCpp implementation.

### Windows

Inside the project root directory create a build subdirectory:

```
mkdir build
cd build
```

Run

```
cmake .. -DCMAKE_INSTALL_PREFIX=C:/local -G "Visual Studio 12 2013 Win64" -TCTP_Nov2013 -DJXXON_IMPL=poco
```

to build the JXXON Poco implementation, or

```
cmake .. -DCMAKE_INSTALL_PREFIX=C:/local -G "Visual Studio 12 2013 Win64" -TCTP_Nov2013 -DJXXON_IMPL=jsoncpp
```

to build the JXXON JsonCpp implementation.

Open the resulting `JXXON.sln` solution file with Visual Studio and build in Debug or Release configuration. The 'check' project runs tests. Building the 'INSTALL' project installs headers, libraries, and CMake import files to `C:\local`.
