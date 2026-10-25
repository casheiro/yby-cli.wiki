# Manual de Operações (Day 2)

Este guia cobre a administração contínua, deployment de aplicações e resolução de problemas no cluster Yby.

---

## 1. Acesso e Monitoramento

### Acessando Painéis (Seguro)
O comando `yby access` abre túneis seguros para todos os serviços internos.

```bash
yby access
```
*   **Argo CD**: Gestão de GitOps.
*   **Grafana**: Métricas e dashboards.

### Acesso via CLI
Para alternar o contexto do `kubectl` para seu cluster de produção:

```bash
yby context use prod
```

---

## 2. Fluxo de GitOps

**Regra de Ouro**: Nunca edite recursos manualmente (`kubectl edit`). Toda mudança deve vir do Git.

### Atualizar Infraestrutura
1.  Edite `config/cluster-values.yaml`.
2.  Commit e Push.
3.  O Argo CD sincronizará automaticamente.

### Publicar Nova Aplicação
O Yby usa **Zero-Touch Discovery**. Para criar um novo app:
1.  Crie um novo chart autogerenciado:
    ```bash
    yby chart create nome-do-app
    ```
2.  Commite e envie para o repositório (Git Push).
3.  Adicione o tópico `yby-cluster` (ou o tópico configurado no `values.yaml`) nas configurações do repositório GitHub.
    *   *Nota*: Sem essa tag, o Argo CD ignorará o repositório como medida de segurança.
4.  O Argo CD detectará o app e fará o deploy automaticamente.

---

## 3. Gestão de Segredos & Disaster Recovery (DR)

O Yby suporta três estratégias de segredos. As práticas de DR dependem da estratégia escolhida.

### 3.1 Sealed Secrets (DR)

Se você usar `sealed-secrets`, a chave privada vive dentro do cluster. **Se perder as chaves mestras, perde todos os segredos.**

**Backup das Chaves Mestras (Critical):**
```bash
yby secrets backup master-key-backup.yaml
```
> Armazene este arquivo OFFLINE (Pen Drive, Cofre, 1Password). Nunca commite no Git.

**Restaurando um Cluster:**
1.  Provisione um novo cluster (`yby bootstrap vps`).
2.  **ANTES** de instalar qualquer app, restaure a chave mestra:
    ```bash
    yby secrets restore master-key-backup.yaml
    ```
3.  Reinicie o controlador:
    ```bash
    kubectl delete pod -n yby-system -l app.kubernetes.io/name=sealed-secrets
    ```

**Rotação de Chaves:**
O controlador cria nova chave a cada 30 dias. Faça backup após cada rotação.

### 3.2 SOPS + age

Se você usar `sops`, as chaves `age` ficam no seu ambiente local. O DR depende de manter backup seguro do arquivo de chave age (geralmente em `~/.config/sops/age/keys.txt`).

Para gerar novas chaves age: `yby secrets generate-age-key`.

### 3.3 External Secrets Operator (ESO)

Se usar `external-secrets`, os segredos ficam em provedores externos (Vault, AWS, GCP, Azure). O DR é responsabilidade do provedor. Garanta que as credenciais de acesso ao provedor estejam seguras e documentadas.

---

## 4. Webhooks e CI/CD Instantâneo

Por padrão, o Argo CD verifica mudanças a cada 3 minutos. Para deploys instantâneos, configure o Webhook:

1. Gere o segredo: `yby secret webhook`.
2. Adicione no GitHub (Webhooks, Push Event) apontando para o Ingress do ArgoCD.

---

## 5. Atualização do CLI

### Self-Update (`yby upgrade`)
O CLI pode se atualizar automaticamente via GitHub Releases:

```bash
# Verificar se há atualização disponível
yby upgrade --check

# Atualizar para a versão mais recente
yby upgrade

# Atualizar para uma versão específica
yby upgrade --version v0.6.0
```

O processo de upgrade:
1.  Verifica a versão mais recente no GitHub.
2.  Baixa o asset correto para seu OS/arquitetura.
3.  Verifica checksum SHA256 contra `checksums.txt`.
4.  Substitui o binário com rollback automático em caso de falha.

Use `--force` para reinstalar mesmo se já estiver na versão mais recente.

---

## 6. Telemetria

O Yby coleta métricas de execução (duração, sucesso/falha) para diagnóstico de performance. Os dados são persistidos em `~/.yby/telemetry.jsonl` com rotação automática (5MB).

```bash
# Exportar dados de telemetria
yby telemetry export

# Desabilitar telemetria
# Em ~/.yby/config.yaml:
# telemetry:
#   enabled: false
```

A telemetria pode ser desabilitada via config (`telemetry.enabled: false`) ou variável de ambiente (`YBY_TELEMETRY_ENABLED=false`).

---

## 7. Operando em Clusters Cloud (EKS/AKS/GKE) · beta

