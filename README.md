<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Retro Brick Breaker</title>
    <style>
        body {
            background-color: #111;
            color: white;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        h1 {
            margin: 5px 0;
            font-size: 24px;
            letter-spacing: 2px;
        }

        #game-container {
            display: flex;
            align-items: center;
            background: #222;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.6);
        }

        /* Health Bar Container on the Left */
        #health-container {
            width: 30px;
            height: 500px;
            background: #333;
            border-radius: 5px;
            margin-right: 20px;
            display: flex;
            flex-direction: column-reverse; /* Grows from bottom to top */
            border: 2px solid #555;
            overflow: hidden;
        }

        #health-bar {
            width: 100%;
            height: 100%; /* Dynamic */
            background: linear-gradient(to top, #ff4136, #2ecc40);
            transition: height 0.3s ease;
        }

        canvas {
            background: #000;
            border: 2px solid #444;
            display: block;
        }

        #stats {
            width: 700px;
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            font-size: 18px;
            font-weight: bold;
        }

        .hud-element {
            background: #222;
            padding: 5px 15px;
            border-radius: 5px;
            border: 1px solid #444;
        }
    </style>
</head>
<body>

    <h1>BRICK BREAKER</h1>
    
    <div id="stats">
        <div class="hud-element">Level: <span id="level-display">1</span> (<span id="difficulty-display">Easy</span>)</div>
        <div class="hud-element">Score: <span id="score-display">0</span></div>
    </div>

    <div id="game-container">
        <div id="health-container">
            <div id="health-bar"></div>
        </div>
        
        <canvas id="gameCanvas" width="700" height="500"></canvas>
    </div>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");

        // DOM elements for HUD
        const levelDisplay = document.getElementById("level-display");
        const difficultyDisplay = document.getElementById("difficulty-display");
        const scoreDisplay = document.getElementById("score-display");
        const healthBar = document.getElementById("health-bar");

        // Game Configuration & State
        let score = 0;
        let currentLevel = 1;
        const maxLevels = 10;
        
        let maxHealth = 3;
        let health = maxHealth;
        let gameRunning = true;

        // Ball Properties
        let ballRadius = 8;
        let x = canvas.width / 2;
        let y = canvas.height - 30;
        let dx = 4;
        let dy = -4;
        let baseSpeed = 4; // Increases with difficulty

        // Paddle Properties
        let paddleHeight = 12;
        let paddleWidth = 90;
        let paddleX = (canvas.width - paddleWidth) / 2;
        let rightPressed = false;
        let leftPressed = false;

        // Brick Layout Grid
        let brickRowCount = 4;
        let brickColumnCount = 8;
        let brickWidth = 73;
        let brickHeight = 20;
        let brickPadding = 10;
        let brickOffsetTop = 40;
        let brickOffsetLeft = 20;
        let bricks = [];

        // Track controls
        document.addEventListener("keydown", keyDownHandler, false);
        document.addEventListener("keyup", keyUpHandler, false);
        document.addEventListener("mousemove", mouseMoveHandler, false);

        function keyDownHandler(e) {
            if (e.key === "Right" || e.key === "ArrowRight") rightPressed = true;
            else if (e.key === "Left" || e.key === "ArrowLeft") leftPressed = true;
        }

        function keyUpHandler(e) {
            if (e.key === "Right" || e.key === "ArrowRight") rightPressed = false;
            else if (e.key === "Left" || e.key === "ArrowLeft") leftPressed = false;
        }

        function mouseMoveHandler(e) {
            const relativeX = e.clientX - canvas.getBoundingClientRect().left;
            if (relativeX > 0 && relativeX < canvas.width) {
                paddleX = relativeX - paddleWidth / 2;
            }
        }

        // Setup Level Mechanics
        function initLevel() {
            // Determine difficulty tier based on level (1-10)
            let difficulty = "Easy";
            if (currentLevel >= 4 && currentLevel <= 7) {
                difficulty = "Medium";
                brickRowCount = 5; 
                baseSpeed = 5.5;
                paddleWidth = 80; // Shrink paddle
            } else if (currentLevel > 7) {
                difficulty = "Hard";
                brickRowCount = 6;
                baseSpeed = 7;
                paddleWidth = 65; // Much smaller paddle
            } else {
                brickRowCount = 4;
                baseSpeed = 4;
                paddleWidth = 95;
            }

            levelDisplay.innerText = currentLevel;
            difficultyDisplay.innerText = difficulty;

            // Reset ball & paddle positions
            x = canvas.width / 2;
            y = canvas.height - 30;
            dx = baseSpeed * (Math.random() > 0.5 ? 1 : -1);
            dy = -baseSpeed;
            paddleX = (canvas.width - paddleWidth) / 2;

            // Generate Bricks with randomized structural durability based on levels
            bricks = [];
            for (let c = 0; c < brickColumnCount; c++) {
                bricks[c] = [];
                for (let r = 0; r < brickRowCount; r++) {
                    // Higher levels introduces tougher bricks that require more hits
                    let durability = 1;
                    if (difficulty === "Medium" && r < 2) durability = 2;
                    if (difficulty === "Hard" && r < 2) durability = 3;
                    if (difficulty === "Hard" && r >= 2 && r < 4) durability = 2;

                    bricks[c][r] = { x: 0, y: 0, status: durability };
                }
            }
        }

        function updateHealthBar() {
            const healthPercentage = (health / maxHealth) * 100;
            healthBar.style.height = healthPercentage + "%";
            
            // Dynamic shift colors based on danger zone
            if (healthPercentage <= 34) {
                healthBar.style.background = "#ff4136"; // Red
            } else if (healthPercentage <= 67) {
                healthBar.style.background = "#ffdc00"; // Yellow
            } else {
                healthBar.style.background = "linear-gradient(to top, #ff4136, #2ecc40)"; // Greenish mix
            }
        }

        // Collision Logic
        function collisionDetection() {
            let activeBricks = 0;
            for (let c = 0; c < brickColumnCount; c++) {
                for (let r = 0; r < brickRowCount; r++) {
                    let b = bricks[c][r];
                    if (b.status > 0) {
                        activeBricks++;
                        // Check logic if ball overlaps with brick boundaries
                        if (x > b.x && x < b.x + brickWidth && y > b.y && y < b.y + brickHeight) {
                            dy = -dy;
                            b.status--; // Reduce durability
                            score += 10;
                            scoreDisplay.innerText = score;

                            if (b.status === 0) score += 15; // Bonus for completely breaking
                        }
                    }
                }
            }

            // Progression check: Clear all bricks to move to next map layout
            if (activeBricks === 0 && gameRunning) {
                if (currentLevel < maxLevels) {
                    currentLevel++;
                    initLevel();
                } else {
                    gameRunning = false;
                    alert("CONGRATULATIONS! You mastered all 10 Levels!");
                    document.location.reload();
                }
            }
        }

        // Rendering functions
        function drawBall() {
            ctx.beginPath();
            ctx.arc(x, y, ballRadius, 0, Math.PI * 2);
            ctx.fillStyle = "#00efff";
            ctx.shadowBlur = 10;
            ctx.shadowColor = "#00efff";
            ctx.fill();
            ctx.closePath();
            ctx.shadowBlur = 0; // Reset shadow
        }

        function drawPaddle() {
            ctx.beginPath();
            ctx.rect(paddleX, canvas.height - paddleHeight - 5, paddleWidth, paddleHeight);
            ctx.fillStyle = "#ffffff";
            ctx.fill();
            ctx.closePath();
        }

        function drawBricks() {
            for (let c = 0; c < brickColumnCount; c++) {
                for (let r = 0; r < brickRowCount; r++) {
                    if (bricks[c][r].status > 0) {
                        let brickX = (c * (brickWidth + brickPadding)) + brickOffsetLeft;
                        let brickY = (r * (brickHeight + brickPadding)) + brickOffsetTop;
                        bricks[c][r].x = brickX;
                        bricks[c][r].y = brickY;
                        
                        ctx.beginPath();
                        ctx.rect(brickX, brickY, brickWidth, brickHeight);
                        
                        // Color assignment by brick strength left
                        if (bricks[c][r].status === 3) ctx.fillStyle = "#ff4136";      // Red (Tough)
                        else if (bricks[c][r].status === 2) ctx.fillStyle = "#ffdc00"; // Yellow (Medium)
                        else ctx.fillStyle = "#2ecc40";                               // Green (Weak)
                        
                        ctx.fill();
                        ctx.closePath();
                    }
                }
            }
        }

        // Main Loop Engine
        function draw() {
            if (!gameRunning) return;

            ctx.clearRect(0, 0, canvas.width, canvas.height);
            drawBricks();
            drawBall();
            drawPaddle();
            collisionDetection();

            // Wall bounce constraints (Left/Right)
            if (x + dx > canvas.width - ballRadius || x + dx < ballRadius) {
                dx = -dx;
            }
            // Ceiling bounce constraint
            if (y + dy < ballRadius) {
                dy = -dy;
            } 
            // Bottom floor failure boundary
            else if (y + dy > canvas.height - ballRadius - 5) {
                // Paddle catch mechanism check
                if (x > paddleX && x < paddleX + paddleWidth) {
                    // Add angle spin based on exactly where the ball structural hit landed on paddle
                    let hitPoint = x - (paddleX + paddleWidth / 2);
                    dx = hitPoint * 0.15;
                    dy = -dy;
                } else {
                    health--;
                    updateHealthBar();
                    
                    if (health <= 0) {
                        gameRunning = false;
                        alert("GAME OVER! Final Score: " + score);
                        document.location.reload();
                    } else {
                        // Soft reset positions upon life penalty loss
                        x = canvas.width / 2;
                        y = canvas.height - 30;
                        dx = baseSpeed * (Math.random() > 0.5 ? 1 : -1);
                        dy = -baseSpeed;
                        paddleX = (canvas.width - paddleWidth) / 2;
                    }
                }
            }

            // Control input responsiveness
            if (rightPressed && paddleX < canvas.width - paddleWidth) {
                paddleX += 7;
            } else if (leftPressed && paddleX > 0) {
                paddleX -= 7;
            }

            x += dx;
            y += dy;

            requestAnimationFrame(draw);
        }

        // Ignition initialization
        initLevel();
        updateHealthBar();
        draw();
    </script>
</body>
</html>
