You may create your own _aliases_ for commands. An alias is a new short name for a command and it may also include parameters.

### Examples

You might define a few aliases like this in your configuration files:

```
jpf-inspector.alias.c = continue
jpf-inspector.alias.heap = print #heap[*]
jpf-inspector.alias.brk = create breakpoint hit_count <= 1 position=*:{0}
```

When you do, then you may then uses these aliases in the command console:

* Use only `c` instead of `continue`.
* Use only `heap` instead of `print #heap[*]`
* Use, for example, `brk 7` to create a single-hit breakpoint that hits on the 7th line of any file.

### Documentation
#### Definition of new aliases

You may define new aliases in any configuration file loaded by JPF. To create an alias, add a property like this:

 `jpf-inspector.alias.[alias-name-here] = [aliased-command]`

And it will be loaded when the Inspector starts up.

The aliased command may include arguments. The sequence `{0}` refers to the first argument, `{1}` to the second and so on. You may use arguments up to `{9}` in this way.

You may also use the special argument `{*}` which stands for the entire command line after the name of the alias.

You __must not__ use an existing Inspector keyword as an alias. For example, you cannot name your alias `breakpoint` or `data`, even though these words aren't commands themselves.

#### Alias evaluation

When your command begins with the name of the alias, the command is transformed into its aliased command and all arguments are replaced. Arguments are separated by any number of spaces. The argument numbers must correspond or the alias execution will fail.

An alias __may__ refer to other aliases, but there must not be a circular dependency.

An alias may be used with command concatenation.

So, for example, the following aliases will work:

```
jpf-inspector.alias.r = run
jpf-inspector.alias.begin_and_wait = r && wait && print #thread[0]
```

#### Predefined aliases

There are some predefined aliases in the Inspector.

You may use the command `help` to view all loaded aliases.


#### History

The original specification of this features is part of this document:

https://docs.google.com/document/d/1yb3JnUT2zyseYtIjHqfkMClmxlVhaENQd2fKp7wKgWk/edit?usp=sharing