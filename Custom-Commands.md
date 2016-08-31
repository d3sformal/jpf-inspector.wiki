You may create your own custom commands in Java and then use them from the Inspector console.

### Example

Create the following Java file and put in the native classpath of JPF or the Inspector:

```Java
package mypackage;

import gov.nasa.jpf.inspector.client.JPFInspectorClient;
import gov.nasa.jpf.inspector.interfaces.CustomCommand;
import gov.nasa.jpf.inspector.interfaces.JPFInspectorBackEndInterface;

import java.io.PrintStream;

public class CustomPrintCommand implements CustomCommand {

  @Override
  public String[] getNames() {
    return new String[] {
            "print1",
            "print2"
    };
  }

  @Override
  public String getHelpText() {
    return "This is the custom command's short description.";
  }

  @Override
  public boolean isSafeToExecuteWhenNotPaused() {
    return true;
  }

  @Override
  public void execute(String arguments, JPFInspectorClient client, JPFInspectorBackEndInterface server, PrintStream outStream) {
    outStream.println("The custom command has been executed.");
  }
}
```

then add this line to your application configuration file:

```
jpf-inspector.custom_commands=mypackage.CustomPrintCommand
```

Then, you may launch the Inspector and use the custom command:

```
This is the JPF Inspector console for debugging the target "simpleTest1".
Type "hello" to test if the Inspector is working or "help" to get a list of commands.
cmd>print1
The custom command has been executed.
cmd>
```



### Documentation

#### Definition of a custom command

To add a new custom command, create a class that implements the interface
`gov.nasa.jpf.inspector.interfaces.CustomCommand` and put it in the Inspector's native classpath. In addition, the class must have a parameterless constructor.

Then load the custom command by putting the following line in a configuration file loaded by JPF:

`jpf-inspector.custom_commands=[commandName1],[commandName2],...`

where `[commandName1]` is the fully qualified name of the class that implements the `CustomCommand` interface.

This interface is well documented and its method's javadocs explain what each method must do.

```Java
interface CustomCommand {
 String[] getNames();
 String getHelpText();
 boolean isSafeToExecuteWhenNotPaused();
 void execute(String arguments, JPFInspectorClient client, JPFInspectorBackEndInterface server, PrintStream outStream);
}
```

#### Custom command execution

Execution of custom commands mirrors that of [aliases](Aliases), except that the rest of the command line, after the name of the custom command, is passed to the command as a single string. The custom class itself is responsible for parsing the arguments if that is necessary.

You may view all loaded custom commands by typing `help` in the Inspector console.

### Maintainer documentation: Built-in commands

If you have more intimate knowledge of the Inspector, you might prefer to create a built-in command rather than a custom one.

A built-in command can make use of the ANTLR grammar parser which has several advantages:

* It may use Inspector keywords.
* It may use the grammar for parsing arguments so it doesn't need to do string parsing itself.

However, it is more time-intensive. To create a built-in command, you must usually make at least the following changes:

1. Add a new terminal to the lexer.
2. Add the new terminal to the list of terminals in the grammar.
3. Add the grammar rules for the command.
4. Create the command class.

If the command is to be added to the Inspector permanently, then also:

5. Add information about the command to the command `CmdHelp`.
6. Add information about the command to the user documentation.


#### History

There are no predefined custom commands.

The original specification of this features is part of this document:

https://docs.google.com/document/d/1yb3JnUT2zyseYtIjHqfkMClmxlVhaENQd2fKp7wKgWk/edit?usp=sharing