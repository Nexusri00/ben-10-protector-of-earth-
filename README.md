# Ben 10: Protector of Earth — PSP Research

A personal, research-oriented project to document and study the PSP version of *Ben 10: Protector of Earth*.

## Goals

- Identify the disc image structure and executable format.
- Inventory files and identify candidate archives, textures, models, audio, and level data.
- Document the executable and likely engine subsystems through static analysis.
- Build original, independently written tools for inspecting supported file formats.
- Maintain a clear distinction between confirmed findings, hypotheses, and reconstructed code.

## Important limitations

A PSP ISO does not normally contain the original engine source code or authoring scripts. Static analysis can recover machine code and data; readable C/C++ is a reconstruction and may not match the original source. Engine behavior may need to be documented and reimplemented.

## Legal and repository hygiene

This repository is public. Do not commit the commercial ISO/CSO, copyrighted game assets, extracted audio/video, or other material you do not have permission to redistribute. Keep your own game image locally and use it as input to local analysis tools. Commit original code, notes, metadata, and links to lawful references instead.

Before sharing any extracted material, confirm that you have the right to distribute it. A private repository does not automatically grant redistribution rights.

## Planned layout

```text
docs/
  game-overview.md
  format-notes.md
  engine-notes.md
  findings/
tools/
  README.md
analysis/
  file-inventory/
  executable/
  assets/
schemas/
  README.md
```

## Current status

Repository initialized. No game image or game assets are included. Platform and file layout should be confirmed from a locally supplied PSP image before making format-specific claims.
