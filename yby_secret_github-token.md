## yby secret github-token

Cria secret para Discovery (GitHub Token)

### Synopsis

Cria o secret 'github-token' no namespace 'argocd' com o PAT do GitHub.
Necessário para o ApplicationSet descobrir repositórios.

```
yby secret github-token [token] [flags]
```

### Options

```
  -h, --help   help for github-token
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby secret](yby_secret.md)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)

