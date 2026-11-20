# Security policy

## Scope

This repository contains public documentation, a conceptual SVG diagram, and a public validation workflow. It has no application runtime, service endpoint, credential store, or deployment configuration. Reports should concern the public content and the checks that protect it, such as:

- disclosure of private operational detail in a public file;
- a broken or misleading relative link or diagram reference;
- an SVG that is malformed or contains an executable or external reference;
- a check that fails to detect a prohibited disclosure pattern;
- a workflow change that requests more than read-only repository access or uses a secret.

Vulnerabilities in GitHub itself, or in services linked from this repository, belong with the provider of that service. This policy does not authorize testing any system you do not own.

## Reporting a vulnerability

Use GitHub private vulnerability reporting on the affected public repository. Open the repository's **Security** tab and choose **Report a vulnerability**. If private vulnerability reporting is unavailable, open a confidential GitHub Security Advisory from the same Security tab. Do not open a public issue, discussion, or pull request that describes an undisclosed vulnerability.

No security e-mail address is published. Use the GitHub private channels above.

## What to include

1. The affected file path and the commit SHA or permalink where you observed the issue.
2. A short description of the problem and its impact on public disclosure or repository safety.
3. Reproduction steps that use only public repository content. For a check gap, include the smallest text or file shape that should have been rejected and the observed result.
4. Any relevant workflow run, check name, or error output with sensitive values removed.
5. Whether you intend to disclose the issue publicly and any planned publication date.
6. A safe proof of concept, if one is needed. Keep it minimal and non-destructive.

## What not to include

- Credentials, tokens, passwords, private keys, session cookies, or personal data.
- Private hostnames, addresses, network ranges, ports, tenant identifiers, or operational endpoints.
- Attempts to exploit systems you do not own or operate.
- Destructive payloads, malware, or instructions for causing a denial of service.
- A public disclosure before the report has been reviewed and coordinated.

If you discover a real credential in this repository, treat it as a security incident. Removing it from the current file or from Git history does not revoke it; report it privately and revoke it through its owner.

## Handling

The maintainers will acknowledge the report through the private channel, confirm whether it is in scope, and request any missing detail. A confirmed issue is corrected through a reviewed change to the default branch, with the public checks run before merge. The advisory records the affected paths, the correction, and any credit the reporter requests. No response time, bounty, or service-level commitment is implied.
