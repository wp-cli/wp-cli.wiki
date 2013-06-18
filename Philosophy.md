This page contains a list of guidelines that should inform decisions related to scope, command organization and behaviour:

### Composability is always a good idea.

One of the most useful ideas in UNIX was that of [pipelines](http://en.wikipedia.org/wiki/Pipeline_%28Unix%29).

WP-CLI commands should be composable, i.e. the output from one command should be easily pipe-able to another command.

### Readability trumps number of keystrokes.

Most of the commands in WP-CLI will be used non-interactively, so make the parameter names self-documenting.

### Stay focused.

1. If a command isn't using any WordPress-specific functionality, it doesn't belong in WP-CLI.
2. If a command has a very narrow use-case, it belongs in a plugin. (related to the composability idea)