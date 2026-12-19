# Codecs and Modules

Each representation has its own module with a codec and a Jackson 2 module.

| Module | Codec | Jackson module |
|--------|-------|----------------|
| `jsenml-json-jackson2` | `JacksonSenmlJsonCodec` | `SenmlJsonJacksonModule` |
| `jsenml-cbor-jackson2` | `JacksonSenmlCborCodec` | `SenmlCborJacksonModule` |

Classes are in the packages `io.github.jsenml.json.jackson2` and `io.github.jsenml.cbor.jackson2`.

## Backend selection

The codecs are registered as the provider `jackson2` with priority 4000. Select it by name:

```java
SenmlJsonCodec json = SenmlJson.jsonCodec("jackson2");
SenmlCborCodec cbor = SenmlCbor.cborCodec("jackson2");
```

When another backend with a higher priority is on the classpath, the entry points use that one by default, so select
`jackson2` by name.

## Own mappers

A codec created with a mapper registers the SenML module on a copy of it, so the given one is not modified:

```java
SenmlJsonCodec json = new JacksonSenmlJsonCodec(myObjectMapper);
SenmlCborCodec cbor = new JacksonSenmlCborCodec(myCborObjectMapper);
```

To read and write packs inside your own types, register the module on your mapper:

```java
ObjectMapper jsonMapper = JsonMapper.builder().addModule(new SenmlJsonJacksonModule()).build();
ObjectMapper cborMapper = CBORMapper.builder().addModule(new SenmlCborJacksonModule()).build();
```

Only `SenmlJsonJacksonModule` is discovered by `findAndAddModules()`. Each representation needs its own module on its
own mapper, and a JSON module registered on a CBOR mapper would write the wrong representation.

## Representations

*   **JSON:** labels as text keys, numbers without trailing zeros, the data value as an unpadded base64url string.
*   **CBOR:** registered labels as integer keys, numbers in their most compact exact form, the data value as a byte string
    and extensions under text-string keys.

Both follow the rules of [RFC 8428](https://www.rfc-editor.org/rfc/rfc8428), described in the
[JSenML Facade wiki](https://github.com/jsenml/jsenml-facade/wiki/Representations).
