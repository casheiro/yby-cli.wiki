## yby completion zsh

Generate the autocompletion script for zsh

### Synopsis

Generate the autocompletion script for the zsh shell.

If shell completion is not already enabled in your environment you will need
to enable it.  You can execute the following once:

	echo "autoload -U compinit; compinit" >> ~/.zshrc

To load completions in your current shell session:

	source <(yby completion zsh)

To load completions for every new session, execute once:

#### Linux:

	yby completion zsh > "${fpath[1]}/_yby"

#### macOS:

	yby completion zsh > $(brew --prefix)/share/zsh/site-functions/_yby

You will need to start a new shell for this setup to take effect.


```
yby completion zsh [flags]
```

### Options

```
  -h, --help              help for zsh
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](yby_completion.md)	 - Generate the autocompletion script for the specified shell

