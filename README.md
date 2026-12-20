# How-to-play-chess
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pelatih Catur - 3 Rekomendasi Langkah</title>
  <style>
    :root {
      --bg: #1e222a;
      --panel: #282c34;
      --text: #e6e8ec;
      --muted: #9aa0a6;
      --light-sq: #f0d9b5;
      --dark-sq: #b58863;
      --selected: #f6f669;
      --last-move: rgba(155, 199, 0, 0.45);
      --hint-best: #2ecc71;
      --hint-good: #f1c40f;
      --hint-inacc: #e67e22;
      --accent: #4f8cff;
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }

    body {
      margin: 0;
      padding: 20px;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app {
      display: flex;
      flex-wrap: wrap;
      gap: 24px;
      max-width: 1020px;
      width: 100%;
      align-items: flex-start;
      justify-content: center;
    }

    .board-section {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }

    .board {
      display: grid;
      grid-template-columns: repeat(8, 60px);
      grid-template-rows: repeat(8, 60px);
      border: 4px solid #3c414d;
      border-radius: 6px;
      overflow: hidden;
      user-select: none;
      box-shadow: 0 12px 30px rgba(0,0,0,0.45);
    }

    .square {
      width: 60px;
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 40px;
      cursor: pointer;
      position: relative;
      transition: background 0.1s;
    }

    .square.light { background: var(--light-sq); color: #111; }
    .square.dark { background: var(--dark-sq); color: #111; }
    .square.selected { background: var(--selected) !important; }
    .square.last-move::after {
      content: '';
      position: absolute;
      inset: 0;
      background: var(--last-move);
      pointer-events: none;
    }
    .square.valid-target::before {
      content: '';
      position: absolute;
      width: 18px;
      height: 18px;
      border-radius: 50%;
      background: rgba(0, 0, 0, 0.25);
      pointer-events: none;
    }
    .square.valid-capture::before {
      content: '';
      position: absolute;
      width: 50px;
      height: 50px;
      border-radius: 50%;
      border: 5px solid rgba(0, 0, 0, 0.25);
      pointer-events: none;
    }
    .square.in-check {
      background: radial-gradient(circle, #ff4d4d 0%, rgba(255,0,0,0.6) 60%, transparent 100%) !important;
    }

    .piece-white {
      color: #fff;
      text-shadow: 0 1px 2px #000, 0 0 2px #000, 1px 1px 0 #000, -1px -1px 0 #000;
      z-index: 2;
    }
    .piece-black {
      color: #1a1a1a;
      text-shadow: 0 1px 1px rgba(255,255,255,0.25);
      z-index: 2;
    }

    .coord-file, .coord-rank {
      position: absolute;
      font-size: 10px;
      font-weight: 700;
      opacity: 0.7;
      pointer-events: none;
    }
    .coord-rank { top: 2px; left: 3px; }
    .coord-file { bottom: 1px; right: 3px; }

    .panel {
      flex: 1;
      min-width: 310px;
      max-width: 420px;
      background: var(--panel);
      border-radius: 10px;
      padding: 18px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.35);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    h1 {
      margin: 0;
      font-size: 20px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
    }

    select, button {
      background: #363c48;
      color: var(--text);
      border: 1px solid #4a5160;
      border-radius: 6px;
      padding: 8px 12px;
      font-size: 14px;
      cursor: pointer;
    }

    button.primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
      font-weight: 600;
    }
    button:hover { filter: brightness(1.1); }

    .status {
      padding: 10px 12px;
      background: #20242c;
      border-radius: 6px;
      font-weight: 600;
      border-left: 4px solid var(--accent);
    }

    .hints-box {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .hints-title {
      font-size: 14px;
      color: var(--muted);
      margin: 0;
    }

    .hint-card {
      background: #20242c;
      border-radius: 8px;
      padding: 10px 12px;
      border-left: 5px solid #555;
      cursor: pointer;
      transition: transform 0.1s, background 0.15s;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .hint-card:hover {
      background: #2f3542;
      transform: translateX(3px);
    }
    .hint-card.best { border-left-color: var(--hint-best); }
    .hint-card.good { border-left-color: var(--hint-good); }
    .hint-card.inacc { border-left-color: var(--hint-inacc); }

    .hint-label { font-size: 12px; font-weight: 700; display: block; margin-bottom: 2px; }
    .hint-card.best .hint-label { color: var(--hint-best); }
    .hint-card.good .hint-label { color: var(--hint-good); }
    .hint-card.inacc .hint-label { color: var(--hint-inacc); }
    .hint-move { font-size: 16px; font-weight: 700; }
    .hint-score { font-size: 12px; color: var(--muted); font-family: monospace; }

    .history {
      background: #20242c;
      border-radius: 6px;
      padding: 10px;
      max-height: 150px;
      overflow-y: auto;
      font-size: 13px;
      line-height: 1.6;
      color: var(--muted);
    }

    @media (max-width: 560px) {
      .board { grid-template-columns: repeat(8, 42px); grid-template-rows: repeat(8, 42px); }
      .square { width: 42px; height: 42px; font-size: 28px; }
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="board-section">
      <div id="board" class="board"></div>
      <div style="font-size: 13px; color: var(--muted);">
        Kamu bermain sebagai <b>Putih</b>. Klik bidak untuk melangkah sendiri, atau pilih salah satu rekomendasi.
      </div>
    </div>

    <div class="panel">
      <h1>♟️ Pelatih Catur</h1>

      <div class="controls">
        <label for="difficulty" style="font-size: 13px; color: var(--muted);">AI:</label>
        <select id="difficulty">
          <option value="easy">Mudah</option>
          <option value="medium" selected>Sedang</option>
          <option value="hard">Sulit</option>
        </select>
        <button class="primary" onclick="newGame()">Mulai Ulang</button>
        <button onclick="undoMove()">Undo</button>
      </div>

      <div id="status" class="status">Giliranmu (Putih)</div>

      <div class="hints-box">
        <p class="hints-title">3 Rekomendasi Langkah (klik untuk langsung menjalankan):</p>
        <div id="hints"></div>
      </div>

      <div>
        <p class="hints-title" style="margin-bottom: 6px;">Riwayat Langkah:</p>
        <div id="history" class="history">Belum ada langkah.</div>
      </div>
    </div>
  </div>

<script>
const PIECE_UNICODE = {
  P: '♙', N: '♘', B: '♗', R: '♖', Q: '♕', K: '♔',
  p: '♟', n: '♞', b: '♝', r: '♜', q: '♛', k: '♚'
};

const PIECE_VALUES = { p: 100, n: 320, b: 330, r: 500, q: 900, k: 20000 };

// Piece-square tables (dari sudut pandang Putih)
const PST = {
  p: [
    0,  0,  0,  0,  0,  0,  0,  0,
   50, 50, 50, 50, 50, 50, 50, 50,
   10, 10, 20, 30, 30, 20, 10, 10,
    5,  5, 10, 25, 25, 10,  5,  5,
    0,  0,  0, 20, 20,  0,  0,  0,
    5, -5,-10,  0,  0,-10, -5,  5,
    5, 10, 10,-20,-20, 10, 10,  5,
    0,  0,  0,  0,  0,  0,  0,  0
  ],
  n: [
  -50,-40,-30,-30,-30,-30,-40,-50,
  -40,-20,  0,  0,  0,  0,-20,-40,
  -30,  0, 10, 15, 15, 10,  0,-30,
  -30,  5, 15, 20, 20, 15,  5,-30,
  -30,  0, 15, 20, 20, 15,  0,-30,
  -30,  5, 10, 15, 15, 10,  5,-30,
  -40,-20,  0,  5,  5,  0,-20,-40,
  -50,-40,-30,-30,-30,-30,-40,-50
  ],
  b: [
  -20,-10,-10,-10,-10,-10,-10,-20,
  -10,  0,  0,  0,  0,  0,  0,-10,
  -10,  0,  5, 10, 10,  5,  0,-10,
  -10,  5,  5, 10, 10,  5,  5,-10,
  -10,  0, 10, 10, 10, 10,  0,-10,
  -10, 10, 10, 10, 10, 10, 10,-10,
  -10,  5,  0,  0,  0,  0,  5,-10,
  -20,-10,-10,-10,-10,-10,-10,-20
  ],
  r: [
    0,  0,  0,  0,  0,  0,  0,  0,
    5, 10, 10, 10, 10, 10, 10,  5,
   -5,  0,  0,  0,  0,  0,  0, -5,
   -5,  0,  0,  0,  0,  0,  0, -5,
   -5,  0,  0,  0,  0,  0,  0, -5,
   -5,  0,  0,  0,  0,  0,  0, -5,
   -5,  0,  0,  0,  0,  0,  0, -5,
    0,  0,  0,  5,  5,  0,  0,  0
  ],
  q: [
  -20,-10,-10, -5, -5,-10,-10,-20,
  -10,  0,  0,  0,  0,  0,  0,-10,
  -10,  0,  5,  5,  5,  5,  0,-10,
   -5,  0,  5,  5,  5,  5,  0, -5,
    0,  0,  5,  5,  5,  5,  0, -5,
  -10,  5,  5,  5,  5,  5,  0,-10,
  -10,  0,  5,  0,  0,  0,  0,-10,
  -20,-10,-10, -5, -5,-10,-10,-20
  ],
  k: [
  -30,-40,-40,-50,-50,-40,-40,-30,
  -30,-40,-40,-50,-50,-40,-40,-30,
  -30,-40,-40,-50,-50,-40,-40,-30,
  -30,-40,-40,-50,-50,-40,-40,-30,
  -20,-30,-30,-40,-40,-30,-30,-20,
  -10,-20,-20,-20,-20,-20,-20,-10,
   20, 20,  0,  0,  0,  0, 20, 20,
   20, 30, 10,  0,  0, 10, 30, 20
  ]
};

const FILES = 'abcdefgh';
let state = null;
let selectedSq = null;
let validMovesForSelected = [];
let moveHistory = [];
let stateHistory = [];
let lastMove = null;
let gameOver = false;
let currentHints = [];

function createInitialState() {
  return {
    board: [
      ['r','n','b','q','k','b','n','r'],
      ['p','p','p','p','p','p','p','p'],
      [null,null,null,null,null,null,null,null],
      [null,null,null,null,null,null,null,null],
      [null,null,null,null,null,null,null,null],
      [null,null,null,null,null,null,null,null],
      ['P','P','P','P','P','P','P','P'],
      ['R','N','B','Q','K','B','N','R']
    ],
    turn: 'w',
    castling: { K: true, Q: true, k: true, q: true },
    enPassant: null
  };
}

function cloneState(s) {
  return {
    board: s.board.map(r => r.slice()),
    turn: s.turn,
    castling: { ...s.castling },
    enPassant: s.enPassant ? { ...s.enPassant } : null
  };
}

function isWhite(p) { return p && p === p.toUpperCase(); }
function pieceColor(p) { return !p ? null : (isWhite(p) ? 'w' : 'b'); }
function sqToAlg(r, c) { return FILES[c] + (8 - r); }

function moveToNotation(s, m) {
  const p = s.board[m.fr][m.fc];
  const type = p.toLowerCase();
  const target = s.board[m.tr][m.tc] || m.enPassant;
  if (m.castle === 'K') return 'O-O';
  if (m.castle === 'Q') return 'O-O-O';
  let str = type === 'p' ? '' : p.toUpperCase();
  if (target) {
    if (type === 'p') str += FILES[m.fc];
    str += 'x';
  }
  str += sqToAlg(m.tr, m.tc);
  if (m.promotion) str += '=Q';
  const next = applyMove(s, m);
  if (isInCheck(next, next.turn)) {
    str += generateLegalMoves(next).length === 0 ? '#' : '+';
  }
  return str;
}

function isAttacked(board, r, c, byColor) {
  // Pawn
  const pDir = byColor === 'w' ? 1 : -1;
  const pr = r + pDir;
  if (pr >= 0 && pr < 8) {
    const pawn = byColor === 'w' ? 'P' : 'p';
    if (c - 1 >= 0 && board[pr][c - 1] === pawn) return true;
    if (c + 1 < 8 && board[pr][c + 1] === pawn) return true;
  }
  // Knight
  const kn = byColor === 'w' ? 'N' : 'n';
  for (const [dr, dc] of [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]]) {
    const nr = r + dr, nc = c + dc;
    if (nr >= 0 && nr < 8 && nc >= 0 && nc < 8 && board[nr][nc] === kn) return true;
  }
  // King
  const kg = byColor === 'w' ? 'K' : 'k';
  for (let dr = -1; dr <= 1; dr++) {
    for (let dc = -1; dc <= 1; dc++) {
      if (!dr && !dc) continue;
      const nr = r + dr, nc = c + dc;
      if (nr >= 0 && nr < 8 && nc >= 0 && nc < 8 && board[nr][nc] === kg) return true;
    }
  }
  // Straight (Rook / Queen)
  const rk = byColor === 'w' ? 'R' : 'r';
  const qn = byColor === 'w' ? 'Q' : 'q';
  for (const [dr, dc] of [[-1,0],[1,0],[0,-1],[0,1]]) {
    let nr = r + dr, nc = c + dc;
    while (nr >= 0 && nr < 8 && nc >= 0 && nc < 8) {
      const p = board[nr][nc];
      if (p) { if (p === rk || p === qn) return true; break; }
      nr += dr; nc += dc;
    }
  }
  // Diagonal (Bishop / Queen)
  const bs = byColor === 'w' ? 'B' : 'b';
  for (const [dr, dc] of [[-1,-1],[-1,1],[1,-1],[1,1]]) {
    let nr = r + dr, nc = c + dc;
    while (nr >= 0 && nr < 8 && nc >= 0 && nc < 8) {
      const p = board[nr][nc];
      if (p) { if (p === bs || p === qn) return true; break; }
      nr += dr; nc += dc;
    }
  }
  return false;
}

function findKing(board, color) {
  const k = color === 'w' ? 'K' : 'k';
  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      if (board[r][c] === k) return { r, c };
    }
  }
  return null;
}

function isInCheck(s, color) {
  const k = findKing(s.board, color);
  if (!k) return false;
  return isAttacked(s.board, k.r, k.c, color === 'w' ? 'b' : 'w');
}

function applyMove(s, m) {
  const ns = cloneState(s);
  const p = ns.board[m.fr][m.fc];
  ns.board[m.fr][m.fc] = null;

  if (m.enPassant) {
    ns.board[m.fr][m.tc] = null;
  }
  if (m.castle === 'K') {
    ns.board[m.fr][5] = ns.board[m.fr][7];
    ns.board[m.fr][7] = null;
  } else if (m.castle === 'Q') {
    ns.board[m.fr][3] = ns.board[m.fr][0];
    ns.board[m.fr][0] = null;
  }

  ns.board[m.tr][m.tc] = m.promotion ? (s.turn === 'w' ? 'Q' : 'q') : p;

  // Update castling rights
  if (p === 'K') { ns.castling.K = false; ns.castling.Q = false; }
  if (p === 'k') { ns.castling.k = false; ns.castling.q = false; }
  if (m.fr === 7 && m.fc === 0 || m.tr === 7 && m.tc === 0) ns.castling.Q = false;
  if (m.fr === 7 && m.fc === 7 || m.tr === 7 && m.tc === 7) ns.castling.K = false;
  if (m.fr === 0 && m.fc === 0 || m.tr === 0 && m.tc === 0) ns.castling.q = false;
  if (m.fr === 0 && m.fc === 7 || m.tr === 0 && m.tc === 7) ns.castling.k = false;

  // Update en passant target
  if (p.toLowerCase() === 'p' && Math.abs(m.tr - m.fr) === 2) {
    ns.enPassant = { r: (m.fr + m.tr) / 2, c: m.fc };
  } else {
    ns.enPassant = null;
  }

  ns.turn = s.turn === 'w' ? 'b' : 'w';
  return ns;
}

function generateLegalMoves(s) {
  const moves = [];
  const color = s.turn;
  const opp = color === 'w' ? 'b' : 'w';

  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const p = s.board[r][c];
      if (!p || pieceColor(p) !== color) continue;
      const type = p.toLowerCase();

      if (type === 'p') {
        const dir = color === 'w' ? -1 : 1;
        const startRow = color === 'w' ? 6 : 1;
        const promoRow = color === 'w' ? 0 : 7;
        const nr = r + dir;
        if (nr >= 0 && nr < 8 && !s.board[nr][c]) {
          moves.push({ fr: r, fc: c, tr: nr, tc: c, promotion: nr === promoRow });
          if (r === startRow && !s.board[r + dir * 2][c]) {
            moves.push({ fr: r, fc: c, tr: r + dir * 2, tc: c });
          }
        }
        for (const dc of [-1, 1]) {
          const nc = c + dc;
          if (nc >= 0 && nc < 8 && nr >= 0 && nr < 8) {
            if (s.board[nr][nc] && pieceColor(s.board[nr][nc]) === opp) {
              moves.push({ fr: r, fc: c, tr: nr, tc: nc, promotion: nr === promoRow });
            } else if (s.enPassant && s.enPassant.r === nr && s.enPassant.c === nc) {
              moves.push({ fr: r, fc: c, tr: nr, tc: nc, enPassant: true });
            }
          }
        }
      } else if (type === 'n') {
        for (const [dr, dc] of [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]]) {
          const nr = r + dr, nc = c + dc;
          if (nr >= 0 && nr < 8 && nc >= 0 && nc < 8 && pieceColor(s.board[nr][nc]) !== color) {
            moves.push({ fr: r, fc: c, tr: nr, tc: nc });
          }
        }
      } else if (type === 'b' || type === 'r' || type === 'q') {
        const dirs = [];
        if (type === 'b' || type === 'q') dirs.push([-1,-1],[-1,1],[1,-1],[1,1]);
        if (type === 'r' || type === 'q') dirs.push([-1,0],[1,0],[0,-1],[0,1]);
        for (const [dr, dc] of dirs) {
          let nr = r + dr, nc = c + dc;
          while (nr >= 0 && nr < 8 && nc >= 0 && nc < 8) {
            const target = s.board[nr][nc];
            if (!target) {
              moves.push({ fr: r, fc: c, tr: nr, tc: nc });
            } else {
              if (pieceColor(target) === opp) moves.push({ fr: r, fc: c, tr: nr, tc: nc });
              break;
            }
            nr += dr; nc += dc;
          }
        }
      } else if (type === 'k') {
        for (let dr = -1; dr <= 1; dr++) {
          for (let dc = -1; dc <= 1; dc++) {
            if (!dr && !dc) continue;
            const nr = r + dr, nc = c + dc;
            if (nr >= 0 && nr < 8 && nc >= 0 && nc < 8 && pieceColor(s.board[nr][nc]) !== color) {
              moves.push({ fr: r, fc: c, tr: nr, tc: nc });
            }
          }
        }
        // Castling
        if (!isInCheck(s, color)) {
          if (color === 'w' && r === 7 && c === 4) {
            if (s.castling.K && !s.board[7][5] && !s.board[7][6] && !isAttacked(s.board,7,5,'b') && !isAttacked(s.board,7,6,'b')) {
              moves.push({ fr: 7, fc: 4, tr: 7, tc: 6, castle: 'K' });
            }
            if (s.castling.Q && !s.board[7][3] && !s.board[7][2] && !s.board[7][1] && !isAttacked(s.board,7,3,'b') && !isAttacked(s.board,7,2,'b')) {
              moves.push({ fr: 7, fc: 4, tr: 7, tc: 2, castle: 'Q' });
            }
          } else if (color === 'b' && r === 0 && c === 4) {
            if (s.castling.k && !s.board[0][5] && !s.board[0][6] && !isAttacked(s.board,0,5,'w') && !isAttacked(s.board,0,6,'w')) {
              moves.push({ fr: 0, fc: 4, tr: 0, tc: 6, castle: 'K' });
            }
            if (s.castling.q && !s.board[0][3] && !s.board[0][2] && !s.board[0][1] && !isAttacked(s.board,0,3,'w') && !isAttacked(s.board,0,2,'w')) {
              moves.push({ fr: 0, fc: 4, tr: 0, tc: 2, castle: 'Q' });
            }
          }
        }
      }
    }
  }

  return moves.filter(m => !isInCheck(applyMove(s, m), color));
}

