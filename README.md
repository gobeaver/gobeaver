# Go Beaver

A comprehensive Go web development toolkit providing modular, production-ready packages.

## Packages

| Package | Description | Status |
|---------|-------------|--------|
| [configkit](https://github.com/gobeaver/configkit) | Environment configuration loader | Planned |
| [filekit](https://github.com/gobeaver/filekit) | Filesystem abstraction (7 drivers) | Active |
| [dbkit](https://github.com/gobeaver/dbkit) | Database abstraction (zero CGO) | Planned |
| [oauthkit](https://github.com/gobeaver/oauthkit) | OAuth2 multi-provider authentication | Planned |
| [beaver-kit](https://github.com/gobeaver/beaver-kit) | Additional utilities (cache, captcha, slack, krypto) | Active |
| [beaver-cli](https://github.com/gobeaver/beaver-cli) | CLI tool for project scaffolding | Active |

## Architecture

```
┌─────────────────────────────────────────────┐
│              BEAVER CLI                     │
│    Code generation, scaffolding, migrations │
└─────────────────────┬───────────────────────┘
                      │
┌─────────────────────▼───────────────────────┐
│           STANDALONE PACKAGES               │
│  configkit, filekit, dbkit, oauthkit, etc.  │
└─────────────────────────────────────────────┘
```

## Quick Start

```bash
# Install CLI
go install github.com/gobeaver/beaver-cli@latest

# Create new project
beaver init myapp
cd myapp
beaver dev
```

## Documentation

- [Getting Started](docs/getting-started.md)
- [Package Selection Guide](docs/package-selection.md)
- [Contributing](CONTRIBUTING.md)

## Links

- [Website](https://gobeaver.dev) (coming soon)
- [Documentation](https://docs.gobeaver.dev) (coming soon)

## License

MIT License - see individual packages for details.
