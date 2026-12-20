# homebrew-gronx

Homebrew tap for [gronx](https://github.com/GabrielMatozo/gronx) — a fast,
safe Rust port of gron: make JSON greppable.

## Install

```console
$ brew tap GabrielMatozo/gronx
$ brew install gronx
```

Or in one step:

```console
$ brew install GabrielMatozo/gronx/gronx
```

Installs the `gronx` binary, shell completions (bash/zsh/fish), the man page,
and the wrapper scripts (`gronx-to-csv`, `gronx-to-yaml`, `gronx-to-toml`,
`gronx-diff`, `gronx-validate`, `gronx-jq`).

## Formula

`Formula/gronx.rb` builds from the tagged release source tarball and pins its
SHA-256. It is generated from the upstream `packaging/homebrew/gronx.rb` via
`scripts/update-packaging.sh`.
