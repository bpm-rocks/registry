Contributing
============

Changes to the registry are pull requests that add or change files in `packages/`. The [README](README.md) describes the file format.

1. Add a package as `packages/NAME.ini`, or add a release as one new line at the end of its `[versions]` section. Keep the versions in ascending order.
2. Point every URL at an archive that does not change, such as a GitHub tag archive (`https://github.com/OWNER/REPO/archive/refs/tags/VERSION.tar.gz`), not a branch.
3. List releases in `[versions]`; do not add `downloadUrl`, which bpm 2 only reads for a package without `[versions]`.
4. When the archive has no `bpm.ini`, add `include` or `[install]`; see [Packages without `bpm.ini`](README.md#packages-without-bpmini).
5. Run `util/validate` and fix what it reports. CI runs it on every pull request.
6. Follow the [EditorConfig] settings (spaces, LF line endings, a final newline). Lint changes to `util/` with [ShellCheck] and run `util/test-validate`; `util/validate` must keep working on Bash 3.2 with only curl, tar and unzip.

Thanks for helping out!

[EditorConfig]: https://editorconfig.org/
[ShellCheck]: https://www.shellcheck.net/
