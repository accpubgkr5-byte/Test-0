# Test-0
ppotr
<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Sayang! ❤️</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            background: linear-gradient(135deg, #ffe6e6, #ffb3b3);
            font-family: 'Poppins', sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }
        /* Kelalang Utama */
        .container {
            width: 90%;
            max-width: 400px;
            background: white;
            padding: 30px;
            border-radius: 25px;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            text-align: center;
            position: relative;
            z-index: 10;
        }
        /* Sistem Slide */
        .slide {
            display: none;
            animation: fadeIn 0.5s ease-in-out;
        }
        .slide.active {
            display: block;
        }
        /* Animasi */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Elemen Kreatif */
        h1 { color: #ff4d4d; font-size: 26px; margin-bottom: 15px; }
        p { color: #555; font-size: 16px; line-height: 1.6; margin-bottom: 20px; }
        .icon { font-size: 50px; margin-bottom: 15px; animation: bounce 2s infinite; }
        
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        /* Butang Navigasi */
        .btn {
            background: #ff4d4d;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 16px;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(255, 77, 77, 0.3);
        }
        .btn:hover { background: #e63939; transform: scale(1.05); }

        /* Butang Prank Pecah Dua */
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 15px;
        }
        .btn-no { background: #95a5a6; box-shadow: none; }
        .btn-no:hover { background: #7f8c8d; }

        /* Audio Player Tersorot */
        #music-control {
            margin-top: 15px;
            font-size: 12px;
            color: #888;
            cursor: pointer;
            text-decoration: underline;
        }

        /* Efek Belon & Hati Hujan */
        .floating-element {
            position: absolute;
            bottom: -50px;
            font-size: 24px;
            animation: floatUp 4s linear forwards;
            z-index: 1;
            pointer-events: none;
        }
        @keyframes floatUp {
            to {
                transform: translateY(-110vh) rotate(360deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <!-- Lagu Linkin Park - In The End telah dimasukkan di bawah -->
    <audio id="bg-music" loop>
        <source src="https://audio.com/fidel-carbajal/audio/in-the-end-official-hd-music-video-linkin-park-1.mp3" type="audio/mpeg">
    </audio>

    <div class="container">
        
        <!-- SLIDE 1: Mula & Play Musik -->
        <div class="slide active" id="slide1">
            <div class="icon">🎁</div>
            <h1>Eh, Ada Sesuatu Untuk Awak!</h1>
            <p>Saya ada buat benda ni khas sempena hari istimewa awak. Sila pakai earphone dan tekan butang di bawah. ❤️</p>
            <button class="btn" onclick="startSurprise()">Buka Kejutan ✨</button>
        </div>

        <!-- SLIDE 2: Ucapan 1 -->
        <div class="slide" id="slide2">
            <div class="icon">🎂</div>
            <h1>Selamat Hari Lahir!</h1>
            <p>Selamat ulang tahun kelahiran! Semoga awak sentiasa dipelihara, dimurahkan rezeki, dan terus menjadi orang yang ceria setiap hari.</p>
            <button class="btn" onclick="nextSlide(3)">Seterusnya ➡️</button>
        </div>

        <!-- SLIDE 3: Penghargaan/Sebab Sayang -->
        <div class="slide" id="slide3">
            <div class="icon">✨</div>
            <h1>Terima Kasih...</h1>
            <p>Sebab sudi bertahan dengan perangai saya, sentiasa ada waktu susah senang, dan jadi sistem sokongan terbaik saya selama ni.</p>
            <button class="btn" onclick="nextSlide(4)">Ada Lagi... ➡️</button>
        </div>

        <!-- SLIDE 4: Interaktif / Prank Soalan -->
        <div class="slide" id="slide4">
            <div class="icon">🤭</div>
            <h1>Satu Soalan Serius...</h1>
            <p>Awak sayang saya tak? Jawab jujur tahu!</p>
            <div class="btn-group">
                <button class="btn" onclick="lettuceSayang()">Mestilah Sayang! ❤️</button>
                <button class="btn btn-no" id="btn-tak" onmouseover="lari(this)" onclick="lari(this)">Tak 😜</button>
            </div>
        </div>

        <!-- SLIDE 5: Penutup -->
        <div class="slide" id="slide5">
            <div class="icon">💖</div>
            <h1>Yayii! I Love You!</h1>
            <p>Tahu dah awak sayang saya! Semoga hubungan kita kekal lama. Selamat menyambut hari kelahiran, sayang awak selamanya! 🧸🎈</p>
            <div id="music-control" onclick="toggleMusic()">Mute/Unmute Lagu 🎵</div>
        </div>

    </div>

    <script>
        let music = document.getElementById('bg-music');

        function startSurprise() {
            // Mainkan muzik sebaik sahaja interaksi pertama bermula
            music.play().catch(error => console.log("Muzik memerlukan interaksi pengguna dahulu."));
            // Mula hujan belon/hati
            setInterval(createHeart, 300);
            setInterval(createBalloon, 500);
            nextSlide(2);
        }

        function nextSlide(slideNumber) {
            document.querySelectorAll('.slide').forEach(slide => {
                slide.classList.remove('active');
            });
            document.getElementById('slide' + slideNumber).classList.add('active');
        }

        // Fungsi butang 'Tak' yang akan lari bila digerakkan tetikus/ditekan
        function lari(button) {
            let x = Math.random() * (window.innerWidth - button.clientWidth - 50);
            let y = Math.random() * (window.innerHeight - button.clientHeight - 50);
            
            button.style.position = 'absolute';
            button.style.left = x + 'px';
            button.style.top = y + 'px';
        }

        function lettuceSayang() {
            nextSlide(5);
        }

        function toggleMusic() {
            if (music.paused) {
                music.play();
            } else {
                music.pause();
            }
        }

        // Efek Kreatif: Hujan Elemen
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('floating-element');
            heart.innerText = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 2 + 3 + 's';
            document.body.appendChild(heart);
            setTimeout(() => { heart.remove(); }, 5000);
        }

        function createBalloon() {
            const balloons = ['🎈', '✨', '🌸', '🎂'];
            const balloon = document.createElement('div');
            balloon.classList.add('floating-element');
            balloon.innerText = balloons[Math.floor(Math.random() * balloons.length)];
            balloon.style.left = Math.random() * 100 + 'vw';
            balloon.style.fontSize = Math.random() * 20 + 20 + 'px';
            balloon.style.animationDuration = Math.random() * 3 + 4 + 's';
            document.body.appendChild(balloon);
            setTimeout(() => { balloon.remove(); }, 6000);
        }
    </script>
</body>
</html>
