---
context:
  - "[[Checkmate Pattern]]"
---

# King and Rook Checkmate

Fundamental [[Checkmate Pattern]] done by a King and Rook.

---

From any King & Rook vs King position, the basic idea is to box the enemy King into an edge of the board, and then deliver checkmate with the King and Rook together.

**Forced**: Checkmate can always be forced in this scenario.

```chesser
fen: 8/8/8/8/8/4K3/8/R3k3 w - - 0 1
```

## Enemy King Opposition

The idea is to force the enemy King to give you [[Opposition (Chess)|Opposition]]. With the Kings aligned, deliver checkmate with the Rook on the final rank.

**Forced Opposition**: To force him into opposition, your King needs to have diagonal opposition to the enemy King. Then chase him towards the final ranks, and on the way back he will oppose your King.

**Turn Skip**: You can always move your Rook once to essentially skip a turn with your King, forcing the opposition.

**Final Rank Chase**: Same rules apply to force the enemy King into the final rank.
