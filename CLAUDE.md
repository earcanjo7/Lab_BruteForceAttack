# CLAUDE.md

This file provides guidance to Claude Code (and other AI assistants) when working with code in this repository.

## Project Overview

**Lab_BruteForceAttack** is an educational cybersecurity repository that presents practical, **ethical** demonstrations of brute-force attacks. Its goal is to educate and train students, professionals, and enthusiasts in cybersecurity, reinforcing the importance of strong passwords, multi-factor authentication (MFA), and good digital-security practices.

- **Audience:** students, security professionals, and enthusiasts.
- **Scope:** controlled, simulated environments only.
- **Primary language of docs/content:** Portuguese (pt-BR). Code identifiers and this file are in English for broad accessibility.
- **License:** MIT, with an explicit ethical-use restriction (see `LICENSE`).

> ⚠️ **Ethical use is mandatory.** All material is for education and research only. Using this content for malicious, illegal, or unauthorized purposes is strictly prohibited. Every example must target lab/simulated systems the operator owns or is explicitly authorized to test — never real third-party systems.

## Current State

This repository is in an **early/scaffolding stage**. As of this writing it contains only:

```
.
├── README.md      # Project description (pt-BR)
├── LICENSE        # MIT + ethical-use restriction
├── .gitignore     # Ignore rules
└── CLAUDE.md      # This file
```

There is **no source code, build system, tests, or dependency manifest yet.** When asked to "run", "build", or "test" the project, first verify whether the relevant files actually exist — do not assume tooling that has not been added.

## Intended Technology Stack

The `.gitignore` signals the technologies the project is expected to use as it grows. Follow these conventions when adding code:

- **Python** — primary language for attack/demo scripts. Ignored artifacts: `__pycache__/`, `*.pyc`, `*.pyo`, virtual environments (`env/`, `venv/`).
- **Arduino / microcontroller boards** — hardware-based demonstrations. Ignored artifacts: `*.hex`, `*.elf`.
- **Secrets** — `*.env` files are git-ignored and must never be committed. Never hard-code credentials, wordlists of real passwords, or target details into source.

## Suggested Repository Conventions (for new code)

When adding content, prefer a clear, self-documenting structure. A reasonable layout:

```
.
├── docs/              # Educational write-ups, theory, mitigation guidance
├── examples/          # Self-contained demo scripts, grouped by technique
│   └── <technique>/   # e.g. ssh/, http-form/, zip/, hardware/
├── tools/             # Reusable helpers
└── wordlists/         # Sample/synthetic wordlists ONLY (no real leaked data)
```

Guidelines:

- **Python:** target Python 3. Each demo should be runnable standalone, include a top-of-file docstring explaining the technique and its mitigation, and use a `requirements.txt` (or `pyproject.toml`) if it has dependencies. Use a `venv` for isolation.
- **Self-contained labs:** demos should spin up or assume a local/simulated target (e.g. a throwaway container or local service), never a remote production system.
- **Safety rails:** include explicit warnings, require the user to confirm/authorize the target, and prefer small synthetic wordlists over large real ones.
- **Documentation pairing:** every attack demo should be paired with its **defense/mitigation** explanation, consistent with the project's educational mission.

## Development Workflow

### Branching

- The default branch is `main`.
- Do **not** commit directly to `main`. Develop on a feature branch and open work for review.
- Use descriptive branch names (e.g. `feature/ssh-bruteforce-demo`, `docs/mfa-explainer`).

### Commits

- Commit messages may be written in Portuguese or English; match the surrounding history (current history uses Portuguese, e.g. `Commit inicial: estrutura do repositório`).
- Write clear, descriptive messages that explain the *why*, not just the *what*.

### Pushing & PRs

- Push feature branches to `origin`.
- Open a pull request for review rather than merging directly.
- Do **not** create a pull request unless explicitly asked.

## Guidance for AI Assistants

- **Respect the ethical scope.** This is a defensive-education project. Assist with building clearly-labeled, lab-scoped demonstrations and, importantly, their mitigations. Do not produce content aimed at attacking real, unauthorized, or third-party systems, mass-targeting, or evading defenses for malicious ends.
- **Keep targets simulated.** Any new attack demo must operate against a local lab, container, or explicitly-authorized target — never bake in real hostnames, IPs, or credentials.
- **Verify before assuming tooling.** Because the repo is mostly empty, check that files/scripts exist before referencing build/test/run commands.
- **Preserve the bilingual nature.** README and educational content are in pt-BR; keep user-facing docs in Portuguese unless asked otherwise.
- **Never commit secrets.** Honor `.gitignore`; keep `*.env`, credentials, and sensitive data out of the repo.
