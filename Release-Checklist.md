### Building the Phar Archive

Clone the `wp-cli-packages` repo; it needs to have the same parent directory as the `wp-cli` repo:

```
git clone --recursive git@github.com:wp-cli/wp-cli.git wp-cli
git clone git@github.com:wp-cli/pear.git wp-cli-packages
```

Then, generate the archive:

```bash
cd wp-cli
php -dphar.readonly=0 utils/make-phar.php ../wp-cli-packages/phar/wp-cli.phar 
```

### Updating the website

See https://github.com/wp-cli/wp-cli.github.com#readme