# 🔮 Oracle Plugin

O **Oracle** é o cérebro de conhecimento do Yby. Ele implementa um sistema RAG (Retrieval-Augmented Generation) local para responder perguntas sobre o projeto, documentação e infraestrutura sem depender de serviços externos.

## 🎯 Objetivo

Democratizar o conhecimento tribal e técnico do projeto, permitindo que desenvolvedores perguntem "Como configuro o ingress?" ou "Onde fica a variável de banco?" e recebam respostas baseadas no código fonte real.

## Como Funciona (v0.1.0)

O Oracle escaneia arquivos Markdown (`.md`) e de documentação no diretório alvo, cria um índice em memória e permite buscas semânticas simples.

## Comandos

### `yby oracle index <path>`

Indexa um diretório de documentação para permitir buscas rápidas.

```bash
# Indexa a pasta docs atual
yby oracle index ./docs
```

### `yby oracle ask "<pergunta>"`

Realiza uma busca na base de conhecimento indexada.

```bash
yby oracle ask "Como funciona o deploy?"
```

## Arquitetura Interna

1.  **Ingestion:** Lê arquivos `.md`, ler comentários de código (futuro).
2.  **Indexing:** Armazena metadados e conteúdo (atualmente em memória/estrutura simples).
3.  **Retrieval:** Busca por palavras-chave e similaridade (futuro: Embeddings/Vector DB).

## Roadmap 🚧

*   [ ] Persistência do índice em disco (SQLite/BoltDB).
*   [ ] Integração com LLMs locais (Ollama) para gerar respostas completas em vez de apenas buscar trechos.
*   [ ] Indexação de código fonte (Go/Python Docstrings).
