<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hey Princess 🌸</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }

:root {
  --rose:      #e06c85;
  --deep-rose: #b84d65;
  --blush:     #f5cdd7;
  --petal:     #fce8ee;
  --cream:     #fdf6f0;
  --card-bg:   #fffaf8;
  --text:      #38171f;
  --muted:     #9c6070;
  --radius:    26px;
}

body {
  font-family: 'DM Sans', sans-serif;
  background: var(--cream);
  min-height: 100vh;
  overflow-x: hidden;
}

/* ── floating petals ── */
#petals {
  position: fixed; inset: 0;
  pointer-events: none; z-index: 0; overflow: hidden;
}
.petal {
  position: absolute; top: -50px; user-select: none;
  animation: drift linear infinite;
}
@keyframes drift {
  0%   { transform: translateY(0)     translateX(0)    rotate(0deg);   opacity:.75 }
  40%  { transform: translateY(40vh)  translateX(22px) rotate(140deg);             }
  100% { transform: translateY(115vh) translateX(-18px) rotate(360deg); opacity:0  }
}

/* ── layout ── */
main {
  position: relative; z-index: 1;
  min-height: 100vh;
  display: flex; align-items: center; justify-content: center;
  padding: 2.5rem 1.25rem;
}

/* ── card — position:relative so .btn-no can escape within it ── */
.card {
  position: relative;          /* <-- anchor for the No button */
  background: var(--card-bg);
  border-radius: var(--radius);
  padding: 3rem 2.75rem 2.75rem;
  max-width: 480px; width: 100%;
  text-align: center;
  border: 1px solid rgba(224,108,133,.14);
  box-shadow:
    0 12px 48px rgba(180,50,80,.10),
    0 32px 80px rgba(180,50,80,.06);
  animation: rise .9s cubic-bezier(.22,1,.36,1) both;
}
@keyframes rise {
  from { opacity:0; transform:translateY(32px) scale(.96) }
  to   { opacity:1; transform:translateY(0)    scale(1)   }
}

/* ── screens ── */
.screen { display:none; }
.screen.active {
  display: block;
  animation: popIn .5s cubic-bezier(.22,1,.36,1) both;
}
@keyframes popIn {
  from { opacity:0; transform:scale(.88) }
  to   { opacity:1; transform:scale(1)   }
}

/* ── ask screen typography ── */
.bloom {
  font-size: 46px; display: block; margin-bottom: .9rem;
  animation: pulse 1.6s ease-in-out infinite;
}
@keyframes pulse {
  0%,100% { transform:scale(1)    }
  20%     { transform:scale(1.22) }
  40%     { transform:scale(1)    }
  60%     { transform:scale(1.12) }
}
h1.greeting {
  font-family: 'Cormorant Garamond', serif;
  font-size: 2.6rem; font-weight: 600;
  color: var(--deep-rose); letter-spacing:-.01em; line-height:1.1;
  margin-bottom: .3rem;
}
.tag {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic; font-size: 1.05rem;
  color: var(--muted); margin-bottom: 1.5rem;
}
.divider {
  width: 52px; height: 1.5px;
  background: linear-gradient(90deg, var(--blush), var(--rose), var(--blush));
  margin: 0 auto 1.6rem; border-radius: 2px;
}

/* ── image placeholder ── */
.img-frame {
  width: 200px; height: 200px; border-radius: 50%;
  margin: 0 auto 1.5rem;
  border: 3px solid var(--blush);
  box-shadow: 0 0 0 6px rgba(245,205,215,.3);
  overflow: hidden; background: var(--petal);
  display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: 5px;
}
.img-frame img { width:100%; height:100%; object-fit:contain; }
.img-frame .ico { font-size: 38px; }
.img-frame .lbl { font-size:.6rem; color:var(--muted); text-transform:uppercase; letter-spacing:.06em; }

.msg {
  font-size: .98rem; color: var(--text);
  line-height: 1.95; font-weight: 300;
  text-align: left; margin-bottom: 1.75rem;
}
.question {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.55rem; font-weight: 400;
  color: var(--text); margin-bottom: 1.6rem;
}

