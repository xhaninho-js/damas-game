<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Damas Completo</title>

  <style>
    * { box-sizing: border-box; user-select: none; }
    html, body {
      margin: 0; padding: 0; height: 100%; overflow: hidden;
    }
    body {
      background: #1e1e1e;
      color: white;
      font-family: Arial;
      display: flex;
      gap: 25px;
      justify-content: center;
      align-items: center;
    }
    .board {
      display: grid;
      grid-template-columns: repeat(8, 60px);
      grid-template-rows: repeat(8, 60px);
      border: 4px solid #555;
    }
    .cell {
      width: 60px;
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .dark { background: #444; }
    .light { background: #ccc; }

    .piece {
      width: 45px;
      height: 45px;
      border-radius: 50%;
      cursor: pointer;
    }
    .red { background: crimson; }
    .black { background: black; }

    .dama { border: 4px solid gold; }
    .selected { outline: 4px solid yellow; }

    .info {
      width: 260px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .box {
      background: #2b2b2b;
      padding: 10px;
      border-radius: 8px;
    }
  </style>
</head>

<body>

<div class="info">
  <div class="box">Turno: <span id="turn">Vermelho</span></div>
  <div class="box">⏱ <span id="timer">15</span>s</div>

  <div class="box">
    <b>Peças comidas</b><br>
    🔴 <span id="redCaptures">0</span><br>
    ⚫ <span id="blackCaptures">0</span>
  </div>

  <div class="box">
    <b>Vitórias</b><br>
    🔴 <span id="redWins">0</span><br>
    ⚫ <span id="blackWins">0</span>
  </div>

  <div class="box">
    <b>Ranking</b>
    <ol id="ranking"></ol>
  </div>
</div>

<div class="board" id="board"></div>

<script>
const board = document.getElementById("board");
const turnEl = document.getElementById("turn");
const timerEl = document.getElementById("timer");
const redCapturesEl = document.getElementById("redCaptures");
const blackCapturesEl = document.getElementById("blackCaptures");
const redWinsEl = document.getElementById("redWins");
const blackWinsEl = document.getElementById("blackWins");
const rankingEl = document.getElementById("ranking");

let cells = [];
let selected = null;
let turn = "red";
let timer = 15;
let interval;

let redCaptures = 0;
let blackCaptures = 0;

let stats = JSON.parse(localStorage.getItem("damasStats")) || {
  redWins: 0,
  blackWins: 0
};

function saveStats() {
  localStorage.setItem("damasStats", JSON.stringify(stats));
}

function updateRanking() {
  rankingEl.innerHTML = "";
  const ranking = [
    { name: "Vermelho", wins: stats.redWins },
    { name: "Preto", wins: stats.blackWins }
  ].sort((a, b
