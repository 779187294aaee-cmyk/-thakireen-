<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>لعبة الذاكرين</title>
<style>
  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    touch-action: none;
  }
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    background: #051c14;
    font-family: Tahoma, Arial, sans-serif;
    color: #fff;
    overflow: hidden;
  }
  #app {
    position: relative;
    width: 100%;
    height: 100%;
    max-width: 480px;
    margin: 0 auto;
    background: linear-gradient(180deg, #07241a, #104634);
    overflow: hidden;
  }
  #hud {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    z-index: 10;
    padding: 10px 12px 8px;
    background: rgba(5, 28, 20, 0.88);
    border-bottom: 2px solid rgba(255, 215, 0, 0.45);
    text-align: center;
  }
  .hud-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    font-size: 13px;
  }
  .badge {
    background: rgba(255, 215, 0, 0.14);
    border: 1px solid #ffd700;
    color: #ffd700;
    padding: 3px 8px;
    border-radius: 12px;
    font-weight: bold;
  }
  #dhikr {
    margin: 5px 0;
    font-size: 18px;
    font-weight: bold;
    color: #ffd700;
    min-height: 26px;
  }
  #barWrap {
    width: 100%;
    height: 8px;
    background: rgba(255, 255, 255, 0.15);
    border-radius: 10px;
    overflow: hidden;
  }
  #bar {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #4caf50, #ffd700);
    transition: width 0.2s ease;
  }
  canvas {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
  }
  .overlay {
    position: absolute;
    inset: 0;
    z-index: 20;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 24px;
    text-align: center;
    background: radial-gradient(circle, rgba(16, 70, 52, 0.96), rgba(4, 20, 14, 0.99));
  }
  .hidden { display: none !important; }
  .icon { font-size: 64px; margin-bottom: 10px; }
  h1 { color: #ffd700; margin: 0 0 8px; font-size: 30px; }
  p { color: #dcedc8; line-height: 1.7; margin: 0 0 18px; font-size: 15px; }
  .btn {
    background: linear-gradient(135deg, #ffd700, #ffb300);
    color: #051c14;
    border: none;
    padding: 14px 34px;
    font-size: 20px;
    font-weight: bold;
    border-radius: 30px;
    cursor: pointer;
  }
  #toast {
    position: absolute;
    top: 112px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 15;
    background: #ffd700;
    color: #051c14;
    padding: 7px 18px;
    border-radius: 20px;
    font-weight: bold;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s;
    white-space: nowrap;
  }
  #toast.show { opacity: 1; }
  #soundBtn {
    background: none;
    border: none;
    color: #ffd700;
    font-size: 18px;
    cursor: pointer;
  }
</style>
</head>
<body>
<div id="app">
  <div id="hud" class="hidden">
    <div class="hud-row">
      <span class="badge">الجدران: <span id="walls">0</span>/100</span>
      <span class="badge">المرحلة: <span id="lvl">1</span></span>
      <span class="badge">الأعلى: <span id="best">0</span></span>
      <button id="soundBtn" onclick="toggleSound()">🔊</button>
    </div>
    <div id="dhikr">استغفر الله العظيم</div>
    <div id="barWrap"><div id="bar"></div></div>
  </div>

  <div id="toast"></div>
  <canvas id="c"></canvas>

  <div id="startScreen" class="overlay">
    <div class="icon">🕌</div>
    <h1>لعبة الذاكرين</h1>
    <p>أمسك الكرة بإصبعك وتجاوز <strong>100 جدار</strong>. كل 10 جدران ترفع المرحلة والسرعة.</p>
    <button class="btn" onclick="startGame()">▶ ابدأ اللعب</button>
  </div>

  <div id="overScreen" class="overlay hidden">
    <div class="icon">✨</div>
    <h1>انتهت الجولة</h1>
    <p id="overText"></p>
    <button class="btn" onclick="startGame()">🔄 إعادة اللعب</button>
  </div>

  <div id="winScreen" class="overlay hidden">
    <div class="icon">🏆</div>
    <h1>ما شاء الله! ختمت 100</h1>
    <p>وصلت إلى خط النهاية بنجاح، تقبل الله ذكرك.</p>
    <button class="btn" onclick="startGame()">🎉 العب مجدداً</button>
  </div>
</div>

<script>
const GOAL = 100;
const ADKHAR = [
  "استغفر الله العظيم", "سبحان الله", "الحمد لله", "الله أكبر",
  "لا إله إلا الله", "سبحان الله وبحمده", "سبحان الله العظيم",
  "لا حول ولا قوة إلا بالله", "اللهم صل على محمد", "أستغفر الله وأتوب إليه"
];

const app = document.getElementById('app');
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');

let W = 0, H = 0;
function resize() {
  W = app.clientWidth || window.innerWidth;
  H = app.clientHeight || window.innerHeight;
  canvas.width = W;
  canvas.height = H;
}
resize();
window.addEventListener('resize', resize);

let state = 'start';
let passed = 0, spawned = 0, level = 1, speed = 2.7, spawnDist = 0;
let best = Number(localStorage.getItem('dhikr_best') || 0);
let sound = true, audioCtx = null;
let walls = [], finish = null, raf = null;

const ball = { x: 0, y: 0, tx: 0, ty: 0, r: 19, drag: false };

const stars = Array.from({ length: 28 }, () => ({
  x: Math.random() * 480,
  y: Math.random() * 900,
  r: Math.random() * 2 + 0.7,
  s: Math.random() * 0.7 + 0.3
}));

function beep(freq, dur) {
  if (!sound) return;
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.frequency.value = freq;
    g.gain.setValueAtTime(0.06, audioCtx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
    o.connect(g); g.connect(audioCtx.destination);
    o.start(); o.stop(audioCtx.currentTime + dur);
  } catch (_) {}
}

function toggleSound() {
  sound = !sound;
  document.getElementById('soundBtn').textContent = sound ? '🔊' : '🔇';
}

function toast(msg) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toast._t);
  toast._t = setTimeout(() => el.classList.remove('show'), 1600);
}

