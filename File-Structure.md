The ***folders*** for the MIP* website are organized in the following manner:
- `gerby-website` contains all of the files that run the website, both frontend and backend components.
- `latex` contains all the LaTeX documents rendered by the website.
- `plastex` contains the plasTeX rendering utility that converts LaTeX documents into tag files that the Gerby backend can process.

In the root directory, there are a few important files to take note of:
- `chapters` stores a list of all the filenames of the .tex files in `latex`; this list is the list of all files meant to be rendered by the Gerby backend.
- Python files:
   - `add_previews.py`: Adds small previews of references to other pages on the website; for more details see ().
   - `make_book.py`: Takes all of the .tex files included in `chapters` and merges them together into a single document called `book.tex` (located in `latex`). The order that the individual .tex files are placed in is based on the order they were listed in `chapters`. `book.tex` is used to generate a full PDF version of all the chapters on the website.
   - `make_doc.py`: Merges individual .tex files together in the same fashion as `make_book.py`. The consolidated file is called `make_doc.tex` and is used by plasTeX to generate HTML fragments, which are rendered on the website.
   - `make_pdfs.py`: Generates individual PDF files for each of the chapters specified in `chapters`.
   - `pdf_tagger.py`
   - `tagger.py`
   - `update.py`
