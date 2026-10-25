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
*   Quando a IA responde sem diagrama, o Atlas avisa e fica com o diagrama montado a partir dos arquivos.

![yby atlas diagram](imagens/atlas-diagram.png)

### 🤖 Bard (Assistente IA) — v1.0.0
O **Bard** é um agente de infraestrutura que classifica a intenção da pergunta, roda as ferramentas e usa a IA para interpretar os resultados.

![yby bard: resposta com a ferramenta usada e o comando sugerido](imagens/bard-conversa.png)

*   **Modos de uso**:
    *   `yby bard` — conversa na TUI
    *   `yby bard -p "pergunta"` — responde e sai
    *   `echo "pergunta" | yby bard` — batch por pipe
    *   Fora da TUI só a resposta vai para o stdout; as etapas e os erros vão para o stderr. Sai com 1 em falha e 130 no `ctrl+c`.
*   **Abrir com uma pergunta**: `yby bard --pergunta "…"` abre a TUI com a pergunta escrita no campo, sem enviar. `--voltar <instrumento>` faz o `esc` fechar o Bard e voltar a quem o abriu (é assim que o `b` do Viz abre o Bard). `--context` e `-n/--namespace` trocam o cluster e o namespace da conversa.
*   **Ferramentas integradas** (rodadas pelo próprio Bard):
    *   `sentinel scan/investigate` — scan de segurança e investigação de pods
    *   `kubectl get/logs/events/describe` — consultas só de leitura ao cluster
    *   `atlas blueprint` — topologia da infraestrutura
*   **Enriquecimento Synapstor**: busca semântica nos UKIs do projeto para dar contexto a cada pergunta
*   **Capacidades do provider**: se o provider tem ferramentas próprias (ex.: Claude Code com MCP), o Bard aproveita
*   **Ferramentas externas**: registre ferramentas próprias em YAML em `~/.yby/tools/` ou `.yby/tools/`

#### Teclas da TUI

| Tecla | Ação |
| :--- | :--- |
| `↵` | envia; no campo vazio, abre a saída da última ferramenta |
| `ctrl+j` ou `alt+enter` | nova linha |
| `↑` no campo vazio | edita a última pergunta |
| `pgup` / `pgdn` e o mouse | rolam a conversa |
| `ctrl+y` | copia o último comando sugerido (ou a saída aberta) |
| `esc` | interrompe a resposta; com `--voltar`, volta a quem abriu o Bard |
| `ctrl+c` | sai |

#### Comandos `/`

Digite `/` para abrir a lista filtrável:

![comandos / do Bard](imagens/bard-comandos.png)

| Comando | O que faz |
| :--- | :--- |
| `/sessões [id]` | lista as sessões e retoma uma |
| `/limpar` | começa uma sessão nova (o histórico fica guardado) |
| `/contexto` | mostra o que o Bard sabe: cluster, namespace, notas |
| `/ferramentas` | lista as ferramentas disponíveis |
| `/modelo` | lista os providers e os modelos de cada um |
| `/modelo <provider>` | troca o provider da sessão (ex.: `/modelo ollama`) |
| `/modelo <provider>/<modelo>` | troca provider e modelo (ex.: `/modelo claude-cli/opus`) |
| `/modelo <modelo>` | troca o modelo (ex.: `/modelo llama3.2`) |
| `/copiar` | copia a última resposta |
| `/exportar [arquivo]` | salva a conversa em Markdown no projeto |
| `/ajuda` | mostra as teclas e os comandos |

A troca de `/modelo` vale só para a sessão e aparece no cabeçalho. Os apelidos antigos (`/clear`, `/session`, `/sessions`, `/help`) valem digitados por inteiro.

#### Configuracao de IA
Ordem de prioridade configuravel via `~/.yby/config.yaml` (`ai.priority`):
1.  Ollama (local) → 2. Claude Code CLI → 3. Gemini CLI → 4. Gemini API → 5. OpenAI API → 6. Bedrock

> **Bedrock**: O Bard funciona com Amazon Bedrock se configurado como provider (`ai.provider: bedrock`). Usa Converse API com streaming.

### 🛡️ Sentinel (Auditoria K8s) — v1.0.0
O **Sentinel** usa **Polaris** e **OPA** como backends de segurança, com IA para as recomendações.

![yby sentinel scan](imagens/sentinel-scan.png)

*   **Backends de segurança**:
    *   **Polaris SDK**: pod security, boas práticas, limites de recursos, probes, topologia; achados agrupados por check
    *   **OPA SDK**: políticas Rego embarcadas para RBAC e rede, com allowlists de `system:*` e controllers conhecidos
