# 🧩 Plugins Yby: O Guia Completo

Os plugins são a alma da extensibilidade do **Yby CLI**. Eles transformam a ferramenta de um "binário estático" em uma **Plataforma Viva**.

> 💡 **Você não depende da nossa Roadmap.** Precisa de um comando `yby database restore`? Crie um script de 10 linhas cujo `manifest` responde o nome `database`, salve-o como `yby-plugin-database` na pasta de plugins, confirme com `yby plugin trust database` e pronto. Você estendeu a CLI.

O YBY CLI introduz um sistema de plugins nativos baseados em binários independentes (**Fat Binary**), permitindo que a CLI seja estendida com novas capacidades sem recompilação do core.

---

## 🛠️ Gerenciando Plugins

O comando raiz para tudo relacionado a plugins é `yby plugin`.

### Instalação

| Método | Comando | Descrição |
| :--- | :--- | :--- |
| **Nativo** | `yby plugin install bard` | Instala os plugins oficiais: `atlas`, `bard`, `sentinel`, `synapstor` e `viz`. |
| **URL (Genérico)** | `yby plugin install https://...` | Instala de qualquer URL (GitHub Releases, S3). |
| **Local (Sideload)** | `yby plugin install ./bin/yby-plugin-meu-plugin` | Para desenvolvimento e testes locais. O arquivo é copiado para `~/.yby/plugins/` com o mesmo nome: chame-o `yby-plugin-<nome>` (no Windows, com `.exe`). |

O `install` registra o plugin como confiável (o SHA-256 do binário); se não conseguir, a linha avisa e sugere o `yby plugin trust`.

### Outros Comandos
*   `yby plugin list`: Lista plugins instalados e versões.
*   `yby plugin remove <nome>`: Desinstala um plugin.
*   `yby plugin update [nome]`: Atualiza um plugin nativo. Sem nome, tenta todos os instalados: os de terceiros falham (reinstale-os com `yby plugin install <origem> --force`) e o comando sai com erro.
*   `yby plugin trust <nome|arquivo>`: Registra como confiável um plugin, ou uma ferramenta (`.yby/tools/*.yaml`) ou um prompt (`.yby/prompts/*.txt`) do projeto.
*   `yby plugin untrust <nome|arquivo>`: Tira da lista de confiança.

**Onde os Plugins Vivem?**
1.  **Global:** `~/.yby/plugins/` (Padrão).
2.  **Local do Projeto:** `./.yby/plugins/` (Útil para versionar ferramentas com o projeto).

Só entram executáveis chamados `yby-plugin-<nome>` (no Windows, `yby-plugin-<nome>.exe`). O nome do plugin, porém, é o `name` que o `manifest` responde: é ele que vira o comando (`yby <nome>`), que o `yby plugin trust`, o `remove` e o `update` aceitam e que decide a repetição entre as pastas (o yby lê a global primeiro; com o mesmo nome nas duas, vale o da global). Use o mesmo nome do arquivo.

**Confiança:** o yby só roda plugin confiável, venha de qual pasta vier, nem que seja para ler o `manifest`. Plugin copiado à mão para a pasta (inclusive o de um repositório clonado, em `.yby/plugins`) aparece na ajuda e no `yby plugin list` pelo nome do arquivo, como "não confiável · rode yby plugin trust <nome>", e não roda até `yby plugin trust <nome>`; o `yby init` pula os hooks dele e avisa. Se o binário mudar, a confiança cai e é preciso confirmar de novo. O mesmo vale para os arquivos do projeto que um repositório clonado pode trazer: `.yby/tools/*.yaml` (ferramentas do Bard) e `.yby/prompts/*.txt` só valem depois de `yby plugin trust <arquivo>` (por exemplo `yby plugin trust .yby/tools/backup.yaml`), e a confiança cai quando o arquivo muda. Os arquivos confiáveis ficam em `~/.yby/trusted-files.json`.

---

## 🌌 Plugins Oficiais

