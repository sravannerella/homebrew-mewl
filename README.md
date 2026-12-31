# Mewl Homebrew tap

Install the Mewl CLI on Apple Silicon or Intel macOS, or on Linux x86-64.

```sh
brew install sravannerella/mewl/mewl
mewl --version
```

The formula downloads platform binaries from [Mewl releases](https://github.com/sravannerella/mewl/releases). The Mewl repository can trigger the formula sync on pushes to its `main` branch. The tap has no scheduled runs. If a release is published after the last push to `main`, run **Sync Mewl formula** manually to pick it up immediately. [Tap workflow](https://github.com/sravannerella/homebrew-mewl/actions/workflows/sync.yml)

To enable automatic dispatch, add a fine-grained GitHub token as the `HOMEBREW_TAP_TOKEN` Actions secret in the **Mewl** repository. Give the token access to **homebrew-mewl** with repository **Actions: Read and write** permission. [Mewl Actions secrets](https://github.com/sravannerella/mewl/settings/secrets/actions)
