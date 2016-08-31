This page described native threads that are running while JPF Inspector is active.
It is recommended you read [[JPF Inspector Architecture]] first.

There are several major threads:

* The front-end thread
* The commands execution thread
* The callbacks thread
* The JPF thread

If the chosen front-end is the basic graphical shell, the the front-end thread is the Swing thread that responds to events such as mouse clicks. The thread creation diagrams then looks like this:

![Swing thread diagram](https://github.com/Soothsilver/gsoc-inspector/blob/master/documentation/img/Thread Diagram Swing.png?raw=true "Swing thread diagram")

First, the **main thread** creates the Swing application and then terminates. The rest of the work is done by the AWT event dispatching thread (here called the **Swing thread**). During the creation of JPF Inspector's console panel, it creates the **command execution thread** that is responsible from reading the user's input and executing commands and the **callback sender thread** that allows the Inspector server to communicate information to the client. Then the user can work with the form.

The JPF thread does not exist at this point yet. It is created either by the shell if you click the button "Verify" or by the Inspector's command execution thread if you execute the command `run`. The JPF thread merely runs `jpf.run()` and the rest happens in the code of `jpf-core`.

When you use the command-line front end, the diagram is a little bit simpler:

![Console thread diagram](https://github.com/Soothsilver/gsoc-inspector/blob/master/documentation/img/Thread Diagram Console.png?raw=true "Console thread diagram")

The only difference is that the command execution thread and the AWT event dispatch thread were rolled into the main thread.

### Thread communication

Here's a diagram describing the primary ways in which the main threads communicate with each other:

![Communications diagram](https://github.com/Soothsilver/gsoc-inspector/blob/master/documentation/img/Thread Communications.png?raw=true "Communicationsdiagram")

The hexagons represent mutexes and condition variables.

To display information to the user, both the *command execution thread* and the *callback thread* use the same **PrintStream**. However, the PrintStream class is thread-safe so this is not a problem.

Stepping and breakpoint commands create breakpoints and the JPF thread (via the `InspectorListener`) tests them. Access to the breakpoints is synchronized via a lock on the collection of breakpoints.

For synchronizing callbacks, a producer-consumer pattern is used where the JPF thread creates callbacks and pushes them into the queue and the callback sender thread reads callbacks from the queue and prints them to the console. A condition variable is used.

Most of the inter-thread interaction happens between the command execution thread and the JPF thread:

1. The command execution thread may request the JPF thread to stop or terminate; to do this, it sets a boolean flag in the server which the JPF thread periodically polls.
2. When the JPF thread determines that it should pause (either because it hit a breakpoint or because the command execution thread requested it), it blocks on the `StopHolder`'s condition variable. Then, only the command execution thread has the capacity to cause the JPF thread to resume by calling `notify` on the `StopHolder`, for example when the user executes `run` or a stepping instruction.


### Futher information

The commands execution thread is launched by the Inspector front-end. It waits for the user to type in a command and press Enter, then it executes the command. Thus, most commands (both their client and server operations) run entirely on the commands execution thread. However, the "run" command may launch the shell's Verify command. To do this, it _creates_ a new thread on which the command is launched and this new thread becomes the JPF thread (because the Verify command will call `jpf.run()`).

Both the commands execution thread and the JPF thread (via `InspectorListener`) may access server components, which is why synchronization is necessary. 

For synchronization, we mainly use condition variables. Condition variables exist on multiple objects but the most important one is the _StopHolder_ object that is used to start and stop JPF.

### Image errors

The callback sender thread does not actually include any code that is run inside the Inspector client. It merely writes writes to the same `PrintStream`.