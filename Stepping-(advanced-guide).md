This page describes advanced properties of stepping (mainly back-stepping). For basic information, see:
* [Commands: Single-stepping](Commands#single-stepping-related-commands)

### Complementarity warning

Note that backward and forward steps (`step_over`/`back_steps_over` and `step_in`/`back_step_in`) are not fully complementary. The backward step over (command `back_step_over`) followed by the forward step over (`step_over`) reaches the original starting state only if the starting state is aligned to the first instruction on the current source code line.

The same applies to other pairs of backward and forward stepping commands. If the starting state does not represent the first instruction on a given source code line (e.g. if the line is already partialy executed), then backward steps will backtrack over all executed instructions on the current line and undo also all instructions from the previous line. A subsequent forward step would stop at the beginning of next source line, i.e. at a different instruction than the instruction where the backward step had started.

### Precise timing

A step always stops execution just before an instruction, much like the majority of breakpoint hit conditions. A stepping command will _always_ move the program execution at least by one instruction forwards or backwards. **This is a reversal from how JPF Inspector worked previously.**

### Current thread only

For most backstepping commands, only the transitions where the current thread is the executing thread are considered. It is impossible to break during the execution of a different thread when using these commands.

`back_step_transition` is a notable exception to this rule.

### Interaction with breakpoints

Also note that, implementation-wise, stepping is implemented as breakpoints. That is to say, when you perform a step, what actually happens is that an internal breakpoint is created at a position where the step would end, then execution is resumed. The breakpoint is erased once it's reached. This means, however, that if there is a user-defined breakpoint between your current position and the position the user wishes to step to, the breakpoint will arrest the move and stop in the middle of the step -- and the internal breakpoint will _not_ be erased!

The above only applies to forward stepping. Breakpoints cannot be hit while back-stepping.

### Default forward trace

The default forward trace represents the longest program trace in the system under test (SuT) which JPF Inspector recently traversed during backward stepping. It is a suffix of the current program trace that leads to the state where backward stepping has been started. The default forward trace should help users to find the state where JPF has been stopped and where the inspecting started.

Choices in the default forward trace are provided to the user, if the choice generator asking mode is enabled.

These choices are used directly if the user does not specify values of the CG (e.g., when the CG print-only mode is used or during forward stepping).

This means that if you backstep through a choice generator and then move forwards again, the same choice as previously will be selected.

### Limitations

Back-stepping through the throwing of exceptions is limited. You can always use the simple `back_step_instruction` command to step back, but the commands that require knowledge of the call stack (`back_step_over`, `back_step_in` and `back_step_out`) will fail to work when backtracking through the throwing of an exception is attempted.

### When source code is unavailable

Some stepping commands, such as `step_over` or `back_step_over` require some instructions to have an associated source file in order to check what line they are on. Their behavior is undefined for situations where the source code is not available.

### When we reach end of execution

It can happen that during forward stepping, JPF backtracks: If it reaches a state from which no more states can be generated (for example, it reaches the program endpoint or it reaches a state that matches and old state), JPF will backtrack.

If this backtracking happens while forward stepping is in progress, JPF Inspector will stop before the first instruction of the first transition after the backtracking completes. Some stepping commands may issue a warning when this happens.