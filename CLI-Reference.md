# CLI Reference

Documentação completa dos comandos do `yby`.

## `yby init`

Inicializa um novo projeto.
*   Interativo: Sim (Wizard)
*   Headless: Sim (via flags)

```bash
yby init --topology standard --workflow gitflow --env dev --project-name meu-projeto
```
**Flags Principais:**
*   `--topology`: `single`, `standard`, `complete`
*   `--workflow`: `essential`, `gitflow`, `trunkbased`
*   `--project-name`: Define o slug do projeto (substitui derivação automática)
*   `--include-ci`: Gera pipelines GitHub Actions (default: true)
*   `--include-devcontainer`: Gera config para VSCode Remote (default: true)

## `yby env`

Gerencia ambientes e contextos.

### `yby env list`
Lista todos os ambientes cadastrados no projeto.

### `yby env use <env>`
Define o ambiente ativo. Ajusta KUBECONFIG se necessário.

### `yby env create <nome>`
Cria um novo ambiente.
`yby env create qa --type remote --description "Ambiente de QA"`

### `yby env show`
Mostra detalhes do ambiente atual.

## `yby generate`

Geradores de código e configuração.

### `yby generate keda`
Cria um `ScaledObject` para autoscaling baseado em eventos ou cron.
```bash
yby generate keda --name daily-job --deployment worker --schedule "0 20 * * *"
```

## `yby validate`

Executa linting e renderização de templates (dry-run) nos Charts Helm do projeto.
Útil para CI/CD e pre-commit hooks.

## `yby doctor`

Verifica a saúde das ferramentas instaladas e dependências.

```bash
yby doctor
```
**Verificações:**
*   **Recursos (Novo)**: Memória RAM disponível (>4GB recomendado).
*   **Ferramentas**: Go, Docker (incluindo permissões de grupo), Helm, Kubeseal.
*   **Conectividade**: Acesso ao cluster Kubernetes.
*   **Integridade**: Validação de CRDs essenciais instalados.

## `yby status`

Exibe métricas e status dos componentes do ecossistema.

```bash
yby status
```
**Mostra:**
*   Pods rodando.
*   Status do ArgoCD (Sync/Healthy).
*   Métricas de KEDA e Kepler (se instalados).

## `yby dev`
Inicia um ambiente de desenvolvimento local usando **k3d** e **Hybrid GitOps**.
*   **Offline-First**: Não requer `GITHUB_REPO` ou tokens para rodar. Usa um Mirror Git interno.
*   **Monorepo Aware**: Detecta automaticamente se a infra está em `infra/` ou na raiz.
*   Inicializa o Local Mirror Git Server (`localhost:3000`).
*   Mantém sincronia bidirecional entre pasta local e cluster.

```bash
yby dev
# Para resetar (destruir e recriar):
yby dev --restart
```

## `yby access`
Gera e injeta o `kubeconfig` do cluster (local ou remoto) no seu terminal.
Facilita o acesso ao cluster sem precisar gerenciar arquivos config manualmente.

```bash
yby access
```

## `yby setup`
Verifica e auxilia na instalação das dependências necessárias para rodar o ambiente localmente (kubectl, helm, k3d, direnv).

```bash
yby setup
```

## `yby secret`
Utilitários para gerenciamento de segredos (Sealed Secrets, Webhooks, etc).

### `yby secret seal`
Helper interativo para criar e selar segredos Kubernetes. Gera o YAML criptografado pronto para commit.

```bash
yby secret seal
```

### `yby secret webhook`
Gera ou exibe segredo do Webhook (ex: GitHub) para o Argo Events.

```bash
yby secret webhook github [secret-value]
```

## `yby bootstrap`

### `yby bootstrap vps`
Provisiona um servidor Linux "do zero" para ser um node do cluster.
Conecta via SSH, instala dependências (Docker, K3s) e configura o cluster.

```bash
# Modo Remoto (Uso de Flags - Recomendado)
yby bootstrap vps --host 192.168.1.10 --user root --port 22

# Modo Local (setup da própria máquina)
sudo yby bootstrap vps --local
```

**Flags Principais:**
*   `--host`: IP ou Hostname do VPS.
*   `--user`: Usuário SSH (default: root).
*   `--port`: Porta SSH (default: 22).
*   `--local`: Provisiona a própria máquina.
*   `--k3s-version`: Define versão do K3s.

> **Nota**: O uso de arquivo `.env` para este comando foi **depreciado**. Utilize flags ou manifesto `.yby/environments.yaml`.

**Pré-requisitos**:
*   Ubuntu 22.04+ (Recomendado)
*   4GB RAM / 2 CPUs
*   Acesso root/sudo

### `yby bootstrap cluster`
Instala a stack GitOps (ArgoCD, Workflows, Controllers) em um cluster Kubernetes *já existente* e conectado.

```bash
yby bootstrap cluster
```

## `yby uninstall`

Remove o binário CLI da sua máquina.

```bash
yby uninstall
```

## `yby version`

Mostra a versão atual da CLI instalada.

```bash
yby version
```
