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

Esta é a parte mais crítica da operação. Se você perder o cluster, o Git reconstrói as apps. **Se você perder as chaves mestras do Sealed Secrets, você perde todos os seus segredos para sempre.**

### Backup das Chaves Mestras (Critical)
Assim que provisionar um cluster de produção, faça backup imeadiato das chaves privadas:

```bash
yby secret backup > master-key-backup.yaml
```
> ⚠️ **Armazene este arquivo OFFLINE** (Pen Drive, Cofre, 1Password). Nunca commite no Git.

### Restaurando um Cluster (Disaster Recovery)
Se o cluster de produção for destruído:

1.  Provisione um novo cluster (`yby bootstrap vps`).
2.  **ANTES** de instalar qualquer app, restaure a chave mestra:
    ```bash
    yby secret restore master-key-backup.yaml
    ```
3.  Reinicie o controlador Sealed Secrets:
    ```bash
    kubectl delete pod -n yby-system -l app.kubernetes.io/name=sealed-secrets
    ```
4.  Agora o Argo CD pode descriptografar seus segredos do Git novamente.

### Rotação de Chaves
Por segurança, recomenda-se rotacionar as chaves mestras anualmente:
1.  O controlador cria uma nova chave automaticamente a cada 30 dias (padrão).
2.  Para forçar: `kubectl delete secret -n yby-system -l sealedsecrets.bitnami.com/sealed-secrets-key --keep-active`.
3.  Faça um novo backup!

---

## 4. Webhooks e CI/CD Instantâneo

Por padrão, o Argo CD verifica mudanças a cada 3 minutos. Para deploys instantâneos, configure o Webhook:

1. Gere o segredo: `yby secret webhook`.
2. Adicione no GitHub (Webhooks, Push Event) apontando para o Ingress do ArgoCD.

---

## 5. Troubleshooting (SRE Guide)

### 🩺 Healthcheck
Antes de abrir uma issue, sempre rode `yby doctor`.

### Matriz de Solução de Problemas

| Sintoma | Causa Provável | Solução |
| :--- | :--- | :--- |
| **ArgoCD Travado / App Unhealthy** | Rede ou OOM | `yby up --restart` ou `kubectl rollout restart deploy argocd-server -n argocd` |
| **TLS Handshake Timeout** | Falta de RAM (Cluster) | Aumente VM para 4GB+. Verifique `kubectl top nodes`. |
| **Permission Denied (Docker)** | Usuário fora do grupo | `sudo usermod -aG docker $USER` |
| **SealedSecret Error (Key)** | Chave errada ou cluster novo | Restaure o backup da chave mestra (`yby secret restore`). |
| **"Type mismatch" (Helm)** | Dependência desatualizada | `helm dependency update infra/charts/bootstrap` |

### Apagando tudo (Nuke)
Se precisar começar do zero localmente:
```bash
yby destroy --all
```
Isso remove cluster, volumes e caches locais.
