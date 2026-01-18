# 🗺️ Atlas Plugin

O **Atlas** é o cartógrafo do Yby. Ele é um plugin de **Contexto** (embora possa expor comandos de debug) responsável por entender a estrutura do projeto e alimentar outros plugins com metadados.

## 🎯 Objetivo

Fornecer uma representação estruturada e unificada do projeto (o "Blueprint") sem que cada ferramenta precise reimplementar lógica de parsing de arquivos.

## Funcionalidade Principal

O Atlas roda silenciosamente. Quando você executa `yby init` ou `yby viz`, o Atlas é consultado internamente para responder perguntas como:
*   "Quais aplicações existem na pasta `apps/`?"
*   "Qual a linguagem predominante?"
*   "Existem manifestos Helm ou Kustomize?"

### Comandos de Debug

Para ver o que o Atlas está enxergando no seu projeto:

```bash
# (Se instalado como comando)
yby atlas map
```
*Geralmente o comando `map` exibe a árvore de componentes detectada em JSON ou Árvore ASCII.*

## Integração

*   **Bard:** Usa o Atlas para saber sobre quais serviços o usuário está falando.
*   **Viz:** Usa o Atlas para agrupar Pods por Aplicação lógica.

## Configuração

O Atlas respeita o arquivo de configuração `.yby/atlas.yaml` na raiz do projeto para ignorar pastas ou forçar detecção de tipos.

```yaml
ignore:
  - "legacy-app"
  - "scripts"
overrides:
  "apps/my-python-script": "python-service"
```
