# Registro de modificações

Entradas novas no topo. Nunca apagar nem reescrever entrada antiga.

## 17/12/2026 16:54 · OpenCode (DeepSeek V4.1 Flash) · branch `fix/revisao-compreensiva`

- **Pedido:** tratar a rodada 1 da revisão do ChatGPT Codex no PR 2.
- **Achados (2, ambos procedem):** (1) alerta crítico automático só por HTTP 200 em `/.env`/`*.map` gerava falso positivo (casca de SPA ou source map público); (2) nos adaptadores OpenAI, Gemini e Open Local a restrição "só status HTTP, sem ler o corpo" valia para toda a lista, tirando a leitura de `/robots.txt`, `/.well-known/security.txt` e listagem de diretório.
- **O que mudou:** a checagem 200 em `/.env`/`*.map` passa a registrar `não confirmado` e pedir confirmação segura ao dono, com `ALERTA CRÍTICO` só para segredo real confirmado sem ler o corpo; a restrição de corpo ficou limitada a `/.env` e `*.map` nos 5 prompts, mantendo a leitura normal dos demais itens.
- **Conferido:** teste de consistência local (fora do repositório) falhou no HEAD anterior (8/20) e passou após a correção (20/20); `git diff --check` sem erros.
- **Não conferido:** rodada real; revisão seguinte do Codex.
- **Pendente:** nova rodada do Codex, push e merge.

## 17/12/2026 16:48 · OpenCode (DeepSeek V4.1 Flash) · branch `fix/revisao-compreensiva`

- **Pedido:** continuar as correções (segunda passada).
- **Achados (2, ambos procedem):** o link do relato de Moiz em `docs/estado-da-arte.md:30` retornava 404 e não há cópia no Internet Archive; a seção de segurança do README não listava os novos padrões do `.gitignore`.
- **O que mudou:** o link morto virou observação datada; a lista de padrões bloqueados no README foi atualizada; ajuste de parênteses na rubrica do adaptador Claude.
- **Conferido:** 13 dos 14 links externos de `docs/estado-da-arte.md` responderam 200; todos os links locais dos `.md` existem; `git diff --check` sem erros.
- **Não conferido:** HTML aberto num navegador; nenhuma rodada real.
- **Pendente:** revisão cruzada pelo Codex, push e merge do branch.

## 17/12/2026 16:27 · OpenCode (DeepSeek V4.1 Flash) · branch `fix/revisao-compreensiva`

- **Pedido:** revisão compreensiva do repositório na `main` e início das correções.
- **Achados (11, todos procedem):** `adaptadores/claude.md` colidia com `CLAUDE.md` em sistema de arquivos sem distinção de maiúsculas; selo "Média" do HTML com contraste 3,64:1 (WCAG 1.4.3); instrução do `enzo` pedia acessar `/.env` sem proibir ler o corpo; rubrica de "não confirmados" ambígua ("não descontam integralmente" × "risco pendente"); README ainda dizia `v0.4-beta`; adaptadores divergentes (fallback, linha do `caio` no orçamento, login `-`/splash, pasta do Gemini); `.gitignore` não pegava `.envrc` nem JSON de credenciais; data do HTML (2026-12-03) diferente do exemplo (2026-01-15); falta de regra de prompt injection para relatórios/quadro dos colegas; tabelas sem `caption`/`scope` e títulos `h3` soltos no HTML; tags `v0.1`–`v0.3` citadas mas ausentes.
- **O que mudou:** `adaptadores/claude.md` renomeado para `claude-code.md` (com README); `--media` do tema claro/impressão para `#8a5a12` (5,91:1); checagem de `/.env`/`*.map` só pelo status HTTP nos 5 prompts; rubrica fixa desconto `0` para não confirmados em README, núcleo e 4 adaptadores; fallback por ambiente no adaptador Claude; linhas do `caio` no orçamento e nota de login nos adaptadores; `.gitignore` com `.env*`, `.envrc`, `.netrc`, `.npmrc`, `id_rsa*`, `service-account*.json`, `credentials*.json`; data do HTML corrigida; relatórios/quadro dos colegas tratados como dado nos 5 prompts; `caption`/`scope="col"`, `.sr-only` e `h2` "Pontos fortes e lacunas" no modelo HTML; nota sobre tags no README.
- **Conferido:** contraste calculado (5,91:1); `git check-ignore` bloqueia `.envrc`, `.netrc`, `.npmrc`, `id_rsa`, JSON de credenciais e mantém as exceções de `exemplos/`; busca por `claude.md` sem referências; números e datas do exemplo batem; estrutura HTML sem JS e com hierarquia de títulos corrigida.
- **Não conferido:** HTML aberto num navegador ou impresso; nenhuma rodada real rodada com os prompts alterados.
- **Pendente:** revisão cruzada pelo Codex e merge do branch.

