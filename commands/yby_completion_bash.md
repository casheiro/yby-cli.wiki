## yby completion bash

Generate the autocompletion script for bash

### Synopsis

Generate the autocompletion script for the bash shell.

This script depends on the 'bash-completion' package.
If it is not installed already, you can install it via your OS's package manager.

To load completions in your current shell session:

	source <(yby completion bash)

To load completions for every new session, execute once:

#### Linux:

	yby completion bash > /etc/bash_completion.d/yby

#### macOS:

	yby completion bash > $(brew --prefix)/etc/bash_completion.d/yby

You will need to start a new shell for this setup to take effect.


```
yby completion bash
```

### Options

```
  -h, --help              help for bash
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](yby_completion.md)	 - Generate the autocompletion script for the specified shell

