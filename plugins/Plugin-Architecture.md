# Arquitetura de Plugins Nativos (V2)

O YBY CLI V2 introduz um sistema de plugins nativos baseados em binários independentes, permitindo que a CLI seja estendida com novas capacidades sem recompilação do core.

## Conceito

Plugins são executáveis (Go, Rust, Python, Bash) que residem em `~/.yby/plugins` ou `./.yby/plugins`. O nome do arquivo deve começar com `yby-plugin-`.

### Protocolo de Comunicação

A comunicação é feita via **Stdin/Stdout** usando JSON.

#### Request (Core -> Plugin)
```json
{
  "hook": "string",       // Ex: "manifest", "context", "command"
  "context": {            // Contexto do projeto (opcional)
    "cwd": "/path/to/project",
    "blueprint": { ... }
  },
  "args": ["arg1", "arg2"] // Argumentos passados via CLI
}
```

#### Response (Plugin -> Core)
```json
{
  "data": { ... },       // Payload arbitrário dependendo do hook
  "error": "Message"     // Se preenchido, o Core trata como falha
}
```

## Hooks Suportados

### `manifest`
Chamado na descoberta do plugin. Deve retornar metadados básicos.
**Response Data:**
```json
{
  "name": "nome-do-plugin",
  "version": "1.0.0",
  "hooks": ["context", "command"]
}
```

### `command`
Chamado quando o usuário executa `yby <nome-do-plugin>`. O plugin assume o controle do terminal (se TUI) ou processa a lógica e retorna.

### `context`
Chamado durante a construção do contexto para IA. O plugin deve analisar o ambiente e retornar um **Patch** para o Blueprint.
**Response Data:**
```json
{
  "blueprint": { 
     "components": [ ... ] 
  }
}
```

## Instalação

Plugins podem ser instalados manualmente ou via comando (future):

```bash
# Manual (Dev)
go build -o ~/.yby/plugins/yby-plugin-meuplugin ./meu-plugin
```

## Lista de Plugins Oficiais

- [Atlas](Plugin-Atlas.md) - Discovery Engine
- [Bard](Plugin-Bard.md) - AI Assistant
- [Sentinel](Plugin-Sentinel.md) - Observability & SRE
