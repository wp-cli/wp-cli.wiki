### Installing globally

You can specify a custom install path for WP-CLI, like so:

```bash
INSTALL_DIR='/usr/share/wp-cli' curl http://wp-cli.org/installer.sh | bash
```

Then, just symlink the binary:

```bash
ln -s /usr/share/wp-cli/bin/wp /usr/bin/wp
```

### Installing a specific version

If you don't want to grab the most up-to-date revision, you can specify a particular version you would like to install:

```bash
VERSION='0.9.x' curl http://wp-cli.org/installer.sh | bash
```

The version must be in a [format](https://getcomposer.org/doc/04-schema.md#version) that Composer can understand.

If you want to switch back to the bleeding edge, you can do:

```bash
cd ~/.composer
php composer.phar require wp-cli/wp-cli=dev-master
```