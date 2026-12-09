<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SECURITY QUIZ</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{--bg:#080b12;--panel:#111827;--panel2:#0c1220;--line:#243049;--txt:#eaf0ff;--mut:#8593a8;--acc:#00bfff;--gold:#ffd54f}
body{min-height:100vh;background:radial-gradient(circle at 50% -10%,#16264a 0,#0a0d14 55%,#06080d 100%);color:var(--txt);font-family:'Trebuchet MS','Segoe UI',Arial,sans-serif;display:flex;justify-content:center;padding:18px 14px 40px;position:relative;overflow-x:hidden}
body::before{content:"";position:fixed;inset:0;background-image:linear-gradient(rgba(0,191,255,.045) 1px,transparent 1px),linear-gradient(90deg,rgba(0,191,255,.045) 1px,transparent 1px);background-size:42px 42px;pointer-events:none;mask-image:radial-gradient(circle at 50% 30%,#000,transparent 75%);-webkit-mask-image:radial-gradient(circle at 50% 30%,#000,transparent 75%)}
.app{width:100%;max-width:780px;position:relative}
h1{text-align:center;letter-spacing:6px;font-size:clamp(24px,6vw,38px);font-weight:900;background:linear-gradient(90deg,#4dd0ff,#fff,#4dd0ff);background-size:200% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 5s linear infinite;filter:drop-shadow(0 0 14px rgba(0,174,255,.55));margin:6px 0 4px}
@keyframes shine{to{background-position:200% center}}
.sub{text-align:center;color:var(--mut);font-size:12px;letter-spacing:3px;margin-bottom:18px}
.card{background:linear-gradient(180deg,#141c2f,#0f1624);border:1px solid var(--line);border-radius:18px;padding:22px;box-shadow:0 10px 40px rgba(0,0,0,.45)}
.hidden{display:none!important}
label{display:block;font-size:12px;color:var(--mut);letter-spacing:2px;margin:14px 0 6px}
input[type=text]{width:100%;padding:11px 12px;border-radius:10px;border:1px solid var(--line);background:var(--panel2);color:var(--txt);font-size:15px;outline:none;transition:.15s}
input[type=text]:focus{border-color:var(--acc);box-shadow:0 0 0 3px rgba(0,191,255,.18)}
.row{display:flex;gap:8px;flex-wrap:wrap}
button{cursor:pointer;font-family:inherit;color:var(--txt);border:1px solid var(--line);background:#182238;border-radius:12px;padding:10px 16px;font-size:15px;transition:.15s}
button:hover{border-color:var(--acc);box-shadow:0 0 14px rgba(0,191,255,.28);transform:translateY(-1px)}
button.sel{background:var(--acc);color:#001018;border-color:var(--acc);font-weight:700}
.primary{background:linear-gradient(90deg,#007bff,#00bfff);border:none;color:#001018;font-weight:800;width:100%;margin-top:18px;padding:14px;letter-spacing:2px;box-shadow:0 6px 20px rgba(0,150,255,.35)}
.primary:hover{box-shadow:0 8px 26px rgba(0,191,255,.55)}
.legend{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:14px 0 4px}
.tag{display:flex;align-items:center;gap:6px;font-size:12px;padding:4px 10px;border-radius:20px;border:1px solid var(--line);background:var(--panel2)}
.dot{width:12px;height:12px;border-radius:50%;border:1px solid #fff5}
.note{font-size:12px;color:var(--mut);margin-top:14px;line-height:1.55;text-align:center}
.note b{color:var(--txt)}
.nrow{display:flex;align-items:center;gap:10px}
.nrow svg{flex:none}

/* ===== Scores ===== */
.scores{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-bottom:12px}
.pl{padding:9px 12px;border-radius:14px;border:2px solid var(--line);background:var(--panel2);font-size:13px;transition:.25s;opacity:.75}
.pl.on{opacity:1;box-shadow:0 0 18px -2px var(--c);border-color:var(--c);transform:translateY(-2px)}
.pl .top{display:flex;align-items:center;gap:8px;margin-bottom:6px}
.pl .top b{color:var(--c);font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.pl .meta{display:flex;justify-content:space-between;color:var(--mut);font-size:11px;margin-top:5px}
.prog{height:6px;background:#060a12;border-radius:6px;overflow:hidden}
.prog i{display:block;height:100%;background:var(--c);border-radius:6px;transition:width .5s}

/* ===== Tour ===== */
.turn{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;background:linear-gradient(90deg,#10213f,#0d1424);border:1px solid var(--line);border-radius:14px;padding:10px 14px;margin-bottom:12px}
.turn .who{font-size:15px}
.turn .who b{color:var(--c)}
.turn button{background:linear-gradient(90deg,#007bff,#00bfff);color:#001018;border:none;font-weight:800;letter-spacing:1px;animation:throb 1.6s infinite}
@keyframes throb{0%,100%{box-shadow:0 0 0 0 rgba(0,191,255,.5)}50%{box-shadow:0 0 0 10px rgba(0,191,255,0)}}

/* ===== Plateau ===== */
.boardwrap{background:linear-gradient(180deg,#0f1729,#0a101d);border:1px solid var(--line);border-radius:22px;padding:clamp(8px,2vw,16px);box-shadow:0 14px 50px rgba(0,0,0,.55),inset 0 0 40px rgba(0,120,255,.06)}
.grid{position:relative;display:grid;grid-template-columns:repeat(5,1fr);gap:clamp(6px,1.4vw,12px)}
.track{position:absolute;inset:0;width:100%;height:100%;z-index:0;pointer-events:none;overflow:visible}
.cell{position:relative;aspect-ratio:1;border-radius:clamp(10px,2vw,16px);border:2px solid rgba(255,255,255,.25);display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff;overflow:hidden;z-index:1;
  background:linear-gradient(150deg,rgba(255,255,255,.24),rgba(0,0,0,.32)),var(--tc);
  box-shadow:0 4px 0 rgba(0,0,0,.4),inset 0 0 20px rgba(255,255,255,.08)}
.cell::after{content:"";position:absolute;inset:0;background:radial-gradient(circle at 25% 15%,rgba(255,255,255,.28),transparent 55%);pointer-events:none}
.cell .num{position:absolute;top:5px;left:6px;font-weight:800;font-size:clamp(9px,2.3vw,14px);background:rgba(0,0,0,.45);border-radius:8px;padding:1px 6px;z-index:2}
.cell .ic{font-size:clamp(18px,5vw,34px);filter:drop-shadow(0 2px 3px #0009);opacity:.9}
.cell small{font-size:clamp(6px,1.55vw,10px);letter-spacing:1px;font-weight:700;opacity:.92;margin-top:1px;text-shadow:0 1px 2px #0009}
.cell.start{border-color:#4cff88;border-width:3px}
.cell.finish{background:linear-gradient(150deg,#fff0a8,#ff9800);color:#2a1700;border-color:#fff6c0;animation:glow 2s ease-in-out infinite}
.cell.finish small{text-shadow:none}
@keyframes glow{0%,100%{box-shadow:0 4px 0 rgba(0,0,0,.4),0 0 14px rgba(255,200,60,.5)}50%{box-shadow:0 4px 0 rgba(0,0,0,.4),0 0 34px rgba(255,200,60,.95)}}
.cell.land{animation:land .5s ease-out}
@keyframes land{0%{transform:scale(1)}35%{transform:scale(1.1);filter:brightness(1.5)}100%{transform:scale(1)}}
.cell.target{outline:3px dashed #fff;outline-offset:2px}

/* ===== Pions ===== */
.pawns{position:absolute;inset:0;z-index:6;pointer-events:none}
.pawn{position:absolute;width:0;height:0;z-index:6;transition:left .34s cubic-bezier(.4,0,.2,1),top .34s cubic-bezier(.4,0,.2,1)}
.pawn.active{z-index:9}
.pshadow{position:absolute;left:0;top:0;width:2.6em;height:.8em;transform:translate(-50%,-60%);background:radial-gradient(ellipse,rgba(0,0,0,.55),transparent 70%);border-radius:50%}
.pawn.active .pshadow{animation:ringp 1.5s ease-out infinite}
@keyframes ringp{0%{box-shadow:0 0 0 0 var(--c)}100%{box-shadow:0 0 0 1.4em transparent}}
.pin{position:absolute;left:0;top:0;transform:translate(-50%,-100%)}
.pin.hop{animation:hop .38s ease-out}
@keyframes hop{0%{transform:translate(-50%,-100%) scale(1,1)}18%{transform:translate(-50%,-100%) scale(1.15,.82)}55%{transform:translate(-50%,-190%) scale(.92,1.12)}100%{transform:translate(-50%,-100%) scale(1,1)}}
.bob{display:flex;flex-direction:column;align-items:center;animation:bob 2.4s ease-in-out infinite}
.pawn.active .bob{animation:bob .9s ease-in-out infinite}
@keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-.35em)}}
.pname{font-size:.78em;font-weight:900;white-space:nowrap;max-width:7.5em;overflow:hidden;text-overflow:ellipsis;background:var(--c);color:#10131a;padding:.12em .6em;border-radius:1em;border:.13em solid #fff;box-shadow:0 .2em .6em rgba(0,0,0,.5);margin-bottom:.25em;letter-spacing:.03em}
.pawn svg{width:2.4em;height:3.4em;display:block;overflow:visible;filter:drop-shadow(0 .2em .25em rgba(0,0,0,.55))}
.pc{fill:var(--c)}
.pawn.shake .pin{animation:shake .5s}
@keyframes shake{0%,100%{transform:translate(-50%,-100%)}20%{transform:translate(-62%,-100%)}40%{transform:translate(-38%,-100%)}60%{transform:translate(-60%,-100%)}80%{transform:translate(-42%,-100%)}}

/* ===== Modal ===== */
.modal{position:fixed;inset:0;background:rgba(2,5,12,.72);backdrop-filter:blur(4px);-webkit-backdrop-filter:blur(4px);display:flex;align-items:center;justify-content:center;padding:16px;z-index:50}
.box{background:linear-gradient(180deg,#151e33,#0f1624);border-radius:20px;border:2px solid var(--line);padding:22px;width:100%;max-width:560px;animation:pop .25s ease-out;max-height:92vh;overflow:auto;box-shadow:0 20px 60px rgba(0,0,0,.6)}
@keyframes pop{from{opacity:0;transform:scale(.92)}to{opacity:1;transform:scale(1)}}
.theme{display:inline-block;padding:5px 14px;border-radius:20px;font-weight:800;font-size:13px;letter-spacing:1px;margin-bottom:12px;border:1px solid #fff6}
.q{font-size:18px;line-height:1.45;margin:6px 0 14px}
.bar{height:8px;background:#060a12;border-radius:6px;overflow:hidden;margin-bottom:14px}
.bar i{display:block;height:100%;background:linear-gradient(90deg,#00bfff,#4cff88);width:100%;transition:width 1s linear,background .3s}
.bar i.low{background:linear-gradient(90deg,#ff5252,#ff9800)}
.fb{margin-top:12px;font-weight:700;line-height:1.5}
.lvls{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:6px}
.lv{display:flex;flex-direction:column;align-items:center;gap:4px;text-align:center;padding:12px 6px;border:2px solid var(--tc);background:linear-gradient(180deg,rgba(255,255,255,.05),rgba(0,0,0,.2)),#0e1525}
.lv:hover{box-shadow:0 0 18px var(--tc);border-color:var(--tc)}
.lv .st{font-size:12px;letter-spacing:1px}
.lv b{font-size:15px}
.lv .lb{font-size:11px;color:var(--mut)}
.lv .dest{font-size:13px;font-weight:800;color:var(--gold)}
.lv .th{font-size:11px;padding:3px 8px;border-radius:12px;background:var(--tc);border:1px solid #fff5;font-weight:700}
@media(max-width:520px){.lvls{grid-template-columns:1fr}.lv{flex-direction:row;flex-wrap:wrap;justify-content:center}}

/* ===== Confettis ===== */
.confetti{position:fixed;top:-20px;width:10px;height:16px;z-index:100;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg);opacity:.9}}
.trophy{font-size:64px;animation:bounce 1s infinite}
@keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
</style>
</head>
<body>
<div class="app">
  <h1>SECURITY QUIZ</h1>
  <div class="sub">COURS VERS LA CASE 25</div>

  <!-- ACCUEIL -->
  <div id="setup" class="card">
    <label style="margin-top:0">NOMBRE DE JOUEURS</label>
    <div class="row" id="nbBtns"></div>
    <div id="names"></div>
    <div class="legend" id="legend"></div>
    <p class="note">Tout le monde part de la <b>case 1</b>. À ton tour, choisis un niveau :<br>
      <b>⭐ niveau 1 = +1 case · ⭐⭐ niveau 2 = +2 cases · ⭐⭐⭐ niveau 3 = +3 cases</b>.<br>
      Le thème de la question est celui de la <b>case sur laquelle tu te trouves</b>. Bonne réponse (≥ 80 % de ressemblance) : tu avances. Mauvaise réponse ou temps écoulé : tu restes sur place.<br>
      <b>Le premier arrivé à la case 25 gagne !</b></p>
    <button class="primary" id="start">JOUER</button>
  </div>

  <!-- JEU -->
  <div id="game" class="hidden">
    <div class="scores" id="scores"></div>
    <div class="turn" id="turn"></div>
    <div class="boardwrap"><div class="grid" id="grid"></div></div>
    <div class="legend" id="legend2"></div>
  </div>
</div>

<div id="modal" class="modal hidden"><div class="box" id="box"></div></div>

<script>
/* ============ THÈMES ============ */
const THEMES = [
  {id:'pompier', name:'Pompiers',          color:'#e53935', icon:'🚒'},
  {id:'police',  name:'Police',            color:'#1a3a8f', icon:'👮'},
  {id:'armee',   name:'Armée',             color:'#2e7d32', icon:'🪖'},
  {id:'gendarm', name:'Gendarmerie',       color:'#4fc3f7', icon:'🛡️'},
  {id:'prive',   name:'Sécurité privée',   color:'#37474f', icon:'🕶️'},
];
const PCOLORS = ['#ffd54f','#f48fb1','#ffab40','#b39ddb'];
const TIMES = {1:45, 2:40, 3:30};
const LABELS = {1:'Facile', 2:'Difficile', 3:'Très difficile'};
const LAST = 25;

/* ============ BANQUE DE QUESTIONS ============
   Thèmes : pompier, police, armee, gendarm, prive — Niveaux : 1, 2, 3
   Format : {q:"Question ?", answer:"Bonne réponse", alt:["Variante 1","Variante 2"]}
   (alt est facultatif). La réponse tapée est validée à partir de 80 % de ressemblance
   avec "answer" ou l'une des "alt" (accents / majuscules / ponctuation ignorés).
   Un niveau vide utilise une question de test. */
const QUESTIONS = {
  pompier: { 1: [], 2: [], 3: [] },
  police:  { 1: [], 2: [], 3: [] },
  armee:   { 1: [], 2: [], 3: [] },
  gendarm: {
    1: [
      {q:"Combien y a-t-il d'escadrons dans la gendarmerie mobile ?",
       answer:"109", alt:["109 escadrons"]}
    ],
    2: [
      {q:"Où est stationnée la gendarmerie mobile ?",
       answer:"En caserne", alt:["Casernes","Encasernée","Encasernement","En garnison","Dans des casernes"]}
    ],
    3: [
      {q:"Quelle est la composition et la chaîne de commandement d'un escadron de gendarmerie mobile ?",
       answer:"1 peloton de soutien et 4 pelotons opérationnels, sous les ordres du commandant d'escadron, rattaché à un groupement puis à la région de gendarmerie",
       alt:["1 peloton de soutien et 4 pelotons opérationnels","4 pelotons opérationnels et 1 peloton de soutien","Commandant d'escadron, groupement de gendarmerie mobile, région de gendarmerie"]}
    ]
  },
  prive:   { 1: [], 2: [], 3: [] }
};

const used = new Set();
let lastAsked = null;
function getQuestion(theme, level){
  const all = QUESTIONS[theme.id][level];
  if(!all.length){
    // Aucune question saisie pour ce thème/niveau : question de test
    return {q:`[Question de test] ${theme.name} – niveau ${level}. Tape « test » pour valider.`, answer:'test', placeholder:true};
  }
  const key = i => theme.id+level+'_'+i;
  let idx = all.map((_,i)=>i).filter(i=>!used.has(key(i)));
  if(!idx.length){
    // Toutes les questions ont été posées : on remet le paquet à zéro
    all.forEach((_,i)=>used.delete(key(i)));
    idx = all.map((_,i)=>i);
    if(idx.length>1) idx = idx.filter(i=>key(i)!==lastAsked); // évite de répéter celle qui vient de passer
  }
  const pick = idx[Math.floor(Math.random()*idx.length)];
  used.add(key(pick)); lastAsked = key(pick);
  return all[pick];
}

/* ============ OUTILS ============ */
const $ = id => document.getElementById(id);
const sleep = ms => new Promise(r=>setTimeout(r,ms));
function esc(s){return String(s).replace(/[&<>"]/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[m]))}
function pawnSVG(){
  return `<svg viewBox="0 0 40 56" aria-hidden="true">
    <path class="pc" d="M7 50 Q7 44 13 42 Q17 32 16 26 L24 26 Q23 32 27 42 Q33 44 33 50 Z" stroke="#fff" stroke-width="1.8" stroke-linejoin="round"/>
    <ellipse class="pc" cx="20" cy="26" rx="8.5" ry="3.2" stroke="#fff" stroke-width="1.8"/>
    <circle class="pc" cx="20" cy="14" r="9.5" stroke="#fff" stroke-width="1.8"/>
    <circle cx="16.5" cy="11" r="3.2" fill="#fff" opacity=".55"/>
    <path d="M10 48 Q20 52 30 48" stroke="#000" stroke-opacity=".25" stroke-width="2" fill="none"/>
  </svg>`;
}

/* ============ ÉTAT ============ */
let players=[], current=0, nb=1, cells=[], cellEls=[], centers=[], pawnEls=[], timer=null, busy=false;

/* ============ ACCUEIL ============ */
function legendHTML(){return THEMES.map(t=>`<span class="tag"><span class="dot" style="background:${t.color}"></span>${t.icon} ${t.name}</span>`).join('')}
$('legend').innerHTML = legendHTML();
$('legend2').innerHTML = legendHTML();
function renderNames(){
  $('names').innerHTML = Array.from({length:nb},(_,i)=>
    `<label>JOUEUR ${i+1}</label><div class="nrow"><span style="--c:${PCOLORS[i]};width:26px;height:36px;display:inline-block">${pawnSVG()}</span><input type="text" maxlength="14" value="Joueur ${i+1}" id="pn${i}"></div>`).join('');
  document.querySelectorAll('#names svg').forEach(s=>{s.style.width='26px';s.style.height='36px'});
}
const nbBtns=$('nbBtns');
[1,2,3,4].forEach(n=>{
  const b=document.createElement('button'); b.textContent=n; if(n===1)b.classList.add('sel');
  b.onclick=()=>{nb=n;[...nbBtns.children].forEach(c=>c.classList.remove('sel'));b.classList.add('sel');renderNames()};
  nbBtns.appendChild(b);
});
renderNames();

/* ============ PARCOURS ============ */
// Parcours en serpentin : case 1 en bas à gauche, case 25 en haut.
function cellPos(n){
  const i=n-1, r=Math.floor(i/5), k=i%5;
  return {col: r%2===0 ? k : 4-k, row: 4-r};
}
function makeCells(){
  // thèmes aléatoires, jamais le même sur 4 cases d'affilée
  const seq=[];
  for(let n=0;n<LAST;n++){
    const opts=THEMES.filter(t=>!seq.slice(-3).includes(t));
    seq.push(opts[Math.floor(Math.random()*opts.length)]);
  }
  return seq.map(t=>({theme:t}));
}

document.getElementById('start').onclick=()=>{
  players=Array.from({length:nb},(_,i)=>({
    name:(($('pn'+i).value||'').trim())||('Joueur '+(i+1)),
    color:PCOLORS[i], pos:1, good:0
  }));
  cells=makeCells(); current=0; busy=false;
  $('setup').classList.add('hidden');
  $('game').classList.remove('hidden');
  buildBoard(); layout(); renderScores(); renderTurn();
};

function buildBoard(){
  const g=$('grid'); g.innerHTML='<svg class="track" id="track"></svg>'; cellEls=[];
  cells.forEach((c,i)=>{
    const n=i+1, {col,row}=cellPos(n);
    const d=document.createElement('div');
    d.className='cell'+(n===1?' start':'')+(n===LAST?' finish':'');
    d.style.gridColumn=col+1; d.style.gridRow=row+1; d.style.setProperty('--tc',c.theme.color);
    if(n===1) d.innerHTML=`<span class="num">1</span><span class="ic">${c.theme.icon}</span><small>DÉPART · ${c.theme.name.toUpperCase()}</small>`;
    else if(n===LAST) d.innerHTML=`<span class="num">25</span><span class="ic">🏁</span><small>ARRIVÉE</small>`;
    else d.innerHTML=`<span class="num">${n}</span><span class="ic">${c.theme.icon}</span><small>${c.theme.name.toUpperCase()}</small>`;
    g.appendChild(d); cellEls.push(d);
  });
  const layer=document.createElement('div'); layer.className='pawns'; layer.id='pawns'; g.appendChild(layer);
  pawnEls=players.map((p,i)=>{
    const el=document.createElement('div'); el.className='pawn'; el.style.setProperty('--c',p.color);
    el.innerHTML=`<div class="pshadow"></div><div class="pin"><div class="bob"><div class="pname">${esc(p.name)}</div>${pawnSVG()}</div></div>`;
    layer.appendChild(el); return el;
  });
}

const OFFS={1:[[0,0]],2:[[-2.3,0],[2.3,0]],3:[[-2.5,-1.6],[2.5,-1.6],[0,1.2]],4:[[-2.5,-1.8],[2.5,-1.8],[-2.5,1.2],[2.5,1.2]]};
function layout(){
  const g=$('grid'); if(!g||!cellEls.length)return;
  const w=g.clientWidth, h=g.clientHeight;
  centers=cellEls.map(e=>({x:e.offsetLeft+e.offsetWidth/2,y:e.offsetTop+e.offsetHeight/2}));
  const pts=centers.map(c=>c.x.toFixed(1)+','+c.y.toFixed(1)).join(' ');
  const s=$('track'); s.setAttribute('viewBox',`0 0 ${w} ${h}`);
  const cw=cellEls[0].offsetWidth;
  s.innerHTML=`<polyline points="${pts}" fill="none" stroke="rgba(0,191,255,.18)" stroke-width="${cw*.22}" stroke-linecap="round" stroke-linejoin="round"/>
    <polyline points="${pts}" fill="none" stroke="rgba(120,220,255,.75)" stroke-width="${Math.max(2,cw*.05)}" stroke-linecap="round" stroke-linejoin="round" stroke-dasharray="${cw*.08} ${cw*.1}"/>`;
  $('pawns').style.fontSize=(cw*0.13)+'px';
  placePawns();
}
function placePawns(){
  if(!centers.length)return;
  const fs=parseFloat(getComputedStyle($('pawns')).fontSize)||14;
  players.forEach((p,i)=>{
    const same=players.filter(q=>q.pos===p.pos), m=same.length, k=same.indexOf(p);
    const off=OFFS[m][k], c=centers[p.pos-1], el=pawnEls[i];
    el.style.left=(c.x+off[0]*fs)+'px';
    el.style.top=(c.y+off[1]*fs+fs*1.2)+'px';
    el.classList.toggle('active', i===current);
  });
}
window.addEventListener('resize',()=>{ if(!$('game').classList.contains('hidden')) layout(); });

/* ============ AFFICHAGE ============ */
function renderScores(){
  $('scores').innerHTML=players.map((p,i)=>
    `<div class="pl ${i===current?'on':''}" style="--c:${p.color}">
      <div class="top"><span style="width:18px;height:25px;display:inline-block;--c:${p.color}">${pawnSVG().replace('<svg','<svg style="width:18px;height:25px"')}</span><b>${esc(p.name)}</b></div>
      <div class="prog"><i style="width:${(p.pos-1)/(LAST-1)*100}%"></i></div>
      <div class="meta"><span>Case ${p.pos}/${LAST}</span><span>✔ ${p.good}</span></div>
    </div>`).join('');
}
function renderTurn(){
  const p=players[current];
  $('turn').style.setProperty('--c',p.color);
  $('turn').innerHTML=`<div class="who">🎯 Au tour de <b>${esc(p.name)}</b> · case ${p.pos}</div>
    <button id="goBtn">CHOISIR MA DIFFICULTÉ</button>`;
  $('goBtn').onclick=chooseLevel;
}
function nextTurn(){
  current=(current+1)%players.length;
  placePawns(); renderScores(); renderTurn();
}

/* ============ MODAL ============ */
const modal=$('modal'), box=$('box');
function show(html){box.innerHTML=html;modal.classList.remove('hidden')}
function hide(){modal.classList.add('hidden');clearInterval(timer);cellEls.forEach(c=>c.classList.remove('target'))}

function chooseLevel(){
  if(busy)return;
  const p=players[current], t=cells[p.pos-1].theme;
  const btns=[1,2,3].map(l=>{
    const tgt=Math.min(p.pos+l,LAST), steps=tgt-p.pos;
    return `<button class="lv" style="--tc:${t.color}" onclick="ask(${l})" onmouseenter="peek(${tgt})" onfocus="peek(${tgt})">
      <span class="st">${'⭐'.repeat(l)}</span>
      <b>Niveau ${l}</b>
      <span class="lb">${LABELS[l]}</span>
      <span class="dest">+${steps} case${steps>1?'s':''} · ${tgt===LAST?'🏁 Arrivée':'case '+tgt}</span>
    </button>`}).join('');
  show(`<span class="theme" style="background:${t.color}">${t.icon} ${t.name.toUpperCase()} · case ${p.pos}</span>
    <div class="q" style="margin-top:0"><b style="color:${p.color}">${esc(p.name)}</b>, la question sera sur ta case actuelle. Choisis ta difficulté :</div>
    <div class="lvls">${btns}</div>
    <p class="note">Bonne réponse = tu avances de 1, 2 ou 3 cases selon le niveau.</p>
    <button style="margin-top:12px" onclick="hide()">Annuler</button>`);
}
function peek(tgt){
  cellEls.forEach((c,i)=>c.classList.toggle('target',i===tgt-1));
}

/* ============ VÉRIFICATION DE LA RÉPONSE (≥ 80 % de ressemblance) ============ */
const THRESHOLD = 0.8;
function norm(s){
  return String(s).toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'')
    .replace(/[^a-z0-9 ]/g,' ').replace(/\s+/g,' ').trim();
}
function similarity(a,b){
  a=norm(a); b=norm(b);
  if(!a&&!b)return 1; if(!a||!b)return 0;
  const m=a.length,n=b.length; let prev=Array.from({length:n+1},(_,j)=>j);
  for(let i=1;i<=m;i++){
    const cur=[i];
    for(let j=1;j<=n;j++)cur[j]=Math.min(prev[j]+1,cur[j-1]+1,prev[j-1]+(a[i-1]===b[j-1]?0:1));
    prev=cur;
  }
  return 1-prev[n]/Math.max(m,n);
}
function isCorrect(input,q){
  return [].concat(q.answer, q.alt||[]).some(r=>similarity(input,r)>=THRESHOLD);
}

/* ============ QUESTION ============ */
function ask(level){
  const pi=current, p=players[pi];
  const tgt=Math.min(p.pos+level,LAST), steps=tgt-p.pos;
  const t=cells[p.pos-1].theme, q=getQuestion(t,level);
  let left=TIMES[level], done=false; const total=left;
  clearInterval(timer);
  show(`<span class="theme" style="background:${t.color}">${t.icon} ${t.name.toUpperCase()} · Niveau ${level} · +${steps} case${steps>1?'s':''}</span>
    <div class="bar"><i id="tb"></i></div>
    <div class="q">${esc(q.q)}</div>
    <div id="af"><input type="text" id="ans" autocomplete="off" placeholder="Tape ta réponse ici…">
    <button class="primary" id="vb" type="button" style="margin-top:8px">VALIDER</button></div>
    <div class="fb" id="fb"></div>`);
  const inp=$('ans'); inp.focus();
  const finish=(text)=>{
    if(done)return; done=true; clearInterval(timer);
    const ok=text!==null && isCorrect(text,q);
    inp.disabled=true; $('vb').classList.add('hidden');
    const fb=$('fb');
    const nx=document.createElement('button'); nx.className='primary';
    if(ok){
      p.good++;
      fb.style.color='#4cff88';
      fb.textContent=tgt===LAST?`✅ Bonne réponse ! Tu fonces vers l'arrivée !`:`✅ Bonne réponse ! Tu avances de ${steps} case${steps>1?'s':''}.`;
      nx.textContent='AVANCER 🚀';
      nx.onclick=async()=>{
        nx.disabled=true; hide(); busy=true;
        await movePlayer(pi,tgt);
        busy=false;
        if(tgt===LAST){ win(pi); return; }
        nextTurn();
      };
    }else{
      fb.style.color='#ff6b6b';
      fb.innerHTML=`${text===null?'⏱️ Temps écoulé !':'❌ Raté.'} Tu restes sur la case ${p.pos}.<br><span style="color:var(--txt);font-weight:400">Réponse attendue : ${esc(String(q.answer))}</span>`;
      nx.textContent='CONTINUER';
      nx.onclick=()=>{
        hide();
        const el=pawnEls[pi]; el.classList.remove('shake'); void el.offsetWidth; el.classList.add('shake');
        setTimeout(()=>{el.classList.remove('shake');nextTurn()},550);
      };
    }
    box.appendChild(nx);
  };
  $('vb').onclick=()=>finish(inp.value);
  inp.addEventListener('keydown',e=>{if(e.key==='Enter'){e.preventDefault();finish(inp.value)}});
  const tb=$('tb');
  timer=setInterval(()=>{
    left--; tb.style.width=(left/total*100)+'%';
    if(left<=Math.min(10,total/3)) tb.classList.add('low');
    if(left<=0)finish(null);
  },1000);
}

/* ============ DÉPLACEMENT DU PION ============ */
async function movePlayer(pi,to){
  const p=players[pi], pin=pawnEls[pi].querySelector('.pin');
  while(p.pos<to){
    p.pos++;
    placePawns();
    pin.classList.remove('hop'); void pin.offsetWidth; pin.classList.add('hop');
    const ce=cellEls[p.pos-1]; ce.classList.remove('land'); void ce.offsetWidth; ce.classList.add('land');
    await sleep(400);
  }
  renderScores();
}

/* ============ VICTOIRE ============ */
function confetti(){
  const cols=['#ffd54f','#ff5252','#4fc3f7','#69f0ae','#f48fb1','#b39ddb','#ffab40'];
  for(let i=0;i<110;i++){
    const c=document.createElement('div'); c.className='confetti';
    c.style.left=Math.random()*100+'vw'; c.style.background=cols[i%cols.length];
    c.style.animationDuration=(2.4+Math.random()*2.6)+'s'; c.style.animationDelay=(Math.random()*1.2)+'s';
    c.style.transform=`rotate(${Math.random()*360}deg)`;
    document.body.appendChild(c); setTimeout(()=>c.remove(),7000);
  }
}
function win(pi){
  const w=players[pi];
  confetti();
  const ranking=[...players].sort((a,b)=>b.pos-a.pos||b.good-a.good);
  setTimeout(()=>{
    show(`<div style="text-align:center">
      <div class="trophy">🏆</div>
      <h2 style="margin:8px 0;color:${w.color};font-size:26px">${esc(w.name)} remporte la partie !</h2>
      <p style="color:var(--mut);margin-bottom:14px">Arrivé(e) le premier à la case 25 🏁</p>
      ${ranking.map((p,i)=>`<p style="color:${p.color};margin:5px 0">${i===0?'🥇':i===1?'🥈':i===2?'🥉':'4️⃣'} ${esc(p.name)} — case ${p.pos}/${LAST} · ${p.good} bonne${p.good>1?'s':''} réponse${p.good>1?'s':''}</p>`).join('')}
      <button class="primary" onclick="location.reload()">REJOUER</button>
      <button style="margin-top:10px;width:100%" onclick="hide()">Voir le plateau</button>
    </div>`);
  },700);
}
</script>
</body>
</html>