### 🗺️ Atlas (Scanner de Topologia) — v1.0.0
O **Atlas** é o scanner de topologia de infraestrutura do Yby. Analisa qualquer projeto e gera diagramas Mermaid da infraestrutura configurada.

*   **Comando**: `yby atlas diagram` (gera `.yby/atlas-diagram.mmd`; o diagrama montado a partir dos arquivos fica sempre também em `.yby/atlas-diagram.raw.mmd`)
*   **Analyzers de infraestrutura**: Detecta e parseia automaticamente:
    *   **Helm**: `Chart.yaml`, dependências, templates com recursos K8s
    *   **K8s Manifests**: qualquer YAML com `apiVersion`/`kind` (multi-documento)
    *   **Docker Compose**: `docker-compose.yml` (services, networks, depends_on, ports e volumes na sintaxe longa), mesclado com `docker-compose.*.yml` e `compose.*.yml`
    *   **Kustomize**: `kustomization.yaml` (resources, bases, components, patches e namespace herdado)
    *   **Terraform**: `*.tf` (resources, modules, data sources, referências `tipo.nome`)
*   **Níveis de detalhe** (`-d`/`--detail`):
    *   `yby atlas diagram` — overview: workloads, charts, aplicações do Argo CD, módulos do Terraform e serviços do Compose ficam mesmo sem relação; o resto só aparece ligado. Teto de 25 nós: acima disso, os tipos mais numerosos viram um nó só.
    *   `yby atlas diagram --detail full` — todos os recursos descobertos (com RBAC, CRDs e ConfigMaps), sem passar pela IA
*   **Refinamento com IA**: no overview, o diagrama programático é enviado ao LLM para reorganização e nomes legíveis. A resposta só substitui o diagrama montado se conferir com os arquivos (nós declarados, `subgraph` fechados, só os IDs do rascunho), com prazo de 60 s; senão fica o montado, e a tela diz. Desativável com `--no-ai`.
*   **Filtros inteligentes**: exclui templates Helm não renderizados (`{{ }}`) e secrets SOPS encriptados. A varredura respeita o `.gitignore` (via `git ls-files`, quando há git) e ignora `dist`, `build`, `target`, `.venv`, `.next`, `.terraform`, `coverage` e `__pycache__`.
*   **Hook `context`**: fornece o Blueprint de componentes (`blueprint`), com caminhos relativos à pasta atual e com `/`. Com o argumento `infra`, acrescenta a topologia da infraestrutura (`infra`); só a ferramenta do Bard pede.

![yby atlas diagram](imagens/atlas-diagram.png)

### 🤖 Bard (Assistente IA) — v1.0.0
O **Bard** é um agente de infraestrutura que classifica a intenção da pergunta, roda as ferramentas e usa a IA para interpretar os resultados.

![yby bard: resposta com a ferramenta usada e o comando sugerido](imagens/bard-conversa.png)

*   **Modos de uso**:
    *   `yby bard` — conversa na TUI
    *   `yby bard -p "pergunta"` — responde e sai
    *   `echo "pergunta" | yby bard` — batch por pipe
    *   Fora da TUI só a resposta vai para o stdout; as etapas e os erros vão para o stderr. Sai com 1 em falha e 130 no `ctrl+c`.
*   **Abrir com uma pergunta**: `yby bard --pergunta "…"` abre a TUI com a pergunta escrita no campo, sem enviar. `--voltar <instrumento>` faz o `esc` fechar o Bard e voltar a quem o abriu (é assim que o `b` do Viz abre o Bard). `--context` e `-n/--namespace` trocam o cluster e o namespace da conversa.
*   **Memória da conversa**: as últimas trocas da sessão vão junto de cada pergunta, para "e os logs dele?" funcionar. O `/limpar` e o `/sessões` recomeçam a conversa; no batch, as perguntas da mesma entrada formam uma sessão.
*   **Ferramentas integradas** (rodadas pelo próprio Bard):
    *   `sentinel scan/investigate` — scan de segurança (chega resumido à IA) e investigação de pods (o `investigate` roda com `--no-ai` e o Bard analisa com o próprio provider)
    *   `kubectl get/logs/events/describe` — consultas só de leitura ao cluster. O `get` lista só em `wide` ou `name` (`yaml`, `json`, `jsonpath` e `go-template` são recusados, para o conteúdo dos Secrets não ir à IA); o `logs` aceita contêiner, execução anterior e `--tail` até 200 (padrão 50); o `events` filtra pelo pod quando há pod. Valores que começam com "-" são recusados em vez de virar flag do kubectl.
    *   `atlas blueprint` — topologia da infraestrutura
    *   O Sentinel e o Atlas só rodam se passarem pela verificação de confiança do core; sem ela, o `/ferramentas` diz "não confiável · rode yby plugin trust <nome>".
