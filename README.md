# Mac Development Ansible Playbook

This playbook should install and configures most of the software I use on my Mac for software development. It's currently a work in progress, extracting this functionality from install scripts in my dotfiles repo.

## Installation

1. Install [Homebrew](https://brew.sh) with its official installer. This also installs Apple's Command Line Tools:

   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. Install Ansible and the GitHub CLI:

   ```sh
   /opt/homebrew/bin/brew install ansible gh
   ```

3. Log in to GitHub:

   ```sh
   /opt/homebrew/bin/gh auth login
   ```

   Answer its questions like this:

   - **Where do you use GitHub?** GitHub.com
   - **How would you like to authenticate GitHub CLI?** Login with a web browser
   - **What is your preferred protocol for Git operations on this host?** HTTPS
   - **Authenticate Git with your GitHub credentials?** No. Some logins ask **How would you like to proceed?** instead: choose **Continue without it (you manage Git credentials yourself)**. Setting up Git here writes a `~/.gitconfig` that the dotfiles' own would replace; if one gets written anyway, the playbook moves it aside to `~/.gitconfig.before-dotfiles.<timestamp>`.

   After the last question, `gh` prints a one-time code and waits for **Enter**. 1Password isn't installed yet, so approve the login on your phone: open <https://github.com/login/device>, sign in there, enter the code, and authorize, including any single sign-on organizations it lists. Press **Enter** on the laptop as well (`gh` doesn't finish until you do) and ignore the browser window it opens.

   Check it shows you logged in with the `https` Git protocol:

   ```sh
   /opt/homebrew/bin/gh auth status
   ```

   The playbook clones the private dotfiles repo with this login, and afterwards the stowed `.gitconfig` makes git use it for all GitHub access over HTTPS, rewriting `git@github.com:` URLs to HTTPS.

4. Install Tailscale, whose cask uses a `.pkg` installer. Homebrew always runs `.pkg` installers with `sudo`, which can't prompt for a password inside the playbook's `brew bundle`, so install it from a terminal first (the playbook installs Google Drive's `.pkg` itself):

   ```sh
   /opt/homebrew/bin/brew install --cask tailscale-app
   ```

5. Clone this repository and change into it:

   ```sh
   git clone https://github.com/phantomwhale/ansible.git ~/code/ansible
   cd ~/code/ansible
   ```

6. Install the Ansible collections the playbook needs:

   ```sh
   /opt/homebrew/bin/ansible-galaxy install -r requirements.yml
   ```

7. Run the playbook. It starts by asking for your login password, on every run: installing Google Drive and turning on the firewall, automatic security updates and Touch ID for `sudo` need it:

   ```sh
   /opt/homebrew/bin/ansible-playbook local.yml
   ```

   Those tasks only use `sudo` when something needs changing. Once Touch ID for `sudo` is on, each of them first shows a Touch ID dialog: touch the sensor, or cancel it to use the password you typed.

8. Open 1Password, sign in, and in **Settings → Developer** turn on:

   - **Use the SSH agent.** The playbook points `~/.ssh/config` at that agent, which serves the SSH keys stored in 1Password; SSH to hosts other than GitHub fails until it is on.
   - **Integrate with 1Password CLI.** `op` signs in through the app; until this is on, it reports that no accounts are configured.

   1Password only accepts these settings from its own app, so the playbook can't turn them on.

   If `op` still reports `No accounts configured for use with 1Password CLI`, macOS may be blocking the terminal from 1Password's data. Open **System Settings → Privacy & Security → Files & Folders**, select your terminal (kitty, and each other terminal you run `op` from), turn on the setting that starts with **Data shared by 1Password**, then quit and reopen the terminal. If that setting isn't listed, run any `op` command in the terminal and choose **Allow** when macOS asks, then check again. Also check that **Settings → General → Keep 1Password in the menu bar** is on in 1Password.

Full paths are used because the shell isn't set up for Homebrew until the dotfiles are installed.

The playbook installs everything else from the `Brewfile`, but never upgrades outdated packages (upgrades that need `sudo` can't prompt from inside Ansible). Upgrade interactively with `brew bundle upgrade` or `brew upgrade`.

> Note: If Homebrew commands fail, you might need to agree to Xcode's license or fix some other Homebrew issue. This shows whether that's the case:
>
> ```sh
> /opt/homebrew/bin/brew doctor
> ```

> Note: If mise fails to install Ruby with a "GitHub artifact attestations verification failed" error, rerun only that step with the check off. Don't install Ruby by hand first: mise only installs the RuboCop plugins when it installs Ruby for the playbook's config.
>
> ```sh
> MISE_RUBY_GITHUB_ATTESTATIONS=false /opt/homebrew/bin/ansible-playbook local.yml --tags mise
> ```

## After the playbook

These steps need a signed-in app, a permission prompt, or files from the old machine. Run the commands in a new terminal, which has the dotfiles' shell setup.

- **Google Drive:** open it and sign in, then link the folder the todo.txt config reads. The wildcard matches the one signed-in account's folder, which is named after its email address:

  ```sh
  ln -s ~/Library/CloudStorage/GoogleDrive-*/My\ Drive ~/GoogleDrive
  ```

- **yabai and skhd:** start both, then allow them under **System Settings → Privacy & Security → Accessibility**:

  ```sh
  yabai --start-service
  skhd --start-service
  ```

- **Desktops:** Ctrl-1 to Ctrl-6 switch desktops only when those desktops exist. Open Mission Control and add desktops until there are six.

- **Shell secrets:** with 1Password signed in, write `~/.zshenv.local`:

  ```sh
  generate_zshenv_local
  ```

- **License keys:** with 1Password signed in, install the software license keys stored there. Quit and reopen MacWhisper afterwards: it reads its key at launch, and **Settings → Pro** then shows it as managed by your organization.

  ```sh
  /opt/homebrew/bin/ansible-playbook ~/code/ansible/local.yml --tags licenses
  ```

- **Machine-local mise config:** copy `~/.config/mise/conf.d/*.toml` from the old machine. These files are kept out of both repos on purpose.
- **Shell, zoxide and Neovim history:** copy `~/.zsh_history`, `~/.local/share/zoxide/db.txt`, and the `~/.local/state/nvim/shada/` and `~/.local/state/nvim/undo/` folders from the old machine, replacing the new machine's copies. Do it early: anything recorded on the new machine before the copy is lost.
- **App sign-ins:** Raycast, CleanShot, Hyperkey, Obsidian and the other apps keep their settings in their own accounts or exports.

## Reference

Originally built on [Jeff Geerling](https://github.com/geerlingguy)'s <https://github.com/geerlingguy/ansible-collection-mac>; Homebrew is now installed during bootstrap and the playbook only applies the `Brewfile`.
