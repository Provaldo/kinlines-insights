# ADR-0001 — Record architecture decisions

- **Status:** Accepted (owner, 2026-12-28)
- **Date:** 2026-12-28
- **Deciders:** Owner
- **Scope:** Process

## Context
This tool is built with AI assistance by an owner who is new to Spring and must explain every choice in a
technical interview. Without written decisions an AI agent (or a future human) re-decides things, adds a second
way of doing the same thing, or can't say why something is the way it is. The Kinlines repo already works this way.

## Decision
Same practice as Kinlines ADR-0001: every significant decision (library, pattern, data, security, process) is an
ADR in `docs/adr/`, MADR-style template `0000-template.md`, numbered from 0001 in this repo. ADRs are immutable once
Accepted; a change is a new ADR that supersedes the old one. Features get a spec in `docs/specs/` first.
References to Kinlines documents say "Kinlines" (e.g. "Kinlines ADR-0024", "Kinlines T19").

## Consequences
- Decisions are traceable and explainable, which is also the interview preparation.
- Small overhead per decision: keep each ADR to about half a page.
