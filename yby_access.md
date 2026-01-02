## yby access

Abre túneis de acesso aos serviços do cluster

### Synopsis

Estabelece conexões seguras (port-forward) para os serviços disponíveis:
- Argo CD
- MinIO (se detectado)
- Prometheus (para alimentar Grafana)
- Grafana Local (via Docker)
- Headlamp (Token)

Você pode especificar um contexto (local/prod) com --context.

```
yby access [flags]
```

### Options

```
  -c, --context string   Nome do contexto Kubernetes
  -h, --help             help for access
```

### SEE ALSO

* [yby](yby.md)	 - Yby - Zero-Touch Kubernetes Automation

