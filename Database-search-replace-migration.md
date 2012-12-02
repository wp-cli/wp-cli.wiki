Compare and contrast existing database cli tools, with the goal of implementing a search/replace/migrate command in wp-cli:

### db-migrate

What: Complex migration system, involving PHP callbacks and YAML.

Status: [pull request](https://github.com/wp-cli/wp-cli/pull/57/) (stale)

Github issue: [#57](https://github.com/wp-cli/wp-cli/issues/57)

### migrate-tool

What: Data migration system, using JSON files.

Status: [wp-cli fork](https://github.com/jghazally/wp-cli/commit/4020c024dde20fcbf5d498cb6102d19f7d1f3a80)

Github issue: none

### migrate-db

What: wp-cli wrapper for [WP Migrate DB](http://wordpress.org/extend/plugins/wp-migrate-db/) plugin.

Status: [implemented](https://github.com/duncanjbrown/wp-cli/blob/master/src/php/wp-cli/commands/community/migrate.php) in a wp-cli fork (no pull request).

Github issue: none

Link: http://duncanjbrown.com/migrate-your-wp-database-in-one-command/

License: unspecified

### Search-Replace-DB

What: Generic search/replace cli tool.

Status: [separate project](https://github.com/interconnectit/Search-Replace-DB)

Github issue: [#118](https://github.com/wp-cli/wp-cli/issues/118)

License: WTFPL for main search/replace logic; unknown for cli wrapper

### wp-migrate

What: Generic search/replace cli tool.

Status: [separate project](https://github.com/webord/wp-migrate)

Github issue: none

License: unspecified

### wpurl

What: Simple URL search/replace tool.

Status: [separate project](https://github.com/kieranmasterton/wpurl)

Github issue: none

License: GPL