/* ── button row: both buttons side by side in normal flow ── */
.btn-row {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin-bottom: .6rem;
}
.btn-yes, .btn-no {
  width: 136px; padding: .82rem 0;
  border-radius: 50px; font-size: .97rem;
  font-family: 'DM Sans', sans-serif;
  cursor: pointer; white-space: nowrap;
}
.btn-yes {
  background: var(--rose); color: #fff; border: none;
  box-shadow: 0 4px 20px rgba(224,108,133,.42);
  transition: background .2s, box-shadow .2s;
}
.btn-yes:hover  { background:var(--deep-rose); box-shadow:0 6px 28px rgba(184,77,101,.45); }
.btn-yes:active { transform:scale(.97); }

.btn-no {
  background: transparent; color: var(--muted);
  border: 1.5px solid var(--blush);
  transition: left .22s cubic-bezier(.22,1,.36,1),
              top  .22s cubic-bezier(.22,1,.36,1),
              border-color .15s, color .15s;
  z-index: 20;
}
.btn-no:hover { border-color:var(--rose); color:var(--rose); }
/* once JS starts moving it, it switches to absolute */
.btn-no.fleeing { position: absolute; }

/* shy message sits below the Yes button row */
.shy {
  font-size: .7rem; color: var(--muted);
  min-height: 1.1em; text-align: center;
  opacity: 0; transition: opacity .35s;
  margin-bottom: 1rem;
}

/* ── yes screen ── */
.hero-heart {
  font-size: 64px; display: block; margin-bottom: .8rem;
  animation: heartBurst .7s cubic-bezier(.22,1,.36,1);
}
@keyframes heartBurst {
  0%  { transform:scale(0)   }
  65% { transform:scale(1.3) }
  82% { transform:scale(.93) }
  100%{ transform:scale(1)   }
}
.screen h2 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 2rem; font-weight: 600;
  color: var(--deep-rose); margin-bottom: .55rem;
}
.screen .sub {
  color: var(--muted); font-size: .93rem;
  font-weight: 300; line-height: 1.7; margin-bottom: 1.8rem;
}

/* ── date form ── */
.form-box {
  text-align: left;
  background: rgba(245,205,215,.13);
  border: 1px solid var(--blush);
  border-radius: 18px;
  padding: 1.4rem 1.45rem;
}
.form-box h3 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.1rem; color: var(--deep-rose);
  text-align: center; margin-bottom: 1.1rem; font-weight: 600;
}
.field { margin-bottom: .95rem; }
.field label {
  display: block; font-size: .7rem; color: var(--muted);
  text-transform: uppercase; letter-spacing: .06em; margin-bottom: .32rem;
}
.field input[type="date"],
.field select {
  width: 100%; padding: .64rem .9rem;
  border: 1.5px solid var(--blush); border-radius: 12px;
  font-family: 'DM Sans', sans-serif; font-size: .93rem;
  color: var(--text); background: #fff; outline: none;
  transition: border-color .2s;
  -webkit-appearance: none; appearance: none;
}
.field input:focus, .field select:focus { border-color:var(--rose); }
.btn-send {
  width: 100%; margin-top: .3rem;
  background: var(--rose); color: #fff; border: none;
  padding: .84rem; border-radius: 50px;
  font-size: .97rem; font-family: 'DM Sans', sans-serif;
  cursor: pointer;
  box-shadow: 0 4px 18px rgba(224,108,133,.35);
  transition: background .2s, transform .15s;
}
.btn-send:hover  { background:var(--deep-rose); transform:translateY(-1px); }
.btn-send:active { transform:scale(.98); }
.form-err {
  color: var(--deep-rose); font-size: .76rem;
  text-align: center; min-height: 1em; margin-top: .45rem;
}

/* ── thank you screen ── */
.ty-icon { font-size: 58px; display: block; margin-bottom: .85rem; }
.ty-body { color:var(--text); font-size:1rem; line-height:1.9; font-weight:300; }
.ty-sign {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic; font-size: 1.2rem;
  color: var(--rose); margin-top: 1.1rem; display: block;
}

/* ── confetti ── */
.conf {
  position: fixed; top: -20px;
  animation: cfall 2.3s ease-in forwards;
  pointer-events: none; z-index: 999;
}
@keyframes cfall {
  0%   { transform:translateY(0)     rotate(0deg);   opacity:1 }
  100% { transform:translateY(112vh) rotate(740deg); opacity:0 }
}
</style>
</head>
<body>

<div id="petals"></div>

