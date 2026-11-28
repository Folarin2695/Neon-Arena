# Neon-Arena
Game 
const CACHE_NAME = "neon-arena-v1";
const FILES = ["./", "./index.html", "./manifest.webmanifest", "./icons/icon-192.png", "./icons/icon-512.png", "./icons/icon-512-maskable.png"];
self.addEventListener("install", event => {
  event.waitUntil(caches.open(CACHE_NAME).then(cache => cache.addAll(FILES)));
  self.skipWaiting();
});
self.addEventListener("activate", event => {
  event.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(key => key !== CACHE_NAME).map(key => caches.delete(key)))));
  self.clients.claim();
});
self.addEventListener("fetch", event => {
  if (event.request.method !== "GET") return;
  event.respondWith(caches.match(event.request).then(cached => cached || fetch(event.request).then(response => {
    const copy = response.clone();
    caches.open(CACHE_NAME).then(cache => cache.put(event.request, copy));
    return response;
  }).catch(() => caches.match("./index.html"))));
});
# Neon Arena — Android/PWA package

This package turns the supplied Neon Arena HTML game into an installable Progressive Web App (PWA).
It supports standalone launch and offline caching after the first successful load.

## Test it on your Android tablet
1. Upload the contents of this folder to a secure HTTPS host (for example, a static website host).
2. Open the hosted address in Chrome on Android.
3. Use Chrome's menu > Install app (or Add to Home screen, depending on the browser).
4. Open Neon Arena from the new home-screen icon and test both modes, score saving, and the bomb button.

A PWA must be served from HTTPS (or localhost) for installation/service workers. Opening index.html directly as a file will not enable full PWA installation/offline behavior.

