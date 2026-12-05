# Comix.to for Tachimanga

A personal Tachimanga extension project for the Comix manga source.

## Current status

The Comix source already exists in the community-maintained Keiyoushi extension source tree:

- Source code: https://github.com/keiyoushi/extensions-source/tree/main/src/en/comix
- Source class: `eu.kanade.tachiyomi.extension.en.comix.Comix`
- Supported site hosts in the upstream module: `comix.to` and `comix.ws`
- Upstream extension library version: `1.6`

This repository is being prepared as a personal distribution/build repository. It does **not** yet contain a locally built or independently verified JAR/APK. Do not treat this repository as an installable extension repository until a release artifact and valid Tachimanga index have been published.

## Install Comix now

You do not need to wait for this personal repository to be completed if the Comix entry is available from a compatible community source repository.

Tachimanga's official documentation says extension repositories use an index URL (normally ending in `index.pb`) and that individual extension files can also be imported from the Extensions screen.

- Tachimanga repository guide: https://tachimanga.app/help/guides/repositories.html
- Tachimanga manual extension-file guide: https://tachimanga.app/help/guides/add-extension-file.html
- Keiyoushi repository: https://github.com/keiyoushi/extensions/raw/repo/index.pb

In Tachimanga, open **Browser → Extensions → +** to add a repository or select a compatible extension file. Search for **Comix** after adding a repository and refreshing the list.

## Development notes

The upstream Comix source uses the Mihon/Tachiyomi extension API and includes API request signing, site-check handling, chapter parsing, and alternate-host support. Reimplementing only a few HTML selectors would not be equivalent to the maintained source.

Any redistribution of upstream code must retain its applicable license and attribution. This project is not affiliated with Comix, Tachimanga, Mihon, or Keiyoushi.

## Next steps for this repository

1. Pin and review the upstream Comix source revision.
2. Set up a reproducible build against the matching extension library/toolchain.
3. Produce the file format Tachimanga accepts (`.jar` for its extension-file workflow).
4. Validate installation on Tachimanga iOS.
5. Publish a repository index only after the package and index have both been tested.
