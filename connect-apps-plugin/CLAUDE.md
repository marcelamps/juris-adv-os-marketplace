# CLAUDE.md — connect-apps-plugin

> Plugin de conexao e orquestracao do ecossistema Adv-OS. Ler ao retomar trabalho neste repositorio.

---

## Identidade do Plugin

- **Nome:** `connect-apps-plugin`
- **Versao:** `0.1.0`
- **Tipo:** plugin Claude Code (`--plugin-dir`)
- **Funcao:** Bridge e orquestrador entre todos os apps do ecossistema Adv-OS
- **Branch de dev:** `claude/connect-apps-plugin-hrc3zm`

---

## O Que Este Plugin Faz

Este plugin **nao substitui** os outros plugins Adv-OS. Ele os **conecta**:

1. **Diagnostico do ecossistema** — `/connect-status` verifica o estado de todos os apps
2. **Bridge com backend** — `/connect-backend` acessa a API REST do advocacia-ia
3. **Sync de bibliotecas** — `/sync-skills` importa skills de biblioteca-skills-juridicas e claude-skills-advocacia
4. **Roteamento de tarefas** — `cross-plugin-router` decide qual plugin acionar para cada tipo de tarefa

---

## Estrutura

```
connect-apps-plugin/
├── .claude-plugin/
│   └── plugin.json              # Manifest oficial
├── skills/
│   ├── ecosystem-status/        # Verificador de saude do ecossistema
│   │   └── SKILL.md
│   ├── backend-bridge/          # Integracao com advocacia-ia API
│   │   └── SKILL.md
│   ├── skill-library-sync/      # Sync de bibliotecas de skills
│   │   └── SKILL.md
│   └── cross-plugin-router/     # Roteamento entre plugins Adv-OS
│       └── SKILL.md
├── hooks/
│   └── hooks.json               # SessionStart: anuncia conectividade
├── commands/
│   ├── connect-status.md        # /connect-status
│   ├── connect-backend.md       # /connect-backend
│   └── sync-skills.md           # /sync-skills
├── context/
│   └── ecosystem-map.md         # Mapa de todos os apps e caminhos
├── scripts/                     # Scripts auxiliares (expansao futura)
├── CLAUDE.md                    # Este arquivo
└── README.md                    # Documentacao publica
```

---

## Comandos Disponiveis

| Comando | Skill acionada | Descricao |
|---------|---------------|-----------|
| `/connect-status` | `ecosystem-status` | Painel de saude de todo o ecossistema |
| `/connect-backend` | `backend-bridge` | Conectar e operar o backend advocacia-ia |
| `/sync-skills` | `skill-library-sync` | Sync de skills das bibliotecas juridicas |

**Skill passiva (sem comando):**
- `cross-plugin-router` — ativada automaticamente quando uma tarefa juridica precisa ser roteada entre plugins

---

## Repos Conectados

| App | Repo GitHub |
|-----|-------------|
| ia-combativa-adv-os | `marcelamps/ia-combativa-adv-os-marketplace` |
| civel-adv-os | `marcelamps/civel-adv-os-marketplace` |
| juris-adv-os | `marcelamps/juris-adv-os-marketplace` |
| advocacia-ia | `marcelamps/advocacia-ia` |
| biblioteca-skills-juridicas | `marcelamps/biblioteca-skills-juridicas` |
| claude-skills-advocacia | `marcelamps/claude-skills-advocacia` |
| ai-skills-hub | `marcelamps/ai-skills-hub` |

Mapa detalhado com caminhos locais e endpoints: `context/ecosystem-map.md`.

---

## Regras Inviolaveis

1. **Este plugin NAO duplica funcoes dos outros plugins.** Ele roteia e conecta — nao reescreve skills que ja existem.
2. **Nao expor credenciais.** Qualquer leitura de `.env` ou `config.py` deve filtrar tokens/senhas.
3. **Confirmar antes de escrita.** Toda operacao de POST/DELETE no backend ou instalacao de skill requer confirmacao do usuario.
4. **Diagnostico sempre acionavel.** Todo erro deve ter instrucao clara de resolucao.
5. **LGPD.** Dados de clientes e processos nao saem do backend sem ciencia do usuario.

---

## Padroes de Codigo

- Skills em formato `SKILL.md` com frontmatter YAML (padrao Anthropic)
- Comandos em `.md` com frontmatter `description` e `allowed-tools`
- Hooks em `hooks/hooks.json` (formato Claude Code nativo)
- Sem `render.py` nem templates — este plugin e estatico por design

---

## Checklist de Retomada

```
- [ ] Ler context/ecosystem-map.md para ver o mapa atual
- [ ] git status / git log -5
- [ ] Confirmar que os caminhos em ecosystem-map.md correspondem ao ambiente atual
- [ ] Testar /connect-status para verificar que todas as verificacoes funcionam
```

---

**Ultima atualizacao:** 2026-07-01 (bootstrap inicial do plugin)
