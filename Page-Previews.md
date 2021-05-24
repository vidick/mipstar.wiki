## Overview
Page previews allow readers of the website to get a quick preview of referenced sections, theorems, lemmas, etc. They are generated in the updater script (`update.py`) every time the website is updated. There are two main components to page previews: a backend generation component, an HTML component, and a JavaScript component.

## The Backend Generation Component
When the updater script is run, it first renders the LaTeX documents using PlasTeX. After the HTML files are generated, we can begin to insert metadata into certain HTML link elements, so that the HTML/JavaScript component knows what to display as a preview when a reader hovers over references. In particular, the updater script will scan the HTML files for reference link elements. Afterwards, it generates an excerpt of each reference (250 characters max). Then, it inserts a `data-content` attribute into these elements, which represents the text that the page preview should show when the reference is hovered over. A second attribute called `data-shortened` is also inserted if the text in `data-content` for a reference had to be truncated to 250 characters.

## The HTML Component


## The JavaScript Component
