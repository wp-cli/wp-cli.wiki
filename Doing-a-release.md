First, you need to have Phing and Pirum installed:

http://blog.stuartherbert.com/php/2011/09/22/php-components-publishing-your-pear-channel-on-github/

Then, do:

```bash
# make sure you have all the repos
git clone --recursive git@github.com:wp-cli/wp-cli.git wp-cli
git clone git@github.com:wp-cli/pear.git wp-cli-pear

# do the release
cd wp-cli
git tag v1.2.3
vim build.properties # update to match the tag version
./utils/pear-build
```