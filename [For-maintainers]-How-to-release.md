1. Run `make bump-fzf-make-version` locally to update version of `cargo.toml` and `cargo.lock`
1. Create PR and merge into main
1. Create release on GitHub (GitHub Actions runs `cargo publish` and update brew formula automatically)