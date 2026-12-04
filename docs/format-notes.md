# File format notes

No proprietary game-specific file formats have been identified yet.

For each candidate format, document:
- File extension and magic bytes (if any)
- Header fields and offsets
- Endianness
- Compression or encryption indicators
- Known size/count fields
- Sample files and hashes (metadata only; do not commit copyrighted asset payloads)
- Parser implementation and test results

Do not infer a format from an extension alone. Preserve unknown files unchanged during local analysis.
