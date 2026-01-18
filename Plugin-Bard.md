# Plugin: Bard 🤖

**Bard** é o assistente interativo de chat do YBY CLI. Ele atua como uma interface de linguagem natural para interagir com o ecossistema YBY, permitindo que você faça perguntas sobre o projeto, solicite comandos e receba assistência contextualizada.

## Instalação

### Usuários (Produção)

Instale a versão estável mais recente diretamente via CLI:
```bash
yby plugin install bard
```

### Desenvolvedores (Source)

Para testar modificações locais, compile e instale manualmente:

1. Compile o plugin:
   ```bash
   go build -o ./bin/yby-plugin-bard ./plugins/bard
   ```

2. Instale via arquivo local:
   ```bash
   yby plugin install ./bin/yby-plugin-bard
   ```

## Funcionalidade

O Bard interage diretamente com o usuário no terminal, provendo uma experiência de chat (TUI).

### Comandos
- `yby bard`: Inicia uma sessão de chat interativo. O plugin carrega automaticamente o contexto do projeto (blueprint simplificado) para responder perguntas específicas sobre a arquitetura atual.

### Arquitetura
- **Provider Agnostic:** Usa a camada `pkg/ai` do YBY para se comunicar com Ollama, OpenAI ou Gemini, dependendo da configuração.
- **Context Aware:** Injeta o estado atual do projeto no System Prompt.
- **Interactive TUI:** Utiliza `bubbletea/lipgloss` para uma interface de chat rica no terminal.

### Status
- ✅ **Chat MVP:** Funcional (integração básica com `pkg/ai` e TUI).
- 🚧 **Action Execution:** Planejado (o Bard poderá propor e executar comandos shell).
