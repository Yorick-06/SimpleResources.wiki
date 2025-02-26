The ```ResourceUtil``` has a few helper methods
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