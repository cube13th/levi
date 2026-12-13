<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>環保敲｜能源分類遊戲</title>

<style>
*{box-sizing:border-box}
:root{
  --green:#278557;--dark:#173c31;--light:#e8f7ea;
  --yellow:#ffd166;--red:#c83f49;--brown:#654435;
}
body{
  margin:0;min-height:100vh;color:var(--dark);
  font-family:"Microsoft JhengHei",Arial,sans-serif;
  background:linear-gradient(#bde8ff 0 35%,#8fce75 35% 100%);
}
button,input,select{font:inherit}
button{cursor:pointer}
.container{width:min(1100px,96%);margin:auto;padding:20px 0 40px}
header{text-align:center}
h1{margin:0;color:#17623e;font-size:clamp(2rem,6vw,3.5rem)}
.subtitle{font-weight:bold}
.panel{
  padding:16px;border-radius:18px;background:rgba(255,255,255,.94);
  box-shadow:0 8px 24px rgba(0,0,0,.15)
}
.controls{
  display:flex;flex-wrap:wrap;justify-content:center;
  align-items:end;gap:10px
}
label{font-weight:bold}
input,select{
  padding:9px;border:2px solid #9bcaaa;border-radius:8px;background:white
}
.btn{
  padding:10px 20px;border:0;border-radius:10px;
  color:white;background:var(--green);font-weight:bold
}
.btn.alt{color:var(--dark);background:var(--yellow)}
.btn:disabled{cursor:not-allowed;opacity:.55}
.status{
  display:grid;grid-template-columns:repeat(3,1fr);
  gap:10px;margin-top:14px
}
.status div{
  padding:10px;text-align:center;border-radius:12px;background:var(--light)
}
.status span{display:block;color:#567064;font-size:.9rem}
.status strong{font-size:1.6rem}
.settings{display:none;margin-top:14px}
.settings.open{display:block}
.setting-grid{
  display:grid;grid-template-columns:repeat(4,1fr);gap:12px
}
.field{display:flex;flex-direction:column;gap:5px}
.instruction{
  margin:14px 0;padding:14px;text-align:center;border-radius:14px;
  border:3px solid var(--yellow);background:#fff9d9;
  font-size:clamp(1.2rem,4vw,1.7rem);font-weight:900
}
.instruction.renewable{color:#17623e;border-color:#5cb875;background:#e9f8eb}
.instruction.nonrenewable{color:#8c2d2d;border-color:#df7777;background:#fff0f0}
.feedback{
  min-height:50px;margin-bottom:14px;padding:12px;text-align:center;
  border-radius:12px;background:white;font-weight:bold
}
.feedback.good{color:#13703c;border:2px solid #62bd7c}
.feedback.bad{color:#a32e35;border:2px solid #dc747a}
.feedback.miss{color:#765100;border:2px solid #e7b644}
.board{
  display:grid;grid-template-columns:repeat(3,1fr);
  gap:18px;padding:22px;border:6px solid #7a5238;border-radius:22px;
  background:#70bb5e
}
.hole{
  position:relative;height:135px;overflow:hidden;border-radius:18px
}
.hole::after{
  content:"";position:absolute;z-index:1;left:7%;right:7%;bottom:5px;
  height:48px;border-radius:50%;background:#35241f;
  box-shadow:inset 0 8px 6px #0008,0 7px 0 #573b2d
}
.energy{
  position:absolute;z-index:2;left:50%;bottom:-110px;
  width:82%;min-height:90px;padding:12px 5px;
  border:4px solid white;border-radius:48% 48% 16px 16px;
  color:var(--dark);background:#fff5bd;font-weight:900;
  font-size:clamp(.9rem,2.6vw,1.25rem);
  transform:translateX(-50%);transition:.22s;
  box-shadow:0 5px 10px #0004
}
.energy.show{bottom:25px}
.energy:hover{transform:translateX(-50%) scale(1.05)}
.energy.hit{pointer-events:none;opacity:0;transform:translateX(-50%) scale(.6)}
.bottom{
  display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:16px
}
table{width:100%;border-collapse:collapse}
th,td{padding:8px;border-bottom:1px solid #d5e2d8;text-align:center}
th{color:white;background:var(--green)}
.rules li{margin:6px 0}
.modal{
  position:fixed;z-index:20;inset:0;display:none;
  align-items:center;justify-content:center;padding:20px;background:#10291fc7
}
.modal.show{display:flex}
.modal-card{
  width:min(430px,95%);padding:28px;text-align:center;
  border-radius:20px;background:white
}
.final{color:#b36d00;font-size:2.5rem;font-weight:900}
@media(max-width:750px){
  .setting-grid,.bottom{grid-template-columns:1fr}
  .board{gap:8px;padding:10px}
  .hole{height:110px}
  .energy{width:94%;min-height:72px;padding:8px 2px}
}
</style>
</head>

<body>
<main class="container">
  <header>
    <h1>🌱 環保敲</h1>
    <p class="subtitle">依照每回合指令，敲擊正確的能源種類！</p>
  </header>

  <section class="panel">
    <div class="controls">
      <label>
        玩家名稱
        <input id="player" maxlength="12" value="玩家">
      </label>
      <button id="start" class="btn">開始遊戲</button>
      <button id="settingBtn" class="btn alt">設定</button>
    </div>

    <div class="status">
      <div><span>剩餘時間</span><strong id="time">05:00</strong></div>
      <div><span>目前分數</span><strong id="score">0</strong></div>
      <div><span>目前回合</span><strong id="round">0</strong></div>
    </div>

    <section id="settings" class="settings">
      <h2>遊戲設定</h2>
      <div class="setting-grid">
        <label class="field">初始出現時間（毫秒）
          <input id="speed" type="number" min="1000" max="5000" value="2500">
        </label>
        <label class="field">每回合出現數量
          <input id="count" type="number" min="1" max="5" value="3">
        </label>
        <label class="field">答對加分
          <input id="correct" type="number" min="0" value="10">
        </label>
        <label class="field">答錯扣分
          <input id="wrong" type="number" min="0" value="3">
        </label>
        <label class="field">漏答扣分
          <input id="missPoint" type="number" min="0" value="1">
        </label>
        <label class="field">漏答扣除秒數
          <input id="missTime" type="number" min="0" value="2">
        </label>
        <label class="field">難度
          <select id="difficulty">
            <option value="easy">簡單</option>
            <option value="normal" selected>普通</option>
            <option value="hard">困難</option>
          </select>
        </label>
      </div>
    </section>
  </section>

  <section id="instruction" class="instruction">
    按下「開始遊戲」準備挑戰
  </section>

  <div id="feedback" class="feedback">
    每回合會隨機指定再生能源或非再生能源。
  </div>

  <section id="board" class="board" aria-label="遊戲區">
    <div class="hole"></div><div class="hole"></div><div class="hole"></div>
    <div class="hole"></div><div class="hole"></div><div class="hole"></div>
    <div class="hole"></div><div class="hole"></div><div class="hole"></div>
  </section>

  <div class="bottom">
    <section class="panel rules">
      <h2>遊戲規則</h2>
      <ul>
        <li>每回合依指令敲擊再生或非再生能源。</li>
        <li>敲對預設加 10 分。</li>
        <li>敲錯預設扣 3 分，並顯示正確分類。</li>
        <li>漏掉指定能源，預設扣 1 分及 2 秒。</li>
        <li>每局 5 分鐘，能源出現速度會逐漸加快。</li>
      </ul>
    </section>

    <section class="panel">
      <h2>🏆 本機排行榜</h2>
      <table>
        <thead>
          <tr><th>名次</th><th>玩家</th><th>分數</th></tr>
        </thead>
        <tbody id="ranking"></tbody>
      </table>
      <p id="emptyRank" style="text-align:center">尚無成績</p>
    </section>
  </div>
</main>

<div id="modal" class="modal">
  <div class="modal-card">
    <h2>遊戲結束</h2>
    <p>本次成績</p>
    <div id="finalScore" class="final">0 分</div>
    <p>成績已儲存在目前裝置。</p>
    <button id="closeModal" class="btn">返回遊戲</button>
  </div>
</div>

<script>
"use strict";

const ENERGIES = [
  {name:"太陽能",type:"renewable"},
  {name:"風力能",type:"renewable"},
  {name:"水力能",type:"renewable"},
  {name:"地熱能",type:"renewable"},
  {name:"生質能",type:"renewable"},
  {name:"煤炭",type:"nonrenewable"},
  {name:"石油",type:"nonrenewable"},
  {name:"天然氣",type:"nonrenewable"},
  {name:"核能",type:"nonrenewable"},
  {name:"頁岩氣",type:"nonrenewable"}
];

const TYPE_NAME = {
  renewable:"再生能源",
  nonrenewable:"非再生能源"
};

const GAME_TIME = 300;
const STORAGE_KEY = "ecoWhackScores";

const holes = [...document.querySelectorAll(".hole")];
const startBtn = document.querySelector("#start");
const settingBtn = document.querySelector("#settingBtn");
const settingsPanel = document.querySelector("#settings");
const playerInput = document.querySelector("#player");
const timeText = document.querySelector("#time");
const scoreText = document.querySelector("#score");
const roundText = document.querySelector("#round");
const instruction = document.querySelector("#instruction");
const feedback = document.querySelector("#feedback");
const modal = document.querySelector("#modal");
const finalScore = document.querySelector("#finalScore");

let running = false;
let score = 0;
let remaining = GAME_TIME;
let round = 0;
let targetType = "renewable";
let cards = [];
let options = {};
let clock = null;
let roundTimer = null;
let lastTime = 0;

settingBtn.onclick = () => settingsPanel.classList.toggle("open");
startBtn.onclick = startGame;
document.querySelector("#closeModal").onclick = () =>
  modal.classList.remove("show");

function numberValue(id,min,max){
  const value = Number(document.querySelector(id).value);
  return Math.min(max,Math.max(min,Number.isFinite(value)?value:min));
}

function readOptions(){
  return {
    speed:numberValue("#speed",1000,5000),
    count:numberValue("#count",1,5),
    correct:numberValue("#correct",0,100),
    wrong:numberValue("#wrong",0,100),
    missPoint:numberValue("#missPoint",0,100),
    missTime:numberValue("#missTime",0,30),
    difficulty:document.querySelector("#difficulty").value
  };
}

function startGame(){
  if(running) return;

  options = readOptions();
  running = true;
  score = 0;
  remaining = GAME_TIME;
  round = 0;

  clearTimeout(roundTimer);
  clearInterval(clock);
  clearBoard();

  startBtn.disabled = true;
  settingBtn.disabled = true;
  playerInput.disabled = true;
  settingsPanel.classList.remove("open");
  document.querySelectorAll("#settings input,#settings select")
    .forEach(element => element.disabled = true);

  updateDisplay();
  feedback.className = "feedback";
  feedback.textContent = "遊戲開始！請閱讀每回合指令。";

  lastTime = performance.now();
  clock = setInterval(updateClock,100);
  roundTimer = setTimeout(startRound,500);
}

function updateClock(){
  if(!running) return;

  const now = performance.now();
  remaining -= (now-lastTime)/1000;
  lastTime = now;

  if(remaining<=0){
    remaining=0;
    updateDisplay();
    endGame();
    return;
  }
  updateDisplay();
}

function updateDisplay(){
  const seconds = Math.max(0,Math.ceil(remaining));
  timeText.textContent =
    String(Math.floor(seconds/60)).padStart(2,"0")+":"+
    String(seconds%60).padStart(2,"0");
  scoreText.textContent = score;
  roundText.textContent = round;
}

function startRound(){
  if(!running) return;

  round++;
  targetType = Math.random()<0.5 ? "renewable" : "nonrenewable";

  instruction.textContent = "本回合請敲："+TYPE_NAME[targetType];
  instruction.className = "instruction "+targetType;

  clearBoard();

  const selectedHoles = shuffle([...holes]).slice(0,options.count);
  const selectedEnergy = makeRoundEnergy(options.count);

  cards = selectedHoles.map((hole,index)=>{
    const energy = selectedEnergy[index];
    const button = document.createElement("button");

    button.type = "button";
    button.className = "energy";
    button.textContent = energy.name;

    const data = {element:button,energy,clicked:false};
    button.onclick = () => hit(data);
    hole.appendChild(button);

    requestAnimationFrame(()=>button.classList.add("show"));
    return data;
  });

  updateDisplay();
  roundTimer = setTimeout(finishRound,getRoundDuration());
}

function makeRoundEnergy(count){
  const matching = ENERGIES.filter(item=>item.type===targetType);
  const first = matching[Math.floor(Math.random()*matching.length)];
  const list = [first];

  for(const energy of shuffle([...ENERGIES])){
    if(list.length>=count) break;
    if(!list.some(item=>item.name===energy.name)) list.push(energy);
  }

  return shuffle(list);
}

function hit(card){
  if(!running || card.clicked) return;

  card.clicked = true;
  card.element.classList.add("hit");

  if(card.energy.type===targetType){
    score += options.correct;
    feedback.className = "feedback good";
    feedback.textContent =
      `答對！${card.energy.name}是${TYPE_NAME[card.energy.type]}，加 ${options.correct} 分。`;
  }else{
    score -= options.wrong;
    feedback.className = "feedback bad";
    feedback.textContent =
      `答錯！${card.energy.name}是${TYPE_NAME[card.energy.type]}，扣 ${options.wrong} 分。`;
  }

  updateDisplay();
}

function finishRound(){
  if(!running) return;

  const missed = cards.filter(card =>
    !card.clicked && card.energy.type===targetType
  );

  if(missed.length){
    const lostPoints = missed.length*options.missPoint;
    const lostTime = missed.length*options.missTime;

    score -= lostPoints;
    remaining -= lostTime;

    feedback.className = "feedback miss";
    feedback.textContent =
      `漏掉 ${missed.map(item=>item.energy.name).join("、")}，扣 ${lostPoints} 分及 ${lostTime} 秒。`;
  }

  clearBoard();
  updateDisplay();

  if(remaining<=0){
    remaining=0;
    endGame();
  }else{
    roundTimer = setTimeout(startRound,250);
  }
}

function getRoundDuration(){
  const progress = (GAME_TIME-remaining)/GAME_TIME;
  const data = {
    easy:{rate:.30,min:1200},
    normal:{rate:.50,min:850},
    hard:{rate:.70,min:550}
  }[options.difficulty];

  return Math.max(data.min,options.speed*(1-progress*data.rate));
}

function clearBoard(){
  holes.forEach(hole=>hole.innerHTML="");
  cards=[];
}

function endGame(){
  if(!running) return;

  running=false;
  clearTimeout(roundTimer);
  clearInterval(clock);
  clearBoard();

  instruction.className="instruction";
  instruction.textContent="遊戲結束";
  feedback.className="feedback good";
  feedback.textContent="成績已加入本機排行榜。";

  startBtn.disabled=false;
  settingBtn.disabled=false;
  playerInput.disabled=false;
  document.querySelectorAll("#settings input,#settings select")
    .forEach(element=>element.disabled=false);

  saveScore(playerInput.value.trim()||"玩家",score);
  finalScore.textContent=score+" 分";
  modal.classList.add("show");
}

function shuffle(array){
  for(let i=array.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [array[i],array[j]]=[array[j],array[i]];
  }
  return array;
}

function getScores(){
  try{
    const data=JSON.parse(localStorage.getItem(STORAGE_KEY)||"[]");
    return Array.isArray(data)?data:[];
  }catch{
    return [];
  }
}

function saveScore(name,value){
  const scores=getScores();
  scores.push({name,score:value});
  scores.sort((a,b)=>b.score-a.score);

  try{
    localStorage.setItem(STORAGE_KEY,JSON.stringify(scores.slice(0,10)));
  }catch{
    feedback.textContent="瀏覽器無法儲存成績。";
  }
  renderRanking();
}

function renderRanking(){
  const scores=getScores();
  const body=document.querySelector("#ranking");
  const empty=document.querySelector("#emptyRank");

  body.innerHTML="";
  empty.style.display=scores.length?"none":"block";

  scores.forEach((record,index)=>{
    const row=document.createElement("tr");

    [index+1,record.name,record.score].forEach(value=>{
      const cell=document.createElement("td");
      cell.textContent=value;
      row.appendChild(cell);
    });

    body.appendChild(row);
  });
}

renderRanking();
updateDisplay();
</script>
</body>
</html>
