# 📖 CLI Reference

Referência completa de todos os comandos do Yby CLI.

## yby

Yby - Zero-Touch Kubernetes Automation

### Synopsis

Yby CLI: Ferramenta oficial para automação e gerenciamento de clusters
seguindo os princípios GitOps.

### Options

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
  -h, --help             help for yby
  -t, --toggle           Mensagem de ajuda para alternância
```

### SEE ALSO

* [yby access](#yby-access)	 - Abre túneis de acesso aos serviços do cluster
* [yby bard](#yby-bard)	 - Executes bard plugin
* [yby bootstrap](#yby-bootstrap)	 - Comandos para bootstrap (VPS ou Cluster)
* [yby completion](#yby-completion)	 - Generate the autocompletion script for the specified shell
* [yby dev](#yby-dev)	 - Inicia ambiente de desenvolvimento completo (Cluster + Argo CD)
* [yby doctor](#yby-doctor)	 - Verifica dependências e saúde do ambiente
* [yby env](#yby-env)	 - Gerencia ambientes e contextos (dev, staging, prod)
* [yby generate](#yby-generate)	 - Gerar recursos e manifestos (alias: gen)
* [yby init](#yby-init)	 - Inicializa um novo projeto Yby (Scaffold)
* [yby plugin](#yby-plugin)	 - Gerencia plugins do YBY CLI
* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)
* [yby sentinel](#yby-sentinel)	 - Executes sentinel plugin
* [yby setup](#yby-setup)	 - Configura o ambiente de desenvolvimento local
* [yby status](#yby-status)	 - Verifica status do cluster e apps
* [yby synapstor](#yby-synapstor)	 - Executes synapstor plugin
* [yby uki](#yby-uki)	 - Gerencia Unidades de Conhecimento Interligada (UKIs)
* [yby uninstall](#yby-uninstall)	 - Desinstala o Yby CLI do sistema
* [yby validate](#yby-validate)	 - Valida charts Helm e manifests
* [yby version](#yby-version)	 - Exibe informações de versão do Yby CLI
* [yby viz](#yby-viz)	 - Executes viz plugin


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

### Options

```
  -c, --context string   Nome do contexto Kubernetes
  -h, --help             help for access
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


---

## yby bard

Executes bard plugin

```
yby bard [flags]
```

### Options

