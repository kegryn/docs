# Kegryn developer documentation

Mintlify publishes the guides and API reference from this directory. Read
[the writing guidelines](AGENTS.md) before editing. Start at the
[quickstart](quickstart.mdx) to follow the first-call experience.

## Preview and validate

Install the [Mintlify CLI](https://www.mintlify.com/docs/installation).
From the repository root, run `mint dev --port 3003` and open http://localhost:3003.
Run `mint validate` and `mint broken-links` before submitting changes.

## Update the API reference

Update the [public specification](openapi.json) alongside the guides.
Confirm API changes with the maintainers before publication.
Include operations that accept bearer tokens. Explain console-only features
in guides and keep session cookies and organization headers out of examples.
Check the [navigation](docs.json) and [authentication guide](authentication.mdx)
when routes or scopes change.
