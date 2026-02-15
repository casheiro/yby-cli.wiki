# Conceitos Core

O **Yby** não é apenas um script de automação; é uma plataforma de engenharia Iac (Infrastructure as Code).

## 1. Engine de Blueprints & Contextos

Ao rodar `yby init`, a ferramenta usa uma **Engine Dinâmica** que:
1.  **Resolve o Contexto**: Analisa flags e ambiente.
2.  **Calcula Variáveis**: Nomes de projeto, domínios, slugs.
3.  **Gera Arquivos**: Cria pipelines CI/CD e manifestos Kubernetes sob medida.

### Engine de Discovery (Zero-Touch)
O Yby utiliza o **Argo CD ApplicationSet** para varrer sua organização no GitHub/GitLab.
*   **Filtro**: Ele busca apenas repositórios com o tópico (tag) `yby-cluster` (configurável).
*   **Benefício**: Basta criar um repo novo, adicionar a tag, e o cluster faz o deploy automaticamente. Nenhuma configuração extra necessária.

### Manifesto `.yby/environments.yaml`
O cérebro do projeto, mapeando nomes lógicos (`local`, `prod`) para configurações concretas.

```yaml
context: local
environments:
  local: { type: "local", values: "config/values-local.yaml" }
  prod:  { type: "remote", values: "config/values-prod.yaml" }
```

---

## 2. Estrutura de Diretórios (`infra/`)

O `yby init` gera uma estrutura "Infra-as-Code First":

```
infra/
├── .yby/                     # Estado Local e Blueprint
├── charts/                   # Helm Charts Locais
│   └── system/               # Chart "Umbrella" de Sistema (CRDs, Controladores)
├── config/                   # Values por Ambiente (Umbrella Pattern)
│   ├── cluster-values.yaml   # Config Global
│   ├── values-local.yaml     # Config Dev (k3d)
│   └── values-prod.yaml      # Config Prod
├── manifests/                # GitOps Root (Argo CD App of Apps)
└── templates/                # Templates Argo Workflows
```

---

## 3. Monorepo & Segredos

### Estratégia Monorepo
O Yby suporta nativamente monorepos (múltiplos serviços no mesmo repo).
Para isso, isole a infraestrutura na pasta `infra/`:

```bash
yby init --target-dir infra
```
O CLI configura o ArgoCD para ler os caminhos relativos corretamente.

### Segredos (Sealed Secrets)
O princípio GitOps exige que **nada em texto plano** vá para o Git. Usamos **Bitnami Sealed Secrets**.

**Workflow:**
1.  Crie o Secret Kubernetes normal (`kubectl create secret ... --dry-run=client -o yaml`).
2.  Encripte: `yby secret seal secret.yaml > infra/sealed-secret.yaml`.
3.  Apague o arquivo original e commite o selado.

A chave privada fica apenas dentro do cluster e **não sai de lá**.

---

## 4. Ciclo de Vida (`yby up` vs `yby destroy`)

O Yby introduz uma abordagem declarativa para o ciclo de vida do ambiente:

### `yby up` (Single Entrypoint)
Comando idempotente que "traz o ambiente à vida", com comportamento adaptativo:
- **Contexto Local**:
    - Cria/Inicia cluster k3d.
    - Configura espelho Git interno.
    - Abre túneis de rede (Port-Forward).
    - Inicia loop de sincronização de arquivos.
- **Contexto Remoto**:
    - Verifica credenciais e acesso ao cluster.
    - Garante que a stack de GitOps (ArgoCD) está saudável.
    - Não faz sync de arquivos (usa Git push puro).

### `yby destroy`
Comando seguro para desmontar o ambiente **local**.
- Remove o cluster k3d e volumes Docker.
- Limpa arquivos de cache locais (`.yby/`).
- **Segurança**: Recusa-se a rodar em contextos remotos (prod/staging).

---

## 5. Padronização de Workloads (`yby chart create`)

Para evitar o "copia-e-cola" de YAMLs, o Yby oferece um gerador de scaffolds que segue as *Golden Paths* da organização.

Ao rodar `yby chart create meu-app`, ele gera os manifestos padrão do Kubernetes em `charts/meu-app`:
1.  **Deployment**: Com Liveness/Readiness probes configurados.
2.  **Service & Ingress**: Exposição segura padrão.
3.  **HPA**: Autoscaling horizontal pré-configurado.
4.  **ServiceAccount**: Com workload identity se necessário.

Isso garante que todo novo serviço nasça "Production Ready" por padrão.