function syncHUD() {
  document.getElementById('walls').textContent = Math.min(passed, GOAL);
  document.getElementById('lvl').textContent = level;
  document.getElementById('best').textContent = best;
  document.getElementById('dhikr').textContent = ADKHAR[(level - 1) % ADKHAR.length];
  document.getElementById('bar').style.width = Math.min((passed / GOAL) * 100, 100) + '%';
}

function pointerPos(e) {
  const rect = canvas.getBoundingClientRect();
  const t = e.touches ? e.touches[0] : e;
  return { x: t.clientX - rect.left, y: t.clientY - rect.top };
}

function onDown(e) {
  if (state !== 'playing') return;
  const p = pointerPos(e);
  ball.drag = true;
  ball.tx = p.x;
  ball.ty = p.y;
}
function onMove(e) {
  if (state !== 'playing' || !ball.drag) return;
  e.preventDefault();
  const p = pointerPos(e);
  ball.tx = Math.max(ball.r, Math.min(W - ball.r, p.x));
  ball.ty = Math.max(115 + ball.r, Math.min(H - ball.r - 12, p.y));
}
function onUp() { ball.drag = false; }

canvas.addEventListener('touchstart', onDown, { passive: false });
canvas.addEventListener('touchmove', onMove, { passive: false });
canvas.addEventListener('touchend', onUp);
canvas.addEventListener('mousedown', onDown);
window.addEventListener('mousemove', onMove);
window.addEventListener('mouseup', onUp);

const PALETTE = ['#2e7d32', '#00897b', '#0277bd', '#5e35b1', '#c62828', '#ef6c00', '#ad1457', '#283593', '#00695c', '#ffd700'];

function spawnWall() {
  if (spawned >= GOAL) {
    if (!finish) finish = { y: -40, h: 34 };
    return;
  }
  spawned++;
  const gapW = Math.max(96, 136 - level * 3) + Math.random() * 18;
  const gapX = 16 + Math.random() * Math.max(20, W - gapW - 32);
  const moving = level >= 3 && spawned % 2 === 0;
  walls.push({
    num: spawned,
    y: -26,
    h: 22,
    gapX,
    gapW,
    dir: Math.random() < 0.5 ? -1 : 1,
    moveSpeed: moving ? 0.6 + level * 0.12 : 0,
    color: PALETTE[Math.floor((spawned - 1) / 10) % PALETTE.length],
    done: false
  });
}

