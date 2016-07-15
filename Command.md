In [vsh](Shell), the [VikiLinkBot](Home)'s shell, a **command** is an atomic behavior that can be triggered by users. They are similar to [bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell))'s commands.

Formally, a command can be seen as:
* a **name**, which is used to invoke the command through the shell, as well as reference it in error messages, logs, etc.;
* a **signature**, describing what parameters the command might expect, or (in other words) how the user can customize the command;
* a **documentation**, i.e. a piece of text describing the purpose the command and how to use it;
* a **function**, possibly taking user inputs and producing an output that will be transmitted to the user or another command;
* a **grammar** (if necessary), in case the command is expecting arguments that need different parsing rules than the ordinary ones (i.e. the default ones of vsh);
* a set of **permissions**, such as `flood` or `searchlog` for instance. These are just tags that should correspond to permitted actions (“[guarantees](Guarantee)”) granted to specific [identities](Identity) by vlb modules.