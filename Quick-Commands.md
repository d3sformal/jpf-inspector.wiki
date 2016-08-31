The most common operations of the Inspector can be accessed using quick commands in the toolbar.

[[QuickCommands.png]]

In order, the following quick commands are always available:

* Test application
* Verify application (launches JPF)
* Back Step Out
* Back Step Over
* Back Step In
* Back Step Instruction
* Run/Continue
* Step Instruction
* Step In
* Step Over
* Step Out

Besides these commands, you may also add your own commands to the toolbar using configuration files. To do this, use properties like this:

```
jpf-inspector.toolbar.[quick-command-name] = [actual-command]
```

For example, the "cmc" command in the screenshot above is defined like this:

```
jpf-inspector.toolbar.cmc = cr bp it=any && run && wait
```

It makes use of the `&&` command concatenation operator. See [[Commands]] for more information on that.

There is no way to associate an icon or a text that includes whitespace with a quick command. When you hover mouse above a quick command, a tooltip shows what command would actually be executed.

_Commands executed this way are run in the AWT event dispatch thread, not in the command processing thread. This means that an error may occur if you run a command from the console, don't wait for its completion and then click on a quick command. Also note that as long as a quick command is running, the GUI will appear frozen._
