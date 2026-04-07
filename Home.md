References and reminders for setting things up (alongside the config files).

**Configuration**

See the [source of this repo](https://github.com/xpcoffee/dotfiles). Read the README for how to install the config.

**Coding**
 - [VSCode + Codespaces](https://code.visualstudio.com/) - for repositories that have been built for codespaces
 - [neovim](https://neovim.io/) - pairs with [this config](https://github.com/xpcoffee/dotfiles/tree/master/nvim)
   _install the app image on ubuntu_
   - ripgrep - for searches
     ```bash
     sudo snap install ripgrep --classic
     ```
   - treesitter for some of my own plugins
     ```bash
     npm install -g treesitter-cli
     ```
 - [zoxide](https://github.com/ajeetdsouza/zoxide) - better cd
 - [fzf](https://github.com/junegunn/fzf) - better terminal menus & fuzzy-finding
   _on wsl install from git (apt has old version)_
 - [ag](https://github.com/ggreer/the_silver_searcher) - better ack
 - tmux
   - [tpm](https://github.com/tmux-plugins/tpm) - tmux package manager; don't forget to install (`prefix + I`)
   - [sesh](https://github.com/joshmedeski/sesh#how-to-install) - tmux session manager that integrates with zoxide
 - [starship](https://starship.rs/) - prompt 
 - [nerdfont](https://www.nerdfonts.com/font-downloads) - droid sans
 - [nvm](https://github.com/nvm-sh/nvm) - for managing node versions
   ```bash
   nvm install node
   ```
 - [dotnet-install.sh](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script) - for managing dotnet versions
   ```bash
   dotnet-install.sh --version 9.0.311
   ```
 - python [uv](https://docs.astral.sh/[uv](https://docs.astral.sh/uv/)/)
   ```bash
   sudo snap install astral-uv --classic
   ```

**Mac**
 - [alt-tab](https://alt-tab-macos.netlify.app/) - better app switching
 - [alfred](https://www.alfredapp.com/) - better spotlight + automation workflows
 - [spaces](https://support.apple.com/guide/mac-help/work-in-multiple-spaces-mh14112/mac) - with hotkeys, this turns spaces into equivalent of a tiled window manager
 - [iterm2](https://iterm2.com) - [with hotkey window](https://iterm2.com/documentation-hotkey.html)


**Windows**
 - [Windows terminal](https://apps.microsoft.com/detail/9n0dx20hk701?rtc=1&hl=nl-nl&gl=NL) - better console; can also configure a quake window
   - [Nord theme (unofficial)](https://github.com/thismat/nord-windows-terminal?tab=readme-ov-file)
   - Launch in tmux 
     ```powershell
     C:\Windows\system32\wsl.exe --distribution-id {84a38123-e7ef-43da-9d38-2ccb3a351cb8} -- bash -c "cd ~ && tmux new-session -A -s main"
     ```
 - [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install)
 - [Powertoys](https://learn.microsoft.com/en-us/windows/powertoys/) - clipboard history & window tiling
   - windows-key + V - enable clipboard history
   - keyboard manager - map caps-lock to escape
 - [Windirstat](https://windirstat.net/) - storage analysis
 - Settings
   - alt-tab behaviour - disable showing 3 most recent tabs
   - needing to press backticks multiple times - [there's a funky keyboard layout](https://superuser.com/questions/1854846/backtick-key-needs-to-be-pressed-twice-to-type-a-backtick-character-on-windows-1)

**WSL**
 - `xdg-open` and `wslu` for opening links e.g. windows-side browser

    ```bash
    sudo apt install xdg-utils wslu
    ```
- secret utils are used by multiple dev packages
    ```bash
   sudo apt update && sudo apt install -y libsecret-1-0 libsecret-1-dev
   ```

**Browser**
 - Edge (_I never thought I'd see the day_) - somehow it just works with vertical tabs without extra noise (copilot chat be damned tho)
 - [Vimium](https://chromewebstore.google.com/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb?hl=en&pli=1)

**Apps**
 - [1Password](https://1password.com/)
   - [I use the SSH integration](https://developer.1password.com/docs/ssh/get-started/) - the SSH commands use the keyname as the identity file
 - [Spotify](https://spotify.com/)
 - [Whatsapp](https://spotify.com/)
 - [Steam](https://steampowered.com/)