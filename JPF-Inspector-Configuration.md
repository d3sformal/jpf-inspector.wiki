JPF Inspector may be configured. Most default configuration happens in the `jpf.properties` file in the `jpf-inspector` folder but it may be overwritten with properties from the system under test or in other ways as usual for JPF. 

It is possible this document will become out of date. However, all configuration options should have their defaults set in the Inspector's `jpf.properties` file and you may find additional, undocumented, options there.

### Basic Configuration
* `shell`: In your SuT properties file, you must put a shell such as `shell=.shell.basicshell.BasicShell` to use JPF Inspector. If you don't set up a shell in this way, JPF Inspector won't launch at all. There are two shells that you might want to use:
   * `.shell.basicshell.BasicShell` for the standard Swing shell
   * `.inspector.frontends.cmd.CommandLineShell` for the [command-line shell](Commandline-Shell)
* `jpf-inspector.ignore_breakpoints_in_ignored_classes`, if set to `true` will cause breakpoints to be ignored when the topmost stack frame is in a ignored class (as specified in the configuration file).
   * `jpf-inspector.ignored_classes` determines the ignored classes for the purposes of ignoring breakpoints. You may use the `*` sign as a wildcard. The default value is `java.*,javax.*,sun.*`.
* `shell.panels` determines what Inspector panels are displayed in the Swing shell

### Other configuration properties


* `jpf-inspector.theme` determines whether the console is displayed as black text on white background (default) or white text on black background. Use the value `black_on_white` for the first option and `white_on_black` for the second option.
* `jpf-inspector.request_focus_on_verify`: If true, then, after the `run` command is executed, the Inspector console should remain visible
* `jpf-inspector.safe_mode` determines whether you can unsafely execute commands even though JPF is currently running. For example, using the command "print" while execution is not stopped usually results in an error and so it will be prevented in safe mode. It is recommended to use the default value `true`.
* `jpf-inspector.batch_mode` determines whether batch mode is active; in batch mode; batch mode only works with the commandline shell; in batch mode,
   * Prompts are not being displayed.
   * If `jpf-inspector.batch_mode.echo_input` is true, then all input commands will be printed back on the screen along with prompts.
* `jpf-inspector.wait_after_run`
   * If true, then the commands that cause JPF execution to be resumed (`run` and stepping commands) do their work and then block the command execution thread until JPF becomes stopped again. This is useful in executing batch scripts because that's what you want anyway. If you want this functionality only selectively, you may use commands such as `run && wait` or `step_over && wait` instead of setting this to `true`.
* `jpf-inspector.prevent_beeps`: if true, then the Inspector will override the look-and-feel of the GUI in order to prevent beeps from occurring when executing commands or typing Backspace on Windows. (On Linux, the beeps don't occur in any case.)

### Extensibility

* `jpf-inspector.custom_hit_conditions` (see [[Custom Hit Conditions]])
* `jpf-inspector.custom_commands` (see [[Custom Commands]])
* `jpf-inspector.alias.[aliasname]` (see [[Aliases]])
* `jpf-inspector.toolbar.[commandname]` (see [[Quick Commands]])
* `jpf-inspector.attribute_adaptors` (see [[Attributes (extensibility)]])
* `jpf-inspector.custom_breakpoint_exception_breaks` determines what happens when a custom command throws an exception:
   * If true, then the exception counts as a breakpoint hit.
   * If false, then the exception is swallowed and ignored.


### Search class

When using JPF Inspector, your search class must be Inspector-aware by implementing the `gov.nasa.jpf.inspector.server.jpf.SearchInspectorExtension` interface. If it doesn't, most things will still work but you may experience problems.

There are several ways to implement this extension:

1. Use the `gov.nasa.jpf.inspector.server.jpf.DFSearchInspector` search class (which is just `DFSearch` with the extension implemented).
2. Create a subclass of your preferred search class and have the subclass implement the `SearchInspectorExtension` interface. In your subclass's `terminate()` method, you must call `inspector.getStopHolder().terminating()`. See the `DFSearchInspector` class for a reference implementation.
3. Use the `gov.nasa.jpf.inspector.server.jpf.SearchWrapper` as your search class and set the configuration property `search.classwrapped` to your actual search class, such as, say, `gov.nasa.jpf.search.RandomSearch`. An example configuration would thus be:
```
search.class=gov.nasa.jpf.inspector.server.jpf.SearchWrapper
search.classwrapped=gov.nasa.jpf.search.RandomSearch
```

## Maintainer Configuration
Unless you are a JPF Inspector maintainer, you probably won't need to worry about these configuration properties:

* **Classpath loading**: `jpf-inspector` adds its folders to appropriate JPF classpaths
* **Shell panel section**: Informs JPF shell of the existence of Inspector panels.