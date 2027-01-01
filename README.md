# homebrew-sudo-secretspec

Homebrew tap for [sudo-secretspec](https://github.com/frdminc/sudo-secretspec), a privilege-separated and value-free-audited SecretSpec distribution for autonomous local agents.

The tap currently publishes **sudo-secretspec 0.21.1-sudo.17**, with a bottle for `arm64_golden_gate` hosted on the matching [sudo-secretspec release](https://github.com/frdminc/sudo-secretspec/releases/download/v0.21.1-sudo.17).

## Install

The tap name is `frdminc/sudo-secretspec`:

```sh
brew tap frdminc/sudo-secretspec
brew install frdminc/sudo-secretspec/sudo-secretspec
```

The repository also includes `cmd/brew-sudo-secretspec-install`, a helper that installs the stable bottle and keeps one verified keg. It refuses to run as root, checks that the local tap checkout is the official one, on `main`, clean, and current, and verifies the installed version afterwards.

```sh
cmd/brew-sudo-secretspec-install
```

Usage: `cmd/brew-sudo-secretspec-install [--build-from-source] [required-release-version]`. Both arguments are optional.

It uses a bottle unless `--build-from-source` is given, and never falls back to a source build silently.

## What the formula installs

The formula builds the macOS layout only (`depends_on :macos`). Linux installs come from the Debian packages, the release tarball, or the Nix flake.

| Installed path | Contents |
| --- | --- |
| `bin/secretspec` | The SecretSpec engine |
| `bin/git-credential-secretspec`, `bin/docker-credential-secretspec` | Symlinks to `secretspec`; the engine picks the credential helper from the name it was started with |
| `libexec/sudo-secretspec` | The opt-in privilege-boundary companion, kept off `PATH` because it is only a bootstrap |
| `share/sudo-secretspec/` | `AI-GUIDANCE.md`, `BACKUPS.md`, `sudo-secretspec-retired.toml`, backup scripts, and the `secretspec` and `sudo-secretspec` skills |

Runtime dependencies are `age` and `sqlite`; `rust` and `pkg-config` are build dependencies. The formula license is Apache-2.0.

Installing the formula does not run `sudo`, edit sudoers, create users, or change `/var/db`. To opt in to the privilege boundary after reviewing the installed files, run the companion explicitly:

```sh
$(brew --prefix)/opt/sudo-secretspec/libexec/sudo-secretspec install --declarations /path/to/secretspec.toml
```

That installs the client used from then on at `/usr/local/bin/sudo-secretspec`. See the formula's caveats and `sudo-secretspec/AI-GUIDANCE.md` in the source distribution for upgrade and vault-adoption details.

## Layout

| Path | Contents |
| --- | --- |
| `Formula/sudo-secretspec.rb` | The formula |
| `cmd/brew-sudo-secretspec-install` | Install-or-upgrade helper |
| `.github/workflows/gitleaks.yml` | Secret scanning with Gitleaks |

## License

No license file is included in this tap repository. The formula declares the packaged software as Apache-2.0.
