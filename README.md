My Neon Dash Game
[index.html.html](https://github.com/user-attachments/files/37057381/index.html.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#070916">
<meta name="description" content="Neon Dash — لعبة أركيد سريعة لتفادي العقبات وجمع الطاقة.">
<title>Neon Dash — نيون داش</title>
<style>
:root{color-scheme:dark;--cyan:#43f5ff;--pink:#ff3cac;--purple:#9b5cff;--bg:#070916}
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:var(--bg);font-family:system-ui,-apple-system,"Segoe UI",Tahoma,sans-serif;color:#f4f7ff}
body{touch-action:none;user-select:none}
#game{position:fixed;inset:0;width:100%;height:100%;display:block}
.vignette{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at center,transparent 35%,rgba(2,4,15,.65) 100%)}
.hud{position:fixed;top:max(16px,env(safe-area-inset-top));left:0;right:0;display:flex;justify-content:space-between;align-items:flex-start;padding:0 clamp(14px,4vw,42px);pointer-events:none;z-index:2}
.brand{font-weight:900;letter-spacing:2px;font-size:clamp(15px,2vw,21px);text-shadow:0 0 16px #43f5ff88;direction:ltr}
.brand span{color:var(--cyan)}
.stats{display:flex;gap:10px;direction:ltr}
.stat{min-width:82px;padding:8px 13px;border:1px solid #8cefff35;background:#081329a8;backdrop-filter:blur(12px);border-radius:12px;text-align:center;box-shadow:0 0 20px #00d9ff0d}
.stat small{display:block;color:#9caac8;font-size:10px;letter-spacing:1.5px;font-weight:700}
.stat strong{font-size:clamp(16px,2.5vw,22px);font-variant-numeric:tabular-nums}
#score{color:var(--cyan)}#best{color:#ffd36a}
#sound{position:fixed;z-index:4;top:max(80px,calc(env(safe-area-inset-top) + 64px));right:clamp(14px,4vw,42px);border:1px solid #8cefff44;background:#081329bb;color:#dffcff;border-radius:50%;width:42px;height:42px;font-size:17px;cursor:pointer;backdrop-filter:blur(10px)}
.overlay{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;padding:22px;z-index:3;background:linear-gradient(180deg,#05081745,#0508179c);transition:opacity .25s,visibility .25s}
.overlay.hidden{opacity:0;visibility:hidden;pointer-events:none}
.panel{width:min(440px,100%);padding:clamp(25px,6vw,42px);border:1px solid #8cefff42;border-radius:25px;background:linear-gradient(145deg,#101b35eF,#090e21f2);box-shadow:0 0 70px #00d9ff18,inset 0 0 35px #7a3cff0b;text-align:center;backdrop-filter:blur(18px)}
.kicker{color:var(--cyan);font-size:11px;letter-spacing:4px;font-weight:900;direction:ltr}
h1{margin:10px 0 5px;font-size:clamp(39px,9vw,64px);line-height:1;letter-spacing:-2px;direction:ltr;text-shadow:0 0 22px #43f5ff66}
h1 em{font-style:normal;color:var(--cyan)}
.panel p{color:#aab6d1;line-height:1.8;font-size:14px;margin:16px 0 23px}
.primary{width:100%;border:0;border-radius:13px;padding:15px 20px;background:linear-gradient(100deg,#28ddeb,#8c67ff);color:#050b1c;font-weight:950;font-size:16px;cursor:pointer;box-shadow:0 8px 28px #29ddec35;transition:transform .15s,filter .15s}
.primary:active{transform:scale(.98);filter:brightness(1.1)}
.hint{margin-top:17px!important;font-size:11px!important;color:#7182a7!important}
.result{font-size:38px;font-weight:900;color:var(--cyan);font-variant-numeric:tabular-nums}
.result-label{font-size:10px;letter-spacing:3px;color:#94a5c8}
#levelToast{position:fixed;z-index:2;top:30%;left:50%;transform:translate(-50%,-50%);font-weight:900;letter-spacing:4px;color:#ffe28b;text-shadow:0 0 22px #ffb52b;opacity:0;pointer-events:none;direction:ltr}
#levelToast.show{animation:toast 1.1s ease}
@keyframes toast{0%{opacity:0;transform:translate(-50%,-25%)}20%,70%{opacity:1;transform:translate(-50%,0)}100%{opacity:0;transform:translate(-50%,-15%)}}
.mobile-help{position:fixed;bottom:max(15px,env(safe-area-inset-bottom));left:0;right:0;text-align:center;color:#8290ad;font-size:10px;letter-spacing:1px;pointer-events:none;z-index:1;direction:ltr}
@media(min-width:800px){.mobile-help{bottom:22px}}
</style>
</head>
<body>
<canvas id="game" aria-label="Neon Dash game area"></canvas>
<div class="vignette"></div>
<header class="hud">
  <div class="brand">NEON <span>DASH</span></div>
  <div class="stats">
    <div class="stat"><small>SCORE</small><strong id="score">0</strong></div>
    <div class="stat"><small>BEST</small><strong id="best">0</strong></div>
  </div>
</header>
<button id="sound" aria-label="Toggle sound" title="الصوت">♫</button>
<div id="levelToast">LEVEL UP</div>
<div class="mobile-help">MOVE: ← → / A D / MOUSE / TOUCH</div>
<section class="overlay" id="startScreen">
  <div class="panel">
    <div class="kicker">ARCADE • SURVIVAL • NEON</div>
    <h1>NEON <em>DASH</em></h1>
    <p>انطلق في مسار النيون، تفادَ الحواجز واجمع شحنات الطاقة. كلما ارتفعت نتيجتك زادت سرعة التحدي!</p>
    <button class="primary" id="startBtn">ابدأ اللعب</button>
    <p class="hint">الأسهم أو A / D للتحرك — اسحب بإصبعك على الهاتف</p>
  </div>
</section>
<section class="overlay hidden" id="overScreen">
  <div class="panel">
    <div class="kicker">RUN COMPLETE</div>
    <h1>GAME <em>OVER</em></h1>
    <div class="result-label">YOUR SCORE</div>
    <div class="result" id="finalScore">0</div>
    <p id="recordMessage">حاول مرة أخرى وحطّم رقمك القياسي.</p>
    <button class="primary" id="restartBtn">إعادة اللعب</button>
    <p class="hint">اضغط Enter للبدء من جديد</p>
  </div>
</section>
<script>
(() => {
'use strict';
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d', { alpha:false });
const scoreEl = document.getElementById('score');
const bestEl = document.getElementById('best');
const finalScoreEl = document.getElementById('finalScore');
const startScreen = document.getElementById('startScreen');
const overScreen = document.getElementById('overScreen');
const levelToast = document.getElementById('levelToast');
const soundButton = document.getElementById('sound');

const TAU = Math.PI * 2;
const clamp = (v,a,b) => Math.max(a,Math.min(b,v));
const rand = (a,b) => a + Math.random()*(b-a);
let W=0,H=0,DPR=1, lastTime=0, elapsed=0;
let state='menu', score=0, best=0, level=1, speed=280, spawnTimer=0, shake=0, muted=false;
let player, obstacles=[], orbs=[], particles=[], stars=[];
let audioCtx=null;
let pointerActive=false;
let lastLevel=1;

try { best = Number(localStorage.getItem('neonDashBest')) || 0; } catch(e) { best=0; }
bestEl.textContent=best.toLocaleString('en-US');

function resize(){
  const oldW=W, oldH=H;
  W=window.innerWidth; H=window.innerHeight;
  DPR=Math.min(window.devicePixelRatio||1,2);
  canvas.width=Math.round(W*DPR); canvas.height=Math.round(H*DPR);
  canvas.style.width=W+'px'; canvas.style.height=H+'px';
  ctx.setTransform(DPR,0,0,DPR,0,0);
  if(player){
    const oldX=player.x;
    player.x=clamp(oldW?oldX/oldW*W:W/2, laneLeft()+player.w/2, laneRight()-player.w/2);
    player.y=H*.79;
  }
  createStars();
}
function laneLeft(){return W*.12}
function laneRight(){return W*.88}
function createStars(){
  stars=Array.from({length:Math.max(35,Math.floor(W*H/13000))},()=>({x:Math.random()*W,y:Math.random()*H,z:rand(.25,1),r:rand(.5,1.8)}));
}
function initPlayer(){
  player={x:W/2,y:H*.79,w:Math.max(23,Math.min(31,W*.055)),h:Math.max(29,Math.min(39,W*.068)),targetX:W/2,tilt:0};
}
function resetGame(){
  score=0;level=1;lastLevel=1;speed=280;spawnTimer=.65;elapsed=0;shake=0;
  obstacles=[];orbs=[];particles=[];
  initPlayer();scoreEl.textContent='0';
  state='playing';startScreen.classList.add('hidden');overScreen.classList.add('hidden');
  lastTime=performance.now();
}
function audio(type){
  if(muted)return;
  try{
    audioCtx ||= new (window.AudioContext||window.webkitAudioContext)();
    if(audioCtx.state==='suspended')audioCtx.resume();
    const now=audioCtx.currentTime;
    const osc=audioCtx.createOscillator(), gain=audioCtx.createGain();
    osc.connect(gain);gain.connect(audioCtx.destination);
    const presets={
      collect:{f:680,end:1120,d:.13,w:'sine',v:.09},
      level:{f:440,end:1050,d:.3,w:'triangle',v:.08},
      hit:{f:180,end:42,d:.42,w:'sawtooth',v:.12}
    };
    const p=presets[type];osc.type=p.w;
    osc.frequency.setValueAtTime(p.f,now);
    osc.frequency.exponentialRampToValueAtTime(p.end,now+p.d);
    gain.gain.setValueAtTime(p.v,now);
    gain.gain.exponentialRampToValueAtTime(.001,now+p.d);
    osc.start(now);osc.stop(now+p.d+.02);
  }catch(e){}
}
function burst(x,y,color,count=14,power=170){
  for(let i=0;i<count;i++){
    const a=Math.random()*TAU, s=rand(power*.25,power);
    particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,life:rand(.25,.65),max:.65,size:rand(1.5,4),color});
  }
}
function spawnPattern(){
  const left=laneLeft(), right=laneRight(), width=right-left;
  const lanes=3, laneW=width/lanes;
  const safe=Math.floor(Math.random()*lanes);
  const y=-55;
  // A single guaranteed lane remains open in each pattern.
  for(let i=0;i<lanes;i++){
    if(i===safe)continue;
    const x=left+laneW*(i+.5);
    obstacles.push({x,y,w:laneW*.52,h:rand(28,43),kind:Math.random()<.25?'bar':'block',phase:rand(0,TAU)});
  }
  const orbLane=Math.random()<.7?safe:Math.floor(Math.random()*lanes);
  orbs.push({x:left+laneW*(orbLane+.5),y:y-rand(65,105),r:8,spin:0});
}
function hit(a,b,pad=0){
  return a.x-a.w/2+pad < b.x+b.w/2 &&
         a.x+a.w/2-pad > b.x-b.w/2 &&
         a.y-a.h/2+pad < b.y+b.h/2 &&
         a.y+a.h/2-pad > b.y-b.h/2;
}
function endGame(){
  if(state!=='playing')return;
  state='over';shake=13;audio('hit');
  burst(player.x,player.y,'#43f5ff',34,260);
  const final=Math.floor(score);
  const isRecord=final>best;
  if(isRecord){best=final;try{localStorage.setItem('neonDashBest',String(best));}catch(e){}bestEl.textContent=best.toLocaleString('en-US');}
  finalScoreEl.textContent=final.toLocaleString('en-US');
  document.getElementById('recordMessage').textContent=isRecord?'رقم قياسي جديد! أداء رائع.':'حاول مرة أخرى وحطّم رقمك القياسي.';
  setTimeout(()=>{overScreen.classList.remove('hidden');},420);
}
function update(dt){
  if(state!=='playing')return;
  elapsed+=dt;
  const newLevel=1+Math.floor(score/120);
  if(newLevel>level){level=newLevel;audio('level');levelToast.classList.remove('show');void levelToast.offsetWidth;levelToast.classList.add('show');}
  speed=280+(level-1)*28+Math.min(score*.12,170);
  const laneMin=laneLeft()+player.w/2, laneMax=laneRight()-player.w/2;
  const dx=player.targetX-player.x;
  player.x+=dx*Math.min(1,dt*13);
  player.x=clamp(player.x,laneMin,laneMax);
  player.tilt=clamp(dx*.003,-.28,.28);

  spawnTimer-=dt;
  const interval=Math.max(.66,1.22-(level-1)*.055);
  if(spawnTimer<=0){spawnPattern();spawnTimer=interval+rand(-.12,.16);}

  for(const o of obstacles)o.y+=speed*dt;
  for(const orb of orbs){orb.y+=speed*dt;orb.spin+=dt*5;}
  for(const p of particles){p.x+=p.vx*dt;p.y+=p.vy*dt;p.vx*=Math.pow(.08,dt);p.vy*=Math.pow(.08,dt);p.life-=dt;}
  particles=particles.filter(p=>p.life>0 && p.y>-80 && p.y<H+80);
  obstacles=obstacles.filter(o=>o.y-o.h/2<H+70);
  orbs=orbs.filter(o=>o.y<H+40);
  stars.forEach(s=>{s.y+=(35+s.z*100)*dt;if(s.y>H){s.y=0;s.x=Math.random()*W;}});

  const pbox={x:player.x,y:player.y,w:player.w,h:player.h};
  for(const o of obstacles){
    const obox={x:o.x,y:o.y,w:o.w,h:o.h};
    if(hit(pbox,obox,Math.min(player.w,player.h)*.16)){endGame();return;}
  }
  for(let i=orbs.length-1;i>=0;i--){
    const orb=orbs[i];
    const dx=player.x-orb.x,dy=player.y-orb.y;
    if(dx*dx+dy*dy<Math.pow(orb.r+player.w*.48,2)){
      score+=25;burst(orb.x,orb.y,'#ffe27a',12,145);orbs.splice(i,1);audio('collect');
    }
  }
  score+=dt*(8+level*1.4);
  scoreEl.textContent=Math.floor(score).toLocaleString('en-US');
  if(shake>0)shake=Math.max(0,shake-dt*34);
}
function roundedRect(x,y,w,h,r){
  ctx.beginPath();ctx.roundRect(x,y,w,h,r);
}
function drawBackground(){
  const g=ctx.createLinearGradient(0,0,0,H);g.addColorStop(0,'#090d22');g.addColorStop(.55,'#080b1b');g.addColorStop(1,'#10091f');
  ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  // Perspective grid
  const horizon=H*.28;
  ctx.save();
  ctx.strokeStyle='#26d9ef18';ctx.lineWidth=1;
  for(let i=-10;i<=10;i++){
    ctx.beginPath();ctx.moveTo(W/2+i*8,horizon);ctx.lineTo(W/2+i*W*.11,H);ctx.stroke();
  }
  const scroll=(elapsed*speed*.55)%44;
  for(let y=horizon+scroll;y<H;y+=44){
    const t=(y-horizon)/(H-horizon);
    ctx.globalAlpha=.12+t*.23;ctx.beginPath();ctx.moveTo(W*.08,y);ctx.lineTo(W*.92,y);ctx.stroke();
  }
  ctx.restore();
  for(const s of stars){ctx.globalAlpha=.25+s.z*.55;ctx.fillStyle='#a7f8ff';ctx.fillRect(s.x,s.y,s.r,s.r);}
  ctx.globalAlpha=1;
  const edge=ctx.createLinearGradient(laneLeft(),0,laneRight(),0);
  edge.addColorStop(0,'#ff3cac00');edge.addColorStop(.5,'#43f5ff25');edge.addColorStop(1,'#ff3cac00');
  ctx.fillStyle=edge;ctx.fillRect(laneLeft(),0,laneRight()-laneLeft(),H);
  ctx.strokeStyle='#43f5ff35';ctx.lineWidth=1.5;ctx.setLineDash([12,16]);ctx.lineDashOffset=-(elapsed*speed*.035)%28;
  ctx.beginPath();ctx.moveTo(laneLeft(),0);ctx.lineTo(laneLeft(),H);ctx.moveTo(laneRight(),0);ctx.lineTo(laneRight(),H);ctx.stroke();ctx.setLineDash([]);
}
function drawPlayer(){
  if(!player)return;
  ctx.save();ctx.translate(player.x,player.y);ctx.rotate(player.tilt);
  ctx.shadowBlur=24;ctx.shadowColor='#43f5ff';
  const w=player.w,h=player.h;
  const grad=ctx.createLinearGradient(-w/2,-h/2,w/2,h/2);grad.addColorStop(0,'#d8ffff');grad.addColorStop(.45,'#43f5ff');grad.addColorStop(1,'#8b5cff');
  ctx.fillStyle=grad;roundedRect(-w/2,-h/2,w,h,8);ctx.fill();
  ctx.shadowBlur=0;ctx.strokeStyle='#eaffff';ctx.lineWidth=1.5;roundedRect(-w/2+3,-h/2+3,w-6,h-6,6);ctx.stroke();
  ctx.fillStyle='#071326';roundedRect(-w*.22,-h*.18,w*.44,h*.36,4);ctx.fill();
  ctx.fillStyle='#fff';ctx.globalAlpha=.85;ctx.fillRect(-w*.1,h*.28,w*.2,4);
  ctx.restore();
}
function draw(){
  ctx.save();
  if(shake>0)ctx.translate(rand(-shake,shake),rand(-shake,shake));
  drawBackground();
  for(const o of obstacles){
    ctx.save();ctx.translate(o.x,o.y);ctx.shadowBlur=20;ctx.shadowColor='#ff3cac';
    const grad=ctx.createLinearGradient(-o.w/2,0,o.w/2,o.h);grad.addColorStop(0,'#ff4f9b');grad.addColorStop(1,'#8e3dff');
    ctx.fillStyle=grad;
    if(o.kind==='bar'){roundedRect(-o.w/2,-o.h/2,o.w,o.h,7);}else{roundedRect(-o.w/2,-o.h/2,o.w,o.h,5);}
    ctx.fill();ctx.shadowBlur=0;ctx.strokeStyle='#ffd6ef';ctx.globalAlpha=.65;ctx.lineWidth=1;ctx.stroke();ctx.restore();
  }
  for(const orb of orbs){
    ctx.save();ctx.translate(orb.x,orb.y);ctx.rotate(orb.spin);ctx.shadowBlur=22;ctx.shadowColor='#ffe27a';
    ctx.strokeStyle='#fff0a6';ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,0,orb.r,0,TAU);ctx.stroke();
    ctx.fillStyle='#ffcf55';ctx.beginPath();ctx.arc(0,0,orb.r*.48,0,TAU);ctx.fill();ctx.restore();
  }
  for(const p of particles){ctx.globalAlpha=clamp(p.life/p.max,0,1);ctx.fillStyle=p.color;ctx.shadowBlur=10;ctx.shadowColor=p.color;ctx.fillRect(p.x,p.y,p.size,p.size);}
  ctx.globalAlpha=1;ctx.shadowBlur=0;
  drawPlayer();
  ctx.restore();
}
function frame(now){
  const dt=lastTime?Math.min((now-lastTime)/1000,.05):0;
  lastTime=now;
  if(state==='playing')update(dt);
  else if(state==='over' && particles.length){
    for(const p of particles){p.x+=p.vx*dt;p.y+=p.vy*dt;p.life-=dt;}
    particles=particles.filter(p=>p.life>0);
  }
  draw();
  requestAnimationFrame(frame);
}
function moveTo(clientX){
  if(!player)return;
  const rect=canvas.getBoundingClientRect();
  player.targetX=clamp(clientX-rect.left,laneLeft()+player.w/2,laneRight()-player.w/2);
}
window.addEventListener('keydown',e=>{
  if(['ArrowLeft','ArrowRight',' ','ArrowUp','ArrowDown'].includes(e.key))e.preventDefault();
  if(state!=='playing' && (e.key==='Enter'||e.key===' ')){resetGame();return;}
  if(state==='playing' && player){
    if(e.key==='ArrowLeft'||e.key.toLowerCase()==='a')player.targetX-=W*.22;
    if(e.key==='ArrowRight'||e.key.toLowerCase()==='d')player.targetX+=W*.22;
    player.targetX=clamp(player.targetX,laneLeft()+player.w/2,laneRight()-player.w/2);
  }
},{passive:false});
canvas.addEventListener('pointerdown',e=>{pointerActive=true;moveTo(e.clientX);});
canvas.addEventListener('pointermove',e=>{if(pointerActive||e.pointerType==='mouse')moveTo(e.clientX);});
window.addEventListener('pointerup',()=>{pointerActive=false;});
window.addEventListener('pointercancel',()=>{pointerActive=false;});
document.getElementById('startBtn').addEventListener('click',resetGame);
document.getElementById('restartBtn').addEventListener('click',resetGame);
soundButton.addEventListener('click',()=>{
  muted=!muted;soundButton.textContent=muted?'♪̸':'♫';soundButton.setAttribute('aria-label',muted?'تشغيل الصوت':'كتم الصوت');
  if(!muted)audio('collect');
});
document.addEventListener('visibilitychange',()=>{lastTime=performance.now();});
window.addEventListener('resize',resize);
resize();initPlayer();requestAnimationFrame(frame);
})();
</script>
</body>
</html>