## 03/12/2026 22:35 · Claude Fable 5.2 (Anthropic) · branch `claude/antes-de-publicar`

- **Pedido:** tratar a primeira rodada da revisão do ChatGPT Codex no PR 1 deste repositório.
- **Achados (3, todos procedem):** a exceção `!exemplos/**` do `.gitignore` liberava também arquivos de segredo dentro de `exemplos/`; o `validacao.md` de uma rodada real não estava bloqueado; no exemplo, o validador fazia um pedido que não era repetição de passo descrito e a contagem não fechava.
- **O que mudou:** a exceção passou a liberar só os quatro tipos de arquivo de relatório dentro de `exemplos/`; `validacao.md` entrou na lista de bloqueio; a regra do validador diz que reler o código local não conta como pedido; no exemplo, o `LUC-2` é derrubado repetindo o passo descrito e relendo o código, com três pedidos no total.
- **Conferido:** `git check-ignore` confirma que `exemplos/.env` e `exemplos/x.key` continuam bloqueados e que um `validacao.md` fora de `exemplos/` é bloqueado.
- **Não conferido:** o relatório em HTML não foi aberto num navegador por quem escreveu; nenhuma rodada real foi feita com o validador.
- **Correção de hora:** a entrada abaixo marcada 04:40 foi escrita com a hora errada; o commit dela é de 03/12/2026 às 21:28. A entrada antiga não foi alterada.
- **Pendente:** nova rodada do Codex.

## 03/12/2026 22:28 · Claude Fable 5.2 (Anthropic) · branch `claude/antes-de-publicar`

- **Pedido:** incluir quatro itens antes de publicar: a regra de não abrir `.env` nos adaptadores que não tinham, o papel validador, um exemplo de rodada fictícia e um `SECURITY.md`.
- **O que mudou:** nova persona `caio` (validador) e bloco "Validador e arquivos de segredo" no núcleo e nos quatro adaptadores, com a ordem do pipeline atualizada; regra do `.env` nos adaptadores de Codex, Gemini e modelos locais; pasta `exemplos/rodada-ficticia/` com quadro, dois relatórios individuais, validação e relatório final; `SECURITY.md`; o modelo do relatório ganhou a seção "Derrubados na validação" e o cartão do validador; versão passa a `v0.5-beta`.
- **Conferido:** o bloco novo está nos cinco prompts; os números do exemplo batem com os do modelo em HTML (seis achados, nota 7,0, um derrubado); busca por dado pessoal sem resultado.
- **Não conferido:** o relatório em HTML não foi aberto num navegador por quem escreveu; nenhuma rodada real foi feita com o validador.
- **Pendente:** revisão cruzada pelo ChatGPT Codex; tag `v0.5-beta` depois do merge; tornar o repositório público depende da decisão do dono.

## 03/12/2026 04:40 · Claude Fable 5.2 (Anthropic) · branch `main` (primeiro commit deste repositório)

