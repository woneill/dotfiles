# Bill O'Neill's Dot Files

I'm using these sets of scripts to manage my environments. They can be used to configure OSX, Linux, and Android.

## Pre-requisites

Everything is managed via [chezmoi](https://github.com/twpayne/chezmoi) so installing it is the first step. Follow the [chezmoi install guide](https://github.com/twpayne/chezmoi/blob/master/docs/INSTALL.md).

Running [setup.sh](setup.sh) should handle all installations (including
chezmoi) on OSX

### OSX

These will be installed via the [run_once_install-packages.sh.tmpl](run_once_install-packages.sh.tmpl) script if they're not already installed:

* [Homebrew](https://github.com/Homebrew/brew) for installing the Mac OS X dependencies
  * [Homebrew Bundle](https://github.com/Homebrew/homebrew-bundle) is used to bundle up all Mac OS X dependencies
  * [Homebrew Cask](https://github.com/caskroom/homebrew-cask) is used for installing desktop Mac applications
* Xcode

### Linux

No pre-requisites

### Android

* [Termux](https://play.google.com/store/apps/details?id=com.termux): an Android terminal emulator and Linux environment application that works directly with no rooting or setup required

## Usage

### Initial installation

Before running `chezmoi init`, place your private age identity in `~/.config/age/keys.txt`. If that file is missing, chezmoi generates its config without age settings. When the file exists, init looks up the public recipients in the `AGE encryption keys` item in both the home and work 1Password vaults, so make sure the 1Password CLI can access both vaults.

```
chezmoi init --apply --verbose https://github.com/woneill/dotfiles.git
```

### Refresh the chezmoi config

Run `chezmoi init` to regenerate the local config after creating `keys.txt`, changing the template, or updating either recipient in 1Password. `chezmoi apply` alone does not refresh the config. Use `chezmoi init --apply` to refresh it and then apply your dotfiles.

### Update from repo
```
chezmoi update
```

### Check for unmanaged files
```
chezmoi unmanaged
```

### Add new files or Edit existing files
```
# Add an existing file
chezmoi add <path_to_file>

# Edit a file already managed
chezmoi edit <path_to_file>

# Compare with current
chezmoi diff

# Apply the changes
chezmoi -v apply

# Commit updates to github
## Spawn shell in chezmoi directory
chezmoi cd
## Add new or changed files
git add -A
git commit -m "<commit message>"
git push
## Exit from spawned shell
exit
```

