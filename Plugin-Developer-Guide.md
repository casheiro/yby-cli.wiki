# 🛠️ Guia do Desenvolvedor de Plugins Yby

Bem-vindo ao guia definitivo para estender o Yby CLI. Aqui você aprenderá como construir plugins poderosos que se integram nativamente à experiência do CLI.

## 🏗️ Arquitetura "Zero Rebuild"

O Yby CLI utiliza uma arquitetura de **Fat Binary per Plugin** com descoberta dinâmica. Isso significa que:

1.  **Desacoplamento Total:** O core do CLI (`yby`) não precisa ser recompilado para reconhecer novos plugins.
2.  **Agnostico à Linguagem:** Se compila ou executa na máquina do usuário, pode ser um plugin (Go, Rust, Python, Node, Bash...).
3.  **Protocolo Universal:** Toda comunicação acontece via `STDIN` (input do core) e `STDOUT` (output do plugin) usando JSON.

### Tipos de Plugin

Existem dois tipos principais de interação (Hooks):

*   **Command Plugin (`command`)**: Adiciona um subcomando inteiramente novo (ex: `yby forge`, `yby viz`). O plugin assume o controle do terminal.
*   **Context Plugin (`context`)**: Executa silenciosamente em background durante o `yby init` ou `yby generate` para injetar variáveis inteligentes nos templates.

---

## 🔌 Requisitos do Plugin

Para ser reconhecido pelo Yby CLI, seu executável deve satisfazer **apenas um contrato**: Responder ao hook `manifest`.

### O Hook `manifest`

Quando o CLI descobre seu plugin, ele executa: `seu-plugin <<< '{"hook": "manifest"}'`

Seu plugin deve responder no STDOUT:

```json
{
  "data": {
    "name": "yby-plugin-meu-exemplo",
    "description": "Uma breve descrição do que ele faz",
    "version": "1.0.0",
    "hooks": ["command", "context"]
  }
}
```

> **Nota:** O campo `name` no manifesto é o identificador interno, mas o comando invocado pelo usuário será derivado do nome do arquivo ou do manifesto (ex: `yby meu-exemplo`).

---

## 📡 Protocolo de Comunicação

O ciclo de vida de uma execução é simples:

1.  **Yby CLI** inicia seu processo.
2.  **Yby CLI** envia um payload JSON no **STDIN**:
    ```json
    {
      "hook": "command",
      "args": ["--flag", "value"],
      "context": {
        "PROJECT_PATH": "/home/user/project",
        "DEBUG": "true"
      }
    }
    ```
3.  **Seu Plugin** processa a lógica.
    *   Logs devem ir para **STDERR** (para não quebrar o JSON).
    *   Interatividade (perguntas ao usuário) deve usar `/dev/tty` diretamente ou garantir que o `hook` seja do tipo `command` (onde o Yby conecta os pipes diretamente após o handshake).
4.  **Seu Plugin** pode (opcionalmente) retornar um JSON final no **STDOUT** se for um hook de dados (como `context`).

---

## 🚀 Criando seu Primeiro Plugin

Vamos criar um plugin simples em **Bash** e outro em **Go**.

### Exemplo em Bash (Shell Script)

Crie um arquivo `yby-plugin-hello`:

```bash
#!/bin/bash

# Ler o input JSON do STDIN
INPUT=$(cat)
HOOK=$(echo "$INPUT" | jq -r '.hook')

if [ "$HOOK" == "manifest" ]; then
    echo '{
        "data": {
            "name": "hello",
            "description": "Diz olá mundo",
            "version": "0.1.0",
            "hooks": ["command"]
        }
    }'
    exit 0
fi

if [ "$HOOK" == "command" ]; then
    echo "👋 Hello from Bash Plugin!"
    echo "Recebi o input context: $INPUT" >&2  # Debug no Stderr
    exit 0
fi
```

### Exemplo em Go

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

type Manifest struct {
	Name        string   `json:"name"`
	Hooks       []string `json:"hooks"`
}

func main() {
    // 1. Decodificar Input
	var req struct {
		Hook string `json:"hook"`
	}
	json.NewDecoder(os.Stdin).Decode(&req)

    // 2. Roteamento de Hooks
	if req.Hook == "manifest" {
		json.NewEncoder(os.Stdout).Encode(map[string]interface{}{
			"data": Manifest{
				Name:  "go-demo",
				Hooks: []string{"command"},
			},
		})
		return
	}

    // 3. Lógica do Comando
	if req.Hook == "command" {
		fmt.Println("🚀 Hello from Go Plugin!")
	}
}
```

---

## 📦 Distribuição

Para disponibilizar seu plugin:

1.  Compile o binário para as arquiteturas alvo (Linux/Mac/Windows).
2.  Hospede o binário em uma URL acessível (ex: GitHub Releases, S3).
3.  Os usuários podem instalar rodando:
    ```bash
    yby plugin install https://meu-site.com/downloads/yby-plugin-meu-exemplo-linux-amd64
    ```

### Boas Práticas

*   **Prefixo:** Use `yby-plugin-` no nome do binário para facilitar a identificação, embora o instalador via URL renomeie automaticamente.
*   **Versionamento:** Respeite SemVer.
*   **Tamanho:** Prefira binários pequenos (Go/Rust) a runtimes pesados (JVM/Python) se possível, para melhor UX de download.
