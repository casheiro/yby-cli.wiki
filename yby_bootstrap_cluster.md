## yby bootstrap cluster

Instala a stack GitOps (ArgoCD, Workflows) no cluster conectado

### Synopsis

Executa o bootstrap completo do cluster, instalando:
1. Argo CD, Argo Workflows e Argo Events (Infraestrutura)
2. System Charts (CRDs, Cert-Manager, Monitoring)
3. Configuração de Secrets (Git Credentials, Tokens)
4. Aplicação Root (App of Apps) para início do GitOps
5. Versions são lidas de .yby/blueprint.yaml se disponível.

```
yby bootstrap cluster [flags]
```

### Examples

```
  # Bootstrap padrão (lê variáveis GITHUB_REPO e TOKEN do ambiente)
  yby bootstrap cluster

  # Forçar uso do blueprint para versões
  yby bootstrap cluster --context prod
```

### Options

```
  -h, --help   help for cluster
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby bootstrap](yby_bootstrap.md)	 - Comandos para bootstrap (VPS ou Cluster)

