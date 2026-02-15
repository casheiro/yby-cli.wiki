# Getting Started

Comece a usar o **Yby CLI** em minutos.

## 📋 Pré-requisitos

Para utilizar todas as funcionalidades do Yby (especialmente o ambiente local `dev`), você precisará de:

*   **Hardware**: Mínimo de **4GB de RAM** e 2 CPUs (para rodar a stack completa).
*   **Linux ou macOS** (Windows via WSL2 é suportado, mas experimental).
*   **[Docker](https://docs.docker.com/get-docker/)**: Essencial para rodar o cluster local (k3d).
*   **[Git](https://git-scm.com/downloads)**: Para versionamento.

_O comando `yby doctor` verificará essas ferramentas para você._

## 🚀 Instalação

Consulte o [README principal](../../README.md) para instruções de instalação.

## ⚡ Setup Inicial (Essencial)

Após instalar o binário, execute o setup para garantir que todas as ferramentas padrão da indústria (k3d, kubectl, helm) estejam instaladas e linkadas corretamente no seu path. O Yby as utiliza por baixo dos panos.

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

### 3. Ambiente Local (`yby up`)

Para iniciar o desenvolvimento local:

```bash
yby up
```

Este comando sobe um cluster `k3d`, inicia o **Mirror Git** interno e configura o Argo CD.

> **Modo Offline**: Se estiver sem internet, use `yby init --offline` e `yby up` funcionará 100% localmente.

## 🔌 Projetos Existentes (Monorepos)

Se você já tem um projeto (ex: backend em Node.js) e quer adicionar a infraestrutura do Yby:

1.  Na raiz do repositório, rode:
    ```bash
    yby init --target-dir infra
    ```
2.  Isso criará a pasta `infra/` contendo todo o código Terraform/Kubernetes.
3.  O CLI é inteligente: rode `yby up` da raiz e ele detectará a infra automaticamente.

---
**Próximos Passos:**
*   Veja a [CLI Reference](CLI-Reference.md) completa.
*   Entenda os [Core Concepts](Core-Concepts.md).
