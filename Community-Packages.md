The following is just a proposal; it's not implemented yet: https://github.com/wp-cli/wp-cli/pull/424

## Why?

Distributing WP-CLI commands as community packages has several advantages over distributing them as plugins:

### Not tied to a single WordPress instance

Once you have a package installed, the command(s) defined therein will be available to all WordPress installs.

### Discoverability

With a simple `wp package browse` command, you can see all available packages. Much easier than scouring the wordpress.org repository or Google.

## How?

The system will have two parts:

### The package directory

The wp-cli.org website will have a section that will list packages that the community has developed. Kind of like packagist.org, but only for WP-CLI.

To have your package listed in the directory, you will just need to open a pull request against a designated github repository.

### The `wp package` command

List of subcommands:

* `browse` - show available packages
* `list` - show installed packages
* `install <vendor>/<name>` - install a particular package
* `uninstall <vendor>/<name>` - uninstall a particular package
* `update [<vendor>/<name> [--version=<version>]]` - update one or more installed packages