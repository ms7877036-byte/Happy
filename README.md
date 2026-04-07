
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>🎂 Birthday Surprise!</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: -apple-system, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
            overflow-x: hidden;
            min-height: 100vh;
            background-color: #000000;
        }

        /* ---------- Screen 1: Black offline screen ---------- */
        .chrome-offline {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: #000000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 100;
            transition: opacity 0.8s ease;
            padding: 20px;
        }

        .content {
            text-align: center;
            max-width: 500px;
            width: 100%;
            margin: 0 auto;
        }

        .dino-icon {
            font-size: 60px;
            margin-bottom: 20px;
            display: inline-block;
            cursor: pointer;
        }

        .tap-text {
            font-size: 18px;
            font-weight: 500;
            color: #cccccc;
            margin-bottom: 25px;
        }

        .try-box {
            background-color: #1a1a1a;
            border-radius: 12px;
            padding: 18px 22px;
            margin: 15px 0;
            text-align: left;
            border: 1px solid #333333;
        }

        .try-title {
            font-size: 16px;
            font-weight: 500;
            color: #cccccc;
            margin-bottom: 10px;
        }

        .try-list {
            list-style: none;
            padding-left: 0;
        }

        .try-list li {
            font-size: 14px;
            color: #999999;
            margin: 8px 0;
            padding-left: 20px;
            position: relative;
        }

        .try-list li::before {
            content: "•";
            position: absolute;
            left: 5px;
            color: #999999;
        }

        .error-code {
            font-family: 'Courier New', monospace;
            font-size: 12px;
            color: #666666;
            margin: 20px 0 15px;
        }

        .load-link {
            color: #1a73e8;
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
            display: inline-block;
            margin: 5px 0;
        }

        hr {
            width: 100%;
            max-width: 400px;
            margin: 20px auto;
            border: none;
            border-top: 1px solid #333333;
        }

        .bottom-text {
            font-size: 11px;
            color: #666666;
        }

        .bottom-text a {
            color: #1a73e8;
            text-decoration: none;
        }

        /* ---------- Screen 2: Birthday surprise ---------- */
        .birthday-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            min-height: 100%;
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 50%, #fad0c4 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 90;
            opacity: 0;
            visibility: hidden;
            transition: opacity 1s ease-in-out;
            overflow-y: auto;
            padding: 20px;
        }

        .birthday-card {
            text-align: center;
            background: rgba(255,255,240,0.95);
            backdrop-filter: blur(10px);
            border-radius: 40px;
            padding: 30px 20px;
            margin: 20px auto;
            max-width: 550px;
            width: 100%;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            animation: floatCard 3s ease-in-out infinite;
            border: 2px solid rgba(255,215,0,0.6);
        }

        @keyframes floatCard {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
            100% { transform: translateY(0px); }
        }

        .birthday-card h1 {
            font-size: 1.8rem;
            color: #c4450c;
            text-shadow: 2px 2px 0 #ffd966;
            margin-bottom: 10px;
        }

        .birthday-card h2 {
            font-size: 1.3rem;
            color: #b3413b;
            margin: 12px 0;
        }

        .animated-greeting {
            font-size: 1.2rem;
            background: #ffe5b4;
            display: inline-block;
            padding: 8px 16px;
            border-radius: 50px;
            margin: 10px 0;
            animation: shakeHappy 0.5s ease infinite alternate;
        }

        @keyframes shakeHappy {
            from { transform: rotate(0deg) scale(1); }
            to { transform: rotate(2deg) scale(1.02); }
        }

        .birthday-gif {
            width: 120px;
            height: 120px;
            margin: 15px auto;
            background: url('https://media4.giphy.com/media/3o6Zt481isNVuQI1l6/giphy.gif') center/cover no-repeat;
            border-radius: 50%;
            box-shadow: 0 0 0 4px gold, 0 8px 20px rgba(0,0,0,0.2);
            animation: spinGlow 2s infinite;
        }

        @keyframes spinGlow {
            0% { box-shadow: 0 0 0 4px gold, 0 0 0 0px rgba(255,215,0,0.3);}
            100% { box-shadow: 0 0 0 4px orange, 0 0 0 15px rgba(255,165,0,0);}
        }

        .faces {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin: 12px 0;
            font-size: 2rem;
        }

        .faces span {
            display: inline-block;
            animation: waveFace 0.8s infinite ease-in-out;
        }

        .faces span:nth-child(1) { animation-delay: 0s; }
        .faces span:nth-child(2) { animation-delay: 0.1s; }
        .faces span:nth-child(3) { animation-delay: 0.2s; }
        .faces span:nth-child(4) { animation-delay: 0.3s; }
        .faces span:nth-child(5) { animation-delay: 0.4s; }

        @keyframes waveFace {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
        }

        .message {
            font-size: 1rem;
            line-height: 1.5;
            background: #fff0d4;
            padding: 12px;
            border-radius: 30px;
            margin-top: 12px;
            font-weight: bold;
            color: #9b4b2e;
        }

        /* Special message section */
        .special-message {
            background: rgba(255,255,255,0.7);
            border-radius: 25px;
            padding: 18px;
            margin: 15px 0;
            text-align: left;
            font-size: 0.9rem;
            line-height: 1.6;
            color: #5a2d1a;
            border-left: 4px solid #ff6b6b;
        }

        .special-message p {
            margin: 8px 0;
        }

        .special-message .heart {
            color: #ff3366;
        }

        .card-footer {
            margin-top: 15px;
            font-size: 0.8rem;
        }

        /* Next button */
        .next-btn {
            background: linear-gradient(45deg, #ff6b6b, #feca57);
            border: none;
            color: white;
            font-size: 1.2rem;
            font-weight: bold;
            padding: 12px 25px;
            margin: 15px auto 5px;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.3s;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
            width: fit-content;
        }

        .next-btn:active {
            transform: scale(0.96);
        }

        /* ---------- Screen 3: Pydroid 3 (English) ---------- */
        .codes-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            min-height: 100%;
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            z-index: 110;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.8s ease;
            overflow-y: auto;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            padding: 20px;
        }

        .pydroid-container {
            text-align: center;
            max-width: 500px;
            width: 100%;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(15px);
            border-radius: 50px;
            padding: 40px 25px;
            border: 2px solid rgba(255,255,255,0.2);
            animation: fadeInUp 0.8s ease;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .pydroid-logo {
            font-size: 100px;
            margin-bottom: 20px;
            animation: bounce 1s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        .pydroid-title {
            font-size: 3rem;
            font-weight: bold;
            background: linear-gradient(45deg, #00ff88, #00b4ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 15px;
        }

        .pydroid-subtitle {
            font-size: 1.2rem;
            color: #cccccc;
            margin-bottom: 30px;
        }

        .pydroid-description {
            background: rgba(0,0,0,0.5);
            border-radius: 25px;
            padding: 20px;
            margin: 20px 0;
            text-align: left;
        }

        .pydroid-description p {
            color: #00ff88;
            font-family: monospace;
            font-size: 1rem;
            margin: 10px 0;
        }

        .pydroid-features {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: center;
            margin: 25px 0;
        }

        .feature {
            background: rgba(0,255,136,0.2);
            border: 1px solid #00ff88;
            border-radius: 30px;
            padding: 8px 18px;
            font-size: 0.9rem;
            color: #00ff88;
        }

        .download-btn {
            display: inline-block;
            background: linear-gradient(45deg, #00ff88, #00b4ff);
            border: none;
            color: #1a1a2e;
            font-size: 1.2rem;
            font-weight: bold;
            padding: 14px 30px;
            margin-top: 20px;
            border-radius: 50px;
            text-decoration: none;
            transition: transform 0.3s;
            box-shadow: 0 5px 20px rgba(0,255,136,0.3);
        }

        .download-btn:active {
            transform: scale(0.96);
        }

        .back-btn {
            background: #ff6b6b;
            border: none;
            color: white;
            font-size: 1rem;
            font-weight: bold;
            padding: 10px 25px;
            margin-top: 25px;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .back-btn:active {
            transform: scale(0.96);
        }

        @media (max-width: 550px) {
            .pydroid-title { font-size: 2rem; }
            .pydroid-logo { font-size: 70px; }
            .feature { font-size: 0.7rem; padding: 5px 12px; }
            .special-message { font-size: 0.8rem; padding: 15px; }
        }
    </style>
</head>
<body>

    <!-- Screen 1: Chrome Offline (Black) -->
    <div id="offlineScreen" class="chrome-offline">
        <div class="content">
            <div class="dino-icon" id="dinoTap">🦖</div>
            <div class="tap-text"><strong>Tap the dino to play</strong></div>
            <div class="try-box">
                <div class="try-title">Try:</div>
                <ul class="try-list">
                    <li>Turning off aeroplane mode</li>
                    <li>Turning on mobile data or Wi-Fi</li>
                    <li>Checking the signal in your area</li>
                </ul>
            </div>
            <div class="error-code">ERR_INTERNET_DISCONNECTED</div>
            <a href="#" class="load-link" id="fakeReload">LOAD PAGE LATER →</a>
            <hr>
            <div class="bottom-text">Chrome will let you know when this page is ready. <a href="#" id="cancelBtn">Cancel</a></div>
        </div>
    </div>

    <!-- Screen 2: Birthday Surprise -->
    <div id="birthdayScreen" class="birthday-screen">
        <div class="birthday-card">
            <div class="faces">
                <span>😍</span><span>🎉</span><span>🥳</span><span>🎂</span><span>😊</span>
            </div>
            <h1>🎈 HAPPY BIRTHDAY! 🎈</h1>
            <div class="animated-greeting">To my amazing friend!</div>
            <div class="birthday-gif"></div>
            <h2>🎂 May you live 100 years! 🎂</h2>
            <div class="message">
                ✨ Wishing you all the joy, success, and endless cake ✨<br>
                You deserve the world and more.<br>
                <strong>Happy Birthday, dear friend!</strong> 🎁🎊
            </div>
            
            <!-- Special message added here -->
            <div class="special-message">
                <p>🎂🎉 <strong>Happy Birthday</strong> 🎉🎂</p>
                <p>Wishing you a wonderful year, my sweet girl ❤️</p>
                <p>May you always light up the world like you do and stay as beautiful as ever 😍</p>
                <p>Alright, I'm waiting for the cake now 🥳😂</p>
                <p>Honestly, your words and your care make my day better 💕</p>
                <p>There's something about the way you talk… it makes me smile without even realizing it 😳❤️</p>
                <p>I hope this year is full of your amazing, beautiful smile 😍✨</p>
                <p>And that I'll always be the one who smiles the most because of you 😉</p>
                <p>And if you ever need anything, I'm always here and ready to help you anytime ❤️</p>
                <p>And one more thing… when you disappear, I can't help but worry a little and wonder if something's wrong… so please don't do that to me 🥺❤️</p>
            </div>
            
            <div class="card-footer">🕯️ Make a wish... Blow the candles! 🕯️</div>
            <button class="next-btn" id="nextBtn">🎁 Click Here 🎁</button>
        </div>
    </div>

    <!-- Screen 3: Pydroid 3 (English) -->
    <div id="codesScreen" class="codes-screen">
        <div class="pydroid-container">
            <div class="pydroid-logo">🐍</div>
            <div class="pydroid-title">Pydroid 3</div>
            <div class="pydroid-subtitle">Python IDE for Android</div>
            
            <div class="pydroid-description">
                <p>📱 The best app to write and run Python code on Android</p>
                <p>🐍 Supports Python libraries like requests, numpy, django</p>
                <p>🎨 Simple and easy interface</p>
                <p>⚡ Works offline after download</p>
            </div>
            
            <div class="pydroid-features">
                <span class="feature">🐍 Python 3.11</span>
                <span class="feature">📦 Pip Installer</span>
                <span class="feature">🎨 Code Editor</span>
                <span class="feature">📁 File Manager</span>
                <span class="feature">🖥️ Terminal</span>
            </div>
            
            <a href="https://play.google.com/store/apps/details?id=ru.iiec.pydroid3" class="download-btn" target="_blank">📥 Download from Google Play</a>
            
            <button class="back-btn" id="backBtn">🔙 Go Back</button>
        </div>
    </div>

    <script>
        // Prevent fake links
        document.getElementById('fakeReload')?.addEventListener('click', (e) => e.preventDefault());
        document.getElementById('cancelBtn')?.addEventListener('click', (e) => e.preventDefault());
        
        // Dino tap effect
        const dino = document.getElementById('dinoTap');
        if(dino) {
            dino.addEventListener('click', () => {
                dino.style.transform = 'scale(0.9)';
                setTimeout(() => { dino.style.transform = 'scale(1)'; }, 150);
            });
        }
        
        // Transition from screen 1 to 2 after 3 seconds
        window.addEventListener('DOMContentLoaded', () => {
            const offlineDiv = document.getElementById('offlineScreen');
            const birthdayDiv = document.getElementById('birthdayScreen');
            
            setTimeout(() => {
                offlineDiv.style.opacity = '0';
                setTimeout(() => {
                    offlineDiv.style.display = 'none';
                }, 800);
                birthdayDiv.style.visibility = 'visible';
                birthdayDiv.style.opacity = '1';
                launchConfetti();
            }, 3000);
        });
        
        // Next button - goes to Pydroid screen
        const nextBtn = document.getElementById('nextBtn');
        if(nextBtn) {
            nextBtn.addEventListener('click', () => {
                const birthdayDiv = document.getElementById('birthdayScreen');
                const codesDiv = document.getElementById('codesScreen');
                birthdayDiv.style.opacity = '0';
                setTimeout(() => {
                    birthdayDiv.style.visibility = 'hidden';
                    codesDiv.style.visibility = 'visible';
                    codesDiv.style.opacity = '1';
                }, 500);
            });
        }
        
        // Back button
        const backBtn = document.getElementById('backBtn');
        if(backBtn) {
            backBtn.addEventListener('click', () => {
                const codesDiv = document.getElementById('codesScreen');
                const birthdayDiv = document.getElementById('birthdayScreen');
                codesDiv.style.opacity = '0';
                setTimeout(() => {
                    codesDiv.style.visibility = 'hidden';
                    birthdayDiv.style.visibility = 'visible';
                    birthdayDiv.style.opacity = '1';
                }, 500);
            });
        }
        
        // Confetti effect
        function launchConfetti() {
            const colors = ['#ff4d4d', '#ffdf00', '#ff8c42', '#4caf50', '#2196f3', '#e91e63'];
            for (let i = 0; i < 120; i++) {
                const confetti = document.createElement('div');
                confetti.style.position = 'fixed';
                confetti.style.width = Math.random() * 8 + 4 + 'px';
                confetti.style.height = Math.random() * 8 + 4 + 'px';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.top = '-20px';
                confetti.style.left = Math.random() * 100 + '%';
                confetti.style.zIndex = '999';
                confetti.style.pointerEvents = 'none';
                confetti.style.borderRadius = '50%';
                document.body.appendChild(confetti);
                let yPos = -20;
                const speed = Math.random() * 4 + 3;
                function fall() {
                    yPos += speed;
                    confetti.style.top = yPos + 'px';
                    if (yPos < window.innerHeight + 50) {
                        requestAnimationFrame(fall);
                    } else {
                        confetti.remove();
                    }
                }
                fall();
            }
        }
    </script>
</body>
</html>
