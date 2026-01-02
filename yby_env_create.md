## yby env create

Cria um novo ambiente e gera values correspondente

```
yby env create [name] [flags]
```

### Examples

```
  yby env create qa --type remote --description "Quality Assurance"
  # Cria config/values-qa.yaml e adiciona entry em .yby/environments.yaml
```

### Options

```
      --description string   Descrição do ambiente
  -h, --help                 help for create
      --type string          Tipo do ambiente (local/remote)
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby env](yby_env.md)	 - Gerencia ambientes e contextos (dev, staging, prod)

