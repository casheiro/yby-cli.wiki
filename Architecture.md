# Arquitetura do Sistema

O Yby implementa uma arquitetura **GitOps Híbrida**, projetada para oferecer a mesma experiência de desenvolvimento (DX) tanto localmente quanto em produção, abstraindo a complexidade de rede e sincronização.

## 🏗️ Diagrama de Alto Nível (Local Dev)

A mágica do `yby dev` reside na criação de um "loop fechado" de GitOps dentro do seu computador.

```mermaid
flowchart TD
    subgraph Host ["💻 Seu Computador (Host)"]
        Dev[Desenvolvedor]
        Code["Código (IDE)"]
        CLI["Yby CLI (Watcher)"]
    end

    subgraph Cluster ["☸️  Cluster Local (k3d)"]
        style Cluster fill:#e1f5fe,stroke:#01579b
        
        subgraph Infra ["Namespace: yby-system"]
            GitMirror["📦 Git Mirror (Gitea/Server)"]
            Argo["🐙 Argo CD"]
        end
        
        subgraph App ["Namespace: seu-projeto"]
            Pod["🚀 Pod da Aplicação"]
            Svc["Service"]
        end
    end

    Dev -->|Edita| Code
    Code -.->|File Watch| CLI
    CLI == Sync (Port-Forward) ==> GitMirror
    Argo -- Pull (15s) --> GitMirror
    Argo -- Apply --> Pod
    
    %% Conceito chave
    linkStyle 2 stroke:#ff9800,stroke-width:3px,color:red;
```

### O Componente "Git Mirror"
Em vez de esperar você fazer `git push` para o GitHub (o que demoraria segundos ou minutos para o CI rodar), o Yby sincroniza as mudanças locais **instantaneamente** para o container `Git Mirror` dentro do cluster. O Argo CD, por sua vez, está configurado para olhar para este mirror interno.

**Resultado**: Mudou arquivo -> Refletiu no Cluster em < 5 segundos.

## 🏭 Diagrama de Produção (Remote)

Em produção, o fluxo é o GitOps tradicional e auditável.

```mermaid
flowchart LR
    Dev[Desenvolvedor] -->|git push| GitHub[GitHub.com]
    
    subgraph Cloud ["☁️  Cluster de Produção (VPS/Cloud)"]
        Argo["🐙 Argo CD"]
        App["🚀 Aplicação"]
    end
    
    GitHub -- Webhook --> Argo
    Argo -- Sync --> App
```

Aqui, a fonte da verdade é **exclusivamente** o repositório remoto. O Yby CLI atua apenas como facilitador de *Bootstrap* (instalação inicial) e *Observabilidade* (`yby status`).

## 🧱 Componentes da Stack

O Yby é "opinionated". Escolhemos a dedo as melhores ferramentas da CNCF:

| Componente | Função | Por que escolhemos? |
| :--- | :--- | :--- |
| **k3d / K3s** | Cluster Engine | Leve, roda em container, pronto para IoT/Edge. |
| **Argo CD** | Continuous Delivery | Padrão ouro de GitOps. Interface visual excelente. |
| **Sealed Secrets** | Gestão de Segredos | Permite commitar segredos encriptados no Git com segurança. |
| **Traefik** | Ingress Controller | Nativo do K3s, configuração simples via CRD. |
| **KEDA** | Autoscaling | Escala baseada em eventos reais (ex: fila RabbitMQ cheia), não só CPU. |

## 🧩 O Problema do "Bootstrap Híbrido"

Como instalamos o ArgoCD se precisamos do ArgoCD para instalar coisas?
O Yby utiliza uma estratégia de duas fases:

1.  **Fase Imperativa (Bootstrap)**: O CLI usa `helm install` direto para instalar a "base" (Argo, Sealed Secrets, CRDs).
2.  **Fase Declarativa (GitOps)**: Assim que o Argo sobe, ele assume o controle e instala o resto (sua app, bancos de dados, ingresses) lendo do Git.

Isso evita o problema do "Ovo e a Galinha" comum em setups Kubernetes.
