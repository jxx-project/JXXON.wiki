All classes to be used with JXXON must

 * publically inherit from JXXON::Serializable and implement its virtual member `toJson()` and
 * provide a constructor accepting a `const JXXON::Json&` argument and
 * provide a default constructor (can be omitted when class is only referred via std::shared_ptr in other serializable classes) and
 * declare all members of type `T` to be (de)serialized either directly as `T`, or as `std::shared_ptr<T>`.

### Supported basic data types

 * `std::string`
 * `int`
 * `unsigned int`
 * `std::int64_t`
 * `std::uint64_t`
 * `std::intmax_t`
 * `std::uintmax_t`
 * `float`
 * `double`
 * `bool`

### Arrays and maps

JXXON provides container template classes, derived from most commonly used, [Polymorphic decorated](https://github.com/jxx-project/Polymorphic) C++ standard containers. While the base classes are doing the container work, JXXON subclasses are adding the ingredients for serializability from [How to use](#How-to-use).

JXXON container          | Delegate class
-------------------------|--------------------------------------------------------
`JXXON::Vector<T>`       | `std::vector<T>`
`JXXON::List<T>`         | `std::list<T>`
`JXXON::Map<T>`          | `std::map<std::string, T>`
`JXXON::UnorderedMap<T>` | `std::unordered_map<std::string, T>`

JXXON containers can be used as member types of objects, or directly as top level serializable data types. Type `T` can be any from [supported basic data types](#supported-basic-data-types), as well as serializable types like objects or other JXXON containers.

### JSON null values

For exact mapping of JSON documents including null values, a representation of nullable fields in the domain of C++ objects is required. JXXON utilizes `std::shared_ptr` for this purpose. They can *optionally* be applied in combination with all supported basic or serializable data types, including as elements of containers.

When deserialization encounters a null value for any type `T`, it's mapped to

 * the null pointer, if the corresponding field or element type is `std::shared_ptr<T>`,
 * the default constructed value `T()`, if the corresponding field or element type is `T`.

Examples for the latter, i.e. default constructed non-nullable substitutes:

 * `{"stringValue":null}` becomes `{"stringValue":""}`
 * `{"boolVector":null}` becomes `{"boolVector":[]}`
 * `[1,null,3]` becomes `[1,0,3]`

It depends on your application, whether these substitutions are acceptable and make sense in your domain. If they don't, use shared pointers.

### `Json` mapper object operations

 * Read from `std::istream`, using operator `>>`.
 * Write to `std::ostream`, using operator `<<`.
 * Convert to `std::string` using the member function `toString()`.
 * Construct from `std::string` argument.
 * Use to construct `JXXON::Serializable` objects.

### Examples

```
#include "JXXON/Serializable.h"
#include <string>

struct SampleObject : public JXXON::Serializable {

	// Deserializing constructor
	SampleObject(const JXXON::Json &json) :
		stringProp(json.get<decltype(stringProp)>("string_prop_name")),
		unsignedIntProp(json.get<decltype(unsignedIntProp)>("unsigned_int_prop_name")),
		boolProp(json.get<decltype(boolProp)>("bool_prop_name"))
	{
	}

	// Serializing virtual function
	virtual JXXON::Json toJson() const override
	{
		JXXON::Json json;
		json.set("string_prop_name", stringProp);
		json.set("unsigned_int_prop_name", unsignedIntProp);
		json.set("bool_prop_name", boolProp);
		return json;
	}

	// Corresponding members all non-nullable
	std::string stringProp;
	unsigned int unsignedIntProp;
	bool boolProp;

};
```

Admitted: this is slightly more boilerplate code than an annotated class would be. But the pattern is simple and stupid enough to remain readable. And it doesn't even look too hard to be auto-generated from JSON schema input.

Objects may of course be nested:

```
struct Outer : public JXXON::Serializable {

	Outer(const JXXON::Json &json) :
		innerObject(json.get<decltype(innerObject)>("inner_object_prop_name"))
	{
	}

	virtual JXXON::Json toJson() const override
	{
		JXXON::Json json;
		json.set("inner_object_prop_name", innerObject);
		return json;
	}

	// Let's use a nullable field for the inner object
	std::shared_ptr<SampleObject> innerObject;

};
```
