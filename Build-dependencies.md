## Build Dependencies

### Linux

#### Poco

If your distribution offers Poco packages including CMake support (as current Debian and Ubuntu do starting with poco-1.8.0), you can use `libpoco-dev` as it is.

Otherwise unpack a current Poco source archive, for example [poco-1.9.0-all.tar.gz](https://pocoproject.org/download/index.html), in a location of your choice. Inside the source tree run

```
mkdir cmake_build
cd  cmake_build
cmake .. -DCMAKE_BUILD_TYPE=Release
```

CMake messages should report a C++11 compiler to be available, having found OpenSSL, e.g. `Found OpenSSL: /usr/lib/x86_64-linux-gnu/libssl.so;/usr/lib/x86_64-linux-gnu/libcrypto.so (found version "1.0.2g")`.

and finally, that it's ready to build at least `XML`, `JSON`, `Util`, `Net`, `NetSSL_OpenSSL`. Running

```
make
sudo make install
```

will build and install headers, release libraries, CMake config files in `/usr/local`. Still inside the `cmake_build` directory run

```
rm -rf *
cmake .. -DCMAKE_BUILD_TYPE=Debug
make
sudo make install
```

to add debug librares and `*Targets-debug.cmake` files.

### Windows

I have built and installed prerequisites successfully using

 * Windows 7 64 bit
 * Visual Studio 12 2013
 * [Visual C++ Compiler November 2013 CTP](https://www.microsoft.com/en-us/download/details.aspx?id=41151) toolset
 * [Cmake 3.10.2](https://cmake.org/download/) installed by the *Windows win64-x64 Installer*.

More recent releases will most likely also be fine.

#### Poco

As JXXRS depends on the Poco NetSSL component, you need an OpenSSL installation detectable by CMake. I have used a pre-built package from Shining Light Productions [Win64 OpenSSL v1.1.0h](https://slproweb.com/products/Win32OpenSSL.html), installed in the default loaction `C:\OpenSSL-Win64`.

Unpack a current Poco source archive, for example [poco-1.9.0-all.zip](https://pocoproject.org/download/index.html) in a location of your choice. Inside the source tree run

```
mkdir cmake_build
cd  cmake_build
cmake .. -DCMAKE_INSTALL_PREFIX=C:/Poco-Win64 -G "Visual Studio 12 2013 Win64" -TCTP_Nov2013
```

Cmake messages should report a C++11 compiler to be available, having found OpenSSL, e.g. `Found OpenSSL: optimized;C:/OpenSSL-Win64/lib/VC/libcrypto64MD.lib;debug;C:/OpenSSL-Win64/lib/VC/libcrypto64MDd.lib (found version "1.1.0h")`.

and finally, that it's ready to build at least `XML`, `JSON`, `Util`, `Net`, `NetSSL_OpenSSL`. Open the `Poco.sln` solution file in the current working directory with Visual Studio.

First, select configuration 'Debug' for platform 'x64'. Build solution 'Poco'. After successful completion build the project 'INSTALL', creating and populating `C:\Poco-Win64`.

Next, select configuration 'Release' for platform 'x64'. Build solution 'Poco'. After successful completion build the project 'INSTALL', adding release libraries and `*Targets-release.cmake` files to `C:\Poco-Win64`.
