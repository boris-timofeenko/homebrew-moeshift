# Homebrew tap for the MoEShift fork

Homebrew tap for [boris-timofeenko/moeshift](https://github.com/boris-timofeenko/moeshift), a fork of [MoEShift](https://github.com/davide-troiani/moeshift) by Davide Troiani. The formula is adapted from the [official tap](https://github.com/davide-troiani/homebrew-moeshift).

The fork adds two Qwen4-35B-A3B setups to the first-run wizard that use Unsloth's IQ4_NL n-gram table (40 GB on disk instead of 70 GB): one with 64K context and one with 96K and the prompt cache off, which fits a 16 GB Mac. Changes are proposed upstream in [davide-troiani/moeshift#29](https://github.com/davide-troiani/moeshift/pull/29).

## Installation

```sh
brew tap boris-timofeenko/moeshift
brew trust boris-timofeenko/moeshift
brew install boris-timofeenko/moeshift/moeshift
```

Recent Homebrew loads formulae from third-party taps only after `brew trust`.

If you already have the official formula, remove it first; your models in `~/.moeshift` and your config stay:

```sh
brew uninstall davide-troiani/moeshift/moeshift
brew tap boris-timofeenko/moeshift
brew trust boris-timofeenko/moeshift
brew install boris-timofeenko/moeshift/moeshift
```

Then run `moeshift`. The setup wizard starts only when there is no config, so to pick one of the new presets on a machine that already has one, move `~/.config/moeshift/config.json` aside first. Model files you already have can be reused by choosing "Use files on this Mac".
