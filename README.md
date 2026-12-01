# surefetch

**A typed HTTP client for TypeScript: typed responses, typed errors, timeouts and retries that won't charge anyone twice.**

> **Status: pre-alpha.** There is no code yet and nothing is published. The design is being written first. See [PROGRESS.md](PROGRESS.md).

## Aims

- **Typed responses**, validated against a schema.
- **Typed errors** you can narrow, for every way a request can fail.
- **Timeouts and cancellation** that leave nothing running.
- **Retries that are safe**, so a request with side effects is never repeated by accident.

These are aims, not features. Why plain `fetch` falls short, and exactly what surefetch will do about it, is being written in [DESIGN.md](DESIGN.md). Each aim will link to the test that proves it before it's called a feature.

## Documentation

| Document | What's in it |
|---|---|
| [DESIGN.md](DESIGN.md) | The problems, the API, goals and non-goals |
| [docs/BUILD_PROMPT.md](docs/BUILD_PROMPT.md) | The full plan: features, milestones, challenges |
| [docs/adr/](docs/adr/) | Architecture decision records |
| [PROGRESS.md](PROGRESS.md) | Where the build is |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Setup and how changes are made |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |

## License

[MIT](LICENSE)
