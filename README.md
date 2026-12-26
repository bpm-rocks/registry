BPM Package Registry
====================

The list of packages that [`bpm`] installs by name. `bpm install is` reads `packages/is.ini` from this repository and downloads the archive it names. Browse the packages at <https://bpm-rocks.github.io/>, which is built from this repository.


Package files
-------------

Each package is one file, `packages/NAME.ini`, where `NAME` is the name used with `bpm install` (lowercase letters, numbers, `-` and `_`, but not `install` or `versions`):

    [is]
    type=library
    description=Functions to determine properties of variables and functions.
    license=MIT
    projectUrl=https://github.com/bpm-rocks/is
    readmeUrl=https://raw.githubusercontent.com/bpm-rocks/is/{version}/README.md

    [versions]
    1.0.1=https://github.com/bpm-rocks/is/archive/refs/tags/1.0.1.tar.gz
    1.1.0=https://github.com/bpm-rocks/is/archive/refs/tags/1.1.0.tar.gz
    2.0.0=https://github.com/bpm-rocks/is/archive/refs/tags/2.0.0.tar.gz

The `[NAME]` section, named like the file, describes the package:

| Key           | Value                                                                                     |
|---------------|-------------------------------------------------------------------------------------------|
| `type`        | `library`, `command`, or `library,command` when it is both                                |
| `description` | One sentence                                                                              |
| `license`     | The license, such as `MIT`                                                                |
| `projectUrl`  | The project's home page (https)                                                           |
| `readmeUrl`   | Optional. The README's Markdown source (https); see below                                 |
| `downloadUrl` | Optional. The archive to install when there is no `[versions]` section (https); see below |
| `include`     | Only for a library without `bpm.ini`. The file to load; see below                         |
| `seeAlso`     | Optional. One line of prose comparing the package to alternatives; see below              |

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


### `downloadUrl`

Leave it out and list releases in `[versions]` instead. bpm 2 only reads `downloadUrl` when a package has no `[versions]` section, and then installs it for any version range (with a warning unless the range is `*`). bpm 1.x always installed `downloadUrl`, but the registry no longer supports bpm 1.x, and none of the packages here set it. A package file needs at least one version in `[versions]`, or a `downloadUrl`.


### Packages without `bpm.ini`

bpm reads what to load and which programs to install from the `bpm.ini` in the package's archive. For a project that has none, put `include` and `[install]` here, as they would be in `bpm.ini`:

    [sample]
    type=library,command
    description=A sample package that has no bpm.ini.
    license=MIT
    projectUrl=https://github.com/you/sample
    include=lib/sample.sh

    [versions]
    1.0.0=https://github.com/you/sample/archive/refs/tags/1.0.0.tar.gz

    [install]
    sample=bin/sample

* `include=FILE` in the `[NAME]` section is the file that `bpm::include` loads. A library needs it.
* `[install]` lists programs as `NAME=FILE`: the command `NAME` (lowercase) runs `FILE`. A command needs it. `FILE` must be executable in the archive.

Files are relative to the package and must stay inside it. The information is for every version in `[versions]`, so leave out versions where these files don't exist. A version whose archive has a `bpm.ini` uses only that file. There is no way to list dependencies here; a package that needs other packages must have its own `bpm.ini`.

bpm 2.4.0 and newer read this. Older versions ignore it: they install the package's files with a warning, without the command, and `bpm::include` doesn't find the library.


### `seeAlso`

Optional. One line of prose, shown on the [website](https://bpm-rocks.github.io/), that places the package among its alternatives, so someone choosing a package can see the trade-offs. Keep it neutral and factual: describe what each option is better or worse at, including other packages in this registry, and do not favour any owner. Only `` `backticks` `` are rendered, as inline code, the same as `description`. bpm itself ignores this field.


Adding a package or a version
-----------------------------

Open a pull request that changes `packages/`:

* **New package:** add `packages/NAME.ini` with both sections, and a `readmeUrl` so the website shows the README. Do not add a `downloadUrl`; `[versions]` is what bpm 2 installs. The name must not be taken yet, and the archive should contain a `bpm.ini` so bpm can load it (see the [bpm README](https://github.com/bpm-rocks/bpm#readme)). When it does not, add [`include` or `[install]`](#packages-without-bpmini).
* **New version:** tag the release in your project, then add one line at the end of `[versions]`.

CI runs `util/validate`, which checks every file: the section name matches the file name, the required keys are present, `type` is valid, there is a version or a `downloadUrl`, URLs use https without a user name or password, `readmeUrl` is valid, versions are valid and ascending, every archive downloads and `readmeUrl` downloads for the last version. It also lists the last version's archive: without a `bpm.ini` in it, the package needs `include` or `[install]`, with files that are in the archive. Run it yourself before opening the pull request (it needs Bash, curl, tar and, for `.zip` archives, unzip):

    util/validate             # Everything, including downloads
    util/validate --offline   # Skip the download checks

`util/test-validate` tests `util/validate` itself with the package files in `util/test/`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for more. This repository is under an [MIT License](LICENSE.md).


[`bpm`]: https://github.com/bpm-rocks/bpm
