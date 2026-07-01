# connect-apps-plugin

Plugin Claude Code que conecta todo o ecossistema Adv-OS — bridge entre os plugins de advocacia com IA, o backend de gestao processual e as bibliotecas de skills juridicas.

## O que faz

| Funcao | Comando / Skill |
|--------|-----------------|
| Painel de saude do ecossistema | `/connect-status` |
| Consultar backend advocacia-ia | `/connect-backend` |
| Sincronizar bibliotecas de skills | `/sync-skills` |
| Rotear tarefas entre plugins | `cross-plugin-router` (passiva) |

## Apps conectados

- **[ia-combativa-adv-os](https://github.com/marcelamps/ia-combativa-adv-os-marketplace)** — Orquestrador principal (firm-master + Estado-Maior + Suprema Corte)
- **[civel-adv-os](https://github.com/marcelamps/civel-adv-os-marketplace)** — Contencioso civel completo (64 skills, CPC/2015 + CC/2002)
- **[juris-adv-os](https://github.com/marcelamps/juris-adv-os-marketplace)** — Busca e validacao de jurisprudencia anti-alucinacao
- **[advocacia-ia](https://github.com/marcelamps/advocacia-ia)** — Backend Flask: clientes, processos, documentos, FIRAC, peticoes, DJE
- **[biblioteca-skills-juridicas](https://github.com/marcelamps/biblioteca-skills-juridicas)** — 10 skills de metodo juridico
- **[claude-skills-advocacia](https://github.com/marcelamps/claude-skills-advocacia)** — 10 skills de conteudo e gestao
- **[ai-skills-hub](https://github.com/marcelamps/ai-skills-hub)** — Hub central com 45 skills multi-agente

## Instalacao

```bash
# Clone o plugin
git clone https://github.com/marcelamps/connect-apps-plugin ./connect-apps-plugin

# Use com Claude Code
claude --plugin-dir ./connect-apps-plugin
```

Ou adicione via configuracao do Claude Code:
```
Settings > Plugins > Add Plugin > ./connect-apps-plugin
```

## Uso rapido

```
/connect-status            # ver estado de todos os apps
/connect-backend           # acessar casos e clientes do backend
/sync-skills --list        # ver catalogo de skills disponiveis
/sync-skills --import pesquisa-jurisprudencial
```

## Estrutura do plugin

```
connect-apps-plugin/
├── .claude-plugin/plugin.json   # Manifest
├── skills/
│   ├── ecosystem-status/        # Verificador de saude
│   ├── backend-bridge/          # Bridge com advocacia-ia API
│   ├── skill-library-sync/      # Sync de bibliotecas
│   └── cross-plugin-router/     # Roteamento entre plugins
├── hooks/hooks.json             # SessionStart
├── commands/                    # /connect-status, /connect-backend, /sync-skills
└── context/ecosystem-map.md     # Mapa de apps e caminhos (edite aqui)
```

## Personalizacao

Edite `context/ecosystem-map.md` para ajustar:
- Caminhos locais dos plugins e apps
- URL do backend (local ou remoto)
- Pasta COWORK configurada

## Licenca

MIT
