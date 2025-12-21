# Architecture

Visão técnica de como o ecossistema Yby se encaixa.

## Visão Geral

```mermaid
graph TD
    User[Desenvolvedor] -->|yby dev| CLI[Yby CLI]
    CLI -->|Inicia| K3d[Cluster k3d Local]
    CLI -->|Configura| ArgoCD[ArgoCD]
    ArgoCD -->|Sync| Git[Repositório Git]
    
    subgraph Cluster Kubernetes
        ArgoCD
        App[Sua Aplicação]
        KEDA[KEDA (Autoscalling)]
        Kepler[Kepler (Métricas Verdes)]
    end
    
    User -->|Acessa| App
```

## Componentes

### 1. Yby CLI (Control Plane)
O cérebro da operação.
*   Escrito em **Go**.
*   Wrapper inteligente para ferramentas CNCF.
*   Responsável pelo ciclo de vida do ambiente.

### 2. Infraestrutura (Data Plane)
O que roda dentro do Kubernetes.
*   **ArgoCD**: Motor de GitOps. Ele garante que o cluster reflita o git.
*   **KEDA**: Kubernetes Event-driven Autoscaling. Escala seus pods baseados em eventos reais (mensagens RabbitMQ, requisições HTTP), não apenas CPU/RAM.
*   **Kepler**: Monitoramento de energia. Mede o impacto de carbono dos seus pods (relevante para o pilar de *Ecofuturismo* do Yby).

## Fluxo de Inicialização

1.  **Bootstrap**: `yby init` baixa o blueprint.
2.  **Provisioning**: `yby dev` sobe o cluster k3d.
3.  **Seed**: A CLI aplica um `AppProject` e `Application` "pai" no ArgoCD.
4.  **Reconciliation**: O ArgoCD assume o controle e instala todo o resto (ingress, apps, tools) baseado no repositório.
