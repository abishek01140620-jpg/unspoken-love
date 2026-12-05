<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UNSPOKEN LOVE</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #050505;
    color: white;
    font-family: Georgia, serif;
    overflow-x: hidden;
}

header {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px;
    background: rgba(0,0,0,0.85);
    text-align: center;
    z-index: 10;
    border-bottom: 1px solid #500000;
}

header h2 {
    color: #ff1717;
    letter-spacing: 5px;
}

nav {
    margin-top: 12px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-size: 13px;
}

nav a:hover {
    color: red;
}

.hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 100px 20px;
    background:
    radial-gradient(circle, #350000 0%, #100000 35%, #000 75%);
}

.hero h1 {
    font-size: clamp(38px, 9vw, 85px);
    color: #ff1515;
    text-shadow: 0 0 25px red;
    letter-spacing: 8px;
    animation: glow 2s infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 10px red; }
    to { text-shadow: 0 0 35px red, 0 0 60px darkred; }
}

.hero p {
    margin-top: 25px;
    color: #ccc;
    font-size: 18px;
    font-style: italic;
}

button {
    background: #a00000;
    color: white;
    border: 1px solid red;
    padding: 12px 25px;
    margin: 20px 5px;
    cursor: pointer;
    border-radius: 25px;
}

button:hover {
    background: red;
    box-shadow: 0 0 20px red;
}

section {
    padding: 100px 20px;
    text-align: center;
    min-height: 60vh;
}

h2 {
    color: #ff2424;
    font-size: 32px;
    margin-bottom: 35px;
}

.quote {
    max-width: 650px;
    margin: 20px auto;
    padding: 25px;
    background: #120707;
    border: 1px solid #500000;
    border-radius: 12px;
    color: #ddd;
    font-size: 19px;
    line-height: 1.7;
}

.heart {
    font-size: 75px;
    animation: heartbeat 1.2s infinite;
}

@keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

.petals {
    position: fixed;
    top: -30px;
    z-index: 20;
    pointer-events: none;
    color: #ff1717;
    animation: fall linear forwards;
    text-shadow: 0 0 8px red;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(720deg);
        opacity: 0;
    }
}

.letter-box {
    max-width: 450px;
    margin: auto;
    padding: 30px;
    background: #170707;
    border: 1px solid red;
    border-radius: 15px;
}

input {
    width: 100%;
    padding: 13px;
    background: black;
    color: white;
    border: 1px solid red;
    border-radius: 8px;
    margin: 10px 0;
}

#secret {
    display: none;
    color: #ff7777;
    margin-top: 20px;
    line-height: 1.8;
}

footer {
    padding: 30px;
    text-align: center;
    color: #777;
    border-top: 1px solid #500000;
}

#music {
    position: fixed;
    bottom: 20px;
    right: 15px;
    z-index: 30;
}

@media(max-width:600px) {
    nav a {
        margin: 5px;
        font-size: 11px;
    }
    .hero p {
        font-size: 15px;
    }
}
</style>
</head>

<body>

<header>
    <h2>UNSPOKEN LOVE</h2>
    <nav>
        <a href="#home">HOME</a>
        <a href="#feelings">FEELINGS</a>
        <a href="#quotes">QUOTES</a>
        <a href="#memories">MEMORIES</a>
        <a href="#letter">LETTER</a>
    </nav>
</header>

<div class="hero" id="home">
    <div class="heart">💔</div>
    <h1>UNSPOKEN LOVE</h1>
    <p>Some feelings are too deep for words.</p>
    <button onclick="document.getElementById('quotes').scrollIntoView()">
        Explore My Feelings
    </button>
</div>

<section id="feelings">
    <h2>Unspoken Feelings</h2>
    <div class="quote">
        "I loved you silently, because even my heart knew
        you were never mine."
    </div>
    <div class="quote">
        "You were my favourite dream, but reality never
        gave me a chance."
    </div>
</section>

<section id="quotes">
    <h2>Broken Heart Quotes</h2>
    <div class="quote">
        "I was writing our future while you were
        deleting my existence."
    </div>
    <div class="quote">
        "Your name was my favourite chapter,
        but I was never a page in your story."
    </div>
    <div class="quote">
        "My feelings were real, even when
        your promises were imaginary."
    </div>
    <div class="quote">
        "I never lost you. I only lost the hope
        that you would ever be mine."
    </div>
</section>

<section id="memories">
    <h2>Broken Memories</h2>
    <div class="heart">🥀</div>
    <p style="color:#aaa; line-height:2;">
        Some memories never fade.<br>
        Some words remain unspoken.<br>
        Some love stories never begin.
    </p>
</section>

<section id="letter">
    <h2>Secret Letter 💌</h2>

    <div class="letter-box">
        <p>Enter your password to unlock the letter.</p>

        <input type="password" id="password"
        placeholder="Enter Password">

        <button onclick="unlock()">UNLOCK LETTER</button>

        <div id="secret">
            <h3>My Unspoken Words ❤️</h3>
            <p>
            I don't know whether you will ever understand
            my feelings. But somewhere in my heart,
            a part of me will always remember you.
            </p>
        </div>
    </div>
</section>

<footer>
    <p>© 2026 UNSPOKEN LOVE | Made with 🖤</p>
    <p>Some stories are felt, not told.</p>
</footer>

<button id="music" onclick="toggleMusic()">🎵 MUSIC ON</button>

<audio id="bgMusic" loop>
    <source src="sad-music.mp3" type="audio/mpeg">
</audio>

<script>

// Rose Petals Animation
function createPetal() {
    const petal = document.createElement("div");
    petal.className = "petals";
    petal.innerHTML = "🌹";

    petal.style.left = Math.random() * 100 + "vw";
    petal.style.fontSize = (12 + Math.random() * 20) + "px";
    petal.style.animationDuration = (5 + Math.random() * 7) + "s";

    document.body.appendChild(petal);

    setTimeout(() => petal.remove(), 12000);
}

setInterval(createPetal, 600);

// Music Control
const music = document.getElementById("bgMusic");
let playing = false;

function toggleMusic() {
    if (!playing) {
        music.play().then(() => {
            playing = true;
            document.getElementById("music").innerHTML = "🔇 MUSIC OFF";
        }).catch(() => {
            alert("Please add sad-music.mp3 in the website folder.");
        });
    } else {
        music.pause();
        playing = false;
        document.getElementById("music").innerHTML = "🎵 MUSIC ON";
    }
}

// Secret Letter
function unlock() {
    const pass = document.getElementById("password").value;

    if (pass === "love123") {
        document.getElementById("secret").style.display = "block";
    } else {
        alert("Wrong Password 💔");
    }
}

</script>

</body>
</html>
/* Cinematic Red Smoke */
.smoke-layer {
    position: fixed;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
    z-index: 1;
}

.smoke {
    position: absolute;
    width: 280px;
    height: 280px;
    border-radius: 50%;
    background: radial-gradient(
        circle,
        rgba(180,0,20,0.22),
        rgba(100,0,10,0.10),
        transparent 70%
    );
    filter: blur(35px);
    animation: smokeMove 12s infinite alternate ease-in-out;
}

@keyframes smokeMove {
    0% {
        transform: translate(-100px, 100px) scale(0.8);
    }
    100% {
        transform: translate(100px, -150px) scale(1.8);
    }
}

main, footer {
    position: relative;
    z-index: 2;
}
