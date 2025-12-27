# CLI Reference

Documentação completa dos comandos do `yby`.

## `yby init`

Inicializa um novo projeto.
*   Interativo: Sim (Wizard)
*   Headless: Sim (via flags)

```bash
yby init --topology standard --workflow gitflow --env dev
```
**Flags Principais:**
*   `--topology`: `single`, `standard`, `complete`
*   `--workflow`: `essential`, `gitflow`, `trunkbased`
*   `--include-ci`: Gera pipelines GitHub Actions (default: true)
*   `--include-devcontainer`: Gera config para VSCode Remote (default: true)

## `yby env`

Gerencia ambientes e contextos.

### `yby env list`
Lista todos os ambientes cadastrados no projeto.

### `yby env use <env>`
Define o ambiente ativo. Ajusta KUBECONFIG se necessário.

### `yby env create <nome>`
Cria um novo ambiente, registrando em `.yby/environments.yaml` e gerando `config/values-<nome>.yaml`.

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
*   Versões de ferramentas (Go, Docker, Helm, etc.).
*   Acesso ao cluster Kubernetes.
*   Conectividade de rede.

## `yby status`

Exibe métricas e status dos componentes do ecossistema.

```bash
yby status
```
**Mostra:**
*   Pods rodando.
*   Status do ArgoCD (Sync/Healthy).
*   Métricas de KEDA e Kepler (se instalados).

## `yby bootstrap cluster`

Instala a infraestrutura base do Yby em um cluster Kubernetes *existente* (que não foi criado pelo `yby dev`). Útil para ambientes de Staging/Prod.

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
