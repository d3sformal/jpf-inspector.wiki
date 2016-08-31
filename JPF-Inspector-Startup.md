## Startup sequence via jpf-shell

JPF Inspector is used if the appropriate panel (`JPFShellInspectorPanel`) is added to the shell. When the panel is instantiated, it creates an instance of `InspectorClient` which creates an instance of `InspectorServer`. Then the panel launches the command processing thread which calls the client whenever a command is to be executed.

JPF itself starts up only when the Verify command is fired, either from the shell GUI or by using the "run" command. Via the `afterJPFInit` event in the panel, the JPF instance is passed, via the client, to the server and by this point we can say that the Inspector is fully initialized.

## Miscellaneous
JPF Inspector is launched through the `jpf-shell` module which starts `JPF` only once the VerifyCommand is executed. This happens when the user clicks the 'Verify' button in the shell or, if using the Inspector, when the user executes the `run` command.

Until then, the JPF is not initialized. As a side effect, its logging features are not initialized, which is why we have to set log levels on our own in the Inspector, without depending on JPF config's initialization. This does have undesirable side-effects, though - our initialization is duplicated and not as thorough, so maybe in the future it would be beneficial to somehow trigger JPF's logging system's initialization from the Inspector or, better yet, from the shell.