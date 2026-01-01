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

## 🏁 Iniciando um Novo Projeto

A maneira mais rápida de começar é utilizando o wizard interativo.

1.  Crie um diretório para seu projeto:
    ```bash
    mkdir meurepo
    cd meurepo
    git init
    # Adicione remote origin se tiver
    git remote add origin ...
    ```

2.  Rode o comando de inicialização:
    ```bash
    yby init
    ```

3.  Responda as perguntas:
    *   **Topologia**: Escolha `standard` (Local + Prod) se estiver testando.
    *   **Workflow**: Escolha `gitflow` se quiser releases automatizados.
    *   **Repo URL**: A URL HTTPS do seu repositório.

O Yby vai gerar toda a estrutura de pastas (`infra/`, `.github/`, `.yby/`).

O CLI fará perguntas interativas para configurar seu **Blueprint** (tipo de projeto, repositório git, etc.).

### 3. Ambiente Local (`yby dev`)

Para iniciar o desenvolvimento local (offline):

```bash
yby dev
```

Este comando:
1.  Sobe um cluster `k3d` (se não existir).
2.  Inicia um **Mirror Git** interno (sem precisar de GitHub).
3.  Faz bootstrap do Argo CD apontando para este mirror.
4.  Mantém seus arquivos locais sincronizados com o cluster.

> **Dica**: Em monorepos, você pode rodar este comando da raiz do projeto, mesmo que a infra esteja em `infra/`.

### 4. Deploy em Produção

## 🔌 Adotando em um Projeto Existente (Integration Mode)

O Yby não precisa ser o dono de todo o repositório. Você pode integrá-lo em um monorepo ou projeto existente.

1.  Entre na raiz do seu projeto (onde já existe a pasta `.git`):
    ```bash
    cd meu-monorepo
    yby init
    ```
2.  O CLI detectará que o diretório não está vazio e perguntará:
    > "Deseja integrar a infraestrutura do Yby neste projeto?"

3.  Escolha o subdiretório de destino (padrão: `infra`).
4.  **Mágica:** O Yby instalará os arquivos apenas na pasta `infra/` e ajustará automaticamente todos os caminhos no GitOps (ArgoCD) e CI/CD (GitHub Workflows) para funcionar nesse novo local.

---
**Próximos Passos:**
*   Aprenda sobre [[Core Concepts]].
*   Veja a [[CLI Reference]] completa.