<main><div class="card" id="card">

  <!-- ══ SCREEN 1: ASK ══ -->
  <div id="s-ask" class="screen active">
    <span class="bloom">🌸</span>
    <h1 class="greeting">Hey Princess,</h1>
    <p class="tag">there's something I've been wanting to say…</p>
    <div class="divider"></div>

    <!-- IMAGE: replace the two spans with <img src="yourfile.gif" style="width:100%;height:100%;object-fit:cover"> -->
    <div class="img-frame">
      <img src="https://media.giphy.com/media/3z3Jqt42yS104gRc5c/giphy.gif" alt="cute kitten">
    </div>

    <p class="msg">
      We've spoke once in class, just once and it was enough to
      get me thinking about you more than I probably should.<br><br>
      I kept meaning to suggest we actually hang out so we can get to know each other more. But then there is always something coming in between.
      And before the exams swallow us whole<br><br>
    </p>

    <p class="question">Would you want to go out sometime? 🥺</p>

    <!-- Both buttons sit side by side; No switches to absolute on first flee -->
    <div class="btn-row">
      <button class="btn-yes" id="yesBtn" onclick="goTo('s-yes')">Yes! 🌸</button>
      <button class="btn-no" id="noBtn" onmouseover="flee()" ontouchstart="fleeTouch(event)" ontouchmove="fleeTouch(event)">No</button>
    </div>
    <p class="shy" id="shyTxt"></p>
  </div>

  <!-- ══ SCREEN 2: DATE FORM ══ -->
  <div id="s-yes" class="screen">
    <span class="hero-heart">💕</span>
    <h2>Wohooo!</h2>
    <p class="sub">Amazing. Now tell me — when are you free? 🗓️</p>
    <div class="form-box">
      <h3>Pick a day &amp; time ✨</h3>
      <div class="field">
        <label>Date</label>
        <input type="date" id="pick-date">
      </div>
      <div class="field">
        <label>Time of day</label>
        <select id="pick-time">
          <option value="">— choose one —</option>
          <option>Morning (10am – 12pm)</option>
          <option>Afternoon (12pm – 4pm)</option>
          <option>Evening (6pm – 9pm)</option>
          <option>Whenever, I'm flexible!</option>
        </select>
      </div>
      <button class="btn-send" onclick="sendDate()">Send 💌</button>
      <p class="form-err" id="form-err"></p>
    </div>
  </div>

  <!-- ══ SCREEN 3: SENDING ══ -->
  <div id="s-sent" class="screen">
    <span class="hero-heart">💌</span>
    <h2>On its way!</h2>
    <p class="sub">Just give me a sec to plan something nice ✨</p>
  </div>

  <!-- ══ SCREEN 4: THANK YOU ══ -->
  <div id="s-thankyou" class="screen">
    <span class="ty-icon">🌷</span>
    <h2>Can't wait 🥰</h2>
    <p class="ty-body">
      I'll be in touch on text with all the details.<br>
      Can't wait to see you!'
    </p>
    <span class="ty-sign">— talk soon x</span>
  </div>

</div></main>

<script>
/* ── Petals ── */
const sym = ['🌸','🌷','✿','❀','🌺','🌹'];
const petalContainer = document.getElementById('petals');
for (let i = 0; i < 24; i++) {
  const p = document.createElement('div');
  p.className = 'petal';
  p.textContent = sym[i % sym.length];
  p.style.cssText = `left:${Math.random()*100}%;font-size:${13+Math.random()*14}px;animation-duration:${7+Math.random()*9}s;animation-delay:${Math.random()*14}s;`;
  petalContainer.appendChild(p);
}

/* ── Screen router ── */
function goTo(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  if (id === 's-yes')     { burst(); setTimeout(burst, 650); document.getElementById('pick-date').min = new Date().toISOString().split('T')[0]; }
  if (id === 's-sent')     { burst(); setTimeout(() => goTo('s-thankyou'), 2600); }
  if (id === 's-thankyou') { burst(); }
  // Hide No button once Yes is clicked
  if (id !== 's-ask') document.getElementById('noBtn').style.visibility = 'hidden';
}

/* ── No button: place beside Yes, then flee around the card ── */
const card   = document.getElementById('card');
const noBtn  = document.getElementById('noBtn');
const shyTxt = document.getElementById('shyTxt');
let hits = 0;
const lines = [
  'oop... you sure?',
  'it keeps running away',
  'it really won\'t stop',
  'just say yes 👀',
  'atleast get to know him if you are unsure?',
  'come on, give him a chance 🌸',
];

