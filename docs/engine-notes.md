# Engine research notes

This document tracks evidence about the game's runtime and engine architecture. Do not assume the game uses a particular commercial or custom engine until the executable and data files support that conclusion.

## Areas to investigate
- Startup and system initialization
- Rendering and graphics APIs
- Resource/archive loading
- Scene and level management
- Animation and skeletal data
- Collision and physics
- Camera behavior
- Input and control handling
- Audio playback
- Scripting or event systems
- Memory management and platform services

## Evidence format
For each finding, record:
1. A short description.
2. The file and offset/address (where applicable).
3. The analysis tool and version.
4. A reproducible method.
5. Confidence: confirmed, likely, or speculative.

## Original source vs reconstruction
Disassembly and decompiler output are interpretations of compiled code, not recovered original source. Any reconstructed pseudocode should be labeled as such and retain references to the corresponding executable locations.
