<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Anniversary!</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background: #ffe6e6;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            text-align: center;
        }

        /* The Moving Couple */
        .couple-container {
            position: relative;
            width: 100%;
            height: 100px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
            box-sizing: border-box;
        }

        .emoji { font-size: 50px; position: absolute; transition: all 3s ease-in-out; }
        #boy { left: 0; }
        #girl { right: 0; }

        /* The Pop-up Heart */
        #big-heart {
            font-size: 80px;
            display: none;
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            animation: pop 1s infinite alternate;
        }

        @keyframes pop {
            from { transform: translateX(-50%) scale(1); }
            to { transform: translateX(-50%) scale(1.2); }
        }

        /* Falling Hearts */
        .falling-heart {
            position: fixed;
            top: -50px;
            font-size: 20px;
            animation: fall linear forwards;
        }

        @keyframes fall {
            to { transform: translateY(110vh); }
        }

        /* Text Content */
        .message {
            opacity: 0;
            transition: opacity 2s ease-in;
            margin-top: 20px;
            z-index: 10;
        }

        h1 { color: #d63384; }
        p { font-size: 1.2rem; color: #555; }
        .family { font-size: 40px; margin-top: 10px; }
    </style>
</head>
<body>

    <div class="container">
        <div class="couple-container" id="stage">
            <div id="boy" class="emoji">👦</div>
            <div id="big-heart">💖</div>
            <div id="girl" class="emoji">👧</div>
        </div>

        <div class="message" id="wish">
            <h1>Happy Anniversary!</h1>
            <p>To the most amazing couple. <br> May your love continue to grow every single day!</p>
            <div class="family">🤰 ✨ 👨‍👩‍👧</div>
            <p><strong>Wishing you a lifetime of happiness!</strong></p>
        </div>
    </div>

    <script>
        window.onload = () => {
            const boy = document.getElementById('boy');
            const girl = document.getElementById('girl');
            const heart = document.getElementById('big-heart');
            const wish = document.getElementById('wish');

            // 1. Move them to the middle
            setTimeout(() => {
                boy.style.left = "calc(50% - 60px)";
                girl.style.right = "calc(50% - 60px)";
            }, 500);

            // 2. Show big heart and start falling hearts
            setTimeout(() => {
                heart.style.display = "block";
                wish.style.opacity = "1";
                setInterval(createFallingHeart, 300);
            }, 3500);
        };

        function createFallingHeart() {
            const heart = document.createElement('div');
            heart.classList.add('falling-heart');
            heart.innerHTML = "❤️";
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration = Math.random() * 3 + 2 + "s";
            document.body.appendChild(heart);

            setTimeout(() => { heart.remove(); }, 5000);
        }
    </script>
</body>
</html>
