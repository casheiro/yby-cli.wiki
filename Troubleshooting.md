# Troubleshooting

Quando algo der errado, aqui é o primeiro lugar para olhar.

## 🩺 O Comando `yby doctor`

Antes de abrir uma issue, sempre rode:

```bash
yby doctor
```

Ele valida:
*   Se o Docker está rodando e acessível.
*   Se o cluster k3d está respondendo.
*   Se o Helm e kubectl estão instalados nas versões corretas.

## Problemas Comuns

### 1. "command not found: yby"
Você instalou, mas o terminal não acha.
*   **Se usou script**: Adicione `/usr/local/bin` ao PATH.
*   **Se usou Go**: Adicione `$(go env GOPATH)/bin` ao PATH.

### 2. "Application not healthy" ou ArgoCD travado
Às vezes o ArgoCD fica confuso se a conexão de rede oscilar.
*   **Solução rápida**: Force uma sincronização via UI (localhost:8080) ou reinicie o ambiente:
    ```bash
    yby dev --restart
    ```

### 3. Loop infinito de "waiting for cluster"
Geralmente culpa do Docker.
*   Verifique se o Docker Desktop/Engine está rodando.
*   Tente listar os containers manuais: `docker ps`.

### 4. Deletei a pasta `infra` sem querer!
Não entre em pânico. O mecanismo de **Auto-Repair** te salva.
1.  Apenas rode `yby dev` novamente.
2.  A CLI vai detectar a falta de arquivos críticos e ativar o **Auto-Repair**, restaurando a estrutura original a partir dos arquivos embutidos no binário (offline) e reaplicando sua configuração.

### 5. "TLS handshake timeout" ou K3s instável
Provavelmente **falta de memória RAM**.
*   **Sintoma**: O cluster cai durante a instalação do ArgoCD.
*   **Causa**: O stack completo consome ~3GB só no boot.
*   **Solução**: Aumente a RAM da VM/Máquina para **4GB ou mais**.

### 6. "permission denied while trying to connect to the Docker daemon"
*   **Causa**: Seu usuário não está no grupo `docker`.
*   **Solução**:
    ```bash
    sudo usermod -aG docker $USER
    newgrp docker
    ```

### 7. "Error: type mismatch on headlamp" ou falha no Helm
*   **Causa**: Dependências do chart não foram baixadas.
*   **Solução**:
    ```bash
    cd infra/charts/bootstrap
    helm dependency update
    ```

### 8. `yby access` parece travado
*   **Comportamento Normal**: O comando mantém túneis ativos.
*   **Ação**: Verifique se a linha "Tunnels established" apareceu. Pressione `Ctrl+C` quando quiser parar de acessar os serviços.

---
**Ainda com problemas?**
Abra uma [Issue no GitHub](https://github.com/casheiro/yby-cli/issues) com o output do `yby doctor`.
