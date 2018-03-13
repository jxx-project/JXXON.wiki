# namespace `JXXON` {#namespaceJXXON}

[JXXON](#namespaceJXXON) root namespace.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`JXXON::Error`](#structJXXON_1_1Error) | [JXXON](#namespaceJXXON) exception.
`struct `[`JXXON::Json`](#structJXXON_1_1Json) | Main object mapper class.

# struct `JXXON::Error` {#structJXXON_1_1Error}

```
struct JXXON::Error
  : public runtime_error
```  

[JXXON](#namespaceJXXON) exception.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Error`](#structJXXON_1_1Error_1ab77a94b4a1266549f0b7637dab8f4627)`(const std::string & what)` | Construct exception for error described by what.
`public virtual  `[`~Error`](#structJXXON_1_1Error_1acbb3a318cc6538a9d23bc9d94eaf7973)`()` | 

## Members

#### `public  `[`Error`](#structJXXON_1_1Error_1ab77a94b4a1266549f0b7637dab8f4627)`(const std::string & what)` {#structJXXON_1_1Error_1ab77a94b4a1266549f0b7637dab8f4627}

Construct exception for error described by what.

#### `public virtual  `[`~Error`](#structJXXON_1_1Error_1acbb3a318cc6538a9d23bc9d94eaf7973)`()` {#structJXXON_1_1Error_1acbb3a318cc6538a9d23bc9d94eaf7973}

# struct `JXXON::Json` {#structJXXON_1_1Json}

Main object mapper class.

Produced as output of toJson() on serialization. Consumed as constructor parameter for serializable classes on deserilization.

Example:

```cpp
struct Sample : public JXXON::Serializable
{
    Sample()
    {
    }

    Sample(const JXXON::Json &json) : value(json.get<std::string>("sampleProperty"))
    {
    }

    virtual JXXON::Json toJson() const override
    {
        JXXON::Json json;
        json.set("sampleProperty", value);
        return json;
    }

    std::string value;
};
```

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Json`](#structJXXON_1_1Json_1ae5dbdb1aa474891caa41fbc793565a7f)`()` | Default constructor. Creates a [Json](#structJXXON_1_1Json) object representing the null value.
`public  `[`Json`](#structJXXON_1_1Json_1ab723ec2fd4d79a16a7b8e3878f301715)`(const `[`Json`](#structJXXON_1_1Json)` & other) = delete` | 
`public `[`Json`](#structJXXON_1_1Json)` & `[`operator=`](#structJXXON_1_1Json_1a378330fdc5c12a919a8f249aa3f81f28)`(const `[`Json`](#structJXXON_1_1Json)` & other) = delete` | 
`public  `[`Json`](#structJXXON_1_1Json_1a207ea7a03a6e1776394bcab4ce03c28f)`(`[`Json`](#structJXXON_1_1Json)` && other)` | Move constructor.
`public  `[`Json`](#structJXXON_1_1Json_1ab8a922865d8e0fe48c725544429f6252)`(const std::string & document)` | Constructor parsing [Json](#structJXXON_1_1Json) value from string document.
`public `[`Json`](#structJXXON_1_1Json)` & `[`operator=`](#structJXXON_1_1Json_1a04eea3da0e4fb821eeb63f71289c6a06)`(`[`Json`](#structJXXON_1_1Json)` && other)` | Move assignment operator.
`public  `[`~Json`](#structJXXON_1_1Json_1a8377d5e62e4815b40ca7d8f847840d0f)`()` | 
`public bool `[`isNull`](#structJXXON_1_1Json_1a92e41cff64c08fb97a6e22c93afeda7e)`() const` | Return true if object is representing a null value.
`public std::string `[`toString`](#structJXXON_1_1Json_1a3c3cf793d72e4a025e76a8cc64bc887a)`() const` | Return [Json](#structJXXON_1_1Json) value as string.
`public template<typename T>`  <br/>`inline T `[`get`](#structJXXON_1_1Json_1a8d2742c1516796fd23ba81e1887044f8)`(const std::string & name) const` | Return property of type T with name from [Json](#structJXXON_1_1Json) object.
`public template<typename T>`  <br/>`inline void `[`set`](#structJXXON_1_1Json_1a31c284ee52ada53bde00ce75bcdc3562)`(const std::string & name,const T & value)` | Set property of type T with name in [Json](#structJXXON_1_1Json) object.

## Members

#### `public  `[`Json`](#structJXXON_1_1Json_1ae5dbdb1aa474891caa41fbc793565a7f)`()` {#structJXXON_1_1Json_1ae5dbdb1aa474891caa41fbc793565a7f}

Default constructor. Creates a [Json](#structJXXON_1_1Json) object representing the null value.

#### `public  `[`Json`](#structJXXON_1_1Json_1ab723ec2fd4d79a16a7b8e3878f301715)`(const `[`Json`](#structJXXON_1_1Json)` & other) = delete` {#structJXXON_1_1Json_1ab723ec2fd4d79a16a7b8e3878f301715}

#### `public `[`Json`](#structJXXON_1_1Json)` & `[`operator=`](#structJXXON_1_1Json_1a378330fdc5c12a919a8f249aa3f81f28)`(const `[`Json`](#structJXXON_1_1Json)` & other) = delete` {#structJXXON_1_1Json_1a378330fdc5c12a919a8f249aa3f81f28}

#### `public  `[`Json`](#structJXXON_1_1Json_1a207ea7a03a6e1776394bcab4ce03c28f)`(`[`Json`](#structJXXON_1_1Json)` && other)` {#structJXXON_1_1Json_1a207ea7a03a6e1776394bcab4ce03c28f}

Move constructor.

#### `public  `[`Json`](#structJXXON_1_1Json_1ab8a922865d8e0fe48c725544429f6252)`(const std::string & document)` {#structJXXON_1_1Json_1ab8a922865d8e0fe48c725544429f6252}

Constructor parsing [Json](#structJXXON_1_1Json) value from string document.

#### `public `[`Json`](#structJXXON_1_1Json)` & `[`operator=`](#structJXXON_1_1Json_1a04eea3da0e4fb821eeb63f71289c6a06)`(`[`Json`](#structJXXON_1_1Json)` && other)` {#structJXXON_1_1Json_1a04eea3da0e4fb821eeb63f71289c6a06}

Move assignment operator.

#### `public  `[`~Json`](#structJXXON_1_1Json_1a8377d5e62e4815b40ca7d8f847840d0f)`()` {#structJXXON_1_1Json_1a8377d5e62e4815b40ca7d8f847840d0f}

#### `public bool `[`isNull`](#structJXXON_1_1Json_1a92e41cff64c08fb97a6e22c93afeda7e)`() const` {#structJXXON_1_1Json_1a92e41cff64c08fb97a6e22c93afeda7e}

Return true if object is representing a null value.

#### `public std::string `[`toString`](#structJXXON_1_1Json_1a3c3cf793d72e4a025e76a8cc64bc887a)`() const` {#structJXXON_1_1Json_1a3c3cf793d72e4a025e76a8cc64bc887a}

Return [Json](#structJXXON_1_1Json) value as string.

#### `public template<typename T>`  <br/>`inline T `[`get`](#structJXXON_1_1Json_1a8d2742c1516796fd23ba81e1887044f8)`(const std::string & name) const` {#structJXXON_1_1Json_1a8d2742c1516796fd23ba81e1887044f8}

Return property of type T with name from [Json](#structJXXON_1_1Json) object.

#### `public template<typename T>`  <br/>`inline void `[`set`](#structJXXON_1_1Json_1a31c284ee52ada53bde00ce75bcdc3562)`(const std::string & name,const T & value)` {#structJXXON_1_1Json_1a31c284ee52ada53bde00ce75bcdc3562}

Set property of type T with name in [Json](#structJXXON_1_1Json) object.

# struct `JXXON::Json::Array` {#structJXXON_1_1Json_1_1Array}

```
struct JXXON::Json::Array
  : public ArrayBase< T, Base >
  : public JXXON::Json::Serializable
```  

Extension of Base<T> implementing [JXXON::Serializable](#namespaceJXXON_1a36c6fb970503bc728d050a58c542a7de). Use alias templates [JXXON::Vector](#namespaceJXXON_1a361f550f80241865150f5ba80dfff2e5) and [JXXON::List](#namespaceJXXON_1a215ed476ef12a5dd6cfd07538057219d) for referring actual instantiations.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Array`](#structJXXON_1_1Json_1_1Array_1a37d4c2271f457b0704ce00d0f917ae8b)`()` | 
`public inline  `[`Array`](#structJXXON_1_1Json_1_1Array_1acc85bb549882a620b064560fcf4509c4)`(const `[`Json`](#structJXXON_1_1Json)` & json)` | Construct array from [Json](#structJXXON_1_1Json) object.
`public inline virtual `[`Json`](#structJXXON_1_1Json)` `[`toJson`](#structJXXON_1_1Json_1_1Array_1a538c3bfb00aa31770f24492b125eae97)`() const` | Return [Json](#structJXXON_1_1Json) object.

## Members

#### `public inline  `[`Array`](#structJXXON_1_1Json_1_1Array_1a37d4c2271f457b0704ce00d0f917ae8b)`()` {#structJXXON_1_1Json_1_1Array_1a37d4c2271f457b0704ce00d0f917ae8b}

#### `public inline  `[`Array`](#structJXXON_1_1Json_1_1Array_1acc85bb549882a620b064560fcf4509c4)`(const `[`Json`](#structJXXON_1_1Json)` & json)` {#structJXXON_1_1Json_1_1Array_1acc85bb549882a620b064560fcf4509c4}

Construct array from [Json](#structJXXON_1_1Json) object.

#### `public inline virtual `[`Json`](#structJXXON_1_1Json)` `[`toJson`](#structJXXON_1_1Json_1_1Array_1a538c3bfb00aa31770f24492b125eae97)`() const` {#structJXXON_1_1Json_1_1Array_1a538c3bfb00aa31770f24492b125eae97}

Return [Json](#structJXXON_1_1Json) object.

# struct `JXXON::Json::Map` {#structJXXON_1_1Json_1_1Map}

```
struct JXXON::Json::Map
  : public MapBase< T, Base >
  : public JXXON::Json::Serializable
```  

Extension of Base<std::string, T> implementing [JXXON::Serializable](#namespaceJXXON_1a36c6fb970503bc728d050a58c542a7de). Use alias templates [JXXON::Map](#namespaceJXXON_1a8884fc32318a86ab6befda622db1294b) and [JXXON::UnorderedMap](#namespaceJXXON_1a53d42e14af8068324ecf9a2c72fdf045) for referring actual instantiations.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Map`](#structJXXON_1_1Json_1_1Map_1aa65495482c8628a5873254e98e302300)`()` | 
`public inline  `[`Map`](#structJXXON_1_1Json_1_1Map_1aab4eb3e86d9a740c19b4750111e74b55)`(const `[`Json`](#structJXXON_1_1Json)` & json)` | Construct map from [Json](#structJXXON_1_1Json) object.
`public inline virtual `[`Json`](#structJXXON_1_1Json)` `[`toJson`](#structJXXON_1_1Json_1_1Map_1a891607c9012e2adc23061c09860cd319)`() const` | Return [Json](#structJXXON_1_1Json) object.

## Members

#### `public inline  `[`Map`](#structJXXON_1_1Json_1_1Map_1aa65495482c8628a5873254e98e302300)`()` {#structJXXON_1_1Json_1_1Map_1aa65495482c8628a5873254e98e302300}

#### `public inline  `[`Map`](#structJXXON_1_1Json_1_1Map_1aab4eb3e86d9a740c19b4750111e74b55)`(const `[`Json`](#structJXXON_1_1Json)` & json)` {#structJXXON_1_1Json_1_1Map_1aab4eb3e86d9a740c19b4750111e74b55}

Construct map from [Json](#structJXXON_1_1Json) object.

#### `public inline virtual `[`Json`](#structJXXON_1_1Json)` `[`toJson`](#structJXXON_1_1Json_1_1Map_1a891607c9012e2adc23061c09860cd319)`() const` {#structJXXON_1_1Json_1_1Map_1a891607c9012e2adc23061c09860cd319}

Return [Json](#structJXXON_1_1Json) object.

# struct `JXXON::Json::Serializable` {#structJXXON_1_1Json_1_1Serializable}

Interface implemented by (de)serializable classes. Preferrably use the type alias [JXXON::Serializable](#namespaceJXXON_1a36c6fb970503bc728d050a58c542a7de) for implementations.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Json`](#structJXXON_1_1Json)` `[`toJson`](#structJXXON_1_1Json_1_1Serializable_1a4a1444d1af30166eeeff1e8547bc4647)`() const` | Return [Json](#structJXXON_1_1Json) object.
`public inline virtual  `[`~Serializable`](#structJXXON_1_1Json_1_1Serializable_1ab889a64629d24266078d0edfc621478b)`()` | 

## Members

#### `public `[`Json`](#structJXXON_1_1Json)` `[`toJson`](#structJXXON_1_1Json_1_1Serializable_1a4a1444d1af30166eeeff1e8547bc4647)`() const` {#structJXXON_1_1Json_1_1Serializable_1a4a1444d1af30166eeeff1e8547bc4647}

Return [Json](#structJXXON_1_1Json) object.

#### `public inline virtual  `[`~Serializable`](#structJXXON_1_1Json_1_1Serializable_1ab889a64629d24266078d0edfc621478b)`()` {#structJXXON_1_1Json_1_1Serializable_1ab889a64629d24266078d0edfc621478b}

Generated by [Moxygen](https://sourcey.com/moxygen)