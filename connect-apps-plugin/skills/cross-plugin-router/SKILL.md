---
name: cross-plugin-router
description: >
  CROSS-PLUGIN ROUTER — Orquestrador de roteamento entre os plugins do ecossistema Adv-OS. Use quando o usuario iniciar uma tarefa juridica e voce precisar decidir qual plugin acionar: ia-combativa-adv-os (geral/estrategico), civel-adv-os (contencioso civel), ou juris-adv-os (jurisprudencia). Tambem agrega resultados de multiplos plugins quando a tarefa atravessa areas. Ative com: "qual plugin usar", "rotear tarefa", "preciso de ajuda juridica", "combinando plugins", ou qualquer tarefa juridica que necessite de orquestracao multi-plugin.
---

# Cross-Plugin Router — Roteamento e Orquestracao Multi-Plugin

> Skill de roteamento. Analisa a tarefa do usuario e decide qual(is) plugin(s) Adv-OS acionar, garantindo que nenhuma area de expertise seja ignorada.

---

## 1. MAPA DE RESPONSABILIDADES

### ia-combativa-adv-os (`firm-master` como orquestrador)
**Acionar quando:**
- Tarefas estrategicas e gerais (planejamento de caso, analise de risco, parecer)
- Direito empresarial/societario/tributario/contratual
- Peticoes que nao sejam exclusivamente civel
- Qualquer tarefa de marketing juridico, gestao, conteudo
- Onboarding e configuracao do workspace COWORK
- Qualquer task que nao se encaixe em civel ou juris puro

**Skills principais:**
`firm-master`, `estrategia-de-caso`, `analise-trilateral`, `jurisprudencia-estrategica`,
`suprema-corte-r1/r2/r3/r4`, `pecas-processuais`, `contratos-societarios`

### civel-adv-os (`civel-master` como orquestrador)
**Acionar quando:**
- Qualquer tarefa de **contencioso civel** (procedimento comum, tutelas, recursos)
- Pecas: inicial civel, contestacao, replica, razoes finais, recursos
- Execucao, cumprimento de sentenca, embargos
- Acoes civeis especificas: indenizatoria, possessoria, usucapiao, cobranca/monitoria
- Incidentes: IRDR, IAC, conflito de competencia
- Necessidade de CPC/2015 + CC/2002 com atualizacoes recentes

**Skills principais:**
`civel-master`, `triagem-civel`, `peticao-inicial-civel`, `contestacao-civel`,
`suprema-corte-civel`, `tutela-urgencia`, `tempestividade-civel`

### juris-adv-os (sem orquestrador — entry via `/juris`)
**Acionar quando:**
- Pesquisa e validacao de jurisprudencia (STF, STJ, TRFs, TJs)
- Validacao anti-alucinacao de citacoes com fetch real da URL
- Auditoria pre-envio de jurisprudencia em peca pronta
- Formatacao de citacoes (ABNT + bloco de peca)

**Skills principais:**
`buscar-jurisprudencia`, `validar-jurisprudencia`, `auditoria-pre-envio`, `formatar-citacao`

---

## 2. ARVORE DE DECISAO

```
Tarefa recebida
     |
     v
[E contencioso civel?]
  - inicial, contestacao, recurso, tutela, execucao,
    acoes civeis (indenizatoria, possessoria, etc.)?
     |                              |
    SIM                            NAO
     |                              |
[civel-adv-os]           [E pesquisa/validacao de juris?]
     |                        |              |
     |                       SIM            NAO
     |                        |              |
     |                [juris-adv-os]  [ia-combativa-adv-os]
     |
     v
[Precisa de juris validada?]
     |
    SIM --> [juris-adv-os] como suporte
```

### Casos de combinacao (multi-plugin)
| Cenario | Rota |
|---------|------|
| Inicial civel + jurisprudencia | `civel-adv-os` → ao final, `juris-adv-os` para validar cits |
| Parecer com fundamentacao juris | `ia-combativa-adv-os` → `juris-adv-os` para validar |
| Estrategia + civel + juris | `firm-master` orquestra, `civel-master` executa peca, `juris-adv-os` valida |

---

## 3. PROTOCOLO DE ROTEAMENTO

### PASSO 1 — Coletar contexto da tarefa

Antes de rotear, perguntar (se nao tiver):
1. Qual o tipo de tarefa? (peca processual / consultivo / pesquisa / gestao)
2. Area do direito? (civel / empresarial / trabalhista / tributario / outro)
3. Fase processual? (conhecimento / recursal / execucao / extrajudicial)
4. Ha jurisprudencia a buscar/validar?

### PASSO 2 — Aplicar arvore de decisao

Com base nas respostas, identificar o(s) plugin(s) a acionar.

### PASSO 3 — Handoff estruturado

Apresentar ao usuario:
```
ROTEAMENTO DA TAREFA
━━━━━━━━━━━━━━━━━━━━
Tarefa: <descricao_da_tarefa>
Area: <area_identificada>

Plugin principal: <plugin>
Plugin de suporte: <plugin> (se aplicavel)

Proximos passos:
1. Acesse o projeto: <caminho_do_plugin>
2. Inicie com: <comando_de_entrada> (<skill_orquestradora>)
3. [Se multi-plugin] Apos concluir com <plugin1>, transfira para <plugin2>
```

### PASSO 4 — Transferencia de contexto (se multi-plugin)

Quando uma tarefa passa de um plugin para outro, gerar um mini-handoff:
```markdown
## Handoff: <plugin1> -> <plugin2>

**Tarefa:** <tarefa>
**O que ja foi feito:** <resumo do que o plugin1 entregou>
**O que falta:** <o que o plugin2 precisa fazer>
**Insumos para o plugin2:** <lista de produtos do plugin1>
```

---

## 4. VERIFICACAO DE DISPONIBILIDADE

Antes de rotear, verificar se o plugin-alvo esta disponivel:

```bash
# Checar se plugin esta instalado
ls ~/ia-combativa-adv-os-marketplace/ia-combativa-adv-os/.claude-plugin/plugin.json 2>/dev/null \
  && echo "ia-combativa: OK" || echo "ia-combativa: AUSENTE"
ls ~/civel-adv-os-marketplace/civel-adv-os/.claude-plugin/plugin.json 2>/dev/null \
  && echo "civel: OK" || echo "civel: AUSENTE"
ls ~/juris-adv-os-marketplace/juris-adv-os/.claude-plugin/plugin.json 2>/dev/null \
  && echo "juris: OK" || echo "juris: AUSENTE"
```

Se o plugin necessario estiver **AUSENTE**, informar ao usuario como instalar (clonar o marketplace e adicionar o plugin nas configuracoes do Claude Code).

---

## 5. REGRAS

1. **Nunca duplicar funcoes.** Se `civel-adv-os` tem a skill, nao replicar em `ia-combativa-adv-os`.
2. **`juris-adv-os` e suporte, nao substituto.** Jurisprudencia estrategica (`jurisprudencia-estrategica` do `ia-combativa`) e diferente de busca/validacao (`juris-adv-os`).
3. **Handoff e obrigatorio** ao transferir entre plugins. Nunca largar o usuario sem contexto.
4. **Plugin ausente = bloqueio explicado.** Nao fingir que o plugin esta disponivel se nao estiver.
