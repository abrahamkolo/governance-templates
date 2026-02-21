# Binary Decision Tree: [DECISION NAME]

Version: v1.0.0
Parent Protocol: [GOVERNING PROTOCOL]

---

## Entry Point
Input: [WHAT TRIGGERS THIS DECISION]

## Decision Nodes

### Node 1: [FIRST QUESTION]
- **YES** -> [ACTION or NEXT NODE]
- **NO** -> [ACTION or NEXT NODE]

### Node 2: [SECOND QUESTION]
- **YES** -> [ACTION or NEXT NODE]
- **NO** -> [ACTION or NEXT NODE]

### Node 3: [THIRD QUESTION]
- **YES** -> [FINAL ACTION]
- **NO** -> [FINAL ACTION]

## Terminal Outcomes
| Outcome | Path | Action |
|---|---|---|
| APPROVED | Node 1:YES -> Node 2:YES | [ACTION] |
| REJECTED | Node 1:NO | [ACTION] |
| ESCALATED | Node 1:YES -> Node 2:NO -> Node 3:YES | [ACTION] |

## Invariants
- Every path terminates (no infinite loops)
- Every terminal is either APPROVED, REJECTED, or ESCALATED
- No path exceeds [N] decision nodes
