This page documents the steps that occur as JPF starts up.

To run JPF, the user usually uses the `RunJPF.jar` archive. The main class of this archive does these things in order:

* Finds the SuT's `.jpf` file (from command line arguments).
* Finds `site.properties` by looking in the current directory and ascending up until it reaches the root of the hard drive and if it fails, then it looks in the `{$user.home}/.jpf/` for the file.
* Parses `site.properties` to discover loaded modules. Finds the `properties.file` for each of these modules (it must be in their directory).
* Loads and parses, in order, all of the project files, then loads and parses the current directory's project file, if any (including directories up from the current one), then loads and parses the SuT's file. A file can be parsed multiple times, maybe? Unlike in ANT, properties are overwritten by files loaded later, so the last loaded file takes precedence. A `@using` property directive may cause additional project property files to be loaded.
* Initiates a `Config` object from all of this.

Now, if the `shell` property is set in the Config object (it will always be set for tests using the JPF Inspector), the shell class the property points to is instantiated using reflection and the constructor `Shell(Config, string[])`. Then, the shell is started by the method `start(String[])`. The string array represents command line arguments that were not handled by the RunJPF program.

If the `shell` property is not set, then the class `JPF` is instantiated and run.