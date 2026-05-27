---
icon: lucide/download
---

# Install

Praxis ships as a single static Go binary. The three install paths below land
the `praxis` command on your `$PATH`.

## From a binary release

A tagged `v0.1.0` release is in flight. Once it lands, per-platform tarballs
will be published to the
[Releases](https://github.com/michael-duren/praxis/releases) page. The general
pattern (substitute the archive name for your platform):

```sh
curl -L https://github.com/michael-duren/praxis/releases/download/v0.1.0/praxis_linux_amd64.tar.gz \
  | tar -xz
install -m 0755 praxis "$HOME/.local/bin/praxis"
praxis version
```

`/usr/local/bin/praxis` works too if you prefer a system-wide install — just
make sure the chosen directory is on your `$PATH`.

!!! note "Until v0.1.0 is tagged"
    Use the **from-source** or **`go install`** paths below. The
    `praxis` command they produce is functionally identical to the
    release binary; only the embedded build metadata (`praxis version`
    output) differs.

## From source

Praxis is built with the Go toolchain declared in `go.mod`. The required
version is **Go 1.26.3** or newer (see `go.mod:3`).

```sh
git clone https://github.com/michael-duren/praxis.git
cd praxis
go build -o praxis ./cmd/praxis
install -m 0755 praxis "$HOME/.local/bin/praxis"
```

The repository's `Makefile` provides two convenience targets (`Makefile:11`
and `Makefile:20`):

| Target         | What it does                                    |
|----------------|-------------------------------------------------|
| `make build`   | Builds `bin/praxis` in the repo.                |
| `make install` | Builds and installs to `$HOME/.local/bin/praxis`. |

## With `go install`

If you only need the binary on `$PATH` and don't care about a checkout:

```sh
go install github.com/michael-duren/praxis/cmd/praxis@latest
```

This drops `praxis` into `$(go env GOBIN)` (default: `$(go env GOPATH)/bin`).
Make sure that directory is on your `$PATH`.

## Verify

```sh
praxis version
```

A working install prints the version, the commit, the build date, and the Go
toolchain version, for example:

```text
praxis 0.0.0-dev
commit:  unknown
built:   unknown
go:      go1.26.3
```

A `go install` or `go build` from a working tree produces `0.0.0-dev` with
`commit` and `built` set to `unknown` — that is expected
(`cmd/praxis/main.go:15-19`). Tagged release tarballs carry real values
injected via `-ldflags`.

## Supported platforms

Praxis is developed and tested on Linux and macOS. Release tarballs
published to GitHub use platform-suffixed names like
`praxis_linux_amd64.tar.gz`; the README's worked example targets
`linux_amd64`. Windows is not currently a supported target.