function evaluateBoard(s) {
  let score = 0;
  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const p = s.board[r][c];
      if (!p) continue;
      const type = p.toLowerCase();
      const val = PIECE_VALUES[type];
      if (isWhite(p)) {
        score += val + PST[type][r * 8 + c];
      } else {
        score -= val + PST[type][(7 - r) * 8 + c];
      }
    }
  }
  return score;
}

function orderMoves(s, moves) {
  return moves.sort((a, b) => {
    const capA = s.board[a.tr][a.tc] ? PIECE_VALUES[s.board[a.tr][a.tc].toLowerCase()] : 0;
    const capB = s.board[b.tr][b.tc] ? PIECE_VALUES[s.board[b.tr][b.tc].toLowerCase()] : 0;
    return capB - capA;
  });
}

function minimax(s, depth, alpha, beta, maximizing) {
  const moves = generateLegalMoves(s);
  if (moves.length === 0) {
    if (isInCheck(s, s.turn)) return maximizing ? -99999 - depth : 99999 + depth;
    return 0;
  }
  if (depth === 0) return evaluateBoard(s);

  orderMoves(s, moves);

  if (maximizing) {
    let best = -Infinity;
    for (const m of moves) {
      const val = minimax(applyMove(s, m), depth - 1, alpha, beta, false);
      if (val > best) best = val;
      if (val > alpha) alpha = val;
      if (beta <= alpha) break;
    }
    return best;
  } else {
    let best = Infinity;
    for (const m of moves) {
      const val = minimax(applyMove(s, m), depth - 1, alpha, beta, true);
      if (val < best) best = val;
      if (val < beta) beta = val;
      if (beta <= alpha) break;
    }
    return best;
  }
}

