# Governança e Inteligência Sintética (DevGovOps)
 
 Este projeto implementa uma arquitetura **DevGovOps**, onde a governança não é um processo externo burocrático, mas parte integrante do código-fonte, legível tanto por humanos quanto por agentes de IA.
 
 ---
 
 ## 🌟 Visão
 
 Queremos que qualquer agente de IA (Claude, ChatGPT, IDE Agents) que entre neste repositório seja capaz de:
 1.  Entender o negócio e o contexto técnico instantaneamente.
 2.  Respeitar as decisões arquiteturais passadas.
 3.  Evoluir o conhecimento do projeto de forma estruturada.
 
 Para isso, utilizamos o **Synapstor** como cérebro do projeto.
 
 ---
 
 ## 🧠 Synapstor (`.synapstor/`)
 
 O diretório `.synapstor` é a fonte canônica da verdade. NENHUM agente deve tomar decisões importantes sem consultar esta base.
 
 ### Estrutura
 
 - **`00_PROJECT_OVERVIEW.md`**: O "Manual de Instruções" do projeto. Objetivo, escopo e tecnologias.
 - **`02_BACKLOG_AND_DEBT.md`**: O que precisa ser feito e o que precisamos pagar de dívida técnica.
 - **`01_EXECUTION_LOG.md`**: Um diário de bordo imutável das ações importantes realizadas por agentes.
 
 ### UKIs (`.synapstor/.uki/`)
 
 **Units of Knowledge Intelligence (UKIs)** são a unidade atômica de conhecimento.
 
 > **Exemplo**: Em vez de explicar em todo Pull Request que usamos "Conventional Commits", criamos uma UKI `UKI-COD-001` sobre padronização de commits. O agente lê isso e aplica automaticamente.
 
 ---
 
 ## 🤖 Configuração de Agentes
 
 Diferentes IDEs possuem diferentes "personas" de agentes configuradas:
 
 ### Antigravithy (`.agent/`)
 A IDE oficial do projeto.
 - **`task.md`**: O backlog de curto prazo da sessão atual.
 - **`implementation_plan.md`**: O plano técnico detalhado antes da execução.
 - **`walkthrough.md`**: O relatório de entrega com evidências de teste.
 
 ### Outros
 - **`.trae/`**: Configurações para Trae IDE.
 - **`.claude/`**: Settings para Claude CLI.
 
 ---
 
 ## 🔄 Ciclo de Vida do Conhecimento
 
 1.  **Descoberta**: O desenvolvedor ou agente identifica um padrão recorrente.
 2.  **Captura (`yby uki capture`)**: O padrão é documentado como uma nova UKI.
 3.  **Aplicação**: Os agentes passam a usar essa UKI como regra em futuras tarefas.
 4.  **Evolução**: Se o padrão muda, a UKI é atualizada, propagando o conhecimento.
