The following is just a proposal; it's not implemented yet: https://github.com/wp-cli/wp-cli/pull/424

## Why?

Distributing WP-CLI commands as community pakcages has several advantages over distributing them as plugins:

### Not tied to a single WordPress instance

Once you have a package installed, the command(s) defined therein will be available to all WordPress installs.

### Discoverability

With a simple `wp package browse` command, you can see all available packages. Much easier than scouring the wordpress.org repository or Google.