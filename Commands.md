## /simpleResources
This is a client command Usage:

- ```/simpleResources reload``` reloads all reloadable configs and reloadable resource tree configs present on the
physical client.
- ```/simpleResources reload <configId>``` - reloads only the specified config
- ```/simpleResources convert <format> <configId>``` converts a specific config to the requested file format
- ```/simpleResources convert <format> <configId> <path>``` converts a specific file in a resource tree config to the requested file format (does not work for any other type)
- ```/simpleResources repair <configId>``` tries to repair a config (mostly involves adding missing fields) works great when the config added some fields in an update

## /simpleResoucesServer
This is a command present only on the dedicated server, usage is the same as the client command