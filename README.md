<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Valentine’s Day 💖</title>

<style>
body {
  margin: 0;
  padding: 0;
  font-family: sans-serif;
  background: linear-gradient(135deg, #ffdde1, #ee9ca7);
  text-align: center;
  color: white;
  overflow-x: hidden;
}

/* Floating Emojis */
.emoji {
  position: fixed;
  font-size: 20px;
  animation: float 8s linear infinite;
  opacity: 0.7;
}

@keyframes float {
  from { transform: translateY(100vh); }
  to { transform: translateY(-10vh); }
}

.container {
  padding: 40px 20px;
}

button {
  margin-top: 15px;
  padding: 10px 20px;
  border: none;
  border-radius: 25px;
  background: white;
  color: #ee9ca7;
  font-weight: bold;
}

.hidden {
  display: none;
}
</style>
</head>

<body>

<!-- 🎵 Local Music File -->
<audio id="bgMusic" loop>
  <source src="music.mp3" type="audio/mp3">
</audio>

<script>
for (let i = 0; i < 20; i++) {
  let emoji = document.createElement("div");
  emoji.className = "emoji";
  emoji.innerHTML = Math.random() > 0.5 ? "😺" : "🎀";
  emoji.style.left = Math.random() * 100 + "vw";
  emoji.style.animationDuration = (5 + Math.random() * 5) + "s";
  document.body.appendChild(emoji);
}
</script>

<div class="container">

<h1>Happy Valentine’s Day 💖</h1>

<p>
I just wanted to make you feel a little extra special today.
</p>

<button onclick="toggleMusic()" id="musicBtn">Play Music 🎵</button>
<br>

<button onclick="showMore()">Read More 💌</button>

<div id="moreText" class="hidden">

<p>
I admire you for the way you are —  
your simplicity, your vibe, your smile… everything feels calm and genuine.
</p>

<p>
I like you.  
In a soft way.  
In a respectful way.  
In a way that just quietly hopes you keep smiling.
</p>

<p>
Whatever your heart chooses — I respect it 🤍
</p>

</div>

</div>

<script>
function showMore() {
  document.getElementById("moreText").classList.remove("hidden");
}

function toggleMusic() {
  const music = document.getElementById("bgMusic");
  const btn = document.getElementById("musicBtn");

  if (music.paused) {
    music.play();
    btn.innerText = "Pause Music ⏸";
  } else {
    music.pause();
    btn.innerText = "Play Music 🎵";
  }
}
</script>

</body>
</html># For-you
