## Overview
This page serves to give a general overview of how all the components of the MIP* website work together. These are the main components of the website:
1. LaTeX documents
2. `make_book`/`make_doc`
2. LaTeX Label Tagger (`tagger.py`)
3. PlasTeX (LaTeX-to-HTML Renderer)
4. Gerby Backend
5. Updater Script

## The Tag System
When a new version of the website needs to be generated, the LaTeX documents are "tagged" by the LaTeX Label Tagger. In this process, the Tagger will read through all the .tex files and find every occurrence of a label command (`\label{}`). Then, it will assign each one of these labels a unique 4 digit alphanumeric identifier, which are called **tags**. These identifiers form the basis of links on the website, where each chapter, section, theorem, etc. is referenced by its tag; this tag system also allows items to retain a permalink. Every tag and its LaTeX label are stored in a root-level file called `tags`.

## `make_book`/`make_doc`
After the documents are tagged, they are combined into a single document. There are two scripts that accomplish this: `make_book.py` and `make_doc.py`.

## PlasTeX Rendering
After the documents are tagged, 