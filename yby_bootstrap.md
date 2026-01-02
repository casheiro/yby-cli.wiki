## yby bootstrap

Comandos para bootstrap (VPS ou Cluster)

### Synopsis

Grupo de comandos para inicializar a infraestrutura.

Disponível:
  yby bootstrap vps      - Provisiona um servidor Linux do zero (K3s, Docker, Firewall)
  yby bootstrap cluster  - Instala a stack GitOps (ArgoCD, Workflows) no cluster conectado


```
yby bootstrap [flags]
```

### Options

```
  -h, --help   help for bootstrap
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](yby.md)	 - Yby - Zero-Touch Kubernetes Automation
* [yby bootstrap cluster](yby_bootstrap_cluster.md)	 - Instala a stack GitOps (ArgoCD, Workflows) no cluster conectado
* [yby bootstrap vps](yby_bootstrap_vps.md)	 - Provisiona um VPS com K3s e prepara para GitOps

