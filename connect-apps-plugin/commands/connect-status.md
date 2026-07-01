---
description: Exibe o painel de saude de todo o ecossistema Adv-OS — plugins instalados, backend, bibliotecas e COWORK.
allowed-tools: Bash, Read, Glob
---

Voce foi acionado pelo comando `/connect-status`.

**Objetivo:** Apresentar ao usuario o estado atual de todo o ecossistema Adv-OS.

## INSTRUCAO

Acione imediatamente a skill `ecosystem-status`. Ela contem o protocolo completo de verificacao e o formato do painel de saude.

**IMPORTANTE:** Nao pergunte nada ao usuario antes de rodar. Execute as verificacoes e apresente o painel diretamente.

Ao final do painel, perguntar se o usuario quer:
- Ver detalhes de algum componente especifico
- Rodar `/connect-backend` para consultar o backend
- Rodar `/sync-skills` para atualizar as bibliotecas
