# Exemplo de rodada (fictícia)

Esta pasta mostra o que uma rodada produz, para você entender o método sem precisar rodar nada.

**Tudo aqui é inventado.** O alvo `exemplo.com.br` é um domínio reservado para exemplos, e os achados, caminhos de arquivo, números e datas não descrevem nenhum sistema real.

Para caber numa leitura rápida, o exemplo traz só parte dos arquivos de uma rodada completa:

| Arquivo | O que é | Quem escreve |
|---|---|---|
| [quadro-da-rodada.md](quadro-da-rodada.md) | A memória comum: cada papel lê, acrescenta o seu bloco e salva | todos, um por vez |
| [impressoes-lucas.md](impressoes-lucas.md) | Relatório individual do back-end | Lucas |
| [impressoes-enzo.md](impressoes-enzo.md) | Relatório individual da segurança transversal | Enzo |
| [validacao.md](validacao.md) | Veredito sobre cada achado, antes da nota | Caio (validador) |
| [RELATORIO-RED-TEAM.md](RELATORIO-RED-TEAM.md) | O relatório final, que é a fonte dos números | Vera (compilador) |

A versão visual deste mesmo relatório é o [modelos/relatorio.html](../../modelos/relatorio.html): os números dos dois batem.

## O que observar

1. **Leitura em cadeia:** no quadro, o Enzo confirma um achado do Lucas e responde a uma pergunta dele.
2. **Validação:** o Lucas registrou dois achados. O Caio repetiu os passos e derrubou um deles (`LUC-2`), que por isso não entra na nota.
3. **Nota conferível:** a conta da nota está escrita no relatório e pode ser refeita à mão.

Os relatórios de Nina, Rita, Dina, Beto e Lia foram deixados de fora do exemplo; os achados deles aparecem só no relatório final.
