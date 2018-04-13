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

#### JsonCpp

If you have a sufficiently recent version of JsonCpp libraries installed, you can use just that and have CMake find headers and library with pkg-config. Otherwise unpack a current JsonCpp source archive, for example [jsoncpp-1.8.4.tar.gz](https://github.com/open-source-parsers/jsoncpp/releases) in a location of your choice and use [Meson/Ninja, CMake, or Conan](https://github.com/open-source-parsers/jsoncpp/wiki/Building) to configure, build and install to `/usr/local`.

### Windows

I have built and installed prerequisites successfully using

 * Windows 7 64 bit
 * Visual Studio 12 2013
 * [Visual C++ Compiler November 2013 CTP](https://www.microsoft.com/en-us/download/details.aspx?id=41151) toolset
 * [CMake 3.10.2](https://cmake.org/download/) installed by the **Windows win64-x64 Installer**
 * [pkg-config-lite 0.28](https://sourceforge.net/projects/pkgconfiglite) installed using [`choco install pkgconfiglite`](https://chocolatey.org/packages/pkgconfiglite) (only required if you want to use JsonCpp)
 * Pre-built OpenSSL package from Shining Light Productions [Win64 OpenSSL v1.1.0h](https://slproweb.com/products/Win32OpenSSL.html), installed in the default loaction `C:\OpenSSL-Win64`

More recent releases will most likely also do.

#### Environment variables

 * `CMAKE_PREFIX_PATH=C:/local`
 * `PKG_CONFIG_PATH=C:/local/lib/pkgconfig`

#### Poco

Unpack a current Poco source archive, for example [poco-1.9.0-all.zip](https://pocoproject.org/download/index.html) in a location of your choice. Inside the source tree run

```
mkdir cmake_build
cd  cmake_build
cmake .. -DCMAKE_INSTALL_PREFIX=C:/local -DPOCO_STATIC=ON -G "Visual Studio 12 2013 Win64" -TCTP_Nov2013
```

CMake messages should report a C++11 compiler to be available, having found OpenSSL, e.g. `Found OpenSSL: optimized;C:/OpenSSL-Win64/lib/VC/libcrypto64MD.lib;debug;C:/OpenSSL-Win64/lib/VC/libcrypto64MDd.lib (found version "1.1.0h")`.

and finally, that it's ready to build at least `XML`, `JSON`, `Util`, `Net`, `NetSSL_OpenSSL`. Open the `Poco.sln` solution file in the current working directory with Visual Studio.

First, select configuration 'Debug' for platform 'x64'. Build solution 'Poco'. After successful completion build the project 'INSTALL', creating and populating `C:\Poco-Win64`.

Next, select configuration 'Release' for platform 'x64'. Build solution 'Poco'. After successful completion build the project 'INSTALL', adding release libraries and `*Targets-release.cmake` files to `C:\Poco-Win64`.

#### JsonCpp

If you have chosen the JsonCpp based implementation of JXXON, CMake needs to find its way to JsonCpp headers and library. As JsonCpp has decided to phase out CMake support and doesn't ship CMake import files even when built using CMake, your build system must provide pkg-config (see above) to enable JXXON and packages further downstream to consume JsonCpp.

Installing JsonCpp itself on Windows is still easiest accomplished with CMake, however, using the default routine. Unpack a current JsonCpp source archive, for example [jsoncpp-1.8.4.zip](https://github.com/open-source-parsers/jsoncpp/releases) in a location of your choice. Inside the source tree run

```
mkdir cmake_build
cd  cmake_build
cmake .. -DCMAKE_INSTALL_PREFIX=C:/local -G "Visual Studio 12 2013 Win64" -TCTP_Nov2013
```

Open the resulting `jsoncpp.sln` solution file in the current working directory with Visual Studio. As neither JsonCpp nor pkg-config provide any means to distinguish release from debug builds, you need to make your choice here, which type of build you want to support downstream with JXXON, JXXRS, etc. Building the solution in Debug configuration resulted in a couple of crash popups for `jsontestrunner_exe.exe` for me, while Release configuration passed fine. Nevertheless, either one can then be installed to `C:\local` by building the `INSTALL` project. 
