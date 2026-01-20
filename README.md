# quiz-biblico-baly
Jogo valentes do baly 
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Quiz Bíblico Baly</title>

<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">

<link rel="manifest" href="manifest.json">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #000;
  color: #d4af37;
  overflow: hidden;
}

.screen {
  position: fixed;
  inset: 0;
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: #000;
  animation: fade 0.4s ease;
}

.screen.active {
  display: flex;
}

@keyframes fade {
  from { opacity: 0; }
  to { opacity: 1; }
}

button {
  margin: 8px;
  padding: 12px 22px;
  background: #d4af37;
  color: #000;
  border: none;
  font-weight: bold;
  cursor: pointer;
  border-radius: 4px;
}

.answers button {
  width: 260px;
}

.progress-container {
  width: 80%;
  height: 12px;
  background: #222;
  border-radius: 20px;
  margin-bottom: 20px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  width: 0%;
  background: linear-gradient(90deg, #d4af37, #ffd700);
  transition: width 0.5s ease;
}

canvas {
  position: fixed;
  inset: 0;
  pointer-events: none;
}
</style>
</head>

<body>

<canvas id="fx"></canvas>

<!-- MENU -->
<div class="screen active" id="menu">
  <h1>QUIZ BÍBLICO</h1>
  <button onclick="startGame()">Modo Solo</button>
</div>

<!-- JOGO -->
<div class="screen" id="game">
  <div class="progress-container">
    <div class="progress-bar" id="progress"></div>
  </div>

  <h2 id="level"></h2>
  <h3 id="question"></h3>
  <div class="answers" id="answers"></div>
</div>

<!-- FINAL -->
<div class="screen" id="end">
  <h2 id="finalText"></h2>
  <button onclick="goMenu()">Voltar ao menu</button>
</div>

<script>
// ===== PARTICULAS =====
const canvas = document.getElementById("fx");
const ctx = canvas.getContext("2d");

function resize() {
  canvas.width = innerWidth;
  canvas.height = innerHeight;
}
resize();
addEventListener("resize", resize);

let particles = [];

class Particle {
  constructor(x, y, color) {
    this.x = x;
    this.y = y;
    this.vx = (Math.random() - 0.5) * 6;
    this.vy = (Math.random() - 0.5) * 6;
    this.life = 60;
    this.color = color;
  }
  update() {
    this.x += this.vx;
    this.y += this.vy;
    this.life--;
  }
  draw() {
    ctx.fillStyle = this.color;
    ctx.beginPath();
    ctx.arc(this.x, this.y, 3, 0, Math.PI * 2);
    ctx.fill();
  }
}

function explode(color) {
  for (let i = 0; i < 50; i++) {
    particles.push(new Particle(innerWidth/2, innerHeight/2, color));
  }
}

function animateFX() {
  ctx.clearRect(0,0,canvas.width,canvas.height);
  particles = particles.filter(p => p.life > 0);
  particles.forEach(p => { p.update(); p.draw(); });
  requestAnimationFrame(animateFX);
}
animateFX();

// ===== QUIZ =====
const quiz = {
  facil: [
    { q: "Quem construiu a arca?", a: ["Noé","Moisés","Abraão","Davi"], c: "Noé" }
  ],
  medio: [
    { q: "Qual era o apelido de João e Tiago?", a: ["Filhos do trovão","Nazireus","Ungidos","Apóstolos"], c: "Filhos do trovão" }
  ],
  dificil: [
    { q: "Qual o nome hebraico de Filhos do Trovão?", a: ["Boanerges","Elohim","Shekinah","Adonai"], c: "Boanerges" },
    { q: "Quem criou Ester?", a: ["Mardoqueu","Neemias","Esdras","Josué"], c: "Mardoqueu" }
  ]
};

const levels = ["facil","medio","dificil"];
let levelIndex = 0;
let current = 0;
let pool = [];
let score = 0;

function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}

function shuffle(arr) {
  return arr.sort(() => Math.random() - 0.5);
}

function startGame() {
  score = 0;
  levelIndex = 0;
  startLevel();
  showScreen("game");
}

function startLevel() {
  pool = [...quiz[levels[levelIndex]]];
  current = 0;
  document.getElementById("level").innerText = "Nível: " + levels[levelIndex].toUpperCase();
  updateProgress();
  nextQuestion();
}

function updateProgress() {
  document.getElementById("progress").style.width =
    (current / pool.length) * 100 + "%";
}

function nextQuestion() {
  if (current >= pool.length) {
    levelIndex++;
    if (levelIndex >= levels.length) {
      endGame();
    } else {
      startLevel();
    }
    return;
  }

  const q = pool[current];
  document.getElementById("question").innerText = q.q;
  const answers = document.getElementById("answers");
  answers.innerHTML = "";

  shuffle([...q.a]).forEach(ans => {
    const btn = document.createElement("button");
    btn.innerText = ans;
    btn.onclick = () => checkAnswer(ans, q.c);
    answers.appendChild(btn);
  });
}

function checkAnswer(ans, correct) {
  if (ans === correct) {
    score++;
    explode("#d4af37");
  } else {
    explode("#ff3333");
  }
  current++;
  updateProgress();
  setTimeout(nextQuestion, 500);
}

function endGame() {
  document.getElementById("finalText").innerText =
    "Pontuação final: " + score;
  showScreen("end");
}

function goMenu() {
  showScreen("menu");
}
</script>

</body>
</html>
