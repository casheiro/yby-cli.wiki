# 📖 CLI Reference

Referência completa de todos os comandos do Yby CLI.

## yby

Yby - Developer Experience & Infrastructure Assistant

### Synopsis

Yby CLI: Plataforma de Engenharia e Assistente Inteligente para clusters Kubernetes.
Atua no bootstrap, governança e operação assistida, complementando o uso do kubectl.

### Options

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
  -h, --help                help for yby
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby access](#yby-access)	 - Abre túneis de acesso aos serviços do cluster
* [yby atlas](#yby-atlas)	 - Scanner de topologia de infraestrutura com diagramas Mermaid e refinamento IA
* [yby bard](#yby-bard)	 - Assistente IA interativo com tool calling, TUI e integracao cross-plugin
* [yby bootstrap](#yby-bootstrap)	 - Comandos para bootstrap (VPS ou Cluster)
* [yby chart](#yby-chart)	 - Gerenciamento de Helm Charts (Workload Abstraction)
* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)
* [yby completion](#yby-completion)	 - Gera script de autocompletar para seu shell
* [yby destroy](#yby-destroy)	 - Destroi o ambiente (cluster k3d)
* [yby doctor](#yby-doctor)	 - Verifica dependências e saúde do ambiente
* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)
* [yby generate](#yby-generate)	 - Gerar recursos e manifestos (alias: gen)
* [yby init](#yby-init)	 - Inicializa um novo projeto Yby (Scaffold)
* [yby logs](#yby-logs)	 - Exibe logs de um pod do cluster
* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI
* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)
* [yby sentinel](#yby-sentinel)	 - Auditoria de seguranca K8s com scan de vulnerabilidades e investigacao IA
* [yby setup](#yby-setup)	 - Configura o ambiente de desenvolvimento local
* [yby status](#yby-status)	 - Verifica status do cluster e apps
* [yby synapstor](#yby-synapstor)	 - Gestao de conhecimento com knowledge graph, quality scoring e export multi-formato
* [yby telemetry](#yby-telemetry)	 - Gerencia dados de telemetria do Yby CLI
* [yby uki](#yby-uki)	 - Gerencia Unidades de Conhecimento Interligada (UKIs)
* [yby uninstall](#yby-uninstall)	 - Desinstala o Yby CLI do sistema
* [yby up](#yby-up)	 - Inicia ou verifica o ambiente (Local = Sync, Remoto = Check)
* [yby upgrade](#yby-upgrade)	 - Atualiza o Yby CLI para a versão mais recente
* [yby validate](#yby-validate)	 - Valida charts Helm e manifests
* [yby version](#yby-version)	 - Exibe informações de versão do Yby CLI
* [yby viz](#yby-viz)	 - Observabilidade visual no terminal (Dashboards TUI)


---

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

### Examples

```
  yby access
  yby access --context prod
  # Abre túnel para o ArgoCD
  yby access --context local
```

### Options

```
  -c, --context string   Nome do contexto Kubernetes
  -h, --help             help for access
```

### Options inherited from parent commands

```
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby atlas

Scanner de topologia de infraestrutura com diagramas Mermaid e refinamento IA

```
yby atlas [flags]
```

### Options

```
  -h, --help   help for atlas
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby bard

Assistente IA interativo com tool calling, TUI e integracao cross-plugin

```
yby bard [flags]
```

### Options

```
  -h, --help   help for bard
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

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
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby bootstrap cluster](#yby-bootstrap-cluster)	 - Instala a stack GitOps (ArgoCD, Workflows) no cluster conectado
* [yby bootstrap vps](#yby-bootstrap-vps)	 - Provisiona um VPS com K3s e prepara para GitOps


---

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
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby bootstrap](#yby-bootstrap)	 - Comandos para bootstrap (VPS ou Cluster)


---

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
      --skip-tls-verify      Desabilita verificação TLS do certificado do cluster (INSEGURO, usar apenas para debug)
      --user string          Usuário SSH (default "root")
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby bootstrap](#yby-bootstrap)	 - Comandos para bootstrap (VPS ou Cluster)


---

## yby chart

Gerenciamento de Helm Charts (Workload Abstraction)

### Synopsis

Utilitários para criar, validar e gerenciar Charts Helm seguindo os padrões do Yby.

### Examples

```
  yby chart create my-service
  yby chart create my-api --dir infra/charts
  # Validar chart existente
  yby chart validate charts/my-service
```

### Options

```
  -h, --help   help for chart
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby chart create](#yby-chart-create)	 - Cria um novo Helm Chart otimizado para a stack Yby


---

## yby chart create

Cria um novo Helm Chart otimizado para a stack Yby

```
yby chart create [NAME] [flags]
```

### Options

```
  -h, --help   help for create
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby chart](#yby-chart)	 - Gerenciamento de Helm Charts (Workload Abstraction)


---

## yby cloud

Gerencia integrações com provedores cloud (AWS, Azure, GCP)

```
yby cloud [flags]
```

### Options

```
  -h, --help   help for cloud
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby cloud audit](#yby-cloud-audit)	 - Visualiza log de auditoria de operações cloud
* [yby cloud connect](#yby-cloud-connect)	 - Conecta a um cluster K8s em um provedor cloud
* [yby cloud dashboard](#yby-cloud-dashboard)	 - Dashboard interativo de clusters cloud
* [yby cloud list](#yby-cloud-list)	 - Lista clusters K8s disponíveis nos provedores cloud
* [yby cloud refresh](#yby-cloud-refresh)	 - Renova tokens de autenticação dos provedores cloud
* [yby cloud status](#yby-cloud-status)	 - Exibe o status de credenciais dos provedores cloud


---

## yby cloud audit

Visualiza log de auditoria de operações cloud

```
yby cloud audit [flags]
```

### Examples

```
  yby cloud audit --since 2026-04-01 --provider aws
```

### Options

```
      --export string     Formato de exportação (json, csv)
  -h, --help              help for audit
      --provider string   Filtrar por provider (aws, azure, gcp)
      --since string      Filtrar eventos desde data (formato: 2006-01-02)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)


---

## yby cloud connect

Conecta a um cluster K8s em um provedor cloud

### Synopsis

Configura o kubeconfig local para acessar um cluster K8s gerenciado.

Modo interativo (sem flags): detecta provedores, lista clusters e guia a configuração.
Modo não-interativo: forneça --provider, --region e --cluster.

```
yby cloud connect [flags]
```

### Examples

```
  # Modo interativo (guiado)
  yby cloud connect

  # Modo não-interativo
  yby cloud connect --provider aws --region us-east-1 --cluster meu-cluster

  # Com criação de ambiente
  yby cloud connect --provider gcp --region us-central1 --cluster prod --env-name prod
```

### Options

```
      --cluster string    Nome do cluster
      --env-name string   Nome do ambiente a criar
  -h, --help              help for connect
      --provider string   Cloud provider (aws, azure, gcp)
      --region string     Região do cluster
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)


---

## yby cloud dashboard

Dashboard interativo de clusters cloud

```
yby cloud dashboard [flags]
```

### Examples

```
  yby cloud dashboard
```

### Options

```
  -h, --help   help for dashboard
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)


---

## yby cloud list

Lista clusters K8s disponíveis nos provedores cloud

```
yby cloud list [flags]
```

### Examples

```
  yby cloud list
  yby cloud list --provider aws
  yby cloud list --provider gcp --region us-central1
```

### Options

```
  -h, --help              help for list
      --provider string   Filtrar por provider (aws, azure, gcp)
      --region string     Filtrar por região
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)


---

## yby cloud refresh

Renova tokens de autenticação dos provedores cloud

```
yby cloud refresh [flags]
```

### Examples

```
  yby cloud refresh
  yby cloud refresh --provider aws
```

### Options

```
  -h, --help              help for refresh
      --provider string   Filtrar por provider (aws, azure, gcp)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)


---

## yby cloud status

Exibe o status de credenciais dos provedores cloud

```
yby cloud status [flags]
```

### Examples

```
  yby cloud status
```

### Options

```
  -h, --help   help for status
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby cloud](#yby-cloud)	 - Gerencia integrações com provedores cloud (AWS, Azure, GCP)


---

## yby completion

Gera script de autocompletar para seu shell

### Synopsis

Para carregar as completions em sua sessão de shell atual:

Bash:
  $ source <(yby completion bash)

Zsh:
  * Se o autocompletion shell não estiver ativado adicione a seu .zshrc:
  > autoload -U compinit; compinit
  $ source <(yby completion zsh)

Fish:
  $ yby completion fish | source

PowerShell:
  PS> yby completion powershell | Out-String | Invoke-Expression


```
yby completion [bash|zsh|fish|powershell]
```

### Options

```
  -h, --help   help for completion
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby destroy

Destroi o ambiente (cluster k3d)

### Synopsis

Remove o cluster Yby e limpa recursos associados.
ATENÇÃO: Este comando é destrutivo e removerá o cluster criado pelo 'yby up'.
Para ambientes não-locais (dev/staging/prod), exige a flag --yes-destroy-production
e confirmação interativa digitando o nome do cluster.

```
yby destroy [flags]
```

### Options

```
  -h, --help                     help for destroy
      --yes-destroy-production   Confirma destruição de ambientes não-locais (requerido para dev/staging/prod)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby doctor

Verifica dependências e saúde do ambiente

### Synopsis

Verifica se as ferramentas necessárias (kubectl, helm, kubeseal) estão instaladas
e se há conexão com o cluster Kubernetes configurado.

```
yby doctor [flags]
```

### Examples

```
  yby doctor
```

### Options

```
  -h, --help   help for doctor
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby env

Gerencia ambientes e contextos (dev, staging, prod)

### Options

```
  -h, --help   help for env
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby env check](#yby-env-check)	 - Valida integridade dos ambientes configurados
* [yby env create](#yby-env-create)	 - Cria um novo ambiente e gera values correspondente
* [yby env dump](#yby-env-dump)	 - Exibe o contexto atual e variáveis carregadas
* [yby env list](#yby-env-list)	 - Lista os ambientes disponíveis
* [yby env show](#yby-env-show)	 - Mostra detalhes do ambiente atual
* [yby env use](#yby-env-use)	 - Define o ambiente ativo


---

## yby env check

Valida integridade dos ambientes configurados

```
yby env check [flags]
```

### Options

```
  -h, --help   help for check
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)


---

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
      --cloud-cluster string    Nome do cluster cloud
      --cloud-provider string   Cloud provider (aws, azure, gcp)
      --cloud-region string     Região do cloud provider
      --description string      Descrição do ambiente
  -h, --help                    help for create
      --kube-context string     Contexto kubectl associado ao ambiente
      --namespace string        Namespace padrão do ambiente
      --type string             Tipo do ambiente (local/remote)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)


---

## yby env dump

Exibe o contexto atual e variáveis carregadas

### Synopsis

Mostra as variáveis de ambiente que foram injetadas pelo Motor de Contextos.
Útil para debugar se o .env correto está sendo carregado.

```
yby env dump [flags]
```

### Options

```
  -h, --help   help for dump
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)


---

## yby env list

Lista os ambientes disponíveis

```
yby env list [flags]
```

### Examples

```
  yby env list
  # Saída:
  # * local (local)
  #   prod (remote)
```

### Options

```
  -h, --help   help for list
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)


---

## yby env show

Mostra detalhes do ambiente atual

```
yby env show [flags]
```

### Options

```
  -h, --help   help for show
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)


---

## yby env use

Define o ambiente ativo

```
yby env use [name] [flags]
```

### Examples

```
  yby env use prod
  # Atualiza automaticamente o contexto do kubectl e helm
```

### Options

```
  -h, --help   help for use
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)


---

## yby generate

Gerar recursos e manifestos (alias: gen)

### Synopsis

Utilitário para gerar manifestos Kubernetes e outros recursos.

```
yby generate [flags]
```

### Options

```
  -h, --help   help for generate
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby generate keda](#yby-generate-keda)	 - Gerar um KEDA ScaledObject (Cron)


---

## yby generate keda

Gerar um KEDA ScaledObject (Cron)

```
yby generate keda [flags]
```

### Options

```
      --deployment string     Nome do Deployment
      --end-schedule string   Cron schedule para desligar o scaler (padrão: 08:00 diário) (default "0 8 * * *")
  -h, --help                  help for keda
      --name string           Nome do ScaledObject
      --namespace string      Namespace
      --replicas string       Máximo de réplicas ao ligar (default "1")
      --schedule string       Cron de início (desligar) (default "0 20 * * *")
      --timezone string       Timezone (default "America/Sao_Paulo")
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby generate](#yby-generate)	 - Gerar recursos e manifestos (alias: gen)


---

## yby init

Inicializa um novo projeto Yby (Scaffold)

### Synopsis

Gera a estrutura inicial do projeto (Charts, Manifests, Workflows) baseada em padrões.
Suporta execução interativa (Wizard) ou Headless (Flags).

```
yby init [flags]
```

### Examples

```
  # Modo Interativo (Wizard)
  yby init

  # Modo Headless (CI/CD ou Scripts)
  yby init --project-name meu-app --git-repo https://github.com/org/repo.git --topology standard --workflow gitflow --target-dir infra

  # AI-Native Initialization
  yby init --description "A secure payment gateway for crypto assets"
```

### Options

```
      --ai-provider string        Forçar provedor de IA específico (ollama, gemini, openai)
      --config string             Arquivo de configuração enterprise (.yby/overrides.yaml)
      --description string        Descrição em linguagem natural do projeto (Habilita geração por IA)
      --domain string             Domínio base do cluster (default "yby.local")
      --email string              Email do admin (default "admin@yby.local")
      --enable-keda               Habilitar módulo KEDA
      --enable-kepler             Habilitar módulo Kepler
      --enable-metrics-server     Habilitar Metrics Server (Observability)
      --enable-minio              Habilitar módulo MinIO
      --env string                Nome do ambiente inicial (default "dev")
      --environments string       Lista de ambientes separados por vírgula (ex: local,dev,hom,prod). Sobrescreve os ambientes padrão da topologia
      --force                     Sobrescrever projeto existente sem confirmação
      --git-branch string         Branch principal do git (default "main")
      --git-repo string           URL do Repositório Git
  -h, --help                      help for init
      --include-ci                Habilitar geração de CI/CD (default true)
      --include-devcontainer      Gerar configuração .devcontainer
      --non-interactive           Modo Não-Interativo: Falha se argumentos obrigatórios estiverem faltando (Ideal para VPS/CI)
      --offline                   Modo Offline: Pula verificações de Git remoto e usa defaults locais
      --project-name string       Nome do Projeto/Slug (Sobrescreve derivação padrão)
      --secrets-strategy string   Estratégia de secrets: sealed-secrets, external-secrets, sops (default "external-secrets")
  -t, --target-dir string         Diretório alvo para inicialização do projeto
      --topology string           Estratégia de Topologia: single, standard, complete
      --update                    Atualiza scaffold preservando alterações do usuário
      --workflow string           Padrão de Workflow: essential, gitflow, trunkbased
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby logs

Exibe logs de um pod do cluster

### Synopsis

Exibe ou acompanha logs de pods Kubernetes.

Sem argumentos, apresenta uma seleção interativa de pods.
Com argumento, detecta automaticamente o namespace do pod.

Exemplos:
  yby logs                          # Seleção interativa
  yby logs nginx-abc123             # Auto-detect namespace
  yby logs nginx-abc123 -f          # Acompanhar logs (follow)
  yby logs nginx-abc123 -t 100      # Últimas 100 linhas
  yby logs nginx-abc123 --container sidecar  # Container específico

```
yby logs [pod] [flags]
```

### Options

```
      --container string   Nome do container (para pods multi-container)
  -f, --follow             Acompanhar logs em tempo real
  -h, --help               help for logs
  -t, --tail int           Número de linhas do final (0 = todas)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby plugin

Gerencia plugins do YBY CLI

### Synopsis

Lista, instala e gerencia plugins que estendem as funcionalidades da CLI.

```
yby plugin [flags]
```

### Options

```
  -h, --help   help for plugin
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby plugin install](#yby-plugin-install)	 - Instala um plugin a partir de um arquivo local ou nome (atlas, bard, sentinel)
* [yby plugin list](#yby-plugin-list)	 - Lista plugins instalados
* [yby plugin remove](#yby-plugin-remove)	 - Remove um plugin instalado
* [yby plugin trust](#yby-plugin-trust)	 - Registra um plugin como confiável na whitelist
* [yby plugin untrust](#yby-plugin-untrust)	 - Remove um plugin da whitelist de confiança
* [yby plugin update](#yby-plugin-update)	 - Atualiza um ou todos os plugins instalados


---

## yby plugin install

Instala um plugin a partir de um arquivo local ou nome (atlas, bard, sentinel)

```
yby plugin install [path|name] [flags]
```

### Options

```
  -f, --force            Forçar reinstalação se já existir
  -h, --help             help for install
      --version string   Versão específica para instalar (ex: v1.0.0)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI


---

## yby plugin list

Lista plugins instalados

```
yby plugin list [flags]
```

### Options

```
  -h, --help   help for list
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI


---

## yby plugin remove

Remove um plugin instalado

```
yby plugin remove [name] [flags]
```

### Options

```
  -h, --help   help for remove
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI


---

## yby plugin trust

Registra um plugin como confiável na whitelist

### Synopsis

Calcula o SHA256 do binário do plugin e o registra como confiável. Plugins não registrados não podem ser executados.

```
yby plugin trust [name] [flags]
```

### Options

```
  -h, --help   help for trust
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI


---

## yby plugin untrust

Remove um plugin da whitelist de confiança

```
yby plugin untrust [name] [flags]
```

### Options

```
  -h, --help   help for untrust
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI


---

## yby plugin update

Atualiza um ou todos os plugins instalados

```
yby plugin update [name] [flags]
```

### Options

```
  -h, --help   help for update
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI


---

## yby secret

Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)

### Synopsis

Agrupa utilitários para gerar e gerenciar segredos.

### Options

```
  -h, --help   help for secret
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby secret backup](#yby-secret-backup)	 - Backup da chave mestre do Sealed Secrets
* [yby secret github-token](#yby-secret-github-token)	 - Cria secret para Discovery (GitHub Token)
* [yby secret init-eso](#yby-secret-init-eso)	 - Gera scaffold do SecretStore para External Secrets Operator
* [yby secret init-sops](#yby-secret-init-sops)	 - Inicializa SOPS + age para o projeto
* [yby secret minio](#yby-secret-minio)	 - Gera Sealed Secret do MinIO
* [yby secret restore](#yby-secret-restore)	 - Restaura chave mestre do Sealed Secrets
* [yby secret rotate](#yby-secret-rotate)	 - Rotaciona a chave de encriptação do Sealed Secrets
* [yby secret seal](#yby-secret-seal)	 - Cria e encripta um Kubernetes Secret (SealedSecret ou SOPS)
* [yby secret webhook](#yby-secret-webhook)	 - Gera ou exibe segredo do Webhook


---

## yby secret backup

Backup da chave mestre do Sealed Secrets

### Synopsis

Faz backup da chave privada do Sealed Secrets (cuidado!).
Salva em: bootstrap/sealed-secrets-backup.yaml (default) ou no caminho especificado.

```
yby secret backup [file] [flags]
```

### Options

```
  -h, --help   help for backup
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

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
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby secret init-eso

Gera scaffold do SecretStore para External Secrets Operator

### Synopsis

Gera o YAML de ClusterSecretStore para o backend especificado.
Use com --backend: vault, aws, gcp, azure

```
yby secret init-eso [flags]
```

### Options

```
      --backend string   Backend ESO: vault, aws, gcp, azure
  -h, --help             help for init-eso
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby secret init-sops

Inicializa SOPS + age para o projeto

### Synopsis

Gera um par de chaves age e exibe a chave pública para configurar .sops.yaml.
A chave privada é salva localmente e NUNCA deve ir para o Git.

```
yby secret init-sops [flags]
```

### Options

```
  -h, --help   help for init-sops
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby secret minio

Gera Sealed Secret do MinIO

### Synopsis

Gera credenciais aleatórias para o MinIO, cria o Secret e sela.
Salva em: charts/system/templates/secrets/sealed-secret-minio.yaml

```
yby secret minio [flags]
```

### Options

```
  -h, --help   help for minio
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby secret restore

Restaura chave mestre do Sealed Secrets

### Synopsis

Aplica um backup de chave mestre e reinicia o controller.
Default file: bootstrap/sealed-secrets-backup.yaml

```
yby secret restore [file] [flags]
```

### Options

```
  -h, --help   help for restore
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby secret rotate

Rotaciona a chave de encriptação do Sealed Secrets

### Synopsis

Remove a chave ativa atual do Sealed Secrets e reinicia o controller,
forçando a geração de uma nova chave de encriptação.

IMPORTANTE: Faça backup da chave atual antes de rotacionar!
  yby secret backup

Após a rotação, todos os SealedSecrets existentes continuam funcionando
(o controller mantém chaves antigas para decriptação), mas novos secrets
serão selados com a nova chave.

A flag --schedule é apenas informativa para documentar a política de rotação
recomendada (ex: --schedule "0 0 1 */3 *" para rotação trimestral).
O agendamento real deve ser configurado via CronJob no cluster ou pipeline CI.

```
yby secret rotate [flags]
```

### Options

```
  -h, --help              help for rotate
      --schedule string   Expressão cron para documentar política de rotação (ex: "0 0 1 */3 *")
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby secret seal

Cria e encripta um Kubernetes Secret (SealedSecret ou SOPS)

### Synopsis

Helper interativo para criar secrets encriptados.
Coleta nome, namespace e dados, gera um Secret Kubernetes e encripta
usando a estratégia configurada (sealed-secrets ou sops).

```
yby secret seal [flags]
```

### Options

```
  -h, --help              help for seal
      --strategy string   Estrategia de encriptacao: sealed-secrets, sops (default "sealed-secrets")
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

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
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby sentinel

Auditoria de seguranca K8s com scan de vulnerabilidades e investigacao IA

```
yby sentinel [flags]
```

### Options

```
  -h, --help   help for sentinel
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby setup

Configura o ambiente de desenvolvimento local

### Synopsis

Verifica e auxilia na instalação das dependências necessárias para
rodar o ambiente de desenvolvimento localmente (kubectl, helm, k3d, direnv).

Exemplo:
  yby setup


```
yby setup [flags]
```

### Options

```
  -h, --help             help for setup
      --profile string   Perfil de configuração: 'dev' (completo) ou 'server' (operações básicas) (default "dev")
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby status

Verifica status do cluster e apps

### Synopsis

Exibe informações sobre os nós do cluster, pods do Argo CD e Ingresses configurados.
Equivalente ao antigo 'make status'.

```
yby status [flags]
```

### Examples

```
  yby status
```

### Options

```
  -h, --help   help for status
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby synapstor

Gestao de conhecimento com knowledge graph, quality scoring e export multi-formato

```
yby synapstor [flags]
```

### Options

```
  -h, --help   help for synapstor
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby telemetry

Gerencia dados de telemetria do Yby CLI

### Options

```
  -h, --help   help for telemetry
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby telemetry export](#yby-telemetry-export)	 - Exporta dados de telemetria coletados (formato JSONL)


---

## yby telemetry export

Exporta dados de telemetria coletados (formato JSONL)

```
yby telemetry export [flags]
```

### Options

```
  -h, --help   help for export
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby telemetry](#yby-telemetry)	 - Gerencia dados de telemetria do Yby CLI


---

## yby uki

Gerencia Unidades de Conhecimento Interligada (UKIs)

### Synopsis

O comando UKI permite interagir com a camada de governança do Synapstor.
Use 'capture' para transformar intenções e descrições em documentação estruturada assistida por IA.

### Options

```
  -h, --help   help for uki
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant
* [yby uki capture](#yby-uki-capture)	 - Captura conhecimento e gera arquivos UKI via IA


---

## yby uki capture

Captura conhecimento e gera arquivos UKI via IA

### Synopsis

Analisa uma descrição em linguagem natural e gera artefatos de governança (Markdown)
dentro do diretório .synapstor/.uki/.

Exemplo:
  yby uki capture "Precisamos de uma política de retenção de logs de 30 dias para compliance PCI-DSS"
  yby uki capture --file minutas/reuniao-seguranca.txt

```
yby uki capture [description] [flags]
```

### Options

```
      --ai-provider string   Forçar provedor de IA (ollama, gemini, openai)
      --file string          Arquivo de texto para capturar como UKI
  -h, --help                 help for capture
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby uki](#yby-uki)	 - Gerencia Unidades de Conhecimento Interligada (UKIs)


---

## yby uninstall

Desinstala o Yby CLI do sistema

### Synopsis

Remove o binário do Yby CLI do sistema.
Esta ação é irreversível e removerá apenas o executável atual.
Arquivos de configuração e dados em ~/.yby PAG não serã removidos automaticamente.

```
yby uninstall [flags]
```

### Options

```
  -h, --help   help for uninstall
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby up

Inicia ou verifica o ambiente (Local = Sync, Remoto = Check)

### Synopsis

O comando 'up' coloca o ambiente no estado desejado.

Comportamento por Ambiente:
  - local: Inicia cluster (se necessário), configura Git Mirror, cria Túnel de Sync e mantém sincronização automática.
  - dev/staging/prod: Verifica acesso ao cluster e estado do GitOps. NÃO inicia sincronização local (use 'git push').

```
yby up [flags]
```

### Options

```
  -h, --help            help for up
      --plain-secrets   Usa secrets simples (não encriptados) no ambiente local. Evita problemas ao recriar clusters.
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby upgrade

Atualiza o Yby CLI para a versão mais recente

### Synopsis

Verifica e instala a versão mais recente do Yby CLI.

Busca o último release no GitHub, verifica o checksum SHA256
e substitui o binário atual.

```
yby upgrade [flags]
```

### Examples

```
  yby upgrade --check
  yby upgrade
  yby upgrade --version v0.6.0
```

### Options

```
      --check            Apenas verificar se há atualização disponível
      --force            Forçar atualização mesmo se já estiver na versão mais recente
  -h, --help             help for upgrade
      --version string   Versão específica para instalar (ex: v0.6.0)
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby validate

Valida charts Helm e manifests

### Synopsis

Executa linting e renderização de templates (dry-run) para garantir
que os charts Helm estão válidos antes do commit.

Equivalente ao antigo 'make validate'.

```
yby validate [flags]
```

### Options

```
  -h, --help   help for validate
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby version

Exibe informações de versão do Yby CLI

### Synopsis

Mostra a versão atual, hash do commit, data de build e informações do sistema.

```
yby version [flags]
```

### Options

```
  -h, --help   help for version
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

## yby viz

Observabilidade visual no terminal (Dashboards TUI)

```
yby viz [flags]
```

### Options

```
  -h, --help   help for viz
```

### Options inherited from parent commands

```
  -c, --context string      Define o contexto de execução (ex: local, staging, prod)
      --log-format string   Formato de log (text, json) (default "text")
      --log-level string    Nível de log (debug, info, warn, error) (default "info")
```

### SEE ALSO

* [yby](#yby)	 - Yby - Developer Experience & Infrastructure Assistant


---

