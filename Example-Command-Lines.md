This page contains examples of some common command line uses.

#### Get Basic Info on WP-CLI install

    wp --info

Gives you basic info on the WP-CLI install, including PHP binary location, version and location of PHP.INI file:

    PHP binary:     /usr/local/bin/php
    PHP version:    5.4.17
    php.ini used:   /usr/local/lib/php.ini
    WP-CLI root dir:        phar://wp-cli.phar
    WP-CLI global config:   /root/.wp-cli/config.yml
    WP-CLI project config:
    WP-CLI version: 0.13.0'

#### Download Latest [en_US] Version of WordPress into the Current Folder

    wp core download

If you have WordPress already installed in the current folder:

    wp core download --force

#### Create Export Files from Sub-domain Network Install to Current Directory

    wp export --url=sub.domain.com

#### Import Export File from Current Directory into a Specific Site in a Sub-domain Network Install, Create Authors, Skip Image Resize

    wp import domain.wordpress.2014-01-01.xml --authors=create --skip="image_resize" --url=sub.domain.com

#### Regenerate all Thumb-nails for Specific Site in a Sub-domain Network Install

    wp media regenerate --url=sub.domain.com --yes

#### Delete All Posts, Pages and Post-Types

    wp post list --field=ID | xargs wp post delete

and for a specific site in a Sub-domain Network Install:

    WP='wp --url=sub.domain.com'
    $WP post list | xargs $WP post delete