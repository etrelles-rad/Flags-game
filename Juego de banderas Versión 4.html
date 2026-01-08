<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Flag Challenge — Hardcore</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<script src="https://cdn.tailwindcss.com"></script>

<style>
.option-btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}
</style>
</head>

<body class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-950 via-slate-900 to-slate-800 text-white">

<div class="w-full max-w-xl bg-slate-900/80 rounded-2xl shadow-2xl p-6 space-y-6">

  <!-- Header -->
  <header class="flex justify-between items-center">
    <h1 class="text-2xl font-bold tracking-wide">🌍 Flag Challenge</h1>
    <span class="text-slate-300 text-sm"><span id="q">1</span>/12</span>
  </header>

  <!-- Flag -->
  <div class="bg-slate-800 rounded-xl h-44 flex items-center justify-center">
    <img id="flag" class="h-28 object-contain" alt="Bandera">
  </div>

  <!-- Info -->
  <div class="flex justify-between text-slate-300 text-sm">
    <div>⏱️ <span id="time">15</span>s</div>
    <div>⭐ Puntos: <span id="score">0</span></div>
  </div>

  <!-- Options -->
  <div id="options" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>

  <!-- Feedback -->
  <div id="feedback" class="text-center font-semibold min-h-[26px]"></div>

  <!-- Footer -->
  <footer class="flex justify-between text-slate-400 text-sm pt-2 border-t border-slate-700">
    <div>✅ Aciertos: <span id="ok">0</span></div>
    <div>❌ Fallos: <span id="fail">0</span></div>
  </footer>

  <!-- Restart -->
  <button id="restart"
    class="hidden w-full py-2 bg-indigo-600 hover:bg-indigo-500 rounded-xl font-semibold transition">
    Jugar otra vez
  </button>

</div>

<script>
/* =======================
   DATA — Países difíciles
   ======================= */
const COUNTRIES = [
  { name: "Bután", code: "bt" },
  { name: "Kiribati", code: "ki" },
  { name: "Tuvalu", code: "tv" },
  { name: "Islas Marshall", code: "mh" },
  { name: "Santo Tomé y Príncipe", code: "st" },
  { name: "Comoras", code: "km" },
  { name: "Eritrea", code: "er" },
  { name: "Yibuti", code: "dj" },
  { name: "Lesoto", code: "ls" },
  { name: "Esuatini", code: "sz" },
  { name: "Guinea-Bisáu", code: "gw" },
  { name: "Burundi", code: "bi" },
  { name: "República Centroafricana", code: "cf" },
  { name: "San Cristóbal y Nieves", code: "kn" },
  { name: "San Vicente y las Granadinas", code: "vc" },
  { name: "Islas Salomón", code: "sb" },
  { name: "Surinam", code: "sr" },
  { name: "Gambia", code: "gm" },
  { name: "Tayikistán", code: "tj" },
  { name: "Turkmenistán", code: "tm" }
];

/* =======================
   Estado
   ======================= */
let q = 0, score = 0, ok = 0, fail = 0;
let timer, time = 15;
let correct;

/* =======================
   DOM
   ======================= */
const flag = document.getElementById("flag");
const options = document.getElementById("options");
const feedback = document.getElementById("feedback");

/* =======================
   Juego
   ======================= */
function start() {
  q = score = ok = fail = 0;
  updateStats();
  document.getElementById("restart").classList.add("hidden");
  next();
}

function next() {
  if (q === 12) return end();

  q++;
  document.getElementById("q").textContent = q;
  feedback.textContent = "";
  options.innerHTML = "";

  time = 15;
  document.getElementById("time").textContent = time;

  const shuffled = [...COUNTRIES].sort(() => Math.random() - 0.5);
  correct = shuffled[0];
  const answers = shuffled.slice(0, 5).sort(() => Math.random() - 0.5);

  flag.src = `https://flagcdn.com/w320/${correct.code}.png`;

  answers.forEach(c => {
    const btn = document.createElement("button");
    btn.textContent = c.name;
    btn.className = "option-btn px-4 py-3 rounded-xl bg-slate-800 hover:bg-indigo-600 transition";
    btn.onclick = () => choose(c, btn);
    options.appendChild(btn);
  });

  timer = setInterval(() => {
    time--;
    document.getElementById("time").textContent = time;
    if (time === 0) timeout();
  }, 1000);
}

function choose(c, btn) {
  clearInterval(timer);
  disable();

  if (c === correct) {
    score += time;
    ok++;
    feedback.textContent = `✅ Correcto (+${time})`;
    feedback.className = "text-green-400";
  } else {
    fail++;
    btn.classList.add("bg-red-600");
    feedback.textContent = `❌ Era ${correct.name}`;
    feedback.className = "text-red-400";
  }

  updateStats();
  setTimeout(next, 1300);
}

function timeout() {
  clearInterval(timer);
  fail++;
  feedback.textContent = `⏱️ Tiempo agotado — ${correct.name}`;
  feedback.className = "text-red-400";
  disable();
  updateStats();
  setTimeout(next, 1300);
}

function disable() {
  document.querySelectorAll(".option-btn").forEach(b => b.disabled = true);
}

function updateStats() {
  document.getElementById("score").textContent = score;
  document.getElementById("ok").textContent = ok;
  document.getElementById("fail").textContent = fail;
}

function end() {
  feedback.innerHTML = `
    🏁 <span class="text-indigo-400">Juego terminado</span><br>
    Puntuación final: <b>${score}</b>
  `;
  document.getElementById("restart").classList.remove("hidden");
}

document.getElementById("restart").onclick = start;
start();
</script>

</body>
</html>
