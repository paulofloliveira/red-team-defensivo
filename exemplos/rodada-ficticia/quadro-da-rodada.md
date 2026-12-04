# Quadro da rodada · exemplo.com.br · 2026-01-15

> Exemplo fictício. Cada papel acrescenta o seu bloco e não apaga o dos outros.

## Vera (compilador, abertura)

- **Mapa:** 9 páginas e 4 rotas de API (`/api/pedidos`, `/api/pedidos/{id}`, `/api/cep`, `/api/contato`). Loja pequena, sem recursos de IA, sem chat.
- **Área logada:** não vista (o dono escolheu rodar sem cofre).
- **Perfis não aplicáveis:** Nina (sem IA no alvo).
- **Perguntas para os próximos:**
  - Lucas: a rota `/api/pedidos/{id}` devolve mais do que a tela mostra?
  - Enzo: os cabeçalhos de segurança estão completos?
  - Beto: o que acontece se o serviço de CEP demorar?

## Lucas (back-end)

- **Confirmei dos colegas:** o mapa da Vera bate com o que vi; as 4 rotas existem.
- **Acrescentei:** `LUC-1` (resposta de pedidos com campos sobrando, alta) e `LUC-2` (rota `/admin` responde sem login, alta).
- **Discordo de:** nada.
- **Perguntas para os próximos:**
  - Enzo: a página `/admin` tem algum cabeçalho que impeça de ser carregada dentro de outro site?
  - Caio: por favor, repita o passo do `LUC-2`. Vi a página abrir, mas não vi dado nenhum.

## Enzo (segurança transversal)

- **Confirmei dos colegas:** `LUC-1`, pelo lado do navegador: os campos extras aparecem na aba de rede.
- **Acrescentei:** `ENZ-1` (sem CSP, média) e `ENZ-2` (sem DMARC, baixa).
- **Discordo de:** a gravidade do `LUC-2`. A página `/admin` devolve o mesmo HTML da página inicial; pode ser só a casca do site. Deixo para o validador.
- **Resposta ao Lucas:** não há cabeçalho contra carregamento em outro site em nenhuma página; isso já está coberto pelo `ENZ-1`.
- **Perguntas para os próximos:**
  - Lia: a falta de DMARC ajuda algum golpe por e-mail neste caso?

## Rita, Dina, Beto e Lia

Blocos omitidos neste exemplo. Achados acrescentados: `RIT-1`, `DIN-1`, `BET-1`. A Lia respondeu ao Enzo: sim, sem DMARC fica mais fácil mandar e-mail falso em nome da loja.

## Caio (validador)

- **Conferi:** 7 achados. 6 mantidos, 1 derrubado (`LUC-2`). Detalhe em `validacao.md`.
- **Resposta ao Lucas e ao Enzo:** repeti o passo do `LUC-2` e reli o código. A página abre, mas é a casca do site; no código, a rota de dados do painel confere a sessão antes de responder. Não há exposição.
- **Para a Vera:** `LUC-2` não entra na tabela nem na nota. Sem rebaixamentos.
