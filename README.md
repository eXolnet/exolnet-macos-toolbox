# exolnet-macos-toolbox

[![MIT License](https://img.shields.io/badge/license-MIT-8469ad.svg)](https://tldrlegal.com/license/mit-license)

eXolnet macOS toolbox.

## Installation

Run the following:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/eXolnet/exolnet-macos-toolbox/main/bootstrap)"
```

You can also pre-select another profile on installation
```bash
PROFILE=conference-room bash -c "$(curl -fsSL https://raw.githubusercontent.com/eXolnet/exolnet-macos-toolbox/main/bootstrap)"
```

## Update

```bash
exo-self-update
exo-self-migrate
exo-brew-update
exo-php-rebuild
```

## Commands

* `exo-brew-update`: Update all Homebrew formulae to the latest version, while taking care of properly reinstalling/configuring apache and php when required.
* `exo-php-extension`: List enabled or toggle php extension for the current php version.
* `exo-php-initialize`: Initialize php version for the current directory and configure the apache php version for the given slug.
* `exo-php-rebuild`: Reinstall all php formulae, recompile all php extensions and reconfigure apache. Use this script to repair your development environment if your php and/or apache stop working. Should also be run after updating Homebrew.
* `exo-self-migrate`: Apply migration to update current installation for newer version of exolnet-macos-toolbox or Homebrew.
* `exo-self-test`: Run tests on exolnet-macos-toolbox.
* `exo-self-update`: Update exolnet-macos-toolbox to the latest version.
* `exo-software-install`: Install selected software. Can be run to fix broken installation. Applications managed by Mosyle are not installed (see [Applications managed by Mosyle](#applications-managed-by-mosyle)).
* `exo-software-select`: Select which software to install. Preferences are saved locally.
* `exo-touchid-configure`: Enabled touch id support for sudo.
* `exo-xcode-update`: Trigger a CommandLineTools update and install the latest version (if any).

## Applications managed by Mosyle

The following applications are installed and updated by Mosyle (automatic deployment or Self-Service) and are no longer offered by `exo-software-select` and `exo-software-install`. Install them from Mosyle Self-Service.

| Former Homebrew cask | Mosyle application |
| --- | --- |
| `1password` | 1Password 8 |
| `3cx-exolnet` | 3CX Desktop |
| `adobe-acrobat-reader` | Adobe Acrobat Reader |
| `adobe-creative-cloud` | Adobe Creative Cloud |
| `airserver` | AirServer |
| `alfred` | Alfred |
| `android-studio` | Android Studio |
| — | Antidote |
| `balenaetcher` | balenaEtcher |
| `bitwarden` | Bitwarden |
| `canon-printer-driver`, `canon-scanner-driver` | Printers and scanners |
| `coconutbattery` | CoconutBattery |
| `discord` | Discord |
| `docker` | Docker |
| `figma` | Figma |
| `firefox` | Firefox |
| `forticlient-offline` | FortiClient VPN |
| `github` | GitHub Desktop |
| `google-chrome` | Google Chrome |
| `google-drive` | Google Drive for desktop |
| `grandperspective` | GrandPerspective |
| `handbrake` | HandBrake |
| `iina` | IINA |
| `imageoptim` | ImageOptim |
| `insomnia` | Insomnia |
| `jetbrains-toolbox` | JetBrains Toolbox |
| `kap` | Kap |
| `keepassxc` | KeePassXC |
| `microsoft-office` | Microsoft Word, Excel, PowerPoint, Outlook, OneNote and OneDrive |
| `microsoft-remote-desktop` | Windows App |
| `microsoft-teams` | Microsoft Teams (Work or School) |
| `monitorcontrol` | MonitorControl |
| `mysqlworkbench` | MySQL Workbench |
| `opera` | Opera |
| `phpstorm` | PhpStorm |
| `poedit` | Poedit |
| `postman` | Postman |
| `pycharm` | PyCharm |
| `rectangle` | Rectangle |
| `rubymine` | RubyMine |
| `sequel-ace` | Sequel Ace |
| `sketch` | Sketch |
| `slack` | Slack |
| `sourcetree` | Sourcetree |
| `spotify` | Spotify |
| `steam` | Steam |
| `sublime-merge` | Sublime Merge |
| `sublime-text` | Sublime Text 4 |
| `suspicious-package` | Suspicious Package |
| `tableplus` | TablePlus |
| `teamviewer` | TeamViewer |
| `virtualbox` | Virtual Box |
| `visual-studio-code` | Visual Studio Code |
| `vlc` | VLC |
| `wireshark` | Wireshark |
| `zoom` | Zoom Client for Meetings |

On Macs where these applications were already installed by the toolbox, `exo-self-migrate` removes them from the saved preferences and stops Homebrew from managing them (their `Caskroom` entry is removed) so that Mosyle can manage them instead. The applications themselves are not uninstalled.

The following applications are no longer offered by the toolbox and are not managed by Mosyle: `betterzip`, `caffeine`, `openemu`, `raycast`, `skype` and `vagrant`. Install them manually if needed. Existing installations are left untouched.

## Caveats

* Before running, make sure to run `brew update && brew upgrade` if you already have Homebrew installed
  * If you have exolnet-macos-toolbox installed, use `exo-brew-update` instead
* Before installing (first run only), make sure to remove the following package manually:
  * Apache, Mysql, Node or PHP if not installed with Homebrew

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) and [CODE OF CONDUCT](CODE_OF_CONDUCT.md) for details.

## Security

If you discover any security related issues, please email security@exolnet.com instead of using the issue tracker.

## Credits

- [Patricia Gagnon-Renaud](https://github.com/pgrenaud)
- [All Contributors](../../contributors)

## License

Copyright © [eXolnet](https://www.exolnet.com). All rights reserved.

This code is licensed under the [MIT license](http://choosealicense.com/licenses/mit/).
Please see the [license file](LICENSE) for more information.
