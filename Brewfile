# Mac dev environment - intent record for `brew bundle`.
# Only top-level (intentionally installed) packages belong here.
# Transitive dependencies are pulled in automatically by Homebrew.
#
# Programming language runtimes and portable dev CLIs are NOT here -
# they are managed by mise (see default.config.yml / tasks/mise.yml).
# Homebrew owns: compiled libraries, services, GUI apps, macOS integration,
# and mise itself (the bootstrap).
#
# Buildkite-codebase-only dependencies (puma-dev, redis, watchman, kcat,
# libpqxx, bktec, ...) live in ~/code/BK/buildkite/Brewfile, not here.

# === Taps ===
tap "asmvik/formulae"       # yabai + skhd (maintained fork of koekeishiya)
tap "buildkite/buildkite"
tap "datadog-labs/pack"     # pup
tap "getagentseal/codeburn"
tap "lox/tap"               # slack-cli (Slack reader CLI, not Slack's official `slack`)
tap "pear-devs/pear"        # pear-desktop (YouTube Music desktop app)
tap "schpet/tap"            # linear cli
tap "tinted-theming/tinted" # tinty

# === Version / tool manager ===
# mise must come from Homebrew: it is the bootstrap that installs everything
# else, and it is not on PATH in the non-interactive shells Ansible uses.
brew "mise"

# === Shells ===
brew "antidote"            # zsh plugin manager - sourced in .zshrc
brew "bash"
brew "carapace"            # multi-shell completion engine - sourced in .zshrc

# === Editor ===
brew "neovim"
brew "tree-sitter-cli"     # nvim-treesitter `main` branch compiles parsers with it
brew "shfmt"               # none-ls formatter

# === Core CLI utilities ===
brew "bat"                 # cat with syntax highlighting (aliased to `cat`)
brew "eza"                 # ls replacement (aliased to `ls`)
brew "fzf"                 # fuzzy finder - .zshrc keybindings + git aliases
brew "herdr"               # agent multiplexer - config stowed from dotfiles
brew "jq"                  # JSON processor
brew "ripgrep"
brew "sl"
brew "stow"                # dotfiles manager - used by install-osx.sh
brew "todo-txt"
brew "tree"
brew "yazi"                # file manager TUI
brew "zoxide"              # `z` / `zi` - initialised in .zshrc, used by telescope-zoxide

# === Markdown viewer ===
brew "glow"                # markdown TUI - used by ai_functions.zsh

# === Git / VCS ===
brew "gh"
brew "git"
brew "git-lfs"
brew "lazygit"             # aliased to `lg`
brew "worktrunk"           # `wt` - git worktree manager for parallel AI agents

# === Python tooling ===
brew "uv" # used by mise's pypi backend (llm) and for `uv tool` installs

# === Cloud / infra ===
# `docker compose` comes with OrbStack.
brew "ansible"
brew "awscli"
brew "aws-vault"             # maintained ByteNess fork; replaces the discontinued aws-vault-binary cask
brew "datadog-labs/pack/pup", trusted: true # Datadog CLI - config dir set in .zshenv

# === Databases ===
# Client tools only (psql, pg_dump). Servers run in Docker/OrbStack.
# keg-only, but force-linked so psql/pg_dump land in /opt/homebrew/bin.
# Without `link: true`, `brew bundle install` unlinks it and removes them.
brew "libpq", link: true

# === Media / graphics ===
brew "imagemagick"        # `magick` - also runs the scripts in ~/.bin/imagemagick (dotfiles)

# === LLM / AI ===
brew "getagentseal/codeburn/codeburn", trusted: true
# nono is not here: tasks/nono.yml installs it from its own release builds.

# === macOS ===
brew "mas"                 # Mac App Store CLI - required by the `mas` entries below
brew "terminal-notifier"   # herdr system toasts; without it they fall back to osascript (Script Editor)
brew "asmvik/formulae/yabai", trusted: true
brew "asmvik/formulae/skhd", trusted: true

# === Buildkite ===
brew "buildkite/buildkite/bk@3", trusted: true

# === Other tap-specific brews ===
brew "schpet/tap/linear", trusted: true # used by the using-linear / starting-linear-issue skills
brew "tinted-theming/tinted/tinty", trusted: true

# === Casks: 1Password ===
cask "1password"
cask "1password-cli"

# === Casks: browsers ===
cask "zen"

# === Casks: terminals ===
cask "kitty"

# === Casks: dev tools ===
cask "orbstack"
cask "lox/tap/slack-cli", trusted: true

# === Casks: network ===
cask "tailscale-app"

# === Casks: productivity ===
cask "cleanshot"
cask "daisydisk"
cask "google-drive"
cask "granola"
cask "hyperkey"
cask "linear"
cask "macwhisper"
cask "notunes"
cask "obsidian"
cask "raycast"
cask "thaw"                # menu bar manager
cask "stay"                # restores window positions across display changes

# === Casks: hardware/peripherals ===
cask "keymapp"             # ZSA keyboard configurator

# === Casks: communication ===
cask "discord"
cask "signal"
cask "slack"

# === Casks: media ===
cask "yacreader"
cask "pear-devs/pear/pear-desktop", trusted: true # installs "YouTube Music.app"

# === Casks: fonts ===
# kitty draws Nerd Font symbols itself, so no patched font is needed.
cask "font-fira-code"

# === Mac App Store ===
mas "The Unarchiver", id: 425_424_353
