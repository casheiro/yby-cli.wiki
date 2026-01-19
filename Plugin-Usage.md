# 🧩 Guia de Uso: Plugins Yby

Os plugins são a alma da extensibilidade do **Yby CLI**. Eles permitem que qualquer pessoa adicione novos comandos, ferramentas de IA, dashboards ou geradores de código sem esperar por uma atualização oficial do Yby.

## 🛠️ Gerenciando Plugins

O comando raiz para tudo relacionado a plugins é `yby plugin`.

### Listar Plugins Instalados
Veja o que você tem disponível na sua máquina:

```bash
yby plugin list
```
*Saída Exemplo:*
```
NOME      VERSÃO   CAMINHO
atlas     1.2.0    /home/user/.yby/plugins/yby-plugin-atlas
forge     0.1.0    (nativo)
synapstor 0.1.0    (nativo)
meu-app   1.0.0    /home/user/.yby/plugins/yby-plugin-meu-app
```

### Instalar Plugins

Existem três formas de instalar plugins:

#### 1. Plugins Nativos (Built-in Wishlist)
O Yby conhece alguns plugins oficiais "de cor". Basta digitar o nome:

```bash
yby plugin install bard      # Instala o Assistente de IA
yby plugin install sentinel  # Instala o Guardião de Segurança
```

#### 2. Via URL (Genérico) 🌍
Você pode instalar plugins de **qualquer lugar da internet**. Se um desenvolvedor disponibilizou um binário, você pode instalá-lo diretamente:

```bash
yby plugin install https://github.com/user/repo/releases/download/v1.0/my-plugin-linux-amd64
```
> O Yby irá baixar, dar permissão de execução e registrá-lo automaticamente.
> Use `--version` para instalar uma versão específica (se suportado) e `--force` para reinstalar caso já exista.

#### 3. Via Arquivo Local (Sideload) 📂
Útil para desenvolvedores testando seus próprios plugins:

```bash
yby plugin install ./meu-projeto/bin/yby-plugin-teste
```

### Remover Plugins
Para desinstalar:

```bash
yby plugin remove nome-do-plugin
```

---

## 🔍 Onde os Plugins Vivem?

O Yby procura plugins em dois locais:

1.  **Global:** `~/.yby/plugins/` (Disponível para todos os seus projetos)
2.  **Local do Projeto:** `./.yby/plugins/` (Disponível apenas quando você roda o yby dentro daquele diretório)

O diretório **Local** tem precedência sobre o Global, permitindo que você tenha versões específicas de ferramentas para projetos diferentes.

---

### Atualizar Plugins
Para atualizar um plugin para a versão mais recente (compatível apenas com plugins nativos por enquanto):

```bash
yby plugin update atlas
# Ou atualize todos de uma vez:
yby plugin update
```

Para plugins genéricos ou versões específicas, use o comando `install` novamente com a flag `--force`:

```bash
yby plugin install atlas --version v1.5.0 --force
```

---

## 💡 Dicas de Uso

*   **Help Automático:** Todo plugin instalado ganha uma entrada no help do Yby. Tente rodar `yby --help` após instalar um plugin para vê-lo listado nos comandos.
*   **Segurança:** Sempre verifique a procedência de plugins genéricos antes de instalar. Plugins rodam com as permissões do seu usuário.
