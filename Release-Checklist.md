This page describes the list of activities that developers must perform to produce a new release of WP-CLI.

### Building the Phar Archive

Clone the `wp-cli-packages` repo; it needs to have the same parent directory as the `wp-cli` repo:

```
git clone --recursive git@github.com:wp-cli/wp-cli.git wp-cli
git clone --recursive git@github.com:wp-cli/packages.git wp-cli-packages
```

Then, generate the archive:

```bash
cd wp-cli
./utils/update-phar
```

### Updating the website

See https://github.com/wp-cli/wp-cli.github.com#readme

### Writing the release post

Use `./utils/contrib-list` to generate the list of contributors. Update the `.mailmap` file if necessary (the names should match their github handles).