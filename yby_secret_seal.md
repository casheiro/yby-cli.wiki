## yby secret seal

Cria e sela um Kubernetes Secret (SealedSecret)

### Synopsis

Helper interativo para criar SealedSecrets.
Coleta nome, namespace e dados, gera um Secret Kubernetes,
sela usando 'kubeseal' e salva o arquivo YAML no local apropriado.

```
yby secret seal [flags]
```

### Options

```
  -h, --help   help for seal
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby secret](yby_secret.md)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)

