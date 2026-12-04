# Estado da arte: como red teams trabalham

Pesquisa rápida feita em 03/12/2026 por Claude Fable 5.2, com buscas na web. Serve para comparar este método com a prática do mercado. **Limite da pesquisa:** quatro buscas, lendo principalmente resumos; os documentos originais não foram lidos por inteiro. Confira a fonte antes de citar um número.

## 1. Como uma operação profissional se organiza

O modelo mais estruturado e público é o **TIBER-EU**, do Banco Central Europeu, usado para testar bancos.

- **Três fases obrigatórias:** preparação, teste e fechamento.
- **Times com papéis separados:** o time vermelho simula o ataque; o time azul (a defesa) não sabe do teste; um time de controle (chamado "white team") conhece o plano e decide o que fazer se algo sair do previsto.
- **Plano de teste aprovado antes:** o plano do time vermelho precisa ser aceito pelo time de controle e aprovado pela autoridade responsável.
- **Fechamento em conjunto ("purple teaming"):** no fim, ataque e defesa sentam juntos para discutir as correções. Escopo, objetivos e regras dessa conversa são definidos antes.

Fontes: [TIBER-EU Framework 2025 (BCE)](https://ecb.europa.eu/pub/pdf/other/ecb.tiber_eu_framework_2025~b32eff9a10.en.pdf), [guia do plano de teste do time vermelho (BCE, 2025)](https://ecb.europa.eu/pub/pdf/annex/ecb.tiber_red_team_test_plan_guidance_2025.en.pdf), [boas práticas de purple teaming (DNB)](https://www.dnb.nl/media/5mgnzq2p/tiber-eu-purple-teaming-best-practices.pdf).

## 2. Red team de sistemas com IA

- **OWASP GenAI Red Teaming Guide (janeiro de 2025):** método baseado em risco, que olha o modelo, a injeção de instruções e a integração do sistema. Organiza o trabalho em quatro frentes: avaliação do modelo, teste da implementação, infraestrutura e comportamento em uso.
- **NIST:** o guia da OWASP se apoia no perfil de IA generativa do NIST (AI 600-1), que dá o contexto de governança.
- **MITRE ATLAS:** catálogo de técnicas de ataque contra IA, usado para modelar ameaças.

Fontes: [anúncio do guia da OWASP](https://genai.owasp.org/2025/01/22/announcing-the-owasp-gen-ai-red-teaming-guide/), [iniciativa de AI Red Teaming da OWASP](https://genai.owasp.org/initiatives/ai-red-teaming/), [resumo na CSO Online](https://www.csoonline.com/article/3844225/how-owasps-guide-to-generative-ai-red-teaming-can-help-teams-build-a-proactive-approach.html). As datas e versões do NIST e do MITRE vieram de fontes secundárias e não foram conferidas nas páginas oficiais.

## 3. Vários agentes de IA trabalhando em cadeia

A pesquisa é recente (2025 e 2026, parte ainda sem revisão por pares) e não testou exatamente o nosso desenho de personas. O que ela indica:

- **Quadro compartilhado funciona melhor que passar só o último resultado.** Um estudo com seis agentes de avaliação de risco propõe um contexto único que cresce ao longo do trabalho, para que os agentes do fim aproveitem o que os do começo concluíram ([arXiv 2603.20131](https://arxiv.org/html/2603.20131)).
- **Revisão com contexto limpo ganha da revisão na mesma conversa,** e rodadas a mais pioram a qualidade ([arXiv 2604.19049](https://arxiv.org/html/2604.19049v1)).
- **IA é boa na triagem e fraca na confirmação.** Um relato de prática com nove agentes coloca um validador depois dos revisores por esse motivo ([relato de Moiz](https://moizxsec.github.io/writeups/bedrock-multi-agent-security-pipeline), texto de blog).
- **Dividir em etapas deixa a revisão mais fácil de inspecionar,** mas não garante mais acertos ([tese de Chalmers](https://odr.chalmers.se/bitstreams/ac776cf6-64ab-429a-aa7b-e0231e6db933/download)).
- **Agente que lê texto de outro agente pode ser enganado por ele** ([arXiv 2505.23847](https://arxiv.org/html/2505.23847v3)).

## 4. O relatório

- **Resumo executivo** para quem não é técnico, de uma a duas páginas, escrito por último.
- **Cada achado se sustenta sozinho:** título, gravidade, evidência, impacto, correção e passos para repetir.
- **Prioridade pelo dano real,** não só pela nota técnica de gravidade.
- **Reteste previsto:** o relatório compara achados antigos com a situação atual.

Fontes: [OWASP WSTG, capítulo de relatório](https://owasp.org/www-project-web-security-testing-guide/stable/5-Reporting/), [PTES, relatório](https://pentest-standard.readthedocs.io/en/latest/reporting.html), [guia da Wiz](https://www.wiz.io/academy/penetration-testing-report) (texto de fornecedor).

## 5. Onde este método já bate com a prática, e onde falta

| Prática do mercado | Neste método | Situação |
|---|---|---|
| Fases de preparação, teste e fechamento | compilador de abertura, perfis, compilador de fechamento | atende |
| Regras combinadas antes | regras absolutas e campo ALVO | atende |
| Papéis separados | uma persona por área, cada uma em contexto limpo | atende |
| Alguém que pode parar o teste | `ALERTA CRÍTICO` pausa a rodada e chama o dono | atende |
| Quadro compartilhado entre agentes | `quadro-da-rodada.md` (novo na v0.4-beta) | atende |
| Achado autossuficiente e reteste | formato do achado e campo "Rodada anterior" | atende |
| Fechamento junto com quem defende | o dono recebe o plano de correção | parcial: falta um roteiro de conversa de fechamento |
| Validador separado para confirmar achados | o compilador só deduplica | **falta**: vale criar um papel que tenta derrubar cada achado antes da nota |
| Base em inteligência de ameaças | não há | fora do escopo (o método é defensivo e só observa) |
| Ataque real em produção | proibido | fora do escopo, de propósito |

## 6. Uma observação honesta sobre o nome

No mercado, "red team" quer dizer simular um ataque de verdade. Este método **não ataca**: ele observa e revisa. O nome mais exato seria "revisão defensiva de segurança com vários papéis". O README diz isso logo no começo, para ninguém esperar um teste de invasão.
