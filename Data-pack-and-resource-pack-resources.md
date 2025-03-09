This registers a new data pack / resource pack resource using fabrics api. Can be simplified with a [SimleReloadableRegistry](SimpleRegistry-and-SimpleDynamicRegistry).

Adding a data pack resource
- The identifiers namespace should be your mod id, the path is the resource name - such as minecrafts "tags" or "advancement"
- The codec is the codec used for loading a single file in the data pack.
- Dependencies - a varargs argument present in all method overloads at the end, allows you to specify resources which need to be loaded before this resource can be loaded
- The loaded values are stored as a ```Map``` with ```Identifier``` as a key and the value loaded from that file.
  The identifiers namespace is the namespace under which it was specified in the data pack, the path is the path to the
  file excluding the resource name.
- Gets reloaded every time data packs get reloaded (world load, /reload command).
```
ResourceKey<Map<Identifier, List<Item>>> itemCollections = SimpleResources.datapackResource(Identifier.of(MOD_ID, "item_collections"), Registries.ITEM.getCodec().listOf());
```
It also has an overloaded method for adding a reload listener which gets invoked when data packs gets reloaded.
```
Consumer<Map<Identifier, List<Item>>> reloadListener = collections -> System.out.println("Loaded " + collections.size() + " item collections.");
ResourceKey<Map<Identifier, List<Item>>> itemCollections = SimpleResources.datapackResource(Identifier.of(MOD_ID, "item_collections"), Registries.ITEM.getCodec().listOf(), reloadListener);
```
The ```ResourceKey``` can be used to get the currently loaded values.
```
Map<Identifier, List<Item> loadedCollections = itemCollections.getValue();
```

Adding a resource pack resource is the same as adding a data pack resource, but loads from a resource pack and reloads when resource packs reload.
For registering use
```
SimpleResources.resourcepackResource(...);
```