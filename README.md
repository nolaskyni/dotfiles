# Dotfiles

My macOS setup: a Homebrew bundle and configuration files for Ghostty and Helix.
You can install the bundle on a new Mac or use individual settings without
installing the bundle.

## Install Software

[Install Homebrew](https://brew.sh/#install) if you don't already have it. After
cloning this repository, [review the software list](Brewfile). To install
missing entries without upgrading installed packages, run the following command
from the repository root:

```sh
brew bundle --no-upgrade
```

This installs software, but it doesn't copy the configuration files into your
home directory.

## Use Individual Configurations

Install the app whose configuration you want to use, then copy the file to its
default location. If a file already exists there, merge the settings you want
instead of replacing it.

The default locations and settings are as follows:

| Configuration                                   | Default destination                | Settings                               |
| ----------------------------------------------- | ---------------------------------- | -------------------------------------- |
| [Ghostty](.config/ghostty/config.ghostty)       | `~/.config/ghostty/config.ghostty` | SF Mono and Gruvbox Dark               |
| [Helix editor](.config/helix/config.toml)       | `~/.config/helix/config.toml`      | Gruvbox theme                          |
| [Helix languages](.config/helix/languages.toml) | `~/.config/helix/languages.toml`   | Formatters and format-on-save settings |

Install SF Mono to use the font in the Ghostty configuration. To use the Helix
language settings, make sure the formatter commands are on `PATH`.