*   **Enriquecimento Synapstor**: busca semântica nos UKIs do projeto para dar contexto a cada pergunta (corte de relevância 0,35; `relevance_threshold` no `.yby/bard.yaml` muda o corte)
*   **Capacidades do provider**: se o provider tem ferramentas próprias (ex.: Claude Code com MCP), o Bard aproveita
*   **Ferramentas externas**: registre ferramentas próprias em YAML em `~/.yby/tools/` ou `.yby/tools/`
    *   As do projeto (`.yby/tools/`) só valem depois de `yby plugin trust .yby/tools/<arquivo>` e vencem a global de mesmo nome; sem confiança, o `/ferramentas` mostra o motivo e vale a global.
    *   A ferramenta é escolhida pelos `intents`. O `command` roda sem shell: cada `{{param}}` é um argumento inteiro (e também a env `YBY_PARAM_<NOME>`), com prazo de 2 min. Valor que começa com "-" é recusado, e valor da IA que faria o comando virar `delete namespace`, `delete clusterrole`, `drain`, `cordon`, `apply --force` ou `scale --replicas=0` é recusado ("operação bloqueada").

#### Teclas da TUI

| Tecla | Ação |
| :--- | :--- |
| `↵` | envia; no campo vazio, abre a saída da última ferramenta |
| `ctrl+j` ou `alt+enter` | nova linha |
| `↑` no campo vazio | edita a última pergunta |
| `pgup` / `pgdn` e o mouse | rolam a conversa |
| `ctrl+y` | copia o último comando sugerido (ou a saída aberta) |
| `esc` | interrompe a resposta; com `--voltar`, volta a quem abriu o Bard |
| `ctrl+c` | sai |

#### Comandos `/`

Digite `/` para abrir a lista filtrável:

![comandos / do Bard](imagens/bard-comandos.png)

| Comando | O que faz |
| :--- | :--- |
| `/sessões [id]` | lista as sessões e retoma uma |
| `/limpar` | começa uma sessão nova (o histórico fica guardado) |
| `/contexto` | mostra o que o Bard sabe: cluster, namespace, notas |
| `/ferramentas` | lista as ferramentas disponíveis (e as que não carregaram, com o motivo) |
| `/modelo` | lista os providers e os modelos de cada um |
| `/modelo <provider>` | troca o provider da sessão (ex.: `/modelo ollama`) |
| `/modelo <provider>/<modelo>` | troca provider e modelo (ex.: `/modelo claude-cli/opus`) |
| `/modelo <modelo>` | troca o modelo (ex.: `/modelo llama3.2`) |
| `/copiar` | copia a última resposta |
| `/exportar [arquivo]` | salva a conversa em Markdown no projeto |
| `/ajuda` | mostra as teclas e os comandos |

A troca de `/modelo` vale só para a sessão e aparece no cabeçalho. Os apelidos antigos (`/clear`, `/session`, `/sessions`, `/help`) valem digitados por inteiro.

#### Configuracao de IA
Ordem de prioridade configuravel via `~/.yby/config.yaml` (`ai.priority`):
1.  Ollama (local) → 2. Claude Code CLI → 3. Gemini CLI → 4. Gemini API → 5. OpenAI API → 6. Bedrock

