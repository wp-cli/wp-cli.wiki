Frequently Asked Questions: Common Issues and their fixes

### Issue: PHP Fatal error:  Call to undefined function cli\posix_isatty()

Please ensure you install the php process tools. For example for Centos 6:
`yum install php-process`

### Issue: Warning: Some code is trying to do a URL redirect (for example WooCommerce or protected WP-Admin)

See also: [477](https://github.com/wp-cli/wp-cli/issues/477)
Quick fix,  other than disabling the protection, pass the user param: --user=some_admin

### Issue: <strong>W3 Total Cache Error:</strong> some files appear to be missing or out of place.

W3 Total cache object caching can cause this problem. Disabling object caching and optionally removing wp-content/object-cache.php will allow WP-CLI to work again