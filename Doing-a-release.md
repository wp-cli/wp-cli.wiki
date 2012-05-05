Releasing a new version in the PEAR channel is very easy:

1. Create a tag, of the form `v1.2.3`.
2. Update the version in `build.properties`.
3. Call `utils/pear-build`.

Note that you need to have an additional clone of the repository:

```
/some path.../wp-cli          <-- clone of git@github.com:wp-cli/wp-cli.git
/some path.../wp-cli-pear    <-- clone of git@github.com:wp-cli/pear.git
```

Also note that you need to have Phing and Pirum installed. Tutorial:

http://blog.stuartherbert.com/php/2011/09/22/php-components-publishing-your-pear-channel-on-github/