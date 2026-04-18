<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Tic Tac Toe - 2 Player</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: white;
    }
    h1 { margin-top: 20px; }

    .board {
      display: grid;
      grid-template-columns: repeat(3, 100px);
      gap: 8px;
      justify-content: center;
      margin-top: 30px;
    }

    .cell {
      width: 100px;
      height: 100px;
      font-size: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: white;
      cursor: pointer;
      border-radius: 12px;
      color: black;
      font-weight: bold;
      transition: 0.2s;
    }

    .cell:hover { background: #ddd; transform: scale(1.05); }

    .x { color: #ff4d4d; }
    .o { color: #4da6ff; }

    #status {
      margin-top: 20px;
      font-size: 20px;
    }

    #score {
      margin-top: 10px;
      font-size: 18px;
    }

    button {
      margin-top: 15px;
      padding: 10px 20px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background: #00c853;
      color: white;
    }
  </style>
</head>
<body>

<h1>🎮 Tic Tac Toe</h1>
<div id="score">X: 0 | O: 0</div>
<div class="board" id="board"></div>
<div id="status">Player X's turn</div>
<button onclick="resetGame()">Restart Game</button>

<!-- Sound Effects -->
<audio id="clickSound" src="https://www.soundjay.com/button/sounds/button-16.mp3"></audio>
<audio id="winSound" src="https://www.soundjay.com/human/sounds/applause-8.mp3"></audio>

<script>
  const board = document.getElementById('board');
  const statusText = document.getElementById('status');
  const scoreText = document.getElementById('score');
  const clickSound = document.getElementById('clickSound');
  const winSound = document.getElementById('winSound');

  let cells = Array(9).fill('');
  let currentPlayer = 'X';
  let gameActive = true;
  let score = { X: 0, O: 0 };

  function createBoard() {
    board.innerHTML = '';
    cells.forEach((cell, index) => {
      const div = document.createElement('div');
      div.classList.add('cell');
      if (cell === 'X') div.classList.add('x');
      if (cell === 'O') div.classList.add('o');
      div.addEventListener('click', () => makeMove(index));
      div.textContent = cell;
      board.appendChild(div);
    });
  }

  function makeMove(index) {
    if (cells[index] !== '' || !gameActive) return;

    clickSound.play();
    cells[index] = currentPlayer;
    createBoard();
    checkWinner();

    currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
    if (gameActive) statusText.textContent = `Player ${currentPlayer}'s turn`;
  }

  function checkWinner() {
    const winPatterns = [
      [0,1,2],[3,4,5],[6,7,8],
      [0,3,6],[1,4,7],[2,5,8],
      [0,4,8],[2,4,6]
    ];

    for (let pattern of winPatterns) {
      const [a,b,c] = pattern;
      if (cells[a] && cells[a] === cells[b] && cells[a] === cells[c]) {
        statusText.textContent = `🎉 Player ${cells[a]} Wins!`;
        score[cells[a]]++;
        updateScore();
        winSound.play();
        gameActive = false;
        return;
      }
    }

    if (!cells.includes('')) {
      statusText.textContent = "It's a Draw!";
      gameActive = false;
    }
  }

  function updateScore() {
    scoreText.textContent = `X: ${score.X} | O: ${score.O}`;
  }

  function resetGame() {
    cells = Array(9).fill('');
    currentPlayer = 'X';
    gameActive = true;
    statusText.textContent = "Player X's turn";
    createBoard();
  }

  createBoard();
</script>

</body>
</html>
