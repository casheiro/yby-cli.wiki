## yby bootstrap vps

Provisiona um VPS com K3s e prepara para GitOps

### Synopsis

Conecta via SSH a um servidor VPS (definido no .env) ou executa localmente.
Instala dependências, configura firewall, instala K3s e configura o kubeconfig local.

Pré-requisitos (verificados automaticamente):
* Ubuntu 22.04+ (Recomendado)
* 4GB RAM (Mínimo recomendado para stack completa)
* Acesso root/sudo

```
yby bootstrap vps [flags]
```

### Examples

```
  # Provisionar VPS remoto (requer acesso SSH por chave)
  yby bootstrap vps --host 192.168.1.10 --user ubuntu

  # Provisionar máquina local (laptop/desktop)
  yby bootstrap vps --local
```

### Options

```
  -h, --help                 help for vps
      --host string          IP ou Hostname do VPS
      --k3s-version string   Versão do K3s a ser instalada (default "v1.31.2+k3s1")
      --local                Executa o bootstrap na máquina local (auto-provisionamento)
      --port string          Porta SSH (default "22")
      --user string          Usuário SSH (default "root")
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby bootstrap](yby_bootstrap.md)	 - Comandos para bootstrap (VPS ou Cluster)

