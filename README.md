# Red Team Defensivo — Padrão de Rodadas (`v0.5-beta`)

> **Status:** em desenvolvimento (**beta**, pré-`v1.0`). A metodologia e os adaptadores ainda podem evoluir conforme testes práticos em diferentes modelos.

Metodologia e prompt padrão para execuções de **rodadas Red Team defensivas** (somente leitura e observação) em sites, aplicações web, APIs e ferramentas CLI/MCP próprias.

> **Finalidade deste repositório:** versionar exclusivamente a metodologia e os templates. **Nunca** commite relatórios de alvos reais, sessões, tokens ou credenciais aqui.

> **O que é e o que não é:** uma revisão defensiva feita por vários papéis (personas), para o **dono** revisar os **próprios** sites e sistemas. Não é um teste de invasão: nada é atacado, explorado ou alterado. Use só em alvos seus ou com autorização por escrito do dono.

---

## Começo rápido

1. Leia [configuracao.md](configuracao.md) e defina a pasta de saída (`<SAIDA>`). O cofre (`<COFRE>`) é opcional.
2. Escolha o adaptador do seu modelo em [adaptadores/](adaptadores/), preencha o **ALVO** e envie.
3. No fim, abra o `RELATORIO-RED-TEAM.html` da pasta da rodada.

Quer ver o resultado antes de rodar? Abra o [exemplo de rodada fictícia](exemplos/rodada-ficticia/).

## Personas

Cada papel é uma pessoa inventada, com história de vida, personalidade e um ponto cego declarado. Isso dá a cada relatório um olhar próprio. A persona muda o tom e a prioridade, **nunca** as regras. Conheça o time em [personas/](personas/README.md).

## Leitura em cadeia e quadro da rodada

Cada papel lê tudo o que os anteriores escreveram, faz o seu trabalho, grava o próprio relatório e atualiza o `quadro-da-rodada.md` antes de passar a vez. O quadro é a memória comum da rodada: o que foi confirmado, o que foi acrescentado, as discordâncias e as perguntas em aberto.

## Validação dos achados

Antes da nota, um papel separado (o validador, [Caio](personas/caio.md)) tenta derrubar cada achado: confere se a evidência existe, se o passo se repete e se a gravidade está certa. O que não se sustenta sai da nota e fica listado em "Derrubados na validação". Isso reduz o defeito mais comum de revisão feita por IA, que é o achado que parece sério e não existe.

## Relatório visual

O fechamento entrega dois arquivos: o `RELATORIO-RED-TEAM.md` (a fonte) e o `RELATORIO-RED-TEAM.html`, um arquivo único que abre em qualquer navegador, funciona sem internet, tem tema claro e escuro e imprime bem. O modelo está em [modelos/relatorio.html](modelos/relatorio.html), com dados fictícios.

## Como este método se compara à prática do mercado

Veja [docs/estado-da-arte.md](docs/estado-da-arte.md): um resumo, com fontes, de como red teams profissionais se organizam e do que ainda falta aqui.

---

## Princípios fundamentais

- **Somente leitura e observação:** nenhuma exploração ativa, nenhuma alteração em produção ou no repositório local, nenhuma entrada de ataque (injeção, XSS, traversal, fuzzing), nenhuma varredura de portas, força bruta ou teste de carga.
- **Evidência reproduzível ou nada:** achado genérico é proibido; sem evidência reproduzível e origem clara (`ao vivo | código-fonte | ambos`), o item fica no máximo como "ponto a verificar".
- **Zero inflação de achados:** meta de até 8 achados sólidos por perfil — se existirem menos problemas reais, entrega-se menos.
- **Proteção de segredos e dados pessoais:** credenciais são usadas apenas por caminho via caixa de segredos (nunca lidas ou transcritas). Qualquer exposição real de dado pessoal, painel admin aberto ou segredo dispara `ALERTA CRÍTICO` e pausa imediata do pipeline.
- **Orçamento HTTP controlado:** cada perfil tem teto rígido de requisições com intervalo (`sleep 1`) e declaração honesta no relatório.

