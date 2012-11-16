Each command has its own class; the public methods of that class are its subcommands.

A typical wp-cli class looks like this:

```php
<?php
/**
 * Implements example command.
 *
 * @package wp-cli
 * @subpackage commands/community
 * @maintainer Andreas Creten (http://twitter.com/andreascreten)
 */
class Example_Command extends WP_CLI_Command {

	/**
	 * Prints a greeting.
	 *
	 * @synopsis <name>
	 */
	function hello( $args, $assoc_args ) {
		list( $name ) = $args;

		// Print a success message
		WP_CLI::success( "Hello $name!" );
	}
}

WP_CLI::add_command( 'example', 'Example_Command' );
```

### Loading commands

Files stored in `src/php/wp-cli/commands/internal` or `src/php/wp-cli/commands/community` are automatically loaded.

If you want to register the command from within your plugin, you might want to add a check to see if wp-cli is running:

```php
if ( defined('WP_CLI') && WP_CLI ) {
	include( dirname(__FILE__) . '/my-command.php' );
}
```

### Using arguments

In order to handle arguments, you have to add two parameters to your sub-command: `$args` and `$assoc_args`

```php
	function hello( $args, $assoc_args ) {
	  /* Code goes here*/
	}
```

`$args` variable will store all the positional arguments:

```
$ wp example hello Joe Doe
```

```php
WP_CLI::line( $args[0] ); // Joe
WP_CLI::line( $args[1] ); // Doe
```

`$assoc_args` variable will store all the arguments defined like `--key=value` or `--flag`

```
$ wp example hello --name='Joe Doe' --verbose
```

```php
WP_CLI::line( $assoc_args['name'] ); // Joe Doe
WP_CLI::line( $assoc_args['verbose'] ); // true
```

Also, you can combine argument types:

```
$ wp example hello --name=Joe foo --verbose bar
```

```php
WP_CLI::line( $assoc_args['name'] ); // Joe
WP_CLI::line( $assoc_args['verbose'] ); // true
WP_CLI::line( $args[0] ); // foo
WP_CLI::line( $args[1] ); // bar
```
