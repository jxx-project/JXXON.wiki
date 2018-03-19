Serialize C++ object hierarchies into JSON documents and vice versa almost as conveniently as Java objects using [Jackson](https://github.com/FasterXML/jackson-databind).

## What JXXON does

Object mapping, minimizing the amount of code clutter, allowing serializable classes to still look like C++ classes.

In conjunction with [JXXRS](https://github.com/jxx-project/JXXRS) it helps building JSON REST clients with C++ almost as easily as with JAX-RS and Jackson.

## What JXXON does not

### Implement a JSON parser or generator

Instead it makes use of them by linking to JsonCpp or Poco.

### Deliver homebrewed datatypes

JXXON container types are subclasses of [Polymorphic decorators](https://github.com/jxx-project/Polymorphic). These in turn compose C++ standard containers, for the sole purpose of making them safe to derive from. In the end JXXON container types are like C++ standard containers, enhanced by serializability.

## License

Free Software, licensed under the [Boost Software License](https://spdx.org/licenses/BSL-1.0).

## Why is it named "JXXON"?

Phonetical overlay of "CXX", the make utility macro for C++, and "Jackson".
