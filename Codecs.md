### [ClassFieldsCodec](ClassFieldsCodec)
### CodecUtils
```
Codec<MyEnum> codec = CodecUtils.enumCodec(MyEnum.class)
```
Creates a codec for an enum class. Serialization/deserialization is done with ```name()``` and ```valueOf(String)```
```
Codec<MyEnum> codec = CodecUtils.caseConvertingEnum(MyEnum.class)
```
Creates a codec for an enum class. Serialization/deserialization is done with ```name().toLowerCase()``` and ```valueOf(String.toUpperCase())```
```
CodecUtils.unboundedMap()
```
and
```
CodecUtils.dispatchedMap()
```
Have a similar purpose to their minecraft equivalent but they extend mojangs ```MapCodec``` so they can be used with ```Codec.dispatch()``` or as a
part of another map codec. This also means that you have to specify the keys which the map is supposed to look for.

### MappedAlternativeCodecs
Defines a main codec (used for serialization) which is tried first, if that fails the next is tried, if that fails than the next and so on.
For each alternative codec a converter to the main value is required.

If you are creating the codec directly (```new MappedAlternativeCodec(...)```) keep in mind that the first codec is the serialization codec and needs to be added to the list of options for deserialization manually.