function getScoredMoves(s, depth = 2) {
  const moves = generateLegalMoves(s);
  const maximizing = s.turn === 'w';
  const scored = moves.map(m => {
    const score = minimax(applyMove(s, m), depth - 1, -Infinity, Infinity, !maximizing);
    return { move: m, score, notation: moveToNotation(s, m) };
  });
  scored.sort((a, b) => maximizing ? b.score - a.score : a.score - b.score);
  return scored;
}

function computeThreeRecommendations(s) {
  const scored = getScoredMoves(s, 2);
  if (scored.length === 0) return [];
  const best = scored[0];

  // Langkah bagus dan natural: dekat dengan terbaik (rank 2 atau selisih kecil)
  let good = scored.find((x, i) => i > 0 && best.score - x.score <= 80) || scored[1] || best;

  // Langkah kurang tepat tetapi masih bisa dimainkan: selisih ~80–250 poin
  let inacc = scored.find((x, i) => i > 1 && x !== good && (best.score - x.score) >= 70 && (best.score - x.score) <= 280);
  if (!inacc) {
    const idx = Math.min(scored.length - 1, Math.max(2, Math.floor(scored.length * 0.45)));
    inacc = scored[idx] || good;
  }

  return [
    { type: 'best', title: 'Langkah Paling Kuat', data: best },
    { type: 'good', title: 'Langkah Bagus & Natural', data: good },
    { type: 'inacc', title: 'Kurang Tepat, Masih Bisa Dimainkan', data: inacc }
  ];
}

