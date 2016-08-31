This page describes how you can add support for your own [attributes](Attributes) to JPF Inspector. If you are only interested in using the Inspector with Symbolic Pathfinder, see [[Attributes (SPF)]].

This page describes both the details of how attributes are used in JPF Inspector and how you can add your own classes to complement the functionality.

### Adaptors

JPF Inspector contains the configuration option:

`jpf-inspector.attribute_adaptors=[class1],[class2],...`

The classes in this property are instantiated once at Inspector startup using their default constructor. They must each implement at least one of the following interfaces:

* `AttributeAccessDetector`
* `StringToAttributeConverter`
* `AttributeToStringConverter`

Collectively, we’ll call them adaptors. The order in which they are specified on the property line is their _load order_.

### Printing attributes

Whenever the short-form description of a target object (field, array element or stack slot) would be printed to the console, its attributes, if any, are printed as well. The same applies to object descriptions in the Explorer.

To print an attribute, go through all loaded `AttributeToStringConverter` instances, in load order, and ask each one whether it wants to convert the attribute to a string. The first one that does will perform the conversion and its result will be printed. If no instance wants to convert the attribute, the return value of the attribute’s `toString()` method will be printed.

If a target object has multiple attributes, this process is followed for each of them separately.

### `print_attr`

To print attributes in a better way, there is the command

```
print_attr [expression]
```

This command behaves exactly like print, except that whenever it would print a short-form description of a target object, if it contains an attribute, it will only print its attributes and not its value. __If it does not contain an attribute, the value will still be printed.__

### Setting attributes

To change attributes, use the command [`set_attr`](Commands#set_attr):

```
set_attr [l-value-expression] = [attribute-value]
seta [l-value-expression] = [attribute-value]
```

This command evaluates _l-value-expression_. If it does not result in an l-value, the command fails.

Then we go through the loaded `AttributeToStringConverter` instances, in load order, asking each one whether it wants to convert the string _attribute-value_ into an attribute object. The first one that does will create the object and all attributes of the _l-value-expression_ object will be deleted and replaced with this new object. If no converter wants to, the command will fail.

A converter that does not want to set the attribute but was polled may also output an error message to the console. Error messages of all such converters will be concatenated.

### Hit conditions

These hit conditions are relevant for attributes:

```
attr_access [aa] = classname:fieldname
attr_write [aw] = classname:fieldname
attr_read [ar] = classname:fieldname
attr_access = localvariable
attr_write = localvariable
attr_read = localvariable
```

They have these semantics:
* `attr_access` triggers whenever `attr_write` or `attr_read` would trigger
* `attr_read` triggers just before each instruction that would read an attribute of the target object, but only if the attribute is non-null at that point
* `attr_write` triggers just before each instruction that would set an attribute of the target object, but only if either the attribute or the new value are not null (i.e. at least one of them has to be non-null).


To check whether it triggers, the hit condition will query all loaded `AttributeAccessDetector` instances, in load order, until a detector says that the condition should trigger. It will provide them with its own argument (e.g. the _classname-fieldname_ mask), its kind (read/write/access) and the instruction to be executed. The detector must determine whether the condition should trigger. If no detector does, the condition won’t trigger.

### Examples

See the following classes for example implementations of adaptors:

* `CoreAttributeAccessDetector`
* `NullConverter`
* `IntegerConverter`
* `ConstantExampleDisplayer`

