# Notebook de Estudos Customizável em LaTeX

Este projeto é um gerador de notebook digital e para impressão, desenvolvido em LaTeX com suporte completo a desenho de layouts geométricos (via TikZ), navegação interativa (via hiperlinks internos) e escrita multilingue/caracteres orientais (via XeCJK).

Ele foi configurado especificamente para compilação em ambiente **Windows** com a distribuição **MiKTeX**, utilizando o motor **XeLaTeX** (através da ferramenta `texify`).

---

## 🚀 Funcionalidades

- **Sumário Interativo (`\tocpage`):** Uma página inicial moderna ("MATÉRIAS") com botões numéricos clicáveis que levam você diretamente para as divisórias de seção.
- **Divisórias de Seção (`\sectioncover`):** Capas de transição elegantes com fundo escuro (`cdark`), cantos arredondados, numeração grande estilizada em dourado (`cgold`) e link de retorno ao sumário.
- **Cabeçalho de Navegação (`\drawheader`):** Todas as páginas de notas incluem um cabeçalho compacto com campos para *Tópico*, *Data* e um botão interativo de retorno rápido: `← Sumário`.
- **Estilos de Páginas (Templates):**
  - 📝 **Página Pautada (`\linedpage`):** Layout clássico com margem vertical vermelha e linhas horizontais espaçadas a cada $0.72\text{cm}$.
  - 🎓 **Notas de Cornell (`\cornellpage`):** Layout estruturado com divisão lateral para palavras-chave/dicas e campo principal para anotações detalhadas.
  - 📄 **Página em Branco (`\blankpage`):** Layout livre/sem pauta, mantendo o cabeçalho e as margens estruturais do caderno.
  - 🇨🇳 **Grade Chinesa / Tianzige (`\chinesegridpage`):** Grade especial tracejada (campo interno de $1.38\text{cm}$) ideal para a prática de caligrafia de ideogramas CJK.

---

## 🛠️ Requisitos do Sistema e Fontes

1. **Distribuição TeX:** [MiKTeX](https://miktex.org/) instalada no Windows.
2. **Motor de Compilação:** **XeLaTeX** (obrigatório para suportar fontes do sistema operacional e o pacote `xeCJK`).
3. **Fonte CJK:** O projeto usa o pacote `xeCJK` configurado para a fonte **SimSun** (`\setCJKmainfont{SimSun}`). Certifique-se de que a fonte `SimSun` esteja instalada em seu sistema Windows ou altere para outra fonte CJK disponível (como `Microsoft YaHei` ou `PMingLiU`) no arquivo `preamble.tex`.

---

## ⚙️ Configuração do Editor (VS Code + LaTeX Workshop)

Para compilar automaticamente no VS Code utilizando a receita `texify xetex`, configure o seu arquivo `settings.json` do VS Code com as seguintes definições:

```json
"latex-workshop.latex.tools": [
  {
    "name": "texify",
    "command": "texify",
    "args": [
      "--pdf",
      "--engine=xetex",
      "--synctex=1",
      "--clean",
      "%DOC%.tex"
    ]
  }
],
"latex-workshop.latex.recipes": [
  {
    "name": "texify xetex",
    "tools": [
      "texify"
    ]
  }
],
"latex-workshop.formatting.latex": "latexindent"
```

> **Nota:** O parâmetro `--engine=xetex` instrui a ferramenta `texify` do MiKTeX a usar o compilador XeLaTeX (via executável `xelatex`), enquanto o parâmetro `--clean` remove arquivos auxiliares gerados durante o processo.

---

## 📂 Estrutura do Projeto

```text
├── main.tex                 # Arquivo principal (ponto de entrada)
├── preamble.tex             # Configuração de pacotes, cores, geometria e CJK
├── commands/
│   ├── header.tex           # Desenho do cabeçalho da página de anotações
│   ├── section-cover.tex    # Estrutura visual das capas de matéria (1 a 10)
│   ├── section-pages.tex    # Define quais páginas compõem cada matéria
│   ├── templates-cover.tex  # Capa da seção extra de modelos/templates (Seção 11)
│   └── toc.tex              # Desenho gráfico do sumário ("MATÉRIAS")
└── pages/
    ├── blank.tex            # Template: Página sem pauta
    ├── cornell.tex          # Template: Notas de Cornell
    ├── grid.tex             # Template: Grade Chinesa (Tianzige)
    └── lined.tex            # Template: Página pautada tradicional
```

---

## 🎨 Como Customizar

### 1. Alterar o Nome do Autor e Título do PDF
No arquivo `preamble.tex`, edite os metadados do documento em `\hypersetup`:
```latex
\hypersetup{
  ...
  pdfauthor={Seu Nome Aqui},
  pdftitle={Seu Título Aqui},
  ...
}
```
No arquivo `main.tex`, altere o bloco de títulos da capa (linhas 80-81):
```latex
{\fontsize{80}{90} \selectfont \textbf{Estudos}} \\[1cm]
{\fontsize{16}{19.2} \selectfont \textcolor{orange}{\bf Seu Nome Aqui}}\\[3pt]
```

### 2. Customizar Cores Globais
As cores da paleta (como o azul dos links, o fundo escuro das bordas, a margem vermelha e a cor de destaque dourada) estão centralizadas no arquivo `preamble.tex`:
```latex
\definecolor{cred}{RGB}{179,27,27}         % Vermelho das margens e detalhes
\definecolor{cdark}{HTML}{1E2336}          % Cor escura da borda externa
\definecolor{cgold}{HTML}{C8A96E}          % Dourado dos números de seção
\definecolor{cbg}{RGB}{250,250,250}        % Cor de fundo do cabeçalho
```

### 3. Adicionar Páginas a uma Matéria/Seção
No arquivo `commands/section-pages.tex`, você define a estrutura padrão que se repetirá após a capa de cada matéria. Por exemplo, se quiser que cada matéria tenha 2 páginas pautadas seguidas de 1 em branco:
```latex
\newcommand{\sectionpages}{%
  \linedpage
  \linedpage
  \blankpage
}
```

### 4. Customizar a Capa Traseira ou Seções Extras
O arquivo `main.tex` organiza sequencialmente o sumário, as 10 seções principais e a seção final de modelos. Você pode rearranjar ou adicionar comandos livremente dentro do bloco `\begin{document} ... \end{document}`.
