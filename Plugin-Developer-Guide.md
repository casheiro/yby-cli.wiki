# Guia do Desenvolvedor de Plugins

O YBY CLI utiliza uma arquitetura ***sidecar*** para plugins, onde cada plugin é executado como um processo independente. Essa abordagem garante desacoplamento e permite que plugins sejam escritos em **qualquer linguagem** (Bash, Python, Go, Node.js, etc.).

## Visão Geral da Arquitetura

1.  O CLI encontra o executável do plugin no sistema.
2.  O CLI inicia o plugin como um sub-processo.
3.  A comunicação ocorre via **STDIN** (CLI -> Plugin) e **STDOUT** (Plugin -> CLI).
4.  Logs e mensagens de debug devem ser enviados para **STDERR** para não corromper o protocolo JSON.

## Protocolo de Comunicação

A comunicação é estritamente baseada em JSON.

### Requisição do Plugin (CLI -> Plugin)

Toda interação começa com um JSON enviado pelo CLI para o STDIN do plugin:

```json
{
  "hook": "nome_do_hook",
  "context": {
    "PROJECT_NAME": "meu-projeto",
    "CUSTOM_VAR": "valor"
  }
}
```

*   `hook`: (String, Obrigatório) O ponto de extensão que está sendo invocado.
*   `context`: (Objeto, Opcional) Dados contextuais relevantes para o momento da execução.

### Resposta do Plugin (Plugin -> CLI)

O plugin deve responder com um JSON no STDOUT:

```json
{
  "data": { ... },
  "error": "mensagem de erro se houver"
}
```

*   `data`: (Objeto) O payload de resposta esperado para o hook específico.
*   `error`: (String) Se presente, indica falha na execução do plugin. O CLI pode abortar a operação.

## Hooks Disponíveis

### 1. `manifest`

Chamado para identificar o plugin e suas capacidades.

**Input:** `{"hook": "manifest"}`

**Output Esperado:**
```json
{
  "name": "meu-plugin-incrivel",
  "version": "1.0.0",
  "hooks": ["context", "assets"]
}
```

*   `name`: Identificador único do plugin (geralmente prefixado com `yby-plugin-`).
*   `version`: Versão semântica.
*   `hooks`: Lista de hooks que este plugin implementa.

### 2. `context`

Chamado durante processos de scaffolding (`yby init`, `yby new`) para injetar ou transformar variáveis.

**Input:** Contém o contexto inicial do CLI.

**Output Esperado:**
```json
{
  "data": {
    "NOVA_VARIAVEL": "Valor Injetado",
    "DATA_GERACAO": "2023-10-27"
  }
}
```

As variáveis retornadas em `data` serão mescladas ao contexto global e estarão disponíveis nos templates `.tmpl`.

## Exemplo de Implementação (Bash)

```bash
#!/bin/bash
input=$(cat)
hook=$(echo "$input" | jq -r '.hook')

case "$hook" in
  "manifest")
    echo '{"name": "yby-plugin-demo", "version": "0.1", "hooks": ["context"]}'
    ;;
  "context")
    echo '{"data": {"GREETING": "Hello World"}}'
    ;;
esac
```

## Depuração

Como o STDOUT é usado para o protocolo, você **não pode usar `print` ou `echo` para debug**. Use STDERR:

*   **Bash:** `echo "Debug info" >&2`
*   **Python:** `print("Debug info", file=sys.stderr)`
*   **Go:** `fmt.Fprintf(os.Stderr, "Debug info")`

O YBY CLI exibirá o output do STDERR no terminal do usuário, prefixado com o nome do plugin.
