# lucas · back-end · exemplo.com.br · 2026-01-15

> Exemplo fictício.

Posição: 1º de 7. Li: mapa-do-alvo.md, quadro-da-rodada.md. Visitante: sim. Logado: não (rodada sem cofre).
Pedidos feitos: 6 curls, 0 carregamentos (excedente: não).

## Concordâncias e divergências

O mapa da Vera confere: encontrei as mesmas 4 rotas. Nada a divergir.

## Achados

### LUC-1. Consulta de pedidos devolve campos que a tela não usa

- Severidade: alta
- Confiança: alta
- Status: confirmado (observado)
- Origem: ambos
- Onde: `GET /api/pedidos/{id}` e `src/api/pedidos.ts`, linha 42 aprox.
- Evidência: a resposta traz 14 campos; a tela mostra 5. Entre os que sobram há um campo de observação interna (conteúdo não copiado). No código, a consulta devolve o registro inteiro.
- Impacto: quem abrir as ferramentas do navegador vê informação que a empresa não pretendia mostrar.
- Correção: escolher no servidor só os campos que a tela usa, em vez de devolver o registro inteiro.
- Esforço: médio
- Referência: OWASP API3 · CWE-213

### LUC-2. Rota /admin responde sem login

- Severidade: alta
- Confiança: baixa
- Status: não confirmado
- Origem: ao vivo
- Onde: `GET https://exemplo.com.br/admin`
- Evidência: `curl -sI` devolveu 200 sem sessão. Não vi nenhum dado: só o código de resposta.
- Impacto: se a página mostrar dados do painel sem login, qualquer visitante vê informação interna.
- Correção: confirmar primeiro. Se houver exposição, exigir sessão no servidor antes de responder.
- Esforço: pequeno
- Referência: OWASP API5 · CWE-306

## Pontos fortes

- As rotas de API respondem com erro limpo, sem detalhe técnico, quando o identificador não existe.
- Nenhuma rota aceitou método de escrita sem sessão (observado só pelo código de resposta ao `OPTIONS`).

## O que não consegui ver (e por quê)

- Área logada: rodada sem cofre.
- Regras de acesso do banco: sem chave de leitura de metadados.

## Autoverificação

- [x] Todo achado tem evidência reproduzível e origem informada
- [x] Nenhum segredo, cookie ou dado pessoal no arquivo
- [x] Nenhum achado repetido dos anteriores (nem inflado para cumprir cota)
- [x] Orçamento HTTP respeitado e contado com honestidade
- [x] Nada foi alterado no alvo e temporários apagados
