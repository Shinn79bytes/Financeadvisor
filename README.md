# Financeadvisor
Helps teens to learn about money management which serves as the fundamemtals for creating start ups
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Teen Finance App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(to bottom right, #d8b4fe, #93c5fd);
      margin: 0;
      padding: 20px;
    }
    h1 {
      text-align: center;
      color: #333;
    }
    .card {
      background: white;
      border-radius: 15px;
      padding: 20px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      margin: 20px auto;
      max-width: 400px;
    }
    .progress-bar {
      width: 100%;
      background: #eee;
      border-radius: 10px;
      overflow: hidden;
      height: 12px;
    }
    .progress {
      height: 12px;
      background: #8b5cf6;
      width: 0%;
      transition: width 0.3s;
    }
    input, button {
      padding: 10px;
      margin-top: 10px;
      border: none;
      border-radius: 8px;
    }
    input {
      width: 65%;
      background: #f3f4f6;
    }
    button {
      background: #3b82f6;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #2563eb;
    }
  </style>
</head>
<body>
  <h1>💸 Teen Finance</h1>

  <div class="card">
    <h2>💰 Savings Goal</h2>
    <p>Goal: ₹<span id="goal">5000</span></p>
    <p>Saved: ₹<span id="saved">1200</span></p>
    <div class="progress-bar">
      <div id="progress" class="progress"></div>
    </div>

    <input type="number" id="amount" placeholder="Add amount">
    <button onclick="addAmount()">Add</button>
    <p id="message" style="color:green; font-weight:bold;"></p>
  </div>

  <div class="card">
    <h2>📊 Budget Overview</h2>
    <p>🍔 Food: ₹1500</p>
    <p>🎮 Games: ₹800</p>
    <p>🎉 Outings: ₹1200</p>
  </div>

  <div class="card">
    <h2>📘 Finance Tip</h2>
    <p><em>“Save at least 20% of your pocket money. Future-you will thank you!”</em></p>
  </div>

  <script>
    let goal = 5000;
    let saved = 1200;

    function updateProgress() {
      const progress = document.getElementById("progress");
      const percent = (saved / goal) * 100;
      progress.style.width = percent + "%";

      const message = document.getElementById("message");
      message.textContent = percent >= 100 ? "🎉 Goal Achieved!" : "";
      document.getElementById("saved").textContent = saved;
    }

    function addAmount() {
      const input = document.getElementById("amount");
      const value = Number(input.value);
      if (value > 0) {
        saved += value;
        updateProgress();
      }
      input.value = "";
    }

    updateProgress();
  </script>
</body>
</html>
