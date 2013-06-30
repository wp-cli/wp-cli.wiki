## Early commands

Some custom commands can't be packaged as WordPress plugins, since they need to [run early](https://github.com/wp-cli/wp-cli/issues/335#issuecomment-19702294), before WordPress is loaded.

Therefore, these custom commands should be distributed as [Composer libraries](https://getcomposer.org/doc/02-libraries.md) instead.

## Installing community packages manually

Assuming you have WP-CLI installed using the [instructions on wp-cli.org](http://wp-cli.org#install), you can do this:

1) Go to the directory containing the root `composer.json` file:

```bash
cd ~/.composer
```

2) Add the desired package, by editing the `composer.json` file:

```diff
 	"require": {
-		"wp-cli/wp-cli": "dev-master"
-	}
+		"wp-cli/wp-cli": "dev-master",
+		"danielbachhuber/wp-cli-stat-command": "dev-master"
+	},
+	"repositories": [
+		{
+			"type": "vcs",
+			"url": "https://github.com/danielbachhuber/wp-cli-stat-command"
+		}
+	]
 }
```

3) Install the package:

```
composer update
```

## Package manager & directory

To make it easier to discover and install community packages, Daniel Bachhuber proposed an [initial implementation][1] (git-based) of a package manager for WP-CLI. After a planning period, we came up with a [document][2] that describes how all this will work (basically, it will be a wrapper around Composer).

[1]: https://github.com/wp-cli/wp-cli/pull/424
[2]: https://docs.google.com/document/d/1OIBHdmZ2tttbTZT1yjbnju5U3Am8zQQrl4yHR7o-gKQ/