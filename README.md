<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>💕 Veux-tu être ma Valentine ? 💕</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .container {
            text-align: center;
            background: white;
            padding: 60px 40px;
            border-radius: 30px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 500px;
            position: relative;
        }

        h1 {
            color: #e74c3c;
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }

        .emoji {
            font-size: 5em;
            margin: 20px 0;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        .question {
            font-size: 1.5em;
            color: #34495e;
            margin: 30px 0;
            font-weight: bold;
        }

        .buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            align-items: center;
            margin-top: 40px;
            flex-wrap: wrap;
        }

        .btn {
            padding: 15px 30px;
            font-size: 1.2em;
            font-weight: bold;
            border: none;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .btn-yes {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
        }

        .btn-yes:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(245, 87, 108, 0.4);
        }

        .btn-no {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
        }

        .btn-no:hover {
            transform: scale(1.05);
        }

        .hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
        }

        .heart {
            position: absolute;
            font-size: 2em;
            animation: float 4s linear;
            opacity: 0;
        }

        @keyframes float {
            0% {
                opacity: 1;
                transform: translateY(0) rotate(0deg);
            }
            100% {
                opacity: 0;
                transform: translateY(-100vh) rotate(360deg);
            }
        }

        .celebration {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }

        .celebration-content {
            background: white;
            padding: 50px;
            border-radius: 30px;
            text-align: center;
            animation: popup 0.5s ease;
        }

        @keyframes popup {
            0% { transform: scale(0); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        .celebration h2 {
            color: #e74c3c;
            font-size: 3em;
            margin-bottom: 20px;
        }

        .celebration .emoji-big {
            font-size: 6em;
            animation: spin 2s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <div class="hearts" id="hearts"></div>
    
    <div class="container">
        <h1>💕 Saint-Valentin 💕</h1>
        <div class="emoji">😍</div>
        <p class="question">Veux-tu être ma Valentine ?</p>
        
        <div class="buttons">
            <button class="btn btn-yes" id="yesBtn">Oui ! 💖</button>
            <button class="btn btn-no" id="noBtn">Non</button>
        </div>
    </div>

    <div class="celebration" id="celebration">
        <div class="celebration-content">
            <h2>Yayyy ! 🎉</h2>
            <div class="emoji-big">❤️</div>
            <p style="font-size: 1.5em; color: #34495e; margin-top: 20px;">
                Je savais que tu dirais oui ! 💕
            </p>
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const celebration = document.getElementById('celebration');
        const hearts = document.getElementById('hearts');
        
        let clickCount = 0;
        let currentSize = 1.2;

        // Fonction pour créer des cœurs qui tombent
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + '%';
            heart.style.animationDuration = (Math.random() * 2 + 3) + 's';
            hearts.appendChild(heart);
            
            setTimeout(() => {
                heart.remove();
            }, 5000);
        }

        // Bouton "Non" - fait grandir le "Oui"
        noBtn.addEventListener('click', function() {
            clickCount++;
            currentSize += 0.3;
            
            yesBtn.style.fontSize = currentSize + 'em';
            yesBtn.style.padding = (15 * (currentSize / 1.2)) + 'px ' + (30 * (currentSize / 1.2)) + 'px';
            
            // Messages amusants selon le nombre de clics
            const messages = [
                "Tu es sûr(e) ? 🥺",
                "Regarde comme le OUI est plus gros maintenant ! 😊",
                "Allez, dis oui ! 💕",
                "Le bouton OUI t'appelle ! 😍",
                "Encore un clic et le OUI sera ÉNORME ! 😄"
            ];
            
            if (clickCount <= messages.length) {
                const question = document.querySelector('.question');
                question.textContent = messages[clickCount - 1];
            }
            
            // Animation du bouton Non
            noBtn.style.transform = 'scale(0.9)';
            setTimeout(() => {
                noBtn.style.transform = 'scale(1)';
            }, 100);
        });

        // Bouton "Oui" - Célébration !
        yesBtn.addEventListener('click', function() {
            celebration.style.display = 'flex';
            
            // Créer beaucoup de cœurs
            for (let i = 0; i < 30; i++) {
                setTimeout(() => {
                    createHeart();
                }, i * 100);
            }
        });

        // Fermer la célébration en cliquant dessus
        celebration.addEventListener('click', function() {
            celebration.style.display = 'none';
        });
    </script>
</body>
</html>
