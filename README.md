<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Bé Vẽ Tranh & Học Vui PRO</title>
<style>
body{
 margin:0;
 font-family:Comic Sans MS,Arial;
 background:linear-gradient(#ffe6f2,#fff);
 text-align:center;
}
h1{color:#ff3399}
#toolbar{padding:8px}
.color{
 width:32px;height:32px;border-radius:50%;
 display:inline-block;margin:4px;
 border:2px solid #fff;cursor:pointer;
}
button,input{
 margin:4px;padding:6px 10px;
 border:none;border-radius:12px;
 background:#ff80bf;color:#fff;
 font-size:14px;
}
canvas{
 background:#fff;
 border:6px solid #ffb3d9;
 border-radius:20px;
 touch-action:none;
}
#task,#score{
 font-size:18px;
 color:#ff3399;
 margin:6px;
}
</style>
</head>

<body>

<h1>👸 Bé Vẽ Tranh & Học Vui PRO</h1>

<div id="task">🎯 Nhiệm vụ: Vẽ một bông hoa</div>
<div id="score">⭐ Sao: 0</div>

<div id="toolbar">
 <div class="color" style="background:black" onclick="setColor('black')"></div>
 <div class="color" style="background:red" onclick="setColor('red')"></div>
 <div class="color" style="background:orange" onclick="setColor('orange')"></div>
 <div class="color" style="background:yellow" onclick="setColor('yellow')"></div>
 <div class="color" style="background:green" onclick="setColor('green')"></div>
 <div class="color" style="background:blue" onclick="setColor('blue')"></div>
 <div class="color" style="background:purple" onclick="setColor('purple')"></div>
 <div class="color" style="background:pink" onclick="setColor('pink')"></div>
</div>

<button onclick="eraser()">🧽 Tẩy</button>
<button onclick="clearCanvas()">🗑️ Xoá</button>
<button onclick="saveImage()">💾 Lưu</button>

<br>
<label>🖌️ Độ dày bút</label>
<input type="range" min="2" max="15" value="6" id="size">

<br>

<button onclick="stamp('⭐')">⭐</button>
<button onclick="stamp('❤️')">❤️</button>
<button onclick="stamp('🌸')">🌸</button>
<button onclick="stamp('🐱')">🐱</button>
<button onclick="stamp('🦄')">🦄</button>

<br><br>

<canvas id="canvas" width="360" height="420"></canvas>

<br>

<button onclick="newTask()">🎯 Nhiệm vụ mới</button>
<button onclick="learn()">📚 Câu hỏi học tập</button>

<script>
const canvas=document.getElementById("canvas");
const ctx=canvas.getContext("2d");
let drawing=false,color="black",stars=0;
let size=document.getElementById("size");

const tasks=[
 "Vẽ một bông hoa",
 "Vẽ ngôi nhà mơ ước",
 "Vẽ con vật em thích",
 "Vẽ gia đình em",
 "Vẽ công chúa hoặc siêu anh hùng"
];

canvas.addEventListener("mousedown",start);
canvas.addEventListener("mouseup",stop);
canvas.addEventListener("mousemove",draw);
canvas.addEventListener("touchstart",start);
canvas.addEventListener("touchend",stop);
canvas.addEventListener("touchmove",draw);

function start(e){
 drawing=true;
 ctx.beginPath();
 ctx.moveTo(x(e),y(e));
}
function stop(){drawing=false;}
function draw(e){
 if(!drawing)return;
 ctx.strokeStyle=color;
 ctx.lineWidth=size.value;
 ctx.lineCap="round";
 ctx.lineTo(x(e),y(e));
 ctx.stroke();
}
function x(e){
 return (e.touches?e.touches[0].clientX:e.clientX)-canvas.getBoundingClientRect().left;
}
function y(e){
 return (e.touches?e.touches[0].clientY:e.clientY)-canvas.getBoundingClientRect().top;
}

function setColor(c){color=c;}
function eraser(){color="white";}
function clearCanvas(){ctx.clearRect(0,0,canvas.width,canvas.height);}

function stamp(icon){
 canvas.onclick=function(e){
  ctx.font="40px Arial";
  ctx.fillText(icon,x(e)-20,y(e)+20);
  canvas.onclick=null;
  addStar();
 }
}

function saveImage(){
 const a=document.createElement("a");
 a.download="be-ve-tranh.png";
 a.href=canvas.toDataURL();
 a.click();
}

function newTask(){
 document.getElementById("task").innerText=
 "🎯 Nhiệm vụ: "+tasks[Math.floor(Math.random()*tasks.length)];
 addStar();
}

function learn(){
 const q=[
  "5 + 3 = ?",
  "Chữ cái sau A là gì?",
  "10 - 4 = ?",
  "Chữ cái đầu tiên là gì?"
 ];
 alert("📚 Câu hỏi: "+q[Math.floor(Math.random()*q.length)]);
 addStar();
}

function addStar(){
 stars++;
 document.getElementById("score").innerText="⭐ Sao: "+stars;
}
</script>

</body>
</html>