> **Beta:** os comandos `yby cloud` foram testados com os CLIs `aws`, `az` e `gcloud` e conferidos contra a documentação oficial, mas ainda não contra clusters reais. Login, tokens e kubeconfig podem falhar de jeitos que os testes não pegaram; relate nas [issues](https://github.com/casheiro/yby-cli/issues). O que falta para sair do beta está no [ROADMAP](https://github.com/casheiro/yby-cli/blob/main/ROADMAP.md).

O Yby suporta clusters K8s gerenciados em clouds públicas (AWS EKS, Azure AKS, GCP GKE) através dos comandos `yby cloud`.

### Conectando a um Cluster Cloud

```bash
# Conectar a um cluster EKS
yby cloud connect --provider aws --cluster meu-cluster --region sa-east-1

# Conectar a um cluster AKS (o grupo de recursos vem da listagem do az)
yby cloud connect --provider azure --cluster meu-cluster --region brazilsouth

# Conectar a um cluster GKE (zona ou região; o projeto é o do gcloud config)
yby cloud connect --provider gcp --cluster meu-cluster --region us-central1-a

# Sem flags, o connect detecta os CLIs, lista os clusters e guia a escolha
yby cloud connect
```

### Token Refresh Automático

O Yby usa `AutoRefreshTransport` para renovar tokens de autenticação automaticamente durante operações longas (deploy, monitoring, bootstrap). Isso evita falhas de `401 Unauthorized` em operações que excedem o TTL do token cloud.

### Verificando Credenciais

Antes de operações críticas, verifique o estado das credenciais:

```bash
# Status das credenciais e conectividade
yby cloud status

# Forçar refresh manual do token
yby cloud refresh

# Listar clusters configurados
yby cloud list
```

### Workflow Típico

```bash
# 1. Conectar ao cluster
yby cloud connect --provider aws --cluster prod --region sa-east-1

# 2. Verificar credenciais
yby cloud status

# 3. Operar normalmente (token refresh automático)
yby bootstrap
yby sentinel scan -n default
yby viz
```

> **Nota:** O build padrão (`yby`) não inclui SDKs cloud. Para suporte nativo a AWS/Azure/GCP, use o build variant `yby-cloud`.

### Auditoria de Operações Cloud

O Yby registra automaticamente todas as operações de autenticação cloud (connect, refresh, token renewal) em `~/.yby/audit.log` (formato JSONL com rotação em 10MB).

```bash
# Consultar log de auditoria
yby cloud audit

# Filtrar por período e provider
yby cloud audit --since 24h --provider aws

# Exportar para compliance/SIEM
yby cloud audit --since 30d --export json > audit-export.json
yby cloud audit --since 30d --export csv > audit-export.csv
```

Cada entrada registra: provider, método de auth, cluster, identidade, timestamp e resultado da operação.

### Dashboard Multi-Cluster

O comando `yby cloud dashboard` abre o painel dos clusters dos CLIs instalados, com a validade de cada token:

```bash
yby cloud dashboard
```

![yby cloud dashboard](imagens/cloud-painel.png)

- Resumo no topo (prontos, tokens perto de vencer, vencidos, clusters parados) e releitura periódica.
- Detalhe do cluster com a identidade (conta, papel, método) e a auditoria recente.
- Leitura parcial (um CLI que não respondeu) avisa na tela e mantém os dados da última leitura, com o horário.

| Tecla | Ação |
| :--- | :--- |
| `↑` `↓` (ou `j` `k`) | mover |
| `↵` | abrir o cluster no Viz; abaixo de 120 colunas, abre o detalhe |
| `t` | renovar o token do cluster |
| `r` | recarregar |
| `/` | buscar pelo nome do cluster |
| `?` | ajuda |
| `esc` | fecha a camada de cima ou limpa a busca |
| `q` | sai do nível de cima |
| `ctrl+c` | sai de qualquer lugar |

---

## 8. Troubleshooting (SRE Guide)

### Healthcheck
Antes de abrir uma issue, sempre rode `yby doctor`.

O doctor verifica:
- **Ferramentas obrigatórias**: kubectl, helm, argocd, git, direnv, docker
- **Ferramentas opcionais** (por estratégia de secrets): kubeseal, sops, age
- **Conexão ao cluster** e **CRDs** instalados (Prometheus, Cert-Manager, KEDA)

### Matriz de Solução de Problemas

| Sintoma | Causa Provável | Solução |
| :--- | :--- | :--- |
| **ArgoCD Travado / App Unhealthy** | Rede ou OOM | `yby up --restart` ou `kubectl rollout restart deploy argocd-server -n argocd` |
| **TLS Handshake Timeout** | Falta de RAM (Cluster) | Aumente VM para 4GB+. Verifique `kubectl top nodes`. |
| **Permission Denied (Docker)** | Usuário fora do grupo | `sudo usermod -aG docker $USER` |
| **SealedSecret Error (Key)** | Chave errada ou cluster novo | Restaure o backup da chave mestra (`yby secrets restore`). |
| **"Type mismatch" (Helm)** | Dependência desatualizada | `helm dependency update infra/charts/bootstrap` |

### Apagando tudo (Nuke)
Se precisar começar do zero localmente:
```bash
yby destroy --all
```
Isso remove cluster, volumes e caches locais.
