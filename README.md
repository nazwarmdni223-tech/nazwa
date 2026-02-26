<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>War Shooter Game</title>
<style>
body{
  margin:0;
  overflow:hidden;
  background:linear-gradient(#1e3c72,#2a5298);
  font-family:sans-serif;
}
canvas{
  display:block;
}
.controls{
  position:fixed;
  bottom:20px;
  width:100%;
  display:flex;
  justify-content:space-between;
  padding:0 40px;
}
.left, .right{
  display:flex;
  gap:15px;
}
button{
  width:60px;
  height:60px;
  border-radius:50%;
  border:none;
  font-size:12px;
  font-weight:bold;
  background:rgba(255,255,255,0.2);
  color:white;
  backdrop-filter:blur(5px);
  cursor:pointer;
  transition:0.2s;
}
button:active{
  transform:scale(0.9);
  background:orange;
}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div class="controls">
  <div class="left">
    <button id="left">◀</button>
    <button id="right">▶</button>
  </div>
  <div class="right">
    <button id="jump">J</button>
    <button id="crouch">C</button>
    <button id="prone">P</button>
    <button id="shoot">🔫</button>
  </div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let gravity = 0.6;

let player = {
  x:100,
  y:canvas.height-150,
  w:40,
  h:80,
  color:"lime",
  dy:0,
  grounded:true,
  stance:"stand"
};

let bullets = [];
let enemies = [];
let explosions = [];

function spawnEnemy(){
  enemies.push({
    x:canvas.width,
    y:canvas.height-120,
    w:40,
    h:60,
    speed:2+Math.random()*2,
    health:1
  });
}
setInterval(spawnEnemy,1000);

function shoot(){
  bullets.push({
    x:player.x+player.w,
    y:player.y+player.h/2,
    w:10,
    h:5,
    speed:8
  });
}

function update(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // Ground
  ctx.fillStyle="#222";
  ctx.fillRect(0,canvas.height-60,canvas.width,60);

  // Player gravity
  player.y += player.dy;
  player.dy += gravity;
  if(player.y + player.h >= canvas.height-60){
    player.y = canvas.height-60-player.h;
    player.dy = 0;
    player.grounded=true;
  }

  // Player draw
  ctx.fillStyle=player.color;
  ctx.fillRect(player.x,player.y,player.w,player.h);

  // Bullets
  bullets.forEach((b,i)=>{
    b.x += b.speed;
    ctx.fillStyle="yellow";
    ctx.fillRect(b.x,b.y,b.w,b.h);
    if(b.x>canvas.width) bullets.splice(i,1);
  });

  // Enemies
  enemies.forEach((e,ei)=>{
    e.x -= e.speed;
    ctx.fillStyle="red";
    ctx.fillRect(e.x,e.y,e.w,e.h);

    bullets.forEach((b,bi)=>{
      if(b.x < e.x+e.w &&
         b.x+b.w > e.x &&
         b.y < e.y+e.h &&
         b.y+b.h > e.y){
        explosions.push({x:e.x,y:e.y,size:10});
        enemies.splice(ei,1);
        bullets.splice(bi,1);
      }
    });
  });

  // Explosions
  explosions.forEach((ex,i)=>{
    ctx.fillStyle="orange";
    ctx.beginPath();
    ctx.arc(ex.x,ex.y,ex.size,0,Math.PI*2);
    ctx.fill();
    ex.size+=2;
    if(ex.size>30) explosions.splice(i,1);
  });

  requestAnimationFrame(update);
}
update();


// Controls
document.getElementById("left").onclick=()=>player.x-=20;
document.getElementById("right").onclick=()=>player.x+=20;

document.getElementById("jump").onclick=()=>{
  if(player.grounded){
    player.dy=-12;
    player.grounded=false;
  }
};

document.getElementById("crouch").onclick=()=>{
  player.h=50;
  player.stance="crouch";
};

document.getElementById("prone").onclick=()=>{
  player.h=30;
  player.stance="prone";
};

document.getElementById("shoot").onclick=shoot;

window.addEventListener("keydown",(e)=>{
  if(e.key===" ") shoot();
});
</script>
</body>
</html>
