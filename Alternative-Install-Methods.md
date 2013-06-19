### Installing globally

You can specify a custom install path for WP-CLI, like so:

```bash
curl http://wp-cli.org/installer.sh > installer.sh
INSTALL_DIR='/usr/share/wp-cli' sudo bash installer.sh
```

Then, just symlink the binary:

```bash
ln -s /usr/share/wp-cli/bin/wp /usr/bin/wp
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
cd ~/.composer
php composer.phar require wp-cli/wp-cli=dev-master
```

### Installing for XAMPP on OSX

If you want to get WP-CLI to recognize your XAMPP install, you need to get your XAMPP php executable recognized by WP-CLI. First you need to determine your executable path. If you used the default location, it will probably be at:

```
/Applications/XAMPP/xamppfiles/bin/php
```

So to get it recognized, you need to edit the .bash_profile file in your $HOME directory and add the following:

```
export WP_CLI_PHP=/Applications/XAMPP/xamppfiles/bin/php
```

Once you have added that and saved the file, reload the file with:

```
source ~/.bash_profile
```
After you've done that, and all of the paths are correct, you should be able to get the correct output from the wp command.

### Installing via Git

```bash
git clone git://github.com/wp-cli/wp-cli.git
cd wp-cli
curl -sS https://getcomposer.org/installer | php
php composer.phar install
./bin/wp --info
```