# Netspelunker public profile

This repository holds the public organization profile and the public-facing conceptual documentation for the Netspelunker organization. It explains the engineering problems, capabilities, and responsibilities of a private infrastructure platform. It is not an operations manual and does not contain deployment topology, addresses, credentials, private repository links, or recovery procedures.

GitHub renders `profile/README.md` at https://github.com/netspelunker. The repository is named `.github` because GitHub uses that name for organization profile content and community-health fallback. Everything committed here is public.

## Layout

| Path | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Public organization profile shown on the Netspelunker GitHub page. |
| [`profile/assets/architecture.svg`](profile/assets/architecture.svg) | Accessible conceptual architecture diagram embedded by the profile. |
| [`.github/workflows/validate.yml`](.github/workflows/validate.yml) | Public CI for relative links, SVG safety, and disclosure checks. |
| [`docs/setup.md`](docs/setup.md) | Local preview, local checks, publication, verification, and rollback. |
| [`SECURITY.md`](SECURITY.md) | Private vulnerability reporting route and reporting guidance. |

## Local review

1. Create a branch from `main` for the documentation change.
2. Open `profile/README.md` in a Markdown preview, such as the VS Code preview. Open `profile/assets/architecture.svg` directly in a browser to inspect the diagram.
3. Run the three local checks from the repository root. [docs/setup.md](docs/setup.md) contains the exact commands, expected output, and failure symptoms.
4. Review the complete diff for private hosts, addresses, ports, tenant identifiers, private repository links, credentials, and operational recovery details.
5. Publish through a reviewed pull request to `main`, then verify the signed-out organization view. [docs/setup.md](docs/setup.md) covers verification and rollback.

The workflow uses only the Python standard library and read-only repository permissions. It does not fetch private repositories or use secrets.

## Checks

The public workflow runs three checks on every push and pull request:

- every relative Markdown link and image target resolves to a file in this repository;
- every SVG is well-formed XML, contains no script elements or event-handler attributes, and has no external references;
- public files contain no private address ranges, service ports, private DNS suffixes, tenant identifiers, private repository links, or private key material.

Passing these checks proves only that the public source satisfies the disclosure rules. It does not verify any private environment or deployment.
