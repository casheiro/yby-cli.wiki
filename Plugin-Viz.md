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

## Funcionalidades (v0.1.0)

*   **Cluster Monitor (Mock):** Visualização demonstrativa de Pods Kubernetes com status (Running/Error) e consumo de CPU. Serve como base para a implementação real conectada à API do K8s.

## Roadmap 🚧

*   [ ] Conexão real com `client-go` para listar Pods do cluster atual.
*   [ ] Logs em tempo real (stream).
*   [ ] Gráficos ASCII de consumo de recursos.
