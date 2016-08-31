This is an advanced topic. Please refer to [User Guide](User-Guide) first if you haven't read it already.

### hit condition
When creating a breakpoint, you must specify at least one hit condition. Hit conditions may be chained together with the connectives `and` and `or`. For example, you may put `position=Example.java:50 and i == 1` to create a breakpoint that will only hit when the value of `i` is `1` at the beginning of the 50th line of _Example.java_.

The `and` and `or` operators have the same priority and evaluate from right to left (are right-associative). For clarity, it is recommended that you always use parentheses when chaining multiple `and` or `or` operators together.

You may use the following hit conditions in your expressions. Much like with commands, many keywords in these hit conditions have abbreviated forms that may be combined.

See sections below for explanation of `[class name]` ,`[field name]`, `[method name]`  and `[filename]`.

The following list describes when each hit condition triggers.

If a hit condition is marked _delayed_, it means that it won't actually stop execution until the next instruction would be about to be executed. When a delayed hit condition's trigger event occurs, this is remembered and when next an instruction would be executed, execution is stopped instead.

 It is possible for multiple breakpoints to trigger at the same event, or, if multiple events happen between the first breakpoint hit and the subsequent instruction execution, even the same breakpoint may hit multiple times. In this case, all such breakpoints are hit and their notification action is performed, but execution is stopped only once.

* `[hitcondition] and [hitconditoon]`: When both specified hit conditions trigger. The operator is short-circuiting and right-associative.
* `[hit condition] or [hit condition]`: When any specified hit condition triggers. The operator is short-circuiting and right-associative.
* `property_violated` (`pv`) : Whenever a JPF property becomes violated. This happens after a transition, after state is advanced. Delayed.
* `position = [filename]:[line number]` (`pos`): When the first instruction on the given line is about to be executed. Note that the filename must be full. To avoid the need to write out full package names, you may use the wildcard asterisk. For example, `*AnExample*` will match `examples.AnExample.java`.
* `( [expression] )` : Same as `[expression]`. Use parentheses to specify priority when using `and`'s and `or`'s.
* `not [hit condition]` : At each trigger point when the specified hit condition would _not_ trigger. This is usually only useful with program state comparisons or the `method` and `class` hit conditions.
* `field_access = [class name] : [field name]` (`fa`) : When this field, of any instance of the class, is about to be referenced.
* `field_read = [class name] : [field name]` (`fr`) : When the program is about to read this field, of any instance of the class.
* `field_write = [class name] : [field name]` (`fw`) : Whe the program is about to write to this field, of any instance of the class.
* `local_access = [name]` (`la`) : When a local variable of this name, of any class, is about to be referenced.
* `local_read = [name]` (`lr`) : When the program is about to read from a local variable with this name.
* `local_write = [name]` (`lw`) : Whe the program is about to write to a local variable with this name.
* `method_invoke = [class name] : [method name]` (`mi`) : When this method is about to be invoked, regardless of instance. If the call is virtual, then only the method that will actually be entered is considered to be invoked.
* `instruction_type = [instruction type]` (`inst_type`, `it`) : Whenever an instruction of the specified type is about to be executed. The following instruction types exist:
    * `any`: any instruction
    * `invoke/inv`: an invocation instruction (mnemonic starts with  INVOKE)
    * `return/ret`: an instruction that returns from a method
    * `field_read/fr`: the instructions `GETFIELD` and `GETSTATIC`
    * `field_write/fw`: the instructions `PUTFIELD` and `PUTSTATIC`
    * `field_access/fa`: the union of `field_read` and `field_write`
    * `condition/cond`: an if-condition instruction (mnemonic starts  with IF)
    * `lock`: the instructions `MONITORENTER` and `MONITOREXIT`
    * `array`: an instruction that accesses an array element
    * `local_read/lr`: an instruction that reads from a local variable
    * `local_write/lw`: an instruction that writes to a local variable
    * `local_access/la`: the union of `local_read` and `local_write`
