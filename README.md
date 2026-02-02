<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Mahjong Cascade – Demo UI</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b0b0b;font-family:Arial,Helvetica,sans-serif;display:flex;justify-content:center;align-items:center;min-height:100vh;color:#fff}
.game{width:100%;max-width:390px;background:#7b2d1d;border-radius:18px;overflow:hidden;box-shadow:0 0 25px rgba(0,0,0,.8)}
.top{background:linear-gradient(#a54a2a,#6f2416);padding:10px;text-align:center;font-weight:bold;letter-spacing:1px}
.multiplier{display:flex;justify-content:space-around;background:#8d3a24;padding:8px 0}
.multiplier span{background:#5a1d11;padding:4px 10px;border-radius:8px;opacity:.5}
.multiplier .active{background:#ffd54f;color:#000;opacity:1;font-weight:bold;box-shadow:0 0 10px #ffd54f}
.board{background:#2e7d32;padding:8px;display:grid;grid-template-columns:repeat(5,1fr);gap:6px;position:relative}
.tile{background:#f5f5f5;border-radius:6px;aspect-ratio:1/1;display:flex;align-items:center;justify-content:center;font-size:20px;font-weight:bold;color:#222;box-shadow:inset 0 0 0 2px #ddd;transition:transform .25s,opacity .25s}
.tile.win{animation:glow 1s infinite alternate}
@keyframes glow{from{box-shadow:0 0 6px #ffeb3b}to{box-shadow:0 0 16px 6px #ffeb3b}}
.tile.fall{transform:translateY(-20px)}
.red{color:#c62828}.green{color:#2e7d32}.blue{color:#1565c0}
.bottom{background:#5a1d11;padding:10px;text-align:center}
.win-box{background:#3e140c;border-radius:10px;padding:8px;margin-bottom:8px}
.controls{display:flex;justify-content:space-between;align-items:center;gap:6px;margin-bottom:6px}
.bet{display:flex;gap:6px}
.bet button,.auto{background:#3e140c;border:0;color:#fff;padding:6px 10px;border-radius:8px;cursor:pointer}
.bet button.active{background:#ffd54f;color:#000;font-weight:bold}
.spin{width:64px;height:64px;border-radius:50%;background:radial-gradient(circle,#66bb6a,#2e7d32);display:flex;align-items:center;justify-content:center;font-size:18px;font-weight:bold;cursor:pointer;user-select:none;box-shadow:0 0 15px rgba(0,0,0,.6)}
.spin.spinning{animation:spinBtn .8s linear infinite}
@keyframes spinBtn{from{transform:rotate(0)}to{transform:rotate(360deg)}}
.note{font-size:11px;opacity:.6;margin-top:6px}
@media(max-width:360px){.tile{font-size:16px}}
</style>
</head>
<body>
<div class="game">
  <div class="top">1024 CARA</div>
  <div class="multiplier"><span>x1</span><span class="active">x2</span><span>x3</span><span>x5</span></div>
  <div class="board" id="board"></div>
  <div class="bottom">
    <div class="win-box">KEMENANGAN TOTAL : <span id="win">0.00</span></div>
    <div class="controls">
      <div class="bet">
        <button data-bet="0.20" class="active">0.20</button>
        <button data-bet="0.40">0.40</button>
        <button data-bet="1.00">1.00</button>
      </div>
      <div class="spin" id="spinBtn">SPIN</div>
      <button class="auto" id="autoBtn">AUTO</button>
    </div>
    <div class="note">Demo UI • pola menang + cascade (tanpa uang asli)</div>
  </div>
</div>
<script>
const rows=4, cols=5;
const symbols=[
  '<span class="red">八萬</span>',
  '<span class="green">發</span>',
  '<span class="blue">●</span>',
  '<span class="green">丨</span>'
];
let grid=[], totalWin=0, bet=0.20, auto=false, spinning=false;
const board=document.getElementById('board');
const spinBtn=document.getElementById('spinBtn');
const autoBtn=document.getElementById('autoBtn');
const winText=document.getElementById('win');function randSym(){return symbols[Math.floor(Math.random()symbols.length)]} function init(){grid=[];board.innerHTML='';for(let r=0;r<rows;r++){grid[r]=[];for(let c=0;c<cols;c++){grid[r][c]=randSym();const d=document.createElement('div');d.className='tile';d.innerHTML=grid[r][c];board.appendChild(d);}}} function idx(r,c){return rcols+c} function tiles(){return [...document.querySelectorAll('.tile')]}

function findWins(){let wins=[]; // horizontal 3+ for(let r=0;r<rows;r++){ for(let c=0;c<cols-2;c++){ const a=grid[r][c],b=grid[r][c+1],d=grid[r][c+2]; if(a===b&&b===d) wins.push([r,c],[r,c+1],[r,c+2]); } } // vertical 3+ for(let c=0;c<cols;c++){ for(let r=0;r<rows-2;r++){ const a=grid[r][c],b=grid[r+1][c],d=grid[r+2][c]; if(a===b&&b===d) wins.push([r,c],[r+1,c],[r+2,c]); } } return wins; }

function applyWins(wins){if(!wins.length) return false; const set=new Set(wins.map(p=>p.join(','))); set.forEach(k=>{ const [r,c]=k.split(',').map(Number); tiles()[idx(r,c)].classList.add('win'); grid[r][c]=null; }); totalWin+=bet*0.5; winText.textContent=totalWin.toFixed(2); return true; }

function cascade(){for(let c=0;c<cols;c++){ let stack=[]; for(let r=rows-1;r>=0;r--) if(grid[r][c]) stack.push(grid[r][c]); for(let r=rows-1;r>=0;r--){grid[r][c]=stack.shift()||randSym();} } // redraw tiles().forEach((t,i)=>{t.className='tile fall';t.innerHTML=grid[Math.floor(i/cols)][i%cols];setTimeout(()=>t.classList.remove('fall'),50)}); }

async function resolve(){let loop=0; while(loop<6){const wins=findWins();if(!applyWins(wins)) break; await new Promise(r=>setTimeout(r,500)); cascade(); await new Promise(r=>setTimeout(r,400)); loop++;} }

async function spin(){if(spinning) return; spinning=true; spinBtn.classList.add('spinning'); tiles().forEach(t=>t.classList.remove('win')); // shuffle for(let i=0;i<8;i++){grid=grid.map(row=>row.map(()=>randSym())); tiles().forEach((t,j)=>t.innerHTML=grid[Math.floor(j/cols)][j%cols]); await new Promise(r=>setTimeout(r,80));} await resolve(); spinBtn.classList.remove('spinning'); spinning=false; if(auto) spin();}

spinBtn.onclick=spin; autoBtn.onclick=()=>{auto=!auto; autoBtn.textContent=auto?'AUTO ON':'AUTO'; if(auto&&!spinning) spin();}; document.querySelectorAll('.bet button').forEach(b=>b.onclick=()=>{document.querySelectorAll('.bet button').forEach(x=>x.classList.remove('active'));b.classList.add('active');bet=parseFloat(b.dataset.bet)}); init(); </script>

</body>
</html>
