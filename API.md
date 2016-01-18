Below are the list of utilities meant to be used by commands.

**Notice:** Functions and methods not listed here are considered part of the private API. They may change or disappear at any time.

### Defining commands

* `WP_CLI::add_command( $name, $class, $args = array() )` - used for registering a command

### Output

* `WP_CLI::line( $msg )` - prints a line on STDOUT
* `WP_CLI::print_value( $arg, $assoc_args = array() )` - prints a variable on STDOUT
* `WP_CLI::colorize( $msg )` - formats strings with colors (pass it to `WP_CLI::line()`)

* `WP_CLI::log( $msg )` - logs an action (usually on STDOUT)
* `WP_CLI::success( $msg )` - prints a success message on STDOUT
* `WP_CLI::warning( $msg )` - prints a warning on STDERR
* `WP_CLI::error( $msg, $exit = true )` - prints an error on STDERR, exits with code 1 if `$exit` argument is true.

### Input

* `WP_CLI::confirm( $msg )` - used for asking the user to confirm an action
* `WP_CLI::read_value( $arg, $assoc_args = array() )` - reads a variable from STDIN

### Execution

* `WP_CLI::launch( $command )` - launches an external process
* `WP_CLI::run_command( $args, $assoc_args = array() )` - launches another WP-CLI command

### Misc

* `WP_CLI::set_logger( $logger )` - set the logger object to use

Also, don't forget all the utilities provided by [php-cli-tools](https://github.com/wp-cli/php-cli-tools).