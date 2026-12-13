<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>地球吸能賽車：守護任務</title>
<style>
  :root{
    --ink:#10243d;--green:#16a95d;--blue:#147dcc;--danger:#e84d4b;
    --gold:#ffd84f;--panel:rgba(255,255,255,.94);
  }
  *{box-sizing:border-box}
  html,body{margin:0;height:100%;overflow:hidden;background:#70d8fa;font-family:"Microsoft JhengHei",system-ui,sans-serif;color:var(--ink)}
  body{touch-action:none;user-select:none}
  #gameWrap{position:relative;width:min(100vw,820px);height:100vh;margin:auto;overflow:hidden;background:#70d8fa;box-shadow:0 0 45px rgba(0,30,75,.35)}
  canvas{display:block;width:100%;height:100%}

  #hud{
    position:absolute;z-index:5;top:max(9px,env(safe-area-inset-top));left:9px;right:9px;
    display:flex;justify-content:space-between;gap:6px;pointer-events:none
  }
  .stat{
    min-width:88px;padding:6px 8px;border:2px solid rgba(255,255,255,.92);border-radius:15px;
    background:var(--panel);box-shadow:0 3px 0 rgba(10,43,75,.15);font-size:11px;font-weight:900;text-align:center
  }
  .stat strong{display:block;font-size:18px;line-height:1.1}
  #shieldState{display:flex;justify-content:center;gap:3px;margin-top:3px;font-size:17px;line-height:19px}
  .shield.off{filter:grayscale(1);opacity:.28}
  #mission{
    position:absolute;z-index:5;top:88px;left:50%;width:min(calc(100% - 22px),620px);padding:8px 14px;
    transform:translateX(-50%);border:2px solid rgba(255,255,255,.4);border-radius:999px;
    background:rgba(7,35,67,.79);color:#fff;font-size:13px;font-weight:900;text-align:center;pointer-events:none
  }
  #feedback{
    position:absolute;z-index:8;top:142px;left:50%;padding:10px 18px;transform:translate(-50%,-12px) scale(.8);
    border-radius:18px;background:rgba(255,255,255,.96);box-shadow:0 7px 18px rgba(0,25,55,.25);
    color:#147644;font-size:clamp(21px,6vw,31px);font-weight:1000;white-space:nowrap;opacity:0;pointer-events:none;
    transition:opacity .12s,transform .12s
  }
  #feedback.show{opacity:1;transform:translate(-50%,0) scale(1)}
  #feedback.bad{color:#c33438;background:#fff1ef}

  #quiz{
    position:absolute;z-index:7;left:50%;bottom:95px;width:min(calc(100% - 24px),530px);padding:11px;
    transform:translateX(-50%);border:3px solid #fff;border-radius:18px;background:rgba(255,255,255,.97);
    box-shadow:0 8px 25px rgba(0,25,55,.28);text-align:center
  }
  #quizTitle{color:#743cc0;font-size:14px;font-weight:1000}
  #quizQuestion{margin:5px 0 9px;font-size:16px;font-weight:1000}
  #answers{display:flex;gap:7px}
  .answer{flex:1;min-height:39px;border:0;border-radius:11px;background:linear-gradient(135deg,#247fc8,#5a4bc7);color:#fff;font-size:14px;font-weight:1000;cursor:pointer}
  .answer:active{transform:scale(.97)}
  .hidden{display:none!important}

  #controls{
    position:absolute;z-index:10;bottom:max(15px,env(safe-area-inset-bottom));left:17px;right:17px;
    display:flex;justify-content:space-between
  }
  .controlBtn{
    width:78px;height:64px;border:3px solid rgba(255,255,255,.88);border-radius:22px;
    background:linear-gradient(145deg,rgba(29,98,149,.87),rgba(7,29,65,.84));color:#fff;
    box-shadow:0 5px 0 rgba(0,0,0,.2);font-size:30px;font-weight:1000;cursor:pointer;-webkit-tap-highlight-color:transparent
  }
  .controlBtn:active{transform:translateY(4px);box-shadow:0 1px 0 rgba(0,0,0,.2)}

  #overlay{
    position:absolute;z-index:20;inset:0;display:grid;place-items:center;padding:18px;
    background:linear-gradient(rgba(18,90,145,.48),rgba(2,20,43,.79))
  }
  .card{
    width:min(100%,470px);padding:23px 21px;border:3px solid rgba(255,255,255,.9);border-radius:29px;
    background:rgba(255,255,255,.96);box-shadow:0 18px 45px rgba(0,0,0,.32);text-align:center
  }
  .hero{font-size:51px;letter-spacing:2px}
  .card h1{margin:3px 0 9px;color:#146f49;font-size:clamp(27px,7vw,39px);line-height:1.16}
  .card p{margin:8px 0;line-height:1.56;font-weight:750}
  .tip{padding:9px;border-radius:13px;background:#e7f7ef;color:#176741;font-size:13px}
  #startBtn{
    width:100%;margin-top:14px;padding:14px;border:0;border-radius:15px;background:linear-gradient(135deg,#16a95b,#087fc4);
    box-shadow:0 5px 0 #096442;color:#fff;font-size:19px;font-weight:1000;cursor:pointer
  }
  #startBtn:active{transform:translateY(4px);box-shadow:0 1px 0 #096442}
  @media(max-height:600px){
    #mission{top:75px}.hero{font-size:42px}.card{padding:16px}.card p{margin:5px 0}
    #feedback{top:128px}
  }
</style>
</head>
<body>
<main id="gameWrap" aria-label="地球吸能賽車遊戲">
  <canvas id="gameCanvas" aria-label="遊戲畫面"></canvas>

  <section id="hud" aria-live="polite">
    <div class="stat">🏁 距離<strong id="distance">0 m</strong></div>
    <div class="stat">🌍 守護分數<strong id="score">0</strong></div>
    <div class="stat">🛡️ 地球防護<strong id="shieldText">3 / 3</strong><div id="shieldState">🌍🌍🌍</div></div>
  </section>

  <div id="mission">接住再生能源；避開非再生能源與炸彈！</div>
  <div id="feedback" aria-live="assertive"></div>

  <section id="quiz" class="hidden" aria-live="assertive">
    <div id="quizTitle">🚨 移動式大型題目車來了！</div>
    <div id="quizQuestion"></div>
    <div id="answers"></div>
  </section>

  <div id="controls" aria-label="遊戲控制">
    <button class="controlBtn" id="leftBtn" aria-label="向左移動">◀</button>
    <button class="controlBtn" id="rightBtn" aria-label="向右移動">▶</button>
  </div>

  <section id="overlay">
    <div class="card">
      <div class="hero">🌍 ✨ 🏎️</div>
      <h1 id="overlayTitle">地球吸能賽車<br>守護任務</h1>
      <p id="overlayText">操控地球能量車，吸收乾淨的再生能源！<br>每次危險碰撞都會讓地球受損。</p>
      <p class="tip">✅ 接住再生能源車：立刻 +20 分<br>⚠️ 避開非再生能源車與炸彈：扣分且少 1 次防護<br>地球共有 3 次防護機會；歸零任務失敗。<br>電腦：← → 或 A D　手機：按住方向按鈕</p>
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
    document.body.innerHTML = "<p style='padding:2rem;font-family:sans-serif'>抱歉，您的瀏覽器不支援 Canvas 遊戲。</p>";
    return;
  }

  const el = {
    overlay:$("overlay"), title:$("overlayTitle"), text:$("overlayText"), start:$("startBtn"),
    distance:$("distance"), score:$("score"), shieldText:$("shieldText"), shieldState:$("shieldState"),
    mission:$("mission"), feedback:$("feedback"), quiz:$("quiz"), question:$("quizQuestion"), answers:$("answers")
  };

  let w = 0, h = 0, dpr = 1, running = false, last = 0;
  let elapsed = 0, distance = 0, score = 0, shields = 3, roadOffset = 0;
  let spawnTimer = .55, nextQuiz = 1000, activeQuiz = null, feedbackTimer = null;
  let objects = [], particles = [], clouds = [], absorbPulse = 0, dangerShake = 0, destroyFlash = 0;
  const keys = {left:false,right:false};
  const car = {x:.5,y:.80,tilt:0};

  const palettes = [
    ["#ec455b","#ff9763"],["#ff761e","#ffc44d"],["#e6bc1e","#fff17b"],["#19b966","#88ea60"],
    ["#16bfc8","#77f1ef"],["#2879d8","#75b5ff"],["#704bd5","#ba90ff"],["#e74a9a","#ffa1ce"]
  ];

  /* renewable 欄位明確區分：只有再生能源可以安全吸收。 */
  const energyVehicles = [
    {label:"太陽能",renewable:true},{label:"風力能",renewable:true},{label:"水力能",renewable:true},
    {label:"地熱能",renewable:true},{label:"生質能",renewable:true},{label:"海洋能",renewable:true},
    {label:"煤炭",renewable:false},{label:"石油",renewable:false},{label:"天然氣",renewable:false},{label:"核能",renewable:false}
  ];

  function clamp(n,min,max){ return Math.max(min,Math.min(max,n)); }

  function resize() {
    const r = canvas.getBoundingClientRect();
    dpr = Math.min(window.devicePixelRatio || 1,2);
    w = Math.max(320,r.width); h = Math.max(480,r.height);
    canvas.width = w*dpr; canvas.height = h*dpr;
    ctx.setTransform(dpr,0,0,dpr,0,0);
    car.y = h < 590 ? .76 : .80;
    clouds = Array.from({length:7},(_,i) => ({x:(i*167)%w,y:24+i*43,s:.46+(i%3)*.17,sp:4+i%4}));
  }

  function roadAt(y) {
    const horizon = h*.205, t = clamp((y-horizon)/(h-horizon),0,1);
    const half = w*(.105+t*.40);
    return {left:w/2-half,right:w/2+half,t};
  }

  /* 文字比舊版大約 140%，且車身寬度依實際文字寬度調整。 */
  function vehicleSpec(o) {
    const quiz = o.type === "quiz";
    const label = o.label || "能源";
    const fontSize = quiz ? 25 : (label.length >= 4 ? 17 : 20);
    ctx.save();
    ctx.font = `1000 ${fontSize}px "Microsoft JhengHei",sans-serif`;
    const textWidth = ctx.measureText(label).width;
    ctx.restore();
    const bodyW = clamp(textWidth + (quiz ? 38 : 30),quiz ? 125 : 66,quiz ? 220 : 155);
    const bodyH = quiz ? 91 : 62;
    const labelW = clamp(textWidth+24,bodyW*.88,Math.min(w*.72,textWidth+34));
    return {label,fontSize,textWidth,bodyW,bodyH,labelW,labelH:fontSize+14,radius:bodyH*.22};
  }

  function hud() {
    el.distance.textContent = Math.floor(distance)+" m";
    el.score.textContent = score;
    el.shieldText.textContent = `${shields} / 3`;
    el.shieldState.innerHTML = [0,1,2].map(i => `<span class="shield ${i >= shields ? "off" : ""}">🌍</span>`).join("");
  }

  function message(text,ms=1300) {
    el.mission.textContent = text;
    clearTimeout(message.timer);
    message.timer = setTimeout(() => {
      if (running) el.mission.textContent = shields === 1 ? "⚠️ 地球瀕危！避開非再生能源與炸彈！" : "接住再生能源；避開非再生能源與炸彈！";
    },ms);
  }

  function feedback(text,bad=false) {
    clearTimeout(feedbackTimer);
    el.feedback.textContent = text;
    el.feedback.className = bad ? "show bad" : "show";
    feedbackTimer = setTimeout(() => el.feedback.className="",1050);
  }

  function burst(x,y,color,count=15,toCenter=false) {
    const cp = carPos();
    for(let i=0;i<count;i++){
      const angle = Math.random()*Math.PI*2;
      particles.push({
        x,y,vx:toCenter ? (cp.x-x)*(.9+Math.random()*.5) : Math.cos(angle)*(55+Math.random()*180),
        vy:toCenter ? (cp.y-y)*(.9+Math.random()*.5) : Math.sin(angle)*(55+Math.random()*180),
        life:.45+Math.random()*.55,max:1,color,size:2+Math.random()*5,center:toCenter
      });
    }
  }

  function spawn() {
    const n = Math.random(), lane=.16+Math.random()*.68;
    if(n < .77) {
      const info = energyVehicles[Math.floor(Math.random()*energyVehicles.length)];
      objects.push({type:"energy",label:info.label,renewable:info.renewable,lane,y:h*.205,palette:palettes[Math.floor(Math.random()*palettes.length)]});
    } else {
      objects.push({type:"bomb",label:"炸彈",lane,y:h*.205,palette:["#3a3342","#785b72"]});
    }
  }

  function carPos() {
    const r=roadAt(car.y*h);
    return {x:r.left+(r.right-r.left)*car.x,y:car.y*h,scale:clamp(w/520,.88,1.28)};
  }

  function reset() {
    elapsed=distance=score=roadOffset=0; shields=3; spawnTimer=.45; nextQuiz=1000;
    objects=[];particles=[];activeQuiz=null;absorbPulse=0;dangerShake=0;destroyFlash=0;
    car.x=.5;car.tilt=0;
    el.quiz.classList.add("hidden"); hud();
  }

  function startQuiz() {
    const questions = [
      {q:"哪一項是再生能源，可以讓地球安全吸收？",a:["太陽能","煤炭"],ok:0},
      {q:"風力發電最需要什麼？",a:["流動的風","燃燒石油"],ok:0},
      {q:"看到炸彈時，正確做法是？",a:["避開它","接住它"],ok:0}
    ];
    activeQuiz=questions[Math.floor(Math.random()*questions.length)];
    el.question.textContent=activeQuiz.q; el.answers.innerHTML="";
    activeQuiz.a.forEach((answer,i)=>{
      const b=document.createElement("button");
      b.className="answer"; b.textContent=answer;
      b.addEventListener("click",()=>answerQuiz(i));
      el.answers.appendChild(b);
    });
    el.quiz.classList.remove("hidden");
    objects.push({type:"quiz",label:"能源快問",lane:.5,y:h*.205,palette:palettes[Math.floor(Math.random()*palettes.length)]});
    message("🚨 大型題目車正在移動，賽道不會暫停！",1700);
  }

  function answerQuiz(index) {
    if(!activeQuiz)return;
    if(index===activeQuiz.ok) {
      score+=120; feedback("🎉 答對！＋120",false); burst(w/2,h*.62,"#ffd84d",24);
    } else {
      score=Math.max(0,score-15); feedback("再想想！−15",true); burst(w/2,h*.62,"#e84d4b",16);
    }
    activeQuiz=null; el.quiz.classList.add("hidden"); hud();
  }

  function damage(kind,x,y) {
    shields--; dangerShake=.7;
    const penalty=kind==="bomb" ? 30 : 20;
    score=Math.max(0,score-penalty);
    burst(x,y,"#494047",25);
    feedback(kind==="bomb" ? `💥 炸彈！−${penalty}` : `⚠️ 危險！非再生能源 −${penalty}`,true);
    if(shields===2) message("地球出現灰霧與小裂痕！還有 2 次防護。",1500);
    else if(shields===1) message("⚠️ 地球瀕危！只剩最後 1 次防護！",1700);
    hud();
    if(shields<=0) {
      destroyFlash=1;
      setTimeout(()=>end(),240);
    }
  }

  function collect(o,x,y) {
    score+=20; absorbPulse=1;
    burst(x,y,"#55f6b7",24,true);
    burst(carPos().x,carPos().y,"#5fe6ff",15);
    feedback("✨ 答對！＋20",false);
    message(`成功吸收 ${o.label}，這是再生能源！`,1100);
    hud();
  }

  function end() {
    if(!running)return;
    running=false;keys.left=keys.right=false;activeQuiz=null;el.quiz.classList.add("hidden");
    el.title.textContent="地球防護耗盡！";
    el.text.innerHTML=`地球承受了太多危險能源。<br>你前進了 <b>${Math.floor(distance)} 公尺</b>，最終獲得 <b>${score} 守護分數</b>。<br><br>記住：接住再生能源，避開非再生能源與炸彈！`;
    el.start.textContent="再玩一次";
    el.overlay.classList.remove("hidden");
  }

  function update(dt) {
    elapsed+=dt;
    const speed=240+Math.min(210,elapsed*5);
    distance+=speed*dt*.052; roadOffset+=speed*dt;
    absorbPulse=Math.max(0,absorbPulse-dt*1.9);
    dangerShake=Math.max(0,dangerShake-dt);
    destroyFlash=Math.max(0,destroyFlash-dt*3);

    const steer=(keys.left?-1:0)+(keys.right?1:0);
    car.x=clamp(car.x+steer*dt*.74,.075,.925);
    car.tilt+=(steer*.25-car.tilt)*Math.min(1,dt*10);

    spawnTimer-=dt;
    if(spawnTimer<=0){spawn();spawnTimer=Math.max(.38,1.02-elapsed*.007)+Math.random()*.28;}
    if(score>=nextQuiz){startQuiz();nextQuiz+=1000;}

    const cp=carPos(), playerW=29*cp.scale, playerH=39*cp.scale;
    for(let i=objects.length-1;i>=0;i--){
      const o=objects[i]; o.y+=speed*dt;
      const r=roadAt(o.y),x=r.left+(r.right-r.left)*o.lane,scale=.35+r.t*.98;
      if(o.y>h+180){objects.splice(i,1);continue;}
      if(o.type==="quiz")continue;
      const spec=o.type==="bomb"?{bodyW:40,bodyH:48}:vehicleSpec(o);
      const halfW=spec.bodyW*scale*.46,halfH=spec.bodyH*scale*.45;
      if(Math.abs(x-cp.x)<playerW+halfW && Math.abs(o.y-cp.y)<playerH+halfH){
        if(o.type==="energy"&&o.renewable)collect(o,x,o.y);
        else damage(o.type==="bomb"?"bomb":"nonrenewable",x,o.y);
        objects.splice(i,1);
      }
    }

    for(let i=particles.length-1;i>=0;i--){
      const p=particles[i];p.life-=dt;p.x+=p.vx*dt;p.y+=p.vy*dt;
      if(!p.center)p.vy+=85*dt;
      if(p.life<=0)particles.splice(i,1);
    }
    hud();
  }

  function roundRect(x,y,ww,hh,r,fill,stroke) {
    const radius=Math.min(r,ww/2,hh/2);
    ctx.beginPath();
    if(ctx.roundRect)ctx.roundRect(x,y,ww,hh,radius);
    else {ctx.moveTo(x+radius,y);ctx.arcTo(x+ww,y,x+ww,y+hh,radius);ctx.arcTo(x+ww,y+hh,x,y+hh,radius);ctx.arcTo(x,y+hh,x,y,radius);ctx.closePath();}
    if(fill){ctx.fillStyle=fill;ctx.fill();}
    if(stroke){ctx.strokeStyle=stroke;ctx.stroke();}
  }

  function drawCloud(c) {
    ctx.save();ctx.globalAlpha=.72;
    ctx.translate((c.x-roadOffset*c.sp*.002)%(w+150)-70,c.y);ctx.scale(c.s,c.s);ctx.fillStyle="#fff";
    [[0,8,25],[24,0,32],[55,11,23],[-25,15,18]].forEach(a=>{ctx.beginPath();ctx.arc(a[0],a[1],a[2],0,7);ctx.fill();});
    ctx.fillRect(-27,12,83,25);ctx.restore();
  }

  function drawTree(x,y,s) {
    ctx.fillStyle="#744929";ctx.fillRect(x-3*s,y,6*s,19*s);
    ctx.fillStyle="#147b42";ctx.beginPath();ctx.arc(x,y-9*s,16*s,0,7);ctx.fill();
    ctx.fillStyle="#43ba5f";ctx.beginPath();ctx.arc(x-6*s,y-14*s,8*s,0,7);ctx.fill();
  }

  function background() {
    const sky=ctx.createLinearGradient(0,0,0,h*.55);sky.addColorStop(0,"#4bc7f5");sky.addColorStop(1,"#e7fcf8");
    ctx.fillStyle=sky;ctx.fillRect(0,0,w,h); clouds.forEach(drawCloud);

    ctx.save();ctx.translate(w*.84,h*.125);ctx.fillStyle="#ffe168";ctx.beginPath();ctx.arc(0,0,Math.min(w,h)*.052,0,7);ctx.fill();
    ctx.strokeStyle="#ffe987";ctx.lineWidth=3;
    for(let i=0;i<10;i++){const a=i*Math.PI/5;ctx.beginPath();ctx.moveTo(Math.cos(a)*38,Math.sin(a)*38);ctx.lineTo(Math.cos(a)*48,Math.sin(a)*48);ctx.stroke();}
    ctx.restore();

    ctx.fillStyle="#91c987";ctx.beginPath();ctx.moveTo(0,h*.30);
    for(let x=0;x<=w+50;x+=45)ctx.lineTo(x,h*(.24+Math.sin(x*.027)*.025));
    ctx.lineTo(w,h*.53);ctx.lineTo(0,h*.53);ctx.fill();
    ctx.fillStyle="#3aaa59";ctx.fillRect(0,h*.4,w,h);

    const hor=h*.205,top=roadAt(hor),bottom=roadAt(h);
    ctx.fillStyle="#253c4e";ctx.beginPath();ctx.moveTo(top.left,hor);ctx.lineTo(top.right,hor);ctx.lineTo(bottom.right,h);ctx.lineTo(bottom.left,h);ctx.fill();
    ctx.strokeStyle="#f8f8e9";ctx.lineWidth=5;ctx.beginPath();ctx.moveTo(top.left,hor);ctx.lineTo(bottom.left,h);ctx.moveTo(top.right,hor);ctx.lineTo(bottom.right,h);ctx.stroke();

    for(let i=-1;i<14;i++){
      const y=hor+((i*95+roadOffset*.88)%(h-hor));if(y<hor||y>h)continue;
      const r=roadAt(y),len=22+r.t*55;ctx.strokeStyle="#ffe99b";ctx.lineWidth=3+r.t*3;
      ctx.beginPath();ctx.moveTo(w/2,y);ctx.lineTo(w/2,Math.min(h,y+len));ctx.stroke();
      drawTree(r.left-23*(.3+r.t),y,.28+r.t*.7);drawTree(r.right+23*(.3+r.t),y,.28+r.t*.7);
    }
  }

  /* 車身純粹是車身；清楚的大型文字標籤固定繪製在車子正下方。 */
  function drawLabeledVehicle(o,x,y,s,quiz=false) {
    const spec=vehicleSpec(o),bw=spec.bodyW,bh=spec.bodyH,left=-bw/2,top=-bh/2;
    const [a,b]=o.palette;
    ctx.save();ctx.translate(x,y);ctx.scale(s,s);
    ctx.fillStyle="rgba(0,0,0,.22)";ctx.beginPath();ctx.ellipse(0,bh*.55,bw*.48,bh*.13,0,0,7);ctx.fill();

    const wheelW=clamp(bw*.17,10,20),wheelH=clamp(bh*.35,17,30),wheelX=bw/2-wheelW*.46;
    roundRect(-wheelX-wheelW/2,bh*.04,wheelW,wheelH,5,"#172533");
    roundRect(wheelX-wheelW/2,bh*.04,wheelW,wheelH,5,"#172533");

    const g=ctx.createLinearGradient(left,top,-left,-top);g.addColorStop(0,b);g.addColorStop(.55,a);g.addColorStop(1,"#fff");
    ctx.lineWidth=quiz?3:2;roundRect(left,top,bw,bh,spec.radius,g,"rgba(255,255,255,.9)");ctx.stroke();

    ctx.fillStyle="#d5f8ff";ctx.beginPath();
    ctx.moveTo(-bw*.25,top+bh*.29);ctx.quadraticCurveTo(0,top-bh*.07,bw*.25,top+bh*.29);
    ctx.lineTo(bw*.19,top+bh*.46);ctx.lineTo(-bw*.19,top+bh*.46);ctx.closePath();ctx.fill();
    ctx.fillStyle="#fff7a6";roundRect(left+bw*.13,top+bh*.75,bw*.16,bh*.12,3);roundRect(-left-bw*.29,top+bh*.75,bw*.16,bh*.12,3);

    const labelY=bh*.61;
    ctx.shadowColor="rgba(0,0,0,.8)";ctx.shadowBlur=4;ctx.shadowOffsetY=2;
    roundRect(-spec.labelW/2,labelY,spec.labelW,spec.labelH,spec.labelH*.34,"rgba(6,24,53,.93)","#fff");
    ctx.lineWidth=1.5;ctx.stroke();ctx.shadowColor="transparent";
    ctx.fillStyle="#fff";ctx.font=`1000 ${spec.fontSize}px "Microsoft JhengHei",sans-serif`;ctx.textAlign="center";ctx.textBaseline="middle";
    ctx.fillText(spec.label,0,labelY+spec.labelH/2+.5);
    ctx.restore();
  }

  function drawBomb(o,x,y,s) {
    ctx.save();ctx.translate(x,y);ctx.scale(s,s);
    ctx.fillStyle="rgba(0,0,0,.25)";ctx.beginPath();ctx.ellipse(0,23,21,7,0,0,7);ctx.fill();
    ctx.fillStyle="#32303c";ctx.beginPath();ctx.arc(0,0,23,0,7);ctx.fill();
    ctx.strokeStyle="#13121a";ctx.lineWidth=3;ctx.stroke();
    ctx.fillStyle="#e75848";ctx.beginPath();ctx.arc(-7,-5,6,0,7);ctx.fill();
    ctx.strokeStyle="#38302a";ctx.lineWidth=6;ctx.beginPath();ctx.moveTo(11,-17);ctx.quadraticCurveTo(19,-32,31,-25);ctx.stroke();
    ctx.fillStyle="#ffdc55";ctx.beginPath();ctx.arc(32,-27,5,0,7);ctx.fill();
    const fs=18,labelY=31,labelW=68,labelH=fs+13;
    roundRect(-labelW/2,labelY,labelW,labelH,8,"rgba(65,15,23,.94)","#fff");ctx.lineWidth=1.5;ctx.stroke();
    ctx.fillStyle="#fff";ctx.font=`1000 ${fs}px "Microsoft JhengHei",sans-serif`;ctx.textAlign="center";ctx.textBaseline="middle";ctx.fillText("炸彈",0,labelY+labelH/2);
    ctx.restore();
  }

  /* 玩家是地球車艙：前方光圈吸收能源；依防護次數呈現明顯惡化。 */
  function drawPlayer() {
    const p=carPos(),s=p.scale*1.14;
    ctx.save();ctx.translate(p.x,p.y);
    if(dangerShake>0&&shields<=1)ctx.translate((Math.random()-.5)*7,(Math.random()-.5)*4);
    ctx.rotate(car.tilt);ctx.scale(s,s);

    const pulse=absorbPulse;
    if(pulse>0){
      ctx.globalAlpha=pulse*.7;ctx.strokeStyle="#53ffe3";ctx.lineWidth=5+8*pulse;
      ctx.beginPath();ctx.arc(0,-2,48+pulse*20,0,7);ctx.stroke();
      ctx.strokeStyle="#63cfff";ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,-2,61-pulse*12,0,7);ctx.stroke();ctx.globalAlpha=1;
    }

    ctx.strokeStyle=shields===3?"#7effc6":shields===2?"#d7ddba":"#eea85f";
    ctx.globalAlpha=.78;ctx.lineWidth=6;ctx.beginPath();ctx.ellipse(0,0,48,23,-.45,0,7);ctx.stroke();ctx.globalAlpha=1;

    ctx.fillStyle="rgba(0,0,0,.27)";ctx.beginPath();ctx.ellipse(0,36,37,12,0,0,7);ctx.fill();
    roundRect(-37,-8,13,33,5,"#172532");roundRect(24,-8,13,33,5,"#172532");

    const earthGrad=ctx.createRadialGradient(-10,-18,3,0,0,37);
    if(shields===3){earthGrad.addColorStop(0,"#75e9ff");earthGrad.addColorStop(.55,"#208fe1");earthGrad.addColorStop(1,"#07579d");}
    else if(shields===2){earthGrad.addColorStop(0,"#96c9d2");earthGrad.addColorStop(.58,"#527f93");earthGrad.addColorStop(1,"#34485c");}
    else {earthGrad.addColorStop(0,"#cb9a63");earthGrad.addColorStop(.56,"#9b5945");earthGrad.addColorStop(1,"#552f36");}
    ctx.fillStyle=earthGrad;ctx.beginPath();ctx.arc(0,0,35,0,7);ctx.fill();
    ctx.strokeStyle="#e5fff7";ctx.lineWidth=2;ctx.stroke();

    ctx.fillStyle=shields===3?"#4bd566":shields===2?"#7b9d69":"#967e50";
    ctx.beginPath();ctx.ellipse(-12,-10,12,18,.45,0,7);ctx.fill();
    ctx.beginPath();ctx.ellipse(13,10,13,8,-.45,0,7);ctx.fill();
    ctx.beginPath();ctx.ellipse(5,-22,8,6,0,0,7);ctx.fill();

    if(shields<=2){
      ctx.strokeStyle=shields===1?"#391f25":"#51606b";ctx.lineWidth=2;
      ctx.beginPath();ctx.moveTo(-8,-29);ctx.lineTo(-2,-12);ctx.lineTo(-9,-3);ctx.lineTo(2,12);ctx.stroke();
      ctx.globalAlpha=.3+(shields===1?.3:0);ctx.fillStyle="#707078";
      for(let i=0;i<(shields===1?7:3);i++){ctx.beginPath();ctx.arc(-25+i*8,-38-i*5,7+i%3*3,0,7);ctx.fill();}
      ctx.globalAlpha=1;
    }
    if(shields===1){
      ctx.fillStyle="#fff0a0";ctx.font="1000 12px sans-serif";ctx.textAlign="center";ctx.fillText("!",0,5);
    }

    /* 吸收入口：車頭的金色光圈與朝向地球的能量光。 */
    ctx.strokeStyle=pulse>0?"#aaffdf":"#ffe66a";ctx.lineWidth=4;ctx.beginPath();ctx.ellipse(0,38,23,8,0,0,7);ctx.stroke();
    ctx.fillStyle="#dffff3";ctx.globalAlpha=.7;ctx.beginPath();ctx.moveTo(-12,31);ctx.lineTo(0,48);ctx.lineTo(12,31);ctx.closePath();ctx.fill();ctx.globalAlpha=1;

    ctx.restore();

    if(shields===1){
      ctx.save();ctx.fillStyle="rgba(104,17,19,.9)";ctx.font="1000 15px Microsoft JhengHei";ctx.textAlign="center";ctx.fillText("⚠ 地球瀕危",p.x,p.y+70*s);ctx.restore();
    }
  }

  function draw() {
    background();
    objects.slice().sort((a,b)=>a.y-b.y).forEach(o=>{
      const r=roadAt(o.y),x=r.left+(r.right-r.left)*o.lane,s=.35+r.t*.98;
      if(o.type==="bomb")drawBomb(o,x,o.y,s);
      else drawLabeledVehicle(o,x,o.y,s*(o.type==="quiz"?1.08:1),o.type==="quiz");
    });
    drawPlayer();

    particles.forEach(p=>{
      ctx.globalAlpha=Math.max(0,p.life/p.max);ctx.fillStyle=p.color;ctx.beginPath();ctx.arc(p.x,p.y,p.size,0,7);ctx.fill();
    });
    ctx.globalAlpha=1;
    if(destroyFlash>0){ctx.fillStyle=`rgba(255,85,65,${destroyFlash*.55})`;ctx.fillRect(0,0,w,h);}
  }

  function loop(t) {
    if(!running)return;
    const dt=Math.min(.035,(t-last)/1000||0);last=t;
    update(dt);draw();
    if(running)requestAnimationFrame(loop);
  }

  function start() {
    reset();el.overlay.classList.add("hidden");
    el.mission.textContent="接住再生能源；避開非再生能源與炸彈！";
    running=true;last=performance.now();requestAnimationFrame(loop);
  }

  function setDirection(dir,on){keys[dir]=on;}

  addEventListener("keydown",e=>{
    if(["ArrowLeft","a","A"].includes(e.key)){e.preventDefault();setDirection("left",true);}
    if(["ArrowRight","d","D"].includes(e.key)){e.preventDefault();setDirection("right",true);}
    if(e.key===" "&&!running)start();
  });
  addEventListener("keyup",e=>{
    if(["ArrowLeft","a","A"].includes(e.key))setDirection("left",false);
    if(["ArrowRight","d","D"].includes(e.key))setDirection("right",false);
  });

  [["leftBtn","left"],["rightBtn","right"]].forEach(([id,dir])=>{
    const button=$(id);
    button.addEventListener("pointerdown",e=>{e.preventDefault();button.setPointerCapture?.(e.pointerId);setDirection(dir,true);});
    ["pointerup","pointercancel","pointerleave"].forEach(eventName=>button.addEventListener(eventName,()=>setDirection(dir,false)));
  });

  el.start.addEventListener("click",start);
  addEventListener("resize",()=>{resize();if(!running)draw();});
  document.addEventListener("visibilitychange",()=>{if(document.hidden)keys.left=keys.right=false;});

  resize();hud();draw();
})();
</script>
</body>
</html>
