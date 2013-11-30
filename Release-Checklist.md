This page describes the list of activities that developers must perform to produce a new release of WP-CLI.

### Updating the Phar build

After tagging the release, create a stable [Phar build](https://github.com/wp-cli/builds/tree/gh-pages/phar):

```
cd wp-cli-builds/phar
cp wp-cli-nightly.phar wp-cli.phar
md5 -q wp-cli.phar > wp-cli.phar.md5
```

### Updating the website

See https://github.com/wp-cli/wp-cli.github.com#readme

### Updating the contributor list

Use `./utils/contrib-list` to see new contributors. Update the `.mailmap` file so that the names match their github handles.

When done, use `sort .mailmap -f -o .mailmap`.

### Writing the release post

Use `./utils/contrib-list -l` to generate the list of contributors.