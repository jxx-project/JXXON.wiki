Serialze C++ object hierarchies into JSON documents and vice versa almost as conveniently as Java objects using [Jackson](https://github.com/FasterXML/jackson-databind).

## Overview

Java has a reflection API, allowing frameworks like Jackson to automatically navigate class member names and types for mapping. C++ hasn't. Java has annotations allowing to control an object mapper's behaviour. C++ hasn't. Java is said to have no pointers. But *all* object references can be *null*, nicely mapping to JSON null values. C++ has kind of these, too, but you need to use them explicitly. Java has a garbage collector. C++ has destructors and smart pointers, not always inferior.

It's obvious you can't provide anything as automated and transparent for C++ as Jackson, which can make sense of any POJO (Plain Old Java Object) on its own. JXXON attempts to come close, however, allowing object mapping with a minimum amount of clutter, and allowing serializable classes to still look like C++ classes. 

In conjunction with [JXXRS](https://github.com/jxx-project/JXXRS) it helps building JSON REST clients with C++ almost es easily as with JAX-RS and Jackson.

## License

Free Software, licensed under the [Boost Software License](https://spdx.org/licenses/BSL-1.0).

## Why is it named "JXXON"?

Phonetical overlay of "CXX", the make utility macro for C++, and "Jackson".
