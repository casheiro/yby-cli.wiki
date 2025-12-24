# Governança e UKIs

Este projeto utiliza um sistema de **Governança Semântica** baseado em arquivos Markdown residindo em `.synapstor/`.

## 1. O que são UKIs?
**Units of Knowledge Intelligence (UKI)** são a menor unidade de conhecimento rastreável do projeto. Elas evitam que regras fiquem "implícitas" na cabeça das pessoas ou perdidas em chats.

### Tipos de UKI
- **Regra (Rule):** "Não pode dar commit direto na main".
- **Decisão (Decision):** "Vamos usar GoReleaser porque..." (ADR).
- **Padrão (Pattern):** "Todo erro deve ter cor vermelha".

## 2. Como criar uma nova regra?
Não crie regras no vácuo. Use o fluxo:
1.  Identifique um padrão repetitivo.
2.  Peça ao Agente: `/uki-capture`.
3.  Responda às perguntas para formalizar a UKI.
4.  O **Governance Steward** (IA) irá validar e indexar a regra.

## 3. Onde encontrar?
Todas as regras vivem em `.synapstor/.uki/`.
Leia o [UKI Specification](../../.synapstor/UKI_SPEC.md) para detalhes técnicos.
