## Content  <!-- omit in toc -->

- [Bachelor Arbeit](#bachelor-arbeit)
- [Projekt Arbeit](#projekt-arbeit)
- [Set Up](#set-up)
  - [Install Latex](#install-latex)
  - [Install markdown package](#install-markdown-package)
  - [Vscode Set Up](#vscode-set-up)
- [Latex](#latex)
  - [Main file](#main-file)
  - [Header/Footer](#headerfooter)
  - [Sections](#sections)
  - [Markdown Files](#markdown-files)
  - [Images](#images)
  - [Quotes](#quotes)
  - [Bibliography](#bibliography)
  - [Font](#font)
  - [Include PDF](#include-pdf)
- [Wiki](#wiki)
  - [Github Wiki Sidebar](#github-wiki-sidebar)


<hr>

## Bachelor Arbeit

[Source Files](https://github.com/zhaw-timetable/zhawo/tree/master/docs/latex/BA)

## Projekt Arbeit

[Source Files](https://github.com/zhaw-timetable/zhawo/tree/master/docs/latex/BA)

[PDF](https://github.com/zhaw-timetable/zhawo/blob/master/docs/ProjektArbeit_ZHAWo_Bachmann_Visser.pdf)

## Set Up
You will need pdflatex and the [markdown package](https://www.overleaf.com/learn/latex/Articles/How_to_write_in_Markdown_on_Overleaf) to edit our documentations.

### Install Latex

Osx : [Install Latex](https://sourabhbajaj.com/mac-setup/LaTeX/)

Windows: [Install Latex](https://miktex.org/download)

### Install markdown package


Osx : [Installing LaTeX Packages for macTeX](https://www.youtube.com/watch?v=yOsFrt0havY)

Windows: [Installing LaTeX Packages for MikTeX on Windows](https://www.youtube.com/watch?v=_6GdlfLC1lY)

### Vscode Set Up
We recommend using Vscode to edit your Latex files.

Install [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop).

Add to settings:

```
  "latex-workshop.latex.recipes": [
    {
      "name": "pdflatex ➞ bibtex ➞ pdflatex`×2",
      "tools": ["pdflatex", "bibtex", "pdflatex", "pdflatex"]
    }
  ],

  "latex-workshop.latex.tools": [
    {
      "name": "pdflatex",
      "command": "pdflatex",
      "args": [
        "--shell-escape",
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "%DOC%"
      ],
      "env": {}
    },
    {
      "name": "bibtex",
      "command": "bibtex",
      "args": ["%DOCFILE%"],
      "env": {}
    }
  ],
  "latex-workshop.view.pdf.viewer": "tab"
```

## Latex

### Main file

pdf_doc.tex

all sections included

```latex
%Name of Section
\include{nameoffile}
```

### Header/Footer

The Header and Footer are created using the fancyhdr package.
In Main File:

```latex
% Header & Footer
\pagestyle{fancy}
\fancyhf{}
\lhead{PA - 2018}
\chead{ZHAWo}
\rhead{\theauthor}
\lfoot{}
\cfoot{\thepage}
\rfoot{}
```

### Sections

A new .tex file is created for each section.
Add ref to the root file to each section so that build on save works from the sections.

```latex
% !TEX root = pa_doc.tex
```

Example Code -> test.tex:

```latex
% !TEX root = pa_doc.tex
\begin{markdown}

# Test title
some text
## Testing tex commands

\blindtext
\cite{DUMMY}

\end{markdown}
```

You can use both latex and Markdown syntax.

### Markdown Files

If needed Markdown files can be included.

```latex
\markdownInput{example.md}
```

### Images

Images are placed in the _assets_ folder.

```latex
% Added as is and placed by latex
\includegraphics{./assets/zhawoLogo.png}

% width/height
\includegraphics[width=4cm]{./assets/zhawoLogo.png}

% float --> left/right/center (\usepackage[export]{adjustbox})
\includegraphics[left]{./assets/zhawoLogo.png}

% image with citation
\begin{figure}[H]
  \includegraphics[width=4cm, center]{./assets/zhawoLogo.png}
  \caption{\textsf{Our Logo{\cite{OurReadme}}}}
\end{figure}
```

Use textsf so label use san serif font

cross-references

```latex
\begin{figure}[h]
    \centering
    \includegraphics[width=0.25\textwidth]{mesh}
    \caption{a nice plot}
    \label{fig:mesh1}
\end{figure}

As you can see in the figure \ref{fig:mesh1} % adds figure number
```

https://www.overleaf.com/learn/latex/Inserting_Images

### Quotes

Typing quotations with this package is quite easy:

```latex
\say{Here, a quotation is written and even some \say{nested} quotations
are possible}
```

https://www.overleaf.com/learn/latex/Typesetting_quotations

### Bibliography

Current Cition Style: ieee
change in Main File:

```latex
\usepackage[backend=bibtex,style=ieee]{biblatex}
```

Sources are added to source.bib using the BibTeX Format:
**Book**:

```
@BOOK{DUMMY,
AUTHOR="John Doe",
TITLE="The Book without Title",
PUBLISHER="Dummy Publisher",
YEAR="2100",
}
```

**Website** and **multiple authors**:

```
@online{OurReadme,
  author = {Bachmann, Dominik and Visser, Julian},
  title = {{Readme}},
  year = 2018,
  url = {https://github.com/zhaw-timetable/zhawo},
  urldate = {2018-12-10}
}
```

Reference the source:

```latex
\cite{DUMMY}
\cite{OurReadme}
```

https://www.latex-tutorial.com/tutorials/bibtex/

### Font

Chnage Font default = Computer Modern

```latex
\usepackage[sfdefault]{roboto}  %% Option 'sfdefault' = base font, fallback
\usepackage[T1]{fontenc}
```

Find supported fonts:
http://www.tug.dk/FontCatalogue/

### Include PDF

```latex
\usepackage{pdfpages}
```

This will insert the first page of external.pdf without numbering the inserted page.

```latex
\includepdf{external.pdf}
```

If you want to the inserted page to have a page number add the option pagecommand={}. With this option, the command will be:

```latex
\includepdf[pagecommand={}]{external.pdf}
```

To insert specific pages, say pages 2, 4, and 7, use:

```latex
\includepdf[pages={2, 4, 7}, pagecommand={}]{external.pdf}
```

To insert a range of pages, say pages 9 through 13, use:

```latex
\includepdf[pages={9-13}, pagecommand={}]{external.pdf}
```


## Wiki

Todo: add more

Clone this wiki locally

`https://github.com/zhaw-timetable/zhawo.wiki.git`

### Github Wiki Sidebar

`https://www.npmjs.com/package/github-wiki-sidebar`

Usage

`github-wiki-sidebar --git-push`

Multi-level menus based on the user-defined category separator: `:`

Example

`Workflow:-Sprint-Planning-BA.md`