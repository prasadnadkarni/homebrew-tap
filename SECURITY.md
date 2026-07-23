Security Policy

This repository is a Homebrew tap. It contains only auto-generated formula files — no application source code. The formulae are generated and pushed automatically by GoReleaser when a release is cut in the corresponding tool's own repository.

Reporting a Vulnerability

Do not open a public GitHub issue.

For vulnerabilities in a tool distributed through this tap, report them against that tool's own repository, which is where the source code and the security policy live:

MobileGate — Report a vulnerability · Security policy

For issues specific to this tap itself — a formula pointing at an unexpected URL, a checksum that doesn't match the published release artifact, or any sign that a formula was modified outside the automated release process — report it privately via MobileGate's private vulnerability reporting and note that it concerns the tap.

In Scope
A formula whose url points somewhere other than the official GitHub release artifact for that version
A formula whose sha256 does not match the checksum published in that version's checksums.txt
Evidence of a formula commit not produced by the automated release workflow
Out of Scope
Vulnerabilities in Homebrew itself — report those to Homebrew
Build or installation failures that aren't security-relevant
Verifying an Install

Every formula pins an exact release artifact and its SHA-256 checksum, and Homebrew verifies that checksum before installing. To check a formula against the published release yourself:

sh
# Checksums published with the release
curl -sL https://github.com/prasadnadkarni/mobilegate/releases/download/vX.Y.Z/checksums.txt

# Compare against the sha256 values in Formula/mobilegate.rb

Release artifacts are built and published by a GitHub Actions workflow in the tool's own repository; the workflow and its configuration are public.
