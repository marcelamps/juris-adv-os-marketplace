# Mapa do Ecossistema Adv-OS

> Arquivo de contexto lido pelo plugin `connect-apps-plugin` para mapear todos os componentes do ecossistema. Edite aqui para personalizar caminhos, URLs e configuracoes locais.

---

## Plugins Adv-OS

| Plugin | Slug | Repo | Caminho local padrao |
|--------|------|------|----------------------|
| Plugin Principal (IA Combativa) | `ia-combativa-adv-os` | `marcelamps/ia-combativa-adv-os-marketplace` | `~/ia-combativa-adv-os-marketplace/ia-combativa-adv-os/` |
| Contencioso Civel | `civel-adv-os` | `marcelamps/civel-adv-os-marketplace` | `~/civel-adv-os-marketplace/civel-adv-os/` |
| Jurisprudencia | `juris-adv-os` | `marcelamps/juris-adv-os-marketplace` | `~/juris-adv-os-marketplace/juris-adv-os/` |

## Backend

| App | Repo | Caminho local | URL local | Health endpoint |
|-----|------|---------------|-----------|-----------------|
| advocacia-ia | `marcelamps/advocacia-ia` | `~/advocacia-ia/` | `http://localhost:5000` | `GET /healthz` |

**Iniciar backend:**
```bash
cd ~/advocacia-ia
pip install -r requirements.txt  # primeira vez
python manage.py runserver
```

**Variavel de ambiente para URL remota:**
```
ADVOCACIA_IA_URL=https://seu-backend.app
```

## Bibliotecas de Skills

| Biblioteca | Repo | Caminho local | Skills |
|-----------|------|---------------|--------|
| biblioteca-skills-juridicas | `marcelamps/biblioteca-skills-juridicas` | `~/biblioteca-skills-juridicas/` | 10 |
| claude-skills-advocacia | `marcelamps/claude-skills-advocacia` | `~/claude-skills-advocacia/` | 10 |
| ai-skills-hub | `marcelamps/ai-skills-hub` | `~/ai-skills-hub/` | 45 |

## Hub de Prompts

| Biblioteca | Repo | Caminho local | Prompts |
|-----------|------|---------------|---------|
| biblioteca-prompts-juridicos | `marcelamps/biblioteca-prompts-juridicos` | `~/biblioteca-prompts-juridicos/` | 41 |

## Plugin Connect-Apps (este plugin)

| Campo | Valor |
|-------|-------|
| Nome | `connect-apps-plugin` |
| Versao | `0.1.0` |
| Caminho local | `~/connect-apps-plugin/` |
| Branch de dev | `claude/connect-apps-plugin-hrc3zm` |

---

## Capacidades por Plugin (referencia rapida)

### ia-combativa-adv-os
- Onboarding COWORK (`/start`)
- Orquestracao geral (`firm-master`)
- Estado-Maior: estrategia, analise trilateral, jurisprudencia estrategica
- Suprema Corte R1-R4 (auditoria de entrega)
- Areas: empresarial, societario, tributario, trabalhista, criminal, familia, LGPD...

### civel-adv-os
- Contencioso civel completo (`civel-master`)
- CPC/2015 + CC/2002 + reformas 2024
- 64 skills: da triagem ao transito em julgado
- Foco: procedimento comum, tutelas, recursos, execucao, acoes especiais

### juris-adv-os
- Busca em portais oficiais (STF, STJ, TRFs, TJs)
- Validacao anti-alucinacao via WebFetch real
- Auditoria pre-envio (3D: inteiro teor + link + nexo)
- Entry point: `/juris <tese>`

### advocacia-ia (backend Flask/PostgreSQL)
- Gestao de clientes e processos
- Upload e indexacao de documentos (PDF, audio, video, imagem)
- Chat por caso com RAG (LangChain + Chroma/pgvector)
- FIRAC automatico, analise de risco, proximos passos
- Geracao de peticao com IA
- KB de jurisprudencia/ementas com busca semantica
- DJE monitoring e push notifications

---

## Configuracao Local (personalize aqui)

```yaml
# Copie e ajuste conforme seu ambiente

backend_url: "http://localhost:5000"         # ou sua URL remota
cowork_path: "~/COWORK"                       # pasta COWORK configurada no /start
skills_install_path: "~/.claude/skills"       # onde instalar skills permanentemente
```
