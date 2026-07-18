# Prank-page-
Fun matrix  prank page 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to the Matrix</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            overflow: hidden;
            font-family: Arial, sans-serif;
        }

        canvas {
            display: block;
        }

        .prank-container {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            z-index: 10;
            pointer-events: none;
        }

        .prank-message {
            font-size: 3rem;
            font-weight: bold;
            color: #00FF66;
            text-shadow: 0 0 10px #00FF66, 0 0 20px #00FF00;
            margin-bottom: 20px;
            animation: pulse 1s infinite;
            font-family: monospace;
        }

        .prank-text {
            font-size: 1.5rem;
            color: #00FF66;
            text-shadow: 0 0 5px #00FF66;
            animation: flicker 0.15s infinite;
            font-family: monospace;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        @keyframes flicker {
            0%, 18%, 22%, 25%, 54%, 56%, 100% { opacity: 1; }
            20%, 24%, 55% { opacity: 0.2; }
        }

        .close-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            padding: 15px 30px;
            font-size: 1rem;
            background-color: #00FF66;
            color: #000;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
            z-index: 20;
            pointer-events: auto;
            transition: all 0.3s;
        }

        .close-btn:hover {
            background-color: #00CC55;
            transform: scale(1.05);
        }

        .close-btn:active {
            transform: scale(0.95);
        }
    </style>
</head>
<body>
    <canvas id="matrix"></canvas>

    <div class="prank-container">
        <div class="prank-message">👁️ WELCOME TO THE MATRIX 👁️</div>
        <div class="prank-text">There is no spoon... 😄</div>
    </div>

    <button class="close-btn" onclick="window.history.back()">← Go Back</button>

    <script>
        const canvas = document.getElementById("matrix");
        const ctx = canvas.getContext("2d");

        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
        const fontSize = 16;
        const columns = Math.floor(canvas.width / fontSize);
        const drops = Array(columns).fill(1);

        function draw() {
            ctx.fillStyle = "rgba(0,0,0,0.05)";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = "#00FF66";
            ctx.font = fontSize + "px monospace";

            for (let i = 0; i < drops.length; i++) {
                const text = letters[Math.floor(Math.random() * letters.length)];
                ctx.fillText(text, i * fontSize, drops[i] * fontSize);

                if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
                    drops[i] = 0;
                }

                drops[i]++;
            }
        }

        setInterval(draw, 35);

        window.onresize = () => {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        };
    </script>
</body>
</html>
