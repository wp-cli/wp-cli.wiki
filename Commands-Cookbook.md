Making a command is easy. Please read through this cookbook to get started.

## Terminology

* **Command** = top level command. Examples: `wp post`, `wp plugin`.
* **Sub-command** = child command. Examples: `wp post generate`, `wp plugin status`.

## Command types

**Internal commands**:
* Usually cover functionality offered by WordPress
* Do not depend on other components such as plugins, themes etc.
* Are maintained by the WP-CLI team

**Third-party commands**:
* commands defined inside plugins
* commands defined in [[Community Packages]]

If you're a plugin author and you want to integrate with WP-CLI, we recommend you add the command directly to your existing plugin.

## Guidelines

### Naming

Please follow these guidelines when naming your commands.

* *Internal commands*: Use the singular term of the main functionality you are covering (so `plugin` instead of `plugins`).
* *Third-party commands*: Use the slug of the plugin as used in the "WordPress plugin directory":http://wordpress.org/extend/plugins/.
    * If the slug is too long you can use part of the slug or make an abbreviation, so `really-long-plugin-name` can be `rlpn`.
    * If the slug starts with `wp-` you can drop that part if there is no plugin which such slug, so `wp-super-cache` becomes `super-cache`. (Also applies for other parts that don't describe the plugin's functionality)

Our main goal is to keep the command names short and descriptive.

Some examples:

<table>
	<tr>
		<td> <strong>Plugin slug</strong> </td>
		<td> <strong>Command name</strong> </td>
		<td> <strong>Command file</strong> </td>
		<td> <strong>Command class</strong> </td>
	</tr>
	<tr>
		<td> &ndash; </td>
		<td> plugin </td>
		<td> plugin.php </td>
		<td> Plugin_Command </td>
	</tr>
	<tr>
		<td> w3-total-cache </td>
		<td> total-cache </td>
		<td> total-cache.php </td>
		<td> W3TotalCache_Command </td>
	</tr>
</table>

### Scope

Commands should always have a very specific scope, clearly reflected in the command's name. If you want to cover multiple aspects of WordPress or multiple plugins, please create separate commands.

## Loading

Internal commands are loaded on-demand, from the `src/php/wp-cli/commands/` directory.

Third-party commands can either be loaded manually from the main plugin file:

```php
<?php
// Plugin Name: My CLI Command

if ( defined('WP_CLI') && WP_CLI ) {
	include __DIR__ . '/my-command.php';
}
```

or, for [[community packages]], from the `composer.json` file.

## Anatomy

Each command has its own class; the public methods of that class are its subcommands.

A typical WP-CLI class looks like this:

```php
<?php
/**
 * Implements example command.
 */
class Example_Command extends WP_CLI_Command {

	/**
	 * Prints a greeting.
	 * 
	 * ## OPTIONS
	 * 
	 * <name>
	 * : The name of the person to greet.
	 * 
	 * ## EXAMPLES
	 * 
	 *     wp hello Newman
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

The command PHPDoc comment has 3 parts:

### Shortdesc

It's the first line in the PHPDoc:

```php
	/**
	 * Prints a greeting.
```

### Longdesc

It's the middle part in the PHPDoc:

```php
	 * ## OPTIONS
	 * 
	 * <name>
	 * : The name of the person to greet.
	 * 
	 * ## EXAMPLES
	 * 
	 *     wp hello Newman
```

It's displayed when calling `wp help hello`.

The syntax is [Markdown Extra](http://michelf.ca/projects/php-markdown/extra/).

### Docblock tags

This is the last section and it starts immediately after the longdesc:

```php
	 * @synopsis <name>
	 */
```

Here's the list of defined tags:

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

`[--foo2=<bar2>]` is an optional associative argument.

`[--flag]` is an optional flag.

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

#### `@when`

This is a special tag that tells WP-CLI when to execute the command. As of WP-CLI 0.11, it only supports a single value:

```
@when before_wp_load
```

It has no effect if the command using it is defined in a plugin.

### Arguments

In order to handle command arguments, you have to add two parameters to your sub-command: `$args` and `$assoc_args`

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