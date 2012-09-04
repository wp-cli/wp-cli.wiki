First, make sure you have everything installed and checked-out:

```bash
sudo apt-get install php-pear

sudo pear channel-discover pear.phing.info
sudo pear install phing/phing

sudo pear channel-discover pear.pirum-project.org
sudo pear install pirum/Pirum

git clone --recursive git@github.com:wp-cli/wp-cli.git wp-cli
git clone git@github.com:wp-cli/pear.git wp-cli-pear
```

Then, proceed with building the PEAR package:

```bash

# do the release
cd wp-cli
git tag v1.2.3
vim build.properties # update to match the tag version
./utils/pear-build
```

Sources:

http://blog.stuartherbert.com/php/2011/09/22/php-components-publishing-your-pear-channel-on-github/