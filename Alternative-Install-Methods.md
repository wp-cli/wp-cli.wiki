## Installing nightly via Phar

The "nightly" is the bleeding-edge version of WP-CLI, built straight from the [master branch](https://github.com/wp-cli/wp-cli/commits/master).

Just follow the normal [installation instructions](http://wp-cli.org/#install), except change the URL to the phar file:

<https://raw.github.com/wp-cli/builds/gh-pages/phar/wp-cli-nightly.phar>

## Installing on Windows via Composer

Needs `php` and `composer` (or `php composer.phar`)  set up as console commands.

```bash
composer create-project wp-cli/wp-cli --no-dev
```

Then run `wp-cli/bin/wp.bat` or add `wp-cli/bin` folder to `PATH` for global `wp` command.

## Installing via Homebrew

```bash
brew tap josegonzalez/homebrew-php
brew install wp-cli
```
Here's the [formula](https://github.com/josegonzalez/homebrew-php/blob/master/Formula/wp-cli.rb).

## Installing via .deb package

On Debian or Ubuntu, just download and open one of the .deb packages: <https://github.com/wp-cli/builds/tree/gh-pages/deb>

## Installing as a Composer dependency (deprecated)

Just run:

```bash
curl -L http://wp-cli.org/installer.sh | bash
```

### Installing globally

You can specify a custom install path for WP-CLI, like so:

```bash
curl -L http://wp-cli.org/installer.sh > installer.sh
sudo INSTALL_DIR='/usr/share/wp-cli' bash installer.sh
```

Then, just symlink the binary:

```bash
sudo ln -s /usr/share/wp-cli/bin/wp /usr/bin/wp
```

### Installing a specific version

If you don't want to grab the most up-to-date revision, you can specify a particular version you would like to install:

```bash
curl http://wp-cli.org/installer.sh > installer.sh
VERSION='0.10.x' bash installer.sh
```

The version must be in a [format](https://getcomposer.org/doc/04-schema.md#version) that Composer can understand.

If you want to switch back to the bleeding edge, you can do:

```bash
cd ~/.wp-cli
php composer.phar require wp-cli/wp-cli=dev-master
```

### Using a custom PHP binary

In some cases, like for MAMP installs, you might not want to use the default PHP binary.

To change it, you need to set the WP_CLI_PHP environment variable in your `.bash_profile`:

```
export WP_CLI_PHP=/Applications/MAMP/.../bin/php
```

Once you have added that and saved the file, reload the file with:

```
source ~/.bash_profile
```

After you've done that, run `wp --info` to make sure it took.

## Installing on MediaTemple

See http://www.razorfrog.com/blog/installing-wp-cli-on-mediatemple-grid-server/