*   **Scan**: `yby sentinel scan -n <namespace>`
    *   Achados só do namespace pedido, em colunas e em ordem fixa, com um resumo das recomendações da IA
    *   Relatório completo em `~/.yby/reports/`
    *   Deduplicação: "Deployment/api (+5)" em vez de repetir por workload
    *   Cluster fora do ar: erro `ERR_CLUSTER_OFFLINE` e código 1. Namespace que não existe: erro de validação, sem relatório. Com o scan feito, o código é 0 mesmo com achados críticos.
*   **Remediação**: `yby sentinel scan -n default --fix-dry-run` mostra os patches (strategic-merge); `--fix` aplica
*   **Investigação com IA**: `yby sentinel investigate <pod> -n <namespace>`
    *   Confere a saúde do pod antes de chamar a IA; pod saudável não gasta IA
    *   Coleta logs, eventos e métricas e devolve diagnóstico, confiança, sugestão e o comando sugerido
    *   Cache em `~/.yby/sentinel/cache/` (TTL 1 h)

![yby sentinel investigate](imagens/sentinel-investigate.png)

### 🧠 Synapstor (Gestao de Conhecimento) — v1.0.0
O **Synapstor** e o plugin de gestao de conhecimento com busca semantica, quality scoring e export multi-formato.

*   **Comandos**:
    *   `capture "texto"` — captura e estrutura conhecimento via IA
    *   `study "topico"` — analisa codigo e gera documentacao tecnica via IA
    *   `search "query" [--top-k N]` — busca semantica nos UKIs via embeddings
    *   `index [--full]` — indexa UKIs com embeddings (incremental, modelo configuravel por provider)
    *   `quality` — avalia qualidade dos UKIs (score 0-100)
    *   `decay` — detecta UKIs desatualizados (>90 dias sem atividade git)
    *   `export --format <docusaurus|obsidian|markdown> --output <dir>` — export multi-formato
*   **Embeddings**: prioriza Ollama local (modelo configuravel via `ai.embedding.ollama`), fallback pra embedding local (all-MiniLM-L6-v2). Suporta Titan Embeddings via Bedrock se configurado como provider
*   **Hook `context`**: contribui metadados do indice para outros plugins

![yby synapstor search](imagens/synapstor-search.png)

### 📊 Viz (Observabilidade TUI) — v1.0.0
Painel do cluster ao vivo, direto pelo client-go (sem kubectl).

![yby viz: pods com o detalhe ao lado](imagens/viz-pods.png)

*   **Comando**: `yby viz`. Começa no contexto e no namespace do kubeconfig (sem namespace no contexto, todos).
*   **9 abas**: Pods, Deployments, StatefulSets, Services, Nodes, Jobs, Ingresses, ConfigMaps e Eventos, com a contagem ao vivo pelo watch do cluster. Tipo que o RBAC não deixa listar fica sem número.
*   **Lista**: problemas primeiro (pods, deployments, statefulsets, nós, jobs), por nome (services, ingresses, configmaps), eventos dos mais recentes. A linha de estado mostra o problema mais grave.
*   **Detalhe**: ao lado a partir de 120 colunas e por cima abaixo disso. Quadros de logs, YAML e eventos.

![quadro de logs do Viz](imagens/viz-logs.png)

*   **Ações** (`x`): reiniciar e escalar deployments e statefulsets, excluir com confirmação pelo nome, copiar o nome e perguntar ao Bard.

![menu de ações do Viz](imagens/viz-acoes.png)

#### Teclas

| Tecla | Ação |
| :--- | :--- |
| `↑` `↓` (ou `j` `k`) | mover |
| `↵` | abrir o detalhe |
| `1`–`9`, `⇥` / `⇧⇥` | trocar de aba |
| `/` | buscar por nome, enquanto digita |
| `n` | trocar o namespace (vazio: todos) |
| `f` | filtrar por status (só pods) ou por label (texto com `=`, `!`, `,` ou parênteses) |
| `l` / `y` / `e` | logs (pods), YAML e eventos do recurso |
| `x` | menu de ações |
| `b` | abre o Bard com uma pergunta sobre o recurso; o `esc` do Bard volta ao Viz |
| `r` | recarregar |
| `?` | ajuda |
| `esc` | fecha a camada de cima; sem camada, limpa os filtros |
| `q` | sai (só da lista) |
| `ctrl+c` | sai de qualquer lugar |

Só o namespace vai ao servidor; label, status e busca filtram na TUI. O mouse rola e seleciona linha e aba. As teclas antigas (`d`, `s`, `L`, `S`) avisam onde a ação foi parar; a tabela de mudanças está no [CHANGELOG](https://github.com/casheiro/yby-cli/blob/main/CHANGELOG.md).

*   **Teclado ABNT2 no Windows**: `/` e `?` digitados com AltGr funcionam.
*   **Janela pequena**: abaixo de 60×16 o Viz pede "aumente a janela" e cancela menus, confirmações e campos abertos.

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
