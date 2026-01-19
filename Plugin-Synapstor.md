# 🧠 Synapstor Plugin (Active Agent)

O **Synapstor** é o agente de governança ativa do Yby. Muito mais que um sistema RAG, ele é um "bibliotecário vivo" responsável por capturar conhecimento desestruturado, realizar engenharia reversa de código para documentação e manter o índice de inteligência do projeto.

## 🎯 Objetivo

Automatizar a criação e manutenção da base de conhecimento (`.synapstor`), garantindo que o conhecimento tribal seja capturado e que a documentação técnica esteja sempre sincronizada com a realidade do código.

## Funcionalidades (v0.1.0)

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

### 3. Index (Indexação)
Atualiza o índice local para que outros plugins (como o Bard) possam encontrar esse conhecimento rapidamente.

**Uso:**
```bash
yby synapstor index
```

## Arquitetura Interna

O Synapstor opera no padrão **Agentic Workflow**:
1.  **Scanner:** Localiza arquivos (Codebase Retrieval).
2.  **LLM Reasoning:** Processa o contexto e gera estruturas (Markdown/JSON).
3.  **Storage:** Persiste artefatos em `.synapstor` (Source of Truth).

## Integrações
*   **Bard:** O Bard pode invocar o Synapstor automaticamente quando percebe que falta documentação sobre um tópico perguntado pelo usuário.
