[![Jupyter Book Badge](https://img.shields.io/badge/jupyter-book-orange?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABwAAAAZCAMAAAAVHr4VAAAAXVBMVEX////v7+/zdybv7+/zdybv7+/zdybv7+/zdybv7+/zdybv7+/zdybv7+/zdybv7+/zdybv7+/zdybv7+/v7+/zdybv7+/zdybv7+/v7+/zdybv7+/zdybv7+/zdyaSmqV2AAAAHXRSTlMAEBAgIDAwQEBQUGBgcHCAgJCQoLCwwMDQ4ODw8MDkUIUAAADJSURBVHjaddAFkgNBCAXQP+7uAvc/5tLFVseYF8crUB0560r/5gwvjYYm8gq8QJoyIJNwlnUH0WEnART6YSezV6c5tjOTaoKdfGXtnclFlEBEXVd8JzG4pa/LDql9Jff/ZCC/h2zSqF5bzf4vqkgNwEzeClUd8uMadLE6OnhBFsES5niQh2BOYUqZsfGdmrmbN+TMvPROHUOkde8sEs6Bnr0tDDf2Roj6fmVfubuGyttejCeLc+xFm+NLuLnJeFAyl3gS932MF/wBoukfUcwI05kAAAAASUVORK5CYII=)](https://noaa-cefi-portal.github.io/cefi-cookbook/content/cefi_goal.html)
# NOAA Changing, Ecosystems, and Fisheries Initiative (CEFI) Data Cookbook

## How to Use the CEFI Cookbook ?
The CEFI Cookbook aims to provide valuable information to users of varying expertise levels. We encourage users to navigate directly to specific topics and pages as needed. Our goal is to make each topic and page self-contained, providing links to associated resources when prior knowledge is required. A quick breakdown of the resources provided is shown below

## What resources are provided
- Introduction to CEFI
- Introduction to regional MOM6
- Computational environment setup for CEFI analyses
- Tutorials on accessing CEFI related data
- Derivation of marine resource related indexes
- Free and light cloud computation

You need to activate the environment you used to install the build tools. For example if you used a virtual environment called .vene use:
```
source .venv/bin/activate
```
N.B. For some changes, jupyter-book will not be aware that the structure has changed. It has no internal tracking
mechanism. Therefore, before publishing, it's a good idea to build the entire book from scratch to make sure all the
changes are applied.

To clean:
 ```
jupyter-book clean .
```

To build:
```
BASE_URL="/cefi-cookbook" jupyter book build --html
```

To publish on github pages:
```
ghp-import -n -p -f _build/html
```

To view locally with a server (use the port of your choice):
```
jupyter book start
```
and open
the URL that is printed on your console 
in your browser.
