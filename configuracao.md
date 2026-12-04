# Configuração (preencha uma vez)

Os prompts usam dois nomes entre `< >`. Troque pelos caminhos do seu computador antes de rodar, ou diga ao agente quais são.

| Nome | O que é | Exemplo |
|---|---|---|
| `<SAIDA>` | Pasta onde cada rodada grava os arquivos. Fica **fora** deste repositório. | `C:\Users\voce\Documentos\rodadas` ou `/home/voce/rodadas` |
| `<COFRE>` | Pasta do seu cofre de segredos. **Opcional**: só é usada se você quiser revisar a área logada. | `C:\Users\voce\cofre` ou `/home/voce/cofre` |

Os prompts escrevem os caminhos com `/` (por exemplo, `<SAIDA>/<alvo>-<data>/`), que funciona no Windows, no macOS e no Linux. Use sempre o caminho completo: o atalho `~` não funciona dentro de aspas em macOS e Linux.

## Sem cofre

Se você não tiver um cofre, escreva `SEM senha na caixa` no campo **Login**. A rodada revisa a parte pública e o código-fonte, e registra a área logada como "não vista". É um jeito legítimo e seguro de começar.

## Com cofre (área logada)

A regra é uma só: **o agente nunca vê a senha**. Ele só passa caminhos para um script seu, que faz o login e guarda a sessão.

O cofre esperado tem esta forma:

```text
<COFRE>/
├── senhas/          # suas senhas, do jeito que você guarda (o agente nunca abre)
├── sessoes/         # sessões salvas pelo script, uma por site (o agente nunca abre)
└── entrar-site.py   # seu script de login
```

O script de login **não vem neste repositório**: ele depende de como você guarda suas senhas. O que ele precisa cumprir:

1. Receber: nome do site, endereço da tela de login e os seletores do campo de usuário, do campo de senha e do botão.
2. Ler a senha direto do seu cofre, sem imprimir nada na tela.
3. Fazer o login num navegador automatizado e salvar a sessão em `sessoes/<site>.json`.
4. Responder só "ok" ou "falhou", sem senha, cookie ou token na saída.

## Banco de dados (opcional)

A auditoria de banco lê apenas metadados (quais tabelas têm proteção por linha, quais regras existem). Ela exige uma chave de acesso sua. Recomendação: crie a chave só para a rodada, com o menor acesso possível, e revogue ao terminar. Prefira um script seu que aceite apenas as consultas da lista permitida, em vez de entregar a chave ao agente.

## Antes de publicar qualquer coisa

Relatórios de rodadas reais não entram neste repositório: o `.gitignore` já bloqueia. Confira com `git status` antes de enviar.
