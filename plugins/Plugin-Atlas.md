# 🗺️ Atlas Plugin

O **Atlas** é o cartógrafo do Yby. Ele é um plugin de **Contexto** (embora possa expor comandos de debug) responsável por entender a estrutura do projeto e alimentar outros plugins com metadados.

## 🎯 Objetivo

Fornecer uma representação estruturada e unificada do projeto (o "Blueprint") sem que cada ferramenta precise reimplementar lógica de parsing de arquivos.

## Funcionalidade Principal

O Atlas roda silenciosamente. Quando você executa `yby init` ou `yby viz`, o Atlas é consultado internamente para responder perguntas como:
*   "Quais aplicações existem na pasta `apps/`?"
*   "Qual a linguagem predominante?"
*   "Existem manifestos Helm ou Kustomize?"

### Comandos de Debug (Roadmap)

Futuramente, o usuário poderá inspecionar o mapa gerado:

```bash
# (Planejado)
yby atlas map
```

## Configuração

O Atlas respeitará o arquivo de configuração `.yby/atlas.yaml` (Ainda não implementado, hardcoded no momento).

## Roadmap 🚧

*   [x] Hook de `manifest` e `context`.
*   [x] Scan básico de diretórios.
*   [ ] Ler arquivo de configuração `.yby/atlas.yaml`.
*   [ ] Hook `command` para expor `yby atlas map` (Debug).
*   [ ] Suporte avançado a detecção de linguagens (Python, Go, Node).