O cabeçalho mostra o modelo do config (por exemplo "claude-cli · opus"), e o `claude-cli` e o `gemini-cli` usam esse modelo (`ai.models`, `ai.model` ou `YBY_AI_MODEL`).

> **Bedrock**: o provider Bedrock (`ai.provider: bedrock`, Converse API com streaming) só existe em binário compilado com a tag `aws`. O `yby-plugin-bard` da release sai sem ela; para usar o Bedrock no Bard, compile o plugin com `-tags aws`.

### 🛡️ Sentinel (Auditoria K8s) — v1.0.0
O **Sentinel** usa **Polaris** e **OPA** como backends de segurança, com IA para as recomendações.

![yby sentinel scan](imagens/sentinel-scan.png)

*   **Backends de segurança**:
    *   **Polaris SDK**: pod security, boas práticas, limites de recursos, probes, topologia; achados agrupados por check
    *   **OPA SDK**: políticas Rego embarcadas para RBAC e rede
    *   **Checks internos**: só rodam quando nenhum dos dois varre. O `cosign` só verifica com chave ou identidade configuradas; o que não pôde ser verificado entra como "não rodou" (`nao_rodaram` no JSON), sem virar achado.
*   **Namespace**: `-n <namespace>`; sem ele, o do ambiente pedido ao core (`yby -c <ambiente> sentinel …`), depois o do contexto do kubeconfig e, por fim, `default`.
*   **Scan**: `yby sentinel scan -n <namespace>`
    *   Achados só do namespace pedido, em colunas e em ordem fixa, com um resumo das recomendações da IA. `--no-ai` dispensa as recomendações.
    *   Uma seção por categoria, na tela e no relatório: segurança dos pods, RBAC, rede, secrets, cadeia de suprimentos, confiabilidade e eficiência.
    *   Severidade do Polaris pela categoria do check: em segurança, danger é crítico e warning é alto (médio nos checks de endurecimento, como `automountServiceAccountToken` e `notReadOnlyRootFilesystem`); em confiabilidade e eficiência, danger é médio e warning é baixo.
    *   **RBAC**: o scan de namespace só olha o RBAC que vale nele (Roles e RoleBindings do namespace, os ClusterRoles a que eles apontam e os ClusterRoleBindings com ServiceAccount do namespace). `--scope cluster` traz o RBAC do cluster todo. A allowlist ignora subjects conhecidos (`system:masters`, controllers conhecidos nos namespaces deles, plano de controle), e o que ela ignora aparece contado.
    *   **Perfis**: `-p`/`--profile` com `cis-l1`, `cis-l2`, `pci-dss` ou `soc2` deixa só os achados do perfil, de todos os motores (Polaris e OPA incluídos); a tela, o JSON e o relatório dizem o perfil e quantos achados ficaram de fora.
    *   Achado de vários recursos aparece uma vez, com a contagem ("3 recursos") e os nomes embaixo (até 5, depois "e mais N"); o JSON e o relatório trazem a lista inteira.
    *   Saída: `-o terminal|json|markdown`, com `-f <arquivo>` para gravar o json ou o markdown.
    *   No formato terminal, com achados, o relatório completo vai para `~/.yby/reports/sentinel-scan-<namespace>-<contexto>-<data>-<hora>.md` (por exemplo `sentinel-scan-payments-k3d-yby-local-2026-10-27-143005.md`): dois scans no mesmo dia não se sobrescrevem.
    *   Cluster fora do ar: erro `ERR_CLUSTER_OFFLINE` e código 1. Namespace que não existe: erro de validação, sem relatório. Com o scan feito, o código é 0 mesmo com achados críticos.
*   **Remediação**: corrige o dono do pod (Deployment, StatefulSet, DaemonSet ou CronJob) com um patch por recurso (strategic-merge), e não o pod.
    *   `yby sentinel scan -n default --fix-dry-run` mostra o plano, conferido pelo servidor sem gravar nada
    *   `--fix` pede confirmação do plano e aplica. Sem terminal na entrada, não pergunta e exige `--yes` (num script ou no CI, acrescente `--yes`)
    *   Só entram as correções seguras: `allowPrivilegeEscalation: false` e `capabilities.drop: [ALL]`. As outras ficam sem correção automática, e a tela diz quantas. Pod sem dono, ReplicaSet sem Deployment, Job solto e recursos do Argo CD são recusados com o motivo.
