# Conceitos Core

O **Yby** não é apenas um script de automação; é uma plataforma de engenharia construída sobre princípios sólidos. Entender estes conceitos é crucial para extrair o máximo da ferramenta.

## 🏗️ 1. A Engine de Blueprints (v2)

Diferente de geradores estáticos (como Yeoman ou Cookiecutter), o Yby utiliza uma **Engine Dinâmica de Contexto**.

Ao rodar `yby init`, a ferramenta não apenas copia arquivos. Ela:
1.  **Resolve o Contexto**: Analisa flags (`--topology`), ambiente (`--env`) e Git Remoto.
2.  **Calcula Variáveis**: Deriva nomes de projeto, domínios e slugs automaticamente.
3.  **Injeta Lógica**: Gera pipelines CI/CD condicionais (ex: GitHub Actions só são criados se `--include-ci` for true).

### Topologias Suportadas

A topologia define a complexidade do seu ciclo de vida:

| Topologia | Ambientes | Uso Ideal |
| :--- | :--- | :--- |
| **Simple** (`single`) | `prod` | Projetos pessoais, POCs rápidas. |
| **Standard** (`standard`) | `local` → `prod` | Maioria dos microserviços. Desenvolva localmente, deploy direto. |
| **Complete** (`complete`) | `local` → `dev` → `staging` → `prod` | Enterprise, Regulated Industries. |

## 🌍 2. Contextos e Ambientes

O Yby elimina o "Inferno dos `.env`". A configuração da infraestrutura é tratada como código (IaC).

### O Manifesto `.yby/environments.yaml`

Este é o cérebro do seu projeto. Ele mapeia nomes lógicos (`local`, `prod`) para configurações concretas.

```yaml
context: local  # Ambiente ativo no momento

environments:
  local:
    type: "local"     # Comportamento: Roda em k3d, usa Mirror Git interno
    values: "config/values-local.yaml"
  
  prod:
    type: "remote"    # Comportamento: Conecta via SSH/API, usa Git Real (GitHub)
    values: "config/values-prod.yaml"
```

### Arquivos de Valores (`values-*.yaml`)

Cada ambiente possui seu próprio arquivo de valores, que segue a especificação Helm. Isso permite que você tenha:
*   `local`: Réplicas=1, CPU=100m (Economia).
*   `prod`: Réplicas=Autoscaling (1-10), CPU=1000m (Performance).

## 🪞 3. Arquitetura "Offline-First" (Mirror Git)

Uma das maiores inovações do Yby v2 é a capacidade de rodar GitOps **sem internet** e **sem GitHub**.

### Como funciona?
Quando você roda `yby dev`:
1.  O CLI sobe um servidor Git leve dentro do cluster (`gitea` ou `git-server` minimalista).
2.  Ele configura o Argo CD para observar esse servidor interno (`http://git-server...`), não o GitHub.
3.  O `watchexec` (file watcher) sincroniza seus arquivos locais para esse servidor interno instantaneamente.

**Resultado**: Você tem a experiência completa de GitOps (Commits, Sync, Rollbacks) rodando 100% no seu laptop, com feedback loop de milissegundos.
```
