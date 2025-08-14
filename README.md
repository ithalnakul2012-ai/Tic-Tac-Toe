<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tic-Tac-Toe</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8;
            color: #334155;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .game-container {
            background-color: #ffffff;
            padding: 2rem;
            border-radius: 1.5rem;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08);
            text-align: center;
            max-width: 500px;
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }
        h1 {
            font-size: 2.5rem;
            color: #1e293b;
            margin-bottom: 0.5rem;
        }
        #status {
            font-size: 1.5rem;
            font-weight: 700;
            min-height: 2rem;
        }
        .board {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-gap: 1rem;
            max-width: 300px;
            margin: 0 auto;
        }
        .cell {
            width: 100px;
            height: 100px;
            background-color: #f8fafc;
            border-radius: 0.75rem;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 4rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            user-select: none;
        }
        .cell:hover {
            background-color: #e2e8f0;
            transform: translateY(-2px);
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15);
        }
        .cell.x {
            color: #ef4444; /* Red for X */
        }
        .cell.o {
            color: #3b82f6; /* Blue for O */
        }
        button {
            padding: 0.75rem 1.5rem;
            border: none;
            border-radius: 9999px;
            font-size: 1.125rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            color: #ffffff;
            background: linear-gradient(to right, #6366f1, #4f46e5);
            box-shadow: 0 4px 15px rgba(79, 70, 229, 0.3);
            letter-spacing: 0.05em;
            margin-top: 1rem;
        }
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(79, 70, 229, 0.4);
        }
    </style>
