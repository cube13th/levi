<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>環保敲｜能源分類遊戲</title>

  <style>
    * {
      box-sizing: border-box;
    }

    :root {
      --green-dark: #1b5e20;
      --green: #2e7d32;
      --green-light: #c8e6c9;
      --yellow: #ffd54f;
      --red: #c62828;
      --blue: #1565c0;
      --paper: #fffdf5;
      --text: #253238;
    }

    body {
      margin: 0;
      min-height: 100vh;
      color: var(--text);
      font-family:
        "Noto Sans TC", "Microsoft JhengHei", Arial, sans-serif;
      background:
        linear-gradient(rgba(255, 255, 255, 0.72), rgba(255, 255, 255, 0.72)),
        linear-gradient(135deg, #a5d6a7, #e8f5e9);
    }

    button,
    input,
    select {
      font: inherit;
    }

    button {
      cursor: pointer;
    }

    .page {
      width: min(1180px, 94%);
      margin: 0 auto;
      padding: 22px 0 40px;
    }

    header {
      margin-bottom: 18px;
      text-align: center;
    }

    h1 {
      margin: 0;
      color: var(--green-dark);
      font-size: clamp(2rem, 5vw, 3.6rem);
      letter-spacing: 0.08em;
    }

    .subtitle {
      margin: 8px 0 0;
      color: #46634b;
      font-size: 1.05rem;
    }

    .panel {
      padding: 18px;
      border: 2px solid #81c784;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.94);
      box-shadow: 0 8px 24px rgba(27, 94, 32, 0.12);
    }

    .top-panel {
      margin-bottom: 16px;
    }

    .status-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .status-card {
      min-height: 84px;
      padding: 12px;
      border-radius: 14px;
      text-align: center;
      background: #f1f8e9;
      border: 1px solid #c5e1a5;
    }

    .status-label {
      display: block;
      margin-bottom: 4px;
      color: #55705a;
      font-size: 0.92rem;
    }

    .status-value {
      color: var(--green-dark);
      font-size: clamp(1.5rem, 4vw, 2.2rem);
      font-weight: 800;
    }

    .instruction {
      margin: 16px 0 8px;
      padding: 14px;
      border-radius: 14px;
      color: #1d3d22;
      background: var(--yellow);
      text-align: center;
      font-size: clamp(1.15rem, 3vw, 1.55rem);
      font-weight: 800;
    }

    .feedback {
      min-height: 30px;
      margin: 8px 0 0;
      text-align: center;
      font-weight: 700;
    }

    .feedback.good {
      color: var(--green);
    }

    .feedback.bad {
      color: var(--red);
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-top: 14px;
    }

    .main-button {
      min-width: 132px;
      padding: 11px 18px;
      border: 0;
      border-radius: 999px;
      color: white;
      background: var(--green);
      font-weight: 800;
      box-shadow: 0 4px 0 #174d1b;
    }

    .main-button:hover:not(:disabled) {
      filter: brightness(1.08);
      transform: translateY(-1px);
    }

    .main-button:active:not(:disabled) {
      box-shadow: 0 2px 0 #174d1b;
      transform: translateY(2px);
    }

    .main-button.secondary {
      color: var(--green-dark);
      background: #dcedc8;
      box-shadow: 0 4px 0 #9ccc65;
    }

    .main-button:disabled {
      cursor: not-allowed;
      opacity: 0.55;
    }

    .settings {
      display: none;
      margin-top: 16px;
      padding-top: 16px;
      border-top: 1px dashed #81c784;
    }

    .settings.open {
      display: block;
    }

    .settings h2,
    .leaderboard h2 {
      margin: 0 0 12px;
      color: var(--green-dark);
      font-size: 1.3rem;
    }

    .settings-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .field label {
      font-size: 0.9rem;
      font-weight: 700;
    }

    .field input,
    .field select {
      width: 100%;
      padding: 9px;
      border: 1px solid #9e9e9e;
      border-radius: 8px;
      background: white;
    }

    .help {
      margin: 12px 0 0;
      color: #546e5a;
      font-size: 0.88rem;
    }

    .layout {
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(250px, 1fr);
      gap: 16px;
      align-items: start;
    }

    .game-area {
      position: relative;
      min-height: 540px;
      padding: 20px;
      overflow: hidden;
      border: 8px solid #8d6e63;
      border-radius: 28px;
      background:
        radial-gradient(circle at 15% 10%, #9ccc65 0 5%, transparent 6%),
        radial-gradient(circle at 85% 18%, #81c784 0 4%, transparent 5%),
        linear-gradient(#9ccc65 0 20%, #795548 21% 100%);
      box-shadow: inset 0 0 28px rgba(0, 0, 0, 0.18);
    }

    .holes {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 28px 22px;
      align-content: center;
      min-height: 492px;
    }

    .hole {
      position: relative;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      min-height: 125px;
      padding-bottom: 13px;
      overflow: hidden;
      border-radius: 50%;
      background:
        radial-gradient(ellipse at center, #21130e 0 42%, #4e342e 58%, #795548 72%);
      box-shadow:
        inset 0 14px 12px rgba(0, 0, 0, 0.65),
        0 7px 0 #5d4037;
    }

    .energy-target {
      position: relative;
      width: 86%;
      min-height: 92px;
      padding: 12px 8px;
      border: 4px solid #5d4037;
      border-radius: 45% 45% 24% 24%;
      color: #263238;
      background: #fff8e1;
      font-size: clamp(0.95rem, 2.1vw, 1.25rem);
      font-weight: 900;
      line-height: 1.3;
      box-shadow: 0 5px 0 rgba(0, 0, 0, 0.25);
      animation: rise 0.23s ease-out;
    }

    .energy-target::before {
      content: "⚡";
      display: block;
      font-size: 1.45rem;
    }

    .energy-target:hover:not(:disabled) {
      background: #fff59d;
      transform: translateY(-4px);
    }

    .energy-target.correct {
      color: white;
      background: var(--green);
      border-color: #174d1b;
    }

    .energy-target.wrong {
      color: white;
      background: var(--red);
      border-color: #7f0000;
    }

    @keyframes rise {
      from {
        opacity: 0;
        transform: translateY(80px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .cover-message {
      position: absolute;
      z-index: 10;
      inset: 50% auto auto 50%;
      width: min(86%, 460px);
      padding: 24px;
      border-radius: 18px;
      background: rgba(255, 255, 255, 0.95);
      text-align: center;
      transform: translate(-50%, -50%);
      box-shadow: 0 10px 35px rgba(0, 0, 0, 0.25);
    }

    .cover-message.hidden {
      display: none;
    }

    .cover-message h2 {
      margin-top: 0;
      color: var(--green-dark);
    }

    .rules {
      margin: 12px 0 0;
      padding-left: 22px;
      text-align: left;
      line-height: 1.7;
    }

    .leaderboard {
      min-height: 310px;
    }

    .leaderboard ol {
      margin: 0;
      padding-left: 28px;
    }

    .leaderboard li {
      margin: 8px 0;
      padding: 8px;
      border-radius: 8px;
      background: #f1f8e9;
    }

    .record-score {
      color: var(--green-dark);
      font-weight: 900;
    }

    .record-date {
      display: block;
      margin-top: 2px;
      color: #607d68;
      font-size: 0.78rem;
    }

    .empty-record {
      color: #607d68;
      line-height: 1.6;
    }

    @media (max-width: 880px) {
      .layout {
        grid-template-columns: 1fr;
      }

      .settings-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .game-area {
        min-height: 490px;
      }

      .holes {
        min-height: 440px;
      }
    }

    @media (max-width: 560px) {
      .page {
        width: 96%;
      }

      .status-grid {
        grid-template-columns: 1fr;
      }

      .settings-grid {
        grid-template-columns: 1fr;
      }

      .game-area {
        min-height: 460px;
        padding: 12px;
      }

      .holes {
        min-height: 420px;
        gap: 22px 9px;
      }

      .hole {
        min-height: 105px;
      }

      .energy-target {
        width: 94%;
        min-height: 82px;
        padding: 8px 3px;
      }
    }
  </style>
</head>

<body>
  <main class="page">
    <header>
      <h1>環保敲</h1>
      <p class="subtitle">看清楚每回合指令，敲擊指定的能源種類！</p>
    </header>

    <section class="panel top-panel">
      <div class="status-grid">
        <div class="status-card">
          <span class="status-label">剩餘時間</span>
          <strong id="timeDisplay" class="status-value">05:00</strong>
        </div>

        <div class="status-card">
          <span class="status-label">目前分數</span>
          <strong id="scoreDisplay" class="status-value">0</strong>
        </div>

        <div class="status-card">
          <span class="status-label">目前難度</span>
          <strong id="difficultyDisplay" class="status-value">普通</strong>
        </div>
      </div>

      <div id="instruction" class="instruction">
        按下「開始遊戲」準備挑戰
      </div>

      <p id="feedback" class="feedback" aria-live="polite"></p>

      <div class="controls">
        <button id="startButton" class="main-button" type="button">
          開始遊戲
        </button>

        <button id="settingsButton"
                class="main-button secondary"
                type="button"
                aria-expanded="false">
          設定
        </button>
      </div>

      <section id="settingsPanel" class="settings">
        <h2>遊戲設定</h2>

        <div class="settings-grid">
          <div class="field">
            <label for="initialSpeed">初始出現速度</label>
            <select id="initialSpeed">
              <option value="2000">慢（2 秒）</option>
              <option value="1600" selected>普通（1.6 秒）</option>
              <option value="1200">快（1.2 秒）</option>
            </select>
          </div>

          <div class="field">
            <label for="itemCount">每次出現數量</label>
            <input id="itemCount"
                   type="number"
                   min="1"
                   max="6"
                   value="3">
          </div>

          <div class="field">
            <label for="correctPoints">敲對加分</label>
            <input id="correctPoints"
                   type="number"
                   min="0"
                   max="100"
                   value="10">
          </div>

          <div class="field">
            <label for="wrongPoints">敲錯扣分</label>
            <input id="wrongPoints"
                   type="number"
                   min="0"
                   max="100"
                   value="3">
          </div>

          <div class="field">
            <label for="missPoints">漏掉目標扣分</label>
            <input id="missPoints"
                   type="number"
                   min="0"
                   max="100"
                   value="1">
          </div>

          <div class="field">
            <label for="missSeconds">漏掉目標扣秒</label>
            <input id="missSeconds"
                   type="number"
                   min="0"
                   max="30"
                   value="2">
          </div>

          <div class="field">
            <label for="difficulty">難度</label>
            <select id="difficulty">
              <option value="easy">簡單</option>
              <option value="normal" selected>普通</option>
              <option value="hard">困難</option>
            </select>
          </div>
        </div>

        <p class="help">
          設定只能在遊戲開始前修改。速度會在遊戲過程中逐漸加快。
        </p>
      </section>
    </section>

    <div class="layout">
      <section class="game-area" aria-label="打地鼠遊戲區">
        <div id="coverMessage" class="cover-message">
          <h2>遊戲規則</h2>
          <ul class="rules">
            <li>每回合會指定要找「再生能源」或「非再生能源」。</li>
            <li>敲對預設加 10 分。</li>
            <li>敲錯預設扣 3 分，並顯示正確分類。</li>
            <li>漏掉指定能源，預設扣 1 分及 2 秒。</li>
            <li>遊戲原始時間為 5 分鐘，速度會逐漸加快。</li>
          </ul>
        </div>

        <div id="holes" class="holes"></div>
      </section>

      <aside class="panel leaderboard">
        <h2>本機排行榜</h2>
        <div id="leaderboardList"></div>
      </aside>
    </div>
  </main>

  <script>
    "use strict";

    const ENERGY_DATA = [
      { name: "太陽能", type: "renewable" },
      { name: "風力能", type: "renewable" },
      { name: "水力能", type: "renewable" },
      { name: "地熱能", type: "renewable" },
      { name: "生質能", type: "renewable" },
      { name: "煤炭", type: "nonrenewable" },
      { name: "石油", type: "nonrenewable" },
      { name: "天然氣", type: "nonrenewable" },
      { name: "核能", type: "nonrenewable" },
      { name: "頁岩氣", type: "nonrenewable" }
    ];

    const TYPE_LABELS = {
      renewable: "再生能源",
      nonrenewable: "非再生能源"
    };

    const DIFFICULTY_LABELS = {
      easy: "簡單",
      normal: "普通",
      hard: "困難"
    };

    const STORAGE_KEY = "ecoWhackLeaderboard";
    const GAME_SECONDS = 300;
    const HOLE_COUNT = 9;

    const holesElement = document.getElementById("holes");
    const timeDisplay = document.getElementById("timeDisplay");
    const scoreDisplay = document.getElementById("scoreDisplay");
    const difficultyDisplay =
      document.getElementById("difficultyDisplay");
    const instructionElement =
      document.getElementById("instruction");
    const feedbackElement = document.getElementById("feedback");
    const startButton = document.getElementById("startButton");
    const settingsButton =
      document.getElementById("settingsButton");
    const settingsPanel =
      document.getElementById("settingsPanel");
    const coverMessage =
      document.getElementById("coverMessage");
    const leaderboardList =
      document.getElementById("leaderboardList");

    const settingInputs = [
      document.getElementById("initialSpeed"),
      document.getElementById("itemCount"),
      document.getElementById("correctPoints"),
      document.getElementById("wrongPoints"),
      document.getElementById("missPoints"),
      document.getElementById("missSeconds"),
      document.getElementById("difficulty")
    ];

    let gameRunning = false;
    let score = 0;
    let remainingSeconds = GAME_SECONDS;
    let elapsedSeconds = 0;
    let requiredType = "renewable";
    let activeTargets = [];

    let settings = {};
    let clockTimer = null;
    let spawnTimer = null;
    let feedbackTimer = null;

    function createHoles() {
      holesElement.innerHTML = "";

      for (let index = 0; index < HOLE_COUNT; index += 1) {
        const hole = document.createElement("div");
        hole.className = "hole";
        hole.dataset.index = index;
        holesElement.appendChild(hole);
      }
    }

    function shuffle(array) {
      const copy = [...array];

      for (let index = copy.length - 1; index > 0; index -= 1) {
        const randomIndex =
          Math.floor(Math.random() * (index + 1));

        [copy[index], copy[randomIndex]] =
          [copy[randomIndex], copy[index]];
      }

      return copy;
    }

    function clampNumber(value, minimum, maximum) {
      const parsed = Number(value);

      if (Number.isNaN(parsed)) {
        return minimum;
      }

      return Math.min(maximum, Math.max(minimum, parsed));
    }

    function readSettings() {
      settings = {
        initialSpeed: clampNumber(
          document.getElementById("initialSpeed").value,
          700,
          4000
        ),
        itemCount: clampNumber(
          document.getElementById("itemCount").value,
          1,
          6
        ),
        correctPoints: clampNumber(
          document.getElementById("correctPoints").value,
          0,
          100
        ),
        wrongPoints: clampNumber(
          document.getElementById("wrongPoints").value,
          0,
          100
        ),
        missPoints: clampNumber(
          document.getElementById("missPoints").value,
          0,
          100
        ),
        missSeconds: clampNumber(
          document.getElementById("missSeconds").value,
          0,
          30
        ),
        difficulty: document.getElementById("difficulty").value
      };
    }

    function setSettingsDisabled(disabled) {
      settingInputs.forEach((input) => {
        input.disabled = disabled;
      });

      settingsButton.disabled = disabled;
    }

    function formatTime(seconds) {
      const safeSeconds = Math.max(0, seconds);
      const minutes = Math.floor(safeSeconds / 60);
      const remainder = safeSeconds % 60;

      return (
        String(minutes).padStart(2, "0") +
        ":" +
        String(remainder).padStart(2, "0")
      );
    }

    function updateStatus() {
      timeDisplay.textContent = formatTime(remainingSeconds);
      scoreDisplay.textContent = score;
      difficultyDisplay.textContent =
        DIFFICULTY_LABELS[settings.difficulty] || "普通";
    }

    function showFeedback(message, type) {
      clearTimeout(feedbackTimer);

      feedbackElement.textContent = message;
      feedbackElement.className = "feedback " + type;

      feedbackTimer = setTimeout(() => {
        feedbackElement.textContent = "";
        feedbackElement.className = "feedback";
      }, 1300);
    }

    function chooseInstruction() {
      requiredType =
        Math.random() < 0.5
          ? "renewable"
          : "nonrenewable";

      instructionElement.textContent =
        "本回合請敲：" + TYPE_LABELS[requiredType];
    }

    function chooseRoundEnergy() {
      const matching = ENERGY_DATA.filter(
        (energy) => energy.type === requiredType
      );

      const firstTarget =
        matching[Math.floor(Math.random() * matching.length)];

      const remainingEnergy = ENERGY_DATA.filter(
        (energy) => energy.name !== firstTarget.name
      );

      return [
        firstTarget,
        ...shuffle(remainingEnergy).slice(
          0,
          settings.itemCount - 1
        )
      ];
    }

    function getCurrentSpawnDelay() {
      const acceleration = {
        easy: 1.5,
        normal: 2.8,
        hard: 4.2
      };

      const factor =
        acceleration[settings.difficulty] ||
        acceleration.normal;

      const minimumDelay = {
        easy: 750,
        normal: 550,
        hard: 420
      };

      return Math.max(
        minimumDelay[settings.difficulty] || 550,
        settings.initialSpeed - elapsedSeconds * factor
      );
    }

    function clearTargets(applyMissPenalty) {
      let missedCount = 0;

      activeTargets.forEach((target) => {
        if (
          applyMissPenalty &&
          !target.handled &&
          target.energy.type === requiredType
        ) {
          missedCount += 1;
        }

        target.element.remove();
      });

      activeTargets = [];

      if (missedCount > 0 && gameRunning) {
        const pointPenalty = missedCount * settings.missPoints;
        const timePenalty = missedCount * settings.missSeconds;

        score -= pointPenalty;
        remainingSeconds =
          Math.max(0, remainingSeconds - timePenalty);

        showFeedback(
          "漏掉 " + missedCount + " 個指定能源：-" +
          pointPenalty + " 分、-" + timePenalty + " 秒",
          "bad"
        );

        updateStatus();

        if (remainingSeconds <= 0) {
          endGame();
        }
      }
    }

    function spawnRound() {
      if (!gameRunning) {
        return;
      }

      clearTargets(true);

      if (!gameRunning) {
        return;
      }

      chooseInstruction();

      const selectedEnergy = shuffle(chooseRoundEnergy());
      const selectedHoles =
        shuffle([...Array(HOLE_COUNT).keys()])
          .slice(0, settings.itemCount);

      selectedEnergy.forEach((energy, index) => {
        const hole =
          holesElement.children[selectedHoles[index]];

        const targetButton =
          document.createElement("button");

        targetButton.type = "button";
        targetButton.className = "energy-target";
        targetButton.textContent = energy.name;
        targetButton.setAttribute(
          "aria-label",
          "能源：" + energy.name
        );

        const targetRecord = {
          element: targetButton,
          energy,
          handled: false
        };

        targetButton.addEventListener("click", () => {
          handleTargetClick(targetRecord);
        });

        activeTargets.push(targetRecord);
        hole.appendChild(targetButton);
      });

      spawnTimer = setTimeout(
        spawnRound,
        getCurrentSpawnDelay()
      );
    }

    function handleTargetClick(target) {
      if (!gameRunning || target.handled) {
        return;
      }

      target.handled = true;
      target.element.disabled = true;

      const typeName = TYPE_LABELS[target.energy.type];

      if (target.energy.type === requiredType) {
        score += settings.correctPoints;
        target.element.classList.add("correct");

        showFeedback(
          "答對了！" + target.energy.name +
          "是" + typeName +
          "，+" + settings.correctPoints + " 分",
          "good"
        );
      } else {
        score -= settings.wrongPoints;
        target.element.classList.add("wrong");

        showFeedback(
          "答錯了！" + target.energy.name +
          "是" + typeName +
          "，-" + settings.wrongPoints + " 分",
          "bad"
        );
      }

      updateStatus();

      setTimeout(() => {
        target.element.remove();
      }, 350);
    }

    function clockTick() {
      if (!gameRunning) {
        return;
      }

      remainingSeconds -= 1;
      elapsedSeconds += 1;
      updateStatus();

      if (remainingSeconds <= 0) {
        endGame();
      }
    }

    function startGame() {
      if (gameRunning) {
        return;
      }

      readSettings();

      gameRunning = true;
      score = 0;
      elapsedSeconds = 0;
      remainingSeconds = GAME_SECONDS;
      activeTargets = [];

      coverMessage.classList.add("hidden");
      settingsPanel.classList.remove("open");
      settingsButton.setAttribute("aria-expanded", "false");

      setSettingsDisabled(true);

      startButton.disabled = true;
      startButton.textContent = "遊戲進行中";

      feedbackElement.textContent = "";
      updateStatus();
      spawnRound();

      clockTimer = setInterval(clockTick, 1000);
    }

    function endGame() {
      if (!gameRunning) {
        return;
      }

      gameRunning = false;

      clearInterval(clockTimer);
      clearTimeout(spawnTimer);
      clearTimeout(feedbackTimer);

      activeTargets.forEach((target) => {
        target.element.remove();
      });
      activeTargets = [];

      remainingSeconds = Math.max(0, remainingSeconds);
      updateStatus();

      instructionElement.textContent = "遊戲結束";
      feedbackElement.textContent =
        "本次得分：" + score + " 分";
      feedbackElement.className = "feedback good";

      coverMessage.innerHTML = `
        <h2>遊戲結束</h2>
        <p>你的得分是：</p>
        <p class="status-value">${score} 分</p>
        <p>成績已儲存在這台裝置。</p>
      `;
      coverMessage.classList.remove("hidden");

      saveScore(score);
      renderLeaderboard();

      setSettingsDisabled(false);
      startButton.disabled = false;
      startButton.textContent = "再玩一次";
    }

    function loadLeaderboard() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        const parsed = saved ? JSON.parse(saved) : [];

        return Array.isArray(parsed) ? parsed : [];
      } catch (error) {
        return [];
      }
    }

    function saveScore(finalScore) {
      const records = loadLeaderboard();

      records.push({
        score: finalScore,
        date: new Date().toLocaleString("zh-TW", {
          year: "numeric",
          month: "2-digit",
          day: "2-digit",
          hour: "2-digit",
          minute: "2-digit"
        })
      });

      records.sort((a, b) => b.score - a.score);
      const topRecords = records.slice(0, 10);

      try {
        localStorage.setItem(
          STORAGE_KEY,
          JSON.stringify(topRecords)
        );
      } catch (error) {
        console.warn("無法儲存排行榜。", error);
      }
    }

    function renderLeaderboard() {
      const records = loadLeaderboard();

      if (records.length === 0) {
        leaderboardList.innerHTML = `
          <p class="empty-record">
            還沒有遊戲紀錄。<br>
            完成一局後，成績會顯示在這裡。
          </p>
        `;
        return;
      }

      const list = document.createElement("ol");

      records.forEach((record) => {
        const item = document.createElement("li");

        const scoreText = document.createElement("span");
        scoreText.className = "record-score";
        scoreText.textContent = record.score + " 分";

        const dateText = document.createElement("span");
        dateText.className = "record-date";
        dateText.textContent = record.date;

        item.append(scoreText, dateText);
        list.appendChild(item);
      });

      leaderboardList.innerHTML = "";
      leaderboardList.appendChild(list);
    }

    settingsButton.addEventListener("click", () => {
      const isOpen =
        settingsPanel.classList.toggle("open");

      settingsButton.setAttribute(
        "aria-expanded",
        String(isOpen)
      );
    });

    startButton.addEventListener("click", startGame);

    createHoles();
    readSettings();
    updateStatus();
    renderLeaderboard();
  </script>
</body>
</html>
