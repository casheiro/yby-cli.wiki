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

## 🏢 Arquitetura de Enterprise Overrides (pkg/scaffold/overrides.go)

O sistema de overrides parametriza a stack sem alterar templates:

```
yby init --config overrides.yaml
       |
       v
LoadOverrides(paths...)  →  EnterpriseOverrides struct
       |
       v
BlueprintContext.Overrides = &ov
       |
       v
contextFuncMap(ctx)  →  template.FuncMap com Resolve*
       |
       ├─ .tmpl (Go templates):  {{ resolveImage "ubuntu:22.04" }}
       │                         {{ resolveNS "argocd" }}
       │                         {{ resolveIngress "traefik" }}
       │
       └─ values.yaml.tmpl → values.yaml (Helm values)
          └─ .yaml (Helm templates): {{ .Values.images.kubectl }}
                                     {{ .Values.namespaces.argocd }}
```

### Camadas de Resolucao

| Funcao | Logica |
| :--- | :--- |
| `ResolveImage(img)` | Override explicito > Registry prefix > Original |
| `ResolveNamespace(ns)` | Se prefix: `prefix-ns`, senao: `ns` |
| `ResolveStorageClass(fb)` | Se cloud.storageClass: usa, senao: fallback |
| `ResolveHelmRepo(url)` | Se helm.repoBaseURL: substitui, senao: original |
| `ResolveChartVersion(c,v)` | Se helm.versions[c]: usa, senao: fallback |
| `ResolveTLSIssuer(fb)` | Se tls.issuer: usa, senao: fallback |
| `ResourceProfile()` | small/medium/large → CPU/Memory values |

Todas as funcoes fazem nil-check — sem overrides, retornam o valor original (backward-compat total).

---

## 🧠 Arquitetura de IA (pkg/ai/)

O sistema de IA do Yby usa uma **cadeia de decorators** (pattern Middleware) que envolve cada provider com camadas de funcionalidade:

```
Raw Provider (Ollama/OpenAI/Gemini)
  → CachedEmbeddingProvider (cache LRU de embeddings)
    → TokenAwareProvider (validação de context window)
      → CostTrackingProvider (logging de uso e custo)
        → RateLimitProvider (token bucket + circuit breaker)
          → RetryProvider (retry com backoff exponencial)
```

### Funcionalidades por Camada

| Camada | Responsabilidade | Configuração |
|--------|-----------------|--------------|
| **Cache** | LRU com 1000 entries e TTL 1h para embeddings. Evita chamadas redundantes. | Automático |
| **Token Aware** | Valida se o prompt cabe no context window (~4 chars/token). Rejeita se > 90%. | `knownModels` em tokencount.go |
| **Cost Tracking** | Extrai `usage` das respostas OpenAI/Gemini. Loga via `slog.Info("ai.usage")`. | Automático |
| **Rate Limit** | Token bucket + circuit breaker (abre após 5 erros 5xx, cooldown 30s). Respeita `Retry-After`. | `ai.rate_limit.requests_per_second` |
| **Retry** | Backoff exponencial para erros 429/502/503. | `retry.DefaultOptions()` |

### Vector Store
O `VectorStore` (ChromemDB) suporta: `AddDocuments`, `Search`, `DeleteDocuments`, `DeleteByMetadata`, `Count`. O Synapstor usa `DeleteByMetadata` para limpeza automática durante reindexação.

### Ollama Batch Embeddings
Usa `/api/embed` (batch nativo, Ollama v0.5+) com batches de 50 textos. Fallback automático para `/api/embeddings` (sequencial) em versões antigas.

---

## 📊 Telemetria e Observabilidade

O Yby coleta métricas de execução (nome, duração, sucesso/falha, timestamp) para cada comando. Os dados são:
1.  Logados via `slog.Debug` para diagnóstico em tempo real.
2.  Persistidos em `~/.yby/telemetry.jsonl` com rotação automática (5MB, 1 backup).
3.  Exportáveis via `yby telemetry export`.

A coleta respeita `telemetry.enabled` em `~/.yby/config.yaml` (ou `YBY_TELEMETRY_ENABLED=false`).

---

## 🛡️ Segurança (Hardened by Default)

### 1. Segredos em RAM (RAM-Only Secrets)
Segredos são montados em `/run/secrets` (tmpfs), nunca tocando o disco e inacessíveis via `docker inspect`.

### 2. Isolamento de Rede
*   **Deny Ingress Padrão** no namespace `infra`.
*   Apenas pods autorizados podem falar com bancos de dados.

### 3. GitOps & Imutabilidade
O ArgoCD reverte automaticamente alterações manuais (Self-Heal). O Git é a única fonte de verdade.
