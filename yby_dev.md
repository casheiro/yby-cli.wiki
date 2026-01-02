## yby dev

Inicia ambiente de desenvolvimento completo (Cluster + Argo CD)

### Synopsis

Sobe um cluster local usando k3d e instala toda a stack GitOps.
Idempotente: Se o cluster já existir, apenas garante que está rodando e atualiza a stack.

Equivalente ao antigo 'make dev'.

```
yby dev [flags]
```

### Examples

```
  # Iniciar ambiente local
  yby dev

  # Resetar ambiente local (deleta cluster e recria)
  yby destroy && yby dev
```

### Options

```
  -h, --help   help for dev
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](yby.md)	 - Yby - Zero-Touch Kubernetes Automation