function renderHints() {
  const container = document.getElementById('hints');
  container.innerHTML = '';
  if (gameOver || state.turn !== 'w') {
    container.innerHTML = `<div style="font-size:13px; color:var(--muted);">${gameOver ? 'Permainan selesai.' : 'Menunggu langkah AI...'}</div>`;
    return;
  }
  currentHints = computeThreeRecommendations(state);
  currentHints.forEach((h) => {
    const div = document.createElement('div');
    div.className = `hint-card ${h.type}`;
    const evalStr = (h.data.score / 100 >= 0 ? '+' : '') + (h.data.score / 100).toFixed(2);
    div.innerHTML = `
      <div>
        <span class="hint-label">${h.title}</span>
        <span class="hint-move">${h.data.notation}</span>
      </div>
      <span class="hint-score">Eval ${evalStr}</span>
    `;
    div.onclick = () => makePlayerMove(h.data.move);
    container.appendChild(div);
  });
}

function renderBoard() {
  const boardEl = document.getElementById('board');
  boardEl.innerHTML = '';
  const inCheck = isInCheck(state, state.turn);
  const kingPos = inCheck ? findKing(state.board, state.turn) : null;

  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const sq = document.createElement('div');
      const isLight = (r + c) % 2 === 0;
      sq.className = `square ${isLight ? 'light' : 'dark'}`;

      if (selectedSq && selectedSq.r === r && selectedSq.c === c) sq.classList.add('selected');
      if (lastMove && ((lastMove.fr === r && lastMove.fc === c) || (lastMove.tr === r && lastMove.tc === c))) {
        sq.classList.add('last-move');
      }
      if (kingPos && kingPos.r === r && kingPos.c === c) sq.classList.add('in-check');

      const targetMove = validMovesForSelected.find(m => m.tr === r && m.tc === c);
      if (targetMove) {
        sq.classList.add(state.board[r][c] || targetMove.enPassant ? 'valid-capture' : 'valid-target');
      }

      if (c === 0) {
        const rank = document.createElement('span');
        rank.className = 'coord-rank';
        rank.textContent = 8 - r;
        sq.appendChild(rank);
      }
      if (r === 7) {
        const file = document.createElement('span');
        file.className = 'coord-file';
        file.textContent = FILES[c];
        sq.appendChild(file);
      }

      const p = state.board[r][c];
      if (p) {
        const span = document.createElement('span');
        span.className = isWhite(p) ? 'piece-white' : 'piece-black';
        span.textContent = PIECE_UNICODE[p];
        sq.appendChild(span);
      }

      sq.onclick = () => onSquareClick(r, c);
      boardEl.appendChild(sq);
    }
  }
}

