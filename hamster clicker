<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>hector.hamster 🐹</title>

<style>
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow: hidden;
  font-family: Arial;
  background: #0b0b14;
  color: white;
}

/* HUD */
#hud {
  height: 60px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 10px;
  background: #111;
  border-bottom: 2px solid #333;
}

/* GAME AREA */
#game {
  height: calc(100vh - 60px);
  display: flex;
}

/* CLICK SIDE */
#clickArea {
  flex: 2;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.hamster {
  font-size: 140px;
  cursor: pointer;
  user-select: none;
  transition: transform 0.1s;
}

.hamster:active {
  transform: scale(0.9);
}

/* SHOP */
#shop {
  flex: 1;
  background: #151525;
  padding: 10px;
  overflow-y: auto;
  border-left: 2px solid #222;
}

.upgrade {
  background: #222;
  padding: 10px;
  margin: 10px 0;
  border-radius: 8px;
}

button {
  width: 100%;
  padding: 8px;
  margin-top: 5px;
  cursor: pointer;
}

/* DEV */
#dev {
  display: none;
  position: fixed;
  bottom: 10px;
  right: 10px;
  background: black;
  padding: 10px;
  border: 1px solid #555;
}
</style>
</head>

<body>

<!-- HUD -->
<div id="hud">
  <div>🐹 hector.hamster</div>

  <div>💰 <span id="coins">0</span></div>
  <div>⚡ <span id="power">1</span></div>

  <div style="display:flex; gap:5px;">
    <button onclick="goFullscreen()">📺</button>
    <button onclick="toggleDev()">🧪</button>
  </div>
</div>

<!-- GAME -->
<div id="game">

  <!-- CLICK AREA -->
  <div id="clickArea">
    <div class="hamster" onclick="clickHamster()">🐹</div>
    <h2>Tap the hamster!</h2>
  </div>

  <!-- SHOP -->
  <div id="shop">
    <h2>🆙 Upgrades</h2>

    <div class="upgrade">
      +1 Power — Cost: <span id="c0">10</span>
      <button onclick="buy(0)">Buy</button>
    </div>

    <div class="upgrade">
      +5 Power — Cost: <span id="c1">50</span>
      <button onclick="buy(1)">Buy</button>
    </div>

    <div class="upgrade">
      +25 Power — Cost: <span id="c2">200</span>
      <button onclick="buy(2)">Buy</button>
    </div>

    <div class="upgrade">
      +100 Power — Cost: <span id="c3">1000</span>
      <button onclick="buy(3)">Buy</button>
    </div>

    <div class="upgrade">
      +500 Power — Cost: <span id="c4">5000</span>
      <button onclick="buy(4)">Buy</button>
    </div>

  </div>
</div>

<!-- DEV PANEL -->
<div id="dev">
  <button onclick="addCoins()">+10000 coins</button>
  <button onclick="maxPower()">Max Power</button>
  <button onclick="reset()">Reset</button>
</div>

<script>

// ---------------- FULLSCREEN ----------------
function goFullscreen() {
  let elem = document.documentElement;
  if (elem.requestFullscreen) elem.requestFullscreen();
  else if (elem.webkitRequestFullscreen) elem.webkitRequestFullscreen();
}

// OPTIONAL AUTO FULLSCREEN (may be blocked by browser)
window.onload = () => {
  // Try silently (some browsers ignore it)
  setTimeout(() => {
    document.documentElement.requestFullscreen?.().catch(()=>{});
  }, 500);
};

// ---------------- DATA ----------------
let coins = parseInt(localStorage.getItem("coins")) || 0;
let power = parseInt(localStorage.getItem("power")) || 1;

let costs = [10, 50, 200, 1000, 5000];
let gain = [1, 5, 25, 100, 500];

// ---------------- UPDATE ----------------
function update() {
  document.getElementById("coins").innerText = coins;
  document.getElementById("power").innerText = power;

  for (let i = 0; i < 5; i++) {
    document.getElementById("c" + i).innerText = costs[i];
  }

  localStorage.setItem("coins", coins);
  localStorage.setItem("power", power);
}

// ---------------- CLICK ----------------
function clickHamster() {
  coins += power;
  update();
}

// ---------------- BUY ----------------
function buy(i) {
  if (coins >= costs[i]) {
    coins -= costs[i];
    power += gain[i];
    costs[i] = Math.floor(costs[i] * 2.6);
    update();
  }
}

// ---------------- DEV ----------------
function toggleDev() {
  let d = document.getElementById("dev");
  d.style.display = d.style.display === "block" ? "none" : "block";
}

function addCoins() {
  coins += 10000;
  update();
}

function maxPower() {
  power = 99999;
  update();
}

function reset() {
  coins = 0;
  power = 1;
  costs = [10,50,200,1000,5000];
  update();
}

update();

</script>

</body>
</html>
