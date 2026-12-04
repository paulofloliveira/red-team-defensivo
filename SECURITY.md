# Segurança e uso responsável

## O que este método faz

Este repositório contém instruções (prompts) para agentes de IA fazerem uma **revisão defensiva**: eles observam um sistema, leem o código que você indicar e escrevem um relatório. Eles **não** exploram falhas, não enviam ataques, não alteram nada e não mandam mensagens a ninguém.

## Use só no que é seu

Rode uma rodada apenas em:

- sistemas que pertencem a você; ou
- sistemas cujo dono autorizou a revisão **por escrito**, dizendo o que pode ser olhado.

Mesmo um teste que só observa pode violar a lei ou os termos de uso de um serviço quando feito sem autorização. A responsabilidade pelo uso é de quem roda a rodada.

## O que nunca deve entrar aqui

- Relatórios de rodadas reais, mesmo com dados mascarados.
- Senhas, chaves, tokens, cookies ou arquivos de sessão.
- Dados pessoais de qualquer pessoa.

O `.gitignore` já bloqueia os arquivos de rodada e os formatos mais comuns de segredo. Confira com `git status` antes de enviar qualquer coisa.

## Limites conhecidos

- Os agentes podem errar: um achado é uma hipótese com evidência, não uma sentença. Por isso existe o papel de validador e por isso todo achado traz o passo para repetir.
- Um agente que lê o conteúdo do alvo pode encontrar texto escrito para enganá-lo. Os prompts mandam tratar esse texto como dado, nunca como ordem, mas nenhuma instrução elimina esse risco. Revise o relatório antes de agir.
- O método não substitui um teste de invasão feito por profissionais nem uma auditoria formal.

## Como avisar de um problema neste repositório

Se você encontrar algo neste repositório que possa causar dano (uma instrução que leve um agente a agir fora das regras, um dado sensível publicado por engano), use o aviso privado do GitHub: aba **Security** do repositório, botão **Report a vulnerability**. Se essa opção não estiver disponível, abra uma issue dizendo só que há um problema de segurança, sem os detalhes, e aguarde o contato.

Não publique os detalhes antes da correção.