function updateStatusAndHistory() {
  const statusEl = document.getElementById('status');
  const histEl = document.getElementById('history');

  const moves = generateLegalMoves(state);
  if (moves.length === 0) {
    gameOver = true;
    if (isInCheck(state, state.turn)) {
      statusEl.textContent = state.turn === 'w' ? 'Skakmat! AI (Hitam) Menang.' : 'Skakmat! Kamu (Putih) Menang!';
    } else {
      statusEl.textContent = 'Remis (Stalemate)!';
    }
  } else {
    const checkTxt = isInCheck(state, state.turn) ? ' (Skak!)' : '';
    statusEl.textContent = state.turn === 'w' ? `Giliranmu (Putih)${checkTxt}` : `Giliran AI (Hitam)...${checkTxt}`;
  }

  if (moveHistory.length === 0) {
    histEl.textContent = 'Belum ada langkah.';
  } else {
    let html = '';
    for (let i = 0; i < moveHistory.length; i += 2) {
      const num = Math.floor(i / 2) + 1;
      html += `<b>${num}.</b> ${moveHistory[i]} ${moveHistory[i + 1] || ''} &nbsp; `;
    }
    histEl.innerHTML = html;
    histEl.scrollTop = histEl.scrollHeight;
  }
}

function onSquareClick(r, c) {
  if (gameOver || state.turn !== 'w') return;

  const move = validMovesForSelected.find(m => m.tr === r && m.tc === c);
  if (move) {
    makePlayerMove(move);
    return;
  }

  const p = state.board[r][c];
  if (p && pieceColor(p) === 'w') {
    selectedSq = { r, c };
    validMovesForSelected = generateLegalMoves(state).filter(m => m.fr === r && m.fc === c);
  } else {
    selectedSq = null;
    validMovesForSelected = [];
  }
  renderBoard();
}