## Preparing a Google Play release
This ZIP is the web app source package, NOT a signed Android App Bundle (AAB).
To create a Play Store upload file, use PWABuilder (https://www.pwabuilder.com/) with the HTTPS address of your hosted app, choose the Android package option, and follow its current signing/build steps. A parent or guardian should manage the Play Console developer account, identity checks, signing credentials, age-related requirements, and final submission.

Before publishing:
- Test on real Android devices and different screen sizes.
- Add a privacy policy if required by the Play Console declarations or any data practices.
- Complete the Play Console Data safety, content rating, target audience, and app access declarations truthfully.
- Check current Google Play testing and account requirements.
- Do not claim the app has been approved or published until Google confirms it.

## Included
- index.html — Neon Arena game
- manifest.webmanifest — installable app metadata
- service-worker.js — offline cache
- icons/ — app icons
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#080b1a">
<meta name="description" content="Neon Arena is a neon block puzzle challenge with Classic and Survival modes.">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icons/icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Neon Arena">
<title>Neon Arena</title>
<style>
:root{--bg:#080b1a;--panel:#111832;--cyan:#42f5ff;--pink:#ff4fd8;--purple:#9270ff;--muted:#8c9ab8}
*{box-sizing:border-box} body{margin:0;background:radial-gradient(circle at 50% 0%,#18234b 0,#080b1a 55%);color:#eef5ff;font-family:system-ui,-apple-system,Segoe UI,sans-serif;min-height:100vh;display:flex;justify-content:center;touch-action:manipulation}
.app{width:min(100%,520px);padding:18px 15px 28px;display:flex;flex-direction:column;gap:14px}
header{text-align:center;padding:4px 0}
h1{margin:0;font-size:clamp(27px,7vw,38px);letter-spacing:3px;font-weight:900;background:linear-gradient(90deg,var(--cyan),#fff,var(--pink));-webkit-background-clip:text;background-clip:text;color:transparent;text-shadow:0 0 24px #42f5ff33}
.subtitle{color:var(--muted);font-size:11px;letter-spacing:3px;margin-top:2px}
.top{display:flex;gap:10px}.stat{flex:1;background:#111832cc;border:1px solid #35466d;border-radius:14px;padding:10px;text-align:center;box-shadow:0 0 20px #0003}.stat small{display:block;color:var(--muted);font-size:10px;letter-spacing:1.5px}.stat strong{font-size:23px;color:var(--cyan);font-variant-numeric:tabular-nums}
.modes{display:flex;gap:8px}.mode{flex:1;border:1px solid #35466d;background:#111832;color:#aab7d2;border-radius:12px;padding:11px;font-weight:800}.mode.active{color:#07101e;background:linear-gradient(90deg,var(--cyan),#9cfaff);border-color:var(--cyan);box-shadow:0 0 18px #42f5ff55}
.board-wrap{background:linear-gradient(145deg,#172344,#0c1228);border:1px solid #43547e;border-radius:19px;padding:10px;box-shadow:0 12px 35px #0006,0 0 22px #42f5ff12}
.board{display:grid;grid-template-columns:repeat(8,1fr);gap:5px;aspect-ratio:1;width:100%}
.cell{border-radius:6px;background:#202b49;border:1px solid #344363;min-width:0;position:relative;transition:background .12s}
.cell.filled{border:1px solid #b2ffff;background:linear-gradient(145deg,#48f5ff,#1688bd);box-shadow:inset 0 1px 5px #fff8,0 0 10px #42f5ff77}
.cell.pink{background:linear-gradient(145deg,#ff83e8,#b42d9d);border-color:#ffc2f4;box-shadow:0 0 10px #ff4fd877}
.cell.purple{background:linear-gradient(145deg,#b59aff,#6844d5);border-color:#ddd0ff;box-shadow:0 0 10px #9270ff77}
.message{text-align:center;color:#b9c8e7;font-size:13px;min-height:20px}
.tray{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.piece{min-height:116px;background:#111832;border:1px solid #35466d;border-radius:14px;display:flex;align-items:center;justify-content:center;padding:8px;touch-action:manipulation}
.piece.selected{border-color:var(--cyan);box-shadow:0 0 17px #42f5ff55;background:#172344}
.piece.used{opacity:.22}
.mini{display:grid;grid-template-columns:repeat(4,17px);grid-auto-rows:17px;gap:3px}
.mini span{border-radius:4px;background:transparent}
.mini span.on{background:linear-gradient(145deg,#48f5ff,#1688bd);box-shadow:0 0 7px #42f5ff88}
.controls{display:flex;gap:9px}.control{flex:1;background:#172344;border:1px solid #43547e;color:#eaf5ff;border-radius:12px;padding:12px;font-weight:800}.control:disabled{opacity:.35}.hint{font-size:11px;color:#8292b3;text-align:center;line-height:1.5}
.overlay{position:fixed;inset:0;background:#050817df;display:none;align-items:center;justify-content:center;padding:24px;z-index:5}.dialog{width:min(100%,360px);background:#111832;border:1px solid var(--cyan);border-radius:20px;padding:25px;text-align:center;box-shadow:0 0 35px #42f5ff44}.dialog h2{color:var(--cyan);margin:0 0 8px}.dialog p{color:#b7c4df}.dialog button{width:100%;padding:13px;border:0;border-radius:12px;background:linear-gradient(90deg,var(--cyan),#b4fbff);font-weight:900;font-size:15px}
</style>
</head>
<body>
<div class="app">
<header><h1>NEON ARENA</h1><div class="subtitle">THE BLOCK PUZZLE CHALLENGE</div></header>
<div class="top">
 <div class="stat"><small>SCORE</small><strong id="score">0</strong></div>
 <div class="stat"><small>BEST</small><strong id="best">0</strong></div>
 <div class="stat"><small>COMBO</small><strong id="combo">×1</strong></div>
</div>
<div class="modes"><button class="mode active" id="classic">CLASSIC</button><button class="mode" id="survival">SURVIVAL</button></div>
<div class="board-wrap"><div class="board" id="board" aria-label="8 by 8 puzzle board"></div></div>
<div class="message" id="message">Choose a block, then tap a place on the board.</div>
<div class="tray" id="tray"></div>
<div class="controls"><button class="control" id="bomb">✦ BOMB · 1</button><button class="control" id="restart">↻ NEW GAME</button></div>
<div class="hint">Tap a block to select it. Tap the board to place it.<br>Complete a full row or column to clear it. Clear more than one for combos!</div>
</div>
<div class="overlay" id="overlay"><div class="dialog"><h2 id="endTitle">GAME OVER</h2><p id="endText"></p><button id="again">PLAY AGAIN</button></div></div>
<script>
const N=8, boardEl=document.getElementById('board'), trayEl=document.getElementById('tray');
const shapes=[
 [[0,0]],[[0,0],[1,0]],[[0,0],[0,1]],[[0,0],[1,0],[2,0]],[[0,0],[0,1],[0,2]],
 [[0,0],[1,0],[0,1],[1,1]],[[0,0],[1,0],[2,0],[0,1]],[[0,0],[1,0],[2,0],[1,1]],
 [[0,0],[0,1],[1,1],[1,2]],[[1,0],[0,1],[1,1],[2,1]],[[0,0],[1,0],[2,0],[3,0]],
 [[0,0],[0,1],[0,2],[0,3]],[[0,0],[1,0],[2,0],[0,1],[1,1],[2,1]]
];
let grid, pieces, selected=-1, score=0,best=Number(localStorage.getItem('neonBest')||0),combo=0,bombs=1,mode='CLASSIC',over=false,turn=0;
const colors=['cyan','pink','purple'];
const el=id=>document.getElementById(id);
function newGame(m=mode){mode=m;grid=Array.from({length:N},()=>Array(N).fill(0));score=0;combo=0;bombs=1;turn=0;over=false;selected=-1;pieces=[randomShape(),randomShape(),randomShape()];el('overlay').style.display='none';el('classic').classList.toggle('active',mode==='CLASSIC');el('survival').classList.toggle('active',mode==='SURVIVAL');el('message').textContent=mode==='SURVIVAL'?'Survival: keep placing blocks for as long as you can.':'Choose a block, then tap a place on the board.';render();}
function randomShape(){return shapes[Math.floor(Math.random()*shapes.length)].map(p=>p.slice());}
function render(){
 boardEl.innerHTML='';
 for(let y=0;y<N;y++)for(let x=0;x<N;x++){let d=document.createElement('div');d.className='cell'+(grid[y][x]?' filled '+colors[(grid[y][x]-1)%3]:'');d.dataset.x=x;d.dataset.y=y;d.addEventListener('pointerdown',()=>place(x,y));boardEl.appendChild(d);}
 trayEl.innerHTML='';
 pieces.forEach((s,i)=>{let p=document.createElement('button');p.className='piece'+(selected===i?' selected':'')+(!s?' used':'');p.disabled=!s||over;p.setAttribute('aria-label','Select block '+(i+1));if(s){let maxX=Math.max(...s.map(a=>a[0])),maxY=Math.max(...s.map(a=>a[1]));let mini=document.createElement('div');mini.className='mini';mini.style.gridTemplateColumns=`repeat(${maxX+1},17px)`;for(let y=0;y<=maxY;y++)for(let x=0;x<=maxX;x++){let c=document.createElement('span');if(s.some(a=>a[0]===x&&a[1]===y))c.className='on';mini.appendChild(c);}p.appendChild(mini);}p.onclick=()=>{selected=i;el('message').textContent='Block selected. Tap an empty area of the board.';render();};trayEl.appendChild(p);});
 el('score').textContent=score;el('best').textContent=best;el('combo').textContent='×'+Math.max(1,combo);el('bomb').textContent='✦ BOMB · '+bombs;el('bomb').disabled=bombs<=0||over;
}
function canPlace(s,x,y){return s.every(([dx,dy])=>x+dx<N&&y+dy<N&&x+dx>=0&&y+dy>=0&&!grid[y+dy][x+dx]);}
function place(x,y){if(over||selected<0||!pieces[selected])return;let s=pieces[selected];if(!canPlace(s,x,y)){el('message').textContent='That block does not fit there. Try another spot.';return;}
 s.forEach(([dx,dy])=>grid[y+dy][x+dx]=1+((turn+selected)%3));score+=s.length;pieces[selected]=null;selected=-1;turn++;
 let rows=[],cols=[];for(let yy=0;yy<N;yy++)if(grid[yy].every(Boolean))rows.push(yy);for(let xx=0;xx<N;xx++)if(grid.every(r=>r[xx]))cols.push(xx);
 let cleared=rows.length+cols.length;if(cleared){combo++;let bonus=cleared*10*Math.max(1,combo);score+=bonus;rows.forEach(yy=>grid[yy].fill(0));cols.forEach(xx=>grid.forEach(r=>r[xx]=0));el('message').textContent=`NICE! ${cleared} line${cleared>1?'s':''} cleared · +${bonus} bonus`;}else{combo=0;el('message').textContent='Good move! Find your next clear.';}
 if(score>best){best=score;localStorage.setItem('neonBest',best);}
 if(pieces.every(p=>!p))pieces=[randomShape(),randomShape(),randomShape()];
 render();if(!pieces.some(s=>s&&hasAnyFit(s)))endGame();
}
function hasAnyFit(s){for(let y=0;y<N;y++)for(let x=0;x<N;x++)if(canPlace(s,x,y))return true;return false;}
function endGame(){over=true;el('endTitle').textContent=mode==='SURVIVAL'?'SURVIVAL ENDED':'NO MORE MOVES';el('endText').textContent=`You scored ${score} points. Best score: ${best}.`;el('overlay').style.display='flex';render();}
el('classic').onclick=()=>newGame('CLASSIC');el('survival').onclick=()=>newGame('SURVIVAL');el('restart').onclick=()=>newGame(mode);el('again').onclick=()=>newGame(mode);
el('bomb').onclick=()=>{if(bombs<=0||over)return;bombs--;let filled=[];for(let y=0;y<N;y++)for(let x=0;x<N;x++)if(grid[y][x])filled.push([x,y]);if(!filled.length){el('message').textContent='No blocks to clear yet!';bombs++;render();return;}let [cx,cy]=filled[Math.floor(Math.random()*filled.length)];let count=0;for(let y=Math.max(0,cy-1);y<=Math.min(N-1,cy+1);y++)for(let x=Math.max(0,cx-1);x<=Math.min(N-1,cx+1);x++)if(grid[y][x]){grid[y][x]=0;count++;}score+=count*2;el('message').textContent=`BOMB! Cleared ${count} blocks.`;if(score>best){best=score;localStorage.setItem('neonBest',best);}render();};
newGame('CLASSIC');
</script>
<script>
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => navigator.serviceWorker.register("./service-worker.js").catch(() => {}));
}
</script>
</body></html>
