# dotfiles-macos

## Setup

On macOS, run:

```sh
./install.sh
```

The script installs Homebrew if needed, updates it, and installs the packages in
`Brewfile`, including Terraform from HashiCorp's tap. It also installs CocoaPods
with RubyGems and installs Oh My Zsh if it is not already present. Homebrew,
CocoaPods, and some casks may prompt for administrator access. The script
downloads and runs the official Homebrew and Oh My Zsh installers.

The `copilot-cli`, `claude-code`, and `session-manager-plugin` packages are
Homebrew casks. Oh My Zsh is installed unattended without changing the default
shell or replacing an existing `.zshrc`.

If Homebrew is not already on your shell's `PATH`, follow the installer's
instructions to add `brew shellenv` to your shell configuration. For example,
on Apple Silicon with zsh:

```sh
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
