# Guia de Migração (v1 -> v2)

Este documento detalha as mudanças quebrando a compatibilidade (Breaking Changes) introduzidas na versão 2.0 do Yby CLI e como migrar projetos existentes.

## 🚨 Mudanças Críticas (Breaking Changes)

### 1. Gestão de Ambientes (.env removido)
*   **Antes**: O Yby dependia de um arquivo `.env` na raiz para definir o `YBY_ENV` e carregar variáveis.
*   **Agora**: O Yby utiliza um manifesto estruturado em `.yby/environments.yaml`.
*   **Impacto**: Comandos antigos que liam `.env` falharão. O arquivo `.env` é ignorado.
*   **Migração**:
    Execute `yby init` novamente em seu projeto existente (Integration Mode) ou converta manualmente:
    ```yaml
    # .yby/environments.yaml
    current: local
    environments:
      local:
        type: local
        description: Ambiente de Desenvolvimento
        values: config/values-local.yaml
      prod:
        type: remote
        description: Ambiente de Produção
        values: config/values-prod.yaml
    ```

### 2. Scaffold Engine (Fim do yby-template)
*   **Antes**: O `yby init` clonava o repositório `yby-template` e copiava arquivos.
*   **Agora**: O CLI possui todos os templates embedados (hardcoded/binário).
*   **Impacto**: Não é mais possível "forkar" o `yby-template` para customizar a inicialização sem recompilar a CLI.
*   **Ação**: Contribua com novos templates diretamente no repositório `yby-cli` em `pkg/templates/assets`.

### 3. Init Flags
*   **Antes**: Flags soltas e prompts despadronizados.
*   **Agora**: Flags estritas (`--topology`, `--workflow`).
*   **Impacto**: Scripts de automação antigos que usavam `yby init` podem precisar ser atualizados para as novas flags.

### 4. Remoção de Comandos Legados
*   Comandos que manipulavam arquivos `.env` diretamente foram removidos ou refatorados para usar o `context.Manager`.

## 🛠️ Passo a Passo para Atualizar Projetos Antigos

1.  **Atualize a CLI e faça backup**:
    ```bash
    go install github.com/casheiro/yby-cli@latest
    cp .env .env.bkp
    ```

2.  **Migre a Estrutura**:
    Se você já tem uma pasta `infra/` e `config/`:
    ```bash
    # Isso vai detectar a estrutura e criar o .yby/environments.yaml
    yby init --include-ci=false --include-devcontainer=false
    ```
    Responda "Não" para sobrescrever arquivos críticos se perguntado, mas permita a criação do `.yby`.

3.  **Verifique**:
    ```bash
    yby env list
    yby doctor
    ```

## Migrando de `.env` para Manifesto

Na v1, a configuração do VPS e cluster dependia de um arquivo `.env`.
Na v2, adotamos **Infrastructure as Code** puro.

### O que muda?
1.  **Bootstrap VPS**: Use flags (`--host`, `--user`) ou defina no manifesto (futuro). O uso de `.env` gera aviso de depreciação.
2.  **Ambientes**: Definidos em `.yby/environments.yaml`.
3.  **Secrets**: Gerenciados via Sealed Secrets ou Vault, não variáveis de ambiente soltas.

### Ação Necessária
Se você tem scripts que dependem de `.env`, atualize-os para passar argumentos para a CLI:

```bash
# Antes
# .env contém VPS_HOST=1.2.3.4
yby bootstrap vps

# Agora
yby bootstrap vps --host 1.2.3.4 --user root
```
