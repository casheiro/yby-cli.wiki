# Core Concepts

Entenda os pilares que tornam o Yby poderoso e simples.

## 🏗️ Scaffold Engine

O Yby substituiu o conceito estático de "Blueprints" por uma **Engine de Scaffold Dinâmica**.
Ao rodar `yby init`, você compõe seu projeto escolhendo:

1.  **Topologia**:
    *   `single`: Apenas Produção. Simples e direto.
    *   `standard`: Local + Prod. Ideal para projetos pequenos.
    *   `complete`: Local → Dev → Staging → Prod. Fluxo completo de promoção.

2.  **Workflow Pattern**:
    *   `essential`: O mínimo para garantir qualidade (Lint/Test).
    *   `gitflow`: Release automatizado, branches de feature, tag semântica.
    *   `trunkbased`: Releases frequentes direto da main.

## 🌍 Gestão de Ambientes

O Yby agora trata **Ambientes como Cidadãos de Primeira Classe**.
Nada de arquivos `.env` soltos e perigosos.

*   Toda configuração de ambiente reside em `.yby/environments.yaml`.
*   Cada ambiente possui seu próprio arquivo de valores em `config/values-<env>.yaml`.
*   Use `yby env create <nome>` para escalar sua infraestrutura facilmente.

Use `yby env use <env>` para alternar contextos. A CLI automaticamente aponta o `kubectl` e `helm` para o cluster correto.

### Gerenciamento de Contexto
A fonte única da verdade para ambientes é o manifesto `.yby/environments.yaml`.
Não utilizamos arquivos `.env` para configuração de infraestrutura, exceto como fallback legado (com aviso de depreciação).

```yaml
current: local
environments:
  local:
    type: local
    values: config/values-local.yaml
  prod:
    type: remote
    values: config/values-prod.yaml
```

## 🔄 GitOps (via ArgoCD)

O Yby adota **GitOps** como fonte da verdade.
*   **O Repositório Git é o Estado**: O que está no seu repositório Git DEVE ser o que está rodando no cluster.
*   **Sincronização Automática**: O ArgoCD monitora seu repositório. Se você commitar uma mudança no YAML, o ArgoCD aplica essa mudança no cluster automaticamente.

Você não faz `kubectl apply` manualmente. Você faz `git push`.

## 🛡️ Auto-Repair (Auto-Reparo)

A resiliência é fundamental no Yby.

Se você acidentalmente deletar a pasta `infra/` ou arquivos críticos de configuração, o comando `yby dev` (e outros) detectará a corrupção.
1.  Ele restaura os arquivos originais a partir dos assets embutidos no binário (offline).
2.  Restaura a estrutura de diretórios.
3.  Reinjeta as configurações específicas do seu projeto (como a URL do git).

Isso garante que seu ambiente de desenvolvimento seja quase inquebrável.
