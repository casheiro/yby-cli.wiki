# 🧩 Catálogo de Plugins Yby

O ecossistema do Yby é composto por plugins nativos (mantidos pelo core team) e plugins da comunidade.

## Plugins Nativos (Core)

Estes plugins são "First-Class Citizens", testados e distribuídos junto com as releases oficiais ou via `yby plugin install <nome>`.

| Plugin | Tipo | Descrição | Status |
| :--- | :--- | :--- | :--- |
| [**Bard**](Plugin-Bard.md) 🤖 | Command | Interface de Chat IA (Brain in the Shell). | ✅ Stable |
| [**Sentinel**](Plugin-Sentinel.md) 🛡️ | Command/Agent | Observabilidade e Segurança automatizada. | ✅ Stable |
| [**Viz**](Plugin-Viz.md) 📊 | Command | Dashboard TUI para monitoramento de infra. | 🚧 Beta |
| [**Forge**](Plugin-Forge.md) 🔨 | Command | Engine de Codemods e Refatoração. | 🚧 Alpha |
| [**Synapstor**](Plugin-Synapstor.md) 🧠 | Agent | Governança Ativa e Engenharia Reversa. | ✅ Stable |
| [**Atlas**](Plugin-Atlas.md) 🗺️ | Context | Discovery e mapeamento de projetos. | ✅ Core |

## Plugins da Comunidade e Customizados

Qualquer executável pode ser um plugin. Veja como criar o seu no [Guia do Desenvolvedor](Plugin-Developer-Guide.md).

### Exemplos de Ideias

*   **yby-plugin-aws:** Gerenciador de credenciais AWS específico.
*   **yby-plugin-migration:** Scripts de migração de legado.
*   **yby-plugin-linter:** Validador de regras de negócio específicas da empresa.