*   **Investigação com IA**: `yby sentinel investigate <pod> -n <namespace>`
    *   Confere a saúde do pod antes do cache e da IA; pod saudável não gasta IA (um reinício só conta se o contêiner terminou nas últimas 2 h)
    *   Coleta os logs de cada contêiner (com os da execução anterior nos que reiniciaram), os eventos e as métricas do `kubectl top`, no mesmo cluster em que o pod foi lido (até 5 s; sem `kubectl` ou sem metrics-server, segue sem elas). Tudo passa pela redação de segredos antes de ir à IA. Devolve diagnóstico, confiança, sugestão e o comando sugerido
    *   `--no-ai` só coleta: mostra o estado do pod, os eventos e o fim dos logs, já sem segredos, sem chamar a IA nem o cache
    *   Cache em `~/.yby/sentinel/cache/` (TTL 1 h), por pod (contexto, UID e reinícios) e logs; `--no-cache` pergunta à IA de novo
    *   Saída: `-o terminal|json|markdown`, com `-f <arquivo>`

![yby sentinel investigate](imagens/sentinel-investigate.png)

### 🧠 Synapstor (Gestao de Conhecimento) — v1.0.0
O **Synapstor** e o plugin de gestao de conhecimento com busca semantica, quality scoring e export multi-formato.

*   **Comandos**:
    *   `capture "texto"` — captura e estrutura conhecimento num UKI via IA
    *   `study "topico"` — busca no codigo os arquivos do topico (respeita o `.gitignore`, pula testes e goldens) e gera documentacao tecnica via IA
    *   `search "query" [--top-k N]` — busca semantica nos UKIs via embeddings (padrao 5 resultados; ficam de fora os abaixo de 0,35)
    *   `index [--full]` — indexa com embeddings os UKIs de `.synapstor/.uki` e as paginas de `docs/wiki`, um trecho por secao `##`. So entra o que mudou; `--full` apaga e recria o indice. Dois `index` ao mesmo tempo no projeto sao barrados por uma trava
    *   `quality` — avalia qualidade dos UKIs (score 0-100) pelas secoes do padrao de cada tipo
    *   `decay` — detecta UKIs desatualizados (>90 dias sem atividade git, ou com o codigo citado alterado depois da nota)
    *   `export --format <docusaurus|obsidian|markdown> --output <dir>` — export multi-formato (padrao `markdown` em `.synapstor/export/<formato>`)
*   **Formato do UKI**: frontmatter em portugues (`id`, `tipo`, `status`, `criado_em`, `atualizado_em`, `tags`), com os tipos `regra`, `decisao`, `padrao`, `metrica` e `referencia` e os status `rascunho`, `ativo` e `obsoleto`. Os UKIs antigos (frontmatter em ingles ou linhas em negrito) continuam sendo lidos, e subpastas de dominio em `.synapstor/.uki/` sao aceitas.
*   **Embeddings**: prioriza Ollama local (modelo configuravel via `ai.embedding.ollama`); depois Gemini ou OpenAI configurados em `ai.embedding`; sem eles, um modelo local que entende portugues (paraphrase-multilingual-MiniLM-L12-v2 em int8, cerca de 120 MB baixados para `~/.yby/models` no primeiro uso). O resumo do `index` e do `search` diz de onde vem os embeddings. Os CLIs claude e gemini nao geram embeddings.
*   **Indice**: fica em `.synapstor/.index/` e registra com que embeddings foi feito. Trocar de modelo ou de provider de embeddings refaz o indice sozinho no `index`; indice de outro formato ou de outro modelo faz o `search` e o Bard pedirem `yby synapstor index --full`.
*   **Hook `context`**: contribui metadados do indice para outros plugins

