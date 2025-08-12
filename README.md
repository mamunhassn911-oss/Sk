
DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Multiple Game Result Viewer</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f0f4f8;
      color: #222;
      padding: 20px;
      max-width: 600px;
      margin: auto;
    }
    h1 {
      text-align: center;
      margin-bottom: 25px;
      color: #2c3e50;
    }
    .game-box {
      background: white;
      padding: 15px 20px;
      margin-bottom: 15px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    .game-title {
      font-weight: bold;
      font-size: 1.2rem;
      color: #2980b9;
    }
    .result {
      font-size: 1.4rem;
      margin-top: 8px;
      color: #27ae60;
      font-weight: 600;
    }
    .time {
      font-size: 0.9rem;
      color: #555;
      margin-top: 4px;
    }
    .error {
      color: #e74c3c;
      font-weight: bold;
      margin-top: 4px;
    }
    button {
      display: block;
      margin: 25px auto;
      padding: 12px 30px;
      font-size: 1.1rem;
      background-color: #3498db;
      color: white;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }
    button:hover {
      background-color: #2980b9;
    }
  </style>
</head>
<body>

  <h1>Multiple Game Result Viewer</h1>

  <div id="gamesContainer"></div>

  <button onclick="fetchAllResults()">Refresh All Results</button>

  <script>
    const games = [
      { name: "Basinco", id: 7283 },
      { name: "Coin Toss", id: 7201 },
      { name: "Toss", id: 7210 },
      { name: "Colour", id: 7290 },
      { name: "Speed", id: 7230 },
      { name: "Game X", id: 7242 },
      { name: "Dice", id: 7251 },
      { name: "Card", id: 7262 },
      { name: "Slot", id: 7275 },
      { name: "Crash", id: 7222 }
    ];

    const container = document.getElementById("gamesContainer");

    function createGameBoxes() {
      container.innerHTML = "";
      games.forEach(game => {
        const box = document.createElement("div");
        box.className = "game-box";
        box.id = "game-" + game.id;

        box.innerHTML = `
          <div class="game-title">${game.name}</div>
          <div class="result" id="result-${game.id}">Loading...</div>
          <div class="time" id="time-${game.id}"></div>
          <div class="error" id="error-${game.id}"></div>
        `;
        container.appendChild(box);
      });
    }

    async function fetchResult(game) {
      const resultEl = document.getElementById(`result-${game.id}`);
      const timeEl = document.getElementById(`time-${game.id}`);
      const errorEl = document.getElementById(`error-${game.id}`);

      resultEl.textContent = "Checking...";
      timeEl.textContent = "";
      errorEl.textContent = "";

      try {
        const response = await fetch(`https://api.basinc.live/game/result?id=${game.id}`, {cache: "no-store"});
        if (!response.ok) throw new Error("Failed to fetch from server");

        const data = await response.json();

        if (!data.result || !data.timestamp) throw new Error("Invalid data received");

        resultEl.textContent = "Result: " + data.result.toUpperCase();
        timeEl.textContent = "Time: " + new Date(data.timestamp).toLocaleString("en-US", {hour12: false});
      } catch (err) {
        resultEl.textContent = "Error fetching result";
        timeEl.textContent = "";
        errorEl.textContent = err.message;
      }
    }

    function fetchAllResults() {
      games.forEach(game => fetchResult(game));
    }

    createGameBoxes();
    fetchAllResults();
  </script>

</body>
</html

