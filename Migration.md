This page details changed made in 2016 to make JPF Inspector work with JPF8.

## Background

Development of this tool started in the scope of the  [Google Summer of Code](http://socghop.appspot.com) program in 2010 and continued in 2011 by the then-student [Pavel Jančík](http://d3s.mff.cuni.cz/~jancik/)  and the mentor [Pavel Parízek](http://d3s.mff.cuni.cz/people/parizek/). Some modifications have been made since then but the tool was largely abandoned.

Between 2011 and 2016, JPF kept evolving, going from version 6 to version 8 and moving to more current versions of Java. However, the JPF Inspector code was not brought along and ceased to work with the current versions of JPF and could not be used anymore.

As part of [a 2016 Google Summer of Code project](https://summerofcode.withgoogle.com/projects/#4977357207109632), the project had to be updated to work with the most recent version of Java Pathfinder.

JPF is modular but the JPF Inspector depended on only two other modules - `jpf-core` and `jpf-shell` - both of which were already updated to JPF8.

## Migration changes
These items caused the old Inspector codebase to be incompilable against JPF8.

* The version of the ANTLR grammer generator used was not compatible with Java 8.
  * New version of ANTLR (version 4) was downloaded and is now being used, and the grammar files were updated to work with the new version.
* Since JPF6, many classes inside the gov.nasa.jpf.jvm package were moved to gov.nasa.jpf.vm package and the class JVM was renamed VM.
  * Appropriate classes were imported from the new namespace. Rename refactoring.
* Listeners now require `ThreadInfo` and other parameters as arguments and cannot extract them from the `VM`.
  * Listeners implemented in the Inspector have changed signatures to implement the new Listener interface. Calls to `getLastInstruction()` etc. were replaced by arguments.
* The `VM` class no longer allows access to last instruction, choice generator etc. via the functions `getLastInstruction()` and similar.
  * Patchwork-replaced with getting *current* instructions etc.
* The `Instruction` class was split into the `Instruction` abstract class and the `JVMInstruction` interface used for a Visitor pattern. Probably all of the Instruction subclasses implement `JVMInstruction` but the abstract class itself does not.
  * The new Inspector code hardcasts the received Instructions to JVMInstructions. Provided that indeed all Instruction subclasses will always implement JVMInstruction, this will not be an issue.
* `ClassInfo.getLoadedClasses()` and `ClassInfo.getResolvedClassInfo()` were removed.
  * These were replaced with calls to `ClassLoaderInfo` static methods but it remains to be tested whether the replacement works.
* `StaticArea` class was removed.
  * This was replaced with using the `Statics` class but it remains to be tested.
* Testing now works differently.
  * Not yet solved.
* Running JPF Inspector triggers classpath warnings. Apparently, the path to files is mangled inside JPF, colons replaced by semicolons and new string added?
  * This problem was circumvented by removing some files from the non-native classpath in the configuration files which seems to have fixed the problem.

## Breaking changes

Many breaking changes were introduced. Previously, JPF Inspector did not have a public API, so this should not be a problem. Still, many classes and methods were renamed.

## Reversals

Some things now work differently from earlier versions of the Inspector. Notably,

* Breakpoints now stop **before** the instruction that triggers them, not after.
* Numbers are always displayed in decimal representation, not hexadecimal.

## Java version

Previously, JPF Inspector ran under Java 6. Now, it runs with Java 8 and is no longer compatible with earlier versions of Java (because we are using Java 8 features).

## Regression testing

At start of the 2016 update, there was a number of use cases prepared and also some automated tests. After the first compilation of the Inspector under JPF8, no use case was successful and the tests all failed.

This is a work in progress.


