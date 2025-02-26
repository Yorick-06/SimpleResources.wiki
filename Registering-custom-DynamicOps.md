Using different file formats (such as ```toml``` or ```yml```) is not supported by default, but they can be added.
The arguments for this method are:

- T is the base class of your format (json uses ```JsonElement```)
- The file extension of this format
- The DynamicOps instance of your format 
- A Function which receives a reader of the input data and returns T
- A BiConsumer which writes the received T into the File
```
SimpleResources.registerOps(String fileExtension, DynamicOps<T> ops, Function<Reader, T> readerParser, BiConsumer<File, T> writer);
```
Json is registered with
```
registerOps("json", JsonOps.INSTANCE, JsonParser::parseReader, CodecResourceReadWriter::writeJson);
```
The registered extension is supported for anything serialized/deserialized by this mod, this includes files in the config
directory, but also files from data packs and resource packs. It also supports combinations of files - the same data pack
resource can be specified in a .json file or your custom registered ops and both will get loaded.