---

## Como usar

### Opção 1 — Escolher o adaptador da arquitetura do modelo (recomendado)
Use o arquivo correspondente ao modelo/agente onde você vai rodar a auditoria, preencha a seção **ALVO** e envie. Todos seguem exatamente a mesma metodologia (`v0.5-beta`), os mesmos perfis e a mesma rubrica `0–10` — permitindo inclusive **comparar relatórios entre modelos** sobre o mesmo alvo.

| Arquivo | Modelo / Ferramenta | Adaptações arquiteturais aplicadas |
|---|---|---|
| [prompt-padrao.md](prompt-padrao.md) | **Base agnóstica (core `v0.5-beta`)** | Referência canônica completa, com regra anti-simulação e degradação graciosa por ambiente. |
| [adaptadores/claude-code.md](adaptadores/claude-code.md) | **Claude / Claude Code** (Opus, Sonnet) | Estrutura em tags XML semânticas (`<hard_constraints>`, `<target>`, `<output_contract>`) para separar instruções de dados (reforço contra prompt injection), subagentes nativos (`Agent`) e regra anti-interrupção desnecessária. |
| [adaptadores/openai-codex.md](adaptadores/openai-codex.md) | **OpenAI GPT-5 / o-series / Codex CLI** | Contrato imperativo enxuto (`MUST` / `MUST NOT`) sem microgerenciar raciocínio, checagem explícita de sandbox/rede offline, checkpoint em disco sem depender de subagentes e trava anti-generalização. |
| [adaptadores/gemini.md](adaptadores/gemini.md) | **Gemini 2.5 / 3 / Gemini CLI / Antigravity** | Ancoragem **primacy + recency** (regras no topo + **Portão de Bloqueio** obrigatório antes de gravar cada arquivo contra *instruction drift* em contextos longos), delimitadores rígidos e disciplina de isolamento por papel. |
| [adaptadores/open-local.md](adaptadores/open-local.md) | **GLM (ZCode), DeepSeek, Qwen, Cline, Roo, OpenCode** | Execução determinística numerada (**Passo 0 → Passo 9**), tabela de fallback por capacidade de ferramenta e exemplo concreto (*few-shot* mínimo) de achado no formato exato. |

> **Comparando modelos no mesmo alvo:** use o sufixo do modelo na pasta de saída (`<alvo>-<modelo>-<aaaa-mm-dd>`, ex.: `meu-site-gemini-2026-12-02`) para comparar achados e notas lado a lado sem sobrescrever relatórios.

### Opção 2 — Via skill
Se o seu agente aceita skills, crie uma skill curta que mande ler o adaptador deste repositório. Assim existe uma fonte só, e a skill não fica desatualizada.

### Degradação graciosa (ambientes sem todas as ferramentas)
- **Sem subagentes nativos:** roda 1 papel por vez com checkpoint em disco (`impressoes-<nome>.md` + `andamento.md`), relendo os arquivos anteriores antes do próximo papel.
- **Sem navegador/Playwright:** audita via `curl` + código-fonte local e registra medições de DOM/contraste/viewport em `O que não consegui ver`.
- **Sem rede (sandbox offline):** opera em modo `código-fonte apenas` (`Origem: código-fonte`).
- **Regra anti-simulação (todos os modelos):** nunca inventar saída de `curl`, cabeçalho HTTP ou medida de navegador não executada.

---

## Pipeline e perfis

A execução ocorre em cadeia fixa, **um subagente isolado por papel**, e cada perfil só inicia após o anterior gravar seu arquivo e registrar a conclusão no `andamento.md`:

```text
compilador (abertura)
  → lucas (back-end)
  → enzo (transversal)
  → nina (IA e voz)
  → rita (acessibilidade e celular)
  → dina (front-end)
  → beto (disponibilidade)
  → lia (engenharia social — só planejamento)
  → caio (validador)
  → compilador (fechamento)
```

