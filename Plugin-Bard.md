# Plugin: Bard 🤖

**Bard** é o assistente interativo de chat do YBY CLI. Ele permite que o desenvolvedor converse com o contexto do projeto carregado (Blueprint) para tirar dúvidas, pedir sugestões de código ou arquitetura.

## Funcionalidade

### Comandos
- `yby bard`: Inicia uma sessão de chat interativa no terminal.

### Integração de Contexto
O Bard recebe o contexto do **Atlas** (Blueprint do projeto) e o injeta no System Prompt da IA (LLM). Isso permite perguntas contextualizadas como:
- "Como adiciono um novo endpoint na minha API?" (Sabendo que é um projeto Go/Gin)
- "Quais dependências estou usando?"

### Status
- ✅ **Chat MVP:** Funcional com suporte a OpenAI e Ollama.
- 🚧 **Actions:** Capacidade de executar comandos sugeridos (Planejado).
