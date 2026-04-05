# 🧩 Plugins Yby: O Guia Completo

Os plugins são a alma da extensibilidade do **Yby CLI**. Eles transformam a ferramenta de um "binário estático" em uma **Plataforma Viva**.

> 💡 **Você não depende da nossa Roadmap.** Precisa de um comando `yby database restore`? Crie um script de 10 linhas, coloque na pasta de plugins e pronto. Você estendeu a CLI.

O YBY CLI introduz um sistema de plugins nativos baseados em binários independentes (**Fat Binary**), permitindo que a CLI seja estendida com novas capacidades sem recompilação do core.

---

## 🛠️ Gerenciando Plugins

O comando raiz para tudo relacionado a plugins é `yby plugin`.

### Instalação

| Método | Comando | Descrição |
| :--- | :--- | :--- |
| **Nativo** | `yby plugin install bard` | Instala plugins oficiais curados (Wishlist). |
| **URL (Genérico)** | `yby plugin install https://...` | Instala de qualquer URL (GitHub Releases, S3). |
| **Local (Sideload)** | `yby plugin install ./bin/plugin` | Para desenvolvimento e testes locais. |

### Outros Comandos
*   `yby plugin list`: Lista plugins instalados e versões.
*   `yby plugin remove <nome>`: Desinstala um plugin.
*   `yby plugin update <nome>`: Atualiza um plugin nativo.

**Onde os Plugins Vivem?**
1.  **Global:** `~/.yby/plugins/` (Padrão).
2.  **Local do Projeto:** `./.yby/plugins/` (Tem precedência. Útil para versionar ferramentas com o projeto).

---

## 🌌 Plugins Oficiais

### 🗺️ Atlas (Context Engine)
O **Atlas** é o cartógrafo do Yby. Ele roda silenciosamente na maioria dos casos, fornecendo o "Blueprint" do projeto para outros plugins.

*   **Funcionalidade**: Lê a estrutura de pastas (`apps/`, `infra/`) e cria um mapa mental do projeto.
*   **Hook Principal**: `context` (Injeta metadados no contexto da IA).
*   **Linguagens Detectadas**: Go, Node.js, Python (`pyproject.toml`, `requirements.txt`), Java (`pom.xml`, `build.gradle`), Rust (`Cargo.toml`), .NET (`*.csproj`, `*.sln`), Docker, Docker Compose (`docker-compose.yml`), Helm, Kustomize.

### 🤖 Bard (AI Assistant)
O **Bard** é a interface humana do Yby, transformando o CLI em um assistente conversacional.

*   **Comando**: `yby bard` (Inicia Chat TUI).
*   **Token Budget**: O Bard calcula automaticamente os tokens do prompt (system prompt + histórico + contexto RAG + pergunta) e trunca o histórico ou contexto quando necessário para respeitar o context window do modelo.
*   **Arquitetura "Brain in the Shell"**:
    1.  **Contexto Local**: Coleta metadados do projeto (via Atlas) e arquivos relevantes.
    2.  **LLM**: Envia o contexto + pergunta para o provedor de IA.
    3.  **Resposta**: Renderiza Markdown rico no terminal.

#### Configuração de IA
O Bard utiliza um sistema de **Auto-Detectação Híbrida**:

1.  **Ollama (Local)**: Prioridade máxima (Privacidade). Se `OLLAMA_HOST` ou `localhost:11434` estiver ativo.
2.  **Google Gemini**: Se `GEMINI_API_KEY` estiver definida.
3.  **OpenAI**: Se `OPENAI_API_KEY` estiver definida.

> **Force um Provedor**: `export YBY_AI_PROVIDER=gemini`

### 🛡️ Sentinel (SRE & Observability)
O **Sentinel** combina observabilidade com análise forense automatizada.

*   **Comando**: `yby sentinel investigate [pod] -n [ns]`
*   **Fluxo de Investigação**:
    1.  **Coleta**: Pega Logs, Events, Describe e Métricas (Top).
    2.  **Analisa**: Envia snapshot para IA identificar padrões de erro (OOMKilled, CrashLoop).
    3.  **Relata**: Sugere comandos de correção (`kubectl scale`, `kubectl rollback`).

### 🧠 Synapstor (Knowledge Base)
O **Synapstor** é o agente de governança ativa.

*   **Arquitetura Producer-Consumer**:
    *   **Producer (Index)**: Varre markdown, quebra em chunks e gera vetores (Embeddings) em `.synapstor/.index`.
    *   **Consumer (Bard)**: Usa o índice para RAG (Retrieval-Augmented Generation).
