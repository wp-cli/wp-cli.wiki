This page contains some history on various implementation details of WP-CLI.

### Man Page Generation

Initially, to add help text for a command, you created a static `help()` method in your class. ([48a8887d](https://github.com/wp-cli/wp-cli/commit/48a8887d46be25e0c0ad326975729ec816c17331))

Then, you would create a command.txt markdown file and compile it with the `ronn` gem ([#24](https://github.com/wp-cli/wp-cli/issues/24)).

Then, the help text would be generated on the fly, without the need for compilation. ([#548](https://github.com/wp-cli/wp-cli/pull/548))