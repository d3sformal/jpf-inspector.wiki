Several JPF Inspector commands, most notably the `print` command, take various expressions as arguments. This page explains the syntax of these expressions.

Expressions may have an atomic type or a structured type. To access members of a structured type, use the `.` operator, for example, `#heap[30].value` prints the member `value` of the object returned by the expression `#heap[30]`.

## Examples

* `#thread[2]` gives the thread with index 2
* `#thread[2].#stackFrame[0]` gives the topmost stack frame of thread 2
* `#stackFrame` gives the topmost stack frame of the active thread
* `#thread.#stackFrame.var` gives the value of the local variable `var`
* `#heap[*]` gives a list of all objects on the heap
* `#heap[java.*]` gives a list of all objects on the heap whose class is in the `java` namespace
* `#heap[424]` gives the object on the heap with index 424
* `#heap[0xFF]` gives the object on the heap with index 256
* `#thread[2].#stackFrame[1].p2.left` gives the value of the field `left` of the object in the local variable or parameter `p2` on the second stack frame from the top on the thread with index `2`
* `local_array[4]` gives the object at index `4` of the local variable `local_array` that is of an array type
* `#this.#field[2]` gives the value of the instance field with index `2` of the receiver object of the currently executed method


## Root expressions

An expression may start with the following:

* `#heap[filter]` to access the heap entry list using the specified filter. The filter is a [class name](#class-name) that may include wildcards.
* `#heap[integer]` to access a Java object at index `integer` on the heap. Integer may be decimal or hexadecimal with prefix `0x`.
* `#static[filter]` to access the static array entry list using the specified filter. The filter is a [class name](#class-name) that may include wildcards. _This expression is not implemented. Use the graphical Program State Explorer to view static classes._
* `#thread[i]` to access [the thread](#thread) with index `i`
* `#thread` to access the current thread
* [a primitive constant](#primitive-constant), such as `2`

If none of these begin the expression, then the current [thread](#thread) is accessed implicitly.

## Implicit access
Because of implicit accessing in both the root expression and the various types, you don't need to type out some parent
expressions and they will be assumed. Specifically,
* If there is no root expression, `#thread` (the current thread) is assumed.
* For threads, if there is no child expression, `#stackFrame` (the topmost stackframe) is assumed.

Thus, if you want to access, say, a local variable named `a` in the the current method, you may write either of the following:

* `#thread.#stackFrame.a`
* `a`

and you will receive the same result.

Put another way, imagine you are writing a member access expression in a programming language and the only variables in scope are the root expression, the current thread, the current stack frame and "this".

## Comprehensive list of expression types
### heap entry list
No members.

Created by the expression `#heap[filter]`, it gives a list of all heap objects, in short form, whose class name matches the string `filter`. For example, `#heap[*]` gives all objects on the heap and `#heap[java.lang.String]` gives all strings on the heap.

### thread
Members:
 * `#stackFrame[i]` to access the `i`-th [stack frame](#stack-frame), where `0` is the topmost stack frame.
 * `#stackFrame` to access the topmost [stack frame](#stack-frame)
 * If no stack frame is specified, the topmost one is accessed [implicitly](#implicit-access).

A thread may also be printed out on its own.

### stack frame
Each stack frame has an _associated method_ which is the method that it's running. A stack frame's associated method cannot change during execution. (If the method calls another method, a new stack frame is created.)

Members:
* `#stackSlot[i]` to access the Java object at index `i` of the stack frame
* `#static[i]` to access the `i`-th static field (zero-based index) of the associated method's class.
* `#static` to access the static representation of the associated method's class
* `#field[i]` is an abbreviation of `#this.#field[i]`
* `#outerClass` is an abbreviation of `#this.#outerClass`
* `#this` to access the receiver instance. Each stack frame is associated with a method. If it's an instance method, then `#this` will return its receiver instance. If it's not, the expression fails to evaluate
* `#super` is an abbreviation of `#this.#super`
* `name` to access a variable or parameter named `name` or an instance field of the receiver instance or a static field of the associated method's class; in instance method, the name `this` refers to the same object as the keyword `#this`

A stack frame may also be printed out on its own.
### Java object
Members:
* `#static[i]` to access the `i`-th static field (zero-based index) of the object
* `#static` to access the static representation of the object
* `#field[i]` to access the `i`-th instance field (zero-based index) of the object
* `#outerClass` to access the outer class
* `#super` returns the same object, except with access restricted to members from the superclass
* `#this` returns itself; but it fails if the object is a primitive type, an array or a static representation
* `name` to access a static or instance field named `name` of the object
* `[i]` to access the `i`-th element of this array; if the object is not an array, it fails

A Java object may also be printed out on its own to give its long form description.

A _static representation_ of an object is also a Java object, except that it can only be used to access static members.

### Primitive constant

A primitive constant may be a boolean (`true` or `false`), a character, a string, a number or `null`.

* The character may be an escape sequence and a string may contain escape sequences.
* When a string is used in an expression, it is instantiated as a new Java string on the heap of the system under test.
* The number may end with `f` or `F` to signify it's a `float` or with `l` or `L` to signify it's a `long`. It may be preceded with `+` or `-` to indiciate sign. A floating-point number may be written as though in Java, using the IEEE 754 standard.
* To use a special floating point value, use the tokens `+NaN`, `-NaN`, `+Infinity`, `-Infinity`, `not-a-number`, `-inf`, `+inf`.

### Class name
Some expression require a class name. This means a qualified class name. It may contain alphanumeric characters, a dollar sign and also an _asterisk_ (*). The asterisk is a wildcard that means "any number of characters". A single class name may thus represent multiple classes.

### EBNF grammar
Note that some of the expressions permitted by this grammar do not make semantic sense. Also note that this grammar may become out-of-sync with the actual grammar.

```EBNF
root ::= constant |
         heap-expression |
         thread-expression

constant ::= boolean | char | number | string | "null"
string ::= "\""  anyCharacter* "\""
char ::= "'" anyCharacter "'"
boolean ::= "true" | "false"

heap-expression ::= "#static" "[" class-name "]"
                  | "#heap"   "[" class-name "]"
                  | "#heap"   "[" integer "]" child?

thread-expression ::= "#thread" "[" integer "]" "." stack-frame
                    | "#thread" "[" integer "]"
                    | "#thread" "." stack-frame
                    | "#thread"
                    | stack-frame

stack-frame ::= "#stackFrame" "[" integer "]" "." stack-frame-property
              | "#stackFrame" "." stack-frame-property
              | stack-frame-property
              | nothing

stack-frame-property ::= "#stackSlot" "[" integer "]" child?
                       | field-index
                       | name
                       | outer-class
                       | super
                       | this
                       | static-expression

field-index ::= "#field" "[" integer "]" child?
name ::= field-name child?
outer-class ::= "#outerClass" child?
super ::= #super" child?
this ::= "#this" child?
static-expression ::= "#static" "[" integer "]" child?
                    | "#static" child?

child ::= member-access |
          array-access

member-access ::= "." member-access-after-dot
member-access-after-dot ::= field-index | name | outer-class | super | this | static-expression

array-access ::= "[" integer "]"  child?

```