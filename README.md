# index.html<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Favorite Person ❤️</title>
    <style>
        :root {
            --primary-pink: #ff4d6d;
            --soft-pink: #ffeef2;
            --text-color: #d63384;
        }

        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            background-color: var(--soft-pink);
            font-family: 'Segoe UI', sans-serif;
            text-align: center;
            overflow: hidden;
        }

        /* The Main Question Section */
        #main-card {
            transition: all 0.5s ease;
        }

        #valentine-gif {
            width: 250px;
            height: 250px;
            border-radius: 20px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            margin-bottom: 20px;
        }

        h1 {
            color: var(--text-color);
            font-size: 2rem;
            margin-bottom: 20px;
            padding: 0 10px;
        }

        .btn-group {
            position: relative;
            height: 100px;
            width: 100%;
        }

        button {
            padding: 15px 35px;
            font-size: 1.2rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        #yes-btn {
            background-color: var(--primary-pink);
            color: white;
            transition: transform 0.2s;
        }

        #no-btn {
            background-color: #ffffff;
            color: #6c757d;
            position: absolute;
            z-index: 10;
        }

        /* The "Date Details" Card (Hidden initially) */
        #details-card {
            display: none;
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            max-width: 80%;
            animation: fadeIn 1s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .heart { color: var(--primary-pink); }
    </style>
</head>
<body>

    <div id="main-card">
        <img id="valentine-gif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHp1eHptZ3RscXJ1Z3RscXJ1Z3RscXJ1Z3RscXJ1Z3RscXJ1JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1n/c76IJLufpNUMo/giphy.gif" alt="Puppy eyes">
        <h1 id="question">Hey [Her Name]! <br> Will you be my Valentine?</h1>

        <div class="btn-group">
            <button id="yes-btn">YES! ❤️</button>
            <button id="no-btn">No</button>
        </div>
    </div>

    <div id="details-card">
        <h1 class="heart">YAY! ❤️</h1>
        <p>I already have the perfect evening planned:</p>
        <ul style="list-style: none; padding: 0; line-height: 2;">
            <li>📍 <strong>Where:</strong> [Insert Restaurant/Location]</li>
            <li>⏰ <strong>When:</strong> Feb 14th @ [Time]</li>
            <li>👗 <strong>Vibe:</strong> [Casual/Fancy/Surprise]</li>
        </ul>
        <p><i>Check your calendar, it's a date!</i></p>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <script>
        const noBtn = document.getElementById('no-btn');
        const yesBtn = document.getElementById('yes-btn');
        const mainCard = document.getElementById('main-card');
        const detailsCard = document.getElementById('details-card');
        const gif = document.getElementById('valentine-gif');

        // Teleporting "No" Button
        const moveButton = () => {
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            noBtn.style.left = `${x}px`;
            noBtn.style.top = `${y}px`;
        };

        noBtn.addEventListener('mouseover', moveButton);
        noBtn.addEventListener('touchstart', (e) => { e.preventDefault(); moveButton(); });

        // Success Action
        yesBtn.addEventListener('click', () => {
            // Change GIF and hide UI
            mainCard.style.display = 'none';
            detailsCard.style.display = 'block';

            // Confetti
            confetti({
                particleCount: 200,
                spread: 100,
                origin: { y: 0.6 },
                colors: ['#ff4d6d', '#ff758f', '#c9184a']
            });
        });
    </script>
</body>
</html>
