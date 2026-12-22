# GbCL manuscript

This directory contains the Springer Lecture Notes in Computer Science (LNCS) LaTeX manuscript for the GbCL article.

The current draft contains Section 3, **Design Requirements**. Sections 1 and 2 have not yet been drafted; `main.tex` sets the section counter so the completed section retains its planned number during incremental development.

## Build

The build requires a TeX installation providing the Springer `llncs` class, `latexmk`, `newtxtext`, and `newtxmath`. The manuscript scaffold follows the Springer Nature LaTeX proceedings-template conventions available from the [official LaTeX author-support page](https://www.springernature.com/gp/authors/campaigns/latex-author-support).

From this directory, run:

```bash
make pdf
```

The generated PDF and temporary files are written to the ignored `build/` directory. Springer template files are not copied into this repository. If a local template must be used later, place it in the ignored `vendor/` directory unless its redistribution terms permit committing it.

The manuscript title, author metadata, abstract, venue-specific declarations, and submission package remain subject to review before submission.
