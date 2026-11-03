# settings

Personal shell environment for macOS. Tracks the dotfiles, completion script,
terminal theme, and font I use day-to-day on a fresh Mac so I can rebuild a
working shell in a few minutes.

Scope is intentionally small: this is not a dotfiles framework. No bootstrap
scripts, no submodules, no dependency manager. Copy the files you want.

## What's in here

```
.
├── .bash_profile              # Active login shell config (Homebrew-based macOS)
├── .bashrc                    # Interactive shell config (history, completion, nvm, gvm)
└── bash/
    ├── .bash_profile          # Older variant kept for reference
    ├── bash_completion        # Bundled completion script
    ├── Monokai Soda Custom.terminal   # Terminal.app color profile
    └── starship/firaCode\ font/       # FiraCode Nerd Font (ttf)
```

## What the shell config actually does

`.bash_profile` configures:

- Homebrew shellenv for Apple Silicon (`/opt/homebrew`)
- `starship` prompt (`eval "$(starship init bash)"`)
- Coloured `ls` via GNU coreutils (`gls`) with directories grouped first
- Git log aliases (`log`, `logg`, `logv`, `loggv`, `logm`, `refs`, `remotes`)
  with compact relative-date formatting
- Kubernetes: `k` alias, `kubectl` completion wired to both `kubectl` and `k`,
  `KUBE_EDITOR="cursor --wait"`, namespace switch alias `kx`
- Terraform: `tf`, `tfa` (auto-approve wrapper), `tfi` (Windows-safe import)
- AWS: `aws_completer`, `awsprofile` / `awsshell` helpers, `assume` shim for
  Granted
- Azure: `azl` (device-code login), `azs` (subscription switch)
- History hygiene: dedup (`erasedups:ignoreboth`), 100k entries, `histappend`,
  `cmdhist`, ignore `exit` and leading-space commands
- Safety aliases on `rm`, `cp`, `mv` (`-i`)

`.bashrc` handles the interactive bits: window-size tracking, programmable
completion, prompt fallback, and loaders for `nvm` and `gvm`.

## Install on a fresh Mac

Prerequisites (Homebrew):

```bash
brew install bash coreutils starship awscli azure-cli kubectl terraform git
brew install --cask font-fira-code-nerd-font
```

Drop the dotfiles in:

```bash
git clone https://github.com/vaspoz/settings.git ~/src/settings
cp ~/src/settings/.bash_profile ~/.bash_profile
cp ~/src/settings/.bashrc      ~/.bashrc
```

Or symlink if you want changes to track the repo:

```bash
ln -s ~/src/settings/.bash_profile ~/.bash_profile
ln -s ~/src/settings/.bashrc      ~/.bashrc
```

Reload:

```bash
source ~/.bash_profile
```

Optional extras:

- Terminal.app theme: open `bash/Monokai Soda Custom.terminal`, then set it as
  default in Terminal Preferences.
- Font: install the `.ttf` files under `bash/starship/firaCode font/` and set
  your terminal font to "FiraCode Nerd Font".

## Caveats

- macOS / Apple Silicon only. The Homebrew prefix `/opt/homebrew` is hardcoded;
  on Intel Macs change to `/usr/local`, on Linux remove that line entirely.
- `bash`, not `zsh`. macOS ships zsh by default; either `chsh -s /opt/homebrew/bin/bash`
  or source `.bash_profile` from `~/.zshrc`.
- Assumes GNU coreutils (`gls`), `starship`, `kubectl`, `aws`, `terraform`, and
  Granted's `assume` are on `PATH`. Missing tools will print errors at shell
  startup but won't break the session.
- `.cargo/env` is sourced at the end; harmless if Rust isn't installed but the
  line can be removed.
- The `bash/` directory holds historical copies and assets, not a second
  install target.

## License

Personal config, no license attached. Use anything here as a reference.

## `shared/bashrc.shared` — the portable half

`.bashrc` and `.bash_profile` in this repo are a macOS machine's files, homebrew
paths and all. `shared/bashrc.shared` is the part that is true everywhere, so a
new box can pick up the aliases without inheriting someone else's laptop.

It follows two rules.

**Nothing assumes a machine.** Every tool is behind a `command -v` check. A
missing binary in a login file is not a missing alias, it is an error printed on
every new shell, so `kubectl`, `terraform`, `az`, `direnv`, `starship` and the
rest simply do not define anything when they are not installed. Machine-specific
things — homebrew, colima, conda, gcloud — stay out of this file on purpose.

**The distro wins.** This file is sourced last, so it *could* clobber anything,
and on Omarchy that would cost real things: `ls` is its `eza` setup and `h` is
its `herdr`. So every alias goes through `keep`, which refuses to take a name
that is already claimed:

    keep() { alias "$1" >/dev/null 2>&1 || alias "$1=$2"; }

If an alias here seems to do nothing, that is the distro owning the name. Check
with `alias <name>`. Sourcing the file twice is also safe: PATH entries are added
only if absent, and the OSC-7 prompt hook will not stack.

### Wiring it up

Omarchy/Arch — append to `~/.bashrc`, below the distro's own `source` line,
which is exactly where that file tells you to put your own things:

    source ~/repos/settings/shared/bashrc.shared

macOS — same line at the end of `~/.bash_profile`.

## New machine

`Brewfile` lists the CLI tools and apps, `ghostty/config` is the Ghostty
config, and `CLAUDE.md` has step-by-step setup instructions — on a fresh Mac,
clone this repo to `~/repos/settings` and ask Claude to follow `CLAUDE.md`.
