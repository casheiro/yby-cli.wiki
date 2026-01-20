## yby secret webhook

Gera ou exibe segredo do Webhook

### Synopsis

Cria um SealedSecret para o Webhook (ex: GitHub).
Uso: yby secret webhook github [my-secret-value]
Se o valor não for fornecido, gera um aleatório.
Salva em: charts/cluster-config/templates/events/sealed-secret-github.yaml

```
yby secret webhook [provider] [secret] [flags]
```

### Options

```
  -h, --help   help for webhook
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby secret](yby_secret.md)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)

