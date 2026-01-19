# 🤖 Bard Plugin

O **Bard** é a interface humana do Yby. Ele transforma o CLI de uma ferramenta imperativa em um assistente conversacional inteligente, ciente do contexto do seu projeto.

## 🎯 Objetivo

Diminuir a barreira de entrada para Kubernetes e GitOps, permitindo que usuários expressem intenções em linguagem natural ("Como aumento a réplica do frontend?") e recebam orientações precisas ou execuções automáticas.

## Instalação

### Via Yby CLI (Recomendado)

```bash
# Usuários
yby plugin install bard

# Desenvolvedores (após build local)
yby plugin install ./bin/yby-plugin-bard
```

## Comandos

### `yby bard`

Inicia o modo de chat interativo (TUI).

```bash
yby bard
```

**Funcionalidades na TUI:**
*   **Chat:** Converse naturalmente. O Bard conhece seu `blueprint.yaml` e a estrutura do projeto.
*   **Exemplos de Perguntas:**
    *   "Quais serviços estão rodando?"
    *   "Gere um manifesto para um Redis com 1GB de RAM."
    *   "Por que meu pod está em CrashLoop?"

## Arquitetura

O Bard opera no modelo **"Brain in the Shell"**:
1.  **Contexto Local:** O plugin coleta metadados do projeto (via Atlas e arquivos locais).
2.  **LLM:** Envia o contexto + pergunta para o provedor de IA configurado (OpenAI, Anthropic, ou Ollama local).
3.  **Resposta:** Renderiza Markdown rico no terminal.

## Configuração

### Configuração

O Bard utiliza um sistema de **Auto-Detectação Híbrida** para escolher o melhor provedor de IA disponível, priorizando privacidade e custo. Você também pode forçar um provedor específico.

#### Ordem de Prioridade (Auto)

1.  **Ollama (Local):** Se `OLLAMA_HOST` estiver definido ou rodando em `localhost:11434`. (Privacidade Máxima).
2.  **Google Gemini:** Se a variável `GEMINI_API_KEY` estiver definida.
3.  **OpenAI:** Se a variável `OPENAI_API_KEY` estiver definida.

#### Controle Explícito

Você pode definir a variável `YBY_AI_PROVIDER` para **gemini**, **ollama** ou **openai**. Isso ignora a ordem automática e força o uso do provedor escolhido.

```bash
# Exemplo: Forçar Gemini (Recomendado para performance)
export YBY_AI_PROVIDER=gemini
export GEMINI_API_KEY="sua-chave-aqui"

# Exemplo: Forçar Local
export YBY_AI_PROVIDER=ollama
# Opcional se for localhost:
export OLLAMA_HOST="http://localhost:11434"
```

## Memória Semântica (RAG)

Ao iniciar, o Bard carrega automaticamente o índice vetorial criado pelo **Synapstor**.
*   **Vector Search:** Busca fragmentos relevantes em `.synapstor` e `docs/wiki`.
*   **Contexto Inteligente:** Injeta apenas os trechos necessários no prompt do LLM.

Certifique-se de manter o índice atualizado rodando `yby synapstor index` regularmente.
