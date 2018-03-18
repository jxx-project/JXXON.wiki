## Dependencies

JXXON code is focussing on object mapping. Processing of JSON documents is delegated to either [JsonCpp](https://github.com/open-source-parsers/jsoncpp) or [Poco](https://pocoproject.org), depending on your choice when building the JXXON library:

 * **either** Poco >= 1.6.0
 * **or** JsonCpp >= 1.7.4

## Configure and build

Building the JXXON library requires **CMake** >= 3.0.0 and the **Boost unit_test_framework**.

Building a static library is as of now tested with g++ on Linux x86_64 and Visual Studion 2013 on Windows 7. In the long run it's *supposed* to be portable to any standard conformant C++11 environment also supported by Poco.

### Linux

Inside the project root directory run

```
make clean
./configure --jxxon-impl=jsoncpp
make
make install
```

to build the JXXON JsonCpp implementation, or

```
./configure --jxxon-impl=poco
make
make install
```

to build the JXXON Poco implementation. Use the environment variable `Poco_DIR`, if you want to use a Poco installation in a non-default location, e.g.

```
Poco_DIR=/path-to-poco ./configure --jxxon-impl=poco
```

### Windows

The procedure *should* be almost as easy as on Linux. However, I couldn't get the CMake find_package modules FindPoco and JsonCpp (bundled with JXXON) and FindBoost (bundled with CMake 3.10) to actually resolve include directories and libraries on Windows. It seems to be pretty hard for them to keep up with the pile of pre-, post, and infixes representing compiler, platform and build types on Windows in path and file names.

JXXON CMakeLists.txt therefore currently resorts to check whether the user provided missing variables, which would normally be returned by modules, to bybass discovery.

Example:

 * Windows 7 64 bit
 * Visual Studio 2013
 * **either** JsonCpp unpacked at `C:\jsoncpp-1.8.4` and solution `C:\jsoncpp-1.8.4\makefiles\msvc2010\jsoncpp.sln` built for platform 'x64', 'C/C++' -> 'Code Generation' -> 'Runtime Library' /MD and /MDd
 * **or** Poco built at `C:\poco-1.9.0-all`
 * Boost installed at `C:\local\boost_1_66_0`

Inside the project root directory create a build subdirectory:

```
mkdir build
cd buid
```

#### Configure for a release build using JsonCpp (adapt to your environment):

```
set JSONCPP_INCLUDE_DIRS=C:/jsoncpp-1.8.4/include
set JSONCPP_LIBRARY=optimized;C:/jsoncpp-1.8.4/makefiles/msvc2010/x64/Release/lib_json.lib
set Boost_INCLUDE_DIRS=C:/local/boost_1_66_0
set Boost_UNIT_TEST_FRAMEWORK_LIBRARY=optimized;C:/local/boost_1_66_0/lib64-msvc-12.0/boost_unit_test_framework-vc120-mt-x64-1_66.lib
cmake -G "Visual Studio 12 2013 Win64" .. -DJXXON_IMPL=jsoncpp -DJSONCPP_INCLUDE_DIRS=%JSONCPP_INCLUDE_DIRS% -DJSONCPP_LIBRARY=%JSONCPP_LIBRARY% -DBoost_INCLUDE_DIRS=%Boost_INCLUDE_DIRS% -DBoost_UNIT_TEST_FRAMEWORK_LIBRARY=%Boost_UNIT_TEST_FRAMEWORK_LIBRARY%
```

#### Configure for a debug build using JsonCpp (adapt to your environment):

```
set JSONCPP_INCLUDE_DIRS=C:/jsoncpp-1.8.4/include
set JSONCPP_LIBRARY=debug;C:/jsoncpp-1.8.4/makefiles/msvc2010/x64/Debug/lib_json.lib
set Boost_INCLUDE_DIRS=C:/local/boost_1_66_0
set Boost_UNIT_TEST_FRAMEWORK_LIBRARY=debug;C:/local/boost_1_66_0/lib64-msvc-12.0/boost_unit_test_framework-vc120-mt-gd-x64-1_66.lib
cmake -G "Visual Studio 12 2013 Win64" .. -DJXXON_IMPL=jsoncpp -DJSONCPP_INCLUDE_DIRS=%JSONCPP_INCLUDE_DIRS% -DJSONCPP_LIBRARY=%JSONCPP_LIBRARY% -DBoost_INCLUDE_DIRS=%Boost_INCLUDE_DIRS% -DBoost_UNIT_TEST_FRAMEWORK_LIBRARY=%Boost_UNIT_TEST_FRAMEWORK_LIBRARY%
```

#### Configure for a release build using Poco (adapt to your environment):

```
set Poco_INCLUDE_DIRS=C:/poco-1.9.0-all/JSON/include;C:/poco-1.9.0-all/Util/include;C:/poco-1.9.0-all/Foundation/include
set Poco_LIBRARIES=optimized;C:/poco-1.9.0-all/lib64/PocoJSON.lib;optimized;C:/poco-1.9.0-all/lib64/PocoUtil.lib;optimized;C:/poco-1.9.0-all/lib64/PocoFoundation.lib
set Boost_INCLUDE_DIRS=C:/local/boost_1_66_0
set Boost_UNIT_TEST_FRAMEWORK_LIBRARY=optimized;C:/local/boost_1_66_0/lib64-msvc-12.0/boost_unit_test_framework-vc120-mt-x64-1_66.lib
cmake -G "Visual Studio 12 2013 Win64" .. -DJXXON_IMPL=poco -DPoco_INCLUDE_DIRS=%Poco_INCLUDE_DIRS% -DPoco_LIBRARIES=%Poco_LIBRARIES% -DBoost_INCLUDE_DIRS=%Boost_INCLUDE_DIRS% -DBoost_UNIT_TEST_FRAMEWORK_LIBRARY=%Boost_UNIT_TEST_FRAMEWORK_LIBRARY%
```

#### Configure for a debug build using Poco (adapt to your environment):

```
set Poco_INCLUDE_DIRS=C:/poco-1.9.0-all/JSON/include;C:/poco-1.9.0-all/Util/include;C:/poco-1.9.0-all/Foundation/include
set Poco_LIBRARIES=debug;C:/poco-1.9.0-all/lib64/PocoJSONd.lib;debug;C:/poco-1.9.0-all/lib64/PocoUtild.lib;debug;C:/poco-1.9.0-all/lib64/PocoFoundationd.lib
set Boost_INCLUDE_DIRS=C:/local/boost_1_66_0
set Boost_UNIT_TEST_FRAMEWORK_LIBRARY=debug;C:/local/boost_1_66_0/lib64-msvc-12.0/boost_unit_test_framework-vc120-mt-gd-x64-1_66.lib
cmake -G "Visual Studio 12 2013 Win64" .. -DJXXON_IMPL=poco -DPoco_INCLUDE_DIRS=%Poco_INCLUDE_DIRS% -DPoco_LIBRARIES=%Poco_LIBRARIES% -DBoost_INCLUDE_DIRS=%Boost_INCLUDE_DIRS% -DBoost_UNIT_TEST_FRAMEWORK_LIBRARY=%Boost_UNIT_TEST_FRAMEWORK_LIBRARY%
```

#### Build

Resulting `JXXON.sln` file can then be opened to launch the build.
