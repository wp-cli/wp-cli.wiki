## What are community packages?

A community package is basically a [Composer library](https://getcomposer.org/doc/02-libraries.md), usually containing a WP-CLI command.

There are several advantages to distributing custom commands as community packages, instead of bundling them in plugins:

* available on all WordPress installs, as opposed to just where the plugin is activated
* can [run early](https://github.com/wp-cli/wp-cli/wiki/Commands-Cookbook#when), before WordPress is loaded
* better visibility (if they're submitted to the [package index](http://wp-cli.org/package-index/))

## Installing a package (without Composer)

To install a package, you can just download it or clone it.

Here's an example for the [wp server](https://github.com/wp-cli/server-command) command:

```
cd ~/.wp-cli
mkdir commands
git clone https://github.com/wp-cli/server-command.git commands/server
```

The last step is to create or edit the `config.yml` file so that it looks like this:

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

This tells Composer which file to load.

At the top of the `command.php` file, you should check if WP-CLI is being run:

```php
if ( !defined( 'WP_CLI' ) ) return;
```

This prevents fatal errors when the Composer `autoload.php` file is used by other scripts.

## Adding your package to the index

Existing packages are listed here: http://wp-cli.org/package-index/

1. Go to the [repositories.txt](http://github.com/wp-cli/package-index/blob/master/repositories.txt) file and press the "Edit" button.
2. Add your package's repository URL to the file.
3. Write a short summary for the change and click "Propose File Change".

The Github UI will take care of forking and opening a pull request for you.
