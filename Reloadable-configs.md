This process can be applied to both single-file and resource tree configs.
When creating the config, replace ```SimpleResources.config(...)``` with ```SimpleResources.reloadableCofig(...)```
or ```SimpleResources.resourceTree(...)``` with ```SimpleResources.reloadableResourceTree(...)```

This config is very similar to its non-reloadable counterpart, but it allows reloading.
The parameters required for creating it are the same, but it returns a ```ReloadableResourceKey```
```
ReloadableResourceKey<List<Item>> specialItems = Configs.simpleReloadable(Identifier.of(MOD_ID, "special_items"), List::of, Registries.ITEM.getCodec().listOf());
```
It also has an overloaded method for adding a reload listener which gets invoked when the config gets reloaded (includes first load).
```
Consumer<List<Item>> reloadListener = items -> System.out.println("Reloaded my special items");
ReloadableResourceKey<List<Item>> specialItems = SimpleResources.simpleReloadable(Identifier.of(MOD_ID, "special_items"), List::of, Registries.ITEM.getCodec().listOf(), reloadListener);
```
The ```ReloadableResourceKey``` can be used to get the currently loaded value.
```
List<Item> loadedSpecialItems = specialItems.getValue();
```
This config gets loaded once on game launch and every time it is forced to reload either by using the /reloadConfigs
or /reloadServerConfigs based on the environment. The ```reload()``` method can also be used to force a reload of
the config. Reloading requires a ```Consumer<Exception>``` which gets invoked when an exception is thrown during the reload.
```
Consumer<Exception> errorHandler = exception -> System.out.println("Error while reloading special items " + exception.getMessage());
specialItems.reload(errorHandler);
```