![yby synapstor search](imagens/synapstor-search.png)

### 📊 Viz (Observabilidade TUI) — v1.0.0
Painel do cluster ao vivo, direto pelo client-go (sem kubectl).

![yby viz: pods com o detalhe ao lado](imagens/viz-pods.png)

*   **Comando**: `yby viz`. Começa no contexto e no namespace do kubeconfig (sem namespace no contexto, todos).
    *   **Ambiente do projeto**: `yby -c staging viz` (ou `YBY_ENV=staging yby viz`) abre no kubeconfig, no contexto e no namespace do ambiente do `.yby/environments.yaml`. O `-c` vai antes de `viz`. Sem ambiente pedido, vale o current-context do kubeconfig.
    *   **Flags**: `--context` e `--kubeconfig` trocam o cluster inteiro; `-n`/`--namespace` troca só o namespace. Um contexto que o kubeconfig não tem dá `ERR_CONFIG_INVALID` antes de abrir a TUI.
*   **9 abas**: Pods, Deployments, StatefulSets, Services, Nodes, Jobs, Ingresses, ConfigMaps e Eventos, com a contagem ao vivo pelo watch do cluster. Tipo que o RBAC não deixa listar fica sem número, e a aba dele mostra "sem permissão para listar …".
*   **Lista**: problemas primeiro (pods, deployments, statefulsets, nós, jobs), por nome (services, ingresses, configmaps), eventos dos mais recentes. A linha de estado mostra o problema mais grave.
*   **Detalhe**: ao lado a partir de 120 colunas e por cima abaixo disso. Quadros de logs (avisa quando o texto é da execução anterior do contêiner e lê no máximo 1 MiB), YAML (sem `managedFields` nem a anotação `last-applied`) e eventos.

![quadro de logs do Viz](imagens/viz-logs.png)

*   **Ações** (`x`): reiniciar e escalar deployments e statefulsets, excluir com confirmação pelo nome (deployments, statefulsets, pods, jobs, services, configmaps e ingresses), copiar o nome e perguntar ao Bard. Excluir um Job leva os pods junto (propagação em segundo plano), e a exclusão só vale para o objeto que estava selecionado (confere o UID).

![menu de ações do Viz](imagens/viz-acoes.png)

#### Teclas

| Tecla | Ação |
| :--- | :--- |
| `↑` `↓` (ou `j` `k`) | mover |
| `↵` | abrir o detalhe |
| `1`–`9`, `⇥` / `⇧⇥` | trocar de aba |
| `/` | buscar por nome, enquanto digita |
| `n` | trocar o namespace (vazio: todos) |
| `f` | filtrar por status (só pods) ou por label (texto com `=`, `!`, `,` ou parênteses) |
| `l` / `y` / `e` | logs (pods), YAML e eventos do recurso |
| `x` | menu de ações |
| `b` | abre o Bard com uma pergunta sobre o recurso; o `esc` do Bard volta ao Viz |
| `r` | recarregar |
| `?` | ajuda |
| `esc` | fecha a camada de cima; sem camada, limpa os filtros |
| `q` | sai (só da lista) |
| `ctrl+c` | sai de qualquer lugar |

