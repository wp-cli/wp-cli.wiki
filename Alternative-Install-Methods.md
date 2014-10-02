## Installing nightly via Phar

The "nightly" is the bleeding-edge version of WP-CLI, built straight from the [master branch](https://github.com/wp-cli/wp-cli/commits/master).

Just follow the normal [installation instructions](http://wp-cli.org/#install), except change the URL to the phar file:

<https://raw.github.com/wp-cli/builds/gh-pages/phar/wp-cli-nightly.phar>

## Installing via Composer

Needs `php` and `composer` (or `php composer.phar`) set up as console commands.

```bash
composer create-project wp-cli/wp-cli --no-dev
```

Then run `wp-cli/bin/wp` or add `wp-cli/bin` folder to `PATH` for global `wp` command. 

**Windows**  
On windows, use `wp-cli/bin/wp.bat` instead.

### Installing a specific version

If you want to install a specific version of WP-CLI then append the version numbers behind the packages

```bash
composer create-project wp-cli/wp-cli:0.15.1 --no-dev
```
The version must be in a [format](https://getcomposer.org/doc/04-schema.md#version) that Composer can understand and can be found on [packagist.org](https://packagist.org/packages/wp-cli/wp-cli).

**Installing bleeding-edge**  
If you want to install bleeding-edge then use `dev-master`:
```bash
composer create-project wp-cli/wp-cli:dev-master --no-dev
```

### Installing globally

You can specify a custom install path for WP-CLI, like so:

```bash
composer create-project wp-cli/wp-cli /usr/share/wp-cli --no-dev
```

Then, just symlink the binary:

```bash
sudo ln -s /usr/share/wp-cli/bin/wp /usr/bin/wp
```

## Installing via Homebrew

```bash
brew tap josegonzalez/homebrew-php
brew install wp-cli
```
Here's the [formula](https://github.com/josegonzalez/homebrew-php/blob/master/Formula/wp-cli.rb).

## Installing via .deb package

On Debian or Ubuntu, just download and open one of the .deb packages: <https://github.com/wp-cli/builds/tree/gh-pages/deb>


## Using a custom PHP binary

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

## `installer.sh` (deprecated)

The `installer.sh` script has been deprecated. Notice that it probably will break when updating to  `0.16.0`.

## Installing on MediaTemple

See http://www.razorfrog.com/blog/installing-wp-cli-on-mediatemple-grid-server/