</head>
<body>
    <div class="game-container">
        <h1>Tic-Tac-Toe</h1>
        <div id="status">You are Player X. It's your turn.</div>
        <div class="board" id="board">
            <div class="cell" data-index="0"></div>
            <div class="cell" data-index="1"></div>
            <div class="cell" data-index="2"></div>
            <div class="cell" data-index="3"></div>
            <div class="cell" data-index="4"></div>
            <div class="cell" data-index="5"></div>
            <div class="cell" data-index="6"></div>
            <div class="cell" data-index="7"></div>
            <div class="cell" data-index="8"></div>
        </div>
        <button id="restartButton">Restart Game</button>
    </div>

    <script>
        window.onload = function() {
            // Get DOM elements
            const statusDisplay = document.getElementById('status');
            const restartButton = document.getElementById('restartButton');
            const cells = document.querySelectorAll('.cell');

            // Game variables
            let board = ['', '', '', '', '', '', '', '', ''];
            let currentPlayer = 'X';
            let gameActive = true;
            const humanPlayer = 'X';
            const computerPlayer = 'O';

            // Winning conditions
            const winningConditions = [
                [0, 1, 2], [3, 4, 5], [6, 7, 8], // Rows
                [0, 3, 6], [1, 4, 7], [2, 5, 8], // Columns
                [0, 4, 8], [2, 4, 6]             // Diagonals
            ];

            // Function to update the status message
            const handleStatusDisplay = (message) => {
                statusDisplay.textContent = message;
            };

            // Function to handle a player's move
            const handleCellPlayed = (clickedCell, clickedCellIndex) => {
                board[clickedCellIndex] = currentPlayer;
                clickedCell.textContent = currentPlayer;
                clickedCell.classList.add(currentPlayer.toLowerCase());
            };

            // Function to handle a cell click by a human player
            const handleCellClick = (event) => {
                if (currentPlayer !== humanPlayer || !gameActive) {
                    return;
                }

                const clickedCell = event.target;
                const clickedCellIndex = parseInt(clickedCell.getAttribute('data-index'));

                if (board[clickedCellIndex] !== '') {
                    return;
                }

                handleCellPlayed(clickedCell, clickedCellIndex);
                handleResultValidation();
            };

            // Function to find the best move for the computer using Minimax
            const computerMove = () => {
                if (!gameActive) return;

                handleStatusDisplay("The computer is thinking...");

                setTimeout(() => {
                    let bestMove = findBestMove(board);
                    const cellToPlay = cells[bestMove];
                    
                    currentPlayer = computerPlayer; // Ensure the current player is 'O' for this move
                    handleCellPlayed(cellToPlay, bestMove);
                    handleResultValidation();
                }, 500); // Small delay for a more natural feel
            };

            const findBestMove = (board) => {
                let bestScore = -Infinity;
                let bestMove;
                
                // Iterate through all empty cells to find the best move
                for (let i = 0; i < board.length; i++) {
                    if (board[i] === '') {
                        board[i] = computerPlayer; // Make the move
                        let score = minimax(board, 0, false); // Get the score for this move
                        board[i] = ''; // Undo the move
                        
                        if (score > bestScore) {
                            bestScore = score;
                            bestMove = i;
                        }
                    }
                }
                return bestMove;
            };

            // The Minimax algorithm
            const minimax = (board, depth, isMaximizingPlayer) => {
                let winner = checkWinner(board);
                if (winner !== null) {
                    if (winner === computerPlayer) {
                        return 10 - depth;
                    } else if (winner === humanPlayer) {
                        return -10 + depth;
                    } else { // Draw
                        return 0;
                    }
                }

                if (isMaximizingPlayer) {
                    let bestScore = -Infinity;
                    for (let i = 0; i < board.length; i++) {
                        if (board[i] === '') {
                            board[i] = computerPlayer;
                            let score = minimax(board, depth + 1, false);
                            board[i] = '';
                            bestScore = Math.max(score, bestScore);
                        }
                    }
                    return bestScore;
                } else {
                    let bestScore = Infinity;
                    for (let i = 0; i < board.length; i++) {
                        if (board[i] === '') {
                            board[i] = humanPlayer;
                            let score = minimax(board, depth + 1, true);
                            board[i] = '';
                            bestScore = Math.min(score, bestScore);
                        }
                    }
                    return bestScore;
                }
            };

            // Helper function to check for a winner in a given board state
            const checkWinner = (board) => {
                for (let i = 0; i < winningConditions.length; i++) {
                    const [a, b, c] = winningConditions[i];
                    if (board[a] !== '' && board[a] === board[b] && board[a] === board[c]) {
                        return board[a]; // Returns 'X' or 'O'
                    }
                }
                // Check for a draw
                if (!board.includes('')) {
                    return 'draw';
                }
                return null;
            };

            // Function to switch player
            const handlePlayerChange = () => {
                currentPlayer = currentPlayer === humanPlayer ? computerPlayer : humanPlayer;
                if (gameActive) {
                    if (currentPlayer === humanPlayer) {
                        handleStatusDisplay("It's your turn (X)");
                    } else {
                        computerMove();
                    }
                }
            };

            // Function to check for a winner or draw
            const handleResultValidation = () => {
                const winner = checkWinner(board);
                if (winner !== null) {
                    if (winner === humanPlayer) {
                        handleStatusDisplay('You have won! 🎉');
                    } else if (winner === computerPlayer) {
                        handleStatusDisplay('The computer has won! 🤖');
                    } else {
                        handleStatusDisplay('Game ended in a draw! 🤝');
                    }
                    gameActive = false;
                    return;
                }
                handlePlayerChange();
            };

            // Function to restart the game
            const handleRestartGame = () => {
                gameActive = true;
                currentPlayer = humanPlayer;
                board = ['', '', '', '', '', '', '', '', ''];
                handleStatusDisplay("You are Player X. It's your turn.");
                cells.forEach(cell => {
                    cell.textContent = '';
                    cell.classList.remove('x', 'o');
                });
            };

            // Event listeners
            cells.forEach(cell => cell.addEventListener('click', handleCellClick));
            restartButton.addEventListener('click', handleRestartGame);
        };
    </script>
</body>
</html>
