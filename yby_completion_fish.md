## yby completion fish

Generate the autocompletion script for fish

### Synopsis

Generate the autocompletion script for the fish shell.

To load completions in your current shell session:

	yby completion fish | source

To load completions for every new session, execute once:

	yby completion fish > ~/.config/fish/completions/yby.fish

You will need to start a new shell for this setup to take effect.


```
yby completion fish [flags]
```

### Options

```
  -h, --help              help for fish
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](yby_completion.md)	 - Generate the autocompletion script for the specified shell

