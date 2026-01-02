# Getting Started

Comece a usar o **Yby CLI** em minutos.

## 📋 Pré-requisitos

Para utilizar todas as funcionalidades do Yby (especialmente o ambiente local `dev`), você precisará de:

*   **Hardware**: Mínimo de **4GB de RAM** e 2 CPUs (para rodar a stack completa).
*   **Linux ou macOS** (Windows via WSL2 é suportado, mas experimental).
*   **[Docker](https://docs.docker.com/get-docker/)**: Essencial para rodar o cluster local (k3d).
*   **[Git](https://git-scm.com/downloads)**: Para versionamento.

*Ferramentas que o Yby instala automaticamente se não encontrar:*
*   *k3d*
*   *kubectl*
*   *Helm*

## 🚀 Instalação

### Método Recomendado (Script)

A maneira mais rápida de começar. Baixa o binário e o coloca no seu PATH.

```bash
curl -sfL https://raw.githubusercontent.com/casheiro/yby-cli/main/install.sh | sh -
```

### Método para Desenvolvedores (Go)

Se você já tem o ambiente Go configurado (1.22+):

```bash
go install github.com/casheiro/yby-cli/cmd/yby@latest
```

## ⚡ Setup Inicial (Essencial)

Após instalar o binário, execute o setup para garantir que todas as dependências (k3d, kubectl, helm) estejam prontas.

```bash
yby setup
```

## 🏁 Iniciando um Novo Projeto

A maneira mais rápida de começar é utilizando o wizard interativo.

1.  Crie um diretório para seu projeto (ou use um existente):
    ```bash
    mkdir meurepo && cd meurepo
    git init
    ```

2.  Rode o comando de inicialização:
    ```bash
    yby init
    ```

3.  Responda as perguntas do Mago 🧙‍♂️:
    *   **Diretório Alvo**: Escolha `.` (raiz) ou `infra` (para monorepos).
    *   **Topologia**: Escolha `standard` (Local + Prod) para iniciar.
    *   **Workflow**: `gitflow` é o recomendado para ciclos de release seguros.
    *   **Git URL**: Indique seu repositório remoto (ou pule se estiver offline).

O Yby vai gerar toda a estrutura de pastas (`infra/`, `.github/`, `.yby/`).

### 3. Ambiente Local (`yby dev`)

Para iniciar o desenvolvimento local:

```bash
yby dev
```

Este comando sobe um cluster `k3d`, inicia o **Mirror Git** interno e configura o Argo CD.

> **Modo Offline**: Se estiver sem internet, use `yby init --offline` e `yby dev` funcionará 100% localmente.

## 🔌 Projetos Existentes (Monorepos)

Se você já tem um projeto (ex: backend em Node.js) e quer adicionar a infraestrutura do Yby:

1.  Na raiz do repositório, rode:
    ```bash
    yby init --target-dir infra
    ```
2.  Isso criará a pasta `infra/` contendo todo o código Terraform/Kubernetes.
3.  O CLI é inteligente: rode `yby dev` da raiz e ele detectará a infra automaticamente.

---
**Próximos Passos:**
*   Veja a [[CLI Reference]] completa (lista de comandos).
*   Entenda os [[Core Concepts]].
