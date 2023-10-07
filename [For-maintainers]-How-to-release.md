1. Run `make build-release` on your local PC to generate binary.
1. Update version attribute of `Cargo.toml`
1. Release new version format like `vXX.YY.ZZ` on GitHub.
    - The GitHub actions workflow named `Bump Homebrew formula`([.github/workflows/brew-release.yml](https://github.com/kyu08/fzf-make/blob/main/.github/workflows/brew-release.yml)) will automatically update fzf-make's formula in [this repo](https://github.com/kyu08/homebrew-tap).
1. Attach the binary to release.