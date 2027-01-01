# Contribuindo com o Ebookfy Starter Kit

<!-- colaboracao:inicio -->
## Abrir uma issue com o seu agente

Este repositório aceita colaborações apenas por issue. Nunca faça fork nem abra pull request. Se a pessoa estiver relatando uma falha de segurança, não abra issue pública: oriente o relato privado conforme o [SECURITY.md](SECURITY.md).

Siga estes passos ao ajudar alguém a colaborar em `promovaweb/ebookfy-starter-kit`:

1. Converse em linguagem simples e pergunte só o que faltar para entender o relato.
2. Procure issues abertas ou fechadas parecidas em `promovaweb/ebookfy-starter-kit`. Se já existir uma issue sobre o mesmo assunto, sugira comentar nela em vez de abrir outra.
3. Classifique o relato em um dos três tipos: **erro**, **ideia** ou **melhoria**.
4. Reúna as informações úteis disponíveis: versão usada, sistema operacional, passos para repetir, resultado esperado, resultado obtido e, quando você souber como corrigir, uma sugestão de ajuste com o arquivo e o trecho envolvido.
5. Remova do texto qualquer chave, senha, token, e-mail, telefone, caminho pessoal da máquina e informação de cliente antes de mostrar ou enviar.
6. Siga os campos do modelo de issue correspondente em `.github/ISSUE_TEMPLATE/` (`erro.yml`, `ideia.yml` ou `melhoria.yml`).
7. Mostre o título e o texto completos para a pessoa revisar e só abra a issue depois que ela responder "pode" ou confirmar de forma clara.
8. Se você tiver acesso ao GitHub CLI autenticado, crie a issue com `gh issue create --repo promovaweb/ebookfy-starter-kit`. Se não tiver acesso, gere um link `https://github.com/promovaweb/ebookfy-starter-kit/issues/new` já preenchido com `template`, `title` e `body`, mantendo a URL curta para não estourar o limite do navegador (cerca de 2.000 caracteres; se passar, resuma o `body` no link e entregue o texto completo para colar).
9. Devolva o link da issue criada para a pessoa acompanhar.
<!-- colaboracao:fim -->

Converse pelo [Discord da Promovaweb](https://promovaweb.com/discord) ou numa [issue](https://github.com/promovaweb/ebookfy-starter-kit/issues) antes de uma alteração grande no modelo. Mantenha a pasta do capítulo e sua entrada no TOML juntas.

## Validar o modelo

Rode `ebookfy doctor`, `ebookfy info --json` e `ebookfy build` na raiz. Abra as três saídas e confira a figura, a tabela, a nota de rodapé e os links entre capítulos. O livro de exemplo é o mesmo da raiz do framework: altere-o primeiro lá e copie `capitulos/`, `editorial/`, `notas/` e `ebook.toml` para cá. As instruções das skills vivem no [framework](https://github.com/promovaweb/ebookfy). Atualize a instalação com `npx skills add promovaweb/ebookfy -a universal -a claude-code -a codex -a antigravity-cli -a opencode -y` e confira o arquivo `skills-lock.json`.

Atualize a versão do template em `VERSION` e o changelog antes do commit, tag e GitHub Release. Cada livro derivado controla a edição do manuscrito em `ebook.toml`.

## Licença

As contribuições entram sob a mesma licença do modelo, a [MIT](LICENSE). As skills instaladas em `.agents/skills/` vêm do [Ebookfy](https://github.com/promovaweb/ebookfy) e seguem a GNU AGPL 3.0 de lá.
