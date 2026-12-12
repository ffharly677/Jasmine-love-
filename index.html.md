<div dir="rtl"># </div>  
<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>**إلى** **جاسمن** ❤️</title>  
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">  
    <style>  
        * {  
            box-sizing: border-box;  
            margin: 0;  
            padding: 0;  
        }  
  
        body {  
            font-family: 'Cairo', sans-serif;  
            min-height: 100vh;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            padding: 20px;  
            color: #4a1525;  
            overflow-x: hidden;  
            position: relative;  
            background: #120914;  
        }  
  
        /* **الخلفية** **بالصورة** **وحركة** **زووم** **خفيفة** */  
        .bg-layer {  
            position: fixed;  
            inset: 0;  
            background: linear-gradient(rgba(15, 8, 22, 0.58), rgba(25, 8, 28, 0.68)), url('bg.jpg') center/cover no-repeat;  
            z-index: -3;  
            animation: slowBgZoom 18s ease-in-out infinite alternate;  
        }  
  
        @keyframes slowBgZoom {  
            0% { transform: scale(1); }  
            100% { transform: scale(1.07); }  
        }  
  
        /* **طبقة** **حركة** 🏡❣️ **في** **الخلفية** */  
        .floating-layer {  
            position: fixed;  
            inset: 0;  
            pointer-events: none;  
            z-index: -2;  
            overflow: hidden;  
        }  
  
        .float-item {  
            position: absolute;  
            bottom: -60px;  
            font-size: 1.6rem;  
            opacity: 0.75;  
            filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.35));  
            animation: floatUp linear infinite;  
        }  
  
        @keyframes floatUp {  
            0% {  
                transform: translateY(0) translateX(0) rotate(0deg) scale(0.9);  
                opacity: 0;  
            }  
            15% {  
                opacity: 0.85;  
            }  
            50% {  
                transform: translateY(-52vh) translateX(18px) rotate(8deg) scale(1.05);  
            }  
            85% {  
                opacity: 0.8;  
            }  
            100% {  
                transform: translateY(-110vh) translateX(-16px) rotate(-8deg) scale(0.95);  
                opacity: 0;  
            }  
        }  
  
        /* **طبقة** **القلوب** **والأكشن** **التفاعلي** */  
        .burst-layer {  
            position: fixed;  
            inset: 0;  
            pointer-events: none;  
            z-index: 20;  
            overflow: hidden;  
        }  
  
        .burst-heart {  
            position: absolute;  
            font-size: 1.5rem;  
            animation: heartPop 1.2s ease-out forwards;  
        }  
  
        @keyframes heartPop {  
            0% {  
                transform: translate(-50%, -50%) scale(0.4);  
                opacity: 1;  
            }  
            100% {  
                transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.45) rotate(var(--rot));  
                opacity: 0;  
            }  
        }  
  
        /* **شاشة** **الباسورد** */  
        .lock-screen {  
            background: rgba(255, 248, 251, 0.92);  
            backdrop-filter: blur(12px);  
            max-width: 420px;  
            width: 100%;  
            border-radius: 26px;  
            padding: 34px 26px;  
            box-shadow: 0 20px 45px rgba(0, 0, 0, 0.45);  
            text-align: center;  
            border: 1px solid rgba(255, 143, 171, 0.55);  
            animation: cardEnter 0.5s ease;  
        }  
  
        .lock-icon {  
            font-size: 2.5rem;  
            margin-bottom: 10px;  
            animation: heartbeat 1.7s infinite;  
        }  
  
        .lock-screen h2 {  
            color: #c9184a;  
            font-size: 1.5rem;  
            margin-bottom: 8px;  
        }  
  
        .lock-screen p {  
            font-size: 0.98rem;  
            color: #592536;  
            margin-bottom: 20px;  
        }  
  
        .pass-input {  
            width: 100%;  
            padding: 13px 16px;  
            border-radius: 14px;  
            border: 2px solid #ff8fab;  
            background: #fff;  
            font-family: 'Cairo', sans-serif;  
            font-size: 1.1rem;  
            text-align: center;  
            color: #4a1525;  
            outline: none;  
            margin-bottom: 14px;  
            transition: border-color 0.2s ease, box-shadow 0.2s ease;  
        }  
  
        .pass-input:focus {  
            border-color: #c9184a;  
            box-shadow: 0 0 0 4px rgba(201, 24, 74, 0.15);  
        }  
  
        .unlock-btn {  
            width: 100%;  
            background: linear-gradient(45deg, #ff4d6d, #c9184a);  
            color: #fff;  
            border: none;  
            padding: 13px 22px;  
            border-radius: 50px;  
            font-family: 'Cairo', sans-serif;  
            font-size: 1.05rem;  
            font-weight: 700;  
            cursor: pointer;  
            box-shadow: 0 8px 22px rgba(201, 24, 74, 0.35);  
            transition: transform 0.2s ease;  
        }  
  
        .unlock-btn:hover {  
            transform: translateY(-2px);  
        }  
  
        .error-msg {  
            color: #b5173b;  
            font-size: 0.92rem;  
            font-weight: 700;  
            margin-top: 10px;  
            min-height: 22px;  
        }  
  
        .shake {  
            animation: shakeAnim 0.35s ease;  
        }  
  
        @keyframes shakeAnim {  
            0%, 100% { transform: translateX(0); }  
            25% { transform: translateX(-8px); }  
            75% { transform: translateX(8px); }  
        }  
  
        /* **بانر** **أكشن** **الحب** **بعد** **فتح** **القفل** */  
        .love-action-banner {  
            display: none;  
            background: linear-gradient(135deg, rgba(255, 77, 109, 0.94), rgba(201, 24, 74, 0.94));  
            color: #fff;  
            padding: 12px 18px;  
            border-radius: 18px;  
            margin-bottom: 18px;  
            font-weight: 700;  
            font-size: 1rem;  
            box-shadow: 0 10px 25px rgba(201, 24, 74, 0.35);  
            animation: popIn 0.45s ease;  
        }  
  
        /* **الكارت** **الرئيسي** **للرسالة** */  
        .card {  
            display: none;  
            background: rgba(255, 250, 252, 0.91);  
            backdrop-filter: blur(10px);  
            max-width: 560px;  
            width: 100%;  
            border-radius: 26px;  
            padding: 34px 26px;  
            box-shadow: 0 20px 45px rgba(0, 0, 0, 0.42);  
            text-align: center;  
            border: 1px solid rgba(255, 179, 193, 0.55);  
            animation: cardEnter 0.55s ease;  
        }  
  
        @keyframes cardEnter {  
            from { opacity: 0; transform: translateY(18px) scale(0.97); }  
            to { opacity: 1; transform: translateY(0) scale(1); }  
        }  
  
        .date-badge {  
            display: inline-block;  
            background: #ff4d6d;  
            color: white;  
            padding: 6px 18px;  
            border-radius: 50px;  
            font-size: 0.9rem;  
            font-weight: 700;  
            margin-bottom: 16px;  
            letter-spacing: 1px;  
        }  
  
        h1 {  
            color: #c9184a;  
            font-size: 1.7rem;  
            margin-bottom: 14px;  
        }  
  
        .actions-row {  
            display: flex;  
            flex-wrap: wrap;  
            justify-content: center;  
            gap: 10px;  
            margin-bottom: 22px;  
        }  
  
        .music-btn, .love-btn {  
            background: #ffe5ec;  
            color: #c9184a;  
            border: 1.5px solid #ff758f;  
            padding: 9px 18px;  
            font-size: 0.92rem;  
            font-family: 'Cairo', sans-serif;  
            font-weight: 700;  
            border-radius: 50px;  
            cursor: pointer;  
            transition: all 0.2s ease;  
        }  
  
        .music-btn:hover, .love-btn:hover {  
            background: #ffccd5;  
            transform: translateY(-1px);  
        }  
  
        .message {  
            font-size: 1.08rem;  
            line-height: 1.9;  
            color: #3d1c26;  
            text-align: right;  
            margin-bottom: 25px;  
            white-space: pre-line;  
        }  
  
        .twist-btn {  
            background: linear-gradient(45deg, #ff4d6d, #c9184a);  
            color: white;  
            border: none;  
            padding: 14px 28px;  
            font-size: 1.05rem;  
            font-family: 'Cairo', sans-serif;  
            font-weight: 700;  
            border-radius: 50px;  
            cursor: pointer;  
            box-shadow: 0 8px 20px rgba(201, 24, 74, 0.35);  
            transition: transform 0.2s ease, box-shadow 0.2s ease;  
        }  
  
        .twist-btn:hover {  
            transform: translateY(-2px);  
            box-shadow: 0 10px 25px rgba(201, 24, 74, 0.45);  
        }  
  
        .twist-box {  
            display: none;  
            margin-top: 22px;  
            padding: 18px;  
            background: #fff0f3;  
            border: 2px dashed #ff4d6d;  
            border-radius: 16px;  
            font-size: 1.25rem;  
            font-weight: 700;  
            color: #c9184a;  
            animation: popIn 0.4s ease forwards;  
        }  
  
        @keyframes heartbeat {  
            0%, 100% { transform: scale(1); }  
            50% { transform: scale(1.14); }  
        }  
  
        @keyframes popIn {  
            0% { opacity: 0; transform: scale(0.85); }  
            100% { opacity: 1; transform: scale(1); }  
        }  
    </style>  
</head>  
<body>  
  
    <div class="bg-layer"></div>  
    <div class="floating-layer" id="floatingLayer"></div>  
    <div class="burst-layer" id="burstLayer"></div>  
  
    <!-- **شاشة** **الباسورد** -->  
    <div class="lock-screen" id="lockScreen">  
        <div class="lock-icon">🏡❣️</div>  
        <h2>**صفحة** **خاصة** **لجاسمن**</h2>  
        <p>**اكتبي** **الباسورد** **عشان** **تفتحي** **المفاجأة** 💌</p>  
        <input type="password" class="pass-input" id="passInput" placeholder="**اكتبي** **الباسورد** **هنا**..." autocomplete="off">  
        <button class="unlock-btn" onclick="checkPassword()">**افتحي** **القلب** 🔓</button>  
        <div class="error-msg" id="errorMsg"></div>  
    </div>  
  
    <!-- **الكارت** **الرئيسي** -->  
    <div class="card" id="mainCard">  
        <div class="love-action-banner" id="loveBanner">  
            💘 **تم** **تفعيل** **وضع** **الحب** **بنجاح**.. 🏡❣️ **إحنا** **أحلى** **حكاية** 💘  
        </div>  
  
        <div class="date-badge">12 / 12 ✨</div>  
        <h1>**إلى** **روح** **قلبي،** **جاسمن** ❤️</h1>  
  
        <div class="actions-row">  
            <button class="music-btn" id="musicBtn" onclick="toggleMusic()">🎵 **شغّلي** **الأغنية**</button>  
            <button class="love-btn" onclick="triggerLoveAction(event)">💖 **أكشن** **حب**</button>  
        </div>  
  
        <audio id="bgMusic" loop preload="auto">  
            <source src="song.mp3" type="audio/mpeg">  
        </audio>  
          
        <div class="message">  
            **كل** **سنة** **وإنتي** **أجمل** **حاجة** **في** **حياتي** **يا** **روح** **قلبي،** **مش** **عارف** **أوصفلك** **إنتي** **غالية** **عندي** **قد** **إيه،** **بس** **بجد** **وجودك** **في** **حياتي** **أحلى** **حاجة** **حصلتلي**.  
  
            **أنا** **محظوظ** **والله** **إنك** **معايا** **يا** **روحي،** **وكل** **اللي** **أنا** **عايزه** **إننا** **نفضل** **مع** **بعض** **ونحتفل** **بكل** 12/12 **و** 11/11 **وإحنا** **سوا**.  
  
            **عايزك** **تعرفي** **إني** **مش** **عايزك** **تكوني** **مجرد** **ذكرى** **حلوة** **في** **حياتي؛** **أنا** **عايزك** **تكوني** **جزء** **من** **كل** **أيامي** **الجاية،** **في** **الحلو** **والوحش،** **في** **الضحك** **والزعل**—**بس** **مش** **هيحصل** **زعل** **ما** **بينا** **كده** **كده**.  
  
            **وفي** **كل** **لحظة** **هفضل** **أختارك** **كل** **يوم** **وكأني** **بختارك** **لأول** **مرة**. **بحبك** **يا** **روح** **قلبي،** **ويارب** **أفضل** **دايمًا** **سبب** **في** **ضحكتك** **وفرحتك**...  
        </div>  
  
        <button class="twist-btn" id="revealBtn" onclick="showTwist(event)">**اضغطي** **هنا** **لآخر** **مفاجأة** 🎁</button>  
  
        <div class="twist-box" id="twistBox">  
            **و** **بس** **كده** **إنتي** **طالق** 👫🏻😝😝😝😝😝😝😝😝😝😝😝  
        </div>  
    </div>  
  
    <script>  
        const CORRECT_PASS = "b7bk";  
  
        const floatingLayer = document.getElementById('floatingLayer');  
        const burstLayer = document.getElementById('burstLayer');  
        const audio = document.getElementById('bgMusic');  
        const musicBtn = document.getElementById('musicBtn');  
  
        // **توليد** **حركة** 🏡 **و** ❣️ **في** **الخلفية** **باستمرار**  
        const floatSymbols = ['🏡', '❣️', '🏡', '❣️', '❤️'];  
        function createFloatingItem() {  
            const el = document.createElement('div');  
            el.className = 'float-item';  
            el.textContent = floatSymbols[Math.floor(Math.random() * floatSymbols.length)];  
            el.style.left = Math.random() * 94 + '%';  
            const duration = 7 + Math.random() * 6;  
            el.style.animationDuration = duration + 's';  
            el.style.fontSize = (1.3 + Math.random() * 1.1) + 'rem';  
            floatingLayer.appendChild(el);  
  
            setTimeout(() => {  
                el.remove();  
            }, duration * 1000);  
        }  
  
        for (let i = 0; i < 8; i++) {  
            setTimeout(createFloatingItem, i * 650);  
        }  
        setInterval(createFloatingItem, 1100);  
  
        // **أكشن** **قلوب** **وحب** **عند** **الضغط**  
        function spawnHeartsBurst(x, y, count = 18) {  
            const icons = ['❣️', '💖', '❤️', '💘', '✨', '🏡'];  
            for (let i = 0; i < count; i++) {  
                const heart = document.createElement('div');  
                heart.className = 'burst-heart';  
                heart.textContent = icons[Math.floor(Math.random() * icons.length)];  
                heart.style.left = x + 'px';  
                heart.style.top = y + 'px';  
                const angle = (Math.PI * 2 * i) / count + (Math.random() * 0.4);  
                const dist = 70 + Math.random() * 130;  
                heart.style.setProperty('--dx', Math.cos(angle) * dist + 'px');  
                heart.style.setProperty('--dy', Math.sin(angle) * dist + 'px');  
                heart.style.setProperty('--rot', (Math.random() * 60 - 30) + 'deg');  
                burstLayer.appendChild(heart);  
  
                setTimeout(() => heart.remove(), 1250);  
            }  
        }  
  
        function triggerLoveAction(e) {  
            const x = e && e.clientX ? e.clientX : window.innerWidth / 2;  
            const y = e && e.clientY ? e.clientY : window.innerHeight / 2;  
            spawnHeartsBurst(x, y, 22);  
        }  
  
        // **التحقق** **من** **الباسورد**  
        function checkPassword() {  
            const input = document.getElementById('passInput');  
            const errorMsg = document.getElementById('errorMsg');  
            const lockScreen = document.getElementById('lockScreen');  
            const mainCard = document.getElementById('mainCard');  
            const loveBanner = document.getElementById('loveBanner');  
  
            if (input.value.trim() === CORRECT_PASS) {  
                errorMsg.textContent = '';  
                lockScreen.style.display = 'none';  
                mainCard.style.display = 'block';  
                loveBanner.style.display = 'block';  
                spawnHeartsBurst(window.innerWidth / 2, window.innerHeight / 2, 28);  
            } else {  
                errorMsg.textContent = '**الباسورد** **غلط** **يا** **قمر**.. **جربي** **تاني** 😘';  
                input.classList.remove('shake');  
                void input.offsetWidth;  
                input.classList.add('shake');  
            }  
        }  
  
        document.getElementById('passInput').addEventListener('keydown', function(e) {  
            if (e.key === 'Enter') {  
                checkPassword();  
            }  
        });  
  
        function toggleMusic() {  
            if (audio.paused) {  
                audio.play();  
                musicBtn.textContent = '⏸️ **إيقاف** **الأغنية**';  
            } else {  
                audio.pause();  
                musicBtn.textContent = '🎵 **شغّلي** **الأغنية**';  
            }  
        }  
  
        function showTwist(e) {  
            document.getElementById('twistBox').style.display = 'block';  
            document.getElementById('revealBtn').style.display = 'none';  
            triggerLoveAction(e);  
        }  
    </script>  
  
</body>  
</html>  
