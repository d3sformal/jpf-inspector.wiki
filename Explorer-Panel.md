The visual Explorer allows you to view the entire program state in a graphical treeview.

[[Explorer.png]]

The Explorer is capable of displaying everything that the command `print` can display and, just like `print`, it only works when JPF execution is paused.

In the Explorer, you can view all objects on the heap, the static representation of all loaded classes and, most importantly, local variables of all threads.

#### Details
_Children are created on-the-fly. It is possible to expand recursively, as seen on the screenshot above._

_The icons represent the relationship of a child with its parent. The "I" icon means "instance field" and the "S" icon means "static field"._

_The top stack frame and the stack frame 0 are always the same object. The reason for having both is that as you step through an execution, the "Top Stack Frame" will always show the top stack frame, whereas the stack frame "0" is tied to the actual stack frame, not to its position, so if you have stack frame 0 selected and a method is called, the old stack frame (now stack frame 1) will remain selected._