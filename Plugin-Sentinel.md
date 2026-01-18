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
2.  **Analisa:** Procura padrões de erro conhecidos (OOMKilled, Liveness Probe failed, port binding error).
3.  **Relata:** Gera um diagnóstico conciso com sugestões de correção.

## Modos de Operação

### 1. CLI (Investigation)
Modo interativo rodado pelo desenvolvedor sob demanda.

### 2. Agent (Watchdog) - *Em Breve*
Modo daemon que roda dentro do cluster, monitorando anomalias em tempo real e notificando via Slack/Discord, potencialmente acionando auto-remediação.

## Roadmap 🚧

*   [x] Investigate (Logs & Events)
*   [ ] Integração com Prometheus para métricas históricas.
*   [ ] Watch Mode (Cluster-side agent).
