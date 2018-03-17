Serialize C++ object hierarchies into JSON documents and vice versa almost as conveniently as Java objects using [Jackson](https://github.com/FasterXML/jackson-databind).

## What JXXON does

Object mapping with a minimum amount of clutter, allowing serializable classes to still look like C++ classes.

In conjunction with [JXXRS](https://github.com/jxx-project/JXXRS) it helps building JSON REST clients with C++ almost as easily as with JAX-RS and Jackson.

## What JXXON does not

### Implement a JSON parser or generator

Instead it makes use of them by linking to JsonCpp or Poco.

### Deliver cloned datatypes

The JXXON container classes may look so at first glance, but they are ordinary extensions of their STL base containers. They can be used interchangeably as objects (not adding any data), pointer or reference targets. All they add are an additional constructor and a function to make them serializable.

## License

Free Software, licensed under the [Boost Software License](https://spdx.org/licenses/BSL-1.0).

## Why is it named "JXXON"?

Phonetical overlay of "CXX", the make utility macro for C++, and "Jackson".