```
  -h, --help   help for bard
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
      --user string          Usuário SSH (default "root")
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby bootstrap](#yby-bootstrap)	 - Comandos para bootstrap (VPS ou Cluster)


---

## yby completion

Generate the autocompletion script for the specified shell

### Synopsis

Generate the autocompletion script for yby for the specified shell.
See each sub-command's help for details on how to use the generated script.


### Options

```
  -h, --help   help for completion
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
* [yby completion bash](#yby-completion-bash)	 - Generate the autocompletion script for bash
* [yby completion fish](#yby-completion-fish)	 - Generate the autocompletion script for fish
* [yby completion powershell](#yby-completion-powershell)	 - Generate the autocompletion script for powershell
* [yby completion zsh](#yby-completion-zsh)	 - Generate the autocompletion script for zsh


---

## yby completion bash

Generate the autocompletion script for bash

### Synopsis

Generate the autocompletion script for the bash shell.

This script depends on the 'bash-completion' package.
If it is not installed already, you can install it via your OS's package manager.

To load completions in your current shell session:

	source <(yby completion bash)

To load completions for every new session, execute once:

#### Linux:

	yby completion bash > /etc/bash_completion.d/yby

#### macOS:

	yby completion bash > $(brew --prefix)/etc/bash_completion.d/yby

You will need to start a new shell for this setup to take effect.


```
yby completion bash
```

### Options

```
  -h, --help              help for bash
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](#yby-completion)	 - Generate the autocompletion script for the specified shell


---

## yby completion fish

Generate the autocompletion script for fish

### Synopsis

Generate the autocompletion script for the fish shell.

To load completions in your current shell session:

	yby completion fish | source

To load completions for every new session, execute once:

	yby completion fish > ~/.config/fish/completions/yby.fish

You will need to start a new shell for this setup to take effect.


```
yby completion fish [flags]
```

### Options

```
  -h, --help              help for fish
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](#yby-completion)	 - Generate the autocompletion script for the specified shell


---

## yby completion powershell

Generate the autocompletion script for powershell

### Synopsis

Generate the autocompletion script for powershell.

To load completions in your current shell session:

	yby completion powershell | Out-String | Invoke-Expression

To load completions for every new session, add the output of the above command
to your powershell profile.


```
yby completion powershell [flags]
```

### Options

```
  -h, --help              help for powershell
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](#yby-completion)	 - Generate the autocompletion script for the specified shell


---

## yby completion zsh

Generate the autocompletion script for zsh

### Synopsis

Generate the autocompletion script for the zsh shell.

If shell completion is not already enabled in your environment you will need
to enable it.  You can execute the following once:

	echo "autoload -U compinit; compinit" >> ~/.zshrc

To load completions in your current shell session:

	source <(yby completion zsh)

To load completions for every new session, execute once:

#### Linux:

	yby completion zsh > "${fpath[1]}/_yby"

#### macOS:

	yby completion zsh > $(brew --prefix)/share/zsh/site-functions/_yby

You will need to start a new shell for this setup to take effect.


```
yby completion zsh [flags]
```

### Options

```
  -h, --help              help for zsh
      --no-descriptions   disable completion descriptions
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby completion](#yby-completion)	 - Generate the autocompletion script for the specified shell


---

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

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


---

## yby env

Gerencia ambientes e contextos (dev, staging, prod)

### Options

```
  -h, --help   help for env
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
* [yby env create](#yby-env-create)	 - Cria um novo ambiente e gera values correspondente
* [yby env dump](#yby-env-dump)	 - Exibe o contexto atual e variáveis carregadas
* [yby env list](#yby-env-list)	 - Lista os ambientes disponíveis
* [yby env show](#yby-env-show)	 - Mostra detalhes do ambiente atual
* [yby env use](#yby-env-use)	 - Define o ambiente ativo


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
      --description string   Descrição do ambiente
  -h, --help                 help for create
      --type string          Tipo do ambiente (local/remote)
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
* [yby generate keda](#yby-generate-keda)	 - Gerar um KEDA ScaledObject (Cron)


---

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
      --ai-provider string      Forçar provedor de IA específico (ollama, gemini, openai)
      --description string      Descrição em linguagem natural do projeto (Habilita geração por IA)
      --domain string           Domínio base do cluster (default "yby.local")
      --email string            Email do admin (default "admin@yby.local")
      --enable-keda             Habilitar módulo KEDA
      --enable-kepler           Habilitar módulo Kepler
      --enable-metrics-server   Habilitar Metrics Server (Observability)
      --enable-minio            Habilitar módulo MinIO
      --env string              Nome do ambiente inicial (default "dev")
      --git-branch string       Branch principal do git (default "main")
      --git-repo string         URL do Repositório Git
  -h, --help                    help for init
      --include-ci              Habilitar geração de CI/CD (default true)
      --include-devcontainer    Gerar configuração .devcontainer
      --non-interactive         Modo Não-Interativo: Falha se argumentos obrigatórios estiverem faltando (Ideal para VPS/CI)
      --offline                 Modo Offline: Pula verificações de Git remoto e usa defaults locais
      --project-name string     Nome do Projeto/Slug (Sobrescreve derivação padrão)
  -t, --target-dir string       Diretório alvo para inicialização do projeto
      --topology string         Estratégia de Topologia: single, standard, complete
      --workflow string         Padrão de Workflow: essential, gitflow, trunkbased
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
* [yby plugin install](#yby-plugin-install)	 - Instala um plugin a partir de um arquivo local ou nome (atlas, bard, sentinel)
* [yby plugin list](#yby-plugin-list)	 - Lista plugins instalados
* [yby plugin remove](#yby-plugin-remove)	 - Remove um plugin instalado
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
* [yby secret backup](#yby-secret-backup)	 - Backup da chave mestre do Sealed Secrets
* [yby secret github-token](#yby-secret-github-token)	 - Cria secret para Discovery (GitHub Token)
* [yby secret minio](#yby-secret-minio)	 - Gera Sealed Secret do MinIO
* [yby secret restore](#yby-secret-restore)	 - Restaura chave mestre do Sealed Secrets
* [yby secret seal](#yby-secret-seal)	 - Cria e sela um Kubernetes Secret (SealedSecret)
* [yby secret webhook](#yby-secret-webhook)	 - Gera ou exibe segredo do Webhook


---

## yby secret backup

Backup da chave mestre do Sealed Secrets

### Synopsis

Faz backup da chave privada do Sealed Secrets (cuidado!).
Salva em: bootstrap/sealed-secrets-backup.yaml

```
yby secret backup [flags]
```

### Options

```
  -h, --help   help for backup
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby secret](#yby-secret)	 - Gerenciamento de Segredos (Webhooks, MinIO, SealedSecrets)


---

## yby sentinel

Executes sentinel plugin

```
yby sentinel [flags]
```

### Options

```
  -h, --help   help for sentinel
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


---

## yby synapstor

Executes synapstor plugin

```
yby synapstor [flags]
```

### Options

```
  -h, --help   help for synapstor
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation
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
  -h, --help                 help for capture
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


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
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


---

## yby viz

Executes viz plugin

```
yby viz [flags]
```

### Options

```
  -h, --help   help for viz
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](#yby)	 - Yby - Zero-Touch Kubernetes Automation


---

