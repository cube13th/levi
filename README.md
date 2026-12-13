<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>能源賽車：地球守護任務</title>
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      min-height: 100vh;
      overflow: hidden;
      font-family: "Microsoft JhengHei", Arial, sans-serif;
      background: #07152b;
      color: white;
    }

    button {
      font: inherit;
      cursor: pointer;
      touch-action: manipulation;
    }

    #game {
      position: relative;
      width: min(100%, 560px);
      height: 100vh;
      margin: auto;
      overflow: hidden;
      background:
        linear-gradient(90deg,
          #1f2937 0%,
          #1f2937 10%,
          #4b5563 10%,
          #374151 90%,
          #1f2937 90%,
          #1f2937 100%);
    }

    /* 上方分數區 */
    #hud {
      position: absolute;
      z-index: 20;
      top: 0;
      width: 100%;
      display: flex;
      justify-content: space-between;
      padding: 14px;
      background: rgba(2, 6, 23, 0.85);
      font-size: 18px;
      font-weight: bold;
    }

    .hud-box {
      padding: 8px 12px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.12);
    }

    #score {
      color: #facc15;
    }

    #speed {
      color: #7dd3fc;
    }

    /* 賽道虛線 */
    .road-line {
      position: absolute;
      top: -120px;
      width: 8px;
      height: 80px;
      background: white;
      border-radius: 10px;
      opacity: 0.8;
      animation: roadMove 0.75s linear infinite;
    }

    .line1 { left: 33%; }
    .line2 { left: 66%; animation-delay: -0.35s; }

    @keyframes roadMove {
      from { transform: translateY(-10px); }
      to { transform: translateY(900px); }
    }

    /* 能源車 */
    .car {
      position: absolute;
      z-index: 5;
      width: 125px;
      min-height: 74px;
      padding: 8px 5px;
      border: 3px solid white;
      border-radius: 18px 18px 12px 12px;
      color: white;
      text-align: center;
      font-weight: bold;
      box-shadow: 0 7px 0 rgba(0,0,0,0.25);
      user-select: none;
    }

    .car::before {
      content: "";
      display: block;
      width: 48px;
      height: 15px;
      margin: -17px auto 2px;
      border: 3px solid white;
      border-bottom: 0;
      border-radius: 16px 16px 0 0;
      background: #9dd9f3;
    }

    .car::after {
      content: "●              ●";
      position: absolute;
      bottom: -18px;
      left: 7px;
      font-size: 23px;
      color: #111827;
      letter-spacing: 2px;
    }

    .renewable {
      background: linear-gradient(135deg, #047857, #22c55e);
    }

    .nonrenewable {
      background: linear-gradient(135deg, #991b1b, #ea580c);
    }

    .car-icon {
      font-size: 22px;
    }

    .car-name {
      margin-top: 2px;
      font-size: 18px;
    }

    /* 地球 */
    #earth {
      position: absolute;
      z-index: 10;
      bottom: -105px;
      left: 50%;
      width: 330px;
      height: 230px;
      transform: translateX(-50%);
      border: 7px solid #bae6fd;
      border-radius: 50% 50% 0 0;
      background:
        radial-gradient(ellipse at 35% 35%, #86efac 0 10%, transparent 11%),
        radial-gradient(ellipse at 66% 45%, #4ade80 0 13%, transparent 14%),
        radial-gradient(ellipse at 48% 68%, #22c55e 0 15%, transparent 16%),
        radial-gradient(circle at 50% 38%, #38bdf8, #0284c7 58%, #075985);
      box-shadow: 0 -5px 28px #38bdf8;
    }

    #earth-label {
      position: absolute;
      top: 24px;
      width: 100%;
      text-align: center;
      font-weight: bold;
      text-shadow: 0 2px 3px #082f49;
    }

    .earth-good {
      animation: earthGood 0.45s;
    }

    .earth-bad {
      animation: earthBad 0.45s;
    }

    @keyframes earthGood {
      50% { box-shadow: 0 -5px 45px 15px #4ade80; }
    }

    @keyframes earthBad {
      25% { transform: translateX(calc(-50% - 10px)); }
      75% { transform: translateX(calc(-50% + 10px)); }
    }

    /* 遊戲回饋 */
    #message {
      position: absolute;
      z-index: 30;
      top: 78px;
      left: 50%;
      width: 88%;
      transform: translateX(-50%);
      padding: 10px;
      border-radius: 12px;
      text-align: center;
      font-weight: bold;
      opacity: 0;
      transition: opacity 0.2s;
      pointer-events: none;
    }

    #message.show {
      opacity: 1;
    }

    .good {
      background: #86efac;
      color: #052e16;
    }

    .bad {
      background: #fda4af;
      color: #450a0a;
    }

    /* 視窗 */
    .overlay {
      position: absolute;
      z-index: 50;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      background: rgba(2, 6, 23, 0.8);
    }

    .panel {
      width: 100%;
      max-width: 420px;
      padding: 24px;
      border-radius: 22px;
      background: linear-gradient(145deg, #12345a, #06152d);
      border: 2px solid rgba(255,255,255,0.2);
      text-align: center;
    }

    .panel h1 {
      margin-top: 0;
      color: #fef08a;
    }

    .rules {
      padding: 12px;
      border-radius: 12px;
      background: rgba(255,255,255,0.1);
      text-align: left;
      line-height: 1.8;
    }

    .main-button,
    .answer-button {
      width: 100%;
      margin-top: 14px;
      padding: 14px;
      border: 0;
      border-radius: 12px;
      font-size: 19px;
      font-weight: bold;
    }

    .main-button {
      background: linear-gradient(135deg, #facc15, #f97316);
      color: #451a03;
    }

    .answer-button {
      background: #e0f2fe;
      color: #082f49;
    }

    .question-car {
      padding: 12px;
      border-radius: 14px;
      background: #dc2626;
      border: 3px solid #fef08a;
      font-weight: bold;
    }

    #questionText {
      margin: 20px 0 8px;
      font-size: 21px;
      font-weight: bold;
      line-height: 1.5;
    }

    #finalScore {
      margin: 22px 0;
      color: #fef08a;
      font-size: 44px;
      font-weight: bold;
    }

    .hidden {
      display: none;
    }
  </style>
</head>

<body>
  <main id="game">
    <div class="road-line line1"></div>
    <div class="road-line line2"></div>

    <div id="hud">
      <div class="hud-box">得分：<span id="score">50</span></div>
      <div class="hud-box">速度：<span id="speed">最慢速</span></div>
    </div>

    <div id="message"></div>

    <div id="earth">
      <div id="earth-label">🌍 地球防護區</div>
    </div>

    <!-- 開始畫面 -->
    <section id="startScreen" class="overlay">
      <div class="panel">
        <h1>🏎️ 能源賽車</h1>
        <h2>地球守護任務</h2>

        <div class="rules">
          ✅ 點擊「非再生能源」車。<br>
          🌱 不要點擊「再生能源」車，讓它進入地球。<br>
          ⚠️ 分數低於 0 分時，任務失敗。<br>
          ❓ 每達 100 分，會出現突發題目車。
        </div>

        <button class="main-button" onclick="startGame()">開始遊戲</button>
      </div>
    </section>

    <!-- 題目畫面 -->
    <section id="questionScreen" class="overlay hidden">
      <div class="panel">
        <div class="question-car">🚨 突發題目車來襲！</div>
        <div id="questionText"></div>
        <div id="answers"></div>
        <p>答對 +50 分；答錯 −50 分</p>
      </div>
    </section>

    <!-- 結算畫面 -->
    <section id="endScreen" class="overlay hidden">
      <div class="panel">
        <h1>地球防護任務結束</h1>
        <p>最後加分後的總成績</p>
        <div id="finalScore">0 分</div>
        <button class="main-button" onclick="startGame()">再玩一次</button>
      </div>
    </section>
  </main>

  <script>
    const renewable = [
      { name: "太陽能", icon: "☀️", type: "renewable" },
      { name: "風力能", icon: "🌬️", type: "renewable" },
      { name: "水力能", icon: "💧", type: "renewable" },
      { name: "地熱能", icon: "🌋", type: "renewable" },
      { name: "生質能", icon: "🌿", type: "renewable" },
      { name: "海洋能", icon: "🌊", type: "renewable" }
    ];

    const nonrenewable = [
      { name: "煤炭", icon: "🪨", type: "nonrenewable" },
      { name: "石油", icon: "🛢️", type: "nonrenewable" },
      { name: "天然氣", icon: "🔥", type: "nonrenewable" },
      { name: "核能", icon: "⚛️", type: "nonrenewable" }
    ];

    const questions = [
      { text: "哪一項屬於再生能源？", answers: ["石油", "海洋能"], correct: 1 },
      { text: "煤炭屬於哪一類能源？", answers: ["再生能源", "非再生能源"], correct: 1 },
      { text: "哪一項是非再生能源？", answers: ["天然氣", "風力能"], correct: 0 },
      { text: "下列哪一項不是非再生能源？", answers: ["地熱能", "核能"], correct: 0 },
      { text: "太陽能車應該怎麼處理？", answers: ["讓它進入地球", "點擊攔截"], correct: 0 },
      { text: "石油車接近地球時，應該怎麼做？", answers: ["點擊攔截", "讓它進入地球"], correct: 0 }
    ];

    const game = document.getElementById("game");
    const earth = document.getElementById("earth");
    const scoreText = document.getElementById("score");
    const speedText = document.getElementById("speed");
    const message = document.getElementById("message");
    const startScreen = document.getElementById("startScreen");
    const questionScreen = document.getElementById("questionScreen");
    const endScreen = document.getElementById("endScreen");
    const questionText = document.getElementById("questionText");
    const answers = document.getElementById("answers");
    const finalScore = document.getElementById("finalScore");

    let score = 50;
    let cars = [];
    let running = false;
    let questionActive = false;
    let lastTime = 0;
    let spawnTime = 0;
    let nextQuestion = 100;
    let animationId;

    function randomItem(array) {
      return array[Math.floor(Math.random() * array.length)];
    }

    function getSpeedData() {
      const level = Math.min(Math.floor(Math.max(score, 0) / 100), 10);

      let label = "最慢速";
      if (level >= 6) label = "中快速";
      else if (level >= 3) label = "中速";
      else if (level >= 1) label = "慢速";

      return {
        fallSpeed: 105 + level * 12,
        spawnInterval: Math.max(620, 1250 - level * 55),
        label
      };
    }

    function updateHud() {
      scoreText.textContent = score;
      speedText.textContent = getSpeedData().label;
    }

    function showMessage(text, style) {
      message.textContent = text;
      message.className = "";
      message.id = "message";
      message.classList.add(style, "show");

      setTimeout(() => {
        message.classList.remove("show");
      }, 850);
    }

    function changeScore(points, text, style) {
      score += points;
      updateHud();
      showMessage(text, style);

      if (score < 0) {
        endGame();
        return;
      }

      if (!questionActive && score >= nextQuestion) {
        nextQuestion += 100;
        setTimeout(showQuestion, 400);
      }
    }

    function createCar() {
      const energy = randomItem([...renewable, ...nonrenewable]);

      const carElement = document.createElement("button");
      carElement.className = `car ${energy.type}`;
      carElement.innerHTML = `
        <div class="car-icon">${energy.icon}</div>
        <div class="car-name">${energy.name}</div>
      `;

      const x = 35 + Math.random() * (game.clientWidth - 160);

      const car = {
        element: carElement,
        type: energy.type,
        y: -90,
        removed: false
      };

      carElement.style.left = `${x}px`;
      carElement.style.top = `${car.y}px`;

      carElement.addEventListener("click", () => clickCar(car));

      cars.push(car);
      game.appendChild(carElement);
    }

    function removeCar(car) {
      if (car.removed) return;
      car.removed = true;
      car.element.remove();
    }

    function clickCar(car) {
      if (!running || questionActive || car.removed) return;

      removeCar(car);

      if (car.type === "nonrenewable") {
        changeScore(10, "成功攔截！＋10", "good");
      } else {
        changeScore(-10, "再生能源應進入地球！−10", "bad");
      }
    }

    function reachEarth(car) {
      if (car.removed) return;

      removeCar(car);

      if (car.type === "renewable") {
        earth.classList.add("earth-good");
        setTimeout(() => earth.classList.remove("earth-good"), 500);
        changeScore(10, "綠色能量補充！＋10", "good");
      } else {
        earth.classList.add("earth-bad");
        setTimeout(() => earth.classList.remove("earth-bad"), 500);
        changeScore(-10, "地球受到污染！−10", "bad");
      }
    }

    function showQuestion() {
      if (!running || questionActive) return;

      questionActive = true;
      const question = randomItem(questions);

      questionText.textContent = question.text;
      answers.innerHTML = "";

      question.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.className = "answer-button";
        button.textContent = `${index === 0 ? "A" : "B"}．${answer}`;

        button.onclick = () => {
          questionScreen.classList.add("hidden");
          questionActive = false;

          if (index === question.correct) {
            changeScore(50, "判斷正確！＋50", "good");
          } else {
            changeScore(-50, "判斷失誤！−50", "bad");
          }
        };

        answers.appendChild(button);
      });

      questionScreen.classList.remove("hidden");
    }

    function loop(time) {
      if (!running) return;

      if (!lastTime) lastTime = time;
      const delta = Math.min((time - lastTime) / 1000, 0.05);
      lastTime = time;

      if (!questionActive) {
        const speed = getSpeedData();
        spawnTime += delta * 1000;

        if (spawnTime >= speed.spawnInterval) {
          createCar();
          spawnTime = 0;
        }

        const earthTop = earth.offsetTop + 30;

        cars.forEach(car => {
          if (car.removed) return;

          car.y += speed.fallSpeed * delta;
          car.element.style.top = `${car.y}px`;

          if (car.y + car.element.offsetHeight >= earthTop) {
            reachEarth(car);
          }
        });

        cars = cars.filter(car => !car.removed);
      }

      animationId = requestAnimationFrame(loop);
    }

    function clearCars() {
      cars.forEach(car => car.element.remove());
      cars = [];
    }

    function startGame() {
      cancelAnimationFrame(animationId);
      clearCars();

      score = 50;
      running = true;
      questionActive = false;
      lastTime = 0;
      spawnTime = 0;
      nextQuestion = 100;

      updateHud();
      startScreen.classList.add("hidden");
      questionScreen.classList.add("hidden");
      endScreen.classList.add("hidden");

      animationId = requestAnimationFrame(loop);
    }

    function endGame() {
      running = false;
      questionActive = false;
      cancelAnimationFrame(animationId);

      clearCars();
      questionScreen.classList.add("hidden");
      finalScore.textContent = `${score} 分`;
      endScreen.classList.remove("hidden");
    }
  </script>
</body>
</html>
