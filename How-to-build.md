## Dependencies

JXXON code is focussing on object mapping. Processing of JSON documents is delegated to either [JsonCpp](https://github.com/open-source-parsers/jsoncpp) or [Poco](https://pocoproject.org), depending on your choice when building the JXXON library:

 * **either** Poco >= 1.6.0
 * **or** JsonCpp >= 1.7.4

## Configure and build

Building the JXXON library requires **CMake** >= 3.0.0 and the **Boost unit_test_framework**.

Building a static library is as of now tested with g++ on Linux x86_64 only. In the long run it's *supposed* to be portable to any standard conformant C++11 environment also supported by Poco.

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
