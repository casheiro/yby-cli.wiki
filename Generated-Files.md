# Arquivos & Estrutura de Diretórios

O `yby-cli` adota uma abordagem **"Infra-as-Code First"**. Ao invés de esconder a configuração em um banco de dados interno, ele gera arquivos YAML legíveis e versionáveis no seu repositório.

Esta página detalha a estrutura de arquivos gerada pelo comando `yby init`.

## Estrutura Geral

Ao inicializar um projeto (`yby init --target-dir infra`), a seguinte estrutura base é criada:

```
infra/
├── .yby/                     # Metadados e Estado Local
│   ├── environments.yaml     # O Manifesto de Ambientes (Single Source of Truth)
│   └── blueprint.yaml        # Spec do Blueprint usado para gerar o projeto
├── charts/                   # Helm Charts Locais
│   └── system/               # Chart de Sistema (CRDs, Controladores)
├── config/                   # Values por Ambiente
│   ├── cluster-values.yaml   # Values base (compartilhado)
│   ├── values-local.yaml     # Config specífico para Local (k3d)
│   └── values-prod.yaml      # Config específico para Prod
├── manifests/                # Kubernetes Manifests (Vanilla)
│   ├── argocd/               # Bootstrapping do Argo CD
│   ├── projects/             # AppProjects do Argo
│   └── upstream/             # Manifests estáticos (Argo Events, Workflows)
└── templates/                # Templates para Argo Workflows
```

---

## 1. Diretório `.yby/` (O Cérebro)

Este diretório contém a definição lógica da sua infraestrutura. É usado pelo CLI para entender o contexto.

### `environments.yaml` (Manifesto)

Define quais ambientes existem e onde estão seus *values*. O `yby env list` lê este arquivo.

```yaml
current: local    # Contexto ativo (setado por yby env use)
environments:
  local:
    type: local
    description: "Ambiente de Desenvolvimento Local (k3d)"
    values: config/values-local.yaml  # Caminho para o arquivo de values
  prod:
    type: remote
    description: "Produção (VPS/Cloud)"
    values: config/values-prod.yaml
    url: https://api.meu-cluster.com  # (Opcional) URL da API
```

### `blueprint.yaml`

Guarda as respostas dadas durante o `yby init`. Usado para regeneração ou atualizações futuras (Rehydration).

```yaml
version: v2
inputs:
  project_name: meu-app
  git_repo: https://github.com/org/repo.git
  topology: standard
  modules: [kepler, minio]
```

---

## 2. Diretório `config/` (Values)

Aqui reside a configuração variável entre ambientes. O Yby usa o padrão **umbrella chart** onde estes arquivos alimentam tanto o ArgoCD quanto os Apps.

*   **`cluster-values.yaml`**: Configurações globais (versão do K3s, versões de charts, habilitar/desabilitar features globais).
*   **`values-<env>.yaml`**: Sobrescreve valores para um ambiente específico.
    *   Exemplo `values-local.yaml`: Define réplicas=1, ingress via localhost.
    *   Exemplo `values-prod.yaml`: Define réplicas=3, ingress via domínio real, Let's Encrypt Production.

---

## 3. Diretório `manifests/` (GitOps Root)

Este diretório é o ponto de entrada para o Argo CD ("Path" da Application Root).

*   **`argocd/root-app.yaml`**: A aplicação "Mãe" (App of Apps). O `yby bootstrap cluster` aplica este arquivo manualmente para iniciar o ciclo GitOps. A partir daí, o Argo CD se auto-gerencia observando este diretório.
*   **`upstream/`**: Contém manifestos "raw" de dependências que não são instaladas via Helm ou precisam de CRDs aplicados antes (ex: Argo Events Bus).

---

## 4. Diretório `charts/system`

Um **Helm Chart Local** que agrupa dependências de infraestrutura. Em vez de ter 10 releases separados no ArgoCD, agrupamos componentes de base (Cert Manager, Ingress Controller, KEDA, Kepler) neste chart.

Isso facilita o gerenciamento de dependências e ordem de startup.

---
**Próximos Passos:**
*   Aprenda sobre [Core Concepts](Core-Concepts.md)
*   Veja o [Guia de Arquitetura](Architecture.md)
