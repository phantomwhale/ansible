# Mac Development Ansible Playbook

This playbook should install and configures most of the software I use on my Mac for software development. It's currently a work in progress, extracting this functionality from install scripts in my dotfiles repo.

## Installation

1. Install [Homebrew](https://brew.sh) with its official installer. This also installs Apple's Command Line Tools:

   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. Install Ansible, the GitHub CLI and the Mac App Store CLI: `/opt/homebrew/bin/brew install ansible gh mas`
3. Log in to GitHub: `/opt/homebrew/bin/gh auth login`, answering its questions like this:

   - **Where do you use GitHub?** GitHub.com
   - **How would you like to authenticate GitHub CLI?** Login with a web browser
   - **What is your preferred protocol for Git operations on this host?** HTTPS
   - **Authenticate Git with your GitHub credentials?** No. Some logins ask **How would you like to proceed?** instead: choose **Continue without it (you manage Git credentials yourself)**. Either way, setting up Git here writes `~/.gitconfig`, which stops the dotfiles from stowing their own (delete that file if it was created).

   After the last question, `gh` prints a one-time code and waits for **Enter**. If 1Password isn't set up on this laptop yet, approve the login on your phone: open <https://github.com/login/device>, sign in there, enter the code, and authorize, including any single sign-on organizations it lists. Press **Enter** on the laptop as well (`gh` doesn't finish until you do) and ignore the browser window it opens.

   `/opt/homebrew/bin/gh auth status` then shows you logged in with the `https` Git protocol. The playbook clones the private dotfiles repo with this login, and afterwards the stowed `.gitconfig` makes git use it for all GitHub access over HTTPS, rewriting `git@github.com:` URLs to HTTPS.

4. Sign in to the App Store, then install The Unarchiver: `sudo /opt/homebrew/bin/mas install 425424353`. `mas` needs root to install apps, so this can't run inside the playbook.
5. Install the casks that need `sudo`, from a terminal: `sudo` can't prompt for a password inside Ansible.
   - `/opt/homebrew/bin/brew install --cask google-drive tailscale-app`: Homebrew always runs `.pkg` installers with `sudo`.
   - `/opt/homebrew/bin/brew install --cask --adopt 1password`: Homebrew uses `sudo` to take over a 1Password you installed by hand, and only takes it over with `--adopt`. With no existing copy, it installs normally.
6. Clone or download this repository to your local drive.
7. Run `/opt/homebrew/bin/ansible-galaxy install -r requirements.yml` inside this directory to install required Ansible collections.
8. Run `/opt/homebrew/bin/ansible-playbook local.yml` inside this directory. No task needs `sudo`, so there is no 'BECOME' password prompt.
9. Open 1Password, sign in, and turn on **Settings → Developer → Use the SSH agent**. The playbook points `~/.ssh/config` at that agent, which serves the SSH keys stored in 1Password; SSH to hosts other than GitHub fails until it is on.

Full paths are used because the shell isn't set up for Homebrew until the dotfiles are installed.

The playbook installs everything else from the `Brewfile`, but never upgrades outdated packages (upgrades that need `sudo` can't prompt from inside Ansible). Upgrade interactively with `brew bundle upgrade` or `brew upgrade`.

> Note: If Homebrew commands fail, might need to agree to Xcode's license or fix some other Brew issue. Run `brew doctor` to see if this is the case.

> Note: If mise fails to install Ruby with a "GitHub artifact attestations verification failed" error, rerun only that step with the check off: `MISE_RUBY_GITHUB_ATTESTATIONS=false /opt/homebrew/bin/ansible-playbook local.yml --tags mise`. Don't install Ruby by hand first: mise only installs the RuboCop plugins when it installs Ruby for the playbook's config.

## After the playbook

These steps need a signed-in app, a permission prompt, or files from the old machine:

- **Google Drive:** open it, sign in, then link the folder the todo.txt config reads: `ln -s ~/Library/CloudStorage/GoogleDrive-*/My\ Drive ~/GoogleDrive`. The wildcard matches the one signed-in account's folder, which is named after its email address.
- **yabai and skhd:** run `yabai --start-service` and `skhd --start-service`, then allow both under **System Settings → Privacy & Security → Accessibility**.
- **herdr plugins:** `herdr plugin install devashish2203/herdr-worktrunk` and `herdr plugin install ChmaraX/herdr-nvim`.
- **Shell secrets:** with 1Password signed in, run `generate_zshenv_local` to write `~/.zshenv.local`.
- **Machine-local mise config:** copy `~/.config/mise/conf.d/*.toml` from the old machine. These files are kept out of both repos on purpose.
- **App sign-ins:** Raycast, CleanShot, Hyperkey, Obsidian and the other apps keep their settings in their own accounts or exports.

## Reference

Originally built on [Jeff Geerling](https://github.com/geerlingguy)'s <https://github.com/geerlingguy/ansible-collection-mac>; Homebrew is now installed during bootstrap and the playbook only applies the `Brewfile`.