function startFleeing() {
  // First time: lock in current position then switch to absolute so it can roam the card
  if (!noBtn.classList.contains('fleeing')) {
    const cardRect = card.getBoundingClientRect();
    const btnRect  = noBtn.getBoundingClientRect();
    noBtn.style.left = (btnRect.left - cardRect.left) + 'px';
    noBtn.style.top  = (btnRect.top  - cardRect.top)  + 'px';
    noBtn.classList.add('fleeing');
  }
}

function flee() {
  startFleeing();
  hits++;
  const bw  = noBtn.offsetWidth  || 136;
  const bh  = noBtn.offsetHeight || 43;
  const pad = 16;
  const maxL = card.clientWidth  - bw  - pad;
  const maxT = card.clientHeight - bh  - pad;
  noBtn.style.left = (pad + Math.random() * (maxL - pad)) + 'px';
  noBtn.style.top  = (pad + Math.random() * (maxT - pad)) + 'px';
  shyTxt.style.opacity = '1';
  shyTxt.textContent = lines[Math.min(hits - 1, lines.length - 1)];
}

function fleeTouch(e) {
  e.preventDefault();
  startFleeing();
  const touch    = e.touches[0];
  const cardRect = card.getBoundingClientRect();
  const bw = noBtn.offsetWidth  || 136;
  const bh = noBtn.offsetHeight || 43;
  const pad = 16;
  const fingerX = touch.clientX - cardRect.left;
  const fingerY = touch.clientY - cardRect.top;
  const maxL = card.clientWidth  - bw  - pad;
  const maxT = card.clientHeight - bh  - pad;
  // Flee to the opposite side of the card from the finger
  const fleeX = fingerX < card.clientWidth  / 2
    ? pad + (maxL / 2) + Math.random() * (maxL / 2)
    : pad + Math.random() * (maxL / 2);
  const fleeY = fingerY < card.clientHeight / 2
    ? pad + (maxT / 2) + Math.random() * (maxT / 2)
    : pad + Math.random() * (maxT / 2);
  noBtn.style.left = Math.min(fleeX, maxL) + 'px';
  noBtn.style.top  = Math.min(fleeY, maxT) + 'px';
  hits++;
  shyTxt.style.opacity = '1';
  shyTxt.textContent = lines[Math.min(hits - 1, lines.length - 1)];
}

/* ── Confetti ── */
function burst() {
  const cols = ['#f5cdd7','#e06c85','#b84d65','#fce8ee','#ffd6e3','#ff9ab5'];
  for (let i = 0; i < 88; i++) {
    const c = document.createElement('div');
    c.className = 'conf';
    c.style.cssText = `left:${15+Math.random()*70}vw;width:${6+Math.random()*9}px;height:${6+Math.random()*9}px;border-radius:${i%2?'50%':'3px'};background:${cols[i%cols.length]};animation-duration:${1.3+Math.random()*1.5}s;animation-delay:${Math.random()*.7}s;`;
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 3400);
  }
}

/* ── Send date → Google Form ── */
function sendDate() {
  const date = document.getElementById('pick-date').value;
  const time = document.getElementById('pick-time').value;
  const err  = document.getElementById('form-err');
  if (!date || !time) { err.textContent = 'Please pick both a date and a time 🌸'; return; }
  err.textContent = '';

  const d    = new Date(date + 'T12:00:00');
  const nice = d.toLocaleDateString('en-AU', { weekday:'long', year:'numeric', month:'long', day:'numeric' });

  // Submit silently via hidden form → hidden iframe (reliable Google Forms method)
  document.getElementById('g-date').value = date;
  document.getElementById('g-time').value = time;
  document.getElementById('g-form').submit();

  goTo('s-sent');
}
</script>

<!-- Hidden iframe + form for silent Google Form submission -->
<iframe name="g-sink" style="display:none" aria-hidden="true"></iframe>
<form
  id="g-form"
  action="https://docs.google.com/forms/d/e/1FAIpQLScjh3qLjAPLDzyTje6sbQKnYlNhvAmR4ihzXHAQ4PkV01Q6yQ/formResponse"
  method="POST"
  target="g-sink"
  style="display:none">
  <input type="hidden" name="entry.322798399" id="g-date">
  <input type="hidden" name="entry.1221707993" id="g-time">
</form>

</body>
</html>
