This page serves to give a general overview of how all the components of the MIP* website work together. These are the main components of the website:
1. LaTeX documents
2. LaTeX Label Tagger (`tagger.py`)
3. `make_book`/`make_doc`
4. PlasTeX (LaTeX-to-HTML Renderer)
5. PDF Generation
6. Gerby Backend
7. Updater Script

The following sections describe the flow of actions that the server performs when the website needs to be updated (_e.g._, a contributor has made changes/additions to some of the LaTeX documents).

## The Tag System
When a new version of the website needs to be generated, the LaTeX documents are "tagged" by the LaTeX Label Tagger. In this process, the Tagger will read through all the .tex files and find every occurrence of a label command (`\label{}`). Then, it will assign each one of these labels a unique 4 digit alphanumeric identifier, which are called _**tags**_. These identifiers form the basis of links on the website, where each chapter, section, theorem, etc. is referenced by its tag; this tag system also allows items to retain a permalink. Every tag and its LaTeX label are stored in a root-level file called `tags`.

## `make_book`/`make_doc`
After the documents are tagged, they are combined into a single document. There are two scripts that accomplish this: `make_book.py` and `make_doc.py`. 

### `make_book.py`
`make_book.py` consolidates all the documents into one file (`book.tex`). This resulting file is meant to be compiled into a PDF and viewed.

### `make_doc.py`
`make_book.py` also consolidates all the documents into one file (`make_doc.tex`); however, the resulting file serves a different purpose. In particular, `make_doc.tex` is processed by PlasTeX, which converts the chapters, sections, theorems, etc. into HTML documents. Because PlasTeX has limited support for LaTeX packages, many packages in the preamble.tex are stripped out in the consolidation process, so as to not cause issues with rendering later on.

## PlasTeX Rendering
After the documents are tagged and consolidated, plasTeX is run to convert `make_doc.tex` into a series of HTML files, which will ultimately be displayed on the website. PlasTeX generates HTML files for each: 
- part
- chapter
- section
- subsection
- definition
- theorem
- lemma
- fact
- equation
- proof

## PDF Generation
When PlasTeX finishes rendering, the next step is to generate PDFs for each corresponding chapter document, as well as the entire "book." In this PDF generation step, invisible tag anchors are also added to each LaTeX document; this enables the View As PDF button on the website to automatically jump to the correct section. This "invisible tagging" is done in the `pdf_tagger.py` file.

## Gerby Backend
Finally, when the rendering and PDF generation steps are completed, the website's Gerby backend component regenerates its database of tags, to account for any updates in existing tags or new tags that have been found by the tagger (see [The Tag System](https://github.com/vidick/mipstar/wiki/A-High-Level-Overview#the-tag-system) for more info).

## Updater Script
The role of the updater script `update.py` is to check if there have been any edits made to the LaTeX documents and re-render the website based on the new changes; the flow of actions described above explain the steps the updater script performs when updating the website. For more technical details see [Updater Script](https://github.com/vidick/mipstar/wiki/Updater-Script-(update.py)).