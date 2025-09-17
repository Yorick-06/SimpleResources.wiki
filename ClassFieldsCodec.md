# Creating a simple ClassFieldsCodec
An example class
```
public class MyConfig {
    public final Identifier ID = Identifier.of(MOD_ID, "identifier_1");
    public final String STRING = "my_string";
    public final int NUMBER = 6;
}
```
Can be converted to a codec just by doing
```
Codec<MyConfig> codec = ClassFieldsCodec.of(MyConfig.class);
```
Since this method creates the default value factory using reflection, the class must have a default no-parameter constructor.
If your class must have a constructor, you can use the overloaded method which adds a parameter for a default value factory.
```
Codec<MyConfig> codec = ClassFieldsCodec.of(MyConfig.class, MyConfig::new);
```
Creating a default value is needed, because when deserializing the codec it first creates the default class and then modifies
its values to match the received values.

# Using the builder
The builder allows you to have greater control over the config. You can create a builder by doing.
```
ClassFieldsCodec.builder(MyConfig.class);
```
Or use the option with a default factory.
```
ClassFieldsCodec.builder(MyConfig.class, MyConfig::new);
```
The builder has two methods used for adding codecs.
```
codecBuilder.withCodec(Codec<?> codec, Class<?> clazz)
```
which allows you to add a codec for a class. It can also be used to overwrite the default codec for a class. Since by default
the codec used for ```String``` is ```Codec.STRING``` it allows empty strings, if your configs values cannot be empty, you can use
```
codecBuilder.withCodec(Codecs.NON_EMPTY_STRING, String.class)
```
This will force all fields of type String in your class to get serialized by the non-empty string codec.
The second method
```
codecBuilder.withCodec(Codec<?> codec, String... fieldIds)
```
Can be used to specify codecs based on the field id, this is useful if fields of the same class use different codecs.
The best example is any list codec, since using the previous method would serialize all lists with the same codec.
This works fine if you have lists with the same type parameters
```
public final List<Item> myItems = List.of();
public final List<Item> myItems2 = List.of();
```
but fails if you have lists with different type parameters
```
List<Item> myItems = List.of();
List<ItemStack> myStacks = List.of();
```
This can be fixed by using
```
codecBuilder.withCodec(Registries.ITEM.getCodec().listOf(), "myItems");
codecBuilder.withCodec(ItemStack.CODEC.listOf(), "myStacks");
```
since the ```fieldIds``` parameter is varargs, multiple field ids can easily be specified for one codec.
```
codecBuilder.withCodec(Registries.ITEM.getCodec().listOf(), "myItems");
codecBuilder.withCodec(ItemStack.CODEC.listOf(), "myStacks", "myStacks2", "myStacks3");
```
The id-based method takes priority over the specification for the class, which means that if you have a lot of lists of
the same type and only one list of a different type instead of writing them all out you can do
```
//serialize all fields of type list with the item codec
codecBuilder.withCodec(Registries.ITEM.getCodec().listOf(), List.class);
//but the field with the id "myStacks" using a different codec
codecBuilder.withCodec(ItemStack.CODEC.listOf(), "myStacks");
```
Another useful method is specifying the post processor which gets invoked when values are assigned to a newly created
instance. This can be used to modify the class or check for conflicting values 
```
Function<MyConfig, DataResult<MyConfig>> postProcessor = config -> {
    if(config.STRING.equals("string") && config.NUMBER == 5) {
        return DataResult.error(() -> "Illegal combination of values 'string' and '5'");    
    }
    
    return DataResult.success(config);
};
codecBuilder.postProcessor(postProcessor);
```
To receive the actual codec just use
```
Codec<MyConfig> codec = codecBuilder.build();
```
To receive a map codec just use
```
MapCodec<MyConfig> codec = codecBuilder.buildMap();
```

# Only serializing fields of a superclass
When creating the codec using ```ClassFieldsCodec.builder(Class, Supplier)``` or ```ClassFieldsCodec.of(Class, Supplier)```
the supplier can provide a subclass of the provided class.

Assuming ```MyClass2 extends MyClass```
```
Codec<MyClass2> codec = ClassFieldsCodec.of(MyClass.class, MyClass2::new);
```
This means that only fields specified in ```MyClass``` will get serialized/deserialized, but the codec type and all received
instances will be of ```MyClass2```.

# Annotations
Annotations can be used in the serialized class itself to further modify some behavior.

## @FieldId
This annotation changes the id of the field, by default the id is the fields name. The id is used when serializing/deserializing
the codec and when specifying the codec with ```ClassFieldsCodec.withCodec(Codec<?> codec, String... fieldIds)```

## @Ignore
This annotation marks the field as ignored, this means that it will get ignored for both serialization and deserialization. Does not work for records.

## @OptionalField
By default, any data loaded by this codec must include values for all the fields. By marking this field as ```@OptionalField```,
if the key is missing the field in the class won't get modified during the loading process.

## @IncludeParent
This annotation can be used on the class to also serialize/deserialize the fields of its parent. The parent also gets
checked for this annotation.

# Restrictions
- ~~The class cannot be a record~~ (Records supported from 2.3.0)