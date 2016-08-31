This page is a comprehensive documentation of all commands of the JPF Inspector console. If you have never used JPF Inspector, it is better to start with reading the [user guide](User-guide) or the [tutorial](Tutorial).

### Table of Contents

* [Informational commands](#informational-commands)
   * [hello](#hello)
   * [help](#help)
   * [print](#print)
        * [Threads](#threads)
        * [Stack frame](#stack-frame)
        * [Object](#object)
   * [print_attr](#print_attr)
   * [thread](#thread)
   * [thread_pc](#thread_pc)
* [Execution commands](#execution-commands)
   * [quit](#quit)
   * [run](#run)
   * [continue](#continue)
   * [break](#break)
   * [set](#set)
   * [set_attr](#set_attr)
   * [wait](#wait)
   * [finish](#finish)
   * [terminate](#terminate)
* [Breakpoint-related commands](#breakpoint-related-commands)
   * [create breakpoint](#create-breakpoint)
   * [show breakpoint](#show-breakpoint)
   * [delete breakpoint](#delete-breakpoint)
   * [change breakpoint](#change-breakpoint)
   * [assert](#assert)
* [Single-stepping-related commands](#single-stepping-related-commands)
   * [step_instruction](#step_instruction)
   * [step_over](#step_over)
   * [step_in](#step_in)
   * [step_out](#step_out)
   * [step_transition](#step_transition)
   * [back_step_instruction](#back_step_instruction)
   * [back_step_over](#back_step_over)
   * [back_step_in](#back_step_in)
   * [back_step_out](#back_step_out)
   * [back_step_transition](#back_step_transition)
   * [back_breakpoint_hit](#back_breakpoint_hit)
   * [back_field_access](#back_field_access)
* [Recording commands](#recording-commands)
   * [record clear](#record-clear)
   * [record print](#record-print)
   * [record save](#record-save)
   * [record execute](#record-execute)
* [Choice generators](#choice-generators)
   * [disable thread](#disable-thread)
   * [enable choice_generators](#enable-choice_generators)
   * [choice_generators select](#choice_generators-select)
   * [show choice_generators](#show-choice_generators)
   * [used choice_generators](#used-choice_generators)



### General 
This is a comprehensive list of built-in commands that JPF Inspector knows.
Commands are case-sensitive. All commands are in lower case.

Besides these commands, you may also import your own [custom commands](Custom-Commands).

### Abbreviations
Some commands and keywords may be written in several different ways. For example, `create` may also be written `cr` and `breakpoint` may also be written `bp`. If you want to use the command `create breakpoint`, then, you may write any of the following four combinations:

* `create breakpoint`
* `create bp`
* `cr breakpoint`
* `cr bp`.

When such abbreviations are possible for a command, they are listed on a second line in the syntax description in their abbreviated form. Not all possible combinations are written out in this document but all possible abbreviations are mentioned.

### command concatenation operator (`&&`)
Syntax: `[command1] && [command2]`

Executes `[command1]`, waits until the command is executed, then executes `[command2]`.

 For example, the command `run && wait` starts execution and then prevents you from typing commands until execution stops.

## Informational commands
### hello
Syntax: `hello`

The `hello` command prints a simple text message. This is a self-test command that should always work. If it doesn't, there must be some error in JPF Inspector or your JPF installation.
### help
Syntax: `help`

The `help` command lists possible commands you can use. It does not print full descriptions, though, so you may want to refer to this wiki page for details. Also, commands do not automatically register into the `help` command so it is possible some newer commands will not be document in the help message.
### print
Syntax:
```
print
print this
print [expression]
```

Prints the value of the given expression. See [Expression Syntax](Expression-syntax) for details.

The variant without argument, `print`, prints the topmost stack frame of the current thread. The variant `print this` prints the receiver object of the current method.

Depending on the type of the expression's value, the result of this command may be formatted as a thread, a stack frame or an object.


#### Interpreting `print` output:
##### Threads
Example command: `print #thread`

Example output:
```
0 : main state=RUNNING priority=5
  0 : sooth.Quick.main - (in file sooth/Quick.java:5) -     int five = getFive();
  1 : sooth.Quick.[main] - (in file sooth/Quick.java:0)
```
For each displayed thread, you see the information as though with the `thread` command, which is followed by the thread's call stack. The first stack frame displayed is the topmost one. For each stack frame, you see its short description as with the `print #thread[0].#stackFrame[0]` command (see below).

##### Stack frame
Example command: `print #stackFrame` or `print`

Example output:
```
DiningPhil.main(String[]) - DiningPhil.java:54 -     for (int i = 0; i < N; i++) {
Stack slots
  0 : args (java.lang.String[]) =[Ljava.lang.String;@137
  1 : forks (DiningPhil$Fork[]) =[LDiningPhil$Fork;@293
  2 : i (int) = 5
```
For stack frames, parameters and local variables are displayed.
##### Object
Example command: `print #heap[334]`

Example output:
```
#heap[334] (java.lang.String) = "sun.misc.JavaLangAccess"
  Instance fields
    0 : value (char[]) = [s, u, n, ., m, i, s, c, ., J, a, v, a, L, a, n...
    1 : hash (int) = 0
  Static fields
    0 : serialVersionUID (long) = -6849794470754667710
    1 : serialPersistentFields (java.io.ObjectStreamField[]) = []
    2 : CASE_INSENSITIVE_ORDER (java.util.Comparator) = java.lang.String$CaseInsensitiveComparator@218
```
* For structured types, short-form values of all fields are displayed.
* For primitive types, their actual value is displayed.
* For arrays, short-form values of all of their elements are displayed.

The short-form value of a non-primitive type consists of the classname, the `@` sign and the **decimal** representation of its index on the heap. Thus, for example, `java.util.Hashtable$Entry@321` means an object of type `Hashtable.Entry` that is on the index `321` on the heap, not `0x321`. **This is a reversal from the way it works in JPF proper!** This is to ensure clarity - the Inspector console displays many numbers and this way, all numbers are in decimal.

If you have the short-form value, you may display it in long form by typing the command `print #heap[321]`, where `321` is the object's decimal index on the heap.

##### Attributes

In JPF, [attributes](Attributes) may be associated with a field, an array element or a stack slot. If an attribute is present, the Inspector will print it as well, in addition to the actual value. All attributes will be printed, separated by a comma and enclosed in brackets.


### print_attr
Syntax: `print_attr [expression]`

Works exactly as `print` except that if a field, stack slot or array element has an associated attribute, only the attribute value is displayed and not its concrete value. See also [[Attributes]].

### thread
Syntax:
```
thread
thread [id]
ti
ti [id]
```
(`ti` is an abbreviation of "thread info")


Prints information about the thread with the specified index, or about all threads if no index was specified.
The following information is reported for each thread:

* Name, if any
* State (running, blocked, terminated, ...)
* Whether the thread is a daemon thread
* Priority

Most often, you'll only be interested in the thread's state.

You can get the same information (and also the current call stack) by using the command `print #thread[id]`.
###  thread_pc
Syntax:
```
thread_pc
thread_pc [id]
thpc
thpc [id]
```
Prints the instruction the specified thread is currently executing. If no ID is specified, information about all threads is printed.

The following information is printed about the instruction:

* Location (file name, line number)
* Line of Java source code
* Class, method, bytecode instruction offset and bytecode instruction name

## Execution commands
### quit
Syntax: `quit` or `exit`

The `quit` command terminates the running system process via a `System.exit(0)` call. This will close the Inspector, the shell and the running JPF instance non-gracefully.
### run
Syntax: `run`

Starts or resumes execution of the system under test. While the system is running, no command should be used except for `break`. If the Inspector is running under a graphical JPF shell, and JPF is not already running, then this will cause the Verify command to be fired.

### continue
Syntax: `continue` or `cont`

This is merely an alias of `run`.
### break
Syntax: `break`

Suspends execution of the system under test. This command asks JPF to stop at the earliest possible opportunity; however, only during a few select points, for example, whenever the system state advances (i.e. at transition boundaries). Notably, it won't check before each instruction.
### set
Syntax: `set [assignable expression] = [expression]`

Evaluates the right-side `[expression]` and assigns its value to the left-side `[assignable expression]` that must be an l-value. See [Expression Syntax](Expression-syntax) for details on what expressions are permitted.

#### Notes:
 * Conversion between variables and values of the types ''byte'', ''short'', ''int'', ''long'' is automatic and the ranges are checked.
 * Lossless conversion from ''float'' to ''double'' is automatic, but the other direction is not supported.
 * To assign a new ''float'' constant, use the suffix 'f' after the actual constant (example: ''10.1f'').
 * To assign large numbers to a ''long'' variable, use the suffix 'L' after the constant (example: ''10L'').

#### Examples:
  * `set my_bool = true` assigns `true` to a boolean variable.
  * `set my_charArray[10] = 'A'` assigns the character `A` to the character array at the index 10.
  * `set my_byte = my_Integer` assigns the current value of the existing variable `my_Integer` of the type `java.lang.Integer` to a byte variable.
  * `set my_const_Object = null` assigns the `null` value to the given reference variable (of any type).
  * `set my_String = "Alf rules"` assigns the given string constant to a string variable.
  * `set #heap[10].float_val = 3.1415f` assigns the Pi value defined as a float constant to the field `float_val` of the specified heap object.
  * `set my_double = NaN` - the user can assign special values `NaN` (`not-a-number`), `-inf` (`negative_infinity`), and `+inf` (`positive_infinity`) to floating point variables.

### set_attr
Syntax:
```
set_attr [target] = [new-value]
seta [target] = [new-value]
```

Clears all attributes of `[target]` and replaces them with a new attribute created from the string `[new-value]`.

The target must be a stack slot, an array element or a field.

The new value is a string that is passed to string-to-attribute converters that parse it to create an attribute object. This object is then set as the new only attribute of the target.

If no converter is capable of performing the conversion, the command fails.

See [[Attributes (extensibility)]] for details.
### wait
Syntax: ```wait```

Blocks the command console until JPF becomes stopped. If it is already stopped, does nothing. This command is useful only during batch processing. Because the process terminates as soon as the last command is evaluated, if you use a batch of commands, you will want the last command to be `wait`. That way, the process won't end until JPF runs to end.

The `wait` command may also be useful if you want your batch scripts to examine program state. For example, if you run
```
create breakpoint pos=File.java:80
run
print #stackFrame
```
the `print` may be run before the breakpoint is hit which is not what you usually want. By putting the `wait` command between `run` and `print`, you may prevent that.

### finish
Syntax: `finish`

Blocks the command console until JPF fully terminates. This is a variant of the command `wait` except that you are guaranteed that when it returns, the VerifyCommand is not running.

### terminate
Syntax: `terminate`

Terminates the running JPF thread but does not close the current shell. Breakpoints will persist.

You may then execute `run` again to restart JPF.




## Breakpoint-related commands
### create breakpoint
Syntax: 
```
create breakpoint [property1, property2, ...] [hit condition]
cr bp [property1, property2, ...] [hit condition]
```
Creates a new breakpoint with the specified properties that suspends the system under test when the specified `hit condition` becomes true. See [[Hit Condition Expression Syntax]] for details on how to specify a breakpoint's hit condition. The hit condition is mandatory but properties are not.

You may set zero or more properties for each breakpoint. A single property may not repeat. These are the possible properties:

* `name = [identifier]` sets the breakpoint's name for ease of debugging; the name must start with a letter or an underscore and must contain only letters, digits and underscores.
* `state = [disable|enable|log]` sets the breakpoint's initial state. Only an enabled breakpoint stops the program upon being hit. See [[Breakpoints (advanced guide)]] for details.
* `state = [dis|en|log]` does the same as above.
* Hit count check. When you set a hit count check, the breakpoint will only perform its action (stopping the program or logging the result) if the hit count check condition is met. You may set the conditions like this:
  * `[minimum] <= hit_count` will trigger if the breakpoint was hit at least `minimum` times.
  * `[minimum] < hit_count` will trigger if the breakpoint was hit more than `minimum` times.
  * `hit_count <= [maximum]` will trigger if the breakpoint was hit at most `maximum` times.
  * `hit_count < [maximum]` will trigger if the breakpoint was hit less than `maximum` times.
  * You may also use `hc` instead of `hit_count`.
  * `[minimum] <= hc <= [maximum]` will trigger if the breakpoint was hit at least `minimum` and at most `maximum` times. Other combinations of operators are also possible. Only `<=` and `<` are valid operators.
  * This hit count checks considers the path hit count only. See [[Breakpoints (advanced guide)]] for details.
  * Note that hit counts will still be incremented if the hit condition is met. The hit count check merely prevents the action (breaking/logging) from being performed.

Examples:
```
create breakpoint name=testing_breakpoint (hit condition)
create breakpoint name=testing_breakpoint state=en (hit condition)
cr breakpoint state=disable 20<=hit_count < 50 (hit condition)
```
### show breakpoint
Syntax:
```
show breakpoint
sw bp
```
Displays a list of all existing breakpoints.


The output might look like this:
```
1 :  state=BP_STATE_ENABLED hits=0 hitsTotal=0 field_access=SecondTask:count
2 :  state=BP_STATE_ENABLED hits=0 hitsTotal=0 thread_scheduled=out:1
3 :  name=hello_breakpoint state=BP_STATE_ENABLED hits=0 hitsTotal=0 field_write=SecondTask:count
```
For each breakpoint, the following information is displayed:
* ID (use this to delete the breakpoint)
* Name (only if a name was specified during breakpoint creation)
* State (enabled, disable, or logging only)
* Hits (path hit count, see [[Breakpoints (advanced guide)]])
* Hits Total (total hit count)
* Hit Count Check Specification (only if hit count check was specified during breakpoint creation)
* Hit Condition

### delete breakpoint 
Syntax:
```
delete breakpoint [identification number]
del bp [identification number]
```
Deletes the breakpoint with the specified identification number. You may learn identification numbers of breakpoints by using the `show breakpoint` command. Deleting a breakpoint will _not_ change the identification numbers of other breakpoints.

### change breakpoint
Syntax:
```
enable breakpoint [id]
disable breakpoint [id]
change breakpoint [id] state = [enable/disable/log]
change bp [id] state = [en/dis/log]
en bp [id]
dis bp [id]
```

Changes the state of a breakpoint. The commands `enable breakpoint` and `disable breakpoint` and their abbreviated forms, function the same way as `change breakpoint [id] state = [enable/disable]`.

See the documentation for [create breakpoint](#create-breakpoint) for more information on breakpoint states.

### assert
Syntax: `assert [filename:line] [hit condition]`

Creates a new assertion-style breakpoint. This breakpoint is always enabled and hits at the first instruction on the specified line if the specified hit condition _does not_ hold. Note that pretty much only program state conditions (such as `j < 4`) make sense as a hit condition as most traditional hit conditions will never be met _at the same time_ as the position requirement.

Using this command is equivalent to using `create breakpoint pos=[filename:line] [inverted hit condition]` where `[inverted hit condition]` is a negation of the specified `[hit condition]` except that the breakpoint is marked as an assert and will be displayed as such in the console.

## Single-stepping-related commands
Using JPF Inspector, you may step through a paused program as you would with `gdb`.

However, because JPF itself does backtracking to explore all program states, this procedure is a little more complicated. See [Stepping (advanced guide)](Stepping-(advanced-guide)) for details.

In particular, note that forward-stepping and backwards-stepping instructions are not entirely complementary and if you execute `step_over` followed by `back_step_over`, you may end up at a different code location.

For most stepping commands, you may specify a number of repetitions. For example, if you want to skip the next five instructions, use the command `step_instruction 5`. That has the same effect as executing `step_instruction` five times except that the console will wait for the previous step to be completed before requesting another. This possibility of repetition is omitted from syntax descriptions below but it is possible to use it with all nine basic stepping commands (including backwards stepping).


### step_instruction
Syntax: `step_instruction` or `sins`

Executes the next instruction, then stops.
### step_over
Syntax: `step_over` or `so`

Resumes execution until it stops just before the first instruction on the next source line in the same method, or until it returns from the current method, whichever comes first.
### step_in
Syntax: `step_in` or `si`

Resumes execution. It stops again when one of the following conditions becomes true:
* it gets just before the first instruction on the next source line in the same method; or
* it jumps into another method, in which case it stops before the first instruction of that method; or
* it returns from the current method.

### step_out
Syntax: `step_out` or `sout`

Resumes execution until it returns from the current method, then stops.
### step_transition
Syntax:
```
step_transition [scheduling|data|all] [repetition count]
step_transition [scheduling|data|all]
step_transition
st [sched|data|all]
```
Resumes execution until it reaches a choice generator of the specified type, then stops just after the choice generator makes a choice, i.e. at the bottom half of the instruction that created the choice generator. If the type was not specified, `all` is implied, i.e. it will stop after any choice generator.

See [http://babelfish.arc.nasa.gov/trac/jpf/wiki/devel/choicegenerator](http://babelfish.arc.nasa.gov/trac/jpf/wiki/devel/choicegenerator) for more information on choice generators.

### back_step_instruction
Syntax: `back_step_instruction` or `bsins`

Undoes the last instruction in this thread. Specifically, backtracks through the JPF transition path and then re-executes transitions until it stops just before the last instruction that was executed in this thread.
### back_step_over
Syntax: `back_step_over` or `bso`

Undoes instructions on the current and previous source code lines in the current method (all instructions in nested method calls are undone as well). Specifically, backtracks through the JPF transition path and then re-executes transitions until it stops just before the first instruction on the code line just before the current code line.

If prior to the back step, execution is stopped at the first code line of a method, then the command will also backtrack through the callsite's entire line and stop at the beginning of the callsite line.

### back_step_in
Syntax: `back_step_in` or `bsi`

Undoes all instructions on the current line (method calls that occur on this code line are ignored).

Then undoes instructions on the previous code line, in the same method or in its caller, until it backtracks into a method call, in which case it stops just before the called method's return instruction.

If no method call occurs on the previous code line, the command behaves as `back_step_over`.

Implementation-wise, what actually happens is that we backtrack to the beginning of the appropriate transition and then step forward until we reach the return instruction, just like in all the other back-stepping instructions.

### back_step_out
Syntax: `back_step_out` or `bsout`

Undoes all instructions that have been executed since this method was entered, backsteps out of the method and then stops just before the instruction that called the method.

This is a reversal from how this command was previously documented, but not from how it was implemented.

### back_step_transition
Syntax:
```
back_step_transition [scheduling|data|all] [count]
back_step_transition [count]
back_step_transition
bst [sched|data|all]
```

Undoes all instructions until it reaches the instruction that started the last transition that began with a choice generator of the specified kind. Execution will break at the bottom half of the first instruction of the current transition, with the same choice made at the choice generator as previously.

If the current transition started with a choice generator of the specified kind, then only the current transition will be backtracked.

__Unlike other backstepping commands__, even transitions in threads other than the current thread are considered.

You may optionally set a number of transitions to backtrack (`[count]`). By default, this is `1`
 meaning only the current transaction is backtracked.
### back_breakpoint_hit
Syntax: `back_breakpoint_hit` or `bbhit`

Undoes all instructions until it reaches the step, identified by an instruction and a transition, during which the last breakpoint was hit. Execution breaks just before that instruction.

It is possible that such a step does not exist. For example, perhaps no breakpoint was yet hit. Or, the last breakpoint was already backtracked through and its step is not in the transition path. In that case, this command fails.

This command is not repeatable, as executing `back_breakpoint_hit` a second time would always fail (because we would then be right before the breakpoint that was last hit.

Only user-specified breakpoints count for this purpose. "Hidden" breakpoints created by stepping commands are ignored.

The system does not maintain a stack of hit breakpoints - only the single breakpoint that was hit last is remembered.

__Unlike other backstepping commands__, even transitions in threads other than the current thread are considered.

This command will always stop at the beginning of the instruction that was the program counter when the last breakpoint was hit, even when that wouldn’t make sense considering the hit condition.

### back_field_access
Syntax:
```
back_field_access [class name] : [field name]
bfa [class name] : [field name]
```

Undoes all instructions until it reaches the `GETFIELD`, `PUTFIELD`, `GETSTATIC` or `PUTSTATIC` instruction inside which a choice generator was triggered. Then execution breaks at the bottom half of the field access instruction, using the same choice as before.

This command is not repeatable, although you can execute it several times in a row.

**Note:** Backwards-stepping may be difficult to fully understand in more complex scenarios. See [[Stepping (advanced guide)]] for details.

## Recording commands
JPF Inspector allows you to save (record) all commands executed in the current session into a file and replay (re-execute) them later in a batch manner. Recording starts automatically when JPF Inspector starts up and cannot be stopped. Only commands are recorded, not their results, so if configuration changes between the time you recorded a session and between the time you replay it, the results may change as well.
### record clear
Syntax:
```
record clear
rec clear
```
Clears all recorded commands from memory and reinitializes the recorder system as though it just started up again.
### record print
Syntax:
```
record print
rec print
```
Prints all recorded information to the console. The output may contain certain "special commands" with the prefix `callback_` that cannot be used directly by the user. The purpose of these commands is to synchronize the output with callbacks called by the Inspector server part. The printed information is the same information that will be written to a file with the command `record save`.
### record save
Syntax:
```
record save [filename]
rec save [filename]
```
Saves all recorded information to the specified file. The filename may contain spaces. 
### record execute
Syntax:
```
record execute [filename]
rec ex [filename]
```
Loads a recording from the file named [filename] and replays them (executes them) immediately. When all recorded commands are executed, the `record execute` command returns. Some commands, however, are not replayed: the `record save` command is not replayed so that we won't overwrite the recording we are currently replaying; and the `record execute` command is not replayed to avoid infinite loops.


## Choice generators
You may use JPF Inspector to manipulate choice generators.

### disable thread
Syntax:
```
disable thread [index]
enable thread [index]
dis t [index]
en ti [index]
```
Suppresses a thread from being eligible for scheduling or reenables its scheduling.

All thread begin _non-suppressed_. Disabling a thread _suppresses_ it. Enabling a thread removes its suppression.

If a choice generator would schedule a suppressed thread to run, instead it skips that thread and schedules a different thread. If there is no other thread it can schedule, it backtracks, possibly even back to the root choice generator.

It is possible to suppress the thread that is currently active. In that case, the thread will continue execution until it reaches the next scheduling choice generator.

Back-stepping through a choice generator does not affect the suppression status of threads.

Suppression status belongs to a thread index, not to the thread itself. Normally, there is no difference, but if the configuration option `vm.reuse_tid` is set to `true`, you would note that all threads sharing the same thread ID will share suppression status.

### enable choice_generators
Syntax:

```
enable [action] [generator type] choice_generators
enable [action] [generator type] cg
enable [action] cg
enable [generator type] cg
enable cg
disable [action] [generator type] choice_generators
```

Enables or disables choice generators of a particular kind to interact with the user.

Possible actions are `print` and `ask`. A choice generator whose action is set to `print` will print information to the Inspector console whenever it makes a choice. A choice generator whose action is set to `ask` will pause execution whenever it would make a choice, prints information about possible choices and prompts the user to provide a choice rather than making it on its own.

Possible generator types are `scheduling` (`sched`), `data` and `all`. Only choice generators of te specified kind are affect. 

Default values are `print` and `all`, meaning that if you execute simply `enable cg`, all choice generators will print their choices to the console. By default, if you don't use any command, all choice generators are in the disabled state.

Examples:

* `enable ask data cg` will cause the Inspector to ask the user for the next choice at each data choice generator
* `enable sched cg` will cause the Inspector to print information whenever a scheduling choice generator makes a choice

### choice_generators select
Syntax:
```
choice_generators select [index]
cg select [index]
cg select *
```

When the Inspector asks you to provide a choice to a choice generator, use this command to provide it. Inspector prints the range of possible choices (indexes) and the description of each option. If the default forward trace exists then the choice (value) used in the trace is marked by `*`. If you use the `*` character instead of an index, then this default choice will be selected. If a non-numeric value is selected then JPF stops execution just before the choice is selected and you can execute any other Inspector command. This can be used to disable asking for the choice.

_Note:_ this works only if the `ChoiceGenerator.advance` method is _not_ called outside of the core state space traversal procedure. In particular, calling this method in a custom listener breaks the user selection of next choices.

If a different value for the CG (different choice) than the value specified in the default forward trace is used, then the current default forward trace is discarded. If a breakpoint is reached and JPF execution is stopped, then the default forward trace is empty. If the user executes a backward step (over any choice generator), the default trace is created (extended).

_See also:_ [[Breakpoints (advanced guide)]] for precise details on timing.

### show choice_generators
Syntax: `show choice_generators` or `show cg`

Prints the current notification state for all kinds of choice generators (set using [`enable choice_generators`](Commands#enable-choice_generators)) and also prints the suppression status of all disabled threads (set using [`disable thread`](Commands#disable-thread)).

### used choice_generators
Syntax: `used choice_generators` or `used cg`

Prints information about choice generators. The output separated into two parts. The first part contains used choices in the current program trace. The optional second part represents the default forward trace, if it exists.

A possible output might look like this:

```
 0 --> (SCHED)  - gov.nasa.jpf.vm.choice.ThreadChoiceFromSet {id:"ROOT" ,1/1,isCascaded:false}
            java.lang.Boolean.[<clinit>] - (in file java/lang/Boolean.java:0)
 1 --> (DATA)   - gov.nasa.jpf.vm.BooleanChoiceGenerator[[id="verifyGetBoolean",isCascaded:false,{false,>true}]
            gov.nasa.jpf.vm.Verify.getBoolean - (in file gov/nasa/jpf/vm/Verify.java:-1)
```
For each choice generator, the information listed is, in order:
* Index of the transition that starts with this choice generator
* Whether it is a _scheduling_ or a _data_ choice generator
* Information about the choice generator from `jpf-core`
* Class name, method name, file name and line number of the instruction that triggered the creation of the choice generator
* Source line of that instruction, if available
