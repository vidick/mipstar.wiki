The updater script works by establishing an ssh connection with the website server via [Paramiko](http://www.paramiko.org/) and executing different Python scripts located in the root directory of this repository (_e.g.,_ `tagger.py`, `make_doc.py`, `make_book.py`, `make_pdfs.py`, `pdf_tagger.py`, `add_previews.py`). The updater script is triggered via GitHub Actions whenever a contributor pushes to the master branch.

## Checking for differences
When the updater script is run by a user, in order to determine if LaTeX documents need to be re-rendered by plasTeX, the `git fetch` command is executed, followed by `git diff` to check if there have been changes made to any of the LaTeX files since the last time the updater script was run.

If differences are found, then the script performs a `git merge` to merge the changes on GitHub with the files on the website server. Afterward, additional steps are performed to re-render the website, regenerate the website's PDF files and update its tag database. If no differences are found, then the updater script skips the re-rendering step (this can be overridden adding the optional `-f` flag when running the script in the terminal).

## GitHub Actions
A GitHub Actions [task](https://github.com/vidick/mipstar/blob/master/.github/workflows/main.yml) has been configured to trigger every time a contributor pushes to the master branch. This task installs the updater script's dependencies onto a remote Ubuntu server and updates the website.