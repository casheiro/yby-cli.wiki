# 🛡️ Sentinel Plugin

O **Sentinel** é o guardião da infraestrutura. Ele combina observabilidade com análise forense automatizada para detectar, diagnosticar e mitigar problemas no cluster.

## 🎯 Objetivo

Reduzir o MTTR (Mean Time To Recovery) automatizando a investigação de falhas. Em vez de rodar 10 comandos `kubectl` manuais, o Sentinel coleta tudo e analisa para você.

## Instalação

### Via Yby CLI

```bash
yby plugin install sentinel
```

## Comandos

### `yby sentinel investigate`

O comando principal para análise reativa.

```bash
# Sintaxe
yby sentinel investigate [pod-name] -n [namespace]

# Exemplo
yby sentinel investigate payment-service-7d8f9 -n production
```

**O que ele faz:**
1.  **Coleta:** Logs recentes, 'kubectl describe', eventos do namespace e métricas de uso (CPU/RAM).
32. **Analisa com IA:** Envia o contexto para um LLM (Gemini/OpenAI/Ollama) que identifica padrões complexos de falha.
33. **Relata:** Gera um diagnóstico conciso com sugestões de correção e comandos `kubectl` prontos.

## Roadmap 🚧

*   [x] Investigate (Logs, Events & Metrics Snapshot).
*   [x] Integração com IA Generativa (LLM).
*   [ ] Integração com Prometheus/Grafana para métricas históricas ("O pico de CPU começou às 03:00").
*   [ ] **Watch Mode (Daemon):** Agente residente no cluster para monitoramento contínuo.
*   [ ] **Alertas:** Notificações via Slack/Discord no Watch Mode.
*   [ ] **Self-Healing:** Execução autônoma de correções seguras (ex: restart de pod travado).
