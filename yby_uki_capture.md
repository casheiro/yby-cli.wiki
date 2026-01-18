## yby uki capture

Captura conhecimento e gera arquivos UKI via IA

### Synopsis

Analisa uma descrição em linguagem natural e gera artefatos de governança (Markdown)
dentro do diretório .synapstor/.uki/.

Exemplo:
  yby uki capture "Precisamos de uma política de retenção de logs de 30 dias para compliance PCI-DSS"
  yby uki capture --file minutas/reuniao-seguranca.txt

```
yby uki capture [description] [flags]
```

### Options

```
      --ai-provider string   Forçar provedor de IA (ollama, gemini, openai)
  -h, --help                 help for capture
```

### Options inherited from parent commands

```
  -c, --context string   Define o contexto de execução (ex: local, staging, prod)
```

### SEE ALSO

* [yby uki](yby_uki.md)	 - Gerencia Unidades de Conhecimento Interligada (UKIs)

