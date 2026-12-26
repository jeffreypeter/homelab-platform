# Project instructions

## Keep the technology documentation complete

This repository is a learning-oriented homelab platform. Whenever you add, change, or explain project behavior, keep the matching technical documentation under `docs/technology/` detailed enough that a reader can understand both the commands and the technology behind them.

### Documentation expectations

- Explain the purpose of each technology used by the project, how it works at a useful conceptual level, and how it interacts with the other components here.
- Cover Kubernetes/k3s, k3d, kubectl, Docker, Traefik, CloudNativePG, PostgreSQL, Keycloak, OIDC/OAuth 2.0, and any new technology introduced by the project.
- For commands and configuration, explain what each important flag, field, resource, environment variable, and generated object does; why it is needed; what it changes; and how to check the result.
- Trace important flows end to end. Examples include cluster startup and state storage, database provisioning and credentials, browser routing to Keycloak, OIDC login and token validation, and backup/restore.
- Define specialized terms when they first appear. Use concrete examples and connect them to the repository's actual filenames, resource names, namespaces, hostnames, ports, and versions.
- Explain operational consequences and boundaries: what data is stored where, which component owns a decision, what survives restart or rebuild, and what a failure or configuration mismatch looks like.
- Include security implications where relevant, especially secret handling, network exposure, TLS, proxy trust, token validation, and backup protection. Distinguish local development choices from production guidance.
- Keep explanations accurate to the manifests and scripts. Verify names and behavior against repository files before documenting them; do not leave examples that conflict with current configuration.
- Prefer clear, progressive teaching: orient the reader, introduce concepts, walk through the project-specific implementation, then provide checks or troubleshooting cues. Avoid unexplained jargon and overly terse command lists.
- Add links between related technology guides and command guides so readers can move between concepts and the steps that use them.

### Comments in configuration and implementation

- Add useful technology-stack comments directly in configuration files, manifests, scripts, and implementation code. Explain the purpose of non-obvious settings and how they interact with Kubernetes, k3s/k3d, Docker, Traefik, databases, Keycloak, or other project components.
- For configuration, explain meaningful fields, ports, names, environment variables, resource relationships, defaults, and security or persistence consequences near the setting they describe.
- For implementation code, explain non-obvious control flow, lifecycle decisions, integration boundaries, and technology-specific behavior where a future learner would otherwise have to infer them.
- Keep comments accurate, concise, and useful when read in isolation. Update or remove comments when behavior changes; never let comments contradict the implementation.
- Do not add comments that merely restate an obvious line of code. Put broader concepts and end-to-end explanations in `docs/technology/`, then link those guides from relevant config or implementation comments when helpful.
- The maintainer uses a VS Code comment-hiding extension to switch between source-only and explanatory views. This is a reason to keep comments available and well placed, not to move all explanations out of the source files.

### When making changes

- If a code, manifest, command, version, architecture, or workflow change affects how the stack works, update the relevant `docs/technology/` explanation in the same change.
- When adding a technology, add or extend a guide in `docs/technology/` and link it from `docs/technology/learning-guide.md`.
- When changing a command guide under `docs/`, explain the underlying concepts in `docs/technology/` as needed, rather than assuming the command itself teaches the technology.
- Keep the root README's documentation index aligned when guides are added, removed, or materially reorganized.
- Do not claim a behavior was tested unless it was actually tested. State platform or environment limitations clearly when they matter.
- Preserve the project's beginner-friendly intent while being technically precise. Expand acronyms and explain the reason behind non-obvious choices.

## Project context

The project is being rebuilt as a gradual learning path: begin with a local k3s cluster run through k3d in Docker using k3s's default SQLite datastore, then add application workloads and their data services, and later move the stack to k3s on a Linux VM and explore Rancher. Keycloak, CloudNativePG, PostgreSQL, Traefik, and OIDC will be introduced in later stages. Treat current repository configuration as the source of truth as the project grows.
