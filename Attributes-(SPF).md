Symbolic Pathfinder (SPF) uses [JPF attributes](Attributes) to keep track of symbolic values of variables.

### Hit conditions
You may set up hit conditions that hit only when a variable that has an associated symbolic value is accessed. For this, use the hit conditions of the family `attr_access`.

### Printing attributes
JPF Inspector works with SPF out of the box in that attributes (which hold symbolic values) will be printed along actual values in the `print` command. They will be in brackets, but will print correctly.

### Changing attribute values

To enable this functionality within the Inspector, uncomment the following line in the Inspector's `jpf.properties` file:

```
@include symbolic-execution-support.jpf
```

Then you may set symbolic constants as attributes. The constants supported are integers, doubles and strings.

Here's some examples:

* `set_attr #stackSlot[3] = 4` changes the symbolic value to `4`
* `set_attr this.field1 = "Hello, world."` changes the symbolic value to the string, "Hello, world.".
* `set_attr double_array[7] = Infinity` sets the symbolic value of the 7th element of the array of doubles

### Maintainer documentation: Compiling

Java files that depends on `jpf-symbc` to work (e.g. the adaptors for symbolic constants) need `jpf-symbc` at compile time. However, not everybody who wants to use JPF Inspector will want to use symbolic execution.

For this reason, by default, the Ant target `build` will not compile these files because that would result in compilation errors.

These files will be compiled if one the following is true:

* Ant detects the `jpf-symbc` directory
* The `build-with-symbc` target is used