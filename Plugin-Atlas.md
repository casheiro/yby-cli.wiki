# Plugin: Atlas 🗺️

O **Atlas** é o motor de descoberta do YBY CLI. Ele é responsável por varrer o projeto e construir o `Blueprint` de contexto.

## Funcionalidade

O Atlas não possui comandos de usuário direto (além de hooks internos). Ele é invocado automaticamente pelo Core CLI quando outros plugins (como Bard) precisam de contexto.

### Mecânica
1.  **Scan:** Varre recursivamente o diretório atual.
2.  **Ignora:** Respeita `.yby/atlas.yaml` (ignore patterns) ou defaults (`node_modules`, `.git`, `vendor`).
3.  **Identifica:** Detecta tipos de componentes (Go App, Dockerfile, Helm Chart) baseado em regras.

Este plugin é a base da "inteligência situacional" do Yby.
