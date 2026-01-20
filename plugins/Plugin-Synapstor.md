# 🧠 Synapstor Plugin (Active Agent)

O **Synapstor** é o agente de governança ativa do Yby. Muito mais que um sistema RAG, ele é um "bibliotecário vivo" responsável por capturar conhecimento desestruturado, realizar engenharia reversa de código para documentação e manter o índice de inteligência do projeto.

## 🎯 Objetivo

Automatizar a criação e manutenção da base de conhecimento (`.synapstor`), garantindo que o conhecimento tribal seja capturado e que a documentação técnica esteja sempre sincronizada com a realidade do código.

## Funcionalidades

### 1. Capture (Ingestão de Conhecimento)
Transforma inputs desestruturados (ideias, notas de reunião, decisões rápidas) em documentos estruturados UKI (Unit of Knowledge Interlinked).

**Uso:**
```bash
yby synapstor capture "Decidimos usar Redis para o cache de sessão por causa da latência"
```

**Resultado:**
Cria um arquivo Markdown em `.synapstor/.uki/UKI-ARCH-REDIS-CACHE.md` com metadados e conteúdo formatado.

### 2. Study (Engenharia Reversa)
Analisa o código fonte existente para explicar como uma funcionalidade funciona, gerando documentação técnica sob demanda.

**Uso:**
```bash
yby synapstor study "mecanismo de autenticação"
```

**Resultado:**
O agente:
1.  Escaneia o projeto buscando arquivos relevantes.
2.  Lê o código e abstrai a lógica.
3.  Gera um documento UKI explicando a arquitetura e referenciando os arquivos.

### 3. Index (Indexação Semântica)
Converte o conhecimento Markdown em vetores matemáticos (Embeddings) para busca semântica pelo Bard.

**Uso:**
```bash
# Reconfigura o índice completo em .synapstor/.index
yby synapstor index
```
*Dica: Defina `YBY_AI_PROVIDER=gemini` para indexação mais rápida em batch.*

## Arquitetura Interna

O Synapstor opera no padrão **Producer-Consumer**:
1.  **Producer (Indexador):**
    *   Varre arquivos `.md` recursivamente.
    *   Quebra conteúdo em chunks lógicos (Headers/Sessions).
    *   Gera Vetores (via Gemini/Ollama).
    *   Salva no Banco Vetorial Embedded (`chromem-go`).
2.  **Consumer (Bard):**
    *   Carrega o índice em modo leitura para RAG (Retrieval-Augmented Generation).

**Armazenamento:**
O banco de dados vetorial reside localmente em `.synapstor/.index`. Este diretório é agnóstico (não é commitado no Git) mas pode ser reconstruído a qualquer momento rodando `index`.

## Integrações

*   **Bard:** O Bard pode invocar o Synapstor automaticamente quando percebe que falta documentação sobre um tópico perguntado pelo usuário.

## Roadmap 🚧

*   [x] Ingestão de conhecimento (`capture`).
*   [x] Engenharia Reversa (`study`).
*   [x] Indexação local com `chromem-go` e `yby init`.
*   [ ] Suporte a Bancos Vetoriais Remotos (Pinecone/Weaviate) para times distribuídos.
*   [ ] Agente Autônomo para manutenção proativa de documentação (Cron jobs).
*   [ ] Interface TUI para navegar no grafo de conhecimento.
