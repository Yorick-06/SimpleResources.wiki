# SimleRegistry
SimpleRegistry is basically a BiMap with additional ```Codec``` functionality. The codec can be accessed with ```getCodec()``` and it will attempt to parse the presented data as the key, and use the internal map to convert it to a value.

# SimpleDynamicRegistry
extends ```SimpleRegistry```, disables the manual registration but adds the ```reload()``` method which allows you replace all currently loaded values.
It has two helper methods
```
SimpleDynamicRegistry<Identifier, T> ofDatapackResource(Identifier id, Codec<T> codec)
```
and
```
SimpleDynamicRegistry<Identifier, T> ofResourcepackResource(Identifier id, Codec<T> codec)
```
which create a ```SimpleDynamicRegistry```, registers a resource and handles automatic reloading of the registry when the resource gets reloaded.