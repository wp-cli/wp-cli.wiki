**Note:** All of this is a work in progress.

## Creating community packages

Some custom commands can't be packaged as WordPress plugins, since they need to [run early](https://github.com/wp-cli/wp-cli/issues/335#issuecomment-19702294), before WordPress is loaded.

Therefore, these custom commands should be distributed as [Composer libraries](https://getcomposer.org/doc/02-libraries.md) instead.

That basically means creating a `composer.json` file. Example: https://github.com/pixline/wp-cli-theme-test-command/blob/master/composer.json

Note the `autoload` part:

```
  "autoload": {
    "files": [ "wp-cli-theme-test-command.php" ]
  }
```

This tells Composer which file to load.

Existing packages are listed here: http://wp-cli.org/package-index/

To add a package to the index, see https://github.com/wp-cli/package-index#readme

## Installing community packages manually

Assuming you have WP-CLI installed using the [instructions on wp-cli.org](http://wp-cli.org#install), you can do this:

1) Go to the directory containing the root `composer.json` file and update to the latest dev version (currently 0.11-alpha2):

```bash
cd ~/.wp-cli
composer require wp-cli=dev-master
```

2) Add the WP-CLI package index:

```bash
composer config repositories.wp-cli composer http://wp-cli.org/package-index/
```

3) Install the package:

```bash
composer require danielbachhuber/wp-cli-stat-command=dev-master
```

## Package manager (`wp package` command)

To make it easier to discover and install community packages, Daniel Bachhuber proposed an [initial implementation][1] (git-based) of a package manager for WP-CLI. After a planning period, we came up with a [document][2] that describes how all this will work (basically, it will be a wrapper around Composer).

[1]: https://github.com/wp-cli/wp-cli/pull/424
[2]: https://docs.google.com/document/d/1OIBHdmZ2tttbTZT1yjbnju5U3Am8zQQrl4yHR7o-gKQ/