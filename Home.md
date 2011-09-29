### Setting up an alias

Open your `~/.basrc` file and add the following line at the end:

```bash
alias wp='/path/to/wp-cli/wp "$@"'
```

Execute the following command in the terminal, to reload the config file:

```
. ~/.bashrc
```

Usage:

```
cd wordpress
wp help
```