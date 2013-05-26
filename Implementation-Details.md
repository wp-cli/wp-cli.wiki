### Man Page Generation

Algorithm for generating the man page for an `example` command:

```txt
php/commands/example.php
⇓ WP_CLI\DocParser
(description, synopsis)
⇓ templates/man.mustache
(markdown) + man-src/example.txt
⇓ ronn
man/example.1
```

The script collects metadata from inline PHPDoc comments, which it then passes through a Mustache template, resulting in some markdown. It then concatenates that markdown with some manually written markdown and runs it through `ronn` to generate the final man page.

### Command loading

```php
Runner->before_wp_load()
Runner->after_wp_load()
  Runner->_run_command()
    WP_CLI::run_command()
      RootCommand->pre_invoke()
        RootCommand->find_subcommand()
          RootCommand->load_command()
```