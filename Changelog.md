## Release - 2.3.0 17/9/2025
- ResourceUtil now executes commands with permission level 4 instead of 2
- ClassFieldsCodec now supports records, also has new helper methods which allow you to ommit the default constructor or class
- ClassFieldsCodec now tries to return a partial result when possible
introduced a command for repairing configs which takes the partial result after parsing and writes it back to the file, hoping that any missing fields have been filled with default values (useful when a new version adds a field to a config, user does not need to delete the file or try to figure out which value is missing)

## Release - 2.2.1 29/3/2025
- Adds the option to add other data/resource pack resources as dependencies to your resources
- Switched to an entrypoint system when registering custom extensions which ensures all custom file types are registered before any config is loaded

## Release - 2.2.0 8/3/2025
- Added a config which contains the users preferred extension and an option to send datapack reload errors as feedback to the user
- Config file extensions are no longer specified when creating the config, but the users preferred extension is used
- When using the /reload command, the errors from loading datapacks are now sent to the user which used /reload (similarly to how /simpleResources reload  does) - can be disabled in the config
- Changed the /reloadConfig and /reloadServerConfig to /simpleResources and /simpleResourcesServer, now allows converting configs between different file types using /simpleResources convert
- Fixed an error when which caused the generation of a config with a non-json extension to fail

## Release - 2.1.0 3/3/2025
- Extra formats registered with registerDynamicOps() can now be used for minecraft resources
- ClassFieldsCodec now allows null values
- ResourceReadWriter now includes WrapperLookup, ops are wrapped with registry ops if loading from a datapack/resourcepack context
- registerDynamicOps now takes OpsReader and OpsWriter instead of a Function and BiConsumer this allows you to reference methods which have an exception in their signature
- Changed a bunch of catch(Exception) to catch(Throwable) to make sure all problems get caught and do not cause problems somewhere else
- Added JacksonOps to allow for easy registration of file types for libraries based on jackson
- Changed the mod id from simleresources to simple-resources

## Release - 2.0.0 - 27/2/2025
- Added SimpleRegistry and SimpleDynamicRegistry which help with managing loaded resources
- Added methods for suggesting command arguments and executing commands and functions to ResourceUtils
- Renamed the Optional annotation to OptionalField to prevent problems when using java.util.Optional and moved annotations to their own package
- The ClassFieldsCodec can now return a MapCodec
- Added MappedAlternativeCodecs which allows you to create a codec with a default codec and any number of alternative codecs with converters to the previously specified value to be used when the first one fails. Similar to Codec.either() but for cases where you would need to stack Codec.either()
- Added CodecUtils which include methods for creating enum codecs and a dispached map codec which returns a MapCodec

## Release - 1.0.0 - 18/2/2025
Initial release