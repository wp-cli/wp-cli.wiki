Releasing a new version in the PEAR channel is very easy:

1. Create a tag, of the form `v1.2.3`.
2. Update the version in `build.properties`.
3. Call `utils/build-pear`.

Note that you need to have an additional clone of the repository:

```
/some path.../wp-cli          <-- clone of git@github.com:wp-cli/wp-cli.git
/some path.../wp-cli-pear    <-- clone of git@github.com:wp-cli/pear.git
```