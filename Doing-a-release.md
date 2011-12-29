Releasing a new version in the PEAR channel is very easy:

1. Create a tag, of the form `v1.2.3`.
2. Update the version in `build.properties`.
3. Call `utils/build-pear`.

Note that you need to have an additional clone of the repository:

```
/home/cristi/wp-cli        <-- regular clone
/home/cristi/wp-cli-pages  <-- another clone, set on the gh-pages branch
```