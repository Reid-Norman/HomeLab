# Security policy

This is a personal homelab: compose files and Ansible that run third-party images. There are no releases, so only the `main` branch is supported.

## Reporting a vulnerability

Please report privately through **Security → Report a vulnerability** on this repository (GitHub private vulnerability reporting), not in a public issue or pull request. Include what you found, where (file and line, or the service), and how to reproduce it.

Findings in the third-party images themselves (Jellyfin, Sonarr, Traefik, ...) belong with those projects. A weekly Trivy scan already tracks their CVEs here.

## Scope

In scope: anything in this repository, such as a configuration that exposes a service, weakens authentication, or leaks a secret. Out of scope: the upstream images, and denial of service against the author's home network.
