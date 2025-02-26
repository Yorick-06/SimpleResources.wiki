A resource tree config works similarly to a data pack or resource pack resource - it goes through the specified directory and
all its subdirectories and tries to load every file it finds. The main reason to use this instead of a data
pack or resource pack resource is that it gets loaded immediately after getting created, which is much earlier in the loading
process than a data pack or a resource pack. This allows the values from those files to impact things such as registries.

- The identifier points to a directory, not a file - otherwise the same rules as when creating a simple config apply
- It does not require a default factory, since if the file throws an error, it will just not get added to the loaded files.
- The loaded value gets returned as a ```Map``` where the key is a ```String``` representing the file path and the value
  is the value which was loaded from the file at that path.
```
Map<String, List<Item>> itemCollections = SimpleResources.resourceTree(Identifier.of(MOD_ID, "item_collections"), Registries.ITEM.getCodec().listOf());
```
It gets loaded once on game launch, if the specified directory is missing, it gets created - but no files are created.