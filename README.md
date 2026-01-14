<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ECTRIC CIRCUIT GAME ⚡️</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Meiryo:wght@700&family=Helvetica:wght@700&display=swap');

    * { margin:0; padding:0; box-sizing:border-box; }
    body {
      background:#0f0f11;
      color:#ffffff;
      font-family: 'Meiryo', 'Helvetica', sans-serif;
      height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      overflow:hidden;
    }

    .container {
      width:100%;
      max-width:680px;
      padding:20px;
      text-align:center;
    }

    h1 {
      font-size:3.2rem;
      color:#00ff9d;
      margin-bottom:20px;
      text-shadow:0 0 20px #00ff9d;
    }

    .status {
      display:flex;
      justify-content:space-between;
      font-size:1.4rem;
      margin:20px 0;
      color:#cccccc;
    }

    .score { color:#ffd700; font-weight:bold; }

    .hp-bar {
      width:100%;
      height:30px;
      background:#1e1e24;
      border-radius:15px;
      overflow:hidden;
      margin:15px 0;
    }

    .hp-fill {
      height:100%;
      width:100%;
      background:#00ff9d;
      transition:width 0.5s ease;
    }

    .hp-text {
      color:#00ff9d;
      font-size:1.5rem;
      margin-bottom:8px;
    }

    .question {
      font-size:1.8rem;
      line-height:1.5;
      margin:40px 0 60px;
      min-height:120px;
    }

    .options {
      display:grid;
      grid-template-columns:1fr 1fr;
      gap:20px;
      margin-bottom:40px;
    }

    .option-btn {
      background:#1e1e24;
      border:none;
      border-radius:12px;
      padding:25px 20px;
      font-size:1.5rem;
      color:white;
      cursor:pointer;
      transition:all 0.3s;
      text-align:center;
      min-height:160px;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      box-shadow:0 4px 15px rgba(0,0,0,0.5);
    }

    .option-btn:hover {
      background:#2a2a35;
      transform:translateY(-5px);
    }

    .option-btn.correct {
      background:#00cc88 !important;
      color:black;
      box-shadow:0 0 30px #00ff9d;
    }

    .option-btn.wrong {
      background:#ff4d4d !important;
      box-shadow:0 0 30px #ff4d4d;
    }

    .label {
      font-size:3rem;
      font-weight:bold;
      margin-bottom:10px;
      color:#00ff9d;
    }

    .result {
      font-size:1.4rem;
      line-height:1.6;
      margin-top:30px;
      min-height:120px;
      color:#cccccc;
    }

    .result.good { color:#00ff9d; }
    .result.bad  { color:#ff4d4d; }

    .game-over {
      font-size:3rem;
      color:#ff4d4d;
      margin:60px 0;
      text-shadow:0 0 30px #ff4d4d;
    }
  </style>
</head>
<body>

<div class="container">
  <h1>ECTRIC CIRCUIT GAME ⚡️</h1>

  <div class="status">
    <span id="stage">STAGE 1 / 30</span>
    <span class="score" id="score">SCORE: 0</span>
  </div>

  <div class="hp-text" id="hp-text">HP : 100%</div>
  <div class="hp-bar">
    <div class="hp-fill" id="hp-fill"></div>
  </div>

  <div class="question" id="question"></div>

  <div class="options">
    <button class="option-btn" id="btnA">
      <div class="label">A</div>
      <div id="optA"></div>
    </button>
    <button class="option-btn" id="btnB">
      <div class="label">B</div>
      <div id="optB"></div>
    </button>
  </div>

  <div class="result" id="result">Choose correct road！⚡️</div>
</div>

<script>
const questions = [
  {
    q: "直列回路では、電流の大きさはどうなりますか？",
    options: ["全部同じ", "抵抗の大きいところで小さくなる", "抵抗の小さいところで大きくなる"],
    correct: 0,
    ok: "正解！直列では電流はどこでも同じ大きさです。",
    explain: "直列回路では電流は一本道なので、どの部分でも電流の大きさは同じになります。（Iは一定）"
  },
  // ... 請把你的其他29題完整貼進來 ...
  {
    q: "最後の問題！中2で習った電流・電圧・抵抗の関係を全部覚えた？",
    options: ["はい！全部覚えた！", "まだちょっと…", "忘れちゃった…"],
    correct: 0,
    ok: "素晴らしい！中2電学マスターだ！⚡️",
    explain: "お疲れ様でした！直列・並列・オームの法則・電力など、中2で習う重要なポイントをしっかり復習できましたね！"
  }
];

let currentLevel = 1;
let energy = 100;
let score = 0;
let shuffled = [...questions].sort(() => Math.random() - 0.5);

function updateUI() {
  document.getElementById("stage").textContent = `STAGE ${currentLevel} / ${questions.length}`;
  document.getElementById("score").textContent = `SCORE: ${score}`;
  document.getElementById("hp-text").textContent = `HP : ${energy}%`;
  document.getElementById("hp-fill").style.width = `${energy}%`;
}

function showQuestion() {
  if (currentLevel > questions.length) {
    document.getElementById("question").innerHTML = `<div class="game-over">🎉 ALL CLEAR! 🎉<br>Your Score: ${score}</div>`;
    document.querySelector(".options").style.display = "none";
    document.getElementById("result").textContent = "⚡️ You are the Electric Circuit Master! ⚡️";
    return;
  }

  const q = shuffled[currentLevel - 1];
  document.getElementById("question").textContent = q.q;
  document.getElementById("optA").textContent = q.options[0];
  document.getElementById("optB").textContent = q.options[1];

  document.getElementById("result").textContent = "Choose correct road！⚡️";
  document.getElementById("result").className = "result";

  const btnA = document.getElementById("btnA");
  const btnB = document.getElementById("btnB");

  btnA.onclick = () => checkAnswer(0);
  btnB.onclick = () => checkAnswer(1);

  btnA.disabled = false;
  btnB.disabled = false;
  btnA.className = "option-btn";
  btnB.className = "option-btn";
}

function checkAnswer(selected) {
  const q = shuffled[currentLevel - 1];
  const correct = q.correct;

  document.getElementById("btnA").disabled = true;
  document.getElementById("btnB").disabled = true;

  if (selected === correct) {
    score += 100;
    energy = Math.min(100, energy + 15);
    document.getElementById(`btn${selected === 0 ? 'A' : 'B'}`).classList.add("correct");
    document.getElementById("result").textContent = q.ok + "\n" + q.explain + "\n+100 points";
    document.getElementById("result").className = "result good";
  } else {
    score -= 30;
    energy -= 35;
    document.getElementById(`btn${selected === 0 ? 'A' : 'B'}`).classList.add("wrong");
    document.getElementById(`btn${correct === 0 ? 'A' : 'B'}`).classList.add("correct");
    document.getElementById("result").textContent = "wrong… -35% HP\n" + q.explain + "\n-30 points";
    document.getElementById("result").className = "result bad";
  }

  updateUI();

  if (energy <= 0) {
    document.getElementById("question").innerHTML = `<div class="game-over">💀 GAME OVER 💀<br>Score: ${score}</div>`;
    document.querySelector(".options").style.display = "none";
    document.getElementById("result").textContent = "HP is 0... Try again!";
    return;
  }

  setTimeout(() => {
    currentLevel++;
    showQuestion();
  }, 4500);
}

// 遊戲開始
updateUI();
showQuestion();
</script>
</body>
</html>
