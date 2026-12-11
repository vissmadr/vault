---
context:
  - "[[Checkmate Pattern]]"
---

# King and Rook Checkmate

Fundamental [[Checkmate Pattern]] done by a King and Rook.

---

From any King & Rook vs King position, box the enemy King into an edge of the board, force an [[Opposition (Chess)|Opposition]], and deliver checkmate with the Rook.

```chesser
fen: 8/8/8/8/8/4K3/8/R3k3 w - - 0 1
```

## Forced Opposition

To force him into opposition, your King needs to have diagonal opposition to the enemy King. Then chase him towards the final ranks, and on the way back he will oppose your King.

**Turn Skip**: You can always move your Rook once to essentially skip a turn with your King, forcing the opposition.

**Final Rank Chase**: Same rules apply to force the enemy King into the final rank.