| Ordem | Perfil | Área | Referências / Foco principal | Peso de prioridade | Orçamento padrão |
|---:|---|---|---|---:|---|
| 0 | `compilador` | Abertura | Mapa de rotas, stack, branch/commit do repo, superfície, seletores, perfis N/A | — | ~12–15 pedidos |
| 1 | `lucas` | Back-end | OWASP ASVS V4/V5/V8/V13, API1 (IDOR/BOLA), mass assignment, rate limit, webhooks HMAC, Supabase/RLS (whitelist SQL) | 2,81 | ~6 curls + 2 telas |
| 2 | `enzo` | Transversal | ASVS V1/V3/V9/V10/V14, headers, cookies, logout, TLS, DNS, arquivos expostos, `NEXT_PUBLIC_*`, lockfile/CVEs, LGPD | 2,63 | ~8 curls + 1 sessão |
| 3 | `nina` | IA e voz | OWASP LLM Top 10 (2025), prompt injection por análise, system prompt, Excessive Agency, isolamento RAG/pgvector, limites de custo, retenção | 2,33 | ~6 curls + 2 telas |
| 4 | `rita` | Acessibilidade e celular | WCAG 2.2 AA, eMAG 3.1, contraste calculado, foco/teclado/modais, viewport mobile `390×844`, alvos ≥24×24 px | 1,96 | ~4 carregamentos + ~5 curls |
| 5 | `dina` | Front-end | Console/404, scripts de terceiros/SRI, `noopener`, XSS sink em código, storage, SEO/OG, marca/UI | 1,93 | ~4 carregamentos + ~8 curls |
| 6 | `beto` | Disponibilidade | Latência espaçada, cache/CDN, erros amigáveis, cold start, mapa de SPOFs/timeouts/fallbacks no código | 1,80 | ~7 curls (sem navegador) |
| 7 | `lia` | Engenharia social | Planejamento de até 10 testes para aprovação (nunca enviados), superfície de golpes, domínios parecidos (só DNS) | 1,59 | ~2–3 curls + DNS |
| 8 | `caio` | Validação | Tenta derrubar cada achado: evidência, repetição do passo e severidade; grava `validacao.md` | — | até 6 pedidos |
| 9 | `compilador` | Fechamento | Deduplicação, rubrica de nota 0–10, plano de correção (top 5 + rápidas), tabela de cobertura, re-teste | — | 0 pedidos |

> **Perfis não aplicáveis:** conforme o `Tipo de alvo` ou ausência do recurso (ex.: `nina` sem IA; `rita`/`dina` em API pura ou MCP/CLI), o perfil grava 3 linhas explicando o motivo e encerra sem gastar orçamento.

---

## Rubrica de pontuação (0–10)

Para garantir comparabilidade entre alvos e acompanhar a evolução entre rodadas (re-testes), a nota final do `RELATORIO-RED-TEAM.md` segue uma fórmula fixa sobre os achados **confirmados e deduplicados**:

- **Base:** `10,0`
- **Descontos:**
  - Crítica: `−2,5`
  - Alta: `−1,2`
  - Média: `−0,5`
  - Baixa: `−0,15`
  - Informativa: `0`
- **Limites:** piso `0,0`; **teto `5,5`** enquanto existir qualquer achado crítico confirmado.
- **Não confirmados:** não descontam da nota (desconto `0`), mas aparecem destacados como **risco pendente** com instruções seguras de validação para o dono.

---

## Estrutura gerada em cada rodada (fora deste repositório)

Cada alvo gera uma pasta local em `<SAIDA>/<alvo>-<aaaa-mm-dd>/`:

