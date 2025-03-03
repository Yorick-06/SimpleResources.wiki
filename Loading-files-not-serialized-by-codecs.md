When registering a config, resource tree config, data pack or resouce pack resource instead of passing a ```Codec``` to the method, you can pass a ```ResourceReadWriter```. If you pass a codec it gets wrapped with ```CodecResourceReadWriter``` which checks the file extension, selects a
```DynamicOps``` instance based on the extension and tries to parse the content. If you want to parse some files which do not include data
serialized by codecs you need to create a custom ```ResourceReadWriter```. A great example would be minecrafts .mcfunction files. Here is an
example of adding a text ```ResourceReadWriter```, it won't care about the file type and just try to read it as text.
```
public class TextResourceReadWriter imlements ResourceReadWriter<List<String>> {
   
    //lookup is not present when loading from the config directory
    @Override
    public List<String> read(String fileExtension, Reader reader, @Nullable RegistryWrapper.WrapperLookup lookup) throws Exception {
        List<String> result = new ArrayList<>();
        Scanner scanner = new Scanner(reader);
        while (scanner.hasNext()) {
            result.add(scanner.next());
        }
        
        return result;
    }

    @Override
    public void write(String fileExtension, Writer writer, List<String> data) throws Exception {
        PrintWriter printWriter = new PrintWriter(writer);
        for(String line : data) {
            printWriter.println(line);
        }
    }
}
```
You can also modify it to only read ```txt``` files
```
public class TextResourceReadWriter imlements ResourceReadWriter<List<String>> {
   
    @Override
    public List<String> read(String fileExtension, Reader reader, @Nullable RegistryWrapper.WrapperLookup lookup) throws Exception {
        if(!"txt".equals(fileExtension)) {
            throw new IllegalArgumentException("This file does not have the txt estension!");
        }
    
        List<String> result = new ArrayList<>();
        Scanner scanner = new Scanner(reader);
        while (scanner.hasNext()) {
            result.add(scanner.next());
        }
        
        return result;
    }

    @Override
    public void write(String fileExtension, Writer writer, List<String> data) throws Exception {
        if(!"txt".equals(fileExtension)) {
            throw new IllegalArgumentException("This file does not have the txt estension!");
        }
        PrintWriter printWriter = new PrintWriter(writer);
        for(String line : data) {
            printWriter.println(line);
        }
    }
}
```