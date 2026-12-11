---
context:
  - "[[Checkmate Pattern]]"
---

# King and Queen Checkmate

Fundamental [[Checkmate Pattern]] done by a King and Queen.

---

From any King & Queen vs King position, box the enemy King into an edge of the board and deliver checkmate with your Queen.

**Melee Queen Checkmate**: You can checkmate with your protected Queen shoved in melee range to the enemy King:
```chesser
fen: 8/8/8/8/8/4K3/4Q3/4k3 b - - 0 1
```

**Opposition Checkmate**: Much like the [[King and Rook Checkmate]], you can deliver checkmate with your Queen from afar if the Kings are in opposition:
```chesser
fen: 8/8/8/8/8/4K3/8/Q3k3 b - - 0 1
```

## Stalemate Prevention

**WARNING**: You can blunder the game into stalemate if you're not careful!

Black to move:
```chesser
fen: 8/8/8/8/8/4K3/5Q2/7k b - - 0 1
```
resulting in a stalemate.

**Prevention**: With the enemy King on the edge of the board, always leave at least **3 squares of space** between him and your Queen:

```chesser
fen: 8/8/8/8/8/4K3/4Q3/7k b - - 0 1
```
