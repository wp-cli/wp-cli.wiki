### Installing globally

You can specify a custom install path for WP-CLI, like so:

```bash
INSTALL_DIR=/usr/share/wp-cli curl http://wp-cli.org/installer.sh | bash
```

Then, just symlink the binary:

```bash
ln -s /usr/share/wp-cli/bin/wp /usr/bin/wp
```