function makePlayerMove(move) {
  stateHistory.push(cloneState(state));
  moveHistory.push(moveToNotation(state, move));
  state = applyMove(state, move);
  lastMove = move;
  selectedSq = null;
  validMovesForSelected = [];
  renderBoard();
  updateStatusAndHistory();
  renderHints();

  if (!gameOver) {
    setTimeout(aiMove, 350);
  }
}

function aiMove() {
  if (gameOver || state.turn !== 'b') return;
  const diff = document.getElementById('difficulty').value;
  let chosen;

  if (diff === 'easy') {
    const scored = getScoredMoves(state, 1);
    const pool = scored.slice(0, Math.min(5, scored.length));
    chosen = pool[Math.floor(Math.random() * pool.length)].move;
  } else if (diff === 'medium') {
    const scored = getScoredMoves(state, 2);
    const pool = scored.slice(0, Math.min(2, scored.length));
    chosen = pool[Math.floor(Math.random() * pool.length)].move;
  } else {
    const scored = getScoredMoves(state, 3);
    chosen = scored[0].move;
  }

  stateHistory.push(cloneState(state));
  moveHistory.push(moveToNotation(state, chosen));
  state = applyMove(state, chosen);
  lastMove = chosen;
  renderBoard();
  updateStatusAndHistory();
  renderHints();
}

function undoMove() {
  if (stateHistory.length === 0) return;
  // Undo AI + Player jika sedang giliran Putih
  const steps = (state.turn === 'w' && stateHistory.length >= 2) ? 2 : 1;
  for (let i = 0; i < steps; i++) {
    state = stateHistory.pop();
    moveHistory.pop();
  }
  lastMove = null;
  selectedSq = null;
  validMovesForSelected = [];
  gameOver = false;
  renderBoard();
  updateStatusAndHistory();
  renderHints();
}

function newGame() {
  state = createInitialState();
  stateHistory = [];
  moveHistory = [];
  lastMove = null;
  selectedSq = null;
  validMovesForSelected = [];
  gameOver = false;
  renderBoard();
  updateStatusAndHistory();
  renderHints();
}

newGame();
</script>
</body>
</html>
