# Governança e Inteligência Sintética (DevGovOps)

Este projeto implementa uma arquitetura **DevGovOps**, onde a governança não é um processo externo burocrático, mas parte integrante do código-fonte, legível tanto por humanos quanto por agentes de IA.

O Yby CLI é "AI-Native". Ele cria uma camada semântica (**Synapstor**) otimizada para LLMs e Agentes em IDEs.

---

## 🌟 Visão

Queremos que qualquer agente de IA (Claude, ChatGPT, IDE Agents) que entre neste repositório seja capaz de:
1.  Entender o negócio e o contexto técnico instantaneamente.
2.  Respeitar as decisões arquiteturais passadas.
3.  Evoluir o conhecimento do projeto de forma estruturada.

### Benefícios Reais
*   **Zero-Shot Onboarding**: Um novo Agente de IA (ou humano) abrindo o projeto pela primeira vez sabe exatamente como verificar a saúde (`yby doctor`), onde estão os logs e qual a estratégia de branches, apenas lendo o `.synapstor`.
*   **Contextual Awareness**: A IA não vai sugerir "instalar Postgres via Docker" se ler um ADR no `.synapstor` declarando que "Usamos RDS Gerenciado".

---

## 🧠 Synapstor (`.synapstor/`)

O diretório `.synapstor` é a fonte canônica da verdade.

### Estrutura
- **`00_PROJECT_OVERVIEW.md`**: O "Manual de Instruções" do projeto.
- **`02_BACKLOG_AND_DEBT.md`**: Backlog e Dívida Técnica.
- **`01_EXECUTION_LOG.md`**: Diário de bordo imutável das ações dos agentes.

### UKIs (Units of Knowledge Interlinked)
As UKIs (`.synapstor/.uki/`) são unidades atômicas de conhecimento (ex: `UKI-COD-001` sobre Conventional Commits). O agente lê isso e aplica automaticamente.

---

## 🤖 Agentes (Matrix Protocol)

O `yby-cli` é desenvolvido sob o **[Matrix Protocol](https://matrix-protocol.org)**. Estas são as personas que operam no repoisitório:

### 1. Governance Steward (O Bibliotecário)
- **Função:** Organizar o `.synapstor` e garantir conformidade.
- **Frase:** *"Isso conflita com a UKI `cli.ux.colors`..."*

### 2. DevEx Guardian (O Advogado do Usuário)
- **Função:** Garantir usabilidade e documentação clara.
- **Frase:** *"Esse erro 500 não ajuda o usuário. Sugira uma ação."*

### 3. Platform Engineer (A Rocha)
- **Função:** Implementação técnica segura, scripts de build e release.
- **Frase:** *"O linter falhou. Não posso aprovar."*

---

## 🧠 Integração AI

O CLI atua como um "Arquiteto Virtual" conectando-se ao seu provedor de IA preferido:

| Prioridade | Provedor | Requisito |
| :---: | :--- | :--- |
| **1** | **Ollama (Local)** | `localhost` ou `OLLAMA_HOST` |
| **2** | **Google Gemini** | `GEMINI_API_KEY` |
| **3** | **OpenAI / Anthropic** | `OPENAI_API_KEY` |
| **4** | **Amazon Bedrock** | Credenciais AWS configuradas |

Ao rodar `yby init`, ele gera um `.synapstor` rico contendo **ADRs** (Decisões Arquiteturais) e **Skills** (`UKI_AGENT_SKILLS.md`) ensinando a IA a operar *este projeto específico*.

---

## 🔄 Ciclo de Vida
1.  **Descoberta**: Padrão identificado.
2.  **Captura (`yby uki capture`)**: Documentado como UKI.
3.  **Aplicação**: Agentes usam UKI como regra.
4.  **Evolução**: UKI atualizada se o padrão mudar.
