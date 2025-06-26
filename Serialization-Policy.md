# Overview

Serialization and Deserialization in iopipe is done via the `serialize` module. This module contains the entry points `serialize` and `deserialize`. The library offers multiple mechanisms to customize how serialization should be performed, with reasonable defaults.

# Serialization

Serialization is done by converting data (structs/classes, etc) into valid json or json5 to be sent to an output pipe.

Currently, all serialization is determined by the item itself, along with default serialization functions.

jsoniopipe handles the following types:
| D Type | Examples | Description | Relevant UDAs |
| ------ | -------- | ----------- | ------------- |
| null type | `typeof(null)` | Serialized as `null`. | |
| numbers | `int`, `float` | Serialized as a JSON number as appropriate. | |
| booleans | `bool` | Serialized as `true` or `false` | |
| strings | `string`, `char[]`, `const(wchar)[]` | Serialized to a JSON compliant string, inserting escapes where needed. | |
| arrays | `int[]`, `string[]`, `float[5]` | Serialized via a JSON array, items serialized recursively | |
| input range | `Chain!(int[], int[])` | Serialized as JSON array, items serialized recursively | |
| enums  | `enum X { a, b}` | Serialized as the name of the enum. | `enumBaseType`|
| AAs with string-like key | `int[string]` | Serialized as a JSON object, with the key translated to a string field name, and the value serialized recursively | |
| `Nullable!T` | `Nullable!int`, `Nullable!string` | Serialized as `null` or a value recursively. | |
| `JSONValue!Char` | `JSONValue!Char` | Direct representation of JSON, serialized as specified. | `extras` |
| struct not covered above | `struct Point { int x, y; }` | Serialized as a JSON object, with field names mapped and values serialized recursively. Can be customized with a `toJSON` member function. | `IgnoredMembers`, `serializeAs`, `extras`, `ignore`, `alternateName` |
| class or interface | `class Point { int x, y; }` | If null, serialized as `null`. Otherwise, serialized as a JSON object, with field names mapped and values serialized recursively. Can be customized with a `toJSON` member function. | `IgnoredMembers`, `serializeAs`, `extras`, `optional`, `ignore`, `alternateName` |

## Serialization with policy

A policy can be provided to customize the behavior of serialization.

Details TBD.

# Deserialization

Deserialization is the population or generation of a D type given an input JSON or JSON5 stream. First the stream is parsed into JSON tokens. The stream of tokens is then passed to the deserializer.

The process is not driven by the incoming data but by the type being deserialized. The input stream may determine how types get serialized, but the ultimate determination is by the type. In other words, the *type* defines how it is deserialized, and the input stream is expected to conform to this design.

By default, deserialization happens according to the following rules:

| D Type | Examples | Description | Relevant UDAs |
| ------ | -------- | ----------- | ------------- |
| null type | `typeof(null)` | Deserializes a `null` token. | |
| numbers | `int`, `float` | Deserializes a number token. | |
| booleans | `bool` | Deserializes a `true` or `false` token. | |
| strings | `string`, `char[]`, `const(wchar)[]` | Deserializes a JSON string token. Makes a copy if the input stream window differs in type | |
| arrays | `int[]`, `string[]`, `float[5]` | Deserializes a JSON array recursively. | |
| enums  | `enum X { a, b}` | Deserializes a string converted to the enum. | `enumBaseType`|
| AAs with string-like key | `int[string]` | Deserializes a JSON object recursively, with the key translated from a JSON string field name | |
| `Nullable!T` | `Nullable!int`, `Nullable!string` | Deserializes `null` as `T.init`, or a value recursively. | |
| `JSONValue!Char` | `JSONValue!Char` | Deserialized from any valid JSON token stream. | `extras` | 
| struct not covered above | `struct Point { int x, y; }` | Deserialized from a JSON object, with field names mapped and values serialized recursively. Can be customized with a `fromJSON` static member function. | `IgnoredMembers`, `serializeAs`, `extras`, `ignore`, `alternateName` |
| class or interface | `class Point { int x, y; }` | If token is `null`, set to `null`. Otherwise, derialized from a JSON object, with field names mapped and values serialized recursively. Can be customized with a `fromJSON` static member function. | `IgnoredMembers`, `serializeAs`, `extras`, `optional`, `ignore`, `alternateName` |

## Deserialization with Policy

A deserialization policy can be used to customize all aspects of deserialization. A user can specify how to deserialize types, including types they do not control (and therefore cannot add special `toJSON` or `fromJSON` hooks).

A policy is comprised of 2 sets of functions, along with any data that it might need over the entire serialization. What is included is entirely up to the implementor of the policy. The design of the policy system is such that you only have to define custom handlers, you should not have to define default handlers of any kind.

### The dispatch template

All calls should be done via the `dispatch` template. The `dispatch` template provides a fallback mechanism if a policy does not define a handler for the function call. This way, you do not need to redefine any defaults in your code.

The template is needed because we need to have a slightly different behavior than default overload sets. If the hook is defined in your policy, it should call the hook. Otherwise it should call the default implementation. The reason we can't do it via overloading is because an overload set might occlude default functions, and we don't want to have to alias them in or implement shims.

So instead of calling `deserializeImpl(jt, item, policy)` you would call `dispatch!"deserializeImpl"(jt, item, policy)`. The template will call the appropriate function where defined.

### Implementation Hooks

A `deserializeImpl` member function in a policy is used if it accepts the type being deserialized. The signature for all `deserializeImpl` functions must have a signature like:
```d
void deserializeImpl(T, JT)(ref JT tokenizer, ref T item);
```
The type itself need not be templated, but you should always accept the tokenizer via template, as iopipes can be built in any fashion.

The function is responsible for deserializing the item using the tokenizer provided. All details of how this is done is left up to the policy object.

Typically, the implementation should call one of the processor hooks listed below. However, this is not strictly necessary and it's always possible to override this behavior.

If one decides not to use a processor function, they should make sure to properly deal with any errors in the JSON structure the same as the regular processor functions do.

### Processor Functions

A processor function follows the structure of the JSON tokens to call your policy's handlers. There is a processor function for each value type of a JSON input stream. When the item being deserialized expects the stream to provide a specific JSON item, you should call the appropriate function.

Each of these functions accept a value to deserialize. While processing the JSON input stream, the policy object is dispatched with the type, along with a callback of the form `onXXX`. The following callbacks are used:

* Object : `deserializeObject`
* Array -> `deserializeArray`
* string -> `deserializeString`
* number -> `deserializeNumber`
* boolean -> `deserializeBoolean`
* null -> `deserializeNull`