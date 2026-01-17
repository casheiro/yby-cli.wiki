# Plugin: Sentinel 🛡️

**Sentinel** é o agente de segurança e observabilidade do YBY CLI. Ele atua como um "guardião" que investiga o estado do cluster Kubernetes e analisa logs e eventos em busca de anomalias.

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
