---
description: Sincroniza e importa skills das bibliotecas juridicas (biblioteca-skills-juridicas, claude-skills-advocacia) para uso na sessao ou instalacao permanente.
allowed-tools: Bash, Read, Write, Glob, Grep
argument-hint: [--list] [--update] [--import <nome-da-skill>] [--search <palavra-chave>]
---

Voce foi acionado pelo comando `/sync-skills`.

Argumento recebido: `$ARGUMENTS`

**Objetivo:** Gerenciar o catalogo de skills juridicas das bibliotecas do ecossistema.

## INSTRUCAO

Acione a skill `skill-library-sync`. Ela contem o catalogo completo e os protocolos de sync.

### Mapeamento de argumentos

- Sem argumento → menu interativo de selecao
- `--list` → listar todas as skills disponiveis em todas as bibliotecas
- `--update` → git pull em todas as bibliotecas e reportar novidades
- `--import <nome>` → importar skill especifica pelo nome
- `--search <palavra>` → buscar skills por palavra-chave no nome e descricao

### Comportamento para `--list`

Apresentar tabela consolidada:
```
CATALOGO DE SKILLS JURIDICAS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Fonte: biblioteca-skills-juridicas (10 skills)
  - peticao-final | analise-autos | revisao-peticao | ...

Fonte: claude-skills-advocacia (10 skills)
  - juridico-content-strategy | oab-compliance-review | ...

Fonte: ai-skills-hub/all-skills (45 skills)
  - [lista abreviada das categorias]

Total: 65 skills disponiveis
```

### Comportamento para `--import <nome>`

1. Localizar a skill pelo nome nas bibliotecas
2. Ler o `SKILL.md`
3. Perguntar ao usuario:
   a. Usar so nesta sessao (incorporar ao contexto)
   b. Instalar permanentemente em `.claude/skills/<nome>/`
   c. Cancelar
4. Executar a opcao escolhida
