# Local analysis tools

This folder is for original scripts and utilities used to inspect files supplied locally by the researcher.

Good first tools:
- A recursive file inventory that records paths, sizes, and SHA-256 hashes.
- A read-only header and magic-byte inspector.
- A PSP executable metadata reader.
- Format-specific parsers only after a format has been identified.

Tools should default to read-only behavior, write reports to a separate output directory, and never upload local game files.
