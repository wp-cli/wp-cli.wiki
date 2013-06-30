## Early commands

Some custom commands can't be packaged as WordPress plugins, since they need to [run early](https://github.com/wp-cli/wp-cli/issues/335#issuecomment-19702294), before WordPress is loaded.

Therefore, these custom commands should be distributed as [Composer libraries](https://getcomposer.org/doc/02-libraries.md) instead.

## Package manager & directory

To make it easier to discover and install community packages, Daniel Bachhuber proposed an [initial implementation][1] (git-based) of a package manager for WP-CLI. After a planning period, we came up with a [document][2] that describes how all this will work (basically, it will be a wrapper around Composer).

[1]: https://github.com/wp-cli/wp-cli/pull/424
[2]: https://docs.google.com/document/d/1OIBHdmZ2tttbTZT1yjbnju5U3Am8zQQrl4yHR7o-gKQ/