# enzo · segurança transversal · exemplo.com.br · 2026-01-15

> Exemplo fictício.

Posição: 2º de 7. Li: mapa-do-alvo.md, quadro-da-rodada.md, impressoes-lucas.md. Visitante: sim. Logado: não (rodada sem cofre).
Pedidos feitos: 8 curls, 0 carregamentos (excedente: não).

## Concordâncias e divergências

- Concordo com o `LUC-1`: vi os campos extras também pelo lado do navegador.
- Divirjo da gravidade do `LUC-2`: a página `/admin` devolve o mesmo HTML da página inicial (mesmo tamanho de resposta). Pode ser só a casca do site. Não repeti o achado; deixei para o validador.

## Achados

### ENZ-1. Falta a política de segurança de conteúdo (CSP)

- Severidade: média
- Confiança: alta
- Status: confirmado (observado)
- Origem: ao vivo
- Onde: cabeçalhos da resposta de `https://exemplo.com.br/`
- Evidência: `curl -sI` devolveu 200 sem o cabeçalho `content-security-policy`.
- Impacto: se algum dia entrar um script indevido na página, o navegador não tem ordem para barrar.
- Correção: adicionar o cabeçalho com `default-src 'self'; frame-ancestors 'none'; object-src 'none'` e ajustar.
- Esforço: pequeno
- Referência: OWASP ASVS 14.4 · CWE-693

### ENZ-2. Domínio sem registro DMARC

- Severidade: baixa
- Confiança: alta
- Status: confirmado (observado)
- Origem: ao vivo
- Onde: DNS de `exemplo.com.br`
- Evidência: a consulta ao registro `_dmarc.exemplo.com.br` não devolveu resposta.
- Impacto: fica mais fácil mandar e-mail falso em nome da empresa.
- Correção: publicar um registro DMARC começando em `p=none` com relatório, e endurecer depois.
- Esforço: pequeno
- Referência: RFC 7489

## Pontos fortes

- Conexão segura com redirecionamento correto de `http` para `https`.
- Nenhum arquivo sensível exposto nos caminhos conferidos (uma tentativa por caminho).
- Página de erro amigável, sem detalhe técnico.

## O que não consegui ver (e por quê)

- Cookies de sessão e teste de saída (logout): sem área logada nesta rodada.

## Autoverificação

- [x] Todo achado tem evidência reproduzível e origem informada
- [x] Nenhum segredo, cookie ou dado pessoal no arquivo
- [x] Nenhum achado repetido dos anteriores (nem inflado para cumprir cota)
- [x] Orçamento HTTP respeitado e contado com honestidade
- [x] Nada foi alterado no alvo e temporários apagados
