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
      --ai-provider string     Forçar provedor de IA específico (ollama, gemini, openai)
      --description string     Descrição em linguagem natural do projeto (Habilita geração por IA)
      --domain string          Domínio base do cluster (default "yby.local")
      --email string           Email do admin (default "admin@yby.local")
      --enable-keda            Habilitar módulo KEDA
      --enable-kepler          Habilitar módulo Kepler
      --enable-minio           Habilitar módulo MinIO
      --env string             Nome do ambiente inicial (default "dev")
      --git-branch string      Branch principal do git (default "main")
      --git-repo string        URL do Repositório Git
  -h, --help                   help for init
      --include-ci             Habilitar geração de CI/CD (default true)
      --include-devcontainer   Gerar configuração .devcontainer
      --non-interactive        Modo Não-Interativo: Falha se argumentos obrigatórios estiverem faltando (Ideal para VPS/CI)
      --offline                Modo Offline: Pula verificações de Git remoto e usa defaults locais
      --project-name string    Nome do Projeto/Slug (Sobrescreve derivação padrão)
  -t, --target-dir string      Diretório alvo para inicialização do projeto
      --topology string        Estratégia de Topologia: single, standard, complete
      --workflow string        Padrão de Workflow: essential, gitflow, trunkbased
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby](yby.md)	 - Yby - Zero-Touch Kubernetes Automation

