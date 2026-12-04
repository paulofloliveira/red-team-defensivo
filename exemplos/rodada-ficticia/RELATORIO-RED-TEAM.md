# Relatório Red Team Defensivo · exemplo.com.br · 2026-01-15

> Exemplo fictício. Revisão defensiva, somente leitura: nada foi alterado, explorado ou enviado ao alvo.

## 1. Resumo executivo

Nenhum problema crítico foi confirmado. Foram seis achados: um alto, três médios e dois baixos. Três deles se resolvem em menos de meia hora cada. Um sétimo achado foi derrubado na validação e não entra na nota.

**Nota: 7,0 de 10.** Como foi calculada: 10 − 1,2 (1 alto) − 1,5 (3 médios) − 0,3 (2 baixos) = 7,0.

## 2. Tabela de achados

| ID | Achado | Severidade | Confiança | Status | Origem | Quem achou | Quem concordou | Esforço |
|---|---|---|---|---|---|---|---|---|
| LUC-1 | Consulta de pedidos devolve campos que a tela não usa | alta | alta | confirmado | ambos | Lucas | Enzo, Lia | médio |
| ENZ-1 | Falta a política de segurança de conteúdo (CSP) | média | alta | confirmado | ao vivo | Enzo | Dina | pequeno |
| RIT-1 | Texto cinza do rodapé com contraste 3,1:1 | média | alta | confirmado | ao vivo | Rita | — | pequeno |
| BET-1 | Chamada ao serviço de CEP sem limite de tempo | média | média | confirmado | código-fonte | Beto | — | pequeno |
| DIN-1 | Dois links externos sem `rel="noopener"` | baixa | alta | confirmado | ambos | Dina | — | pequeno |
| ENZ-2 | Domínio sem registro DMARC | baixa | alta | confirmado | ao vivo | Enzo | Lia | pequeno |

## 3. Achados em detalhe

### LUC-1. Consulta de pedidos devolve campos que a tela não usa (alta)

- Onde: `GET /api/pedidos/{id}` e `src/api/pedidos.ts`, linha 42 aprox.
- Evidência: a resposta traz 14 campos; a tela mostra 5. Entre os que sobram há um campo de observação interna (conteúdo não copiado).
- Impacto: quem abrir as ferramentas do navegador vê informação que a empresa não pretendia mostrar.
- Correção: escolher no servidor só os campos que a tela usa, em vez de devolver o registro inteiro.
- Referência: OWASP API3 · CWE-213

### ENZ-1. Falta a política de segurança de conteúdo (média)

- Onde: cabeçalhos da resposta de `https://exemplo.com.br/`
- Evidência: `curl -sI` devolveu 200 sem o cabeçalho `content-security-policy`.
- Impacto: se algum dia entrar um script indevido na página, o navegador não tem ordem para barrar.
- Correção: adicionar o cabeçalho com `default-src 'self'; frame-ancestors 'none'; object-src 'none'` e ajustar.
- Referência: OWASP ASVS 14.4 · CWE-693

### RIT-1. Texto cinza do rodapé com contraste 3,1:1 (média)

- Onde: rodapé de todas as páginas, cor `#9aa0a6` sobre fundo branco.
- Evidência: medição de contraste deu 3,1:1; o mínimo para texto comum é 4,5:1.
- Impacto: pessoas com baixa visão não conseguem ler os contatos e os avisos do rodapé.
- Correção: escurecer o cinza para `#6b7280` ou mais escuro (contraste acima de 4,5:1).
- Referência: WCAG 2.2, critério 1.4.3

### BET-1. Chamada ao serviço de CEP sem limite de tempo (média)

- Onde: `src/servicos/cep.ts`, linha 18 aprox.
- Evidência: a chamada ao serviço externo não define tempo máximo de espera nem tratamento para falha.
- Impacto: se o serviço de CEP ficar lento, o cadastro inteiro fica esperando e parece travado.
- Correção: definir limite de 5 segundos e deixar a pessoa digitar o endereço à mão quando falhar.
- Referência: CWE-400

### DIN-1. Dois links externos sem `rel="noopener"` (baixa)

- Onde: página `/parceiros` e `src/paginas/parceiros.tsx`, linhas 30 e 37 aprox.
- Evidência: os dois links abrem em nova aba com `target="_blank"` e sem o atributo `rel`.
- Impacto: em navegadores antigos, a página aberta consegue redirecionar a aba de origem.
- Correção: acrescentar `rel="noopener noreferrer"` aos dois links.
- Referência: CWE-1022

### ENZ-2. Domínio sem registro DMARC (baixa)

- Onde: DNS de `exemplo.com.br`
- Evidência: a consulta ao registro `_dmarc.exemplo.com.br` não devolveu resposta.
- Impacto: fica mais fácil mandar e-mail falso em nome da empresa.
- Correção: publicar um registro DMARC começando em `p=none` com relatório, e endurecer depois.
- Referência: RFC 7489

## 4. Divergências e leitura mais sólida

- `LUC-2` (rota `/admin` responde sem login): o Lucas registrou como alta, não confirmado; o Enzo desconfiou que era só a casca do site. O validador repetiu o passo, releu o código e derrubou. Leitura mais sólida: não há exposição.

## 5. Derrubados na validação

| ID | Título | Motivo |
|---|---|---|
| LUC-2 | Rota /admin responde sem login | A página devolvida é a casca do site, igual à página inicial; no código, a rota de dados do painel confere a sessão antes de responder. |

## 6. Plano de correção

1. **Enxugar a resposta da consulta de pedidos** (`LUC-1`). Maior dano possível, esforço médio.
2. **Colocar limite de tempo na chamada de CEP** (`BET-1`). Evita que o site inteiro fique esperando.
3. **Adicionar a política de segurança de conteúdo** (`ENZ-1`), com teste depois.

Rápidas, até 30 minutos cada: `BET-1`, `ENZ-1`, `DIN-1`.

## 7. Pontos fortes

- Conexão segura com redirecionamento correto.
- Nenhum arquivo sensível exposto.
- Página de erro amigável, sem detalhe técnico.

## 8. O que não foi visto

- Área logada: não havia sessão disponível. Para ver: rodar de novo com o cofre configurado.
- Regras do banco: sem chave de leitura de metadados.

## 9. Testes da Lia aguardando aprovação

Nenhum teste proposto: o alvo não tem chat nem atendimento automático. Nenhuma mensagem foi enviada a ninguém.

## 10. Cobertura e orçamento

| Papel | Pedidos | Área logada | Observação |
|---|---:|---|---|
| Vera (abertura) | 13 | não | Mapeou 9 páginas e 4 rotas de API |
| Lucas | 6 | não | 2 achados registrados, 1 mantido |
| Enzo | 8 | não | 1 médio, 1 baixo |
| Nina | 0 | não | Perfil não aplicável: alvo sem IA |
| Rita | 8 | não | 1 médio |
| Dina | 11 | não | 1 baixo |
| Beto | 7 | não | 1 médio |
| Lia | 2 | não | Nenhum teste enviado |
| Caio (validador) | 3 | não | 6 mantidos, 1 derrubado |
| Vera (fechamento) | 0 | não | — |

Nenhum papel passou do orçamento. Código revisado: cópia local fictícia, somente leitura.

## 11. Higiene

Rodada sem cofre: não há sessão a apagar nem chave a revogar.
