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
h1{display:none;text-align:center;letter-spacing:6px;font-size:clamp(24px,6vw,38px);font-weight:900;background:linear-gradient(90deg,#4dd0ff,#fff,#4dd0ff);background-size:200% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 5s linear infinite;filter:drop-shadow(0 0 14px rgba(0,174,255,.55));margin:6px 0 4px}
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


/* ===== MARQUE ===== */
.ico{width:1em;height:1em;display:inline-block;vertical-align:-.14em;flex:none}
.brand{display:flex;align-items:center;justify-content:center;gap:clamp(12px,3vw,22px);margin:6px 0 2px;transition:.4s}
.logo{width:clamp(54px,12vw,80px);height:auto;filter:drop-shadow(0 4px 16px rgba(0,174,255,.5))}
.wm{display:flex;flex-direction:column;align-items:flex-start;line-height:1}
.w1{font-weight:900;font-size:clamp(28px,8vw,52px);letter-spacing:.17em;margin-right:-.17em;background:linear-gradient(90deg,#4dd0ff,#fff,#4dd0ff);background-size:200% auto;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 5s linear infinite;filter:drop-shadow(0 0 14px rgba(0,174,255,.55))}
.w2{display:flex;align-items:center;gap:12px;width:100%;margin-top:8px;font-weight:700;font-size:clamp(11px,2.6vw,15px);letter-spacing:.9em;color:var(--acc)}
.w2 b{font-weight:700;margin-right:-.9em}
.w2 i{flex:1;height:1px;background:linear-gradient(90deg,transparent,var(--acc));min-width:14px}
.w2 i:last-child{background:linear-gradient(90deg,var(--acc),transparent)}
.brand.compact{margin:0 0 2px}
.brand.compact .logo{width:40px}
.brand.compact .w1{font-size:clamp(18px,4.6vw,26px)}
.brand.compact .w2{margin-top:4px;font-size:8.5px;gap:8px}
.sub{margin-top:12px}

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
.boardwrap{position:relative;padding:clamp(12px,2.6vw,22px);border-radius:24px;background:linear-gradient(180deg,#0f1729,#080d19);border:1px solid rgba(0,191,255,.38);box-shadow:0 30px 80px rgba(0,0,0,.65),inset 0 0 0 6px #080d19,inset 0 0 0 7px rgba(0,191,255,.2),inset 0 0 80px rgba(0,120,255,.07)}
.grid{position:relative;display:grid;grid-template-columns:repeat(5,1fr);gap:clamp(6px,1.4vw,11px)}
.track{position:absolute;inset:0;width:100%;height:100%;z-index:0;pointer-events:none;overflow:visible}
.cell{position:relative;aspect-ratio:1;border-radius:clamp(9px,1.8vw,14px);display:flex;flex-direction:column;align-items:center;justify-content:center;color:#fff;overflow:hidden;z-index:1;padding:0;font-family:inherit;
  background:linear-gradient(155deg,color-mix(in srgb,var(--tc) 92%,#fff),color-mix(in srgb,var(--tc) 55%,#000));
  box-shadow:0 5px 14px rgba(0,0,0,.5),inset 0 0 0 1px rgba(255,255,255,.22),inset 0 1px 0 rgba(255,255,255,.4)}
.cell::before{content:"";position:absolute;inset:0;background:linear-gradient(115deg,rgba(255,255,255,.22) 0%,rgba(255,255,255,0) 42%),radial-gradient(circle at 80% 100%,rgba(0,0,0,.35),transparent 60%);pointer-events:none}
.cell::after{content:"";position:absolute;inset:3px;border-radius:inherit;border:1px solid rgba(255,255,255,.12);pointer-events:none}
.cell .num{position:absolute;top:6px;left:8px;font-weight:800;font-size:clamp(10px,2.5vw,15px);color:#fff;text-shadow:0 1px 3px rgba(0,0,0,.6);z-index:2}
.cell .ico.big{font-size:clamp(22px,5.6vw,40px);filter:drop-shadow(0 3px 4px rgba(0,0,0,.45));margin-top:clamp(2px,1vw,8px)}
.cell small{font-size:clamp(5.5px,1.45vw,9.5px);letter-spacing:.18em;font-weight:700;opacity:.92;margin-top:clamp(2px,.7vw,6px);text-transform:uppercase;text-shadow:0 1px 2px rgba(0,0,0,.5)}
.cell.start{box-shadow:0 5px 14px rgba(0,0,0,.5),0 0 0 2px #4cff88,0 0 22px rgba(76,255,136,.35)}
.cell .badge{position:absolute;bottom:0;left:0;right:0;text-align:center;padding:2px 0;font-size:clamp(5px,1.35vw,8.5px);letter-spacing:.28em;font-weight:800;background:linear-gradient(90deg,#1faa5a,#4cff88);color:#04210f;z-index:2}
.cell.finish{background:linear-gradient(155deg,#fff2b8,#ffb62e 55%,#e07b00);color:#2b1b02;box-shadow:0 5px 14px rgba(0,0,0,.5),0 0 0 1px #fff3c4,0 0 30px rgba(255,200,60,.55);animation:glow 2.4s ease-in-out infinite}
.cell.finish .num{color:#2b1b02;text-shadow:none}
.cell.finish small{text-shadow:none;opacity:1}
.cell.finish::before{background:linear-gradient(115deg,rgba(255,255,255,.65) 0%,rgba(255,255,255,0) 45%)}
.cell.finish::after{border-color:rgba(60,35,0,.25)}
@keyframes glow{0%,100%{box-shadow:0 5px 14px rgba(0,0,0,.5),0 0 0 1px #fff3c4,0 0 16px rgba(255,200,60,.35)}50%{box-shadow:0 5px 14px rgba(0,0,0,.5),0 0 0 1px #fff3c4,0 0 40px rgba(255,200,60,.9)}}
.cell.land{animation:land .5s ease-out}
@keyframes land{0%{transform:scale(1)}35%{transform:scale(1.09);filter:brightness(1.4)}100%{transform:scale(1)}}
.cell.target{box-shadow:0 5px 14px rgba(0,0,0,.5),0 0 0 3px #fff,0 0 26px rgba(255,255,255,.6)}
.tag .ico{font-size:14px;margin-right:-2px}
.theme .ico{font-size:15px;margin-right:4px}
.fb{display:flex;gap:10px;align-items:flex-start}
.fb .ico{font-size:22px;margin-top:1px}
.fb .sub{display:block;margin-top:4px;font-weight:400;color:var(--txt);font-size:14px}
.vmute{position:fixed;top:calc(7vh + 10px);right:14px;z-index:5;width:40px;height:40px;display:grid;place-items:center;font-size:18px;border-radius:50%;background:rgba(0,0,0,.55);border:1px solid #fff3;padding:0}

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
.theme{display:inline-flex;align-items:center;padding:5px 14px;border-radius:20px;font-weight:800;font-size:13px;letter-spacing:1px;margin-bottom:12px;border:1px solid #fff6}
.q{font-size:18px;line-height:1.45;margin:6px 0 14px}
.bar{height:8px;background:#060a12;border-radius:6px;overflow:hidden;margin-bottom:14px}
.bar i{display:block;height:100%;background:linear-gradient(90deg,#00bfff,#4cff88);width:100%;transition:width 1s linear,background .3s}
.bar i.low{background:linear-gradient(90deg,#ff5252,#ff9800)}
.fb{margin-top:12px;font-weight:700;line-height:1.5}
.lvls{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:6px}
.lv{position:relative;display:flex;flex-direction:column;align-items:center;gap:6px;text-align:center;padding:20px 8px 16px;border:1px solid var(--line);border-radius:16px;background:linear-gradient(180deg,rgba(255,255,255,.05),rgba(0,0,0,.2)),#0e1525;overflow:hidden}
.lv::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:var(--tc)}
.lv:hover{transform:translateY(-3px);border-color:var(--acc);box-shadow:0 14px 34px -12px rgba(0,191,255,.55)}
.lv .big{font-weight:900;font-size:42px;line-height:1;background:linear-gradient(180deg,#fff,#4dd0ff);-webkit-background-clip:text;background-clip:text;color:transparent}
.lv .pips{display:flex;gap:5px}
.lv .pips i{width:7px;height:7px;border-radius:50%;border:1px solid var(--acc);background:transparent}
.lv .pips i.on{background:var(--acc)}
.lv .lb{font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--mut)}
.lv .dest{font-size:13px;font-weight:800;color:var(--gold);margin-top:4px}
.lv .dest small{display:block;font-weight:400;color:var(--mut);font-size:11px;margin-top:2px}
@media(max-width:520px){.lvls{grid-template-columns:1fr}.lv{flex-direction:row;justify-content:space-between;padding:14px 18px;text-align:left}.lv .big{font-size:32px}.lv .dest{margin:0;text-align:right}}

/* ===== Confettis ===== */
.confetti{position:fixed;top:-20px;width:10px;height:16px;z-index:100;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg);opacity:.9}}
.trophy{font-size:64px;animation:bounce 1s infinite}
@keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}

/* ===== VICTOIRE ===== */
.victory{position:fixed;inset:0;z-index:200;overflow:auto;background:radial-gradient(ellipse at 50% 35%,#1b1740 0,#0a0820 45%,#02030a 100%);animation:vfade .8s ease-out both;color:#fff}
@keyframes vfade{from{opacity:0}to{opacity:1}}
.victory .rays{position:fixed;left:50%;top:34%;width:240vmax;height:240vmax;margin:-120vmax 0 0 -120vmax;background:repeating-conic-gradient(from 0deg,rgba(255,214,102,.20) 0 6deg,transparent 6deg 15deg);-webkit-mask-image:radial-gradient(circle,#000 0,transparent 38%);mask-image:radial-gradient(circle,#000 0,transparent 38%);animation:spin 40s linear infinite,raysIn 2s ease-out both;pointer-events:none}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes raysIn{from{opacity:0}to{opacity:1}}
.victory .vig{position:fixed;inset:0;background:radial-gradient(circle at 50% 40%,transparent 35%,rgba(0,0,0,.7));pointer-events:none}
.victory canvas{position:fixed;inset:0;width:100%;height:100%;pointer-events:none}
.victory .bar-t,.victory .bar-b{position:fixed;left:0;right:0;height:7vh;background:#000;z-index:3;animation:bars 1s ease-out both;pointer-events:none}
.victory .bar-t{top:0}.victory .bar-b{bottom:0;animation-name:barsb}
@keyframes bars{from{transform:translateY(-100%)}to{transform:translateY(0)}}
@keyframes barsb{from{transform:translateY(100%)}to{transform:translateY(0)}}
.vwrap{position:relative;z-index:2;min-height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:9vh 16px 11vh}
.vtrophy{position:relative;font-size:clamp(70px,16vw,128px);line-height:1;animation:drop 1.1s cubic-bezier(.3,1.5,.5,1) .7s both,tpulse 2.4s ease-in-out 2s infinite;filter:drop-shadow(0 0 28px rgba(255,200,60,.9)) drop-shadow(0 12px 14px rgba(0,0,0,.6))}
.vtrophy svg{width:clamp(84px,18vw,140px);height:auto;display:block}
.vtrophy::before{content:"";position:absolute;left:50%;top:50%;width:150%;height:150%;transform:translate(-50%,-50%);background:radial-gradient(circle,rgba(255,220,120,.55),transparent 65%);z-index:-1;animation:tpulse 2.4s ease-in-out infinite}
@keyframes drop{0%{opacity:0;transform:translateY(-70vh) scale(.5) rotate(-25deg)}60%{opacity:1}100%{opacity:1;transform:none}}
@keyframes tpulse{0%,100%{transform:scale(1)}50%{transform:scale(1.07)}}
.vtag{margin-top:6px;font-size:clamp(12px,3.2vw,18px);letter-spacing:.7em;padding-left:.7em;color:#ffe9a8;font-weight:700;animation:tagin 1s ease-out 1.5s both}
@keyframes tagin{from{opacity:0;letter-spacing:1.4em}to{opacity:1;letter-spacing:.7em}}
.vname{margin:8px 0 4px;font-size:clamp(34px,10vw,84px);font-weight:900;letter-spacing:.04em;line-height:1.05;max-width:100%;word-break:break-word}
.vname span{display:inline-block;background:linear-gradient(180deg,#fffbe0 0,#ffd54f 45%,#c98a00 62%,#ffe58a 100%);-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 3px 0 rgba(90,50,0,.65)) drop-shadow(0 0 18px rgba(255,190,50,.55));animation:letter .8s cubic-bezier(.2,1.4,.4,1) calc(1.9s + var(--i)*.07s) both}
.vname .sp{width:.3em}
@keyframes letter{from{opacity:0;transform:translateY(60px) scale(.3) rotateX(90deg);filter:blur(12px)}to{opacity:1;transform:none;filter:drop-shadow(0 3px 0 rgba(90,50,0,.65)) drop-shadow(0 0 18px rgba(255,190,50,.55))}}
.vsub{color:#cfd6ee;font-size:clamp(13px,3.4vw,17px);animation:tagin2 1s ease-out 3s both}
@keyframes tagin2{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
.podium{display:flex;align-items:flex-end;justify-content:center;gap:clamp(6px,2vw,16px);margin-top:26px}
.pcol{display:flex;flex-direction:column;align-items:center;justify-content:flex-end}
.pp{--fs:15px;font-size:var(--fs);display:flex;flex-direction:column;align-items:center;margin-bottom:6px;opacity:0;animation:ppin .7s cubic-bezier(.3,1.6,.5,1) calc(3.4s + var(--d)) both}
.pp svg{width:3.6em;height:5em;filter:drop-shadow(0 .3em .4em rgba(0,0,0,.6))}
.pp .pname{font-size:.8em;max-width:8em}
.pp.w{--fs:19px}
.pp.w .bob{animation:bob 1s ease-in-out infinite}
.pp .crown{width:2.2em;height:auto;margin-bottom:.45em;filter:drop-shadow(0 0 10px rgba(243,200,90,.9));animation:crown 2.4s ease-in-out infinite}
@keyframes crown{0%,100%{transform:translateY(0) rotate(-6deg)}50%{transform:translateY(-6px) rotate(6deg)}}
@keyframes ppin{from{opacity:0;transform:translateY(-120px) scale(.5)}to{opacity:1;transform:none}}
.blk{width:clamp(74px,21vw,128px);height:calc(var(--h)*1px);border-radius:10px 10px 0 0;display:flex;align-items:flex-start;justify-content:center;padding-top:8px;font-size:clamp(22px,6vw,34px);font-weight:900;color:rgba(0,0,0,.55);transform-origin:bottom;animation:rise .8s cubic-bezier(.2,1,.3,1) calc(2.9s + var(--d)) both;box-shadow:inset 0 3px 0 rgba(255,255,255,.55),0 10px 30px rgba(0,0,0,.5)}
.blk small{display:block;font-size:11px;font-weight:700;letter-spacing:1px;margin-top:4px}
.blk.r1{background:linear-gradient(180deg,#ffe98a,#e0a800)}
.blk.r2{background:linear-gradient(180deg,#f3f5fa,#9aa3b5)}
.blk.r3{background:linear-gradient(180deg,#f0b27a,#a8672d)}
.blk.r4{background:linear-gradient(180deg,#7f8aa3,#3d465a)}
@keyframes rise{from{transform:scaleY(0)}to{transform:scaleY(1)}}
.vbtns{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:28px;animation:tagin2 1s ease-out 5s both}
.vbtns button{width:auto;margin:0;padding:13px 26px}
.vbtns .ghost{background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.3)}
.vmute{position:fixed;top:calc(7vh + 10px);right:14px;z-index:5;padding:8px 12px;font-size:16px;border-radius:50%;background:rgba(0,0,0,.5)}
@media (max-height:820px){.vwrap{padding-top:8vh}.podium{margin-top:14px}.vbtns{margin-top:16px}.blk{height:calc(var(--h)*.7px)}}
@media (prefers-reduced-motion:reduce){.victory .rays{animation:none;opacity:1}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs>
  <linearGradient id="bl" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#d9f6ff"/><stop offset=".45" stop-color="#4dd0ff"/><stop offset="1" stop-color="#0a7bff"/></linearGradient>
  <linearGradient id="gold" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#fff6d6"/><stop offset=".35" stop-color="#f3dca0"/><stop offset=".6" stop-color="#d6b46a"/><stop offset=".85" stop-color="#9a762f"/><stop offset="1" stop-color="#e9cf8a"/></linearGradient>
</defs></svg>
<div class="app">
  <div class="brand" id="brand">
    <svg class="logo" viewBox="0 0 64 72" aria-hidden="true">
      <path d="M32 2.5 58.5 11.5v22.5C58.5 50.5 46.5 62.5 32 69.5 17.5 62.5 5.5 50.5 5.5 34V11.5z" fill="#0a1224" stroke="url(#bl)" stroke-width="2.6"/>
      <path d="M32 8 53 15.2v18.6c0 13.2-9.4 23-21 29-11.6-6-21-15.8-21-29V15.2z" fill="none" stroke="url(#bl)" stroke-width=".9" opacity=".55"/>
      <path d="M32 14.5l2.6 5.3 5.8.8-4.2 4.1 1 5.8-5.2-2.7-5.2 2.7 1-5.8-4.2-4.1 5.8-.8z" fill="url(#bl)"/>
      <path d="M19 36.5l13 8.5 13-8.5M19 45l13 8.5L45 45" fill="none" stroke="url(#bl)" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
    <div class="wm"><span class="w1">SECURITY</span><span class="w2"><i></i><b>QUIZ</b><i></i></span></div>
  </div>
  <div class="sub" id="subt">COURS VERS LA CASE 25</div>

  <!-- ACCUEIL -->
  <div id="setup" class="card">
    <label style="margin-top:0">NOMBRE DE JOUEURS</label>
    <div class="row" id="nbBtns"></div>
    <div id="names"></div>
    <div class="legend" id="legend"></div>
    <p class="note">Tout le monde part de la <b>case 1</b>. À ton tour, choisis un niveau :<br>
      <b>Niveau 1 = +1 case · Niveau 2 = +2 cases · Niveau 3 = +3 cases</b>.<br>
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

<div id="victory" class="victory hidden"></div>
<div id="modal" class="modal hidden"><div class="box" id="box"></div></div>

<script>
/* ============ ICÔNES (SVG, aucun emoji) ============ */
const ICONS = {
  pompier: '<path d="M12 2.5c.7 3.2-1.3 4.7-2.8 6.6C7.8 10.8 7 12.3 7 14.3a5 5 0 0 0 10 0c0-2.2-1-3.6-2.1-5-.3 1.4-1 2.2-1.9 2.5.6-3-.2-6.6-1-9.3z"/><path d="M12 19.2c-1.5 0-2.6-1.1-2.6-2.6 0-1.4.9-2.1 1.7-3 .3.9.8 1.4 1.4 1.6.5-.5.8-1.1.9-1.9.7.8 1.2 1.7 1.2 3.2 0 1.5-1.2 2.7-2.6 2.7z"/>',
  police:  '<circle cx="12" cy="12" r="9.5"/><path transform="translate(4.6 4.4) scale(.62)" d="M12 2.5l2.7 5.6 6.1.9-4.4 4.3 1 6.1L12 16.5l-5.4 2.9 1-6.1-4.4-4.3 6.1-.9z"/>',
  armee:   '<path d="M3.5 15.2C3.5 9 7.3 5 12 5s8.5 4 8.5 10.2z"/><path d="M2.2 15.2h19.6c0 1.6-1 2.6-2.6 2.6H4.8c-1.6 0-2.6-1-2.6-2.6zM12 8.2l.9 1.8 2 .3-1.5 1.4.4 2-1.8-1-1.8 1 .4-2L9.1 10.3l2-.3z"/>',
  gendarm: '<circle cx="12" cy="14.5" r="6.3"/><path d="M5.7 14.5h12.6M12 8.2v12.6M9.6 5.6h4.8V8H9.6z"/><path d="M12 5.4c-1.9-1-1.9-3.1 0-4.2 1.9 1.1 1.9 3.2 0 4.2z"/>',
  prive:   '<rect x="5" y="10.5" width="14" height="10" rx="2.2"/><path d="M8 10.5V7.6a4 4 0 0 1 8 0v2.9M12 14.6a1.4 1.4 0 1 0 .01 0M12 16v2.2"/>',
  depart:  '<path d="M6 21.5V3M6 4h11.5l-2.7 4.2 2.7 4.3H6"/>',
  arrivee: '<path d="M7.5 3.8h9v5.4a4.5 4.5 0 0 1-9 0zM7.5 6H4.3a3.2 3.2 0 0 0 3.4 4.3M16.5 6h3.2a3.2 3.2 0 0 1-3.4 4.3M12 13.8v3.4M9.4 17.2h5.2v3.3H9.4zM8 20.5h8"/>',
  ok:      '<circle cx="12" cy="12" r="9.5"/><path d="M7.5 12.4l3.1 3.1 6-6.4"/>',
  ko:      '<circle cx="12" cy="12" r="9.5"/><path d="M8.6 8.6l6.8 6.8M15.4 8.6l-6.8 6.8"/>',
  time:    '<circle cx="12" cy="13" r="8"/><path d="M12 8.6V13l3 2M9.5 2.8h5"/>',
  sndOn:   '<path d="M4 9.5v5h3.8l5 4V5.5l-5 4z"/><path d="M16.2 9.2a4 4 0 0 1 0 5.6M18.8 6.6a7.6 7.6 0 0 1 0 10.8"/>',
  sndOff:  '<path d="M4 9.5v5h3.8l5 4V5.5l-5 4z"/><path d="M16.5 9.5l5 5M21.5 9.5l-5 5"/>'
};
function ico(k,cls){return `<svg class="ico ${cls||''}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">${ICONS[k]}</svg>`}
const TROPHY_SVG=`<svg viewBox="0 0 64 64" aria-hidden="true"><path d="M16 14H8c0 10 4 15.5 12 18M48 14h8c0 10-4 15.5-12 18" fill="none" stroke="url(#gold)" stroke-width="3.2" stroke-linecap="round"/><path d="M15 6h34v15c0 11-7.5 19-17 19S15 32 15 21z" fill="url(#gold)"/><path d="M20 9.5h4.5V21c0 6.5 2.2 10.4 5.7 13.4C23.6 32.4 20 27 20 20z" fill="#fff" opacity=".4"/><path d="M32 13.2l2.3 4.8 5.2.7-3.8 3.7.9 5.2-4.6-2.5-4.6 2.5.9-5.2-3.8-3.7 5.2-.7z" fill="#7a5a14" opacity=".55"/><path d="M28 39.5h8V48h-8z" fill="url(#gold)"/><path d="M22 47.5h20v4.5H22z" fill="url(#gold)"/><path d="M17 52h30v6.5H17z" fill="url(#gold)"/><path d="M17 52h30" stroke="#fff" stroke-opacity=".5" stroke-width="1"/></svg>`;
const CROWN_SVG=`<svg class="crown" viewBox="0 0 48 32" aria-hidden="true"><path d="M3 27 1 7l12 10L24 2l11 15L47 7l-2 20z" fill="url(#gold)"/><path d="M3 27.5h42v4H3z" fill="url(#gold)"/><circle cx="24" cy="12" r="2" fill="#7a5a14" opacity=".6"/></svg>`;

/* ============ THÈMES ============ */
const THEMES = [
  {id:'pompier', name:'Pompiers',          color:'#e53935'},
  {id:'police',  name:'Police',            color:'#1a3a8f'},
  {id:'armee',   name:'Armée',             color:'#2e7d32'},
  {id:'gendarm', name:'Gendarmerie',       color:'#4fc3f7'},
  {id:'prive',   name:'Sécurité privée',   color:'#37474f'},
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
      // TTMC Gendarmerie mobile
      {q:"Combien y a-t-il d'escadrons dans la gendarmerie mobile ?",
       answer:"109", alt:["109 escadrons"]},
      // TTMC Missions de la Gendarmerie
      {q:"Quelles sont les grandes missions de la Gendarmerie nationale ?",
       answer:"Sécurité intérieure et missions militaires",
       alt:["Police administrative, police judiciaire et missions militaires","Sécurité intérieure et défense","Missions de sécurité intérieure et missions militaires","Police judiciaire, police administrative, missions militaires"]}, // À VÉRIFIER avec ton cours
      // TTMC Histoire
      {q:"À quelle date a été créée la Gendarmerie nationale ?",
       answer:"1791", alt:["16 février 1791","Le 16 février 1791","En 1791"]},
      // TTMC Garde républicaine
      {q:"À quelle grande force appartient la Garde républicaine ?",
       answer:"La Gendarmerie nationale", alt:["Gendarmerie nationale","Gendarmerie","À la Gendarmerie nationale"]},
      // TTMC Sécurité routière
      {q:"Quelle unité est chargée de réaliser des contrôles routiers sur les grands axes ?",
       answer:"L'EDSR", alt:["EDSR","Escadron départemental de sécurité routière","Les escadrons départementaux de sécurité routière","Escadron de sécurité routière"]}, // À VÉRIFIER avec ton cours
      // TTMC Unités d'élite
      {q:"Que veut dire l'acronyme GIGN ?",
       answer:"Groupe d'intervention de la Gendarmerie nationale", alt:["Groupement d'intervention de la Gendarmerie nationale"]}
    ],
    2: [
      {q:"Où est stationnée la gendarmerie mobile ?",
       answer:"En caserne", alt:["Casernes","Encasernée","Encasernement","En garnison","Dans des casernes"]},
      {q:"Quelles sont les missions de sécurité intérieure de la Gendarmerie nationale ?",
       answer:"Police administrative et police judiciaire",
       alt:["Police judiciaire et police administrative","Missions de police administrative et de police judiciaire","Prévention, maintien de l'ordre et police judiciaire"]}, // À VÉRIFIER avec ton cours
      {q:"Quel est le nom de l'ancienne Gendarmerie ?",
       answer:"La maréchaussée", alt:["Maréchaussée","La marechaussee"]},
      {q:"Quels sont les régiments de la Garde républicaine (et leur nombre) ?",
       answer:"2 régiments : le régiment de cavalerie et le régiment d'infanterie",
       alt:["2 régiments : cavalerie et infanterie","Deux régiments : infanterie et cavalerie","Régiment de cavalerie et régiment d'infanterie","Le régiment de cavalerie et le 1er régiment d'infanterie"]}, // À VÉRIFIER avec ton cours
      {q:"Quel est le rôle de l'EDSR ?",
       answer:"Prévenir et contrôler la sécurité routière",
       alt:["Sécurité routière","Faire respecter la sécurité routière","Prévention et contrôle sur les routes","Lutte contre l'insécurité routière","Escadron départemental de sécurité routière : prévention, contrôle et répression"]} // À VÉRIFIER avec ton cours
    ],
    3: [
      {q:"Quelle est la composition et la chaîne de commandement d'un escadron de gendarmerie mobile ?",
       answer:"1 peloton de soutien et 4 pelotons opérationnels, sous les ordres du commandant d'escadron, rattaché à un groupement puis à la région de gendarmerie",
       alt:["1 peloton de soutien et 4 pelotons opérationnels","4 pelotons opérationnels et 1 peloton de soutien","Commandant d'escadron, groupement de gendarmerie mobile, région de gendarmerie"]},
      {q:"Quelle était la couleur prédominante de l'uniforme de la maréchaussée ?",
       answer:"Bleu", alt:["Le bleu","Bleu foncé","Bleu de roi"]},
      {q:"Pour qui la Garde républicaine accomplit-elle ses missions ?",
       answer:"Les plus hautes autorités de l'État",
       alt:["Les hautes autorités de l'État","Le Président de la République et les plus hautes autorités de l'État","Président de la République, Premier ministre, Assemblée nationale et Sénat","Les institutions de la République"]},
      {q:"Quelles sont les principales missions de la gendarmerie en matière de sécurité routière ?",
       answer:"Prévention, contrôle et répression des infractions, et intervention sur les accidents",
       alt:["Prévention, contrôle et répression","Prévention, contrôle, répression","Prévenir, contrôler et sanctionner","Prévention, contrôle, répression et gestion des accidents"]} // À VÉRIFIER avec ton cours
    ]
  },
  prive:   {
    1: [
      // TTMC CNAPS
      {q:"Que veut dire l'acronyme CNAPS ?",
       answer:"Conseil national des activités privées de sécurité",
       alt:["Le Conseil national des activités privées de sécurité"]}
    ],
    2: [
      {q:"Le CNAPS a-t-il un directeur ou un gérant ?",
       answer:"Un directeur", alt:["Directeur","Il a un directeur","Le CNAPS a un directeur"]}
    ],
    3: [
      {q:"Quelles sont les missions du CNAPS ?",
       answer:"Police administrative, discipline, conseil et assistance à la profession",
       alt:["Police administrative, discipline et conseil","Police administrative, disciplinaire, conseil et assistance","Autoriser, contrôler et sanctionner","Délivrer les autorisations, contrôler et sanctionner","Autorisation, contrôle, discipline, conseil"]}
    ]
  }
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
function legendHTML(){return THEMES.map(t=>`<span class="tag"><span class="dot" style="background:${t.color}"></span>${ico(t.id)} ${t.name}</span>`).join('')}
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
  $('brand').classList.add('compact'); $('subt').classList.add('hidden');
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
    if(n===LAST) d.innerHTML=`<span class="num">25</span>${ico('arrivee','big')}<small>Arrivée</small>`;
    else if(n===1) d.innerHTML=`<span class="num">1</span>${ico(c.theme.id,'big')}<small>${c.theme.name}</small><span class="badge">DÉPART</span>`;
    else d.innerHTML=`<span class="num">${n}</span>${ico(c.theme.id,'big')}<small>${c.theme.name}</small>`;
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
      <div class="meta"><span>Case ${p.pos}/${LAST}</span><span>${p.good} réussie${p.good>1?'s':''}</span></div>
    </div>`).join('');
}
function renderTurn(){
  const p=players[current];
  $('turn').style.setProperty('--c',p.color);
  $('turn').innerHTML=`<div class="who">Au tour de <b>${esc(p.name)}</b> · case ${p.pos}</div>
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
      <span class="big">${l}</span>
      <span class="pips">${[1,2,3].map(i=>`<i class="${i<=l?'on':''}"></i>`).join('')}</span>
      <span class="lb">${LABELS[l]}</span>
      <span class="dest">+${steps} case${steps>1?'s':''}<small>${tgt===LAST?'Arrivée':'Case '+tgt}</small></span>
    </button>`}).join('');
  show(`<span class="theme" style="background:${t.color}">${ico(t.id)} ${t.name.toUpperCase()} · case ${p.pos}</span>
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
  show(`<span class="theme" style="background:${t.color}">${ico(t.id)} ${t.name.toUpperCase()} · Niveau ${level} · +${steps} case${steps>1?'s':''}</span>
    <div class="bar"><i id="tb"></i></div>
    <div class="q">${esc(q.q)}</div>
    <div id="af"><input type="text" id="ans" autocomplete="off" placeholder="Tape ta réponse ici…">
    <button class="primary" id="vb" type="button" style="margin-top:8px">VALIDER</button></div>
    <div id="fb"></div>`);
  const inp=$('ans'); inp.focus();
  const finish=(text)=>{
    if(done)return; done=true; clearInterval(timer);
    const ok=text!==null && isCorrect(text,q);
    inp.disabled=true; $('vb').classList.add('hidden');
    const fb=$('fb');
    const nx=document.createElement('button'); nx.className='primary';
    if(ok){
      p.good++;
      fb.innerHTML=`<div class="fb" style="color:#4cff88">${ico('ok')}<div>Bonne réponse<span class="sub">${tgt===LAST?"Tu fonces vers l'arrivée.":`Tu avances de ${steps} case${steps>1?'s':''}.`}</span></div></div>`;
      nx.textContent='AVANCER';
      nx.onclick=async()=>{
        nx.disabled=true; hide(); busy=true;
        await movePlayer(pi,tgt);
        busy=false;
        if(tgt===LAST){ win(pi); return; }
        nextTurn();
      };
    }else{
      fb.innerHTML=`<div class="fb" style="color:#ff6b6b">${ico(text===null?'time':'ko')}<div>${text===null?'Temps écoulé':'Mauvaise réponse'}<span class="sub">Tu restes sur la case ${p.pos}. Réponse attendue : <b>${esc(String(q.answer))}</b></span></div></div>`;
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
const VFX={raf:0,parts:[],rockets:[],confetti:[],timers:[],t0:0,on:false,mute:false,actx:null};
function vtone(freq,start,dur,type='triangle',vol=.16){
  const c=VFX.actx, o=c.createOscillator(), g=c.createGain();
  o.type=type; o.frequency.value=freq; o.connect(g); g.connect(c.destination);
  const t=c.currentTime+start;
  g.gain.setValueAtTime(0,t); g.gain.linearRampToValueAtTime(vol,t+.02);
  g.gain.exponentialRampToValueAtTime(.0001,t+dur); o.start(t); o.stop(t+dur+.05);
}
function fanfare(){
  if(VFX.mute)return;
  try{
    VFX.actx=VFX.actx||new (window.AudioContext||window.webkitAudioContext)();
    if(VFX.actx.state==='suspended')VFX.actx.resume();
    [[523.25,0,.2],[659.25,.2,.2],[783.99,.4,.2],[1046.5,.6,.55],[783.99,1.2,.16],[1046.5,1.38,1.3]]
      .forEach(([f,t,d])=>{vtone(f,t,d,'triangle',.18);vtone(f/2,t,d,'sine',.12)});
    [1318.5,1568,2093].forEach((f,i)=>vtone(f,1.38,1.4,'sine',.07-i*.01));
    VFX.timers.push(setTimeout(()=>{ if(VFX.on) vtone(130.8,0,1.6,'sine',.18) },1380));
  }catch(e){}
}
function boom(){
  if(VFX.mute||!VFX.actx)return;
  try{
    const c=VFX.actx, n=c.sampleRate*.35, buf=c.createBuffer(1,n,c.sampleRate), d=buf.getChannelData(0);
    for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/n,3);
    const src=c.createBufferSource(); src.buffer=buf;
    const f=c.createBiquadFilter(); f.type='lowpass'; f.frequency.value=500+Math.random()*500;
    const g=c.createGain(); g.gain.value=.22;
    src.connect(f); f.connect(g); g.connect(c.destination); src.start();
  }catch(e){}
}
function fxResize(cv){const r=window.devicePixelRatio||1; cv.width=innerWidth*r; cv.height=innerHeight*r; cv.getContext('2d').setTransform(r,0,0,r,0,0)}
function launchRocket(){
  const W=innerWidth,H=innerHeight;
  VFX.rockets.push({x:W*(.12+Math.random()*.76),y:H,vx:(Math.random()-.5)*1.2,vy:-(H*.016+Math.random()*3.2),hue:Math.floor(Math.random()*360),trail:[]});
}
function explode(x,y,hue){
  boom();
  const n=90+Math.floor(Math.random()*50), kind=Math.random();
  for(let i=0;i<n;i++){
    const a=Math.PI*2*i/n+Math.random()*.1;
    const sp=kind<.4 ? 4.2+Math.random()*.6 : 1.2+Math.random()*5; // anneau ou gerbe
    VFX.parts.push({x,y,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp,life:1,decay:.009+Math.random()*.012,
      hue:hue+(Math.random()*40-20),size:1.6+Math.random()*1.8,sparkle:Math.random()<.3});
  }
}
function spawnConfetti(n){
  const cols=['#ffd54f','#ff5252','#4fc3f7','#69f0ae','#f48fb1','#b39ddb','#ffab40','#fff'];
  for(let i=0;i<n;i++)VFX.confetti.push({x:Math.random()*innerWidth,y:-20-Math.random()*200,vx:(Math.random()-.5)*2,vy:2+Math.random()*3,
    w:6+Math.random()*7,h:10+Math.random()*9,r:Math.random()*6,vr:(Math.random()-.5)*.3,sw:Math.random()*6,c:cols[i%cols.length]});
}
function fxLoop(){
  if(!VFX.on)return;
  const cv=document.getElementById('fx'); if(!cv)return;
  const ctx=cv.getContext('2d'), H=innerHeight;
  ctx.globalCompositeOperation='destination-out'; ctx.fillStyle='rgba(0,0,0,.2)'; ctx.fillRect(0,0,innerWidth,H);
  ctx.globalCompositeOperation='lighter';
  VFX.rockets=VFX.rockets.filter(r=>{
    r.x+=r.vx; r.y+=r.vy; r.vy+=.045; r.trail.push([r.x,r.y]); if(r.trail.length>8)r.trail.shift();
    ctx.strokeStyle=`hsla(${r.hue},100%,75%,.9)`; ctx.lineWidth=2.2; ctx.beginPath();
    r.trail.forEach((p,i)=>i?ctx.lineTo(p[0],p[1]):ctx.moveTo(p[0],p[1])); ctx.stroke();
    if(r.vy>-1.3||r.y<H*.18){explode(r.x,r.y,r.hue);return false} return true;
  });
  VFX.parts=VFX.parts.filter(p=>{
    p.x+=p.vx; p.y+=p.vy; p.vy+=.045; p.vx*=.985; p.vy*=.985; p.life-=p.decay;
    if(p.life<=0)return false;
    const a=p.sparkle&&Math.random()<.4?1:p.life;
    ctx.fillStyle=`hsla(${p.hue},100%,${60+p.life*20}%,${a})`;
    ctx.beginPath(); ctx.arc(p.x,p.y,p.size*(.6+p.life*.6),0,6.283); ctx.fill(); return true;
  });
  const c2=document.getElementById('fx2').getContext('2d'); c2.clearRect(0,0,innerWidth,H);
  VFX.confetti=VFX.confetti.filter(c=>{
    c.y+=c.vy; c.x+=c.vx+Math.sin((c.y+c.sw*40)/45)*1.2; c.r+=c.vr;
    if(c.y>H+30)return false;
    c2.save(); c2.translate(c.x,c.y); c2.rotate(c.r); c2.scale(1,Math.cos(c.r*2.2));
    c2.fillStyle=c.c; c2.fillRect(-c.w/2,-c.h/2,c.w,c.h); c2.restore(); return true;
  });
  VFX.raf=requestAnimationFrame(fxLoop);
}
function stopVictory(){
  VFX.on=false; cancelAnimationFrame(VFX.raf);
  VFX.timers.forEach(t=>{clearTimeout(t);clearInterval(t)}); VFX.timers=[];
  VFX.parts=[];VFX.rockets=[];VFX.confetti=[];
  $('victory').classList.add('hidden'); $('victory').innerHTML='';
}
function toggleMute(){VFX.mute=!VFX.mute; $('vm').innerHTML=ico(VFX.mute?'sndOff':'sndOn')}
function win(pi){
  const w=players[pi];
  const ranking=[...players].sort((a,b)=>(b.pos-a.pos)||(b.good-a.good));
  // ordre d'affichage du podium : 2e, 1er, 3e, 4e
  const order={1:[0],2:[1,0],3:[1,0,2],4:[1,0,2,3]}[ranking.length].map(i=>ranking[i]);
  const heights=[150,108,80,58], delays=['.5s','.25s','0s','.75s'];
  const letters=[...w.name].map((ch,i)=>ch===' '?`<span class="sp" style="--i:${i}">&nbsp;</span>`:`<span style="--i:${i}">${esc(ch)}</span>`).join('');
  const cols=order.map(p=>{
    const r=ranking.indexOf(p), win=r===0;
    return `<div class="pcol">
      <div class="pp ${win?'w':''}" style="--c:${p.color};--d:${win?'1.1s':(r===1?'.6s':'.3s')}">${win?CROWN_SVG:''}<div class="bob"><div class="pname">${esc(p.name)}</div>${pawnSVG()}</div></div>
      <div class="blk r${r+1}" style="--h:${heights[r]};--d:${win?'.5s':(r===1?'.25s':'0s')}">${r+1}<small>CASE ${p.pos}</small></div>
    </div>`}).join('');
  const v=$('victory');
  v.innerHTML=`<div class="rays"></div><canvas id="fx"></canvas><canvas id="fx2"></canvas><div class="vig"></div><div class="bar-t"></div><div class="bar-b"></div>
    <button class="vmute" id="vm" onclick="toggleMute()" title="Son" aria-label="Son">${ico(VFX.mute?'sndOff':'sndOn')}</button>
    <div class="vwrap">
      <div class="vtrophy">${TROPHY_SVG}</div>
      <div class="vtag">VAINQUEUR</div>
      <div class="vname" style="--c:${w.color}">${letters}</div>
      <div class="vsub">Premier arrivé à la case 25 · ${w.good} bonne${w.good>1?'s':''} réponse${w.good>1?'s':''}</div>
      <div class="podium">${cols}</div>
      <div class="vbtns">
        <button class="primary" onclick="location.reload()">REJOUER</button>
        <button class="ghost" onclick="stopVictory()">Voir le plateau</button>
      </div>
    </div>`;
  v.classList.remove('hidden'); v.scrollTop=0;
  fxResize($('fx')); fxResize($('fx2'));
  VFX.on=true; VFX.t0=performance.now();
  fanfare();
  const calm=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
  // feux d'artifice : salves au début, puis rythme régulier
  [800,1100,1500,1800,2300,2700].forEach(t=>VFX.timers.push(setTimeout(()=>{if(VFX.on)launchRocket()},t)));
  VFX.timers.push(setTimeout(()=>{ if(!VFX.on)return; spawnConfetti(calm?30:140);
    VFX.timers.push(setInterval(()=>{ if(!VFX.on)return; launchRocket(); if(Math.random()<.5)launchRocket(); spawnConfetti(calm?3:12) },calm?1800:900)); },2800));
  VFX.timers.push(setTimeout(()=>{ if(VFX.on){ spawnConfetti(calm?20:120) } },1300));
  window.addEventListener('resize',()=>{if($('fx')&&VFX.on){fxResize($('fx'));fxResize($('fx2'))}});
  fxLoop();
}
</script>
</body>
</html>
