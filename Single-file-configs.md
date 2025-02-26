A simple config can be created just by specifying an id, a default value factory, and a codec.

- The identifier is used for creating the path, the namespace of the identifier should be your mod id, since the file will
  be stored in ```config/identifier_namespace/```. The identifier's path is the name, but it can include ```/``` to act
  as a directory separator. If the path does not specify the file extension the ```.json``` extension is used. Custom 
  extensions can also be used, but ```DynamicOps``` for them need to be registered. By default, only ```.json```
  files are supported. 
- The default value factory is invoked any time the config cannot be loaded, either due to an exception while loading the
  config, or because the file is missing. If the file is missing it is created and the default value is written into it.
- The codec is just the codec used to serialize the config class.
```
List<Item> specialItems = SimpleResources.config(Identifier.of(MOD_ID, "special_items"), List::of, Registries.ITEM.getCodec().listOf());
```
This config gets loaded once on game launch.