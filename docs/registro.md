# Registro de modificações

Entradas novas no topo. Nunca apagar nem reescrever entrada antiga.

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
