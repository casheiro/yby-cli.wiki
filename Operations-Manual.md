# Manual de Operações (Day 2)

Este guia cobre a administração contínua, deployment de aplicações e resolução de problemas no cluster Yby.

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
# O yby bootstrap vps já configura isso, mas se precisar:
export KUBECONFIG=~/.kube/config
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
1.  Crie um repositório no GitHub.
2.  Adicione a pasta `infra/` com seus manifestos (Deployment, Service, Ingress).
3.  Adicione o tópico `yby-app` nas configurações do repositório (ícone de engrenagem ao lado de "About").
4.  O Argo CD detectará o app e fará o deploy.

---

## 3. Receitas de Manifestos

Ao criar seu app na pasta `infra/`, siga estes padrões.

### Exemplo Base (Genérico)
```yaml
# infra/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: meu-app, namespace: apps }
spec:
  replicas: 2
  selector: { matchLabels: { app: meu-app } }
  template:
    metadata: { labels: { app: meu-app } }
    spec:
      containers:
      - name: main
        image: ghcr.io/seu-user/meu-app:latest
        ports: [{ containerPort: 8080 }]
        readinessProbe: { httpGet: { path: /health, port: 8080 } }
        resources:
          limits: { memory: "256Mi", cpu: "500m" }
          requests: { memory: "128Mi", cpu: "100m" }
---
# infra/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: 
  name: meu-app
  namespace: apps
  annotations:
    traefik.ingress.kubernetes.io/router.tls: "true"
    traefik.ingress.kubernetes.io/router.tls.certresolver: letsencrypt
spec:
  ingressClassName: traefik
  rules:
  - host: app.seudominio.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend: { service: { name: meu-app-svc, port: { number: 80 } } }
```

---

## 4. Webhooks e CI/CD Instantâneo

Por padrão, o Argo CD verifica mudanças a cada 3 minutos. Para deploys instantâneos (Push-to-Deploy), configure o Webhook usando o comando:

 ```bash
 yby secret webhook
 ```

Use o segredo retornado para configurar o Webhook no GitHub (Eventos de Push) apontando para o Ingress do ArgoCD.

---

## 5. Troubleshooting Comum

*   **Argo CD Travado**: `kubectl -n argocd rollout restart deployment argocd-application-controller`
*   **Certificado não renova**: Verifique logs do Cert-Manager: `kubectl logs -n cert-manager -l app=cert-manager`
*   **App não aparece**: Verifique se o repo tem o tópico `yby-app` e se o token do GitHub no cluster é válido.