* `object_created = [class name]` (`oc`): Whenever an instance of this class is constructed. Delayed.
* `object_released = [class name]` (`or`): Whenever an instance of this class is freed by the garbage collectior. Delayed.
* `exception_thrown = [class name]` (`et`): Whenever an exception of the specified type is thrown. Delayed.
* `thread_scheduled = [in/out/both] : [thread number]` (`ts`): Whenever the specified thread is scheduled in or scheduled out. If the thread number is omitted, then the condition applies to all threads. Delayed - execution will pause just before the first instruction of the new transition.
* `garbage_collection = [begin/end/both]` (`gc`): Whenever garbage collection begins or ends. Delayed.
* `choice_generator = [generator type]` (`cg`): Whenever a choice generator of the specified type makes a choice. Delayed. The following types exist:
    * `data`
    * `scheduling/sched`
    * `both/all`
* `method = [class name] : [method name]`: Whenever an instruction in the specified method of the specified class is about to be executed.
* `method = [method name]`: Whenever an instruction in the specified method, of any class, is about to be executed.
* `class = [class name]`: Whenever an instruction in the specified class is about to be executed.
* `attr_access` (`aa`): See [[Attributes (extensibility)]].
* `attr_write` (`aw`): See [[Attributes (extensibility)]].
* `attr_read` (`ar`): See [[Attributes (extensibility)]].
* `[expression] [operator] [expression]`: Whenever this boolean expression is true. All expressions in [the expression syntax](Expression-syntax) are possible if they evaluate into a value (and not a thread or a stack frame). The following operators are legal: `==`, `!=`, `<`, `<=`, `>`, `>=`. For example, `person.name == "John"` is a valid hit condition. Delayed if necessary.
* `[custom name]([arg1], [arg2], ...)`: When the custom hit condition evaluates to `true`. See [Custom Hit Conditions](Custom-Hit-Conditions). Delayed if necessary.

### field name
An identifier of a field.
### method name
An identifier of a method.
### filename
A filename, relative or absolute. May contain alphanumeric characters, a dot, any slash, the colon (for drive letters), a dollar sign and also an _asterisk_ (*). The asterisk is a wildcard that means "any number of characters". A single file name may represents multiple files.
### class name
A class identifier (may be qualified).  May contain alphanumeric characters, a dollar sign and also an _asterisk_ (*). The asterisk is a wildcard that means "any number of characters". A single class name may represent multiple classes.

### EBNF syntax
This section has become outdated. See the actual grammar file for new modifications and additions. Alternatively, the syntax can be reconstructed from the above descriptions which _are_ kept up to date.

```EBNF
hit-condition ::= atomic-hit-condition
                | hit-condition "and" hit-condition
                | hit-condition "or" hit-condition

atomic-hit-condition ::=
  GARBAGE_COLLECTION "=" ("begin" | "end" | "all" | "both")
| CHOICE_GENERATOR "=" ("data" | "scheduling" | "sched" | "both" | "all")
| INSTRUCTION_TYPE "=" instruction-type
| POSITION "=" filename ":" integer
| PROPERTY_VIOLATED
| THREAD_SCHEDULED "=" ("in" | "out" | "both" | "all")
| THREAD_SCHEDULED "=" ("in" | "out" | "both" | "all") ":" thread-index
| field-accessor "=" class-name ":" field-name
| METHOD_INVOKE "=" class-name ":" method-name
| OBJECT_CREATED "=" class-name
| OBJECT_RELEASED "=" class-name
| EXCEPTION_THROWN "=" class-name
| expression relational-operator expression
| "(" hit-condition ")"
| custom-hit-condition-name "(" arguments ")"

Intentionally undocumented hit conditions:
| STATE_ADVANCED
| STEP_IN
| STEP_OVER
| STEP_OUT THREAD "=" thread-index STACK_FRAME "=" stack-frame-index
| SPECIFIC_INSTRUCTION THREAD "=" thread-index INSTRUCTION "=" class-name ":" method-name ":" instruction-index HIT_COUNT "=" integer
| ASSERT "(" filename ":" line-number ")" "(" hit-condition ")"

field-accessor ::= FIELD_WRITE | FIELD_READ | FIELD_ACCESS
```