Só o namespace vai ao servidor; label, status e busca filtram na TUI. O mouse rola e seleciona linha e aba. As teclas antigas (`d`, `s`, `L`, `S`) avisam onde a ação foi parar; a tabela de mudanças está no [CHANGELOG](https://github.com/casheiro/yby-cli/blob/main/CHANGELOG.md).

*   **Teclado ABNT2 no Windows**: `/` e `?` digitados com AltGr funcionam.
*   **Janela pequena**: abaixo de 60×16 o Viz pede "aumente a janela" e cancela menus, confirmações e campos abertos.
*   **Credencial expirada**: quando o plugin de credencial do kubeconfig não entrega o token, a tela de erro sugere `yby cloud refresh`.

---

## 🏗️ Guia do Desenvolvedor

A arquitetura de plugins do Yby é **agnóstica à linguagem**. Seu plugin é apenas um binário que fala JSON.

### Protocolo de Comunicação

O plugin é um executável chamado `yby-plugin-<nome>` numa das pastas de plugins; para o `command` rodar, precisa ser confiável (veja **Confiança** em Gerenciando Plugins, com o que roda sem confiança). O yby fala com ele de dois jeitos:

1. **Hooks de dados** (`manifest`, `context`, `assets`): o yby envia o pedido em JSON no `STDIN` e lê a resposta JSON no `STDOUT` (`{"data": …}`, ou `{"error": "…"}` para falhar). Rodam com um ambiente reduzido (`PATH`, `HOME`, `KUBECONFIG`, proxy e poucas outras; sem credenciais) e com prazo: 3 s para o `manifest`, 30 s para o `context` e o `assets`.
2. **Hook `command`** (o usuário rodou `yby meu-plugin …`): o pedido vai na variável de ambiente `YBY_PLUGIN_REQUEST` (grande demais para uma variável, num arquivo apontado por `YBY_PLUGIN_REQUEST_FILE`), e o `STDIN`, o `STDOUT` e o `STDERR` do plugin são os do terminal. O plugin herda o ambiente do yby, e o código de saída dele vira o do yby.

#### 1. O Hook `manifest` (Handshake)
Ocorre na descoberta, a cada execução do yby. O Yby envia `{"hook": "manifest"}`.
**Sua Resposta:**
```json
{
  "data": {
    "name": "meu-plugin",
    "version": "1.0.0",
    "description": "O que o plugin faz",
    "hooks": ["command", "context"]
  }
}
```

O campo opcional `"consome_contexto": true` pede, no `command`, o contexto caro (veja abaixo). Declarar o hook `context` é **fornecer** contexto, não consumir.

#### 2. O Hook `command` (Execução)
Quando o usuário roda `yby -c staging meu-plugin scan -n payments`, o `YBY_PLUGIN_REQUEST` traz:
```json
{
  "hook": "command",
  "args": ["scan", "-n", "payments"],
  "context": {
    "project_name": "meu-app",
    "environment": "staging",
    "infra": {
      "kube_config": "/home/user/meu-app/.kube/staging.yaml",
      "kube_context": "staging",
      "namespace": "payments"
    },
    "values": { "replicas": 2 }
  }
}
```

*   **Contexto barato** (`project_name`, `environment`, `infra` e `values` do `.yby/environments.yaml`): vai a todo plugin, mas só quando o ambiente foi pedido, com `-c`/`--context` **antes** do nome do plugin (em qualquer forma, inclusive `-cstaging`) ou com `YBY_ENV`. Depois do nome, a flag é do plugin. Sem ambiente pedido, o barato não vem, e um plugin sem `consome_contexto` não recebe `context` nenhum (o `current` do `environments.yaml` não conta).
*   Antes do nome do plugin, o yby aceita só `-c`/`--context`, `--log-level` e `--log-format`; outra flag ali é erro (`ERR_VALIDATION`). Ambiente pedido que não existe também é erro.
*   Args com `-h` ou `--help` chegam sem contexto, para a ajuda abrir na hora.
*   **Contexto caro**: só quem declara `"consome_contexto": true` recebe, em `context.data`, o overview e o backlog do projeto e o que os outros plugins fornecem pelo hook `context`. Nenhum plugin nativo declara.
*   `YBY_BIN` traz o caminho do executável do yby que abriu o plugin. Um plugin que abre outro roda `$YBY_BIN <plugin> …` e passa pelo mesmo core e pela verificação de confiança.

#### 3. O Hook `context` (Fornecimento de Dados)
Permite que o plugin forneça dados ao contexto do projeto. O `yby init` roda o hook dos plugins confiáveis que o declaram, e os plugins com `consome_contexto` recebem o resultado. O **Atlas**, por exemplo, fornece o `blueprint` com os componentes do projeto.

**Payload de Entrada:**
```json
{
  "hook": "context",
  "context": { "ProjectName": "meu-app", "Environment": "", "Data": { "EXISTING_VAR": "foo" } }
}
```
O `context` é o contexto do projeto (no `yby init`, com as escolhas do assistente), com as chaves no formato dos campos Go (`ProjectName`, `Environment`, `Data` e outras).

**Sua Resposta Esperada:**
```json
{
  "data": {
    "MY_PLUGIN_VAR": "valor-injetado",
    "ANOTHER_VAR": "bar"
  }
}
```
*As chaves retornadas são mescladas em `Data`; resposta que não é um objeto fica de fora.* O pedido pode trazer `args` com o que o chamador quer (o Atlas aceita `infra`).

### Exemplos de Implementação

<details>
<summary><b>Exemplo em Bash (Simples)</b></summary>

```bash
#!/bin/bash
# Salve como yby-plugin-hello-bash, executável, numa das pastas de plugins

# Hook command: o pedido vem no ambiente e o terminal está ligado ao plugin
REQ="$YBY_PLUGIN_REQUEST"
if [ -z "$REQ" ] && [ -n "$YBY_PLUGIN_REQUEST_FILE" ]; then
    REQ=$(cat "$YBY_PLUGIN_REQUEST_FILE")
fi
if [ -n "$REQ" ]; then
    echo "Olá do Bash! Args: $(echo "$REQ" | jq -c '.args')"
    exit 0
fi

# Hooks de dados: o pedido vem no STDIN
HOOK=$(jq -r '.hook')
if [ "$HOOK" == "manifest" ]; then
    echo '{"data": {"name": "hello-bash", "version": "0.1.0", "hooks": ["command"]}}'
fi
```
</details>

<details>
<summary><b>Exemplo em Go (Estruturado)</b></summary>

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

// Estruturas do Protocolo
type Request struct {
	Hook    string                 `json:"hook"`
	Args    []string               `json:"args"`
	Context map[string]interface{} `json:"context"`
}

type Manifest struct {
	Name    string   `json:"name"`
	Version string   `json:"version"`
	Hooks   []string `json:"hooks"`
}

func main() {
	// 1. Ler o pedido: o command vem no ambiente; os hooks de dados, no STDIN
	var req Request
	var err error
	if pedido := os.Getenv("YBY_PLUGIN_REQUEST"); pedido != "" {
		err = json.Unmarshal([]byte(pedido), &req)
	} else if arquivo := os.Getenv("YBY_PLUGIN_REQUEST_FILE"); arquivo != "" {
		var dados []byte
		if dados, err = os.ReadFile(arquivo); err == nil {
			err = json.Unmarshal(dados, &req)
		}
	} else {
		err = json.NewDecoder(os.Stdin).Decode(&req)
	}
	if err != nil {
		os.Exit(1)
	}

	// 2. Roteamento
	switch req.Hook {
	case "manifest":
		json.NewEncoder(os.Stdout).Encode(map[string]interface{}{
			"data": Manifest{
				Name:    "hello-go",
				Version: "0.1.0",
				Hooks:   []string{"command"},
			},
		})
	case "command":
		fmt.Printf("Hello from Go! Args: %v\n", req.Args)
	}
}
```

Em Go, o pacote `github.com/casheiro/yby-cli/pkg/plugin/sdk` faz essa leitura (`sdk.Init()`) e entrega o contexto (`sdk.GetFullContext()`).
</details>

### Boas Práticas
*   **Logs**: Use `STDERR` para logs. Nos hooks de dados, qualquer coisa no `STDOUT` que não for JSON quebra o parser do Yby.
*   **Interatividade**: No `command`, o terminal já está ligado ao plugin (`STDIN`, `STDOUT` e `STDERR`); nos hooks de dados não há terminal, então não pergunte nada ao usuário neles.
*   **Ambiente**: Use o `infra` do contexto (kubeconfig, contexto e namespace) quando ele vier; sem ele, o usuário não pediu ambiente, e vale o current-context do kubeconfig.
