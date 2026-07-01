---
name: backend-bridge
description: >
  BACKEND BRIDGE — Conecta a sessao do Claude Code com o backend advocacia-ia (Flask/REST API). Use para consultar casos, clientes e documentos do sistema de gestao; criar ou atualizar registros; acionar analise FIRAC, geracao de peticao, chat de caso, ou analise de risco diretamente do terminal. Ative com: "consultar casos", "listar clientes", "ver processos", "backend", "advocacia-ia", "conectar sistema", "/connect-backend".
---

# Backend Bridge — Integracao Claude Code <-> advocacia-ia

> Skill de integracao. Intermedia chamadas REST entre a sessao do Claude Code e o backend advocacia-ia.

---

## 1. CONFIGURACAO DA CONEXAO

Antes de qualquer chamada, resolver a URL base do backend:

**Ordem de resolucao:**
1. Env var `ADVOCACIA_IA_URL` (ex: `https://meu-backend.app`)
2. `.env` do projeto: `Bash("grep BACKEND_URL ~/advocacia-ia/.env 2>/dev/null | cut -d= -f2")`
3. Default local: `http://localhost:5000`

**Guardar em variavel interna:** `BASE_URL=<url_resolvida>`

---

## 2. ENDPOINTS DISPONIVEIS

### Saude
| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/healthz` | Health check (status + uptime) |

### Clientes
| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/clientes/api` | Listar todos os clientes |
| POST | `/clientes/api` | Criar novo cliente |
| DELETE | `/clientes/api/<id>` | Remover cliente |

### Processos (por cliente)
| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| GET | `/processos/api/<id_cliente>` | Listar processos do cliente |
| POST | `/processos/api/<id_cliente>` | Criar novo processo |
| DELETE | `/processos/api/delete/<id_processo>` | Remover processo |

### Analise AI (por processo)
| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| POST | `/processos/ui/<id_processo>/resumo` | Gerar resumo |
| POST | `/processos/ui/<id_processo>/export/<tipo>/<formato>` | Exportar FIRAC/analise |

### Peticoes (por processo)
| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| POST | `/petitions/create` | Criar nova peticao |
| POST | `/petitions/<id>/draft` | Gerar rascunho via AI |
| POST | `/petitions/<id>/apply-firac` | Aplicar FIRAC a peticao |
| GET | `/petitions/<id>/export/docx` | Exportar para DOCX |

### Jurisprudencia (ementas KB)
| Metodo | Endpoint | Descricao |
|--------|----------|-----------|
| POST | `/inference/search_similar` | Busca semantica na KB de ementas |
| POST | `/inference/classify` | Classificar documento |

---

## 3. PROTOCOLO DE EXECUCAO

### Listagem de clientes
```bash
curl -s "${BASE_URL}/clientes/api" -H "Content-Type: application/json" | python3 -m json.tool
```

### Listagem de processos de um cliente
```bash
# Pedir o id_cliente ao usuario se nao tiver
curl -s "${BASE_URL}/processos/api/${ID_CLIENTE}" | python3 -m json.tool
```

### Busca semantica na KB de ementas
```bash
curl -s -X POST "${BASE_URL}/inference/search_similar" \
  -H "Content-Type: application/json" \
  -d "{\"query\": \"<tese_ou_tema>\", \"k\": 5}" | python3 -m json.tool
```

### Gerar rascunho de peticao via AI
```bash
curl -s -X POST "${BASE_URL}/petitions/${ID_PETICAO}/draft" \
  -H "Content-Type: application/json" \
  -d "{\"tipo\": \"inicial\", \"area\": \"civel\"}" | python3 -m json.tool
```

---

## 4. FLUXO INTERATIVO

Ao ser ativada sem argumentos especificos, apresentar menu:

```
BACKEND BRIDGE — advocacia-ia
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Conectado em: <BASE_URL>
Status: ✅ ONLINE

O que voce quer fazer?
1. Listar clientes
2. Ver processos de um cliente
3. Buscar jurisprudencia na KB
4. Gerar rascunho de peticao
5. Exportar analise FIRAC
6. Outro (descreva)
```

Para cada opcao escolhida, executar a chamada API correspondente e apresentar o resultado de forma estruturada.

---

## 5. APRESENTACAO DOS RESULTADOS

### Clientes
```
CLIENTES CADASTRADOS (N total)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ID        | Nome           | Tipo
----------|----------------|----------
a1b2c3    | Fulano de Tal   | PF
d4e5f6    | Empresa Ltda    | PJ
```

### Processos
```
PROCESSOS — Cliente: <nome> (<N> total)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ID          | CNJ                | Area    | Status
------------|--------------------|---------|---------
caso_a1b2   | 0001234-56.2024... | Civel   | Ativo
caso_c3d4   | 0009876-54.2023... | Trabalhista | Concluido
```

### Busca na KB
```
RESULTADOS DA BUSCA — "<query>"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. [Score: 0.92] <trecho_da_ementa>
   Tribunal: STJ | Processo: <numero> | Data: <data>

2. [Score: 0.87] <trecho_da_ementa>
   ...
```

---

## 6. SEGURANCA E LIMITES

1. **Nunca exibir tokens, senhas, ou conteudo de `.env`.**
2. **Confirmar antes de POST/DELETE** — sempre pedir confirmacao ao usuario antes de operacoes de escrita.
3. **Timeout de 10s** por chamada HTTP. Se timeout, reportar e sugerir verificar o backend.
4. **Dados sensíveis (LGPD):** Avisar o usuario se for copiar dados de clientes/processos para outro contexto.
5. **Auth:** Se o backend exigir token (Bearer/Cookie), perguntar ao usuario — nunca adivinhar ou hardcodar.
