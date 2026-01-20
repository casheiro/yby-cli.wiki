# 🧩 Catálogo de Plugins Yby

O ecossistema do Yby é composto por plugins nativos (mantidos pelo core team) e plugins da comunidade.

## Plugins Nativos (Core)

Estes plugins são "First-Class Citizens", testados e distribuídos junto com as releases oficiais ou via `yby plugin install <nome>`.

| Plugin | Tipo | Descrição | Status |
| :--- | :--- | :--- | :--- |
| [**Bard**](plugins/Plugin-Bard.md) 🤖 | Command | Interface de Chat IA (Brain in the Shell). | ✅ Stable |
| [**Sentinel**](plugins/Plugin-Sentinel.md) 🛡️ | Command/Agent | Observabilidade e Segurança automatizada. | ✅ Stable |
| [**Viz**](plugins/Plugin-Viz.md) 📊 | Command | Dashboard TUI para monitoramento de infra. | 🚧 Beta |

| [**Synapstor**](plugins/Plugin-Synapstor.md) 🧠 | Agent | Governança Ativa e Engenharia Reversa. | ✅ Stable |
| [**Atlas**](plugins/Plugin-Atlas.md) 🗺️ | Context | Discovery e mapeamento de projetos. | ✅ Core |

## Plugins da Comunidade e Customizados

Qualquer executável pode ser um plugin. Veja como criar o seu no [Guia do Desenvolvedor](plugins/Plugin-Developer-Guide.md).

### Exemplos de Ideias

*   **yby-plugin-aws:** Gerenciador de credenciais AWS específico.
*   **yby-plugin-migration:** Scripts de migração de legado.
*   **yby-plugin-linter:** Validador de regras de negócio específicas da empresa.
