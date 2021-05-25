## Overview
Named destinations are a feature of PDF documents that allows you to jump to a specific section of the document as soon as you open it. This is particularly useful for the View as PDF button on the MIP* website. In order to generate PDFs with named destinations, LaTeX has a package called `hyperref` that allows you to create anchors in the LaTeX document that correspond to a certain label, using the `\hypertarget` command. When the website is updated, the `pdf_tagger.py` script takes care of adding in these anchors.

## Generation
In the `pdf_tagger.py` script, the program iterates through each chapter document and adds anchors for each tag that is present in the document. Then, when the LaTeX documents are compiled into PDFs, the named destinations will be added in.