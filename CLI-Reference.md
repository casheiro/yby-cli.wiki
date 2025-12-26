# CLI Reference

Documentação completa dos comandos do `yby`.

## `yby init`

Inicializa um novo projeto no diretório atual.
*   Interativo: Sim
*   Requer Cluster: Não

```bash
yby init
```
**O que ele faz:**
1.  Pede informações do projeto (nome do cliente, repo git, etc.).
2.  Baixa o Blueprint padrão.
3.  Criptografa segredos iniciais com SOPS/Age.
4.  Gera arquivos de configuração.
5.  **Smart Path Patching:** Detecta onde a infraestrutura foi instalada (raiz, `infra/`, ou qualquer subdiretório) e ajusta automaticamente os paths do ArgoCD, Sensor e Workflows.

## `yby dev`

Sobe o ambiente de desenvolvimento local.
*   Interativo: Não (log streaming)
*   Requer Cluster: Cria um se não existir
*   **Restrição:** Disponível apenas no contexto `local`.

```bash
yby dev
```
**O que ele faz:**
1.  Verifica dependências (k3d, docker).
2.  Cria/Inicia o cluster `yby-dev`.
3.  Aplica manifests de infraestrutura.
4.  Sincroniza ArgoCD.
5.  Inicia Port-Forwarding para serviços.

## `yby context`

Gerencia contextos de configuração.

### `yby context set <env>`
Muda o contexto ativo.
```bash
yby context set local
yby context set prod
```

### `yby context show`
Mostra qual contexto está ativo no momento.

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
