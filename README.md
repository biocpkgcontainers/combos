# combos

Records of the package combinations requested at
[biocpkgcontainers.org/request](https://biocpkgcontainers.org/request). Each
combination is built into container images by
[biocpkgcontainers](https://github.com/biocpkgcontainers/biocpkgcontainers).

## Requests

A request on the [request page](https://biocpkgcontainers.org/request) adds
`specs/<id>.json` to this repository and starts a build of its targets. Images
named after the combo id need no approval. Requesting the same combination
again adds any new targets to the existing file.

A request can also ask for a custom name. The request opens a pull request that
adds `aliases/<name>.json`; the images under that name are published after a
maintainer merges it.

A daily build checks every combination and rebuilds its images when an
installed package has a new version, the base image changes or the build code
changes. The status of a combination is at
`https://biocpkgcontainers.org/c/<id>`.

## Images

| variant | image | base |
|---|---|---|
| bioconductor | `ghcr.io/biocpkgcontainers/biocpkg-combo-<id>` | `ghcr.io/bioconductor/bioconductor` |
| bioc2u | `ghcr.io/biocpkgcontainers/biocpkg-combo-bioc2u-<id>` | `ghcr.io/bioconductor/bioc2u-user` |

Tags: `release` and the release branch name, such as `RELEASE_3_23`, for
Bioconductor release; `devel` for Bioconductor devel. bioc2u images exist for
Bioconductor release only. A merged custom name takes the place of `<id>` and
has the same tags.

```sh
docker pull ghcr.io/biocpkgcontainers/biocpkg-combo-434da92b86a4178f:release
docker pull ghcr.io/biocpkgcontainers/biocpkg-combo-bioc2u-434da92b86a4178f:RELEASE_3_23
docker pull ghcr.io/biocpkgcontainers/biocpkg-combo-my-rnaseq:devel
```

## Files

`specs/434da92b86a4178f.json`:

```json
{
  "packages": [
    {
      "deps": true,
      "name": "DESeq2",
      "suggests": false
    },
    {
      "deps": true,
      "name": "limma",
      "suggests": true
    }
  ],
  "schema": 1,
  "targets": [
    {
      "branch": "devel",
      "variant": "bioconductor"
    },
    {
      "branch": "release",
      "variant": "bioconductor"
    }
  ]
}
```

- `packages`: 1 to 100 entries, unique by name.
  - `name`: R package name, as published on Bioconductor or CRAN.
  - `deps`: also install its strong dependencies (Depends, Imports and
    LinkingTo, recursively). With `false` the package is installed without
    them, and the packages it depends on directly must be in the base image
    or come from another entry.
  - `suggests`: also install the packages it suggests, each with its strong
    dependencies. Suggested packages that are not available are skipped.
- `schema`: `1`.
- `targets`: 1 to 4 unique entries, each a `branch` (`release` or `devel`) and a
  `variant` (`bioconductor` or `bioc2u`).

`aliases/my-rnaseq.json`:

```json
{
  "combo": "434da92b86a4178f"
}
```

A custom name has 3 to 40 lowercase letters, digits and single hyphens, and
starts and ends with a letter or digit. It cannot be 12 or 16 hexadecimal
characters, start with `bioc2u-`, or be one of `bioc2u`, `biocpkg`, `combo`,
`devel`, `latest` and `release`.

Files are written as `json.dumps(obj, indent=2, sort_keys=True) + "\n"`, with
packages sorted by name and targets by branch, then variant. `specs/` and
`aliases/` contain only these files and `.gitkeep`.

## Combo ids

The id is the first 16 hexadecimal characters of the SHA-256 of the canonical
JSON of `schema` and `packages`: packages sorted by name in code-point order,
keys sorted, no whitespace, ASCII. Targets are not part of the id.

```python
import hashlib
import json

def combo_id(packages):
    spec = {"schema": 1, "packages": sorted(packages, key=lambda p: p["name"])}
    text = json.dumps(spec, sort_keys=True, separators=(",", ":"), ensure_ascii=True)
    return hashlib.sha256(text.encode()).hexdigest()[:16]
```

## Validation

Every pull request and every push to `main` runs the validator from the builder
repository. With a checkout of
[biocpkgcontainers](https://github.com/biocpkgcontainers/biocpkgcontainers):

```sh
python3 ../biocpkgcontainers/scripts/combos.py validate --root .
python3 ../biocpkgcontainers/scripts/combos.py id --spec specs/434da92b86a4178f.json
```
