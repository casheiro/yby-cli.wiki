# Core Concepts

Entenda os pilares que tornam o Yby poderoso e simples.

## 🏗️ Blueprints

Um **Blueprint** é a "receita" do seu projeto. Ele define:
*   Quais ferramentas instalar (ArgoCD, Prometheus, etc.).
*   A estrutura inicial de diretórios.
*   Configurações padrão.

Quando você roda `yby init`, está escolhendo e instanciando um Blueprint. Isso garante padronização entre todos os projetos da organização.

## 🌍 Contextos

O Yby gerencia diferentes "Contextos" para isolar configurações entre ambientes.

*   **local**: Seu playground. Roda no k3d na sua máquina. Tudo é efêmero.
*   **staging**: Ambiente de homologação, espelha a produção.
*   **prod**: O ambiente real, onde seus usuários finais acessam o serviço.

Use `yby context set <env>` para alternar entre eles. A CLI ajusta automaticamente qual cluster Kubernetes ela está controlando.

## 🔄 GitOps (via ArgoCD)

O Yby adota **GitOps** como fonte da verdade.
*   **O Repositório Git é o Estado**: O que está no seu repositório Git DEVE ser o que está rodando no cluster.
*   **Sincronização Automática**: O ArgoCD monitora seu repositório. Se você commitar uma mudança no YAML, o ArgoCD aplica essa mudança no cluster automaticamente.

Você não faz `kubectl apply` manualmente. Você faz `git push`.

## 🛡️ Auto-Repair (Auto-Reparo)

A resiliência é fundamental no Yby.

Se você acidentalmente deletar a pasta `infra/` ou arquivos críticos de configuração, o comando `yby dev` (e outros) detectará a corrupção.
1.  Ele baixa os arquivos originais do Blueprint correspondente.
2.  Restaura a estrutura de diretórios.
3.  Reinjeta as configurações específicas do seu projeto (como a URL do git).

Isso garante que seu ambiente de desenvolvimento seja quase inquebrável.
