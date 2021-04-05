The ***folders*** for the MIP* website are organized in the following manner:
- `gerby-website` contains all of the files that run the website, both frontend and backend components
- `latex` contains all the LaTeX documents rendered by the website
- `plastex` contains the plasTeX rendering utility that converts LaTeX documents into tag files that the Gerby backend can process

In the root directory, there are a few important files to take note of:
- `chapters` stores a list of all the filenames of the .tex files in `latex`; this list is the list of all files meant to be rendered by the Gerby backend.
- Python files:
   - `add_previews.py`
   - `make_book.py`
   - `make_doc.py`
   - `make_pdf.py`
   - `pdf_tagger.py`
   - `tagger.py`
   - `update.py`
