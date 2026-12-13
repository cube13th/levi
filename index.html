<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
  <title>能源賽車：地球守護任務</title>
  <style>
    :root{
      --ink:#10223b;--green:#20a95e;--blue:#1678c6;--gold:#ffd84d;
      --panel:rgba(255,255,255,.92);--danger:#ec4e4d;
    }
    *{box-sizing:border-box}
    html,body{margin:0;min-height:100%;overflow:hidden;background:#75d6fc;font-family:"Microsoft JhengHei",system-ui,sans-serif;color:var(--ink)}
    body{touch-action:none;user-select:none}
    #gameWrap{position:relative;width:min(100vw,820px);height:100vh;margin:auto;overflow:hidden;background:#79dafa;box-shadow:0 0 45px rgba(0,30,80,.3)}
    canvas{display:block;width:100%;height:100%}
    #hud{position:absolute;z-index:4;top:max(10px,env(safe-area-inset-top));left:10px;right:10px;display:flex;justify-content:space-between;gap:7px;pointer-events:none}
    .stat{min-width:83px;padding:7px 9px;border:2px solid rgba(255,255,255,.9);border-radius:15px;background:var(--panel);box-shadow:0 3px 0 rgba(10,43,75,.14);font-size:12px;font-weight:900;text-align:center}
    .stat strong{display:block;font-size:19px;line-height:1.05}
    #energyBar{width:100px;height:9px;margin:4px auto 0;overflow:hidden;border:1px solid #95a7ac;border-radius:20px;background:#dce8eb}
    #energyFill{width:100%;height:100%;border-radius:20px;background:linear-gradient(90deg,#ed5751,#ffd850,#26bd70);transition:width .16s}
    #mission{position:absolute;z-index:4;top:86px;left:50%;width:min(calc(100% - 24px),550px);padding:8px 15px;transform:translateX(-50%);border:2px solid rgba(255,255,255,.35);border-radius:999px;background:rgba(9,37,67,.75);color:white;font-size:13px;font-weight:800;text-align:center;pointer-events:none}
    #controls{position:absolute;z-index:6;bottom:max(16px,env(safe-area-inset-bottom));left:17px;right:17px;display:flex;justify-content:space-between}
    .controlBtn{width:76px;height:64px;border:3px solid rgba(255,255,255,.85);border-radius:22px;background:linear-gradient(145deg,rgba(30,93,142,.82),rgba(9,31,67,.78));color:white;box-shadow:0 5px 0 rgba(0,0,0,.18);font-size:30px;font-weight:900;cursor:pointer;-webkit-tap-highlight-color:transparent}
    .controlBtn:active{transform:translateY(4px);box-shadow:0 1px 0 rgba(0,0,0,.18)}
    #quiz{position:absolute;z-index:7;left:50%;bottom:94px;width:min(calc(100% - 28px),530px);padding:12px;transform:translateX(-50%);border:3px solid white;border-radius:19px;background:rgba(255,255,255,.96);box-shadow:0 8px 25px rgba(0,25,55,.26);text-align:center}
    #quizTitle{color:#7a3cc1;font-weight:1000;font-size:14px}
    #quizQuestion{margin:5px 0 9px;font-weight:900;font-size:16px}
    #answers{display:flex;gap:7px}
    .answer{flex:1;min-height:40px;border:0;border-radius:11px;background:linear-gradient(135deg,#237ec8,#554bc8);color:#fff;font-weight:900;font-size:14px;cursor:pointer}
    .answer:active{transform:scale(.97)}
    #overlay{position:absolute;z-index:20;inset:0;display:grid;place-items:center;padding:20px;background:linear-gradient(rgba(20,86,138,.46),rgba(2,22,45,.75))}
    .card{width:min(100%,455px);padding:25px 22px;border:3px solid rgba(255,255,255,.85);border-radius:29px;background:rgba(255,255,255,.95);box-shadow:0 18px 45px rgba(0,0,0,.3);text-align:center}
    .hero{font-size:54px;letter-spacing:3px}.card h1{margin:4px 0 10px;color:#126f48;font-size:clamp(27px,7vw,39px);line-height:1.16}.card p{margin:9px 0;line-height:1.58;font-weight:650}.tip{padding:9px;border-radius:13px;background:#e7f7ef;color:#176740;font-size:13px}
    #startBtn{width:100%;margin-top:15px;padding:14px;border:0;border-radius:15px;background:linear-gradient(135deg,#16a95b,#087ec3);box-shadow:0 5px 0 #096442;color:white;font-size:19px;font-weight:1000;cursor:pointer}
    #startBtn:active{transform:translateY(4px);box-shadow:0 1px 0 #096442}.hidden{display:none!important}
    @media(min-width:700px){#controls{left:34px;right:34px;bottom:27px}.controlBtn{opacity:.76}}
    @media(max-height:600px){#mission{top:76px}.stat{padding:5px 8px}.hero{font-size:43px}.card{padding:18px}.card p{margin:5px 0}}
  </style>
</head>
<body>
<main id="gameWrap" aria-label="能源賽車遊戲">
  <canvas id="gameCanvas" aria-label="能源賽車遊戲畫面"></canvas>
  <section id="hud" aria-live="polite">
    <div class="stat">🏁 距離<strong id="distance">0 m</strong></div>
    <div class="stat">⚡ 潔淨動力<strong id="energyText">100%</strong><div id="energyBar"><div id="energyFill"></div></div></div>
    <div class="stat">🌍 守護分數<strong id="score">0</strong></div>
  </section>
  <div id="mission">接住彩色能源車，避開污染油桶！</div>
  <section id="quiz" class="hidden" aria-live="assertive">
    <div id="quizTitle">🚨 突發能源快問快答</div>
    <div id="quizQuestion"></div>
    <div id="answers"></div>
  </section>
  <div id="controls" aria-label="遊戲控制">
    <button class="controlBtn" id="leftBtn" aria-label="向左移動">◀</button>
    <button class="controlBtn" id="rightBtn" aria-label="向右移動">▶</button>
  </div>
  <section id="overlay">
    <div class="card">
      <div class="hero">🌍 🏎️ ⚡</div>
      <h1 id="overlayTitle">能源賽車<br>地球守護任務</h1>
      <p id="overlayText">駕駛零碳賽車穿越活力賽道！<br>收集能源車、避開污染油桶，守護地球。</p>
      <p class="tip">電腦：← → 或 A D　手機：按住方向按鈕<br>能源耗盡或撞到 3 次污染物，任務失敗。<br>達到 1000 分會出現大型突發題目車！</p>
      <button id="startBtn">開始守護地球！</button>
    </div>
  </section>
</main>

<script>
(() => {
  "use strict";

  const $ = id => document.getElementById(id);
  const canvas = $("gameCanvas");
  const ctx = canvas.getContext("2d");

  if (!ctx) {
    document.body.innerHTML = "<p style='padding:2rem;font-family:sans-serif'>抱歉，瀏覽器不支援 Canvas。</p>";
    return;
  }

  const el = {
    overlay:$("overlay"), title:$("overlayTitle"), text:$("overlayText"), start:$("startBtn"),
    distance:$("distance"), score:$("score"), energy:$("energyText"), fill:$("energyFill"),
    mission:$("mission"), quiz:$("quiz"), question:$("quizQuestion"), answers:$("answers")
  };

  let w = 0, h = 0, dpr = 1, running = false, last = 0;
  let elapsed = 0, distance = 0, score = 0, energy = 100, hits = 0;
  let roadOffset = 0, spawnTimer = .6, nextQuiz = 1000;
  let objects = [], particles = [], clouds = [], activeQuiz = null;

  const keys = {left:false, right:false};
  const car = {x:.5, y:.80, tilt:0};

  const palettes = [
    ["#f04b53","#ff8a61"],["#ff781f","#ffc14a"],["#f1c92c","#fff178"],
    ["#22b969","#83e85f"],["#1bbfc5","#70eff1"],["#287bd8","#68afff"],
    ["#6d4bd4","#b58aff"],["#e94b9b","#ff9fca"]
  ];

  /* 所有一般能源車都帶有自己的車身文字。 */
  const energyVehicles = [
    {label:"太陽能", points:20, power:15},
    {label:"風力能", points:25, power:15},
    {label:"水力能", points:24, power:16},
    {label:"地熱能", points:26, power:17},
    {label:"生質能", points:22, power:14},
    {label:"海洋能", points:26, power:16},
    {label:"煤炭", points:12, power:9},
    {label:"石油", points:12, power:9},
    {label:"天然氣", points:15, power:11},
    {label:"核能", points:18, power:13}
  ];

  function clamp(n, min, max) {
    return Math.max(min, Math.min(max, n));
  }

  function resize() {
    const r = canvas.getBoundingClientRect();
    dpr = Math.min(devicePixelRatio || 1, 2);
    w = Math.max(320, r.width);
    h = Math.max(480, r.height);
    canvas.width = w * dpr;
    canvas.height = h * dpr;
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    car.y = h < 590 ? .76 : .80;
    clouds = Array.from({length:7}, (_, i) => ({
      x:(i * 173) % Math.max(w, 1), y:28 + i * 45,
      s:.45 + (i % 3) * .18, sp:5 + i % 4
    }));
  }

  function roadAt(y) {
    const hor = h * .205;
    const t = clamp((y - hor) / (h - hor), 0, 1);
    const half = w * (.105 + t * .40);
    return {left:w / 2 - half, right:w / 2 + half, t};
  }

  /*
    實際用 Canvas 量測文字，據此計算車體大小。
    車身所有比例（圓角、輪胎、玻璃、頭燈與中央標籤）均使用此尺寸。
  */
  function vehicleSpec(o) {
    const quiz = o.type === "quiz";
    const label = o.label || (quiz ? "突發題目" : "能源");
    const fontSize = quiz ? 18 : (label.length >= 4 ? 12 : 14);
    const paddingX = quiz ? 22 : 15;

    ctx.save();
    ctx.font = `900 ${fontSize}px "Microsoft JhengHei", sans-serif`;
    const textWidth = ctx.measureText(label).width;
    ctx.restore();

    const minW = quiz ? 106 : 52;
    const maxW = quiz ? Math.min(178, w * .52) : Math.min(126, w * .36);
    const width = clamp(textWidth + paddingX * 2 + (quiz ? 18 : 10), minW, maxW);
    const height = clamp(fontSize + (quiz ? 58 : 43), quiz ? 75 : 54, quiz ? 105 : 78);

    return {
      label, fontSize, textWidth,
      width, height,
      radius:clamp(height * .22, 10, 22),
      panelW:Math.min(width - 16, textWidth + paddingX * 1.25),
      panelH:fontSize + 12
    };
  }

  function reset() {
    elapsed = distance = score = hits = roadOffset = 0;
    energy = 100;
    spawnTimer = .45;
    nextQuiz = 1000;
    objects = [];
    particles = [];
    activeQuiz = null;
    car.x = .5;
    car.tilt = 0;
    el.quiz.classList.add("hidden");
    hud();
  }

  function hud() {
    el.distance.textContent = Math.floor(distance) + " m";
    el.score.textContent = score;
    el.energy.textContent = Math.max(0, Math.ceil(energy)) + "%";
    el.fill.style.width = Math.max(0, energy) + "%";
  }

  function message(text, ms = 1000) {
    el.mission.textContent = text;
    clearTimeout(message.timer);
    message.timer = setTimeout(() => {
      if (running) el.mission.textContent = "接住彩色能源車，避開污染油桶！";
    }, ms);
  }

  function spawn() {
    const n = Math.random();
    if (n < .72) {
      const info = energyVehicles[Math.floor(Math.random() * energyVehicles.length)];
      objects.push({
        type:"energy", label:info.label, points:info.points, power:info.power,
        lane:.16 + Math.random() * .68, y:h * .205,
        spin:Math.random() * 7, palette:palettes[Math.floor(Math.random() * palettes.length)]
      });
    } else if (n < .89) {
      objects.push({
        type:"oil", lane:.16 + Math.random() * .68, y:h * .205,
        spin:0, palette:palettes[0]
      });
    } else {
      objects.push({
        type:"battery", label:"電力包", points:45, power:28,
        lane:.16 + Math.random() * .68, y:h * .205,
        spin:Math.random() * 7, palette:palettes[Math.floor(Math.random() * palettes.length)]
      });
    }
  }

  function burst(x, y, color, count = 15) {
    for (let i = 0; i < count; i++) {
      particles.push({
        x, y, vx:(Math.random() - .5) * 220, vy:(Math.random() - .65) * 220,
        life:.45 + Math.random() * .55, max:1, color, size:2 + Math.random() * 5
      });
    }
  }

  function carPos() {
    const r = roadAt(car.y * h);
    return {
      x:r.left + (r.right - r.left) * car.x,
      y:car.y * h,
      scale:clamp(w / 520, .88, 1.28)
    };
  }

  function startQuiz() {
    const questions = [
      {q:"哪一項可利用陽光發電？", a:["太陽能板","油桶"], ok:0},
      {q:"風力發電需要什麼？", a:["流動的風","燃燒汽油"], ok:0},
      {q:"節省電力的好習慣是？", a:["隨手關燈","整夜開燈"], ok:0}
    ];
    const q = questions[Math.floor(Math.random() * questions.length)];
    activeQuiz = q;
    el.question.textContent = q.q;
    el.answers.innerHTML = "";

    q.a.forEach((text, i) => {
      const b = document.createElement("button");
      b.className = "answer";
      b.textContent = text;
      b.onclick = () => answerQuiz(i);
      el.answers.appendChild(b);
    });

    el.quiz.classList.remove("hidden");

    /* 大型題目車同樣使用動態文字量測後的車身。 */
    objects.push({
      type:"quiz", label:"突發題目", lane:.5, y:h * .205, spin:0,
      palette:palettes[Math.floor(Math.random() * palettes.length)]
    });

    message("🚨 大型題目車出現！答題時賽道仍持續前進！", 1800);
  }

  function answerQuiz(index) {
    if (!activeQuiz) return;
    const good = index === activeQuiz.ok;

    if (good) {
      score += 120;
      energy = Math.min(100, energy + 18);
      message("🎉 答對了！獲得 120 守護分數！", 1300);
      burst(w / 2, h * .62, "#ffd84d", 24);
    } else {
      energy = Math.max(0, energy - 12);
      message("再想想看！潔淨動力 -12%", 1300);
      burst(w / 2, h * .62, "#ec4e4d", 16);
    }

    activeQuiz = null;
    el.quiz.classList.add("hidden");
    hud();
  }

  function end(reason) {
    running = false;
    keys.left = keys.right = false;
    activeQuiz = null;
    el.quiz.classList.add("hidden");
    el.title.textContent = reason === "energy" ? "潔淨動力不足！" : "污染警報！";
    el.text.innerHTML = `你前進了 <b>${Math.floor(distance)} 公尺</b>，獲得 <b>${score} 守護分數</b>。<br>污染撞擊次數：${hits}/3。`;
    el.start.textContent = "再次出發";
    el.overlay.classList.remove("hidden");
  }

  function update(dt) {
    elapsed += dt;
    const speed = 245 + Math.min(205, elapsed * 5);
    distance += speed * dt * .052;
    energy -= dt * 1.6;
    roadOffset += speed * dt;

    const steer = (keys.left ? -1 : 0) + (keys.right ? 1 : 0);
    car.x = clamp(car.x + steer * dt * .74, .075, .925);
    car.tilt += (steer * .24 - car.tilt) * Math.min(1, dt * 10);

    spawnTimer -= dt;
    if (spawnTimer <= 0) {
      spawn();
      spawnTimer = Math.max(.38, 1.02 - elapsed * .007) + Math.random() * .28;
    }

    if (score >= nextQuiz) {
      startQuiz();
      nextQuiz += 1000;
    }

    const cp = carPos();
    const playerHalfW = 28 * cp.scale;
    const playerHalfH = 42 * cp.scale;

    for (let i = objects.length - 1; i >= 0; i--) {
      const o = objects[i];
      o.y += speed * dt;
      o.spin += dt * 4;

      const r = roadAt(o.y);
      const x = r.left + (r.right - r.left) * o.lane;
      const scale = .35 + r.t * .98;

      if (o.y > h + 140) {
        objects.splice(i, 1);
        continue;
      }

      if (o.type === "quiz") continue;

      /* 動態車體碰撞盒：直接採用該文字量測後的寬高。 */
      const spec = o.type === "oil"
        ? {width:32, height:48}
        : vehicleSpec(o);
      const halfW = spec.width * scale * .48;
      const halfH = spec.height * scale * .45;

      if (Math.abs(x - cp.x) < playerHalfW + halfW && Math.abs(o.y - cp.y) < playerHalfH + halfH) {
        if (o.type === "oil") {
          hits++;
          energy = Math.max(0, energy - 23);
          score = Math.max(0, score - 20);
          burst(x, o.y, "#432c24", 20);
          message(`⚠️ 撞到污染油桶！還可承受 ${Math.max(0, 3 - hits)} 次`, 1400);
        } else {
          energy = Math.min(100, energy + o.power);
          score += o.points;
          burst(x, o.y, o.palette[1], 16);
          message(`✨ 收集 ${o.label}！+${o.points} 分`, 900);
        }
        objects.splice(i, 1);
      }
    }

    for (let i = particles.length - 1; i >= 0; i--) {
      const p = particles[i];
      p.life -= dt;
      p.x += p.vx * dt;
      p.y += p.vy * dt;
      p.vy += 90 * dt;
      if (p.life <= 0) particles.splice(i, 1);
    }

    hud();
    if (energy <= 0) end("energy");
    else if (hits >= 3) end("pollution");
  }

  function roundRect(x, y, ww, hh, r, fill, stroke) {
    const radius = Math.min(r, ww / 2, hh / 2);
    ctx.beginPath();
    if (ctx.roundRect) {
      ctx.roundRect(x, y, ww, hh, radius);
    } else {
      ctx.moveTo(x + radius, y);
      ctx.arcTo(x + ww, y, x + ww, y + hh, radius);
      ctx.arcTo(x + ww, y + hh, x, y + hh, radius);
      ctx.arcTo(x, y + hh, x, y, radius);
      ctx.arcTo(x, y, x + ww, y, radius);
      ctx.closePath();
    }
    if (fill) { ctx.fillStyle = fill; ctx.fill(); }
    if (stroke) { ctx.strokeStyle = stroke; ctx.stroke(); }
  }

  function drawCloud(c) {
    ctx.save();
    ctx.globalAlpha = .73;
    ctx.translate((c.x - roadOffset * c.sp * .002) % (w + 150) - 70, c.y);
    ctx.scale(c.s, c.s);
    ctx.fillStyle = "#fff";
    [[0,8,25],[24,0,32],[55,11,23],[-25,15,18]].forEach(a => {
      ctx.beginPath(); ctx.arc(a[0], a[1], a[2], 0, 7); ctx.fill();
    });
    ctx.fillRect(-27, 12, 83, 25);
    ctx.restore();
  }

  function drawTree(x, y, s) {
    ctx.fillStyle = "#754a29";
    ctx.fillRect(x - 3 * s, y, 6 * s, 19 * s);
    ctx.fillStyle = "#137a42";
    ctx.beginPath(); ctx.arc(x, y - 9 * s, 16 * s, 0, 7); ctx.fill();
    ctx.fillStyle = "#41b85e";
    ctx.beginPath(); ctx.arc(x - 6 * s, y - 14 * s, 8 * s, 0, 7); ctx.fill();
  }

  function drawEarth() {
    const x = 38, y = h * .255, rad = Math.max(19, w * .043);
    ctx.save();
    ctx.globalAlpha = .9;
    ctx.fillStyle = "#2189dc";
    ctx.beginPath(); ctx.arc(x, y, rad, 0, 7); ctx.fill();
    ctx.fillStyle = "#56c96e";
    ctx.beginPath(); ctx.ellipse(x - 6, y - 5, 8, 12, .5, 0, 7); ctx.fill();
    ctx.beginPath(); ctx.ellipse(x + 10, y + 8, 9, 6, -.4, 0, 7); ctx.fill();
    ctx.strokeStyle = "rgba(255,255,255,.8)";
    ctx.lineWidth = 1.5;
    ctx.beginPath(); ctx.arc(x, y, rad, 0, 7); ctx.stroke();
    ctx.restore();
  }

  function background() {
    const sky = ctx.createLinearGradient(0, 0, 0, h * .55);
    sky.addColorStop(0, "#50c8f6");
    sky.addColorStop(1, "#e5fbf8");
    ctx.fillStyle = sky;
    ctx.fillRect(0, 0, w, h);

    clouds.forEach(drawCloud);

    ctx.save();
    ctx.translate(w * .84, h * .125);
    ctx.fillStyle = "#ffe16a";
    ctx.beginPath(); ctx.arc(0, 0, Math.min(w, h) * .052, 0, 7); ctx.fill();
    ctx.strokeStyle = "#ffe881";
    ctx.lineWidth = 3;
    for (let i = 0; i < 10; i++) {
      const a = i * Math.PI / 5;
      ctx.beginPath();
      ctx.moveTo(Math.cos(a) * 38, Math.sin(a) * 38);
      ctx.lineTo(Math.cos(a) * 48, Math.sin(a) * 48);
      ctx.stroke();
    }
    ctx.restore();

    ctx.fillStyle = "#8fc784";
    ctx.beginPath();
    ctx.moveTo(0, h * .30);
    for (let x = 0; x <= w + 50; x += 45) ctx.lineTo(x, h * (.24 + Math.sin(x * .027) * .025));
    ctx.lineTo(w, h * .53); ctx.lineTo(0, h * .53); ctx.fill();

    ctx.fillStyle = "#55b963";
    ctx.beginPath();
    ctx.moveTo(0, h * .37);
    for (let x = 0; x <= w + 50; x += 60) ctx.lineTo(x, h * (.31 + Math.sin(x * .04 + 1) * .025));
    ctx.lineTo(w, h * .62); ctx.lineTo(0, h * .62); ctx.fill();

    ctx.fillStyle = "#38a95a";
    ctx.fillRect(0, h * .4, w, h);

    const hor = h * .205, top = roadAt(hor), bottom = roadAt(h);
    ctx.fillStyle = "#243b4d";
    ctx.beginPath();
    ctx.moveTo(top.left, hor); ctx.lineTo(top.right, hor);
    ctx.lineTo(bottom.right, h); ctx.lineTo(bottom.left, h); ctx.fill();

    ctx.strokeStyle = "#f7f7e8";
    ctx.lineWidth = 5;
    ctx.beginPath();
    ctx.moveTo(top.left, hor); ctx.lineTo(bottom.left, h);
    ctx.moveTo(top.right, hor); ctx.lineTo(bottom.right, h);
    ctx.stroke();

    for (let i = -1; i < 14; i++) {
      const y = hor + ((i * 95 + roadOffset * .88) % (h - hor));
      if (y < hor || y > h) continue;
      const r = roadAt(y), len = 22 + r.t * 55;
      ctx.strokeStyle = "#ffe99a";
      ctx.lineWidth = 3 + r.t * 3;
      ctx.beginPath();
      ctx.moveTo(w / 2, y); ctx.lineTo(w / 2, Math.min(h, y + len)); ctx.stroke();
      drawTree(r.left - 23 * (.3 + r.t), y, .28 + r.t * .7);
      drawTree(r.right + 23 * (.3 + r.t), y, .28 + r.t * .7);
    }

    drawEarth();
  }

  /*
    共用的文字車身繪製器：
    中央深色標籤位在汽車車身「內部」，文字為白色粗體以保持高對比。
  */
  function drawLabeledVehicle(o, x, y, s, quiz = false) {
    const spec = vehicleSpec(o);
    const [a, b] = o.palette;
    const bw = spec.width, bh = spec.height;
    const top = -bh / 2, left = -bw / 2;
    const wheelW = clamp(bw * .18, 10, 20);
    const wheelH = clamp(bh * .38, 17, 31);
    const wheelY = bh * .10;
    const wheelX = bw / 2 - wheelW * .48;
    const windshieldW = bw * .48;
    const windshieldH = bh * .23;

    ctx.save();
    ctx.translate(x, y);
    ctx.scale(s, s);

    ctx.fillStyle = "rgba(0,0,0,.24)";
    ctx.beginPath();
    ctx.ellipse(0, bh * .56, bw * .48, Math.max(5, bh * .13), 0, 0, 7);
    ctx.fill();

    ctx.fillStyle = "#172433";
    roundRect(-wheelX - wheelW / 2, wheelY - wheelH / 2, wheelW, wheelH, wheelW * .3, "#172433");
    roundRect(wheelX - wheelW / 2, wheelY - wheelH / 2, wheelW, wheelH, wheelW * .3, "#172433");

    const gradient = ctx.createLinearGradient(left, top, -left, -top);
    gradient.addColorStop(0, b);
    gradient.addColorStop(.5, a);
    gradient.addColorStop(1, "#ffffff");

    ctx.lineWidth = quiz ? 3 : 2;
    roundRect(left, top, bw, bh, spec.radius, gradient, "rgba(255,255,255,.88)");
    ctx.stroke();

    ctx.fillStyle = "#d9f8ff";
    ctx.beginPath();
    ctx.moveTo(-windshieldW / 2, top + bh * .22);
    ctx.quadraticCurveTo(0, top - bh * .08, windshieldW / 2, top + bh * .22);
    ctx.lineTo(windshieldW * .40, top + bh * .42);
    ctx.lineTo(-windshieldW * .40, top + bh * .42);
    ctx.closePath();
    ctx.fill();

    /* 中央文字面板保留足夠內距，且不會移出車身。 */
    const panelY = bh * .14 - spec.panelH / 2;
    roundRect(-spec.panelW / 2, panelY, spec.panelW, spec.panelH, spec.panelH * .34, "rgba(8,24,54,.88)");
    ctx.fillStyle = "#ffffff";
    ctx.font = `900 ${spec.fontSize}px "Microsoft JhengHei", sans-serif`;
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(spec.label, 0, panelY + spec.panelH / 2 + .5);

    ctx.fillStyle = "#fff7a5";
    const lampW = clamp(bw * .17, 8, 18);
    const lampH = clamp(bh * .12, 5, 10);
    roundRect(left + bw * .13, top + bh * .76, lampW, lampH, 3);
    roundRect(-left - bw * .13 - lampW, top + bh * .76, lampW, lampH, 3);

    ctx.restore();
  }

  function drawOil(x, y, s) {
    ctx.save();
    ctx.translate(x, y);
    ctx.scale(s, s);
    ctx.fillStyle = "rgba(0,0,0,.2)";
    ctx.beginPath(); ctx.ellipse(0, 20, 19, 6, 0, 0, 7); ctx.fill();
    roundRect(-16, -24, 32, 48, 5, "#4a3027", "#211713");
    ctx.lineWidth = 3; ctx.stroke();
    ctx.fillStyle = "#d95242"; ctx.fillRect(-15, -8, 30, 12);
    ctx.fillStyle = "#ffdb57";
    ctx.font = "900 17px sans-serif";
    ctx.textAlign = "center";
    ctx.fillText("!", 0, 7);
    ctx.restore();
  }

  function drawPlayer() {
    const p = carPos(), s = p.scale * 1.17;
    ctx.save();
    ctx.translate(p.x, p.y);
    ctx.rotate(car.tilt);
    ctx.scale(s, s);

    const flame = 8 + Math.sin(elapsed * 18) * 4;
    ctx.fillStyle = "rgba(255,93,41,.8)";
    ctx.beginPath(); ctx.moveTo(-10,43); ctx.lineTo(0,43 + flame); ctx.lineTo(10,43); ctx.fill();
    ctx.fillStyle = "#ffe565";
    ctx.beginPath(); ctx.moveTo(-5,43); ctx.lineTo(0,43 + flame * .65); ctx.lineTo(5,43); ctx.fill();

    ctx.fillStyle = "rgba(0,0,0,.28)";
    ctx.beginPath(); ctx.ellipse(0, 35, 34, 13, 0, 0, 7); ctx.fill();

    roundRect(-32,-25,12,31,5,"#172532"); roundRect(20,-25,12,31,5,"#172532");
    roundRect(-32,16,12,31,5,"#172532"); roundRect(20,16,12,31,5,"#172532");

    const g = ctx.createLinearGradient(-28,-42,28,46);
    g.addColorStop(0,"#80f1b3"); g.addColorStop(.36,"#15b96b");
    g.addColorStop(.7,"#0875bc"); g.addColorStop(1,"#064e93");
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.moveTo(-23,38); ctx.lineTo(-29,4); ctx.lineTo(-18,-31);
    ctx.quadraticCurveTo(0,-53,18,-31); ctx.lineTo(29,4); ctx.lineTo(23,38);
    ctx.quadraticCurveTo(0,51,-23,38); ctx.fill();
    ctx.strokeStyle = "#d8fff0"; ctx.lineWidth = 2; ctx.stroke();

    ctx.fillStyle = "#c9f6ff";
    ctx.beginPath();
    ctx.moveTo(-13,-26); ctx.quadraticCurveTo(0,-39,13,-26);
    ctx.lineTo(11,-5); ctx.lineTo(-11,-5); ctx.fill();
    ctx.fillStyle = "rgba(43,129,184,.55)"; ctx.fillRect(-8,-23,16,12);

    ctx.fillStyle = "#fff9a9";
    roundRect(-18,-40,9,10,3); roundRect(9,-40,9,10,3);
    roundRect(-15,11,30,14,4,"#ffd94d");
    roundRect(-10,14,20,7,2,"#156da9");

    ctx.restore();
  }

  function draw() {
    background();

    objects.slice().sort((a, b) => a.y - b.y).forEach(o => {
      const r = roadAt(o.y);
      const x = r.left + (r.right - r.left) * o.lane;
      const scale = .35 + r.t * .98;
      if (o.type === "oil") drawOil(x, o.y, scale);
      else drawLabeledVehicle(o, x, o.y, scale * (o.type === "quiz" ? 1.06 : 1), o.type === "quiz");
    });

    drawPlayer();

    particles.forEach(p => {
      ctx.globalAlpha = Math.max(0, p.life / p.max);
      ctx.fillStyle = p.color;
      ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, 7); ctx.fill();
    });
    ctx.globalAlpha = 1;

    for (let i = 0; i < 3; i++) {
      ctx.fillStyle = i < hits ? "#ee4e49" : "rgba(255,255,255,.75)";
      ctx.beginPath(); ctx.arc(w - 25 - i * 20, h * .155, 7, 0, 7); ctx.fill();
    }
  }

  function loop(t) {
    if (!running) return;
    const dt = Math.min(.035, (t - last) / 1000 || 0);
    last = t;
    update(dt);
    draw();
    if (running) requestAnimationFrame(loop);
  }

  function start() {
    reset();
    el.overlay.classList.add("hidden");
    el.mission.textContent = "接住彩色能源車，避開污染油桶！";
    running = true;
    last = performance.now();
    requestAnimationFrame(loop);
  }

  function direction(dir, on) {
    keys[dir] = on;
  }

  addEventListener("keydown", e => {
    if (["ArrowLeft","a","A"].includes(e.key)) {
      e.preventDefault();
      direction("left", true);
    }
    if (["ArrowRight","d","D"].includes(e.key)) {
      e.preventDefault();
      direction("right", true);
    }
    if (e.key === " " && !running) start();
  });

  addEventListener("keyup", e => {
    if (["ArrowLeft","a","A"].includes(e.key)) direction("left", false);
    if (["ArrowRight","d","D"].includes(e.key)) direction("right", false);
  });

  [["leftBtn","left"],["rightBtn","right"]].forEach(([id, dir]) => {
    const b = $(id);
    b.addEventListener("pointerdown", e => {
      e.preventDefault();
      b.setPointerCapture?.(e.pointerId);
      direction(dir, true);
    });
    ["pointerup","pointercancel","pointerleave"].forEach(ev => {
      b.addEventListener(ev, () => direction(dir, false));
    });
  });

  el.start.addEventListener("click", start);

  addEventListener("resize", () => {
    resize();
    if (!running) draw();
  });

  document.addEventListener("visibilitychange", () => {
    if (document.hidden) keys.left = keys.right = false;
  });

  resize();
  draw();
})();
</script>
</body>
</html>
