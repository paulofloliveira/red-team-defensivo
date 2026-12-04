# caio · validador · exemplo.com.br · 2026-01-15

> Exemplo fictício.

Li: quadro-da-rodada.md e os sete `impressoes-*.md`. Não procurei achado novo.
Pedidos feitos: 3 curls (2 no `LUC-1`, 1 no `LUC-2`), todos repetindo passos de leitura já descritos (excedente: não).

## Vereditos

| ID | Severidade pedida | Veredito | Motivo |
|---|---|---|---|
| LUC-1 | alta | mantido | Repeti a consulta: 14 campos na resposta, 5 usados na tela. O trecho de código citado existe. |
| LUC-2 | alta | **derrubado** | Repeti o passo: `/admin` devolve 200, mas é a casca do site, igual à página inicial. A rota de dados `GET /api/admin/resumo`, citada no código, respondeu 401 sem sessão. Não há exposição. |
| ENZ-1 | média | mantido | Evidência literal no relatório e passo simples. Não repeti (não é crítica nem alta). |
| ENZ-2 | baixa | mantido | Consulta de DNS descrita e reproduzível. Não repeti. |
| RIT-1 | média | mantido | A medição de contraste traz as duas cores e a conta. |
| BET-1 | média | mantido | O trecho de código citado não define tempo máximo. Origem só código-fonte, e está declarado assim. |
| DIN-1 | baixa | mantido | Os dois links estão identificados por arquivo e linha. |

## Resumo

- Conferidos: 7. Mantidos: 6. Rebaixados: 0. Não confirmados: 0. Derrubados: 1.
- Para o compilador: `LUC-2` sai da tabela e da nota e vai para "Derrubados na validação".

## Autoverificação

- [x] Não criei achado nem aumentei gravidade
- [x] "Derrubado" só onde há evidência de que o problema não existe
- [x] Só repeti passos de leitura já descritos, dentro do orçamento
- [x] Nenhum segredo, cookie ou dado pessoal no arquivo
