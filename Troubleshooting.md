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
2.  A CLI vai perceber que falta a pasta, baixar o blueprint original e reconstruir o que foi perdido.

---
**Ainda com problemas?**
Abra uma [Issue no GitHub](https://github.com/casheiro/yby-cli/issues) com o output do `yby doctor`.
