# Overview

Serialization and Deserialization in iopipe is done via the `serialize` module. This module contains the entry points `serialize` and `deserialize`. The library offers multiple mechanisms to customize how serialization should be performed, with reasonable defaults.

## Serialization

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

### Serialization with policy

A policy can be provided to customize the behavior of serialization.

Details TBD.

## Deserialization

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
| class or interface | `class Point { int x, y; }` | If token is `null`, set to `null`. Otherwise, derialized from a JSON object, with field names mapped and values serialized recursively. Can be customized with a `fromJSON` member function. | `IgnoredMembers`, `serializeAs`, `extras`, `optional`, `ignore`, `alternateName` |