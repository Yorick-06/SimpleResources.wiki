# The ```ResourceUtil``` class has a few helper methods
## Resource-handling methods
- ```String getFileExtension(Identifier id)``` gets the file extension or null from the path of the identifier
- ```String getFileExtension(String path)``` gets the file extension or null from the path
- ```Identifier removeFileExtension(Identifier id)``` removes the file extension from the path of the identifier
- ```String removeFileExtension(String path)``` removes the file extension from the path

This is useful because the file extensions do not get removed when parsing, since files of the same name but different
extension might be present in the same directory. Removing the extension would give them the same id and only one of
them could get loaded.

While the expected file separator is ```/```, if a different separator is used it will only fail in some edge cases.
Such as ```directory\directory.2\file``` will incorrectly think that ```2\file``` is the extension. But if ```directory/directory.2/file```
is passed to the method the correct result of ```null``` will be returned.

## Command methods
- ```CompletableFuture<Suggestions> suggestMatching(Collection<String> options, SuggestionsBuilder builder)``` suggests options from a collection of strings based on the users input

## Command-Execution methods
Can be used to run functions and commands, by default ```withLevel(2)``` (2.3.0 switched this to ```withLevel(4)```) and ```withSilent()``` are added to the source. All of those methods have overloads with various arguments missing and a "raw" method which does not add anything extra to the source.

- ```boolean executeFunction(ServerCommandSource source, Identifier functionId, ReturnValueConsumer returnValueConsumer)``` tries to execute a function with the specified id as the source with , returns true if the function was found, false if it wasnt. The ```ReturnValueConsumer``` gets ran after the function has finished executing.
- ```boolean executeMacroFunction(ServerCommandSource source, Identifier functionId, NbtCompound data, ReturnValueConsumer returnValueConsumer)``` mostly the same as the previous function, but allows you to add nbt data with which the function will run.
- ```void executeCommand(ServerCommandSource source, String command, ReturnValueConsumer returnValueConsumer)``` tries to execute the presented command. The ```ReturnValueConsumer``` gets ran after the command is finished, if the command is ```/execute ... run function my:function``` the consumer will get called after the command finishes, not after the function finishes.
