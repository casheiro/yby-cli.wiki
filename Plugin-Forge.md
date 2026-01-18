# 🔨 Forge Plugin

O **Forge** é o motor de engenharia do Yby. Ele é responsável por alterações estruturais, refatoração e evolução de código existente (Day 2+ Operations). Diferente do `yby init` que cria do zero, o Forge trabalha sobre o que já existe.

## 🎯 Objetivo

Permitir que equipes de plataforma distribuam "migrations" de código, atualizações de boilerplates e refatorações complexas de forma automatizada e segura.

## Como Funciona

O Forge utiliza **AST (Abstract Syntax Trees)** para entender e manipular código Go (e futuramente outras linguagens), garantindo que comentários e formatação sejam preservados.

## Comandos

### `yby forge apply`

Aplica um conjunto de transformações (codemods) no diretório atual ou especificado.

```bash
# Aplica no diretório atual
yby forge apply .

# Aplica em um caminho específico
yby forge apply ./cmd/api
```

### `yby forge manifest`

Exibe os metadados do plugin (Uso interno do CLI).

## Codemods Disponíveis

Atualmente (v0.1.0), o Forge inclui:

*   **DummyMod:** Uma prova de conceito que adiciona um header de "Refactored by Forge" em arquivos `main.go` para demonstrar a capacidade de injeção de código via AST.

## Roadmap 🚧

*   [ ] Suporte a patches git complexos.
*   [ ] DSL para definir transformações simples sem recompilar o plugin.
*   [ ] Integração com `gofmt` e linters automaticamente após o apply.
