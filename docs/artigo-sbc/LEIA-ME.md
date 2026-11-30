# Artigo do Estimation Arena (modelo SBC em LaTeX)

Artigo científico que documenta o jogo Estimation Arena, no modelo de conferências da SBC (sbc-template.sty, versão de 2017), em português e com linguagem acadêmica.

## Arquivos

- `main.tex`: texto do artigo.
- `referencias.bib`: referências bibliográficas (BibTeX).
- `sbc-template.sty` e `sbc.bst`: estilo oficial da SBC (versão atualizada em 2017).
- `figuras/`: capturas de tela do jogo usadas no artigo.
- `main.pdf`: versão compilada para conferência.

## Como abrir no Overleaf

1. No Overleaf, clique em **New Project → Upload Project** e envie o arquivo `estimation-arena-artigo-sbc.zip`.
2. Em **Menu**, confira se o compilador é **pdfLaTeX** e o documento principal é `main.tex`.
3. Clique em **Recompile**.

## Onde alterar os nomes

No início do `main.tex`, no bloco marcado com `ALTERE AQUI`:

- `\author{...}`: nomes dos autores;
- `\address{...}`: departamento, instituição, cidade e estado;
- `\email{...}`: e-mails.

Para autores de instituições diferentes, use `\inst{2}` após o nome e `\nextinstitute` no endereço, como no modelo original da SBC.

## Antes de submeter

- Se o jogo for aplicado em sala, inclua os dados da avaliação na Seção 5 (há um comentário indicando o lugar).
- Confira as datas de acesso das referências online no arquivo `referencias.bib`.
