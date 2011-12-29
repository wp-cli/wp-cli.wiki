Releasing a new version in the PEAR channel is very easy:

1. Create a tag, of the form `v1.2.3`.
2. Update the version in `build.properties`.
3. Call `utils/build-pear`.

Note that you need to have an additional clone of the repository:

```
/some path.../wp-cli          <-- regular clone
/some path.../wp-cli-pages    <-- another clone, with the gh-pages branch checked out
```