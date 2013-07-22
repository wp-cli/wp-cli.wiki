**Note:** All of this is a work on progress.

## Early commands

Some custom commands can't be packaged as WordPress plugins, since they need to [run early](https://github.com/wp-cli/wp-cli/issues/335#issuecomment-19702294), before WordPress is loaded.

Therefore, these custom commands should be distributed as [Composer libraries](https://getcomposer.org/doc/02-libraries.md) instead.

## Installing community packages manually

Assuming you have WP-CLI 0.11-alpha or newer installed using the [instructions on wp-cli.org](http://wp-cli.org#install), you can do this:

1) Go to the directory containing the root `composer.json` file:

```bash
cd ~/.wp-cli
```
## Package directory

2) Add the repository containing the desired package:

```bash
composer config repositories.stat vcs https://github.com/danielbachhuber/wp-cli-stat-command
```

3) Install the package:

```bash
composer require danielbachhuber/wp-cli-stat-command=dev-master
```

## Package manager (`wp package` command)

To make it easier to discover and install community packages, Daniel Bachhuber proposed an [initial implementation][1] (git-based) of a package manager for WP-CLI. After a planning period, we came up with a [document][2] that describes how all this will work (basically, it will be a wrapper around Composer).

[1]: https://github.com/wp-cli/wp-cli/pull/424
[2]: https://docs.google.com/document/d/1OIBHdmZ2tttbTZT1yjbnju5U3Am8zQQrl4yHR7o-gKQ/