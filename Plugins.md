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

### 🗺️ Atlas (Scanner de Topologia) — v1.0.0
O **Atlas** e o scanner de topologia de infraestrutura do Yby. Analisa qualquer projeto e gera diagramas Mermaid da infraestrutura configurada.

*   **Comando**: `yby atlas diagram` (gera `.yby/atlas-diagram.mmd`)
*   **Analyzers de infraestrutura**: Detecta e parseia automaticamente:
    *   **Helm**: `Chart.yaml`, dependencias, templates com recursos K8s
    *   **K8s Manifests**: qualquer YAML com `apiVersion`/`kind` (multi-documento)
    *   **Docker Compose**: `docker-compose.yml` (services, networks, depends_on)
    *   **Kustomize**: `kustomization.yaml` (resources, bases, components)
    *   **Terraform**: `*.tf` (resources, modules, data sources)
*   **Niveis de detalhe**:
    *   `yby atlas diagram` — overview (max 25 nos, so topologia principal)
    *   `yby atlas diagram --detail full` — todos os recursos descobertos
*   **Refinamento com IA**: o diagrama programatico e enviado ao LLM para reorganizacao, nomes legiveis e agrupamento logico. Desativavel com `--no-ai`.
*   **Filtros inteligentes**: exclui templates Helm nao renderizados (`{{ }}`), secrets SOPS encriptados, nos isolados
*   **Hook `context`**: continua fornecendo Blueprint de componentes para outros plugins (backward compat)

### 🤖 Bard (Assistente IA) — v1.0.0
O **Bard** e o assistente IA interativo do Yby com tool calling, TUI rica e integracao cross-plugin.

*   **Comando**: `yby bard` (TUI) ou `echo "pergunta" | yby bard` (batch)
*   **Tool Calling**: sistema de tools executaveis pela IA:
    *   `kubectl get/logs/events/describe` — consultas read-only ao cluster
    *   `sentinel scan/investigate` — invoca Sentinel como subprocesso
    *   `atlas blueprint` — consulta topologia via Atlas
*   **Guardrails**: validacao de operacoes perigosas (delete namespace, drain, scale=0) antes de executar
*   **TUI Bubbletea**: viewport com markdown rendering (Glamour), input multiline, status bar (namespace, cluster). Modo legado via `YBY_BARD_LEGACY_UI=1`
*   **Context Awareness**: auto-injeta namespace atual, pods e eventos recentes no system prompt
*   **Sessoes**: historico por sessao, `/sessions` lista, `/session <id>` carrega
*   **Modo Batch**: non-TTY automatico, uma pergunta por linha, output sem styling

#### Configuracao de IA
Ordem de prioridade configuravel via `~/.yby/config.yaml` (`ai.priority`):
1.  Ollama (local) → 2. Claude Code CLI → 3. Gemini CLI → 4. Gemini API → 5. OpenAI API

> **Forcar um provider**: `export YBY_AI_PROVIDER=claude-cli`

### 🛡️ Sentinel (Auditoria K8s) — v1.0.0
O **Sentinel** usa **Polaris** e **OPA** como backends de seguranca reais, com IA para recomendacoes.

*   **Backends de seguranca**:
    *   **Polaris SDK**: pod security, best practices, resource limits, probes, topology — findings agrupados por check
    *   **OPA SDK**: politicas Rego embarcadas para RBAC e network — com allowlists de `system:*` e controllers conhecidos
*   **Scan**: `yby sentinel scan -n <namespace>`
    *   Resumo no terminal + relatorio completo em `~/.yby/reports/`
    *   Deduplicacao: "Deployment/api (+5)" em vez de repetir por workload
*   **Remediacao**: `yby sentinel scan -n default --fix-dry-run`
    *   Gera e aplica patches (strategic-merge) para vulnerabilidades auto-corrigiveis
*   **Investigacao IA inteligente**: `yby sentinel investigate <pod> -n <namespace>`
    *   Verifica saude do pod antes de chamar IA — so aciona quando tem problemas reais
    *   Coleta logs, eventos e metricas → analise com root cause e sugestao de fix
    *   Cache em `~/.yby/sentinel/cache/` (TTL 1h)

### 🧠 Synapstor (Gestao de Conhecimento) — v1.0.0
O **Synapstor** e o plugin de gestao de conhecimento com knowledge graph, quality scoring e export multi-formato.

*   **Comandos principais**:
    *   `capture "texto"` — salva insights rapidos como UKIs
    *   `study "topico"` — engenharia reversa de codigo para documentacao
    *   `search "query" [--top-k N]` — busca semantica com ranking BM25
    *   `index [--full]` — reindexacao incremental ou completa
*   **Novos comandos**:
    *   `graph` — constroi knowledge graph entre UKIs (depends_on, supersedes, relates_to)
    *   `quality` — score 0-100 por UKI (contexto, exemplos, headers, links)
    *   `decay` — detecta UKIs stale (>90 dias sem atividade git)
    *   `tag` — extrai tags automaticamente via IA
    *   `export --format <docusaurus|obsidian|markdown> --output <dir>` — export multi-formato
    *   `sync-atlas` — sincroniza com snapshot do Atlas, gera UKI stubs para novos componentes
*   **Hook `context`**: contribui metadados do indice para outros plugins
*   **Knowledge Graph**: relacoes armazenadas em `.synapstor/.knowledge_graph.json`

### 📊 Viz (Observabilidade TUI) — v1.0.0
Dashboard visual para monitoramento K8s em tempo real via [Bubbletea](https://github.com/charmbracelet/bubbletea).

*   **Comando**: `yby viz`
*   **Dashboard**: Tabs para Pods, Deployments, StatefulSets, Services (`1`-`4` ou `Tab`/`Shift+Tab`)
*   **Real K8s Client**: conexao direta ao cluster via client-go (nao usa kubectl)
*   **Acoes**: delete, scale, restart direto da TUI com confirmacao
*   **Detail View**: YAML viewer para inspecao de recursos
*   **Logs**: visualizacao de logs de pods em tempo real
*   **Search**: busca por nome de recurso com highlight
*   **Filtros**:
    *   `/` — namespace (server-side), `L` — label selector, `S` — status
    *   `Esc` — limpa filtros. Status bar mostra filtros ativos
*   **Scroll**: `j`/`k`, setas, `PgUp`/`PgDn`, `Home`/`End` com indicador de posicao
*   **Reconexao**: backoff exponencial (1s, 2s, 4s) com preservacao do ultimo estado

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
