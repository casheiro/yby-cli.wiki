# 🛡️ Yby Security Architecture
> **"Hardened by Default"**

O Yby fornece uma infraestrutura Kubernetes segura e resiliente desde o primeiro deploy (`yby init`). Adotamos os princípios de **"Invisible Hardening"**, onde as melhores práticas de segurança são aplicadas automaticamente pela plataforma, sem exigir configuração complexa do desenvolvedor.

## 1. Segredos em RAM (RAM-Only Secrets)

Uma das vulnerabilidades mais comuns em ambientes de contêiner é o vazamento de credenciais através de Variáveis de Ambiente (`envVars`). Logs de erro, dumps de processo e inspeções de contêiner (`docker inspect`) podem expor senhas em texto plano.

O Yby resolve isso montando segredos diretamente na memória volátil (tmpfs), inacessível fora do processo e limpa ao desligar.

### Como funciona

No `values.yaml` do seu chart de aplicação (baseado no chart `system`), a segurança é configurada assim:

```yaml
security:
  secrets:
    mountPath: "/run/secrets"  # Onde os segredos aparecem no container
```

Quando habilitado, o deploy automaticamente:
1. Cria um volume projetado em memória (`emptyDir` ou similar).
2. Monta os Kubernetes Secrets especificados neste volume.
3. Disponibiliza os arquivos em `/run/secrets/<chave>`.

### Como usar no Código

Em vez de `os.getenv("DB_PASS")`, seu código deve ler o arquivo.
Exemplo (Python):

```python
def get_secret(key, default=None):
    # Tenta ler da RAM (Blindado)
    path = f"/run/secrets/{key}"
    if os.path.exists(path):
        with open(path) as f:
            return f.read().strip()
    # Fallback para Env (Legado/Dev)
    return os.environ.get(key, default)

db_pass = get_secret("DB_PASS")
```

## 2. Isolamento de Rede (Network Policies)

O cluster Yby nasce com uma arquitetura de namespaces segregada para reduzir a "zona de explosão" no caso de um compromisso de aplicação.

### Padrão "Deny Ingress" para Infra
A infraestrutura crítica (bancos de dados, filas, monitoramento) roda no namespace `infra` e é protegida por uma **NetworkPolicy** que nega tráfego externo por padrão.

Apenas pods rodando no namespace `apps` (suas aplicações) têm permissão explícita para conectar nos recursos de infraestrutura. Isso impede que um atacante que ganhe acesso ao cluster via um pod Web possa escanear livremente todos os serviços internos.

## 3. GitOps & Imutabilidade

Todas as alterações de infraestrutura devem passar pelo Git. O ArgoCD está configurado para reverter automaticamente alterações manuais (Self-Heal) feitas via `kubectl`, garantindo que o código no repositório seja a única fonte de verdade absoluta.
