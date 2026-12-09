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
* `exo-node-rebuild`: Reinstall fnm and the node versions installed by the toolbox, with corepack, yarn and the base global packages. Use this script to repair node.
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

Applications available in Mosyle (automatic deployment or Self-Service) are not offered by `exo-software-select` and `exo-software-install`. Install them from Mosyle Self-Service. If an application is missing from both the toolbox and Mosyle, ask the IT department.

When an application is handed over to Mosyle, a migration removes it from the saved preferences and stops Homebrew from managing it (its `Caskroom` entry is removed) so that Mosyle can manage it instead. The application itself is not uninstalled.

## Node.js (fnm)

Node is installed with [fnm](https://github.com/Schniz/fnm) instead of Homebrew so that each project can use its own version. Node 22 and Node 26 are installed, and Node 22 is the default outside of a project.

* When you enter a directory, fnm uses the version given by `.node-version`, `.nvmrc` or `engines.node` in `package.json`, also from a parent directory.
* To install another version, run `fnm install <version>`. Node 25 and later no longer ship Corepack: run `npm install -g corepack` and `corepack enable yarn` in that version to use Yarn.
* To change the default version, run `fnm default <version>`.
* To repair node, corepack, yarn or the global packages, run `exo-node-rebuild`.

fnm is loaded by a block between `# EXOLNET-MACOS-TOOLBOX FNM BEGIN` and `# EXOLNET-MACOS-TOOLBOX FNM END` in `~/.zshrc` (zsh) or `~/.bash_profile` (bash).

To go back to Node installed with Homebrew:

1. Note the directory of the installed versions with `echo $FNM_DIR`.
2. Remove the fnm block from your shell profile and open a new terminal.
3. Run `brew uninstall fnm` and delete the directory noted at step 1.
4. Run `brew install node@22 && brew link --force node@22`, then `corepack enable yarn`.

## Caveats

* Before running, make sure to run `brew update && brew upgrade` if you already have Homebrew installed
  * If you have exolnet-macos-toolbox installed, use `exo-brew-update` instead
* Before installing (first run only), make sure to remove the following package manually:
  * Apache, Mysql, Node or PHP if not installed with Homebrew
  * Node version managers not installed by the toolbox (nvm, volta, etc.)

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
