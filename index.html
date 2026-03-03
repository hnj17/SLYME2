<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>Slime Tsum Game</title>
<style>
body{
  margin:0;
  background:linear-gradient(135deg,#a8edea,#fed6e3);
  display:flex;
  flex-direction:column;
  align-items:center;
  font-family:sans-serif;
}

h1{margin:10px;}

#topbar{
  display:flex;
  gap:30px;
  font-weight:bold;
  margin-bottom:10px;
}

#game{
  display:grid;
  grid-template-columns:repeat(6,60px);
  grid-template-rows:repeat(8,60px);
  gap:8px;
}

.slime{
  width:60px;
  height:60px;
  border-radius:50%;
  cursor:pointer;
  transition:0.2s;
  box-shadow:
    inset -6px -8px 15px rgba(0,0,0,0.2),
    inset 6px 8px 15px rgba(255,255,255,0.6);
}

.slime:hover{ transform:scale(1.1); }

#ranking{
  margin-top:20px;
  background:white;
  padding:15px;
  border-radius:15px;
  width:250px;
  box-shadow:0 5px 15px rgba(0,0,0,0.15);
}
button{
  margin-top:10px;
  padding:8px 15px;
  border:none;
  border-radius:20px;
  cursor:pointer;
}
</style>
</head>
<body>

<h1>🟢 Slime Game</h1>

<div id="topbar">
  <div id="score">Score: 0</div>
  <div id="timer">Time: 60</div>
</div>

<div id="game"></div>
<button onclick="startGame()">スタート</button>

<div id="ranking">
  <h3>🏆 Ranking</h3>
  <ol id="rankList"></ol>
</div>

<script>
const rows=8, cols=6;
const colors=["#6ee7b7","#60a5fa","#f472b6","#facc15","#a78bfa"];
let board=[], score=0, time=60, timerInterval=null;
const game=document.getElementById("game");
const scoreDisplay=document.getElementById("score");
const timerDisplay=document.getElementById("timer");

function playSound(type){
  const ctx=new (window.AudioContext||window.webkitAudioContext)();
  const osc=ctx.createOscillator();
  const gain=ctx.createGain();
  osc.connect(gain);
  gain.connect(ctx.destination);

  if(type==="pop") osc.frequency.value=600;
  if(type==="end") osc.frequency.value=200;

  osc.start();
  gain.gain.exponentialRampToValueAtTime(0.0001,ctx.currentTime+0.2);
  osc.stop(ctx.currentTime+0.2);
}

function createBoard(){
  board=[]; game.innerHTML="";
  for(let r=0;r<rows;r++){
    board[r]=[];
    for(let c=0;c<cols;c++){
      const color=colors[Math.floor(Math.random()*colors.length)];
      board[r][c]=color;
      const slime=document.createElement("div");
      slime.className="slime";
      slime.style.background=`radial-gradient(circle at 30% 30%, white, ${color})`;
      slime.dataset.row=r;
      slime.dataset.col=c;
      slime.onclick=handleClick;
      game.appendChild(slime);
    }
  }
}

function handleClick(e){
  if(time<=0) return;
  const r=+e.target.dataset.row;
  const c=+e.target.dataset.col;
  const color=board[r][c];
  const connected=findConnected(r,c,color,[]);
  if(connected.length>=2){
    connected.forEach(cell=>board[cell.r][cell.c]=null);
    score+=connected.length*10;
    scoreDisplay.textContent="Score: "+score;
    playSound("pop");
    dropSlimes();
    renderBoard();
  }
}

function findConnected(r,c,color,visited){
  if(r<0||c<0||r>=rows||c>=cols) return [];
  if(board[r][c]!==color) return [];
  if(visited.some(v=>v.r===r&&v.c===c)) return [];
  visited.push({r,c});
  findConnected(r+1,c,color,visited);
  findConnected(r-1,c,color,visited);
  findConnected(r,c+1,color,visited);
  findConnected(r,c-1,color,visited);
  return visited;
}

function dropSlimes(){
  for(let c=0;c<cols;c++){
    let stack=[];
    for(let r=rows-1;r>=0;r--){
      if(board[r][c]!=null) stack.push(board[r][c]);
    }
    for(let r=rows-1;r>=0;r--){
      board[r][c]=stack.shift()||colors[Math.floor(Math.random()*colors.length)];
    }
  }
}

function renderBoard(){
  const slimes=document.querySelectorAll(".slime");
  slimes.forEach(slime=>{
    const r=slime.dataset.row;
    const c=slime.dataset.col;
    const color=board[r][c];
    slime.style.background=`radial-gradient(circle at 30% 30%, white, ${color})`;
  });
}

function startGame(){
  score=0; time=60;
  scoreDisplay.textContent="Score: 0";
  timerDisplay.textContent="Time: 60";
  createBoard();
  if(timerInterval) clearInterval(timerInterval);
  timerInterval=setInterval(()=>{
    time--;
    timerDisplay.textContent="Time: "+time;
    if(time<=0){
      clearInterval(timerInterval);
      playSound("end");
      saveRanking(score);
      alert("終了！ Score: "+score);
      updateRanking();
    }
  },1000);
}

function saveRanking(newScore){
  let ranks=JSON.parse(localStorage.getItem("slimeRanks")||"[]");
  ranks.push(newScore);
  ranks.sort((a,b)=>b-a);
  ranks=ranks.slice(0,5);
  localStorage.setItem("slimeRanks",JSON.stringify(ranks));
}

function updateRanking(){
  const rankList=document.getElementById("rankList");
  rankList.innerHTML="";
  let ranks=JSON.parse(localStorage.getItem("slimeRanks")||"[]");
  ranks.forEach(score=>{
    const li=document.createElement("li");
    li.textContent=score;
    rankList.appendChild(li);
  });
}

updateRanking();
</script>

</body>
</html>
