Compare and contrast existing database cli tools, with the goal of implementing a search/replace/migrate command in wp-cli:

### db-migrate

What: Complex migration system, based on callbacks.

Status: [pull request](https://github.com/wp-cli/wp-cli/pull/57/) (stale)

Github issue: [#57](https://github.com/wp-cli/wp-cli/issues/57)

### migrate-db

What: Simple db migration/backup command.

Status: [implemented](https://github.com/duncanjbrown/wp-cli/blob/master/src/php/wp-cli/commands/community/migrate.php) in a wp-cli fork (no pull request).

Github issue: none

### Search-Replace-DB

What: Generic search/replace tool.

Status: [separate project](https://github.com/interconnectit/Search-Replace-DB)

Github issue: [#118](https://github.com/wp-cli/wp-cli/issues/118)

License: WTFPL for main search/replace logic; unknown for cli wrapper

### wpurl

What: Simple URL search/replace tool.

Status: [separate project](https://github.com/kieranmasterton/wpurl)

Github issue: none

License: GPL