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

## Opposition Chase

When the Kings are in opposition, use the Rook to check the enemy King, which will force him closer and closer to the end of the board.

**Forced Opposition**: To force opposition, your King needs to have diagonal opposition to the enemy King. Then chase him towards the end of the board. On the way back he will oppose your King.

**Turn Skip**: You can always move your Rook once to essentially skip a turn with your King, forcing the opposition.

**Final Rank Chase**: Same rules apply to force the enemy King into the final rank.