- **Pedido:** preparar um repositório novo, só com a versão limpa, para publicação.
- **O que mudou:** este repositório nasce da `v0.4-beta`, sem o histórico anterior; entrou a licença MIT; o README ganhou a seção de licença e a tag da 0.4-beta no histórico de versões.
- **Conferido:** busca por nomes, e-mails e caminhos de máquina nos arquivos sem nenhum resultado; os 20 arquivos são os mesmos da `v0.4-beta`.
- **Não conferido:** o relatório em HTML não foi aberto num navegador por quem escreveu; nenhuma rodada real foi feita com a v0.4-beta.
- **Pendente:** tornar o repositório público depende da decisão do dono.

## 03/12/2026 04:12 · Claude Fable 5.2 (Anthropic) · branch `claude/publico-personas`

- **Pedido:** tratar a segunda rodada da revisão do ChatGPT Codex no PR 1.
- **Achados (2, os dois procedem):** o exemplo `~/cofre` falha dentro de aspas em macOS e Linux; o modelo do relatório detalhava só dois dos seis achados que listava.
- **O que mudou:** os exemplos do `configuracao.md` passam a usar caminho completo, com aviso sobre o `~`; o modelo ganhou o detalhe dos quatro achados que faltavam (RIT-1, BET-1, DIN-1 e ENZ-2), todos fictícios.
- **Conferido:** o modelo tem seis achados na tabela e seis em detalhe.
- **Não conferido:** o relatório em HTML ainda não foi aberto nem impresso num navegador por quem escreveu.
- **Pendente:** terceira rodada do Codex; os demais pendentes das entradas anteriores continuam.

## 03/12/2026 04:02 · Claude Fable 5.2 (Anthropic) · branch `claude/publico-personas`

- **Pedido:** conferir e tratar a revisão cruzada do ChatGPT Codex no PR 1.
- **Achados (3, todos procedem):** caminhos com barra invertida quebram em macOS e Linux; o modelo do relatório criava um achado informativo para um perfil não aplicável e dizia seis achados onde listava sete; a impressão saía escura em computador com tema escuro.
- **O que mudou:** caminhos passam a usar `/` no núcleo, nos quatro adaptadores e no README, com aviso no `configuracao.md`; a linha `NIN-1` saiu do modelo e a contagem de informativos foi a zero; a impressão volta à paleta clara.
- **Conferido:** nenhuma barra invertida de caminho restou nos prompts (só o `\|` das tabelas); resumo, cartões e tabela do modelo somam seis achados.
- **Não conferido:** o relatório em HTML ainda não foi aberto nem impresso num navegador por quem escreveu.
- **Pendente:** nova rodada do Codex; os demais pendentes da entrada anterior continuam.

## 03/12/2026 02:28 · Claude Fable 5.2 (Anthropic) · branch `claude/publico-personas`

- **Pedido:** preparar o repositório para uso público: despersonalizar, criar personas com história de vida, relatório bonito em arquivo estático, leitura em cadeia e pesquisa do estado da arte de red teams.
- **O que mudou:** caminhos pessoais trocados por `<SAIDA>` e `<COFRE>` no núcleo, nos quatro adaptadores e no README; novo `configuracao.md`; oito personas em `personas/`; modelo do relatório visual em `modelos/relatorio.html`; regra do `quadro-da-rodada.md` no núcleo e nos adaptadores; pesquisa em `docs/estado-da-arte.md`; `.gitignore` passa a barrar o relatório em HTML e o quadro.
- **Conferido:** busca por nomes e caminhos pessoais nos arquivos atuais sem nenhum resultado; o bloco novo está presente nos cinco prompts.
- **Não conferido:** o relatório em HTML não foi aberto num navegador; nenhuma rodada real foi feita com a v0.4-beta.
- **Pendente:** o histórico antigo do Git ainda guarda os caminhos pessoais (publicar exige um repositório novo ou histórico limpo); falta escolher a licença; os adaptadores de Codex, Gemini e modelos locais continuam sem a regra de não abrir `.env`; a skill `/redteam` local continua na versão antiga; revisão cruzada pelo Codex e tag ficam para depois do merge.
