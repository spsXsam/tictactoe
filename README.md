# 🤖 Tic Tac Toe — AI Logic Explained

This document breaks down exactly how the **unbeatable AI opponent** works in this Tic Tac Toe game. The AI uses the **Minimax algorithm** enhanced with **Alpha-Beta Pruning** to always play the optimal move.

---

## 📐 The Core Idea

Tic Tac Toe is a **perfect information, zero-sum game** — both players see the entire board, and one player's gain is exactly the other's loss. This makes it a perfect candidate for the **Minimax** algorithm, which works by exhaustively simulating every possible future game state to find the best move.

> The AI is mathematically unbeatable. It will always win or draw — never lose.

---

## 🌳 Minimax Algorithm

### What it Does

Minimax explores the **game tree** — every possible sequence of moves from the current board position to a terminal state (win, loss, or draw). It then assigns a **score** to each terminal state and works backwards to find the move that leads to the best guaranteed outcome.

### The Two Roles

| Role | Player | Goal |
|------|--------|------|
| **Maximizer** | AI (`O`) | Tries to **maximize** the score (wants to win) |
| **Minimizer** | Human (`X`) | Tries to **minimize** the score (tries to stop AI) |

### Scoring System

```
AI (O) wins  →  +10 − depth   (wins faster = higher reward)
Human (X) wins →  depth − 10   (negative score)
Draw         →   0
```

The `depth` adjustment rewards winning **sooner** and penalizes losing **later**, making the AI prefer quicker victories and delay losses as long as possible.

---

## 🔍 Step-by-Step Walkthrough

Here's how the algorithm evaluates a single move:

```
Current Board:
 X | O | X
 - | O | -
 - | - | -
```

**The AI's turn.** It loops over every empty cell and simulates placing `O` there. For each placement it then simulates the human's best response, then its own response, and so on — all the way to the end of the game.

```
minimax(board, player='O', depth=0, α=-∞, β=+∞)
  └── try cell [6]  → board[6] = 'O'
        minimax(board, player='X', depth=1, ...)
          └── try cell [3] → ...
          └── try cell [5] → ...
          └── ... (all human moves)
        board[6] = null  ← undo move
  └── try cell [3] → ...
  └── ... (all other empty cells)
```

After the full search, the AI picks the index with the **highest score**.

---

## ✂️ Alpha-Beta Pruning

Without optimisation, Minimax checks **every** possible game — up to 9! = 362,880 states for an empty board. **Alpha-Beta Pruning** cuts this down dramatically by skipping branches that can't possibly affect the final decision.

### Two Bounds

| Bound | Tracks | Meaning |
|-------|--------|---------|
| **α (alpha)** | Maximizer's best so far | Don't explore if score ≤ α |
| **β (beta)** | Minimizer's best so far | Don't explore if score ≥ β |

### How it Prunes

```
Maximizer found a branch scoring +8
Next branch starts returning values ≤ -3 for the minimizer
→ The minimizer would NEVER choose this branch
→ Skip all remaining children — prune! ✂️
```

The condition `if (beta <= alpha) break;` in the code implements this cutoff.

---

## 💻 Code Deep-Dive

```js
function minimax(b, player, depth, alpha, beta) {
  const opp = player === 'O' ? 'X' : 'O';

  // ── Terminal state checks ──────────────────────────────────
  if (WINS.some(c => c.every(i => b[i] === 'O'))) return { score: 10 - depth };
  if (WINS.some(c => c.every(i => b[i] === 'X'))) return { score: depth - 10 };
  const empty = b.reduce((a, v, i) => (v === null ? [...a, i] : a), []);
  if (!empty.length) return { score: 0 }; // Draw

  // ── Recursive exploration ──────────────────────────────────
  let best = player === 'O' ? { score: -Infinity } : { score: Infinity };

  for (const i of empty) {
    b[i] = player;                                    // 1. Make move
    const res = minimax(b, opp, depth + 1, alpha, beta); // 2. Recurse
    b[i] = null;                                      // 3. Undo move
    res.index = i;

    if (player === 'O') {                             // Maximizer
      if (res.score > best.score) best = res;
      alpha = Math.max(alpha, best.score);
    } else {                                          // Minimizer
      if (res.score < best.score) best = res;
      beta = Math.min(beta, best.score);
    }

    if (beta <= alpha) break;                         // Prune ✂️
  }
  return best;
}
```

### Line-by-Line Breakdown

| Section | What it does |
|---------|-------------|
| **Terminal checks** | Returns immediately if someone has won or the board is full |
| **`best` initialisation** | AI starts at `-∞` (looking to maximise), human at `+∞` (looking to minimise) |
| **`b[i] = player`** | Temporarily places a piece to simulate the move |
| **Recursive call** | Evaluates the resulting board from the opponent's perspective |
| **`b[i] = null`** | **Undoes** the move — this is what makes it a simulation, not a real move |
| **α/β update** | Tightens the pruning window after each child is evaluated |
| **`if (beta <= alpha) break`** | The pruning step — stops exploring useless branches |

---

## 🎮 Game Flow

```
Player clicks cell
        │
        ▼
  handleClick(idx)
        │
        ▼
   makeMove(idx, 'X')   ← Human plays
        │
        ▼
  Is game over? ─── Yes ──► Announce result
        │ No
        ▼
  setTimeout(aiMove, 420ms)  ← Small delay for UX
        │
        ▼
     aiMove()
        │
        ▼
  minimax([...board], 'O', 0, -∞, +∞)
        │
        ▼
  Returns { index: bestCell, score: N }
        │
        ▼
  makeMove(bestCell, 'O')   ← AI plays optimal move
```

The **420ms delay** before the AI moves is intentional — it gives the UI time to render the human's move and makes the AI feel more natural rather than instantly responding.

---

## 📊 Complexity

| Metric | Value |
|--------|-------|
| Worst-case states (empty board) | 9! = 362,880 |
| With Alpha-Beta Pruning | ~O(b^(d/2)) — roughly **18,000** states |
| Time to compute | < 1ms in modern browsers |
| Result | Always optimal — **never loses** |

---

## 🧠 Why Can't You Beat It?

Because Minimax with a complete search **solves** Tic Tac Toe. The game tree is small enough that the algorithm evaluates **every possible game** from the current position. It always picks the move that leads to the best outcome assuming you also play perfectly — so the best you can ever achieve against it is a **draw**.

---

## 📁 File Reference

All game logic lives in a single file:

- [`index.html`](./index.html) — Lines `370–420` contain the `minimax()` and `aiMove()` functions
