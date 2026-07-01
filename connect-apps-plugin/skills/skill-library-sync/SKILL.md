---
name: skill-library-sync
description: >
  SKILL LIBRARY SYNC — Sincroniza e importa skills das bibliotecas juridicas (biblioteca-skills-juridicas, claude-skills-advocacia) para uso na sessao atual ou para instalacao via ai-skills-hub. Use quando o usuario quiser adicionar skills das bibliotecas, descobrir skills disponiveis, importar uma skill especifica, ou manter as bibliotecas atualizadas. Ative com: "sync skills", "importar skill", "sincronizar bibliotecas", "quais skills existem", "/sync-skills", "atualizar skills".
---

# Skill Library Sync — Sincronizacao de Bibliotecas de Skills Juridicas

> Skill de gerenciamento. Cataloga, sincroniza e importa skills das bibliotecas juridicas do ecossistema.

---

## 1. CATALOGO DE FONTES

### biblioteca-skills-juridicas (10 skills)
**Caminho:** `~/biblioteca-skills-juridicas/skills/`
**Foco:** Skills de metodo juridico e gestao processual

| Skill | Funcao |
|-------|--------|
| `peticao-final` | Peticoes completas em DOCX |
| `analise-autos` | Analise de pecas, autos e documentos |
| `revisao-peticao` | Revisao pre-protocolo com veredicto |
| `analise-provas` | Forca probatoria, lacunas, risco adversarial |
| `analise-contrato` | Auditoria de contratos brasileiros |
| `pesquisa-jurisprudencial` | Pesquisa e validacao de jurisprudencia |
| `validar-tese` | Teste de solidez de teses e estrategias |
| `marketing-juridico` | Marketing com filtro OAB/LGPD |
| `session-handoff` | Handoff Markdown para retomar sessao |
| `find-skills` | Descobrir e avaliar outras skills |

### claude-skills-advocacia (10 skills)
**Caminho:** `~/claude-skills-advocacia/`
**Foco:** Conteudo juridico, compliance OAB, marketing e gestao

| Skill | Funcao |
|-------|--------|
| `juridico-content-strategy` | Estrategia editorial e calendario juridico |
| `oab-compliance-review` | Revisao de publicidade juridica (RES. 49/2003) |
| `legal-accuracy-review` | Checagem de precisao juridica e fontes |
| `multichannel-repurposing` | Adaptacao de conteudo para multicanal |
| `labor-law-business-content` | Conteudo trabalhista empresarial |
| `digital-law-lgpd-ai-content` | Direito digital, LGPD, IA e contratos tech |
| `case-law-to-content` | Decisoes e acordaos em conteudo |
| `visual-law-legal-design` | Visual Law, quadros, fluxos, one-pagers |
| `business-tech-contract-review` | Revisao de contratos tech e empresariais |
| `legal-ops-ai-management` | Gestao de escritorio com IA |

### ai-skills-hub (45 skills no hub central)
**Caminho:** `~/ai-skills-hub/`
**Foco:** Hub central multi-agente (Claude, Codex, Qwen, Gemini)

---

## 2. PROTOCOLO DE SYNC

### PASSO 1 — Verificar estado das bibliotecas

```bash
# Para cada biblioteca, verificar commits pendentes
for dir in ~/biblioteca-skills-juridicas ~/claude-skills-advocacia ~/ai-skills-hub; do
  echo "=== $dir ==="
  git -C "$dir" log --oneline -3 2>/dev/null || echo "Nao e repositorio git"
  git -C "$dir" status --short 2>/dev/null
done
```

### PASSO 2 — Listar skills disponiveis

```bash
# biblioteca-skills-juridicas
ls ~/biblioteca-skills-juridicas/skills/

# claude-skills-advocacia (estrutura plana — cada dir e uma skill)
ls ~/claude-skills-advocacia/ | grep -v -E "^(dist|docs|LICENSE|README|INSTALL)"

# ai-skills-hub
ls ~/ai-skills-hub/all-skills/ 2>/dev/null || ls ~/ai-skills-hub/skills/ 2>/dev/null
```

### PASSO 3 — Importar skill especifica

Para importar uma skill para uso na sessao atual:

```bash
# Ler SKILL.md da skill alvo
SKILL_PATH="~/biblioteca-skills-juridicas/skills/<nome-da-skill>/SKILL.md"
cat "$SKILL_PATH"
```

Depois, apresentar o conteudo e perguntar ao usuario se quer:
- (a) Usar a skill nesta sessao (ler e incorporar ao contexto)
- (b) Copiar para `.claude/skills/` para instalacao permanente
- (c) Registrar no ai-skills-hub via `manage-skills.ps1 enable-global`

### PASSO 4 — Atualizar bibliotecas

```bash
for dir in ~/biblioteca-skills-juridicas ~/claude-skills-advocacia; do
  echo "Atualizando $dir..."
  git -C "$dir" pull origin main 2>/dev/null || echo "Pull falhou ou nao e git"
done
```

---

## 3. SELECAO INTERATIVA

Ao ser ativada sem argumentos, apresentar menu:

```
SKILL LIBRARY SYNC
━━━━━━━━━━━━━━━━━━
Bibliotecas disponíveis:
  A) biblioteca-skills-juridicas  (10 skills — metodo juridico)
  B) claude-skills-advocacia      (10 skills — conteudo e gestao)
  C) ai-skills-hub                (45 skills — multi-agente)

Opcoes:
  1. Ver catalogo completo de uma biblioteca
  2. Importar skill especifica para esta sessao
  3. Copiar skill para instalacao permanente
  4. Atualizar todas as bibliotecas (git pull)
  5. Buscar skill por palavra-chave

Escolha (A/B/C + 1-5):
```

### Busca por palavra-chave
Se o usuario quiser buscar por tema:
```bash
grep -r "<palavra_chave>" ~/biblioteca-skills-juridicas/skills/ ~/claude-skills-advocacia/ \
  --include="SKILL.md" -l 2>/dev/null
```

---

## 4. COMPATIBILIDADE

Skills das bibliotecas seguem o formato Anthropic (`SKILL.md` com frontmatter YAML).
- `biblioteca-skills-juridicas`: formato nativo Anthropic ✅
- `claude-skills-advocacia`: verificar se tem `SKILL.md` na raiz da pasta ✅
- `ai-skills-hub/all-skills/`: verificar formato por skill (pode ser `.md` simples ou com frontmatter)

---

## 5. REGRAS

1. **Nao modificar as bibliotecas-fonte.** Apenas ler. Escrita somente no destino do usuario.
2. **Confirmar antes de instalar** — qualquer copia para `.claude/skills/` ou hub requer confirmacao.
3. **Preservar atribuicao.** Ao copiar uma skill, manter o `author` do frontmatter original.
4. **LGPD:** Nao incluir dados de clientes ou processos reais nas skills exportadas.
