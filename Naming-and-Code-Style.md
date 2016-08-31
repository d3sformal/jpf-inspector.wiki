## Naming
This project should be referenced as "JPF Inspector" or "the Inspector", not simply "Inspector" nor "the JPF Inspector".
JPF itself should be referenced as "JPF" or "jpf-core" or "Java Pathfinder" as appropriate to cause the least confusion.

* JPF Inspector, the Inspector: this entire extension
* The Inspector console: the shell tab that displays information from the Inspector and accepts commands from the user
* The Inspector server, the Inspector client, the Inspector front-end: components of JPF Inspector


## Coding conventions

JPF Inspector is using JPF's coding conventions. These are:

* 2 space indentation (no tabs)
* opening brackets in same line (class declaration, method declaration, control statements)
* no spaces after opening '(', or before closing ')'
* method declaration parameters indent on column
* all files start with copyright and license information
* all public class and method declarations have preceding Javadoc comments
* we use camelCase instead of underscore_names for identifiers
* type names are upper case

In addition,

* use correct grammar; some functionality can get really complex and a single missing word can change the meaning of the method and then it's hard to understand