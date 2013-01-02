### Building the PEAR Package

Install PEAR and [Phix](http://phix-project.org/#install):

```bash
sudo apt-get install php-pear

curl -O http://phix-project.org/installers/ubuntu-11.04.sh ; sudo bash ubuntu-11.04.sh
```

Clone the `wp-cli-pear` repo; it needs to have the same parent directory as the `wp-cli` repo:

```
git clone --recursive git@github.com:wp-cli/wp-cli.git wp-cli
git clone git@github.com:wp-cli/pear.git wp-cli-pear
```

Then, proceed with building the PEAR package:

```bash
cd wp-cli
vim build.properties # update to match the tag version
git tag v1.2.3
./utils/pear-build
```

Resources:

http://blog.stuartherbert.com/php/2011/09/22/php-components-publishing-your-pear-channel-on-github/

### Updating the website

Clone the `wp-cli.github.com` repo:

```
git clone git@github.com:wp-cli/wp-cli.github.com.git wp-cli-site
```

Re-generate the list of commands:

```bash
cd wp-cli-site
wp --path=/path/to/wp --cmd-dump | php _utils/cmd-list.php > _includes/cmd-list.html
```

`/path/to/wp` needs to be a multisite install