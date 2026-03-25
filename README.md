# gpt-skill-model-fingerprint

A Codex skill for checking whether a GPT-compatible API looks like genuine OpenAI behavior, a normal proxy layer, or a suspicious relabeled backend.

This project is designed for practical API authenticity analysis. It does not rely on self-reported identity alone. Instead, it combines protocol checks, response-shape checks, streaming checks, tool-call checks, structured-output checks, long-context checks, and cross-run consistency checks.

## What It Does

- Checks `/v1/models` consistency
- Inspects error payload shape and HTTP behavior
- Compares normal and streaming response structures
- Tests tool calling and structured JSON behavior
- Probes `responses` API support
- Reviews headers, request IDs, and proxy hints
- Tests parameter support claims
- Adds long-context and repeated-run checks for deeper validation

## Repository Layout

```text
gpt-skill-model-fingerprint/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── quick-tests.md
    ├── advanced-tests.md
    ├── curl-examples.md
    └── report-template.md
```

## Installation

Copy this repository into your Codex skills directory as:

```bash
~/.codex/skills/gpt-skill-model-fingerprint
```

Or clone it directly:

```bash
git clone https://github.com/Allen-labs/gpt-skill-model-fingerprint.git \
  ~/.codex/skills/gpt-skill-model-fingerprint
```

After installation, restart Codex so the skill can be discovered.

## How To Use

Example prompts:

```text
Use gpt-skill-model-fingerprint to analyze whether this GPT API is likely genuine OpenAI.
```

```text
Use gpt-skill-model-fingerprint and produce a full report for this OpenAI-compatible endpoint.
```

```text
Use gpt-skill-model-fingerprint to test this endpoint with headers, streaming, tool calls, and JSON output checks.
```

## Recommended Inputs

The skill works best when you provide:

- Base URL
- Claimed provider
- Claimed model name
- Sample request and response payloads
- Response headers
- Stream output if available

Without raw API output, conclusions are limited.

## Notes

- This skill provides heuristic analysis, not official certification.
- A proxy can still sit in front of genuine OpenAI infrastructure.
- The strongest evidence comes from consistency across multiple checks, not one single signal.
