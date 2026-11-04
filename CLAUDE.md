# New machine setup (instructions for Claude)

This repo holds the personal shell/terminal setup for a macOS (Apple Silicon)
machine. When asked to "set up this machine from this repo", work through the
steps below in order. Confirm with the user before anything that needs `sudo`
or overwrites an existing file in `$HOME` (back it up as `<file>.bak-<date>` first).

The repo is expected at `~/repos/settings`. If it is somewhere else, adjust paths.

## 1. Homebrew

```bash
command -v brew || /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
```

## 2. CLI tools and apps

```bash
brew bundle --file=~/repos/settings/Brewfile
```

Ask the user whether they want any of the commented-out optional casks.

Tools not managed by Homebrew:

```bash
# Claude Code
curl -fsSL https://claude.ai/install.sh | bash
# bun
curl -fsSL https://bun.sh/install | bash
# nvm (loaded from .bashrc)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/HEAD/install.sh | bash   # check latest release tag first
# krew plugins
kubectl krew install whoami
# AWS Session Manager plugin -> ~/bin/session-manager-plugin
#   https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html
```

Optional, only if the user wants them: `npm i -g aicommits` (used by the
`gcommit` alias), miniforge at `~/mlstuff/miniforge3` (conda/mamba blocks in
`.bash_profile`; harmless if absent).

## 3. Shell dotfiles

Symlink so later edits land in the repo:

```bash
ln -sf ~/repos/settings/.bash_profile ~/.bash_profile
ln -sf ~/repos/settings/.bashrc       ~/.bashrc
```

`.bash_profile` sources `.bashrc` first, then sets up brew, starship, aliases,
completions, direnv and starts colima in the background.

**Switch the default shell from zsh to bash (required).** macOS defaults to
zsh, and these dotfiles are bash-only — on zsh none of them load. Use Homebrew
bash (5.x), not `/bin/bash` (3.2). Needs the user's password:

```bash
grep -q /opt/homebrew/bin/bash /etc/shells || echo /opt/homebrew/bin/bash | sudo tee -a /etc/shells
chsh -s /opt/homebrew/bin/bash
```

Then quit and reopen the terminal (Ghostty starts the login shell, so it
picks up bash after `chsh`). Verify with `echo $SHELL` →
`/opt/homebrew/bin/bash`.

## 4. Ghostty

```bash
mkdir -p ~/.config/ghostty
ln -sf ~/repos/settings/ghostty/config ~/.config/ghostty/config
```

Font: FiraCode Nerd Font comes from the Brewfile cask (copies also in
`bash/starship/firaCode font/`).

## 5. SSH hosts

`ssh/config` holds host entries (`omarchy`, `silver`, `midnight`). Include it from the
real SSH config; keep the Include at the very top of `~/.ssh/config` (before
any `Host` block):

```bash
mkdir -p ~/.ssh && touch ~/.ssh/config
grep -q 'repos/settings/ssh/config' ~/.ssh/config || \
  { echo 'Include ~/repos/settings/ssh/config'; cat ~/.ssh/config; } > ~/.ssh/config.new && mv ~/.ssh/config.new ~/.ssh/config
chmod 600 ~/.ssh/config
```

The key `~/.ssh/id_ed25519` is not in the repo. On a new Mac either copy it
over or create one and authorize it on the box: `ssh-copy-id -i ~/.ssh/id_ed25519.pub basil@omarchy.local`.

## 6. Verify

Open a new Ghostty window and check:

```bash
echo $SHELL                  # /opt/homebrew/bin/bash
bash --version | head -1     # Homebrew bash 5.x
type ls k tf log             # aliases resolve
starship --version
kubectl version --client
colima status
```

Any "command not found" at shell startup means a tool from step 2 is missing.

## Other files

- `shared/bashrc.shared` — portable alias set for non-mac boxes (see README).
- `bash/` — older profile copy, Terminal.app theme, bundled completion, fonts.

## Rules for editing this repo

- Repo is PUBLIC. Personal config only: no secrets, tokens, employer/company
  hostnames, work-specific tooling or gateway config.
- Use `$HOME`, not hardcoded `/Users/<name>` paths.
