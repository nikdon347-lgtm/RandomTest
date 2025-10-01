# RandomTest
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>Piškvorky</title>
    <style>
        body {
            font-family: sans-serif;
            text-align: center;
            margin-top: 50px;
        }
        .board {
            display: grid;
            grid-template-columns: repeat(3, 100px);
            grid-template-rows: repeat(3, 100px);
            gap: 5px;
            justify-content: center;
        }
        .cell {
            width: 100px;
            height: 100px;
            font-size: 2em;
            background-color: #eee;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
        }
        .cell.taken {
            pointer-events: none;
        }
        #status {
            margin-top: 20px;
            font-size: 1.2em;
        }
    </style>
</head>
<body>

<h1>Piškvorky</h1>
<div class="board" id="board"></div>
<div id="status">Hraje: X</div>

<script>
    const board = document.getElementById("board");
    const status = document.getElementById("status");
    let currentPlayer = "X";
    let gameActive = true;
    let cells = Array(9).fill("");

    function checkWinner() {
        const winningCombos = [
            [0,1,2],[3,4,5],[6,7,8], // řádky
            [0,3,6],[1,4,7],[2,5,8], // sloupce
            [0,4,8],[2,4,6]          // úhlopříčky
        ];
        for (let combo of winningCombos) {
            const [a, b, c] = combo;
            if (cells[a] && cells[a] === cells[b] && cells[a] === cells[c]) {
                return cells[a];
            }
        }
        return cells.includes("") ? null : "remíza";
    }

    function handleClick(e) {
        const cell = e.target;
        const index = cell.dataset.index;

        if (!cells[index] && gameActive) {
            cells[index] = currentPlayer;
            cell.textContent = currentPlayer;
            cell.classList.add("taken");
            const result = checkWinner();

            if (result) {
                gameActive = false;
                status.textContent = result === "remíza" ? "Remíza!" : `Vyhrál hráč ${result}!`;
            } else {
                currentPlayer = currentPlayer === "X" ? "O" : "X";
                status.textContent = `Hraje: ${currentPlayer}`;
            }
        }
    }

    function createBoard() {
        for (let i = 0; i < 9; i++) {
            const cell = document.createElement("div");
            cell.classList.add("cell");
            cell.dataset.index = i;
            cell.addEventListener("click", handleClick);
            board.appendChild(cell);
        }
    }

    createBoard();
</script>

</body>
</html>
