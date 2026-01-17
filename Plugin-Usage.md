# Guia de Uso: Plugins YBY CLI

O YBY CLI foi projetado para ser extensível. Utilizando plugins, você pode adicionar novas funcionalidades, integrar com outras ferramentas ou personalizar o comportamento padrão do CLI para o seu fluxo de trabalho.

## O Que São Plugins?

Plugins são pequenos programas externos que o YBY CLI carrega e executa sob demanda. Eles funcionam de forma independente do núcleo do CLI, permitindo:

*   **Segurança:** Falhas em um plugin não derrubam o CLI.
*   **Flexibilidade:** Plugins podem ser escritos em qualquer linguagem.
*   **Personalização:** Adicione lógica específica do seu projeto sem esperar por uma nova versão do CLI.

## Instalação de Plugins

Plugins são, essencialmente, arquivos executáveis. O YBY CLI procura por plugins em dois locais, na seguinte ordem de prioridade:

### 1. Diretório do Projeto (Local)

**Path:** `./.yby/plugins/` (relativo à raiz do seu projeto)

Plugins colocados aqui afetam apenas o projeto atual. Isso é ideal para compartilhar ferramentas específicas da equipe, pois a pasta `.yby/plugins/` pode ser versionada no Git.

### 2. Diretório do Usuário (Global)

**Path:** `~/.yby/plugins/` (no diretório home do seu usuário)

Plugins aqui estão disponíveis em qualquer lugar onde você execute o comando `yby`. Útil para ferramentas pessoais de produtividade.

### Como Instalar

Para instalar um plugin, basta colocar o arquivo executável em um desses diretórios. O nome do arquivo **deve** começar com o prefixo `yby-plugin-`.

**Exemplo:**
```bash
# Instalar globalmente
mkdir -p ~/.yby/plugins
cp meu-script-incrivel.sh ~/.yby/plugins/yby-plugin-meu-script
chmod +x ~/.yby/plugins/yby-plugin-meu-script
```

## Gerenciamento

O gerenciamento de plugins é feito através do comando `yby plugin`.

### Listar Plugins Ativos

Para ver quais plugins o YBY CLI detectou e carregou:

```bash
yby plugin list
```

A saída mostrará:
*   **Nome:** O nome identificado do plugin.
*   **Versão:** A versão informada pelo plugin.
*   **Caminho:** O local físico do arquivo.
*   **Status:** Se está ativo ou se houve erro ao carregar.

### Verificando Problemas

Se um plugin não aparecer na lista ou apresentar erros, verifique:

1.  **Permissão de Execução:** O arquivo tem permissão `+x`? (`chmod +x ...`)
2.  **Prefixo do Nome:** O arquivo começa com `yby-plugin-`?
3.  **Saída de Erro:** Execute um comando que ative o plugin e observe o terminal. Plugins enviam logs de erro diretamente para o terminal do usuário.
