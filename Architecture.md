# Arquitetura do Sistema

O Yby implementa uma arquitetura **GitOps Híbrida**, projetada para oferecer a mesma experiência de desenvolvimento (DX) tanto localmente quanto em produção.

---

## 🏗️ Diagrama de Alto Nível (Local Dev)

O mecanismo do `yby up` (contexto local) reside na criação de um "loop fechado" de GitOps dentro do seu computador.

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
            GitMirror["📦 Git Mirror (Gitea)"]
            Argo["🐙 Argo CD"]
            Sealed["🔐 Sealed Secrets"]
        end
        
        subgraph App ["Namespace: seu-projeto"]
            Pod["🚀 Pod da Aplicação"]
        end
    end

    Dev -->|Edita| Code
    Code -.->|File Watch| CLI
    CLI == Sync ==> GitMirror
    Argo -- Pull --> GitMirror
    Argo -- Apply --> Pod
    Sealed -.->|Decrypt| Pod
```

### O Componente "Git Mirror"
Em vez de esperar você fazer `git push` para o GitHub, o Yby sincroniza as mudanças locais **instantaneamente** para o container `Git Mirror` interno.
**Resultado**: Feedback loop de < 5 segundos.

---

## Arquitetura de Criptografia de Segredos

O Yby oferece três estratégias para resolver o problema de "Segredos no Git", selecionáveis via `--secrets-strategy` (no `yby init`) ou `--strategy` (no `yby seal`).

### Estratégia 1: Sealed Secrets (criptografia assimétrica)

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant CLI as Yby CLI
    participant Git as Git Repo
    participant Controller as SealedSecrets (Cluster)

    Note over Dev,CLI: Fase de Encriptação (Pública)
    Dev->>CLI: yby seal
    CLI->>Controller: Busca Chave Pública (PubKey)
    CLI->>CLI: Encripta dados com PubKey
    CLI->>Git: Push sealed-secret.yaml (Seguro)

    Note over Git,Controller: Fase de Decriptação (Privada)
    Git->>Controller: ArgoCD aplica SealedSecret
    Controller->>Controller: Decripta usando Chave Privada (PrivKey)
    Controller->>Cluster: Cria Secret Nativo (Ouvido pelo Pod)
```

1.  **Chave Pública**: Livre para todos. Desenvolvedores usam para criptografar.
2.  **Chave Privada**: Vive APENAS dentro do controlador no cluster. Nunca sai (exceto via Backup de DR).

### Estratégia 2: SOPS + age (criptografia local)

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant CLI as Yby CLI
    participant Git as Git Repo
    participant CD as ArgoCD + KSOPS

    Dev->>CLI: yby seal --strategy sops
    CLI->>CLI: Encripta com age (chave local)
    CLI->>Git: Push sops-secret.yaml (Encriptado)
    Git->>CD: Sync e decripta via KSOPS plugin
    CD->>Cluster: Cria Secret Nativo
```

Não requer controlador no cluster. A chave age fica no ambiente do desenvolvedor.

### Estratégia 3: External Secrets Operator (provedor externo)

```mermaid
sequenceDiagram
    participant Dev as Desenvolvedor
    participant CLI as Yby CLI
    participant Git as Git Repo
    participant ESO as ESO (Cluster)
    participant Provider as Vault / AWS / GCP / Azure

    Dev->>CLI: yby init --secrets-strategy external-secrets
    CLI->>Git: Push ExternalSecret + ClusterSecretStore manifests
    Git->>ESO: ArgoCD aplica ExternalSecret
    ESO->>Provider: Busca secret real
    ESO->>Cluster: Cria Secret Nativo
```

Os segredos ficam no provedor externo. O ESO sincroniza automaticamente.

---

## ⚡ Arquitetura Event-Driven (Argo Events)

Para automações complexas (ex: disparar um training job de ML quando um arquivo chega no S3), o Yby inclui **Argo Events** e **Argo Workflows**.

*   **Event Bus**: Escuta webhooks (GitHub, Registry, S3).
*   **Sensor**: Filtra eventos e dispara gatilhos.
*   **Trigger**: Inicia um Workflow ou Deployment.

Isso permite criar pipelines de CI/CD que rodam **dentro** do cluster Kubernetes, economizando custos de Runners externos (GitHub Actions).

---

## 🛡️ Segurança (Hardened by Default)

### 1. Segredos em RAM (RAM-Only Secrets)
Segredos são montados em `/run/secrets` (tmpfs), nunca tocando o disco e inacessíveis via `docker inspect`.

### 2. Isolamento de Rede
*   **Deny Ingress Padrão** no namespace `infra`.
*   Apenas pods autorizados podem falar com bancos de dados.

### 3. GitOps & Imutabilidade
O ArgoCD reverte automaticamente alterações manuais (Self-Heal). O Git é a única fonte de verdade.
