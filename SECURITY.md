# Security Policy

## Reporting a vulnerability

If you discover a security vulnerability in Daymark Bridge, its container images, the Home Assistant add-on, the Linux/macOS installer, or the Homebrew tap, please report it privately rather than opening a public GitHub issue.

- **Email:** [security@daymark.so](mailto:security@daymark.so)
- **What to include:** A clear description of the issue, affected version or image digest, steps to reproduce, and any suggested remediation.

## Response commitment

- We will acknowledge receipt of your report within **3 business days**.
- We will provide a status update or remediation timeline within **7 business days**.
- Once a fix is released, we will coordinate disclosure timing with you and credit you if you wish.

## Scope

This policy covers:

- `ghcr.io/daymark-ai/bridge` and `ghcr.io/daymark-ai/bridge-addon` container images
- `daymark-ai/bridge` release tarballs, checksums, and Home Assistant add-on manifests
- `daymark-ai/homebrew-tap` formula
- `https://daymark.so/install.sh`

Please do not test against third-party households, run automated denial-of-service scans against Daymark infrastructure, or access data that does not belong to you.
