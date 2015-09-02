## What are community packages?

A community package is basically a [Composer library](https://getcomposer.org/doc/02-libraries.md), usually containing a WP-CLI command.

**Note**: The WP-CLI Package Index is unavailable while we [determine a new direction](https://github.com/wp-cli/wp-cli/issues/1564) for community packages.

There are several advantages to distributing custom commands as community packages, instead of bundling them in plugins:

* available on all WordPress installs, as opposed to just where the plugin is activated
* can [run early](https://github.com/wp-cli/wp-cli/wiki/Commands-Cookbook#when), before WordPress is loaded
* better visibility (if they're submitted to the [package index](http://wp-cli.org/package-index/))

## Installing a package (without Composer)

We're going to use the [wp server](https://github.com/wp-cli/server-command) command as an example:

First, download the code. We're going to put all the third-party commands in a `commands` subfolder, to keep things tidy:

```
mkdir -p ~/.wp-cli/commands
git clone https://github.com/wp-cli/server-command.git ~/.wp-cli/commands/server
```

Then create or edit the `~/.wp-cli/config.yml` file so that it looks like this:

```
require:
  - commands/server/command.php
```

And that's it. You should now be able to run `wp server`.

If you want to add another command, you would again have to download it and edit `config.yml`:

```
require:
  - commands/server/command.php
  - commands/some-other/command.php
```

A fancier way to handle this is by using Composer, which is described below.

## Setting up the package index

1) Go to the directory where you want the packages to be installed. For example:

```bash
mkdir -p ~/.wp-cli
cd ~/.wp-cli
```

2) Install Composer, if you don't have it already:

```bash
curl -sS 'https://getcomposer.org/installer' | php
```

3) Create a `composer.json` file, if you don't have one already:

```bash
php composer.phar init --stability dev --no-interaction
php composer.phar config bin-dir bin
php composer.phar config vendor-dir vendor
```

4) Add the WP-CLI package index:

```bash
php composer.phar config repositories.wp-cli composer 'http://wp-cli.org/package-index/'
```

5) Create a `config.yml` file, if you don't already have it, and add these lines to it:

```yaml
require:
  - vendor/autoload.php
```

That's the magic that makes WP-CLI load the files installed via Composer.

Here's also a [script](https://gist.github.com/scribu/8107318) that performs the same steps.

## Installing a package

And now it's time for the payoff: installing a package with a single command:

```bash
php composer.phar require danielbachhuber/wp-cli-stat-command=dev-master
```

## Creating community packages

All you need to do is create a `composer.json` file. Example: https://github.com/wp-cli/server-command/blob/master/composer.json

Note the `autoload` part:

```
  "autoload": {
    "files": [ "command.php" ]
  }
```

This tells Composer which file to load. Here's how that `command.php` file should look:

```php
if ( !defined( 'WP_CLI' ) ) return;

class My_Command extends WP_CLI_Command {

    ...

}

WP_CLI::add_command( 'my-command', 'My_Command' );
```

**Note:** WordPress is loaded after your command, so don't call any of its functions (such as `add_action`) immediately in the file.

An easy way to test if your command is loaded properly is by using the `--require` global parameter, like so:

```
wp --require=command.php my-command
```

## Using a custom install path

`~/.wp-cli/config.yml` is the default path but if you want community commands to be available for more than 1 user then you can do something like `WP_CLI_CONFIG_PATH=/etc/wp-cli/config.yml wp`

## Adding your package to the index

Existing packages are listed here: http://wp-cli.org/package-index/

1. Go to the [repositories.txt](http://github.com/wp-cli/package-index/blob/master/repositories.txt) file and press the "Edit" button.
2. Add your package's repository URL to the file.
3. Write a short summary for the change and click "Propose File Change".

The Github UI will take care of forking and opening a pull request for you.
