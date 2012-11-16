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
		WP_CLI::success( "Hello, $name!" );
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

### Docblock tags

#### `@synopsis`

The `@synopsis` describes the positional and associative arguments that the command accepts.

Example:

```php
	/**
	 * @synopsis <name> [<other-name>] --foo=<bar> [--foo2=<bar2>] [--flag]
	 */
	function hello( $args, $assoc_args ) {
		...
	}
```

`<name>` is a mandatory positional argument.

`[<other-name>]` is an optional positional argument.

`--foo=<bar>` is a mandatory associative argument.

`--foo2=<bar2>` is an optional associative argument.

`--flag` is an optional flag.

Also note that the synopsis is used for validating the arguments, before passing them to the implementation.

#### `@subcommand`

There are cases where you can't make the method name have the name of the subcommand. For example, you can't have a method named `list`, because `list` is a reserved keyword in PHP.

That's when the `@subcommand` tag comes to the rescue:

```php
	/**
	 * @subcommand list
	 */
	function _list( $args, $assoc_args ) {
		...
	}

	/**
	 * @subcommand do-chores
	 */
	function do_chores( $args, $assoc_args ) {
		...
	}
```

#### `@alias`

With the `@alias` tag, you can add another way of calling a subcommand. Example:

```php
	/**
	 * @alias hi
	 */
	function hello( $args, $assoc_args ) {
		...
	}
```

```
$ wp example hi Joe
Success: Hello, Joe!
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

### Manual Pages

Built-in subcommands have dedicated man pages (not available in the PEAR package), which you can access by running something like this:

```
$ wp help post create
```

If you would like to add something similar for your commands you'll need to tell WP-CLI where to look for them:

```php
WP_CLI::add_man_dir( __DIR__ . '/man', __DIR__ . '/man-src' );
```

The first parameter is the path to the compiled man pages, while the second is the path to their sources, in Markdown format.

For the comamnd above, the source file woud be: `man-src/example-hello.txt`
 
To generate the man file, you'll need to have the [ronn gem](http://rubygems.org/gems/ronn) installed on your system.

Then, just run `wp example hello --man`

If everything went according to plan, you should be able to see the man page now:

```
$ wp help example hello
```
