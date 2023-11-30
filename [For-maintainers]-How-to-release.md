1. Run `make upgrade-and-build-release-binary` locally to update version of `cargo.toml` and merge into commit & main
1. Create release on GitHub
1. GitHub Actions runs `cargo publish` and update brew formula