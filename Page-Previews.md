## Overview
Page previews allow readers of the website to get a quick preview of referenced sections, theorems, lemmas, etc. They are generated in the updater script (`update.py`) every time the website is updated. There are two main components to page previews: a backend generation component, an HTML component, and a JavaScript component.

## The Backend Generation Component
When the updater script is run, it first renders the LaTeX documents using PlasTeX. After the HTML files are generated, we can begin to insert metadata into certain HTML link elements, so that the HTML/JavaScript component knows what to display as a preview when a reader hovers over references. In particular, the updater script will scan the HTML files for reference link elements. Afterwards, it generates an excerpt of each reference (250 characters max). Then, it inserts a `data-content` attribute into these elements, which represents the text that the page preview should show when the reference is hovered over. A second attribute called `data-shortened` is also inserted if the text in `data-content` for a reference had to be truncated to 250 characters.

## The HTML Component
On the HTML side of things, a `div` element with the class `preview-body` is placed at the end of the tag HTML template. This element is normally hidden, but when the reader hovers over a reference, it is unhidden and populated with the text supplied by the reference element's `data-content` attribute. MathJax is also enabled on this `div` element, allowing for any LaTeX code in the text to be rendered.

## The JavaScript Component
The JavaScript component serves to detect when the reader hovers over a reference link. When this occurs, the JavaScript component will unhide the preview body and position it properly, so that it appears in the right margin of the containing paragraph.

## Work-in-Progress
Currently, there isn't a good way of determining if the page preview body will take up more vertical space than is available (e.g., if a reference is close to the bottom of the page, it might be cut off if there is not enough vertical space left to accommodate it). Ideally, we would like the preview body to reposition accordingly based on available space.
