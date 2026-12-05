# effectcraft (Vibeclones mirror)

Hosted copies of the browser (WebAssembly) builds of [effectcraft](https://github.com/storytold/effectcraft), a After Effects-style motion graphics tool by ArtCraft. This repo only mirrors upstream release zips; the code is theirs.

- Latest: `/effectcraft/latest/`
- Specific version: `/effectcraft/v<version>/`
- Version list: `/effectcraft/versions.json`

Each version folder is the unmodified contents of upstream's `effectcraft-web-<version>.zip` release asset, including its license files. One exception: GitHub refuses files over 100 MB, so where a program file is over 95 MB, `scripts/shrink.py` stores it compressed (`.wasm.gz`), adds a short script to `index.html` and `worker.js` that unpacks it as the app loads, and updates the offline file list in `sw.js`. Upstream license: Apache-2.0. A scheduled workflow mirrors new releases.
