# Comece com seu agente: Ebookfy Starter Kit

Este guia é para o agente trabalhando no **novo livro da pessoa** criado a partir deste template. Para manter ou evoluir este repositório de exemplo, leia o [AGENTS.md](https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/AGENTS.md) e o [CONTRIBUTING.md](https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/CONTRIBUTING.md).

## 1. O que é

O `promovaweb/ebookfy-starter-kit` é o modelo oficial de livro do [Ebookfy](https://github.com/promovaweb/ebookfy), o CLI da Promovaweb que compila capítulos em Markdown para PDF, EPUB e MOBI. O template já traz a ficha `ebook.toml`, capítulos de exemplo em `capitulos/`, textos editoriais em `editorial/`, registros de trabalho em `notas/` e as skills do Ebookfy instaladas em `.agents/skills/`.

**Quando não usar:**

- A pessoa quer apenas um documento curto avulso (um README ou PDF simples sem estrutura de livro).
- A pessoa prefere diagramação visual manual em ferramentas como InDesign ou Canva, em vez de texto versionado em Markdown e Git.

## 2. Olhe o ambiente e a pasta antes

Antes de criar arquivos ou instalar dependências, inspecione o ambiente da pessoa nesta ordem:

1. Confira se o diretório atual está vazio ou já tem um projeto de livro (`ebook.toml`). Nunca sobrescreva um livro existente sem confirmar com a pessoa.
2. Verifique se o Git está disponível e se há repositório iniciado na pasta.
3. Confira se o Node.js 22 ou mais novo está instalado (`node -v`). Se estiver abaixo de 22, avise a pessoa antes de prosseguir.
4. Confira se o CLI `@promovaweb/ebookfy` já existe no ambiente (`ebookfy --version`).
5. Se a pessoa já tiver um manuscrito em outro formato (Word, Google Docs, HTML ou Markdown solto), comece pela skill `ebookfy-15-migrar` em vez de começar do zero.

## 3. Instale e inicie o projeto

Instale o CLI do Ebookfy globalmente e crie a estrutura do livro na pasta do projeto:

```bash
npm install -g @promovaweb/ebookfy
ebookfy init
```

Alternativa: se a pessoa criou o repositório pelo botão **Use this template** no GitHub, clone o repositório dela e pule o `ebookfy init`.

Depois de iniciar, valide os conversores instalados na máquina (Pandoc, WeasyPrint e Calibre):

```bash
ebookfy doctor
ebookfy info
```

O `ebookfy doctor` mostra exatamente quais conversores faltam e quais formatos (`pdf`, `epub`, `mobi`) ficam disponíveis. Se faltar algum conversor necessário para o formato desejado pela pessoa, informe o link oficial de instalação:

- [Pandoc](https://github.com/jgm/pandoc) (HTML e EPUB)
- [WeasyPrint](https://github.com/Kozea/WeasyPrint) (PDF)
- [Calibre](https://github.com/kovidgoyal/calibre) (MOBI)

## 4. Credenciais e privacidade

O Ebookfy compila livros localmente na máquina e não exige chaves de API nem conta externa para gerar PDF, EPUB ou MOBI.

- Nunca peça senhas ou tokens na conversa.
- Não versione arquivos pessoais ou rascunhos privados fora do escopo do livro sem combinar com a pessoa.
- Mantenha dados sensíveis ou chaves de terceiros fora do repositório e de `notas/`.

## 5. Estrutura do projeto

Mantenha os arquivos nos lugares esperados pelo compilador:

- `ebook.toml`: ficha completa do livro (título, descrição, idioma, autoria, editora, direitos, identificador, versão, data, slug, arquivos editoriais, pasta/formatos de saída e ordem dos capítulos em `[[chapters]]`).
- `capitulos/<pasta>/CHAPTER.md`: texto de cada capítulo; imagens daquele capítulo ficam na pasta irmã `imagens/` dentro da mesma pasta.
- `editorial/`: prefácio (`prefacio.md`), créditos (`creditos.md`), autoria (`autor.md`) e capa (`capa.png`), referenciados na seção `[files]` de `ebook.toml`.
- `notas/`: briefing, fontes, pesquisa, plano e revisões (ficam fora da edição compilada).
- `ebook/`: exemplares compilados em PDF, EPUB e MOBI gerados por `ebookfy build`.
- `.agents/skills/`: skills numeradas do Ebookfy que orientam cada etapa editorial.

## 6. Fluxo e receitas comuns

### Configurar a ficha do novo livro (`ebook.toml`)

Troque os metadados de exemplo pelos dados reais do livro da pessoa (título, descrição, autoria, editora, `identifier`, `slug`, `version` e `date`), preservando os campos obrigatórios:

```toml
[book]
title = "Título do seu livro"
description = "Resumo curto da proposta do livro."
language = "pt-BR"
authors = ["Nome da Autoria"]
publisher = "Editora ou Marca"
rights = "© Nome da Autoria"
identifier = "urn:marca:slug-do-livro"
version = "0.1.0"
date = "2027-01-01"
slug = "slug-do-livro"

[files]
cover = "editorial/capa.png"
logo = "brand/logo/icon.png"
preface = "editorial/prefacio.md"
credits = "editorial/creditos.md"
author = "editorial/autor.md"

[output]
directory = "ebook"
formats = ["pdf", "epub", "mobi"]

[[chapters]]
file = "capitulos/01-abertura/CHAPTER.md"
```

### Adicionar ou mover um capítulo

1. Crie a pasta `capitulos/<ordem>-<slug>/` com `CHAPTER.md` e `imagens/` (quando houver figuras).
2. Registre o caminho em uma entrada `[[chapters]]` na posição exata de leitura em `ebook.toml`.
3. Ao mover ou renomear um capítulo, mova `CHAPTER.md` e a pasta `imagens/` juntos e atualize o caminho correspondente em `ebook.toml`.
4. Confira a ordem e os títulos com `ebookfy info`.

### Mapa rápido: etapa do livro -> skill -> comando

| Quero fazer | Skill / Arquivo | Comando |
| --- | --- | --- |
| Organizar ficha e briefing do livro | `ebookfy-01-organizar` | `ebookfy info` |
| Pesquisar fontes e planejar sumário | `ebookfy-02-pesquisar` / `ebookfy-03-planejar` | `ebookfy info` |
| Escrever capítulos e preparar figuras | `ebookfy-04-capitulos` / `ebookfy-05-imagens` | `ebookfy build` |
| Preparar capa, abertura e fechamento | `ebookfy-06-capa` a `ebookfy-11-conclusao` | `ebookfy build` |
| Revisar texto, links e formatação | `ebookfy-12-revisar` | `ebookfy info` |
| Compilar, conferir e distribuir edição | `ebookfy-13-exportar` / `ebookfy-14-distribuir` | `ebookfy build` |
| Trazer livro pronto de outro formato | `ebookfy-15-migrar` | `ebookfy info` |

## 7. Erros frequentes e o que evitar

- **Conversor ausente no `ebookfy build`:** rode `ebookfy doctor` antes de compilar para identificar se falta Pandoc, WeasyPrint ou Calibre; ajuste `formats` em `[output]` se a pessoa quiser gerar só um subconjunto (por exemplo `["pdf", "epub"]`).
- **Imagem quebrada após mover capítulo:** mantenha cada imagem dentro da pasta `imagens/` irmã do `CHAPTER.md` e use caminho relativo.
- **Capítulo fora do sumário:** criar um arquivo em `capitulos/` sem adicioná-lo em `[[chapters]]` no `ebook.toml` deixa o capítulo fora da edição.
- **Nunca edite as skills dentro do projeto do livro:** as skills de `.agents/skills/` vêm do repositório [Ebookfy](https://github.com/promovaweb/ebookfy) e são atualizadas a partir de lá.
- **Não remova os capítulos de exemplo sem confirmar:** combine com a pessoa quando limpar os arquivos de exemplo e substituir pelos capítulos reais do livro.

## 8. Testes e conferência da edição

Antes de considerar qualquer alteração ou capítulo pronto, execute na raiz do livro:

```bash
ebookfy doctor
ebookfy info
ebookfy build
```

Confirme também:

- O sumário impresso por `ebookfy info` corresponde à ordem combinada com a pessoa.
- Os arquivos gerados em `ebook/` abrem sem erro e com capa, figuras, notas e créditos corretos.
- Os links entre capítulos e caminhos de imagem em `CHAPTER.md` apontam para arquivos existentes.

## 9. Confira antes de entregar

Ao responder à pessoa no fim, informe de forma objetiva:

- Quais arquivos foram criados ou alterados (`ebook.toml`, capítulos, `editorial/`, `notas/`).
- O resultado de `ebookfy doctor`, `ebookfy info` e `ebookfy build` (quais formatos foram gerados em `ebook/`).
- O que ainda depende de decisão dela (título, autoria, capa, revisão ou limpeza dos capítulos de exemplo).

## 10. Onde achar o resto

- Repositório e manual do CLI Ebookfy: <https://github.com/promovaweb/ebookfy>
- README deste starter kit: <https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/README.md>
- Ficha de exemplo (`ebook.toml`): <https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/ebook.toml>
- Notas de trabalho (`notas/README.md`): <https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/notas/README.md>
- Guia de contribuição do template: <https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/CONTRIBUTING.md>
- Licença MIT do starter kit: <https://raw.githubusercontent.com/promovaweb/ebookfy-starter-kit/main/LICENSE>
