
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NEON DASH - 20 Levels</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #080817;
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
}

h1 {
  color: #00ffff;
  text-shadow: 0 0 15px cyan;
}

.phone {
  width: 340px;
  max-width: 95%;
  height: 610px;
  margin: 15px auto;
  background: #15152d;
  border: 5px solid #555;
  border-radius: 35px;
  padding: 15px;
  box-shadow: 0 0 30px #00ffff55;
}

.screen {
  height: 100%;
  background: #080820;
  border-radius: 20px;
  overflow: hidden;
  position: relative;
  padding-top: 15px;
}

#menu {
  padding: 25px 10px;
}

button {
  background: #00d9ff;
  color: #080817;
  border: none;
  padding: 13px 22px;
  border-radius: 10px;
  font-weight: bold;
  cursor: pointer;
  margin: 7px;
}

button:hover {
  background: #ff00e6;
  color: white;
}

#game {
  display: none;
}

canvas {
  width: 100%;
  background: linear-gradient(#10104a, #280c45);
  display: block;
}

#info {
  padding: 12px;
  color: cyan;
}

#message {
  font-size: 20px;
  color: #ffff00;
  margin: 15px;
}

</style>
</head>

<body>

<h1>⚡ NEON DASH ⚡</h1>

<div class="phone">
<div class="screen">

<div id="menu">
<h2>NEON DASH</h2>
<p>20 EXTREME LEVELS</p>
<p>Jump. Dodge. Survive.</p>
<p>Tap the button to jump!</p>

<button onclick="startGame()">PLAY GAME</button>

<p style="color:#ff00e6">
Avoid the spikes and reach the finish!
</p>
</div>

<div id="game">

<div id="info">
LEVEL: <span id="level">1</span> / 20
<br>
PROGRESS: <span id="progress">0</span>%
</div>

<canvas id="canvas" width="310" height="370"></canvas>

<div id="message">READY?</div>

<button onclick="jump()">JUMP</button>
<button onclick="restart()">RESTART</button>
<button onclick="backMenu()">MENU</button>

</div>
</div>
</div>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let level = 1;
let running = false;
let gameOver = false;
let won = false;
let frame = 0;
let distance = 0;
let speed = 3;
let obstacles = [];

const player = {
  x: 55,
  y: 280,
  size: 25,
  vy: 0,
  grounded: true
};

const ground = 305;

function startGame() {
  document.getElementById("menu").style.display = "none";
  document.getElementById("game").style.display = "block";
  level = 1;
  restart();
}

function createObstacles() {
  obstacles = [];
  let x = 330;

  for (let i = 0; i < 12; i++) {
    x += 180 + Math.random() * 100;
    obstacles.push({
      x: x,
      width: 25,
      height: 30 + Math.random() * 10
    });
  }
}

function restart() {
  player.y = ground - player.size;
  player.vy = 0;
  player.grounded = true;

  distance = 0;
  frame = 0;
  gameOver = false;
  won = false;
  running = true;

  speed = 3 + level * 0.35;
  createObstacles();

  document.getElementById("message").innerText = "GO!";
  update();
}

function jump() {
  if (!running || gameOver || won) return;

  if (player.grounded) {
    player.vy = -11;
    player.grounded = false;
  }
}

document.addEventListener("keydown", e => {
  if (e.code === "Space" || e.code === "ArrowUp") {
    e.preventDefault();
    jump();
  }
});

canvas.addEventListener("pointerdown", jump);

function drawPlayer() {
  ctx.save();
  ctx.translate(
    player.x + player.size / 2,
    player.y + player.size / 2
  );

  ctx.rotate(frame * 0.07);

  ctx.fillStyle = "#00ffff";
  ctx.shadowColor = "#00ffff";
  ctx.shadowBlur = 15;

  ctx.fillRect(
    -player.size / 2,
    -player.size / 2,
    player.size,
    player.size
  );

  ctx.restore();
}

function drawObstacle(o) {
  ctx.fillStyle = "#ff00dd";
  ctx.shadowColor = "#ff00dd";
  ctx.shadowBlur = 12;

  ctx.beginPath();
  ctx.moveTo(o.x, ground);
  ctx.lineTo(o.x + o.width / 2, ground - o.height);
  ctx.lineTo(o.x + o.width, ground);
  ctx.closePath();
  ctx.fill();

  ctx.shadowBlur = 0;
}

function update() {
  if (!running) return;

  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Background grid
  ctx.strokeStyle = "#292966";
  for (let x = 0; x < 310; x += 30) {
    ctx.beginPath();
    ctx.moveTo(x, 0);
    ctx.lineTo(x, ground);
    ctx.stroke();
  }

  // Ground
  ctx.fillStyle = "#00ffff";
  ctx.fillRect(0, ground, 310, 4);

  player.vy += 0.55;
  player.y += player.vy;

  if (player.y >= ground - player.size) {
    player.y = ground - player.size;
    player.vy = 0;
    player.grounded = true;
  }

  // Obstacles
  for (let o of obstacles) {
    o.x -= speed;
    drawObstacle(o);

    // Collision detection
    if (
      player.x + player.size - 5 > o.x + 5 &&
      player.x + 5 < o.x + o.width - 5 &&
      player.y + player.size - 3 > ground - o.height
    ) {
      running = false;
      gameOver = true;
      document.getElementById("message").innerText =
        "💀 GAME OVER! Press RESTART";
      return;
    }
  }

  obstacles = obstacles.filter(o => o.x > -50);

  // New obstacles
  if (obstacles.length < 5) {
    let last = obstacles.length
      ? obstacles[obstacles.length - 1].x
      : 310;

    obstacles.push({
      x: Math.max(330, last + 180 + Math.random() * 100),
      width: 25,
      height: 30 + Math.random() * 15
    });
  }

  drawPlayer();

  frame++;
  distance += speed;

  let progress = Math.min(100, Math.floor(distance / 35));

  document.getElementById("progress").innerText = progress;

  if (distance >= 3500 + level * 200) {
    running = false;
    won = true;

    if (level < 20) {
      document.getElementById("message").innerText =
        "🎉 LEVEL " + level + " COMPLETE!";

      setTimeout(() => {
        level++;
        document.getElementById("level").innerText = level;
        restart();
      }, 1200);
    } else {
      document.getElementById("message").innerText =
        "🏆 YOU COMPLETED ALL 20 LEVELS!";
    }

    return;
  }

  requestAnimationFrame(update);
}

function backMenu() {
  running = false;
  document.getElementById("game").style.display = "none";
  document.getElementById("menu").style.display = "block";
}

</script>

</body>
</html>
