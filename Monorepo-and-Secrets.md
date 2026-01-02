# Guia: Monorepo e Gerenciamento de Segredos

O Yby CLI foi desenhado para escalar desde projetos simples até monorepos complexos com múltiplos microsserviços. Este guia detalha como estruturar seu repositório e como gerenciar segredos de forma segura (GitOps).

## Estratégia Monorepo

Em um monorepo, você tem múltiplos serviços (ex: `api`, `frontend`, `worker`) no mesmo repositório Git. O Yby suporta nativamente este padrão através da **detecção de contexto** e **nested charts**.

### Estrutura Recomendada

```
meu-monorepo/
├── apps/
│   ├── api/
│   │   ├── Dockerfile
│   │   └── src/
│   └── frontend/
│       ├── Dockerfile
│       └── src/
├── infra/                  # <-- Raiz da Infraestrutura Yby
│   ├── .yby/
│   ├── charts/
│   │   ├── system/
│   │   └── my-app/         # Chart Unificado (Umbrella)
│   ├── config/             # Values por ambiente
│   └── manifests/
└── .github/workflows/      # Pipelines CI/CD
```

### Inicializando em Monorepo

Ao rodar `yby init`, use a flag `--target-dir` para isolar a infraestrutura:

```bash
yby init --target-dir infra
```

O CLI detectará automaticamente a raiz do git (`..`) e configurará os caminhos relativos no ArgoCD para que ele "enxergue" a pasta `infra/` corretamente.

---

## Gerenciamento de Segredos (Sealed Secrets)

O princípio do GitOps proíbe commitar segredos (senhas, tokens) em texto plano no Git. O Yby resolve isso integrando **Bitnami Sealed Secrets**.

As chaves são criptografadas localmente usando a chave pública do cluster, e apenas o controlador dentro do cluster (que possui a chave privada) pode descriptografá-las.

### Workflow de Segredos

1.  **Crie o Secret Kubernetes (Dry Run)**
    Gere o YAML do secret padrão do Kubernetes, mas não aplique:
    ```bash
    kubectl create secret generic meu-banco-senha \
      --from-literal=password=supersecreta \
      --dry-run=client -o yaml > secret-plain.yaml
    ```

2.  **Encripte com `yby secret seal`**
    ```bash
    yby secret seal secret-plain.yaml > infra/charts/my-app/templates/secret-sealed.yaml
    ```
    *Este comando usa o `kubeseal` por baixo dos panos para criptografar o secret usando a chave pública do cluster conectado.*

3.  **Delete o arquivo plano!**
    ```bash
    rm secret-plain.yaml
    ```

4.  **Commite o arquivo selado**
    O arquivo `secret-sealed.yaml` é seguro para commitar. Ele contém apenas dados criptografados.

### Comandos Úteis

*   `yby secret seal <file>`: Criptografa um manifesto de Secret.
*   `yby secret backup`: Faz backup das chaves mestras do Sealed Secrets do cluster (guarde em gerenciador de senhas!).
*   `yby secret restore`: Restaura as chaves mestras em um novo cluster (necessário para Disaster Recovery).

---

## Integração CI/CD (GitHub Actions)

O `yby init` gera (se solicitado) pipelines prontos para monorepos.

### Feature Pipeline (`.github/workflows/feature-pipeline.yaml`)
Valida PRs. Em monorepos, usamos `paths` para disparar apenas se a pasta relevante mudar:
```yaml
on:
  push:
    paths:
      - 'apps/api/**'
      - 'infra/**'
```

### Release Pipeline (`.github/workflows/release-pipeline.yaml`)
Automatiza o versionamento e deploy.
1.  **Semantic Release**: Calcula nova versão baseada nos commits (fix, feat, breaking).
2.  **Build & Push**: Gera imagem Docker.
3.  **Update Values**: Atualiza o arquivo `infra/config/values-prod.yaml` (ou dev) com a nova tag da imagem.
4.  **Git Push**: Commita a mudança de versão no repo de infra.
5.  **ArgoCD Sync**: O ArgoCD detecta a mudança e faz o deploy.

---

**Veja Também:**
*   [CLI Reference: yby secret](yby_secret.md)
*   [Security Architecture](Security-Architecture.md)