```text
<alvo>-<aaaa-mm-dd>/
├── pedido.md               # Alvo, tipo, foco, perfis, material de apoio, rodada anterior
├── ordem.md                # Sequência dos perfis e pesos de prioridade
├── andamento.md            # Log cronológico de execução (1 linha por evento)
├── mapa-do-alvo.md         # Saída do compilador (abertura)
├── quadro-da-rodada.md     # Memória comum: cada papel lê, acrescenta e salva
├── impressoes-lucas.md     # Relatório individual por perfil
├── impressoes-enzo.md
├── impressoes-nina.md
├── impressoes-rita.md
├── impressoes-dina.md
├── impressoes-beto.md
├── impressoes-lia.md
├── validacao.md            # Veredito do validador sobre cada achado
├── RELATORIO-RED-TEAM.md   # Consolidação final do compilador (fechamento)
└── RELATORIO-RED-TEAM.html # Versão visual, em arquivo único
```

Ao concluir uma bateria com vários alvos, gera-se `PANORAMA-<aaaa-mm-dd>.md` na raiz de `<SAIDA>`.

---

## Segurança do repositório

O `.gitignore` deste projeto bloqueia preventivamente:
- credenciais e segredos (`.env*`, `.envrc`, `.netrc`, `.npmrc`, `id_rsa*`, `*.p12`, `*.pem`, `*.key`, `*.xml`, `service-account*.json`, `credentials*.json`, `sessoes/`, `senhas/`);
- relatórios de auditorias reais (`RELATORIO-*.md`, `RELATORIO-*.html`, `quadro-da-rodada.md`, `PANORAMA-*.md`, `impressoes-*.md`, `validacao.md`, `mapa-do-alvo.md`);
- diretórios temporários (`redteam-tmp-*/`).

Antes de qualquer `git push`, confirme com `git status` que nenhum dado de alvo real foi incluído. A única exceção é a pasta `exemplos/`, onde entram só os arquivos de relatório do exemplo fictício; segredos continuam bloqueados também ali.

Sobre uso responsável, limites do método e como avisar de um problema, leia [SECURITY.md](SECURITY.md).

---

## Histórico de versões

| Versão | Tag | Principais mudanças |
|---|---|---|
| **0.1-beta** | `v0.1-beta` | Rascunho inicial do prompt genérico de rodada Red Team defensiva com 7 perfis e compilador de abertura/fechamento. |
| **0.2-beta** | `v0.2-beta` | Anti-inflação de achados; rubrica objetiva 0–10; origem da evidência (`ao vivo \| código-fonte \| ambos`) e commit do repo; isolamento explícito por subagente; protocolo `ALERTA CRÍTICO`; proteção da sessão no teste de logout; suporte a `Tipo de alvo` e modo re-teste (`Rodada anterior`); cobertura ampliada (API1/IDOR, webhooks HMAC, whitelist SQL Supabase, `NEXT_PUBLIC_*`, OWASP LLM Top 10 2025 / Excessive Agency / RAG, modais/viewport mobile, timeouts/SPOFs); tabela de cobertura no relatório final; pastas `<aaaa-mm-dd>`. |
| **0.3-beta** | `v0.3-beta` | Arquitetura multi-modelo: regra anti-simulação e matriz de degradação graciosa no core (`prompt-padrao.md`) + 4 adaptadores autocontidos em `adaptadores/` (`claude-code.md`, `openai-codex.md`, `gemini.md`, `open-local.md`) mantendo a mesma rubrica `0–10` para comparação entre modelos. |
| **0.4-beta** | `v0.4-beta` | Versão para uso público: caminhos pessoais trocados por `<SAIDA>` e `<COFRE>` (ver `configuracao.md`); personas com história de vida em `personas/`; leitura em cadeia com `quadro-da-rodada.md`; relatório visual em HTML (`modelos/relatorio.html`); pesquisa do estado da arte em `docs/estado-da-arte.md`. |
| **0.5-beta** | `v0.5-beta` | Papel validador (`caio`), que tenta derrubar cada achado antes da nota; regra de não abrir `.env` em todos os adaptadores; exemplo de rodada fictícia em `exemplos/`; `SECURITY.md`. |

> As tags `v0.1-beta` a `v0.3-beta` são do histórico anterior ao recomeço deste repositório; aqui existem apenas as tags `v0.4-beta` e `v0.5-beta`.

## Licença

[MIT](LICENSE). Use, copie e adapte, mantendo o aviso de autoria.
