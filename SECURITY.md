# Security Policy

## Overview

`relationship-helper` is a set of text-based instructions (an Agent Skill) that helps users reason through relationship dilemmas. It does not execute code, collect data, or transmit anything on its own. This policy describes how security issues in this repository are handled.

## Reporting a Vulnerability

If you discover a security issue, please **do not** open a public issue. Instead, report it privately by opening a GitHub security advisory or contacting the maintainer directly through a private channel.

Please include:

- a description of the issue
- steps to reproduce it
- any relevant logs or screenshots

## Response Process

1. **Acknowledgment** — we aim to acknowledge your report within 3 business days
2. **Investigation** — we investigate the issue and keep you informed of our progress
3. **Resolution** — we prepare a fix and coordinate with you on disclosure

## Scope

This policy applies to the repository's scripts, documentation, and skill content. Typical concerns include:

- prompt injection or malicious content within skill instructions
- leakage of sensitive information in examples or documentation
- scripts or tooling that mishandle user data

## Data & Privacy Note

The skill is advisory text only. It does not collect, store, or transmit user conversations or personal data. When deployed, the host agent's own data handling applies; this repository itself does not process user data.

## Disclaimer

The skill provides relationship sorting and decision-support advice only. It is not a substitute for professional psychological therapy, medical diagnosis, legal advice, or emergency services.
