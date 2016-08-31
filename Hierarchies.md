Significant part of the Inspector codebase deals with hiearchies of expressions.

These are the primary ones:

* **Commands:** Separate from other hierarchies and all commands inherit simply from `ClientCommand`.

## Hierarchy 1

* **ExpressionNodeInterface:** Implementors of this interface are nodes in the original expression syntax tree that is created by the ANTLR parser. They don't do any evaluation when constructed and are constructed once at the time the command is executed. There are two main subinterfaces:
  * **ExpressionStateInterface** that represents program state expressions like `#thread` or `2` (see [Expression syntax])
  * **ExpressionBooleanInterface** that represents hit conditions like `pos=Filename.java:80` (see [Hit Condition Syntax])
  * Hit conditions are then evaluated from the `InspectorListener` by calling their `evaluateExpression` function.
  * Nodes that are program state expressions return an instance of the next hierarchy with `getResultExpression`.

## Hierarchy 2

* **StateNodeInterface:** This is a server-side node that represents the types that may be printed out to the user - const, stack frame, thread, element, array etc. However, to get this result, one calls the `getResultExpression` method to get an element of the third hieararchy.

## Hierarchy 3

* **ProgramStateEntry:** This is common to both client and server and contains nearly the fully evaluated result. Properties of this abstract class and its subclasses are mostly strings, ready to be printed to the console. ProgramStateEntry objects are instantiated by `getResultExpression` of nodes of the second hieararchy.
* `ProgramStateEntry` instances are printed to the console using the visitor found in the `CmdPrint` command.

## Program State Explorer Hierarchy

This is a completely separate hierarchy from the three primary ones and is used for the graphical tree view of program state in the Swing GUI.