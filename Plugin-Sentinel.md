# Plugin: Sentinel 🛡️

**Sentinel** é o agente de segurança e observabilidade do YBY CLI. Ele atua como um "guardião" que investiga o estado do cluster Kubernetes e analisa logs e eventos em busca de anomalias.

## Instalação

### Usuários (Produção)

Instale a versão estável mais recente diretamente via CLI:
```bash
yby plugin install sentinel
```

### Desenvolvedores (Source)

Para testar modificações locais, compile e instale manualmente:

1. Compile o plugin:
   ```bash
   go build -o ./bin/yby-plugin-sentinel ./plugins/sentinel/cli
   ```

2. Instale via arquivo local:
   ```bash
   yby plugin install ./bin/yby-plugin-sentinel
   ```

## Funcionalidade

O Sentinel é invocado via comando CLI ou automaticamente em resposta a webhooks (futuro).

### Comandos
- `yby sentinel investigate [pod] [namespace]`: Coleta logs e eventos de um pod específico e utiliza IA para analisar a causa raiz de falhas (CrashLoopBackOff, OOMKilled, etc.).

### Arquitetura
- **Agent:** Processo background (ou sidecar) que monitora streams de eventos K8s.
- **CLI:** Interface interativa para investigação sob demanda.

### Status
- ✅ **Investigate:** Funcional (integração com `kubectl logs/events` e IA).
- 🚧 **Watch Mode:** Em desenvolvimento experimental (monitoramento contínuo).
