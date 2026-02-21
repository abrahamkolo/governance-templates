[![License: CC BY-ND 4.0](https://img.shields.io/badge/License-CC_BY--ND_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nd/4.0/)

# governance-templates

Reusable institutional governance document templates derived from the [Reliance Infrastructure Canon](https://github.com/abrahamkolo/reliance-infrastructure-canon).

## Templates

| Template | Purpose | Layer |
|---|---|---|
| [Constitutional Authority](templates/constitutional-authority.md) | Founding document for any governance authority | 0-1 |
| [Operational Protocol](templates/operational-protocol.md) | Standard operating procedures with deterministic enforcement | 2 |
| [Conflict Resolution Matrix](templates/conflict-resolution-matrix.md) | Pairwise conflict resolution between authorities | 3 |
| [Binary Decision Tree](templates/binary-decision-tree.md) | YES/NO decision logic with zero ambiguity | 3 |

## Usage

1. Choose the template matching your governance need
2. Replace all `[PLACEHOLDER]` fields with your institutional specifics
3. Apply the [verification checklist](templates/verification-checklist.md) before deployment
4. Register the document hash using SHA3-512

## Design Principles

These templates encode five governance invariants:

1. **Determinism** -- identical inputs produce identical outputs
2. **Founder irrelevance** -- the system operates without any specific person
3. **Binary enforcement** -- every decision resolves to YES or NO
4. **Cryptographic verifiability** -- every document is hash-registered
5. **Succession continuity** -- governance survives any single point of failure

## Source

All templates are derived from the 39-document Reliance Infrastructure Canon. See the [canonical stack](https://github.com/abrahamkolo/reliance-infrastructure-canon) for the complete framework.

## License

CC BY-ND 4.0 -- Attribution required, no derivatives.