*   **Comandos**:
    *   `capture "texto"`: Salva insights rápidos como UKIs.
    *   `study "tópico"`: Engenharia reversa de código para documentação.
    *   `search "query" [--top-k N]`: Busca semântica no índice de conhecimento. Retorna os N resultados mais relevantes (padrão: 5) com score e preview.

### 📊 Viz (TUI Dashboard)
Dashboard visual para monitoramento em tempo real. Feito em [Bubbletea](https://github.com/charmbracelet/bubbletea).

*   **Comando**: `yby viz`
*   **Features**:
    *   Tabs para **Deployments**, **Services** e **Nodes** (além de Pods).
    *   Métricas de **CPU e Memória** em tempo real via `metrics-server` (`metrics.k8s.io/v1beta1`).
    *   Conexão via `client-go` com refresh automático.

---

## 🏗️ Guia do Desenvolvedor

A arquitetura de plugins do Yby é **agnóstica à linguagem**. Seu plugin é apenas um binário que fala JSON.

### Protocolo de Comunicação (Stdin/Stdout)

O ciclo de vida é simples:
1. **Yby CLI** executa seu binário.
2. **Yby CLI** envia JSON no `STDIN`.
3. **Seu Plugin** processa e responde JSON no `STDOUT`.

#### 1. O Hook `manifest` (Handshake)
Ocorre na instalação/descoberta. O Yby envia `{"hook": "manifest"}`.
**Sua Resposta:**
```json
{
  "data": {
    "name": "meu-plugin",
    "version": "1.0.0",
    "hooks": ["command", "context"]
  }
}
```

#### 2. O Hook `command` (Execução)
Quando o usuário roda `yby meu-plugin`, você recebe:
```json
{
  "hook": "command",
  "args": ["arg1", "--flag"],
  "context": {
    "PROJECT_PATH": "/home/user/app",
    "DEBUG": "true"
  }
}
```

#### 3. O Hook `context` (Injeção de Dados)
Permite que o plugin enriqueça o contexto da CLI. Usado por plugins como o **Atlas** para injetar variáveis globais.

**Payload de Entrada:**
```json
{
  "hook": "context",
  "context": { "EXISTING_VAR": "foo" }
}
```

**Sua Resposta Esperada:**
```json
{
  "data": {
    "MY_PLUGIN_VAR": "valor-injetado",
    "ANOTHER_VAR": "bar"
  }
}
```
*As variáveis retornadas serão mescladas ao contexto global do Yby.*

### Exemplos de Implementação

<details>
<summary><b>Exemplo em Bash (Simples)</b></summary>

```bash
#!/bin/bash
# Ler todo o STDIN
INPUT=$(cat)
# Usar jq para parsear o hook
HOOK=$(echo "$INPUT" | jq -r '.hook')

if [ "$HOOK" == "manifest" ]; then
    echo '{"data": {"name": "hello-bash", "version": "0.1.0", "hooks": ["command"]}}'
    exit 0
fi

if [ "$HOOK" == "command" ]; then
    echo "👋 Olá do Bash! Recebi: $INPUT"
fi
```
</details>

<details>
<summary><b>Exemplo em Go (Estruturado)</b></summary>

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

// Estruturas do Protocolo
type Request struct {
	Hook string `json:"hook"`
	Args []string `json:"args"`
}

type Manifest struct {
	Name  string   `json:"name"`
	Hooks []string `json:"hooks"`
}

func main() {
    // 1. Decodificar STDIN
	var req Request
	if err := json.NewDecoder(os.Stdin).Decode(&req); err != nil {
		os.Exit(1)
	}

    // 2. Roteamento
	switch req.Hook {
	case "manifest":
		json.NewEncoder(os.Stdout).Encode(map[string]interface{}{
			"data": Manifest{
				Name:  "hello-go",
				Hooks: []string{"command"},
			},
		})
	case "command":
		fmt.Printf("🚀 Hello from Go! Args: %v\n", req.Args)
	}
}
```
</details>

### Boas Práticas
*   **Logs**: Use `STDERR` para logs. Qualquer coisa no `STDOUT` que não for JSON pode quebrar o parser do Yby em hooks de dados.
*   **Interatividade**: Se precisar perguntar algo ao usuário, use `/dev/tty` diretamente para bypassar o pipe do Stdin/Stdout.
