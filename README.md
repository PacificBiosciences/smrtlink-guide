# SMRT Link Guide

Documentation rendered here:

https://smrtlink.how

> **Status:** under construction. The site currently serves a placeholder page
> while the content is reviewed in Bitbucket. Installation documentation is
> live at https://install.smrtlink.how.

## How this repository is hosted

The site is served by **GitHub Pages** straight from the `main` branch, root
folder (`/`), the same way as
[smrtlink-install-guide](https://github.com/PacificBiosciences/smrtlink-install-guide).
Whatever static HTML is committed to `main` is what visitors see.

| File | Purpose |
| --- | --- |
| `CNAME` | Tells GitHub Pages the custom domain is `smrtlink.how`. Must stay at the repository root. |
| `.nojekyll` | Turns off Jekyll so built MkDocs output (folders starting with `_`, etc.) is served as-is. |
| `index.html` | Placeholder page; it will be replaced by the built site. |

## Publishing the real site

When the content is ready to go public:

1. Copy the built site (and its sources) into this repository.
2. **Keep `CNAME` and `.nojekyll` at the root.** A deploy that wipes the
   repository root (for example `mike deploy` or `mkdocs gh-deploy`) will
   delete `CNAME` and the custom domain stops working. This happened once on
   the install guide. If the build tool owns the root, put a copy of `CNAME` in
   the MkDocs `docs/` folder so it is included in every build.
3. Push to `main`, then confirm https://smrtlink.how loads with HTTPS.

## Disclaimer
___

THIS WEBSITE AND CONTENT AND ALL SITE-RELATED SERVICES, INCLUDING ANY DATA, ARE PROVIDED "AS IS," WITH ALL FAULTS, WITH NO REPRESENTATIONS OR WARRANTIES OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, ANY WARRANTIES OF MERCHANTABILITY, SATISFACTORY QUALITY, NON-INFRINGEMENT OR FITNESS FOR A PARTICULAR PURPOSE. YOU ASSUME TOTAL RESPONSIBILITY AND RISK FOR YOUR USE OF THIS SITE, ALL SITE-RELATED SERVICES, AND ANY THIRD PARTY WEBSITES OR APPLICATIONS. NO ORAL OR WRITTEN INFORMATION OR ADVICE SHALL CREATE A WARRANTY OF ANY KIND. ANY REFERENCES TO SPECIFIC PRODUCTS OR SERVICES ON THE WEBSITES DO NOT CONSTITUTE OR IMPLY A RECOMMENDATION OR ENDORSEMENT BY PACIFIC BIOSCIENCES.
