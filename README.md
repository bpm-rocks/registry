BPM Package Registry
====================

The list of packages that [`bpm`] installs by name. `bpm install is` reads `packages/is.ini` from this repository and downloads the archive it names. Browse the packages at <https://bpm-rocks.github.io/>, which is built from this repository.


Package files
-------------

Each package is one file, `packages/NAME.ini`, where `NAME` is the name used with `bpm install` (lowercase letters, numbers, `-` and `_`):

    [is]
    type=library
    description=Functions to determine properties of variables and functions.
    license=MIT
    projectUrl=https://github.com/bpm-rocks/is
    downloadUrl=https://github.com/bpm-rocks/is/archive/refs/tags/1.1.0.tar.gz
    readmeUrl=https://raw.githubusercontent.com/bpm-rocks/is/{version}/README.md

    [versions]
    1.0.1=https://github.com/bpm-rocks/is/archive/refs/tags/1.0.1.tar.gz
    1.1.0=https://github.com/bpm-rocks/is/archive/refs/tags/1.1.0.tar.gz
    2.0.0=https://github.com/bpm-rocks/is/archive/refs/tags/2.0.0.tar.gz

The `[NAME]` section, named like the file, describes the package:

| Key           | Value                                                                  |
|---------------|------------------------------------------------------------------------|
| `type`        | `library`, `command`, or `library,command` when it is both             |
| `description` | One sentence                                                           |
| `license`     | The license, such as `MIT`                                             |
| `projectUrl`  | The project's home page (https)                                        |
| `downloadUrl` | The archive that bpm 1.x installs (https); see below                   |
| `readmeUrl`   | Optional. The README's Markdown source (https); see below              |

The `[versions]` section lists every release as `VERSION=ARCHIVE_URL`, one line per version, in ascending order. Versions are [semantic versions](https://semver.org/) (`1.2.3`, no `v`). Archives are `.tar.gz`, `.tar.bz2`, `.tar` or `.zip` files; for GitHub use the tag archive, `https://github.com/OWNER/REPO/archive/refs/tags/VERSION.tar.gz`, which does not change after the release.

bpm 2 installs the highest version in `[versions]` that matches the requested range (`*` by default, or a range such as `^2.0.0` from `bpm.ini`).


### `readmeUrl`

The [website](https://bpm-rocks.github.io/) shows the README of each package's latest version. `readmeUrl` says where to download its Markdown source, so a project on any host can have its README shown. `{version}` stands for a version from `[versions]`, and should give the README of that release:

| Host     | `readmeUrl`                                                                  |
|----------|------------------------------------------------------------------------------|
| GitHub   | `https://raw.githubusercontent.com/OWNER/REPO/{version}/README.md`           |
| GitLab   | `https://gitlab.com/OWNER/REPO/-/raw/{version}/README.md`                    |
| Codeberg | `https://codeberg.org/OWNER/REPO/raw/tag/{version}/README.md`                |
| Your own | `https://example.com/sample/{version}/README.md`                             |

Write `v{version}` when the tags start with a `v`. The URL must be https, without a user name or password, and `{version}` is its only placeholder. The site renders the Markdown with GitHub's Markdown renderer, which removes scripts and other unsafe HTML, and makes relative links and images point next to the README (on GitHub, at the tagged files). Without `readmeUrl`, the site asks GitHub for the README of a GitHub archive, and shows no README for other hosts.


### `downloadUrl` stays on 1.x

bpm 1.x does not know about `[versions]` or ranges: it always installs `downloadUrl`. Libraries made for bpm 2 (2.0.0 and up for the bpm-rocks libraries) do not load bpm themselves and rely on bpm 2 to load their dependencies, so they break under bpm 1.x. While bpm 1.x is still in use, keep `downloadUrl` on the newest release that works with bpm 1.x, and only add newer releases to `[versions]`. A package that never needed bpm 2 can point `downloadUrl` at its newest release.


Adding a package or a version
-----------------------------

Open a pull request that changes `packages/`:

* **New package:** add `packages/NAME.ini` with both sections, and a `readmeUrl` so the website shows the README. The name must not be taken yet, and the archive must contain a `bpm.ini` so bpm can load it (see the [bpm README](https://github.com/bpm-rocks/bpm#readme)).
* **New version:** tag the release in your project, then add one line at the end of `[versions]`. Leave `downloadUrl` alone unless the release still works with bpm 1.x.

CI runs `util/validate`, which checks every file: the section name matches the file name, the required keys are present, `type` is valid, URLs use https, `readmeUrl` is valid, versions are valid and ascending, every archive downloads and `readmeUrl` downloads for the last version. Run it yourself before opening the pull request (Bash and curl are all it needs):

    util/validate             # Everything, including downloads
    util/validate --offline   # Skip the download checks

See [CONTRIBUTING.md](CONTRIBUTING.md) for more. This repository is under an [MIT License](LICENSE.md).


[`bpm`]: https://github.com/bpm-rocks/bpm
