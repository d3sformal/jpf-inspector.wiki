This page lists the major additions/changes to JPF Inspector during the 2016 Google Summer of Code period. 

* Extensibility
  * [Custom hit conditions](Custom-Hit-Conditions)
  * [[Aliases]]
  * [Custom commands](Custom-Commands)
* Automated tests, including automated use case testing
* [Command-line shell](Commandline-Shell)
* New GUI elements
  * [[Quick Commands]]
  * [[Explorer Panel]]
  * [[Source Panel]]
  * [[Breakpoint Manager Panel]]
* New commands (see [[Commands]])
  * wait, terminate
  * bst, bbhit, bfa
  * "&&" (concatenation operator)
  * change breakpoint
  * disable thread
  * print_attr, set_attr (symbolic execution support)
* New hit conditions
  * method, class
  * la, lw, lr
  * aa, aw, ar
  * not
* Major additions to user and maintainer documentation
* Major rework on stepping and breakpoint timing

In addition, we attempted to eliminate all known bugs, including, among others:

* Shell tab tearing now works correctly.
* Stepping now works more often, including backwards stepping.
* JPF Inspector now works with JPF8 and Java 8.

JPF Inspector source code was also extensively refactored.

The original GSoC proposal is at:

* https://docs.google.com/document/d/17rPyo9Wk2hoAw0-PzrKiHEtaoTW_XboXCZiMjEUjZcw/edit?usp=sharing

All commits in this repository are made by Petr Hudeček over the course of Google Summer of Code 2016.

* https://github.com/Soothsilver/gsoc-inspector/commits/master

This page must not be renamed, moved or deleted. Its URL is stored with Google Summer of Code websites as a record of what happened during the coding period.