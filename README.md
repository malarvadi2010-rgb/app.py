# app.py
#simple game
# app.py
# Simple Rock Paper Scissors Game

from flask import Flask, jsonify, request
import random

app = Flask(__name__)

MOVES = ["rock", "paper", "scissors"]

BEATS = {
    "rock": "scissors",
    "paper": "rock",
    "scissors": "paper"
}

PAGE = """
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Rock Paper Scissors</title>

  <style>
    body {
      font-family: sans-serif;
      text-align: center;
      margin-top: 60px;
    }

    button {
      font-size: 1.2rem;
      padding: 12px 20px;
      margin: 6px;
      cursor: pointer;
    }

    #result {
      font-size: 1.4rem;
      margin: 24px;
      min-height: 2em;
    }
  </style>
</head>

<body>
  <h1>Rock Paper Scissors</h1>

  <div>
    <button onclick="play('rock')">🪨 Rock</button>
    <button onclick="play('paper')">📄 Paper</button>
    <button onclick="play('scissors')">✂️ Scissors</button>
  </div>

  <p id="result">Pick your move!</p>

  <p>
    Wins: <span id="w">0</span> |
    Losses: <span id="l">0</span> |
    Draws: <span id="d">0</span>
  </p>

  <script>
    const score = {
      win: 0,
      lose: 0,
      draw: 0
    };

    async function play(move) {
      const res = await fetch('/api/play', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ move })
      });

      const data = await res.json();

      if (!res.ok) {
        document.getElementById('result').textContent =
          data.error || "Something went wrong";
        return;
      }

      score[data.outcome]++;

      document.getElementById('result').textContent =
        `You: ${data.player} | Computer: ${data.computer} → You ${data.outcome}!`;

      document.getElementById('w').textContent = score.win;
      document.getElementById('l').textContent = score.lose;
      document.getElementById('d').textContent = score.draw;
    }
  </script>
</body>
</html>
"""


@app.route("/")
def home():
    return PAGE


@app.route("/api/play", methods=["POST"])
def play():
    data = request.get_json(silent=True) or {}
    player = data.get("move")

    if player not in MOVES:
        return jsonify(error="Invalid move"), 400

    computer = random.choice(MOVES)

    if player == computer:
        outcome = "draw"
    elif BEATS[player] == computer:
        outcome = "win"
    else:
        outcome = "lose"

    return jsonify(
        player=player,
        computer=computer,
        outcome=outcome
    )


if __name__ == "__main__":
    app.run(debug=True)
