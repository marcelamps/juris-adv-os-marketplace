---
name: ecosystem-status
description: >
  ECOSYSTEM STATUS — Verifica o estado de saude de todo o ecossistema Adv-OS. Use quando o usuario perguntar sobre status dos plugins, estado do backend, apps conectados, ou ao iniciar uma sessao para fazer um checkup do ecossistema. Ative tambem com: "status do ecossistema", "checar plugins", "estado do sistema", "quais apps estao ativos", "backend funcionando", "connect-status".
---

# Ecosystem Status — Verificador de Saude do Ecossistema Adv-OS

> Skill de auditoria. Verifica o estado de todos os apps do ecossistema e apresenta um painel consolidado.

---

## 1. MAPA DO ECOSSISTEMA

Verificar a existencia e estado dos seguintes componentes (caminhos relativos ao diretorio home do usuario ou conforme configurado em `context/ecosystem-map.md`):

### Plugins Adv-OS
| Plugin | Slug | Caminho padrao |
|--------|------|----------------|
| Plugin Principal | `ia-combativa-adv-os` | `~/ia-combativa-adv-os-marketplace/ia-combativa-adv-os/` |
| Contencioso Civel | `civel-adv-os` | `~/civel-adv-os-marketplace/civel-adv-os/` |
| Jurisprudencia | `juris-adv-os` | `~/juris-adv-os-marketplace/juris-adv-os/` |

### Backend
| App | Caminho padrao | Health endpoint |
|-----|----------------|-----------------|
| advocacia-ia | `~/advocacia-ia/` | `http://localhost:5000/healthz` |

### Bibliotecas de Skills
| Biblioteca | Caminho padrao |
|-----------|----------------|
| biblioteca-skills-juridicas | `~/biblioteca-skills-juridicas/` |
| claude-skills-advocacia | `~/claude-skills-advocacia/` |
| ai-skills-hub | `~/ai-skills-hub/` |

---

## 2. PROTOCOLO DE VERIFICACAO

### PASSO 1 — Verificar plugins Adv-OS instalados

Para cada plugin, checar:
1. Se o diretorio existe: `Bash("ls <caminho>/.claude-plugin/plugin.json")`
2. Ler o `plugin.json` para confirmar nome e versao
3. Contar skills disponíveis: `Bash("ls <caminho>/skills/ | wc -l")`

Resultado esperado por plugin:
```
✅ ia-combativa-adv-os v0.1.0 — 24 skills
✅ civel-adv-os v1.0.0 — 64 skills
✅ juris-adv-os v0.1.0 — 4 skills
```

### PASSO 2 — Verificar backend advocacia-ia

1. Checar se o processo esta rodando: `Bash("curl -s -o /dev/null -w '%{http_code}' http://localhost:5000/healthz 2>/dev/null || echo 'offline'")`
2. Se offline, checar se o diretorio existe e se ha um `.env` ou `config.py` com URL do backend remoto

Resultado esperado:
```
✅ Backend: ONLINE (uptime: Xs)
❌ Backend: OFFLINE (rode: cd ~/advocacia-ia && python manage.py runserver)
⚠️  Backend: REMOTO em https://<url>
```

### PASSO 3 — Verificar bibliotecas de skills

Para cada biblioteca:
1. Checar se o diretorio existe
2. Contar skills disponíveis: `Bash("ls <caminho>/skills/ | wc -l")`
3. Verificar se ha updates pendentes: `Bash("git -C <caminho> status --porcelain 2>/dev/null || echo 'nao-git'")`

### PASSO 4 — Verificar COWORK do usuario

Checar se ha um COWORK configurado (persona + state):
1. Tentar: `Bash("cat ${COWORK_PERSONA} 2>/dev/null | head -5 || echo 'sem-persona'")`
2. Buscar `cowork-state.json` em `.dev-adv/`

---

## 3. PAINEL DE SAUDE (OUTPUT ESPERADO)

```
╔══════════════════════════════════════════════════════╗
║         ECOSSISTEMA ADV-OS — STATUS GERAL            ║
╚══════════════════════════════════════════════════════╝

PLUGINS ADV-OS
━━━━━━━━━━━━━━
✅ ia-combativa-adv-os  v0.1.0   24 skills  [ATIVO]
✅ civel-adv-os          v1.0.0   64 skills  [ATIVO]
✅ juris-adv-os          v0.1.0    4 skills  [ATIVO]

BACKEND
━━━━━━━
✅ advocacia-ia          ONLINE    uptime: 142s

BIBLIOTECAS
━━━━━━━━━━━
✅ biblioteca-skills-juridicas   10 skills
✅ claude-skills-advocacia       10 skills
✅ ai-skills-hub                 45 skills

COWORK DO USUARIO
━━━━━━━━━━━━━━━━━
✅ Persona configurada: <firm_name>
✅ Areas ativas: <N>

ACOES SUGERIDAS
━━━━━━━━━━━━━━━
→ /connect-backend — Consultar casos e clientes no backend
→ /sync-skills     — Importar skills das bibliotecas
→ /connect-status  — Atualizar este painel
```

---

## 4. DIAGNOSTICO DE PROBLEMAS

Se qualquer componente estiver com ❌:

### Plugin ausente
```
Clonar o repositorio marketplace e instalar o plugin no Claude Code:
  git clone https://github.com/<org>/<repo>-marketplace <caminho>
  # Depois: Settings > Plugins > Add Plugin > <caminho>/plugin.json
```

### Backend offline
```
cd ~/advocacia-ia
pip install -r requirements.txt  # se primeira vez
python manage.py runserver        # ou: flask run
```

### Biblioteca desatualizada
```
git -C ~/biblioteca-skills-juridicas pull origin main
git -C ~/claude-skills-advocacia pull origin main
```

### COWORK nao configurado
```
Instale o plugin ia-combativa-adv-os e rode /start para configurar seu workspace COWORK.
```

---

## 5. REGRAS DESTA SKILL

1. **Nao inventar status.** Sempre checar de verdade via Bash/Read antes de reportar.
2. **Nao expor credenciais.** Se encontrar `.env` ou `config.py`, NAO exibir tokens/senhas.
3. **Diagnostico acionavel.** Cada ❌ deve ter uma acao clara para resolver.
4. **Ser rapido.** Verificacoes em paralelo quando possivel. Timeout de 3s por verificacao.
