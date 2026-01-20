# 📊 Viz Plugin

O **Viz** é a lente de observabilidade do Yby. Ele traz visualização de dados rica e interativa para o terminal (TUI - Text User Interface), permitindo monitorar o estado da infraestrutura sem sair do CLI.

## 🎯 Objetivo

Oferecer dashboards rápidos e táteis para desenvolvedores operarem seus serviços (Kubernetes, Docker, Cloud) com zero latência e sem precisar abrir browsers pesados.

## Tecnologia

Construído sobre o framework [Bubbletea](https://github.com/charmbracelet/bubbletea) (The Elm Architecture for Go), garantindo interfaces responsivas e bonitas que funcionam via SSH.

## Comandos

### `yby viz`

Abre o dashboard principal de observabilidade.

```bash
yby viz
```

**Controles:**
*   `q` ou `Ctrl+C`: Sair do dashboard.

## Funcionalidades

*   **Cluster Monitor (Real):** Conecta-se ao cluster Kubernetes configurado (`~/.kube/config`) e lista Pods em tempo real.
*   **Status Live:** Visualização instantânea de status (Running, Pending, Error, CrashLoopBackOff).

## Roadmap para Stable 🚧

Para atingir o status **Stable**, o plugin precisa das seguintes features:

*   [x] Conexão real com `client-go` para listar Pods.
*   [ ] **Métricas**: Exibir consumo de CPU e Memória (Integração com Metrics Server).
*   [ ] **Logs**: Stream de logs (`kubectl logs -f`) dentro da TUI.
*   [ ] **Describe**: Visualização detalhada de eventos e configs do Pod.
*   [ ] **Tratamento de Erros**: Melhor lidar com desconexões ou falta de permissão.
