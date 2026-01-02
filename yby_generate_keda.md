## yby generate keda

Gerar um KEDA ScaledObject (Cron)

```
yby generate keda [flags]
```

### Options

```
      --deployment string   Nome do Deployment
  -h, --help                help for keda
      --name string         Nome do ScaledObject
      --namespace string    Namespace
      --replicas string     Máximo de réplicas ao ligar (default "1")
      --schedule string     Cron de início (desligar) (default "0 20 * * *")
      --timezone string     Timezone (default "America/Sao_Paulo")
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby generate](yby_generate.md)	 - Gerar recursos e manifestos (alias: gen)

