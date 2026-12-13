<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>地球吸能賽車：守護任務</title>
<style>
  :root{
    --ink:#10243d; --green:#16a95d; --blue:#147dcc; --danger:#e84d4b;
    --gold:#ffd84f; --panel:rgba(255,255,255,.95);
  }
  *{box-sizing:border-box}
  html,body{
    margin:0;height:100%;overflow:hidden;background:#70d8fa;
    font-family:"Microsoft JhengHei",system-ui,sans-serif;color:var(--ink)
  }
  body{touch-action:none;user-select:none}
  button{font-family:inherit}
  #gameWrap{
    position:relative;width:min(100vw,820px);height:100vh;margin:auto;overflow:hidden;
    background:#70d8fa;box-shadow:0 0 45px rgba(0,30,75,.35)
  }
  canvas{display:block;width:100%;height:100%}

  #hud{
    position:absolute;z-index:5;top:max(9px,env(safe-area-inset-top));left:9px;right:9px;
    display:flex;justify-content:space-between;gap:6px;pointer-events:none
  }
  .stat{
    min-width:82px;padding:6px 8px;border:2px solid rgba(255,255,255,.92);border-radius:15px;
    background:var(--panel);box-shadow:0 3px 0 rgba(10,43,75,.15);
    font-size:11px;font-weight:900;text-align:center
  }
  .stat strong{display:block;font-size:18px;line-height:1.1}
  #shieldState{display:flex;justify-content:center;gap:2px;margin-top:3px;font-size:16px;line-height:18px}
  .shield.off{filter:grayscale(1);opacity:.25}

  #pauseBtn{
    position:absolute;z-index:12;top:max(11px,env(safe-area-inset-top));right:11px;
    min-width:86px;padding:8px 10px;border:2px solid #fff;border-radius:14px;
    background:linear-gradient(135deg,#203c63,#0b203e);color:#fff;
    box-shadow:0 3px 0 rgba(0,0,0,.25);font-size:13px;font-weight:1000;cursor:pointer
  }
  #pauseBtn:active{transform:translateY(3px);box-shadow:none}
  #pauseBtn.hidden{display:none}

  #mission{
    position:absolute;z-index:5;top:88px;left:50%;width:min(calc(100% - 22px),620px);padding:8px 14px;
    transform:translateX(-50%);border:2px solid rgba(255,255,255,.4);border-radius:999px;
    background:rgba(7,35,67,.79);color:#fff;font-size:13px;font-weight:900;text-align:center;pointer-events:none
  }
  #feedback{
    position:absolute;z-index:14;top:142px;left:50%;padding:10px 18px;transform:translate(-50%,-12px) scale(.8);
    border-radius:18px;background:rgba(255,255,255,.96);box-shadow:0 7px 18px rgba(0,25,55,.25);
    color:#147644;font-size:clamp(21px,6vw,31px);font-weight:1000;white-space:nowrap;opacity:0;pointer-events:none;
    transition:opacity .12s,transform .12s
  }
  #feedback.show{opacity:1;transform:translate(-50%,0) scale(1)}
  #feedback.bad{color:#c33438;background:#fff1ef}

  #quiz{
    position:absolute;z-index:15;left:50%;bottom:94px;width:min(calc(100% - 24px),550px);padding:13px;
    transform:translateX(-50%);border:3px solid #fff;border-radius:18px;background:rgba(255,255,255,.98);
    box-shadow:0 8px 25px rgba(0,25,55,.28);text-align:center
  }
  #quizTitle{color:#743cc0;font-size:15px;font-weight:1000}
  #quizQuestion{margin:6px 0 10px;font-size:17px;font-weight:1000}
  #answers{display:flex;gap:8px}
  .answer{
    flex:1;min-height:43px;border:0;border-radius:11px;background:linear-gradient(135deg,#247fc8,#5a4bc7);
    color:#fff;font-size:15px;font-weight:1000;cursor:pointer
  }
  .answer:active{transform:scale(.97)}
  .hidden{display:none!important}

  #controls{
    position:absolute;z-index:10;bottom:max(15px,env(safe-area-inset-bottom));left:17px;right:17px;
    display:flex;justify-content:space-between
  }
  .controlBtn{
    width:78px;height:64px;border:3px solid rgba(255,255,255,.88);border-radius:22px;
    background:linear-gradient(145deg,rgba(29,98,149,.87),rgba(7,29,65,.84));color:#fff;
    box-shadow:0 5px 0 rgba(0,0,0,.2);font-size:30px;font-weight:1000;cursor:pointer;
    -webkit-tap-highlight-color:transparent
  }
  .controlBtn:active{transform:translateY(4px);box-shadow:0 1px 0 rgba(0,0,0,.2)}

  #pauseOverlay{
    position:absolute;z-index:18;inset:0;display:grid;place-items:center;padding:20px;
    background:rgba(4,22,47,.58);backdrop-filter:blur(2px)
  }
  .pauseCard{
    width:min(100%,410px);padding:26px;border:3px solid rgba(255,255,255,.9);border-radius:28px;
    background:rgba(255,255,255,.96);box-shadow:0 18px 45px rgba(0,0,0,.32);text-align:center
  }
  .pauseCard h2{margin:5px 0;color:#174b82;font-size:32px}
  .pauseCard p{margin:8px 0;font-size:17px;font-weight:800;line-height:1.55}
  #resumeBtn{
    width:100%;margin-top:10px;padding:13px;border:0;border-radius:15px;background:linear-gradient(135deg,#16a95b,#087fc4);
    color:#fff;font-size:19px;font-weight:1000;cursor:pointer
  }

  #overlay{
    position:absolute;z-index:25;inset:0;display:grid;place-items:center;padding:14px;
    overflow:auto;background:linear-gradient(rgba(18,90,145,.48),rgba(2,20,43,.79))
  }
  .card{
    width:min(100%,570px);margin:auto;padding:24px 22px;border:3px solid rgba(255,255,255,.9);border-radius:29px;
    background:rgba(255,255,255,.97);box-shadow:0 18px 45px rgba(0,0,0,.32);text-align:center
  }
  .hero{font-size:50px;letter-spacing:2px}
  .card h1{margin:4px 0 12px;color:#146f49;font-size:clamp(29px,7vw,42px);line-height:1.16}
  .introLead{margin:8px 0 14px;font-size:20px;line-height:1.55;font-weight:900}
  .rules{
    display:grid;gap:9px;text-align:left
  }
  .rule{
    padding:10px 12px;border-radius:15px;background:#eaf7f0;color:#174e39;
    font-size:18px;line-height:1.48;font-weight:900
  }
  .rule:nth-child(2){background:#fff3e9;color:#713a24}
  .rule:nth-child(3){background:#eaf3ff;color:#244e78}
  .rule:nth-child(4){background:#f1ebff;color:#493176}
  #startBtn{
    width:100%;margin-top:15px;padding:15px;border:0;border-radius:15px;background:linear-gradient(135deg,#16a95b,#087fc4);
    box-shadow:0 5px 0 #096442;color:#fff;font-size:21px;font-weight:1000;cursor:pointer
  }
  #startBtn:active{transform:translateY(4px);box-shadow:0 1px 0 #096442}
  @media(max-height:690px){
    .card{padding:15px 18px}
    .hero{font-size:39px}
    .card h1{font-size:29px;margin:2px 0 6px}
    .introLead{font-size:16px;margin:4px 0 7px}
    .rules{gap:5px}
    .rule{padding:6px 9px;font-size:14px;line-height:1.35}
    #startBtn{margin-top:9px;padding:11px;font-size:18px}
  }
  @media(max-width:430px){
    .stat{min-width:72px;padding:5px;font-size:10px}
    .stat strong{font-size:16px}
    #pauseBtn{min-width:auto;padding:8px;font-size:12px}
    #mission{top:84px;font-size:12px}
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
  <button id="pauseBtn" class="hidden" aria-label="暫停遊戲">⏸ 暫停</button>

  <div id="mission">接住再生能源；避開非再生能源與炸彈！</div>
  <div id="feedback" aria-live="assertive"></div>

  <section id="quiz" class="hidden" aria-live="assertive">
    <div id="quizTitle">🚨 移動式大型題目車來了！遊戲不暫停</div>
    <div id="quizQuestion"></div>
    <div id="answers"></div>
  </section>

  <div id="controls" aria-label="遊戲控制">
    <button class="controlBtn" id="leftBtn" aria-label="向左移動">◀</button>
    <button class="controlBtn" id="rightBtn" aria-label="向右移動">▶</button>
  </div>

  <section id="pauseOverlay" class="hidden" aria-label="遊戲暫停">
    <div class="pauseCard">
      <div style="font-size:50px">⏸️ 🌍</div>
      <h2>遊戲暫停</h2>
      <p>所有車輛、粒子、距離與計時都已停止。<br>按空白鍵或點擊按鈕繼續守護地球！</p>
      <button id="resumeBtn">▶ 繼續遊戲</button>
    </div>
  </section>

  <section id="overlay">
    <div class="card">
      <div class="hero">🌍 ✨ 🏎️</div>
      <h1 id="overlayTitle">地球吸能賽車<br>守護任務</h1>
      <p id="overlayText" class="introLead">操控地球能量車，吸收乾淨能源，守護我們的地球！</p>
      <div id="introRules" class="rules">
        <div class="rule">🌿 ☀️ ✅ <b>接住再生能源：</b>太陽能、風力能、水力能等，<b>每次 +20 分</b>。</div>
        <div class="rule">🛢️ 💣 ⛔ <b>避開危險物：</b>碰到非再生能源 <b>−20 分</b>並失去一格防護；碰到炸彈 <b>−30 分</b>並失去一格防護。</div>
        <div class="rule">🌍🌍🌍 🛡️ <b>地球有三次防護：</b>防護歸零，守護任務立刻結束！</div>
        <div class="rule">⬅️➡️ 📱 <b>操控方式：</b>電腦用 ← → 或 A、D；手機按住方向鈕。<br>🏆 <b>1000 分後：</b>大型題目車持續行駛，遊戲不會暫停。</div>
      </div>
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
    overlay:$("overlay"), title:$("overlayTitle"), text:$("overlayText"), rules:$("introRules"),
    start:$("startBtn"), distance:$("distance"), score:$("score"), shieldText:$("shieldText"),
    shieldState:$("shieldState"), mission:$("mission"), feedback:$("feedback"), quiz:$("quiz"),
    question:$("quizQuestion"), answers:$("answers"), pause:$("pauseBtn"),
    pauseOverlay:$("pauseOverlay"), resume:$("resumeBtn")
  };

  let w=0,h=0,dpr=1,running=false,paused=false,last=0;
  let elapsed=0,distance=0,score=0,shields=3,roadOffset=0;
  let spawnTimer=.5,nextQuiz=1000,activeQuiz=null,feedbackTimer=null;
  let objects=[],particles=[],clouds=[],absorbPulse=0,dangerShake=0,destroyFlash=0;
  const keys={left:false,right:false};
  const car={x:.5,y:.80,tilt:0};

  /* 能源類別使用固定色系：再生能源冷色，非再生能源暖色與深色。 */
  const energyVehicles = [
    {label:"太陽能",renewable:true,color:["#159b75","#73ebac"]},
    {label:"風力能",renewable:true,color:["#157bd0","#76d8ff"]},
    {label:"水力能",renewable:true,color:["#0877b8","#65d4e9"]},
    {label:"地熱能",renewable:true,color:["#238b73","#84df9c"]},
    {label:"生質能",renewable:true,color:["#2b9b54","#a4e367"]},
    {label:"海洋能",renewable:true,color:["#126fb8","#5fe4df"]},
    {label:"煤炭",renewable:false,color:["#343942","#81858b"]},
    {label:"石油",renewable:false,color:["#713b27","#c87839"]},
    {label:"天然氣",renewable:false,color:["#bd482f","#ff9b52"]},
    {label:"核能",renewable:false,color:["#ad302c","#ed7161"]}
  ];

  const clamp=(n,min,max)=>Math.max(min,Math.min(max,n));

  function resize(){
    const r=canvas.getBoundingClientRect();
    dpr=Math.min(window.devicePixelRatio||1,2);
    w=Math.max(320,r.width); h=Math.max(480,r.height);
    canvas.width=w*dpr; canvas.height=h*dpr;
    ctx.setTransform(dpr,0,0,dpr,0,0);
    car.y=h<590?.76:.80;
    clouds=Array.from({length:7},(_,i)=>({x:(i*167)%w,y:24+i*43,s:.46+(i%3)*.17,sp:4+i%4}));
  }

  function roadAt(y){
    const horizon=h*.205,t=clamp((y-horizon)/(h-horizon),0,1);
    const half=w*(.105+t*.40);
    return {left:w/2-half,right:w/2+half,t};
  }

  function carPos(){
    const r=roadAt(car.y*h);
    return {x:r.left+(r.right-r.left)*car.x,y:car.y*h,scale:clamp(w/520,.88,1.28)};
  }

  function hud(){
    el.distance.textContent=Math.floor(distance)+" m";
    el.score.textContent=score;
    el.shieldText.textContent=`${shields} / 3`;
    el.shieldState.innerHTML=[0,1,2].map(i =>
      `<span class="shield ${i>=shields?"off":""}">🌍</span>`).join("");
  }

  function message(text,ms=1300){
    el.mission.textContent=text;
    clearTimeout(message.timer);
    message.timer=setTimeout(()=>{
      if(running&&!paused) el.mission.textContent=
        shields===1?"⚠️ 地球瀕危！避開非再生能源與炸彈！":"接住再生能源；避開非再生能源與炸彈！";
    },ms);
  }

  function feedback(text,bad=false){
    clearTimeout(feedbackTimer);
    el.feedback.textContent=text;
    el.feedback.className=bad?"show bad":"show";
    feedbackTimer=setTimeout(()=>el.feedback.className="",1050);
  }

  function reset(){
    elapsed=distance=score=roadOffset=0; shields=3; spawnTimer=.48; nextQuiz=1000;
    objects=[];particles=[];activeQuiz=null;absorbPulse=0;dangerShake=0;destroyFlash=0;
    car.x=.5; car.tilt=0; paused=false;
    el.quiz.classList.add("hidden"); el.pauseOverlay.classList.add("hidden");
    el.pause.textContent="⏸ 暫停"; hud();
  }

  function burst(x,y,color,count=15,toCenter=false){
    const cp=carPos();
    for(let i=0;i<count;i++){
      const a=Math.random()*Math.PI*2;
      particles.push({
        x,y,
        vx:toCenter?(cp.x-x)*(.8+Math.random()*.5):Math.cos(a)*(55+Math.random()*180),
        vy:toCenter?(cp.y-y)*(.8+Math.random()*.5):Math.sin(a)*(55+Math.random()*180),
        life:.45+Math.random()*.55,max:1,color,size:2+Math.random()*5,center:toCenter
      });
    }
  }

  function spawn(){
    const lane=.16+Math.random()*.68;
    if(Math.random()<.77){
      const info=energyVehicles[Math.floor(Math.random()*energyVehicles.length)];
      objects.push({type:"energy",label:info.label,renewable:info.renewable,lane,y:h*.205,palette:info.color});
    }else{
      objects.push({type:"bomb",label:"炸彈",lane,y:h*.205,palette:["#260d17","#8f1c2a"]});
    }
  }

  function startQuiz(){
    const questions=[
      {q:"哪一項是再生能源，可以讓地球安全吸收？",a:["太陽能","煤炭"],ok:0},
      {q:"風力發電最需要什麼？",a:["流動的風","燃燒石油"],ok:0},
      {q:"看到炸彈時，正確做法是？",a:["避開它","接住它"],ok:0}
    ];
    activeQuiz=questions[Math.floor(Math.random()*questions.length)];
    el.question.textContent=activeQuiz.q;
    el.answers.innerHTML="";
    activeQuiz.a.forEach((answer,index)=>{
      const b=document.createElement("button");
      b.className="answer"; b.textContent=answer;
      b.addEventListener("click",()=>answerQuiz(index));
      el.answers.appendChild(b);
    });
    el.quiz.classList.remove("hidden");
    objects.push({
      type:"quiz",label:"能源快問",lane:.5,y:h*.205,
      palette:["#6b39b9","#edbe4e"]
    });
    message("🚨 大型題目車正在移動，賽道不會暫停！",1800);
  }

  function answerQuiz(index){
    if(!activeQuiz||paused||!running)return;
    if(index===activeQuiz.ok){
      score+=120; feedback("🎉 答對！＋120"); burst(w/2,h*.62,"#ffd84d",24);
    }else{
      score=Math.max(0,score-15); feedback("再想想！−15",true); burst(w/2,h*.62,"#e84d4b",16);
    }
    activeQuiz=null; el.quiz.classList.add("hidden"); hud();
  }

  function collect(o,x,y){
    score+=20; absorbPulse=1;
    burst(x,y,"#55f6b7",24,true); burst(carPos().x,carPos().y,"#5fe6ff",15);
    feedback("✨ 答對！＋20"); message(`成功吸收 ${o.label}，這是再生能源！`,1100); hud();
  }

  function damage(kind,x,y){
    shields--; dangerShake=.7;
    const penalty=kind==="bomb"?30:20;
    score=Math.max(0,score-penalty);
    burst(x,y,"#5d262d",25);
    feedback(kind==="bomb"?`💥 炸彈！−${penalty}`:`⚠️ 非再生能源！−${penalty}`,true);
    if(shields===2)message("地球出現灰霧與小裂痕！還有 2 次防護。",1500);
    else if(shields===1)message("⚠️ 地球瀕危！只剩最後 1 次防護！",1700);
    hud();
    if(shields<=0){
      destroyFlash=1;
      setTimeout(()=>{if(running&&!paused)end();},240);
    }
  }

  function end(){
    if(!running)return;
    running=false; paused=false; keys.left=keys.right=false; activeQuiz=null;
    el.quiz.classList.add("hidden"); el.pauseOverlay.classList.add("hidden"); el.pause.classList.add("hidden");
    el.title.textContent="地球防護耗盡！";
    el.text.className="introLead";
    el.text.innerHTML=`地球承受了太多危險能源。<br>你前進了 <b>${Math.floor(distance)} 公尺</b>，獲得 <b>${score} 守護分數</b>。`;
    el.rules.innerHTML=`<div class="rule">🌿 ☀️ ✅ 下次記得接住再生能源，每次可得 <b>+20 分</b>！</div>
      <div class="rule">🛢️ 💣 ⛔ 非再生能源與炸彈都要避開，才能保護地球！</div>
      <div class="rule">🌍🛡️ 再挑戰一次，把地球防護守到最後吧！</div>`;
    el.start.textContent="再玩一次";
    el.overlay.classList.remove("hidden");
  }

  function togglePause(){
    if(!running||activeQuiz)return;
    paused=!paused;
    keys.left=keys.right=false;
    el.pause.textContent=paused?"▶ 繼續":"⏸ 暫停";
    el.pauseOverlay.classList.toggle("hidden",!paused);
    if(!paused){
      last=performance.now();
      el.mission.textContent="接住再生能源；避開非再生能源與炸彈！";
      requestAnimationFrame(loop);
    }
  }

  function update(dt){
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
    if(spawnTimer<=0){
      spawn();
      spawnTimer=Math.max(.38,1.02-elapsed*.007)+Math.random()*.28;
    }
    if(score>=nextQuiz&&!activeQuiz){
      startQuiz(); nextQuiz+=1000;
    }

    const cp=carPos(),playerW=29*cp.scale,playerH=39*cp.scale;
    for(let i=objects.length-1;i>=0;i--){
      const o=objects[i];
      o.y+=speed*dt;
      const r=roadAt(o.y),x=r.left+(r.right-r.left)*o.lane,scale=.35+r.t*.98;
      if(o.y>h+190){objects.splice(i,1);continue}
      if(o.type==="quiz")continue;
      const bw=o.type==="bomb"?46:72, bh=o.type==="bomb"?52:84;
      if(Math.abs(x-cp.x)<playerW+bw*scale*.45 && Math.abs(o.y-cp.y)<playerH+bh*scale*.42){
        if(o.type==="energy"&&o.renewable)collect(o,x,o.y);
        else damage(o.type==="bomb"?"bomb":"nonrenewable",x,o.y);
        objects.splice(i,1);
      }
    }

    for(let i=particles.length-1;i>=0;i--){
      const p=particles[i]; p.life-=dt; p.x+=p.vx*dt; p.y+=p.vy*dt;
      if(!p.center)p.vy+=85*dt;
      if(p.life<=0)particles.splice(i,1);
    }
    hud();
  }

  function roundRect(x,y,ww,hh,r,fill,stroke){
    const radius=Math.min(r,ww/2,hh/2);
    ctx.beginPath();
    if(ctx.roundRect)ctx.roundRect(x,y,ww,hh,radius);
    else{
      ctx.moveTo(x+radius,y);ctx.arcTo(x+ww,y,x+ww,y+hh,radius);
      ctx.arcTo(x+ww,y+hh,x,y+hh,radius);ctx.arcTo(x,y+hh,x,y,radius);ctx.closePath();
    }
    if(fill){ctx.fillStyle=fill;ctx.fill()}
    if(stroke){ctx.strokeStyle=stroke;ctx.stroke()}
  }

  function drawCloud(c){
    ctx.save();ctx.globalAlpha=.72;
    ctx.translate((c.x-roadOffset*c.sp*.002)%(w+150)-70,c.y);ctx.scale(c.s,c.s);ctx.fillStyle="#fff";
    [[0,8,25],[24,0,32],[55,11,23],[-25,15,18]].forEach(a=>{
      ctx.beginPath();ctx.arc(a[0],a[1],a[2],0,7);ctx.fill();
    });
    ctx.fillRect(-27,12,83,25);ctx.restore();
  }

  function drawTree(x,y,s){
    ctx.fillStyle="#744929";ctx.fillRect(x-3*s,y,6*s,19*s);
    ctx.fillStyle="#147b42";ctx.beginPath();ctx.arc(x,y-9*s,16*s,0,7);ctx.fill();
    ctx.fillStyle="#43ba5f";ctx.beginPath();ctx.arc(x-6*s,y-14*s,8*s,0,7);ctx.fill();
  }

  function background(){
    const sky=ctx.createLinearGradient(0,0,0,h*.55);
    sky.addColorStop(0,"#4bc7f5");sky.addColorStop(1,"#e7fcf8");
    ctx.fillStyle=sky;ctx.fillRect(0,0,w,h);clouds.forEach(drawCloud);

    ctx.save();ctx.translate(w*.84,h*.125);ctx.fillStyle="#ffe168";
    ctx.beginPath();ctx.arc(0,0,Math.min(w,h)*.052,0,7);ctx.fill();
    ctx.strokeStyle="#ffe987";ctx.lineWidth=3;
    for(let i=0;i<10;i++){
      const a=i*Math.PI/5;ctx.beginPath();ctx.moveTo(Math.cos(a)*38,Math.sin(a)*38);
      ctx.lineTo(Math.cos(a)*48,Math.sin(a)*48);ctx.stroke();
    }
    ctx.restore();

    ctx.fillStyle="#91c987";ctx.beginPath();ctx.moveTo(0,h*.30);
    for(let x=0;x<=w+50;x+=45)ctx.lineTo(x,h*(.24+Math.sin(x*.027)*.025));
    ctx.lineTo(w,h*.53);ctx.lineTo(0,h*.53);ctx.fill();
    ctx.fillStyle="#3aaa59";ctx.fillRect(0,h*.4,w,h);

    const hor=h*.205,top=roadAt(hor),bottom=roadAt(h);
    ctx.fillStyle="#253c4e";ctx.beginPath();ctx.moveTo(top.left,hor);ctx.lineTo(top.right,hor);
    ctx.lineTo(bottom.right,h);ctx.lineTo(bottom.left,h);ctx.fill();
    ctx.strokeStyle="#f8f8e9";ctx.lineWidth=5;ctx.beginPath();
    ctx.moveTo(top.left,hor);ctx.lineTo(bottom.left,h);ctx.moveTo(top.right,hor);ctx.lineTo(bottom.right,h);ctx.stroke();

    for(let i=-1;i<14;i++){
      const y=hor+((i*95+roadOffset*.88)%(h-hor));
      if(y<hor||y>h)continue;
      const r=roadAt(y),len=22+r.t*55;
      ctx.strokeStyle="#ffe99b";ctx.lineWidth=3+r.t*3;ctx.beginPath();
      ctx.moveTo(w/2,y);ctx.lineTo(w/2,Math.min(h,y+len));ctx.stroke();
      drawTree(r.left-23*(.3+r.t),y,.28+r.t*.7);
      drawTree(r.right+23*(.3+r.t),y,.28+r.t*.7);
    }
  }

  /* 原創 Canvas 俯視汽車：車頭固定朝下，包含玻璃、輪胎、側鏡、燈與陰影。 */
  function drawTopCar(o,x,y,s,isQuiz=false){
    const [dark,light]=o.palette;
    const bw=isQuiz?104:66,bh=isQuiz?142:92;
    const label=o.label||"能源";
    const font=isQuiz?23:(label.length>=4?16:19);
    ctx.save();ctx.translate(x,y);ctx.scale(s,s);

    ctx.fillStyle="rgba(0,0,0,.26)";
    ctx.beginPath();ctx.ellipse(4,bh*.35,bw*.52,bh*.48,0,0,7);ctx.fill();

    ctx.fillStyle="#121a25";
    roundRect(-bw*.54,-bh*.30,bw*.14,bh*.52,5);
    roundRect(bw*.40,-bh*.30,bw*.14,bh*.52,5);
    ctx.fillStyle="#5d6671";
    roundRect(-bw*.52,-bh*.18,bw*.10,bh*.20,3);
    roundRect(bw*.42,-bh*.18,bw*.10,bh*.20,3);

    ctx.fillStyle=dark;
    roundRect(-bw*.57,-bh*.10,bw*.15,bh*.16,7);
    roundRect(bw*.42,-bh*.10,bw*.15,bh*.16,7);

    const body=ctx.createLinearGradient(-bw/2,-bh/2,bw/2,bh/2);
    body.addColorStop(0,"#ffffff");body.addColorStop(.08,light);body.addColorStop(.5,dark);body.addColorStop(.84,light);body.addColorStop(1,"#182538");
    ctx.lineWidth=isQuiz?3.5:2.4;
    roundRect(-bw/2,-bh/2,bw,bh,bw*.25,body,"rgba(255,255,255,.88)");
    ctx.stroke();

    ctx.fillStyle="rgba(255,255,255,.33)";
    roundRect(-bw*.34,-bh*.42,bw*.17,bh*.68,bw*.08);

    const glass=ctx.createLinearGradient(0,-bh*.30,0,bh*.08);
    glass.addColorStop(0,"#e9fcff");glass.addColorStop(.42,"#76bdd7");glass.addColorStop(1,"#174a69");
    roundRect(-bw*.34,-bh*.29,bw*.68,bh*.38,bw*.10,glass,"rgba(235,255,255,.88)");
    ctx.strokeStyle="rgba(8,45,68,.7)";ctx.lineWidth=1.5;
    ctx.beginPath();ctx.moveTo(-bw*.29,-bh*.08);ctx.lineTo(bw*.29,-bh*.08);ctx.stroke();

    ctx.fillStyle="rgba(12,28,43,.6)";
    roundRect(-bw*.30,bh*.13,bw*.60,bh*.14,bw*.06);
    ctx.fillStyle="rgba(255,255,255,.38)";
    roundRect(-bw*.25,bh*.17,bw*.50,bh*.035,3);

    ctx.fillStyle="#fff7a2";
    roundRect(-bw*.33,bh*.36,bw*.19,bh*.08,4);
    roundRect(bw*.14,bh*.36,bw*.19,bh*.08,4);
    ctx.fillStyle="#ec4b4b";
    roundRect(-bw*.31,-bh*.45,bw*.16,bh*.055,3);
    roundRect(bw*.15,-bh*.45,bw*.16,bh*.055,3);

    const labelW=Math.max(isQuiz?128:72,ctx.measureText(label).width+28),labelH=font+16;
    const ly=bh*.58;
    ctx.shadowColor="rgba(0,0,0,.8)";ctx.shadowBlur=5;ctx.shadowOffsetY=2;
    roundRect(-labelW/2,ly,labelW,labelH,9,"rgba(5,20,43,.95)","#fff");
    ctx.shadowColor="transparent";ctx.lineWidth=1.5;ctx.stroke();
    ctx.fillStyle="#fff";ctx.font=`1000 ${font}px "Microsoft JhengHei",sans-serif`;
    ctx.textAlign="center";ctx.textBaseline="middle";ctx.fillText(label,0,ly+labelH/2+.5);
    ctx.restore();
  }

  function drawBomb(o,x,y,s){
    ctx.save();ctx.translate(x,y);ctx.scale(s,s);
    ctx.fillStyle="rgba(0,0,0,.28)";ctx.beginPath();ctx.ellipse(0,27,24,8,0,0,7);ctx.fill();
    const g=ctx.createRadialGradient(-7,-9,3,0,0,26);
    g.addColorStop(0,"#b52f3b");g.addColorStop(.52,"#56111d");g.addColorStop(1,"#160b13");
    ctx.fillStyle=g;ctx.beginPath();ctx.arc(0,0,25,0,7);ctx.fill();
    ctx.strokeStyle="#08070b";ctx.lineWidth=3;ctx.stroke();
    ctx.fillStyle="#ff6252";ctx.beginPath();ctx.arc(-7,-6,6,0,7);ctx.fill();
    ctx.strokeStyle="#422a26";ctx.lineWidth=7;ctx.beginPath();
    ctx.moveTo(11,-18);ctx.quadraticCurveTo(20,-34,33,-26);ctx.stroke();
    ctx.fillStyle="#ffdc55";ctx.beginPath();ctx.arc(34,-27,5,0,7);ctx.fill();
    roundRect(-35,33,70,29,8,"rgba(79,11,20,.96)","#fff");
    ctx.fillStyle="#fff";ctx.font="1000 18px Microsoft JhengHei";ctx.textAlign="center";ctx.textBaseline="middle";
    ctx.fillText("炸彈",0,48);ctx.restore();
  }

  function drawPlayer(){
    const p=carPos(),s=p.scale*1.14;
    ctx.save();ctx.translate(p.x,p.y);
    if(dangerShake>0&&shields<=1)ctx.translate((Math.random()-.5)*7,(Math.random()-.5)*4);
    ctx.rotate(car.tilt);ctx.scale(s,s);

    if(absorbPulse>0){
      ctx.globalAlpha=absorbPulse*.7;ctx.strokeStyle="#53ffe3";ctx.lineWidth=5+8*absorbPulse;
      ctx.beginPath();ctx.arc(0,-2,48+absorbPulse*20,0,7);ctx.stroke();
      ctx.strokeStyle="#63cfff";ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,-2,61-absorbPulse*12,0,7);ctx.stroke();
      ctx.globalAlpha=1;
    }

    ctx.strokeStyle=shields===3?"#7effc6":shields===2?"#d7ddba":"#eea85f";
    ctx.globalAlpha=.78;ctx.lineWidth=6;ctx.beginPath();ctx.ellipse(0,0,48,23,-.45,0,7);ctx.stroke();ctx.globalAlpha=1;
    ctx.fillStyle="rgba(0,0,0,.27)";ctx.beginPath();ctx.ellipse(0,36,37,12,0,0,7);ctx.fill();
    roundRect(-37,-8,13,33,5,"#172532");roundRect(24,-8,13,33,5,"#172532");

    const earth=ctx.createRadialGradient(-10,-18,3,0,0,37);
    if(shields===3){earth.addColorStop(0,"#75e9ff");earth.addColorStop(.55,"#208fe1");earth.addColorStop(1,"#07579d")}
    else if(shields===2){earth.addColorStop(0,"#96c9d2");earth.addColorStop(.58,"#527f93");earth.addColorStop(1,"#34485c")}
    else{earth.addColorStop(0,"#cb9a63");earth.addColorStop(.56,"#9b5945");earth.addColorStop(1,"#552f36")}
    ctx.fillStyle=earth;ctx.beginPath();ctx.arc(0,0,35,0,7);ctx.fill();
    ctx.strokeStyle="#e5fff7";ctx.lineWidth=2;ctx.stroke();

    ctx.fillStyle=shields===3?"#4bd566":shields===2?"#7b9d69":"#967e50";
    ctx.beginPath();ctx.ellipse(-12,-10,12,18,.45,0,7);ctx.fill();
    ctx.beginPath();ctx.ellipse(13,10,13,8,-.45,0,7);ctx.fill();
    ctx.beginPath();ctx.ellipse(5,-22,8,6,0,0,7);ctx.fill();

    if(shields<=2){
      ctx.strokeStyle=shields===1?"#391f25":"#51606b";ctx.lineWidth=2;
      ctx.beginPath();ctx.moveTo(-8,-29);ctx.lineTo(-2,-12);ctx.lineTo(-9,-3);ctx.lineTo(2,12);ctx.stroke();
      ctx.globalAlpha=.3+(shields===1?.3:0);ctx.fillStyle="#707078";
      for(let i=0;i<(shields===1?7:3);i++){ctx.beginPath();ctx.arc(-25+i*8,-38-i*5,7+i%3*3,0,7);ctx.fill()}
      ctx.globalAlpha=1;
    }

    ctx.strokeStyle=absorbPulse>0?"#aaffdf":"#ffe66a";ctx.lineWidth=4;
    ctx.beginPath();ctx.ellipse(0,38,23,8,0,0,7);ctx.stroke();
    ctx.fillStyle="#dffff3";ctx.globalAlpha=.7;ctx.beginPath();
    ctx.moveTo(-12,31);ctx.lineTo(0,48);ctx.lineTo(12,31);ctx.closePath();ctx.fill();ctx.globalAlpha=1;
    ctx.restore();

    if(shields===1){
      ctx.save();ctx.fillStyle="rgba(104,17,19,.9)";ctx.font="1000 15px Microsoft JhengHei";
      ctx.textAlign="center";ctx.fillText("⚠ 地球瀕危",p.x,p.y+70*s);ctx.restore();
    }
  }

  function draw(){
    background();
    objects.slice().sort((a,b)=>a.y-b.y).forEach(o=>{
      const r=roadAt(o.y),x=r.left+(r.right-r.left)*o.lane,s=.35+r.t*.98;
      if(o.type==="bomb")drawBomb(o,x,o.y,s);
      else drawTopCar(o,x,o.y,s*(o.type==="quiz"?1.14:1),o.type==="quiz");
    });
    drawPlayer();
    particles.forEach(p=>{
      ctx.globalAlpha=Math.max(0,p.life/p.max);ctx.fillStyle=p.color;
      ctx.beginPath();ctx.arc(p.x,p.y,p.size,0,7);ctx.fill();
    });
    ctx.globalAlpha=1;
    if(destroyFlash>0){
      ctx.fillStyle=`rgba(255,85,65,${destroyFlash*.55})`;ctx.fillRect(0,0,w,h);
    }
  }

  function loop(t){
    if(!running||paused)return;
    const dt=Math.min(.035,(t-last)/1000||0);last=t;
    update(dt);draw();
    if(running&&!paused)requestAnimationFrame(loop);
  }

  function start(){
    reset();
    el.overlay.classList.add("hidden");
    el.pause.classList.remove("hidden");
    el.mission.textContent="接住再生能源；避開非再生能源與炸彈！";
    running=true;last=performance.now();requestAnimationFrame(loop);
  }

  function setDirection(dir,on){
    if(running&&!paused&&!activeQuiz)keys[dir]=on;
  }

  addEventListener("keydown",e=>{
    if(["ArrowLeft","ArrowRight","a","A","d","D"," "].includes(e.key))e.preventDefault();

    if(e.key===" "){
      /* 開始、結束、題目作答時完全不讓空白鍵改變遊戲狀態。 */
      if(running&&!activeQuiz)togglePause();
      return;
    }
    if(!running||paused||activeQuiz)return;
    if(["ArrowLeft","a","A"].includes(e.key))setDirection("left",true);
    if(["ArrowRight","d","D"].includes(e.key))setDirection("right",true);
  });

  addEventListener("keyup",e=>{
    if(["ArrowLeft","a","A"].includes(e.key))keys.left=false;
    if(["ArrowRight","d","D"].includes(e.key))keys.right=false;
  });

  [["leftBtn","left"],["rightBtn","right"]].forEach(([id,dir])=>{
    const button=$(id);
    button.addEventListener("pointerdown",e=>{
      e.preventDefault();button.setPointerCapture?.(e.pointerId);setDirection(dir,true);
    });
    ["pointerup","pointercancel","pointerleave"].forEach(name=>{
      button.addEventListener(name,()=>keys[dir]=false);
    });
  });

  el.pause.addEventListener("click",togglePause);
  el.resume.addEventListener("click",togglePause);
  el.start.addEventListener("click",start);

  addEventListener("resize",()=>{resize();if(!running||paused)draw()});
  document.addEventListener("visibilitychange",()=>{
    keys.left=keys.right=false;
    if(document.hidden&&running&&!paused&&!activeQuiz)togglePause();
  });

  resize();hud();draw();
})();
</script>
</body>
</html>