function startGame() {
  cancelAnimationFrame(raf);
  resize();
  state = 'playing';
  passed = 0; spawned = 0; level = 1; speed = 2.7; spawnDist = 0;
  walls = []; finish = null;
  ball.x = ball.tx = W / 2;
  ball.y = ball.ty = H - 120;
  ball.drag = false;

  document.getElementById('startScreen').classList.add('hidden');
  document.getElementById('overScreen').classList.add('hidden');
  document.getElementById('winScreen').classList.add('hidden');
  document.getElementById('hud').classList.remove('hidden');

  syncHUD();
  toast('المرحلة 1 - أمسك الكرة');
  spawnWall();
  raf = requestAnimationFrame(loop);
}

function endGame(win) {
  state = win ? 'win' : 'over';
  if (passed > best) {
    best = passed;
    localStorage.setItem('dhikr_best', String(best));
  }
  syncHUD();
  if (win) {
    beep(784, 0.35);
    document.getElementById('winScreen').classList.remove('hidden');
  } else {
    beep(180, 0.3);
    document.getElementById('overText').textContent = `تجاوزت ${passed} من أصل ${GOAL} جدار (المرحلة ${level})`;
    document.getElementById('overScreen').classList.remove('hidden');
  }
}

function loop() {
  if (state !== 'playing') return;

  ball.x += (ball.tx - ball.x) * 0.3;
  ball.y += (ball.ty - ball.y) * 0.3;

  spawnDist += speed;
  if (spawnDist >= 165) {
    spawnDist = 0;
    spawnWall();
  }

  ctx.clearRect(0, 0, W, H);
  ctx.fillStyle = 'rgba(255,215,0,0.3)';
  for (const s of stars) {
    s.y += s.s * (speed * 0.35);
    if (s.y > H) { s.y = -4; s.x = Math.random() * W; }
    ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2); ctx.fill();
  }

  for (let i = walls.length - 1; i >= 0; i--) {
    const w = walls[i];
    w.y += speed;
    if (w.moveSpeed) {
      w.gapX += w.dir * w.moveSpeed;
      if (w.gapX < 14) { w.gapX = 14; w.dir = 1; }
      if (w.gapX + w.gapW > W - 14) { w.gapX = W - 14 - w.gapW; w.dir = -1; }
    }

    ctx.fillStyle = w.color;
    ctx.fillRect(0, w.y, w.gapX, w.h);
    ctx.fillRect(w.gapX + w.gapW, w.y, W - (w.gapX + w.gapW), w.h);
    ctx.strokeStyle = '#ffd700';
    ctx.lineWidth = 2;
    ctx.strokeRect(0, w.y, w.gapX, w.h);
    ctx.strokeRect(w.gapX + w.gapW, w.y, W - (w.gapX + w.gapW), w.h);

    const hitY = ball.y + ball.r - 3 > w.y && ball.y - ball.r + 3 < w.y + w.h;
    const okX = ball.x - ball.r + 4 >= w.gapX && ball.x + ball.r - 4 <= w.gapX + w.gapW;
    if (hitY && !okX) { endGame(false); return; }

    if (!w.done && w.y > ball.y + ball.r) {
      w.done = true;
      passed++;
      beep(460, 0.06);
      const nextLvl = Math.min(10, Math.floor(passed / 10) + 1);
      if (nextLvl > level) {
        level = nextLvl;
        speed = 2.7 + (level - 1) * 0.45;
        beep(840, 0.2);
        toast(`🔥 المرحلة ${level} - السرعة زادت`);
      }
      syncHUD();
    }
    if (w.y > H + 40) walls.splice(i, 1);
  }

  if (finish) {
    finish.y += speed;
    for (let x = 0; x < W; x += 20) {
      ctx.fillStyle = (Math.floor(x / 20) % 2 === 0) ? '#ffd700' : '#ffffff';
      ctx.fillRect(x, finish.y, 20, finish.h);
    }
    if (finish.y + finish.h >= ball.y) {
      passed = GOAL;
      endGame(true);
      return;
    }
  }

  const g = ctx.createRadialGradient(ball.x - 6, ball.y - 6, 3, ball.x, ball.y, ball.r);
  g.addColorStop(0, '#ff80ab');
  g.addColorStop(0.65, '#e91e63');
  g.addColorStop(1, '#880e4f');
  ctx.fillStyle = g;
  ctx.beginPath(); ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); ctx.fill();
  ctx.lineWidth = 2.5; ctx.strokeStyle = '#ffd700'; ctx.stroke();

  raf = requestAnimationFrame(loop);
}
</script>
</body>
</html>
