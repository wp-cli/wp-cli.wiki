This page contains a list of guidelines that should inform decisions related to scope, command organization and behaviour:

### Composability is always a good idea.

One of the most useful ideas in UNIX was that of [pipelines](http://en.wikipedia.org/wiki/Pipeline_%28Unix%29).

WP-CLI commands should be composable, i.e. the output from one command should be easily pipe-able to another command.

### Readability trumps number of keystrokes.

Most of the commands in WP-CLI will be used non-interactively, so make the parameter names self-documenting.

### Stay focused.

1. Bundled commands should expose or make use of WordPress-specific functionality.
1. Bundled commands should work on any given WordPress install, no matter how it's configured.
1. Bundled commands should not require the presence of any plugin or theme.