---
description: Conecta ao backend advocacia-ia para consultar casos, clientes, documentos e acionar operacoes de IA (FIRAC, peticoes, busca semantica).
allowed-tools: Bash, Read
argument-hint: [listar-clientes] [processos <id_cliente>] [buscar-juris <tese>] [rascunho <id_peticao>]
---

Voce foi acionado pelo comando `/connect-backend`.

Argumento recebido: `$ARGUMENTS`

**Objetivo:** Conectar ao backend advocacia-ia e executar a operacao solicitada.

## INSTRUCAO

Acione a skill `backend-bridge`. Ela contem:
- Como resolver a URL do backend
- Todos os endpoints disponiveis
- O fluxo interativo se nenhum argumento for passado
- Como apresentar os resultados

### Mapeamento de argumentos

- Sem argumento → fluxo interativo (menu de opcoes)
- `listar-clientes` → GET /clientes/api
- `processos <id>` → GET /processos/api/<id>
- `buscar-juris <tese>` → POST /inference/search_similar
- `rascunho <id>` → POST /petitions/<id>/draft

Passe o argumento como contexto ao acionar a skill `backend-bridge`.
