Using different file formats (such as ```toml``` or ```yml```) is not supported by default, but they can be added.

As of 2.1.0 the following addons are supported and any registered ops also work for default minecraft resources
- [Toml Resources](https://github.com/Yorick-06/TomlResources)
- [YAML Resources](https://github.com/Yorick-06/YAMLResources)

## Registering the entrypoint
To make sure the file extensions are registered before a config is loaded, the registration of custom extensions needs to be done through entrypoints. In your ```fabric.mod.json ```
```
"entrypoints": {
  "main": [
    (...)
  ],
  "client": [
    (...)
  ],
  "simple-resources:file_type": [
    "com.example.FormatClass"
  ]
}
```
The specified class must implement the ```cz.yorick.api.FileTypeInitializer``` interface. This interface will require you to override 4 methods.

T is the base class of your format (json uses ```JsonElement```)
```
T read(Reader reader) throws Exception;
```
Reads data from the reader, can throw an exception if something goes wrong
```
void write(Writer writer, T data) throws Exception;
```
Writes the data to the writer, can throw an exception if something goes wrong
```
DynamicOps<T> getOps();
```
Returns the ```DynamicOps``` instance used to parse codecs
```
String getExtension();
```
Returns the file extension without a ```.``` (```json```, not ```.json```)

You can also check the source for both [Toml Resources](https://github.com/Yorick-06/TomlResources) and [YAML Resources](https://github.com/Yorick-06/YAMLResources) for an example.

The registered extension is supported for anything serialized/deserialized by this mod, this includes files in the config
directory, but also files from data packs and resource packs. It also supports combinations of files - the same data pack
resource can be specified in a .json file or your custom registered ops and both will get loaded. Might also work for some
other mods if they use the minecraft ```JsonDataLoader``` class to parse their resources but it is not supported.
