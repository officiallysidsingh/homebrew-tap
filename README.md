# homebrew-tap

Homebrew formulae for command-line tools by
[@officiallysidsingh](https://github.com/officiallysidsingh).

## Usage

Install a tool directly:

```bash
brew install officiallysidsingh/tap/<tool>
```

Or add the tap once and install by name:

```bash
brew tap officiallysidsingh/tap
brew install <tool>
```

To upgrade:

```bash
brew update
brew upgrade <tool>
```

## Tools

| Tool | What it is | Status |
|---|---|---|
| [pigeon](https://github.com/officiallysidsingh/pigeon) | Terminal client for testing REST and gRPC APIs | Coming with v0.1.0 |

## How this repository is maintained

The files under `Formula/` are generated. Each tool's release pipeline
([GoReleaser](https://goreleaser.com)) writes its formula here when a new
version is tagged, so please do not edit them by hand: changes would be
overwritten by the next release.

Found a problem with a formula or an install? Open an issue in the tool's own
repository, linked in the table above.
