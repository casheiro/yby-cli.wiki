## yby init

Inicializa um novo projeto Yby (Scaffold)

### Synopsis

Gera a estrutura inicial do projeto (Charts, Manifests, Workflows) baseada em padrões.
Suporta execução interativa (Wizard) ou Headless (Flags).

```
yby init [flags]
```

### Examples

```
  # Modo Interativo (Wizard)
  yby init

  # Modo Headless (CI/CD ou Scripts)
  yby init --project-name meu-app --git-repo https://github.com/org/repo.git --topology standard --workflow gitflow --target-dir infra

  # AI-Native Initialization
  yby init --description "A secure payment gateway for crypto assets"
```

### Options

```
      --ai-provider string     Force specific AI provider (ollama, gemini, openai)
      --description string     Natural language description of the project (Enable AI generation)
      --domain string          Cluster base domain (default "yby.local")
      --email string           Admin email (default "admin@yby.local")
      --enable-keda            Enable KEDA module
      --enable-kepler          Enable Kepler module
      --enable-minio           Enable MinIO module
      --env string             Initial environment name (default "dev")
      --git-branch string      Main git branch (default "main")
      --git-repo string        Git Repository URL
  -h, --help                   help for init
      --include-ci             Enable CI/CD generation (default true)
      --include-devcontainer   Generate .devcontainer configuration
      --non-interactive        Modo Não-Interativo: Falha se argumentos obrigatórios estiverem faltando (Ideal para VPS/CI)
      --offline                Modo Offline: Pula verificações de Git remoto e usa defaults locais
      --project-name string    Project Name/Slug (Override default derivation)
  -t, --target-dir string      Target directory for project initialization
      --topology string        Topology strategy: single, standard, complete
      --workflow string        Workflow pattern: essential, gitflow, trunkbased
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](yby.md)	 - Yby - Zero-Touch Kubernetes Automation

