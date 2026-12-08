# For-my-roshogulla
Budhu

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For Chinu 🩷</title>
<style>
body {
  margin:0;
  background:linear-gradient(135deg,#ffe1ec,#fff8f5);
  color:#684454;
  font-family:Georgia,serif;
  text-align:center;
}
.book {
  max-width:550px;
  margin:20px auto;
  padding:22px;
  background:#fffdfd;
  border:2px solid #f2bfd0;
  border-radius:25px;
  min-height:75vh;
}
.page {display:none}
.page.active {display:block}
h1,h2 {color:#a64c73}
h1 {font-size:38px}
p {font-size:17px;line-height:1.7}
.doodle {font-size:30px;margin:18px}
button {
  border:0;
  border-radius:30px;
  padding:12px 18px;
  margin:5px;
  background:#d96d94;
  color:white;
  font-size:15px;
}
.secondary {background:#f5dce6;color:#984b6c}
img {
  width:100%;
  border-radius:18px;
}
.grid {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:6px;
  max-width:260px;
  margin:20px auto;
}
.cell {
  aspect-ratio:1;
  font-size:28px;
  background:#fff0f5;
  color:#a64c73;
}
#arena {
  height:180px;
  background:#fff0f5;
  position:relative;
  border-radius:15px;
}
#kiss {
  position:absolute;
  background:transparent;
  font-size:30px;
  padding:0;
}
</style>
</head>

<body>
<div class="book">

<section class="page active">
<div class="doodle">♡ ✿ ☁ ♡</div>
<h1>For my Chinu 🩷</h1>
<p>Two little bears, one big love.</p>

<img src="https://images.unsplash.com/photo-1559454403-b8fb88521f11?w=700"
alt="Cute teddy bears">

<p>Wish we could cuddle instead of saying goodnight through a screen. 🧸</p>
<div class="doodle">૮₍ ˶ᵔ ᵕ ᵔ˶ ₎ა</div>
</section>

<section class="page">
<div class="doodle">🧸 ♡ 🐰</div>
<h2>I miss you, silly!</h2>
<p>
I miss your voice, your hugs and your silly little face.
Every tiny thing reminds me of you.
If I could teleport, I'd be beside you already. 🥺
</p>
<p>
Until then, imagine me giving you the biggest teddy hug.
</p>
<div class="doodle">ʕっ•ᴥ•ʔっ ♡</div>
<p>I love you more than all these little hearts. 🩷</p>
</section>

<section class="page">
<h2>Teddy Tic-Tac-Toe 🎀</h2>
<p>You are 🧸 and I'm 🐰</p>
<div class="grid" id="board"></div>
<p id="result">Your turn, Chinu!</p>
<button class="secondary" onclick="resetGame()">Play again</button>
</section>

<section class="page">
<h2>Catch my kisses! 💋</h2>
<p id="score">Kisses caught: 0 / 5</p>
<div id="arena">
<button id="kiss" onclick="catchKiss()">💋</button>
</div>
<p id="message">Catch five kisses to unlock your surprise!</p>
<button onclick="startGame()">Start game</button>
</section>

<section class="page">
<div class="doodle">♡ 🧸 🐰 ♡</div>
<h2>Your love coupon 🎟️</h2>
<p>
Redeem for one extra-long hug,
unlimited kisses and a girl
who misses you a ridiculous amount.
</p>
<div class="doodle">💋 💗 💋</div>
<h2>I love you, Chinu!</h2>
<p>See you in our next call and in my dreams. ✨</p>
</section>

<button class="secondary" onclick="move(-1)">← Back</button>
<button onclick="move(1)">Next ♡</button>
<p id="pageNo">1 / 5</p>
</div>

<script>
let current=0;
let pages=document.querySelectorAll(".page");

function move(n){
 current=(current+n+5)%5;
 pages.forEach((p,i)=>
 p.classList.toggle("active",i===current));
 document.getElementById("pageNo").innerText=
 (current+1)+" / 5";
}

// TIC TAC TOE
let cells=Array(9).fill("");
let turn="🧸";
let finished=false;

function render(){
 let board=document.getElementById("board");
 board.innerHTML="";
 cells.forEach((v,i)=>{
 let b=document.createElement("button");
 b.className="cell";
 b.innerText=v;
 b.onclick=()=>play(i);
 board.appendChild(b);
 });
}

function play(i){
 if(cells[i]||finished)return;
 cells[i]=turn;

 let wins=[
 [0,1,2],[3,4,5],[6,7,8],
 [0,3,6],[1,4,7],[2,5,8],
 [0,4,8],[2,4,6]
 ];

 let won=wins.some(line=>
 line.every(x=>cells[x]===turn));

 if(won){
 document.getElementById("result").innerText=
 turn+" wins! 10 kisses! 💋";
 finished=true;
 }else if(cells.every(Boolean)){
 document.getElementById("result").innerText=
 "A tie! We both get cuddles 🩷";
 finished=true;
 }else{
 turn=turn==="🧸"?"🐰":"🧸";
 document.getElementById("result").innerText=
 "Your turn: "+turn;
 }
 render();
}

function resetGame(){
 cells=Array(9).fill("");
 turn="🧸";
 finished=false;
 document.getElementById("result").innerText=
 "Your turn, Chinu!";
 render();
}
render();

// CATCH THE KISSES
let count=0;
let timer;
let kiss=document.getElementById("kiss");
let arena=document.getElementById("arena");

function placeKiss(){
 kiss.style.left=Math.random()*(arena.clientWidth-40)+"px";
 kiss.style.top=Math.random()*(arena.clientHeight-40)+"px";
}

function startGame(){
 count=0;
 document.getElementById("score").innerText=
 "Kisses caught: 0 / 5";
 document.getElementById("message").innerText=
 "Catch them, my love!";
 kiss.style.display="block";
 placeKiss();
 clearInterval(timer);
 timer=setInterval(placeKiss,900);
}

function catchKiss(){
 count++;
 document.getElementById("score").innerText=
 "Kisses caught: "+count+" / 5";

 if(count>=5){
 clearInterval(timer);
 kiss.style.display="none";
 document.getElementById("message").innerText=
 "You won 1000 hugs and unlimited kisses! 🩷";
 }else{
 placeKiss();
 }
}
placeKiss();
</script>
</body>
</html>
