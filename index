<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<link rel="manifest" href="./manifest.json">
<meta name="theme-color" content="#070c18">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">
<meta name="apple-mobile-web-app-title" content="巔峰對決">
<link rel="icon" type="image/svg+xml" href="./icon.svg">
<link rel="apple-touch-icon" href="./icon.png">
<title>巔峰對決：投打對決棒球（含地獄特快車）</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow:wght@500;600;700;800&family=Noto+Sans+TC:wght@500;700;900&family=Graduate&family=Yellowtail&display=swap" rel="stylesheet">
<style>
/* VOICE 夜場轉播、冷靜俐落。IDEA 電視轉播的比分條與投打瞬間。PICTURE 捕手背後看出去的黃昏球場。
   COLOUR 深海軍藍底、霓虹青軌跡、轉播黃標記、球隊紅。TYPE Barlow 數字＋Noto Sans TC。LAYOUT 上方球場畫布，下方深色控制列。 */
:root{--ink:#0c1526;--panel:#111c33;--line:#26365a;--txt:#e9eef8;--sub:#9fb0cc;--yel:#f5c518;--cyan:#34e0e6;--red:#d7263d}
*{box-sizing:border-box;margin:0;padding:0;min-width:0}
html,body{height:100%;background:#070c18;color:var(--txt);font-family:"Barlow","Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui,sans-serif;overflow:hidden;-webkit-user-select:none;user-select:none}
#app{position:relative;display:flex;flex-direction:column;height:100%;max-width:1600px;margin:0 auto;background:#070c18}
#stage{position:relative;flex:0 0 auto;width:100%}
#cv{display:block;width:100%;touch-action:none;cursor:crosshair}
#decision{display:none;position:absolute;left:50%;bottom:16%;transform:translateX(-50%);background:rgba(8,12,24,.95);border-top:3px solid var(--yel);border-radius:4px;padding:12px 18px 14px;min-width:320px;box-shadow:0 10px 30px rgba(0,0,0,.5);z-index:5}
#decision .dq{font-size:16px;font-weight:700;margin-bottom:10px;text-align:center}
#decision .dq small{display:block;color:var(--sub);font-size:12px;font-weight:500;margin-top:3px}
#decision .row{justify-content:center}
#controls{position:absolute;left:0;right:0;bottom:0;z-index:4;display:flex;flex-wrap:wrap;align-items:center;align-content:flex-end;gap:6px;padding:14px 12px 8px;background:linear-gradient(rgba(5,9,20,0),rgba(5,9,20,.72) 45%);pointer-events:none}
#controls>*{pointer-events:auto}
#hint{text-shadow:0 1px 3px #000}
#hint{flex:1 1 220px;font-size:12.5px;line-height:1.45;color:var(--sub);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#hint b{color:var(--yel)}
.grp{display:none;flex-wrap:wrap;gap:5px;align-items:center}
button{font-family:inherit}
.grp button,#toolbar button,#tac button{background:rgba(8,12,24,.62);backdrop-filter:blur(3px);border:1px solid #24345a;color:var(--txt);border-radius:4px;padding:5px 10px;font-size:12.5px;font-weight:600;cursor:pointer;min-height:32px}
.grp button:hover,#toolbar button:hover,#tac button:hover{border-color:var(--yel)}
.grp button small,#tac button small{opacity:.55;margin-left:5px;font-size:11px;font-family:"Barlow",sans-serif}
.grp button.sel{background:var(--yel);color:#141000;border-color:var(--yel)}
.grp button.on,#tac button.on{border-color:var(--yel);color:var(--yel)}
.grp button:disabled,#toolbar button:disabled,#tac button:disabled{opacity:.3;cursor:default}
#swingBtn{width:88px;height:50px;border-radius:8px;background:var(--red);border-color:#ff5a6e;font-size:18px;font-weight:700;letter-spacing:3px;touch-action:none}
#toolbar{display:flex;gap:5px;flex-wrap:wrap;margin-left:auto}
#bTac{border-color:var(--yel)!important;color:var(--yel)!important}
#toolbar button.off{opacity:.45}
#tac{display:none;position:fixed;right:12px;bottom:60px;width:min(360px,calc(100vw - 24px));background:rgba(8,12,24,.97);border-top:3px solid var(--yel);border-radius:4px;padding:10px 12px 12px;z-index:8;box-shadow:0 12px 30px rgba(0,0,0,.55)}
#tac.show{display:block}
#tac .th{font-size:12px;color:var(--sub);margin:6px 0 5px;letter-spacing:1px}
#tac .tg{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px}
#tac button{text-align:left;min-height:38px}
@media (max-height:520px) and (orientation:landscape){#hint{display:none}#controls{padding:4px 8px;gap:5px}.grp button,#toolbar button{padding:3px 8px;min-height:28px}#swingBtn{height:42px}}
#overlay{position:fixed;inset:0;background:rgba(3,7,15,.82);display:none;align-items:flex-start;justify-content:center;overflow-y:auto;z-index:10;padding:18px 10px}
#overlay.show{display:flex}
.panel{width:100%;max-width:940px;background:linear-gradient(#121e37,#0b1428);border:1px solid var(--line);border-top:4px solid var(--yel);border-radius:10px;padding:18px 20px;box-shadow:0 24px 60px rgba(0,0,0,.6)}
.panel h1{font-size:30px;font-weight:700;line-height:1.1;margin-bottom:4px;text-wrap:balance}
.panel h1 span{color:var(--yel)}
.panel .tag{font-size:13px;color:var(--sub);margin-bottom:10px}
.panel h3{font-size:14px;font-weight:700;margin:14px 0 6px;color:var(--cyan);letter-spacing:.5px}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.opt{background:#16223d;border:1px solid #2f4170;color:var(--txt);border-radius:6px;padding:7px 13px;cursor:pointer;font-size:14px;font-weight:600}
.opt:hover{border-color:var(--cyan)}
.opt.sel{background:var(--yel);color:#141000;border-color:var(--yel)}
.opt:disabled{opacity:.35;cursor:default}
.team{flex:1 1 200px;text-align:left;padding:10px 12px}
.team .tn{font-size:17px;font-weight:700;display:flex;align-items:center;gap:8px}
.team .tn i{display:inline-block;width:6px;height:20px;border-radius:2px}
.team .ts{font-size:12px;font-weight:500;margin-top:4px;line-height:1.5;opacity:.85}
.go{margin-top:16px;width:100%;padding:13px;font-size:20px;font-weight:700;letter-spacing:3px;border-radius:8px;border:none;background:var(--red);color:#fff;cursor:pointer;box-shadow:0 6px 18px rgba(215,38,61,.35)}
.go:hover{filter:brightness(1.1)}
.sec{width:100%;margin-top:10px;padding:11px}
.help{font-size:13px;line-height:1.75;margin-top:10px;background:#0b1326;border:1px solid var(--line);border-radius:8px;padding:10px 14px;color:var(--sub)}
.help b{color:var(--txt)}
.badge{display:inline-block;padding:5px 10px;border-radius:999px;border:1px solid var(--line);font-size:13px;color:var(--sub)}
.badge.on{border-color:var(--yel);color:var(--yel);background:rgba(245,197,24,.08)}
.scroll{overflow-x:auto}
table.ls{border-collapse:collapse;margin:8px 0;font-size:13px;width:100%}
table.ls th,table.ls td{border:1px solid var(--line);padding:4px 6px;text-align:center;white-space:nowrap}
table.ls th{background:#16223d;color:var(--sub);font-weight:600}
table.ls td.tm{text-align:left;font-weight:700}
table.ls tr.now td{background:#2a2410}
.lu{display:flex;flex-direction:column;gap:5px}
.lu div{display:flex;align-items:center;gap:6px;background:#0d1628;border:1px solid var(--line);border-radius:8px;padding:6px 9px;font-size:14px}
.lu div span{flex:1}
.lu button{background:#16223d;border:1px solid #2f4170;color:var(--txt);border-radius:6px;min-width:36px;height:32px;cursor:pointer;font-weight:700}
.ed input,.ed select,textarea{background:#0b1326;color:var(--txt);border:1px solid #2f4170;border-radius:6px;padding:4px;font-size:14px;font-family:inherit;width:100%}
textarea{min-height:140px;font-family:ui-monospace,monospace;font-size:12px}
.ed td{padding:2px}
input[type=range]{width:180px;accent-color:var(--yel)}
.cols{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,400px),1fr));gap:14px}
.tabs{display:flex;gap:6px;margin:8px 0}
.log{background:#0b1326;border:1px solid var(--line);border-radius:8px;padding:8px 12px;max-height:50vh;overflow-y:auto;font-size:14px;line-height:1.7}
.log h4{font-size:14px;color:var(--yel);margin-top:6px}
details.more{margin-top:14px;border:1px solid rgba(120,190,255,.25);border-radius:8px;padding:6px 12px 10px;background:rgba(10,18,36,.5)}details.more>summary{cursor:pointer;font-weight:700;color:#9fd0ff;padding:6px 0;list-style:none}details.more>summary::before{content:"▸ ";}details.more[open]>summary::before{content:"▾ ";}
.modes{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,230px),1fr));gap:10px}
.mgrp{background:#0d1628;border:1px solid var(--line);border-radius:8px;padding:9px 10px 10px}
.mgrp h4{font-size:12px;font-weight:600;color:var(--sub);letter-spacing:2px}
.opt.mode{display:block;width:100%;text-align:left;margin-top:6px;padding:8px 11px}
.opt.mode b{font-size:15px}.opt.mode small{display:block;font-size:12px;font-weight:500;opacity:.7;margin-top:2px;line-height:1.35}
.opt.mode.sel small{opacity:.85}
.panel h3 .n{display:inline-flex;align-items:center;justify-content:center;width:20px;height:20px;border-radius:50%;background:var(--cyan);color:var(--ink);font-size:12px;margin-right:7px;vertical-align:1px}
.panel h3:has(.n){margin-top:20px;padding-top:12px;border-top:1px solid rgba(38,54,90,.6)}
.panel h4.sub{font-size:12px;font-weight:600;color:var(--sub);margin:10px 0 5px;letter-spacing:1px}
.panel .row+.row{margin-top:8px}
.foot{margin-top:14px}
.gobar{position:sticky;bottom:-18px;margin:14px -20px -18px;padding:12px 20px 16px;background:linear-gradient(rgba(11,20,40,0),#0b1428 28%);border-radius:0 0 10px 10px;z-index:2}
.gobar .go{margin-top:0}.gobar:not(:has(button)){display:none}
body.touch #swingBtn{position:fixed;z-index:6;right:max(14px,env(safe-area-inset-right));bottom:calc(var(--ctrlH,56px) + 12px);width:92px;height:92px;border-radius:50%;font-size:19px;letter-spacing:2px;box-shadow:0 6px 18px rgba(215,38,61,.45),inset 0 -3px 0 rgba(0,0,0,.25);opacity:.92}
body.touch #swingBtn:active{transform:scale(.94);filter:brightness(1.15)}
@media (max-height:520px) and (orientation:landscape){body.touch #swingBtn{width:74px;height:74px;font-size:16px;bottom:calc(var(--ctrlH,40px) + 8px)}}

/* ===== 行動裝置：安全區、動態視窗高度、觸控熱區 ===== */
html,body{height:100%;height:100dvh;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent}
button,.opt,.go{touch-action:manipulation}
#controls{padding-bottom:calc(8px + env(safe-area-inset-bottom));padding-left:max(12px,env(safe-area-inset-left));padding-right:max(12px,env(safe-area-inset-right))}
body.touch .grp button small,body.touch #toolbar button small,body.touch #tac button small{display:none}
body.touch .grp button,body.touch #toolbar button,body.touch #tac button{min-height:44px;padding:6px 12px}
body.touch input,body.touch select,body.touch textarea{font-size:16px}
@media (max-height:520px) and (orientation:landscape){body.touch .grp button,body.touch #toolbar button{min-height:40px;padding:4px 10px}}
/* 觸控專用：揮棒副鈕、投球確認鈕、直屏觸控盤 */
#swPow,#swCon,#pitchGo,#pad{display:none}
body.touch #swPow,body.touch #swCon{position:fixed;z-index:6;width:58px;height:58px;border-radius:50%;border:2px solid rgba(255,255,255,.35);color:#fff;font:700 14px/1 "Noto Sans TC",sans-serif;background:rgba(8,12,24,.72);backdrop-filter:blur(3px);touch-action:none}
body.touch #swPow{right:calc(max(14px,env(safe-area-inset-right)) + 18px);bottom:calc(var(--ctrlH,56px) + 116px)}
body.touch #swCon{right:calc(max(14px,env(safe-area-inset-right)) + 104px);bottom:calc(var(--ctrlH,56px) + 30px)}
body.touch #swPow.on{background:#ff6b5a;border-color:#ffb0a6}body.touch #swCon.on{background:#2fb874;border-color:#9ff2b6}
body.touch #pitchGo{position:fixed;z-index:6;right:max(14px,env(safe-area-inset-right));bottom:calc(var(--ctrlH,56px) + 12px);width:96px;height:96px;border-radius:50%;border:none;background:var(--yel);color:#141000;font:800 20px/1 "Noto Sans TC",sans-serif;letter-spacing:2px;box-shadow:0 6px 18px rgba(245,197,24,.4);touch-action:none}
body.touch #pitchGo.meter{background:var(--red);color:#fff;box-shadow:0 6px 18px rgba(215,38,61,.45)}
body.touch.hand-L #swingBtn,body.touch.hand-L #pitchGo{right:auto;left:max(14px,env(safe-area-inset-left))}
body.touch.hand-L #swPow{right:auto;left:calc(max(14px,env(safe-area-inset-left)) + 18px)}
body.touch.hand-L #swCon{right:auto;left:calc(max(14px,env(safe-area-inset-left)) + 104px)}
#swingBtn.rip,#pitchGo.rip{animation:rip .32s ease-out}
@keyframes rip{0%{box-shadow:0 0 0 0 rgba(255,255,255,.75)}100%{box-shadow:0 0 0 26px rgba(255,255,255,0)}}
/* 直屏：畫布下方是觸控盤，左邊拖曳移動準心，右邊是大按鈕 */
body.touch.portrait #pad{display:block;position:fixed;left:0;right:0;top:var(--padTop,60vh);bottom:var(--ctrlH,56px);z-index:3;background:linear-gradient(#0a1124,#070c18);border-top:1px solid #1d2a48;touch-action:none}
#pad .zone{position:absolute;left:max(10px,env(safe-area-inset-left));top:10px;bottom:10px;width:58%;border:1px dashed rgba(120,170,255,.28);border-radius:14px;display:flex;align-items:center;justify-content:center;color:rgba(160,190,240,.55);font:600 13px "Noto Sans TC",sans-serif;text-align:center;line-height:1.6}
body.hand-L #pad .zone{left:auto;right:max(10px,env(safe-area-inset-right))}
/* iPad／橫屏觸控：球種改成右側直排，拇指好按 */
@media (orientation:landscape){body.touch #pitchBtns{position:fixed;z-index:6;right:calc(max(14px,env(safe-area-inset-right)) + 112px);top:50%;transform:translateY(-50%);flex-direction:column;gap:8px}
 body.touch #pitchBtns button{min-width:86px;background:rgba(8,12,24,.78)}
 body.touch #pitchBtns button.sel{background:var(--yel);color:#141000;border-color:var(--yel)}
 body.touch.hand-L #pitchBtns{right:auto;left:calc(max(14px,env(safe-area-inset-left)) + 112px)}}
/* 雙人對坐快速交接 */
#handoffLite{display:none;position:fixed;inset:0;z-index:9;background:rgba(3,7,15,.72);align-items:center;justify-content:center;flex-direction:column;gap:28vh;color:#fff;font:800 22px "Noto Sans TC",sans-serif;text-align:center}
#handoffLite.show{display:flex}#handoffLite .flip{transform:rotate(180deg);opacity:.85}
#handoffLite small{display:block;font:600 14px "Noto Sans TC",sans-serif;color:var(--sub);margin-top:6px}
</style>
</head>
<body>
<div id="app">
  <div id="stage"><canvas id="cv"></canvas><div id="decision"></div></div>
  <div id="controls">
    <div id="hint">載入中…</div>
    <div id="pitchPanel" class="grp"><span id="pitchBtns" class="row"></span><button id="bFull">全力<small>Shift</small></button><button id="bCall">套用暗號<small>U</small></button><button id="bCallNew">換暗號<small>⇧U</small></button><button id="bCancel">取消<small>Esc</small></button></div>
    <div id="batPanel" class="grp"><button id="swingBtn">揮棒</button><button id="bMode">一般<small>X</small></button><button id="bGuessQ" style="display:none">不猜</button></div>
    <div id="toolbar">
      <button id="bChal" style="display:none;border-color:#34e0e6;color:#34e0e6">挑戰</button>
      <button id="bTac">戰術 ▾</button>
      <button id="bBox">記分板</button>
      <button id="bRe" style="display:none">再來一次</button>
      <button id="bBpEnd" style="display:none;border-color:var(--yel);color:var(--yel)">結束練習</button>
      <button id="bTun" title="共軌重播（O）">共軌<small>O</small></button>
      <button id="bPause">暫停</button>
      <button id="bSnd">音效</button>
      <button id="bMenu">選單</button>
    </div>
  </div>
</div>
<div id="tac">
  <div class="th" id="thBat">打擊</div><div class="tg" id="tacBat"><button id="bGuess">猜球<small>G</small></button><button id="bBunt">短打<small>B</small></button><button id="bSteal">盜壘<small>R</small></button><button id="bLead">大離壘<small>T</small></button><button id="bBench">代打／代跑<small>N</small></button></div>
  <div class="th" id="thPit">投手與守備</div><div class="tg" id="tacPit"><button id="bPick">牽制<small>K</small></button><button id="bIBB">故意四壞<small>I</small></button><button id="bAlign">佈陣<small>L</small></button><button id="bPen">換投</button><button id="bHot" data-keep="1">冷熱區<small>H</small></button></div>
  <div class="th">顯示</div><div class="tg"><button id="bZone" data-keep="1">好球帶框<small>Z</small></button><button id="bTacClose">關閉</button></div>
</div>
<div id="overlay"></div>
<button id="swPow">強振</button><button id="swCon">巧打</button><button id="pitchGo">投球</button>
<div id="pad"><div class="zone" id="padZone">在這裡拖曳<br>移動準心</div></div>
<div id="handoffLite"><div class="flip" id="hlTop"></div><div id="hlBot"></div></div>
<script>
'use strict';
/* 局數換算：把「9 局制的第 k 局」對應到目前賽制（3 局、6 局…） */
function inn9(k){const N=(typeof G!=='undefined'&&G&&G.N)||9;return Math.max(1,Math.round(N*k/9));}
/* ================= 工具與儲存 ================= */
const $=s=>document.querySelector(s);
const rnd=(a,b)=>a+Math.random()*(b-a);
const clamp=(v,a,b)=>v<a?a:v>b?b:v;
const lerp=(a,b,t)=>a+(b-a)*t;
const ease=t=>t<.5?2*t*t:1-Math.pow(-2*t+2,2)/2;
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
function gauss(){let u=0,v=0;while(!u)u=Math.random();while(!v)v=Math.random();return Math.sqrt(-2*Math.log(u))*Math.cos(2*Math.PI*v);}
const FONT='"Barlow","Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui,sans-serif';
const LS={get(k,d){try{const v=localStorage.getItem(k);return v?JSON.parse(v):d;}catch(e){return d;}},set(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}},del(k){try{localStorage.removeItem(k);}catch(e){}}};
function fenceDist(a){return PARK.l+(PARK.c-PARK.l)*(1-Math.min(Math.abs(a),45)/45);}
function wallDist(a){const b=Math.abs(a);return b<=45?fenceDist(a):lerp(PARK.l,24,(b-45)/45);}
function P(n,pos,bat,con,pow,eye,spd){return {n,pos,bat,con,pow,eye,spd};}
function PI(n,hand,slot,role,ctl,stuff,sta,ars){return {n,hand,slot,role,ctl,stuff,sta,ars};}
/* ================= 名單（能力值為估計值，可在「編輯名單」修改或匯入 JSON） ================= */
const DEFAULT_TEAMS=[
{id:'cpbl',name:'中職明星隊',abbr:'CPBL',color:'#0b4ea2',trim:'#e4002b',
 lineup:[P('陳傑憲','CF','L',90,58,88,80),P('江坤宇','SS','R',84,52,80,75),P('林立','2B','R',86,74,78,72),
  P('吉力吉撈·鞏冠','1B','R',74,93,66,45),P('林安可','RF','L',78,88,72,60),P('王柏融','LF','L',80,72,76,55),
  P('張育成','3B','R',72,80,76,58),P('朱育賢','DH','L',70,85,68,40),P('高宇杰','C','R',70,55,70,45)],
 pitchers:[PI('黃子鵬','R','sub','SP',86,.98,100,[['SI',138],['FF',140],['SL',123],['CH',127]]),
  PI('吳哲源','R','over','SP',80,1.0,95,[['FF',148],['SL',134],['FS',136],['CU',120]]),
  PI('陳冠宇','L','over','RP',82,.97,35,[['FF',143],['SL',130],['CH',128],['CU',115]]),
  PI('曾峻岳','R','over','RP',72,1.07,25,[['FF',155],['SL',140],['FS',140]]),
  PI('徐若熙','R','over','SP',78,1.08,95,[['FF',156],['SL',135],['CH',132],['CU',118]]),
  PI('林昱珉','L','over','SP',82,1.02,90,[['FF',147],['CU',120],['SL',130],['CH',130]]),
  PI('李振昌','R','side','RP',74,1.03,30,[['SI',148],['SL',128],['FS',134]]),
  PI('張奕','R','over','SP',78,1.03,95,[['FF',148],['SL',132],['FS',134],['CU',118]]),
  PI('王彥程','L','over','SP',80,1.0,90,[['FF',143],['CH',128],['SL',130],['CU',114]]),
  PI('鄭浩均','R','over','CL',76,1.04,25,[['FF',151],['FS',138],['SL',136]])]},
{id:'npb',name:'日職明星隊',abbr:'NPB',color:'#b0001e',trim:'#111111',
 lineup:[P('近本光司','CF','L',86,55,82,90),P('小園海斗','SS','L',82,58,74,74),P('近藤健介','LF','L',88,70,94,50),
  P('佐藤輝明','3B','L',74,94,70,65),P('山川穗高','1B','R',70,92,76,35),P('森下翔太','RF','R',80,80,74,66),
  P('牧秀悟','2B','R',84,80,70,55),P('柳田悠岐','DH','L',80,86,84,50),P('坂倉將吾','C','L',78,66,76,45)],
 pitchers:[PI('伊藤大海','R','over','SP',86,1.05,100,[['FF',149],['SL',135],['FS',137],['CU',118],['FC',142]]),
  PI('才木浩人','R','over','SP',82,1.07,95,[['FF',153],['FS',140],['SL',132],['CU',120]]),
  PI('古林睿煬','R','over','SP',78,1.06,90,[['FF',155],['FS',140],['SL',135],['CU',122]]),
  PI('宮城大彌','L','over','SP',84,1.03,95,[['FF',147],['SL',128],['FS',133],['CU',105]]),
  PI('松山晉也','R','over','RP',74,1.10,25,[['FF',156],['FS',145]]),
  PI('戶鄉翔征','R','over','SP',84,1.06,100,[['FF',151],['FS',137],['SL',131],['CU',115]]),
  PI('平良海馬','R','over','RP',74,1.11,30,[['FF',158],['SL',140],['FS',145]]),
  PI('村上頌樹','R','over','SP',90,1.02,100,[['FF',146],['CH',130],['SL',132],['CU',115],['FC',140]]),
  PI('髙橋宏斗','R','over','SP',84,1.1,95,[['FF',155],['FS',143],['SL',135],['CU',122]]),
  PI('大勢','R','over','CL',75,1.10,25,[['FF',157],['FS',146],['SL',138]])]},
{id:'mlb',name:'美職明星隊',abbr:'MLB',color:'#0a2240',trim:'#bf0d3e',
 lineup:[P('大谷翔平','DH','L',88,98,88,85),P('貝茲','2B','R',86,72,88,75),P('賈吉','RF','R',84,99,95,55),
  P('索托','LF','L',86,90,99,50),P('拉米瑞茲','3B','S',84,82,86,80),P('羅利','C','S',68,96,74,40),
  P('小威特','SS','R',88,80,74,96),P('佛里曼','1B','L',88,74,86,45),P('羅德里奎茲','CF','R',78,80,66,88)],
 pitchers:[PI('史庫柏','L','over','SP',90,1.12,100,[['FF',156],['CH',142],['SL',143],['SI',155]]),
  PI('史基恩斯','R','over','SP',88,1.14,95,[['FF',159],['FS',151],['SW',140],['CU',134],['CH',141]]),
  PI('山本由伸','R','over','SP',88,1.10,95,[['FF',154],['FS',146],['CU',124],['FC',147]]),
  PI('米勒','R','over','RP',72,1.16,25,[['FF',163],['SL',145]]),
  PI('Zack Wheeler','R','over','SP',86,1.07,100,[['FF',154],['SI',153],['SW',134],['FS',137],['CU',125]]),
  PI('Chris Sale','L','over','SP',87,1.08,95,[['FF',151],['SL',129],['CH',140]]),
  PI('Emmanuel Clase','R','over','RP',85,1.1,30,[['FC',161],['SL',147]]),
  PI('Logan Webb','R','over','SP',88,1.02,100,[['SI',149],['CH',138],['SW',134],['FF',148]]),
  PI('Josh Hader','L','side','RP',74,1.1,25,[['FF',153],['SL',135],['CH',140]]),
  PI('狄亞茲','R','over','CL',76,1.12,25,[['FF',158],['SL',146]])]},
{id:'lgd',name:'傳奇明星隊',abbr:'LGD',color:'#8a6a1c',trim:'#1a1a1a',
 lineup:[P('鈴木一朗','RF','L',96,62,80,95),P('Derek Jeter','SS','R',92,66,76,78),P('Ken Griffey Jr.','CF','L',86,95,82,80),
  P('Albert Pujols','1B','R',92,95,90,40),P('David Ortiz','DH','L',86,96,88,30),P('松井秀喜','LF','L',84,90,88,45),
  P('彭政閔','3B','R',92,72,92,55),P('Mike Piazza','C','R',88,90,80,30),P('Roberto Alomar','2B','S',90,68,82,82)],
 pitchers:[PI('王建民','R','over','SP',84,1.06,100,[['SI',150],['SL',135],['CH',132]]),
  PI('野茂英雄','R','over','SP',74,1.10,95,[['FF',146],['FS',136],['CU',118]]),
  PI('Randy Johnson','L','side','SP',80,1.15,100,[['FF',156],['SL',142],['FS',138]]),
  PI('郭泓志','L','over','RP',66,1.12,25,[['FF',153],['SL',140],['CU',122]]),
  PI('郭泰源','R','over','SP',82,1.1,100,[['FF',158],['SL',140],['FS',138]]),
  PI('Pedro Martínez','R','over','SP',88,1.12,100,[['FF',153],['CH',135],['CU',122],['FC',145]]),
  PI('Kim Byung-hyun','R','sub','RP',74,1.1,30,[['FF',148],['SL',125],['SI',143]]),
  PI('Clayton Kershaw','L','over','SP',92,1.1,100,[['FF',150],['SL',140],['CU',120]]),
  PI('Orlando Hernández','R','over','SP',80,1.04,95,[['FF',146],['SL',130],['CU',115],['CH',128]]),
  PI('Tim Lincecum','R','over','SP',78,1.1,95,[['FF',152],['CH',137],['CU',125],['SL',135]]),
  PI('Mariano Rivera','R','over','CL',96,1.12,30,[['FC',150],['FF',152]])]},
{id:'nxt',name:'美職新星隊',abbr:'NXT',color:'#0e6b4f',trim:'#f28c28',
 lineup:[P('Corbin Carroll','RF','L',80,78,80,98),P('Gunnar Henderson','SS','L',82,88,78,80),P('Junior Caminero','3B','R',80,94,68,55),
  P('Nick Kurtz','1B','L',80,92,88,45),P('James Wood','LF','L',78,90,84,72),P('Jackson Merrill','DH','L',84,80,70,70),
  P('Pete Crow-Armstrong','CF','L',76,82,60,95),P('Adley Rutschman','C','S',80,72,90,40),P('Jacob Wilson','2B','R',92,50,70,60)],
 pitchers:[PI('Garrett Crochet','L','over','SP',86,1.13,100,[['FF',158],['FC',147],['SW',136],['SI',156]]),
  PI('Hunter Greene','R','over','SP',78,1.14,95,[['FF',161],['SL',143],['FS',140]]),
  PI('Jacob Misiorowski','R','over','SP',70,1.16,90,[['FF',161],['SL',150],['CU',135]]),
  PI('Andrés Muñoz','R','over','RP',74,1.14,25,[['FF',158],['SL',144]]),
  PI('佐佐木朗希','R','over','SP',74,1.14,90,[['FF',160],['FS',145],['SL',138]]),
  PI('Chase Burns','R','over','SP',76,1.1,90,[['FF',159],['SL',143],['CH',140]]),
  PI('Jared Jones','R','over','SP',74,1.08,90,[['FF',157],['SL',145],['CU',128]]),
  PI('Bubba Chandler','R','over','SP',72,1.1,90,[['FF',159],['CH',142],['SL',140],['CU',128]]),
  PI('Jackson Jobe','R','over','SP',76,1.06,90,[['FF',155],['SL',140],['CH',139],['CU',126]]),
  PI('Jhoan Duran','R','over','CL',78,1.15,25,[['FF',162],['FS',156],['CU',136]])]},
{id:'cpl',name:'中職傳奇隊',abbr:'CPL',color:'#1f5c3a',trim:'#f0c419',
 lineup:[P('張建銘','CF','L',86,62,78,80),P('胡金龍','3B','R',90,70,80,62),P('林益全','1B','L',94,78,88,45),
  P('林智勝','SS','R',82,90,74,55),P('高國輝','LF','R',78,92,72,60),P('周思齊','RF','L',86,72,82,55),
  P('鄭兆行','DH','R',78,86,70,40),P('林泓育','C','R',84,76,78,35),P('陳鏞基','2B','R',82,64,72,68)],
 pitchers:[PI('陳偉殷','L','over','SP',88,1.06,100,[['FF',148],['SL',134],['CH',132],['CU',118]]),
  PI('潘威倫','R','over','SP',90,1.0,100,[['FF',145],['SL',132],['FS',134],['CU',118]]),
  PI('曹錦輝','R','over','SP',76,1.12,95,[['FF',155],['SL',138],['FS',138],['CU',122]]),
  PI('林英傑','L','over','SP',82,1.05,95,[['FF',147],['SL',133],['CH',128],['CU',116]]),
  PI('黃平洋','R','over','SP',86,1.04,100,[['FF',146],['SL',132],['CU',118],['FS',133]]),
  PI('胡智為','R','over','SP',80,1.04,95,[['FF',148],['SL',134],['CH',130],['CU',118]]),
  PI('倪福德','L','over','RP',78,1.03,30,[['FF',142],['SL',128],['CH',126]]),
  PI('陳鴻文','R','over','RP',72,1.08,25,[['FF',152],['SL',136],['FS',134]]),
  PI('宋家豪','R','over','RP',80,1.06,30,[['FF',148],['FS',136],['SL',133]]),
  PI('陳韻文','R','side','CL',82,1.05,25,[['SI',148],['SL',130],['FS',134]])]},
{id:'jpl',name:'日職傳奇隊',abbr:'JPL',color:'#1d2347',trim:'#d4a017',
 lineup:[P('青木宣親','LF','L',92,58,86,72),P('松井稼頭央','SS','S',84,74,72,92),P('長嶋茂雄','3B','R',90,84,80,65),
  P('王貞治','1B','L',86,99,96,45),P('落合博滿','DH','R',92,92,92,40),P('福留孝介','RF','L',84,80,90,60),
  P('井口資仁','2B','R',82,76,76,70),P('阿部慎之助','C','L',82,88,80,35),P('新庄剛志','CF','R',74,72,60,82)],
 pitchers:[PI('松坂大輔','R','over','SP',80,1.1,100,[['FF',153],['SL',136],['CU',120],['CH',134],['FC',145]]),
  PI('黑田博樹','R','over','SP',88,1.04,100,[['SI',149],['FS',137],['SL',134],['FF',150]]),
  PI('岩隈久志','R','over','SP',90,1.02,95,[['FF',144],['FS',132],['SL',128],['CU',112]]),
  PI('江川卓','R','over','SP',84,1.08,100,[['FF',150],['CU',120],['CH',128]]),
  PI('山本昌','L','over','SP',88,.98,95,[['FF',138],['CH',120],['CU',110],['SL',125]]),
  PI('江夏豐','L','over','SP',86,1.06,100,[['FF',148],['CU',120],['CH',128]]),
  PI('杉內俊哉','L','over','SP',88,1.04,95,[['FF',143],['SL',128],['CH',126],['CU',112]]),
  PI('藤川球兒','R','over','RP',84,1.12,30,[['FF',152],['FS',137],['CU',118]]),
  PI('上原浩治','R','over','RP',94,1.06,30,[['FF',142],['FS',130]]),
  PI('佐佐木主浩','R','over','CL',86,1.1,30,[['FF',148],['FS',138],['CU',118]])]},
{id:'hell_allstars',name:'地獄特快車',abbr:'HELL',color:'#141414',trim:'#d7263d',
 lineup:[
  {n:'逃逸外勞',num:44,pos:'CF',bat:'R',con:86,pow:62,eye:74,spd:99,tr:['speed','contact'],stance:'compact',load:'short',sig:'none'},
  {n:'柯比·布萊恩',num:24,pos:'RF',bat:'R',con:92,pow:94,eye:40,spd:88,tr:['clutch','power'],stance:'classic',load:'bigkick',sig:'griffey'},
  {n:'黃仁勳',num:99,pos:'1B',bat:'R',con:96,pow:82,eye:99,spd:65,tr:['eye','risp'],stance:'point',load:'short',sig:'ortiz'},
  {n:'麥克·泰森',num:97,pos:'DH',bat:'R',con:72,pow:98,eye:52,spd:85,tr:['power'],stance:'highhands',load:'bigkick',sig:'batflip'},
  {n:'史蒂芬·霍金',num:42,pos:'3B',bat:'L',con:86,pow:45,eye:99,spd:40,tr:['eye','contact'],stance:'crouch',load:'nostride',sig:'kneel'},
  {n:'海倫·凱勒',num:0,pos:'LF',bat:'R',con:88,pow:74,eye:40,spd:68,tr:['arm'],stance:'closed',load:'toe',sig:'ichiro'},
  {n:'威爾·史密斯',num:25,pos:'2B',bat:'R',con:90,pow:88,eye:66,spd:80,tr:['clutch'],stance:'open',load:'short',sig:'batflip'},
  {n:'Draymond Green',num:23,pos:'C',bat:'R',con:74,pow:72,eye:60,spd:78,tr:['arm','clutch'],stance:'wide',load:'bigkick',sig:'none'},
  {n:'O.J. 辛普森',num:32,pos:'SS',bat:'R',con:80,pow:74,eye:68,spd:96,tr:['speed'],stance:'wide',load:'short',sig:'none'}
 ],
 bench:[
  {n:'唐納·川普',num:45,pos:'1B',bat:'R',con:68,pow:90,eye:98,spd:42,tr:['power'],stance:'point',load:'nostride',sig:'ortiz'},
  {n:'麥可·傑克森',num:58,pos:'CF',bat:'L',con:84,pow:64,eye:88,spd:95,tr:['speed','contact'],stance:'tall',load:'toe',sig:'soto'},
  {n:'亞伯拉罕·林肯',num:16,pos:'3B',bat:'L',con:85,pow:80,eye:90,spd:64,tr:['eye','risp'],stance:'tall',load:'def',sig:'griffey'},
  {n:'約翰·甘迺迪',num:35,pos:'SS',bat:'R',con:82,pow:72,eye:42,spd:86,tr:['speed'],stance:'classic',load:'def',sig:'jeter'}
 ],
 pitchers:[
  {n:'P. Diddy',num:69,hand:'R',slot:'side',form:'threeq',prep:'quick',fin:'std',role:'SP',ctl:44,stuff:1.15,sta:95,ars:[['SL',142],['SW',138],['SI',149]],tr:['gyro']},
  {n:'奧本海默',num:45,hand:'R',slot:'over',form:'highover',prep:'hesitate',fin:'std',role:'SP',ctl:86,stuff:1.18,sta:105,ars:[['RF',162],['FK',145],['GY',148]],tr:['heater','ace']},
  {n:'金正恩',num:38,hand:'R',slot:'over',form:'tilt',prep:'highleg',fin:'falloff',role:'SP',ctl:48,stuff:1.16,sta:90,ars:[['RF',165],['FK',142],['FF',156]],tr:['heater']},
  {n:'阿道夫·希特勒',num:88,hand:'R',slot:'side',form:'slingshot',prep:'crossfire',fin:'falloff',role:'RP',ctl:42,stuff:1.12,sta:30,ars:[['SH',154],['SL',140],['FF',152]],tr:['heater']},
  {n:'習近平',num:11,hand:'R',slot:'over',form:'std',prep:'windup',fin:'std',role:'RP',ctl:88,stuff:1.12,sta:130,ars:[['SI',150],['CH',132],['FF',148]],tr:['ace']},
  {n:'奧薩瑪·賓拉登',num:11,hand:'L',slot:'side',form:'slingshot',prep:'glide',fin:'std',role:'CL',ctl:84,stuff:1.18,sta:30,ars:[['FF',160],['FS',148],['SL',144]],tr:['closer','heater']}
 ]}
];

/* ================= 球星特性、板凳、球場 ================= */
const TRAITS={
 contact:{n:'巧打職人',d:'打擊圈大 10%',k:'bat'},power:{n:'怪力',d:'擊球初速 +6',k:'bat'},eye:{n:'選球眼',d:'不太追打壞球，壞球區打擊圈稍大',k:'bat'},
 risp:{n:'得點圈之鬼',d:'二、三壘有人時力量 +10、擊球 +5',k:'bat'},clutch:{n:'大心臟',d:'8 局後比分接近時擊球、力量 +6',k:'bat'},
 speed:{n:'快腿',d:'盜壘 +12%，內野安打與多推進更容易',k:'run'},arm:{n:'雷射肩',d:'捕手：對手盜壘 -15%；外野：回傳阻殺 +12%',k:'def'},
 heater:{n:'火球',d:'直球 +3 km/h、尾勁更重',k:'pit'},closer:{n:'終結者霸氣',d:'第 9 局起球威 +10%',k:'pit'},
 ace:{n:'王牌',d:'得點圈有人時控球更穩',k:'pit'},gyro:{n:'魔球',d:'變化球尾勁 +8%',k:'pit'}};
const TRAIT_ASSIGN={'王貞治':['power','eye'],'長嶋茂雄':['clutch'],'落合博滿':['contact','eye'],'青木宣親':['contact'],'赤星憲廣':['speed'],'松井稼頭央':['speed'],'小笠原道大':['contact'],'古田敦也':['arm'],'新庄剛志':['arm'],
 '林益全':['contact'],'林智勝':['power'],'高國輝':['power'],'胡金龍':['contact','risp'],'張建銘':['speed'],'林哲瑄':['arm'],'Julio Franco':['contact'],'Jeff Bagwell':['power','eye'],'Bryce Harper':['power','eye'],'Fernando Tatis Jr.':['power','speed'],
 '細川成也':['power'],'源田壯亮':['speed'],'王威晨':['contact'],'曾子祐':['power'],'Dylan Crews':['speed'],
 'Clayton Kershaw':['ace','gyro'],'Orlando Hernández':['gyro'],'Tim Lincecum':['heater'],'Logan Webb':['ace'],'Josh Hader':['heater'],'村上頌樹':['ace'],'髙橋宏斗':['heater','gyro'],'陳偉殷':['ace'],'曹錦輝':['heater'],'潘威倫':['ace'],'陳韻文':['closer'],
 '松坂大輔':['gyro'],'黑田博樹':['ace'],'藤川球兒':['heater'],'上原浩治':['ace'],'佐佐木主浩':['closer','gyro'],'江夏豐':['ace'],'Bubba Chandler':['heater'],'張奕':['gyro'],'陳傑憲':['contact','eye'],'江坤宇':['contact'],'林立':['risp'],'吉力吉撈·鞏冠':['power'],'林安可':['power','clutch'],'王柏融':['risp'],'高宇杰':['arm'],
 '黃子鵬':['ace'],'吳哲源':['gyro'],'曾峻岳':['heater'],'鄭浩均':['closer'],
 '近本光司':['speed','contact'],'近藤健介':['eye','contact'],'佐藤輝明':['power'],'山川穗高':['power'],'森下翔太':['clutch'],'牧秀悟':['risp'],'坂倉將吾':['arm'],'柳田悠岐':['power'],
 '伊藤大海':['ace'],'才木浩人':['gyro'],'古林睿煬':['heater'],'宮城大彌':['gyro'],'松山晉也':['heater'],'大勢':['closer'],
 '大谷翔平':['power','speed'],'貝茲':['contact'],'賈吉':['power','eye'],'索托':['eye'],'拉米瑞茲':['clutch'],'羅利':['power','arm'],'小威特':['speed'],'佛里曼':['risp','contact'],'羅德里奎茲':['speed','arm'],
 '史庫柏':['ace'],'史基恩斯':['heater','gyro'],'山本由伸':['gyro'],'米勒':['heater'],'狄亞茲':['closer'],
 '林子偉':['contact'],'陳晨威':['speed'],'劉基鴻':['power'],'岳政華':['clutch'],'周東佑京':['speed'],'頓宮裕真':['power'],'中野拓夢':['contact'],'岡林勇希':['speed'],
 '史瓦伯':['power'],'德拉克魯茲':['speed','power'],'奧圖維':['contact','clutch'],'小葛雷諾':['power','risp'],
 
 
 '鈴木一朗':['contact','speed'],'Derek Jeter':['clutch'],'Ken Griffey Jr.':['power','arm'],'Albert Pujols':['power','risp'],'David Ortiz':['clutch','power'],'松井秀喜':['risp'],
 '彭政閔':['contact','eye'],'Mike Piazza':['power'],'Roberto Alomar':['contact'],'王建民':['gyro'],'野茂英雄':['gyro'],'Randy Johnson':['heater','ace'],'Mariano Rivera':['closer'],'郭泓志':['heater'],
 '陳金鋒':['power'],'Rickey Henderson':['speed','eye'],'Tony Gwynn':['contact'],
 'Corbin Carroll':['speed'],'Gunnar Henderson':['power'],'Junior Caminero':['power'],'Nick Kurtz':['eye'],'James Wood':['eye'],'Pete Crow-Armstrong':['speed','arm'],'Adley Rutschman':['eye'],
 'Jacob Wilson':['contact'],'Garrett Crochet':['ace'],'Hunter Greene':['heater'],'Jacob Misiorowski':['heater'],'Jhoan Duran':['closer'],'Andrés Muñoz':['heater'],'Jackson Chourio':['speed'],
 '陳冠宇':['gyro'],'徐若熙':['heater'],'林昱珉':['gyro'],'李振昌':['gyro'],'戶鄉翔征':['ace','gyro'],'平良海馬':['heater'],'Zack Wheeler':['heater','ace'],'Chris Sale':['ace','gyro'],'Emmanuel Clase':['closer','heater'],'郭泰源':['heater','gyro'],'Pedro Martínez':['ace','gyro'],'Kim Byung-hyun':['closer','gyro'],'佐佐木朗希':['heater','gyro'],'Chase Burns':['heater'],'Jared Jones':['heater']};
const BENCH_DEF={cpbl:[P('林子偉','SS','L',78,62,74,72),P('陳晨威','CF','L',72,48,70,92),P('劉基鴻','LF','R',70,80,62,55),P('岳政華','RF','L',76,60,72,70),P('王威晨','3B','L',82,58,80,60),P('曾子祐','SS','R',72,78,64,62)],
 npb:[P('周東佑京','CF','L',72,45,70,98),P('頓宮裕真','1B','R',72,86,68,35),P('中野拓夢','2B','L',84,45,76,78),P('岡林勇希','RF','L',80,50,72,85),P('細川成也','LF','R',76,86,70,55),P('源田壯亮','SS','L',80,40,76,80)],
 mlb:[P('史瓦伯','DH','L',70,96,90,40),P('德拉克魯茲','SS','S',72,85,66,99),P('奧圖維','2B','R',84,72,80,70),P('小葛雷諾','1B','R',86,92,84,40),P('Fernando Tatis Jr.','RF','R',80,90,76,85),P('Bryce Harper','1B','L',82,90,90,50)],
 lgd:[P('陳金鋒','LF','R',80,92,80,45),P('張泰山','3B','R',82,85,70,50),P('Rickey Henderson','LF','R',84,72,96,99),P('Tony Gwynn','RF','L',99,55,90,50),P('Julio Franco','DH','R',86,62,78,40),P('Jeff Bagwell','1B','R',86,90,90,60)],
 nxt:[P('Roman Anthony','LF','L',80,78,88,65),P('Jackson Chourio','CF','R',80,80,66,88),P('Wyatt Langford','RF','R',78,82,78,75),P('Ezequiel Tovar','SS','R',80,66,62,70),P('Kristian Campbell','2B','R',78,72,82,62),P('Dylan Crews','CF','R',76,74,72,82)],
 cpl:[P('張志豪','LF','L',80,74,74,60),P('王勝偉','SS','R',78,48,70,80),P('蔣智賢','RF','L',78,82,74,55),P('陳俊秀','1B','R',84,82,80,40),P('謝佳賢','LF','L',80,70,76,55),P('林哲瑄','CF','R',72,52,72,85)],
 jpl:[P('小笠原道大','1B','L',90,86,82,50),P('中村紀洋','3B','R',76,90,72,40),P('高橋由伸','RF','L',84,84,80,55),P('古田敦也','C','R',86,62,84,40),P('宮本慎也','SS','R',84,40,72,62),P('赤星憲廣','CF','L',80,30,74,99)]};
DEFAULT_TEAMS.forEach(t=>{if(!t.bench||!t.bench.length)t.bench=(BENCH_DEF[t.id]||[]).map(p=>({...p}));[...t.lineup,...t.bench,...t.pitchers].forEach(p=>{if(!p.tr||!p.tr.length)p.tr=(TRAIT_ASSIGN[p.n]||[]).slice();});});
const PARKS={std:{n:'標準球場',d:'兩翼 100 m、中外野 122 m，無風',l:100,c:122,key:'std'},
 short:{n:'打者天堂短牆球場',d:'兩翼 94 m、中外野 114 m，左外野 9 m 綠色怪物牆，容易出全壘打',l:94,c:114,key:'short',mon:true,retro:true},
 dome:{n:'大型巨蛋',d:'無風、人工草皮滾地球更快',l:100,c:122,dome:true,key:'dome'},
 sea:{n:'海風戶外球場',d:'每場隨機強順風或逆風',l:100,c:121,wind:true,key:'sea'}};
let PARK=PARKS.std;
/* 背號（只填我比較確定的；其餘可在編輯器補上）與體型 */
const NUM_ASSIGN={'徐若熙':18,'林昱珉':61,'李振昌':18,'戶鄉翔征':20,'平良海馬':61,'Zack Wheeler':45,'Chris Sale':51,'Emmanuel Clase':48,'郭泰源':18,'Pedro Martínez':45,'Kim Byung-hyun':49,'佐佐木朗希':11,'Chase Burns':26,'Jared Jones':37,'大谷翔平':17,'貝茲':50,'賈吉':99,'索托':22,'拉米瑞茲':11,'羅利':29,'小威特':7,'佛里曼':5,'羅德里奎茲':44,'史庫柏':29,'史基恩斯':30,'山本由伸':18,'狄亞茲':39,
 '史瓦伯':12,'德拉克魯茲':44,'奧圖維':27,'小葛雷諾':27,'近本光司':5,'佐藤輝明':8,'森下翔太':1,'牧秀悟':2,'近藤健介':3,'柳田悠岐':9,'伊藤大海':17,'宮城大彌':13,'大勢':15,
 '鈴木一朗':51,'Derek Jeter':2,'Ken Griffey Jr.':24,'Albert Pujols':5,'David Ortiz':34,'松井秀喜':55,'彭政閔':23,'Mike Piazza':31,'Roberto Alomar':12,'王建民':40,'Mariano Rivera':42,'野茂英雄':16,'陳金鋒':52,'Tony Gwynn':19,
 'Gunnar Henderson':2,'Corbin Carroll':7,'James Wood':29,'Pete Crow-Armstrong':4,'Adley Rutschman':35,'Jackson Merrill':3,'Hunter Greene':21,'Jhoan Duran':59,'Andrés Muñoz':75,'Jackson Chourio':11,'Wyatt Langford':36,'Ezequiel Tovar':14,'Junior Caminero':13};
/* 美職明星隊改用英文名（背號、特性先用中文名對應好再換） */
const EN_NAME={'大谷翔平':'Shohei Ohtani','貝茲':'Mookie Betts','賈吉':'Aaron Judge','索托':'Juan Soto','拉米瑞茲':'José Ramírez','羅利':'Cal Raleigh','小威特':'Bobby Witt Jr.','佛里曼':'Freddie Freeman',
 '羅德里奎茲':'Julio Rodríguez','史庫柏':'Tarik Skubal','史基恩斯':'Paul Skenes','山本由伸':'Yoshinobu Yamamoto','米勒':'Mason Miller','狄亞茲':'Edwin Díaz',
 '史瓦伯':'Kyle Schwarber','德拉克魯茲':'Elly De La Cruz','奧圖維':'Jose Altuve','小葛雷諾':'Vladimir Guerrero Jr.'};
const BUILD_ASSIGN={'Aaron Judge':[1.1,1.14],'Shohei Ohtani':[1.06,1.06],'吉力吉撈·鞏冠':[1.02,1.14],'山川穗高':[.98,1.15],'Kyle Schwarber':[1.0,1.13],'Jose Altuve':[.88,.95],'Vladimir Guerrero Jr.':[1.0,1.12],'Cal Raleigh':[1.02,1.1],
 'Randy Johnson':[1.15,1.0],'David Ortiz':[1.04,1.16],'Albert Pujols':[1.02,1.12],'Nick Kurtz':[1.06,1.08],'James Wood':[1.1,1.06],'Jacob Misiorowski':[1.12,.98],'Junior Caminero':[.98,1.08],'Derek Jeter':[1.03,.98],
 '佐佐木朗希':[1.07,.94],'Chris Sale':[1.09,.86],'Pedro Martínez':[.95,.9],'Emmanuel Clase':[1.0,1.02],'Zack Wheeler':[1.06,1.0],'Chase Burns':[1.03,1.05],'Jared Jones':[1.03,1.0],'平良海馬':[.94,1.1],'戶鄉翔征':[1.04,.96],'徐若熙':[1.0,.9],'林昱珉':[.98,.94],'李振昌':[.99,.95],'郭泰源':[.98,.93],'Kim Byung-hyun':[.93,.95],'陳冠宇':[.98,.95],'Mariano Rivera':[1.03,.94],'大勢':[1.04,1.02],'山本由伸':[.96,.94],'史基恩斯':[1.08,1.08],'米勒':[1.09,1.04]};
DEFAULT_TEAMS.forEach(t=>[...t.lineup,...t.bench,...t.pitchers].forEach(p=>{if(NUM_ASSIGN[p.n]!=null)p.num=NUM_ASSIGN[p.n];if(t.id==='mlb'&&EN_NAME[p.n])p.n=EN_NAME[p.n];}));
/* 投手設定表（Excel）：f 投球姿勢、p 準備節奏、s 出手角度、a 球種；os／oa 是舊版預設，用來判斷舊存檔有沒有被玩家改過 */
const XL_P={'黃子鵬':{f:'sub',p:'',s:'sub',a:'SI138,FF140,SL123,CH127',os:'sub',oa:'SI138,FF140,SL123,CH127'},
 '吳哲源':{f:'threeq',p:'pendulum',s:'over',a:'FF148,SL134,FS136,CU120',os:'over',oa:'FF148,SL134,FS136,CU120'},
 '陳冠宇':{f:'threeq',p:'crossfire',s:'over',a:'FF143,SV128,CH128,CU115',os:'over',oa:'FF143,SL130,CH128,CU115'},
 '曾峻岳':{f:'dropdrive',p:'stretch',s:'over',a:'RF155,SL140,FS140',os:'over',oa:'FF155,SL140,FS140'},
 '徐若熙':{f:'threeq',p:'quick',s:'over',a:'FF156,SL135,CH132,KC118',os:'over',oa:'FF156,SL135,CH132,CU118'},
 '林昱珉':{f:'threeq',p:'dropdrive',s:'over',a:'FF147,SV128,CH130,CU120',os:'over',oa:'FF147,CU120,SL130,CH130'},
 '李振昌':{f:'lowside',p:'stretch',s:'side',a:'SI148,SW128,FS134',os:'side',oa:'SI148,SL128,FS134'},
 '張奕':{f:'highover',p:'',s:'over',a:'FF148,SL132,FK134,CU118',os:'over',oa:'FF148,SL132,FS134,CU118'},
 '王彥程':{f:'threeq',p:'toetap',s:'over',a:'FF143,CH128,SL130,CU114',os:'over',oa:'FF143,CH128,SL130,CU114'},
 '鄭浩均':{f:'highover',p:'hesitate',s:'over',a:'FF151,FS138,KC124,SL136',os:'over',oa:'FF151,FS138,SL136'},
 '伊藤大海':{f:'threeq',p:'hesitate',s:'over',a:'FF149,SH145,SL135,FS137,EP90',os:'over',oa:'FF149,SL135,FS137,CU118,FC142'},
 '才木浩人':{f:'kneechin',p:'',s:'over',a:'RF153,FK140,SL132,KC120',os:'over',oa:'FF153,FS140,SL132,CU120'},
 '古林睿煬':{f:'highover',p:'longstride',s:'over',a:'RF155,FS140,SL135,CU122',os:'over',oa:'FF155,FS140,SL135,CU122'},
 '宮城大彌':{f:'threeq',p:'hesitate',s:'over',a:'FF147,SL128,CH130,EP98',os:'over',oa:'FF147,SL128,FS133,CU105'},
 '松山晉也':{f:'highover',p:'stretch',s:'over',a:'FF156,FK144',os:'over',oa:'FF156,FS145'},
 '戶鄉翔征':{f:'kneechin',p:'',s:'over',a:'FF151,FK137,SL131,CU115',os:'over',oa:'FF151,FS137,SL131,CU115'},
 '平良海馬':{f:'threeq',p:'quick',s:'over',a:'FF158,FC148,SL140,FS145',os:'over',oa:'FF158,SL140,FS145'},
 '村上頌樹':{f:'',p:'',s:'over',a:'FF146,FC140,CH130,SL132,CU115',os:'over',oa:'FF146,CH130,SL132,CU115,FC140'},
 '髙橋宏斗':{f:'dropdrive',p:'longstride',s:'over',a:'FF155,FS143,FC146,CU122',os:'over',oa:'FF155,FS143,SL135,CU122'},
 '大勢':{f:'lowside',p:'dangle',s:'side',a:'RF157,FS146,SL138',os:'over',oa:'FF157,FS146,SL138'},
 'Tarik Skubal':{f:'dropdrive',p:'',s:'over',a:'FF156,SI155,CH142,SL143',os:'over',oa:'FF156,CH142,SL143,SI155'},
 'Paul Skenes':{f:'longstride',p:'',s:'over',a:'FF159,SK151,SW140,CU134,CH141',os:'over',oa:'FF159,FS151,SW140,CU134,CH141'},
 'Yoshinobu Yamamoto':{f:'threeq',p:'glide',s:'over',a:'FF154,FS146,KC124,FC147',os:'over',oa:'FF154,FS146,CU124,FC147'},
 'Mason Miller':{f:'threeq',p:'quick',s:'over',a:'RF163,SL145',os:'over',oa:'FF163,SL145'},
 'Zack Wheeler':{f:'longstride',p:'',s:'over',a:'FF154,SI153,SW134,FS137,CU125',os:'over',oa:'FF154,SI153,SW134,FS137,CU125'},
 'Chris Sale':{f:'slingshot',p:'crossfire',s:'side',a:'FF151,SW129,CH140',os:'over',oa:'FF151,SL129,CH140'},
 'Emmanuel Clase':{f:'threeq',p:'quick',s:'over',a:'FC161,SL147',os:'over',oa:'FC161,SL147'},
 'Logan Webb':{f:'lowside',p:'stretch',s:'side',a:'SI149,CH138,SW134,FF148',os:'over',oa:'SI149,CH138,SW134,FF148'},
 'Josh Hader':{f:'slingshot',p:'crossfire',s:'side',a:'RF153,SL135,CH140',os:'side',oa:'FF153,SL135,CH140'},
 'Edwin Díaz':{f:'lowside',p:'stretch',s:'over',a:'FF158,SL146',os:'over',oa:'FF158,SL146'},
 '王建民':{f:'threeq',p:'',s:'over',a:'SI150,SL135,CH132,FS138',os:'over',oa:'SI150,SL135,CH132'},
 '野茂英雄':{f:'tornado',p:'',s:'over',a:'FF146,FK136,CU118',os:'over',oa:'FF146,FS136,CU118'},
 'Randy Johnson':{f:'slingshot',p:'crossfire',s:'side',a:'FF156,SW142,FS138',os:'side',oa:'FF156,SL142,FS138'},
 '郭泓志':{f:'dropdrive',p:'stretch',s:'over',a:'RF153,SL140,CU122',os:'over',oa:'FF153,SL140,CU122'},
 '郭泰源':{f:'tilt',p:'',s:'over',a:'FF158,SL140,SH148,FS138',os:'over',oa:'FF158,SL140,FS138'},
 'Pedro Martínez':{f:'dropdrive',p:'',s:'over',a:'FF153,CH135,SV124,FC145',os:'over',oa:'FF153,CH135,CU122,FC145'},
 'Kim Byung-hyun':{f:'sub',p:'stretch',s:'sub',a:'RF148,SW125,SI143',os:'sub',oa:'FF148,SL125,SI143'},
 'Clayton Kershaw':{f:'highover',p:'hesitate',s:'over',a:'FF150,SL140,KC119',os:'over',oa:'FF150,SL140,CU120'},
 'Orlando Hernández':{f:'kneechin',p:'',s:'over',a:'FF146,SL130,CU115,EP86',os:'over',oa:'FF146,SL130,CU115,CH128'},
 'Tim Lincecum':{f:'longstride',p:'dropdrive',s:'over',a:'FF152,CH137,KC125,SL135',os:'over',oa:'FF152,CH137,CU125,SL135'},
 'Mariano Rivera':{f:'rivera',p:'',s:'over',a:'FC150,FF152',os:'over',oa:'FC150,FF152'},
 'Garrett Crochet':{f:'slingshot',p:'crossfire',s:'side',a:'FF158,FC147,SW136,SI156',os:'over',oa:'FF158,FC147,SW136,SI156'},
 'Hunter Greene':{f:'highover',p:'longstride',s:'over',a:'RF161,SL143,FS140',os:'over',oa:'FF161,SL143,FS140'},
 'Jacob Misiorowski':{f:'tilt',p:'longstride',s:'over',a:'RF161,SL150,KC135',os:'over',oa:'FF161,SL150,CU135'},
 'Andrés Muñoz':{f:'lowside',p:'stretch',s:'over',a:'SI158,SW144,FF159',os:'over',oa:'FF158,SL144'},
 '佐佐木朗希':{f:'kneechin',p:'longstride',s:'over',a:'FF160,FK145,SL138',os:'over',oa:'FF160,FS145,SL138'},
 'Chase Burns':{f:'highover',p:'dropdrive',s:'over',a:'RF159,SL143,CH140',os:'over',oa:'FF159,SL143,CH140'},
 'Jared Jones':{f:'dropdrive',p:'',s:'over',a:'RF157,SL145,CU128',os:'over',oa:'FF157,SL145,CU128'},
 'Bubba Chandler':{f:'threeq',p:'pendulum',s:'over',a:'FF159,CH142,SL140,CU128',os:'over',oa:'FF159,CH142,SL140,CU128'},
 'Jackson Jobe':{f:'threeq',p:'quick',s:'over',a:'FF155,FC145,SL140,CH139',os:'over',oa:'FF155,SL140,CH139,CU126'},
 'Jhoan Duran':{f:'highover',p:'dangle',s:'over',a:'FF162,SK156,KC136',os:'over',oa:'FF162,FS156,CU136'},
 '陳偉殷':{f:'threeq',p:'',s:'over',a:'RF148,SL134,CH132,CU118',os:'over',oa:'FF148,SL134,CH132,CU118'},
 '潘威倫':{f:'',p:'',s:'over',a:'FF145,SH142,SL132,FS134,CU118',os:'over',oa:'FF145,SL132,FS134,CU118'},
 '曹錦輝':{f:'highover',p:'dropdrive',s:'over',a:'RF155,SL138,FS138,CU122',os:'over',oa:'FF155,SL138,FS138,CU122'},
 '林英傑':{f:'threeq',p:'toetap',s:'over',a:'FF147,SL133,SC126,CU116',os:'over',oa:'FF147,SL133,CH128,CU116'},
 '黃平洋':{f:'threeq',p:'hesitate',s:'over',a:'FF146,SL132,CU118,FS133,KN112',os:'over',oa:'FF146,SL132,CU118,FS133'},
 '胡智為':{f:'highover',p:'',s:'over',a:'FF148,SI146,CH130,SL134,CU118',os:'over',oa:'FF148,SL134,CH130,CU118'},
 '倪福德':{f:'slingshot',p:'crossfire',s:'side',a:'FF142,SL128,CH126',os:'over',oa:'FF142,SL128,CH126'},
 '陳鴻文':{f:'highover',p:'stretch',s:'over',a:'FF152,SL136,FS134',os:'over',oa:'FF152,SL136,FS134'},
 '宋家豪':{f:'threeq',p:'stretch',s:'over',a:'FF148,SI146,FS136,SL133',os:'over',oa:'FF148,FS136,SL133'},
 '陳韻文':{f:'highover',p:'stretch',s:'over',a:'FF150,FK136,CU120,SL134',os:'side',oa:'SI148,SL130,FS134'},
 '松坂大輔':{f:'dropdrive',p:'',s:'over',a:'FF153,SL136,GY146,SH146,CH134',os:'over',oa:'FF153,SL136,CU120,CH134,FC145'},
 '黑田博樹':{f:'threeq',p:'',s:'over',a:'SI149,SH147,FS137,SL134,FF150',os:'over',oa:'SI149,FS137,SL134,FF150'},
 '岩隈久志':{f:'highover',p:'hesitate',s:'over',a:'FF144,FK132,SL128,CU112',os:'over',oa:'FF144,FS132,SL128,CU112'},
 '江川卓':{f:'kneechin',p:'',s:'over',a:'RF150,KC120,FK132',os:'over',oa:'FF150,CU120,CH128'},
 '山本昌':{f:'threeq',p:'hesitate',s:'over',a:'FF138,SC122,CU110,SL125',os:'over',oa:'FF138,CH120,CU110,SL125'},
 '江夏豐':{f:'threeq',p:'',s:'over',a:'RF148,KC120,CH128',os:'over',oa:'FF148,CU120,CH128'},
 '杉內俊哉':{f:'threeq',p:'crossfire',s:'over',a:'FF143,SL128,CH126,CU112',os:'over',oa:'FF143,SL128,CH126,CU112'},
 '藤川球兒':{f:'highover',p:'stretch',s:'over',a:'RF152,FK137,CU118',os:'over',oa:'FF152,FS137,CU118'},
 '上原浩治':{f:'threeq',p:'quick',s:'over',a:'FF142,FK130,FC138',os:'over',oa:'FF142,FS130'},
 '佐佐木主浩':{f:'highover',p:'',s:'over',a:'FF148,FK138,CU118',os:'over',oa:'FF148,FS138,CU118'}};
const parseArs=str=>String(str).split(',').map(x=>{const m=x.match(/^([A-Z]{2})(\d{2,3})$/);return m?[m[1],+m[2]]:null;}).filter(Boolean);
DEFAULT_TEAMS.forEach(t=>t.pitchers.forEach(p=>{const X=XL_P[p.n];if(X){p.slot=X.s;p.ars=parseArs(X.a);}}));
const SKINS=['#c58a62','#d9a27c','#a86f4c','#e3b38f','#8d5a3b','#cf9670','#b97c55'];
const SKIN_POOL={cpbl:[3,1,5,1,3,0],npb:[3,1,5,3,1]};
const SKIN_ASSIGN={'Mookie Betts':4,'Aaron Judge':4,'Juan Soto':2,'José Ramírez':6,'Julio Rodríguez':2,'Edwin Díaz':2,'Elly De La Cruz':2,'Jose Altuve':6,'Vladimir Guerrero Jr.':2,'Shohei Ohtani':1,'Yoshinobu Yamamoto':1,
 'Cal Raleigh':3,'Bobby Witt Jr.':3,'Freddie Freeman':3,'Tarik Skubal':3,'Paul Skenes':3,'Mason Miller':3,'Kyle Schwarber':3,
 'Derek Jeter':0,'Ken Griffey Jr.':4,'Albert Pujols':6,'David Ortiz':4,'Mike Piazza':3,'Roberto Alomar':6,'Mariano Rivera':2,'Randy Johnson':3,'Rickey Henderson':4,'Tony Gwynn':4,
 'Junior Caminero':2,'Jackson Chourio':2,'Ezequiel Tovar':6,'Jhoan Duran':2,'Andrés Muñoz':6,'Hunter Greene':4,'James Wood':4,'Pedro Martínez':4,'Emmanuel Clase':4,'Chris Sale':0,'Zack Wheeler':0,'Chase Burns':0,'Jared Jones':0,'Garrett Crochet':0,'Jacob Misiorowski':0,'狄亞茲':2,'史基恩斯':0,'史庫柏':0,'米勒':0};
/* 中文鍵名與英文名互查（美職名單啟動時會換成英文名） */
const CN_OF=Object.fromEntries(Object.entries(EN_NAME).map(([c,e])=>[e,c]));

/* ================= 地獄特快車：專屬便服／戰袍外觀與 19 人彩蛋引擎 ================= */
Object.assign(BUILD_ASSIGN,{
  '逃逸外勞':[.95,.94],'柯比·布萊恩':[1.06,.98],'黃仁勳':[.96,1.0],'麥克·泰森':[.98,1.18],
  '史蒂芬·霍金':[.86,.88],'海倫·凱勒':[.92,.92],'威爾·史密斯':[1.03,1.0],'Draymond Green':[1.05,1.08],
  'O.J. 辛普森':[1.04,1.08],'唐納·川普':[1.04,1.14],'麥可·傑克森':[.98,.88],'亞伯拉罕·林肯':[1.12,.94],
  '約翰·甘迺迪':[1.01,.98],'P. Diddy':[.99,1.02],'奧本海默':[.98,.86],'金正恩':[.92,1.24],
  '阿道夫·希特勒':[.96,.95],'習近平':[1.0,1.12],'奧薩瑪·賓拉登':[1.1,.88]
});
Object.assign(SKIN_ASSIGN,{
  '逃逸外勞':5,'柯比·布萊恩':4,'黃仁勳':1,'麥克·泰森':4,'史蒂芬·霍金':3,'海倫·凱勒':3,
  '威爾·史密斯':2,'Draymond Green':4,'O.J. 辛普森':4,'唐納·川普':3,'麥可·傑克森':3,
  '亞伯拉罕·林肯':3,'約翰·甘迺迪':3,'P. Diddy':4,'奧本海默':3,'金正恩':1,
  '阿道夫·希特勒':3,'習近平':1,'奧薩瑪·賓拉登':6
});
const CUSTOM_OUTFITS={
  '逃逸外勞':{jersey:'#5e6d7e',trim:'#d9f21d',pants:'#2b313c',shoe:'#3b3228',sock:'#2b313c',longP:true,arms:'short',hair:'#161311',hairStyle:'messy',headwear:'hardhat',hat:'#f5c518',vest:{col:'#d9f21d',stripe:'#e9eef8'},towel:'#f4f4f0',noBelt:false,bat:'wood'},
  '柯比·布萊恩':{jersey:'#552583',trim:'#fdb927',pants:'#552583',shoe:'#552583',sock:'#f5f5f5',longP:false,arms:'sleeveless',hair:'#1a1412',hairStyle:'bald',headwear:'none',jnum:'24',noBelt:true,bat:'black'},
  '黃仁勳':{jersey:'#16181e',trim:'#8a94a6',pants:'#1e2533',shoe:'#14161c',sock:'#1e2533',longP:true,arms:'long',hair:'#dcdde2',hairStyle:'silver',headwear:'none',glasses:true,leatherJacket:true,noBelt:false,bat:'black'},
  '麥克·泰森':{jersey:'#141416',trim:'#d4af37',pants:'#121214',shoe:'#111113',sock:'#121214',longP:false,arms:'sleeveless',hair:'#1a1412',hairStyle:'bald',headwear:'none',beard:'goatee',faceTat:true,noBelt:true,bat:'black'},
  '史蒂芬·霍金':{jersey:'#3d3833',trim:'#7a8899',pants:'#4b5059',shoe:'#1c1e24',sock:'#4b5059',longP:true,arms:'long',hair:'#7a746c',hairStyle:'sidepart',headwear:'none',glasses:true,suit:{shirt:'#c8d6e5',tie:'#2c3e50',lapel:'#2e2a26'},wheelchair:true,noBelt:true,bat:'wood'},
  '海倫·凱勒':{jersey:'#efe8d8',trim:'#c7bba4',pants:'#2d2538',shoe:'#1a1620',sock:'#efe8d8',longP:true,arms:'long',hair:'#5a4332',hairStyle:'bun',headwear:'none',shades:true,skirt:true,laceCollar:true,noBelt:true,bat:'wood'},
  '威爾·史密斯':{jersey:'#111318',trim:'#ffffff',pants:'#111318',shoe:'#0d0f14',sock:'#111318',longP:true,arms:'long',hair:'#171311',hairStyle:'fade',headwear:'none',suit:{shirt:'#ffffff',tie:'#111318',lapel:'#1e222b',bowtie:true},noBelt:true,bat:'black'},
  'Draymond Green':{jersey:'#1d428a',trim:'#ffc72c',pants:'#1d428a',shoe:'#1d428a',sock:'#ffffff',longP:false,arms:'sleeveless',hair:'#1a1412',hairStyle:'bald',headwear:'none',beard:'goatee',jnum:'23',noBelt:true,bat:'black'},
  'O.J. 辛普森':{jersey:'#00338d',trim:'#ffffff',pants:'#f2f3f5',shoe:'#141822',sock:'#00338d',longP:true,arms:'short',hair:'#1a1412',hairStyle:'afro',headwear:'none',jnum:'32',oneGlove:'L',gloveCol:'#141416',noBelt:false,bat:'black'},
  '唐納·川普':{jersey:'#15264c',trim:'#d7263d',pants:'#15264c',shoe:'#111318',sock:'#15264c',longP:true,arms:'long',hair:'#e8c356',hairStyle:'trump',headwear:'none',suit:{shirt:'#ffffff',tie:'#d7263d',lapel:'#1e3463',longTie:true},noBelt:true,bat:'wood'},
  '麥可·傑克森':{jersey:'#c81d25',trim:'#141414',pants:'#141416',shoe:'#111114',shoeTrim:'#ffffff',sock:'#ffffff',longP:false,arms:'long',hair:'#141110',hairStyle:'mj',headwear:'fedora',hat:'#141416',chevron:'#141414',oneGlove:'R',gloveCol:'#f4f6fa',noBelt:false,bat:'black'},
  '亞伯拉罕·林肯':{jersey:'#14151a',trim:'#e8e8ec',pants:'#16171d',shoe:'#111115',sock:'#16171d',longP:true,arms:'long',hair:'#241c18',hairStyle:'lincoln',headwear:'tophat',hat:'#14151a',beard:'chin',suit:{shirt:'#f4f4f6',tie:'#14151a',lapel:'#23252e',bowtie:true},noBelt:true,bat:'wood'},
  '約翰·甘迺迪':{jersey:'#1b2e52',trim:'#8c2d3c',pants:'#1b2e52',shoe:'#141720',sock:'#1b2e52',longP:true,arms:'long',hair:'#4d3322',hairStyle:'jfk',headwear:'none',suit:{shirt:'#ffffff',tie:'#8c2d3c',lapel:'#263f6e'},noBelt:true,bat:'wood'},
  'P. Diddy':{jersey:'#f7f8fa',trim:'#e2c044',pants:'#f7f8fa',shoe:'#f2f3f5',sock:'#f7f8fa',longP:true,arms:'long',hair:'#171311',hairStyle:'fade',headwear:'none',shades:true,suit:{shirt:'#ffffff',tie:null,lapel:'#e4e7ed'},necklace:true,oilSheen:true,noBelt:true,bat:'black'},
  '奧本海默':{jersey:'#5c5347',trim:'#2e2923',pants:'#524a3f',shoe:'#26201a',sock:'#524a3f',longP:true,arms:'long',hair:'#3a332c',hairStyle:'sidepart',headwear:'porkpie',hat:'#4a4238',glasses:true,suit:{shirt:'#e6e1d6',tie:'#2c2824',lapel:'#4a4238'},noBelt:true,bat:'wood'},
  '金正恩':{jersey:'#1a1c22',trim:'#343844',pants:'#1a1c22',shoe:'#111216',sock:'#1a1c22',longP:true,arms:'long',hair:'#141416',hairStyle:'kim',headwear:'none',glasses:true,suit:{shirt:'#1a1c22',tie:null,lapel:'#262932',zhongshan:true},noBelt:true,bat:'black'},
  '阿道夫·希特勒':{jersey:'#5e533c',trim:'#d7263d',pants:'#2b2822',shoe:'#141416',sock:'#141416',longP:true,arms:'long',hair:'#241b15',hairStyle:'sidepart',headwear:'none',mustache:true,armband:'#d7263d',suit:{shirt:'#8a7d60',tie:'#1e1b16',lapel:'#4b422f',doubleBreasted:true},noBelt:false,bat:'black'},
  '習近平':{jersey:'#152038',trim:'#2c3e66',pants:'#152038',shoe:'#111318',sock:'#152038',longP:true,arms:'long',hair:'#18191e',hairStyle:'xi',headwear:'none',suit:{shirt:'#152038',tie:null,lapel:'#203052',zhongshan:true},noBelt:true,bat:'black'},
  '奧薩瑪·賓拉登':{jersey:'#f0eee6',trim:'#c9c4b2',vest2:'#4c573c',pants:'#efede4',shoe:'#4a3b2c',sock:'#efede4',longP:true,arms:'long',hair:'#3c3a36',hairStyle:'turban',headwear:'turban',hat:'#f4f2ea',beard:'long',thobe:'#f0eee6',noBelt:true,bat:'wood'}
};

function build(p){if(!p)return {h:1,w:1,skin:SKINS[3],v:0};if(p._b)return p._b;const h=hashStr(p.n),b=BUILD_ASSIGN[p.n]||BUILD_ASSIGN[CN_OF[p.n]],pool=SKIN_POOL[p.lg]||(/[A-Za-z]/.test(p.n)?[3,0,6,2,4,3,0,5]:[3,1,5,0]),si=SKIN_ASSIGN[p.n]??SKIN_ASSIGN[CN_OF[p.n]];
  p._b={h:b?b[0]:1+((h%9)-4)*.012,w:b?b[1]:clamp(.93+((p.pow||70)-70)*.004+((h>>>4)%5-2)*.01,.9,1.14),skin:SKINS[si!=null?si:pool[(h>>>8)%pool.length]],v:h};return p._b;}

function sanitizeTeams(arr){
  if(!Array.isArray(arr)||!arr.length)throw new Error('格式不對：需要一個隊伍陣列');
  return arr.map((t,ti)=>{
    if(!t||!Array.isArray(t.lineup)||t.lineup.length!==9)throw new Error(`第 ${ti+1} 隊的打線必須剛好 9 人`);
    if(!Array.isArray(t.pitchers)||t.pitchers.length<2||t.pitchers.length>12)throw new Error(`第 ${ti+1} 隊的投手要 2 到 12 人`);
    const C=(v,a=40,b=99)=>clamp(Math.round(+v||a),a,b),col=c=>/^#[0-9a-f]{6}$/i.test(c||'')?c:'#336699',tr=x=>(Array.isArray(x)?x:[]).filter(k=>TRAITS[k]).slice(0,3),numF=v=>v===''||v==null||isNaN(+v)?undefined:clamp(Math.round(+v),0,99);
    const ok=(v,set)=>typeof v==='string'&&set.includes(v)?v:undefined;
    const hit=p=>({n:String(p.n||'球員').slice(0,24),pos:POSN[p.pos]?p.pos:'DH',bat:['R','L','S'].includes(p.bat)?p.bat:'R',con:C(p.con),pow:C(p.pow),eye:C(p.eye),spd:C(p.spd),tr:tr(p.tr),num:numF(p.num),stance:ok(p.stance,Object.keys(STANCE_LBL)),load:ok(p.load,Object.keys(LOAD_LBL)),sig:ok(p.sig,Object.keys(BSIG_LBL))});
    return {id:String(t.id||'t'+ti).slice(0,20),name:String(t.name||'球隊').slice(0,16),abbr:String(t.abbr||'TEAM').slice(0,5),color:col(t.color),trim:col(t.trim),
      lineup:t.lineup.map(hit),bench:(Array.isArray(t.bench)?t.bench:(DEFAULT_TEAMS.find(d=>d.id===t.id)||{bench:[]}).bench).slice(0,6).map(hit),
      pitchers:t.pitchers.map(p=>{const ars=(p.ars||[]).filter(a=>Array.isArray(a)&&PT[a[0]]).map(a=>[a[0],clamp(+a[1]||140,70,170)]);
        return {n:String(p.n||'投手').slice(0,24),hand:p.hand==='L'?'L':'R',slot:['side','sub'].includes(p.slot)?p.slot:'over',role:ROLE[p.role]?p.role:'RP',ctl:C(p.ctl),stuff:clamp(+p.stuff||1,.85,1.2),sta:C(p.sta,15,130),ars:ars.length?ars:[['FF',140]],tr:tr(p.tr),num:numF(p.num),form:ok(p.form,Object.keys(PFORM_LBL)),prep:ok(p.prep,Object.keys(PPREP_LBL))||(PFORM_LBL[p.form]?undefined:ok(p.form,Object.keys(PPREP_LBL))),fin:ok(p.fin,Object.keys(PFIN_LBL))/* 舊版把抬腿節奏也存在 form 裡 */};})};
  });
}
const POSN={C:'捕手','1B':'一壘手','2B':'二壘手','3B':'三壘手',SS:'游擊手',LF:'左外野手',CF:'中外野手',RF:'右外野手',DH:'指定打擊'};
const ROLE={SP:'先發',RP:'中繼',CL:'終結'};
const PT={FF:{name:'四縫線快速球',s:'四縫',ch:'直',bx:-.08,by:.07,ex:2},SI:{name:'伸卡球',s:'伸卡',ch:'伸',bx:-.30,by:-.16,ex:2},
 FC:{name:'卡特球',s:'卡特',ch:'卡',bx:.11,by:-.05,ex:2.4},SL:{name:'滑球',s:'滑球',ch:'滑',bx:.30,by:-.18,ex:2.4},
 SW:{name:'橫掃球',s:'橫掃',ch:'掃',bx:.44,by:-.08,ex:2.2},CU:{name:'曲球',s:'曲球',ch:'曲',bx:.20,by:-.55,ex:1.8},
 CH:{name:'變速球',s:'變速',ch:'變',bx:-.24,by:-.30,ex:2.2},FS:{name:'指叉球',s:'指叉',ch:'叉',bx:-.06,by:-.42,ex:3},
 /* 新球種：火球直球／噴射球／伸卡指叉（直球系）；縱向大曲球／大指叉／螺旋球／滑曲球／蝴蝶球／小便球／陀螺球（變化球系） */
 RF:{name:'上飄火球',s:'火球',ch:'火',bx:-.06,by:.22,ex:2.1},SH:{name:'噴射球',s:'噴射',ch:'噴',bx:-.36,by:-.05,ex:2.6},
 SK:{name:'伸卡指叉',s:'伸叉',ch:'沉',bx:-.24,by:-.36,ex:2.8},KC:{name:'12-6 大曲球',s:'縱曲',ch:'縱',bx:.08,by:-.6,ex:2.4},
 FK:{name:'大指叉球',s:'大叉',ch:'落',bx:-.05,by:-.58,ex:3.1},SC:{name:'螺旋球',s:'螺旋',ch:'螺',bx:-.32,by:-.44,ex:2},
 SV:{name:'滑曲球',s:'滑曲',ch:'斜',bx:.36,by:-.38,ex:2.1},KN:{name:'蝴蝶球',s:'蝴蝶',ch:'蝶',bx:0,by:-.2,ex:1.5,knuckle:true},
 EP:{name:'小便球',s:'慢拋',ch:'拋',bx:0,by:-.15,ex:1.2,lob:2.6},GY:{name:'子彈陀螺球',s:'陀螺',ch:'陀',bx:.04,by:-.36,ex:3.2}};
const BREAKING=new Set(['SL','SW','CU','CH','FS','KC','FK','SC','SV','KN','EP','GY']);
const PFORM_LBL={auto:'自動',std:'標準上肩',highover:'高壓上肩',threeq:'四分之三',lowside:'低肩側投',slingshot:'彈弓側甩',sub:'下勾',tornado:'龍捲風',dropdrive:'下沉推進',longstride:'超大跨步',kneechin:'超高抬腿',shortarm:'短臂',rivera:'極簡省力',tilt:'側傾過頂'};
const PPREP_LBL={auto:'自動',windup:'完整揮臂',stretch:'全程固定式',hesitate:'二段式停頓',quick:'極短滑步',crossfire:'斜向藏球跨步',highleg:'高抬腿停頓',pause:'頂點頓一下',overhead:'雙手過頭',marichal:'天空踢腿',tiant:'背對扭轉',dontrelle:'大踢腿舉手套',dropdrive:'壓低推進',longstride:'大跨步',glide:'低抬腿長滑步',toetap:'腳尖點地',pendulum:'鐘擺腿',dangle:'垂臂看暗號'};
/* 收尾動作 */const PFIN_LBL={auto:'自動',std:'標準前傾',falloff:'甩下投手丘',hop:'收尾跳步',square:'回守備姿勢'};
/* 打者：站姿、跨步、招牌動作 */
const STANCE_LBL={auto:'自動',classic:'標準平衡',tall:'高大挺立',wide:'寬底盤',open:'開放式',closed:'封閉式',squat:'深蹲低重心',highhands:'高舉棒',compact:'精簡緊湊',point:'棒頭指投手',flat:'平握',wrap:'包棒',crouch:'微蹲前傾',ochiai:'神主打法',waggle:'大幅晃棒'};
const LOAD_LBL={auto:'自動',def:'標準',bigkick:'高抬腿',toe:'腳尖輕點',nostride:'無跨步',short:'短微步',flamingo:'一本足'};
const BSIG_LBL={auto:'自動',none:'無',ichiro:'一朗瞄準',jeter:'Jeter 舉手',soto:'Soto 晃步',ortiz:'老爹指天',griffey:'優雅目送',wang:'金雞獨立',ochiai:'神主打法',batflip:'確信甩棒',kneel:'單膝跪地'};
let TEAMS;try{TEAMS=LS.get('bd_teams',null)?sanitizeTeams(LS.get('bd_teams',null)):JSON.parse(JSON.stringify(DEFAULT_TEAMS));}catch(e){TEAMS=JSON.parse(JSON.stringify(DEFAULT_TEAMS));}
/* 夢幻選秀隊只在這次遊玩中暫存，不寫進名單存檔（也就不會撐破 12 隊上限） */const isFan=t=>String(t&&t.id).startsWith('fan_');if(TEAMS.some(isFan)){TEAMS=TEAMS.filter(t=>!isFan(t));LS.set('bd_teams',TEAMS);}
TEAMS.forEach(t=>(t.pitchers||[]).forEach(p=>{if(p.n==='黃子鵬'&&p.slot==='side')p.slot='sub';}));
/* 舊存檔：預設球隊的投手補到 8 人（只補一次，之後自己刪掉的不會再加回來） */
if(!LS.get('bd_pmig8',false)){let chg=false;TEAMS.forEach(t=>{const d=DEFAULT_TEAMS.find(x=>x.id===t.id);if(!d||!Array.isArray(t.pitchers))return;const has=new Set(t.pitchers.map(p=>p.n));d.pitchers.forEach(p=>{if(t.pitchers.length>=8||has.has(p.n)||has.has(EN_NAME[p.n]))return;const q=JSON.parse(JSON.stringify(p));const ci=t.pitchers.findIndex(x=>x.role==='CL');if(ci>=0)t.pitchers.splice(ci,0,q);else t.pitchers.push(q);has.add(p.n);chg=true;});});LS.set('bd_pmig8',true);if(chg&&LS.get('bd_teams',null))LS.set('bd_teams',TEAMS);}
/* 移除韓職明星隊（只做一次）：舊存檔裡的 KBO 隊刪掉，錦標賽／季賽／自動存檔的隊伍索引跟著修正；有用到它的賽事會結束 */
if(!LS.get('bd_noKBO',false)){const j=TEAMS.findIndex(t=>t.id==='kbo');if(j>=0){TEAMS.splice(j,1);remapAfterTeamDelete(j,true);LS.del('bd_draft');if(LS.get('bd_teams',null))LS.set('bd_teams',TEAMS);}LS.set('bd_noKBO',true);}
/* 套用新的球種／出手角度設定（只做一次）：沒被玩家改過的投手才更新 */
if(!LS.get('bd_xlP1',false)){let chg=false;const sig=a=>(a||[]).map(x=>x[0]+x[1]).join(',');TEAMS.forEach(t=>(t.pitchers||[]).forEach(p=>{const X=XL_P[p.n]||XL_P[EN_NAME[p.n]];if(!X)return;if(sig(p.ars)===X.oa){p.ars=parseArs(X.a);chg=true;}if(p.slot===X.os&&p.slot!==X.s){p.slot=X.s;chg=true;}}));LS.set('bd_xlP1',true);if(chg&&LS.get('bd_teams',null))LS.set('bd_teams',TEAMS);}
/* 名單擴充（v2）：舊存檔的預設球隊補進新的板凳球員與投手（只補一次） */
if(!LS.get('bd_rosterV2',false)){let chg=false;TEAMS.forEach(t=>{const d=DEFAULT_TEAMS.find(x=>x.id===t.id);if(!d)return;const has=new Set([...t.lineup,...(t.bench||[]),...t.pitchers].map(p=>p.n));
  t.bench=t.bench||[];(BENCH_DEF[d.id]||[]).forEach(p=>{if(t.bench.length>=6||has.has(p.n)||has.has(EN_NAME[p.n]))return;t.bench.push({...JSON.parse(JSON.stringify(p)),tr:(TRAIT_ASSIGN[p.n]||[]).slice()});chg=true;});
  d.pitchers.forEach(p=>{if(t.pitchers.length>=12||has.has(p.n)||has.has(EN_NAME[p.n]))return;const q=JSON.parse(JSON.stringify(p));const ci=t.pitchers.findIndex(x=>x.role==='CL');if(ci>=0)t.pitchers.splice(ci,0,q);else t.pitchers.push(q);chg=true;});});
  LS.set('bd_rosterV2',true);if(chg&&LS.get('bd_teams',null))LS.set('bd_teams',TEAMS);}
TEAMS.forEach(t=>{if(t.id==='mlb')[...t.lineup,...t.pitchers,...(t.bench||[])].forEach(p=>{if(EN_NAME[p.n])p.n=EN_NAME[p.n];});});
DEFAULT_TEAMS.forEach(d=>{if(!TEAMS.some(t=>t.id===d.id)&&TEAMS.length<12)TEAMS.push(JSON.parse(JSON.stringify(d)));});
TEAMS.forEach(t=>{if(t.id==='hell_allstars'&&(!t.bench||!t.bench.length)){const d=DEFAULT_TEAMS.find(x=>x.id==='hell_allstars');if(d)t.bench=JSON.parse(JSON.stringify(d.bench));}});
TEAMS.forEach(t=>{const d=DEFAULT_TEAMS.find(x=>x.id===t.id);[...t.lineup,...t.pitchers,...(t.bench||[])].forEach(p=>{if(!p.tr||!p.tr.length){const q=d&&[...d.lineup,...d.pitchers,...d.bench].find(x=>x.n===p.n);p.tr=q?q.tr.slice():(p.tr||[]);}if(p.num==null){const q=d&&[...d.lineup,...d.pitchers,...d.bench].find(x=>x.n===p.n);if(q&&q.num!=null)p.num=q.num;}});});
const SET=Object.assign({vol:.8,voice:false,zone:true,pvpBlind:true,mute:false,preview:true,hot:true,hint:true,pmeter:true,catcherVis:'catch',qtext:false,ump:false,catcher:true,sl_spd:1,sl_pci:1,sl_hr:1,sl_chase:1},LS.get('bd_set',{}));
const saveSet=()=>LS.set('bd_set',SET);
function pitRating(p){const v=Math.max(...p.ars.map(a=>a[1]));return Math.round(clamp(p.ctl*.4+(v-130)*.8+(p.stuff-1)*120+22,30,99));}
function teamRating(t){const bat=t.lineup.reduce((a,p)=>a+(p.con+p.pow+p.eye)/3,0)/t.lineup.length;
  const pit=t.pitchers.reduce((a,p)=>a+pitRating(p),0)/t.pitchers.length;return {bat:Math.round(bat),pit:Math.round(pit)};}
function balanceTeam(def){const r=teamRating(def),db=80-r.bat,dp=80-r.pit,sp=72-def.lineup.reduce((a,p)=>a+p.spd,0)/9;
  def.lineup.forEach(p=>{p.con=Math.round(clamp(p.con+db,40,99));p.pow=Math.round(clamp(p.pow+db,40,99));p.eye=Math.round(clamp(p.eye+db,40,99));p.spd=Math.round(clamp(p.spd+sp*.6,35,99));});
  def.pitchers.forEach(p=>{p.ctl=Math.round(clamp(p.ctl+dp*.4,40,99));p.stuff=+(clamp(p.stuff+dp*.004,.85,1.2)).toFixed(3);p.ars=p.ars.map(([t,v])=>[t,Math.round(v+dp*.35)]);
    p.sta=p.role==='SP'?Math.max(p.sta,95):Math.max(p.sta,25);});}

/* ================= 常數 ================= */
const ZONE={hw:.216,bot:.46,top:1.07};const FASTB=new Set(['FF','SI','FC','RF','SH','SK']);
/* 「主力直球」：AI 落後球數時愛用、heater 特性加速的球（卡特不算） */const HEAT=new Set(['FF','SI','RF','SH','SK']);
function zMid(){return (ZONE.bot+ZONE.top)/2;}
function setZone(){const b=G&&G.teams?curBatter():null,h=b?build(b).h:1;ZONE.bot=.46*h;ZONE.top=1.07*h*(b&&b.n==='亞伯拉罕·林肯'?1.05:1);}
const zy=y=>ZONE.bot+(y-.46)*(ZONE.top-ZONE.bot)/.61;const BR=.037;
const BASES=[[0,0],[19.4,19.4],[0,38.8],[-19.4,19.4],[0,0]];
const FPOS={P:[0,18],C:[0,-1.2],'1B':[17,25],'2B':[9,35],SS:[-9,34],'3B':[-17,25],LF:[-27,78],CF:[0,92],RF:[27,78]};
const INF=new Set(['P','C','1B','2B','SS','3B']);
const SLOW={easy:.55,normal:.75,real:1};
const SWT={easy:.12,normal:.11,real:.09};
const PCIV={easy:6,normal:4.2,real:3.5};
const THROW_V=34;
const HITS=new Set(['1B','2B','3B','HR','IH','BH']);
const OUTS=new Set(['GO','FO','LO','PO','DP','SAC','SF','FC']);

/* ================= 遊戲狀態 ================= */
const MENU={mode:'ai',my:0,opp:1,side:'away',diff:'normal',inn:9,balance:false,tb:true,park:'std',series:1,derbyBat:0};
let G=null;
const COND_W=[[2,.1],[1,.25],[0,.35],[-1,.2],[-2,.1]];
const COND_SYM={2:['↑','#ff4d5e','絕好調'],1:['↗','#ff922b','好調'],0:['→','#f5c518','普通'],'-1':['↘','#4dabf7','不調'],'-2':['↓','#9775fa','絕不調']};
const condHTML=c=>{const s=COND_SYM[c||0];return `<b style="color:${s[1]}" title="${s[2]}">${s[0]}${s[2]}</b>`;};
function rollCond(){let r=Math.random();for(const [c,w] of COND_W){if(r<w)return c;r-=w;}return 0;}
function mkTeam(defIdx,idx,cfgT,bal){
  const def=JSON.parse(JSON.stringify(TEAMS[defIdx]));if(bal)balanceTeam(def);
  const order=cfgT&&cfgT.order&&cfgT.order.length===9?cfgT.order:def.lineup.map((_,i)=>i);
  const cnd=p=>cfgT&&cfgT.cond&&cfgT.cond[p.n]!=null?cfgT.cond[p.n]:rollCond();
  const lineup=order.map(i=>({...def.lineup[i],lg:def.id,cond:cnd(def.lineup[i]),st:{pa:[],ab:0,h:0,d:0,t:0,hr:0,rbi:0,bb:0,hbp:0,k:0,r:0,sb:0,cs:0,sf:0}}));
  const tired=(cfgT&&cfgT.tired)||{};
  const pitchers=def.pitchers.map(p=>{const q={...p,lg:def.id,cond:cnd(p),pc:0,used:false,st:{outs:0,h:0,r:0,er:0,k:0,bb:0,hbp:0,hr:0,str:0}};const tp=tired[p.n]||0;
    if(p.role==='SP'&&tp>50){q.used=true;q.rest=true;}else if(p.role!=='SP'&&tp>25){q.sta=Math.round(q.sta*.5);q.tiredNote=true;}return q;});
  const bench=(def.bench||[]).map(p=>({...p,lg:def.id,cond:cnd(p),used:false,st:{ab:0,h:0,d:0,t:0,hr:0,rbi:0,bb:0,hbp:0,k:0,r:0,sb:0,cs:0,sf:0}}));
  let s=cfgT&&cfgT.starter>=0&&cfgT.starter<pitchers.length&&!pitchers[cfgT.starter].rest?cfgT.starter:-1;
  if(s<0){const sps=pitchers.map((p,i)=>p.role==='SP'&&!p.rest?i:-1).filter(i=>i>=0);s=sps.length?sps[(Math.random()*sps.length)|0]:pitchers.findIndex(p=>!p.rest);if(s<0){s=0;/* 全部都在休息：被迫先發的投手要正常出現在記分板 */pitchers[0].rest=false;pitchers[0].tiredNote=true;}}
  pitchers[s].used=true;
  return {def,defIdx,idx,lineup,pitchers,bench,subs:[],cur:s,bi:0,alt:false,errs:0};
}
function baseG(){return {state:'banner',timer:2,big:null,pitch:null,pending:null,swing:null,abPitches:[],pci:{x:0,y:.78},pciT:{x:0,y:.78},
  aim:{x:0,y:.78},hover:null,pType:null,meter:{v:0,dir:1},wclock:0,released:false,hit:null,lastInfo:null,fielders:null,lastTypes:[],
  over:false,overPending:false,clock:0,paused:false,cam:'catcher',bunt:false,steal:null,trail:[],shake:0,flash:0,spark:null,halfStart:true,ibbChecked:false,
  snap:null,moves:null,log:[],fx:[],stealAnim:null,aiBunt:false,mode:'game',hold:null,swMode:'normal',guess:null,mom:[0,0],surge:[0,0],align:['std','std'],pickCount:0,lead:false,decide:null,toast:null,wind:{s:0,dir:0}};}
function newGame(cfg){
  const a=cfg.away,h=cfg.home;
  G=Object.assign(baseG(),{cfg,N:cfg.inn,slow:SLOW[cfg.diff],diff:cfg.diff,balance:cfg.balance,tb:cfg.tb,pvp:cfg.pvp,human:cfg.human,mode:cfg.mode||'game',
    half:0,inning:1,outs:0,b:0,s:0,bases:[null,null,null],score:[0,0],line:[[0],[]],hits:[0,0]});
  G.teams=[mkTeam(a,0,cfg.t[0],cfg.balance),mkTeam(h,1,cfg.t[1],cfg.balance)];
  if(a===h)G.teams[0].alt=true;
  setupPark(cfg.park||'std');resetFielders();setZone();/* 好球帶從第一位打者開始就照身高 */
  if(G.mode==='derby'&&cfg.bp){const t=G.teams[0],pool=[...t.lineup,...t.bench],pl=pool[cfg.derbyBat]||pool[0];t.lineup[0]=pl;t.bi=0;const ft=G.teams[1];ft.cur=clamp(cfg.bp.p|0,0,ft.pitchers.length-1);ft.pitchers[ft.cur].used=true;
    G.derby={t:Infinity,hr:0,dist:[],best:0,streak:0,score:0,pl,bp:cfg.bp,st:{n:0,sw:0,ct:0,hard:0,hr:0}};banner('打擊練習',`${pl.n} 對 ${ft.pitchers[ft.cur].n}：想練多久就練多久`,1.6);}
  else if(G.mode==='derby'){const t=G.teams[0],pool=[...t.lineup,...t.bench],pl=pool[cfg.derbyBat]||pool[0];t.lineup[0]=pl;t.bi=0;
    /* 全壘打大賽的餵球投手：挑控球最好的上肩投手，不會抽到下勾或側投 */{const ft=G.teams[1],ok=ft.pitchers.map((p,i)=>({p,i})).filter(o=>o.p.slot==='over'&&!['sub','slingshot'].includes(pitStyle(o.p).style)).sort((a,b)=>b.p.ctl-a.p.ctl);if(ok.length){ft.pitchers[ft.cur].used=false;ft.cur=ok[0].i;ft.pitchers[ft.cur].used=true;}}
    G.derby={t:60,hr:0,dist:[],best:0,streak:0,score:0,pl};banner('全壘打大賽',`${pl.n}：60 秒內能轟出幾支？`,2);}
  else if(cfg.series&&cfg.series.n>1)banner(`系列賽第 ${cfg.series.game} 戰`,`${G.teams[0].def.abbr} ${cfg.series.wins[0]} 勝 - ${cfg.series.wins[1]} 勝 ${G.teams[1].def.abbr}（${cfg.series.n} 戰 ${Math.ceil(cfg.series.n/2)} 勝制）`,2.4);
  else banner(`${G.teams[0].def.name}  vs  ${G.teams[1].def.name}`,'PLAY BALL！',2.2);
  SND.cheer(.8,2.5);hideOverlay();updateControls();
}
const bat=()=>G.teams[G.half];const fld=()=>G.teams[1-G.half];
const curBatter=()=>{const t=bat();return t.lineup[t.bi%9];};
const onDeck=()=>{const t=bat();return t.lineup[(t.bi+1)%9];};
const curPitcher=()=>{const t=fld();return t.pitchers[t.cur];};
function batSide(){const b=curBatter();return b.bat==='S'?(curPitcher().hand==='R'?'L':'R'):b.bat;}
function fatigue(p){if(p&&p.n==='習近平'&&p.pc>=100)return 0;return clamp((p.pc+(p.fx||0)-p.sta)/25,0,1.5);}
const humanBatting=()=>G.human[G.half];
const humanPitching=()=>G.human[1-G.half];
const blindPitch=()=>G.pvp&&SET.pvpBlind&&!INPUT.touch;
const isDerby=()=>G&&G.mode==='derby';
function banner(t,sub,time){G.big={t,sub,age:0,dur:time,col:'#ffd23f'};G.state='banner';G.timer=time;updateControls();}
function bigText(t,sub,col='#fff',dur=1.4){G.big={t,sub,age:0,dur,col};}
function logPlay(t){if(isDerby())return;G.log.push({i:G.inning,h:G.half,t});if(G.log.length>400)G.log.shift();}

/* ================= 存檔 ================= */
function saveGame(){
  if(!G||G.over||G.overPending||isDerby()||G.pchal||G.cfg.pchal||G.mode==='scenario')return;
  const fl=fld();
  const bases=G.bases.map(r=>r?{li:bat().lineup.indexOf(r.pl),rp:fl.pitchers.indexOf(r.rp),er:r.er}:null);
  const T=t=>({def:t.def,defIdx:t.defIdx,lineup:t.lineup,pitchers:t.pitchers,bench:t.bench,subs:(t.subs||[]).map(s=>({o:s.o,n:s.n})),cur:t.cur,bi:t.bi,alt:t.alt,errs:t.errs});
  LS.set('bd_save',{v:4,date:Date.now(),cfg:G.cfg,teams:G.teams.map(T),half:G.half,inning:G.inning,outs:G.outs,b:G.b,s:G.s,bases,
    ueOuts:G.ueOuts||0,score:G.score,line:G.line,hits:G.hits,abPitches:(G.abPitches||[]).map(e=>e.P?{...e,Pd:{rel:e.P.rel,fx:e.P.fx,fy:e.P.fy,bx:e.P.bx,by:e.P.by,ex:e.P.ex,k:e.P.k,Treal:e.P.Treal,T:e.P.T,vel:e.P.vel,type:e.P.type}}:e),_lastAB:(G._lastAB||[]).map(e=>e.P?{...e,Pd:{rel:e.P.rel,fx:e.P.fx,fy:e.P.fy,bx:e.P.bx,by:e.P.by,ex:e.P.ex,k:e.P.k,Treal:e.P.Treal,T:e.P.T,vel:e.P.vel,type:e.P.type}}:e),lastTypes:G.lastTypes,halfStart:G.halfStart,log:G.log,mom:G.mom,surge:G.surge,align:G.align,wind:G.wind,ueAll:!!G.ueAll,chal:G.chal||[2,2],spray:G.spray||[],pickCount:G.pickCount||0,lead:!!G.lead,swMode:G.swMode||'normal'});
}
function revivePitches(L){return (L||[]).map(e=>{const o={...e};delete o.Pd;if(e.Pd)Object.defineProperty(o,'P',{value:e.Pd,enumerable:false});return o;});}
function loadGame(){
  const d=LS.get('bd_save',null);if(!d||d.v!==4)return false;
  const c=d.cfg;
  G=Object.assign(baseG(),{cfg:c,N:c.inn,slow:SLOW[c.diff],diff:c.diff,balance:c.balance,tb:c.tb,pvp:c.pvp,human:c.human,mode:'game',
    half:d.half,inning:d.inning,outs:d.outs,b:d.b,s:d.s,score:d.score,line:d.line,hits:d.hits,abPitches:revivePitches(d.abPitches),_lastAB:revivePitches(d._lastAB),lastTypes:d.lastTypes||[],halfStart:d.halfStart,log:d.log||[],mom:d.mom||[0,0],surge:d.surge||[0,0],align:d.align||['std','std']});
  PARK=PARKS[c.park]||PARKS.std;G.park=c.park;G.wind=d.wind||{s:0,dir:0};BGdirty.catcher=BGdirty.wide=BGdirty.replayL=BGdirty.replayR=true;
  G.teams=d.teams.map((t,i)=>({...t,idx:i,bench:t.bench||[],subs:t.subs||[]}));G.ueAll=!!d.ueAll;G.ueOuts=d.ueOuts||0;G.chal=d.chal||[2,2];G.spray=d.spray||[];G.pickCount=d.pickCount||0;G.lead=!!d.lead;G.swMode=d.swMode||'normal';
  const bt=G.teams[G.half],ft=G.teams[1-G.half];
  G.bases=d.bases.map(r=>r?{pl:bt.lineup[r.li],rp:ft.pitchers[Math.max(0,r.rp)],er:r.er!==false}:null);
  resetFielders();setZone();banner('繼續比賽',`第 ${G.inning} 局${G.half?'下':'上'}　${G.teams[0].def.abbr} ${G.score[0]} : ${G.score[1]} ${G.teams[1].def.abbr}`,2);
  hideOverlay();updateControls();return true;
}

/* ================= 投球流程 ================= */
function resetFielders(){const a=G.align?G.align[1-G.half]:'std';G.fielders=Object.entries(FPOS).map(([k,[x0,z0]])=>{const [x,z]=alignPos(k,x0,z0,a);return {k,x,z,x0:x,z0:z,run:false,face:0};});}
function nextPitchSetup(){
  if(G.over)return;G.aimReady=false;
  if(!G.abPitches||G.abPitches.length===0)G._msDue=G.clock+(G.halfStart?2.3:.35);
  if(G.swPrev!=null){G.swMode=G.swPrev;G.swPrev=null;}
  Object.assign(G,{chalOK:null,abs:null,call:null,pendingDec:null,close:null,replay:null,fb:null,qual:null,cam:'catcher',swing:null,hit:null,pitch:null,wclock:0,released:false,trail:[],snap:null,moves:null,spark:null,stealAnim:null,earlySwing:false,d3k:null,aiChal:null,rings:[],bbp:null,buntPulled:false,_armH:[],batTrail:[],_evT:null});
  if(G.swPref&&G.swPref[G.half]&&humanBatting()&&G.swMode==='normal'&&!G.swPrev)G.swMode=G.swPref[G.half];
  setZone();if(!G.keepSteal)G.steal=null;G.keepSteal=false;if(G.teams&&!isDerby())homeCheer();if(G.teams&&!isDerby()&&humanPitching())setTimeout(()=>{if(G&&G.state==='aim'&&!G.call)newCall();},0);
  G.guess=null;G.decide=null;
  if(isDerby()){resetFielders();G.pending=G.derby.bp?bpPending():{pitcher:curPitcher(),type:'FF',vel:rnd(118,128),tx:rnd(-.16,.16),ty:rnd(.55,.98),sd:.03,dv:0,ds:.3};G.state='wait';G.timer=.7;updateControls();return;}
  saveGame();
  if(aiBullpen())return;
  if(!humanBatting()&&aiSubs())return;
  if(!humanPitching())aiAlign();
  resetFielders();
  if(!humanBatting()&&G.b===0&&G.s===0)G.swMode=curBatter().pow>=88&&Math.random()<.3?'power':'normal';
  if(!humanBatting()&&G.s===2)G.swMode='contact';
  if(!humanPitching()&&!G.ibbChecked&&G.b===0&&G.s===0){G.ibbChecked=true;if(shouldIBB()){doIBB();return;}}
  G.aiBunt=!humanBatting()&&aiWantsBunt();
  if(!humanBatting()&&!G.steal&&!G.aiBunt)maybeAISteal();
  if(!humanBatting())G.lead=G.bases.some(Boolean)&&Math.random()<.25;
  if(humanPitching()){
    G.state='aim';const ars=curPitcher().ars;if(!G.pType||!ars.some(a=>a[0]===G.pType))G.pType=ars[0][0];
    G.hover=null;buildPitchButtons();
  }else{G.pending=aiChoosePitch();G.state='wait';G.timer=humanBatting()?1.0:.7;}
  updateControls();
}
function startWindup(){
  G.state='windup';G.wclock=0;G._walkSnap=null;G._bElb=null;G.released=false;G.swing=null;G.earlySwing=false;hideOverlay();if(G.emoP&&G.emoP.kind!=='hrAllowed')G.emoP=null;if(G.emoP&&G.emoP.age>1.5)G.emoP=null;G.emoB=null;
  if(!isDerby()&&((G.inning>=G.N&&G.outs===2&&(G.bases[1]||G.bases[2]))||curBatter().pow>=95))G.flashSoft=1.3;
  if(G.s===2&&!isDerby())SND.clap();
  /* 電腦投手會對準備盜壘的玩家跑者牽制 */
  if(humanBatting()&&!humanPitching()&&G.bases.some(Boolean)&&G.pickCount<2&&Math.random()<(G.steal?.22:0)+(G.lead?.25:0)){doPickoff(true);return;}
  updateControls();
}
function aiBullpen(){
  if(humanPitching())return false;
  if(curPitcher().n==='習近平')return false;/* 習近平拒絕換投：電腦總教練也換不下來 */
  const ft=fld(),p=curPitcher(),lead=G.score[ft.idx]-G.score[1-ft.idx],B=G.bases;
  const free=r=>ft.pitchers.filter(q=>!q.used&&q.role===r);
  const cl=free('CL')[0];let pick=null;
  if(cl&&G.halfStart&&G.inning>=G.N&&lead>=1&&lead<=3&&p.role!=='CL')pick=cl;
  else{
    const crisis=G.inning>=inn9(6)&&B[0]&&B[1]&&B[2]&&G.outs<2&&Math.abs(lead)<=2&&p.pc>=p.sta*.6&&G.b===0&&G.s===0;
    const tired=p.pc>=p.sta+5||(p.st.r>=5&&p.pc>35)||(p.role==='SP'&&G.halfStart&&G.inning>=inn9(7)&&p.pc>=p.sta-12)||(p.role!=='SP'&&p.st.r>=3&&p.pc>15);
    if(tired||crisis){
      const rps=free('RP'),side=batSide();
      if(crisis)pick=rps.slice().sort((a,b)=>pitRating(b)-pitRating(a))[0];
      if(!pick&&G.inning>=inn9(6)&&side==='L')pick=rps.find(q=>q.hand==='L');
      if(!pick&&cl&&G.inning>=G.N-1&&lead>=1&&lead<=3)pick=cl;
      if(!pick)pick=rps[0]||(G.inning>=G.N-1?cl:null)||free('SP')[0]||cl||null;
    }
  }
  if(!pick)return false;
  ft.cur=ft.pitchers.indexOf(pick);pick.used=true;rebindRunners();logPlay(`${ft.def.abbr} 換投：${pick.n}`);
  banner('換投',`${ft.def.abbr}：${ROLE[pick.role]}投手 ${pick.n} 上場`,1.6);closerCheck(pick,ft);return true;
}
function closerCheck(p,ft){const lead=G.score[ft.idx]-G.score[1-ft.idx];if(p.role==='CL'&&G.inning>=Math.min(9,G.N)&&lead>=1&&lead<=3){G.big={t:'CLOSER ENTERING',sub:`${ft.def.abbr}：終結者 ${p.n} 登板`,age:0,dur:2.4,col:'#ff4d5e'};G.timer=Math.max(G.timer||0,2.4);G.dim=3;SND.closer();}}
function rebindRunners(){if(G.halfStart)G.bases.forEach(r=>{if(r)r.rp=curPitcher();});}
function shouldIBB(){const B=G.bases,diff=Math.abs(G.score[0]-G.score[1]);
  return G.inning>=inn9(7)&&diff<=2&&G.outs<2&&!B[0]&&(B[1]||B[2])&&curBatter().pow>=88&&Math.random()<.4;}
function doIBB(){if(G.pchal)return;
  const bt=curBatter(),pit=curPitcher();bt.st.bb++;pit.st.bb++;const s0=G.score[G.half];advance('BB');const r=G.score[G.half]-s0;bt.st.rbi+=r;
  say('故意四壞球');logPlay(`${bt.n} 故意四壞球保送`);(bt.st.pa=bt.st.pa||[]).push('敬遠');checkWalkoff();let sub=r?'押回一分':`${bt.n} 直接保送上壘`;if(G.overPending){G.over=true;sub+='｜再見比賽！';G.cheer=5;G.flash=2;}showResult('故意四壞球',sub,'#7fe39a',1.6,true);
}
function aiWantsBunt(){
  const B=G.bases,b=curBatter(),diff=Math.abs(G.score[0]-G.score[1]);if(G.s===2)return false;
  if(G.outs===0&&(B[0]||B[1])&&!B[2]&&G.inning>=inn9(6)&&diff<=1&&(b.pow<78||b.con<75)&&Math.random()<.55)return true;
  if(G.outs===1&&B[2]&&G.inning>=inn9(7)&&diff<=1&&b.pow<80&&b.spd>=60&&Math.random()<.18)return true; /* 強迫取分 */
  return false;
}
function aiChoosePitch(){
  const p=curPitcher(),side=batSide(),ars=p.ars,away=side==='R'?1:-1;
  const last=G.lastTypes[G.lastTypes.length-1];
  let w=ars.map(([t],i)=>{let x=HEAT.has(t)?1.4:t==='EP'?.25:t==='KN'?.8:1;if(i===0)x*=1.3;
    if(G.b>=2&&G.b>G.s)x*=HEAT.has(t)?2:.6;if(G.s===2)x*=BREAKING.has(t)?1.8:.8;if(t===last)x*=.7;return x;});
  let sum=w.reduce((a,b)=>a+b,0),r=Math.random()*sum,k=0;while(k<w.length-1&&r>w[k]){r-=w[k];k++;}
  const [type,vel]=ars[k];const brk=BREAKING.has(type);
  let tx,ty;
  if(G.steal&&Math.random()<.25&&G.b<3){tx=away*rnd(.38,.5);ty=rnd(.85,1.1);} /* 識破盜壘：吊球 */
  else if(G.s===2&&G.b<3&&Math.random()<.42){if(brk){tx=away*rnd(.08,.3);ty=rnd(.2,.42);}else{tx=rnd(-.2,.2);ty=rnd(1.12,1.25);}}
  else if(G.b===3||(G.b===2&&G.s===0)){tx=rnd(-.27,.27);ty=rnd(.42,1.1);}
  else{tx=(Math.random()<.6?away:-away)*rnd(.1,.33);ty=brk?rnd(.28,.8):rnd(.45,1.17);}
  if(zoneVal(curBatter(),tx,ty,side)>0&&Math.random()<.7){tx=-tx*.9;ty=ty>zMid()?ty-.25:ty+.2;}
  let sd=(.035+(100-p.ctl)*.0016)*(1+fatigue(p));if(G.diff==='easy')sd*=1.25;
  ty=zy(ty);const full=G.s===2&&FASTB.has(type)&&p.pc<p.sta&&Math.random()<.3;
  return {pitcher:p,type,vel:vel+(full?4:0),tx,ty,sd:sd*(full?1.15:1),dv:0,ds:full?1.04:1,full};
}
function buildPitch(pp,noScatter){
  const p=pp.pitcher,def=PT[pp.type],fat=fatigue(p),side=p.hand==='R'?-1:1,PS=pitStyle(p),sty=PS.style,prep=PS.prep,sub=sty==='sub',sa=(p.slot==='side'||sty==='lowside')&&!sub;
  /* 預設出手點：用畫面上實測的放球位置校正（其他視角、AI 判斷用；捕手視角直接用手的實際位置） */const R0=sub?{x:.615,y:.628}:sty==='lowside'?{x:.66,y:1.431}:sty==='slingshot'?{x:.588,y:1.444}:sty==='highover'?{x:.188,y:1.822}:sty==='tilt'?{x:.071,y:1.951}:sty==='threeq'?{x:.466,y:1.756}:sa?{x:.66,y:1.431}:{x:.373,y:1.796};
  /* 出手點對齊畫面上的手：一般上肩、側投、旋風等姿勢的手比舊算法高約 0.2 m（高壓上肩、下勾、彈弓式本來就對齊） */const dY=0;
  const bh=(build(p)||{}).h||1,ls=sty==='longstride'||prep==='longstride',dd=sty==='dropdrive'||prep==='dropdrive',rel={x:side*(R0.x+(prep==='crossfire'?.12:0))+(noScatter?0:rnd(-.03,.03)),y:.25+(R0.y-.25+dY)*bh,z:sub?17.0:sty==='rivera'?17.06:ls?16.48:dd?16.52:16.71};
  const pm=pitcherMods(p,pp.type);const stuff=p.stuff*(1-fat*.15)*(pp.ds||1)*pm.stuff;
  const bx=def.bx*(-side)*stuff*(sub?1.5:sa?1.3:sty==='slingshot'?1.15:1),by=def.by*stuff*(sub?.55:sa?.8:1);
  let oilSlip=false,blitzHBP=false;
  if(!noScatter&&p.n==='P. Diddy'&&Math.random()<.30){oilSlip=true;}
  if(!noScatter&&p.n==='阿道夫·希特勒'&&(p._consecBalls||0)>=2&&Math.random()<.50){blitzHBP=true;}
  const ksd=(def.knuckle||oilSlip)?2.1:1;
  let fx=pp.tx+(noScatter?0:gauss()*pp.sd*pm.sd*ksd),fy=pp.ty+(noScatter?0:gauss()*pp.sd*pm.sd*ksd);
  if(oilSlip&&Math.random()<.45){fx+=(Math.random()<.5?-1:1)*rnd(.35,.65);fy+=rnd(-.35,.45);}
  if(blitzHBP){const bs=batSide()==='R'?-1:1;fx=bs*1.02;fy=.92*(ZONE.top/1.07);}
  /* 蝴蝶球：兩段不同頻率的晃動＋最後 30% 突然飄移（到本壘時剛好回到落點，判定不受影響） */
  const kn=(def.knuckle||oilSlip)?{a1:rnd(.06,.11)*(oilSlip?1.6:1)*(Math.random()<.5?-1:1),f1:rnd(2.2,3.4),p1:rnd(0,6.28),a2:rnd(.04,.08)*(oilSlip?1.6:1),f2:rnd(3.5,5),p2:rnd(0,6.28),dx:noScatter?0:rnd(-.22,.22),dy:noScatter?0:rnd(-.16,.16)}:null;
  const xiBonus=(p.n==='習近平'&&p.pc>=100)?(p.pc-99)*.5:0;
  const vel=blitzHBP?170:(pp.vel*(1-fat*.03)+(pp.dv||0)+pm.vel+xiBonus+(noScatter?0:gauss()*.7));
  const Treal=17/(vel/3.6)*1.07/(SET.sl_spd||1);
  return {rel,fx,fy,bx,by,ex:def.ex,k:.864*Math.pow(Treal/.42,2)*(def.lob||1),kn,Treal,T:Treal/G.slow,vel,type:pp.type,full:!!pp.full,tx:pp.tx,ty:pp.ty,clock:0,done:false,swingAt:null,ai:null,pitcher:p,gone:false,stuff,oilSlip,blitzHBP};
}
function ballPos(P,t){
  if(t<=1){const e=Math.pow(t,P.ex);let x=lerp(P.rel.x,P.fx-P.bx,t)+P.bx*e,y=lerp(P.rel.y,P.fy-P.by,t)+P.by*e+P.k*t*(1-t);
    if(P.kn){const K=P.kn,env=Math.sin(Math.PI*t),late=t<.7?-1:-1+sstep((t-.7)/.3);x+=env*(K.a1*Math.sin(K.f1*6.28*t+K.p1))+late*K.dx;y+=env*(K.a2*Math.sin(K.f2*6.28*t+K.p2))+late*K.dy;}
    return {x,y,z:lerp(P.rel.z,0,t)};}
  const a=ballPos(P,1),b=ballPos(P,.98),m=(t-1)/.02;return {x:a.x+(a.x-b.x)*m,y:a.y+(a.y-b.y)*m,z:a.z+(a.z-b.z)*m};
}
const MITT_T=1.045;
function inZone(x,y){return Math.abs(x)<=ZONE.hw+BR&&y>=ZONE.bot-BR&&y<=ZONE.top+BR;}
function release(){
  G.released=true;G.pitch=buildPitch(G.pending);
  if(G.pitch.oilSlip)G.toast={t:'🧴 手滑抹到一千瓶嬰兒油！球路失控亂飄！',age:0};
  if(G.pitch.blitzHBP){G.toast={t:'⚡ 閃電戰！170 km/h 直球朝打者胸口襲來！',age:0};SND.siren();}
  /* 球從投手畫面上的手出發（依手速補到放球這一刻） */{const H=G._handW;if(H&&G.clock-H.t<.08&&G.cam==='catcher'){const dt=G.clock-H.t,P=G.pitch;P.rel={x:H.p[0]+H.v[0]*dt,y:H.p[1]+H.v[1]*dt,z:H.p[2]+H.v[2]*dt};}}if(G.pitch.full){const cp=curPitcher();cp.fx=(cp.fx||0)+2;}G.state='flight';G.trail=[];G.halfStart=false;
  if(!humanBatting())G.pitch.ai=aiDecide(G.pitch);
  if(G.pchal)G.pitch.ai={swing:false};
  G.hint=null;
  if(humanBatting()&&SET.hint){const P=G.pitch,b=curBatter();let sd={easy:.02,normal:.045,real:.07}[G.diff]*(1.35-b.eye/100);
    if(G.guess){const ok=(G.guess==='fast')===FASTB.has(P.type);sd*=ok?.5:1.5;}
    if(P.type==='KN')sd*=2.2;G.hint={x:P.fx+gauss()*sd,y:P.fy+gauss()*sd,r:BR+sd*1.7,show:{easy:0,normal:.1,real:.25}[G.diff]};}
  updateControls();
}
function aiDecide(P){
  const b=curBatter(),inZ=inZone(P.fx,P.fy);
  const ex=Math.max(0,Math.abs(P.fx)-ZONE.hw),ey=P.fy<ZONE.bot?ZONE.bot-P.fy:P.fy>ZONE.top?P.fy-ZONE.top:0,out=Math.hypot(ex,ey);
  if(G.aiBunt){ /* 電腦觸擊：好球帶附近才出棒 */
    if(out>.12)return {swing:false};
    if(Math.random()<.78-out*2){const o=buntOutcome(rnd(-.4,.4)*.06,rnd(-.6,.4)*.06,.06);return {swing:true,contact:true,bunt:true,o,ts:P.T};}
    return {swing:true,contact:false,bunt:true,ts:P.T};
  }
  const depth=inZ?Math.max(0,Math.min(ZONE.hw-Math.abs(P.fx),P.fy-ZONE.bot,ZONE.top-P.fy)):0;
  const brk=BREAKING.has(P.type),prev=G.abPitches[G.abPitches.length-1],bm=batterMods(b),zv=zoneVal(b,P.fx,P.fy,batSide()),sm=G.swMode;
  let ps;
  if(inZ)ps=.62+(G.s===2?.26:0)-(G.b===3&&G.s<2?.2:0)-(G.s===0&&G.b===0?.12:0);
  else{ps=(Math.max(0,.34-out*2.2)*(1.35-b.eye/100)*(hasT(b,'eye')?.6:1)+(G.s===2?.12:0)+(brk&&P.fy<ZONE.bot?.12:0))*(SET.sl_chase||1);if(G.b===3)ps*=.5;}
  if(prev&&Math.abs(prev.vel-P.vel)>14&&!inZ)ps+=.06;
  if(G.steal&&G.steal.hr)ps=Math.max(ps,inZ?.95:.45); /* 打帶跑：盡量出棒 */
  if(b.n==='柯比·布萊恩'&&G.b===3&&!inZ)ps=Math.max(ps,.65);/* 選球 40 絕不等保送 */
  if(G.spyLeak===G.inning&&!humanBatting()&&inZ)ps=Math.max(ps,.92);
  const swing=Math.random()<ps;
  if(!swing)return {swing:false};
  let adj=0;const rec=G.lastTypes.slice(-2);
  if(rec.length&&rec[rec.length-1]===P.type)adj+=.04;if(rec.length===2&&rec.every(t=>t===P.type))adj+=.05;
  if(prev){const dv=Math.abs(prev.vel-P.vel),dl=Math.hypot(prev.x-P.fx,prev.y-P.fy);if(dv>14)adj-=.10;else if(dv>8)adj-=.05;if(dl>.38)adj-=.05;else if(dl<.12)adj+=.05;}
  if(G.b>G.s&&G.b>=2)adj+=HEAT.has(P.type)?.06:-.08;
  let pc=inZ?.81+depth*1.4:.52-out*2.5;
  adj+=zv*.06+(sm==='contact'?.06:sm==='power'?-.07:0)+(G.surge[G.half]>0?.05:0)+(hasT(b,'contact')?.03:0);
  pc+=(b.con+bm.con-75)*.006-(P.vel-145)*.006-(P.stuff-1)*.8+adj+(G.diff==='easy'?-.07:G.diff==='real'?.03:0)+(G.steal&&G.steal.hr?.06:0);
  pc=clamp(pc,.08,.95);
  const contact=Math.random()<pc,sw=SWT[G.diff];
  const ts=P.T-sw+(contact?gauss()*.008:rnd(-.07,.07));
  if(!contact)return {swing:true,contact:false,ts};
  const foul=Math.random()<(inZ?.40:.55)+(G.s===2?.05:0);
  const q=clamp(.35+depth*3+Math.random()*.6-(inZ?0:.25)+adj,0,1);
  const pullDir=batSide()==='R'?-1:1;
  let q2=b.n==='海倫·凱勒'?1.0:q;
  let ev=((90+(b.pow+bm.pow)*.8)*(.5+.5*q2)+gauss()*7-(G.steal&&G.steal.hr?8:0)+bm.ev+zv*4+(G.spyLeak===G.inning&&!humanBatting()?12:0))*(sm==='power'?1.06:sm==='contact'?.93:1);
  if(b.n==='柯比·布萊恩'&&G.inning>=inn9(8))ev+=12;
  if(b.n==='麥克·泰森'&&q2>.65)ev=Math.min(210,ev*1.16);
  if(b.n==='威爾·史密斯'&&b._oscarSlap){ev+=15;b._oscarSlapUsed=true;b._oscarSlap=false;}
  const la=clamp(gauss()*21+12+(P.fy-zMid())*35-(G.steal&&G.steal.hr?8:0),-35,78);
  let spray=pullDir*rnd(-5,28)+P.fx*40+gauss()*10;
  if(foul)spray=(Math.random()<.5?-1:1)*rnd(46,80);
  return {swing:true,contact:true,foul,ev,la,spray,ts,q};
}
/* 盜壘：一二壘有人可雙盜壘；一三壘有人時一壘跑者可盜二壘 */
function stealRunners(){const B=G.bases;if(B[2])return B[0]&&!B[1]?[0]:[];const r=[];if(B[1])r.push(1);if(B[0])r.push(0);return r;}
const canSteal=()=>stealRunners().length>0;
function maybeAISteal(){
  const B=G.bases,rs=stealRunners();if(G.outs>=2&&Math.random()<.5||!rs.length)return;
  const lead=B[rs[0]].pl;const p=rs[0]===0?(lead.spd>=78?.13:lead.spd>=65?.04:0):(lead.spd>=85&&G.outs===1?.06:0);
  if(Math.random()<p)G.steal={runs:rs,lead:rs[0],hr:G.s<2&&G.b<3&&curBatter().con>=78&&Math.random()<.35};
}
function humanSteal(){
  if(!G||G.paused||!humanBatting()||G.steal||G.released||!['wait','windup','aim','meter','handoff'].includes(G.state)||!canSteal()||isDerby())return;
  const rs=stealRunners();G.steal={runs:rs,lead:rs[0],hr:false};
  bigText(rs.length>1?'雙盜壘！':'跑者起跑！','','#9fc3ff',.8);updateControls();
}
function toggleBunt(){if(!G||!humanBatting()||isDerby())return;
  /* 出手後再按一次 B：收棒（只能收、不能再擺） */if(G.released){if(G.bunt&&G.state==='flight'&&G.pitch&&!G.pitch.done){G.bunt=false;G.buntPulled=true;updateControls();}return;}G.bunt=!G.bunt;updateControls();}
/* 牽制：投手對領先跑者 */
function pickoffTarget(){const B=G.bases;if(B[1]&&!B[2])return 1;if(B[0])return 0;if(B[1])return 1;return -1;}
function doPickoff(byAI){
  const B=G.bases,i=pickoffTarget();if(i<0)return;
  const rn=B[i],going=G.steal&&G.steal.runs.includes(i),pit=curPitcher();G.pickCount++;pickoffBoo();G.snap={score:[...G.score],outs:G.outs,bases:[...B]};
  let p=going?.42:clamp(.03+(rn.pl.spd<55?.02:0),0,.1);if(G.lead)p*=going?1.3:3;if(hasT(rn.pl,'speed'))p*=.8;
  let t,sub,col='#fff',pOut=false,pk='normal';
  if(Math.random()<p){pOut=true;B[i]=null;outRec();rn.pl.st.cs++;t='牽制出局！';sub=`${rn.pl.n} 被抓到離壘太遠`;col='#ff7a7a';logPlay(`${pit.n} 牽制刺殺 ${rn.pl.n}`);G.steal=null;momAdd(1-G.half,10);}
  else if(Math.random()<.03){pk='err';const s0=G.score[G.half];fld().errs++;G.ueNow=true;advance('ADV1');G.ueNow=false;t='牽制暴傳！';sub='跑者全部推進'+(G.score[G.half]>s0?'，得 1 分':'');col='#7fe39a';logPlay(`${pit.n} 牽制暴傳`);G.steal=null;}
  else if(G.pickCount>=3){pk='balk';const s0=G.score[G.half];advance('ADV1');t='投手犯規！';sub='同打席第 3 次牽制沒抓到，跑者各進一壘'+(G.score[G.half]>s0?'，得 1 分':'');col='#7fe39a';logPlay(`${pit.n} 投手犯規`);G.steal=null;}
  else{t='牽制';sub=`${rn.pl.n} 安全回壘（本打席第 ${G.pickCount} 次）`;if(going&&!byAI)G.keepSteal=true;else if(going)G.steal=null;}
  checkWalkoff();if(G.overPending){G.over=true;sub+='｜再見比賽！';G.cheer=5;G.flash=2;}
  G.pickAnim={base:i,t:0,out:pOut,kind:pk};G.cam='wide';showResult(t,sub,col,1.3,false);
}
function humanPickoff(){if(!G||G.pchal||G.paused||!humanPitching()||G.state!=='aim'||pickoffTarget()<0)return;if(G.pickCount>=2&&!confirmBalk())return;G.keepSteal=!!G.steal;doPickoff(false);}

/* ================= 揮棒判定 ================= */
function pciRadius(){const b=curBatter(),e=G.diff==='easy'?1.25:G.diff==='real'?.92:1,bm=batterMods(b),m=G.swMode==='power'?.8:G.swMode==='contact'?1.2:1;const rIn=(.05+(b.con+bm.con)*.0007)*e*bm.r*m*(SET.sl_pci||1);return {rIn,rOut:rIn*1.65,e,bw:rIn*1.35/m,bh:rIn*.5/m};}
/* 打擊可觸及範圍：準心中心最多超出好球帶邊緣 REACH 公尺（約 1.5 顆球寬），隨打者身高縮放 */
const REACH=.11;
function reachLim(){return {x:ZONE.hw+REACH,y0:ZONE.bot-REACH,y1:ZONE.top+REACH};}
function clampReach(x,y){const L=reachLim();return {x:clamp(x,-L.x,L.x),y:clamp(y,L.y0,L.y1)};}
/* 準心中心超出好球帶多少（0＝在好球帶內，1＝已到觸及上限） */
function reachOut(c){const ox=Math.max(0,Math.abs(c.x)-ZONE.hw),oy=Math.max(0,ZONE.bot-c.y,c.y-ZONE.top);return clamp(Math.hypot(ox,oy)/REACH,0,1);}
function humanSwing(mode){
  if(mode&&G&&G.state==='flight'&&!G.swing&&!G.bunt&&humanBatting()&&!(isDerby()&&!G.derby.bp)){if(G.swPrev==null)G.swPrev=G.swMode;G.swMode=mode;}
  if(!G||G.paused||!humanBatting()||G.bunt)return;
  if(['windup','wait'].includes(G.state)&&!G.swing){if(!G.toast||G.toast.age>1.2)G.toast={t:G.state==='windup'?'出棒太早了：球還沒投出來':'等投手出手再揮棒',age:0};return;}
  if(G.state!=='flight'||G.swing)return;
  const P=G.pitch;if(P.done)return;
  
  G.swing={clock:0,pci:{...G.pci},press:performance.now()};
  P.swingAt=P.clock;if(keys.c)humanCheck();
}
/* 收棒：揮棒前段（球棒還沒過本壘）再按收棒鍵 → 半揮棒 */
function humanCheck(){
  if(!G||!G.swing||G.swing.check||G.state!=='flight')return false;const P=G.pitch;
  if(P.done||P.swingAt===null)return false;
  if(P.clock<Math.min(P.swingAt+SWT[G.diff]*.95,P.T+.01)){P.swingAt=null;P.check=true;G.swing.check=true;return true;}return false;
}
function lateLimit(P){const {e}=pciRadius();return Math.max(1/60,Math.min(.09*e,(MITT_T-1)*.97*P.T));}
/* 玩家揮棒的界外參數：k＝時機偏差 0.05 秒時的方向偏移角度；base／edge／reach＝擦棒機率（基本、打到圈邊緣、伸手去撈） */
const FOUL={k:36,base:.08,edge:.55,edgeQ:.3,reach:.35};
function judgeHuman(dtc){
  const P=G.pitch;P.done=true;const b=curBatter(),side=batSide();
  let {rOut,e}=pciRadius();const bm=batterMods(b),zv=zoneVal(b,P.fx,P.fy,side),sm=G.swMode;
  const gOK=G.guess?((G.guess==='fast')===FASTB.has(P.type)):null;if(gOK===true)rOut*=1.15;if(gOK===false)rOut*=.85;rOut*=1+zv*.06;P.guessOK=gOK;
  /* 選球眼：壞球區的打擊圈稍大 */if(hasT(b,'eye')&&!inZone(P.fx,P.fy))rOut*=1.12;
  if(sm==='power')e*=.85;
  const now=ballPos(P,Math.min(P.clock/P.T,MITT_T));
  let dx=P.fx-G.swing.pci.x,dy=P.fy-G.swing.pci.y;
  if(b.n==='史蒂芬·霍金'){/* 黑洞重力場：將邊緣壞球微幅吸進打擊圈 */dx*=.68;dy*=.68;rOut*=1.38;}
  if(b.n==='海倫·凱勒'){rOut*=1.22;}
  const dist=Math.hypot(dx/PCX,dy/PCY),adt=Math.abs(dtc);
  const WP=.02*e,WG=.05*e,WF=.09*e*(b.n==='海倫·凱勒'?1.15:1);
  G.fb={ball:{x:P.fx,y:P.fy},cur:{...G.swing.pci},dt:dtc,dx,dy,rOut,age:0,miss:true};
  if(dist>rOut||adt>WF){P.result='strike_s';return;}G.fb.miss=false;
  const lq=1-dist/rOut,tq=adt<WP?1:1-(adt-WP)/(WF-WP);
  /* 界外判定（新）：時機只決定擊球方向，太早拉向邊線、太晚推向反方向，飛出邊線才是界外；
     另外只有「擦棒」會隨機變界外：基本 8%，打到打擊圈邊緣、伸手去撈時機率提高。不再有 0.05 秒的斷崖 */
  const ro=reachOut(G.swing.pci),glance=Math.max(FOUL.base,lq<FOUL.edgeQ?(FOUL.edgeQ-lq)/FOUL.edgeQ*FOUL.edge:0,FOUL.reach*ro);
  let q=b.n==='海倫·凱勒'?1.0:clamp((lq*.6+tq*.4)*(1-.5*ro),0,1);
  const pullDir=side==='R'?-1:1,rel=dx*(side==='R'?1:-1);
  if((lq<.32&&rel<0&&Math.random()<.6)||(b.n==='麥克·泰森'&&q>.70)){G.bbp={age:0};SND.broken();}
  G.qual=q>.85?{t:'正中球心！',col:'#f5c518',age:0,big:true}:ro>.55?{t:'勉強碰到',col:'#9fb0cc',age:0}:lq<.32?{t:rel>0?'打到棒頭':'打到手把',col:'#9fb0cc',age:0}:adt>WG?{t:dtc>0?'慢了一點':'太早出棒',col:'#9fb0cc',age:0}:q>.65?{t:'好球感',col:'#9ff2b6',age:0}:null;
  let spray=pullDir*(-dtc/WG)*FOUL.k+P.fx*38+gauss()*6;
  const la=clamp(10+(dy/(rOut*PCY))*60+gauss()*6-(sm==='contact'?(dy>0?6:-4):0),-35,78);  /* 球比圈心高（圈在球下方）→ 飛球 */
  let ev=((95+(b.pow+bm.pow)*.85)*(.45+.55*q)+gauss()*4+(P.vel-140)*.12+(isDerby()&&!G.derby.bp?14:0)+bm.ev+zv*4+(gOK?5:0))*(sm==='power'?1.08:sm==='contact'?.92:1);
  if(b.n==='柯比·布萊恩'&&G.inning>=inn9(8))ev+=12;
  if(b.n==='麥克·泰森'&&q>.65)ev=Math.min(210,ev*1.16);
  if(b.n==='海倫·凱勒')ev=Math.max(ev,158);
  if(b.n==='威爾·史密斯'&&b._oscarSlap){ev+=15;b._oscarSlapUsed=true;b._oscarSlap=false;}
  const tip=Math.random()<glance,foul=tip||Math.abs(spray)>45;
  if(tip&&Math.abs(spray)<=45)spray=(spray<0?-1:1)*rnd(46,85);/* 擦棒：往後方或兩側飛出 */
  startContact(ev,la,spray,foul,q,now);
}
function buntOutcome(dx,dy,bh){
  if(Math.random()<.28)return {foul:true};
  const la=(dy/bh)*30+rnd(-6,6);
  if(la>20)return {ev:55,la:rnd(55,70),spray:rnd(-20,20),kind:'popbunt'};
  return {ev:rnd(35,58),la:rnd(-12,4),spray:clamp(rnd(-38,38)+dx*60,-42,42),kind:'bunt'};
}
function judgeBunt(){
  const P=G.pitch;P.done=true;const {bw,bh}=pciRadius();
  const dx=P.fx-G.pci.x,dy=P.fy-G.pci.y;
  G.swing={clock:0,pci:{...G.pci},bunt:true};
  if(Math.abs(dx)>bw+BR||Math.abs(dy)>bh+BR){
    /* 沒收棒又沒點到 = 出棒，判好球；只有離短打框非常遠的球，打者才會本能縮手（照一般判決） */
    const far=Math.abs(dx)>bw*2.4+BR||Math.abs(dy)>bh*2.4+BR;if(far){const tc=takeCall(P);P.result=tc;if(tc!=='strike_c')G.swing=null;else P.result='strike_c';return;}
    P.result='strike_s';return;}
  applyBunt(buntOutcome(dx,dy,bh),ballPos(P,1));
}
function applyBunt(o,at){
  if(o.foul){startContact(50,rnd(-10,40),(Math.random()<.5?-1:1)*rnd(50,85),true,.3,at,'buntfoul');return;}
  startContact(o.ev,o.la,o.spray,false,.4,at,o.kind);
}
function startContact(ev,la,spray,foul,q,at,kind){
  const P=G.pitch;P.done=true;P.gone=true;
  G.lastInfo={vel:Math.round(P.vel),name:PT[P.type].name};
  const btNow=curBatter(),insNow=batSide()==='R'?-P.fx:P.fx;
  if(btNow.n==='Draymond Green'&&insNow>.26&&!kind){
    G.draymondKick=1.8;SND.thud();
    if(!foul&&Math.random()<.25&&!isDerby()){
      /* 驅逐要等這球結算完（打點、跑壘都算在 Draymond 身上），打席結束後才換替補上場 */
      G.toast={t:'🦶 Draymond Green 自然揮棒動作踢飛捕手，遭驅逐出場！',age:0};G.catcherFly={t0:G.clock,dx:.9};G.shake=Math.max(G.shake||0,.35);
      const T=bat();G.pendingEject={T,idx:T.bi%9,o:btNow};
    }else{G.toast={t:'🦶 Draymond Green 高抬腿差點踢中捕手！',age:0};}
  }
  if(foul){SND.crack(.35,false);if(la>20){SND.oh();G.shake=.12;}G.hit={foul:true,bunt:kind==='buntfoul',clock:0,x0:at.x,y0:at.y,z0:at.z,spray,la,T:.8};G.state='hit';return;}
  if(btNow._oscarSlapUsed){btNow._oscarSlapUsed=false;G._slapT=G.clock;SND.slap();G.shake=.45;bigText('KEEP MY WIFE\'S NAME OUT YOUR MOUTH!','奧斯卡巴掌強襲！','#ff4d5e',1.8);}
  else SND.crack(clamp(ev/165,.3,1.2),q>.75);
  if(btNow.n==='逃逸外勞'){SND.siren();G.sirenTimer=2.5;G.toast={t:'🚨 警笛聲響起！逃逸外勞 1.5× 渦輪加速衝刺！',age:0};}
  if(q>.85&&!kind)SND.tone(70,.3,.55);G.hitstop=q>.85?.12:q>.6?.09:.05;if(q>.75)G._punch=G.clock;try{if(humanBatting()&&navigator.vibrate)navigator.vibrate(q>.8?45:20);}catch(e){}if(humanBatting()&&INPUT.touch&&!navigator.vibrate&&q>.8)G.tflash=.14;/* iOS 沒有震動：正中球心改用瞬間閃白 */
  if(q>.85&&!kind)G.spark={x:at.x,y:at.y,z:Math.max(at.z,0),t:0};
  G.snap={score:[...G.score],outs:G.outs,bases:[...G.bases]};
  const r=resolveBB(ev,la,spray,curBatter(),kind);
  if(btNow.n==='麥克·泰森'&&r.type==='HR'){G.bbp={age:0,tysonHR:true};G.shake=.95;}
  Object.assign(r,{clock:0,x0:at.x,y0:at.y,foul:false});
  G.hit=r;G.state='hit';
  const dec=!isDerby()&&(humanBatting()||humanPitching())?(findDecision(r)||dpDecision(r)):null;
  if(dec){r.simEnd=Math.max(r.T+.3,1.6);r.anim=clamp(r.simEnd*.5,1.6,5);r.preDec=true;G.pendingDec={r,d:dec};
    const caught=['FO','LO','PO','SF'].includes(r.type);G.moves=G.bases.map((rn,i)=>rn?{from:i,to:i+1,t0:caught?99:0,v:runSpd(rn.pl),out:false,pl:rn.pl,a:i+1,b:i+2,end:99}:null).filter(Boolean);
    G.moves.push({from:-1,to:0,t0:.35,v:runSpd(curBatter()),out:false,bat:true,pl:curBatter(),a:0,b:1,end:99});}
  else planPlay(r);
  if(r.type==='HR'){SND.cheer(1.3,4);SND.horn();G.shake=.6;say('全壘打！');}
  else if(HITS.has(r.type))SND.cheer(.6,1.8);
}

/* ================= 擊球結果：用野手位置與飛行時間判定 ================= */
function dirName(s,gr){if(gr)return s<-22?'三壘方向':s<-6?'游擊方向':s<6?'投手方向':s<22?'二壘方向':'一壘方向';
  return s<-30?'左外野':s<-12?'左中外野':s<12?'中外野':s<30?'右中外野':'右外野';}
function runSpd(pl){return (6.1+pl.spd*.026)*(pl&&pl.n==='逃逸外勞'?1.5:1);}
function runnerTime1B(b){return 27.4/runSpd(b)+.85;}
const FIRST={x:19.0,z:19.8},SECOND={x:0,z:38.4},HOME={x:0,z:0};
/* 內野手往前衝刺接軟弱滾地球：v＝衝刺速度 (m/s，橫移仍是 4.6)，g＝衝很遠時邊跑邊接、調整腳步多花的時間 */
const CHARGE={v:5.5,g:.35};
function resolveBB(ev,la,spray,b,kind){
  spray=clamp(spray,-44,44);la=clamp(la,-35,78);
  const v=ev/3.6,rad=la*Math.PI/180,sp=spray*Math.PI/180,u={x:Math.sin(sp),z:Math.cos(sp)};
  const fs=G.fielders,B=G.bases,r={ev,la,sp:spray,ground:false,kind};
  const going1=G.steal&&G.steal.runs.includes(0);
  if(kind==='bunt'||la<10){
    r.ground=true;
    const vg=kind==='bunt'?v*.55:v*Math.cos(rad)*.78*(PARK.dome?1.06:1),a=kind==='bunt'?5.5:4.2,rstop=vg*vg/(2*a);
    const tAt=d=>d>=rstop?vg/a:(vg-Math.sqrt(Math.max(0,vg*vg-2*a*d)))/a;
    let best=null;
    fs.forEach((f,i)=>{if(!INF.has(f.k))return;
      /* 捕手：觸擊，或是停在本壘前幾公尺的小滾地（不是觸擊時要先摘面罩、起身） */
      const dribC=f.k==='C'&&kind!=='bunt'&&rstop<=6&&Math.abs(spray)<40;if(f.k==='C'&&kind!=='bunt'&&!dribC)return;
      let pr=f.x*u.x+f.z*u.z;if(f.k==='C')pr=rstop;if(pr<1)return;const d=Math.min(pr,rstop),pt={x:d*u.x,z:d*u.z};
      const dist=Math.hypot(f.x-pt.x,f.z-pt.z),tb=tAt(d),tr=(dribC?.6:.35)+Math.max(0,dist-1)/4.6;
      const ok=d>=rstop?true:tr<=tb;const tf=Math.max(tb,tr)+(dist>2.5?.3:0)+rnd(0,.25);
      if(ok&&(!best||tf<best.tf))best={i,tf,pt,arr:Math.max(tb,tr)};
      /* 軟弱滾地球：球在野手面前就會停、或滾得很慢時，野手往前衝去接，不站在原地等球停下來 */
      if(d>=rstop||tb>1.5){const react=dribC?.6:.35;
        for(let dc=1;dc<d;dc+=.5){const pc={x:dc*u.x,z:dc*u.z},dd=Math.hypot(f.x-pc.x,f.z-pc.z),tbc=tAt(dc),trc=react+Math.max(0,dd-1)/CHARGE.v;
          if(trc>tbc)continue;const tfc=Math.max(tbc,trc)+(dd>2.5?.3:0)+(dd>6?CHARGE.g:0)+rnd(0,.25);if(!best||tfc<best.tf)best={i,tf:tfc,pt:pc,arr:Math.max(tbc,trc)};break;}}
    });
    if(best){
      const f=fs[best.i],self=f.k==='1B'&&Math.hypot(best.pt.x-FIRST.x,best.pt.z-FIRST.z)<9;
      const td=self?Math.hypot(best.pt.x-FIRST.x,best.pt.z-FIRST.z)/6.5:Math.hypot(best.pt.x-FIRST.x,best.pt.z-FIRST.z)/THROW_V;
      /* 一壘手離壘包遠：投手補位一壘，一壘手把球傳給補位的投手 */
      const pc=!self&&f.k==='1B'?fs.find(q=>q.k==='P'):null,tP=pc?.35+Math.hypot(pc.x-FIRST.x,pc.z-FIRST.z)/7:0;
      let t0=best.tf+(self?0:pc?.3:.45),tOut=t0+td*(pc?1.15:1);if(pc){tOut=Math.max(tOut,tP+.12);t0=Math.max(t0,tOut-td*1.15);}
      const tRun=runnerTime1B(b)+(kind==='bunt'?-.15:0)+(hasT(b,'speed')?-.2:0);r.tRun=tRun;r.close1=Math.abs(tRun-tOut)<.12;
      Object.assign(r,{fi:best.i,L:best.pt,T:best.tf,D:Math.hypot(best.pt.x,best.pt.z),throw:{t0,t1:tOut,to:pc?{x:FIRST.x-.4,z:FIRST.z-.3}:FIRST,self,cover:pc?'P':null,tP}});
      if(tOut<tRun){
        r.type=kind==='bunt'?(B.some(Boolean)?'SAC':'GO'):'GO';
        if(kind!=='bunt'&&G.outs<2&&B[0]&&!going1){
          const t2=best.tf+.45+Math.hypot(best.pt.x-SECOND.x,best.pt.z-SECOND.z)/THROW_V;
          const tR2=24/runSpd(B[0].pl)+.3+rnd(-.2,.2);
          const tDP=t2+.7+Math.hypot(SECOND.x-FIRST.x,SECOND.z-FIRST.z)/THROW_V+rnd(-.2,.3)+(f.k==='SS'||f.k==='2B'?0:.35);
          r.dpi={t2,tR2,tDP,tRun,t0:best.tf+.45,th1:{...r.throw}};
          if(t2<tR2){
            if(tDP<tRun&&Math.random()<(tDP<tRun-.4?.85:.45)){r.type='DP';r.throw={t0:best.tf+.45,t1:t2,to:SECOND,t2:tDP,to2:FIRST};}
            else if(Math.random()<.6){r.type='FC';r.throw={t0:best.tf+.45,t1:t2,to:SECOND};}
          }
        }
      }else{r.type=kind==='bunt'?'BH':'IH';r.throw.late=true;}
    }else{
      r.type='1B';r.D=Math.min(rstop,58);r.L={x:r.D*u.x,z:r.D*u.z};r.T=tAt(r.D);
      if(Math.abs(spray)>=36&&ev>148&&Math.random()<.6){r.type='2B';r.D=Math.min(rstop,80);r.L={x:r.D*u.x,z:r.D*u.z};r.T=tAt(r.D);}
      outfieldRetrieve(r,u,false);
    }
  }else{
    const vy=v*Math.sin(rad),T=clamp(2*vy/9.8*.86,.5,7),apex=vy*vy/19.6*.75;
    let D=v*v*Math.sin(2*rad)/9.8*clamp(.8-Math.max(0,la-22)*.008,.5,.8)*windMul(spray);if(la<22)D*=1.12;if(la>=55)D=Math.max(8,D*.55);if(la>=15)D*=SET.sl_hr||1;
    const fence=fenceDist(spray);Object.assign(r,{T,apex,D,y0:1});
    if(D>=fence){
      const f=fence/D,h=1*(1-f)+4*apex*f*(1-f);
      if(h>wallH(spray)+.1){r.type='HR';r.D=Math.max(D,fence+8);r.L={x:r.D*u.x,z:r.D*u.z};r.hF=h;r.fi=nearestOF(r.L);r.tF=99;return r;}
      r.type='2B';r.wall=true;r.hW=clamp(h,.4,wallH(spray)-.2);r.D=fence-.5;r.T=T*f;r.L={x:r.D*u.x,z:r.D*u.z};
      if(b.spd>=84&&Math.abs(spray)>10&&Math.abs(spray)<36&&Math.random()<.35)r.type='3B';
      outfieldRetrieve(r,u,true);return r;
    }
    r.L={x:D*u.x,z:D*u.z};
    if(b.n==='柯比·布萊恩'&&la>=35&&D>=45&&!isDerby()){
      r.type='HR';r.kobeChopper=true;r.D=Math.max(D,92);r.T=Math.max(T,2.8);r.L={x:r.D*u.x,z:r.D*u.z};r.fi=nearestOF(r.L);r.tF=99;
      G.kobeFog=3.6;SND.chopper();return r;
    }
    let best=null;const liner=la<22,react=liner?.3:.45,fsp=liner?5.5:6.4;
    fs.forEach((f,i)=>{if(f.k==='C'&&D>12)return;const fpl=plOf(fld(),f.k),boost=fpl&&fpl.n==='逃逸外勞'?1.4:1;
      const dist=Math.hypot(f.x-r.L.x,f.z-r.L.z),reach=fsp*boost*Math.max(0,T-react)+1.0+(boost>1?2.5:0);
      if(dist<=reach&&(!best||dist<best.d))best={i,d:dist};});
    if(best){r.fi=best.i;r.byIF=INF.has(fs[best.i].k);r.type=liner?'LO':(la>=45&&r.byIF?'PO':'FO');}
    else{
      if(kind==='popbunt')r.type='BH';
      else if(D<40)r.type='1B';
      else{const gap=Math.abs(spray)>=10&&Math.abs(spray)<=36,line=Math.abs(spray)>36;
        const dp=G.align[1-G.half]==='deep'?8:0;r.type=(D>=80+dp||(line&&D>=60+dp)||(gap&&D>=70+dp))?'2B':'1B';
        if(r.type==='2B'&&D>=100&&gap&&b.spd>=80&&Math.random()<.35)r.type='3B';}
      outfieldRetrieve(r,u,false);
    }
  }
  if(HITS.has(r.type)&&r.sp>16&&r.sp<45&&r.D<52&&plOf(fld(),'1B')?.n==='唐納·川普'){
    r.type='GO';r.ground=true;const fi1=fs.findIndex(q=>q.k==='1B');r.fi=fi1>=0?fi1:0;r.L={x:16.5,z:18.5};r.T=Math.max(.55,r.T*.6);
    r.throw={t0:r.T,t1:r.T+.25,to:FIRST,self:true};G.trumpWall=2.8;SND.thud();
    G.toast={t:'🧱 蓋一座牆！一壘邊線升起磚牆擋下強襲球！',age:0};
  }
  return r;
}
/* 外野手撿球再傳回內野 */
function outfieldRetrieve(r,u,wall){
  const roll=wall?-3:(r.ground?6:Math.min(12,4+r.D*.05)),d=Math.max(5,r.D+roll);
  r.P2={x:d*u.x,z:d*u.z};r.fi=nearestOF(r.P2);
  const f=G.fielders[r.fi],dist=Math.hypot(f.x-r.P2.x,f.z-r.P2.z);
  r.tF=Math.max(r.T+.35,.4+dist/6.6);
  const tgt=r.type==='1B'?{x:r.P2.x*.35,z:Math.max(30,r.P2.z*.4)}:r.type==='3B'?{x:BASES[3][0],z:BASES[3][1]}:SECOND;
  r.relay={t0:r.tF+.3,t1:r.tF+.3+Math.hypot(r.P2.x-tgt.x,r.P2.z-tgt.z)/30,to:tgt};
}
function nearestOF(L){let bi=0,bd=1e9;G.fielders.forEach((f,i)=>{if(f.k==='P'||f.k==='C')return;const d=Math.hypot(f.x-L.x,f.z-L.z);if(d<bd){bd=d;bi=i;}});return bi;}
function hitText(r){
  if(r.kind==='bunt'&&r.type==='GO')return {t:'觸擊出局',sub:''};
  const d=dirName(r.sp,r.ground);
  const T={'1B':'一壘安打','2B':r.wall?'撞牆二壘安打':'二壘安打','3B':'三壘安打','HR':'全壘打！','GO':'滾地球出局','FO':'高飛球接殺','LO':'平飛球被接殺',
    'PO':r.ifr?'內野高飛必死球':'內野高飛球接殺','DP':'雙殺打','SF':'高飛犧牲打','IH':'內野安打','BH':'短打安打','SAC':'犧牲短打','E':'守備失誤！','FC':'野手選擇'}[r.type];
  const pre=r.kind==='bunt'||r.kind==='popbunt'||r.type==='PO'?'':d;
  if(r.type==='E'&&r.e2)return {t:(['FO','LO'].includes(r.errType)?'外野漏接！':'傳球失誤！'),sub:'跑者多推進一個壘包，打者上到二壘'};
  return {t:pre+T,sub:r.kind==='bunt'||r.kind==='popbunt'?'':`擊球初速 ${Math.round(r.ev)} km/h｜仰角 ${Math.round(r.la)}°${r.ground?'':'｜距離 '+Math.round(r.D)+' m'}`};
}

/* ================= 計分與跑壘 ================= */
/* 再見比賽：非全壘打時，致勝分回到本壘那一刻比賽就結束，後面的跑者不算分 */
function addRun(rn){if(!G._hrNow&&(G.mode==='game'||G.mode==='scenario')&&G.half===1&&G.inning>=G.N&&G.score[1]>G.score[0])return false;G.score[G.half]++;G.line[G.half][G.inning-1]=(G.line[G.half][G.inning-1]||0)+1;
  if(rn){rn.pl.st.r++;rn.rp.st.r++;/* 自責分：把失誤造成的「本來該有的出局數」算進來，滿三個之後的失分全部非自責 */if(rn.er!==false&&!G.ueAll&&!G.ueNow&&G.outs+(G.ueOuts||0)<3)rn.rp.st.er++;}if(G.scored)G.scored.push(rn);return true;}
const runner=(pl,er=true)=>({pl,rp:curPitcher(),er});
function advance(type,ctx={}){
  const B=G.bases,bt=runner(curBatter(),ctx.er!==false);let runs=0;const sc=r=>{if(r&&addRun(r))runs++;};
  const spd=r=>r.pl.spd,going=i=>G.steal&&G.steal.runs.includes(i);
  if(type==='HR'){G._hrNow=true;for(let i=2;i>=0;i--){sc(B[i]);B[i]=null;}sc(bt);G._hrNow=false;}
  else if(type==='3B'){for(let i=2;i>=0;i--){sc(B[i]);B[i]=null;}B[2]=bt;}
  else if(type==='2B'){sc(B[2]);sc(B[1]);const r1=B[0];B[0]=B[1]=B[2]=null;const F=ctx.forced;
    if(r1&&F&&F.rn===r1){if(!F.send)B[2]=r1;else if(F.safe)sc(r1);else outRec();}
    else if(r1){const p=clamp(.3+((ctx.D||80)-80)*.015+(spd(r1)-65)*.012+(ctx.wall?-.1:0)+(going(0)?.3:0)+(hasT(r1.pl,'speed')?.12:0),.08,.97);if(Math.random()<p)sc(r1);else B[2]=r1;}
    B[1]=bt;/* 前位跑者衝壘（不論安全或被阻殺），打者都能趁傳多推進一個壘 */if(F&&F.send&&F.thr&&!B[2]&&G.outs<3&&Math.random()<.5){B[1]=null;B[2]=bt;}}
  else if(type==='1B'&&ctx.infield){
    if(B[0]){if(B[1]){if(B[2])sc(B[2]);B[2]=B[1];}B[1]=B[0];}
    else{/* 一壘空著：短打安打（強迫取分）或深遠內野安打時，三壘跑者趁傳一壘回本壘，二壘跑者看腳程推進 */
      const deep=ctx.kind==='BH'||(ctx.D||0)>=26;
      if(B[2]&&deep){const r3=B[2],p=clamp((ctx.kind==='BH'?.8:.5)+(spd(r3)-65)*.01+(G.outs===2?.15:0)+(going(2)?.3:0)+(hasT(r3.pl,'speed')?.1:0),.1,.97);if(Math.random()<p){sc(r3);B[2]=null;}}
      if(B[1]&&!B[2]){const r2=B[1],p=deep?clamp(.35+(spd(r2)-65)*.012+(G.outs===2?.15:0)+(going(1)?.4:0)+(hasT(r2.pl,'speed')?.1:0),.05,.95):(going(1)?.6:.08);if(Math.random()<p){B[2]=r2;B[1]=null;}}}
    B[0]=bt;}
  else if(type==='1B'){sc(B[2]);const r2=B[1],r1=B[0];B[0]=B[1]=B[2]=null;const D=ctx.D||50,s=ctx.sp||0,F=ctx.forced;
    if(r2&&F&&F.rn===r2){if(!F.send)B[2]=r2;else if(F.safe)sc(r2);else outRec();}
    else if(r2){const p=clamp(.3+(D-45)*.012+(spd(r2)-65)*.01+(Math.abs(s)>15?.1:0)+(G.outs===2?.15:0)+(going(1)?.25:0)+(hasT(r2.pl,'speed')?.1:0),.08,.97);if(Math.random()<p)sc(r2);else B[2]=r2;}
    if(r1&&F&&F.rn===r1){if(!F.send)B[1]=r1;else if(F.safe)B[2]=r1;else outRec();}
    else if(r1){const p=clamp(.06+(s>15?.3:s>-5?.12:0)+(spd(r1)-65)*.01+(D>60?.08:0)+(going(0)?.35:0)+(hasT(r1.pl,'speed')?.1:0),.02,.9);if(!B[2]&&Math.random()<p)B[2]=r1;else B[1]=r1;}
    B[0]=bt;/* 前位跑者衝壘（不論安全或被阻殺），打者都能趁傳多推進一個壘 */if(F&&F.send&&F.thr&&!B[1]&&G.outs<3&&Math.random()<.6){B[0]=null;B[1]=bt;}}
  else if(type==='BB'){if(B[0]){if(B[1]){if(B[2])sc(B[2]);B[2]=B[1];}B[1]=B[0];}B[0]=bt;}
  else if(type==='ADV1'){if(B[2]){sc(B[2]);B[2]=null;}if(B[1]){B[2]=B[1];B[1]=null;}if(B[0]){B[1]=B[0];B[0]=null;}}
  return runs;
}
function outRec(n=1){G.outs=Math.min(3,G.outs+n);curPitcher().st.outs+=n;}
function applyBatted(r){
  const bt=curBatter(),B=G.bases,pit=curPitcher(),s0=G.score[G.half];
  /* 內野高飛必死球：先判（觸擊不適用），就算漏接打者也出局 */const ifr0=r.type==='PO'&&r.byIF&&r.D<45&&G.outs<2&&!!B[0]&&!!B[1]&&r.kind!=='bunt'&&r.kind!=='popbunt';
  /* 已經做過擊球後決策（衝壘／阻殺）的球不再抽失誤，避免結果跟畫面矛盾 */if(OUTS.has(r.type)&&!['SAC','DP','FC'].includes(r.type)&&!r.forced&&!r.preDec&&!r.decided&&Math.random()<.018){
    if(r.fi!=null&&G.fielders[r.fi]?.k==='SS'&&plOf(fld(),'SS')?.n==='O.J. 辛普森'){G.toast={t:'🧤 手套尺寸太小戴不進去！裁判宣判無罪，跑者照樣出局！',age:0};}
    else if(ifr0)r.ifrDrop=true;else{r.errType=r.type;r.type='E';r.throw=null;delete r._rc;}
  }
  r.ifr=ifr0;
  if(HITS.has(r.type)){
    bt.st.ab++;bt.st.h++;G.hits[G.half]++;pit.st.h++;if(r.type==='HR'){bt.st.hr++;pit.st.hr++;}if(r.type==='2B')bt.st.d++;if(r.type==='3B')bt.st.t++;
    const t=r.type==='IH'||r.type==='BH'?'1B':r.type;advance(t,{D:r.D,sp:r.sp,infield:r.type==='IH'||r.type==='BH',kind:r.type,wall:r.wall,forced:r.forced});
    bt.st.rbi+=G.score[G.half]-s0;}
  else if(r.type==='E'){bt.st.ab++;fld().errs++;G.ueOuts=(G.ueOuts||0)+1;if(G.outs===2)G.ueAll=true;
    const bR=runner(bt,false),e2=r.e2!=null?r.e2:(r.e2=(['FO','LO'].includes(r.errType)&&(r.D||0)>55)||(r.errType==='GO'&&Math.random()<.3));
    if(e2){/* 外野漏接或內野傳球暴傳：跑者多推進一個壘包，打者上二壘 */for(const i of[2,1]){if(B[i]){G.ueNow=true;addRun(B[i]);G.ueNow=false;B[i]=null;}}if(B[0]){B[2]=B[0];B[0]=null;}B[1]=bR;}
    else{if(B[2]){G.ueNow=true;addRun(B[2]);G.ueNow=false;B[2]=null;}if(B[1]){B[2]=B[1];B[1]=null;}if(B[0]){B[1]=B[0];B[0]=null;}B[0]=bR;}}
  else if(r.type==='SAC'){const pre=[...B];outRec();if(G.outs<3){if(B[2]&&Math.random()<.5){addRun(B[2]);bt.st.rbi++;B[2]=null;}if(B[1]&&!B[2]){B[2]=B[1];B[1]=null;}if(B[0]&&!B[1]){B[1]=B[0];B[0]=null;}}
    if(G.outs>=3||pre.every((x,i)=>B[i]===x)){r.type='GO';r.buntOut=true;bt.st.ab++;}}
  else if(r.type==='DP'){bt.st.ab++;const before=G.outs;outRec(2);B[0]=null;if(G.outs<3){if(B[2]&&before===0){addRun(B[2]);B[2]=null;}if(B[1]&&!B[2]){B[2]=B[1];B[1]=null;}}}
  else if(r.type==='FC'){bt.st.ab++;const outR=B[0];B[0]=null;outRec();
    if(G.outs<3){const loaded=!!(B[1]&&B[2]);if(B[2]&&(loaded||Math.random()<.55)){if(addRun(B[2]))bt.st.rbi++;B[2]=null;}if(B[1]&&!B[2]){B[2]=B[1];B[1]=null;}
      /* 野手選擇：打者取代被封殺的跑者，責任歸屬留給原本讓那位跑者上壘的投手 */const nb=runner(bt);if(outR&&outR.rp){nb.rp=outR.rp;nb.er=outR.er;}B[0]=nb;}}
  else if(r.type==='GO'){bt.st.ab++;outRec();
    if(G.outs<3){const toRight=r.sp>0;
      if(B[2]&&Math.random()<(B[0]&&B[1]?.3:.55)*(G.align[1-G.half]==='in'?.3:1)){addRun(B[2]);bt.st.rbi++;B[2]=null;}
      if(B[1]&&!B[2]&&(B[0]||toRight||Math.random()<.4||(G.steal&&G.steal.runs.includes(1)))){B[2]=B[1];B[1]=null;}
      if(B[0]&&!B[1]){B[1]=B[0];B[0]=null;}}}
  else if(r.type==='FO'){outRec();let sf=false;
    const F=r.forced;
    if(G.outs<3&&B[2]&&F&&F.rn===B[2]){if(F.send){if(F.safe){sf=true;r.tag=true;addRun(B[2]);bt.st.rbi++;B[2]=null;}else{r.tag=true;B[2]=null;outRec();}}}
    else if(G.outs<3&&B[2]){const p=clamp(.35+(r.D-60)*.016+(B[2].pl.spd-60)*.01,0,.97);if(r.D>55&&Math.random()<p){sf=true;r.tag=true;addRun(B[2]);bt.st.rbi++;B[2]=null;}}
    if(sf){r.type='SF';bt.st.sf++;}else bt.st.ab++;
    if(G.outs<3&&B[1]&&!B[2]&&r.D>85&&r.sp>5&&Math.random()<.6){B[2]=B[1];B[1]=null;r.tag=true;r.tag3=true;}}
  else{bt.st.ab++;outRec();
    if(r.type==='LO'&&G.steal&&G.outs<3){const i=G.steal.lead;if(B[i]&&Math.random()<.4){B[i]=null;outRec();r.dbl=true;}}}
  return G.score[G.half]-s0;
}
/* 擊球當下算出結果，再讓動畫依時間把跑者送到壘包 */
/* 讓動畫跟判定一致：出局的跑者一定比球晚到，安全上壘的一定比球早到 */
function syncPlay(r,moves){
  const at=(p)=>{for(let i=1;i<=4;i++){const b=BASES[i];if(Math.hypot(p.x-b[0],p.z-b[1])<2.5)return i===4?4:i;}return 0;};
  /* 出局的傳球用職棒球速：球只會更早到，判決不變，但不會出現野手抱著球發呆 */
  if(r.throw&&!r.throw.late&&!r.throw.self&&['GO','DP','FC','SAC'].includes(r.type)&&r.L){const d1=Math.hypot(r.throw.to.x-r.L.x,r.throw.to.z-r.L.z);if(!r.throw.cover)r.throw.t1=Math.max(r.throw.t0+.12,Math.min(r.throw.t1,r.throw.t0+.2+d1/TV_IN));
    if(r.throw.t2&&r.throw.to2){const d2=Math.hypot(r.throw.to2.x-r.throw.to.x,r.throw.to2.z-r.throw.to.z);r.throw.t2=Math.min(r.throw.t2,r.throw.t1+.5+d2/TV_IN);}}
  if(r.throw&&r.throw.t2&&r.throw.t2<r.throw.t1+.5)r.throw.t2=r.throw.t1+.5;/* 雙殺：二壘之後才傳一壘 */
  const arr=[];/* [壘號, 球到達時間, 物件, 欄位] */
  if(r.throw&&!r.throw.late){arr.push([at(r.throw.to),r.throw.t1,r.throw,'t1']);if(r.throw.to2)arr.push([at(r.throw.to2),r.throw.t2,r.throw,'t2']);}
  else if(r.throw&&r.throw.late)arr.push([1,r.throw.t1,r.throw,'t1']);
  if(r.relay&&r.relay.to){const bi=at(r.relay.to);if(bi)arr.push([bi,r.relay.t1,r.relay,'t1']);}
  if(r.tag&&r.L&&['FO','LO','PO','SF'].includes(r.type)){const to=r.tag3?{x:THIRD.x,z:THIRD.z}:{x:0,z:0},d=Math.hypot(to.x-r.L.x,to.z-r.L.z),t0=r.T+.35;r.tagThr={t0,t1:t0+.25+d/TV_TAG,to};arr.push([r.tag3?3:4,r.tagThr.t1,r.tagThr,'t1']);}
  const F=r.forced;
  moves.forEach(m=>{const hit=arr.find(x=>x[0]===m.b);if(!hit)return;let tb=hit[2][hit[3]];const dist=(m.b-m.a)*27.4;if(dist<=0)return;
    const contested=m.out||(F&&F.send&&F.thr&&m.pl===F.rn.pl)||(r.throw&&r.throw.late&&m.bat);if(!contested)return;
    if(m.out){if(m.end<tb+.15){const nv=dist/Math.max(.1,tb+.15-m.t0);if(nv>=3.6)m.v=Math.min(m.v,nv);else{hit[2][hit[3]]=Math.max((hit[2].t0||0)+.25,m.end-.15);}}}
    else if(m.end>tb-.12){const nv=dist/Math.max(.1,tb-.12-m.t0);if(nv<=10.8)m.v=Math.max(m.v,nv);else{const dl=m.end+.14-hit[2][hit[3]];hit[2][hit[3]]=m.end+.14;
      /* 低機率的安全上壘：外野手撿球時漏接、球彈開再撿起來，不是拿著球發呆 */if(hit[2]===r.relay&&dl>.25&&r.tF!=null&&r.tF<90){r.bobble={t:r.tF,dur:Math.min(dl,2.2)};r.relay.t0+=Math.min(dl,2.2);}}}
    m.end=m.t0+dist/m.v;});
  /* 長打：安全上壘的跑者要先到，回傳球才進壘（球晚一點回來，而不是跑者被放慢） */
  if(r.relay&&r.relay.to){const bi=at(r.relay.to);if(bi){let need=0;moves.forEach(m=>{if(m.out||m.b!==bi)return;if(F&&F.send&&F.thr&&m.pl===F.rn.pl)return;need=Math.max(need,m.end+.3-r.relay.t1);});
    if(need>.2&&!(F&&F.send&&F.thr&&F.to+1===bi)){/* 沒有阻殺機會：外野手馬上傳給轉傳的內野手，不是拿著球等跑者進壘 */const cut={x:r.P2.x*.35,z:Math.max(30,r.P2.z*.4)};r.relay.to=cut;r.relay.cut=true;r.relay.t1=r.relay.t0+Math.hypot(r.P2.x-cut.x,r.P2.z-cut.z)/30;}
    else if(need>0){r.relay.t0+=need;r.relay.t1+=need;if(r.tF!=null&&r.tF<90)r.tF+=need*.5;}}}
  if(r.tagThr){const bi=r.tag3?3:4;let need=0;moves.forEach(m=>{if(m.out||m.b!==bi)return;if(F&&F.send&&F.thr&&m.pl===F.rn.pl)return;need=Math.max(need,m.end+.35-r.tagThr.t1);});if(need>.2&&!(F&&F.send&&F.thr)){const cut={x:r.L.x*.35,z:Math.max(30,r.L.z*.4)},d=Math.hypot(cut.x-r.L.x,cut.z-r.L.z);r.tagThr={t0:r.tagThr.t0,t1:r.tagThr.t0+.25+d/TV_OF,to:cut,cut:true};r.tag3=false;}else if(need>0){r.tagThr.t0+=need;r.tagThr.t1+=need;}}
}
function planPlay(r){
  if(isDerby()){r.runs=0;G.moves=[];r.simEnd=Math.max(r.T+.3,1.6);r.anim=clamp(r.simEnd*.5,1.6,5);return;}
  const before=[...G.bases],bt=curBatter();G.scored=[];
  r.runs=applyBatted(r);
  const after=G.bases,moves=[],hr=r.type==='HR',caught=['FO','LO','PO','SF'].includes(r.type);
  before.forEach((rn,i)=>{if(!rn)return;let to=after.indexOf(rn);if(to<0)to=G.scored.includes(rn)?3:-1;
    const going=G.steal&&G.steal.runs.includes(i);
    const t0=caught&&(to>i||(r.forced&&r.forced.rn===rn))?r.T+.1:(caught&&to===-1?0:(going?-.6:0));
    moves.push({from:i,to,t0,v:hr?9:runSpd(rn.pl)*(caught&&!(to>i)?1:RUN_DASH),out:to<0,pl:rn.pl});});
  const bi=after.findIndex(x=>x&&x.pl===bt),bto=bi>=0?bi:(G.scored.some(x=>x&&x.pl===bt)?3:-1);
  moves.push({from:-1,to:bto,t0:.35,v:hr?9:r.ground&&r.tRun?27.4/Math.max(2.6,r.tRun-.35):runSpd(bt),out:bto<0,bat:true,pl:bt});/* 滾地球：動畫到一壘的時間和判決用的時間一致 */
  const F=r.forced;moves.forEach(m=>{const a=m.from+1;let b=m.to<0?a+1:m.to+1;if(m.to<0&&F&&F.send&&before[m.from]===F.rn)b=F.to+1;
    /* 第三個出局發生時，其他跑者照樣起跑往下一個壘包（只是不算分） */if(G.outs>=3&&!m.bat&&m.to===m.from&&m.from<3){b=a+1;m.v*=.85;if(caught)m.t0=0;}
    m.a=a;m.b=b;m.end=m.t0+(b-a)*27.4/m.v;});
  syncPlay(r,moves);
  G.moves=moves;G.scored=null;
  let end=r.T;if(r.throw)end=Math.max(end,(r.throw.t2||r.throw.t1));if(r.relay)end=Math.max(end,r.relay.t1);
  end=Math.max(end,...moves.map(m=>Math.min(m.end,hr?99:m.end)));
  r.simEnd=Math.max(end+.3,1.6);r.anim=r.type==='HR'?clamp(r.simEnd*.62,1.6,7.8):clamp(r.simEnd*.5,1.6,5);/* 全壘打繞壘不要以 2.5 倍速衝完 */
  G.close=null;if(F&&F.send&&F.thr){const m=moves.find(x=>x.pl===F.rn.pl);if(m)G.close={tArr:m.end,safe:!!F.safe,base:F.to,shown:false};}
  if(!G.close&&r.close1&&['GO','IH','BH','SAC'].includes(r.type)){const m=moves.find(x=>x.bat);if(m)G.close={tArr:m.end,safe:r.type==='IH'||r.type==='BH',base:0,shown:false};}/* 一壘千鈞一髮也播慢動作＋主審判決 */
  checkWalkoff();
}
function checkWalkoff(){if((G.mode==='game'||G.mode==='scenario')&&G.half===1&&G.inning>=G.N&&G.score[1]>G.score[0]){G.overPending=true;G.walkoff=true;}}
function paLabel(kind,info,t){
  if(kind==='ball')return '四壞';if(kind==='hbp')return '觸身';if(kind!=='inplay')return /不死/.test(t)?'不死三振':'三振';
  const r=info,sp=r.sp||0,d=sp<-12?'左':sp>12?'右':'中',m={'1B':'安','IH':'內安','BH':'短安','2B':'二','3B':'三','HR':'本'};
  if(m[r.type])return d+m[r.type];if(['FO','PO','SF'].includes(r.type))return r.type==='SF'?'犧飛':d+'飛';if(r.type==='LO')return d+'直';
  if(r.type==='DP')return '雙殺';if(r.type==='E')return '失誤';if(r.type==='SAC')return '犧打';if(r.type==='FC')return '野選';return d+'滾';}
/* 緊張局面：觀眾聲變大、節奏拍手 */
function tensionTick(dt){if(!G||isDerby()||!G.teams)return;G._tn=(G._tn||0)+dt;if(G._tn<.6)return;G._tn=0;const B=G.bases||[],diff=Math.abs(G.score[0]-G.score[1]);
  const l=Math.max((G.inning>=G.N&&diff<=1?1:0)+(B[0]&&B[1]&&B[2]?1:0)+(G.b===3&&G.s===2?1:0),tensionLevel());SND.setTension(l);if(l>=2&&['aim','wait','windup','handoff'].includes(G.state)&&!G.paused&&(G._hb=(G._hb||0)+1)%2===0)SND.heart();if(l&&['aim','wait','windup','handoff'].includes(G.state)&&!G.paused){SND.clap1();if(l>1)SND.clap1&&setTimeout(()=>SND.clap1(),300);}}
/* 依主場聯盟應援：美職電子風琴，其他鼓點小號 */
function homeCheer(){if(isDerby()||G.half!==1||!risp()||G._cheerAB)return;G._cheerAB=true;const id=G.teams[1].def.id;setTimeout(()=>{if(!G||G.paused)return;['mlb','nxt','lgd'].includes(id)?SND.organ():SND.drums();},500);}
/* 球評短評 */
function makeComment(kind,info,t,pre,abOver){const bt=curBatter(),pit=curPitcher(),k=/三振/.test(t)&&kind!=='inplay';
  if(k){pit.kStreak=(pit.kStreak||0)+1;if(pre.b===3&&pre.s===2)return '滿球數的頂尖對決，投手勝出！';if(pit.kStreak>=3)return `連續 ${pit.kStreak} 次三振，完全壓制！`;if(kind==='strike_c'&&pre.risp)return '站著被三振，錯失得分機會……';return null;}
  if(abOver||kind==='inplay')pit.kStreak=0;
  if(kind!=='inplay')return null;const r=info,my=G.score[G.half],op=G.score[1-G.half],bf=my-(r.runs||0);
  if(r.type==='HR'&&G.inning===1&&pre.first)return '首局首打席就開轟！';
  if(r.runs&&bf<op&&my>op)return '一棒逆轉戰局！';if(r.runs&&bf===op&&my>op)return '打破平手，超前比分！';
  if(HITS.has(r.type)&&r.runs>=2&&!G.bases.some(Boolean))return `清壘安打！一棒打回 ${r.runs} 分！`;
  if(r.type==='DP'&&pre.on)return '漂亮的雙殺，化解危機！';if(r.type==='HR'&&r.runs>=4)return '滿貫全壘打！全場沸騰！';return null;}
function showResult(t,sub,col,dur,abOver){G.resAge=0;bigText(t,sub,col,dur);G.abOver=abOver;G.state='result';G.timer=dur;updateControls();}
function endPitch(kind,info){
  const P=G.pitch,pit=curPitcher(),bt=curBatter();
  G.lastInfo={vel:Math.round(P.vel),name:PT[P.type].name};
  if(isDerby())return endDerbyPitch(kind,info);
  if(G.pchal)return endPchalPitch(kind);
  G._kSnap=null;if((SET.ump||bt.n==='唐納·川普')&&kind==='strike_c'&&G.s===2)G._kSnap={mom:G.mom?[...G.mom]:null,surge:G.surge?[...G.surge]:null,car:(()=>{try{return localStorage.getItem('bd_career');}catch(e){return null;}})(),ks:pit.kStreak,logLen:G.log.length,pf:{_xbh:pit._xbh,_bbr:pit._bbr,calm:pit.calm,_visited:pit._visited,_bp:pit._bp},hr:bt._hitRun,visit:G.visit,bpMsg:G._bpMsg};
  if(kind==='strike_s'&&bt.n==='Draymond Green'&&!isDerby()&&(batSide()==='R'?-P.fx:P.fx)>.26){G.draymondKick=1.8;SND.thud();G.toast={t:'🦶 Draymond Green 揮空後腿一甩，差點踢中捕手！',age:0};}
  pit.pc++;if(kind!=='ball'&&kind!=='hbp')pit.st.str++;{const mx=(pit.mix=pit.mix||{})[P.type]||(pit.mix[P.type]={n:0,s:0,v:0});mx.n++;mx.v+=P.vel;if(kind!=='ball'&&kind!=='hbp')mx.s++;}const bi=G.half,fi=1-G.half;
  {const e={x:P.fx,y:P.fy,kind,type:P.type,vel:P.vel};Object.defineProperty(e,'P',{value:P,enumerable:false});G.abPitches.push(e);}G.lastTypes.push(P.type);if(G.lastTypes.length>4)G.lastTypes.shift();
  let t='',subs=[],col='#fff',abOver=false,dur=1.1,voice='';const pre={b:G.b,s:G.s,risp:!!(G.bases[1]||G.bases[2]),on:G.bases.some(Boolean),first:G.inning===1&&bat().bi===0};
  const B=G.bases,noContact=kind==='ball'||kind==='strike_c'||kind==='strike_s';
  const wild=noContact&&B.some(Boolean)&&((P.fy<.22||Math.abs(P.fx)>.75)&&Math.random()<.4);
  const passed=!wild&&noContact&&B.some(Boolean)&&Math.random()<(P.type==='KN'?.06:.008);
  let runnersDone=false;
  if(kind==='ball'){
    pit._consecBalls=(pit._consecBalls||0)+1;
    if(pit.n==='金正恩'&&(Math.abs(P.fx)>.52||P.fy>1.42||P.fy<.12)){
      t='飛彈越過日本海！';subs.push('落入太平洋（不計壞球，直接重投）');col='#ffd23f';SND.boom();
      showResult(t,subs.join('｜'),col,1.8,false);return;
    }
    G.b++;t='壞球';col='#7fe39a';voice='壞球';
    if(G.b>=4){walkSnap();t='四壞球保送';abOver=true;runnersDone=true;bt.st.bb++;pit.st.bb++;const s0=G.score[G.half],pre4=B.slice();advance('BB');const rF=G.score[G.half]-s0;
      if(pit.n==='P. Diddy'){G.whiteParty=3.2;subs.push('🥂 又邀請一位打者參加白色派對！');SND.cheer(1.1,2.5);}
      /* 第四壞是活球：沒被擠的跑者遇到盜壘起跑或暴投／捕逸，照樣可以多推進一個壘 */
      if(wild||passed||G.steal){const run=G.steal?G.steal.runs:[];let moved=false;for(let i=2;i>=0;i--){const rn=B[i];if(!rn||rn!==pre4[i])continue;if(!(wild||passed||run.includes(i)))continue;if(i===2){B[2]=null;if(passed)G.ueNow=true;addRun(rn);G.ueNow=false;moved=true;}else if(!B[i+1]){B[i+1]=rn;B[i]=null;moved=true;}}
        if(moved)subs.push(wild?'暴投，跑者多推進一個壘':passed?'捕逸，跑者多推進一個壘':'盜壘的跑者順利進壘');G.steal=null;}
      const r=rF;bt.st.rbi+=r;if(r)subs.push('押回一分');voice='四壞球';logPlay(`${bt.n} 四壞球保送${r?'，押回一分':''}`);}}
  else if(kind==='strike_c'||kind==='strike_s'){pit._consecBalls=0;G.s++;G.ump={kind:kind==='strike_c'?(G.s>=3?'k_look':'strike'):(G.s>=3?'k_swing':''),age:0};if(!G.ump.kind)G.ump=null;t=kind==='strike_c'?'好球':(P.checkCalled?'半揮棒被判揮棒':'揮棒落空');col='#ff7a7a';voice='好球';
    if(G.s>=3){abOver=true;bt.st.ab++;bt.st.k++;pit.st.k++;voice='三振';
      /* 不死三振：一壘空或兩出局（含兩出局滿壘）。暴投／捕逸一定是不死三振；擦地球捕手有時沒接穩 */
      const elig=!B[0]||G.outs===2,dropped=elig&&(wild||passed||(P.fy<.25&&Math.random()<.45)),reach=dropped&&(wild||passed||Math.random()<.28);
      if(dropped&&!reach){runnersDone=true;
        /* 盜壘的跑者趁捕手處理打者時推進 */if(G.steal){G.steal.runs.slice().sort((a,b)=>b-a).forEach(i=>{if(B[i]&&i<2&&!B[i+1]){B[i+1]=B[i];B[i]=null;}});subs.push('跑者趁機推進');G.steal=null;}
        if(B[0]&&B[1]&&B[2]&&G.outs===2){t='不死三振，捕手踩本壘封殺！';outRec();subs.push('滿壘兩出局，捕手撿球踩本壘');logPlay(`${bt.n} 不死三振，捕手踩本壘封殺`);}
        else{t='不死三振，傳一壘刺殺！';outRec();subs.push('捕手漏接後撿球傳一壘');logPlay(`${bt.n} 不死三振，捕手傳一壘刺殺`);G.d3k={t:0,pl:bt};G.cam='wide';dur=Math.max(dur,2.1);}}
      else if(reach){
        runnersDone=true;if(passed){G.ueOuts=(G.ueOuts||0)+1;if(G.outs===2)G.ueAll=true;}
        if(wild||passed){const s0=G.score[G.half];if(passed)G.ueNow=true;advance('ADV1');G.ueNow=false;const r=G.score[G.half]-s0;subs.push((wild?'暴投':'捕逸')+'，跑者推進'+(r?`，得 ${r} 分`:''));}
        if(B[0]){const s1=G.score[G.half];if(passed)G.ueNow=true;advance('BB');G.ueNow=false;const r2=G.score[G.half]-s1;if(r2)subs.push(`擠回 ${r2} 分`);}else B[0]=runner(bt,!passed);
        t='不死三振！';subs.push('捕手漏接，打者衝上一壘');logPlay(`${bt.n} 不死三振上壘`);}
      else{t=kind==='strike_c'?'站著不動，三振！':'揮空三振！';outRec();SND.cheer(.35,1);logPlay(`${bt.n} ${kind==='strike_c'?'站著被三振':'揮棒落空三振'}`);}
      momAdd(fi,B.some(Boolean)?12:7);if(humanPitching())careerEvent('k',Math.round(P.vel));}}
  else if(kind==='foul'){pit._consecBalls=0;
    if(G.hit&&G.hit.bunt&&G.s===2){G.s=3;abOver=true;bt.st.ab++;bt.st.k++;pit.st.k++;outRec();t='觸擊界外，三振！';col='#ff7a7a';voice='三振';logPlay(`${bt.n} 兩好球觸擊界外被三振`);}
    else{if(G.s<2)G.s++;t='界外球';col='#ffd23f';if(G.steal)subs.push('跑者回壘');}
    G.steal=null;}
  else if(kind==='hbp'){t='觸身球';subs.push('打者保送上一壘');abOver=true;runnersDone=true;bt.st.hbp++;pit.st.hbp++;const s0=G.score[G.half];advance('BB');const r=G.score[G.half]-s0;bt.st.rbi+=r;if(r)subs.push('押回一分');col='#7fe39a';voice='觸身球';logPlay(`${bt.n} 觸身球${r?'，押回一分':''}`);}
  else if(kind==='inplay'){pit._consecBalls=0;const r=info,h=hitText(r);{const rad=(r.sp||0)*Math.PI/180,Lx=r.L&&r.type!=='HR'?r.L.x:(r.D||0)*Math.sin(rad),Lz=r.L&&r.type!=='HR'?r.L.z:(r.D||0)*Math.cos(rad);(G.spray=G.spray||[]).push({h:G.half,x:Lx,z:Lz,type:r.type,n:bt.n,t:h.t});}t=h.t;if(h.sub)subs.push(h.sub);if(r.runs)subs.push(`得 ${r.runs} 分`);if(r.type==='E')subs.push('打者上壘');if(r.ifr)subs.push('打者出局');if(r.dbl)subs.push('跑者來不及回壘，雙殺！');
    abOver=true;runnersDone=true;col=HITS.has(r.type)?'#ffd23f':r.type==='E'?'#7fe39a':'#9fd0ff';dur=r.type==='HR'?2.6:1.9;
    if(r.runs)G.cheer=Math.max(G.cheer||0,1.8);if(HITS.has(r.type)){momAdd(bi,r.type==='HR'?24:r.type==='1B'||r.type==='IH'||r.type==='BH'?8:13);if(humanBatting()){careerEvent('hit');if(r.type==='HR')careerEvent('hr',Math.round(r.D));}}
    if(r.type==='DP')momAdd(fi,14);if(r.type==='E')momAdd(bi,6);
    if(r.forced&&r.forced.send){const F=r.forced;subs.push(F.safe?`${F.rn.pl.n} 衝${['一','二','三','本'][F.to]}壘成功！`:`${F.rn.pl.n} 被阻殺在${['一','二','三','本'][F.to]}壘！`);if(!F.safe)momAdd(fi,12);}
    if(!HITS.has(r.type)&&!['E','SAC'].includes(r.type))voice=r.type==='DP'?'雙殺':'出局';
    logPlay(`${bt.n}：${h.t}${r.runs?`（得 ${r.runs} 分）`:''}`);}
  if(!runnersDone&&G.outs<3&&noContact){
    if(wild||passed){const s0=G.score[G.half];if(passed)G.ueNow=true;advance('ADV1');G.ueNow=false;const r=G.score[G.half]-s0;subs.push((wild?'暴投！':'捕逸！')+'跑者推進'+(r?'，得 1 分':''));logPlay((wild?'暴投':'捕逸')+'，跑者推進'+(r?'，得 1 分':''));G.steal=null;}
    else if(G.steal)resolveSteal(P,subs);
  }
  G.steal=null;
  if(kind==='ball'&&G.b>=4)momAdd(bi,4);
  if(abOver){const kk=/三振/.test(t)&&!/不死/.test(t);
    if(kk&&bt.n==='威爾·史密斯'){bt._oscarSlap=true;subs.push('怒氣蓄滿！下打席準備巴掌伺候');}
    if((kk||kind==='hbp')&&bt.n==='黃仁勳'){G.redAlert=2.8;G.spyLeak=G.inning;SND.siren();subs.push('🚨 抓姦反水！女間諜叛逃，本局暗號全數洩漏！');}
    if(kind==='inplay'&&info&&info.type==='HR'&&bt.n==='黃仁勳'){if(addRun(runner(bt))){info.runs=(info.runs||0)+1;bt.st.rbi++;}G.moneyRain=3.6;subs.push('💵 買越多賺越多！封口費額外 +1 分！');}
    if(kk&&pit.n==='奧本海默'){G.nuke=3.2;G.shake=1.3;G.catcherFly={t0:G.clock,dx:-.7};SND.boom();subs.push('☢️ 三位一體核爆三振！');
      const cp=proj(0,.8,-1.2);for(let i=0;i<85;i++){const ang=rnd(-Math.PI,0),spd=rnd(40,190);G.fx.push({x:cp.x+rnd(-18,18),y:cp.y,px:true,vx:Math.cos(ang)*spd*.6,vy:Math.sin(ang)*spd-60,t:0,life:rnd(1.4,2.4),c:['#ff4500','#ff8c00','#ffd23f','#555555'][i%4],r:rnd(4,10)});}
    }
    G.emoB=kk?{kind:'k',age:0,look:kind==='strike_c'||bt.n==='柯比·布萊恩'}:(kind==='ball'?{kind:'walk',age:0}:kind==='hbp'?(()=>{const hh=ZONE.top/1.07,fy=P.fy,loc=fy>1.12*hh?'arm':fy<.62*hh?'leg':'body',flip=bt.n==='新庄剛志'||Math.random()<.05,roll=!flip&&Math.random()<.05;/* 彩蛋：5% 機率（新庄剛志必定）原地後空翻；另外 5% 一路滾上一壘 */return {kind:'hbp',age:0,loc,tough:!flip&&!roll&&Math.random()<.3,flip,roll};})():null);
    if(kind==='hbp'&&!(G.emoP&&G.emoP.kind==='hrAllowed')&&Math.random()<.6)G.emoP={kind:'sorry',age:0};/* 投手舉手示意 */
    if(kk&&(pre.risp||G.outs>=3&&pre.on))G.emoP={kind:'pump',age:0,v:(Math.random()*3)|0};/* 三振後的投手反應：揮拳／低吼／指捕手 */if(kind==='inplay'&&info&&info.type==='HR')G.emoP={kind:'hrAllowed',age:0};G._cheerAB=false;
}
  {const cm=makeComment(kind,info,t,pre,abOver);if(cm)G.comment={t:cm,age:0};}
  if(kind==='hbp')dur=Math.max(dur,G.emoB&&G.emoB.roll?ROLL.t0+ROLL.T+1.6:G.emoB&&G.emoB.flip?3.9:G.emoB&&G.emoB.tough?2.5:3.1);/* 留時間給觸身球的反應動作 */
  if(abOver){dur=Math.max(dur,1.7);surgeTick();{const v0=G.visit;dramaAB(kind,info);if(G.visit&&G.visit!==v0)dur+=1.3;if(/三振/.test(t)&&!/不死/.test(t)&&showTunnel(true))dur=Math.max(dur,3);}(bt.st.pa=bt.st.pa||[]).push(paLabel(kind,info,t));}
  if(G.surgeMsg){subs.push(G.surgeMsg);G.surgeMsg=null;}
  if(G.stealAnim)dur=Math.max(dur,1.9);
  checkWalkoff();
  if(G.overPending){G.over=true;subs.push('再見比賽！');G.cheer=5;G.flash=2;}
  if(/三振/.test(t)&&!/不死/.test(t)&&pit.n==='奧薩瑪·賓拉登'&&(G.over||G.inning>=G.N)){G.blackout=4.5;SND.boom();subs.push('🌑 終結者熄燈收尾！球場陷入一片漆黑！');}
  if(voice)say(voice);
  showResult(t,subs.join('｜'),col,dur,abOver);
  if(bt.n==='唐納·川普'&&kind==='strike_c'&&!isDerby()){
    P.blown=true;P.trueCall='ball';G.chalOK={ti:G.half,P,kind:'strike_c'};G.chal[G.half]=Math.max(1,G.chal[G.half]);
    G.toast={t:'📢 FAKE NEWS！川普無視次數限制強制啟動 ABS 推翻判決！',age:0};
    G.aiChal={t:.35,P,trump:true};/* 走 AI 挑戰的計時：這段時間 skipResult 會被擋住，不會被連點吃掉 */
  }else{
    setupChallenge(P,kind,kind==='ball'&&abOver,wild||passed||!!G.stealAnim||(kind==='strike_c'&&runnersDone)||(G.over&&!(kind==='ball'&&abOver&&G._walkSnap)));
  }
}
function resolveSteal(P,subs){
  const B=G.bases,rs=G.steal.runs.filter(i=>B[i]),lead=rs[0];if(lead===undefined)return;
  const rn=B[lead],cat=catcherOf(fld());let p=clamp(.52+(hasT(rn.pl,'speed')?.12:0)-(hasT(cat,'arm')?.15:0)+(G.lead?.12:0)+(rn.pl.spd-70)*.016+(BREAKING.has(P.type)&&P.fy<.6?.08:0)-(lead===1?.08:0)-(P.vel>152?.05:0)-(Math.abs(P.fx)>.35&&P.fy>.8?.2:0),.08,.95);
  if(cat&&cat.n==='Draymond Green'){p=0;subs.push('🔒 大鎖鎖喉！Draymond Green 鐵壁阻殺！');}
  else if(rn.pl.n==='逃逸外勞'){SND.siren();G.sirenTimer=2.2;subs.push('🚨 警笛渦輪加速！');}
  else if(rn.pl.n==='麥可·傑克森'){subs.push('🕺 HEE-HEE！月球漫步倒著滑步盜壘！');}
  const ok=Math.random()<p,anim=[];G.snap={score:[...G.score],outs:G.outs,bases:[...B]};
  rs.forEach(i=>{const r=B[i];anim.push({from:i,to:i===lead&&!ok?-1:i+1,pl:r.pl});});
  let ended=false;rs.forEach(i=>{const r=B[i];if(ended){return;}if(i===lead&&!ok){B[i]=null;outRec();r.pl.st.cs++;if(G.outs>=3)ended=true;}else{B[i]=null;B[i+1]=r;/* 雙盜壘前跑者被刺殺時，後跑者的推進記野手選擇，不記盜壘 */if(ok){r.pl.st.sb++;if(humanBatting())careerEvent('sb');}}});
  if(ended)anim.forEach(a=>{if(a.from!==lead)a.to=a.from;});
  momAdd(ok?G.half:1-G.half,ok?6:8);
  const name=rs.length>1?'雙盜壘':`盜${lead===0?'二':'三'}壘`;
  subs.push(ok?`${rn.pl.n} ${name}成功！`:`${rn.pl.n} ${name}失敗，出局`);logPlay(ok?`${rn.pl.n} ${name}成功`:`${rn.pl.n} ${name}失敗`);
  G.stealAnim={moves:anim,to:lead+1,ok,t:0};G.cam='wide';
}
function endDerbyPitch(kind,info){
  if(G.derby.bp)return endBPPitch(kind,info);
  const D=G.derby;let t='',sub='',col='#fff',dur=.8;
  if(kind==='inplay'&&info.type==='HR'){D.hr++;D.streak++;const dd=Math.round(info.D);D.dist.push(dd);D.best=Math.max(D.best,dd);D.score+=dd>=130?2:1;
    let bonus=0;if(D.streak%3===0)bonus+=15;if(dd>=140)bonus+=15;D.t+=bonus;/* 全壘打大賽有初速加成，不計入生涯全壘打與成就 */
    t=D.streak>=3?`${D.streak} 連發！`:'全壘打！';sub=`飛行 ${dd} m｜初速 ${Math.round(info.ev)} km/h${bonus?`｜加時 +${bonus} 秒`:''}`;col='#ffd23f';dur=1.6;}
  else if(kind==='inplay'){D.streak=0;t=info.ground?'滾地球':'沒飛出去';sub=`${Math.round(info.D)} m`;col='#9fd0ff';dur=1.2;}
  else if(kind==='foul'){D.streak=0;t='界外';col='#ffd23f';}
  else if(kind==='strike_s'){D.streak=0;t='揮空';col='#ff7a7a';}
  else{t='不揮';col='#ccc';dur=.5;}
  showResult(t,sub,col,dur,kind==='inplay'||kind==='strike_s');
}
/* 全壘打重播：一壘側慢動作 */
function startReplay(){const h=G.hit;h.replayed=true;G.replay={t:0,timer:G.timer};h.clock=0;h.landAt=null;G.cam='replay';G.camCut=true;}
function endReplay(){if(!G.replay)return;G.timer=Math.max(G.replay.timer,.6);G.replay=null;G.hit.clock=G.hit.anim;G.cam='wide';G.camCut=true;}
function afterResult(){
  if(G.over)return gameOver();
  if(isDerby()){if(G.derby.t<=0)return derbyOver();return nextPitchSetup();}
  if(G.pendingEject){const E2=G.pendingEject,T=E2.T;G.pendingEject=null;if(T.lineup[E2.idx]===E2.o){const free=(T.bench||[]).findIndex(p=>!p.used);
    if(free>=0){const sub={...T.bench[free],used:true,st:{pa:[],ab:0,h:0,d:0,t:0,hr:0,rbi:0,bb:0,hbp:0,k:0,r:0,sb:0,cs:0,sf:0},pos:E2.o.pos};T.bench[free].used=true;T.lineup[E2.idx]=sub;(T.subs=T.subs||[]).push({o:E2.o,n:sub});G.bases.forEach((r,i)=>{if(r&&r.pl===E2.o)r.pl=sub;});}}}
  if(G.abOver){G._lastAB=(G.abPitches||[]).slice();G._walkSnap=null;G._bElb=null;bat().bi++;G.b=0;G.s=0;G.abPitches=[];G.lastTypes=[];G.ibbChecked=false;G.bunt=false;G.steal=null;G.swMode='normal';G.pickCount=0;G.balkWarned=false;G.lead=false;}
  if(!G.bases.some(Boolean))G.lead=false;
  if(G.outs>=3)return changeHalf();
  nextPitchSetup();
}
function changeHalf(){
  G.outs=0;G.ueAll=false;G.ueOuts=0;G.b=0;G.s=0;G.bases=[null,null,null];G.abPitches=[];G.lastTypes=[];G.ibbChecked=false;G.bunt=false;G.halfStart=true;G.steal=null;G.pickCount=0;G.lead=false;G.swMode='normal';
  if(G.mode==='scenario'){G.over=true;if(G.score[0]===G.score[1])G.tie=true;return gameOver();}
  const lim=G.N+3;
  if(G.half===0){
    if(G.inning>=G.N&&G.score[1]>G.score[0]){G.over=true;return gameOver();}
    G.half=1;G.line[1][G.inning-1]=G.line[1][G.inning-1]||0;
  }else{
    if(G.inning>=G.N&&G.score[0]!==G.score[1]){G.over=true;return gameOver();}
    if(G.inning>=lim&&!(G.cfg.tour&&G.cfg.tour.ko)){G.over=true;G.tie=true;return gameOver();}
    G.half=0;G.inning++;G.line[0][G.inning-1]=0;
  }
  let extra='';
  if(G.inning>G.N&&G.tb){const t=bat(),prev=t.lineup[(t.bi+8)%9];G.bases[1]={pl:prev,rp:curPitcher(),er:false};extra=`｜突破僵局：${prev.n} 站上二壘`;}
  const who=bat().def.name,you=G.pvp?(G.half===0?'P1 進攻':'P2 進攻'):(humanBatting()?'輪到你打擊':'輪到你投球');
  banner(`第 ${G.inning} 局${G.half?'下':'上'}${G.inning>G.N?'（延長賽）':''}`,`${who} 進攻 — ${you}${extra}`,2.2);
  saveGame();
}

/* ================= 更新 ================= */
const keys={};
function update(dt){
  if(!G||G.paused)return;
  G.clock+=dt;tickRings(dt);animEvents();batterStateTick(dt);
  /* 跑者一推進（盜壘、暴投、犯規…），牽制次數與犯規警告就重新計算 */{const sig=G.bases.map(b=>b?1:0).join('');/* 只看壘包佔據狀態：換代跑不算跑者推進 */if(G._pkSig!==sig){G._pkSig=sig;G.pickCount=0;G.balkWarned=false;}}if(G.big)G.big.age+=dt;if(G.shake>0)G.shake-=dt;if(G.spark)G.spark.t+=dt;if(G.flash>0)G.flash-=dt;
  if(G.d3k){const d=G.d3k,p=d.t;d.t+=dt;if(p<.82&&d.t>=.82){SND.glove(1);catchRing(FIRST.x,1.1,FIRST.z);}if(p<.95&&d.t>=.95)callPlay(false);}
  if(G.stealAnim){const sa=G.stealAnim;sa.t+=dt*(sa.t>.95&&sa.t<1.55?.3:1);if(sa.t>=1.3&&!sa.called){sa.called=true;callPlay(sa.ok);}}if(G.pickAnim){G.pickAnim.t+=dt;if(G.pickAnim.t>1.2){G.pickAnim=null;G.snap=null;}}
  G.fx=G.fx.filter(p=>{p.t+=dt;if(p.w){/* 世界座標的土屑：真的重力，落地就停 */p.wx+=p.vx*dt;p.wz+=p.vz*dt;p.wy+=p.vy*dt;p.vy-=9.8*dt;if(p.wy<(p.fy||0)){p.wy=p.fy||0;p.vx*=.6;p.vz*=.6;p.vy=0;}return p.t<p.life;}p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy+=30*dt;return p.t<p.life;});
  if(G.cheer>0)G.cheer=Math.max(0,G.cheer-dt);if(G.homeFlash>0)G.homeFlash-=dt;if(G.stamp)G.stamp.age+=dt;if(G.ump)G.ump.age+=dt;if(G.fb)G.fb.age+=dt;if(G.emoB)G.emoB.age+=dt;if(G.emoP)G.emoP.age+=dt;if(G.bbp)G.bbp.age+=dt;if(G.comment)G.comment.age+=dt;if(G.flashSoft>0)G.flashSoft-=dt;if(G.dim>0)G.dim-=dt;
  for(const tk of['sirenTimer','kobeFog','moneyRain','redAlert','draymondKick','trumpWall','whiteParty','nuke','blackout'])if(G[tk]>0)G[tk]=Math.max(0,G[tk]-dt);
  tensionTick(dt);if(G.abs)absTick(dt);if(!G.chal)G.chal=[2,2];if(G.qual)G.qual.age+=dt;if(G.trans!=null&&G.trans<1)G.trans=Math.min(1,G.trans+dt/.45);
  if(G.hitstop>0){G.hitstop-=dt;return;}
  if(G.hit&&!G.hit.foul&&G.cam==='catcher'&&(G.hit.type==='HR'?(G.hit.real||0)>(['ortiz','griffey'].includes(batStyle(curBatter()).sig)?1.65:(G.hit.D||0)>=125||batStyle(curBatter()).sig==='batflip'?1.55:1.05):G.hit.clock>.32)&&G.state!=='decide'){G.cam='wide';G.camCut=true;if(G.hit.type==='HR'){G.flash=3;G.fireworks=4;G.cheer=3.5;if(G.half===1)G.homeFlash=3;}}
  if(G.fireworks>0){G.fireworks-=dt;if(Math.random()<dt*3)spawnFirework();}
  if(isDerby()&&['wait','windup','flight'].includes(G.state)&&G.derby.t>0)G.derby.t=Math.max(0,G.derby.t-dt);
  if(G.toast){G.toast.age+=dt;if(G.toast.age>3)G.toast=null;}
  if(humanBatting()){
    const sp=1.3*dt,wa=!blindPitch();if(keys.ArrowLeft||(wa&&keys.a))G.pciT.x-=sp;if(keys.ArrowRight||(wa&&keys.d))G.pciT.x+=sp;if(keys.ArrowUp||(wa&&keys.w))G.pciT.y+=sp;if(keys.ArrowDown||(wa&&keys.s))G.pciT.y-=sp;
    G.pciT=clampReach(G.pciT.x,G.pciT.y);
    const vmax=PCIV[G.diff]*dt,dx=G.pciT.x-G.pci.x,dy=G.pciT.y-G.pci.y,d=Math.hypot(dx,dy);
    if(d<=vmax)G.pci={...G.pciT};else G.pci={x:G.pci.x+dx/d*vmax,y:G.pci.y+dy/d*vmax};
  }
  if(G.swing)G.swing.clock+=dt;
  dramaUpdate(dt);
  switch(G.state){
    case 'banner':G.timer-=dt;if(G.timer<=0)nextPitchSetup();break;
    case 'wait':G.timer-=dt;if(G.timer<=0)startWindup();break;
    case 'meter':{const m=G.meter,sp=1.5*(1+fatigue(curPitcher())*.6);m.v+=m.dir*sp*dt;if(m.v>1){m.v=2-m.v;m.dir=-1;}if(m.v<0){m.v=-m.v;m.dir=1;}if(G.hold)G.hold.t+=dt;break;}
    case 'windup':G.wclock+=dt;if(G.wclock>=1.1)release();break;
    case 'flight':G.wclock+=dt;updateFlight(dt);break;
    case 'hit':G.wclock+=dt;if(G.pendingDec&&G.hit&&simTime(G.hit)>=G.hit.T){const {r,d}=G.pendingDec;G.pendingDec=null;startDecision(r,d);break;}updateHit(dt);playEvents(G.hit,dt);break;
    case 'result':G.resAge=(G.resAge||0)+dt;G.wclock+=dt;
      if(G.replay){const R=G.replay;R.t+=dt;G.hit.clock+=dt*.55;const b=hitBallPos(G.hit);if(R.t>5||(b&&b.hidden&&R.t>1)){if(!R.endT)R.endT=R.t;}if(R.endT&&R.t>R.endT+.9)endReplay();break;}
      G.timer-=dt;if(G.hit&&!G.hit.foul)G.hit.clock+=dt;
      if(G.hit&&G.hit.type==='HR'&&!G.hit.replayed&&!isDerby()&&G.resAge>1.1){startReplay();break;}
      if(G.timer<=0)afterResult();break;
  }
}
function spawnFirework(){const x=rnd(.15,.85)*W,y=rnd(.06,.24)*H,c=['#ff5d5d','#ffd23f','#6fd3ff','#9dff6a','#ff9ff3'][(Math.random()*5)|0];
  for(let i=0;i<26;i++){const a=i/26*Math.PI*2,s=rnd(60,120);G.fx.push({x,y,px:true,vx:Math.cos(a)*s,vy:Math.sin(a)*s,t:0,life:1.1,c});}SND.pop2();}
function updateFlight(dt){
  const P=G.pitch;P.clock+=dt;const Ta=P.T,t=P.clock/P.T;
  if(t<1.02){const b=ballPos(P,t);G.trail.push(b);if(G.trail.length>7)G.trail.shift();
    if(P.pitcher&&P.pitcher.n==='金正恩'&&P.type==='RF'&&G.fx.length<280){
      for(let i=0;i<3;i++)G.fx.push({w:true,wx:b.x+rnd(-.05,.05),wy:b.y+rnd(-.05,.05),wz:b.z+rnd(-.1,.1),fy:-9,vx:rnd(-.3,.3),vy:rnd(.1,.5),vz:rnd(.2,.8),t:0,life:rnd(.45,.75),c:i===0?'rgba(255,140,40,.9)':'rgba(245,248,255,.75)',rm:rnd(.03,.07)});
    }}
  if(!P.done){
    if(humanBatting()){
      if(G.bunt){if(P.clock>=Ta)judgeBunt();}
      else if(P.swingAt!==null){const tc=P.swingAt+SWT[G.diff],eW=.09*(pciRadius().e||1)+.03;/* 明顯太早：球棒掃過的那一刻就判揮空，不等球進壘 */if(P.clock>=Math.min(Math.max(Ta,tc),Ta+lateLimit(P))||(tc<Ta-eW&&P.clock>=tc)){const L=lateLimit(P),dtc=tc-Ta;
        /* 球過本壘到進手套只有一兩幀：把這段實際可揮的時間對應到判定的晚揮區間，晚揮才打得出反方向或界外 */judgeHuman(dtc>0?Math.min(dtc,L)/L*.083:dtc);if(G.fb&&dtc<0&&P.clock<Ta)G.fb.hold=true;if(G.state==='hit')return;}}
      else if(P.clock>=Ta+lateLimit(P)){P.done=true;let r=umpCall(P,takeCall(P));if(P.check&&r==='ball'&&Math.random()<.3){r='strike_s';P.checkCalled=true;}P.result=r;}
    }else{
      const a=P.ai;
      if(a.swing&&!a.bunt&&!G.swing&&P.clock>=a.ts)G.swing={clock:0,pci:{x:P.fx,y:P.fy}};
      if(P.clock>=Ta){
        if(a.bunt&&a.contact){G.swing={clock:0,pci:{x:P.fx,y:P.fy},bunt:true};applyBunt(a.o,ballPos(P,1));return;}
        if(a.swing&&a.contact){startContact(a.ev,a.la,a.spray,a.foul,a.q,ballPos(P,1));return;}
        P.done=true;P.result=a.swing?'strike_s':umpCall(P,takeCall(P));
      }
    }
  }
  /* 觸身球：球打在身上就停，不會進捕手手套；悶響＋觀眾驚呼，球彈開 */if(P.done&&!P.gone&&P.result==='hbp'&&t>=.99){P.gone=true;P.hbp={at:ballPos(P,1),t0:G.clock,side:batSide()};SND.thud();SND.oh();G.shake=.12;catchRing(P.hbp.at.x,P.hbp.at.y,P.hbp.at.z);endPitch('hbp');return;}
  if(P.done&&!P.gone&&t>=MITT_T){P.gone=true;P.caught=true;SND.pop();if(P.check&&!isDerby()&&(P.result==='ball'||P.result==='strike_s')){G.appeal={age:0,res:P.result};G.state='appeal';}else endPitch(P.result);}
}
function takeCall(P){
  const side=batSide(),ins=side==='R'?-P.fx:P.fx;
  /* 3D 打者身體中心約在本壘中心外 1.1 m，軀幹＋手臂厚度約 ±0.4 m */
  {const hh=ZONE.top/1.07;if(ins>.66&&ins<1.45&&P.fy>.2*hh&&P.fy<1.85*hh&&!isDerby())return 'hbp';}
  return inZone(P.fx,P.fy)?'strike_c':'ball';
}
function closeScale(){const h=G.hit,c=G.close;if(!c||!h||!h.simEnd)return 1;const t=simTime(h);if(t>=c.tArr&&!c.shown){c.shown=true;callPlay(c.safe);}return t>c.tArr-.45&&t<c.tArr+.35?.3:1;}
function callPlay(safe){G.stamp={t:safe?'SAFE':'OUT',col:safe?'#3fd47a':'#ff4d5e',age:0};G.ump={kind:safe?'safe':'out',age:0};SND.pop();SND.cheer(.5,1);}
function updateHit(dt){
  {const hh=G.hit;if(hh&&hh.wall&&!hh._thud&&hh.simEnd&&simTime(hh)>=hh.T){hh._thud=true;SND.thud();G.shake=Math.max(G.shake||0,.1);}
   if(hh&&hh.kobeChopper&&!hh._chopBoom&&hh.simEnd&&simTime(hh)>=hh.T-.25){
     hh._chopBoom=true;hh.crater={x:hh.L.x,z:hh.L.z,t:0};G.kobeCrater={x:hh.L.x,z:hh.L.z,st:G.inning+'-'+G.half};SND.boom();G.shake=1.2;G.flash=1.5;
     bigText('💥 濃霧直升機墜毀！','氣浪震飛外野手，變成分數全壘打！','#ff4d5e',2.2);
     const cp=proj(hh.L.x,1.5,hh.L.z);for(let i=0;i<60;i++){const a=rnd(0,Math.PI*2),sp=rnd(30,170);G.fx.push({x:cp.x,y:cp.y,px:true,vx:Math.cos(a)*sp,vy:Math.sin(a)*sp-40,t:0,life:rnd(.8,1.6),c:['#ff4500','#ffd23f','#222222'][i%3],r:rnd(3,8)});}
   }}
  const h=G.hit;h.real=(h.real||0)+dt;h.clock+=dt*(!h.foul&&h.type==='HR'&&G.cam==='catcher'?.3:1)*closeScale();
  if(h.foul){if(h.clock>=h.T)endPitch('foul');return;}
  if(h.clock>=h.anim+.1)endPitch('inplay',h);
}
function simTime(h){return clamp(h.clock/h.anim,0,1.25)*h.simEnd;}
function arcTo(a,b,s,hgt=.8,y0=1.4){return {x:lerp(a.x,b.x,s),y:y0+Math.sin(s*Math.PI)*hgt,z:lerp(a.z,b.z,s)};}
function hitBallPos(h){
  if(h.foul){const u=h.clock/h.T,dir=h.spray<0?-1:1;return {x:h.x0+dir*u*6,y:h.y0+Math.sin(u*Math.PI)*3+u*2,z:h.z0-u*5*(h.la>20?1:.3)+(h.la>20?0:u*10)};}
  const t=simTime(h),u={x:Math.sin(h.sp*Math.PI/180),z:Math.cos(h.sp*Math.PI/180)};
  const f=G.fielders[h.fi];{const tb=throwBall(h,t);if(tb)return tb;}
  /* 外野撿球、回傳 */
  if(h.P2&&t>=h.T){
    if(t<h.tF){const s=ease(clamp((t-h.T)/Math.max(.2,h.tF-h.T),0,1)),wd=h.wall?Math.max(0,1-(t-h.T)/.45):0;return {x:lerp(h.L.x,h.P2.x,s),y:Math.abs(Math.sin(s*Math.PI*2))*.35*(1-s)+(h.hW||0)*wd*wd,z:lerp(h.L.z,h.P2.z,s)};}
    if(h.bobble&&t>=h.bobble.t&&t<h.bobble.t+h.bobble.dur){const u=(t-h.bobble.t)/h.bobble.dur,g0=gloveOf(f),dx=Math.sin(h.sp*Math.PI/180),dz=Math.cos(h.sp*Math.PI/180),r1=Math.min(1.6,.6+h.bobble.dur*.6)*Math.sin(Math.PI*Math.min(1,u*1.25)*.5);return {x:g0.x+dx*r1,y:Math.max(.05,1.15*(1-u*1.4)+.5*Math.sin(Math.PI*Math.min(1,u*2.2)))*(u<.7?1:Math.max(0,1-(u-.7)*3))+(u>.85?1.1*(u-.85)/.15:0),z:g0.z+dz*r1};}
    if(t<h.relay.t0)return {...gloveOf(f)};
    const s=clamp((t-h.relay.t0)/(h.relay.t1-h.relay.t0),0,1);return arcTo(h.P2,h.relay.to,s,2.5,1.6);
  }
  if(h.ground){
    if(t>=h.T&&h.type==='E'&&h.e2){const ep=errPlan(h),w=ep.wild;if(t<w.t0)return {...gloveOf(f)};if(t<w.t1){const s=(t-w.t0)/(w.t1-w.t0);return {x:lerp(w.a.x,w.b.x,s),y:lerp(1.6,2.1,s)+Math.sin(s*Math.PI)*.8,z:lerp(w.a.z,w.b.z,s)};}
      const s=clamp((t-w.t1)/(ep.rT-w.t1),0,1),e=1-Math.pow(1-s,2);return {x:lerp(w.b.x,ep.rest.x,e),y:Math.abs(Math.sin(s*Math.PI*2.5))*(1-s)*.9,z:lerp(w.b.z,ep.rest.z,e)};}
    if(t>=h.T&&h.type==='E'){const s=clamp((t-h.T)/.7,0,1);return {x:h.L.x+u.x*6*s,y:Math.abs(Math.sin(s*Math.PI*2))*.4,z:h.L.z+u.z*6*s};}
    if(h.throw&&t>=h.T){
      if(h.throw.self||t<h.throw.t0)return {...gloveOf(f)};
      if(h.throw.to2&&t>=h.throw.t1){if(t<h.throw.t1+.55)return {x:h.throw.to.x,y:1.3,z:h.throw.to.z};
        const s=clamp((t-h.throw.t1-.55)/(h.throw.t2-h.throw.t1-.55),0,1);return arcTo(h.throw.to,h.throw.to2,s,.8,1.5);}
      const s=clamp((t-h.throw.t0)/(h.throw.t1-h.throw.t0),0,1);return arcTo(h.L,h.throw.to,s,.8,1.4);}
    const s=clamp(t/h.T,0,1),d=h.D*(1-Math.pow(1-s,1.6));
    return {x:d*u.x,y:(1-s)*Math.abs(Math.sin(s*Math.PI*3))*.9+h.y0*Math.max(0,1-s*5),z:d*u.z};
  }
  const s=clamp(t/h.T,0,1),caught=['FO','LO','PO','SF'].includes(h.type);
  if(h.type==='HR'){const d=h.D*(1-Math.pow(1-s,1.3)),bhk=curBatter()&&curBatter().n==='史蒂芬·霍金'&&s>=.48;
    if(bhk&&!h._bhSnd){h._bhSnd=true;SND.blackhole();G.toast={t:'🕳️ 史蒂芬·霍金黑洞重力場吞噬了這顆全壘打球！',age:0};}
    return {x:d*u.x,y:h.y0*(1-s)+4*h.apex*s*(1-s)+s*6,z:d*u.z,hidden:s>=1||bhk||(h.kobeChopper&&s>.42),blackhole:bhk,bhPos:curBatter()&&curBatter().n==='史蒂芬·霍金'?{x:h.D*(1-Math.pow(.52,1.3))*u.x,y:h.y0*.52+4*h.apex*.48*.52+2.88,z:h.D*(1-Math.pow(.52,1.3))*u.z}:null};}
  if(s<1){const d=h.D*(1-Math.pow(1-s,1.3)),endY=caught||h.type==='E'?1.6:h.wall?(h.hW||1.5):0;return {x:d*u.x,y:lerp(h.y0,endY,s)+4*h.apex*s*(1-s),z:d*u.z};}
  if(h.type==='E'){const k=clamp((t-h.T)/.8,0,1);return {x:h.L.x+u.x*4*k,y:1.6*(1-k)+Math.sin(k*Math.PI)*1.2,z:h.L.z+u.z*4*k};}
  return {...gloveOf(f),y:1.35};
}
function updateFielders(h){
  G.fielders.forEach(f=>{f.run=false;f.x=f.x0;f.z=f.z0;});
  if(G.stealAnim){const sa=G.stealAnim,cov=G.fielders.find(q=>q.k===(sa.to===1?'SS':'3B')),k=clamp(sa.t/.8,0,1),tg=BASES[sa.to+1];cov.x=lerp(cov.x0,tg[0]+.6,k);cov.z=lerp(cov.z0,tg[1]-.4,k);cov.run=k<1;return;}
  if(G.d3k){const k=clamp(G.d3k.t/.6,0,1),fb=G.fielders.find(q=>q.k==='1B'),c=G.fielders.find(q=>q.k==='C');fb.x=lerp(fb.x0,FIRST.x-.2,k);fb.z=lerp(fb.z0,FIRST.z+.4,k);fb.run=k<1;c.x=lerp(0,.5,clamp(G.d3k.t/.3,0,1));c.z=lerp(-1.2,-2.4,clamp(G.d3k.t/.3,0,1));c.run=G.d3k.t<.3;return;}
  if(G.pickAnim){const pa=G.pickAnim,cov=G.fielders.find(q=>q.k===(pa.base===0?'1B':pa.base===1?'SS':'3B')),k=clamp(pa.t/.5,0,1),tg=BASES[pa.base+1];cov.x=lerp(cov.x0,tg[0]+(pa.base===0?.5:-.5),k);cov.z=lerp(cov.z0,tg[1]+.3,k);cov.run=k<1;return;}
  if(!h||h.foul||!h.simEnd)return;const t=simTime(h),f=G.fielders[h.fi];if(!f)return;
  const caught=['FO','LO','PO','SF'].includes(h.type);
  if(h.P2){const k=clamp(t/h.tF,0,1);f.x=lerp(f.x0,h.P2.x,ease(k));f.z=lerp(f.z0,h.P2.z,ease(k));f.run=k<1;}
  else if(h.type==='HR'){const k=clamp(t/h.T,0,1)*.8;f.x=lerp(f.x0,h.L.x*.85,k);f.z=lerp(f.z0,Math.min(h.L.z,115)*.97,k);f.run=k<.8;}
  else{const tArr=h.ground?(h.T):h.T;const k=clamp(t/Math.max(.3,tArr),0,1);f.x=lerp(f.x0,h.L.x,ease(k));f.z=lerp(f.z0,h.L.z,ease(k));f.run=k<1;
    if(h.type==='E'&&t>h.T){const ep=errPlan(h),pk=G.fielders.find(q=>q.k===ep.pk)||f,t0=ep.tPick-(h.e2?1.4:.9),k2=clamp((t-t0)/(ep.tPick-t0),0,1);const sx=pk===f?f.x:pk.x0,sz=pk===f?f.z:pk.z0;
      if(pk!==f&&h.e2&&t<t0){const k1=clamp(t/h.T,0,1);pk.x=lerp(pk.x0,FIRST.x+.3,k1);pk.z=lerp(pk.z0,FIRST.z,k1);}else{pk.x=lerp(pk===f?f.x:FIRST.x+.3,ep.rest.x-.3,ease(k2));pk.z=lerp(pk===f?f.z:FIRST.z,ep.rest.z-.4,ease(k2));pk.run=k2>0&&k2<1;}}
    if(h.throw&&h.throw.self&&t>h.T){const k2=clamp((t-h.T)/(h.throw.t1-h.T),0,1);f.x=lerp(h.L.x,FIRST.x,k2);f.z=lerp(h.L.z,FIRST.z,k2);f.run=k2<1;}}
  if(h.ground&&h.throw&&h.throw.cover==='P'){const pc=G.fielders.find(q=>q.k==='P'),k=clamp((t-.25)/Math.max(.3,h.throw.tP-.25),0,1);pc.x=lerp(pc.x0,FIRST.x-.4,ease(k));pc.z=lerp(pc.z0,FIRST.z-.3,ease(k));pc.run=k>0&&k<1;}
  if(h.ground&&h.throw&&!h.throw.self&&f.k!=='1B'){const fb=G.fielders.find(q=>q.k==='1B'),k=clamp(t/.9,0,1);fb.x=lerp(fb.x0,FIRST.x-.3,k);fb.z=lerp(fb.z0,FIRST.z+.3,k);fb.run=k<1;}
  if(h.type==='DP'||h.type==='FC'){const cov=G.fielders.find(q=>q.k===(h.sp<0?'2B':'SS'));if(cov!==f){const k=clamp(t/1,0,1);cov.x=lerp(cov.x0,.6,k);cov.z=lerp(cov.z0,38.4,k);cov.run=k<1;}}
  /* 中繼／補位：擊球後就開始平滑跑去，不等傳球才瞬移；補位的人絕不是拿球的人 */
  if(h.relay&&h.relay.to){const cut=G.fielders.find(q=>q.k===relayCoverK(h));if(cut&&cut!==f){const bi=baseIdx(h.relay.to),tg=bi===4?{x:0,z:-.6}:bi===3?{x:-18.6,z:19.4}:h.relay.to,k=clamp((t-.25)/Math.max(.6,h.relay.t0-.25,h.relay.t1-.6),0,1);cut.x=lerp(cut.x0,tg.x,sstep(k));cut.z=lerp(cut.z0,tg.z,sstep(k));cut.run=k>0&&k<1;}}
  if(h.type==='E'&&h.L){const ck=errCoverK(h);if(ck){const cv=G.fielders.find(q=>q.k===ck),ep=errPlan(h);if(cv&&cv!==f&&cv.k!==ep.pk){const k=clamp((t-.25)/Math.max(.6,ep.seg.t1-.45),0,1);cv.x=lerp(cv.x0,.6,ease(k));cv.z=lerp(cv.z0,38.4,ease(k));cv.run=k>0&&k<1;}}}
  if(caught&&h.tag){const c=G.fielders.find(q=>q.k==='C');c.x=0;c.z=-.6;}
  if(h.tagThr&&!h.tagThr.cut&&h.tagThr.to.x<0){const c=G.fielders.find(q=>q.k==='3B'),k=clamp((t-h.T)/1.2,0,1);c.x=lerp(c.x0,THIRD.x+.4,k);c.z=lerp(c.z0,THIRD.z-.4,k);c.run=k>0&&k<1;}
  /* 一壘手啟動雙殺：投手補位一壘接回傳 */
  /* 長打回傳本壘／三壘：投手跑去後方補位 */
  if(h.relay&&h.relay.to){const pc=G.fielders.find(q=>q.k==='P');if(pc&&G.fielders[h.fi]!==pc&&relayCoverK(h)!=='P'&&!(h.throw&&h.throw.cover==='P')){const bi=baseIdx(h.relay.to),tg=bi===4?{x:-3,z:-6.5}:bi===3?{x:-25,z:15.5}:null;if(tg){const d=Math.hypot(tg.x-pc.x0,tg.z-pc.z0),k=clamp((t-.3)/(d/7.2),0,1);pc.x=lerp(pc.x0,tg.x,ease(k));pc.z=lerp(pc.z0,tg.z,ease(k));pc.run=k>0&&k<1;}}}
  if(h.ground&&h.throw&&h.throw.to2&&f.k==='1B'){h._p1=true;const pc=G.fielders.find(q=>q.k==='P'),k=clamp((t-.25)/Math.max(.4,(h.throw.t2-.3)-.25),0,1);pc.x=lerp(pc.x0,FIRST.x-.4,ease(k));pc.z=lerp(pc.z0,FIRST.z-.3,ease(k));pc.run=k>0&&k<1;}
}
function pathPos(p,to){p=clamp(p,0,4);const i=Math.min(3,Math.floor(p)),f=p-i;const a=BASES[i],b=BASES[i+1];const q={x:lerp(a[0],b[0],f),z:lerp(a[1],b[1],f)};
  /* 香蕉弧線：要繼續推進的壘包前先往外擴、再切壘包內角 */if(to!=null){for(let k=1;k<=3;k++){if(to<k+.3)break;const u=(p-(k-.38))/.38;if(u<=0||u>=1)continue;const B=BASES[k],ox=B[0]-0,oz=B[1]-19.4,ol=Math.hypot(ox,oz)||1,w=1.5*Math.sin(Math.PI*u)*(1-.35*u);q.x+=ox/ol*w;q.z+=oz/ol*w;}}
  /* 跑一壘（不繞壘）：最後 13 m 走界外側的跑壘道，踩壘包外側，不會穿過一壘手 */if(to!=null&&to<1.3&&p>.4&&p<=1.25){const w=.38*sstep((p-.45)/.3)*(p>1?Math.max(0,1-(p-1)/.25):1);q.x+=.7071*w;q.z-=.7071*w;}
  return q;}
function moverPos(m,t){const D=m.b-m.a,T=Math.abs(D)*27.4/m.v,tau=Math.max(0,t-m.t0);let p;
  /* 起跑加速：前段等加速、之後等速，到達下一壘的時間不變 */if(T>0&&D>0&&!m.noAcc){const Ta=Math.min(.9,T*.4),vp=1/(T-Ta/2),u=tau>=T?1:tau<Ta?vp*tau*tau/(2*Ta):vp*(tau-Ta/2);p=m.a+D*Math.min(1,u);}else p=m.a+Math.min(D,tau*m.v/27.4);if(m.fix){const k=clamp((t-m.fix.t)/m.fix.dur,0,1);p=clamp(p+m.fix.d*(1-k*k*(3-2*k)),Math.min(m.a,m.b),Math.max(m.a,m.b));}return {p,done:t>=m.end};}

/* ================= 特性與情境加成 ================= */
const hasT=(p,id)=>!!(p&&p.tr&&p.tr.includes(id));
const risp=()=>!!(G.bases[1]||G.bases[2]);
const lateClose=()=>G.inning>=inn9(8)&&Math.abs(G.score[0]-G.score[1])<=2;
function batterMods(b){
  let con=0,pow=0,r=1,ev=0;
  if(hasT(b,'risp')&&risp()){pow+=10;con+=5;}
  if(hasT(b,'clutch')&&lateClose()){pow+=6;con+=6;}
  if(hasT(b,'power'))ev+=6;
  if(hasT(b,'contact'))r*=1.1;
  if(G.surge&&G.surge[G.half]>0){r*=1.12;ev+=4;}
  const c=b.cond||0;con+=c*2;pow+=c*2;ev+=c;
  return {con,pow,r,ev};
}
function pitcherMods(p,type){
  let vel=0,stuff=1,sd=1;
  if(hasT(p,'heater')&&HEAT.has(type)){vel+=3;stuff*=1.04;}
  if(hasT(p,'closer')&&G.inning>=Math.min(9,G.N))stuff*=1.1;
  if(hasT(p,'ace')&&G.bases&&risp())sd*=.8;
  if(hasT(p,'gyro')&&BREAKING.has(type))stuff*=1.08;
  if(G.surge&&G.surge[1-G.half]>0){sd*=.8;stuff*=1.04;}
  const c=p.cond||0;stuff*=1+c*.02;sd*=1-c*.06;vel+=c*.6;
  return {vel,stuff,sd};
}
const catcherOf=t=>t.lineup.find(p=>p.pos==='C');

/* ================= 冷熱區（每位打者固定，由名字與能力產生） ================= */
function hashStr(s){let h=2166136261;for(const c of String(s)){h^=c.charCodeAt(0);h=Math.imul(h,16777619);}return h>>>0;}
function zoneMap(p){
  if(p.zm)return p.zm;let s=hashStr(p.n)||7;const R=()=>{s=(s*16807)%2147483647;return s/2147483647;};
  const z=[0,0,-1, 0,1,0, 0,0,-1];/* 列：上中下；欄：內、中、外 */
  if(p.pow>=86){z[6]=1;z[3]=1;}if(p.pow>=92)z[0]=1;
  if(p.con>=84){z[5]=1;z[8]=0;}if(p.eye>=88)z[2]=0;
  if(p.con<72)z[7]=-1;
  for(let i=0;i<2;i++){const k=(R()*9)|0;z[k]=clamp(z[k]+(R()<.5?1:-1),-1,1);}
  z[4]=Math.max(z[4],0);
  p.zm=z;return z;
}
function zoneCell(px,py,side){
  const rel=side==='R'?-px:px,h=(ZONE.top-ZONE.bot)/3,w=ZONE.hw*2/3;
  const col=rel>w/2?0:rel<-w/2?2:1,row=py>ZONE.bot+2*h?0:py>ZONE.bot+h?1:2;return row*3+col;
}
function zoneVal(b,px,py,side){return zoneMap(b)[zoneCell(px,py,side)];}

/* ================= 氣勢 ================= */
function momAdd(team,v){
  if(isDerby()||!G.mom)return;
  G.mom[team]=clamp(G.mom[team]+v,0,100);if(v>0)G.mom[1-team]=Math.max(0,G.mom[1-team]-v*.35);
  if(G.mom[team]>=100){G.mom[team]=0;G.surge[team]=3;G.surgeMsg=`${G.teams[team].def.abbr} 氣勢爆發！`;logPlay(`${G.teams[team].def.abbr} 氣勢爆發`);}
}
function surgeTick(){for(let i=0;i<2;i++)if(G.surge[i]>0)G.surge[i]--;}

/* ================= 守備佈陣 ================= */
const ALIGN={std:'標準',in:'內野趨前',dp:'防雙殺',deep:'外野深遠'};
const ALIGN_ORDER=['std','in','dp','deep'];
function alignPos(k,x,z,a){
  if(a==='in'&&['1B','2B','SS','3B'].includes(k))return [x*.9,z-(k==='1B'||k==='3B'?5:8)];
  if(a==='dp'&&(k==='2B'||k==='SS'))return [x*.72,z+1.5];
  if(a==='deep'&&['LF','CF','RF'].includes(k))return [x*1.05,z+9];
  return [x,z];
}
function cycleAlign(){if(!G||!humanPitching()||G.state!=='aim')return;const t=1-G.half,i=ALIGN_ORDER.indexOf(G.align[t]);G.align[t]=ALIGN_ORDER[(i+1)%4];resetFielders();bigText(`守備：${ALIGN[G.align[t]]}`,'','#34e0e6',.9);updateControls();}
function aiAlign(){
  const t=1-G.half,B=G.bases,b=curBatter(),close=Math.abs(G.score[0]-G.score[1])<=1;
  let a='std';if(B[2]&&G.outs<2&&G.inning>=inn9(7)&&close)a='in';else if(B[0]&&G.outs<2)a='dp';else if(b.pow>=90&&!B.some(Boolean))a='deep';
  G.align[t]=a;
}

/* ================= 板凳：代打、代跑 ================= */
/* 守位相容：DH 誰都能代；捕手只能捕手；游擊、中外野要同守位或相近 */
function posOK(np,op){if(op==='DH'||np===op)return true;const IF=['1B','2B','3B','SS'],OF=['LF','CF','RF'];
  if(op==='C'||np==='C')return false;if(op==='SS')return np==='2B';if(op==='CF')return OF.includes(np);if(op==='1B')return IF.includes(np)||OF.includes(np)||np==='DH';
  if(IF.includes(op))return IF.includes(np);if(OF.includes(op))return OF.includes(np);return false;}
function pinchHit(i){
  const t=bat(),slot=t.bi%9,np=t.bench[i];if(!np||np.used)return;const old=t.lineup[slot];if(!posOK(np.pos,old.pos))return;
  np.used=true;const sub={...np,st:{ab:0,h:0,d:0,t:0,hr:0,rbi:0,bb:0,hbp:0,k:0,r:0,sb:0,cs:0,sf:0},pos:old.pos};t.lineup[slot]=sub;t.subs.push({o:old,n:sub});
  logPlay(`代打：${sub.n} 替換 ${old.n}${G.b||G.s?`（${G.b} 壞 ${G.s} 好）`:''}`);setZone();banner('代打',`${t.def.abbr}：${sub.n} 上場（替換 ${old.n}）`,1.5);
}
function pinchRun(base,i){
  const t=bat(),rn=G.bases[base],np=t.bench[i];if(!rn||!np||np.used||!posOK(np.pos,rn.pl.pos))return;const slot=t.lineup.indexOf(rn.pl);
  np.used=true;const sub={...np,st:{ab:0,h:0,d:0,t:0,hr:0,rbi:0,bb:0,hbp:0,k:0,r:0,sb:0,cs:0,sf:0},pos:rn.pl.pos};if(slot>=0)t.lineup[slot]=sub;t.subs.push({o:rn.pl,n:sub});
  G.bases[base]={...rn,pl:sub};logPlay(`代跑：${sub.n} 替換 ${rn.pl.n}`);bigText('代跑',`${sub.n} 站上${['一','二','三'][base]}壘`,'#34e0e6',1.4);
}
function aiSubs(){
  const t=bat(),B=G.bases,diff=G.score[G.half]-G.score[1-G.half],free=t.bench.filter(p=>!p.used);if(!free.length)return false;
  if(G.inning>=inn9(7)&&Math.abs(diff)<=2&&G.b===0&&G.s===0){const b=curBatter(),best=free.filter(p=>posOK(p.pos,b.pos)).sort((a,c)=>c.pow-a.pow)[0];
    if(best&&b.pow<72&&best.pow>=84&&Math.random()<.6){pinchHit(t.bench.indexOf(best));return true;}}
  if(G.inning>=G.N-1&&diff>=-1&&diff<=0){for(const i of[1,0]){if(B[i]&&B[i].pl.spd<50){const f=free.filter(p=>posOK(p.pos,B[i].pl.pos)).sort((a,c)=>c.spd-a.spd)[0];if(f&&f.spd>=85&&Math.random()<.7){pinchRun(i,t.bench.indexOf(f));return false;}}}}
  return false;
}

/* ================= 擊球後決策：衝 / 停、傳本壘 / 切斷 ================= */
/* 衝壘成功率：比較「跑者跑到下一個壘」和「外野手撿到球、傳到那個壘」各要多久（以前跟球在哪裡無關，才會出現野手拿著球等跑者的畫面） */
function decPhys(r,from,to,rn,caught,mod){const b=BASES[to+1],going=G.steal&&G.steal.runs.includes(from);
  let tB;if(caught){tB=r.T+.6+Math.hypot(b[0]-r.L.x,b[1]-r.L.z)/TV_TAG;}else{const P=r.P2||r.L,tf=r.tF!=null&&r.tF<90?r.tF:r.T;tB=tf+.3+Math.hypot(b[0]-P.x,b[1]-P.z)/30;}
  /* 跑者：已經離壘 3.5 公尺、球打出去就全速衝刺（比一般跑速快 15%）；接殺後要先回壘踩壘再跑 */const t0=caught?r.T+.15:(going?-.6:0),lead=caught?0:3.5,tR=t0+((to-from)*27.4-lead)/(runSpd(rn.pl)*RUN_DASH)+.3+(G.outs===2&&!caught?-.15:0);
  return clamp(1/(1+Math.exp(-(tB-tR)/.35))+mod,.05,.95);}
const RUN_DASH=1.15,TV_TAG=31;/* 外野長傳回本壘（含彈地）的平均球速 */
function findDecision(r){
  const B=G.bases,armOF=(()=>{const f=G.fielders&&r.fi!=null&&G.fielders[r.fi];if(!f||!['LF','CF','RF'].includes(f.k))return 0;const pl=plOf(fld(),f.k);return pl&&hasT(pl,'arm')?.1:0;})();
  const spdB=p=>hasT(p,'speed')?.06:0;
  if(r.type==='1B'&&!r.ground&&B[1]&&G.outs<3){const rn=B[1];return {kind:'1B',from:1,to:3,rn,p:decPhys(r,1,3,rn,false,spdB(rn.pl)-armOF)};}
  if(r.type==='1B'&&!r.ground&&B[0]&&!B[1]){const rn=B[0];return {kind:'1B',from:0,to:2,rn,p:decPhys(r,0,2,rn,false,spdB(rn.pl)-armOF)};}
  if(r.type==='1B'&&r.ground&&r.P2&&B[1]){const rn=B[1];return {kind:'1B',from:1,to:3,rn,p:decPhys(r,1,3,rn,false,spdB(rn.pl)-armOF)};}
  if(r.type==='2B'&&B[0]){const rn=B[0];return {kind:'2B',from:0,to:3,rn,p:decPhys(r,0,3,rn,false,spdB(rn.pl)-armOF)};}
  if(r.type==='FO'&&B[2]&&G.outs<2&&r.D>45){const rn=B[2];return {kind:'FO',from:2,to:3,rn,p:decPhys(r,2,3,rn,true,spdB(rn.pl)-armOF)};}
  return null;
}
function aiSend(d){return d.p>=.55||(G.outs===2&&d.p>=.4)||(G.inning>=inn9(9)&&G.score[G.half]<G.score[1-G.half]&&d.p>=.35);}
function aiThrow(d){return d.p<.75;}
/* 守備方：內野滾地球、一壘有人、兩出局以前，讓玩家決定轉二壘拚雙殺還是穩傳一壘 */
function dpDecision(r){if(!humanPitching()||!r.dpi||!['GO','DP','FC'].includes(r.type)||G.outs>=2||!G.bases[0])return null;const D=r.dpi;if(D.t2>=D.tR2)return null;
  return {kind:'dp',rn:G.bases[0],from:0,to:1,pDP:D.tDP<D.tRun?(D.tDP<D.tRun-.4?.9:.55):.12};}
function startDecision(r,d){
  if(d.kind==='dp'){G.decide={r,d};G.state='decide';if(G.cam!=='wide'){G.cam='wide';G.camCut=true;}showDecision();return;}
  d.offH=humanBatting();d.defH=humanPitching();d.send=d.offH?null:aiSend(d);d.thr=null;
  if(!d.offH&&!d.send){finishDecision(r,d);return;}
  if(!d.defH&&d.send!=null)d.thr=aiThrow(d);
  G.decide={r,d};G.state='decide';if(G.cam!=='wide'){G.cam='wide';G.camCut=true;}showDecision();
}
function showDecision(){
  const {d}=G.decide,base=['一','二','三','本'][d.to],pct=Math.round(d.p*100),panel=$('#decision');
  let h='';
  if(d.kind==='dp')h=`<div class="dq">滾地球！一壘有人，要怎麼處理？<small>雙殺成功率約 ${Math.round(d.pDP*100)}%</small></div><div class="row"><button class="opt sel" id="dDP">轉二壘拚雙殺（1）</button><button class="opt" id="dOne">穩穩傳一壘（2）</button></div>`;
  else if(d.send===null)h=`<div class="dq"><b>${esc(d.rn.pl.n)}</b> 要衝${base}壘嗎？<small>預估成功率 ${pct}%</small></div><div class="row"><button class="opt sel" id="dSend">衝！（1）</button><button class="opt" id="dHold">停下（2）</button></div>`;
  else if(d.thr===null)h=`<div class="dq">對方 <b>${esc(d.rn.pl.n)}</b> 衝${base}壘！<small>阻殺機率約 ${100-pct}%</small></div><div class="row"><button class="opt sel" id="dThrow">傳${base}壘阻殺（1）</button><button class="opt" id="dCut">切斷，守住打者（2）</button></div>`;
  panel.innerHTML=h;panel.style.display='block';
  if($('#dSend')){$('#dSend').onclick=()=>pickDecision(1);$('#dHold').onclick=()=>pickDecision(2);}
  if($('#dDP')){$('#dDP').onclick=()=>pickDecision(1);$('#dOne').onclick=()=>pickDecision(2);}
  if($('#dThrow')){$('#dThrow').onclick=()=>pickDecision(1);$('#dCut').onclick=()=>pickDecision(2);}
}
function pickDecision(k){
  if(!G||G.state!=='decide')return;const {r,d}=G.decide;
  if(d.kind==='dp'){d.choice=k;finishDecision(r,d);return;}
  if(d.send===null){d.send=k===1;if(d.send&&d.defH){showDecision();return;}if(d.send&&d.thr===null)d.thr=aiThrow(d);}
  else if(d.thr===null)d.thr=k===1;
  finishDecision(r,d);
}
/* 決策後重算跑壘時間軸：跑者從決策當下的位置平滑接上新路線，不會瞬移 */
function keepRunnerPos(r){const tD=r.T,old=new Map();(G.moves||[]).forEach(m=>{if(m.pl)old.set(m.pl,moverPos(m,tD).p);});return ()=>{(G.moves||[]).forEach(m=>{if(!old.has(m.pl))return;const pn=moverPos(m,tD).p,d=old.get(m.pl)-pn;if(Math.abs(d)>.002)m.fix={d,t:tD,dur:.45};});};}
function finishDecision(r,d){r.decided=true;const fixPos=keepRunnerPos(r);
  $('#decision').style.display='none';G.decide=null;
  if(d.kind==='dp'){const D=r.dpi;
    if(d.choice===1){/* 成功率跟畫面上顯示的一致 */if(Math.random()<d.pDP){r.type='DP';r.throw={t0:D.t0,t1:D.t2,to:SECOND,t2:Math.min(D.tDP,D.tRun-.15),to2:FIRST};}else{r.type='FC';r.throw={t0:D.t0,t1:D.t2,to:SECOND};}}
    else{r.type='GO';r.throw={...D.th1};}
    delete r._rc;r.forced=null;G.state='hit';G.pendingDec=null;planPlay(r);fixPos();if(r.preDec){r.clock=Math.min(r.T/r.simEnd*r.anim,r.anim);r.preDec=false;}return;}
  d.safe=d.send?(d.thr?Math.random()<d.p:true):null;
  r.forced=d;G.state='hit';G.pendingDec=null;
  /* 傳球目標要用壘包索引 +1（BASES[0] 是本壘、[1] 一壘…[4] 本壘） */
  delete r._rc;
  /* 高飛犧牲打等接殺球：只由 planPlay→syncPlay 建一段 tagThr，不另建 P2／relay（避免兩段傳本壘） */
  if(d.send&&d.thr&&!['FO','LO','PO','SF'].includes(r.type)){const b=BASES[d.to+1];
    if(r.relay&&r.P2){r.relay.to={x:b[0],z:b[1]};r.relay.t1=r.relay.t0+Math.hypot(r.P2.x-b[0],r.P2.z-b[1])/30;}
    else if(r.L){const t0=r.T+.35;r.P2=r.P2||{x:r.L.x,z:r.L.z};r.tF=r.tF&&r.tF<90?r.tF:r.T;r.relay={t0,t1:t0+Math.hypot(r.L.x-b[0],r.L.z-b[1])/31,to:{x:b[0],z:b[1]}};}}
  planPlay(r);fixPos();
  if(r.preDec){r.clock=Math.min(r.T/r.simEnd*r.anim,r.anim);r.preDec=false;}
}

/* ================= 牽制、離壘、投手犯規 ================= */
function toggleLead(){if(!G||!humanBatting()||G.released||!G.bases.some(Boolean)||isDerby())return;G.lead=!G.lead;updateControls();}

/* ================= 球場與風 ================= */
function setupPark(key){PARK=PARKS[key]||PARKS.std;G.park=key;G.wind={s:0,dir:0};
  if(PARK.wind){const s=rnd(3,7)*(Math.random()<.5?1:-1);G.wind={s,dir:rnd(-30,30)};}
  else if(!PARK.dome){G.wind={s:rnd(0,2.5)*(Math.random()<.5?1:-1),dir:rnd(-40,40)};}
  BGdirty.catcher=BGdirty.wide=BGdirty.replayL=BGdirty.replayR=true;}
function windMul(sp){if(!G.wind)return 1;return 1+.012*G.wind.s*Math.cos((sp-G.wind.dir)*Math.PI/180);}

/* ================= 關鍵殘局挑戰 ================= */
const SCENARIOS=[
 {t:'逆轉再見',d:'9 局下 2 出局一、二壘，中職落後 2 分。陳傑憲對上大勢，打一支長打就能逆轉！',home:0,away:1,hum:'home',inn:9,outs:2,score:[5,3],bases:[8,7,null],bi:0,pit:'大勢'},
 {t:'滿壘拆彈',d:'9 局下無人出局滿壘，日職只領先 1 分。由大勢上場，面對 Ohtani。',home:2,away:1,hum:'away',inn:9,outs:0,score:[4,3],bases:[8,7,6],bi:0,pit:'大勢'},
 {t:'Judge 的挑戰',d:'9 局下 2 出局二壘有人，中職領先 1 分。鄭浩均要解決 Aaron Judge。',home:2,away:0,hum:'away',inn:9,outs:2,score:[2,1],bases:[null,1,null],bi:2,pit:'鄭浩均'},
 {t:'一棒定江山',d:'9 局下 1 出局三壘有人、平手。Cal Raleigh 對上松山晉也，高飛球也能得分。',home:2,away:1,hum:'home',inn:9,outs:1,score:[2,2],bases:[null,null,4],bi:5,pit:'松山晉也'},
 {t:'台日對決',d:'9 局下無人出局，中職落後 1 分。吉力吉撈·鞏冠首打席對上宮城大彌。',home:0,away:1,hum:'home',inn:9,outs:0,score:[2,1],bases:[null,null,null],bi:3,pit:'宮城大彌'},
 {t:'Skubal 的考驗',d:'9 局下 1 出局一壘有人，日職 0:1 落後。近藤健介對上 Tarik Skubal，快腿近本在一壘。',home:1,away:2,hum:'home',inn:9,outs:1,score:[1,0],bases:[0,null,null],bi:2,pit:'Tarik Skubal'},
 {t:'終結者對決',d:'9 局下 1 出局一、三壘，美職領先 1 分。Edwin Díaz 面對林安可，小心高飛犧牲打。',home:0,away:2,hum:'away',inn:9,outs:1,score:[3,2],bases:[3,null,1],bi:4,pit:'Edwin Díaz'},
 {t:'延長突破僵局',d:'10 局下突破僵局，二壘有人、無人出局、平手。江坤宇對上才木浩人。',home:0,away:1,hum:'home',inn:10,outs:0,score:[3,3],bases:[null,0,null],bi:1,pit:'才木浩人'}];
function startScenario(i){
  const S=SCENARIOS[i],human=S.hum==='home'?[false,true]:[true,false];
  /* 關卡寫的是預設隊伍順序：用隊伍 id 找回目前名單中的位置；被刪掉的隊伍就暫時借用預設名單 */
  const res=k=>{const d=DEFAULT_TEAMS[k],id=d&&d.id;let j=TEAMS.findIndex(t=>t.id===id);if(j<0&&d){TEAMS.push({...JSON.parse(JSON.stringify(d)),_tmp:true});j=TEAMS.length-1;}return j<0?k:j;};
  newGame({mode:'scenario',scen:i,away:res(S.away),home:res(S.home),human,pvp:false,inn:S.inn,diff:MENU.diff,balance:false,tb:false,park:'std',t:[null,null]});/* 殘局固定在標準球場 */
  G.half=1;G.inning=S.inn;G.outs=S.outs;G.score=[...S.score];G.line=[Array(S.inn).fill(0),Array(S.inn-1).fill(0)];G.line[0][0]=S.score[0];G.line[1][0]=S.score[1];G.line[1][S.inn-1]=0;
  const bt=G.teams[1],ft=G.teams[0];bt.bi=S.bi;let pi=ft.pitchers.findIndex(p=>p.n===S.pit);if(pi<0){const dp=DEFAULT_TEAMS.flatMap(t=>t.pitchers).find(p=>p.n===S.pit);if(dp){ft.pitchers.push(JSON.parse(JSON.stringify({...dp,pc:0,used:false,st:{outs:0,h:0,r:0,er:0,bb:0,k:0,hr:0,hbp:0,str:0}})));pi=ft.pitchers.length-1;}}if(pi>=0){ft.pitchers[ft.cur].used=false;ft.cur=pi;ft.pitchers[pi].used=true;}
  G.bases=S.bases.map(li=>li==null?null:{pl:bt.lineup[li],rp:ft.pitchers[ft.cur],er:S.inn<=9});
  G.halfStart=true;banner(S.t,S.d,3.2);
}

/* ================= 生涯數據與成就 ================= */
const ACH={firstWin:'首勝',hr3:'一場 3 轟',hr140:'140 公尺特大號',k10:'一場 10 次三振',shutout:'完封勝',noHit:'無安打比賽',walkoff:'再見英雄',steal5:'一場 5 次盜壘',derby10:'大賽 10 轟',scenAll:'殘局全制霸',series:'系列賽冠軍',k160:'160 km/h 三振',flip:'彩蛋：觸身球後空翻',roll:'彩蛋：滾上一壘'};
function career(){return Object.assign({games:0,wins:0,hr:0,hits:0,k:0,sb:0,longest:0,fastK:0,ach:[],scen:[]},LS.get('bd_career',{}));}
function unlock(id){const c=career();if(c.ach.includes(id))return;c.ach.push(id);LS.set('bd_career',c);G&&(G.toast={t:`成就解鎖：${ACH[id]}`,age:0});}
function careerEvent(kind,v){
  if(!G||G.pvp)return;const c=career();
  if(kind==='hr'){c.hr++;if(v>c.longest)c.longest=v;if(v>=140){LS.set('bd_career',c);unlock('hr140');return;}}
  if(kind==='k'){c.k++;if(v>c.fastK)c.fastK=v;if(v>=160){LS.set('bd_career',c);unlock('k160');return;}}
  if(kind==='hit')c.hits++;if(kind==='sb')c.sb++;
  LS.set('bd_career',c);
}

function confirmBalk(){if(G.balkWarned)return true;G.balkWarned=true;bigText('再牽制沒抓到會判投手犯規','確定要牽制就再按一次','#ffd23f',1.6);return false;}

/* ================= 攝影機與投影 ================= */
const cv=$('#cv'),ctx=cv.getContext('2d');
let CAMZ=1,W=960,H=540,DPR=1,S0=300,HY=216,PORTRAIT=false;
const AIM_OFF=55;/* 觸控投球：準心畫在手指上方，不被拇指擋住 */
const CAMS={catcher:{x:0,y:2.0,z:-4.6,phi:3*Math.PI/180},wide:{x:0,y:30,z:-36,phi:0},replayL:{x:30,y:12,z:-8},replayR:{x:-30,y:12,z:-8}};
let CV=CAMS.catcher;
const BG={catcher:document.createElement('canvas'),wide:document.createElement('canvas'),replayL:document.createElement('canvas'),replayR:document.createElement('canvas')},BGdirty={catcher:true,wide:true,replayL:true,replayR:true},CROWD_SCR={catcher:[],wide:[],replayL:[],replayR:[]};
const SNAP=document.createElement('canvas'),CATC=document.createElement('canvas');
const NUM='"Barlow","Noto Sans TC","PingFang TC","Microsoft JhengHei","Arial Narrow",system-ui,sans-serif',OL='#0b1020';
function setupCams(){
  const c=CAMS.catcher;c.F=Math.min(H*1.35,W*(PORTRAIT?1.75:1.3));/* 直屏把好球帶拉近 */c.cx=W/2;c.cy=H*.40;c.cs=Math.cos(c.phi);c.sn=Math.sin(c.phi);HY=c.cy;S0=c.F/(-c.z*c.cs+(c.y-.77)*c.sn);
  for(const [k,sg] of[['replayL',1],['replayR',-1]]){const r=CAMS[k],tx=-5*sg,ty=4,tz=40,dx=tx-r.x,dz=tz-r.z,yaw=Math.atan2(dx,dz);r.yc=Math.cos(yaw);r.ys=Math.sin(yaw);r.phi=Math.atan2(r.y-ty,Math.hypot(dx,dz));r.cs=Math.cos(r.phi);r.sn=Math.sin(r.phi);r.F=Math.min(W*.44,H*.9);r.cx=W/2;r.cy=H*.46;}
  const w=CAMS.wide;w.phi=Math.atan2(30,52+36);w.cs=Math.cos(w.phi);w.sn=Math.sin(w.phi);w.F=Math.min(W*.7,H*1.32);w.cx=W/2;w.cy=H*.4;
}
function proj(x,y,z){const c=CV;let dx=x-c.x,dy=y-c.y,dz=z-c.z;if(c.ys){const t=dx*c.yc-dz*c.ys;dz=dx*c.ys+dz*c.yc;dx=t;}const zc=-dy*c.sn+dz*c.cs,yc=dy*c.cs+dz*c.sn;const s=c.F/Math.max(zc,.05);return {x:c.cx+dx*s,y:c.cy-yc*s,s,ok:zc>.3,X:dx,Y:yc,Z:zc};}
/* 近平面裁切：多邊形有頂點跑到鏡頭後方時，在相機座標裡沿 z=0.3 切掉，重播鏡頭的看台和草皮就不會破圖 */
function clipNear(pts){if(pts.every(p=>p.ok!==false))return pts;if(pts.some(p=>p.Z==null))return pts.filter(p=>p.ok!==false);const N=.3,c=CV,out=[],pr=(X,Y,Z)=>{const s=c.F/Z;return {x:c.cx+X*s,y:c.cy-Y*s,s,ok:true,X,Y,Z};};
  for(let i=0;i<pts.length;i++){const a=pts[i],b=pts[(i+1)%pts.length],ai=a.Z>N,bi=b.Z>N;if(ai)out.push(a);if(ai!==bi){const t=(N-a.Z)/(b.Z-a.Z);out.push(pr(a.X+(b.X-a.X)*t,a.Y+(b.Y-a.Y)*t,N));}}return out;}
/* 底部按鈕列換行變高時也要重新排版，避免遮住好球帶 */
if(window.ResizeObserver){let _ch=0;new ResizeObserver(()=>{const c=$('#controls');if(!c)return;const h=c.offsetHeight;if(Math.abs(h-_ch)>2){_ch=h;try{resize();}catch(e){}}}).observe(document.getElementById('controls'));}
function resize(){
  const cw=$('#stage').clientWidth,ce=$('#controls');ce.style.flex='0 0 auto';const ch=Math.min(ce.offsetHeight||60,220);ce.style.flex='';
  /* 手機直屏：畫布佔上方約 62%，下方當觸控盤 */const portrait=!!INPUT.touch&&window.innerHeight>window.innerWidth*1.15,pChg=portrait!==PORTRAIT;PORTRAIT=portrait;document.body.classList.toggle('portrait',portrait);
  let h=portrait?Math.round(window.innerHeight*.62):Math.min(window.innerHeight,cw*1.7);h=Math.max(h,200);
  const nW=cw,nH=Math.round(h),nD=Math.min(window.devicePixelRatio||1,2);document.documentElement.style.setProperty('--padTop',nH+'px');
  /* 畫布尺寸沒變（例如只是下方按鈕列換行變高）就不要重設畫布：重設會清空畫面造成一幀黑屏，還會重畫整個球場背景 */
  if(!pChg&&nW===W&&nH===H&&nD===DPR&&cv.width===Math.round(W*DPR)&&cv.height===Math.round(H*DPR)){CTRL_H=Math.max(0,H-(window.innerHeight-ch));return;}
  W=nW;H=nH;DPR=nD;
  CTRL_H=Math.max(0,H-(window.innerHeight-ch));cv.width=W*DPR;cv.height=H*DPR;cv.style.height=H+'px';SNAP.width=W*DPR;SNAP.height=H*DPR;setupCams();BGdirty.catcher=BGdirty.wide=BGdirty.replayL=BGdirty.replayR=true;
  /* 真的改了尺寸：立刻重畫一次，不讓清空的畫布出現在畫面上 */if(G)try{render();}catch(e){}
}
function bgFor(k){if(BGdirty[k]){const b=BG[k],q=k==='wide'?clamp(Math.sqrt(9e6/(W*DPR*H*DPR)),1,2):1;b.width=W*DPR*q;b.height=H*DPR*q;const g=b.getContext('2d');g.setTransform(DPR*q,0,0,DPR*q,0,0);const prev=CV;CV=CAMS[k];drawBackground(g,k);CV=prev;BGdirty[k]=false;}return BG[k];}
let rzT=null;window.addEventListener('resize',()=>{clearTimeout(rzT);rzT=setTimeout(resize,150);});
function poly(g,pts,fill,stroke,lw){pts=clipNear(pts);if(pts.length<3)return;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();if(fill){g.fillStyle=fill;g.fill();}if(stroke){g.strokeStyle=stroke;g.lineWidth=lw||2;g.lineJoin='round';g.stroke();}}
const ground=(x,z,y=0)=>proj(x,y,z);
function arcPts(rf,y,a0=-90,a1=90,st=1.5){const a=[];for(let d=a0;d<=a1;d+=st){const r=rf(d),t=d*Math.PI/180;a.push(proj(r*Math.sin(t),y,r*Math.cos(t)));}return a;}
const CROWD=(()=>{let s=11;const R=()=>{s=(s*16807)%2147483647;return s/2147483647;};const cols=['#c8a98a','#9fa6bd','#7b86a6','#e2c6a8','#5d6a8c','#b9776e','#d9d2c3','#8c6f5d','#a7b3c9'];
  const a=[];for(let i=0;i<2200;i++)a.push({d:-90+R()*180,u:R(),t:i%2,c:cols[(R()*cols.length)|0]});return a;})();
function shade(hex,k){const n=parseInt(hex.slice(1),16);let r=n>>16,g=(n>>8)&255,b=n&255;const f=v=>Math.round(clamp(k<0?v*(1+k):v+(255-v)*k,0,255));return '#'+[f(r),f(g),f(b)].map(v=>v.toString(16).padStart(2,'0')).join('');}

/* ================= 球場精緻化（全部畫進離屏背景快取） ================= */
function teamCol(i,def='#4a5a78'){try{return G&&G.teams?G.teams[i].def.color:def;}catch(e){return def;}}
/* 沿著一串地面點畫線，線寬依各段距離縮放（m 為世界寬度） */
function edgeLine(g,pts,col,m,minW=.6){const q=pts.filter(p=>p.ok&&isFinite(p.x+p.y));if(q.length<2)return;/* 一整條路徑描邊（不分段，避免接點疊色成珠串）；線寬取平均距離 */const sAvg=q.reduce((a,p)=>a+p.s,0)/q.length;g.save();g.strokeStyle=col;g.lineCap='butt';g.lineJoin='round';g.lineWidth=Math.max(minW,m*sAvg);g.beginPath();q.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.stroke();g.restore();}
/* 場地輪廓（全壘打牆＋界外看台邊＋本壘後方），用來裁切光池 */
function fieldClip(g){const pts=[...arcPts(d=>wallDist(d)-.05,0,-90,90,3),proj(18,0,-14),proj(-18,0,-14)].filter(p=>p.ok&&isFinite(p.x+p.y));if(pts.length<3)return false;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.clip();return true;}
/* 草皮／紅土切邊：草皮那側一條極細深色唇影，紅土那側一圈微濕的深色漸層 */
function fieldEdges(g){const o=1.6/Math.SQRT2,arc=r=>{const a=[];for(let d=-58;d<=58;d+=2){const t=d*Math.PI/180;a.push(ground(r*Math.sin(t),18.44+r*Math.cos(t)));}return a;};
  edgeLine(g,arc(28.55),'rgba(120,68,28,.16)',.7);edgeLine(g,arc(29.02),'rgba(8,32,16,.5)',.07);
  for(const s2 of[-1,1]){edgeLine(g,[ground(s2*(3+o)-s2*.35,3-o+.35),ground(s2*(23+o)-s2*.35,23-o+.35)],'rgba(120,68,28,.14)',.6);edgeLine(g,[ground(s2*(3+o+.03),3-o),ground(s2*(23+o+.03),23-o)],'rgba(8,32,16,.45)',.07);}
  const dia=[[0,4.2],[17.2,18.6],[0,35.2],[-17.2,18.6],[0,4.2]],ctr=[0,19.7],sc=k=>dia.map(([x,z])=>ground(ctr[0]+(x-ctr[0])*k,ctr[1]+(z-ctr[1])*k));
  edgeLine(g,sc(1.035),'rgba(120,68,28,.16)',.6);edgeLine(g,sc(1.0),'rgba(8,32,16,.5)',.07);
  {const a=[];for(let d=0;d<=360;d+=8){const t=d*Math.PI/180;a.push(ground(2.6*Math.sin(t),18.44+2.6*Math.cos(t),.05));}edgeLine(g,a,'rgba(120,68,28,.18)',.3);}
  edgeLine(g,arcPts(d=>wallDist(d)-4.3,0,-45,45,1.5),'rgba(120,68,28,.14)',.5);edgeLine(g,arcPts(d=>wallDist(d)-4.52,0,-45,45,1.5),'rgba(8,32,16,.5)',.07);}
/* 全壘打牆在地上的斜向投影（綠色怪物牆投得更長）、牛棚、主隊浮水印、巨蛋室內燈反射 */
function parkGround(g){
  {const top=[],bot=[];for(let d=-45;d<=45;d+=1.5){const t=d*Math.PI/180,r=wallDist(d);bot.push(proj(r*Math.sin(t),0,r*Math.cos(t)));const L=.55*wallH(d)+.6,t2=(d+3)*Math.PI/180,r2=r-L;top.push(proj(r2*Math.sin(t2),0,r2*Math.cos(t2)));}poly(g,[...bot,...top.reverse()],'rgba(0,6,14,.17)');}
  /* 牛棚：兩側界外深處的紅土條、投手板與本壘板 */
  for(const s2 of[-1,1]){const P=(u,v,y=0)=>lineP(s2,u,v,y);poly(g,[P(64,7.2),P(84,7.2),P(84,10.6),P(64,10.6)],'#c99556','rgba(90,50,20,.35)',1);
    for(const v of[8.1,9.7]){const m=[];for(let a=0;a<360;a+=20){const t=a*Math.PI/180;m.push(P(80+.9*Math.cos(t),v+.7*Math.sin(t),.04));}poly(g,m,'#d8a86a');poly(g,[P(80.2,v-.3,.08),P(80.35,v-.3,.08),P(80.35,v+.3,.08),P(80.2,v+.3,.08)],'#f2f2f2');poly(g,[P(66.2,v-.22,.01),P(66.6,v-.22,.01),P(66.6,v+.22,.01),P(66.2,v+.22,.01)],'#f2f2f2');}}
  if(PARK.dome){g.save();if(fieldClip(g)){const c=proj(0,0,40);if(c.ok){const R=Math.max(W,H)*.6,gr=g.createRadialGradient(c.x,c.y-H*.05,0,c.x,c.y,R);gr.addColorStop(0,'rgba(220,235,255,.07)');gr.addColorStop(.5,'rgba(220,235,255,.025)');gr.addColorStop(1,'rgba(220,235,255,0)');g.globalCompositeOperation='lighter';g.fillStyle=gr;g.fillRect(0,0,W,H);}}g.restore();}}
/* 夜場聚光燈光池：內野亮、兩側界外與牆角漸沉 */
function infieldMark(g){
  if(PARK.key==='std'&&G&&G.teams){const o=proj(0,0,19.7),ex=proj(1,0,19.7),ey=proj(0,0,18.7);if(o.ok&&ex.ok&&ey.ok){g.save();g.transform(ex.x-o.x,ex.y-o.y,ey.x-o.x,ey.y-o.y,o.x,o.y);g.font=`900 5px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle='rgba(255,255,255,.05)';g.fillText(G.teams[1].def.abbr||'',0,0);g.strokeStyle='rgba(0,0,0,.04)';g.lineWidth=.12;g.strokeText(G.teams[1].def.abbr||'',0,0);g.restore();}}}
function lightPool(g){g.save();if(fieldClip(g)){const c=proj(0,0,22),e=proj(0,0,70);if(c.ok){const R=Math.max(W*.55,Math.abs((e.ok?e.y:c.y-H)-c.y)*1.4);
  let gr=g.createRadialGradient(c.x,c.y,0,c.x,c.y,R);gr.addColorStop(0,'rgba(255,246,225,.09)');gr.addColorStop(.55,'rgba(255,246,225,.03)');gr.addColorStop(1,'rgba(255,246,225,0)');g.globalCompositeOperation='lighter';g.fillStyle=gr;g.fillRect(0,0,W,H);
  g.globalCompositeOperation='source-over';gr=g.createRadialGradient(c.x,c.y,R*.45,c.x,c.y,R*1.35);gr.addColorStop(0,'rgba(0,4,14,0)');gr.addColorStop(1,'rgba(0,4,14,.26)');g.fillStyle=gr;g.fillRect(0,0,W,H);}}g.restore();}
/* 打者之眼：常青樹籬剪影＋格柵＋頂部欄杆 */
function battersEye(g){const cz=fenceDist(0)+2,P=(x,y)=>proj(x,y,cz);poly(g,[P(-13,0),P(13,0),P(13,13),P(-13,13)],'#0f2529');
  const r=srand(77),cols=['#123a2a','#1a4733','#0d2d20','#16402e'];for(let i=0;i<320;i++){const x=-12.6+r()*25.2,y=.4+Math.pow(r(),.8)*12,q=P(x,y);if(!q.ok)continue;const rr=Math.max(.6,(.45+r()*.55)*q.s);g.fillStyle=cols[(r()*4)|0];g.beginPath();g.ellipse(q.x,q.y,rr*1.2,rr,0,0,7);g.fill();}
  g.strokeStyle='rgba(160,200,190,.08)';g.lineWidth=1;for(let x=-13;x<=13;x+=1.3){const a=P(x,0),b=P(x,13);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}
  for(let y=1.3;y<13;y+=1.3){const a=P(-13,y),b=P(13,y);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}
  poly(g,[P(-13.2,12.6),P(13.2,12.6),P(13.2,13.2),P(-13.2,13.2)],'#0a1418');const a=P(-13.2,14.1),b=P(13.2,14.1);if(a.ok&&b.ok){g.strokeStyle='rgba(170,180,195,.75)';g.lineWidth=Math.max(1,a.s*.08);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();g.lineWidth=Math.max(.7,a.s*.05);for(let x=-13;x<=13;x+=2.2){const p1=P(x,13.2),p2=P(x,14.1);if(p1.ok&&p2.ok){g.beginPath();g.moveTo(p1.x,p1.y);g.lineTo(p2.x,p2.y);g.stroke();}}}}
/* 打者天堂：綠色怪物牆頂的高護網與網柱 */
function monsterNet(g){if(!PARK.mon)return;const P=(d,y)=>{const t=d*Math.PI/180,r=wallDist(d);return proj(r*Math.sin(t),y,r*Math.cos(t));};g.save();g.strokeStyle='rgba(210,220,235,.13)';g.lineWidth=1;
  for(let y=10.2;y<=16;y+=1.2){g.beginPath();let st=false;for(let d=-45;d<=-15;d+=1){const q=P(d,y);if(!q.ok){st=false;continue;}st?g.lineTo(q.x,q.y):g.moveTo(q.x,q.y);st=true;}g.stroke();}
  for(let d=-45;d<=-15;d+=1.2){const a=P(d,9),b=P(d,16);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}
  g.strokeStyle='rgba(150,160,175,.8)';for(let d=-45;d<=-15;d+=6){const a=P(d,9),b=P(d,16.3);if(a.ok&&b.ok){g.lineWidth=Math.max(1,a.s*.14);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}
  {const pts=[];for(let d=-45;d<=-15;d+=1)pts.push(P(d,16));edgeLine(g,pts,'rgba(150,160,175,.7)',.08,1);}g.restore();}
function drawBackground(g,cam){
  const c=CAMS[cam],hz=c.cy-Math.tan(c.phi)*c.F,dome=PARK.dome;
  let gr=g.createLinearGradient(0,0,0,Math.max(10,hz));
  if(dome){gr.addColorStop(0,'#141a29');gr.addColorStop(1,'#2b3550');}else{gr.addColorStop(0,'#080d22');gr.addColorStop(.55,'#141c44');gr.addColorStop(1,'#26326a');}
  g.fillStyle=gr;g.fillRect(0,0,W,H);
  /* 照明光暈：跟著世界座標裡的照明塔走，換鏡頭不會穿幫 */
  const towers=[-62,-22,22,62].map(a=>{const t=a*Math.PI/180,r=wallDist(a)+74;return {x:r*Math.sin(t),z:r*Math.cos(t)};});
  if(!dome)for(const T of towers){const tp=proj(T.x,58,T.z);if(!tp.ok||!isFinite(tp.x+tp.y))continue;const R=Math.max(H*.32,tp.s*70);if(tp.x<-R||tp.x>W+R||tp.y>H+R)continue;const r=g.createRadialGradient(tp.x,tp.y,2,tp.x,tp.y,R);r.addColorStop(0,'rgba(255,250,230,.26)');r.addColorStop(1,'rgba(255,250,230,0)');g.fillStyle=r;g.fillRect(tp.x-R,tp.y-R,R*2,R*2);}
  gr=g.createLinearGradient(0,hz,0,H);gr.addColorStop(0,dome?'#1f7340':'#1a5e36');gr.addColorStop(1,dome?'#2c9150':'#237443');g.fillStyle=gr;g.fillRect(0,hz-2,W,H-hz+2);
  mowing(g);
  groundTexture(g,hz);
  if(!dome)farScenery(g);
  foulSeats(g);
  poly(g,[...arcPts(d=>wallDist(d)-4.5,0),...arcPts(d=>wallDist(d),0).reverse()],'#b98a52');
  /* 照明塔（固定在看台屋頂後方的世界座標） */
  if(!dome)for(const T of towers){const b=proj(T.x,30,T.z),tp=proj(T.x,58,T.z);if(!b.ok||!tp.ok)continue;const _u=0,bl=proj(T.x-1.6,30,T.z),br=proj(T.x+1.6,30,T.z),tl=proj(T.x-.7,57,T.z),tr=proj(T.x+.7,57,T.z),wd=Math.max(1,b.s*.35);
    g.strokeStyle='#0b1120';g.lineWidth=wd;g.beginPath();g.moveTo(bl.x,bl.y);g.lineTo(tl.x,tl.y);g.moveTo(br.x,br.y);g.lineTo(tr.x,tr.y);
    for(let i=0;i<7;i++){const y0=30+i*4,y1=y0+4,f0=1.6-(.9*(y0-30)/27),f1=1.6-(.9*(y1-30)/27),a=proj(T.x+(i%2?f0:-f0),y0,T.z),c=proj(T.x+(i%2?-f1:f1),y1,T.z);g.moveTo(a.x,a.y);g.lineTo(c.x,c.y);}g.stroke();
    const bw=tp.s*12,bh=tp.s*5,r=g.createRadialGradient(tp.x,tp.y,2,tp.x,tp.y,bw*1.6);r.addColorStop(0,'rgba(255,252,235,.55)');r.addColorStop(1,'rgba(255,252,235,0)');g.fillStyle=r;g.fillRect(tp.x-bw*1.6,tp.y-bw*1.6,bw*3.2,bw*3.2);
    g.fillStyle='#fffdf2';g.fillRect(tp.x-bw/2,tp.y-bh/2,bw,bh);g.fillStyle='rgba(11,17,32,.4)';for(let i=1;i<5;i++)g.fillRect(tp.x-bw/2+bw*i/5-.5,tp.y-bh/2,1,bh);g.fillRect(tp.x-bw/2,tp.y-.5,bw,1);}
  /* 看台與觀眾剪影 */
  const tiers=[[1,3.2,30,16,'#253049'],[34,19,66,40,'#1e2840']],scr=[];
  const GW=PARK.dome?0:PARK.wind?14:PARK.mon?0:9,SEG=GW?[[-90,-GW],[GW,90]]:[[-90,90]],gap=d=>Math.abs(d)<GW;
  tiers.forEach(([r0,y0,r1,y1,col],ti)=>{
    for(const [a0,a1] of SEG)poly(g,[...arcPts(d=>wallDist(d)+r0,y0,a0,a1),...arcPts(d=>wallDist(d)+r1,y1,a0,a1).reverse()],col);
    CROWD.forEach((p,i)=>{if(p.t!==ti||gap(p.d))return;const t=p.d*Math.PI/180,r=wallDist(p.d)+lerp(r0,r1,p.u),q=proj(r*Math.sin(t),lerp(y0,y1,p.u),r*Math.cos(t));
      if(!q.ok||q.x<-5||q.x>W+5||q.y<-5||q.y>H)return;const s=Math.max(1.3,.55*q.s);g.fillStyle=p.c;g.beginPath();g.arc(q.x,q.y-s*.35,s*.42,0,7);g.fill();g.fillRect(q.x-s*.6,q.y,s*1.2,s*.9);if(i%5===0)scr.push({x:q.x,y:q.y,s,c:p.c});});
  });
  CROWD_SCR[cam]=scr;aisles(g,gap);
  if(dome){const e=proj(0,47,fenceDist(0)+70),yr=e.ok?e.y+H*.02:0;if(yr>4){g.save();g.beginPath();g.rect(0,0,W,yr);g.clip();const gr2=g.createLinearGradient(0,0,0,yr);gr2.addColorStop(0,'#0f1422');gr2.addColorStop(1,'#1d2538');g.fillStyle=gr2;g.fillRect(0,0,W,yr);domeRoof(g,yr*1.05);g.restore();}}
  for(const [a0,a1] of SEG){poly(g,[...arcPts(d=>wallDist(d)+30,16,a0,a1),...arcPts(d=>wallDist(d)+34,19,a0,a1).reverse()],'#141c30');
  poly(g,[...arcPts(d=>wallDist(d)+64,40,a0,a1),...arcPts(d=>wallDist(d)+70,47,a0,a1).reverse()],'#0f1626');}
  /* 中外野背景牆（跟著球場尺寸） */
  battersEye(g);
  /* 全壘打牆 */
  const wb=arcPts(wallDist,0),wt=[];{let ph=null,pd=null;const P3w=(d,h)=>{const t=d*Math.PI/180,r=wallDist(d);return proj(r*Math.sin(t),h,r*Math.cos(t));};for(let d=-90;d<=90;d+=1.5){const h=Math.abs(d)<=45?wallH(d):3;/* 牆高突變（綠色怪物兩端）補一個垂直落差點，收成直角 */if(ph!=null&&h!==ph)wt.push(h>ph?P3w(d,ph):P3w(pd,h));wt.push(P3w(d,h));ph=h;pd=d;}}
  poly(g,[...wb,...wt.slice().reverse()],PARK.retro?'#6a3226':'#1d3350');
  if(PARK.retro){const r=srand(3);for(let d=-44;d<=44;d+=.7){if(PARK.mon&&d<=-15)continue;const t=d*Math.PI/180,R2=wallDist(d)-.05;for(let k=0;k<3;k++){const p=proj(R2*Math.sin(t),.8+r()*2.1,R2*Math.cos(t));if(!p.ok)continue;g.fillStyle=r()<.5?'#2f5d2a':'#3f7a34';g.beginPath();g.arc(p.x,p.y,Math.max(1,p.s*.55),0,7);g.fill();}}}
  if(PARK.mon){const lb=arcPts(wallDist,0,-45,-15,1),lt=arcPts(wallDist,9,-45,-15,1);poly(g,[...lb,...lt.slice().reverse()],'#23523a','rgba(0,0,0,.3)',1);
}
  monsterNet(g);
  g.strokeStyle='#e2b23a';g.lineWidth=Math.max(1.5,H/300);g.beginPath();let _st=false;wt.forEach(p=>{if(!p.ok){_st=false;return;}_st?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y);_st=true;});g.stroke();
  for(const s of[-1,1]){const pl=PARK.l*Math.SQRT1_2,a=proj(s*pl,0,pl-.432),b=proj(s*pl,16,pl-.432);if(!a.ok||!b.ok)continue;g.strokeStyle='#e2b23a';g.lineWidth=Math.max(2,a.s*.3);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}
  g.textAlign='center';g.textBaseline='middle';
  /* 距離標示：兩側標竿旁與中外野牆頂（避開廣告看板） */
  for(const d of[-42.5,0,42.5]){const t=d*Math.PI/180,f=fenceDist(d)-.08,hy=d===0?wallH(0)-.55:Math.min(wallH(d),9)-(PARK.mon&&d<0?1.6:.9),q=proj(f*Math.sin(t),hy,f*Math.cos(t));if(!q.ok||q.s<3)continue;g.font=`700 ${Math.max(8,q.s*1.25)}px ${NUM}`;g.fillStyle='rgba(255,255,255,.88)';g.fillText(Math.round(fenceDist(d===0?0:45*Math.sign(d))),q.x,q.y);}
  /* 內野 */
  horizonHaze(g);wallDetails(g);parkGround(g);
  const dirt='#d6a15c',edge='#bf8a48';
  /* 內野紅土：兩翼沿著邊線外 1.6 m 收進本壘，不再尖角插進界外草皮 */
  {const o=1.6/Math.SQRT2,pts=[ground(0,-.6),ground(-(3+o),3-o),ground(-(23+o),23-o)];for(let a=-58;a<=58;a+=3){const t=a*Math.PI/180;pts.push(ground(29*Math.sin(t),18.44+29*Math.cos(t)));}pts.push(ground(23+o,23-o),ground(3+o,3-o));poly(g,pts,dirt);dirtTexture(g,pts);}
  {const dia=[ground(0,4.2),ground(17.2,18.6),ground(0,35.2),ground(-17.2,18.6)];poly(g,dia,dome?'#24803f':'#1d6a3c');infieldGrass(g,dia);}
  /* 投手丘：前坡受光、後坡較暗，看得出坡度 */
  {const pts=[];for(let a=0;a<360;a+=10){const t=a*Math.PI/180;pts.push(ground(2.74*Math.sin(t),18.44+2.74*Math.cos(t),.05));}const fA=ground(0,15.9,.05),bA=ground(0,21,.05);let mg='#cf9852';if(fA.ok&&bA.ok&&isFinite(fA.y+bA.y)&&Math.abs(fA.y-bA.y)>.5){mg=g.createLinearGradient(fA.x,fA.y,bA.x,bA.y);mg.addColorStop(0,'#dba667');mg.addColorStop(.5,'#cf9852');mg.addColorStop(1,'#a97638');}poly(g,pts,mg);
   const p2=[];for(let a=0;a<360;a+=10){const t=a*Math.PI/180;p2.push(ground(1.5*Math.sin(t),18.44+1.2*Math.cos(t),.18));}const f2=ground(0,17.3,.18),b2=ground(0,19.6,.18);let mg2='#dcab6c';if(f2.ok&&b2.ok&&isFinite(f2.y+b2.y)&&Math.abs(f2.y-b2.y)>.5){mg2=g.createLinearGradient(f2.x,f2.y,b2.x,b2.y);mg2.addColorStop(0,'#e6b97c');mg2.addColorStop(1,'#c08c4e');}poly(g,p2,mg2);
   poly(g,[ground(-.3,18.3,.17),ground(.3,18.3,.17),ground(.3,18.45,.17),ground(-.3,18.45,.17)],'#a9a9ad');poly(g,[ground(-.3,18.3,.17),ground(.3,18.3,.17),ground(.3,18.3,.22),ground(-.3,18.3,.22)],'#c9c9cc');/* 投手板側面厚度 */
   poly(g,[ground(-.3,18.3,.22),ground(.3,18.3,.22),ground(.3,18.45,.22),ground(-.3,18.45,.22)],'#f2f2f2');
   /* 松香袋：投手丘後方偏一壘側 */{const c=ground(1.05,19.85,.16),sh=ground(1.15,19.75,.15);if(c.ok&&c.s>1.2){g.fillStyle='rgba(60,35,15,.35)';g.beginPath();g.ellipse(sh.x,sh.y,.16*sh.s,.06*sh.s,0,0,7);g.fill();const t=ground(1.05,19.85,.24);g.fillStyle='#f1efe8';g.beginPath();g.ellipse(t.x,(t.y+c.y)/2,.12*c.s,Math.max(1,(c.y-t.y)/2+.03*c.s),0,0,7);g.fill();g.fillStyle='rgba(0,0,0,.12)';g.beginPath();g.ellipse(t.x+.03*c.s,(t.y+c.y)/2+.02*c.s,.08*c.s,Math.max(.6,(c.y-t.y)/3),0,0,7);g.fill();}}}
  {const pts=[];for(let a=0;a<360;a+=8){const t=a*Math.PI/180;pts.push(ground(4.2*Math.sin(t),4.2*Math.cos(t)-.2));}poly(g,pts,dirt,edge,1);}
  for(const [bx,bz] of BASES.slice(1,4)){poly(g,[ground(bx+.12,bz-.38,0),ground(bx+.42,bz-.08,0),ground(bx+.12,bz+.22,0),ground(bx-.18,bz-.08,0)],'rgba(40,20,5,.28)');/* 右下落地陰影 */
    poly(g,[ground(bx,bz-.3,0),ground(bx+.3,bz,0),ground(bx,bz+.3,0),ground(bx-.3,bz,0)],'#c4c8cf');/* 白色側面厚度 */poly(g,[ground(bx,bz-.3,.05),ground(bx+.3,bz,.05),ground(bx,bz+.3,.05),ground(bx-.3,bz,.05)],'#f2f2f2');}
  g.strokeStyle='#f2f2f2';g.lineWidth=Math.max(1.5,H/210);
  const line=(a,b)=>{const p=ground(a[0],a[1]),q=ground(b[0],b[1]);if(!p.ok||!q.ok)return;g.beginPath();g.moveTo(p.x,p.y);g.lineTo(q.x,q.y);g.stroke();};
  /* 界外線：從本壘板後端尖角沿斜邊出去，打擊區內不畫線 */
  const fl=PARK.l*Math.SQRT1_2,AP=.432;for(const s of[-1,1]){line([0,-AP],[s*.37,.37-AP]);line([s*(.83+AP),.83],[s*fl,fl-AP]);}
  for(const s of[-1,1]){const xi=s*.37,xo=s*1.59;line([xi,-1],[xi,.83]);line([xo,-1],[xo,.83]);line([xi,.83],[xo,.83]);line([xi,-1],[xo,-1]);}
  poly(g,[ground(-.25,.03,0),ground(.25,.03,0),ground(.25,-.23,0),ground(0,-.48,0),ground(-.25,-.23,0)],'#16171b');/* 黑色橡膠外框斜邊 */
  poly(g,[ground(-.216,0,.01),ground(.216,0,.01),ground(.216,-.216,.01),ground(0,-.432,.01),ground(-.216,-.216,.01)],'#f4f4f4');
  fieldMarks(g);dugouts(g);
  const wear=(x,z,rx,rz,a=.3)=>{const pts=[];for(let i=0;i<24;i++){const t=i/24*Math.PI*2;pts.push(ground(x+rx*Math.cos(t),z+rz*Math.sin(t),.02));}poly(g,pts,`rgba(110,62,26,${a})`);};
  wear(0,17.5,.75,.45,.35);wear(-.98,.1,.55,.8,.28);wear(.98,.1,.55,.8,.28);wear(0,-.6,1.2,.5,.18);
  for(const [bx,bz] of BASES.slice(1,4))wear(bx,bz,1.1,1.1,.22);
  /* 打擊區白線被釘鞋踩淡、斷開 */{g.save();g.strokeStyle='rgba(205,150,95,.85)';g.lineCap='round';for(const s2 of[-1,1])for(const [x,z0,z1] of[[s2*.37,-.28,-.05],[s2*.37,.28,.46],[s2*1.59,-.1,.18],[s2*1.59,.52,.62]]){const a=ground(x,z0,.012),b=ground(x,z1,.012);if(!a.ok||!b.ok)continue;g.lineWidth=Math.max(1.6,H/170);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}g.restore();}
  infieldMark(g);fieldEdges(g);lightPool(g);
  wear(9,35,1.2,.8,.15);wear(-9,34,1.2,.8,.15);
  const ADS=PARK.retro?[['老牌汽水','#b0412e'],['ROOT BEER','#c08a2e'],['理髮廳','#2e6a8a'],['DINER 24H','#8a2e4a'],['火柴牌','#c05a2e'],['TOBACCO-FREE','#3a6a3a']]:[['巔峰對決','#2d4a6b'],['NIGHT GAME','#5b3b4f'],['夜光運動飲料','#3b5a48'],['PEAK SPORTS','#6b5a35'],['DUEL TV','#41406b'],['球場熱狗堡','#2f5d63']];
  [-36,-24,-12,12,24,36].forEach((d,i)=>{if(PARK.mon&&d<-10)return;/* 不跟綠色怪物重疊 */const [txt,col]=ADS[i],top=arcPts(wallDist,2.55,d-5.5,d+5.5,1),bot=arcPts(wallDist,.45,d-5.5,d+5.5,1);
    poly(g,[...bot,...top.reverse()],col,'rgba(255,255,255,.12)',1);const t=d*Math.PI/180,r=wallDist(d)-.1,c=proj(r*Math.sin(t),1.5,r*Math.cos(t));
    if(c.ok&&c.s>2.2){g.font=`700 ${Math.max(7,c.s*1.05)}px ${FONT}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle='rgba(236,240,248,.8)';g.fillText(txt,c.x,c.y);}});
  if(!dome)for(const T of towers){const tp=proj(T.x,58,T.z),a=proj(T.x*.3-10,0,T.z*.3),b2=proj(T.x*.3+10,0,T.z*.3);if(!tp.ok||!a.ok||!b2.ok||tp.y>H||!isFinite(a.x+b2.x+tp.x))continue;
    const cg=g.createLinearGradient(tp.x,tp.y,(a.x+b2.x)/2,(a.y+b2.y)/2);cg.addColorStop(0,`rgba(255,250,225,${bgPhase()===2?.16:.09})`);cg.addColorStop(1,'rgba(255,250,225,0)');g.fillStyle=cg;g.beginPath();g.moveTo(tp.x,tp.y);g.lineTo(a.x,a.y);g.lineTo(b2.x,b2.y);g.closePath();g.fill();}
  bakeSky(g,wt);
  const v=g.createRadialGradient(W/2,H*.55,H*.35,W/2,H*.55,Math.max(W,H)*.85);v.addColorStop(0,'rgba(0,0,0,0)');v.addColorStop(1,'rgba(4,8,18,.5)');g.fillStyle=v;g.fillRect(0,0,W,H);
}

/* ================= 人物共用：肩寬、背名、背號 ================= */
const SHW=.165,PCX=1.35,PCY=.8;
function backName(n){if(!n)return '';if(/[A-Za-z]/.test(n)){const w=n.replace(/\s+Jr\.?$/,'').trim().split(/\s+/),s=(w.length>1?(w.length===2&&/^[A-Z][a-z]+-[a-z]+$/.test(w[1])?w[0]:w.slice(1).join(' '))/* 韓式名（Park Hae-min）取姓；Crow-Armstrong 這種複姓照常 */:w[0]).toUpperCase();return s.length<=18?s:'';}
  /* 中日韓名字：有間隔號取前段，最多 5 字，背面字級依字數縮放 */let c=String(n);if(c.includes('·'))c=c.split('·')[0];return c.length<=5?c:c.slice(0,4);}
function numOf(p){if(!p)return null;return p.num!=null&&p.num!==''?p.num:(hashStr(p.n)%98)+1;}
function kit(t,helmet,pl){const home=t.idx===1,base=t.alt?t.def.trim:t.def.color,b=build(pl),CO=pl&&CUSTOM_OUTFITS[pl.n];
  if(CO){return {uni:null,lt:null,tid:'c_'+pl.n,home:false,jersey:CO.jersey,trim:CO.trim||CO.jersey,pants:CO.pants,hat:CO.hat||CO.hair||'#18181c',sleeve:CO.sleeve||CO.jersey,sock:CO.sock||CO.pants,longP:CO.longP!==false,shoe:CO.shoe||'#141a2c',skin:CO.skin||b.skin,helmet:false,noCap:true,
    logo:'',logoTxt:'',word:'',gear:'#222630',glove:CO.glove||'#7a4a24',bat:CO.bat||'black',hair:CO.hair||'#17110d',shades:!!CO.shades,arms:CO.arms||'long',wb:CO.wb||null,pin:CO.pin||null,dirt:dirtOf(pl)/4,custom:CO};}
  const uni=UNI[t.def.id]||null;
  const v=b.v||0,pants=home?(uni&&uni.flannel?shade(uni.home,-.03):'#e9e7df'):'#c7cbd3',longP=(v>>>3)%9<4;
  return {uni,lt:uniColors(t,home),tid:t.def.id+(t.alt?'a':''),home,jersey:home?(uni&&uni.home||'#f1efe8'):base,trim:home?base:'#ffffff',pants,hat:base,sleeve:shade(base,-.2),sock:longP?pants:base,longP,shoe:'#141a2c',skin:b.skin,helmet,
    logo:home?'#ffffff':(t.def.trim==='#111111'?'#ffffff':t.def.trim),logoTxt:(t.def.abbr||'')[0]||'',word:t.def.abbr||'',gear:shade(t.alt?t.def.color:t.def.trim||base,-.15),
    glove:['#7a4a24','#1d1d22','#b07a3c'][(v>>>5)%3],bat:['black','wood','two'][(v>>>7)%3],hair:['#17110d','#241912','#3b2a1c'][(v>>>9)%3],shades:(v>>>11)%6===0,
    /* 穿搭：長袖／短袖露前臂／單臂壓縮袖套；部分球員戴護腕；傳統球隊主場直條紋；滑壘撲接後的紅土髒污 */arms:['long','long','long','long','short','short','short','oneR','oneL','short'][(v>>>13)%10],wb:(v>>>17)%3===0?(home?base:'#f4f5f8'):null,pin:home&&PIN_TEAMS.has(t.def.id)?base:null,dirt:dirtOf(pl)/4};}
const PIN_TEAMS=new Set(['npb','mlb','lgd','jpl']);
const scaleJ=(J,h,ref=0)=>{for(const k in J)J[k][1]=ref+(J[k][1]-ref)*h;return J;};

/* ================= 投手：揮臂式／固定式、跨步對齊放球點、收尾 ================= */
/* 投手關鍵影格：[x 左右, y 高度, 朝胸口前方的深度, 朝本壘的縱深]；抬腿與跨步時真正側身，放球前才轉正 */
const PK=[
 {t:0,turn:1,pel:[0,.92],nek:[0,1.55],rEl:[-.2,1.3],rHa:[-.04,1.28],lEl:[.2,1.3],lHa:[.04,1.28],lKn:[.12,.47],lFt:[.13,.02],rKn:[-.12,.47],rFt:[-.13,.02]},
 {t:.45,turn:.02,pel:[-.03,.95],nek:[-.04,1.58],rEl:[-.14,1.3,.06],rHa:[-.02,1.36,.14],lEl:[.12,1.32,.06],lHa:[.02,1.38,.14],lKn:[-.02,1.04,.36],lFt:[-.01,.56,.24],rKn:[-.06,.47],rFt:[-.08,.02]},
 {t:.9,turn:.1,pel:[.03,.82],nek:[.05,1.42],rEl:[-.2,1.42,0,-.25],rHa:[-.26,1.56,0,-.45],lEl:[.14,1.3,0,.2],lHa:[.15,1.34,0,.36],lKn:[.04,.47,.12],lFt:[.04,.02,.05],rKn:[-.1,.42],rFt:[-.08,.02]},
 {t:1.1,turn:.85,pel:[.05,.79],nek:[.05,1.38],rEl:[-.32,1.62],rHa:[-.36,1.86],lEl:[.2,1.15,0,.1],lHa:[.15,1.0,0,.15],lKn:[.1,.45],lFt:[.1,.02],rKn:[-.08,.47],rFt:[-.08,.1]},
 {t:1.45,turn:1,pel:[.1,.76],nek:[.15,1.25],rEl:[.15,1.05],rHa:[.35,.75],lEl:[.22,1.12],lHa:[.06,1.17],lKn:[.12,.43],lFt:[.12,.02],rKn:[.06,.5],rFt:[.16,.27]}];
const PKside={2:{rEl:[-.4,1.25,0,-.2],rHa:[-.66,1.22,0,-.3]},3:{rEl:[-.36,1.33],rHa:[-.56,1.38]}};
const PKset={0:{turn:.15,rEl:[-.16,1.2],rHa:[-.03,1.24,.1],lEl:[.16,1.2],lHa:[.03,1.26,.1]},1:{turn:.1,lKn:[0,.74,.26],lFt:[0,.34,.16],rEl:[-.14,1.22],rHa:[-.02,1.28,.12],lEl:[.14,1.24],lHa:[.02,1.3,.12]}};
const PKslide={1:{turn:.12,lKn:[.07,.56,.06],lFt:[.06,.15,.03]}};
function pitcherPose(t,side,set,st,slide,prep){
  t=clamp(t,0,1.45);let i=0;while(i<PK.length-2&&t>PK[i+1].t)i++;
  const S0=st&&PKSTY[st]||{},S1=prep&&PKSTY[prep]||{},S={};for(const j of [0,1,2,3,4])if(S0[j]||S1[j])S[j]={...(S0[j]||{}),...(S1[j]||{})};const fr=j=>({...PK[j],...(side?PKside[j]||{}:{}),...(S[j]||{}),...(set&&!(st==='rivera'&&j>1)?PKset[j]||{}:{}),...(set&&slide?PKslide[j]||{}:{})});
  /* Hermite 連續曲線：每個關節通過關鍵影格時速度連續，不會出現切換卡頓 */
  const n=PK.length,F=[];for(let q=0;q<n;q++)F.push(fr(q));const A=F[i],B=F[i+1],h=B.t-A.t,u=clamp((t-A.t)/h,0,1),u2=u*u,u3=u2*u,h00=2*u3-3*u2+1,h10=u3-2*u2+u,h01=-2*u3+3*u2,h11=u3-u2;
  const val=(j,c)=>{const g=q=>{const v=F[q][j];return j==='turn'?v:(v?v[c]||0:0);};const tan=q=>{if(q<=0||q>=n-1)return 0;/* 投球手臂經過引臂、放球影格時不停頓：用連續切線，速度在放球時最大 */if(q===3&&(j==='rHa'||j==='rEl'))return (g(q+1)-g(q-1))/Math.max(1e-3,F[q+1].t-F[q-1].t);const d0=(g(q)-g(q-1))/Math.max(1e-3,F[q].t-F[q-1].t),d1=(g(q+1)-g(q))/Math.max(1e-3,F[q+1].t-F[q].t);if(d0*d1<=0)return 0;/* 單調限制：不過衝 */const m=(g(q+1)-g(q-1))/(F[q+1].t-F[q-1].t)*.85,lim=3*Math.min(Math.abs(d0),Math.abs(d1));return Math.sign(m)*Math.min(Math.abs(m),lim);};return h00*g(i)+h10*h*tan(i)+h01*g(i+1)+h11*h*tan(i+1);};
  const o={turn:val('turn')};for(const j in A){if(j==='t'||j==='turn')continue;o[j]=[val(j,0),val(j,1),val(j,2),val(j,3)];}return o;
}
function auraOf(p,ti){if(G.surge&&G.surge[ti]>0)return 'rgba(255,90,90,';if(p&&p.cond===2)return 'rgba(255,205,70,';return null;}
function pitcherSweat(g,p,J,base,Z){const sta=clamp(1-(p.pc+(p.fx||0))/(p.sta+25),0,1);if(sta>=.25)return;const hp=proj(J.nek[0],base+J.nek[1]+.2,Z),s=hp.s;if(s<20)return;
  for(let i=0;i<3;i++){const ph=(G.clock*1.1+i*.37)%1,x=hp.x+(i-1)*s*.11+(i===1?s*.04:0),y=hp.y-s*.05+ph*s*.18;g.globalAlpha=1-ph;g.fillStyle='#bfe7ff';g.beginPath();g.moveTo(x,y-s*.025);g.quadraticCurveTo(x+s*.018,y,x,y+s*.012);g.quadraticCurveTo(x-s*.018,y,x,y-s*.025);g.fill();}g.globalAlpha=1;}
/* 胸腰分離：跨步著地時骨盆先轉向本壘，胸口留在側身，最後 0.15 秒才像彈簧一樣轉正 */
function hipSep(tt,turn,act){if(!act)return turn;if(tt<.8)return turn;if(tt<.95)return lerp(.1,.8,ease((tt-.8)/.15));if(tt<1.1)return lerp(.8,.92,(tt-.95)/.15);return Math.max(turn,.92);}
function chestSep(tt,turn){if(tt<.8||tt>=1.3)return turn;if(tt<.95)return Math.min(turn,.12);if(tt<1.1){const k=(tt-.95)/.15;return lerp(.12,.85,k*(1.4-.4*k));}/* 放球時胸口還在轉，之後才慢下來 */const v=(tt-1.1)/.2;return Math.max(turn,lerp(.85,1,1-(1-v)*(1-v)));}
/* 引臂 L 形：el＝上臂仰角（弧度，負＝手肘略低於肩）、up／out＝前臂往上／往外的比例 */
const COCK={over:{el:-.08,up:1,out:.12},highover:{el:.05,up:1,out:-.05},threeq:{el:-.1,up:.85,out:.45},side:{el:-.16,up:.6,out:.8,e:.93},lowside:{el:-.22,up:.5,out:.8,e:.93},sub:{el:-.75,up:.4,out:.75,e:.92,drift:.12,dy:-.16}};
/* 手臂專用時間：引臂後加速甩向放球點（放球瞬間最快），放球後快速減速收尾 */
function armT(tt){if(tt<=.9)return tt;if(tt<=1.1){const u=(tt-.9)/.2;return .9+.2*(.85*u+.15*u*u);}if(tt<1.39){const v=(tt-1.1)/.29;return 1.1+.35*(1-(1-v)*(1-v));}return 1.45;}
/* 放球瞬間手臂的方向（往外、往上、往前），決定放球點高低 */
const RELDIR={highover:[.35,.69,.72],tilt:[.1,1.6,.45],over:[.6,.76,.72],threeq:[.85,.665,.72],sling:[1,-.05,.6],lowside:[1,.11,.6]};
const SIDEARM=new Set(['lowside','slingshot','sub']);
function drawPitcher(g){
  const t=fld(),p=curPitcher(),m=p.hand==='R'?1:-1,b=build(p),runners=G.bases.some(Boolean);
  const PS=pitStyle(p),sty=PS.style,act=['windup','flight','hit','result'].includes(G.state)&&G.wclock>0&&(G.released||G.state==='windup'),prep=PS.prep,setP=runners||prep==='stretch'||prep==='dangle',wk=setP?(slideOn()||prep!=='hesitate'?'':'hesitate'):WARPS.has(prep)?prep:sty,tt=act?pitWarp(G.wclock,wk):0;
  const SM=sty==='longstride'||prep==='longstride'||prep==='glide'?1.18:sty==='dropdrive'||prep==='dropdrive'?1.15:1,pose=(()=>{const q=pitcherPose(tt,p.slot==='side',setP,sty,slideOn(),prep);if(act&&tt>.9){const q2=pitcherPose(armT(tt),p.slot==='side',setP,sty,slideOn(),prep);q.rEl=q2.rEl;q.rHa=q2.rHa;
      /* 手的高度單獨提早走：手先越過最高點，放球那一刻已經在往下甩，不會停在頂點 */const w=sstep((tt-.88)/.1)*(1-sstep((tt-1.25)/.15));if(w>0&&sty!=='sub'){const q3=pitcherPose(armT(Math.min(1.45,tt+.07*w)),p.slot==='side',setP,sty,slideOn(),prep);q.rHa=[q.rHa[0],q3.rHa[1],q.rHa[2],q.rHa[3]];q.rEl=[q.rEl[0],q3.rEl[1],q.rEl[2],q.rEl[3]];}}return q;})(),stride=ease(clamp((tt-.45)/.65,0,1))*SM,Z=18.3-1.2*stride,base=.25,J={};
  /* 軸心腳留在投手板，骨盆、上半身、前腳往前延伸；收尾時後腳才被帶上來 */
  const ft=ease(clamp((tt-1.1)/.35,0,1)),pelZ=18.3-.97*stride,
    /* 收尾：後腳先貼著斜坡拖離投手板，再甩到骨盆後方 0.25～0.4 m */rearZ=lerp(18.3,pelZ+.32,ft),
    ZJ={rFt:rearZ,rKn:lerp(18.3-.5*stride,pelZ+.16,ft),pel:pelZ,nek:18.3-1.2*stride,rEl:18.3-1.2*stride,rHa:18.3-1.2*stride,lEl:18.3-1.1*stride,lHa:18.3-1.1*stride,lKn:18.3-1.25*stride,lFt:18.3-1.42*stride};/* 跨步約身高的 75～80%，放球點才夠前面 */
  for(const k in pose)if(k!=='turn'){J[k]=[pose[k][0]*m,pose[k][1]*b.h,(ZJ[k]??Z)-(pose[k][3]||0)];if(pose[k][2])J[k][3]=pose[k][2];}
  /* 放球不煞車：跨步在 1.1 秒剛好停住，所以上半身繼續往本壘壓、投球手再往前甩一段，速度在放球瞬間最快 */
  if(act&&sty!=='rivera'){const ub=.24*sstep((tt-.98)/.34),wp=.38*sstep((tt-.97)/.26);for(const k of['nek','rEl','rHa','lEl','lHa'])if(J[k])J[k][2]-=ub;J.rHa[2]-=wp;J.rEl[2]-=wp*.55;}
  /* 放球後手往手套側甩過身體 */
  if(act&&sty!=='rivera'&&sty!=='sub'){const cx=sstep((tt-1.0)/.22)*(1-sstep((tt-1.3)/.15));J.rHa[0]+=m*.14*cx;J.rEl[0]+=m*.06*cx;}
  /* 斜向藏球：出手前後手臂往身體外側甩得更開（配合較外側的出手點） */
  if(act&&prep==='crossfire'){const k=sstep((tt-.85)/.2)*(1-sstep((tt-1.3)/.15));J.rHa[0]-=.12*m*k;J.rEl[0]-=.06*m*k;}
  if(act&&sty!=='rivera'){const J0={};for(const k in J)J0[k]=J[k].slice();
    /* 抬腿到頂點：上身往二壘方向微微後仰，平衡抬起來的腿 */const UP=['nek','rEl','rHa','lEl','lHa'],rotU=th=>{const P=J.pel,c=Math.cos(th),sn=Math.sin(th);for(const k of UP){if(!J[k])continue;const y=J[k][1]-P[1],z=J[k][2]-P[2];J[k][1]=P[1]+y*c+z*sn;J[k][2]=P[2]+z*c-y*sn;}};const lb=sstep((tt-.15)/.3)*(1-sstep((tt-.6)/.3));rotU(-.13*lb);
    /* 跨步：重心往下沉再往前推（drop and drive），腳踩著地、膝蓋自然多彎 */const dd=sstep((tt-.5)/.45)*(1-.6*sstep((tt-1.2)/.25));for(const k in J){if(/Ft$|Kn$/.test(k))continue;J[k][1]-=.075*dd*(1-.45*sstep((tt-.95)/.15));}/* 放球時從低點往上撐起來 */
    /* 放球時上半身往本壘壓過去（肩膀到前腳正上方），球才能在前腳前面放出去 */const lean=sstep((tt-.9)/.2)*(1-sstep((tt-1.2)/.2));if(lean>0)rotU(.28*lean);
    /* 出手後：上身往本壘大幅前折、頭往下，後腳被帶起來甩到身後 */const fin=ease(clamp((tt-1.08)/.32,0,1));J.pel[2]-=.06*fin;for(const k of UP)if(J[k])J[k][2]-=.06*fin;rotU(.42*fin);J.rFt[1]+=.2*fin;J.rFt[2]+=.05*fin;legIK(J0,J,'r');legIK(J0,J,'l');}
  /* 跨步腳落在投手丘斜坡較低處 */
  /* 雙腳都踩在投手丘斜坡上（與腳底陰影用同一個地面高度） */
  for(const s2 of['l','r']){const d=moundY(J[s2+'Ft'][2])-.25;J[s2+'Ft'][1]+=d;J[s2+'Kn'][1]+=d*.5;}
  let look=0,behind=tt>.3&&tt<1.0?['r']:[];const E=G.emoP,staL=clamp(1-(p.pc+(p.fx||0))/(p.sta+25),0,1);
  if(!act&&E&&E.kind==='pump'&&G.state==='result'){const k=ease(clamp((E.age-.25)/.25,0,1)),PV=[{rEl:[-.36,1.22],rHa:[-.16,1.02],lEl:[.24,1.1],lHa:[.26,.92],nek:[-.04,1.5],rKn:[-.16,.47],rFt:[-.22,.02]},
      {rEl:[-.32,1.0],rHa:[-.24,.8],lEl:[.32,1.0],lHa:[.24,.8],nek:[.05,1.4],pel:[.02,.86],rKn:[-.18,.44],rFt:[-.24,.02],lKn:[.16,.44]},
      {rEl:[-.16,1.34,0,.3],rHa:[-.06,1.32,0,.55],lEl:[.24,1.1],lHa:[.26,.92],nek:[0,1.52]}],pose=PV[E.v||0];
    for(const j in pose){J[j]=[lerp(J[j][0],pose[j][0]*m,k),lerp(J[j][1],pose[j][1]*b.h,k),Z];if(pose[j][3]!=null)J[j][3]=pose[j][3]*k;}}
  if(!act&&E&&E.kind==='hrAllowed'&&E.age<5){
    if(p.n==='阿道夫·希特勒'){const wv=Math.sin(G.clock*18)*.25;J.rEl=[-.34*m,1.48*b.h,Z-.12];J.rHa=[(-.26+wv)*m,1.88*b.h,Z-.22];J.lEl=[.32*m,1.35*b.h,Z-.1];J.lHa=[(.28-wv)*m,1.65*b.h,Z-.18];J.nek[0]+=wv*.15*m;}
    else{J.lHa=[.2*m,.98*b.h,Z];J.lEl=[.36*m,1.16*b.h,Z];J.rHa=[-.2*m,.98*b.h,Z];J.rEl=[-.36*m,1.16*b.h,Z];J.nek[1]-=.07;}
  }
  else if(!act&&E&&E.kind==='sorry'&&G.state==='result'&&E.age<2.3){/* 觸身球後投手舉起手套示意 */const k=ease(clamp((E.age-.45)/.25,0,1))*(1-ease(clamp((E.age-1.9)/.3,0,1)));const pose={lEl:[.3,1.45],lHa:[.32,1.74],nek:[.03,1.52]};for(const j in pose)J[j]=[lerp(J[j][0],pose[j][0]*m,k),lerp(J[j][1],pose[j][1]*b.h,k),Z];}
  else if(!act&&PS.sig==='rivera'){}
  else if(!act&&prep==='dangle'&&['aim','wait','handoff','banner','windup'].includes(G.state)){const sw=Math.sin(G.clock*1.4)*.05;J.nek=[J.nek[0]+.02*m,J.nek[1]-.16*b.h,J.nek[2]-.16];J.pel[1]-=.04;J.rEl=[-.3*m,1.02*b.h,Z-.12];J.rHa=[(-.36+sw)*m,.66*b.h,Z-.2+sw];J.lEl=[.28*m,1.0*b.h,Z-.1];J.lHa=[.22*m,.78*b.h,Z-.16];J.rKn[1]-=.03;J.lKn[1]-=.03;}
  else if(!act){const hard=staL<.25||(G.abPitches&&G.abPitches.length>=7),c0=G.clock,br=Math.sin(c0*(hard?2.6:1.6))*(hard?.03:.01)+Math.sin(c0*2.9+1.3)*.005+Math.sin(c0*.73)*.004;J.nek[1]+=br;J.rHa[1]+=br+Math.sin(c0*1.9+.4)*.006;J.lHa[1]+=br+Math.sin(c0*2.3+2)*.005;J.pel[0]+=Math.sin(c0*.61)*.012*m;J.nek[0]+=Math.sin(c0*.61+.3)*.016*m;if(runners&&Math.sin(G.clock*.8)>.55)look=.05;
    const cyc=G.clock%6,sg=cyc<1.8?ease(clamp(cyc/.3,0,1))*ease(clamp((1.8-cyc)/.3,0,1)):0;
    if(sg>0){if(cyc>.5&&cyc<1.1&&Math.floor(G.clock/6)%3===1)look=Math.sin((cyc-.5)*22)*.04;else if(cyc>1.1&&cyc<1.5)J.nek[1]-=Math.max(0,Math.sin((cyc-1.1)*16))*.04;J.nek[1]-=.09*sg*b.h;J.pel[1]-=.03*sg;J.lHa=[lerp(J.lHa[0],.22*m,sg),lerp(J.lHa[1],.66*b.h,sg),Z];J.rHa=[lerp(J.rHa[0],-.06*m,sg),lerp(J.rHa[1],.98*b.h,sg),Z];if(sg>.5)behind=['r'];}
    else if(cyc>3&&cyc<4.5){const w=Math.sin((cyc-3)*16)*.035;J.rHa=[(-.05+w)*m,1.12*b.h,Z];J.lHa=[(.05-w)*m,1.14*b.h,Z];}}
  {/* 手的前後深度：引臂時往身後，0.98 之後一路往前甩，放球時正在最快的時候（不在放球那格折返） */const f=tt<.85?0:tt<.98?-.25*sstep((tt-.85)/.13):tt<1.25?-.25+.85*sstep((tt-.98)/.27):lerp(.6,.35,clamp((tt-1.25)/.2,0,1)),nf=tt<1.05?0:.3*ease(clamp((tt-1.05)/.4,0,1));if(act&&J.rHa&&tt>=.9){J.rHa[3]=f;J.rEl[3]=f*.45;J.nek[3]=nf;}}
  if(act&&!['tornado','sub'].includes(sty)){
    /* 前腳撐地：落地先微屈吸收，出手瞬間猛然蹬直 */
    {const hip=J.pel,ft=J.lFt,mid=[lerp(hip[0],ft[0],.52),lerp(hip[1]-.05,ft[1],.5),lerp(hip[2],ft[2],.5)];
     if(tt>.88&&tt<1.0)J.lKn[1]-=.04*Math.sin(Math.PI*(tt-.88)/.12);
     const br=tt<1.0?0:tt<1.1?ease((tt-1.0)/.1):tt<1.3?1:lerp(1,.55,sstep((tt-1.3)/.5));/* 撐直後保持，之後慢慢微彎卸力 */if(br>0)for(let c=0;c<3;c++)J.lKn[c]=lerp(J.lKn[c],mid[c],br*.85);}
    /* 手臂外旋反折：手肘先往前，前臂與球被甩在身後，最後一刻才甩出 */
    {const lb=tt<.9?0:tt<.98?ease((tt-.9)/.08):tt<1.08?1-sstep((tt-.98)/.1):0;if(lb>0){J.rHa[2]+=.34*lb;J.rHa[1]-=.04*lb;J.rEl[2]+=.06*lb;J.rEl[1]+=.04*lb;
      /* 前臂長度上限：反折時手不會被拉離手肘，IK 維持自然彎折 */const dx=J.rHa[0]-J.rEl[0],dy=J.rHa[1]-J.rEl[1],dz=(J.rHa[2]||0)-(J.rEl[2]||0),L=Math.hypot(dx,dy,dz),M=.27;if(L>M&&!SIDEARM.has(sty)&&p.slot!=='side'){/* 限制強度跟著反折量淡出，結束時手不會瞬間彈出去 */const k=lerp(1,M/L,Math.min(1,lb*3));J.rHa[0]=J.rEl[0]+dx*k;J.rHa[1]=J.rEl[1]+dy*k;J.rHa[2]=(J.rEl[2]||0)+dz*k;}}}
    /* 後腳被拉離投手板：先在土上拖行，再自然甩向三壘側 */
    {const lift=ease(clamp((tt-1.24)/.2,0,1)),dw=sstep((tt-.97)/.12)*(1-lift);/* 後腳從放球前就貼著投手板拖，之後才平順抬起 */if(dw>0)J.rFt[1]=lerp(J.rFt[1],.03,dw);if(tt>1.1){const dr=clamp((tt-1.1)/.18,0,1);J.rFt[0]=lerp(J.rFt[0],.16*m,lift);if(dr<1)dust((J.rFt[0]),J.rFt[2],m,.25);}}}
  /* ===== 多樣化：點地、鐘擺、側傾、收尾 ===== */
  if(act&&prep==='toetap'&&!setP){const w=G.wclock,u=clamp((w-.36)/.3,0,1),tap=Math.sin(Math.PI*u);if(tap>0){J.lFt[1]=lerp(J.lFt[1],.03,tap*.92);J.lFt[0]=lerp(J.lFt[0],.1*m,tap*.6);J.lKn[1]=lerp(J.lKn[1],.5,tap*.75);J.lKn[0]=lerp(J.lKn[0],.12*m,tap*.5);}}
  if(act&&sty==='tilt'){const k=sstep((tt-.8)/.36)*(1-.55*sstep((tt-1.2)/.25)),ka=sstep((tt-.95)/.17)*(1-.55*sstep((tt-1.2)/.25));J.nek[0]+=m*.14*k;J.rEl[0]+=m*.1*ka;J.rHa[0]+=m*.14*ka;J.rHa[1]+=.06*ka;J.lEl[0]+=m*.08*k;J.lHa[0]+=m*.08*k;J.lHa[1]-=.1*k;}
  if(act&&PS.fin&&PS.fin!=='std'&&sty!=='rivera'){const F=PS.fin,P=J.pel;
    if(F==='falloff'){/* 整個人往手套側摔出去，後腳大幅甩到前面撐住 */const k=sstep((tt-1.1)/.32);for(const j in J){const w=j==='lFt'?0:j==='lKn'?.45:j==='rFt'?1.5:j==='rKn'?1.15:1;J[j][0]+=m*.27*k*w;}J.nek[0]+=m*.1*k;J.rFt[2]-=.26*k;J.rKn[2]-=.15*k;J.pel[1]-=.06*k;J.nek[1]-=.05*k;}
    else if(F==='hop'){/* 前腳收尾跳一步往本壘 */const u=clamp((tt-1.2)/.26,0,1),hy=.13*Math.sin(Math.PI*u),fz=.32*sstep(u);for(const j in J){J[j][2]-=fz;if(j!=='rFt'&&j!=='rKn')J[j][1]+=hy;}J.lFt[1]+=hy*.4;J.lKn[1]+=hy*.2;}
    else if(F==='square'){/* 放球後馬上回到面向本壘的守備姿勢：雙腳張開、半蹲、手套擺在前面 */const k=sstep((tt-1.26)/.22);if(k>0){const h=b.h,cx=(J.lFt[0]+J.rFt[0])/2,cz=Math.min(J.lFt[2],J.rFt[2])+.12,T={pel:[cx,.72*h,cz],nek:[cx,1.24*h,cz-.12],lKn:[cx+.22*m,.44*h,cz-.12],rKn:[cx-.22*m,.44*h,cz-.12],lFt:[cx+.3*m,.02,cz],rFt:[cx-.3*m,.02,cz+.02],lEl:[cx+.26*m,1.0*h,cz-.2],lHa:[cx+.12*m,.86*h,cz-.38],rEl:[cx-.26*m,1.0*h,cz-.18],rHa:[cx-.1*m,.84*h,cz-.34]};
      for(const j in T)if(J[j]){for(let c=0;c<3;c++)J[j][c]=lerp(J[j][c],T[j][c],k);if(J[j][3]!=null)J[j][3]=lerp(J[j][3],.1,k);}}}}
  /* ===== 投完球：站穩、走回投手丘、接捕手回傳、依結果反應（不再定在收尾姿勢） ===== */
  let ppTurn=null,ikm=null;
  {const ar=G.wclock-1.1,P=G.pitch;if(act&&G.released&&P&&ar>.3){
    const res=G.state==='result',ra=res?(G.resAge||0):0,L=G.abPitches&&G.abPitches[G.abPitches.length-1],kind=res&&L&&L.P===P?L.kind:null,hb=b.h;
    if(!P._pp)P._pp={x:J.pel[0],z:J.pel[2]};
    const noC=!!kind&&kind!=='inplay',walk=kind==='ball'&&G.abOver,K=(kind==='strike_c'||kind==='strike_s'||kind==='foul')&&G.abOver&&G.s>=3,v=((P.vel*10)|0)%3;
    const k1=sstep((ar-.42)/.42);
    /* 走回去：保送是轉身走下投手丘後方，其他是走回投手板 */
    const w=noC?sstep((ra-(walk?.3:.42))/(walk?1.1:.95)):0,tx=walk?P._pp.x*.4:0,tz=walk?18.95:18.3;
    const cx=lerp(P._pp.x,tx,w),cz=lerp(P._pp.z,tz,w),dist=Math.hypot(tx-P._pp.x,tz-P._pp.z)*w,ph=dist/.36*Math.PI,mv=w>.02&&w<.98?1:0;
    const lf=o=>mv*.08*Math.max(0,Math.sin(ph+o)),gy=moundY(cz)-.25;
    const S={pel:[cx,.9*hb-.012*Math.abs(Math.sin(ph))*mv,cz],nek:[cx,1.5*hb,cz-.03],
      lKn:[cx+.12*m,.47*hb+gy*.5+lf(0),cz-.05-lf(0)],lFt:[cx+.14*m,.02+gy+lf(0)*1.3,cz-lf(0)*1.4],rKn:[cx-.12*m,.47*hb+gy*.5+lf(Math.PI),cz-.05-lf(Math.PI)],rFt:[cx-.14*m,.02+gy+lf(Math.PI)*1.3,cz-lf(Math.PI)*1.4],
      lEl:[cx+.25*m,1.08*hb,cz-.08],lHa:[cx+.15*m,1.0*hb,cz-.22],rEl:[cx-.25*m,1.05*hb,cz-.03],rHa:[cx-.24*m,.84*hb+Math.sin(ph)*.03*mv,cz-.05]};
    const O=(pose,kk)=>{if(kk<=0)return;for(const j in pose){const q=pose[j];S[j]=[lerp(S[j][0],cx+q[0]*m,kk),lerp(S[j][1],q[1]*hb,kk),lerp(S[j][2],cz+(q[2]||0),kk)];}};
    const win=(a,b,ra2=.15,rb=.25)=>sstep((ra-a)/ra2)*(1-sstep((ra-b)/rb));
    const E=G.emoP;
    if(E&&E.kind==='pump'){const kk=ease(clamp((E.age-.15)/.2,0,1))*(1-ease(clamp((E.age-1.25)/.3,0,1))),bo=Math.abs(Math.sin(E.age*9))*.05;
      const pu=Math.max(0,Math.sin(Math.min(E.age,.9)*7));O([{rEl:[-.38,1.22+.12*pu,-.04],rHa:[-.3,1.12+.42*pu,-.1],nek:[-.04,1.48,-.04]},{rEl:[-.34,1.02,-.06],rHa:[-.24,.86,-.12],lEl:[.34,1.02,-.06],lHa:[.24,.88,-.12],nek:[0,1.42,-.1],pel:[0,.86]},{rEl:[-.3,1.42,-.2],rHa:[-.36,1.62,-.42],nek:[-.02,1.5,-.03]}][E.v||0],kk);/* 0 揮拳、1 低吼、2 指向捕手 */}
    else if(E&&E.kind==='sorry'){O({lEl:[.3,1.45,-.05],lHa:[.32,1.74,-.08],nek:[.03,1.52,-.02]},win(.35,1.7,.2,.3));}
    else if(E&&E.kind==='hrAllowed'&&p.n==='阿道夫·希特勒'&&E.age<5){/* 被轟全壘打：在投手丘上雙手狂揮、跳腳發飆 */const wv=Math.sin(G.clock*18)*.25,hop=.1*Math.max(0,Math.sin(G.clock*13)),kk=ease(clamp(E.age/.3,0,1))*(1-ease(clamp((E.age-4.5)/.5,0,1)));
      O({rEl:[-.34,1.48,-.12],rHa:[-.26+wv,1.88,-.22],lEl:[.32,1.35,-.1],lHa:[.28-wv,1.65,-.18],nek:[wv*.15,1.5,-.04],lKn:[.12,.5+hop,-.05],lFt:[.14,.03+hop*1.4,0]},kk);}
    else if(K){/* 三振：手套一拍，轉身走開 */const kk=win(.15,.75,.12,.2);O({rEl:[-.1,1.1,-.18],rHa:[.06,1.04,-.26],lHa:[.12,1.02,-.26]},kk);if(ra>.7)ppTurn=lerp(1,-.35,sstep((ra-.7)/.5));}
    else if(walk){ppTurn=lerp(1,-.55,sstep((ra-.2)/.45));O({nek:[0,1.44,-.06]},win(.2,2,.3,.3));}
    else if(kind==='ball'){/* 壞球：歪頭看主審／手套拍大腿／踢一下土 */
      if(v===0){O({nek:[-.05,1.46,-.04],rEl:[-.32,1.04,.02],rHa:[-.2,.94,.04]},win(.15,.85,.15,.25));look=.04*win(.2,.7);}
      else if(v===1){O({lEl:[.24,.9,-.04],lHa:[.22,.72,-.06]},win(.22,.42,.08,.14));}
      else{O({rKn:[-.1,.52,-.22],rFt:[-.08,.14,-.36]},win(.18,.4,.1,.12));}}
    else if(kind==='strike_c'||kind==='strike_s'){/* 好球：小點頭 */const nd=win(.15,.6,.1,.1);if(nd>0)S.nek[1]-=.035*Math.abs(Math.sin((ra-.15)*14))*nd;}
    /* 接捕手（界外球是主審）的回傳球 */
    if(noC){const t0=kind==='foul'?.5:.32,T=.55,ta=t0+T;
      O({lEl:[.3,1.22,-.14],lHa:[.12,1.34,-.36]},win(ta-.3,ta+.14,.22,.25));
      O({rEl:[-.2,1.1,-.12],rHa:[.06,1.1,-.28]},win(ta+.08,ta+.42,.12,.18));
      if(!P._rt)P._rt={t0,T,from:kind==='foul'?[.15,1.8,-2.3]:[.22,1.05,-1.05]};}
    for(const j in S){if(!J[j])continue;for(let c=0;c<3;c++)J[j][c]=lerp(J[j][c],S[j][c],k1);if(J[j][3]!=null)J[j][3]=lerp(J[j][3],DEF_FW[j]??0,k1);}
    if(P._rt){P._rt.to=[J.lHa[0],J.lHa[1]+base,J.lHa[2]];P._rt.P=P;G._rt=P._rt;}}}
  /* 換回待機姿勢時從上一個姿勢平滑接過去，不會一下跳回投手板 */
  /* 開始投球：從看暗號的最後一個姿勢平順接過去 */{const I=G._idleSnap;if(!act){G._idleSnap={J:JSON.parse(JSON.stringify(J)),n:p.n,t:G.clock};}else if(!G.released&&I&&I.n===p.n&&G.wclock<.28&&G.clock-I.t<.6){const k=sstep(G.wclock/.28);for(const j in J)if(I.J[j])for(let c=0;c<3;c++)J[j][c]=lerp(I.J[j][c],J[j][c],k);}}
  {const snap=G._ppSnap;if(act&&G.released){G._ppSnap={J:JSON.parse(JSON.stringify(J)),t:G.clock,n:p.n};}
   else if(!act&&snap&&snap.n===p.n&&(snap.t0!=null||G.clock-snap.t<1)){if(snap.t0==null)snap.t0=G.clock;const k=sstep((G.clock-snap.t0)/.45);for(const j in J)if(snap.J[j])for(let c=0;c<3;c++)J[j][c]=lerp(snap.J[j][c],J[j][c],k);ikm=1-k;if(k>=1)G._ppSnap=null;}
   else if(!act&&snap)G._ppSnap=null;}
  /* 腿長安全限制：髖到腳踝超過 0.88×身高就把腳踝往骨盆方向收（貼地的腳只水平滑回，不會浮起） */
  {const Lmax=.85*b.h/* 比骨長總和略短，貼地的腳不會在骨架裡被拉離地面 */,hip=[J.pel[0],J.pel[1]-.05,J.pel[2]];for(const s of['l','r']){const a=J[s+'Ft'],ay=a[1]+.07,dx=a[0]-hip[0],dy=ay-hip[1],dz=a[2]-hip[2],D=Math.hypot(dx,dy,dz);if(D<=Lmax)continue;
    /* 貼地時水平滑回、離地時往骨盆收；兩種在 4～14 公分之間平順過渡，腳不會在切換那一格跳 */const k3=Lmax/D,B3=[hip[0]+dx*k3,hip[1]+dy*k3-.07,hip[2]+dz*k3];let A3=B3;if(Math.abs(dy)<Lmax){const hz=Math.hypot(dx,dz),hm=Math.sqrt(Lmax*Lmax-dy*dy),k=hm/hz;A3=[hip[0]+dx*k,a[1],hip[2]+dz*k];}
    const wb=clamp((a[1]-.04)/.1,0,1);for(let c=0;c<3;c++)a[c]=lerp(A3[c],B3[c],wb);}}
  for(const k in J)J[k][1]+=base;
  /* 揮臂殘影：記錄投球手前臂軌跡 */
  {const H2=G._armH||(G._armH=[]);if(act&&tt>1.0&&tt<1.22){const e=J.rEl,hn=J.rHa;/* 以動作時間（不是幀數）保留最近 0.06 秒，暫停時不推進 */if(!H2.length||tt-H2[H2.length-1].tt>.004){const it=[e.slice(),hn.slice()];it.tt=tt;H2.push(it);}while(H2.length>2&&tt-H2[0].tt>.06)H2.shift();
     g.save();for(let q=1;q<H2.length;q++){const [e0,h0]=H2[q-1],[e1,h1]=H2[q],pe0=proj(e0[0],e0[1],e0[2]),ph0=proj(h0[0],h0[1],h0[2]),pe1=proj(e1[0],e1[1],e1[2]),ph1=proj(h1[0],h1[1],h1[2]);
       g.globalAlpha=.12+.24*q/H2.length;g.fillStyle='rgba(235,240,250,1)';g.beginPath();g.moveTo(pe0.x,pe0.y);g.lineTo(ph0.x,ph0.y);g.lineTo(ph1.x,ph1.y);g.lineTo(pe1.x,pe1.y);g.closePath();g.fill();}g.restore();}else H2.length=0;}
  /* 左投：關節左右標籤對調、仍面向本壘，避免整個人被當成背對鏡頭而抬錯腳 */
  if(m<0)for(const a of['El','Ha','Kn','Ft']){const t2=J['r'+a];J['r'+a]=J['l'+a];J['l'+a]=t2;}
  drawPerson(g,J,j=>proj(j[0],j[1],j[2]),kit(t,false,p),proj(0,0,Z).s,G._pitOpt={key:p,gy:base,fx:-m,m:1,gloveR:m<0,turn:ppTurn!=null?ppTurn:(act&&sty!=='tornado')?chestSep(tt,pose.turn):pose.turn,hipTurn:ppTurn!=null?ppTurn:sty==='tornado'?pose.turn:hipSep(tt,pose.turn,act),lookAt:[0,1,0],bw:b.w,hs:lerp(1,b.h,.5),glove:true,ball:!G.released&&act&&tt>.55,/* 雙手分開後才看得到球 */longSleeve:true,name:p.n,ik:false,rel:act&&sty!=='sub'&&sty!=='rivera'&&ppTurn==null?{side:m>0?'R':'L',k:sstep((tt-.95)/.13)*(1-sstep((tt-1.1)/.2)),dir:RELDIR[sty==='lowside'?'lowside':(sty==='slingshot'||p.slot==='side')?'sling':sty==='threeq'?'threeq':sty==='highover'?'highover':sty==='tilt'?'tilt':'over']}:null,poleMem:(p._pm=p._pm&&G.clock-(p._pmT||0)<.2?p._pm:{},p._pmT=G.clock,p._pm),ikMix:ikm!=null?ikm:(E&&E.kind==='hrAllowed'&&!act)?1:!act?0:!G.released?sstep(G.wclock/.3):1,armL:b.h,behind,pitchFeet:{tt:act&&ppTurn==null?tt:0,front:m>0?'L':'R',m},num:numOf(p),lookX:smoothLook(p,look),aura:auraOf(p,1-G.half),cock:act&&sty!=='rivera'?(()=>{const C=COCK[sty==='sub'?'sub':sty==='lowside'?'lowside':(sty==='slingshot'||p.slot==='side')?'side':sty==='threeq'?'threeq':(sty==='highover'||sty==='tilt')?'highover':'over'],e=C.e||.95;return {side:m>0?'R':'L',k:sstep((tt-.58)/.2)*(1-sstep((tt-e)/.13)),pg:clamp((tt-.62)/(e-.58),0,1),...C};/* 手肘彎著一直到放球前一刻才甩直 */})():null});
  {/* 記下畫面上投球手的位置與速度：放球時球從這裡出發 */const R=G._pitOpt&&G._pitOpt._R;if(R&&act&&!G.released){const w=R[m>0?'wR':'wL'];if(w){const pv=G._handW;G._handW={p:w.slice(),t:G.clock,v:pv&&G.clock>pv.t?[(w[0]-pv.p[0])/(G.clock-pv.t),(w[1]-pv.p[1])/(G.clock-pv.t),(w[2]-pv.p[2])/(G.clock-pv.t)]:[0,0,0]};}}}
  pitcherSweat(g,p,J,0,Z);
}
/* 看跑者、歪頭：角度平滑轉過去 */function smoothLook(p,tg){const dt=Math.min(G._rdt||1/60,.1),k=1-Math.exp(-dt*9);p._lk=lerp(p._lk??tg,tg,k);return Math.abs(p._lk)<1e-4?0:p._lk;}

/* ================= 野手與跑者（全景）：跑、背面跑、接滾地、接飛球、傳球、滑壘、離壘 ================= */
function plOf(t,k){if(k==='P')return curPitcher();if(k==='C')return catcherOf(t);return t.lineup.find(p=>p.pos===k)||null;}
function actorJ(x,z,a){if((a.act==='slide'||a.act==='dive')&&a._pl)markDirt(a._pl);
  const sx=a.back?-1:1,d=(a.d||0)*sx,ds=d||1,ph=a.ph||0;let o;
  switch(a.act){
    case 'run':if(a.back||!a.d){/* 正對或背對鏡頭跑：腿前後抬，不左右橫移 */const l=Math.sin(ph),up=v=>Math.max(0,v);o={pel:[0,.88+Math.abs(l)*.03],nek:[.1*d,1.42],rKn:[-.12,.5+up(l)*.26],rFt:[-.13,.04+up(l)*.34],lKn:[.12,.5+up(-l)*.26],lFt:[.13,.04+up(-l)*.34],rEl:[-.22,1.15],rHa:[-.2,.95+l*.13],lEl:[.22,1.15],lHa:[.2,.95-l*.13]};if(a.fist){o.rEl=[-.2,1.58];o.rHa=[-.12,1.9];}/* 繞壘時舉拳 */break;}
    {const l=Math.sin(ph)*.3,ln=.14*d;o={pel:[0,.88],nek:[ln,1.42],rKn:[-.1*ds+l*.6,.5],rFt:[-.14*ds+l,.04+(l>0?.14:0)],lKn:[.1*ds-l*.6,.5],lFt:[.14*ds-l,.04+(l<0?.14:0)],rEl:[-.15+l*.3,1.15],rHa:[-.12+l*.5,.98],lEl:[.15-l*.3,1.15],lHa:[.12-l*.5,.98]};if(a.fist){o.rEl=[-.18,1.58];o.rHa=[-.1,1.9];}break;}
    case 'dive':o={pel:[0,.36,,0],nek:[.72*ds,.5,,.05],lHa:[1.25*ds,.58,,.18],lEl:[.95*ds,.56,,.1],rHa:[.95*ds,.42,,-.05],rEl:[.62*ds,.46,,-.08],lKn:[-.36*ds,.3,,.08],lFt:[-.78*ds,.26,,.12],rKn:[-.3*ds,.22,,-.1],rFt:[-.72*ds,.12,,-.14]};break;
    case 'jump':o={pel:[0,1.25],nek:[0,1.8],rKn:[-.12,.95],rFt:[-.16,.55],lKn:[.14,.85],lFt:[.12,.45],rEl:[-.2,2.0],rHa:[-.1,2.25],lEl:[.2,2.1],lHa:[.16,2.4]};break;
    case 'hbpArm':{const w=Math.sin(ph*.7)*.02;o={pel:[0,.86],nek:[.08+w,1.36],rKn:[-.14,.46],rFt:[-.2,.02],lKn:[.14,.47],lFt:[.2,.02],lEl:[.2,1.1],lHa:[.17,.96],rEl:[-.04,1.18],rHa:[.17,1.26]};break;}
    case 'hbpBody':{const w=Math.sin(ph*.7)*.02;o={pel:[0,.82],nek:[.1+w,1.28],rKn:[-.14,.44],rFt:[-.2,.02],lKn:[.14,.45],lFt:[.2,.02],rEl:[-.24,1.0],rHa:[-.13,1.06],lEl:[.26,1.02],lHa:[.15,1.08]};break;}
    case 'hbpLeg':o={pel:[0,.84],nek:[.05,1.38],rKn:[-.12,.48],rFt:[-.14,.03],lKn:[.16,.62],lFt:[.12,.34],rEl:[-.06,1.0],rHa:[.1,.66],lEl:[.26,.98],lHa:[.18,.7]};break;
    case 'tuck':o={pel:[0,.8],nek:[0,1.28],rKn:[-.13,1.0],rFt:[-.13,.66],lKn:[.13,1.0],lFt:[.13,.66],rEl:[-.2,1.05],rHa:[-.12,.98],lEl:[.2,1.05],lHa:[.12,.98]};break;
    case 'pointsky':o={pel:[0,.9],nek:[0,1.46],rKn:[-.12,.48],rFt:[-.16,.02],lKn:[.12,.48],lFt:[.16,.02],rEl:[-.16,1.64],rHa:[-.1,1.98],lEl:[.16,1.64],lHa:[.1,1.98]};break;
    case 'clap':{const c=Math.abs(Math.sin(G.clock*9))*.06;o={pel:[0,.88],nek:[0,1.43],rKn:[-.13,.47],rFt:[-.18,.02],lKn:[.13,.47],lFt:[.18,.02],rEl:[-.24,1.18],rHa:[-.04-c,1.3],lEl:[.24,1.18],lHa:[.04+c,1.3]};break;}
    case 'basket':o={pel:[0,.84],nek:[0,1.4],rKn:[-.14,.45],rFt:[-.2,.02],lKn:[.14,.45],lFt:[.2,.02],rEl:[-.2,.98,.1],rHa:[-.05,.92,.26],lEl:[.2,.98,.1],lHa:[.05,.9,.26]};break;
    case 'hi5':o={pel:[0,.88],nek:[0,1.42],rKn:[-.14,.48],rFt:[-.2,.02],lKn:[.14,.48],lFt:[.2,.02],rEl:[-.3,1.62],rHa:[-.22,1.98],lEl:[.24,1.08],lHa:[.26,.9]};break;
    case 'crouch':o={pel:[0,.55],nek:[0,1.05],rKn:[-.22,.38],rFt:[-.2,.02],lKn:[.22,.38],lFt:[.2,.02],rEl:[-.22,.8],rHa:[-.12,.62],lEl:[.22,.85],lHa:[.22,.75]};break;
    case 'scoop':o={pel:[0,.62],nek:[0,1.02],rKn:[-.26,.36],rFt:[-.32,.02],lKn:[.26,.36],lFt:[.32,.02],rEl:[-.18,.55],rHa:[-.06,.2],lEl:[.18,.55],lHa:[.08,.18]};break;
    case 'reach':o={pel:[0,.92],nek:[0,1.46],rKn:[-.1,.5],rFt:[-.14,.04],lKn:[.12,.52],lFt:[.16,.08],rEl:[-.2,1.62],rHa:[-.08,1.85],lEl:[.2,1.72],lHa:[.16,2.02]};break;
    case 'throw':{const k=clamp(a.k,0,1),A={pel:[0,.88],nek:[0,1.42],rEl:[-.12*ds,1.15],rHa:[-.05*ds,1.18],lEl:[.12*ds,1.15],lHa:[.05*ds,1.2],lKn:[.12*ds,.5],lFt:[.14*ds,.03],rKn:[-.12*ds,.5],rFt:[-.14*ds,.03]},
        B={pel:[-.05*ds,.86],nek:[-.08*ds,1.4],rEl:[-.4*ds,1.35],rHa:[-.58*ds,1.62],lEl:[.25*ds,1.28],lHa:[.42*ds,1.32],lKn:[.3*ds,.5],lFt:[.42*ds,.03],rKn:[-.14*ds,.47],rFt:[-.2*ds,.03]},
        C={pel:[.12*ds,.8],nek:[.24*ds,1.3],rEl:[.28*ds,1.12],rHa:[.5*ds,.85],lEl:[0,1.12],lHa:[-.12*ds,1.0],lKn:[.34*ds,.46],lFt:[.42*ds,.03],rKn:[-.12*ds,.62],rFt:[-.32*ds,.32]};
      const [P,Q,e]=k<.5?[A,B,ease(k/.5)]:[B,C,ease((k-.5)/.5)];o={};for(const j in P)o[j]=[lerp(P[j][0],Q[j][0],e),lerp(P[j][1],Q[j][1],e)];break;}
    case 'slide':o={pel:[0,.3,,0],nek:[-.38*ds,.62,,-.04],lKn:[.45*ds,.22,,.06],lFt:[.88*ds,.1,,.1],rKn:[.22*ds,.36,,-.12],rFt:[.06*ds,.08,,-.18],lEl:[-.3*ds,.85,,.08],lHa:[-.22*ds,1.08,,.12],rEl:[-.48*ds,.45,,-.1],rHa:[-.6*ds,.3,,-.12]};break;
    case 'lead':{const sw=Math.sin(ph)*.05;o={pel:[sw,.76],nek:[sw*1.2,1.26],rKn:[-.26,.4],rFt:[-.42,.02],lKn:[.26,.4],lFt:[.42,.02],rEl:[-.36+sw,.86],rHa:[-.22+sw,.6],lEl:[.36+sw,.86],lHa:[.22+sw,.6]};break;}
    case 'pump':{const b=Math.abs(Math.sin(G.clock*7))*.08;o={pel:[0,.88],nek:[0,1.42],rKn:[-.14,.48],rFt:[-.2,.02],lKn:[.14,.48],lFt:[.2,.02],rEl:[-.32,1.5+b*.5],rHa:[-.24,1.86+b],lEl:[.26,1.05],lHa:[.22,.92,.1]};break;}
    case 'dejected':o={pel:[0,.74,-.05],nek:[0,1.14,.32],rKn:[-.16,.44,.1],rFt:[-.22,.02],lKn:[.16,.44,.1],lFt:[.22,.02],rHa:[-.15,.5,.2],lHa:[.15,.5,.2],rEl:[0,0],lEl:[0,0]};break;
    case 'ready':o={pel:[0,.7,-.08],nek:[0,1.16,.3],rKn:[-.24,.42,.12],rFt:[-.32,.02],lKn:[.24,.42,.12],lFt:[.32,.02,.05],rHa:[-.13,.5,.42],lHa:[.13,.54,.45],rEl:[0,0],lEl:[0,0]};break;
    default:o={pel:[0,.86],nek:[0,1.4],rKn:[-.14,.46],rFt:[-.2,.02],lKn:[.14,.46],lFt:[.2,.02],rEl:[-.24,1.05],rHa:[-.2,.85],lEl:[.24,1.05],lHa:[.24,.88]};
  }
  if(a.mirror){const o2={};for(const k in o){const mm=/^([rl])(.*)$/.exec(k),nk=mm?(mm[1]==='r'?'l':'r')+mm[2]:k;o2[nk]=[-o[k][0],...o[k].slice(1)];}o=o2;}/* 左打：痛的那一側左右對調 */
  const J={};for(const k in o){J[k]=[x+o[k][0]*sx,o[k][1],z];if(o[k][2]!=null)J[k][3]=o[k][2];if(o[k][3]!=null)J[k][4]=o[k][3];}return J;
}
function fielder0(a){return !!a.fielder;}
function mirrorLR(J,x0){const o={};for(const k in J){const m=/^([rl])([A-Z].*)$/.exec(k);o[k]=m?(m[1]==='r'?'l':'r')+m[2]:k;}const src={};for(const k in J)src[k]=J[k].slice();for(const k in J){const q=src[o[k]];J[k]=q.slice();J[k][0]=2*x0-q[0];}}
/* 坐輪椅：腿改成坐姿（大腿往前平伸、腳擱在腳踏板），上身跟著骨盆降到坐墊高度 */
function seatJ(J,h){if(!J.pel)return J;const dy=.58-J.pel[1];for(const k of['nek','rEl','lEl','rHa','lHa'])if(J[k]&&J[k][1]!==0)J[k][1]=Math.max(.15,J[k][1]+dy);J.pel[1]=.58;
  for(const s of['r','l']){const sx=J.pel[0]+(s==='r'?-.1:.1);J[s+'Kn']=[sx,.58,J.pel[2]];J[s+'Kn'][3]=.38*h;J[s+'Ft']=[sx,.02,J.pel[2]];J[s+'Ft'][3]=.44*h;}return J;}
function chairOf(pl){const CO=pl&&CUSTOM_OUTFITS[pl.n];return !!(CO&&CO.wheelchair);}
function drawActor(g,x,z,t,pl,a){
  if(a.fielder&&a.act==='idle'&&!a.cat&&!a.relax)a={...a,act:'ready'};
  if(chairOf(pl)){if(['slide','dive'].includes(a.act))a={...a,act:'run',drift:true};if(a.jump||a.hop)a={...a,jump:false,hop:0};}
  if(a.act==='run'&&!a.flip){const RJ=run3D(x,z,a,pl);if(RJ){const b=build(pl),fielder=!!a.fielder,lefty=!!(fielder&&pl&&pl.hand==='L');
    /* 反重力 45° 前傾：以雙腳鞋底為支點往臉的方向倒，腳不離地 */if(a.lean>0){const J=RJ.J,F=RJ.F,c=Math.cos(a.lean),sn=Math.sin(a.lean),pv=[(J.rFt[0]+J.lFt[0])/2,0,(J.rFt[2]+J.lFt[2])/2];
      for(const j in J){if(/Ft$/.test(j))continue;const r=vsub(J[j],pv),s0=r[0]*F[0]+r[2]*F[2],pp=[r[0]-F[0]*s0,0,r[2]-F[2]*s0],s1=s0*c+r[1]*sn,y1=-s0*sn+r[1]*c;J[j]=[pv[0]+pp[0]+F[0]*s1,y1,pv[2]+pp[2]+F[2]*s1];}}
    if(a.blend){const B=a.blend;B._J={};for(const j in RJ.J)B._J[j]=[RJ.J[j][0]-x,RJ.J[j][1],0,RJ.J[j][2]-z];B._back=false;B._cam=G.cam;}
    if(a.alpha!=null)g.globalAlpha=a.alpha;
    drawPerson(g,RJ.J,j=>proj(j[0],j[1],j[2]),kit(t,!fielder||a.cat,pl),proj(x,0,z).s,{...(a.gear||{}),key:pl,run:true,lookAt:a.lookAt,exact:Object.keys(RJ.J),F3:RJ.F,hipTw:RJ.hipTw,chestTw:RJ.chestTw,ik:false,armL:b.h,bw:b.w,hs:lerp(1,b.h,.5),glove:fielder,gloves:!fielder,longSleeve:true,gloveR:lefty,cgear:!!(a.cat||(fielder&&pl&&pl.pos==='C')),num:numOf(pl),name:pl&&pl.n});
    g.globalAlpha=1;return;}}
  /* 滑壘、撲壘、撲接、傳球：沿真實 3D 方向（跑動方向／球的落點／傳球目標）做動作，不再只能螢幕左右 */
  if(['slide','dive','throw'].includes(a.act)&&!a.flip){const T=act3Dir(x,z,a,pl);const lefty=!!(fielder0(a)&&pl&&pl.hand==='L');if(T&&!(lefty&&a.act==='throw')){
    if(['slide','dive'].includes(a.act))markDirt(pl);
    const b=build(pl),fielder=!!a.fielder,J=scaleJ(actorJ(0,0,{...a,d:1,back:false}),b.h);if(chairOf(pl))seatJ(J,b.h);if(a.hop)for(const j in J)J[j][1]+=a.hop;if(a.jump){const jy=.32*Math.sin(Math.PI*clamp(a.k||0,0,1));for(const j in J)J[j][1]+=jy;}
    const turn=a.act==='slide'?.45:a.act==='throw'?.5+.4*Math.abs(a.k-.5):1;
    if(a.alpha!=null)g.globalAlpha=a.alpha;
    const po={...(a.gear||{}),key:pl,rot3:{T,x,z},ik:!['throw','dive'].includes(a.act),armL:b.h,m:1,turn,bw:b.w,hs:lerp(1,b.h,.5),glove:fielder,gloves:!fielder,longSleeve:true,gloveR:lefty,cgear:!!(a.cat||(fielder&&pl&&pl.pos==='C')),num:numOf(pl),name:pl&&pl.n,fx:1};drawPerson(g,J,null,kit(t,!fielder||a.cat,pl),proj(x,0,z).s,po);
    /* 把這一幀的世界座標關節存起來，切回 ready／idle 時平滑過渡（約 0.12 秒），不閃跳 */if(a.blend){const B=a.blend,R=po._R;if(R){const W={pel:R.pel,nek:R.neck,rKn:R.kR,lKn:R.kL,rFt:vadd(R.aR,[0,-.07,0]),lFt:vadd(R.aL,[0,-.07,0]),rEl:R.eR,lEl:R.eL,rHa:R.wR,lHa:R.wL};B._J={};for(const j in W)if(W[j])B._J[j]=[W[j][0]-x,W[j][1],0,W[j][2]-z];}else B._J=null;B._back=!!a.back;B._cam=G.cam;}
    g.globalAlpha=1;return;}}
  /* 左投守備／牽制：整個動作左右鏡像，手套戴右手、用左手傳球 */const lefty=!!(fielder0(a)&&pl&&pl.hand==='L'&&!a.back);
  const b=build(pl),J=scaleJ(actorJ(x,z,lefty&&a.d?{...a,d:-a.d,_pl:pl}:{...a,_pl:pl}),b.h),s=proj(x,0,z).s,fielder=!!a.fielder;if(lefty)mirrorLR(J,x);if(chairOf(pl)&&!a.flip)seatJ(J,b.h);if(a.hop)for(const j in J)J[j][1]+=a.hop;if(a.jump){const jy=.32*Math.sin(Math.PI*clamp(a.k||0,0,1));for(const j in J)J[j][1]+=jy;}/* 跳傳 */
  if(a.flip){/* 翻滾：所有關節繞骨盆、在「前進方向＋垂直」的平面裡旋轉（後空翻＝往 +z、前滾翻＝往一壘），再整體抬高／壓低 */const [ux,uz]=a.flip.dir||[0,1],cx=J.pel[0],cy=J.pel[1],cz=J.pel[2],c=Math.cos(a.flip.th),sn=Math.sin(a.flip.th);
    for(const j in J){const rx=J[j][0]-cx,rz=J[j][2]-cz,s0=rx*ux+rz*uz,pp=-rx*uz+rz*ux,dy=J[j][1]-cy,s1=s0*c+dy*sn,dy1=-s0*sn+dy*c;J[j][0]=cx+s1*ux-pp*uz;J[j][2]=cz+s1*uz+pp*ux;J[j][1]=cy+dy1+a.flip.h;}}
  if(a.blend){const B=a.blend,k=1-Math.exp(-(G._rdt||0)*16);if(B._back!==!!a.back){B._J=null;B._back=!!a.back;}if(B._J&&B._cam===G.cam){for(const j in J){const p=B._J[j];if(p){J[j][0]=x+lerp(p[0],J[j][0]-x,k);J[j][1]=lerp(p[1],J[j][1],k);J[j][3]=lerp(p[2],J[j][3]??DEF_FW[j]??0,k);J[j][2]=z+lerp(p[3]||0,J[j][2]-z,k);/* 連 Z 偏移一起混，跑步切到其他動作不會閃 */}}}B._J={};for(const j in J)B._J[j]=[J[j][0]-x,J[j][1],J[j][3]??DEF_FW[j]??0,J[j][2]-z];B._cam=G.cam;}
  const turn=a.act==='run'&&a.d&&!a.back?.4:a.act==='slide'?.45:a.act==='throw'?.5+.4*Math.abs(a.k-.5):1;
  if(a.alpha!=null)g.globalAlpha=a.alpha;
  drawPerson(g,J,j=>proj(j[0],j[1],j[2]),kit(t,!fielder||a.cat,pl),s,{key:pl,ik:!['throw','reach','jump','hi5','dive','pump','pointsky','clap','basket','hbpArm','hbpBody','hbpLeg','tuck'].includes(a.act)&&!a.flip,armL:b.h,m:a.back?-1:1,turn,bw:b.w,hs:lerp(1,b.h,.5),glove:fielder,gloves:!fielder,longSleeve:true,gloveR:lefty,back:!!a.back,cgear:!!(a.cat||(fielder&&pl&&pl.pos==='C')),num:numOf(pl),name:pl&&pl.n,fx:a.d?Math.sign(a.d):(['throw','dive','slide'].includes(a.act)?1:undefined)});
  g.globalAlpha=1;
}
/* ================= 真 3D 跑步：依實際位移累積距離驅動步頻，連續 360° 朝向，過彎內傾 ================= */
const RUNST=new WeakMap();
/* 動作的 3D 方向：傳球＝朝目標；撲接＝朝落點；滑壘／撲壘＝沿剛才跑動的方向 */
function act3Dir(x,z,a,pl){const nz=(dx,dz)=>{const l=Math.hypot(dx,dz);return l>.3?[dx/l,0,dz/l]:null;};
  if(a.tgt)return nz(a.tgt.x-x,a.tgt.z-z);const S=RUNST.get(a.blend||pl);if(S&&S.F&&G.clock-S.lc<1.5)return S.F;return null;}
/* 滑壘／撲接後的紅土髒污：每次 +1（最多 4），換場歸零 */
function markDirt(pl){if(!pl||!G)return;const st=G.inning+'-'+G.half,ev=st+'/'+G.outs+'/'+(G.abPitches?G.abPitches.length:0)+'/'+G.score.join();if(pl._dirtS!==st){pl._dirt=0;pl._dirtS=st;}if(pl._dirtE!==ev){pl._dirtE=ev;pl._dirt=Math.min(4,(pl._dirt||0)+1);}}
function dirtOf(pl){return pl&&G&&pl._dirtS===G.inning+'-'+G.half?(pl._dirt||0):0;}
/* 打者裝備：C-flap、前腳護腿、前手護肘，起跑後照樣穿著 */
function batGear(b,mir){const s=mir>0?'L':'R';return {cflap:b.pow>=88,flapR:mir<0,guard:s,elbowGuard:s};}
function run3D(x,z,a,pl){
  const key=a.blend||pl;if(!key||!G)return null;const dt=G._rdt||0;let S=RUNST.get(key);
  if(!S||Math.hypot(x-S.px,z-S.pz)>4||G.clock-S.lc>.6||G.clock<S.lc-.01){S={px:x,pz:z,dist:(hashStr((pl&&pl.n)||'r')%100)/100*1.2,v:a.fist?4:5.5,F:null,k:0,beta:0,stp:[null,null],steps:0,lc:G.clock};RUNST.set(key,S);}
  if(dt>0){const dx=x-S.px,dz=z-S.pz,ds=Math.hypot(dx,dz),rate=G._simRate||1;S.dist+=ds;S.v=lerp(S.v,ds/dt/rate,1-Math.exp(-dt*5));
    if(ds>1e-4){const nf=[dx/ds,0,dz/ds];if(S.F){const cr=S.F[2]*nf[0]-S.F[0]*nf[2],kap=Math.asin(clamp(cr,-1,1))/ds;S.k=lerp(S.k,clamp(kap,-.5,.5),1-Math.exp(-dt*6));S.F=vnorm(vlerp(S.F,nf,1-Math.exp(-dt*14)));}else S.F=nf;}
    else S.k=lerp(S.k,0,1-Math.exp(-dt*4));}
  S.px=x;S.pz=z;S.lc=G.clock;
  if(!S.F)S.F=a.back?[0,0,1]:a.d?[Math.sign(a.d),0,0]:[0,0,1];
  const b=build(pl),h=b.h||1,bw=b.w||1,mw=!!a.moonwalk,inten=mw?.22:clamp((S.v-1.2)/5.8,.2,1);
  /* 史蒂芬·霍金：坐在輪椅上被推著走——上身穩坐、手放扶手、雙腳擱在腳踏板，沒有彈跳、擺臂、踩土；滑壘改成甩尾漂移 */
  const CO=pl&&CUSTOM_OUTFITS[pl.n];if(CO&&CO.wheelchair){CO._mv=S.v;CO._mvT=G.clock;let F=S.F;if(a.drift){const d=.5,c=Math.cos(d),sn=Math.sin(d);F=vnorm([F[0]*c-F[2]*sn,0,F[0]*sn+F[2]*c]);}
    const Rv=[F[2],0,-F[0]],P=(f,y,r)=>[x+F[0]*f+Rv[0]*r,y,z+F[2]*f+Rv[2]*r],J={},pY=.58;J.pel=P(0,pY,0);J.nek=P(.05*h,pY+.5*h,0);
    for(const sd of[1,-1]){const k=sd>0?'r':'l';J[k+'Kn']=P(.38*h,pY+.0,sd*.1*h);J[k+'Ft']=P(.44*h,.02,sd*.1*h);J[k+'Ha']=P(.1*h,pY+.12,sd*.24*h);J[k+'El']=P(-.12*h,pY+.18,sd*.27*h);}
    if(a.drift&&dt>0)dust(x,z,1);
    return {J,F,hipTw:0,chestTw:0};}
  /* 麥可·傑克森月球漫步：臉朝反方向、步態相位反轉、腳幾乎不抬（貼地往後滑）；still＝抵達壘包雙腳併攏 */
  const S_F=S.F;if(mw)S.F=vmul(S_F,-1);
  S.beta=lerp(S.beta,clamp(Math.atan(S.v*S.v*S.k/9.8),-.24,.24),1-Math.exp(-dt*8));
  const F=S.F,Rv=[F[2],0,-F[0]],tb=mw?0:Math.tan(S.beta),sL=mw?.9:lerp(1.15,1.35,inten),ph=(mw?-1:1)*S.dist/sL*Math.PI;if(mw)S.F=S_F;
  const P=(f,y,r)=>[x+F[0]*f+Rv[0]*(r+y*tb),y,z+F[2]*f+Rv[2]*(r+y*tb)];/* 過彎：整個人朝圓心內傾 */
  const th=(mw?1:7+14*inten)*D2R,pelY=(mw?.9:.88-.04*inten-Math.cos((ph-.52)*2)*.055*inten)*h,J={};/* 彈跳最高點延後到騰空期，蹬地時腿不會拉超過腿長 */
  J.pel=P(.02*inten,pelY,0);J.nek=P(.02*inten+Math.sin(th)*.52*h,pelY+Math.cos(th)*.52*h,0);
  const isHawk=pl&&pl.n==='史蒂芬·霍金';
  for(const sd of[1,-1]){const k=sd>0?'r':'l',phl=ph+(sd>0?0:Math.PI),sn=isHawk||a.still?0:Math.sin(phl),cs=isHawk||a.still?0:Math.cos(phl),A=(mw?.14:.2+.28*inten)*h,lift=Math.max(0,cs)*(mw?.25:1);
    /* 擺動期：腳踝往前上方帶、後腳跟往臀後勾；觸地時平滑落地，沒有階梯跳變 */
    const fF=isHawk?.22*h:(A*sn+.02*h),fY=isHawk?.14:(.02+lift*(.08+.3*inten)*h*(.5+.5*clamp(.25-sn,0,1))),fR=sd*.1*h*bw;
    J[k+'Ft']=P(fF,fY,fR);
    const hip=P(.02*inten,pelY-.05*h,sd*.1*h*bw),ft=J[k+'Ft'];J[k+'Kn']=[(hip[0]+ft[0])/2+F[0]*(.22+.12*lift*inten)*h,(hip[1]+ft[1]+.07)/2+.06*h,(hip[2]+ft[2])/2+F[2]*(.22+.12*lift*inten)*h];
    /* 擺臂：彎肘約 90°，與對側腳同步 */
    const amp=mw?.12:.45+.45*inten,al=-sn*amp*(sn>0?1.15:1),ga=lerp(70,105,clamp((al/amp+1)/2,0,1))*D2R/* 前擺收緊約 75°、後擺打開到約 110° */,sh=P(.02*inten+Math.sin(th)*.47*h,pelY+Math.cos(th)*.47*h,sd*.2*h*bw),d1=[F[0]*Math.sin(al),-Math.cos(al),F[2]*Math.sin(al)],d2=[F[0]*Math.sin(al+ga),-Math.cos(al+ga),F[2]*Math.sin(al+ga)];
    let el=vadd(sh,vmul(d1,.29*h)),hd=vadd(vadd(el,vmul(d2,.26*h)),vmul(Rv,-sd*.05*h));
    if(a.fist&&sd>0){el=vadd(sh,[0,.3*h,0]);hd=vadd(sh,[0,.6*h,0]);}
    /* 月球漫步抵達：右手扶帽簷，左手自然垂下 */if(a.still&&sd>0){el=vadd(vadd(sh,vmul(F,.12*h)),vadd(vmul(Rv,.14*h),[0,.08*h,0]));hd=vadd(vadd(J.nek,vmul(F,.1*h)),[0,.24*h,0]);}else if(a.still){el=vadd(sh,[0,-.28*h,0]);hd=vadd(sh,[0,-.54*h,0]);}
    J[k+'El']=el;J[k+'Ha']=hd;
    /* 腳踩地瞬間：紅土區全力奔跑時噴一小撮土（起跑第一步多一點） */
    const n=Math.floor((phl-Math.PI/2)/(Math.PI*2)),i=sd>0?0:1;if(S.stp[i]!=null&&n!==S.stp[i]&&dt>0){S.steps++;if(!mw&&inten>.6&&onDirt(ft[0],ft[2]))stepDust(ft[0],ft[2],F,S.steps<=2?7:3);}S.stp[i]=n;}
  const tw=.17*Math.sin(ph)*inten;
  return {J,F,hipTw:tw,chestTw:-.6*tw};
}
/* 紅土區：本壘區、內野紅土（含投手丘）、壘線外 1.6 m、外野警戒區；草皮不噴土 */
function onDirt(x,z){if(Math.hypot(x,z)<4.2)return true;if(Math.hypot(x,z-18.44)<2.8)return true;
  const inGrass=Math.abs(x)/17.2+Math.abs(z-19.7)/15.5<=1;if(!inGrass&&Math.hypot(x,z-18.44)<29&&z>-1&&Math.abs(x)<=z+3.3)return true;
  const ang=Math.atan2(x,z)/D2R,r=Math.hypot(x,z);if(Math.abs(ang)<=45&&r>wallDist(ang)-4.5)return true;return false;}
function stepDust(x,z,F,n){if(!G.fx||G.fx.length>260)return;for(let i=0;i<n;i++)G.fx.push({w:true,wx:x+rnd(-.08,.08),wy:.03,wz:z+rnd(-.08,.08),fy:0,vx:rnd(-.4,.4)-F[0]*rnd(.4,1),vy:rnd(.4,1),vz:rnd(-.4,.4)-F[2]*rnd(.4,1),t:0,life:rnd(.3,.5),c:'rgba(206,150,92,.5)',rm:rnd(.01,.024)});}
/* 揚塵：世界座標粒子，有重力、會依距離縮放（投手丘上 y0＝丘高） */
function dust(x,z,d,y0=0){G._dacc=(G._dacc||0)+(G._rdt||0)*140;if(G.fx.length>260){G._dacc=0;return;}for(;G._dacc>=1;G._dacc--)G.fx.push({w:true,wx:x+rnd(-.12,.12),wy:y0+.03,wz:z+rnd(-.12,.12),fy:y0,vx:rnd(-.7,.7)-d*.6,vy:rnd(.5,1.3),vz:rnd(-.6,.6),t:0,life:rnd(.35,.6),c:'rgba(206,150,92,.45)',rm:rnd(.01,.026)});}
/* 盜壘、回傳時捕手站起傳球；牽制時投手轉身甩臂；野手按情境接球、傳球 */
function fielderAct(f,h,t){
  const rdt=G._rdt||0;if(rdt>0){const vz=(f.z-(f._pz??f.z))/rdt,vx=(f.x-(f._px??f.x))/rdt,k=1-Math.exp(-rdt*12);f._vz=lerp(f._vz||0,vz,k);f._vx=lerp(f._vx||0,vx,k);}f._pz=f.z;f._px=f.x;
  const sdir=tx=>Math.sign(proj(tx.x,0,tx.z).x-proj(f.x,0,f.z).x)||1;
  if(f.k==='C'&&G.catcherFly&&G.clock-G.catcherFly.t0<1.6){const a=G.clock-G.catcherFly.t0;return {act:'tuck',cat:true,flip:{th:-a*7,h:1.5*Math.sin(Math.PI*clamp(a/1.4,0,1)),dir:[0,-1]}};}
  if(G.stealAnim&&f.k==='C'){const st=G.stealAnim.t,b=BASES[G.stealAnim.to+1];if(st<.5)return {act:'throw',k:clamp((st-.05)/.45,0,1),d:sdir({x:b[0],z:b[1]}),back:true,cat:true,tgt:{x:b[0],z:b[1]}};return {act:'crouch',cat:true,back:true};}
  if(G.stealAnim&&f.k===(G.stealAnim.to===1?'SS':'3B')){const st=G.stealAnim.t;if(st>.8&&st<1.12)return {act:'reach'};if(st>=1.12&&st<1.5)return {act:'scoop'};}
  if(G.pickAnim&&G.pickAnim.kind!=='balk'&&f.k===(G.pickAnim.base===0?'1B':G.pickAnim.base===1?'SS':'3B')){const pt=G.pickAnim.t;if(pt>.5&&pt<.75)return {act:'reach'};if(pt>=.75&&pt<1.1&&G.pickAnim.kind!=='err')return {act:'scoop'};}
  if(G.d3k){const t=G.d3k.t;if(f.k==='C'){if(t>.25&&t<.42)return {act:'scoop'};if(t>=.42&&t<.62)return {act:'throw',k:(t-.42)/.2+.3,d:1,tgt:FIRST};}if(f.k==='1B'&&t>.6&&t<.95)return {act:'reach'};}
  if(G.pickAnim&&G.pickAnim.kind!=='balk'&&f.k==='P'){const pt=G.pickAnim.t,b=BASES[G.pickAnim.base+1];if(pt<.35)return {act:'throw',k:.4+pt/.35*.6,d:sdir({x:b[0],z:b[1]}),tgt:{x:b[0],z:b[1]}};}
  if(h&&!h.foul&&G.state!=='decide'&&h.simEnd){
    const me=G.fielders[h.fi]===f,caught=['FO','LO','PO','SF'].includes(h.type);
    /* 傳球動作對齊實際出手時間；接球方提早伸手套 */
    if(f.k==='P'&&!me&&h.type==='PO'&&h.byIF&&t<h.T)return {act:'pointsky'};/* 內野高飛：投手指著球喊野手接 */
    for(const s of thrSegs(h)){if(segThrower(h,s)===f&&t>s.ts-.35&&t<s.ts+.2){const jmp=!!(s.first&&h.ground&&f.k==='SS'&&h.L&&h.L.x<f.x0-2.5);/* 游擊深遠處接到：跳起來傳一壘 */return {act:'throw',k:(t-(s.ts-.35))/.55,d:sdir(s.b),jump:jmp,tgt:s.b};}
      if(segThrower(h,s)===f&&t>=s.ts+.2&&t<s.ts+.5)return {act:'throw',k:1,d:sdir(s.b),tgt:s.b};
      if(t>s.t1-.3&&t<s.t1+.12&&segReceiver(h,s)===f)return {act:'reach'};}
    if(me){
      if(!f.run&&!(h.throw&&!h.throw.self&&t<h.throw.t0+.3)){const T0=h.T;
        if(h._ca==='dive'&&caught&&t>T0+.55&&t<T0+1.9)return {act:'pump'};
        if(h.type==='DP'&&h.throw&&t>h.throw.t0+.6&&t<h.throw.t0+1.9)return {act:'pump'};
        if(h.type==='E'&&t>T0+.45&&t<(h.e2?T0+2.2:errPlan(h).tPick-.75))return {act:'dejected'};
        if(h.type==='E'&&!h.e2&&Math.abs(t-errPlan(h).tPick+.05)<.2)return {act:'scoop'};}
      if(h._ca==null&&h.L){const dd=Math.hypot(h.L.x-f.x0,h.L.z-f.z0),req=dd/Math.max(.4,h.T);h._ca=(caught||h.ground)&&req>6.6?'dive':caught&&h.type==='LO'&&Math.random()<.35?'jump':'';h._cd=sdir(h.L);}
      if(h._bk==null){const pl=plOf(fld(),f.k);h._bk=h.type==='FO'&&!INF.has(f.k)&&!h._ca&&((pl&&pl.n==='新庄剛志')||Math.random()<.12);}/* 外野高飛偶爾用腰際的「籃子接球」 */
      if(caught&&Math.abs(t-h.T)<.35)return h._ca?{act:h._ca,d:h._cd,tgt:h._ca==='dive'?h.L:null}:{act:h._bk?'basket':'reach'};
      if(h.ground&&t>h.T-.22&&t<h.T+.25)return h._ca==='dive'?{act:'dive',d:h._cd,tgt:h.L}:{act:'scoop'};
      if(h.P2&&h.tF&&Math.abs(t-h.tF)<.22)return {act:'scoop'};
      if(h.bobble&&t>h.bobble.t+.2&&t<h.bobble.t+h.bobble.dur){const u=(t-h.bobble.t)/h.bobble.dur;return u>.65?{act:'scoop'}:{act:'dejected'};}
    }
    /* 傳完球、或這球已經處理完：站起來看著球，不再一直半蹲 */
    {const S=thrSegs(h);const threw=S.some(s=>segThrower(h,s)===f&&t>=s.ts+.5);if(!f.run&&f.k!=='C'&&(threw||G.state==='result'))return {act:'idle',relax:true};}
  }
  if(f.run){const back=(f._vz||0)>1.2&&Math.abs(f._vz)>Math.abs(f._vx||0)*.6,dx=proj(f.x+(f._vx||0)*.15,0,f.z).x-proj(f.x,0,f.z).x;
    /* 追飛球：邊跑邊抬頭盯著球 */let lk=null;if(h&&!h.foul&&!h.ground&&h.simEnd&&G.fielders[h.fi]===f&&t<h.T+.1){const bp=hitBallPos(h);if(bp&&!bp.hidden)lk=[bp.x,bp.y,bp.z];}
    return {act:'run',back,d:Math.abs(dx)>.5?Math.sign(dx):0,ph:G.clock*11+f.x,lookAt:lk};}
  return {act:f.k==='C'?'crouch':'idle',cat:f.k==='C',back:f.k==='C'};/* 捕手面向投手 */
}

/* ================= 打者：待機晃棒、短打平滑收棒、後腳蹬地轉髖、出棒起跑、全壘打甩棒 ================= */
function batterJoints(side){
  const sw=G.swing,mir=side==='R'?1:-1,pc=sw?sw.pci:G.pci,px=pc.x*mir,py=pc.y,swt=SWT[G.diff];
  const bunting=(G.bunt&&humanBatting()&&!(sw&&!sw.bunt))||!!(sw&&sw.bunt);
  /* 側身站姿：雙手收在後肩前、球棒接近立直；雙腳前後距離收斂 */
  const BH=[-1.15,1.22],BA=102;
  let pelx=-1.02,hands=BH.slice(),ang=BA,fKn=[-.83,.42],fFt=[-.94,.02],fz=.5,kz=.36,turn=.6,e=0,nekY=1.36,look=.03,ikUp=[],lean=.14;
  const loading=G.state==='windup'&&G.wclock>.6;
  if(!sw&&!loading&&!G.hit){const c=G.clock;ang+=Math.sin(c*2.3)*5;hands=[hands[0]+Math.sin(c*2.3)*.01,hands[1]+Math.sin(c*1.7)*.012];nekY+=Math.sin(c*1.6)*.008;}
  if(loading&&!sw){const l=clamp((G.wclock-.6)/.5,0,1);hands=[BH[0]-.05*l,BH[1]+.02*l];ang=BA+8*l;fKn=[-.83,.42+.08*l];fFt=[-.94,.02+.08*l];fz=.5-.07*l;kz=.36-.04*l;}
  let post=null;
  if(sw&&!sw.bunt){const tt=sw.clock,thc=-4+(py-.8)*25,rc=thc*Math.PI/180,Hc=[px-.66*Math.cos(rc),py-.66*Math.sin(rc)+.05];
    if(sw.check){const k=tt<.06?tt/.06:Math.max(0,1-(tt-.06)/.15);hands=[lerp(BH[0],-.82,k),lerp(BH[1],1.24,k)];ang=lerp(BA,55,k);e=k*.3;}
    else if(tt<swt){e=Math.pow(tt/swt,1.6);hands=[lerp(BH[0],Hc[0],e),lerp(BH[1],Hc[1],e)];ang=lerp(BA+8,thc,e);pelx+=.07*e;turn=lerp(.6,.95,e);ikUp=[];}
    else{const k=ease(clamp((tt-swt)/.22,0,1));e=1;hands=[lerp(Hc[0],-.72,k),lerp(Hc[1],1.42,k)];ang=lerp(thc,-205,k);pelx+=.07;turn=lerp(.95,.7,k);look=.03+.05*k;ikUp=['l','r'];}
    /* 前腳跨步平滑落地 */
    const st=sw.check?0:clamp(tt/swt*2.5,0,1);fFt=[lerp(-.94,-.9,st),lerp(.1,.02,st)];fz=lerp(.43,.58,st);fKn=[lerp(-.89,-.86,st),lerp(.5,.45,st)];kz=lerp(.32,.45,st);
    if(G.hit&&!G.hit.foul&&!sw.check){const tc=tt-swt;if(G.hit.type==='HR'){const bs=batStyle(curBatter()).sig,adm=(G.hit.D||0)>=125||bs==='batflip',t0=adm?.8:.3;if(adm||bs==='ortiz'||bs==='griffey'){if(tc>t0)post={flip:tc-t0,hands:hands.slice(),ang};}else if(tc>.25)post={run:clamp((tc-.25)/.2,0,1)};}else if(tc>.1)post={run:clamp((tc-.1)/.2,0,1)};}}
  if(sw&&sw.bunt&&G.hit&&!G.hit.foul&&sw.clock>.18)post={run:clamp((sw.clock-.18)/.2,0,1)};
  const sk=ease(G.stepK||0);
  let liftF=0,liftR=0;
  if(sk>0){const an=((ang%360)+540)%360-180;pelx=lerp(pelx,-1.4,sk);hands=[lerp(hands[0],-1.22,sk),lerp(hands[1],1.08,sk)];ang=lerp(an,-70,sk);turn=lerp(turn,.95,sk);fKn=[lerp(fKn[0],-1.3,sk),lerp(fKn[1],.48,sk)];fFt=[lerp(fFt[0],-1.32,sk),lerp(fFt[1],.02,sk)];e*=1-sk;
    if(sk<1){liftF=Math.sin(Math.PI*clamp(sk*2,0,1))*.09;liftR=Math.sin(Math.PI*clamp(sk*2-1,0,1))*.09;}ikUp=[];}
  const EB=G.emoB;if(EB&&EB.kind==='k'&&G.state==='result'){const k=ease(clamp((EB.age-.35)/.4,0,1)),an=((ang%360)+540)%360-180;hands=[lerp(hands[0],-.92,k),lerp(hands[1],.96,k)];ang=lerp(an,-100,k);turn=lerp(turn,.85,k);nekY-=.08*k;e*=1-k;ikUp=[];}
  const bk=G.buntK||0;if(bk>0){hands=[lerp(hands[0],px-.42,bk),lerp(hands[1],py+.08,bk)];ang=lerp(ang,4,bk);pelx=lerp(pelx,-.9,bk);fKn=[-.9,lerp(fKn[1],.55,bk)];turn=lerp(turn,.9,bk);if(bk>.5)ikUp=[];}
  if(post&&post.flip!=null){const k=clamp(post.flip/.15,0,1);hands=[lerp(hands[0],pelx+.12,k),lerp(hands[1],1.0,k)];ikUp=[];}
  const a=ang*Math.PI/180,dir=[Math.cos(a),Math.sin(a)],tip=[hands[0]+.86*dir[0],hands[1]+.86*dir[1]],nek=[pelx+lean*(1-sk)+.05*e,nekY+.04*e];
  const top=[hands[0]+dir[0]*.085,hands[1]+dir[1]*.085],rx=-1.03+(pelx+.98)*.25*sk;
  const J={pel:[pelx,.8+.05*e+.05*sk,.15],nek:[nek[0],nek[1],.12],rKn:[-.92+.12*e-.3*sk,.42-.0*e+liftR,-.1+.2*e],rFt:[rx+.06*e-.32*sk,.02+.08*e+liftR,-.2+.05*e],lKn:[fKn[0],fKn[1]+liftF,kz],lFt:[fFt[0],fFt[1]+liftF,fz],
    lHa:[hands[0],hands[1],.07],rHa:[top[0],top[1],.05],lEl:[0,0,0],rEl:[0,0,0]};
  const stance=!sw&&sk<.05&&!(G.buntK>.05)&&!(EB&&EB.kind==='k'&&G.state==='result');
  if(stance){J.rEl=[hands[0]-.24,hands[1]-.2,-.04];J.lEl=[hands[0]+.16,hands[1]-.26,.14];}
  for(const k in J)J[k][0]*=mir;
  return {J,hands:[hands[0]*mir,hands[1]],tip:[tip[0]*mir,tip[1]],mir,turn,look:look*mir,post,e,ikUp,stance,profile:turn<.7&&!bunting,swinging:!!(sw&&!sw.check&&!sw.bunt&&sw.clock<swt+.2)};
}
function batPoly(g,h,t,s,alpha=1,style='black'){
  const dx=t.x-h.x,dy=t.y-h.y,L=Math.hypot(dx,dy)||1,nx=-dy/L,ny=dx/L,w0=.016*s,w1=.034*s;g.globalAlpha=alpha;
  const gr=g.createLinearGradient(h.x,h.y,t.x,t.y);if(style==='wood'){gr.addColorStop(0,'#d9ad74');gr.addColorStop(1,'#b5824b');}else if(style==='two'){gr.addColorStop(0,'#d9ad74');gr.addColorStop(.5,'#c99a62');gr.addColorStop(.53,'#2a2f3b');gr.addColorStop(1,'#2a2f3b');}else{gr.addColorStop(0,'#3a404d');gr.addColorStop(1,'#22262f');}
  g.fillStyle=gr;g.beginPath();g.moveTo(h.x+nx*w0,h.y+ny*w0);g.lineTo(t.x+nx*w1,t.y+ny*w1);g.lineTo(t.x-nx*w1,t.y-ny*w1);g.lineTo(h.x-nx*w0,h.y-ny*w0);g.closePath();g.fill();
  g.strokeStyle='rgba(255,255,255,.28)';g.lineWidth=Math.max(1,w1*.3);g.beginPath();g.moveTo(h.x+dx*.35+nx*w1*.35,h.y+dy*.35+ny*w1*.35);g.lineTo(t.x+nx*w1*.4,t.y+ny*w1*.4);g.stroke();
  if(w0>2){g.strokeStyle='rgba(235,235,235,.55)';g.lineWidth=Math.max(.7,w0*.25);g.beginPath();for(let i=1;i<6;i++){const f=.02+i*.035,cx=h.x+dx*f,cy=h.y+dy*f,ww=w0*1.05;g.moveTo(cx+nx*ww-dx/L*ww*.5,cy+ny*ww-dy/L*ww*.5);g.lineTo(cx-nx*ww+dx/L*ww*.5,cy-ny*ww+dy/L*ww*.5);}g.stroke();}
  g.fillStyle='#1a1d26';g.beginPath();g.arc(h.x-dx/L*w0*1.2,h.y-dy/L*w0*1.2,w0*1.5,0,7);g.fill();g.globalAlpha=1;}
function drawBatter(g){
  const side=batSide(),bt=batterJoints(side),{J,hands,tip,mir,post}=bt,b=curBatter(),bb=build(b),s=proj(0,0,.15).s,K=kit(bat(),true,b),hs=lerp(1,bb.h,.5);
  /* 保送、觸身球：丟棒小跑上一壘 */
  const EB=G.emoB;
  /* 彩蛋：滾上一壘——蹲下、開始滾，鏡頭切到全景跟著滾 */
  if(EB&&EB.kind==='hbp'&&EB.roll&&G.state==='result'&&EB.age>=.32){const rs=rollState();if(rs){
    if(EB.age>=.5&&!EB._rx){EB._rx=true;bigText('滾…滾上一壘！？','觸身球彩蛋','#ffd23f',1.8);SND.cheer(1,3);try{unlock('roll');}catch(_){}}
    if(EB.age>=ROLL.t0+.25&&G.cam==='catcher'){G.cam='wide';G.camCut=true;}
    drawBat3D(g,[-.78*mir,.03,.22],vnorm([-.8*mir,0,.5]),K.bat);drawActor(g,rs.x,rs.z,bat(),b,{act:rs.act,flip:rs.rot||null});return;}}
  /* 彩蛋：觸身球後空翻——蹲低、起跳向後翻一圈、落地雙手高舉，再走向一壘 */
  if(EB&&EB.kind==='hbp'&&EB.flip&&G.state==='result'&&EB.age>=.32&&EB.age<1.8){const a=EB.age-.32,x=J.pel[0]-.12*mir;let act='crouch',th=0,hy=0;
    if(a>=.2&&!EB._fx){EB._fx=true;bigText('後空翻！？','觸身球彩蛋','#ffd23f',1.6);SND.cheer(1,2.4);G.comment={t:'全場瘋狂！被觸身球竟然直接後空翻！',age:0};try{unlock('flip');}catch(_){}}
    if(a<.2){act='crouch';}else if(a<.78){const u=(a-.2)/.58,e=u*u*(3-2*u);act='tuck';th=Math.PI*2*e;hy=1.05*Math.sin(Math.PI*u);}else if(a<1.0){act='crouch';}else act='pointsky';
    drawBat3D(g,[-.78*mir,.03,.22],vnorm([-.8*mir,0,.5]),K.bat);
    drawActor(g,x,.15,bat(),b,{act,flip:th||hy?{th,h:hy}:null});return;}
  /* 觸身球反應：先縮身（3D 骨架），再丟棒原地反應——手臂／身體被打到抱著痛處、腳被打到單腳跳；硬漢型只瞪投手一眼——最後走向一壘 */
  if(EB&&EB.kind==='hbp'&&!EB.flip&&!EB.roll&&G.state==='result'&&EB.age>=.32&&EB.age<(EB.tough?.95:1.55)){const a=EB.age-.32,dr=Math.min(1,a/.5)*.25,x=J.pel[0]-.15*mir*dr,act=EB.tough?'idle':EB.loc==='leg'?'hbpLeg':EB.loc==='arm'?'hbpArm':'hbpBody';
    drawBat3D(g,[-.78*mir,.03,.22],vnorm([-.8*mir,0,.5]),K.bat);
    drawActor(g,x,.15,bat(),b,{act,back:!!EB.tough,mirror:mir<0,ph:G.clock*9,hop:EB.loc==='leg'&&!EB.tough?Math.abs(Math.sin(a*11))*.09:0});return;}
  if(EB&&(EB.kind==='walk'||EB.kind==='hbp')&&G.state==='result'){const st=EB.kind==='hbp'?(EB.roll?99:EB.flip?1.8:EB.tough?.95:1.55):.3;
    if(EB.age>=st){const k=clamp((EB.age-st)/1.6,0,1),x=J.pel[0]+1.6*k,z=.15+1.2*k;drawBat3D(g,[-.78*mir,.03,.22],vnorm([-.8*mir,0,.5]),K.bat);drawActor(g,x,z,bat(),b,{act:'run',d:1,back:true,ph:G.clock*9,gear:batGear(b,mir)});return;}}
  /* 打進場內：丟棒、往一壘起跑 */
  if(post&&post.run!=null&&post.run>.25){const k=(post.run-.25)/.75,x=J.pel[0]+.12*mir+1.5*k,z=.15+.9*k;
    /* 斷棒：地上只有握把那一截，棒頭繼續飛、落地 */if(G.bbp){drawBat3D(g,[-.78*mir,.03,.22],vnorm([-.8*mir,0,.5]),K.bat,{broken:true});const q=bbpPose(mir);drawBat3D(g,q.pos,q.dir,K.bat,{barrel:true});}
    else{/* 丟棒：從手上拋出、翻轉落地，不是瞬間出現在地上 */const tk=clamp((post.run-.25)/.3,0,1);if(tk<1){const e=ease(tk),r=tk*5.5,kn=[lerp(-.5*mir,-.78*mir,e),lerp(1.0,.03,tk*tk)+.35*Math.sin(Math.PI*tk),lerp(.3,.22,e)],d0=vnorm([.25*mir,.95,.15]),d1=vnorm([-.8*mir,0,.5]),dr=vnorm([lerp(d0[0],d1[0],e)+.3*Math.sin(r),lerp(d0[1],d1[1],e),lerp(d0[2],d1[2],e)+.3*Math.cos(r)]);drawBat3D(g,kn,dr,K.bat);}else drawBat3D(g,[-.78*mir,.03,.22],vnorm([-.8*mir,0,.5]),K.bat);}
    drawActor(g,x,z,bat(),b,{act:'run',d:1,back:true,ph:G.clock*14,gear:batGear(b,mir)});return;}
  const R3=batterRigFull(side,bt),h=proj(...R3.knob),t=proj(...R3.tip);
  /* 揮棒殘影：頓幀時保留並加亮 */
  G.batTrail=G.batTrail||[];const stop=G.hitstop>0;
  if(bt.swinging&&!stop&&(G._rdt||0)>0&&!G.paused){G.batTrail.push({h,t,c:G.clock});while(G.batTrail.length>2&&G.clock-G.batTrail[0].c>.075)G.batTrail.shift();if(G.batTrail.length>14)G.batTrail.shift();}else if(!bt.swinging&&!stop&&!(post&&post.flip!=null))G.batTrail=[];
  const flipping=post&&post.flip!=null,glow=stop?2:1;
  drawFig3D(g,R3,K,{cflap:!K.noCap&&b.pow>=88,aura:auraOf(b,G.half),num:numOf(b),name:backName(b.n),helmet:!K.noCap,flapR:mir<0,guard:K.custom?null:'L',elbowGuard:K.custom?null:'L',noHands:true,extra:P=>{
    if(G.bbp&&G.bbp.age<1.2){if(!G.bbp.p0)G.bbp.p0=vlerp(R3.knob,R3.tip,.7);const q=bbpPose(mir);batPrims3D(q.pos,q.dir,K.bat,P,{barrel:true});}
    if(!flipping)batPrims3D(R3.knob,R3.bd,K.bat,P,{broken:!!G.bbp});batterGloves(R3,K,P);
    /* 揮棒殘影跟球棒同一個深度排序：收棒繞到身後時會被身體擋住 */const bz=limb(vadd(R3.knob,vmul(R3.bd,.45)),vadd(R3.knob,vmul(R3.bd,.6)),.02,.02,'#000').z;
    P.push({k:'fn',z:bz,fn:gg=>{const tr=G.batTrail;for(let i=1;i<tr.length;i++){const a=tr[i-1],c=tr[i];gg.fillStyle=`rgba(230,240,255,${Math.min(.6,(.06+.3*i/tr.length)*glow)})`;gg.beginPath();gg.moveTo(a.h.x,a.h.y);gg.lineTo(a.t.x,a.t.y);gg.lineTo(c.t.x,c.t.y);gg.lineTo(c.h.x,c.h.y);gg.closePath();gg.fill();}
      if(tr.length>2){gg.save();if(stop){gg.shadowColor='#bff6ff';gg.shadowBlur=12;}gg.strokeStyle=`rgba(255,255,255,${stop?.95:.55})`;gg.lineWidth=stop?3:2;gg.beginPath();tr.forEach((c,i)=>i?gg.lineTo(c.t.x,c.t.y):gg.moveTo(c.t.x,c.t.y));gg.stroke();gg.restore();}
}});}});
  /* 全壘打甩棒：球棒旋轉拋起 */
  if(flipping&&post.flip<2.2){const f=Math.min(post.flip,1.1),h0=R3.knob,gr=batStyle(b).sig==='griffey',cx=gr?h0[0]-.5*f*mir:h0[0]+1.1*f*mir*.6+.6*f,cy=gr?h0[1]+.15+1.4*f-2.6*f*f:h0[1]+.3+2.6*f-5*f*f;
    if(cy>.05){const r=gr?f*5+.6:f*13,bd=[Math.cos(r)*.9*(gr?-mir:1),Math.sin(r),.25*Math.sin(r*.7)];drawBat3D(g,vsub([cx,cy,.1],vmul(vnorm(bd),.43)),vnorm(bd),K.bat);}
    else{/* 落地後躺在地上，不會憑空消失 */const lx=post._bx??(post._bx=cx),bd=vnorm([.9*(gr?-mir:mir),0,.35]);drawBat3D(g,[lx-bd[0]*.43,.035,.1-bd[2]*.43],bd,K.bat);}}
}
/* 彩蛋：觸身球後一路滾上一壘。t0＝開始滾的時間（觸身後幾秒）、T＝滾到一壘花的秒數、R＝滾動半徑 */
const ROLL={t0:.6,T:3.4,R:.42};
function rollState(){const EB=G&&G.emoB;if(!EB||EB.kind!=='hbp'||!EB.roll||G.state!=='result')return null;const a=EB.age;if(a<.32)return null;
  const mir=batSide()==='R'?1:-1,S=[-1.0*mir,.15],E=[18.7,19.1],dx=E[0]-S[0],dz=E[1]-S[1],D=Math.hypot(dx,dz),dir=[dx/D,dz/D];
  if(a<ROLL.t0)return {x:S[0],z:S[1],act:'crouch',start:true};
  const u=clamp((a-ROLL.t0)/ROLL.T,0,1);if(u>=1)return {x:E[0],z:E[1],act:'pointsky',done:true};
  const e=u<.08?u*u/.16:u>.92?1-(1-u)*(1-u)/.16:u-.04,d=D*e;/* 起步、到站稍微緩一下 */
  return {x:S[0]+dx*e,z:S[1]+dz*e,act:'tuck',rot:{th:d/ROLL.R,h:-.36+.05*Math.abs(Math.sin(d/ROLL.R)),dir}};}
/* 斷棒的棒頭：起跑前後都用同一條 3D 拋物線（從斷裂點出發） */
function bbpPose(mir){const B=G.bbp;if(B.tysonHR){const a=Math.min(B.age,2.4),r=a*18;return {pos:[(B.p0?.[0]||0)+a*6*mir,1.2+24*a-8*a*a,1+52*a],dir:vnorm([Math.cos(r),Math.sin(r),.4])};}
  const a=Math.min(B.age,1.1),p0=B.p0||[-.2*mir,.9,.3],y=Math.max(.04,p0[1]+2.2*a-3.2*a*a),r=a*11;return {pos:[p0[0]+1.4*a*mir,y,p0[2]+1.6*a],dir:y>.05?vnorm([Math.cos(r),Math.sin(r),.3]):vnorm([.8,0,.5])};}
/* 捕手：蹲在本壘後方（半透明，不擋好球帶），手套先擺目標，球進來時移過去接，接到後有後座力與偷好球 */
/* 捕手（界外球是主審）把球回傳給投手 */
function drawReturnBall(g){const R=G&&G._rt;if(!R||!R.to||G.state!=='result'||R.P!==G.pitch||G.cam!=='catcher')return;const u=((G.resAge||0)-R.t0)/R.T;if(u<0||u>=1)return;
  const a=R.from,b=R.to,x=lerp(a[0],b[0],u),z=lerp(a[2],b[2],u),y=lerp(a[1],b[1],u)+1.15*Math.sin(Math.PI*u);drawBall(g,x,y,z,false,1.4);}
function drawCatcher(g){
  if(SET.catcherVis==='off')return;const full=SET.catcherVis==='on';
  const t=fld(),pl=catcherOf(t),b=build(pl),P=G.pitch,mid=(ZONE.top+ZONE.bot)/2;
  let tg;
  if(humanPitching()&&!blindPitch()&&['aim','meter'].includes(G.state))tg=G.state==='meter'?G.aim:(G.hover||G.aim);
  else if(P&&P.tx!=null&&!humanBatting())tg={x:P.tx,y:P.ty};
  else{const n=G.abPitches.length*3+G.inning;tg={x:(n%2?1:-1)*.15,y:ZONE.bot+.08};}
  let gx=clamp(tg.x,-.2,.2),gy=ZONE.bot-.14,gz=-.55,caught=false,a0=.5;
  if(P&&!G.hit&&['flight','result'].includes(G.state)){const tt=P.clock/P.T,k=P.caught?1:ease(clamp((tt-.9)/.1,0,1)),hb=P.hbp||P.result==='hbp';/* 觸身球：手套只伸一半，不會飛到打者身上 */gx=lerp(gx,hb?clamp(P.fx,-.42,.42):P.fx,hb?k*.6:k);gy=lerp(gy,P.fy,hb?k*.6:k);
    if(P.caught){caught=true;if(P.caughtAt==null)P.caughtAt=G.clock;const rc=G.clock-P.caughtAt,rec=rc<.05?rc/.05:Math.max(0,1-(rc-.05)/.12),fr=ease(clamp((rc-.14)/.25,0,1)),dx=0-gx,dy=mid-gy,dd=Math.hypot(dx,dy)||1,mv=Math.min(.05,dd*.25)*fr;
      gz-=.08*rec;gx+=dx/dd*mv;gy+=dy/dd*mv;a0=lerp(.5,.85,clamp(rc/.25,0,1));}}
  const CZ=-1.3,J=scaleJ(actorJ(0,CZ,{act:'crouch',back:true}),b.h);{const sx=clamp(gx*.6,-.22,.22),rise=clamp((gy-mid)*.4,0,.2);for(const k in J){if(k==='rFt'||k==='lFt')continue;const kn=k==='rKn'||k==='lKn';J[k][0]+=sx*(kn?.5:1);J[k][1]+=rise*(kn?.5:1);}}
  J.rHa=[J.pel[0]+.26,J.pel[1]+.02,CZ+.05];
  /* 回傳球：捕手手臂舉起來丟回去 */{const R=G._rt;if(R&&R.P===G.pitch&&G.state==='result'&&R.from[1]<1.5){const a=(G.resAge||0)-R.t0,k=sstep((a+.3)/.22)*(1-sstep((a-.05)/.2));if(k>0)J.rHa=[lerp(J.rHa[0],J.pel[0]+.32,k),lerp(J.rHa[1],J.pel[1]+.62,k),lerp(J.rHa[2],CZ+.25,k)];}}
  {const C=CAMS.catcher,S=[J.nek[0]-SHW*b.w*1.08,J.nek[1]-.06,CZ],T=[gx,gy,gz],D=[T[0]-C.x,T[1]-C.y,T[2]-C.z],CS=[C.x-S[0],C.y-S[1],C.z-S[2]],R=.56*b.h,dot=(u,v)=>u[0]*v[0]+u[1]*v[1]+u[2]*v[2];
   const d0=Math.hypot(T[0]-S[0],T[1]-S[1],T[2]-S[2]);let P=T;
   if(d0>R){const a=dot(D,D),bq=2*dot(D,CS),c=dot(CS,CS)-R*R,disc=bq*bq-4*a*c;let s=disc>=0?(-bq+Math.sqrt(disc))/(2*a):-dot(CS,D)/a;s=clamp(s,.2,1);P=[C.x+D[0]*s,C.y+D[1]*s,C.z+D[2]*s];}
   gx=P[0];gy=P[1];gz=P[2];}
  J.lHa=[gx,gy,gz];
  /* 被 Draymond 踢飛／被核爆震飛：整個捕手往後翻滾飛出去 */
  const fly=G.catcherFly&&G.clock-G.catcherFly.t0<1.8?G.clock-G.catcherFly.t0:-1;
  if(fly>=0){const e2=ease(clamp(fly/1.1,0,1)),th=-fly*6.5,c=Math.cos(th),sn=Math.sin(th),cx=J.pel[0],cy=J.pel[1],cz=J.pel[2],up=1.7*Math.sin(Math.PI*clamp(fly/1.4,0,1)),sx=(G.catcherFly.dx||.9)*e2;
    for(const j in J){const rz=J[j][2]-cz,dy=J[j][1]-cy,z1=rz*c-dy*sn,y1=rz*sn+dy*c;J[j][0]+=sx;J[j][1]=Math.max(.02,cy+y1+up);J[j][2]=cz+z1-1.1*e2;}}
const P2=G.pitch;let cA=full?a0:(P2&&!G.hit&&['flight','result','appeal'].includes(G.state)?(P2.caught&&P2.caughtAt!=null?lerp(.55,.75,clamp((G.clock-P2.caughtAt)/.15,0,1)):clamp((P2.clock/P2.T-.62)/.3,0,1)*.5):0);/* 身體和手套一起淡入 */
  if(fly>=0)cA=1;
  /* 擊中後不要瞬間消失：用 0.2 秒淡出 */{const pv=G._cA0||0;if(!full&&cA<pv&&G.hit&&G.cam==='catcher'){cA=Math.max(cA,pv-(G._rdt||.016)/.2*.6);}G._cA0=cA;}if(cA>0){  const og=CATC.getContext('2d');if(CATC.width!==cv.width||CATC.height!==cv.height){CATC.width=cv.width;CATC.height=cv.height;}og.setTransform(1,0,0,1,0,0);og.clearRect(0,0,CATC.width,CATC.height);/* 跟主畫布用同一個變換（含張力變焦與震動），身體和手套才不會脫節 */og.setTransform(g.getTransform());
  drawPerson(og,J,j=>proj(j[0],j[1],j[2]),kit(t,true,pl),proj(0,0,CZ).s,{key:fly>=0?null:pl,m:-1,turn:1,back:true,ik:fly<0,armL:b.h,bw:b.w*1.08,hs:lerp(1,b.h,.5),longSleeve:true,num:numOf(pl),name:pl.n,exact:['lHa'],cgear:true,noHands:true});
  }if(cA>0){g.save();g.setTransform(1,0,0,1,0,0);g.globalAlpha=cA;g.drawImage(CATC,0,0);g.restore();}
  const q=proj(gx,gy,gz),r=Math.max(6,Math.min(.095*q.s,.12*proj(0,0,-.55).s));const tt2=P2&&!G.hit&&['flight','result'].includes(G.state)?P2.clock/P2.T:0,gA=fly>=0?0:full?(caught?.95:.55):(caught?.95:Math.max(clamp((tt2-.62)/.3,0,1)*.8,G.hit?cA*1.4:0));if(gA<=0){g.globalAlpha=1;return;}g.globalAlpha=gA;drawGlove(g,q.x,q.y,r,kit(t,true,pl).glove,2);g.globalAlpha=1;
  if(caught&&!(G._rt&&G._rt.P===G.pitch&&(G.resAge||0)>=G._rt.t0-.12)){g.fillStyle='#f7f7f2';g.beginPath();g.arc(q.x,q.y,Math.max(3,BR*q.s),0,7);g.fill();}
}

/* ================= 球、軌跡、特效 ================= */
function drawBall(g,x,y,z,glow,minR=1.8,spin){
  const p=proj(x,y,z),r=Math.max(minR/CAMZ,BR*p.s*1.1),sh=proj(x,0,z),hy=Math.max(0,y),sa=.32/(1+hy*.35),sk=1+Math.min(hy,30)*.09;
  if(sh.ok&&sa>.02){g.fillStyle=`rgba(0,0,0,${sa})`;g.beginPath();g.ellipse(sh.x,sh.y,Math.max(r,BR*sh.s*1.1)*1.1*sk,Math.max(r,BR*sh.s*1.1)*.35*sk,0,0,7);g.fill();}
  if(glow){g.fillStyle='rgba(52,224,230,.22)';g.beginPath();g.arc(p.x,p.y,r+Math.max(r*.9,2.2/CAMZ),0,7);g.fill();}
  g.fillStyle='#f7f7f2';g.beginPath();g.arc(p.x,p.y,r,0,7);g.fill();
  if(spin&&r>3){drawSpin(g,p.x,p.y,r,spin);return;}
  if(r>4){g.strokeStyle='#d7263d';g.lineWidth=r*.12;g.beginPath();g.arc(p.x-r*.95,p.y,r*.72,-.75,.75);g.stroke();g.beginPath();g.arc(p.x+r*.95,p.y,r*.72,Math.PI-.75,Math.PI+.75);g.stroke();}
}
/* 依球種畫轉法：直球系往上轉、曲球往下轉、滑球看得到紅點、變速指叉慢慢翻滾 */
function drawSpin(g,x,y,r,sp){
  const t=sp.type,ph=sp.clock*(t==='KN'?.6:t==='EP'?4:t==='CH'||t==='FS'||t==='FK'||t==='SK'?7:t==='RF'?26:20);g.save();g.beginPath();g.arc(x,y,r,0,7);g.clip();g.strokeStyle='#d7263d';g.lineWidth=Math.max(1,r*.16);
  if(t==='GY'){/* 陀螺球：轉軸對著打者，看到的是一圈螺旋 */g.globalAlpha=.85;for(let k=0;k<3;k++){g.beginPath();g.arc(x,y,r*(.25+k*.22),ph*1.6+k*2.1,ph*1.6+k*2.1+3.6);g.stroke();}g.fillStyle='rgba(215,38,61,.9)';g.beginPath();g.arc(x,y,r*.12,0,7);g.fill();}
  else if(t==='KN'){/* 蝴蝶球：幾乎不轉，縫線只是慢慢晃 */g.translate(x,y);g.rotate(Math.sin(ph*3)*.25);g.beginPath();g.arc(-r*.55,0,r*.42,-.9,.9);g.stroke();g.beginPath();g.arc(r*.55,0,r*.42,Math.PI-.9,Math.PI+.9);g.stroke();}
  else if(t==='SL'||t==='SW'||t==='FC'||t==='SV'){const ox=(sp.bx||0)>0?r*.22:-r*.22;g.fillStyle='rgba(215,38,61,.85)';g.beginPath();g.arc(x+ox,y-r*.05,r*.3,0,7);g.fill();
    g.globalAlpha=.5;g.beginPath();g.arc(x+ox,y-r*.05,r*.62,ph,ph+2.2);g.stroke();g.beginPath();g.arc(x+ox,y-r*.05,r*.62,ph+3.14,ph+5.3);g.stroke();}
  else{const dir=t==='CU'||t==='KC'||t==='EP'?-1:1,tilt=t==='CH'||t==='FS'||t==='FK'||t==='SK'?ph*.15:t==='SI'||t==='SH'?.5:t==='SC'?.7:t==='CU'?-.3:0;g.translate(x,y);g.rotate(tilt);
    for(const o of[0,Math.PI]){const v=Math.sin(ph*dir+o),a=.35+.65*Math.max(0,Math.cos(ph*dir+o));g.globalAlpha=a;g.beginPath();g.ellipse(0,v*r*.75,r*.9,r*.28*Math.abs(Math.cos(ph*dir+o))+r*.05,0,0,7);g.stroke();}}
  g.restore();
}
const TRAIL_COL={FF:'225,250,255',SI:'150,232,240',FC:'120,200,255',SL:'95,160,255',SW:'120,135,255',CU:'110,235,180',CH:'255,200,140',FS:'200,150,255',RF:'255,150,90',SH:'130,240,215',SK:'215,130,255',KC:'90,250,150',FK:'175,120,255',SC:'255,170,200',SV:'140,190,255',KN:'240,240,170',EP:'255,215,120',GY:'255,110,140'};
function glowLine(g,pts,w,alpha=1,col='52,224,230'){
  if(pts.length<2)return;g.save();g.lineCap='round';g.lineJoin='round';
  g.shadowColor=`rgb(${col})`;g.shadowBlur=w*2.5;g.strokeStyle=`rgba(${col},${.5*alpha})`;g.lineWidth=w*1.8;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.stroke();
  g.shadowBlur=0;g.strokeStyle=`rgba(255,255,255,${alpha*.9})`;g.lineWidth=w*.55;g.stroke();g.restore();
}
function pitchPath(P,t1){const pts=[];for(let i=0;i<=28;i++){const t=t1*i/28,b=ballPos(P,t);pts.push(proj(b.x,b.y,b.z));}return pts;}
function drawPitchTrail(g){
  const P=G.pitch;if(!P)return;const t=Math.min(P.clock/P.T,MITT_T);
  if(G.state==='flight'&&!P.gone){const t0=Math.max(0,t-.4),pts=[];for(let i=0;i<=14;i++){const b=ballPos(P,t0+(t-t0)*i/14);pts.push(proj(b.x,b.y,b.z));}
    /* 出手附近細而淡，越接近本壘越亮越銳利 */const pr=clamp(t,0,1),wMax=Math.max(2,BR*proj(0,0,ballPos(P,t).z).s*.6);
    for(let c=0;c<4;c++){const i0=c*3.5|0,i1=Math.min(pts.length-1,((c+1)*3.5|0)+1),u=(c+1)/4,w=wMax*(.25+.75*u)*(.5+.5*pr),al=(.15+.85*u)*(.35+.65*pr)*.8;glowLine(g,pts.slice(i0,i1+1),w,al,TRAIL_COL[P.type]);}}
  else if(G.state==='result'&&P.caught&&!G.hit){const a=clamp(G.timer/.6,0,1)*.6;glowLine(g,pitchPath(P,1),Math.max(1.5,BR*S0*.35),a,TRAIL_COL[P.type]);
    const q=proj(P.fx,P.fy,0),r=BR*S0*1.3;g.strokeStyle=`rgba(${TRAIL_COL[P.type]||'52,224,230'},${a})`;g.lineWidth=1.5;g.beginPath();g.arc(q.x,q.y,r,0,7);g.stroke();}
}
/* 擊球火花：一圈氣浪＋沿著擊球仰角噴出的 7 道長短不一的光絲 */
function drawSpark(g){const s=G.spark;if(!s||s.t>.3)return;const p=proj(s.x,s.y,s.z),k=s.t/.3,e=1-Math.pow(1-k,3);
  g.save();g.strokeStyle=`rgba(255,255,255,${.85*(1-k)})`;g.lineWidth=Math.max(1,4*(1-k));g.beginPath();g.ellipse(p.x,p.y,10+e*70,(10+e*70)*.55,0,0,7);g.stroke();
  const h=G.hit,la=(h&&h.la!=null?h.la:15)*Math.PI/180,sx=h&&h.sp?Math.sign(h.sp):(s.x>0?1:-1),base=-la*.9-(sx<0?Math.PI-0:0),dir=sx<0?Math.PI+la*.9:-la*.9;
  if(!s.st){s.st=[];for(let i=0;i<7;i++)s.st.push({a:(Math.random()-.5)*1.1,l:.5+Math.random()*.9,w:1+Math.random()*2.2});}
  g.lineCap='round';s.st.forEach(q=>{const a=dir+q.a,r0=6+e*18,r1=r0+(26+e*70)*q.l;g.strokeStyle=`rgba(255,${235-q.a*40|0},170,${1-k})`;g.lineWidth=q.w*(1-k*.6);g.beginPath();g.moveTo(p.x+Math.cos(a)*r0,p.y+Math.sin(a)*r0);g.lineTo(p.x+Math.cos(a)*r1,p.y+Math.sin(a)*r1);g.stroke();});
  if(k<.25){g.fillStyle=`rgba(255,255,240,${1-k*4})`;g.beginPath();g.arc(p.x,p.y,8+k*20,0,7);g.fill();}g.restore();}
function drawCrowd(g){
  if(G.flashSoft>0){const ck0=G.cam==='replay'?(G.hit&&G.hit.sp>0?'replayR':'replayL'):G.cam,P0=CROWD_SCR[ck0]||[];for(let i=0;i<5;i++){if(Math.random()<.5)continue;const p=P0[(Math.random()*P0.length)|0];if(!p)break;g.fillStyle='rgba(255,255,255,.95)';g.beginPath();g.arc(p.x,p.y-p.s,Math.max(1.5,p.s*.5),0,7);g.fill();}}
  const c=G.cheer||0;if(c<=0)return;const dimK=PARK.dome?1:[.92,1,.72][bgPhase()];g.globalAlpha=dimK;const ck=G.cam==='replay'?(G.hit&&G.hit.sp>0?'replayR':'replayL'):G.cam,pts=CROWD_SCR[ck]||[],k=Math.min(1,c),hf=G.homeFlash>0&&Math.sin(G.clock*10)>-.2?G.teams[1]:null,hc=hf?[hf.def.color,hf.def.trim,'#ffffff']:null;
  pts.forEach((p,i)=>{const j=Math.abs(Math.sin(G.clock*9+i*1.7))*p.s*.9*k;g.fillStyle=hc?hc[i%3]:p.c;g.beginPath();g.arc(p.x,p.y-p.s*.35-j,p.s*.45,0,7);g.fill();
    if(i%3===0){g.strokeStyle=p.c;g.lineWidth=Math.max(1,p.s*.25);g.beginPath();g.moveTo(p.x-p.s*.4,p.y-j);g.lineTo(p.x-p.s*.7,p.y-p.s*1.1-j);g.moveTo(p.x+p.s*.4,p.y-j);g.lineTo(p.x+p.s*.7,p.y-p.s*1.1-j);g.stroke();}});
  g.globalAlpha=1;if(G.flash>0)for(let i=0;i<24;i++){const p=pts[(Math.random()*pts.length)|0];if(!p)break;g.fillStyle='rgba(255,255,255,.95)';g.beginPath();g.arc(p.x,p.y-p.s,Math.max(1.5,p.s*.5),0,7);g.fill();}
}
function drawFx(g){let sc=false;for(const p of G.fx){if(p.px){sc=true;continue;}if(p.w){const q=proj(p.wx,p.wy,p.wz);if(!q.ok)continue;g.globalAlpha=clamp(1-p.t/p.life,0,1);g.fillStyle=p.c;g.beginPath();g.arc(q.x,q.y,Math.max(.8,p.rm*q.s),0,7);g.fill();continue;}g.globalAlpha=clamp(1-p.t/p.life,0,1);g.fillStyle=p.c;g.beginPath();g.arc(p.x,p.y,p.r||2.5,0,7);g.fill();}
  /* 煙火粒子是螢幕座標：不吃全景鏡頭的縮放平移 */
  if(sc){g.save();g.setTransform(DPR,0,0,DPR,0,0);for(const p of G.fx){if(!p.px)continue;g.globalAlpha=clamp(1-p.t/p.life,0,1);g.fillStyle=p.c;g.beginPath();g.arc(p.x,p.y,p.r||2.5,0,7);g.fill();}g.restore();}g.globalAlpha=1;}
function rr(g,x,y,w,h,r){g.beginPath();g.moveTo(x+r,y);g.arcTo(x+w,y,x+w,y+h,r);g.arcTo(x+w,y+h,x,y+h,r);g.arcTo(x,y+h,x,y,r);g.arcTo(x,y,x+w,y,r);g.closePath();}
function fitText(g,t,max){if(g.measureText(t).width<=max)return t;while(t.length>1&&g.measureText(t+'…').width>max)t=t.slice(0,-1);return t+'…';}
function disp(){const anim=G.state==='result'&&((G.stealAnim&&G.stealAnim.t<1.35)||(G.pickAnim&&G.pickAnim.t<.9));return (G.state==='hit'||G.state==='decide'||anim)&&G.snap?G.snap:{score:G.score,outs:G.outs,bases:G.bases};}
function drawFlags(g){
  if(PARK.dome||!G.wind)return;const ws=G.wind.s||0,st=clamp(Math.abs(ws)/6,0,1),dr=(G.wind.dir||0)*Math.PI/180,sg=ws>=0?1:-1,vx=Math.sin(dr)*sg,vz=Math.cos(dr)*sg,cz=fenceDist(0)+7,pl=PARK.l*Math.SQRT1_2;
  const poles=[[-9,24,cz],[9,24,cz],[-pl,17,pl],[pl,17,pl]];
  poles.forEach(([x,y,z],pi)=>{const a=proj(x,y-6,z),b=proj(x,y+.6,z);if(!a.ok||!b.ok)return;g.strokeStyle='#cfd5df';g.lineWidth=Math.max(1,a.s*.08);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();
    const L=3.2,N=7,top=[],bot=[];for(let i=0;i<=N;i++){const u=i/N,wv=Math.sin(G.clock*(4+st*6)-u*5+pi)*.35*u*(.4+st),dx=vx*L*u*(.25+.75*st),dz=vz*L*u*(.25+.75*st),dy=-u*L*(1-st)*.8;
      top.push(proj(x+dx+wv*vz,y+dy+wv*.3,z+dz-wv*vx));bot.push(proj(x+dx+wv*vz,y+dy-1.5+wv*.3,z+dz-wv*vx));}
    if(top.some(p=>!p.ok))return;g.fillStyle=pi<2?(pi?'#d7263d':'#f5c518'):'#f5c518';g.beginPath();top.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));bot.reverse().forEach(p=>g.lineTo(p.x,p.y));g.closePath();g.fill();g.strokeStyle='rgba(0,0,0,.25)';g.lineWidth=1;g.stroke();});
}
function drawBoard(g){
  const sea=PARK.wind,sr=fenceDist(24)+14,cz=sea?sr*Math.cos(24*Math.PI/180):fenceDist(0)+4.5,cx=sea?sr*Math.sin(24*Math.PI/180):0,yt=sea?22:19.5,a=proj(cx-9*(sea?1.25:1),yt,cz),b=proj(cx+9*(sea?1.25:1),yt-6*(sea?1.25:1),cz),w=b.x-a.x,h=b.y-a.y;if(!a.ok||!b.ok||w<34)return;const sc=disp().score;
  /* 記分板底緣高過打者之眼（13 m），用兩根支柱撐起來 */{const yb=yt-6*(sea?1.25:1),y0=sea?wallH(24)+.5:13;g.strokeStyle='#1a2236';for(const sx of[-6,6]){const p1=proj(cx+sx*(sea?1.25:1),y0,cz),p2=proj(cx+sx*(sea?1.25:1),yb,cz);if(!p1.ok||!p2.ok)continue;g.lineWidth=Math.max(2,p1.s*.5);g.beginPath();g.moveTo(p1.x,p1.y);g.lineTo(p2.x,p2.y);g.stroke();}}
  /* 背面支撐桁架 */{const y0=sea?wallH(24)+.5:13,yb=yt-6*(sea?1.25:1),k=sea?1.25:1;g.strokeStyle='#121929';g.lineWidth=Math.max(1,(proj(cx,y0,cz).s||1)*.18);g.beginPath();for(const [x1,y1,x2,y2] of[[-6,y0,6,yb],[6,y0,-6,yb],[-6,(y0+yb)/2,6,(y0+yb)/2]]){const p1=proj(cx+x1*k,y1,cz+.6),p2=proj(cx+x2*k,y2,cz+.6);if(p1.ok&&p2.ok){g.moveTo(p1.x,p1.y);g.lineTo(p2.x,p2.y);}}g.stroke();}
  /* 深灰金屬外框＋頂部主隊名稱燈條 */const pad=Math.max(2,w*.025),bh=h*.22,hc=G.teams[1].def.color,ht=G.teams[1].def.trim||'#ffffff';
  {const fg=g.createLinearGradient(0,a.y-bh-pad,0,a.y+h+pad);fg.addColorStop(0,'#4a505c');fg.addColorStop(.5,'#2c313b');fg.addColorStop(1,'#1b1f27');g.fillStyle=fg;g.fillRect(a.x-pad,a.y-bh-pad*1.6,w+pad*2,h+bh+pad*2.6);}
  g.fillStyle=hc;g.fillRect(a.x,a.y-bh-pad*.6,w,bh);g.fillStyle=ht;g.globalAlpha=.85;g.fillRect(a.x,a.y-pad*.6-Math.max(1,bh*.12),w,Math.max(1,bh*.12));g.globalAlpha=1;
  g.font=`800 ${bh*.62}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle='#ffffff';g.fillText(String(G.teams[1].def.name||G.teams[1].def.abbr||'').toUpperCase(),a.x+w/2,a.y-bh/2-pad*.6);
  const hrNow=!isDerby()&&G.hit&&!G.hit.foul&&G.hit.type==='HR'&&(G.cheer>0||G.flash>0);
  if(hrNow){/* 全壘打：大螢幕閃爍打擊隊配色＋HOME RUN! */const on=Math.sin(G.clock*12)>0,bc=G.teams[G.half].def.color,bt2=G.teams[G.half].def.trim||'#f5c518';g.fillStyle=on?bc:'#05080f';g.fillRect(a.x,a.y,w,h);
    g.font=`900 ${h*.42}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle=on?'#ffffff':bt2;g.fillText('HOME RUN!',a.x+w/2,a.y+h*.45);g.font=`700 ${h*.15}px ${NUM}`;g.fillStyle=on?'rgba(255,255,255,.85)':'rgba(255,255,255,.6)';g.fillText(String(G.teams[G.half].def.abbr||''),a.x+w/2,a.y+h*.82);
    g.fillStyle='rgba(255,255,255,.035)';for(let y=a.y;y<a.y+h;y+=3)g.fillRect(a.x,y,w,1);return;}
  g.fillStyle='#070b14';g.fillRect(a.x,a.y,w,h);g.strokeStyle='#3a4458';g.lineWidth=1;g.strokeRect(a.x+.5,a.y+.5,w-1,h-1);
  g.textAlign='center';g.textBaseline='middle';g.font=`700 ${h*.3}px ${NUM}`;g.fillStyle='#f5c518';
  g.fillText(isDerby()?(G.derby.bp?'BATTING PRACTICE':`HR DERBY  ${G.derby.hr}`):`${G.teams[0].def.abbr}  ${sc[0]} - ${sc[1]}  ${G.teams[1].def.abbr}`,a.x+w/2,a.y+h*.38);
  g.fillStyle='#e9eef8';g.font=`600 ${h*.18}px ${NUM}`;g.fillText(isDerby()?(G.derby.bp?`${G.derby.st.n} PITCHES  HR ${G.derby.st.hr}`:`${Math.ceil(G.derby.t)} SEC`):`INN ${G.inning}${G.half?'▼':'▲'}  B${G.b} S${G.s} O${disp().outs}`,a.x+w/2,a.y+h*.74);
  /* LED 掃描線質感 */g.fillStyle='rgba(255,255,255,.03)';for(let y=a.y;y<a.y+h;y+=3)g.fillRect(a.x,y,w,1);
}
/* 好球帶：只在需要的時候顯示需要的東西 */
function drawZoneStuff(g){
  if(curBatter()&&curBatter().n==='海倫·凱勒'&&humanBatting())return;
  const live=['windup','flight'].includes(G.state),aiming=humanPitching()&&['aim','meter'].includes(G.state);
  const f=[proj(-ZONE.hw,ZONE.top,0),proj(ZONE.hw,ZONE.top,0),proj(ZONE.hw,ZONE.bot,0),proj(-ZONE.hw,ZONE.bot,0)];
  if(SET.hot&&aiming&&!blindPitch()&&!G.pchal){const z=zoneMap(curBatter()),side=batSide(),cw=(f[1].x-f[0].x)/3,ch=(f[3].y-f[0].y)/3;
    for(let r=0;r<3;r++)for(let c=0;c<3;c++){const col=side==='R'?c:2-c,v=z[r*3+col];if(!v)continue;g.fillStyle=v>0?'rgba(230,57,70,.22)':'rgba(66,135,245,.2)';g.fillRect(f[0].x+cw*c+1,f[0].y+ch*r+1,cw-2,ch-2);}}
  if(SET.zone){const a=live?.35:.6;    poly(g,f,null,`rgba(255,255,255,${a})`,1.3);
    if(aiming){g.strokeStyle='rgba(255,255,255,.18)';g.lineWidth=1;const cw=(f[1].x-f[0].x)/3,ch=(f[3].y-f[0].y)/3;g.beginPath();for(let i=1;i<3;i++){g.moveTo(f[0].x+cw*i,f[0].y);g.lineTo(f[0].x+cw*i,f[3].y);g.moveTo(f[0].x,f[0].y+ch*i);g.lineTo(f[1].x,f[0].y+ch*i);}g.stroke();}}
  if(live)return;
  const n=G.abPitches.length,base=Math.max(6,BR*S0*.8);g.textAlign='center';g.textBaseline='middle';
  G.abPitches.forEach((p,i)=>{const q=proj(p.x,p.y,0),last=i===n-1,r=last?base:base*.75;g.globalAlpha=last?.95:.55;
    g.fillStyle=p.kind==='ball'?'#2fb66a':p.kind==='foul'?'#e2b23a':p.kind==='inplay'?'#3a86ff':'#e63946';g.beginPath();g.arc(q.x,q.y,r,0,7);g.fill();
    g.font=`700 ${r*1.05}px ${FONT}`;g.fillStyle='#fff';g.fillText(PT[p.type].ch,q.x,q.y+.5);});
  g.globalAlpha=1;
}
function drawPCI(g){
  const {rIn,bw,bh}=pciRadius(),p=proj(G.pci.x,G.pci.y,0);
  if(G.bunt){g.lineWidth=2;g.strokeStyle='rgba(255,255,255,.85)';g.strokeRect(p.x-bw*S0,p.y-bh*S0,bw*2*S0,bh*2*S0);return;}
  {const L=reachLim(),edge=Math.abs(Math.abs(G.pciT.x)-L.x)<.004||Math.abs(G.pciT.y-L.y0)<.004||Math.abs(G.pciT.y-L.y1)<.004;
   if(edge&&!G.swing){const a=proj(-L.x,L.y1,0),b=proj(L.x,L.y0,0);g.save();g.setLineDash([5,5]);g.lineWidth=1.2;g.strokeStyle='rgba(255,255,255,.35)';g.strokeRect(a.x,a.y,b.x-a.x,b.y-a.y);g.restore();}}
  const col=G.swMode==='power'?'#ff8a7a':G.swMode==='contact'?'#9ff2b6':'#f5c518',rx=rIn*S0*PCX,ry=rIn*S0*PCY;
  g.save();g.shadowColor='rgba(0,0,0,.6)';g.shadowBlur=3;g.lineWidth=2;g.strokeStyle=col;g.beginPath();g.ellipse(p.x,p.y,rx,ry,0,0,7);g.stroke();
  g.fillStyle='rgba(245,197,24,.12)';g.fill();g.lineWidth=1.5;g.beginPath();g.moveTo(p.x-rx*1.25,p.y);g.lineTo(p.x+rx*1.25,p.y);g.moveTo(p.x,p.y-ry*1.35);g.lineTo(p.x,p.y+ry*1.35);g.stroke();
  g.fillStyle='#fff';g.beginPath();g.arc(p.x,p.y,2,0,7);g.fill();g.restore();
  if(G.diff==='easy'&&G.state==='flight'&&G.pitch&&!G.pitch.done){const tp=G.pitch.T-SWT[G.diff],k=clamp(G.pitch.clock/tp,0,1);
    g.strokeStyle=k>=1?'#ff5a6e':'rgba(255,255,255,.6)';g.lineWidth=1.5;g.beginPath();g.ellipse(p.x,p.y,rIn*S0*PCX*(1+2*(1-k)),rIn*S0*PCY*(1+2*(1-k)),0,0,7);g.stroke();}
}
function drawHint(g){
  if(curBatter()&&curBatter().n==='海倫·凱勒')return;
  if(!(G.hint&&G.state==='flight'&&G.pitch&&!G.pitch.done))return;const t=G.pitch.clock/G.pitch.T;if(t<G.hint.show)return;
  const q=proj(G.hint.x,G.hint.y,0),k=clamp((t-G.hint.show)/(1-G.hint.show),0,1),r=G.hint.r*S0*(1.9-.9*k);
  g.save();g.globalAlpha=.4+.5*Math.min(1,k*2);g.strokeStyle='#34e0e6';g.lineWidth=2;g.setLineDash([5,4]);g.beginPath();g.arc(q.x,q.y,r,0,7);g.stroke();g.setLineDash([]);
  g.fillStyle='rgba(52,224,230,.12)';g.beginPath();g.arc(q.x,q.y,r,0,7);g.fill();g.restore();
}
function drawAim(g){
  if(blindPitch())return;
  const a=G.state==='meter'?G.aim:(G.hover||G.aim),p=proj(a.x,a.y,0),r=BR*S0*1.5;
  if(SET.preview&&G.pType&&G.state==='aim'){const fu=!!(G.fullNext||keys.Shift),pr=buildPitch({pitcher:curPitcher(),type:G.pType,vel:(curPitcher().ars.find(x=>x[0]===G.pType)||[0,140])[1]+(fu?4:0),tx:a.x,ty:a.y,sd:0,dv:0,ds:fu?1.04:1,full:fu},true);/* 預覽反映全力投球 */glowLine(g,pitchPath(pr,1),1.6,.3,TRAIL_COL[G.pType]);}
  g.lineWidth=2;g.strokeStyle=G.state==='meter'?'#f5c518':'#fff';
  g.beginPath();g.arc(p.x,p.y,r,0,7);g.stroke();g.beginPath();g.moveTo(p.x-r*1.5,p.y);g.lineTo(p.x-r*.5,p.y);g.moveTo(p.x+r*.5,p.y);g.lineTo(p.x+r*1.5,p.y);g.moveTo(p.x,p.y-r*1.5);g.lineTo(p.x,p.y-r*.5);g.moveTo(p.x,p.y+r*.5);g.lineTo(p.x,p.y+r*1.5);g.stroke();
}
function drawMeter(g){
  const tl=proj(-ZONE.hw,ZONE.top,0),zw=proj(ZONE.hw,ZONE.top,0).x-tl.x,w=Math.max(160,zw*2.4),h=Math.max(8,H*.014),x=W/2-w/2,y=Math.max(8+Math.max(11,h*1.2)+8,tl.y-h-30);/* 標題不會被裁出畫面頂端 */
  g.textAlign='center';g.textBaseline='bottom';g.font=`600 ${Math.max(11,h*1.2)}px ${FONT}`;
  if(blindPitch()){if(G.state==='meter'){g.fillStyle='#fff';g.fillText('按住 F 約半秒再放開（節拍線每秒走一趟，中線是半秒）',W/2,y-4);
    const bw2=Math.min(220,w),bx=W/2-bw2/2;rr(g,bx-3,y-1,bw2+6,h+6,3);g.fillStyle='rgba(8,12,24,.85)';g.fill();g.fillStyle='rgba(255,255,255,.75)';g.fillRect(W/2-1,y-4,2,h+12);
    const ph=(G.clock%1)/1;g.fillStyle='rgba(155,231,233,.6)';g.fillRect(bx+bw2*ph-2,y+2,4,h);}return;}
  if(G.state!=='meter')return;
  rr(g,x-3,y-3,w+6,h+6,3);g.fillStyle='rgba(8,12,24,.85)';g.fill();
  const gr=g.createLinearGradient(x,0,x+w,0);[[0,'#e63946'],[.3,'#e2b23a'],[.45,'#9be7e9'],[.5,'#ffffff'],[.55,'#9be7e9'],[.7,'#e2b23a'],[1,'#e63946']].forEach(([o,c])=>gr.addColorStop(o,c));
  g.fillStyle=gr;g.fillRect(x,y,w,h);const mx=x+G.meter.v*w;g.fillStyle='#0b1020';g.fillRect(mx-2.5,y-5,5,h+10);g.fillStyle='#fff';g.fillRect(mx-1.5,y-4,3,h+8);
  g.fillStyle='#e9eef8';g.fillText('控球：停在中央',W/2,y-6);
}

/* ================= HUD：轉播比分條與字幕 ================= */
const grade=v=>v>=90?'S':v>=80?'A':v>=70?'B':v>=60?'C':v>=50?'D':v>=40?'E':'F';
const GCOL={S:'#ff5aa8',A:'#ff7a45',B:'#f5c518',C:'#9be76a',D:'#5ec8ff',E:'#8aa0c8',F:'#7a8296'};
function chip(g,x,y,t,bg,fs,fg='#fff'){g.font=`700 ${fs*.72}px ${FONT}`;const w=g.measureText(t).width+12;rr(g,x,y,w,fs*1.25,3);g.fillStyle=bg;g.fill();g.fillStyle=fg;g.textAlign='left';g.textBaseline='middle';g.fillText(t,x+6,y+fs*.64);return w+4;}
function gradeRow(g,x,y,items,fs,maxW=1e9){let cx=x;g.textBaseline='middle';for(const [lab,v] of items){if(cx-x>maxW-fs*1.6)break;/* 欄位太窄就少畫幾項，不超出框 */const gr=grade(v);g.font=`600 ${fs*.72}px ${FONT}`;g.fillStyle='#9fb0cc';g.textAlign='left';g.fillText(lab,cx,y);cx+=g.measureText(lab).width+3;
  g.font=`800 ${fs*.9}px ${NUM}`;g.fillStyle=GCOL[gr];g.fillText(gr,cx,y);cx+=g.measureText(gr).width+9;}}
/* 打擊畫面兩塊資訊：放在打者的另一側，投手在上、打者在下 */
function drawPlayerPanels(g,fs){
  const b=curBatter(),p=curPitcher(),bt=bat(),ft=fld(),w=Math.min(W*.42,fs*16.5),h=fs*3,yB=H-h-14-CTRL_H;
  /* 觸控（橫屏）：右下（左手設定時是左下）有揮棒／投球鈕、球種直排，資訊欄一律放到按鈕的另一側，投打都不會重疊 */const tch=INPUT.touch&&!PORTRAIT&&(humanBatting()||humanPitching()),right=tch?SET.hand==='L':batSide()==='R';
  let x=right?W-w-14:14,yP=yB-h-fs*1.6-8,xP=x;
  if(!tch){if(!right&&yP-fs*1.5<(G._hudB||0)+6){yP=yB;xP=W-w-14;}
    if(right&&yP-fs*1.5<fs*2.2*3.1+22){yP=yB;xP=14;}/* 矮螢幕：投手欄改放左下，避開球種十字 */}
  else if(yP-fs*1.5<(right?fs*2.2*3.1+22:(G._hudB||0)+6)){/* 太矮疊不下：投手欄排在打者欄旁邊（往畫面中間） */yP=yB;xP=right?x-w-10:x+w+10;}
  const panel=(y,col,badge,badgeCol,name,line2,grades,chips,chipCol,bar,px,cond)=>{const x=px;
    let cx=x;chips.slice(0,3).forEach(t=>{cx+=chip(g,cx,y-fs*1.45,t,chipCol,fs);});
    rr(g,x,y,w,h,5);const gr=g.createLinearGradient(0,y,0,y+h);gr.addColorStop(0,'rgba(22,40,78,.94)');gr.addColorStop(1,'rgba(8,14,30,.94)');g.fillStyle=gr;g.fill();g.strokeStyle='rgba(120,190,255,.55)';g.lineWidth=1.5;g.stroke();
    g.fillStyle=badgeCol;rr(g,x+6,y+6,fs*1.9,fs*1.6,3);g.fill();g.fillStyle='#fff';g.font=`800 ${fs*1.1}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillText(badge,x+6+fs*.95,y+6+fs*.82);
    g.textAlign='left';g.font=`700 ${fs*.98}px ${FONT}`;g.fillStyle='#fff';const nm=fitText(g,name,w-fs*2.6-12-(bar!=null?fs*4.4:0)-fs*1.6);g.fillText(nm,x+fs*2.2+10,y+6+fs*.8);
    if(cond!=null){const cx2=x+fs*2.2+10+g.measureText(nm).width+fs*.9,cy2=y+6+fs*.8;condIcon(g,cx2,cy2,fs*.62,cond);}
    g.font=`500 ${fs*.72}px ${FONT}`;g.fillStyle='#b8c6e0';g.fillText(fitText(g,line2,w*.5-14),x+10,y+h-fs*.65);
    gradeRow(g,x+w*.5,y+h-fs*.65,grades,fs,w*.5-8);
    if(bar!=null){const xiGold=badge==='P'&&p&&p.n==='習近平'&&p.pc>=100;g.fillStyle='rgba(255,255,255,.12)';g.fillRect(x+w-fs*4.3,y+fs*.5,fs*3.8,fs*.32);g.fillStyle=xiGold?'#ffd23f':bar>.5?'#9ff2b6':bar>.25?'#f5c518':'#ff4d5e';g.fillRect(x+w-fs*4.3,y+fs*.5,fs*3.8*(xiGold?1:bar),fs*.32);}};
  if(!isDerby()){const sta=clamp(1-(p.pc+(p.fx||0))/(p.sta+25),0,1),stuff=40+(p.stuff-.85)/.35*59;
    panel(yP,ft.def.color,'P',ft.alt?ft.def.trim:ft.def.color,`${p.n}  ${ROLE[p.role]||''}`,`${p.hand==='R'?'右投':'左投'}・${p.pc} 球・${p.st.k} K`,[['控',p.ctl],['威',stuff],['體',clamp(p.sta*.75+20,40,99)]],(p.tr||[]).map(k=>TRAITS[k].n),'#d6336c',sta,xP,p.cond||0);}
  panel(yB,bt.def.color,String((bt.bi%9)+1),bt.alt?bt.def.trim:bt.def.color,`${b.n}  #${numOf(b)}  ${b.bat==='S'?'兩打':batSide()==='R'?'右打':'左打'}`,
    isDerby()?(G.derby.bp?'打擊練習':'全壘打大賽'):`今日 ${b.st.h}-${b.st.ab}${(b.st.pa||[]).length?'｜'+b.st.pa.slice(-4).join(' '):'｜首打席'}`,[['擊',b.con],['力',b.pow],['速',b.spd]],(b.tr||[]).map(k=>TRAITS[k].n),'#e8590c',null,x,b.cond||0);
}
/* 球種十字：中間是直球，箭頭方向是變化方向，數字是變化量 */
function pitchBreak(p,type){const d=PT[type],side=p.hand==='R'?-1:1,sty=pitStyle(p).style,sub=sty==='sub',sa=(p.slot==='side'||sty==='lowside')&&!sub;return {x:d.bx*(-side)*(sub?1.5:sa?1.3:sty==='slingshot'?1.15:1),y:-d.by*(sub?.55:sa?.8:1)};}
function drawArsenal(g,fs){
  const p=curPitcher(),R=fs*2.2,cx=W-R*1.55-14,cy=R*1.55+14,sel=humanPitching()?G.pType:null,used={};
  g.save();g.globalAlpha=.95;g.fillStyle='rgba(8,14,30,.72)';g.beginPath();g.arc(cx,cy,R*1.55,0,7);g.fill();g.strokeStyle='rgba(120,190,255,.45)';g.lineWidth=1.5;g.stroke();
  const ff=p.ars.find(a=>a[0]==='FF')||p.ars.find(a=>a[0]==='RF')||['--'],isFF=ff[0]==='FF'||ff[0]==='RF';
  if(isFF){g.fillStyle=sel===ff[0]?'#f5c518':'#fff';g.beginPath();g.arc(cx,cy,fs*.62,0,7);g.fill();}else{g.fillStyle='rgba(255,255,255,.25)';g.beginPath();g.arc(cx,cy,fs*.25,0,7);g.fill();}if(isFF){g.strokeStyle=ff[0]==='RF'?'#ff7a2a':'#d7263d';g.lineWidth=1.4;g.beginPath();g.arc(cx-fs*.55,cy,fs*.42,-.8,.8);g.stroke();g.beginPath();g.arc(cx+fs*.55,cy,fs*.42,Math.PI-.8,Math.PI+.8);g.stroke();}
  p.ars.forEach(([t])=>{if(t===ff[0])return;const b=pitchBreak(p,t),m=Math.hypot(b.x,b.y);
    if(t==='KN'||t==='EP'){/* 蝴蝶球畫波浪、小便球畫高弧，放在十字盤下方 */const on=sel===t,bx=cx+(t==='KN'?-fs*1.1:fs*1.1),by=cy+R*1.36;g.save();g.strokeStyle=on?'#f5c518':'#ffe08a';g.lineWidth=2;g.beginPath();
      if(t==='KN'){for(let k=0;k<=12;k++){const u=k/12;g[k?'lineTo':'moveTo'](bx-fs*.8+u*fs*1.6,by+Math.sin(u*12)*fs*.2);}}else{g.moveTo(bx-fs*.8,by+fs*.2);g.quadraticCurveTo(bx,by-fs*.8,bx+fs*.8,by+fs*.2);}
      g.stroke();g.restore();return;}
    if(m<.06)return;let a=Math.round(Math.atan2(b.y,b.x)/(Math.PI/4));const key=(a+8)%8;used[key]=(used[key]||0)+1;
    const n=used[key]-1,ang=a*Math.PI/4+(n?(n%2?.38:-.38)*Math.ceil(n/2):0),lv=clamp(Math.round(m*p.stuff/.07),1,7),r0=fs*.95,r1=r0+fs*.95,on=sel===t;
    g.save();g.translate(cx,cy);g.rotate(ang);g.fillStyle=on?'#f5c518':'#3aa0ff';g.beginPath();g.moveTo(r0,-fs*.32);g.lineTo(r1-fs*.35,-fs*.32);g.lineTo(r1-fs*.35,-fs*.55);g.lineTo(r1+fs*.1,0);g.lineTo(r1-fs*.35,fs*.55);g.lineTo(r1-fs*.35,fs*.32);g.lineTo(r0,fs*.32);g.closePath();g.fill();
    g.strokeStyle='rgba(255,255,255,.8)';g.lineWidth=1;g.stroke();g.restore();
    const tx=cx+Math.cos(ang)*(r1+fs*.6),ty=cy+Math.sin(ang)*(r1+fs*.6);g.font=`800 ${fs*.85}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.lineWidth=3;g.strokeStyle='#0b1020';g.strokeText(String(lv),tx,ty);g.fillStyle=on?'#f5c518':'#fff';g.fillText(String(lv),tx,ty);});
  g.restore();
}
/* 球到本壘後顯示球種與球速 */
function drawPitchLabel(g,fs){
  const P=G.pitch;if(!P||G.hit||!['flight','result'].includes(G.state)||P.clock<P.T)return;
  const zb=proj(0,ZONE.bot,0),t1=(P.full?'全力':'')+PT[P.type].name,t2=`${Math.round(P.vel)} km/h`;g.font=`700 ${fs*.95}px ${FONT}`;const w=Math.max(g.measureText(t1).width,fs*5)+28,zr=proj(ZONE.hw,(ZONE.top+ZONE.bot)/2,0),sideR=batSide()!=='R',x=clamp(sideR?zr.x-2*(zr.x-zb.x)-w-14:zr.x+14,8,Math.max(8,W-w-8)),y=Math.min(zr.y-fs*1.25,H-CTRL_H-fs*2.5-8);
  rr(g,x,y,w,fs*2.5,4);g.fillStyle='rgba(8,14,30,.86)';g.fill();g.fillStyle='#3aa0ff';g.fillRect(x,y,w,2);
  g.textAlign='center';g.textBaseline='middle';g.fillStyle='#fff';g.fillText(t1,x+w/2,y+fs*.75);g.font=`700 ${fs*.9}px ${NUM}`;g.fillStyle='#f5c518';g.fillText(t2,x+w/2,y+fs*1.8);
}
/* 守備鏡頭：右下角壘包雷達 */
function drawRadar(g,fs){
  const S=fs*2.6,cx=W-S*1.25-16,cy=H-S*2.4-24-CTRL_H,k=S*1.7/38.8,D=disp(),h=G.hit;
  const mp=(x,z)=>({x:cx+clamp(x*k,-S*1.15,S*1.15),y:cy+S*.85-clamp(z*k,-S*.15,S*2.05)});
  const pts=[mp(0,0),mp(19.4,19.4),mp(0,38.8),mp(-19.4,19.4)];
  g.save();g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();const gr=g.createLinearGradient(0,cy-S,0,cy+S);gr.addColorStop(0,'rgba(40,190,210,.85)');gr.addColorStop(1,'rgba(20,90,170,.85)');g.fillStyle=gr;g.fill();
  g.strokeStyle='#fff';g.lineWidth=2;g.stroke();
  pts.forEach((p,i)=>{g.save();g.translate(p.x,p.y);g.rotate(Math.PI/4);g.fillStyle='#fff';g.fillRect(-4,-4,8,8);g.restore();});
  const run=[];if(h&&!h.foul&&G.moves&&h.simEnd&&G.state==='hit'){const t=simTime(h);G.moves.forEach(m=>{const q=pathPos(moverPos(m,t).p);run.push(q);});}else D.bases.forEach((r,i)=>{if(r){const q=pathPos(i+1);run.push(q);}});
  run.forEach(q=>{const p=mp(q.x,q.z);g.fillStyle='#ff7a1a';g.beginPath();g.arc(p.x,p.y,4.5,0,7);g.fill();g.strokeStyle='#fff';g.lineWidth=1.5;g.stroke();});
  if(h&&!h.foul&&G.state==='hit'&&h.simEnd){const b=hitBallPos(h);if(b&&!b.hidden){const p=mp(b.x,b.z);g.fillStyle='#f5c518';g.beginPath();g.arc(p.x,p.y,3.5,0,7);g.fill();}}
  const ow=fs*4.6,ox=cx-ow/2,oy=cy+S*.85+12;rr(g,ox,oy,ow,fs*1.4,4);g.fillStyle='rgba(8,14,30,.85)';g.fill();g.font=`800 ${fs*.8}px ${NUM}`;g.fillStyle='#fff';g.textAlign='left';g.textBaseline='middle';g.fillText('O',ox+8,oy+fs*.72);
  for(let i=0;i<2;i++){g.fillStyle=i<D.outs?'#ff4d5e':'rgba(255,255,255,.18)';g.beginPath();g.arc(ox+fs*1.8+i*fs*1.05,oy+fs*.72,fs*.33,0,7);g.fill();}
  g.restore();
}
/* 守備鏡頭：左下角顯示正在處理球的野手 */
function drawFielderTag(g,fs){
  const h=G.hit;if(!h||h.foul||h.fi==null||!G.fielders)return;const f=G.fielders[h.fi];if(!f)return;const pl=plOf(fld(),f.k);if(!pl)return;
  const x=14,y=H-fs*2.6-20-CTRL_H;chip(g,x,y-fs*1.5,`守備：${ALIGN[G.align[1-G.half]]||'一般'}`,'rgba(52,224,230,.25)',fs,'#9be7e9');
  g.font=`800 ${fs*.85}px ${FONT}`;const pw=g.measureText(POSN[f.k]||f.k).width;g.font=`700 ${fs}px ${FONT}`;const w=g.measureText(pl.n).width+pw+36;rr(g,x,y,w,fs*2.2,4);g.fillStyle='rgba(8,14,30,.9)';g.fill();g.fillStyle='#f5c518';g.fillRect(x,y,3,fs*2.2);
  g.fillStyle='#fff';g.textAlign='left';g.textBaseline='middle';g.fillText(pl.n,x+12,y+fs*1.1);g.font=`800 ${fs*.85}px ${FONT}`;g.fillStyle='#34e0e6';g.fillText(POSN[f.k]||f.k,x+w-pw-12,y+fs*1.1);
}
function condIcon(g,x,y,r,c){const col={2:'#ff4d5e',1:'#ff922b',0:'#f5c518','-1':'#4dabf7','-2':'#9775fa'}[c];g.save();g.fillStyle=col;g.beginPath();g.arc(x,y,r,0,7);g.fill();g.translate(x,y);g.rotate(-c*Math.PI/4);
  g.fillStyle='#fff';g.beginPath();g.moveTo(r*.65,0);g.lineTo(-r*.05,-r*.5);g.lineTo(-r*.05,-r*.2);g.lineTo(-r*.6,-r*.2);g.lineTo(-r*.6,r*.2);g.lineTo(-r*.05,r*.2);g.lineTo(-r*.05,r*.5);g.closePath();g.fill();g.restore();}
/* 揮棒後：球真正通過的位置、你的準心、早晚與高低 */
function drawSwingFb(g,fs){
  const f=G.fb,a=clamp(Math.min(f.age*5,(2.4-f.age)*2),0,1);if(a<=0)return;g.save();g.globalAlpha=a;
  const b=proj(f.ball.x,f.ball.y,0),c=proj(f.cur.x,f.cur.y,0),{rIn}=pciRadius(),rx=rIn*S0*PCX,ry=rIn*S0*PCY;
  g.setLineDash([4,3]);g.strokeStyle='rgba(255,255,255,.7)';g.lineWidth=1.5;g.beginPath();g.ellipse(c.x,c.y,rx,ry,0,0,7);g.stroke();g.setLineDash([]);
  g.strokeStyle='rgba(255,255,255,.5)';g.beginPath();g.moveTo(c.x,c.y);g.lineTo(b.x,b.y);g.stroke();
  g.fillStyle='#fff';g.beginPath();g.arc(b.x,b.y,Math.max(4,BR*S0),0,7);g.fill();g.strokeStyle='#ff4d5e';g.lineWidth=2;g.stroke();
  const ad=Math.abs(f.dt),tm=ad<.012?'時機剛好':`${f.dt>0?'晚':'早'} ${ad.toFixed(2)} 秒`,vy=f.dy>f.rOut*PCY*.45?'準心偏低':f.dy<-f.rOut*PCY*.45?'準心偏高':'',vx=Math.abs(f.dx)>f.rOut*PCX*.5?(f.dx>0?'準心偏左':'準心偏右'):'';
  const lines=[tm,[vy,vx].filter(Boolean).join('・')||'位置剛好'],zr=proj(ZONE.hw,ZONE.top,0),zl=proj(-ZONE.hw,ZONE.top,0),left=batSide()!=='R';
  g.font=`700 ${fs*.85}px ${FONT}`;const w=Math.max(...lines.map(t=>g.measureText(t).width))+24,x=clamp(left?zl.x-w-14:zr.x+14,8,Math.max(8,W-w-8)),y=Math.max(fs*4,zr.y-fs*3.4);
  rr(g,x,y,w,fs*2.7,4);g.fillStyle='rgba(8,14,30,.86)';g.fill();g.fillStyle=f.miss?'#ff4d5e':'#34e0e6';g.fillRect(x,y,3,fs*2.7);
  g.textAlign='left';g.textBaseline='middle';g.fillStyle=ad<.012?'#9ff2b6':'#fff';g.fillText(lines[0],x+12,y+fs*.75);g.fillStyle='#b8c6e0';g.font=`600 ${fs*.78}px ${FONT}`;g.fillText(lines[1],x+12,y+fs*1.95);
  g.restore();
}
/* 擊球品質字樣 */
function drawQual(g,fs){const q=G.qual,k=clamp(q.age/.12,0,1),a=clamp((1.3-q.age)*3,0,1),sc=(q.big?1.5:1)*(1.4-.4*k),zt=proj(0,ZONE.top,0);
  const zc=proj(0,(ZONE.top+ZONE.bot)/2,0);
  if(SET.qtext){g.save();g.globalAlpha=a;g.translate(W/2,Math.max(fs*5,zt.y-fs*2.2));g.scale(sc,sc);g.font=`italic 800 ${fs*1.3}px ${FONT}`;g.textAlign='center';g.textBaseline='middle';g.lineWidth=5;g.strokeStyle='#0b1020';g.strokeText(q.t,0,0);g.fillStyle=q.col;g.fillText(q.t,0,0);g.restore();}
  if(!q.big)return;g.save();g.globalAlpha=a;g.translate(zc.x,zc.y);
  {g.globalAlpha=a*(1-k*.5);g.strokeStyle='#f5c518';g.lineWidth=3;g.beginPath();g.arc(0,0,fs*(2+q.age*8),0,7);g.stroke();}g.restore();}
/* 球評短評 */
function drawComment(g,fs){const c=G.comment,a=clamp(Math.min(c.age*4,(3.2-c.age)*2),0,1);g.save();g.globalAlpha=a;g.font=`600 ${fs*.9}px ${FONT}`;const t=c.t,w=g.measureText(t).width+fs*4,x=W/2-w/2,szB=Math.min(fs*2.1,W/10),y=Math.max(H*.28+fs*2.6,G.big&&G.big.age<G.big.dur?H*.28-szB*.72+szB*(G.big.sub?2.05:1.45)+fs*.9:0);
  rr(g,x,y,w,fs*1.8,fs*.9);g.fillStyle='rgba(8,14,30,.88)';g.fill();g.fillStyle='#f5c518';g.font=`800 ${fs*.72}px ${FONT}`;g.textAlign='left';g.textBaseline='middle';g.fillText('球評',x+fs*.8,y+fs*.9);
  g.font=`600 ${fs*.9}px ${FONT}`;g.fillStyle='#fff';g.fillText(t,x+fs*2.7,y+fs*.9);g.restore();}
/* 主審小視窗 */
function drawUmpCut(g,fs){
  /* 主審小視窗放左側比分板下方，避開右邊的球種十字、揮棒回饋與球速牌 */const u=G.ump,w=fs*7.2,h=fs*8.2,yL=(G._hudB||fs*9)+10,fitL=yL+h<=H-CTRL_H-fs*7,x=fitL?14:W-w-14,y=fitL?yL:Math.max(fs*7.5,H*.16)+(humanPitching()?fs*6:0),/* 矮螢幕放不下就移到右側 */a=clamp(Math.min(u.age*6,(1.5-u.age)*4),0,1);if(a<=0)return;
  g.save();g.globalAlpha=a;rr(g,x,y,w,h,6);const gr=g.createLinearGradient(0,y,0,y+h);gr.addColorStop(0,'rgba(22,40,78,.95)');gr.addColorStop(1,'rgba(8,14,30,.95)');g.fillStyle=gr;g.fill();g.strokeStyle='rgba(120,190,255,.5)';g.lineWidth=1.5;g.stroke();
  g.save();rr(g,x,y,w,h,6);g.clip();drawUmpire(g,x+w/2,y+h-fs*1.9,fs*3.4,u.kind,clamp(u.age/.22,0,1));g.restore();
  const lab={strike:'STRIKE',k_look:'STRIKE OUT!',k_swing:'STRIKE OUT',safe:'SAFE',out:'OUT',chk_no:'NO SWING',chk_yes:'SWING!'}[u.kind];g.font=`800 ${fs*(lab.length>7?.95:1.25)}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';
  g.fillStyle=u.kind==='safe'?'#3fd47a':u.kind==='strike'?'#f5c518':'#ff4d5e';g.fillText(lab,x+w/2,y+h-fs*.85);g.restore();
}
function drawUmpire(g,cx,by,sc,kind,k){
  const base={pel:[0,.95],nek:[0,1.5],rKn:[-.15,.5],rFt:[-.2,.02],lKn:[.15,.5],lFt:[.2,.02],rEl:[-.22,1.12],rHa:[-.24,.92],lEl:[.22,1.12],lHa:[.24,.92]};
  let G2={strike:{rEl:[-.38,1.5],rHa:[-.42,1.86]},out:{rEl:[-.34,1.62],rHa:[-.16,1.95]},k_swing:{rEl:[-.4,1.45],rHa:[-.6,1.6]},
    k_look:{pel:[-.12,.8],nek:[-.2,1.32],rKn:[-.42,.42],rFt:[-.6,.02],lKn:[.3,.5],lFt:[.38,.02],lEl:[.42,1.32],lHa:[.78,1.36],rEl:[-.4,1.4],rHa:[-.08,1.36]},
    safe:{rEl:[-.45,1.36],rHa:[-.88,1.34],lEl:[.45,1.36],lHa:[.88,1.34],pel:[0,.9],nek:[0,1.44]}};G2.chk_no=G2.safe;G2.chk_yes={rEl:[-.4,1.4],rHa:[-.75,1.5]};const G3=G2[kind]||{};
  const J={};for(const j in base){const b=G3[j]||base[j];J[j]=[lerp(base[j][0],b[0],ease(k)),lerp(base[j][1],b[1],ease(k)),0];}
  const K={jersey:'#1d2433',trim:'#c9d1e0',pants:'#5c6370',hat:'#111318',sleeve:'#1d2433',sock:'#111',shoe:'#111',skin:SKINS[3],helmet:false,logo:'#fff',logoTxt:'',word:'',gear:'#333',glove:'#333',bat:'black',hair:'#17110d',longP:true};
  drawPerson(g,J,j=>({x:cx+j[0]*sc,y:by-j[1]*sc}),K,sc,{m:1,turn:kind==='k_look'?.6:1,longSleeve:true,ortho:{cx,by,sc}});
}
/* 近距離判決大字 */
function drawStamp(g,fs){const s=G.stamp,k=clamp(s.age/.15,0,1),a=clamp((1.4-s.age)*3,0,1),sc=2.2-1.2*ease(k);
  g.save();g.globalAlpha=a;g.translate(W/2,H*.42);g.rotate(-.08);g.scale(sc,sc);g.font=`italic 900 ${fs*3}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';
  g.lineWidth=8;g.strokeStyle='#0b1020';g.strokeText(s.t,0,0);g.fillStyle=s.col;g.fillText(s.t,0,0);g.restore();}
function drawHUD(g){
  if(G&&G.cam==='replay'){const fs=clamp(Math.round(Math.min(H/30,W/40)),10,20),bh=H*.08;g.fillStyle='#000';g.fillRect(0,0,W,bh);g.fillRect(0,H-bh,W,bh);g.font=`800 ${fs*1.1}px ${NUM}`;g.textAlign='left';g.textBaseline='middle';g.fillStyle='#f5c518';g.fillText('◉ REPLAY',18,bh/2);g.fillStyle='#9fb0cc';g.font=`500 ${fs*.8}px ${FONT}`;g.textAlign='right';g.fillText(INPUT.touch?'點畫面跳過':'按空白鍵或點畫面跳過',W-18,H-bh/2);return;}
  const fs=clamp(Math.round(Math.min(H/30,W/40)),10,20),D=disp();g.textBaseline='middle';
  const x0=14,y0=14,bw=fs*13,rh=fs*1.7;
  if(isDerby()&&G.derby.bp){const S=G.derby.st;rr(g,x0,y0,bw,rh*3,3);g.fillStyle='rgba(8,12,24,.9)';g.fill();g.textAlign='left';g.font=`700 ${fs*.9}px ${NUM}`;g.fillStyle='#34e0e6';g.fillText('BATTING PRACTICE',x0+12,y0+rh*.5);
    g.font=`600 ${fs*.85}px ${FONT}`;g.fillStyle='#fff';g.fillText(`揮棒 ${S.sw}・擊中 ${S.ct}${S.sw?`（${Math.round(S.ct/S.sw*100)}%）`:''}`,x0+12,y0+rh*1.5);g.fillStyle='#9fb0cc';g.fillText(`強勁擊球 ${S.hard}・全壘打 ${S.hr}・共 ${S.n} 球`,x0+12,y0+rh*2.5);}
  else if(isDerby()){rr(g,x0,y0,bw,rh*3,3);g.fillStyle='rgba(8,12,24,.9)';g.fill();g.textAlign='left';g.font=`700 ${fs*.9}px ${NUM}`;g.fillStyle='#9fb0cc';g.fillText('HOME RUN DERBY',x0+12,y0+rh*.5);
    g.font=`700 ${fs*1.5}px ${NUM}`;g.fillStyle='#f5c518';g.fillText(`${Math.ceil(G.derby.t)}s`,x0+12,y0+rh*1.5);g.fillStyle='#fff';g.textAlign='right';g.fillText(`HR ${G.derby.hr}`,x0+bw-12,y0+rh*1.5);
    g.font=`600 ${fs*.85}px ${FONT}`;g.fillStyle='#9fb0cc';g.fillText(`${G.derby.score} 分・最遠 ${G.derby.best} m`,x0+bw-12,y0+rh*2.5);g.textAlign='left';g.fillText(fitText(g,G.derby.pl.n,bw*.5),x0+12,y0+rh*2.5);}
  else if(G.pchal){/* 投手挑戰：不畫正式比賽的比分板 */}
  else{
    const rows=G.lastInfo?5:4,hh=rh*rows;rr(g,x0,y0,bw,hh,3);g.fillStyle='rgba(8,12,24,.9)';g.fill();
    g.textAlign='left';g.font=`600 ${fs*.9}px ${NUM}`;g.fillStyle='#e9eef8';g.fillText(`${G.inning}${['ST','ND','RD'][G.inning-1]||'TH'} ${G.half?'▽':'△'}`,x0+12,y0+rh*.5);
    const sw=bw*.62;
    for(let i=0;i<2;i++){const t=G.teams[i],y=y0+rh*(1+i);g.fillStyle=i===0?'rgba(255,255,255,.04)':'rgba(30,60,140,.32)';g.fillRect(x0,y,sw,rh);
      g.fillStyle=t.alt?t.def.trim:t.def.color;g.fillRect(x0,y+2,4,rh-4);
      g.textAlign='left';g.font=`700 ${fs*1.1}px ${NUM}`;g.fillStyle=G.half===i?'#f5c518':'#fff';g.fillText(fitText(g,t.def.abbr,sw*.68),x0+12,y+rh/2);
      g.textAlign='right';g.fillStyle='#fff';g.fillText(D.score[i],x0+sw-10,y+rh/2);
      const mw=sw-16,mv=G.mom?G.mom[i]/100:0;g.fillStyle='rgba(255,255,255,.07)';g.fillRect(x0+8,y+rh-4,mw,2);g.fillStyle=G.surge&&G.surge[i]>0?'#ff8a7a':'rgba(52,224,230,.8)';g.fillRect(x0+8,y+rh-4,mw*(G.surge&&G.surge[i]>0?1:mv),2);}
    g.fillStyle='rgba(0,0,0,.25)';g.fillRect(x0+sw,y0+rh,bw-sw,rh*2);
    const dx=x0+sw+(bw-sw)/2,dy=y0+rh*2.05,d=fs*.6;
    const base=(x,y,on)=>{g.save();g.translate(x,y);g.rotate(Math.PI/4);g.fillStyle=on?'#f5c518':'rgba(255,255,255,.12)';g.fillRect(-d/2,-d/2,d,d);g.restore();};
    base(dx+d*1.15,dy,D.bases[0]);base(dx,dy-d*1.15,D.bases[1]);base(dx-d*1.15,dy,D.bases[2]);G._hudDia={x:x0+sw,y:y0+rh,w:bw-sw,h:rh*2};
    if(INPUT.touch&&humanBatting()&&!G.released&&D.bases.some(Boolean)){g.save();g.textAlign='center';g.font=`600 ${Math.max(8,fs*.52)}px ${FONT}`;g.fillStyle=G.lead?'#ffd23f':'rgba(200,215,240,.75)';g.fillText(G.lead?'長按取消離壘':'點：盜壘 長按：離壘',dx,y0+rh*2.78);g.restore();}
    const y3=y0+rh*3;g.textAlign='left';g.font=`700 ${fs*.85}px ${NUM}`;
    const lamps=(lx,lab,n,max,col)=>{g.fillStyle='#9fb0cc';g.fillText(lab,lx,y3+rh/2);for(let i=0;i<max;i++){g.fillStyle=i<n?col:'rgba(255,255,255,.14)';g.beginPath();g.arc(lx+fs*1.05+i*fs*.72,y3+rh/2,fs*.25,0,7);g.fill();}};
    lamps(x0+10,'B',G.b,3,'#3fd47a');lamps(x0+10+bw*.38,'S',G.s,2,'#f5c518');lamps(x0+10+bw*.68,'O',D.outs,2,'#ff4d5e');
    if(G.lastInfo){const y4=y0+rh*4;g.fillStyle='rgba(255,255,255,.06)';g.fillRect(x0,y4,bw,1);g.font=`600 ${fs*.88}px ${FONT}`;g.fillStyle='#e9eef8';g.fillText(fitText(g,G.lastInfo.name,bw*.52),x0+12,y4+rh/2);
      g.textAlign='right';g.font=`700 ${fs*1.05}px ${NUM}`;g.fillStyle='#f5c518';g.fillText(`${G.lastInfo.vel}`,x0+bw-fs*3,y4+rh/2);g.font=`600 ${fs*.7}px ${NUM}`;g.fillText('KM/H',x0+bw-12,y4+rh/2);}
    /* 小標籤：只留最重要的兩個 */
    const tags=[];
    if(G.surge)for(let i=0;i<2;i++)if(G.surge[i]>0)tags.push([`${G.teams[i].def.abbr} 氣勢爆發 ×${G.surge[i]}`,'#ff8a7a']);
    if(G.steal&&!G.released&&humanBatting())tags.push([G.steal.runs.length>1?'雙盜壘起跑':'跑者起跑','#9be7e9']);
    if(humanBatting()&&G.swMode!=='normal')tags.push([G.swMode==='power'?'強振':'巧打','#f5c518']);
    if(G.spyLeak===G.inning)tags.push(['⚠️ 女間諜叛逃：暗號已洩漏','#ff4d5e']);
    if(G.wind&&Math.abs(G.wind.s)>=1)tags.push([`${G.wind.s>0?'順風':'逆風'} ${Math.abs(G.wind.s).toFixed(1)} m/s`,'#c9d4e8']);
    let ty=y0+hh+6;G._hudB=ty+Math.min(3,tags.length)*fs*1.55;tags.slice(0,3).forEach(([t,c])=>{g.font=`600 ${fs*.78}px ${FONT}`;const tw=g.measureText(t).width+14;rr(g,x0,ty,tw,fs*1.35,3);g.fillStyle='rgba(8,12,24,.85)';g.fill();g.fillStyle=c;g.fillRect(x0,ty,3,fs*1.35);g.textAlign='left';g.fillText(t,x0+9,ty+fs*.68);ty+=fs*1.55;});
  }
  /* 共軌重播出現時它是主角：揮棒回饋、主審小視窗、球速牌、球評先讓位 */const tunOn=!!(G.tunnel&&G.tunnel.age<3.2&&G.cam==='catcher');
  if(!['banner','decide'].includes(G.state)&&G.cam==='catcher'){if(humanPitching()&&!blindPitch()&&!isDerby())drawArsenal(g,fs);if(!G.pchal)drawPlayerPanels(g,fs);/* 好球帶旁的球種／球速牌不顯示（左上比分條已有上一球資訊） */}
  if(G.cam==='wide'&&!isDerby()){drawRadar(g,fs);drawFielderTag(g,fs);}
  /* 太早揮棒：等球真的進壘再顯示揮棒回饋，不提前透露落點 */if(G.fb&&G.fb.hold&&G.pitch&&G.pitch.clock>=G.pitch.T){G.fb.hold=false;G.fb.age=0;}
  if(!tunOn&&G.cam==='catcher'&&G.fb&&!G.fb.hold&&G.fb.age<2.4&&['flight','result','hit'].includes(G.state))drawSwingFb(g,fs);
  if(G.qual&&G.qual.age<1.3)drawQual(g,fs);
  if(!tunOn&&!(G.visit&&G.visit.age<2.4)&&G.comment&&G.comment.age<3.2&&G.cam!=='replay')drawComment(g,fs);
  if(!tunOn&&G.ump&&G.ump.age<1.5)drawUmpCut(g,fs);
  if(G.stamp&&G.stamp.age<1.4)drawStamp(g,fs);

  if(G.big&&G.big.age<G.big.dur&&!G.abs){const a=clamp(Math.min(G.big.age*6,(G.big.dur-G.big.age)*3),0,1),sz=Math.min(fs*2.1,W/10),yc=H*.28,slide=Math.max(0,.15-G.big.age)*W*2;
    g.globalAlpha=a;const bandH=sz*(G.big.sub?2.05:1.45),gr=g.createLinearGradient(0,0,W,0);gr.addColorStop(0,'rgba(8,12,24,0)');gr.addColorStop(.22,'rgba(8,12,24,.86)');gr.addColorStop(.78,'rgba(8,12,24,.86)');gr.addColorStop(1,'rgba(8,12,24,0)');
    g.fillStyle=gr;g.fillRect(0,yc-sz*.72,W,bandH);g.fillStyle='#f5c518';g.fillRect(W*.3,yc-sz*.72,W*.4,2);
    g.font=`700 ${sz}px ${FONT}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle=G.big.col==='#fff'?'#ffffff':G.big.col;g.fillText(G.big.t,W/2-slide,yc);
    if(G.big.sub){g.font=`500 ${fs*.9}px ${FONT}`;g.fillStyle='#d5ddec';g.fillText(fitText(g,G.big.sub,W*.9),W/2+slide,yc+sz*.82);}
    g.globalAlpha=1;}
  if(G.toast){const a=clamp(Math.min(G.toast.age*4,(3-G.toast.age)*2),0,1);g.globalAlpha=a;g.font=`700 ${fs}px ${FONT}`;const tw=g.measureText(G.toast.t).width+30;const tyT=G.pchal?fs*4.2:12;rr(g,W/2-tw/2,tyT,tw,fs*2,3);g.fillStyle='rgba(8,12,24,.92)';g.fill();g.fillStyle='#f5c518';g.fillRect(W/2-tw/2,tyT,tw,2);g.textAlign='center';g.fillText(G.toast.t,W/2,tyT+fs);g.globalAlpha=1;}
  drawDramaHUD(g,fs);
  drawABS(g);
  if(G.paused&&!$('#overlay').classList.contains('show')&&!$('#tac').classList.contains('show')){g.fillStyle='rgba(4,8,18,.6)';g.fillRect(0,0,W,H);g.font=`700 ${fs*2}px ${FONT}`;g.textAlign='center';g.fillStyle='#f5c518';g.fillText(INPUT.touch?'暫停中（點「繼續」）':'暫停中（P 繼續）',W/2,H/2);}
}

/* ================= 主繪製（擊球頓幀、拉遠轉場、全景追焦） ================= */
let CTRL_H=0;
/* 守備鏡頭：跟著球（或盜壘、牽制的目標壘包）走 */
function followZoom(){const h=G.hit;if(rollState())return 2.8;if(G.close&&h&&h.simEnd&&simTime(h)>G.close.tArr-.8)return 2.2;if(G.stealAnim&&G.stealAnim.t>.8)return 2.5;if(h&&!h.foul&&h.type==='HR'&&G.state==='hit')return 1.45;return 1.8;}
function followTarget(){
  const h=G.hit;{const rs=rollState();if(rs){const dz=rs.done?0:3;return {x:rs.x+dz*.68,y:0,z:rs.z+dz*.73};}}/* 鏡頭略看前方，滾動的打者落在畫面下半 */
  if(G.close&&h&&h.simEnd&&simTime(h)>G.close.tArr-.8){const b=BASES[(G.close.base+1)%4];return {x:b[0],y:0,z:b[1]};}
  if(G.stealAnim){const b=BASES[G.stealAnim.to+1],k=clamp((G.stealAnim.t-.5)/.6,0,1);return {x:b[0]*lerp(.75,1,k),y:0,z:b[1]*lerp(.75,1,k)};}
  if(G.d3k)return {x:9,y:0,z:8};
  if(G.pickAnim){const b=BASES[G.pickAnim.base+1];return {x:b[0]*.6,y:0,z:lerp(18,b[1],.6)};}
  if(h&&!h.foul){
    if(h.simEnd){const b=hitBallPos(h);if(b){const t=simTime(h);if(t>h.T&&h.L&&!h.ground&&h.type!=='HR')return {x:lerp(b.x,0,.25),y:0,z:lerp(b.z,20,.25)};return {x:b.x,y:Math.min(b.y,25)*.4,z:b.z};}}}
  return {x:0,y:0,z:14};
}
function render(){
  if(G){const ph=bgPhase();if(G._bgPh!==ph){G._bgPh=ph;BGdirty.catcher=BGdirty.wide=BGdirty.replayL=BGdirty.replayR=true;}}
  {const want=G&&!G.paused&&humanBatting()&&['wait','windup','flight'].includes(G.state)&&!$('#overlay').classList.contains('show')?'none':'crosshair';if(cv.style.cursor!==want)cv.style.cursor=want;}
  ctx.setTransform(1,0,0,1,0,0);
  if(!G){CV=CAMS.catcher;ctx.drawImage(bgFor('catcher'),0,0);return;}
  if(G.camCut){const c=SNAP.getContext('2d');c.setTransform(1,0,0,1,0,0);c.drawImage(cv,0,0);G.camCut=false;G.trans=0;G.focusCut=true;}
  const rdt=clamp(G.clock-(G._rc??G.clock),0,.1);G._rc=G.clock;G._rdt=rdt;
  /* 模擬時間相對真實時間的倍率（慢動作／重播時 <1），讓跑速判斷用比賽時間 */{const h=G.hit;if(h&&!h.foul&&h.simEnd&&rdt>0){const st=simTime(h);if(G._psH===h&&st>=G._pst){G._simRate=lerp(G._simRate||1,clamp((st-G._pst)/rdt,.05,3),.35);}G._psH=h;G._pst=st;}else if(rdt>0){G._simRate=lerp(G._simRate||1,1,.2);G._psH=null;}}
  const rp=G.cam==='replay',ck=rp?(G.hit&&G.hit.sp>0?'replayR':'replayL'):G.cam;CV=CAMS[ck];const wide=G.cam==='wide';let pz=1,px=0,py=0;
  if(wide){const Z=followZoom(),tg=followTarget(),q=proj(tg.x,tg.y,tg.z);let fx=isFinite(q.x)?q.x:W/2,fy=isFinite(q.y)?q.y:H/2;
    const hx=W/(2*Z),hy=H/(2*Z);fx=clamp(fx,hx,W-hx);fy=clamp(fy,hy,H-hy);
    if(!G.focus||G.focusCut){G.focus={x:fx,y:fy,z:Z};G.focusCut=false;}const k=1-Math.exp(-rdt*4.5);G.focus.x=lerp(G.focus.x,fx,k);G.focus.y=lerp(G.focus.y,fy,k);G.focus.z=lerp(G.focus.z,Z,k);
    pz=G.focus.z;px=W/2-G.focus.x*pz;py=H/2-G.focus.y*pz;}
  ctx.setTransform(DPR*pz,0,0,DPR*pz,(wide?px:0)*DPR,(wide?py:0)*DPR);
  {const z=(!wide&&!rp)?tzZoom():1;if(z!==1){const c=tzCenter();ctx.translate(c.x,c.y);ctx.scale(z,z);ctx.translate(-c.x,-c.y);}}
  ctx.drawImage(bgFor(ck),0,0,W,H);
  drawLED(ctx);drawMonsterBoard(ctx);drawGulls(ctx);drawSeaFX(ctx);
  if(G.shake>0)ctx.translate(rnd(-1,1)*G.shake*10,rnd(-1,1)*G.shake*10);
  drawCrowd(ctx);
  drawFlags(ctx);
  drawBoard(ctx);drawOnDeck(ctx);
  CAMZ=wide?pz:1;/* 全景跟拍放大倍率：人物細節與球的最小尺寸要算進去 */
  if(wide||rp)renderWide();else renderCatcher();
  drawRings(ctx);drawFx(ctx);CAMZ=1;
  ctx.setTransform(DPR,0,0,DPR,0,0);
  if(G.dim>0){const k=Math.min(1,G.dim)*.55,vg=ctx.createRadialGradient(W/2,H*.4,H*.1,W/2,H*.4,Math.max(W,H)*.7);vg.addColorStop(0,`rgba(0,0,0,${k*.3})`);vg.addColorStop(1,`rgba(0,0,0,${k})`);ctx.fillStyle=vg;ctx.fillRect(0,0,W,H);}
  if(G.trans!=null&&G.trans<1){const k=ease(G.trans),sc=1-k*.22;ctx.save();ctx.globalAlpha=1-k;ctx.translate(W/2,H*.5);ctx.scale(sc,sc);ctx.translate(-W/2,-H*.5);ctx.drawImage(SNAP,0,0,W,H);ctx.restore();}
  if(G.nuke>0){/* 蘑菇雲：柱子往上長、頂端蕈狀雲翻滾擴大，再被閃光蓋過去 */const p=clamp(1-G.nuke/3.2,0,1),gx=W*.5,gy=H*.6,sh=H*(.12+.3*ease(p)),cr=Math.min(W,H)*(.08+.16*ease(p));ctx.save();ctx.globalAlpha=Math.min(1,G.nuke*1.2);
    const st=ctx.createLinearGradient(gx,gy,gx,gy-sh);st.addColorStop(0,'rgba(255,170,60,.9)');st.addColorStop(1,'rgba(150,110,90,.85)');ctx.fillStyle=st;ctx.beginPath();ctx.moveTo(gx-cr*.28,gy);ctx.quadraticCurveTo(gx-cr*.12,gy-sh*.5,gx-cr*.18,gy-sh);ctx.lineTo(gx+cr*.18,gy-sh);ctx.quadraticCurveTo(gx+cr*.12,gy-sh*.5,gx+cr*.28,gy);ctx.closePath();ctx.fill();
    for(let i=0;i<9;i++){const a=i/9*Math.PI*2+G.clock*.6,rx=gx+Math.cos(a)*cr*.62,ry=gy-sh-cr*.1+Math.sin(a)*cr*.28,rr2=cr*(.34+.06*Math.sin(G.clock*3+i)),gr=ctx.createRadialGradient(rx,ry-rr2*.3,rr2*.1,rx,ry,rr2);gr.addColorStop(0,'rgba(255,214,140,.95)');gr.addColorStop(.55,'rgba(210,110,50,.9)');gr.addColorStop(1,'rgba(90,60,50,.0)');ctx.fillStyle=gr;ctx.beginPath();ctx.arc(rx,ry,rr2,0,7);ctx.fill();}
    ctx.strokeStyle='rgba(255,240,210,.6)';ctx.lineWidth=3;ctx.beginPath();ctx.ellipse(gx,gy-sh*.55,cr*(.6+p*.6),cr*.12,0,0,7);ctx.stroke();ctx.fillStyle='rgba(120,90,70,.6)';ctx.beginPath();ctx.ellipse(gx,gy,cr*(1.1+p),cr*.2,0,0,7);ctx.fill();ctx.restore();
    ctx.fillStyle=`rgba(255,248,220,${Math.min(.88,Math.max(0,G.nuke-1.6)*.6)})`;ctx.fillRect(0,0,W,H);}
  if(G.whiteParty>0&&Math.sin(G.clock*26)>0){ctx.fillStyle=`rgba(255,255,255,${Math.min(.42,G.whiteParty*.18)})`;ctx.fillRect(0,0,W,H);}
  if(G.blackout>0){ctx.fillStyle=`rgba(2,4,10,${Math.min(.82,G.blackout*.35)})`;ctx.fillRect(0,0,W,H);}
  if(G.redAlert>0&&Math.sin(G.clock*14)>0){ctx.fillStyle=`rgba(220,20,40,${Math.min(.28,G.redAlert*.15)})`;ctx.fillRect(0,0,W,H);}
  if(G.moneyRain>0){ctx.save();ctx.globalAlpha=Math.min(1,G.moneyRain);for(let i=0;i<24;i++){const bx=((i*97+G.clock*70)%W),by=((i*53+G.clock*190)%H);ctx.fillStyle='#2fb66a';ctx.fillRect(bx,by,20,10);ctx.strokeStyle='#d8f3dc';ctx.lineWidth=1;ctx.strokeRect(bx+1,by+1,18,8);}ctx.restore();}
  drawHUD(ctx);
}
function renderCatcher(){
  const D=disp(),ft=fld(),btT=bat(),lead=G.lead&&!G.hit,ph=G.clock*(lead?5:2.5);
  const spots=[[17.5,21,1],[-2.2,37.2,2],[-17.5,21,3]];/* 二壘跑者往三壘方向（-x）離壘 */
  [2,0,1].forEach(i=>{const r=D.bases[i];if(!r)return;const [x,z]=spots[i],nb=BASES[i+2],L=Math.hypot(nb[0]-x,nb[1]-z),ex=lead?1.6:0;
    drawActor(ctx,x+(nb[0]-x)/L*ex,z+(nb[1]-z)/L*ex,btT,r.pl,{act:'lead',ph:ph+i});});
  /* 投手出手前野手小跳一步（預備步） */const hop=G.state==='windup'?Math.max(0,Math.sin(Math.PI*clamp((G.wclock-.82)/.3,0,1)))*.07:0;
  [...G.fielders].filter(f=>f.k!=='P'&&f.k!=='C').sort((a,b)=>b.z-a.z).forEach(f=>drawActor(ctx,f.x,f.z,ft,plOf(ft,f.k),{fielder:true,act:f.run?'run':'idle',ph:G.clock*11+f.x,hop:f.run?0:hop*(.8+.4*((f.x*7)%1+1)%1)}));
  let hb=null;if(G.hit&&G.state==='hit'){hb=hitBallPos(G.hit);if(hb&&hb.hidden)hb=null;}
  if(hb&&hb.z>18)drawBall(ctx,hb.x,hb.y,hb.z,true);
  drawPitcher(ctx);
  if(hb&&hb.z<=18)drawBall(ctx,hb.x,hb.y,hb.z,true);
  drawZoneStuff(ctx);
  if(G.pchal)drawPchalTarget(ctx);
  drawCall(ctx);
  drawTunnel(ctx);
  drawBatter(ctx);
  drawPitchTrail(ctx);
  drawCatcher(ctx);
  drawReturnBall(ctx);
  /* 觸身球：球從身上彈開、落地滾動 */{const Hb=G.pitch&&G.pitch.hbp;if(Hb&&G.state==='result'){const tt=G.clock-Hb.t0,sx=Hb.side==='R'?1:-1,vx=1.5*sx,vy=1.8,vz=-1.4,T1=(vy+Math.sqrt(vy*vy+2*9.8*Math.max(0,Hb.at.y-.04)))/9.8,a=Hb.at;let x,y,z;if(tt<T1){x=a.x+vx*tt;y=a.y+vy*tt-4.9*tt*tt;z=a.z+vz*tt;}else{const r=Math.min(tt-T1,1.2),f=1-Math.exp(-r*2.2);x=a.x+vx*T1+vx*.5*f;z=a.z+vz*T1+vz*.5*f;y=.04+Math.max(0,.25*Math.sin(Math.min(r,.35)/.35*Math.PI))*Math.exp(-r*3);}if(tt<2.5)drawBall(ctx,x,y,z,false,1.8);}}
  if(G.state==='flight'&&G.pitch&&!G.pitch.gone){const t=G.pitch.clock/G.pitch.T,b=ballPos(G.pitch,Math.min(t,MITT_T));drawBall(ctx,b.x,b.y,b.z,false,1.8,{type:G.pitch.type,clock:G.pitch.clock,bx:G.pitch.bx});}
  /* 黃仁勳彩蛋：紅裙女間諜＋綠色雷射精準瞄準進壘點 */
  if(curBatter()&&curBatter().n==='黃仁勳'&&['aim','meter','wait','windup','flight'].includes(G.state)){
    const mir=batSide()==='R'?1:-1,sx=-2.5*mir,sz=2.2,sp=proj(sx,1.15,sz),shd=proj(sx,1.58,sz);
    const tg=G.pitch?{x:G.pitch.fx,y:G.pitch.fy}:G.pending?{x:G.pending.tx,y:G.pending.ty}:(G.hover||G.aim||{x:0,y:.78});
    const tp=proj(tg.x,tg.y,0);
    if(sp.ok&&tp.ok){
      const s=sp.s;ctx.save();
      ctx.fillStyle='#d7263d';ctx.beginPath();ctx.moveTo(sp.x-.12*s,sp.y-.15*s);ctx.lineTo(sp.x+.12*s,sp.y-.15*s);ctx.lineTo(sp.x+.22*s,sp.y+.45*s);ctx.lineTo(sp.x-.22*s,sp.y+.45*s);ctx.closePath();ctx.fill();
      ctx.fillStyle='#e3b38f';ctx.beginPath();ctx.arc(shd.x,shd.y,.085*s,0,7);ctx.fill();
      ctx.fillStyle='#141418';ctx.beginPath();ctx.arc(shd.x,shd.y-.02*s,.095*s,Math.PI,0);ctx.fill();
      ctx.strokeStyle='rgba(40,255,110,.85)';ctx.lineWidth=2.2;ctx.shadowColor='#28ff6e';ctx.shadowBlur=10;
      ctx.beginPath();ctx.moveTo(sp.x+.1*s*mir,sp.y-.05*s);ctx.lineTo(tp.x,tp.y);ctx.stroke();
      ctx.fillStyle='#28ff6e';ctx.beginPath();ctx.arc(tp.x,tp.y,5,0,7);ctx.fill();
      const ptCode=G.pitch?G.pitch.type:G.pending?G.pending.type:G.pType;
      if(ptCode&&PT[ptCode]){ctx.shadowBlur=0;ctx.font=`700 12px ${FONT}`;ctx.fillStyle='#9ff2b6';ctx.fillText(`間諜密報：${PT[ptCode].name}`,tp.x+10,tp.y-10);}
      ctx.restore();
    }
  }
  /* 川普彩蛋：一壘邊線磚牆 */
  if(G.trumpWall>0){
    const a=clamp(G.trumpWall,0,1),w1=proj(14,0,14),w2=proj(21,0,21),w3=proj(21,2.2,21),w4=proj(14,2.2,14);
    if(w1.ok&&w2.ok){ctx.save();ctx.globalAlpha=a*.9;ctx.fillStyle='#a8382b';ctx.beginPath();ctx.moveTo(w1.x,w1.y);ctx.lineTo(w2.x,w2.y);ctx.lineTo(w3.x,w3.y);ctx.lineTo(w4.x,w4.y);ctx.closePath();ctx.fill();ctx.strokeStyle='#e8d8c8';ctx.lineWidth=1.5;ctx.stroke();ctx.restore();}
  }
  drawSpark(ctx);
  drawHint(ctx);
  if(humanBatting()&&['wait','windup','flight'].includes(G.state))drawPCI(ctx);
  if(humanPitching()&&['aim','meter'].includes(G.state)){drawAim(ctx);drawMeter(ctx);}
}
function runnerLook(q,nx,moving){const dz=nx.z-q.z,dx=proj(nx.x,0,nx.z).x-proj(q.x,0,q.z).x;return {back:moving&&dz>.05,d:moving&&Math.abs(dx)>.3?Math.sign(dx):0};}
const COACH=[{n:'',num:'',spd:50},{n:'',num:'',spd:50}];
function renderWide(){
  const h=G.hit,ft=fld(),bt=bat();updateFielders(h);
  const items=[],t=h&&!h.foul&&h.simEnd?simTime(h):0;
  G.fielders.forEach(f=>{const a=fielderAct(f,h,t);a.fielder=true;a.blend=f;items.push({z:f.z,d:()=>drawActor(ctx,f.x,f.z,ft,plOf(ft,f.k),a)});});
  const hr=h&&h.type==='HR';
  if(h&&!h.foul&&G.moves){G.moves.forEach(m=>{const {p,done}=moverPos(m,t),q=pathPos(p,m.b),nx=pathPos(Math.min(4,p+.05),m.b),moving=!done&&t>=m.t0,L=runnerLook(q,nx,moving);
    const ta=m.t0+(m.b-m.a)*27.4/m.v,slide=!hr&&m.b>=2&&(m.out||m.b>=4||m.b-m.a>=1.5)&&t>ta-.25&&t<ta+.6;
    if(slide&&t<ta+.05){dust(q.x,q.z,L.d||1);if(m.pl&&m.pl.n==='逃逸外勞')burst(q.x,q.z,'rgba(206,150,92,.7)',18,1.5);}
    /* 重播：打者在打擊區揮完棒才起跑，球棒用自己的配色 */let ax=q.x,az=q.z,swO=null;/* 打者跑到一壘：像真的一樣衝過壘包、偏向界外側停下，不會跟一壘手疊在一起 */if(m.bat&&m.b===1&&!hr){const ov=sstep((t-(m.end-.05))/.55);ax+=1.5*ov;az+=.35*ov;}if(m.bat&&G.cam==='replay'){const sd=batSide()==='R'?1:-1,bx=-.9*sd,kb=clamp((t-m.t0)/.3,0,1);ax=lerp(bx,q.x,ease(kb));az=lerp(.1,q.z,ease(kb));
      if(t<m.t0+.05){const k=clamp(t/.28,0,1),an=lerp(Math.PI*.95,-Math.PI*.35,ease(k)),hx=bx+.3*sd,dir=vnorm([Math.cos(an)*sd,.12+.25*(1-k),Math.sin(an)]),bc=kit(bt,true,m.pl).bat;items.push({z:.1-.2,d:()=>drawBat3D(ctx,[hx,1.05,.15],dir,bc)});swO={blend:m,act:'throw',k:.5+.5*k,d:-sd};}}
    /* 全壘打繞壘：繞過一壘舉拳、回到本壘指天或拍手；先回來的跑者在本壘拍手等 */let cel=null;if(hr&&!swO){const vv=hashStr(m.pl.n)%3;if(m.bat&&p>.55&&p<1.25&&vv!==1&&moving)cel={blend:m,act:'run',...L,ph:G.clock*14+m.a,fist:true};else if(done&&m.b>=4)cel={act:m.bat?(vv===1?'clap':'pointsky'):'clap'};}
    const glance=!hr&&moving&&h.L&&Math.hypot(h.L.x,h.L.z)>40&&m.b>1.3&&p>.82&&p<1.25?(()=>{const bp=hitBallPos(h);return bp&&!bp.hidden?[bp.x,bp.y,bp.z]:[h.L.x,1,h.L.z];})():null;/* 繞過一壘時轉頭看一眼外野的球 */
    items.push({z:az,d:()=>drawActor(ctx,ax,az,bt,m.pl,swO?swO:cel?cel:slide?{blend:m,act:headFirst(m.pl)?'dive':'slide',d:L.d||1,alpha:m.out&&done?.45:1}:moving?{blend:m,act:'run',...L,ph:G.clock*14+m.a,lookAt:glance,gear:m.bat?batGear(m.pl,batSide()==='R'?1:-1):null}:{blend:m,act:'idle',alpha:m.out&&done?.45:1})});});}
  else if(G.stealAnim){const sa=G.stealAnim,k=clamp(sa.t/(sa.ok?.92:1.3),0,1);sa.moves.forEach(m=>{const tgt=m.to<0?m.from+2:m.to+1,pp=lerp(m.from+1,tgt,ease(k)),q=pathPos(pp),nx=pathPos(Math.min(4,pp+.05)),L=runnerLook(q,nx,k<1),tA=sa.ok?.92:1.3,slide=sa.t>tA-.22&&sa.t<tA+.7;/* 抵達前就開始滑壘 */
      const pl=m.pl,mjw=pl&&pl.n==='麥可·傑克森';if(slide&&sa.t<1.35&&!mjw){dust(q.x,q.z,L.d||1);if(pl&&pl.n==='逃逸外勞')burst(q.x,q.z,'rgba(206,150,92,.7)',18,1.5);}
      if(mjw){const tA2=sa.ok?.92:1.3,ln=.78*sstep((sa.t-tA2*.9)/.25);
        items.push({z:q.z,d:()=>drawActor(ctx,q.x,q.z,bt,pl,{act:'run',moonwalk:true,still:k>=.97,lean:ln,alpha:m.to<0&&k>=1?.45:1})});
      }else{
        items.push({z:q.z,d:()=>drawActor(ctx,q.x,q.z,bt,pl,slide?{act:headFirst(pl)?'dive':'slide',d:L.d||1,alpha:m.to<0&&k>=1?.45:1}:{act:'run',...L,ph:G.clock*14})});
      }});
    const tb=stealThrow();if(tb)items.push({z:tb.z,d:()=>{if(tb.mode==='fly')drawThrowTrail(ctx,null,sa.t,{...tb,seg:tb.seg});drawBall(ctx,tb.x,tb.y,tb.z,false,2);}});}
  else if(G.d3k){const d=G.d3k,k=clamp((d.t-.05)/1.0,0,1),pp=lerp(0,.98,k),q=pathPos(pp),nx=pathPos(Math.min(4,pp+.05)),L=runnerLook(q,nx,k<1);
    items.push({z:q.z,d:()=>drawActor(ctx,q.x,q.z,bt,d.pl,k<1?{act:'run',...L,ph:G.clock*14}:{act:'idle',alpha:.45})});
    const s={a:{x:.5,z:-2.4},b:{x:FIRST.x,z:FIRST.z},of:false};s.d=Math.hypot(s.b.x-s.a.x,s.b.z-s.a.z);s.ts=.52;s.fl=.3;
    const tb=d.t<.25?{x:.35,y:.05,z:-2.6}:d.t<s.ts?{...gloveOf(G.fielders.find(q2=>q2.k==='C')),y:1.3}:d.t<.82?(()=>{const g=gloveOf(G.fielders.find(q2=>q2.k==='1B'));return {...flyToGlove(s,s.a,(d.t-s.ts)/s.fl,g),mode:'fly',seg:g?{...s,b:{x:g.x,z:g.z}}:s,a:s.a};})():gloveOf(G.fielders.find(q2=>q2.k==='1B'));
    if(tb)items.push({z:tb.z,d:()=>{if(tb.mode==='fly')drawThrowTrail(ctx,null,d.t,tb);drawBall(ctx,tb.x,tb.y,tb.z,false,2);}});
    const D=disp();D.bases.forEach((r,i)=>{if(r){const q2=pathPos(i+1);items.push({z:q2.z,d:()=>drawActor(ctx,q2.x-.8,q2.z,bt,r.pl,{act:'idle'})});}});}
  else{const D=disp(),pa=G.pickAnim,rs=rollState();if(rs)items.push({z:rs.z,d:()=>drawActor(ctx,rs.x,rs.z,bt,curBatter(),{act:rs.act,flip:rs.rot||null})});
    D.bases.forEach((r,i)=>{if(r){if(rs&&i===0&&r.pl===curBatter())return;/* 滾上一壘的打者另外畫 */const q=pathPos(i+1);
      /* 暴傳／投手犯規：壘上跑者直接往下一個壘包跑（三壘跑者回本壘） */if(pa&&pa.kind!=='normal'){const t0=pa.kind==='err'?.3:.15,k=clamp((pa.t-t0)/(pa.kind==='err'?.6:.7),0,1),pp=lerp(i+1,i+2,ease(k)),qq=pathPos(pp),nx=pathPos(Math.min(4,pp+.05)),L=runnerLook(qq,nx,k>0&&k<1),ox=lerp(-.8,0,Math.min(1,k*3));
        items.push({z:qq.z,d:()=>drawActor(ctx,qq.x+(k<1?ox:0),qq.z,bt,r.pl,k>0&&k<1?(pa.kind==='err'?{act:'run',...L,ph:G.clock*14}:{act:'run',...L,ph:G.clock*9}):{act:k>=1?'idle':'lead',ph:G.clock*2.5+i})});return;}
      /* 被牽制的跑者撲回壘包；出局就變半透明 */if(pa&&pa.base===i&&pa.t>.28){const k=clamp((pa.t-.28)/.4,0,1),dv=pa.t<1.1;items.push({z:q.z,d:()=>drawActor(ctx,lerp(q.x-.8,q.x-.15,ease(k)),q.z,bt,r.pl,dv?{act:'dive',d:1,alpha:pa.out&&pa.t>.75?.5:1}:{act:'idle',alpha:pa.out?.45:1})});return;}
      items.push({z:q.z,d:()=>drawActor(ctx,q.x-.8,q.z,bt,r.pl,{act:'lead',ph:G.clock*2.5+i})});}});
    if(h&&!h.foul)items.push({z:-.5,d:()=>drawActor(ctx,.9,.3,bt,curBatter(),{act:'idle'})});
    if(G.pickAnim){const tb=pickThrow();if(tb)items.push({z:tb.z,d:()=>{if(tb.mode==='fly')drawThrowTrail(ctx,null,G.pickAnim.t,{...tb,seg:tb.seg});drawBall(ctx,tb.x,tb.y,tb.z,false,2);}});}}
  if(h&&!h.foul){const b=h.simEnd?hitBallPos(h):{x:0,y:1,z:1};if(b&&!b.hidden){if(b.mode){items.push({z:b.z-.3,d:()=>{if(b.mode==='fly')drawThrowTrail(ctx,h,t,b);drawBall(ctx,b.x,b.y,b.z,false,2);}});}else items.push({z:b.z-.5,d:()=>drawBall(ctx,b.x,b.y,b.z,!b.held,b.held?1.6:2.6)});}
    if(b&&b.hidden&&hr){if(h.landAt==null){h.landAt=G.clock;const q=proj(b.x,b.y,b.z);for(let i=0;i<18;i++){const a=i/18*Math.PI*2,v=rnd(40,90);G.fx.push({x:q.x,y:q.y,vx:Math.cos(a)*v,vy:Math.sin(a)*v-30,t:0,life:.8,c:i%2?'#f5c518':'#ffffff',r:2});}}
      const a=G.clock-h.landAt;if(a<.9)items.push({z:-999,d:()=>{const q=proj(b.x,b.y,b.z);ctx.strokeStyle=`rgba(245,197,24,${1-a/.9})`;ctx.lineWidth=3;ctx.beginPath();ctx.arc(q.x,q.y,6+a*46,0,7);ctx.stroke();ctx.fillStyle=`rgba(255,255,255,${.8*(1-a/.9)})`;ctx.beginPath();ctx.arc(q.x,q.y,5*(1-a/.9)+1,0,7);ctx.fill();}});}
    if(!h.ground&&h.simEnd){const c0=h.clock,pts=[],tEnd=Math.min(t,h.T);for(let i=0;i<=24;i++){h.clock=(tEnd*i/24)/h.simEnd*h.anim;const p=hitBallPos(h);if(p&&!p.hidden)pts.push(proj(p.x,p.y,p.z));}h.clock=c0;glowLine(ctx,pts,2.2,.85);}}
  if(hr&&G.moves&&G.state!=='decide'){const bm=G.moves.find(m=>m.bat);if(bm&&moverPos(bm,t).p>3.2){const od=onDeck();items.push({z:-1.3,d:()=>drawActor(ctx,1.3,-1.3,bt,od,{act:'hi5'})});}}
  /* 一、三壘指導員站在指導區內 */if(!isDerby()&&G.cam!=='replay')for(const sgn of[-1,1]){const cx=sgn*21.95,cz=14.66,pl=COACH[sgn>0?1:0];items.push({z:cz,d:()=>drawActor(ctx,cx,cz,bt,pl,{act:'idle',coach:true})});}
  /* 墜機彈坑：貼在地面最底層（野手站在上面），這個半局都留著 */
  {const KC=G.kobeCrater;if(KC&&KC.st===G.inning+'-'+G.half)items.push({z:1e6,d:()=>{const cp=proj(KC.x,0,KC.z);if(!cp.ok)return;ctx.save();const gr=ctx.createRadialGradient(cp.x,cp.y,0,cp.x,cp.y,3.4*cp.s);gr.addColorStop(0,'rgba(10,10,12,.9)');gr.addColorStop(.7,'rgba(40,30,24,.75)');gr.addColorStop(1,'rgba(60,45,30,0)');ctx.fillStyle=gr;ctx.beginPath();ctx.ellipse(cp.x,cp.y,3.4*cp.s,1.5*cp.s,0,0,7);ctx.fill();ctx.restore();}});}
  items.sort((a,b)=>b.z-a.z).forEach(i=>i.d());
  if(h&&h.kobeChopper){
    const u=clamp(t/h.T,0,1);
    if(G.kobeFog>0){ctx.save();ctx.fillStyle=`rgba(205,215,230,${Math.min(.52,G.kobeFog*.25)})`;ctx.fillRect(0,0,W,H*.68);ctx.restore();}
    if(u<.92&&h.L){
      const hx=lerp(h.L.x-28,h.L.x,u),hy=lerp(24,3,u),hz=lerp(h.L.z+18,h.L.z,u),hp=proj(hx,hy,hz);
      if(hp.ok){const s=hp.s;ctx.save();ctx.fillStyle='#1f242e';ctx.beginPath();ctx.ellipse(hp.x,hp.y,1.4*s,.55*s,0,0,7);ctx.fill();
        const rw=Math.cos(G.clock*45)*2.4*s;ctx.strokeStyle='#dfe6f0';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(hp.x-rw,hp.y-.6*s);ctx.lineTo(hp.x+rw,hp.y-.6*s);ctx.stroke();ctx.restore();}
    }
  }
  if(h&&h.type==='HR'&&h.simEnd){const b=hitBallPos(h);if(b&&b.blackhole&&b.bhPos){const bp=proj(b.bhPos.x,b.bhPos.y,b.bhPos.z);if(bp.ok){const r=Math.max(14,1.8*bp.s);ctx.save();ctx.strokeStyle='#34e0e6';ctx.lineWidth=3;ctx.beginPath();ctx.arc(bp.x,bp.y,r*1.5,G.clock*6,G.clock*6+4.5);ctx.stroke();ctx.fillStyle='#05060a';ctx.beginPath();ctx.arc(bp.x,bp.y,r,0,7);ctx.fill();ctx.restore();}}}
  if(h&&!h.foul&&h.type!=='HR'&&h.L&&G.state!=='decide'&&h.simEnd){const L=proj(h.L.x,0,h.L.z),k=clamp(t/h.T,0,1);if(k<1){ctx.lineWidth=2;ctx.strokeStyle='rgba(155,231,233,.9)';ctx.beginPath();ctx.ellipse(L.x,L.y,10*(1.5-k),5*(1.5-k),0,0,7);ctx.stroke();}}
}

/* ================= 音效 ================= */
const SND={ac:null,on:!SET.mute,buf:null,hum:null,master:null,
 init(){if(this.ac)return;try{const A=window.AudioContext||window.webkitAudioContext;if(!A)return;this.ac=new A();this.master=this.ac.createGain();this.master.gain.value=SET.vol;this.master.connect(this.ac.destination);
   const n=this.ac.sampleRate*2;this.buf=this.ac.createBuffer(1,n,this.ac.sampleRate);const d=this.buf.getChannelData(0);for(let i=0;i<n;i++)d[i]=Math.random()*2-1;this.startHum();}catch(e){this.ac=null;}},
 setVol(v){SET.vol=v;saveSet();if(this.master)this.master.gain.value=v;},
 noise(dur,freq,q,gain,type='bandpass',attack=.002,delay=0){if(!this.ac||!this.on)return;const t=this.ac.currentTime+delay,s=this.ac.createBufferSource();s.buffer=this.buf;s.loop=true;/* 雜訊緩衝只有 2 秒：循環播放，長歡呼不會中途斷掉 */const f=this.ac.createBiquadFilter();f.type=type;f.frequency.value=freq;f.Q.value=q;const gn=this.ac.createGain();gn.gain.setValueAtTime(0,t);gn.gain.linearRampToValueAtTime(gain,t+attack);gn.gain.exponentialRampToValueAtTime(.0001,t+dur);s.connect(f);f.connect(gn);gn.connect(this.master);s.start(t,Math.random());s.stop(t+dur+.05);},
 tone(freq,dur,gain,type='sine',delay=0,slide=0){if(!this.ac||!this.on)return;const t=this.ac.currentTime+delay,o=this.ac.createOscillator(),gn=this.ac.createGain();o.type=type;o.frequency.setValueAtTime(freq,t);if(slide)o.frequency.linearRampToValueAtTime(freq+slide,t+dur);gn.gain.setValueAtTime(0,t);gn.gain.linearRampToValueAtTime(gain,t+.015);gn.gain.exponentialRampToValueAtTime(.0001,t+dur);o.connect(gn);gn.connect(this.master);o.start(t);o.stop(t+dur+.05);},
 crack(p,solid){if(solid){this.noise(.12,1500,1,.9*p);this.tone(140,.1,.5*p);this.noise(.05,5200,2,.3*p);}else{this.noise(.05,4200,2.5,.55*p);this.noise(.03,2500,2,.2*p);}},
 pop(){this.noise(.09,500,1,.8,'lowpass');this.tone(90,.07,.3);},
 pop2(){this.noise(.25,900,.8,.3,'bandpass',.005);this.tone(rnd(500,900),.3,.06,'triangle',0,-300);},
 clap(){for(let i=0;i<3;i++)this.noise(.06,1600,1.5,.25,'bandpass',.002,i*.28);},
 cue(kind){if(SET.voice)return;if(kind==='strike'){this.noise(.05,1300,6,.22,'bandpass');this.tone(520,.16,.07,'sine',0,-60);}else if(kind==='ball'){this.noise(.04,800,5,.14,'bandpass');this.tone(300,.14,.05,'sine');}else if(kind==='out'){this.noise(.06,1100,6,.22,'bandpass');this.tone(392,.18,.07,'sine');this.noise(.06,900,6,.2,'bandpass',.002,.16);this.tone(294,.24,.07,'sine',.16);}},
 broken(){this.noise(.18,3200,1.2,.8);this.noise(.12,900,1,.5,'bandpass',.002,.03);this.tone(180,.08,.25,'triangle',0,-80);},
 thud(){this.noise(.25,180,.8,.9,'lowpass');this.tone(55,.25,.5);},
 oh(){this.noise(1.1,600,.7,.35,'bandpass',.15);this.tone(220,.9,.05,'sine',.1,-60);},
 clap1(){this.noise(.05,1500,1.4,.22,'bandpass');},
 organ(){[392,523,659,784,0,659,784].forEach((f,i)=>{if(!f)return;const d=i===6?.55:.14,t=i<4?i*.16:i===5?.8:.98;this.tone(f,d,.06,'triangle',t);this.tone(f*2,d,.025,'sine',t);});},
 drums(){[0,.22,.44,.88,1.1,1.32].forEach(t=>{this.noise(.12,120,1,.7,'lowpass',.002,t);this.tone(70,.12,.3,'sine',t);});[[523,.0],[659,.22],[784,.44],[659,.88],[784,1.1],[1046,1.32]].forEach(([f,t])=>{this.tone(f,.16,.035,'sawtooth',t);this.tone(f,.16,.05,'triangle',t);});},
 closer(){[110,110,131,98].forEach((f,i)=>{this.tone(f,.5,.18,'sawtooth',i*.45);this.tone(f*2,.5,.05,'triangle',i*.45);});this.noise(1.6,200,.6,.4,'lowpass',.3,.2);},
 setTension(l){if(this.hum&&this.on)this.rampHum(.035*(1+.7*l));},
 cheer(lv,dur){this.noise(dur,900,.6,.35*lv,'bandpass',.25);this.noise(dur*.8,1800,.8,.15*lv,'bandpass',.3);},
 horn(){[262,330,392,523].forEach((f,i)=>{this.tone(f,.5,.08,'triangle',.2+i*.12);});this.tone(523,1,.07,'triangle',.75);},
 /* 觀眾底噪：兩層長度不同（7.3 秒、11.9 秒）的人聲感噪音，帶緩慢起伏，疊起來不會聽到固定 2 秒的循環 */
 startHum(){if(!this.ac)return;const ac=this.ac,g=ac.createGain();g.gain.value=this.on?.035:0;g.connect(this.master);
   [[7.3,650,.5],[11.9,1100,.35]].forEach(([len,fq,amp],li)=>{const n=Math.floor(ac.sampleRate*len),b=ac.createBuffer(1,n,ac.sampleRate),d=b.getChannelData(0);let last=0;const ph=Math.random()*6;
     for(let i=0;i<n;i++){const t=i/ac.sampleRate,env=.65+.2*Math.sin(t*2*Math.PI*(2+li)/len+ph)+.15*Math.sin(t*2*Math.PI*(5+li*2)/len);last=last*.6+(Math.random()*2-1)*.4;d[i]=last*env;}
     const fade=Math.floor(ac.sampleRate*.25);for(let i=0;i<fade;i++){const k=i/fade;d[i]=d[i]*k+d[n-fade+i]*(1-k);}
     const s=ac.createBufferSource();s.buffer=b;s.loop=true;const f=ac.createBiquadFilter();f.type='bandpass';f.frequency.value=fq;f.Q.value=.45;const gl=ac.createGain();gl.gain.value=amp*1.6;s.connect(f);f.connect(gl);gl.connect(g);s.start(0,Math.random()*len);});
   this.hum=g;},
 rampHum(v){if(!this.hum)return;const t=this.ac.currentTime;this.hum.gain.cancelScheduledValues(t);this.hum.gain.setValueAtTime(this.hum.gain.value,t);this.hum.gain.setTargetAtTime(v,t,.25);},
 toggle(){this.on=!this.on;SET.mute=!this.on;saveSet();if(this.hum)this.rampHum(this.on?.035:0);
   /* 靜音要連正在播的歡呼、號角一起切掉 */if(this.master){const t=this.ac.currentTime;this.master.gain.cancelScheduledValues(t);this.master.gain.setValueAtTime(this.master.gain.value,t);this.master.gain.setTargetAtTime(this.on?SET.vol:0,t,.03);}},
 resume(){if(this.ac&&this.ac.state==='suspended')this.ac.resume().catch(()=>{});},
};
/* 主審：預設用短音效；開啟語音時才用瀏覽器朗讀 */
function say(t){
  const k=/三振|出局|雙殺/.test(t)?'out':/好球/.test(t)?'strike':/壞球|觸身/.test(t)?'ball':'';if(k)SND.cue(k);
  if(!SET.voice||!SND.on||!window.speechSynthesis)return;try{const u=new SpeechSynthesisUtterance(t);u.lang='zh-TW';u.rate=1.25;u.volume=SET.vol;speechSynthesis.cancel();speechSynthesis.speak(u);}catch(e){}
}

/* ================= 控制列 ================= */
const INPUT={touch:!!(window.matchMedia&&matchMedia('(pointer: coarse)').matches)};
let fitQ=false;function fitCheck(){fitQ=false;const ch=$('#controls').offsetHeight;document.documentElement.style.setProperty('--ctrlH',ch+'px');CTRL_H=Math.max(0,H-(window.innerHeight-ch));$('#tac').style.bottom=(ch+8)+'px';}
function updateControls(){
  if(!fitQ){fitQ=true;requestAnimationFrame(fitCheck);}
  const hint=$('#hint'),pp=$('#pitchPanel'),bp=$('#batPanel');
  if(!G){hint.innerHTML='請在選單中設定比賽。';pp.style.display='none';bp.style.display='none';$('#bTac').disabled=true;return;}
  const hb=humanBatting(),hp=humanPitching()&&!isDerby(),aiming=hp&&['aim','meter'].includes(G.state),bl=blindPitch(),dz=isDerby();
  const who=G.pvp?(G.half===0?'P1':'P2'):'你',whoF=G.pvp?(G.half===0?'P2':'P1'):'你';
  pp.style.display=aiming?'flex':'none';$('#pitchBtns').style.display=bl?'none':'flex';$('#bCancel').style.display=bl||G.state!=='meter'?'none':'';
  bp.style.display=hb&&!(aiming&&!G.pvp)&&!['over','decide'].includes(G.state)?'flex':'none';
  /* 觸控按鈕：揮棒只在等球、投手動作、球飛行中出現；投球確認鈕在瞄好位置後出現 */{const tacO=$('#tac').classList.contains('show'),ovO=$('#overlay').classList.contains('show'),swV=INPUT.touch&&hb&&['wait','windup','flight'].includes(G.state)&&!tacO&&!ovO&&!G.paused;
    $('#swingBtn').style.display=swV?'block':'none';const subV=swV&&!G.bunt&&!(dz&&!G.derby.bp);$('#swPow').style.display=$('#swCon').style.display=subV?'block':'none';$('#swPow').classList.toggle('on',G.swMode==='power');$('#swCon').classList.toggle('on',G.swMode==='contact');
    const pgV=INPUT.touch&&hp&&!bl&&!tacO&&!ovO&&!G.paused&&(G.state==='meter'||(G.state==='aim'&&G.aimReady));const pg=$('#pitchGo');pg.style.display=pgV?'block':'none';pg.classList.toggle('meter',G.state==='meter');pg.textContent=G.state==='meter'?'停！':'投球';
    const pz=$('#padZone');if(pz)pz.innerHTML=hp&&['aim','meter'].includes(G.state)?(G.state==='meter'?'點這裡停住控球條':'在這裡拖曳<br>選擇進壘點'):hb?'在這裡拖曳<br>移動準心':'';}
  $('#bRe').style.display=isDerby()?'':'none';
  $('#bBpEnd').style.display=isDerby()&&G.derby.bp&&!G.over?'':'none';/* 打擊練習：滑鼠／手機也能結束 */
  $('#bTun').style.display=isDerby()||G.pchal?'none':'';$('#bTun').disabled=G.cam!=='catcher'||['flight','hit'].includes(G.state);
  {const cc=canChallenge();$('#bChal').style.display=cc?'':'none';if(cc)$('#bChal').innerHTML=`挑戰 V（剩 ${G.chal[G.chalOK.ti]}）`;}
  $('#bCall').style.display=$('#bCallNew').style.display=SET.catcher&&!G.pvp&&!bl?'':'none';
  $('#bFull').classList.toggle('on',!!(G&&G.fullNext));$('#bFull').style.display='';$('#bFull').innerHTML=`全力<small>${bl?'Y':'Shift'}</small>`;
  $('#bMode').innerHTML=`${{normal:'一般',power:'強振',contact:'巧打'}[G.swMode]}<small>${blindPitch()?'M':'X'}</small>`;$('#bMode').classList.toggle('on',G.swMode!=='normal');
  /* 戰術選單 */
  $('#thBat').style.display=$('#tacBat').style.display=hb&&(!dz||G.derby.bp)?'':'none';$('#thPit').style.display=$('#tacPit').style.display=hp?'':'none';
  $('#bTac').disabled=(dz&&!G.derby.bp)||!!G.pchal||!(hb||hp)||['over','decide','hit'].includes(G.state);
  {const q=$('#bGuessQ');q.style.display=INPUT.touch&&hb&&!dz?'':'none';q.textContent=G.guess==='fast'?'猜直球':G.guess==='brk'?'猜變化':'不猜';q.classList.toggle('on',!!G.guess);q.disabled=!!G.released;}
  $('#bGuess').innerHTML=`猜球：${G.guess==='fast'?'直球系':G.guess==='brk'?'變化球':'不猜'}<small>G</small>`;$('#bGuess').classList.toggle('on',!!G.guess);$('#bGuess').disabled=!!G.released;
  $('#bBunt').classList.toggle('on',!!G.bunt);$('#bBunt').disabled=!!G.released&&!(G.bunt&&G.state==='flight');$('#bBunt').innerHTML=G.released&&G.bunt?'收棒<small>B</small>':'短打<small>B</small>';
  $('#bSteal').disabled=!(canSteal()&&!G.released&&!G.steal&&['wait','windup','aim','meter','handoff'].includes(G.state));
  $('#bLead').disabled=!(G.bases.some(Boolean)&&!G.released);$('#bLead').classList.toggle('on',!!G.lead);
  $('#bBench').disabled=!(hb&&!G.released&&bat().bench.some(p=>!p.used));
  $('#bPen').disabled=!(hp&&G.state==='aim');$('#bIBB').disabled=!(hp&&G.state==='aim');$('#bPick').disabled=!(hp&&G.state==='aim'&&pickoffTarget()>=0);
  $('#bAlign').disabled=!(hp&&G.state==='aim');$('#bAlign').innerHTML=`佈陣：${ALIGN[G.align[1-G.half]]}<small>L</small>`;$('#bHot').classList.toggle('on',SET.hot);$('#bZone').classList.toggle('on',SET.zone);
  $('#bBox').disabled=['hit','decide'].includes(G.state)||!!G.stealAnim||!!G.pickAnim||dz||!!G.pchal;/* 投手挑戰沒有記分板 */
  $('#bPause').textContent=G.paused?'繼續':'暫停';
  if(dz)hint.innerHTML=G.derby.bp?`<b>打擊練習</b>｜想練多久就練多久，右鍵或 X 切換強振，按「結束練習」或 Esc 看結算`:`<b>全壘打大賽</b>｜圈心對在球下方才打得出飛球，X 切換強振`;
  else if(G.state==='decide')hint.innerHTML=`<b>關鍵判斷</b>｜按 1 或 2 決定`;
  else if(aiming&&bl)hint.innerHTML=`<b>${whoF}投球</b>｜1-${curPitcher().ars.length} 球種、QWE/ASD/ZXC 位置（Shift 好球帶外）、按住 F 半秒放開`;
  else if(G.state==='aim'&&hp)hint.innerHTML=`<b>${whoF}投球</b>｜${INPUT.touch?'選球種，拖曳瞄準（準心在指尖上方），再按「投球」':'選球種，在畫面上按住預覽、放開決定位置'}`;
  else if(G.state==='meter'&&hp)hint.innerHTML=`<b>控球</b>｜在中央停下（點畫面或空白鍵），Esc 取消`;
  else if(hb)hint.innerHTML=`<b>${who}打擊</b>｜出手後看青色圈，${INPUT.touch?'拖曳移動準心，按「揮棒」鈕或雙指點畫面揮棒':'移動準心、按 J／左鍵揮棒'}；圈心對球下方打飛球`;
  else hint.innerHTML=`${bat().def.name} 打擊中…`;
}
let tacWas=false;
function openTac(){if(!G||$('#bTac').disabled||G.over)return;tacWas=G.paused;G.paused=true;$('#tac').classList.add('show');updateControls();}
function closeTac(){if(!$('#tac').classList.contains('show'))return;$('#tac').classList.remove('show');if(G)G.paused=tacWas;updateControls();}
function buildPitchButtons(){
  const p=curPitcher(),box=$('#pitchBtns'),fat=fatigue(p);
  box.innerHTML=p.ars.map(([t,v],i)=>`<button data-pt="${t}" class="${t===G.pType?'sel':''}">${i+1}. ${PT[t].s}<small>${Math.round(v*(1-fat*.03))}</small></button>`).join('');
  box.querySelectorAll('button').forEach(b=>b.onclick=e=>{e.stopPropagation();if(G.state!=='aim'&&G.state!=='meter')return;G.pType=b.dataset.pt;buildPitchButtons();});
}
function aimClick(x,y){if(G.state!=='aim')return;G.aim={x:clamp(x,-.75,.75),y:clamp(y,.05,1.7)};G.state='meter';G.meter={v:0,dir:1};G.hold=null;if(!SET.pmeter&&!blindPitch()){stopMeter(Math.min(.8,Math.abs(gauss())*.16));return;}updateControls();}
function cancelAim(){if(G&&G.state==='meter'){G.state='aim';G.hold=null;updateControls();}}
function stopMeter(offOverride){
  if(G.state!=='meter')return;
  const p=curPitcher(),ars=p.ars.find(a=>a[0]===G.pType)||p.ars[0],off=offOverride!=null?offOverride:Math.abs(G.meter.v-.5)*2;
  const sd=(.03+(100-p.ctl)*.0012)*(.5+off*1.8)*(1+fatigue(p))*(followsCall()?.85:1)*(p.calm>0?.85:1);
  let tx=G.aim.x,ty=G.aim.y;
  if(off>.85&&Math.random()<.5){tx*=.3;ty=lerp(ty,zMid()+.05,.7);/* 紅中高度跟著打者身高 */if(!G.pvp)bigText('失投！','球往正中間跑了','#ff7a7a',1);}
  const full=!!(G.fullNext||(keys.Shift&&!blindPitch()));G.fullNext=false;
  G.pending={pitcher:p,type:ars[0],vel:ars[1]+(full?(FASTB.has(ars[0])?4:2):0),tx,ty,sd:sd*(full?1.15:1),dv:(1-off*2)*1.5,ds:(1.05-off*.15)*(full?1.04:1),full};G.hold=null;
  if(humanBatting()&&!blindPitch()){G.big=null;G.state='handoff';updateControls();showHandoff();}
  else startWindup();
}
function showHandoff(){
  const who=G.half===0?'P1':'P2';
  /* 對坐快速交接：輕量遮罩，對面的人點一下就開始；字上下各一份，兩邊都看得懂 */if(SET.pvpQuick){const t=`換 ${who} 打擊<small>點畫面任何地方開始${canSteal()?'｜要盜壘先點下面的按鈕':''}</small>`;$('#hlTop').innerHTML=t;$('#hlBot').innerHTML=t+(canSteal()?'<button class="opt" id="hlst" style="margin-top:10px">盜壘</button>':'');$('#handoffLite').classList.add('show');if($('#hlst'))$('#hlst').onclick=e=>{e.stopPropagation();humanSteal();$('#hlst').disabled=true;};return;}
  showOverlay(`<div class="panel" style="max-width:480px;text-align:center"><h1>換 <span>${who}</span> 打擊</h1>
  <p class="tag" style="margin-top:8px">投手已經決定好球路，請把畫面交給打者。<br>${canSteal()?'打者可以先按「盜壘」再開始。<br>':''}（在選單把雙人投球方式改成「鍵盤盲選」就不用每球交接）</p>
  <div class="row" style="justify-content:center">${canSteal()?'<button class="opt" id="hst">盜壘</button>':''}</div>
  <button class="go" id="hgo">開始投球</button></div>`);
  $('#hgo').onclick=()=>startWindup();if($('#hst'))$('#hst').onclick=()=>{humanSteal();$('#hst').disabled=true;};
}
function blindAim(k,shift){
  const cols={q:0,w:1,e:2,a:0,s:1,d:2,z:0,x:1,c:2},rows={q:0,w:0,e:0,a:1,s:1,d:1,z:2,x:2,c:2};
  if(!(k in cols))return false;
  const cx=[-.144,0,.144][cols[k]],cy=[.968,.765,.562][rows[k]];
  let x=cx,y=cy;if(shift){x+=Math.sign(cx)*.17;y+=rows[k]===0?.17:rows[k]===2?-.17:0;}
  aimClick(x,zy(y));return true;
}
function skipResult(){if(!G||G.paused||G.abs)return false;
  /* 電腦正準備挑戰、或玩家剛出現挑戰機會時，不讓連點把它吃掉 */if(G.aiChal||(canChallenge()&&(G.resAge||0)<1))return false;
  if(G.replay){endReplay();G.timer=Math.min(G.timer,.25);return true;}if(G.state==='result'&&!(G.stealAnim&&G.stealAnim.t<1.3)&&!(G.pickAnim&&G.pickAnim.t<.9)&&!G.d3k){G.timer=Math.min(G.timer,.1);return true;}if(G.state==='banner'){G.timer=Math.min(G.timer,.1);return true;}return false;}
function togglePause(){if(!G||G.state==='over'||$('#overlay').classList.contains('show'))return;if($('#tac').classList.contains('show')){closeTac();return;}G.paused=!G.paused;updateControls();}

/* ================= 輸入 ================= */
function evPos(e){const r=cv.getBoundingClientRect();let x=(e.clientX-r.left)*(W/r.width),y=(e.clientY-r.top)*(H/r.height);const z=tzZoom();if(z>1.0001){const c=tzCenter();x=c.x+(x-c.x)/z;y=c.y+(y-c.y)/z;}return {x,y};}
function toZone(p){const c=CAMS.catcher,u=(p.x-c.cx)/c.F,v=(c.cy-p.y)/c.F,D=-c.z,zc=D/(c.cs+c.sn*v),dy=(-D*c.sn+v*zc)/c.cs;return {x:u*zc,y:c.y+dy};}
let drag=null,aimDrag=false,touchCount=0;const cvTouches=new Set();
cv.addEventListener('contextmenu',e=>{e.preventDefault();if(!G||G.paused)return;
  if(humanBatting()&&!isDerby()||(isDerby()&&G.derby.bp)){if(G.swing&&G.state==='flight'){humanCheck();return;}if(G.swing||G.bunt)return;if(G.state==='flight'&&G.pitch&&G.pitch.clock>G.pitch.T-.45)return;G.swMode=G.swMode==='power'?'normal':'power';G.swPrev=null;(G.swPref=G.swPref||['normal','normal'])[G.half]=G.swMode;bigText(G.swMode==='power'?'強振':'一般揮棒','',G.swMode==='power'?'#ff8a7a':'#f5c518',.6);updateControls();return;}
  cancelAim();});
cv.addEventListener('pointerdown',e=>{
  SND.init();if(e.pointerType==='touch'){cvTouches.add(e.pointerId);touchCount=cvTouches.size;if(!document.body.classList.contains('touch'))enableTouch();}
  if(!G||G.paused||e.button===2)return;const p=evPos(e),z=toZone(p);if(skipResult())return;
  /* 點比分條的壘包圖示：點一下盜壘、長按切換大離壘 */
  {const D=G._hudDia;if(D&&humanBatting()&&!isDerby()&&!G.released&&G.bases.some(Boolean)&&p.x>=D.x&&p.x<=D.x+D.w&&p.y>=D.y&&p.y<=D.y+D.h){const pr={id:e.pointerId,done:false};pr.tm=setTimeout(()=>{if(G&&G._diaPress===pr&&!pr.done){pr.done=true;toggleLead();bigText(G.lead?'大離壘':'取消大離壘','',G.lead?'#ffd23f':'#fff',.7);}},450);G._diaPress=pr;return;}}
  if(humanPitching()&&['aim','meter'].includes(G.state)&&!blindPitch()&&!isDerby()){
    if(G.state==='aim'){/* 直接點捕手暗號圈／暗號框就套用 */if(hitCall(p)){applyCall();if(e.pointerType!=='mouse'){G.aimReady=true;updateControls();}return;}
      aimDrag=true;const zz=e.pointerType==='mouse'?z:toZone({x:p.x,y:p.y-AIM_OFF});G.hover={x:clamp(zz.x,-.75,.75),y:clamp(zz.y,.05,1.7)};}
    else stopMeter();
    return;
  }
  if(humanBatting()){
    if(e.pointerType==='mouse'){G.pciT=clampReach(z.x,z.y);humanSwing();}
    else if(touchCount>=2&&SET.twoFinger!==false)humanSwing();/* 雙指點畫面揮棒（可在設定關掉） */
    else drag={sx:p.x,sy:p.y,px:G.pciT.x,py:G.pciT.y,t:performance.now(),moved:false};
  }
});
cv.addEventListener('pointermove',e=>{
  if(!G)return;const p=evPos(e),z=toZone(p);
  if(humanPitching()&&G.state==='aim'&&!blindPitch()&&(e.pointerType==='mouse'||aimDrag)){const zz=e.pointerType==='mouse'?z:toZone({x:p.x,y:p.y-AIM_OFF});G.hover={x:clamp(zz.x,-.75,.75),y:clamp(zz.y,.05,1.7)};}
  if(humanBatting()){
    if(e.pointerType==='mouse')G.pciT=clampReach(z.x,z.y);
    else if(drag){const dx=p.x-drag.sx,dy=p.y-drag.sy;if(Math.hypot(dx,dy)>8)drag.moved=true;G.pciT=clampReach(drag.px+dx/S0*1.2*(SET.tsens||1),drag.py-dy/S0*1.2*(SET.tsens||1));}
  }
});
window.addEventListener('pointerup',e=>{
  /* 只計算在畫布上按下的手指，按揮棒鈕的那隻手放開不會影響 */if(e.pointerType==='touch'){cvTouches.delete(e.pointerId);touchCount=cvTouches.size;}
  /* 拖曳預覽：只有在畫布上用左鍵（或手指）放開才鎖定，移出畫布或按右鍵就取消 */
  if(G&&G._diaPress&&G._diaPress.id===e.pointerId){const pr=G._diaPress;G._diaPress=null;clearTimeout(pr.tm);if(!pr.done){if(canSteal()&&!G.released&&!G.steal)humanSteal();else G.toast={t:'現在不能盜壘',age:0};}return;}
  /* 觸控投球：放開手指只是停在那裡，按「投球」才開始控球條 */if(aimDrag&&G&&G.state==='aim'&&G.hover&&e.pointerType==='touch'){aimDrag=false;G.aimReady=true;updateControls();return;}
  if(aimDrag&&G&&G.state==='aim'&&G.hover){aimDrag=false;const r=cv.getBoundingClientRect(),inside=e.clientX>=r.left&&e.clientX<=r.right&&e.clientY>=r.top&&e.clientY<=r.bottom;if(inside&&e.button===0)aimClick(G.hover.x,G.hover.y);return;}
  aimDrag=false;
  drag=null;
});
window.addEventListener('pointercancel',e=>{drag=null;aimDrag=false;cvTouches.delete(e.pointerId);touchCount=cvTouches.size;});
cv.addEventListener('contextmenu',e=>{if(aimDrag){aimDrag=false;e.preventDefault();}});
/* 觸控模式：開檔時偵測到，或之後第一次用手指點畫布（iPad 外接鍵盤、混合裝置）都走同一個入口 */
function applyHand(){document.body.classList.toggle('hand-L',SET.hand==='L');}
function enableTouch(){INPUT.touch=true;const b=document.body;if(b.classList.contains('touch'))return;b.classList.add('touch');b.appendChild($('#swingBtn'));applyHand();try{resize();}catch(e){}updateControls();}
if(INPUT.touch)enableTouch();
function rip(el){el.classList.remove('rip');void el.offsetWidth;el.classList.add('rip');}
/* 揮棒副鈕：飛行中按＝直接用該模式揮棒；投球前按＝切換模式（再按一次回一般） */
function subSwing(m){if(!G||G.paused)return;SND.init();if(G.state==='flight'&&!G.swing&&humanBatting()){humanSwing(m);return;}if(!humanBatting()||G.released||G.bunt)return;G.swMode=G.swMode===m?'normal':m;G.swPrev=null;(G.swPref=G.swPref||['normal','normal'])[G.half]=G.swMode;updateControls();}
$('#swPow').addEventListener('pointerdown',e=>{e.preventDefault();e.stopPropagation();subSwing('power');});
$('#swCon').addEventListener('pointerdown',e=>{e.preventDefault();e.stopPropagation();subSwing('contact');});
$('#pitchGo').addEventListener('pointerdown',e=>{e.preventDefault();e.stopPropagation();SND.init();if(!G||G.paused||!humanPitching())return;rip($('#pitchGo'));if(G.state==='aim'){const a=G.hover||G.aim;aimClick(a.x,a.y);}else if(G.state==='meter')stopMeter();});
/* 直屏觸控盤：像觸控板一樣相對移動準心（打擊）或進壘點（投球） */
(()=>{const pad=$('#pad');let st=null;
  pad.addEventListener('pointerdown',e=>{e.preventDefault();SND.init();if(!G||G.paused)return;if(skipResult())return;if(humanPitching()&&G.state==='meter'&&!blindPitch()){stopMeter();return;}
    st={x:e.clientX,y:e.clientY,id:e.pointerId,pc:{...G.pciT},hv:{...(G.hover||G.aim||{x:0,y:.8})},moved:false};try{pad.setPointerCapture(e.pointerId);}catch(_){}});
  pad.addEventListener('pointermove',e=>{if(!st||e.pointerId!==st.id||!G)return;const k=1.6*(SET.tsens||1)/S0,dx=(e.clientX-st.x)*k,dy=(e.clientY-st.y)*k;if(Math.hypot(e.clientX-st.x,e.clientY-st.y)>6)st.moved=true;
    if(humanBatting())G.pciT=clampReach(st.pc.x+dx,st.pc.y-dy);else if(humanPitching()&&G.state==='aim'&&!blindPitch())G.hover={x:clamp(st.hv.x+dx,-.75,.75),y:clamp(st.hv.y-dy,.05,1.7)};});
  const end=e=>{if(!st||e.pointerId!==st.id)return;if(G&&st.moved&&humanPitching()&&G.state==='aim'&&!blindPitch()){G.aimReady=true;updateControls();}st=null;};
  pad.addEventListener('pointerup',end);pad.addEventListener('pointercancel',end);})();
/* 雙人對坐快速交接：點畫面任何地方就開始 */
$('#handoffLite').addEventListener('pointerdown',e=>{if(e.target.closest('button'))return;e.preventDefault();$('#handoffLite').classList.remove('show');if(G&&G.state==='handoff')startWindup();});
$('#swingBtn').addEventListener('pointerdown',e=>{e.preventDefault();e.stopPropagation();SND.init();rip($('#swingBtn'));if(G&&G.swing&&G.state==='flight')humanCheck();else humanSwing();});
/* 選項：按住揮棒、放開就收棒 */$('#swingBtn').addEventListener('pointerup',e=>{if(SET.holdCheck&&G&&G.swing&&G.state==='flight')humanCheck();});
/* 切分頁或手機休眠後 AudioContext 會被暫停：回來時、或任何點擊時恢復 */
document.addEventListener('visibilitychange',()=>{if(!document.hidden){SND.resume();return;}/* 切出 App、鎖屏：比賽自動暫停 */if(G&&!G.paused&&!G.over&&G.state!=='over'){G.paused=true;updateControls();}});window.addEventListener('touchend',()=>SND.resume(),true);window.addEventListener('pointerdown',()=>SND.resume(),true);window.addEventListener('keydown',()=>SND.resume(),true);
const typing=()=>['INPUT','SELECT','TEXTAREA'].includes(document.activeElement.tagName);
window.addEventListener('keydown',e=>{
  if(typing())return;
  const k=e.key.length===1?e.key.toLowerCase():e.key;keys[k]=true;
  if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight',' ','Tab'].includes(e.key))e.preventDefault();
  if(e.repeat||!G)return;
  if(k==='Tab'){if(G.boxOpen)closeBox();else if(!$('#overlay').classList.contains('show')&&!['hit','decide'].includes(G.state)&&!(G.stealAnim||G.pickAnim)&&!isDerby()&&!G.pchal)showBox();return;}
  if(k==='p'){togglePause();return;}
  if(k==='Escape'){if($('#tac').classList.contains('show'))closeTac();else if(escClose());else if(G.state==='meter')cancelAim();else if(isDerby()&&G.derby.bp)bpEnd();else togglePause();return;}
  if(G.paused)return;SND.init();
  if(k==='v'&&canChallenge()){doChallenge();return;}
  if(k==='o'&&G.cam==='catcher'&&!['flight','hit'].includes(G.state)){if(!showTunnel(false))G.toast={t:'這個打席還不到兩球，沒有可以比對的軌跡',age:0};return;}
  if(k==='u'&&G.state==='aim'&&humanPitching()){if(e.shiftKey)newCall();else applyCall();return;}
  if([' ','j','Enter'].includes(k)&&skipResult())return;
  if(G.state==='decide'){if(k==='1')pickDecision(1);if(k==='2')pickDecision(2);return;}
  const bl=blindPitch();
  /* 盲選時投手用 QWE/ASD/ZXC 瞄準，打者改用 M、逗號 */if(bl&&k==='m'){cycleSwing();return;}if(bl&&k===','){toggleZone();return;}
  /* 盲選時全力投球改用 Y */if(bl&&k==='y'&&humanPitching()&&G.state==='aim'){G.fullNext=!G.fullNext;updateControls();return;}
  if(bl&&humanPitching()&&G.state==='aim'&&blindAim(k,e.shiftKey))return;
  if(k==='f'&&G.state==='meter'){if(bl){G.hold={t:0};}else stopMeter();return;}
  if(k===' '){if(bl)return;if(G.state==='meter')stopMeter();else if(G.state==='aim'&&humanPitching()){const a=G.hover||G.aim;aimClick(a.x,a.y);}else humanSwing();}
  if(k==='j')humanSwing();
  if((humanBatting()||isDerby())&&G.state==='flight'){if(k==='k')humanSwing('power');if(k==='l')humanSwing('contact');}
  if(k==='c'&&G.state==='flight'&&humanBatting())humanCheck();
  if(humanPitching()&&['aim','meter'].includes(G.state)&&/^[1-6]$/.test(k)){const a=curPitcher().ars[+k-1];if(a){G.pType=a[0];if(!bl)buildPitchButtons();}}
  /* 盲選投球按住控球時，不讓打者用的按鍵誤觸 */
  if(G.state==='meter'&&(bl||G.hold))return;
  if(k==='b')toggleBunt();
  if(k==='x'&&!bl)cycleSwing();if(k==='g')cycleGuess();if(k==='t')toggleLead();if(k==='l'&&humanPitching())cycleAlign();if(k==='h'&&!bl)toggleHot();if(k==='n')showBench();
  if(k==='r')humanSteal();
  if(k==='k'&&humanPitching())humanPickoff();
  if(k==='i'&&humanPitching()&&G.state==='aim'&&!isDerby())doIBB();
  if(k==='z'&&!bl)toggleZone();
});
window.addEventListener('keyup',e=>{const k=e.key.length===1?e.key.toLowerCase():e.key;keys[k]=false;
  if(!G)return;
  if(k==='f'&&G.hold&&G.state==='meter'){const off=clamp(Math.abs(G.hold.t-.5)/.45,0,1);stopMeter(off);}
});
window.addEventListener('blur',()=>{for(const k in keys)keys[k]=false;if(G&&G.hold){G.hold=null;}});
function toggleZone(){SET.zone=!SET.zone;saveSet();$('#bZone').classList.toggle('off',!SET.zone);}
$('#bZone').onclick=toggleZone;
$('#bSnd').onclick=()=>{SND.init();SND.toggle();$('#bSnd').classList.toggle('off',!SND.on);};
$('#bFull').onclick=()=>{if(G){G.fullNext=!G.fullNext;updateControls();}};
$('#bChal').onclick=()=>{if(canChallenge())doChallenge();};
$('#bRe').onclick=()=>{if(!G||!isDerby())return;const c={...G.cfg};newGame(c);};
$('#bTun').onclick=()=>{if(!G||G.cam!=='catcher'||['flight','hit'].includes(G.state))return;if(!showTunnel(false))G.toast={t:'這個打席還不到兩球，沒有可以比對的軌跡',age:0};};
$('#bCall').onclick=()=>{if(G&&G.state==='aim')applyCall();};
$('#bCallNew').onclick=()=>{if(G&&G.state==='aim')newCall();};
$('#bPause').onclick=togglePause;$('#bCancel').onclick=cancelAim;$('#bBunt').onclick=toggleBunt;$('#bSteal').onclick=humanSteal;$('#bPick').onclick=humanPickoff;
$('#bMode').onclick=cycleSwing;$('#bGuessQ').onclick=e=>{e.stopPropagation();cycleGuess();};$('#bGuess').onclick=cycleGuess;$('#bLead').onclick=toggleLead;$('#bBench').onclick=showBench;$('#bAlign').onclick=cycleAlign;$('#bHot').onclick=toggleHot;
$('#bIBB').onclick=()=>{if(G&&humanPitching()&&G.state==='aim')doIBB();};
$('#bBpEnd').onclick=()=>{if(G&&!G.paused)bpEnd();};
$('#bBox').onclick=()=>{if(G&&!G.pchal&&!['hit','decide'].includes(G.state)&&!G.stealAnim&&!G.pickAnim)showBox();};
$('#bTac').onclick=()=>{$('#tac').classList.contains('show')?closeTac():openTac();};$('#bTacClose').onclick=closeTac;
$('#tac').addEventListener('click',e=>{const b=e.target.closest('button');if(!b||b.id==='bTacClose'||b.disabled)return;if(!b.dataset.keep){$('#tac').classList.remove('show');if(G)G.paused=tacWas;}},true);
$('#tac').addEventListener('click',()=>updateControls());
$('#bMenu').onclick=()=>{if(G&&G.state!=='over'&&!isDerby()&&G.mode!=='scenario'){G.paused=true;showMenu(true);}else{if(G&&G.state!=='over')G.paused=true;showMenu(false);}};
$('#bPen').onclick=()=>{
  if(!G||!humanPitching()||G.state!=='aim'||G.pchal)return;
  if(curPitcher().n==='習近平'){SND.boo();banner('拒絕換投！','習近平：沒有！沒有！沒有！通過！投兩百球不換肩！',2.0);return;}
  const ft=fld(),penWas=G.paused;G.paused=true;
  showOverlay(`<div class="panel" style="max-width:560px"><h1>牛棚</h1><p class="tag">選擇要換上的投手（換下的投手不能再上場）</p><div class="lu">
  ${ft.pitchers.map((p,i)=>`<div><span><b>${esc(p.n)}</b> ${condHTML(p.cond)}　${ROLE[p.role]||''}・${p.hand==='R'?'右投':'左投'}　控球 ${p.ctl}　${p.ars.map(a=>PT[a[0]].s).join('/')}　${i===ft.cur?'（場上）':p.used?'（已退場）':''}</span><button class="opt" data-i="${i}" style="width:auto" ${p.used?'disabled':''}>上場</button></div>`).join('')}
  </div><button class="opt sec" id="pcl">不換了</button></div>`);
  document.querySelectorAll('#overlay [data-i]').forEach(b=>b.onclick=()=>{const i=+b.dataset.i;if(ft.pitchers[i].used)return;ft.cur=i;ft.pitchers[i].used=true;rebindRunners();G.paused=false;hideOverlay();G.pType=null;logPlay(`${ft.def.abbr} 換投：${ft.pitchers[i].n}`);banner('換投',`${ft.pitchers[i].n} 上場`,1.4);closerCheck(ft.pitchers[i],ft);});
  /* 不換了：回到打開牛棚前的暫停狀態 */$('#pcl').onclick=()=>{G.paused=penWas;hideOverlay();updateControls();};
};

/* ================= 介面畫面 ================= */
/* 同一個畫面重新整理（例如在選單裡點選項）時保留捲動位置，換到別的畫面才回到最上面 */
function showOverlay(h){const o=$('#overlay'),key=(h.match(/<h1>([\s\S]*?)<\/h1>/)||[])[1]||'',same=o.classList.contains('show')&&o.dataset.k===key,st=o.scrollTop;o.innerHTML=h;o.dataset.k=key;o.classList.add('show');o.scrollTop=same?st:0;}
function hideOverlay(){$('#overlay').classList.remove('show');if(G)G.boxOpen=false;
  /* 雙人交接畫面被別的視窗蓋掉時，關掉後要把交接畫面放回來，不然就沒有「開始投球」可按 */if(G&&G.state==='handoff'&&!G.over&&!G._inHandoff){G._inHandoff=true;setTimeout(()=>{G._inHandoff=false;if(G&&G.state==='handoff'&&!$('#overlay').classList.contains('show'))showHandoff();},0);}}
/* 交接、結算、出手中這些時刻不能叫出板凳或戰術 */
function lockedState(){return !G||G.over||['over','windup','flight','hit','decide','meter','appeal'].includes(G.state);}
function lineTable(){
  const n=Math.max(G.N,G.inning);
  const cell=(i,k)=>{const v=G.line[i][k];if(v!==undefined)return v;return (G.over&&i===1&&k===G.inning-1&&G.score[1]>G.score[0])?'X':'';};
  return `<div class="scroll"><table class="ls"><tr><th></th>${Array.from({length:n},(_,k)=>`<th>${k+1}</th>`).join('')}<th>R</th><th>H</th><th>E</th></tr>
  ${[0,1].map(i=>`<tr><td class="tm">${esc(G.teams[i].def.name)}${G.human[i]?(G.pvp?(i?'（P2）':'（P1）'):'（你）'):''}</td>${Array.from({length:n},(_,k)=>`<td>${cell(i,k)}</td>`).join('')}<th>${G.score[i]}</th><th>${G.hits[i]}</th><th>${G.teams[i].errs}</th></tr>`).join('')}</table></div>`;
}
const f3=v=>isFinite(v)?v.toFixed(3).replace(/^0/,''):'.000';
function statTables(t){
  const cur=G.teams[G.half]===t&&!G.over,ip=p=>`${Math.floor(p.st.outs/3)}.${p.st.outs%3}`;
  const ops=p=>{const s=p.st,pa=s.ab+s.bb+s.hbp+s.sf,obp=pa?(s.h+s.bb+s.hbp)/pa:0,tb=s.h+s.d+2*s.t+3*s.hr,slg=s.ab?tb/s.ab:0;return f3(obp+slg);};
  return `<div><h3>${esc(t.def.name)}</h3><div class="scroll"><table class="ls"><tr><th>棒</th><th>球員</th><th>打數</th><th>安打</th><th>全壘打</th><th>打點</th><th>得分</th><th>四死</th><th>三振</th><th>盜壘</th><th>OPS</th></tr>
  ${[...t.lineup.map((p,i)=>[p,i]),...(t.subs||[]).map(s=>[s.o,-1])].map(([p,i])=>`<tr class="${cur&&i===t.bi%9?'now':''}"><td>${i<0?'退':i+1}</td><td class="tm">${esc(p.n)}${i<0?' <small>（已換下）</small>':''}${cur&&i>=0&&i===(t.bi+1)%9?' <small>（下一棒）</small>':''}</td><td>${p.st.ab}</td><td>${p.st.h}</td><td>${p.st.hr}</td><td>${p.st.rbi}</td><td>${p.st.r}</td><td>${p.st.bb+p.st.hbp}</td><td>${p.st.k}</td><td>${p.st.sb}</td><td>${ops(p)}</td></tr>`).join('')}</table>
  <table class="ls"><tr><th>投手</th><th>局數</th><th>被安打</th><th>失分</th><th>自責</th><th>三振</th><th>四死</th><th>球數</th><th>好球率</th><th>ERA</th><th>WHIP</th></tr>
  ${t.pitchers.filter(p=>p.used&&!p.rest).map(p=>{const inn=p.st.outs/3;return `<tr><td class="tm">${esc(p.n)}</td><td>${ip(p)}</td><td>${p.st.h}</td><td>${p.st.r}</td><td>${p.st.er}</td><td>${p.st.k}</td><td>${p.st.bb+p.st.hbp}</td><td>${p.pc}</td><td>${p.pc?Math.round(p.st.str/p.pc*100)+'%':'-'}</td><td>${inn?(p.st.er*9/inn).toFixed(2):'-'}</td><td>${inn?((p.st.h+p.st.bb)/inn).toFixed(2):'-'}</td></tr>`;}).join('')}</table></div></div>`;
}
function logHTML(){
  if(!G.log.length)return '<div class="log">還沒有紀錄。</div>';
  let h='',last='';G.log.forEach(e=>{const k=`第 ${e.i} 局${e.h?'下':'上'}`;if(k!==last){h+=`<h4>${k}・${esc(G.teams[e.h].def.abbr)} 進攻</h4>`;last=k;}h+=`<div>・${esc(e.t)}</div>`;});
  return `<div class="log">${h}</div>`;
}
function showBox(tab='box'){
  if(!G||isDerby()||G.pchal)return;if($('#tac').classList.contains('show'))closeTac();const was=G.boxOpen?G.boxWas:G.paused;G.paused=true;
  showOverlay(`<div class="panel"><h1>記分板</h1><div class="tag">第 ${G.inning} 局${G.half?'下':'上'}・${G.outs} 出局（Tab 關閉）</div>
   <div class="tabs"><button class="opt ${tab==='box'?'sel':''}" id="tb1">比分與成績</button><button class="opt ${tab==='log'?'sel':''}" id="tb2">逐打席紀錄</button><button class="opt ${tab==='chart'?'sel':''}" id="tb3">圖表</button></div>
   ${tab==='box'?lineTable()+`<div class="cols">${statTables(G.teams[0])}${statTables(G.teams[1])}</div>`:tab==='chart'?chartHTML():logHTML()}
   <button class="go" id="bxc">回到比賽</button></div>`);
  G.boxOpen=true;G.boxWas=was;$('#bxc').onclick=closeBox;$('#tb1').onclick=()=>showBox('box');$('#tb2').onclick=()=>showBox('log');$('#tb3').onclick=()=>showBox('chart');
  if(tab==='log'){const l=document.querySelector('.log');l.scrollTop=l.scrollHeight;}
}
function closeBox(){const was=G&&G.boxWas;hideOverlay();if(G&&!G.over)G.paused=!!was;}
function cycleSwing(){if(!G||!humanBatting()||G.released)return;const o=['normal','power','contact'];G.swMode=o[(o.indexOf(G.swMode)+1)%3];/* 記住這一隊選的揮棒模式（強振或巧打都記） */(G.swPref=G.swPref||['normal','normal'])[G.half]=G.swMode;if(G.swMode!=='normal')G.bunt=false;updateControls();}
function cycleGuess(){if(!G||!humanBatting()||G.released||isDerby())return;G.guess=G.guess===null?'fast':G.guess==='fast'?'brk':null;updateControls();}
function toggleHot(){SET.hot=!SET.hot;saveSet();updateControls();}
function showBench(){
  if(!G||!humanBatting()||G.released||isDerby()||lockedState()||G.pchal)return;const t=bat(),free=t.bench.map((p,i)=>({p,i})).filter(x=>!x.p.used);if(!free.length)return;
  const was=G.paused;G.paused=true;const B=G.bases,cur=curBatter();
  const tr=p=>(p.tr||[]).map(k=>TRAITS[k].n).join('、');
  showOverlay(`<div class="panel" style="max-width:620px"><h1>板凳調度</h1><div class="tag">換下的球員不能再上場。打席中途代打會沿用目前球數。代打／代跑的人之後要守原本那個守位，守位差太多（例如外野手去當捕手）不能換。</div><div class="lu">
  ${free.map(({p,i})=>`<div><span><b>${esc(p.n)}</b> ${condHTML(p.cond)}　<small>${POSN[p.pos]||p.pos}・${p.bat==='R'?'右打':p.bat==='L'?'左打':'兩打'}・擊${p.con} 力${p.pow} 速${p.spd}${tr(p)?'・'+tr(p):''}</small></span>
    <button class="opt" data-ph="${i}" ${posOK(p.pos,cur.pos)?'':'disabled'} style="width:auto">代打 ${esc(cur.n)}</button>
    ${[0,1,2].filter(k=>B[k]).map(k=>`<button class="opt" data-pr="${k},${i}" ${posOK(p.pos,B[k].pl.pos)?'':'disabled'} style="width:auto">代跑${['一','二','三'][k]}壘</button>`).join('')}</div>`).join('')}
  </div><button class="opt sec" id="bcl">不換了</button></div>`);
  const close=()=>{hideOverlay();G.paused=was;updateControls();};
  document.querySelectorAll('#overlay [data-ph]').forEach(b=>b.onclick=()=>{close();pinchHit(+b.dataset.ph);});
  document.querySelectorAll('#overlay [data-pr]').forEach(b=>b.onclick=()=>{const [k,i]=b.dataset.pr.split(',').map(Number);close();pinchRun(k,i);});
  $('#bcl').onclick=close;
}
function teamCard(i,sel,key){const t=TEAMS[i],r=teamRating(t);return `<button class="opt team ${sel?'sel':''}" data-k="${key}" data-v="${i}"><div class="tn"><i style="background:${t.color}"></i>${esc(t.name)}</div>
 <div class="ts">戰力：打擊 ${r.bat}・投手 ${r.pit}<br>強打：${t.lineup.slice().sort((a,b)=>b.pow-a.pow).slice(0,3).map(p=>esc(p.n)).join('、')}</div></button>`;}
function showMenu(inGame){
  /* 回主選單：觀眾底噪回到平常音量 */if(!inGame&&SND.hum&&SND.on)SND.rampHum(.035);
  /* 戰術面板開著時先關掉 */if($('#tac').classList.contains('show'))closeTac();
  /* 殘局借用的預設隊伍：離開殘局就移除 */if(!(G&&G.mode==='scenario'&&!G.over)&&TEAMS.some(t=>t._tmp)){TEAMS=TEAMS.filter(t=>!t._tmp);}
  const M=MENU,o=(k,v,l)=>`<button class="opt ${M[k]===v?'sel':''}" data-k="${k}" data-v="${v}">${l}</button>`,pvp=M.mode==='pvp',bp=M.mode==='bp',derby=M.mode==='derby'||bp,scen=M.mode==='scen',tour=M.mode==='tour',draft=M.mode==='draft',pchal=M.mode==='pchal',season=M.mode==='season';
  if(M.my>=TEAMS.length)M.my=0;if(M.opp>=TEAMS.length)M.opp=Math.min(1,TEAMS.length-1);
  const save=LS.get('bd_save',null),rec=LS.get('bd_rec',[]),c=career();
  const rA=teamRating(TEAMS[M.my]),rB=teamRating(TEAMS[M.opp]),gap=(rB.bat+rB.pit)-(rA.bat+rA.pit);
  const pool=[...TEAMS[M.my].lineup,...(TEAMS[M.my].bench||[])];if(M.derbyBat>=pool.length)M.derbyBat=0;
  const MODES={ai:['單人對 AI','選隊伍跟電腦打一場或系列賽'],pvp:['雙人同機','兩個人同一台電腦輪流投打'],
    scen:['關鍵殘局',`9 局下的關鍵打席，一球定勝負（${c.scen.length}/${SCENARIOS.length}）`],pchal:['投手挑戰','60 秒把球投進發光的九宮格'],derby:['全壘打大賽','60 秒內打越多全壘打越好'],bp:['打擊練習','自選投手與球種，沒有壓力地練打'],
    tour:['錦標賽','6 隊分組循環，前兩名打淘汰賽'],season:['迷你季賽','6 隊打 5 或 10 場，季末頒個人獎'],draft:['夢幻選秀','和電腦蛇形選人，組隊開打']};
  const MG=[['快速開打',['ai','pvp']],['挑戰',['scen','pchal','derby','bp']],['長期經營',['tour','season','draft']]];
  const mb=k=>`<button class="opt mode ${M.mode===k?'sel':''}" data-k="mode" data-v="${k}"><b>${MODES[k][0]}</b><small>${MODES[k][1]}</small></button>`;
  const hn=(n,t)=>`<h3><span class="n">${n}</span>${t}</h3>`;
  const inMatch=!scen&&!derby&&!pchal;/* 需要對手／賽制的模式 */
  const vsOpp=!scen&&!derby&&!pchal&&!tour&&!season&&!draft;
  showOverlay(`<div class="panel">
   <h1>巔峰對決 <span>投打對決棒球</span></h1>
   <div class="tag">中職 × 日職 × 大聯盟 × 傳奇球星　｜　一球一球的真實對決</div>
   ${!inGame&&save&&save.v===4?`<button class="go" id="cont" style="margin:4px 0 2px;background:var(--cyan);color:var(--ink);font-size:17px">▶ 繼續上次比賽（第 ${save.inning} 局${save.half?'下':'上'}　${esc(save.teams[0].def.abbr)} ${save.score[0]}:${save.score[1]} ${esc(save.teams[1].def.abbr)}）</button>`:''}
   ${hn(1,'選擇模式')}
   <div class="modes">${MG.map(([g,ks])=>`<div class="mgrp"><h4>${g}</h4>${ks.map(mb).join('')}</div>`).join('')}</div>
   ${draft?`<div class="help">夢幻選秀：把所有球隊的球員倒進同一個名單池，你和電腦輪流蛇形選人（9 個守位＋5 名投手），選完直接用夢幻隊開打。</div>`:''}${tour?`<div class="help">錦標賽：用下面「你的球隊」參賽。6 隊分兩組循環賽，前兩名進準決賽，再打冠軍戰。</div>`:''}${season?`<div class="help">迷你季賽：6 支球隊循環對戰，沒有你的比賽由電腦模擬。季末頒發打擊王、全壘打王、三振王。</div>`:''}
   ${scen?`${hn(2,'選擇關卡')}<div class="lu">${SCENARIOS.map((S,i)=>`<div><span><b>${c.scen.includes(i)?'✓ ':''}${esc(S.t)}</b>　<small style="color:var(--yel)">${S.hum==='home'?'打擊逆轉':'投球守住'}</small><br><small style="color:var(--sub)">${esc(S.d)}</small></span><button class="opt" data-sc="${i}" style="width:auto">挑戰</button></div>`).join('')}</div>`:`
   ${hn(2,derby?'選擇球隊與打者':pchal?'選擇球隊與投手':vsOpp?'選擇球隊':'你的球隊')}
   ${vsOpp?`<h4 class="sub">${pvp?'P1・客隊（先攻）':'你的球隊'}</h4>`:''}<div class="row">${TEAMS.map((t,i)=>teamCard(i,M.my===i,'my')).join('')}</div>
   ${pchal?pchalMenu():derby?`<h4 class="sub">參賽打者</h4><div class="row">${pool.map((p,i)=>`<button class="opt ${M.derbyBat===i?'sel':''}" data-k="derbyBat" data-v="${i}">${esc(p.n)}<small style="opacity:.7">　力${p.pow}</small></button>`).join('')}</div>
     ${bp?bpMenu():''}<div class="tag" style="margin-top:6px;${bp?'display:none':''}">60 秒，只有投球時才倒數；連發 3 支或 140 m 以上各加 15 秒；130 m 以上的全壘打算 2 分。這位打者最佳：${(LS.get('bd_derbyBest',{})[pool[M.derbyBat].n])||0} 分</div>`:''}
   ${vsOpp?`<h4 class="sub">${pvp?'P2・主隊（後攻）':'對手'}</h4><div class="row">${TEAMS.map((t,i)=>teamCard(i,M.opp===i,'opp')).join('')}</div>
   ${!pvp&&gap>=8&&!M.balance?`<div class="help" style="margin-top:6px">對手戰力明顯比較強（差 ${gap}）。第一次玩可以選「簡單」或打開下面的「能力平衡」。</div>`:''}`:''}
   ${inMatch?`${hn(3,'比賽規則')}
   ${pvp?`<h4 class="sub">雙人投球方式</h4><div class="row"><button class="opt ${SET.pvpBlind?'sel':''}" data-pvpm="blind">鍵盤盲選（電腦推薦）</button><button class="opt ${!SET.pvpBlind&&!SET.pvpQuick?'sel':''}" data-pvpm="hand">交接畫面（手機）</button><button class="opt ${!SET.pvpBlind&&SET.pvpQuick?'sel':''}" data-pvpm="quick">對坐快速交接（平板）</button></div>${!SET.pvpBlind&&SET.pvpQuick?'<div class="tag" style="margin-top:6px">兩人面對面、平板平放桌上：投手選好球路後只會出現一層輕量遮罩，打者點一下畫面就開始。</div>':''}`:`<h4 class="sub">主客場</h4><div class="row">${o('side','away','我方客隊（先攻）')}${o('side','home','我方主隊（後攻）')}</div>`}
   ${vsOpp?`<h4 class="sub">賽制</h4><div class="row">${o('series',1,'單場')}${o('series',3,'三戰兩勝')}${o('series',5,'五戰三勝')}</div>${M.series>1?'<div class="tag" style="margin-top:6px">系列賽會繼承投手疲勞：上一場投超過 50 球的先發下一場休息，投超過 25 球的後援體力減半。</div>':''}`:''}
   <h4 class="sub">局數</h4><div class="row">${o('inn',3,'3 局')}${o('inn',6,'6 局')}${o('inn',9,'9 局')}
     ${vsOpp?`<button class="opt ${M.tb?'sel':''}" data-tg="tb">延長賽突破僵局</button><button class="opt ${M.balance?'sel':''}" data-tg="balance">能力平衡</button>`:''}</div>`:''}
   `}
   ${hn(scen?3:inMatch?4:3,scen?'難度':'球場與難度')}
   ${scen?'':`<div class="row">${Object.entries(PARKS).map(([k,p])=>`<button class="opt ${M.park===k?'sel':''}" data-k="park" data-v="${k}">${p.n}</button>`).join('')}</div><div class="tag" style="margin-top:6px">${PARKS[M.park].d}</div>`}
   <div class="row">${o('diff','easy','簡單')}${o('diff','normal','普通')}${o('diff','real','真實球速')}</div>
   <div class="tag" style="margin-top:6px">${{easy:'球速放慢、打擊圈較大、預判落點圈最早出現，適合第一次玩。',normal:'一般球速，打擊圈正常。',real:'接近真實球速，出棒時機最嚴格。'}[M.diff]}</div>
   <details class="more"${SET.menuOpen?' open':''}><summary>顯示、輔助與進階設定</summary>
   <h4 class="sub">打擊與投球輔助</h4><div class="row">
     <button class="opt ${SET.zone?'sel':''}" data-set="zone" data-v="${SET.zone?0:1}">好球帶框</button>
     <button class="opt ${SET.hint?'sel':''}" data-set="hint" data-v="${SET.hint?0:1}">預判落點圈</button>
     <button class="opt ${SET.hot?'sel':''}" data-set="hot" data-v="${SET.hot?0:1}">冷熱區</button>
     <button class="opt ${SET.preview?'sel':''}" data-set="preview" data-v="${SET.preview?0:1}">投球軌跡預覽</button>
     <button class="opt ${SET.pmeter?'sel':''}" data-set="pmeter" data-v="${SET.pmeter?0:1}">投球控球條</button>
     <button class="opt ${SET.catcher?'sel':''}" data-set="catcher" data-v="${SET.catcher?0:1}">捕手暗號建議</button>
     <button class="opt ${SET.qtext?'sel':''}" data-set="qtext" data-v="${SET.qtext?0:1}">擊球品質文字</button></div>
   <div class="tag" style="margin-top:6px">亮黃色＝開啟。預判落點圈：投手出手後，好球帶附近會出現青色虛線圈，告訴你球大概會到哪；簡單模式最準，打者「選球」越高越準，用 G 猜對球種也會更準。</div>
   <h4 class="sub">規則</h4><div class="row"><button class="opt ${SET.ump?'sel':''}" data-set="ump" data-v="${SET.ump?0:1}">主審誤判＋ABS 挑戰</button></div>
   <h4 class="sub">觸控操作（手機／平板）</h4><div class="row"><span class="tag" style="margin:0">慣用手</span><button class="opt ${SET.hand!=='L'?'sel':''}" data-hand="R">右手（按鈕在右）</button><button class="opt ${SET.hand==='L'?'sel':''}" data-hand="L">左手（按鈕在左）</button>
     <button class="opt ${SET.twoFinger!==false?'sel':''}" data-tf="1">雙指點畫面揮棒</button><button class="opt ${SET.holdCheck?'sel':''}" data-hc="1">按住揮棒・放開收棒</button></div>
   <div class="row sl" style="margin-top:8px"><label style="display:flex;align-items:center;gap:6px">準心拖曳靈敏度 <input type="range" data-sl="tsens" min=".6" max="2" step=".05" value="${SET.tsens??1}"><b id="v_tsens">${(+(SET.tsens??1)).toFixed(2)}×</b></label></div>
   <div class="tag" style="margin-top:6px">投球時手指拖曳瞄準，準心會出現在指尖上方；放開後按右下的「投球」才開始。打擊時揮棒鈕旁的「強振／巧打」：球飛來時按＝直接用該方式揮棒，球還沒投出時按＝切換模式。點比分條的壘包圖示可以盜壘，長按是大離壘。</div>
   <h4 class="sub">畫面與聲音</h4><div class="row">音量 <input type="range" id="vol" min="0" max="1" step=".05" value="${SET.vol}">
     <button class="opt ${SET.voice?'sel':''}" data-set="voice" data-v="${SET.voice?0:1}">主審語音</button>
     <button class="opt" id="gfx">畫質：${{auto:'自動',high:'高',low:'省電'}[SET.gfx||'auto']}${(SET.gfx||'auto')==='auto'&&LOWFX_USER?'（已自動降低）':''}</button>
     <button class="opt" id="cvis">捕手：${{catch:'只在接球時出現',on:'一直顯示',off:'不顯示'}[SET.catcherVis||'catch']}</button></div>
   <h4 class="sub">進階微調</h4><div class="row sl">${[['sl_spd','球速倍率',.8,1.2],['sl_pci','打擊圈大小',.7,1.4],['sl_hr','飛球距離',.8,1.25],['sl_chase','電腦追打壞球',.5,1.5]].map(([k,l,a,b])=>`<label style="display:flex;align-items:center;gap:6px;margin-right:10px">${l} <input type="range" data-sl="${k}" min="${a}" max="${b}" step=".05" value="${SET[k]??1}"><b id="v_${k}">${(+(SET[k]??1)).toFixed(2)}×</b></label>`).join('')}<button class="opt" id="slr">恢復預設</button></div></details>
   <div class="row foot"><button class="opt" id="edit">編輯名單／匯入匯出</button><button class="opt" id="recs">生涯、成就與戰績</button><button class="opt" id="helpb">操作說明</button></div>
   <div class="gobar">${scen?'':`<button class="go" id="go">${pchal?'開始投手挑戰':season?(LS.get('bd_season',null)?'回到季賽':'開始季賽'):bp?'開始打擊練習':derby?'開始全壘打大賽':tour?(LS.get('bd_tour',null)?'回到錦標賽':'開始錦標賽'):draft?(LS.get('bd_draft',null)?'繼續選秀':'開始選秀'):inGame?'重新開始比賽':'下一步：先發與打序 ▶'}</button>`}
   ${inGame?'<button class="opt sec" id="resume">繼續目前比賽</button>':''}</div>
  </div>`);
  document.querySelectorAll('#overlay .opt[data-k]').forEach(b=>b.onclick=()=>{const k=b.dataset.k;let v=b.dataset.v;if(['my','opp','inn','series','derbyBat','pchalP'].includes(k))v=+v;MENU[k]=v;if(k==='my'){MENU.derbyBat=0;MENU.pchalP=0;}showMenu(inGame);});
  document.querySelectorAll('#overlay [data-tg]').forEach(b=>b.onclick=()=>{MENU[b.dataset.tg]=!MENU[b.dataset.tg];showMenu(inGame);});
  document.querySelectorAll('#overlay [data-set]').forEach(b=>b.onclick=()=>{SET[b.dataset.set]=b.dataset.v==='1';saveSet();$('#bZone').classList.toggle('off',!SET.zone);if(G)updateControls();showMenu(inGame);});
  document.querySelectorAll('#overlay [data-pvpm]').forEach(b=>b.onclick=()=>{const m=b.dataset.pvpm;SET.pvpBlind=m==='blind';SET.pvpQuick=m==='quick';saveSet();showMenu(inGame);});
  document.querySelectorAll('#overlay [data-hand]').forEach(b=>b.onclick=()=>{SET.hand=b.dataset.hand;saveSet();applyHand();if(G)updateControls();showMenu(inGame);});
  {const tf=document.querySelector('#overlay [data-tf]');if(tf)tf.onclick=()=>{SET.twoFinger=SET.twoFinger===false;saveSet();showMenu(inGame);};const hc=document.querySelector('#overlay [data-hc]');if(hc)hc.onclick=()=>{SET.holdCheck=!SET.holdCheck;saveSet();showMenu(inGame);};}
  document.querySelectorAll('#overlay [data-sc]').forEach(b=>b.onclick=()=>{SND.init();LS.del('bd_save');startScenario(+b.dataset.sc);});
  {const dm=document.querySelector('#overlay details.more');if(dm)dm.ontoggle=()=>{SET.menuOpen=dm.open;saveSet();};}
  if($('#gfx'))$('#gfx').onclick=()=>{const o=['auto','high','low'];SET.gfx=o[(o.indexOf(SET.gfx||'auto')+1)%3];LOWFX_USER=SET.gfx==='low';saveSet();showMenu(inGame);};
  if($('#cvis'))$('#cvis').onclick=()=>{const o=['catch','on','off'];SET.catcherVis=o[(o.indexOf(SET.catcherVis||'catch')+1)%3];saveSet();showMenu(inGame);};
  $('#vol').oninput=e=>{SND.init();SND.setVol(+e.target.value);};
  document.querySelectorAll('#overlay [data-sl]').forEach(r=>r.oninput=()=>{SET[r.dataset.sl]=+r.value;saveSet();$('#v_'+r.dataset.sl).textContent=(+r.value).toFixed(2)+'×';});
  if($('#slr'))$('#slr').onclick=()=>{['sl_spd','sl_pci','sl_hr','sl_chase'].forEach(k=>SET[k]=1);saveSet();showMenu(inGame);};
  if($('#go'))$('#go').onclick=()=>{SND.init();if(pchal)startPchal();else if(season)showSeason();else if(bp)startBP();else if(derby)startDerby();else if(tour)showTour();else if(draft)showDraft();else showPregame(inGame);};
  document.querySelectorAll('#overlay [data-bp]').forEach(b=>b.onclick=()=>{MENU[b.dataset.bp]=b.dataset.bp==='bpP'||b.dataset.bp==='bpTeam'?+b.dataset.v:b.dataset.v;if(b.dataset.bp==='bpTeam'){MENU.bpP=0;MENU.bpT='all';}if(b.dataset.bp==='bpP')MENU.bpT='all';showMenu(inGame);});
  if(inGame)$('#resume').onclick=()=>{G.paused=false;hideOverlay();updateControls();};
  if($('#cont'))$('#cont').onclick=()=>{SND.init();loadGame();};
  $('#edit').onclick=()=>showEditor(M.my,inGame);$('#recs').onclick=()=>showRecords(inGame);$('#helpb').onclick=()=>showHelp(inGame);
}
function showHelp(inGame){
  showOverlay(`<div class="panel" style="max-width:760px"><h1>操作說明</h1><div class="tag">滑鼠／鍵盤／手機都能玩。比賽中隨時按「選單」可以回來看。</div>
  <h3>打擊</h3><div class="help" style="margin-top:0">
   ・準心跟著滑鼠移動（有速度上限），球進壘前按<b>左鍵／空白鍵／J</b> 揮棒。手機用手指拖曳準心、按「揮棒」鈕（或兩指點一下）。<br>
   ・<b>圈心對在球的下方 → 飛球；對在球的上方 → 滾地</b>。<br>
   ・<b>X</b> 切換一般／強振（圈小、力量大）／巧打（圈大、力量小）；也可以直接按 <b>J</b> 一般、<b>K</b> 強振、<b>L</b> 巧打。滑鼠<b>右鍵</b>切換一般／強振。<br>
   ・<b>收棒</b>：揮出去後在球棒過本壘前按 <b>C</b> 或右鍵，或按住 <b>C</b> 再揮棒（手機再按一次揮棒鈕）。<br>
   ・<b>G</b> 猜直球或變化球：猜中打擊圈變大、初速提高，猜錯圈變小。</div>
  <h3>投球</h3><div class="help" style="margin-top:0">
   ・選球種 → 在畫面上按住預覽、放開決定位置 → 把控球條停在中間（可在設定關掉控球條，改成放開就投、準度看投手控球）。<br>
   ・按住 <b>Shift</b>（或按「全力」）是全力投球：球速 +4、球威上升，但比較難控、多耗體力。<br>
   ・紅格是打者熱區、藍格是冷區（<b>H</b> 開關）。<b>U</b> 套用捕手暗號、<b>Shift+U</b> 換一個暗號。</div>
  <h3>戰術（工具列「戰術 ▾」）</h3><div class="help" style="margin-top:0">
   ・進攻：<b>B</b> 短打（出手後再按一次可收棒）、<b>R</b> 盜壘（一二壘有人是雙盜壘）、<b>T</b> 大離壘（好盜但易被牽制）、<b>N</b> 代打代跑。<br>
   ・防守：<b>K</b> 牽制（同一打席第 3 次沒抓到判投手犯規）、<b>I</b> 故意四壞、<b>L</b> 守備佈陣、換投。<br>
   ・擊球後跑者可以多搶一個壘時，會跳出「衝／停」或「傳本壘／切斷」，用 <b>1</b>、<b>2</b> 選。</div>
  <h3>球星特性與氣勢</h3><div class="help" style="margin-top:0">明星球員有專屬加成，例如得點圈之鬼、火球、終結者霸氣、雷射肩，顯示在打者與投手資訊欄。連續好表現會累積氣勢，滿了會「氣勢爆發」三個打席。</div>
  <h3>其他按鍵</h3><div class="help" style="margin-top:0"><b>Tab</b> 記分板　<b>P</b> 暫停　<b>Z</b> 好球帶框　<b>O</b> 共軌重播（疊出本打席最後兩球的軌跡）。結果字幕出現時按空白鍵或點畫面可以跳過。雙人鍵盤盲選時，打者改用 <b>M</b> 切換揮棒模式、<b>,</b> 切換好球帶。每球與換局自動存檔。</div>
  <button class="go" id="hbk">回選單</button></div>`);
  $('#hbk').onclick=()=>showMenu(inGame);
}
function bpMenu(){const M=MENU;if(M.bpTeam==null||M.bpTeam>=TEAMS.length)M.bpTeam=(M.my+1)%TEAMS.length;const T=TEAMS[M.bpTeam];if(!(M.bpP<T.pitchers.length))M.bpP=0;const P=T.pitchers[M.bpP];M.bpT=M.bpT||'all';M.bpL=M.bpL||'all';
  const b=(k,v,l,sel)=>`<button class="opt ${sel?'sel':''}" data-bp="${k}" data-v="${v}">${l}</button>`;
  return `<h3>投手球隊</h3><div class="row">${TEAMS.map((t,i)=>b('bpTeam',i,esc(t.name),M.bpTeam===i)).join('')}</div>
   <h3>投手</h3><div class="row">${T.pitchers.map((p,i)=>b('bpP',i,`${esc(p.n)}<small style="opacity:.7">　${p.ars.map(a=>PT[a[0]].s).join('/')}</small>`,M.bpP===i)).join('')}</div>
   <h3>球種</h3><div class="row">${b('bpT','all','全部',M.bpT==='all')}${P.ars.map(a=>b('bpT',a[0],`${PT[a[0]].name} ${a[1]}`,M.bpT===a[0])).join('')}</div>
   <h3>進壘位置</h3><div class="row">${[['all','隨機（含壞球）'],['zone','好球帶內'],['in','內角'],['out','外角'],['high','高球'],['low','低球']].map(([k,l])=>b('bpL',k,l,M.bpL===k)).join('')}</div>
   <div class="tag" style="margin-top:6px">不計分、不限球數，每球都會顯示揮棒回饋。練完按「選單」離開。</div>`;}
function startBP(){const M=MENU;if(G&&!G.over&&G.mode==='game')saveGame();
  newGame({mode:'derby',away:M.my,home:M.bpTeam??((M.my+1)%TEAMS.length),human:[true,false],pvp:false,inn:99,diff:M.diff,balance:false,tb:false,park:M.park,derbyBat:M.derbyBat,bp:{p:M.bpP||0,t:M.bpT||'all',l:M.bpL||'all'},t:[null,null]});}
function startDerby(){
  const M=MENU;if(G&&!G.over&&G.mode==='game')saveGame();
  newGame({mode:'derby',away:M.my,home:(M.my+1)%TEAMS.length,human:[true,false],pvp:false,inn:99,diff:M.diff,balance:false,tb:false,park:M.park,derbyBat:M.derbyBat,t:[null,null]});
}
function derbyOver(){
  const D=G.derby,bests=LS.get('bd_derbyBest',{}),old=bests[D.pl.n]||0,nb=D.score>old;if(nb){bests[D.pl.n]=D.score;LS.set('bd_derbyBest',bests);}
  if(D.hr>=10)unlock('derby10');
  G.state='over';G.over=true;updateControls();
  showOverlay(`<div class="panel" style="max-width:560px;text-align:center"><h1>${esc(D.pl.n)}：${D.score} 分</h1><div class="tag">${D.hr} 支全壘打　${nb?'個人新紀錄！':'最佳紀錄 '+old+' 分'}</div>
   <div class="help">最遠 <b>${D.best} m</b>　平均 <b>${D.dist.length?Math.round(D.dist.reduce((a,b)=>a+b,0)/D.dist.length):0} m</b><br>${D.dist.length?'每支距離：'+D.dist.join('、')+' m':'下次記得把圈心對在球的下方，也可以用 X 切成強振。'}</div>
   <button class="go" id="again">再挑戰一次</button><button class="opt sec" id="tomenu">回主選單</button></div>`);
  $('#again').onclick=startDerby;$('#tomenu').onclick=()=>{G=null;showMenu(false);updateControls();};
}
let PRE=null;
/* ext：錦標賽／迷你季賽傳進來的對戰設定 {away,home,human,inn,tired:[{},{}],tour,season,label,onBack} */
function showPregame(inGame,series,ext){
  const M=MENU,pvp=!ext&&M.mode==='pvp';
  const away=ext?ext.away:pvp?M.my:(M.side==='away'?M.my:M.opp),home=ext?ext.home:pvp?M.opp:(M.side==='away'?M.opp:M.my);
  const human=ext?ext.human:pvp?[true,true]:(M.side==='away'?[true,false]:[false,true]);
  const ser=ext?null:series||(M.series>1?{n:M.series,wins:[0,0],game:1,tired:[{},{}]}:null);
  const tiredOf=ti=>ext?((ext.tired||[])[ti]||{}):ser?ser.tired[ti]:{};const extKey=ext?JSON.stringify([ext.label||'',ext.tour||null,ext.season||null]):'';
  if(!PRE||PRE.away!==away||PRE.home!==home||series||PRE.ext!==extKey)PRE={away,home,ext:extKey,t:[away,home].map((i,ti)=>{const cond=Object.fromEntries([...TEAMS[i].lineup,...TEAMS[i].pitchers,...(TEAMS[i].bench||[])].map(p=>[p.n,rollCond()]));const td=tiredOf(ti);const st=TEAMS[i].pitchers.findIndex(p=>p.role==='SP'&&!((td[p.n]||0)>50));return {cond,order:TEAMS[i].lineup.map((_,j)=>j),starter:st<0?0:st};})};
  const block=(ti)=>{const T=TEAMS[[away,home][ti]],c=PRE.t[ti],td=tiredOf(ti);
    return `<div><h3>${esc(T.name)}${pvp?(ti?'（P2）':'（P1）'):''}・先發投手</h3><div class="row">${T.pitchers.map((p,i)=>{const rest=p.role==='SP'&&(td[p.n]||0)>50,tired=p.role!=='SP'&&(td[p.n]||0)>25;
      return `<button class="opt ${c.starter===i?'sel':''}" data-st="${ti}" data-v="${i}" ${rest?'disabled':''}>${esc(p.n)} ${condHTML((c.cond||{})[p.n])}<small style="opacity:.7">　${ROLE[p.role]||''}・${p.hand==='R'?'右':'左'}・${pitRating(p)}${rest?'・休息':tired?'・疲勞':''}</small></button>`;}).join('')}</div>
    <h3>打序（↑↓ 調整）</h3><div class="lu">${c.order.map((li,k)=>{const p=T.lineup[li];return `<div><b>${k+1}</b><span>${esc(p.n)} ${condHTML((c.cond||{})[p.n])}　<small style="opacity:.7">${POSN[p.pos]||p.pos}・${p.bat==='R'?'右打':p.bat==='L'?'左打':'兩打'}・擊${p.con} 力${p.pow} 速${p.spd}${(p.tr||[]).length?'・'+p.tr.map(k=>TRAITS[k].n).join('、'):''}</small></span><button data-mv="${ti},${k},-1">↑</button><button data-mv="${ti},${k},1">↓</button></div>`;}).join('')}</div></div>`;};
  showOverlay(`<div class="panel"><h1>賽前設定</h1><div class="tag">${esc(TEAMS[away].name)}（客）vs ${esc(TEAMS[home].name)}（主）・${PARKS[M.park].n}${ext&&ext.label?'・'+esc(ext.label):''}${ser?`・系列賽第 ${ser.game} 戰（${ser.wins[0]}-${ser.wins[1]}）`:''}・電腦球隊會從可用的先發投手中挑一位</div>
   <div class="cols">${[0,1].filter(i=>human[i]).map(block).join('')}</div><button class="go" id="play">開打！</button><button class="opt sec" id="back">回上一頁</button></div>`);
  document.querySelectorAll('#overlay [data-st]').forEach(b=>b.onclick=()=>{PRE.t[+b.dataset.st].starter=+b.dataset.v;showPregame(inGame,series,ext);});
  document.querySelectorAll('#overlay [data-mv]').forEach(b=>b.onclick=()=>{const [ti,k,d]=b.dataset.mv.split(',').map(Number),o=PRE.t[ti].order,j=k+d;if(j<0||j>=o.length)return;[o[k],o[j]]=[o[j],o[k]];showPregame(inGame,series,ext);});
  $('#back').onclick=()=>ext&&ext.onBack?ext.onBack():showMenu(inGame&&!series);
  $('#play').onclick=()=>{LS.del('bd_save');if(ext){SND.init();newGame({mode:'game',away,home,human,pvp:false,inn:ext.inn,diff:M.diff,balance:false,tb:true,park:M.park,derbyBat:0,series:null,tour:ext.tour,season:ext.season,
      t:[0,1].map(i=>({...(human[i]?PRE.t[i]:{}),tired:tiredOf(i)}))});return;}newGame({mode:'game',away,home,human,pvp,inn:M.inn,diff:M.diff,balance:M.balance,tb:M.tb,park:M.park,series:ser,
    t:[0,1].map(i=>({...(human[i]?PRE.t[i]:{}),tired:ser?ser.tired[i]:{}}))});};
}
function showEditor(ti,inGame){
  const T=TEAMS[ti],inp=(f,v,w='')=>`<input data-f="${f}" value="${esc(v)}" ${w}>`,num=(f,v)=>`<input data-f="${f}" type="number" value="${v}" style="width:58px">`;
  const sel=(f,v,opts)=>`<select data-f="${f}">${opts.map(o=>`<option ${o===v?'selected':''}>${o}</option>`).join('')}</select>`;
  const hitRow=(p,i,key)=>`<tr data-${key}="${i}"><td>${inp('n',p.n)}</td><td>${inp('num',p.num??'','style="width:46px"')}</td><td>${sel('pos',p.pos,Object.keys(POSN))}</td><td>${sel('bat',p.bat,['R','L','S'])}</td><td>${num('con',p.con)}</td><td>${num('pow',p.pow)}</td><td>${num('eye',p.eye)}</td><td>${num('spd',p.spd)}</td><td>${inp('tr',(p.tr||[]).join(','),'style="min-width:110px"')}</td><td>${lsel('stance',p.stance,STANCE_LBL)}</td><td>${lsel('load',p.load,LOAD_LBL)}</td><td>${lsel('sig',p.sig,BSIG_LBL)}</td></tr>`;
  const lsel=(f,v,L)=>`<select data-f="${f}">${Object.keys(L).map(k=>`<option value="${k}" ${(v||'auto')===k?'selected':''}>${L[k]}</option>`).join('')}</select>`;
  showOverlay(`<div class="panel"><h1>編輯名單</h1><div class="tag">修改存在這個瀏覽器。能力值 40–99；球種例如 FF150,SL135（${Object.entries(PT).map(([k,v])=>k+v.s).join(' ')}）。特性代號：${Object.entries(TRAITS).map(([k,v])=>`${k}=${v.n}`).join('、')}。</div>
  <div class="row">${TEAMS.map((t,i)=>`<button class="opt ${i===ti?'sel':''}" data-tm="${i}">${esc(t.name)}</button>`).join('')}<button class="opt" id="addt" ${TEAMS.length>=12?'disabled':''}>＋新增球隊</button></div>
  <h3>隊名／縮寫／配色</h3><div class="row ed">${inp('name',T.name,'id="tn" style="width:160px"')}${inp('abbr',T.abbr,'id="ta" style="width:80px"')}主色 <input type="color" id="tc" value="${T.color}" style="width:52px;height:34px">副色 <input type="color" id="tt" value="${T.trim}" style="width:52px;height:34px">${TEAMS.length>2?'<button class="opt" id="delt">刪除這隊</button>':''}</div>
  <h3>先發打線</h3><div class="scroll ed"><table class="ls"><tr><th>姓名</th><th>背號</th><th>守位</th><th>打</th><th>擊球</th><th>力量</th><th>選球</th><th>速度</th><th>特性</th><th>站姿</th><th>跨步</th><th>招牌</th></tr>${T.lineup.map((p,i)=>hitRow(p,i,'h')).join('')}</table></div>
  <h3>板凳（最多 6 人）</h3><div class="scroll ed"><table class="ls"><tr><th>姓名</th><th>背號</th><th>守位</th><th>打</th><th>擊球</th><th>力量</th><th>選球</th><th>速度</th><th>特性</th><th>站姿</th><th>跨步</th><th>招牌</th></tr>${(T.bench||[]).map((p,i)=>hitRow(p,i,'bn')).join('')}</table></div>
  <div class="row"><button class="opt" id="addb" ${(T.bench||[]).length>=6?'disabled':''}>＋新增板凳</button>${(T.bench||[]).length?'<button class="opt" id="delb">刪除最後一位板凳</button>':''}</div>
  <h3>投手</h3><div class="scroll ed"><table class="ls"><tr><th>姓名</th><th>背號</th><th>投</th><th>出手</th><th>姿勢</th><th>節奏</th><th>收尾</th><th>角色</th><th>控球</th><th>尾勁</th><th>體力</th><th>球種</th><th>特性</th><th></th></tr>
  ${T.pitchers.map((p,i)=>`<tr data-p="${i}"><td>${inp('n',p.n)}</td><td>${inp('num',p.num??'','style="width:46px"')}</td><td>${sel('hand',p.hand,['R','L'])}</td><td>${sel('slot',p.slot,['over','side','sub'])}</td><td><select data-f="form">${Object.keys(PFORM_LBL).map(k=>`<option value="${k}" ${(p.form||'auto')===k?'selected':''}>${PFORM_LBL[k]}</option>`).join('')}</select></td><td><select data-f="prep">${Object.keys(PPREP_LBL).map(k=>`<option value="${k}" ${(p.prep||'auto')===k?'selected':''}>${PPREP_LBL[k]}</option>`).join('')}</select></td><td><select data-f="fin">${Object.keys(PFIN_LBL).map(k=>`<option value="${k}" ${(p.fin||'auto')===k?'selected':''}>${PFIN_LBL[k]}</option>`).join('')}</select></td><td>${sel('role',p.role,['SP','RP','CL'])}</td><td>${num('ctl',p.ctl)}</td><td>${num('stuff',p.stuff)}</td><td>${num('sta',p.sta)}</td><td>${inp('ars',p.ars.map(a=>a[0]+a[1]).join(','),'style="min-width:150px"')}</td><td>${inp('tr',(p.tr||[]).join(','),'style="min-width:90px"')}</td><td><button class="opt" data-del="${i}" ${T.pitchers.length<=2?'disabled':''}>刪</button></td></tr>`).join('')}</table></div>
  <div class="row"><button class="opt" id="addp" ${T.pitchers.length>=12?'disabled':''}>＋新增投手</button></div>
  <button class="go" id="esv">儲存</button><div id="emsg" class="tag" style="margin-top:6px"></div>
  <h3>匯出／匯入（全部球隊）</h3><textarea id="json" placeholder="按「匯出」產生名單 JSON，或把朋友給你的 JSON 貼在這裡再按「匯入」"></textarea>
  <div class="row" style="margin-top:6px"><button class="opt" id="exp">匯出</button><button class="opt" id="cpy">複製</button><button class="opt" id="imp">匯入</button><button class="opt" id="ert">這隊恢復預設</button><button class="opt" id="eall">全部恢復預設</button><button class="opt" id="ebk">回選單</button></div></div>`);
  const msg=t=>$('#emsg').textContent=t;
  const readForm=()=>{const C=(v,a=40,b=99)=>clamp(Math.round(+v||a),a,b),TR=v=>v.split(/[,，\s]+/).map(x=>x.trim()).filter(k=>TRAITS[k]).slice(0,3);let bad='';
    T.name=$('#tn').value.trim()||T.name;T.abbr=($('#ta').value.trim()||T.abbr).slice(0,5);T.color=$('#tc').value;T.trim=$('#tt').value;
    const rh=(r,p)=>{const f=n=>r.querySelector(`[data-f="${n}"]`).value;p.n=f('n').trim()||p.n;const nv=f('num').trim();p.num=nv===''?undefined:clamp(Math.round(+nv)||0,0,99);delete p._b;p.pos=f('pos');p.bat=f('bat');p.con=C(f('con'));p.pow=C(f('pow'));p.eye=C(f('eye'));p.spd=C(f('spd'));p.tr=TR(f('tr'));delete p.zm;for(const k of['stance','load','sig']){const v=f(k);if(v&&v!=='auto')p[k]=v;else delete p[k];}};
    document.querySelectorAll('#overlay [data-h]').forEach(r=>rh(r,T.lineup[+r.dataset.h]));
    document.querySelectorAll('#overlay [data-bn]').forEach(r=>rh(r,T.bench[+r.dataset.bn]));
    document.querySelectorAll('#overlay [data-p]').forEach(r=>{const p=T.pitchers[+r.dataset.p],f=n=>r.querySelector(`[data-f="${n}"]`).value;
      p.n=f('n').trim()||p.n;{const nv=f('num').trim();p.num=nv===''?undefined:clamp(Math.round(+nv)||0,0,99);delete p._b;}p.hand=f('hand');p.slot=f('slot');{const fm=f('form'),pr=f('prep');if(fm&&fm!=='auto')p.form=fm;else delete p.form;if(pr&&pr!=='auto')p.prep=pr;else delete p.prep;const fi=f('fin');if(fi&&fi!=='auto')p.fin=fi;else delete p.fin;}p.role=f('role');p.ctl=C(f('ctl'));p.stuff=clamp(+f('stuff')||1,.85,1.2);p.sta=C(f('sta'),15,130);p.tr=TR(f('tr'));
      const ars=f('ars').split(/[,，\s]+/).map(s=>{const m=s.trim().toUpperCase().match(/^([A-Z]{2})(\d{2,3})$/);return m&&PT[m[1]]?[m[1],clamp(+m[2],70,170)]:null;}).filter(Boolean);
      /* 球種最多 6 種（鍵盤 1～6），同一種球只留第一個 */const seen=new Set(),ar2=ars.filter(a=>!seen.has(a[0])&&seen.add(a[0])).slice(0,6);if(ar2.length)p.ars=ar2;else bad=p.n;});
    if(!T.pitchers.some(p=>p.role==='SP'))T.pitchers[0].role='SP';return bad;};
  const persist=()=>{LS.set('bd_teams',TEAMS.filter(t=>!isFan(t)&&!t._tmp));PRE=null;};
  T.bench=T.bench||[];
  document.querySelectorAll('#overlay [data-tm]').forEach(b=>b.onclick=()=>{readForm();persist();showEditor(+b.dataset.tm,inGame);});
  document.querySelectorAll('#overlay [data-del]').forEach(b=>b.onclick=()=>{readForm();T.pitchers.splice(+b.dataset.del,1);if(!T.pitchers.some(p=>p.role==='SP'))T.pitchers[0].role='SP';persist();showEditor(ti,inGame);});
  $('#addp').onclick=()=>{readForm();T.pitchers.push({n:'新投手',hand:'R',slot:'over',role:'RP',ctl:70,stuff:1,sta:30,ars:[['FF',145],['SL',130]],tr:[]});persist();showEditor(ti,inGame);};
  $('#addb').onclick=()=>{readForm();T.bench.push({n:'新板凳',pos:'DH',bat:'R',con:65,pow:65,eye:65,spd:65,tr:[]});persist();showEditor(ti,inGame);};
  if($('#delb'))$('#delb').onclick=()=>{readForm();T.bench.pop();persist();showEditor(ti,inGame);};
  $('#addt').onclick=()=>{readForm();const n=JSON.parse(JSON.stringify(TEAMS[ti]));n.id='custom'+Date.now();n.name='新球隊';n.abbr='NEW';n.color='#2a9d8f';n.trim='#f4a261';TEAMS.push(n);persist();showEditor(TEAMS.length-1,inGame);};
  if($('#delt'))$('#delt').onclick=()=>{TEAMS.splice(ti,1);remapAfterTeamDelete(ti);MENU.my=0;MENU.opp=1;persist();showEditor(0,inGame);};
  $('#ebk').onclick=()=>{readForm();persist();showMenu(inGame);};
  $('#ert').onclick=()=>{const d=DEFAULT_TEAMS.find(x=>x.id===T.id);if(!d){msg('這是自訂球隊，沒有預設可以恢復。');return;}TEAMS[ti]=JSON.parse(JSON.stringify(d));persist();showEditor(ti,inGame);};
  $('#eall').onclick=()=>{TEAMS=JSON.parse(JSON.stringify(DEFAULT_TEAMS));LS.del('bd_teams');/* 隊伍順序整個重來：進行中的錦標賽、季賽、自動存檔都作廢 */LS.del('bd_tour');LS.del('bd_season');LS.del('bd_save');LS.del('bd_draft');PRE=null;MENU.my=0;MENU.opp=1;showEditor(0,inGame);};
  $('#esv').onclick=()=>{const bad=readForm();persist();msg(bad?`已儲存（${bad} 的球種格式看不懂，保留原本設定）`:'已儲存。');};
  $('#exp').onclick=()=>{readForm();persist();$('#json').value=JSON.stringify(TEAMS,null,1);msg('已匯出，可以複製給朋友。');};
  $('#cpy').onclick=()=>{const t=$('#json').value;if(!t){msg('先按「匯出」');return;}try{navigator.clipboard.writeText(t).then(()=>msg('已複製到剪貼簿。'),()=>{$('#json').select();msg('請手動複製（已全選）。');});}catch(e){$('#json').select();msg('請手動複製（已全選）。');}};
  $('#imp').onclick=()=>{try{const arr=sanitizeTeams(JSON.parse($('#json').value));TEAMS=arr;persist();MENU.my=0;MENU.opp=Math.min(1,arr.length-1);msg(`匯入成功：${arr.length} 支球隊。`);setTimeout(()=>showEditor(0,inGame),600);}catch(e){msg('匯入失敗：'+(e.message||'JSON 格式錯誤'));}};
}
function showRecords(inGame){
  const rec=LS.get('bd_rec',[]),w=rec.filter(r=>r.res==='W').length,l=rec.filter(r=>r.res==='L').length,c=career();
  showOverlay(`<div class="panel"><h1>生涯、成就與戰績</h1>
  <h3>生涯數據（單人模式）</h3><div class="cols"><div class="help" style="margin-top:0">出賽 <b>${c.games}</b>　勝場 <b>${c.wins}</b><br>安打 <b>${c.hits}</b>　全壘打 <b>${c.hr}</b>　盜壘 <b>${c.sb}</b><br>最遠全壘打 <b>${c.longest} m</b></div>
   <div class="help" style="margin-top:0">投手三振 <b>${c.k}</b><br>最快三振球速 <b>${c.fastK} km/h</b><br>殘局挑戰 <b>${c.scen.length}/${SCENARIOS.length}</b></div></div>
  <h3>成就（${c.ach.length}/${Object.keys(ACH).length}）</h3><div class="row">${Object.entries(ACH).map(([k,v])=>`<span class="badge ${c.ach.includes(k)?'on':''}">${c.ach.includes(k)?'★':'☆'} ${(k==='flip'||k==='roll')&&!c.ach.includes(k)?'？？？（隱藏彩蛋）':v}</span>`).join('')}</div>
  <h3>最近戰績（${w} 勝 ${l} 敗）</h3>
  <div class="scroll"><table class="ls"><tr><th>日期</th><th>模式</th><th>客隊</th><th>比分</th><th>主隊</th><th>結果</th></tr>
  ${rec.slice().reverse().map(r=>`<tr><td>${new Date(r.d).toLocaleDateString('zh-TW')}</td><td>${r.pvp?'雙人':'單人'}</td><td>${esc(r.a)}</td><td>${r.sa} : ${r.sh}</td><td>${esc(r.h)}</td><td>${r.res==='W'?'勝':r.res==='L'?'敗':r.res==='T'?'和':'—'}</td></tr>`).join('')||'<tr><td colspan="6">還沒有紀錄</td></tr>'}</table></div>
  <button class="go" id="rbk">回選單</button>${rec.length?'<button class="opt sec" id="rcl">清除戰績（生涯與成就保留）</button>':''}</div>`);
  $('#rbk').onclick=()=>showMenu(inGame);if($('#rcl'))$('#rcl').onclick=()=>{LS.set('bd_rec',[]);showRecords(inGame);};
}
function gameOver(){
  G.state='over';G.over=true;G.paused=true;LS.del('bd_save');updateControls();
  const win=G.tie?-1:(G.score[0]>G.score[1]?0:1),hi=G.human.indexOf(true),youWin=!G.pvp&&win>=0&&G.human[win];
  let title=G.tie?'和局':`${G.teams[win].def.name} 獲勝！`;
  if(!G.pvp&&!G.tie)title=youWin?(G.walkoff?'再見勝！你贏了！':'你贏了！'):'惜敗…再來一場！';
  if(G.mode==='scenario')title=youWin?'挑戰成功！':'挑戰失敗…';
  const cand=G.teams.filter((t,i)=>win<0||i===win).flatMap(t=>[
    ...[...t.lineup,...(t.subs||[]).map(s=>s.o)].map(p=>({t,txt:`${p.st.h}-${p.st.ab}${p.st.hr?'，'+p.st.hr+' 支全壘打':''}，${p.st.rbi} 打點${p.st.sb?'，'+p.st.sb+' 盜壘':''}`,n:p.n,sc:p.st.h*2+p.st.d+p.st.t*2+p.st.hr*3+p.st.rbi*1.5+p.st.r+(p.st.bb+p.st.hbp)*.5+p.st.sb*.5})),
    ...t.pitchers.filter(p=>p.used&&!p.rest).map(p=>({t,txt:`${Math.floor(p.st.outs/3)}.${p.st.outs%3} 局 ${p.st.k} 次三振 ${p.st.er} 自責分`,n:p.n,sc:p.st.outs/3*1.6+p.st.k*.6-p.st.er*2-p.st.r*.5-(p.st.h+p.st.bb)*.3}))]);
  cand.sort((a,b)=>b.sc-a.sc);const mvp=cand[0];
  /* 生涯與成就（單人） */
  if(!G.pvp&&hi>=0){const c=career(),T=G.teams[hi],opp=G.teams[1-hi];c.games++;if(youWin)c.wins++;LS.set('bd_career',c);
    if(youWin)unlock('firstWin');const allB=[...T.lineup,...(T.subs||[]).map(s=>s.o)].filter(Boolean);/* 被代打／代跑換下場的球員也算 */if(allB.some(p=>p.st.hr>=3))unlock('hr3');if(allB.reduce((a,p)=>a+(p.st.sb||0),0)>=5)unlock('steal5');
    if(T.pitchers.reduce((a,p)=>a+p.st.k,0)>=10)unlock('k10');/* 完封、無安打需要完整 9 局制 */if(youWin&&G.score[1-hi]===0&&G.N>=9)unlock('shutout');if(G.hits[1-hi]===0&&!G.tie&&G.mode!=='scenario'&&G.N>=9)unlock('noHit');if(youWin&&G.walkoff)unlock('walkoff');
    if(G.mode==='scenario'&&youWin){const c2=career();if(!c2.scen.includes(G.cfg.scen)){c2.scen.push(G.cfg.scen);LS.set('bd_career',c2);}if(career().scen.length>=SCENARIOS.length)unlock('scenAll');}}
  /* 系列賽 */
  const ser=G.cfg.series;let serMsg='',serNext=false;
  if(ser&&ser.n>1&&G.tie){ser.ties=(ser.ties||0)+1;ser.tired=G.teams.map(t=>Object.fromEntries(t.pitchers.filter(p=>p.used&&!p.rest).map(p=>[p.n,p.pc])));serMsg=`和局不算勝負，系列賽繼續：${G.teams[0].def.abbr} ${ser.wins[0]} - ${ser.wins[1]} ${G.teams[1].def.abbr}`;serNext=true;ser.game++;}
  else if(ser&&ser.n>1&&!G.tie){ser.wins[win]++;const need=Math.ceil(ser.n/2);
    ser.tired=G.teams.map(t=>Object.fromEntries(t.pitchers.filter(p=>p.used&&!p.rest).map(p=>[p.n,p.pc])));
    if(ser.wins[win]>=need){serMsg=`${G.teams[win].def.name} 以 ${ser.wins[win]}-${ser.wins[1-win]} 贏得系列賽！`;if(!G.pvp&&G.human[win])unlock('series');}
    else{serMsg=`系列賽 ${G.teams[0].def.abbr} ${ser.wins[0]} - ${ser.wins[1]} ${G.teams[1].def.abbr}`;serNext=true;ser.game++;}}
  if(G.cfg.tour)tourRecord(G.score[0],G.score[1]);
  if(G.cfg.season)seasonRecord(G.score[0],G.score[1]);
  const rec=LS.get('bd_rec',[]);rec.push({d:Date.now(),pvp:G.pvp,a:G.teams[0].def.name,h:G.teams[1].def.name,sa:G.score[0],sh:G.score[1],res:G.pvp?'-':G.tie?'T':(youWin?'W':'L')});LS.set('bd_rec',rec.slice(-30));
  showOverlay(`<div class="panel"><h1>${title}</h1><div class="tag">終場 ${esc(G.teams[0].def.abbr)} ${G.score[0]} : ${G.score[1]} ${esc(G.teams[1].def.abbr)}${G.tie?'（延長賽打完仍平手）':''}${serMsg?'｜'+serMsg:''}</div>
  ${lineTable()}
  ${mvp?`<h3>本場 MVP</h3><div class="help" style="margin-top:0"><b>${esc(mvp.n)}</b>（${esc(mvp.t.def.abbr)}）　${mvp.txt}</div>`:''}
  <div class="cols">${statTables(G.teams[0])}${statTables(G.teams[1])}</div><h3>逐打席紀錄</h3>${logHTML()}
  ${G.cfg.season?'<button class="go" id="seasongo">回到季賽</button>':G.cfg.tour?'<button class="go" id="tourgo">回到錦標賽</button>':serNext?'<button class="go" id="next">下一場</button>':G.mode==='scenario'?'<button class="go" id="again">再挑戰一次</button>':'<button class="go" id="again">再來一場</button>'}<button class="opt sec" id="tomenu">回主選單</button></div>`);
  if($('#tourgo'))$('#tourgo').onclick=()=>{G=null;updateControls();showTour();};
  if($('#seasongo'))$('#seasongo').onclick=()=>{G=null;updateControls();showSeason();};
  if($('#next'))$('#next').onclick=()=>{MENU.mode=G.pvp?'pvp':'ai';showPregame(false,ser);};
  if($('#again'))$('#again').onclick=()=>{if(G.mode==='scenario')startScenario(G.cfg.scen);else{const c={...G.cfg,series:G.cfg.series&&G.cfg.series.n>1?{n:G.cfg.series.n,wins:[0,0],game:1,tired:[{},{}]}:null};c.t=[null,null];newGame(c);}};
  $('#tomenu').onclick=()=>{G=null;showMenu(false);updateControls();};
}

/* ================= ABS 電子好球帶挑戰 ================= */
function edgeDist(x,y){const ix=ZONE.hw+BR-Math.abs(x),iy=Math.min(y-(ZONE.bot-BR),(ZONE.top+BR)-y);return Math.min(ix,iy);}
/* 主審微誤差：壓線附近偶爾判錯 */
function umpCall(P,r){
  P.trueCall=r;if(!SET.ump||isDerby()||(r!=='ball'&&r!=='strike_c'))return r;
  const d=edgeDist(P.fx,P.fy);if(Math.abs(d)<.03&&Math.random()<.32){P.blown=true;return r==='ball'?'strike_c':'ball';}return r;
}
function allPl(){return G.teams.flatMap(t=>[...t.lineup,...(t.bench||[]),...t.pitchers]);}
function walkSnap(){const pit=curPitcher();G._walkSnap={mom:G.mom?[...G.mom]:null,surge:G.surge?[...G.surge]:null,surgeMsg:G.surgeMsg,visit:G.visit,bbr:pit._bbr,pv:pit._visited,over:G.over,bases:G.bases.slice(),score:G.score.slice(),line:JSON.parse(JSON.stringify(G.line)),st:allPl().map(p=>JSON.stringify(p.st)),logLen:G.log.length,ue:G.ueAll,owp:G.overPending,wo:G.walkoff,b:G.b};}
function restoreWalk(S){G.bases=S.bases;G.score=S.score;G.line=S.line;allPl().forEach((p,i)=>{if(S.st[i])p.st=JSON.parse(S.st[i]);});G.log.length=Math.min(G.log.length,S.logLen);G.ueAll=S.ue;G.overPending=S.owp;G.walkoff=S.wo;G.abOver=false;G._walkSnap=null;
  /* 一起還原氣勢、氣勢爆發、捕手上丘 */if(S.mom)G.mom=S.mom;if(S.surge)G.surge=S.surge;G.surgeMsg=S.surgeMsg;G.visit=S.visit;const pit=curPitcher();pit._bbr=S.bbr;pit._visited=S.pv;G.over=!!S.over;}
function chalTeamFor(call){/* 誰被判吃虧 */return call==='strike_c'?G.half:1-G.half;}
function setupChallenge(P,kind,abOverByBall,extra){
  G.chalOK=null;if(!SET.ump||isDerby()||!P||(kind!=='ball'&&kind!=='strike_c')||extra)return;
  if(kind==='ball'&&abOverByBall&&!G._walkSnap)return;
  const ti=chalTeamFor(kind);if(!G.chal||G.chal[ti]<=0)return;
  if(Math.abs(edgeDist(P.fx,P.fy))>.07)return;
  G.chalOK={ti,P,kind};
  if(!G.human[ti]){const lev=(G.s>=2||G.b>=2||G.bases.some(Boolean)||G.inning>=inn9(7));if(P.blown&&lev&&Math.random()<.6)G.aiChal={t:.7,P};}
  else G.timer=Math.max(G.timer,2.2);
}
function canChallenge(){return !!(G&&G.chalOK&&G.state==='result'&&!G.abs&&G.human[G.chalOK.ti]&&G.chal[G.chalOK.ti]>0);}
function doChallenge(){
  if(!G||!G.chalOK||G.abs||G.state!=='result')return;const c=G.chalOK;G.chalOK=null;
  G.abs={age:0,P:c.P,kind:c.kind,ti:c.ti,over:!!c.P.blown,applied:false,trump:!!(curBatter()&&curBatter().n==='唐納·川普'&&c.kind==='strike_c')};if(!c.P.blown)G.chal[c.ti]--;
  G.timer=Math.max(G.timer,3.2);G.big=null;SND.cue('ball');updateControls();
}
function absTick(dt){if(G.aiChal){G.aiChal.t-=dt;if(G.aiChal.t<=0){const P=G.aiChal.P;G.aiChal=null;if(G.chalOK&&G.chalOK.P===P&&G.state==='result')doChallenge();}}const A=G.abs;if(!A)return;A.age+=dt;if(A.age>1.5&&!A.applied){A.applied=true;if(A.over){applyOverturn(A);SND.cheer(.5,1);}}if(A.age>3.2)G.abs=null;}
/* 改判成三振時補跑三振該有的結算：氣勢、生涯紀錄、氣勢消耗、上丘判斷 */
function ovK(){const fi=1-G.half,pit=curPitcher();momAdd(fi,G.bases.some(Boolean)?12:7);pit.kStreak=(pit.kStreak||0)+1;if(humanPitching()&&G.pitch)careerEvent('k',Math.round(G.pitch.vel));surgeTick();dramaAB('strike_c',null);}
function applyOverturn(A){
  const bt=curBatter(),pit=curPitcher(),last=G.abPitches[G.abPitches.length-1];G.ump=null;G.emoB=null;G.emoP=null;
  if(A.kind==='strike_c'){/* 好球改壞球 */
    if(G.s>=3&&G.abOver){G.outs=Math.max(0,G.outs-1);pit.st.outs=Math.max(0,pit.st.outs-1);bt.st.ab--;bt.st.k--;pit.st.k--;(bt.st.pa||[]).pop();G.abOver=false;
      /* 撤銷三振已觸發的連鎖效果：氣勢、氣勢消耗、生涯紀錄、連續三振、上丘安撫、共軌重播、文字紀錄 */
      const K=G._kSnap;if(K){if(K.mom)G.mom=K.mom;if(K.surge)G.surge=K.surge;G.surgeMsg=null;try{if(K.car!=null)localStorage.setItem('bd_career',K.car);else localStorage.removeItem('bd_career');}catch(e){}
        pit.kStreak=K.ks;G.log.length=Math.min(G.log.length,K.logLen);Object.assign(pit,K.pf);bt._hitRun=K.hr;G.visit=K.visit;G._bpMsg=K.bpMsg;G._kSnap=null;}
      G.tunnel=null;G.comment=null;G.emoB=null;G.emoP=null;G.cheer=0;}
    G.s=Math.max(0,G.s-1);pit.st.str=Math.max(0,pit.st.str-1);if(last){last.kind='ball';const mx=pit.mix&&pit.mix[last.type];if(mx)mx.s=Math.max(0,mx.s-1);}G.b++;
    if(G.b>=4){bt.st.bb++;pit.st.bb++;const s0=G.score[G.half];advance('BB');const r=G.score[G.half]-s0;bt.st.rbi+=r;G.abOver=true;(bt.st.pa=bt.st.pa||[]).push('四壞');logPlay(`${bt.n} 挑戰成功改判四壞球${r?'，押回一分':''}`);checkWalkoff();if(G.overPending)G.over=true;surgeTick();dramaAB('ball',null);}
  }else if(G._walkSnap&&G.abOver&&G.b>=4){/* 四壞保送改判好球：還原保送前的狀態 */
    const S=G._walkSnap;restoreWalk(S);G.b=3;pit.st.str++;if(last){last.kind='strike_c';const mx=pit.mix&&pit.mix[last.type];if(mx)mx.s++;}G.s++;
    if(G.s>=3){G.abOver=true;bt.st.ab++;bt.st.k++;pit.st.k++;outRec();(bt.st.pa=bt.st.pa||[]).push('三振');logPlay(`${bt.n} 挑戰後改判三振`);ovK();}
    else logPlay(`${bt.n} 的保送挑戰成功，改判好球`);
  }else{/* 壞球改好球 */
    G.b=Math.max(0,G.b-1);pit.st.str++;if(last){last.kind='strike_c';const mx=pit.mix&&pit.mix[last.type];if(mx)mx.s++;}G.s++;
    if(G.s>=3){G.abOver=true;bt.st.ab++;bt.st.k++;pit.st.k++;outRec();(bt.st.pa=bt.st.pa||[]).push('三振');logPlay(`${bt.n} 挑戰後改判三振`);ovK();}
  }
  G.timer=Math.max(G.timer,1.8);updateControls();
}
function drawABS(g){
  const A=G.abs;if(!A)return;const fs=clamp(Math.round(Math.min(H/30,W/40)),10,20),a=clamp(Math.min(A.age*5,(3-A.age)*3),0,1),w=Math.min(W*.5,fs*16),h=w*1.05,x=W/2-w/2,y=H*.18;
  g.save();g.globalAlpha=a;rr(g,x,y,w,h,8);g.fillStyle='rgba(6,10,22,.95)';g.fill();g.strokeStyle='#34e0e6';g.lineWidth=2;g.stroke();
  g.font=`800 ${fs}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle='#34e0e6';g.fillText('ABS 鷹眼判定',W/2,y+fs*1.2);
  const sc=w*.55/(ZONE.hw*2+.3),cx=W/2,cy=y+h*.55,zx=v=>cx+v*sc,zy=v=>cy-(v-(ZONE.top+ZONE.bot)/2)*sc;
  g.fillStyle='rgba(52,224,230,.08)';g.fillRect(zx(-ZONE.hw),zy(ZONE.top),ZONE.hw*2*sc,(ZONE.top-ZONE.bot)*sc);g.strokeStyle='#fff';g.lineWidth=2;g.strokeRect(zx(-ZONE.hw),zy(ZONE.top),ZONE.hw*2*sc,(ZONE.top-ZONE.bot)*sc);
  /* 川普：好球帶被硬生生往外拉大（FAKE ZONE），把那顆球「圈」成壞球的反向演出 */
  if(A.trump){const st=ease(clamp((A.age-.2)/1.1,0,1)),ex=.22*st+.02*Math.sin(A.age*20)*st;g.save();g.setLineDash([6,4]);g.strokeStyle='#ff4d5e';g.lineWidth=2.5;g.strokeRect(zx(-ZONE.hw-ex),zy(ZONE.top+ex),(ZONE.hw+ex)*2*sc,(ZONE.top-ZONE.bot+ex*2)*sc);g.setLineDash([]);
    if(st>.3){g.globalAlpha=a*clamp((st-.3)*3,0,1);g.font=`900 ${fs*.9}px ${FONT}`;g.fillStyle='#ff4d5e';g.fillText('FAKE ZONE!',W/2,y+h*.22);}g.restore();}
  const k=ease(clamp(A.age/1.2,0,1)),bx=zx(A.P.fx),by=zy(A.P.fy),r=BR*sc;g.strokeStyle='rgba(255,255,255,.35)';g.setLineDash([4,4]);g.beginPath();g.moveTo(cx,y+h);g.lineTo(lerp(cx,bx,k),lerp(y+h,by,k));g.stroke();g.setLineDash([]);
  if(k>=1){g.fillStyle=A.P.trueCall==='strike_c'?'#ff4d5e':'#3fd47a';g.beginPath();g.arc(bx,by,r,0,7);g.fill();g.strokeStyle='#fff';g.lineWidth=2;g.stroke();
    g.font=`800 ${fs*1.1}px ${FONT}`;g.fillStyle='#fff';g.fillText(A.P.trueCall==='strike_c'?'實際：好球（壓線）':'實際：壞球',W/2,y+h-fs*2.2);}
  if(A.age>1.5){g.font=`900 ${fs*1.3}px ${FONT}`;g.fillStyle=A.over?'#3fd47a':'#ff7a7a';g.fillText(A.over?'判決推翻！':'維持原判',W/2,y+fs*2.6);g.font=`600 ${fs*.78}px ${FONT}`;g.fillStyle='#b8c6e0';
    g.fillText(A.over?`改判${A.kind==='strike_c'?'壞球':'好球'}・${G.teams[A.ti].def.abbr} 挑戰成功，次數保留`:`${G.teams[A.ti].def.abbr} 剩 ${G.chal[A.ti]} 次挑戰`,W/2,y+h-fs*.8);}
  g.restore();
}

/* ================= 捕手暗號建議 ================= */
function newCall(){if(!SET.catcher||!G||!humanPitching()||G.pvp||isDerby()||G.pchal){G.call=null;return;}const c=aiChoosePitch();G.call={type:c.type,x:c.tx,y:c.ty};}
function applyCall(){const c=G&&G.call;if(!c||G.state!=='aim')return;G.pType=c.type;G.hover={x:c.x,y:c.y};if(!blindPitch())buildPitchButtons();updateControls();}
function hitCall(p){const c=G&&G.call;if(!c||!humanPitching())return false;const q=proj(c.x,c.y,0),r=BR*S0*2.2+16;if(Math.hypot(p.x-q.x,p.y-q.y)<r)return true;const B=G._callBox;return !!(B&&p.x>=B.x&&p.x<=B.x+B.w&&p.y>=B.y&&p.y<=B.y+B.h);}
function drawCall(g){
  const c=G.call;if(!c||G.state!=='aim'||!humanPitching())return;const fs=clamp(Math.round(Math.min(H/30,W/40)),10,20),p=proj(c.x,c.y,0),r=BR*S0*2.2+Math.sin(G.clock*5)*2;
  g.save();g.strokeStyle='#34e0e6';g.lineWidth=2;g.setLineDash([3,3]);g.beginPath();g.arc(p.x,p.y,r,0,7);g.stroke();g.setLineDash([]);
  const t=`捕手暗號：${PT[c.type].s}（${INPUT.touch?'點圈套用':'U 套用'}）`;g.font=`700 ${fs*.8}px ${FONT}`;const w=g.measureText(t).width+16,zl=proj(-ZONE.hw,ZONE.top,0),zr=proj(ZONE.hw,ZONE.top,0),x0c=batSide()==='R'?zr.x+12:zl.x-w-12;let lo=8,hi=W-w-8;{const pb=$('#pitchBtns');if(INPUT.touch&&!PORTRAIT&&pb&&pb.getClientRects().length&&getComputedStyle(pb).position==='fixed'){const r=pb.getBoundingClientRect(),c=cv.getBoundingClientRect(),k=W/c.width,L=(r.left-c.left)*k,R=(r.right-c.left)*k;if(SET.hand==='L')lo=Math.max(lo,R+8);else hi=Math.min(hi,L-w-8);}}const x=clamp(x0c,lo,Math.max(lo,hi)),y=zl.y;G._callBox={x,y,w,h:fs*1.5};/* 暗號框放在打者另一側 */
  rr(g,x,y,w,fs*1.5,4);g.fillStyle='rgba(8,14,30,.86)';g.fill();g.fillStyle='#34e0e6';g.fillRect(x,y,3,fs*1.5);g.fillStyle='#fff';g.textAlign='left';g.textBaseline='middle';g.fillText(t,x+9,y+fs*.75);g.restore();
}
function followsCall(){const c=G.call;return !!(c&&G.pType===c.type&&Math.hypot(G.aim.x-c.x,G.aim.y-c.y)<.12);}

/* ================= 打擊練習 ================= */
function bpPending(){
  const D=G.derby,bp=D.bp,p=curPitcher(),side=batSide()==='R'?-1:1;let ars=p.ars;if(bp.t!=='all'){const f=ars.filter(a=>a[0]===bp.t);if(f.length)ars=f;}
  const [type,vel]=ars[(Math.random()*ars.length)|0];let tx,ty;
  const inX=()=>side*rnd(.06,.2),outX=()=>-side*rnd(.06,.2),zx=()=>rnd(-.2,.2),zyv=()=>rnd(ZONE.bot+.06,ZONE.top-.06);
  switch(bp.l){case 'zone':tx=zx();ty=zyv();break;case 'in':tx=inX();ty=zyv();break;case 'out':tx=outX();ty=zyv();break;case 'high':tx=zx();ty=rnd(ZONE.top-.18,ZONE.top-.03);break;case 'low':tx=zx();ty=rnd(ZONE.bot+.03,ZONE.bot+.18);break;
    default:{const c=aiChoosePitch();tx=c.tx;ty=c.ty;}}
  return {pitcher:p,type,vel,tx,ty,sd:(.03+(100-p.ctl)*.001),dv:0,ds:1};
}
function endBPPitch(kind,info){
  const S=G.derby.st;let t='',sub='',col='#fff';S.n++;
  if(kind==='inplay'){S.sw++;S.ct++;if(info.ev>=150)S.hard++;if(info.type==='HR')S.hr++;t=info.type==='HR'?'全壘打！':HITS.has(info.type)?'安打':'出局';sub=`初速 ${Math.round(info.ev)} km/h｜仰角 ${Math.round(info.la)}°${info.ground?'':'｜'+Math.round(info.D)+' m'}`;col=info.type==='HR'?'#ffd23f':HITS.has(info.type)?'#9ff2b6':'#9fd0ff';}
  else if(kind==='foul'){S.sw++;S.ct++;t='界外';col='#ffd23f';}
  else if(kind==='strike_s'){S.sw++;t='揮空';col='#ff7a7a';}
  else{t=kind==='strike_c'?'好球（沒揮）':'壞球（沒揮）';col='#ccc';}
  showResult(t,sub,col,kind==='inplay'?1.4:.8,false);
}

/* ================= 錦標賽（6 隊：分組循環 → 準決賽 → 冠軍戰） ================= */
function poisson(l){let L=Math.exp(-l),k=0,p=1;do{k++;p*=Math.random();}while(p>L);return k-1;}
function simGame(a,b,inn=9){const fI=inn/9,A=teamRating(TEAMS[a]),B=teamRating(TEAMS[b]),la=fI*4.3*Math.pow(A.bat/78,2.2)*Math.pow(80/B.pit,1.6),lb=fI*4.3*Math.pow(B.bat/78,2.2)*Math.pow(80/A.pit,1.6);
  let x=poisson(la),y=poisson(lb);while(x===y){if(Math.random()<la/(la+lb))x++;else y++;}return [x,y];}
function tourNew(my){
  const ids=[my,...TEAMS.map((_,i)=>i).filter(i=>i!==my&&!String(TEAMS[i].id).startsWith('fan_'))].slice(0,6);if(ids.length<6)return null;
  const rest=ids.slice(1).sort(()=>Math.random()-.5),A=[my,...rest.slice(0,2)],B=rest.slice(2,5);
  const T={my,A,B,games:[],stage:'group',round:0,champ:null,out:false,inn:MENU.inn||9};
  T.sched=[[[A[0],A[1]],[B[0],B[1]]],[[A[0],A[2]],[B[0],B[2]]],[[A[1],A[2]],[B[1],B[2]]]];LS.set('bd_tour',T);return T;}
function tourTable(T,grp){const row=Object.fromEntries(grp.map(i=>[i,{i,w:0,l:0,t:0,rf:0,ra:0}]));
  T.games.filter(g=>g.stage==='group').forEach(g=>{if(!row[g.a]||!row[g.b])return;const ra=row[g.a],rb=row[g.b];ra.rf+=g.sa;ra.ra+=g.sb;rb.rf+=g.sb;rb.ra+=g.sa;if(g.sa>g.sb){ra.w++;rb.l++;}else if(g.sb>g.sa){rb.w++;ra.l++;}else{ra.t++;rb.t++;}});
  return Object.values(row).sort((x,y)=>(y.w*2+y.t)-(x.w*2+x.t)||(y.rf-y.ra)-(x.rf-x.ra));}
function tourSimRound(T){/* 把這輪沒有你的比賽跑完 */const r=T.sched[T.round]||[];r.forEach(([a,b])=>{if(a===T.my||b===T.my)return;if(T.games.some(g=>g.stage==='group'&&g.r===T.round&&g.a===a&&g.b===b))return;const [x,y]=simGame(a,b,T.inn||9);T.games.push({stage:'group',r:T.round,a,b,sa:x,sb:y});});}
function tourAdvance(T){
  if(T.stage==='group'){
    while(T.round<3){tourSimRound(T);const mine=T.sched[T.round].some(p=>p.includes(T.my)),played=T.games.some(g=>g.stage==='group'&&g.r===T.round&&(g.a===T.my||g.b===T.my));if(mine&&!played)break;T.round++;}
    if(T.round>=3){const a=tourTable(T,T.A),b=tourTable(T,T.B);T.semi=[[a[0].i,b[1].i],[b[0].i,a[1].i]];T.stage='semi';if(!T.semi.some(p=>p.includes(T.my)))T.out=true;}}
  if(T.stage==='semi'){T.semi.forEach(([a,b])=>{if(a!==T.my&&b!==T.my&&!T.games.some(g=>g.stage==='semi'&&g.a===a&&g.b===b)){const [x,y]=simGame(a,b,T.inn||9);T.games.push({stage:'semi',a,b,sa:x,sb:y});}});
    const sg=T.games.filter(g=>g.stage==='semi');if(sg.length===2){const win=g=>g.sa>g.sb?g.a:g.b;T.final=T.semi.map(([a,b])=>win(sg.find(g=>(g.a===a&&g.b===b)||(g.a===b&&g.b===a))));T.stage='final';if(!T.final.includes(T.my))T.out=true;}}
  if(T.stage==='final'){if(!T.games.some(g=>g.stage==='final')&&!T.final.includes(T.my)){const [a,b]=T.final,[x,y]=simGame(a,b,T.inn||9);T.games.push({stage:'final',a,b,sa:x,sb:y});}
    const f2=T.games.find(g=>g.stage==='final');if(f2){T.champ=f2.sa>f2.sb?f2.a:f2.b;T.stage='done';if(T.champ!==T.my)T.out=true;}}
  LS.set('bd_tour',T);return T;}
function tourNextOpp(T){if(T.stage==='group'){const m=(T.sched[T.round]||[]).find(([a,b])=>a===T.my||b===T.my);return m?(m[0]===T.my?m[1]:m[0]):null;}
  if(T.stage==='semi'){const m=T.semi.find(p=>p.includes(T.my));return m?(m[0]===T.my?m[1]:m[0]):null;}if(T.stage==='final'){return T.final[0]===T.my?T.final[1]:T.final[0];}return null;}
function tourRecord(sa,sb){const T=LS.get('bd_tour',null);if(!T)return null;const c=G.cfg.tour,opp=c.opp,my=T.my,mine=G.human[0]?[sa,sb]:[sb,sa];
  T.games.push({stage:T.stage,r:T.round,a:my,b:opp,sa:mine[0],sb:mine[1]});
  return tourAdvance(T);}
function showTour(){
  let T=LS.get('bd_tour',null);const nm=i=>esc(TEAMS[i]?TEAMS[i].name:'?');
  if(!T){showOverlay(`<div class="panel" style="max-width:640px"><h1>錦標賽</h1><div class="tag">選好「你的球隊」後開始：6 隊分兩組循環賽，每組前兩名進準決賽，最後冠軍戰。沒有你的比賽由電腦依戰力模擬。</div>
    <button class="go" id="tnew">用 ${nm(MENU.my)} 開始錦標賽</button><button class="opt sec" id="tbk">回選單</button></div>`);
    $('#tnew').onclick=()=>{const t=tourNew(MENU.my);if(!t){alert('錦標賽需要 6 支球隊（不含夢幻隊），請先到「編輯名單」新增球隊。');return;}showTour();};$('#tbk').onclick=()=>showMenu(false);return;}
  const tbl=g=>`<table class="ls"><tr><th>球隊</th><th>勝</th><th>敗</th><th>和</th><th>得失分</th></tr>${tourTable(T,g).map(r=>`<tr${r.i===T.my?' class="now"':''}><td class="tm">${nm(r.i)}</td><td>${r.w}</td><td>${r.l}</td><td>${r.t}</td><td>${r.rf-r.ra>0?'+':''}${r.rf-r.ra}</td></tr>`).join('')}</table>`;
  const res=T.games.map(g=>`<div>${{group:'小組賽',semi:'準決賽',final:'冠軍戰'}[g.stage]}：${nm(g.a)} <b>${g.sa}:${g.sb}</b> ${nm(g.b)}</div>`).join('');
  const opp=T.out||T.stage==='done'?null:tourNextOpp(T);
  const status=T.stage==='done'?(T.champ===T.my?'🏆 你拿下冠軍！':`冠軍：${nm(T.champ)}`):T.out?'你被淘汰了。':`下一戰（${{group:'小組賽第 '+(T.round+1)+' 輪',semi:'準決賽',final:'冠軍戰'}[T.stage]}）：${nm(T.my)} vs ${nm(opp)}`;
  showOverlay(`<div class="panel"><h1>錦標賽</h1><div class="tag">${status}</div>
   <div class="cols"><div><h3>A 組</h3>${tbl(T.A)}</div><div><h3>B 組</h3>${tbl(T.B)}</div></div>
   ${T.semi?`<h3>準決賽</h3><div class="help" style="margin-top:0">${T.semi.map(([a,b])=>`${nm(a)} vs ${nm(b)}`).join('<br>')}</div>`:''}
   ${T.final?`<h3>冠軍戰</h3><div class="help" style="margin-top:0">${nm(T.final[0])} vs ${nm(T.final[1])}</div>`:''}
   <h3>賽果</h3><div class="help scroll" style="margin-top:0;max-height:160px">${res||'還沒開打'}</div>
   ${opp!=null?'<button class="go" id="tplay">開打下一戰</button>':''}<button class="opt" id="tquit">${T.stage==='done'||T.out?'結束錦標賽':'放棄錦標賽'}</button><button class="opt sec" id="tbk">回選單</button></div>`);
  if($('#tplay'))$('#tplay').onclick=()=>{SND.init();const home=T.games.length%2===0;/* 先進賽前設定選先發、調打序 */showPregame(false,null,{away:home?opp:T.my,home:home?T.my:opp,human:home?[false,true]:[true,false],inn:T.inn||MENU.inn,tired:[{},{}],tour:{opp,ko:T.stage!=='group'},label:T.stage==='group'?'錦標賽分組賽':'錦標賽淘汰賽',onBack:showTour});};
  $('#tquit').onclick=()=>{LS.del('bd_tour');showMenu(false);};$('#tbk').onclick=()=>showMenu(false);
}

/* ================= 夢幻選秀（蛇形） ================= */
const DSLOT_H=['C','1B','2B','3B','SS','LF','CF','RF','DH'],DSLOT_P=['SP','SP','SP','RP','CL'];
const hitRating=p=>Math.round((p.con*1.1+p.pow*1.1+p.eye*.5+p.spd*.3)/3);
function draftNew(){
  const pool=[];TEAMS.filter(t=>!String(t.id).startsWith('fan_')).forEach((t,ti)=>{[...t.lineup,...(t.bench||[])].forEach(p=>pool.push({k:'h',p:JSON.parse(JSON.stringify(p)),from:t.abbr}));t.pitchers.forEach(p=>pool.push({k:'p',p:JSON.parse(JSON.stringify(p)),from:t.abbr}));});
  const D={pool,me:{h:{},p:[],b:[]},cpu:{h:{},p:[],b:[]},pick:0,first:Math.random()<.5?'me':'cpu',total:16};LS.set('bd_draft',D);return D;}
function draftTurn(D){const r=Math.floor(D.pick/2),i=D.pick%2,order=r%2===0?[D.first,D.first==='me'?'cpu':'me']:[D.first==='me'?'cpu':'me',D.first];return order[i];}
function draftFits(T,e){T.b=T.b||[];if(e.k==='p')return T.p.length<5;if(!T.h[e.p.pos]&&DSLOT_H.includes(e.p.pos))return e.p.pos;if(!T.h.DH)return 'DH';if(T.b.length<2)return 'BN';
  /* 不會卡死：守位被選光時，可以把打者放到任何空著的守位（跨守位） */const emp=DSLOT_H.find(s=>!T.h[s]);return emp||false;}
function draftTake(D,who,idx){const e=D.pool[idx],T=D[who],f=draftFits(T,e);if(!f)return false;D.pool.splice(idx,1);
  if(e.k==='p'){T.p.push({...e.p});}else if(f==='BN'){T.b.push({...e.p,from:e.from});}else{T.h[f]={...e.p,pos:f,from:e.from};}D.pick++;LS.set('bd_draft',D);return true;}
function draftAI(D){const T=D.cpu,c=D.pool.map((e,i)=>({e,i,f:draftFits(T,e),v:(e.k==='p'?pitRating(e.p)*(T.p.length<3?1.05:.95):hitRating(e.p))+rnd(-3,3)})).filter(x=>x.f);
  const needP=5-T.p.length,needH=11-Object.keys(T.h).length-(T.b||[]).length;c.forEach(x=>{if(x.e.k==='p'&&needP/(needP+needH)>.45)x.v+=4;});const best=c.sort((a,b)=>b.v-a.v);if(best[0])draftTake(D,'cpu',best[0].i);else D.pick++;}
function showDraft(tab){
  let D=LS.get('bd_draft',null);if(!D)D=draftNew();tab=tab||'h';
  while(D.pick<D.total*2&&draftTurn(D)==='cpu')draftAI(D);LS.set('bd_draft',D);
  const done=D.pick>=D.total*2,me=D.me,roster=T=>`${DSLOT_H.map(s=>`<div><b>${s}</b> <span>${T.h[s]?esc(T.h[s].n)+' <small style="opacity:.6">'+esc(T.h[s].from||'')+'</small>':'<small style="opacity:.5">—</small>'}</span></div>`).join('')}${DSLOT_P.map((s,i)=>`<div><b>${T.p[i]?ROLE[T.p[i].role]||T.p[i].role:'投手'}</b> <span>${T.p[i]?esc(T.p[i].n):'<small style="opacity:.5">—</small>'}</span></div>`).join('')}${[0,1].map(i=>`<div><b>板凳</b> <span>${(T.b||[])[i]?esc(T.b[i].n):'<small style="opacity:.5">—</small>'}</span></div>`).join('')}`;
  const list=D.pool.map((e,i)=>({e,i})).filter(x=>x.e.k===tab).sort((a,b)=>(tab==='h'?hitRating(b.e.p)-hitRating(a.e.p):pitRating(b.e.p)-pitRating(a.e.p)));
  showOverlay(`<div class="panel"><h1>夢幻選秀</h1><div class="tag">${done?'選秀結束！':`第 ${Math.floor(D.pick/2)+1} 輪（共 ${D.total} 輪，蛇形順序，${D.first==='me'?'你先選':'電腦先選'}）。打者要填滿 9 個守位（守位不合可以放 DH）再加 2 位板凳，投手 5 人，保留各自原本的角色（先發、中繼、終結）。`}</div>
   <div class="cols"><div><h3>你的球隊</h3><div class="lu">${roster(me)}</div></div><div><h3>電腦</h3><div class="lu">${roster(D.cpu)}</div></div></div>
   ${done?'<button class="go" id="dplay">用夢幻隊開打</button>':`<div class="tabs"><button class="opt ${tab==='h'?'sel':''}" id="dth">打者</button><button class="opt ${tab==='p'?'sel':''}" id="dtp">投手</button></div>
   <div class="scroll" style="max-height:320px"><table class="ls"><tr><th>球員</th><th>原隊</th><th>${tab==='h'?'守位':'角色'}</th><th>${tab==='h'?'擊/力/眼/速':'控/威/體'}</th><th>評分</th><th></th></tr>
   ${list.map(({e,i})=>{const f=draftFits(me,e);return `<tr><td class="tm">${esc(e.p.n)}</td><td>${esc(e.from)}</td><td>${tab==='h'?e.p.pos:ROLE[e.p.role]||e.p.role}</td><td>${tab==='h'?`${e.p.con}/${e.p.pow}/${e.p.eye}/${e.p.spd}`:`${e.p.ctl}/${e.p.stuff}/${e.p.sta}`}</td><td>${tab==='h'?hitRating(e.p):pitRating(e.p)}</td><td><button class="opt" data-dp="${i}" ${f?'':'disabled'} style="width:auto;padding:3px 10px">${f&&f!==true&&f!==e.p.pos?'選（'+f+'）':'選'}</button></td></tr>`;}).join('')}</table></div>`}
   <button class="opt" id="dreset">重新選秀</button><button class="opt sec" id="dbk">回選單</button></div>`);
  document.querySelectorAll('#overlay [data-dp]').forEach(b=>b.onclick=()=>{const D2=LS.get('bd_draft',null);if(draftTurn(D2)!=='me')return;draftTake(D2,'me',+b.dataset.dp);showDraft(tab);});
  if($('#dth'))$('#dth').onclick=()=>showDraft('h');if($('#dtp'))$('#dtp').onclick=()=>showDraft('p');
  $('#dreset').onclick=()=>{LS.del('bd_draft');showDraft();};$('#dbk').onclick=()=>showMenu(false);
  if($('#dplay'))$('#dplay').onclick=()=>{const mk=(T,id,name,abbr,color,trim)=>({id,name,abbr,color,trim,lineup:(()=>{const bn=(T.b||[]).slice(),pool=D.pool.filter(e=>e.k==='h').map(e=>e.p);return DSLOT_H.map(s=>{let p=T.h[s];if(!p)p=bn.shift()||pool.find(q=>!Object.values(T.h).some(x=>x&&x.n===q.n));return {...p,pos:s};});})(),bench:(T.b||[]).map(p=>({...p})),pitchers:(()=>{const ps=T.p.map(p=>({...p}));if(!ps.some(p=>p.role==='SP')&&ps.length){const s=ps.slice().sort((a,b)=>b.sta-a.sta)[0];s.role='SP';}return ps;})()});
    const a=mk(D.me,'fan_me','夢幻隊（你）','YOU','#c2185b','#ffd54f'),b=mk(D.cpu,'fan_cpu','夢幻隊（電腦）','CPU','#37474f','#80deea');
    [a,b].forEach(t=>{const j=TEAMS.findIndex(x=>x.id===t.id);if(j>=0)TEAMS[j]=t;else TEAMS.push(t);});PRE=null;
    MENU.mode='ai';MENU.my=TEAMS.findIndex(x=>x.id==='fan_me');MENU.opp=TEAMS.findIndex(x=>x.id==='fan_cpu');LS.del('bd_draft');showPregame(false);};
}

/* ================= 圖表：落點分佈與球種比例 ================= */
function sprayHTML(ti){
  const pts=(G.spray||[]).filter(s=>s.h===ti),S=220,sc=S/135,X=v=>S/2+v*sc*.72,Y=v=>S-8-v*sc*.72;
  const fence=Array.from({length:19},(_,i)=>{const d=-45+i*5,r=fenceDist(d),t=d*Math.PI/180;return `${X(r*Math.sin(t))},${Y(r*Math.cos(t))}`;}).join(' ');
  const col=s=>s.type==='HR'?'#f5c518':HITS.has(s.type)?'#3fd47a':'#8a96ad';
  return `<svg viewBox="0 0 ${S} ${S}" style="width:100%;max-width:260px;background:#0f3a24;border-radius:8px"><polygon points="${X(0)},${Y(0)} ${fence} ${X(0)},${Y(0)}" fill="#1a5e36" stroke="#e2b23a"/>
   <polygon points="${X(0)},${Y(0)} ${X(19.4)},${Y(19.4)} ${X(0)},${Y(38.8)} ${X(-19.4)},${Y(19.4)}" fill="#c99556" opacity=".8"/>
   ${pts.map(s=>`<circle cx="${X(s.x)}" cy="${Y(s.z)}" r="4" fill="${col(s)}" stroke="#000" stroke-width=".6"><title>${esc(s.n)}：${esc(s.t)}</title></circle>`).join('')}</svg>
   <div class="tag">黃＝全壘打　綠＝安打　灰＝出局（${pts.length} 球）</div>`;}
function mixHTML(t){const ps=t.pitchers.filter(p=>p.used&&!p.rest&&p.mix);if(!ps.length)return '<div class="tag">還沒有投球紀錄</div>';
  return ps.map(p=>{const tot=Object.values(p.mix).reduce((a,m)=>a+m.n,0);return `<h4 style="margin:8px 0 4px">${esc(p.n)}（${tot} 球）</h4><table class="ls"><tr><th>球種</th><th>比例</th><th>好球率</th><th>均速</th></tr>${Object.entries(p.mix).sort((a,b)=>b[1].n-a[1].n).map(([k,m])=>`<tr><td>${PT[k].name}</td><td><span style="display:inline-block;height:8px;width:${Math.round(m.n/tot*80)}px;background:#34e0e6;border-radius:4px"></span> ${Math.round(m.n/tot*100)}%</td><td>${Math.round(m.s/m.n*100)}%</td><td>${Math.round(m.v/m.n)}</td></tr>`).join('')}</table>`;}).join('');}
function chartHTML(){return `<div class="cols">${[0,1].map(i=>`<div><h3>${esc(G.teams[i].def.name)} 打擊落點</h3>${sprayHTML(i)}<h3>${esc(G.teams[1-i].def.name)} 投手球種</h3>${mixHTML(G.teams[1-i])}</div>`).join('')}</div>`;}

/* ================= 新人物渲染 v2：3D 骨架＋貝茲肌肉輪廓＋夜場三層光影＋邊緣光 ================= */
const LIGHT={x:-.5,y:-.866};/* 主光（球場燈）在畫面左上 */
const RIMC='rgba(226,243,255,',NIGHT=[12,20,50];
const vadd=(a,b)=>[a[0]+b[0],a[1]+b[1],a[2]+b[2]],vsub=(a,b)=>[a[0]-b[0],a[1]-b[1],a[2]-b[2]],vmul=(a,k)=>[a[0]*k,a[1]*k,a[2]*k],vdot=(a,b)=>a[0]*b[0]+a[1]*b[1]+a[2]*b[2],vlen=a=>Math.hypot(a[0],a[1],a[2]),vnorm=a=>{const l=vlen(a)||1;return [a[0]/l,a[1]/l,a[2]/l];},vlerp=(a,b,t)=>[a[0]+(b[0]-a[0])*t,a[1]+(b[1]-a[1])*t,a[2]+(b[2]-a[2])*t];
const vcross=(a,b)=>[a[1]*b[2]-a[2]*b[1],a[2]*b[0]-a[0]*b[2],a[0]*b[1]-a[1]*b[0]];
let PJ=null,BOUNCE=null,LOWFX=false,LOWFX_USER=(typeof SET!=='undefined'&&SET.gfx==='low');const UP=[0,1,0],P3=v=>PJ?PJ(v):proj(v[0],v[1],v[2]),dep=p=>p.d!=null?p.d:CV.F/p.s,camPos=()=>[CV.x,CV.y,CV.z],toCam=p=>PJ?[0,0,-1]:vnorm(vsub(camPos(),p));
const hexRgb=h=>{const n=parseInt(h.slice(1),16);return [n>>16,(n>>8)&255,n&255];},rgbHex=a=>'#'+a.map(v=>Math.round(clamp(v,0,255)).toString(16).padStart(2,'0')).join('');
const litC=(c,k=.13)=>shade(c,k),drkC=(c,k=.28)=>rgbHex(hexRgb(c).map((v,i)=>v*(1-k)*.8+NIGHT[i]*.2*(1+k)));
/* 兩骨 IK：a→c，pole 決定關節彎向 */
function ik3(a,c,L1,L2,pole){const d=vsub(c,a);let D=vlen(d);const dir=vmul(d,1/(D||1));D=Math.min(D,L1+L2-.003);const x=(L1*L1-L2*L2+D*D)/(2*D),h=Math.sqrt(Math.max(0,L1*L1-x*x));const p=vnorm(vsub(pole,vmul(dir,vdot(pole,dir))));return vadd(a,vadd(vmul(dir,x),vmul(p,h)));}

/* ---------- 基本圖元 ---------- */
function limb(a,b,r1,r2,col,o={}){const pa=P3(a),pb=P3(b);return {k:'limb',a,b,pa,pb,ra:r1*pa.s,rb:r2*pb.s,r1,r2,col,o,z:(dep(pa)+dep(pb))/2+(o.dz||0)};}
function sph(c,r,col,o={}){const p=P3(c);return {k:'sph',c,p,r:r*p.s,col,o,z:dep(p)+(o.dz||0)};}
function fnPrim(c,fn,dz=0){return {k:'fn',fn,z:dep(P3(c))+dz};}
function limbGeo(P){const {pa,pb,ra,rb,o}=P,dx=pb.x-pa.x,dy=pb.y-pa.y,L=Math.hypot(dx,dy);if(L<.6)return null;const n={x:-dy/L,y:dx/L};
  let bp=o.base??.05,bm=o.base??.05,t=.5;
  if(o.bulge){const [dir,bt,amt]=o.bulge;t=bt;const m3=vlerp(P.a,P.b,bt),pm=P3(m3),pq=P3(vadd(m3,vmul(dir,.1))),bx=pq.x-pm.x,by=pq.y-pm.y,bl=Math.hypot(bx,by)||1,c=(bx*n.x+by*n.y)/bl;bp+=amt*Math.max(0,c);bm+=amt*Math.max(0,-c);}
  const rt=ra+(rb-ra)*t;return {n,cx:pa.x+dx*t,cy:pa.y+dy*t,cp:2*rt*(1+bp)-(ra+rb)/2,cm:2*rt*(1+bm)-(ra+rb)/2,an:Math.atan2(n.y,n.x)};}
function limbPath(g,P,q,keep){const {pa,pb,ra,rb}=P,{n,cx,cy,cp,cm,an}=q;if(!keep)g.beginPath();g.moveTo(pa.x+n.x*ra,pa.y+n.y*ra);g.quadraticCurveTo(cx+n.x*cp,cy+n.y*cp,pb.x+n.x*rb,pb.y+n.y*rb);
  g.arc(pb.x,pb.y,rb,an,an+Math.PI,true);g.quadraticCurveTo(cx-n.x*cm,cy-n.y*cm,pa.x-n.x*ra,pa.y-n.y*ra);g.arc(pa.x,pa.y,ra,an+Math.PI,an+2*Math.PI,true);g.closePath();}
function rimStyle(g,R,a){g.strokeStyle=RIMC+a+')';g.lineWidth=clamp(R*.14,.6,2.4);g.lineCap='round';if(R>5&&!LOWFX){g.shadowColor=RIMC+'.95)';g.shadowBlur=clamp(R*.4,1,5.5);}else g.shadowBlur=0;}
function drawLimb(g,P){const q=limbGeo(P),o=P.o,col=P.col;if(!q){drawSph(g,{p:P.pa,r:Math.max(P.ra,P.rb),col,o});return;}
  const {n,cx,cy}=q,dl=n.x*LIGHT.x+n.y*LIGHT.y,ls=dl>=0?1:-1,lx=n.x*ls,ly=n.y*ls,R=Math.max(P.ra,P.rb)*1.15;
  let gr;if(R<4)gr=col;else{gr=g.createLinearGradient(cx-lx*R,cy-ly*R,cx+lx*R,cy+ly*R);gr.addColorStop(0,drkC(col,o.dk??.3));gr.addColorStop(.28,drkC(col,.12));gr.addColorStop(.6,col);gr.addColorStop(.8,litC(col,o.lt??.07));gr.addColorStop(1,litC(col,(o.lt??.07)*.4));}
  limbPath(g,P,q);g.fillStyle=gr;g.fill();
  /* 地面反光：朝下的那一側帶一點紅土暖橘或草皮青綠 */
  if(BOUNCE&&!LOWFX&&R>2.5){const dn=ls>0?-1:1,down=(n.y*dn);if(down>.15){g.save();limbPath(g,P,q);g.clip();const c=ls>0?q.cm:q.cp;g.strokeStyle=`rgba(${BOUNCE},${.32*down})`;g.lineWidth=R*.55;g.beginPath();g.moveTo(P.pa.x-lx*P.ra,P.pa.y-ly*P.ra);g.quadraticCurveTo(cx-lx*c,cy-ly*c,P.pb.x-lx*P.rb,P.pb.y-ly*P.rb);g.stroke();g.restore();}}
  if(o.stripe||o.grip||o.spec){g.save();limbPath(g,P,q);g.clip();
    if(o.stripe){const [sc,lat]=o.stripe,m3=vlerp(P.a,P.b,.5);if(vdot(lat,toCam(m3))>-.25){const rm=(P.r1+P.r2)/2*1.06,p0=P3(vadd(P.a,vmul(lat,P.r1))),p1=P3(vadd(m3,vmul(lat,rm))),p2=P3(vadd(P.b,vmul(lat,P.r2)));
      g.strokeStyle=sc;g.lineWidth=Math.max(.7,.016*p1.s);g.beginPath();g.moveTo(p0.x,p0.y);g.quadraticCurveTo(2*p1.x-(p0.x+p2.x)/2,2*p1.y-(p0.y+p2.y)/2,p2.x,p2.y);g.stroke();}}
    if(o.grip){g.strokeStyle='rgba(235,235,240,.35)';g.lineWidth=Math.max(.6,P.ra*.35);for(let i=1;i<6;i++){const t=i/6,x=P.pa.x+(P.pb.x-P.pa.x)*t,y=P.pa.y+(P.pb.y-P.pa.y)*t;g.beginPath();g.moveTo(x+n.x*P.ra*1.2,y+n.y*P.ra*1.2);g.lineTo(x-n.x*P.ra*1.2+(P.pb.x-P.pa.x)*.06,y-n.y*P.ra*1.2+(P.pb.y-P.pa.y)*.06);g.stroke();}}
    if(o.spec){g.strokeStyle='rgba(255,255,255,.55)';g.lineWidth=Math.max(.6,P.rb*.22);g.beginPath();g.moveTo(P.pa.x+lx*P.ra*.4,P.pa.y+ly*P.ra*.4);g.lineTo(P.pb.x+lx*P.rb*.4,P.pb.y+ly*P.rb*.4);g.stroke();}
    g.restore();}
  if(o.rim!==false&&R>1&&!SIL){const a=(o.rimA??.8)*clamp(Math.abs(dl)*1.5,.35,1),c=ls>0?q.cp:q.cm,k=.88;g.save();rimStyle(g,(P.ra+P.rb)/2,a);g.beginPath();
    g.moveTo(P.pa.x+lx*P.ra*k,P.pa.y+ly*P.ra*k);g.quadraticCurveTo(cx+lx*c*k,cy+ly*c*k,P.pb.x+lx*P.rb*k,P.pb.y+ly*P.rb*k);g.stroke();g.restore();}}
function rimArc(g,x,y,r,a,s1=1,s2=.8){if(r<1||SIL)return;g.save();rimStyle(g,r,a);const an=Math.atan2(LIGHT.y,LIGHT.x);g.beginPath();g.arc(x,y,r,an-s1,an+s2);g.stroke();g.restore();}
function drawSph(g,P){const {p,r,col,o}=P;if(r<.4)return;const gr=g.createRadialGradient(p.x+LIGHT.x*r*.45,p.y+LIGHT.y*r*.45,r*.08,p.x,p.y,r*1.05);
  gr.addColorStop(0,litC(col,o.lt??.1));gr.addColorStop(.5,col);gr.addColorStop(1,drkC(col,o.dk??.32));g.fillStyle=gr;g.beginPath();g.arc(p.x,p.y,r,0,7);g.fill();if(o.rim!==false)rimArc(g,p.x,p.y,r*.92,o.rimA??.7);}
function drawPrims(g,list){list.sort((a,b)=>b.z-a.z);for(const P of list){if(P.k==='limb')drawLimb(g,P);else if(P.k==='sph')drawSph(g,P);else P.fn(g);}}
/* 平滑曲線穿過點列（中點二次曲線） */
function smoothTo(g,pts,first){if(first)g.moveTo(pts[0].x,pts[0].y);else g.lineTo(pts[0].x,pts[0].y);for(let i=1;i<pts.length-1;i++)g.quadraticCurveTo(pts[i].x,pts[i].y,(pts[i].x+pts[i+1].x)/2,(pts[i].y+pts[i+1].y)/2);const l=pts[pts.length-1];g.lineTo(l.x,l.y);}

/* ---------- 軀幹：骨盆＋腰＋胸廓三段截面，投影後取左右輪廓 ---------- */
/* ================= 球衣設計：每隊一套風格、貼著身體曲面的字樣與號碼、臂章、帽徽 ================= */
const F_SCRIPT='"Yellowtail","Brush Script MT","Segoe Script","Snell Roundhand",cursive',F_BLOCK='"Graduate","Rockwell","Roboto Slab","Georgia",serif',F_MOD='"Barlow","Arial Narrow",sans-serif',F_KANJI='"Noto Sans TC","PingFang TC","Microsoft JhengHei",sans-serif';
/* word 胸前字樣、ws 字樣樣式（arch 拱形、script 草寫＋尾巴、kanji 漢字、mod 現代斜體）、nf 號碼字型、pipe 門襟滾邊、sl 袖口條紋數、
   pant 褲側條紋（single 單線／triple 粗線夾細線／none）、patch 左臂臂章、cap 帽徽、fnum 胸前小號碼、home 主場球衣底色、sock 高襪條紋 */
const UNI={
  cpbl:{word:'TAIWAN',ws:'arch',wfont:'block',nf:'block',pipe:1,sl:2,pant:'triple',patch:{shape:'circle',txt:'CPBL',sym:'star'},cap:{t:'C',f:'block'},fnum:1,home:'#f5f4ef',sock:1},
  npb:{word:'日本',ws:'kanji',nf:'mod',pipe:0,sl:3,pant:'single',patch:{shape:'circle',txt:'NPB',sym:'sun'},cap:{t:'日',f:'kanji'},fnum:0,home:'#f6f6f3',sock:1},
  mlb:{word:'Stars',ws:'script',tail:1,nf:'block',pipe:0,sl:0,pant:'single',patch:{shape:'shield',txt:'MLB',sym:'star'},cap:{t:'S',f:'script'},fnum:1,home:'#f4f3ee',sock:0},
  lgd:{word:'Legends',ws:'arch',wfont:'block',nf:'block',pipe:1,sl:3,pant:'triple',patch:{shape:'diamond',txt:'LGD',sym:'crown'},cap:{t:'L',f:'block'},fnum:0,home:'#eee4cb',homeFill:'#1a1a1a',homeLine:'#b08a2a',sock:1,flannel:1},
  nxt:{word:'NEXT',ws:'mod',nf:'mod',grad:1,pipe:0,sl:0,pant:'triple',patch:{shape:'hex',txt:'NXT',sym:'bolt'},cap:{t:'N',f:'mod'},fnum:1,home:'#f2f4f2',sock:0},
  cpl:{word:'Formosa',ws:'script',tail:1,nf:'block',pipe:1,sl:2,pant:'single',patch:{shape:'circle',txt:'CPL',sym:'laurel'},cap:{t:'F',f:'script'},fnum:0,home:'#f1e9d3',sock:1,flannel:1},
  jpl:{word:'JAPAN',ws:'arch',wfont:'block',nf:'block',pipe:1,sl:2,pant:'single',patch:{shape:'shield',txt:'JPL',sym:'sakura'},cap:{t:'JL',f:'block'},fnum:0,home:'#f4f3ee',sock:1},
  hell_allstars:{word:'HELL',ws:'mod',nf:'mod',pipe:0,sl:0,pant:'single',patch:{shape:'hex',txt:'HELL',sym:'bolt'},cap:{t:'H',f:'mod'},fnum:0,home:'#141414',homeFill:'#d7263d',homeLine:'#ffffff',sock:0}};
/* 主客場的字色：主場白底用球隊主色字＋副色描邊；客場色底用白字＋副色描邊；副色太暗時改用金屬灰 */
function uniColors(t,home){const u=UNI[t.def.id]||{},c=t.alt?t.def.trim:t.def.color,tr=t.alt?t.def.color:t.def.trim;
  if(home)return {fill:u.homeFill||c,line:u.homeLine||tr,shad:shade(u.homeLine||tr,-.35),t2:tr};
  const dark=hexLum(c)<.18&&hexLum(tr)<.18;return {fill:'#ffffff',line:dark?'#9aa3b5':tr,shad:dark?'#3a4254':shade(tr,-.35),t2:dark?'#c9ced8':tr};}
function hexLum(h){const n=parseInt(h.slice(1),16);return ((n>>16)*.299+((n>>8)&255)*.587+(n&255)*.114)/255;}
let UNI_FONTS_OK=0;const UNI_TEX=new Map();
if(typeof document!=='undefined'&&document.fonts){Promise.all(['40px "Yellowtail"','40px "Graduate"','900 40px "Noto Sans TC"','800 40px "Barlow"'].map(f=>document.fonts.load(f).catch(()=>{}))).then(()=>{UNI_FONTS_OK=1;UNI_TEX.clear();});}
function uniTex(key,w,h,fn){let c=UNI_TEX.get(key);if(c)return c;c=document.createElement('canvas');c.width=Math.ceil(w);c.height=Math.ceil(h);const g=c.getContext('2d');g.lineJoin='round';g.lineCap='round';fn(g,c.width,c.height);
  if(UNI_TEX.size>220)UNI_TEX.delete(UNI_TEX.keys().next().value);UNI_TEX.set(key,c);return c;}
/* 一層層疊出來的電繡字：陰影（往右下錯開）→ 外框 → 本體（上亮下暗的毛氈）→ 內側一圈細細的車縫線 */
function twill(g,drawPath,C,sz,o={}){const ow=sz*(o.ow??.09),sh=sz*(o.sh??.055);
  if(C.shad&&sh>0){g.save();g.translate(sh,sh*.9);drawPath(g,'stroke',ow*2,C.shad);drawPath(g,'fill',0,C.shad);g.restore();}
  drawPath(g,'stroke',ow*2,C.line);
  let fill=C.fill;if(o.grad){const gr=g.createLinearGradient(0,-sz*.6,0,sz*.5);gr.addColorStop(0,o.grad[0]);gr.addColorStop(1,o.grad[1]);fill=gr;}
  drawPath(g,'fill',0,fill);
  g.save();g.globalCompositeOperation='source-atop';const hg=g.createLinearGradient(0,-sz*.7,0,sz*.6);hg.addColorStop(0,'rgba(255,255,255,.16)');hg.addColorStop(.5,'rgba(255,255,255,0)');hg.addColorStop(1,'rgba(0,0,20,.14)');g.fillStyle=hg;g.fillRect(-4e3,-4e3,8e3,8e3);g.restore();
  if(sz>40){g.save();g.setLineDash([sz*.035,sz*.03]);drawPath(g,'stroke',Math.max(1,sz*.012),'rgba(255,255,255,.28)',-ow*.35);g.restore();}}
/* 文字路徑：一般、拱形（每個字沿圓弧旋轉）、逐字縮放到指定寬度 */
function txtPath(txt,font,sz,{arch=0,maxW=1e9,track=0,skew=0,rot=0}={}){
  if(txt==null||txt==='')return ()=>{};
  return (g,mode,lw,col,inset=0)=>{g.save();g.font=`${font.w||''} ${sz}px ${font.f}`;g.textAlign='center';g.textBaseline='alphabetic';
    if(rot)g.rotate(rot);if(skew)g.transform(1,0,skew,1,0,0);
    const chars=[...String(txt)],ws=chars.map(c=>g.measureText(c).width),tot=(ws.reduce((a,b)=>a+b,0)+track*sz*(chars.length-1))||1,sx=Math.min(1,maxW/tot);g.scale(sx,1);
    const doit=(c,x,y)=>{if(mode==='fill'){g.fillStyle=col;g.fillText(c,x,y);}else{g.lineWidth=lw/sx;g.strokeStyle=col;g.strokeText(c,x,y);}};
    if(!arch){if(!track)doit(txt,0,sz*.36);else{let x=-tot/2;chars.forEach((c,i)=>{doit(c,x+ws[i]/2,sz*.36);x+=ws[i]+track*sz;});}}
    else{const Rr=sz/arch;let x=-tot/2;chars.forEach((c,i)=>{const a=(x+ws[i]/2)/Rr;g.save();g.translate(Math.sin(a)*Rr,Rr-Math.cos(a)*Rr*1+sz*.36);g.rotate(a);doit(c,0,0);g.restore();x+=ws[i]+track*sz;});}
    g.restore();};}
const UNI_PPM=900;/* 字樣貼圖解析度：每公尺 900 px */
function wordTex(K){const u=K.uni,C=K.lt,key='w|'+K.tid+'|'+K.home+'|'+UNI_FONTS_OK;
  const W=.36,H=.16;return uniTex(key,W*UNI_PPM,H*UNI_PPM,(g,w,h)=>{g.translate(w/2,h*.52);const sz=h*.5;
    if(u.ws==='script'){const p=txtPath(u.word,{f:F_SCRIPT},sz*1.25,{maxW:w*.86,rot:-.1});g.translate(0,-sz*.02);
      twill(g,(g2,m,lw,col,ins)=>{p(g2,m,lw,col);if(u.tail&&!ins){/* 草寫字的尾巴：從最後一個字母底下往回拉一道，越來越細 */g2.save();g2.rotate(-.1);g2.beginPath();g2.moveTo(w*.36,sz*.32);g2.bezierCurveTo(w*.2,sz*.7,-w*.22,sz*.66,-w*.38,sz*.48);g2.bezierCurveTo(-w*.2,sz*.6,w*.18,sz*.63,w*.36,sz*.32);
        if(m==='fill'){g2.fillStyle=col;g2.fill();}else{g2.lineWidth=lw;g2.strokeStyle=col;g2.stroke();}g2.restore();}},C,sz,{ow:.07,sh:.05});}
    else if(u.ws==='arch'){const p=txtPath(u.word,{f:u.wfont==='block'?F_BLOCK:F_MOD,w:'700'},sz*.95,{arch:.1,maxW:w*.92,track:.06});g.translate(0,sz*.08);twill(g,p,C,sz,{ow:.085,sh:.06});}
    else if(u.ws==='kanji'){const p=txtPath(u.word,{f:F_KANJI,w:'900'},sz*1.15,{maxW:w*.7,track:.12,skew:-.12});twill(g,p,C,sz,{ow:.1,sh:.07});
      /* 底下一條粗底線 */g.save();g.fillStyle=C.line;g.fillRect(-w*.3,sz*.62,w*.6,sz*.09);g.restore();}
    else{const p=txtPath(u.word,{f:F_MOD,w:'800'},sz*1.15,{maxW:w*.8,track:.04,skew:-.22});twill(g,p,C,sz,{ow:.08,sh:.06,grad:u.grad?[K.home?C.fill:'#ffffff',K.home?C.t2:C.t2]:null});
      /* 速度線 */g.save();g.strokeStyle=C.t2;g.lineCap='round';for(let i=0;i<3;i++){g.lineWidth=sz*.06;g.beginPath();g.moveTo(-w*.47+i*sz*.1,-sz*.25+i*sz*.22);g.lineTo(-w*.38+i*sz*.1,-sz*.25+i*sz*.22);g.stroke();}g.restore();}});}
function numTex(K,num,name){const u=K.uni,C=K.lt,key='n|'+K.tid+'|'+K.home+'|'+num+'|'+name+'|'+UNI_FONTS_OK;
  const W=.34,H=.34;return uniTex(key,W*UNI_PPM,H*UNI_PPM,(g,w,h)=>{const s=String(num);
    if(name){const cjk=/[^\x00-\x7F]/.test(name),nsz=h*(cjk?.15:.14),p=txtPath(name,{f:cjk?F_KANJI:F_MOD,w:cjk?'900':'800'},nsz,{arch:cjk?.04:.07,maxW:w*.9,track:cjk?.1:.08});
      g.save();g.translate(w/2,h*.15);twill(g,p,{fill:C.fill,line:C.line,shad:null},nsz,{ow:.07,sh:0});g.restore();}
    const nsz=h*.58,p=txtPath(s,{f:u.nf==='block'?F_BLOCK:F_MOD,w:u.nf==='block'?'400':'800'},nsz,{maxW:w*(s.length>1?.92:.55),track:s.length>1?.02:0,skew:u.nf==='mod'?-.06:0});
    g.save();g.translate(w/2,h*.62);twill(g,p,C,nsz,{ow:.06,sh:.045,grad:u.grad?[C.fill,C.t2]:null});g.restore();});}
function fnumTex(K,num){const u=K.uni,C=K.lt,key='f|'+K.tid+'|'+K.home+'|'+num+'|'+UNI_FONTS_OK;
  return uniTex(key,.12*UNI_PPM,.12*UNI_PPM,(g,w,h)=>{const s=String(num),sz=h*.7,p=txtPath(s,{f:u.nf==='block'?F_BLOCK:F_MOD,w:u.nf==='block'?'400':'800'},sz,{maxW:w*.92,skew:u.nf==='mod'?-.06:0});
    g.translate(w/2,h*.5);twill(g,p,{fill:K.home?C.t2:C.fill,line:K.home?C.fill:C.line,shad:null},sz,{ow:.07,sh:0});});}
/* 臂章與帽徽 */
function emblemSym(g,sym,r,col){g.save();g.fillStyle=col;g.strokeStyle=col;
  if(sym==='star'){g.beginPath();for(let i=0;i<10;i++){const a=-Math.PI/2+i*Math.PI/5,rr=i%2?r*.42:r;g.lineTo(Math.cos(a)*rr,Math.sin(a)*rr);}g.closePath();g.fill();}
  else if(sym==='sun'){g.beginPath();g.arc(0,0,r*.62,0,7);g.fill();}
  else if(sym==='crown'){g.beginPath();g.moveTo(-r,r*.5);g.lineTo(-r,-r*.4);g.lineTo(-r*.5,r*.05);g.lineTo(0,-r*.7);g.lineTo(r*.5,r*.05);g.lineTo(r,-r*.4);g.lineTo(r,r*.5);g.closePath();g.fill();}
  else if(sym==='bolt'){g.beginPath();g.moveTo(r*.2,-r);g.lineTo(-r*.5,r*.15);g.lineTo(0,r*.15);g.lineTo(-r*.2,r);g.lineTo(r*.5,-r*.15);g.lineTo(0,-r*.15);g.closePath();g.fill();}
  else if(sym==='sakura'){for(let i=0;i<5;i++){g.save();g.rotate(i*Math.PI*2/5);g.beginPath();g.ellipse(0,-r*.5,r*.3,r*.5,0,0,7);g.fill();g.restore();}}
  else if(sym==='laurel'){g.lineWidth=r*.12;for(const sd of[-1,1]){g.beginPath();g.arc(0,r*.1,r*.85,Math.PI/2+sd*.3,Math.PI/2+sd*2.4,sd<0);g.stroke();for(let i=0;i<5;i++){const a=Math.PI/2+sd*(.55+i*.4);g.beginPath();g.ellipse(Math.cos(a)*r*.85,r*.1+Math.sin(a)*r*.85,r*.16,r*.08,a+sd*.8,0,7);g.fill();}}}
  g.restore();}
function patchTex(K){const u=K.uni,p=u.patch||{},C=K.lt,key='p|'+K.tid+'|'+K.home+'|'+UNI_FONTS_OK;
  return uniTex(key,160,160,(g,w,h)=>{g.translate(w/2,h/2);const r=w*.44,bg=K.home?C.fill:C.t2,ring='#f4f2ea',ink=K.home?'#f4f2ea':(hexLum(bg)>.55?'#141a2c':'#f4f2ea');
    const shp=(rr)=>{g.beginPath();if(p.shape==='shield'){g.moveTo(-rr*.85,-rr*.85);g.lineTo(rr*.85,-rr*.85);g.lineTo(rr*.85,rr*.1);g.quadraticCurveTo(rr*.8,rr*.75,0,rr);g.quadraticCurveTo(-rr*.8,rr*.75,-rr*.85,rr*.1);g.closePath();}
      else if(p.shape==='diamond'){g.moveTo(0,-rr);g.lineTo(rr,0);g.lineTo(0,rr);g.lineTo(-rr,0);g.closePath();}
      else if(p.shape==='hex'){for(let i=0;i<6;i++){const a=Math.PI/6+i*Math.PI/3;g.lineTo(Math.cos(a)*rr,Math.sin(a)*rr);}g.closePath();}else g.arc(0,0,rr,0,7);};
    shp(r);g.fillStyle=shade(C.line,-.2);g.fill();shp(r*.9);g.fillStyle=ring;g.fill();shp(r*.8);g.fillStyle=bg;g.fill();
    emblemSym(g,p.sym,r*.32,ink===ring?C.line:ink);g.save();g.translate(0,-r*.02);emblemSym(g,p.sym,r*.26,ink);g.restore();
    g.font=`800 ${r*.36}px ${F_MOD}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle=ink;g.fillText(p.txt||'',0,r*.5);
    g.strokeStyle='rgba(0,0,0,.25)';g.lineWidth=2;g.setLineDash([3,3]);shp(r*.95);g.stroke();});}
function capTex(K){const u=K.uni,cp=u.cap||{t:K.logoTxt,f:'mod'},key='c|'+K.tid+'|'+K.home+'|'+K.logo+'|'+UNI_FONTS_OK;
  return uniTex(key,180,180,(g,w,h)=>{g.translate(w/2,h*.52);const sz=h*.62,ln0=K.home?K.lt.t2:'#ffffff',C={fill:K.logo,line:(ln0===K.logo||ln0===K.hat)?shade(K.hat,-.5):ln0,shad:null};
    const f=cp.f==='script'?{f:F_SCRIPT}:cp.f==='kanji'?{f:F_KANJI,w:'900'}:cp.f==='block'?{f:F_BLOCK}:{f:F_MOD,w:'800'};
    if(cp.t.length===2){/* 兩個字母交疊（像老球隊的帽徽） */const a=txtPath(cp.t[0],f,sz*.95,{}),b=txtPath(cp.t[1],f,sz*.95,{});
      g.save();g.translate(-sz*.2,-sz*.06);twill(g,a,C,sz,{ow:.07,sh:0});g.restore();g.save();g.translate(sz*.2,sz*.08);twill(g,b,C,sz,{ow:.07,sh:0});g.restore();}
    else twill(g,txtPath(cp.t,f,cp.f==='script'?sz*1.3:sz,{skew:cp.f==='mod'?-.15:0}),C,sz,{ow:.08,sh:0});});}
/* 把一張貼圖畫到螢幕上的三個點 A（左上）B（右上）C（左下）決定的平行四邊形上 */
function drawAff(g,T,A,B,C,sx=0,sy=0,sw=T.width,sh=T.height,ov=0){let a=(B.x-A.x)/sw,b=(B.y-A.y)/sw,c=(C.x-A.x)/sh,d=(C.y-A.y)/sh;const e=A.x-a*sx-c*sy,f=A.y-b*sx-d*sy,t=g.getTransform();
  g.setTransform(t.a*a+t.c*b,t.b*a+t.d*b,t.a*c+t.c*d,t.b*c+t.d*d,t.a*e+t.c*f+t.e,t.b*e+t.d*f+t.f);
  const x0=Math.max(0,sx-ov),y0=Math.max(0,sy-ov),x1=Math.min(T.width,sx+sw+ov),y1=Math.min(T.height,sy+sh+ov);g.drawImage(T,x0,y0,x1-x0,y1-y0,x0,y0,x1-x0,y1-y0);g.setTransform(t);}
/* 軀幹表面：hm 是從骨盆量起的高度（公尺，與 torsoLevels 同一套），x 是沿字的方向的橫向位移，side=1 胸前、-1 背後 */
const TL_H=[.052,.06,.16,.32,.46];
function torsoSurf(L,hm,x,side){const H=TL_H;let i=1;while(i<3&&hm>H[i+1])i++;const f=clamp((hm-H[i])/(H[i+1]-H[i]),-.3,1.3),A=L[i],B=L[i+1];
  const c=vlerp(A.c,B.c,f),S=vnorm(vlerp(A.S,B.S,f)),F=vnorm(vlerp(A.F,B.F,f)),w=lerp(A.w,B.w,f),d=lerp(A.d,B.d,f),xn=clamp(x/w,-.97,.97),zn=Math.sqrt(1-xn*xn);
  const p=vadd(c,vadd(vmul(S,-side*x),vmul(F,side*zn*d*1.015))),n=vnorm(vadd(vmul(S,-side*xn/w),vmul(F,side*zn/d)));return {p,n};}
/* 把貼圖切成 N×M 小格，每格各自貼到曲面上：字會順著胸口、背部的弧度彎過去，轉到側面時自然壓扁、轉到背面就不畫 */
function surfTex(g,T,L,R,side,hc,x0,Wm,Hm){const s=P3(torsoSurf(L,hc,x0,side).p).s*CAMZ,px=s*Wm;if(px<6)return;
  const N=px>110?12:px>45?7:px>18?3:1,M=px>110?3:px>45?2:1,tw=T.width,th=T.height;g.save();g.globalAlpha=1;
  for(let i=0;i<N;i++)for(let j=0;j<M;j++){const u0=i/N,u1=(i+1)/N,v0=j/M,v1=(j+1)/M,X=u=>x0+(u-.5)*Wm,Y=v=>hc+(.5-v)*Hm;
    const mid=torsoSurf(L,Y((v0+v1)/2),X((u0+u1)/2),side),vis=vdot(mid.n,toCam(mid.p));if(vis<.06)continue;
    const A=P3(torsoSurf(L,Y(v0),X(u0),side).p),B=P3(torsoSurf(L,Y(v0),X(u1),side).p),C=P3(torsoSurf(L,Y(v1),X(u0),side).p);
    g.globalAlpha=clamp((vis-.06)*6,0,1);drawAff(g,T,A,B,C,u0*tw,v0*th,tw/N,th/M,N>1||M>1?1.2:0);}
  g.restore();}

/* 鏡像檢查：三點順序若在螢幕上是反的（從背面或鏡像角度看），把左右對調，貼圖永遠正著讀 */
function affFix(c,e1,e2,sz){let A=P3(vadd(c,vadd(vmul(e1,-sz),vmul(e2,-sz)))),B=P3(vadd(c,vadd(vmul(e1,sz),vmul(e2,-sz)))),C=P3(vadd(c,vadd(vmul(e1,-sz),vmul(e2,sz))));if((B.x-A.x)*(C.y-A.y)-(B.y-A.y)*(C.x-A.x)<0){const t=A;A=B;B=t;C=P3(vadd(c,vadd(vmul(e1,sz),vmul(e2,sz))));}return [A,B,C];}
function torsoLevels(R){const U=R.U,tk=R.tk||1,bw=R.bw||1,lv=[[.052,.168,.12,0,-.01],[.06,.165,.118,0,0],[.16,.152,.108,.35,0],[.32,.2,.13,.85,0],[.46,.218,.115,1,0]];
  return lv.map(([h,w,d,bl,bk])=>{const S=vnorm(vlerp(R.Rh,R.Rc,bl)),F=vnorm(vlerp(R.Fh,R.Fc,bl)),c=vadd(vadd(R.pel,vmul(U,h*tk)),vmul(F,bk));return {c,S,F,w:w*bw,d:d*bw};});}
function torsoOutline(L,from,to){const NS=LOWFX?8:P3(L[3].c).s>70?20:12,a=P3(L[0].c),b=P3(L[4].c);let ax=b.x-a.x,ay=b.y-a.y;const al=Math.hypot(ax,ay)||1;const nn={x:-ay/al,y:ax/al};const lft=[],rgt=[];
  for(let i=from;i<=to;i++){const v=L[i],pc=P3(v.c);let mn=1e9,mx=-1e9,pm=null,pM=null;for(let k=0;k<NS;k++){const th=k/NS*Math.PI*2,p=P3(vadd(v.c,vadd(vmul(v.S,Math.cos(th)*v.w),vmul(v.F,Math.sin(th)*v.d)))),d=(p.x-pc.x)*nn.x+(p.y-pc.y)*nn.y;if(d<mn){mn=d;pm=p;}if(d>mx){mx=d;pM=p;}}lft.push(pm);rgt.push(pM);}
  return {lft,rgt,nn};}
function torsoPrim(R,K,o){const L=torsoLevels(R),cz=L[3].c;
  return fnPrim(vadd(cz,vmul(R.Fc,-.02)),g=>{
    const draw=(from,to,col,flat)=>{const {lft,rgt,nn}=torsoOutline(L,from,to),top=P3(vadd(L[to].c,vmul(R.U,to===4?.05:.0))),bot=P3(vadd(L[from].c,vmul(R.U,0)));
      const path=()=>{g.beginPath();smoothTo(g,rgt,true);g.quadraticCurveTo(top.x,top.y,lft[lft.length-1].x,lft[lft.length-1].y);smoothTo(g,[...lft].reverse(),false);g.quadraticCurveTo(bot.x,bot.y,rgt[0].x,rgt[0].y);g.closePath();};
      const ls=(nn.x*LIGHT.x+nn.y*LIGHT.y)>=0?1:-1,mid=P3(L[Math.round((from+to)/2)].c),W=Math.max(...[...lft,...rgt].map(p=>Math.hypot(p.x-mid.x,p.y-mid.y)));
      let gr;if(W<5)gr=col;else{gr=g.createLinearGradient(mid.x-nn.x*ls*W,mid.y-nn.y*ls*W,mid.x+nn.x*ls*W,mid.y+nn.y*ls*W);gr.addColorStop(0,drkC(col,.3));gr.addColorStop(.28,drkC(col,.11));gr.addColorStop(.6,col);gr.addColorStop(.8,litC(col,.07));gr.addColorStop(1,litC(col,.03));}
      path();g.fillStyle=flat&&W>=5?col:gr;g.fill();
      /* 平塗之後最後再疊一層明暗：繡在球衣上的字、號碼、門襟也一起被打光 */
      const over=()=>{if(!flat||W<5)return;const og=g.createLinearGradient(mid.x-nn.x*ls*W,mid.y-nn.y*ls*W,mid.x+nn.x*ls*W,mid.y+nn.y*ls*W);og.addColorStop(0,'rgba(12,20,50,.44)');og.addColorStop(.28,'rgba(12,20,50,.26)');og.addColorStop(.6,'rgba(12,20,50,0)');og.addColorStop(.8,'rgba(255,252,244,.08)');og.addColorStop(1,'rgba(255,252,244,.03)');path();g.fillStyle=og;g.fill();};
      return {path,side:ls>0?rgt:lft,W,over};};
    const pant=draw(0,1,K.pants),jer=draw(1,4,K.jersey,!LOWFX&&!!K.uni);if(!LOWFX){g.save();jer.path();pant.path();g.clip();fabricFill(g);if(K.uni&&K.uni.flannel){g.save();jer.path();g.clip();fabricFill(g);g.restore();}g.restore();}
    /* 直條紋球衣：沿軀幹方向的細線，近景才畫 */
    if(K.pin){const a0=P3(L[1].c),a1=P3(L[4].c),mid=P3(L[2].c);if(mid.s>22){let ux=a1.x-a0.x,uy=a1.y-a0.y;const ul=Math.hypot(ux,uy)||1;ux/=ul;uy/=ul;const nx=-uy,ny=ux,sp=Math.max(2.5,.05*mid.s),Wd=Math.max(jer.W,pant.W)*1.3;
      g.save();g.strokeStyle=K.pin;g.globalAlpha=.32;g.lineWidth=Math.max(.5,.006*mid.s);for(const part of[jer,pant]){g.save();part.path();g.clip();g.beginPath();for(let k=-Math.ceil(Wd/sp);k<=Math.ceil(Wd/sp);k++){const cx=mid.x+nx*k*sp,cy=mid.y+ny*k*sp;g.moveTo(cx-ux*Wd*2.5,cy-uy*Wd*2.5);g.lineTo(cx+ux*Wd*2.5,cy+uy*Wd*2.5);}g.stroke();g.restore();}g.restore();}}
    /* 紅土髒污：胸腹（正面）與褲子 */
    if(K.dirt>0){const fr=vdot(R.Fc,toCam(L[2].c))>0;g.save();jer.path();pant.path();g.clip();const q=P3(vadd(vadd(L[1].c,vmul(R.U,.06)),vmul(R.Fc,fr?L[1].d:-L[1].d)));g.fillStyle=`rgba(150,95,48,${(fr?.38:.18)*K.dirt})`;g.beginPath();g.ellipse(q.x,q.y,.17*q.s,.12*q.s,0,0,7);g.fill();g.restore();}
    /* 背部肩胛與脊椎陰影、側縫 */
    g.save();jer.path();g.clip();const back=vmul(R.Fc,-1);
    /* 球衣塞進褲子的地方：皮帶上方一排短短的鼓起摺痕，看得到的那一面才畫 */
    {const pc=P3(L[2].c);if(pc.s>30){const fr=vdot(R.Fc,toCam(L[2].c))>0?1:-1,rr=srand(hashStr(String(o.name||'j'))),A=L[1],B=L[2];
      for(let i=0;i<4;i++){const x=-.66+i*.44+(rr()-.5)*.22,surf=t=>{const L0=t<.5?A:B,c=vlerp(A.c,B.c,t),w=lerp(A.w,B.w,t),d=lerp(A.d,B.d,t);return P3(vadd(c,vadd(vmul(A.S,x*w),vmul(R.Fc,fr*d*Math.sqrt(Math.max(0,1-x*x))))));},
        p0=surf(.34+rr()*.08),p1=surf(.5+rr()*.35),lw=Math.max(.7,.013*pc.s);g.lineCap='round';g.strokeStyle='rgb(14,16,30)';g.globalAlpha=.085;g.lineWidth=lw;g.beginPath();g.moveTo(p0.x,p0.y);g.quadraticCurveTo((p0.x+p1.x)/2+lw*1.5*(rr()-.5),(p0.y+p1.y)/2,p1.x,p1.y);g.stroke();
        g.strokeStyle='rgb(255,250,240)';g.globalAlpha=.06;g.beginPath();g.moveTo(p0.x+LIGHT.x*lw,p0.y+LIGHT.y*lw);g.lineTo(p1.x+LIGHT.x*lw,p1.y+LIGHT.y*lw);g.stroke();}g.globalAlpha=1;}}
    if(vdot(back,toCam(L[3].c))>0){const p1=P3(vadd(L[4].c,vmul(back,L[4].d*.95))),p2=P3(vadd(L[2].c,vmul(vmul(R.Fh,-1),L[2].d))),pm=P3(vadd(L[3].c,vmul(back,L[3].d*1.02)));g.strokeStyle='rgba(10,16,40,.16)';g.lineWidth=Math.max(1,.03*pm.s);g.beginPath();g.moveTo(p1.x,p1.y);g.quadraticCurveTo(pm.x,pm.y,p2.x,p2.y);g.stroke();
      for(const s of[-1,1]){const q=P3(vadd(vadd(L[3].c,vmul(back,L[3].d*.8)),vadd(vmul(R.Rc,s*.1),vmul(R.U,.06))));g.fillStyle='rgba(10,16,40,.09)';g.beginPath();g.ellipse(q.x,q.y,.07*q.s,.09*q.s,0,0,7);g.fill();}}
    const tk=R.tk||1,C=K.lt||{fill:K.trim,line:shade(K.trim,-.45),t2:K.trim},fr=vdot(R.Fc,toCam(L[3].c)),pcS=P3(L[3].c).s*CAMZ;
    /* 背號＋背名：整張貼圖順著背部的弧度彎過去 */
    const num=o.num;if(num!=null&&K.uni&&fr<.05)surfTex(g,numTex(K,num,o.name||''),L,R,-1,.255*tk,0,.3*(R.bw||1),.3*tk);
    else if(num!=null&&!K.custom&&vdot(back,toCam(L[3].c))>.12){const sh=vdot(R.Rc,toCam(L[3].c))*.07,c=vadd(vadd(vadd(L[3].c,vmul(back,L[3].d*1.0)),vmul(R.U,-.01)),vmul(R.Rc,sh)),p=P3(c),pu=P3(vadd(c,vmul(R.Rc,.01))),pv=P3(vadd(c,vmul(R.U,-.01)));
      g.save();g.setTransform(...(()=>{const t=g.getTransform();return [t.a*(pu.x-p.x)+t.c*(pu.y-p.y),t.b*(pu.x-p.x)+t.d*(pu.y-p.y),t.a*(pv.x-p.x)+t.c*(pv.y-p.y),t.b*(pv.x-p.x)+t.d*(pv.y-p.y),t.a*p.x+t.c*p.y+t.e,t.b*p.x+t.d*p.y+t.f];})());
      g.font=`800 20px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.lineWidth=2.4;g.strokeStyle=shade(K.trim,-.45);g.lineJoin='round';g.strokeText(String(num),0,2);g.fillStyle=K.trim;g.fillText(String(num),0,2);g.restore();}
    /* 球衣正面：門襟（滾邊）→ 胸前字樣 → 小號碼 → 鈕扣 → 領口滾邊 */
    if(!K.custom&&fr>.1&&pcS>16){const lwB=Math.max(.6,.012*P3(L[3].c).s),line=(x,col,w)=>{const pts=[];for(let k=0;k<=8;k++){const h=lerp(.455,.075,k/8)*tk;pts.push(P3(torsoSurf(L,h,x,1).p));}g.strokeStyle=col;g.lineWidth=w;g.lineCap='round';g.beginPath();smoothTo(g,pts,true);g.stroke();};
      g.save();g.globalAlpha=clamp((fr-.1)*5,0,1);
      if(K.uni&&K.uni.pipe){line(.017,C.line,lwB*1.1);line(-.017,C.line,lwB*1.1);line(0,shade(K.jersey,-.16),lwB*.6);}else line(0,shade(K.jersey,-.22),lwB);
      g.restore();}
    if(K.uni){surfTex(g,wordTex(K),L,R,1,.318*tk,0,.29*(R.bw||1),.29*.16/.36*tk);if(K.uni.fnum&&num!=null)surfTex(g,fnumTex(K,num),L,R,1,.205*tk,.075*(R.bw||1),.07,.07*tk);}
    else if(fr>.3&&K.word){const c=vadd(vadd(L[3].c,vmul(R.Fc,L[3].d*1.0)),vmul(R.U,.04)),p=P3(c),pu=P3(vadd(c,vmul(R.Rc,-.01))),pv=P3(vadd(c,vmul(R.U,-.01)));
      if(p.s>25){g.save();g.setTransform(...(()=>{const t=g.getTransform();return [t.a*(pu.x-p.x)+t.c*(pu.y-p.y),t.b*(pu.x-p.x)+t.d*(pu.y-p.y),t.a*(pv.x-p.x)+t.c*(pv.y-p.y),t.b*(pv.x-p.x)+t.d*(pv.y-p.y),t.a*p.x+t.c*p.y+t.e,t.b*p.x+t.d*p.y+t.f];})());
        g.rotate(-.12);g.font=`italic 800 7.5px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.lineWidth=1.2;g.strokeStyle=shade(K.trim,-.45);g.strokeText(K.word,0,0);g.fillStyle=K.trim;g.fillText(K.word,0,0);g.restore();}}
    if(K.custom){
      const CO=K.custom,pc=P3(L[3].c);if(pc.ok&&pc.s>3){
      if(CO.suit&&fr>.05){
        g.save();g.globalAlpha=clamp((fr-.05)*5,0,1);
        if(!CO.suit.zhongshan){
          const pTopL=P3(torsoSurf(L,.455*tk,-.065*(R.bw||1),1).p),pTopR=P3(torsoSurf(L,.455*tk,.065*(R.bw||1),1).p),pBot=P3(torsoSurf(L,.25*tk,0,1).p);
          g.fillStyle=CO.suit.shirt||'#ffffff';g.beginPath();g.moveTo(pTopL.x,pTopL.y);g.lineTo(pTopR.x,pTopR.y);g.lineTo(pBot.x,pBot.y);g.closePath();g.fill();
          if(CO.suit.bowtie){const bc=P3(torsoSurf(L,.438*tk,0,1).p),bw2=.034*pc.s,bh2=.017*pc.s;if(bw2>1){g.save();g.translate(bc.x,bc.y);g.fillStyle=CO.suit.tie||'#111318';g.beginPath();g.moveTo(0,0);g.lineTo(-bw2,-bh2);g.lineTo(-bw2,bh2);g.closePath();g.moveTo(0,0);g.lineTo(bw2,-bh2);g.lineTo(bw2,bh2);g.closePath();g.fill();g.beginPath();g.arc(0,0,bh2*.55,0,7);g.fill();g.restore();}}
          else if(CO.suit.tie){
            const tEnd=CO.suit.longTie?.065:.17,t1=P3(torsoSurf(L,.43*tk,0,1).p),t2=P3(torsoSurf(L,tEnd*tk,0,1).p);
            g.strokeStyle=CO.suit.tie;g.lineWidth=Math.max(1.5,.026*pc.s);g.lineCap='round';g.beginPath();g.moveTo(t1.x,t1.y);g.lineTo(t2.x,t2.y);g.stroke();
          }
          if(CO.suit.lapel){
            g.strokeStyle=CO.suit.lapel;g.lineWidth=Math.max(1.2,.018*pc.s);
            g.beginPath();g.moveTo(pTopL.x,pTopL.y);g.lineTo(pBot.x,pBot.y);g.lineTo(pTopR.x,pTopR.y);g.stroke();
          }
          if(CO.suit.doubleBreasted){
            const s1=P3(torsoSurf(L,.44*tk,-.12*(R.bw||1),1).p),s2=P3(torsoSurf(L,.12*tk,.12*(R.bw||1),1).p);
            g.strokeStyle='#2a2016';g.lineWidth=Math.max(1.5,.024*pc.s);g.beginPath();g.moveTo(s1.x,s1.y);g.lineTo(s2.x,s2.y);g.stroke();
          }
        }else{
          const nk=L[4],cl=[];for(let k2=-5;k2<=5;k2++){const th=k2/5*1.2,b2=vadd(vadd(nk.c,vmul(R.U,.038)),vadd(vmul(R.Fc,Math.cos(th)*nk.d*.78),vmul(R.Rc,Math.sin(th)*nk.w*.48)));cl.push(P3(b2));}
          g.strokeStyle=CO.trim||'#3a4254';g.lineWidth=Math.max(1.5,.026*pc.s);g.beginPath();cl.forEach((q,i)=>i?g.lineTo(q.x,q.y):g.moveTo(q.x,q.y));g.stroke();
          for(const [ph,px2] of [[.34,-.09],[.34,.09],[.16,-.1],[.16,.1]]){
            const q=P3(torsoSurf(L,ph*tk,px2*(R.bw||1),1).p),pw=.055*pc.s,ph2=.045*pc.s;
            g.strokeStyle='rgba(255,255,255,.16)';g.lineWidth=Math.max(.7,.008*pc.s);g.strokeRect(q.x-pw/2,q.y-ph2/2,pw,ph2);
          }
        }
        g.restore();
      }
      if(CO.leatherJacket){const sideL=fr>=0?1:-1;g.save();
        if(fr>.05){const z0=P3(torsoSurf(L,.45*tk,.004,1).p),z1=P3(torsoSurf(L,.08*tk,.004,1).p);g.strokeStyle='rgba(200,206,218,.75)';g.lineWidth=Math.max(.7,.009*pc.s);g.beginPath();g.moveTo(z0.x,z0.y);g.lineTo(z1.x,z1.y);g.stroke();
          const cL=P3(torsoSurf(L,.455*tk,-.07*(R.bw||1),1).p),cR=P3(torsoSurf(L,.455*tk,.07*(R.bw||1),1).p),cm=P3(torsoSurf(L,.39*tk,0,1).p);g.strokeStyle='#07080b';g.lineWidth=Math.max(1,.02*pc.s);g.beginPath();g.moveTo(cL.x,cL.y);g.lineTo(cm.x,cm.y);g.lineTo(cR.x,cR.y);g.stroke();}
        /* 皮衣反光：受光側兩道亮條 */for(const [h0,h1,x0] of [[.42,.24,-.11],[.3,.14,-.14]]){const s0=P3(torsoSurf(L,h0*tk,x0*(R.bw||1)*-LIGHT.x/Math.abs(LIGHT.x||1),sideL).p),s1=P3(torsoSurf(L,h1*tk,(x0+.02)*(R.bw||1)*-LIGHT.x/Math.abs(LIGHT.x||1),sideL).p);g.strokeStyle='rgba(255,255,255,.22)';g.lineWidth=Math.max(1,.02*pc.s);g.lineCap='round';g.beginPath();g.moveTo(s0.x,s0.y);g.lineTo(s1.x,s1.y);g.stroke();}
        g.restore();}
      if(CO.vest2){/* 白長袍外搭軍綠背心：正面中間露出白袍，背面整片背心 */g.save();g.fillStyle=CO.vest2;const side=fr>=0?1:-1,bw2=R.bw||1;
        const panel=(x0,x1)=>{const pts=[];for(let k=0;k<=6;k++)pts.push(P3(torsoSurf(L,lerp(.44,.06,k/6)*tk,x0*bw2,side).p));for(let k=6;k>=0;k--)pts.push(P3(torsoSurf(L,lerp(.44,.06,k/6)*tk,x1*bw2,side).p));g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.fill();};
        if(side>0){panel(-.24,-.055);panel(.055,.24);}else panel(-.24,.24);
        g.strokeStyle=drkC(CO.vest2,.35);g.lineWidth=Math.max(.6,.008*pc.s);for(const xs of side>0?[-.055,.055]:[]){const a=P3(torsoSurf(L,.44*tk,xs*bw2,1).p),b2=P3(torsoSurf(L,.06*tk,xs*bw2,1).p);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b2.x,b2.y);g.stroke();}
        g.restore();}
      if(CO.vest){
        g.save();g.globalAlpha=.92;
        for(const vh of [.26,.16]){
          const pts=[];for(let k=-6;k<=6;k++)pts.push(P3(torsoSurf(L,vh*tk,k/6*.18*(R.bw||1),fr>=0?1:-1).p));
          g.strokeStyle=CO.vest.col;g.lineWidth=Math.max(2,.045*pc.s);g.beginPath();pts.forEach((q,i)=>i?g.lineTo(q.x,q.y):g.moveTo(q.x,q.y));g.stroke();
          g.strokeStyle=CO.vest.stripe;g.lineWidth=Math.max(1,.015*pc.s);g.stroke();
        }
        g.restore();
      }
      if(CO.chevron&&fr>.05){
        const pL=P3(torsoSurf(L,.42*tk,-.16*(R.bw||1),1).p),pR=P3(torsoSurf(L,.42*tk,.16*(R.bw||1),1).p),pM=P3(torsoSurf(L,.16*tk,0,1).p);
        g.strokeStyle=CO.chevron;g.lineWidth=Math.max(2,.036*pc.s);g.beginPath();g.moveTo(pL.x,pL.y);g.lineTo(pM.x,pM.y);g.lineTo(pR.x,pR.y);g.stroke();
      }
      if(CO.necklace&&fr>.15){
        const nL=P3(torsoSurf(L,.43*tk,-.05*(R.bw||1),1).p),nR=P3(torsoSurf(L,.43*tk,.05*(R.bw||1),1).p),nB=P3(torsoSurf(L,.32*tk,0,1).p);
        g.strokeStyle='#ffd23f';g.lineWidth=Math.max(1.2,.016*pc.s);g.beginPath();g.moveTo(nL.x,nL.y);g.quadraticCurveTo(nB.x,nB.y+.03*pc.s,nR.x,nR.y);g.stroke();
      }
      if(CO.jnum){
        const sideJ=fr>=0?1:-1,cJ=torsoSurf(L,.28*tk,0,sideJ).p,pJ=P3(cJ),fsJ=Math.max(7,.13*pJ.s);
        if(pJ.s>18){g.save();g.font=`900 ${fsJ}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.lineWidth=Math.max(1,fsJ*.15);g.strokeStyle=drkC(K.trim,.45);g.strokeText(CO.jnum,pJ.x,pJ.y);g.fillStyle=K.trim;g.fillText(CO.jnum,pJ.x,pJ.y);g.restore();}
      }
      }
    }else if(fr>.15&&pcS>22){const pc=P3(L[3].c);g.save();g.globalAlpha=clamp((fr-.15)*5,0,1);
      if(pcS>40){for(const h of[.43,.36,.29,.22,.15]){const bp=torsoSurf(L,h*tk,-.006,1),q=P3(vadd(bp.p,vmul(bp.n,.003))),r=Math.max(.6,.0085*pc.s);g.fillStyle=shade(K.jersey,-.38);g.beginPath();g.arc(q.x,q.y,r,0,7);g.fill();g.fillStyle='rgba(255,255,255,.55)';g.beginPath();g.arc(q.x-r*.3,q.y-r*.3,r*.38,0,7);g.fill();}}
      const nk=L[4],cl=[],cl2=[];for(let k2=-6;k2<=6;k2++){const th=k2/6*1.25,base=vadd(vadd(nk.c,vmul(R.U,.035)),vadd(vmul(R.Fc,Math.cos(th)*nk.d*.75),vmul(R.Rc,Math.sin(th)*nk.w*.45)));cl.push(P3(base));cl2.push(P3(vadd(base,vmul(R.U,-.014))));}
      const stroke=(pts,col,w)=>{g.strokeStyle=col;g.lineWidth=w;g.beginPath();pts.forEach((q,i)=>i?g.lineTo(q.x,q.y):g.moveTo(q.x,q.y));g.stroke();};
      stroke(cl,K.trim,Math.max(.8,.018*pc.s));if(K.uni&&K.uni.pipe)stroke(cl2,C.line,Math.max(.6,.01*pc.s));g.restore();}
    if(jer.over)jer.over();
    g.restore();
    /* 受光側邊緣光 */
    if(!SIL){g.save();rimStyle(g,jer.W*.6,.85);g.beginPath();smoothTo(g,jer.side.slice(0,4),true);g.stroke();g.restore();
    g.save();rimStyle(g,pant.W*.5,.6);g.beginPath();smoothTo(g,pant.side,true);g.stroke();g.restore();}
  });}

/* 皮帶（獨立一層）：永遠蓋在大腿根上，腿的頂端收進腰帶裡，不會在臀部露出一圈接縫 */
function beltPrim(R,K){if(K.custom&&K.custom.noBelt)return {k:'fn',z:0,fn:()=>{}};const L=torsoLevels(R),tz=dep(P3(vadd(L[3].c,vmul(R.Fc,-.02))));
  return {k:'fn',z:Math.min(tz,R._legZ??tz)-.0015,fn:g=>{
    /* 皮帶與金屬扣 */
    {const v=L[1],up=vmul(R.U,.025),pts=[],NB=P3(v.c).s>70?36:12;let buck=null;for(let k=0;k<=NB;k++){const th=k/NB*Math.PI*2,nrm=vnorm(vadd(vmul(v.S,Math.cos(th)/v.w),vmul(v.F,Math.sin(th)/v.d))),p3=vadd(vadd(v.c,up),vadd(vmul(v.S,Math.cos(th)*v.w*1.02),vmul(v.F,Math.sin(th)*v.d*1.02)));const vis=vdot(nrm,toCam(p3));pts.push(vis>-.05?P3(p3):null);if(Math.abs(th-Math.PI/2)<Math.PI/NB+.001&&!buck)buck={p:P3(p3),vis};}
      const pc=P3(v.c);g.strokeStyle='#16171c';g.lineWidth=Math.max(1.2,.05*pc.s);g.lineCap='butt';g.beginPath();let on=false;for(const p of pts){if(!p){on=false;continue;}if(!on){g.moveTo(p.x,p.y);on=true;}else g.lineTo(p.x,p.y);}g.stroke();
      g.strokeStyle='rgba(255,255,255,.18)';g.lineWidth=Math.max(.5,.008*pc.s);g.stroke();
      if(buck&&buck.vis>.25){const p=buck.p,w=.05*p.s,h=.042*p.s,gr=g.createLinearGradient(p.x-w,p.y-h,p.x+w,p.y+h);gr.addColorStop(0,'#f6f7fa');gr.addColorStop(.5,'#9aa1ad');gr.addColorStop(1,'#5b616c');g.fillStyle=gr;g.fillRect(p.x-w/2,p.y-h/2,w,h);}}
  }};}
/* ---------- 頭部與頭盔／球帽 ---------- */
function headPrims(R,K,P,o){const H=R.H,face=R.face,U=R.U,hs=R.hs||1;
  {const CO=K.custom,cc=!CO?K.sleeve:CO.arms==='sleeveless'?null:CO.thobe?CO.thobe:CO.suit?(CO.suit.zhongshan?K.jersey:(CO.suit.shirt||'#ffffff')):K.jersey;
   if(cc)P.push(limb(vadd(R.neck,vmul(U,-.02)),vadd(R.neck,vmul(U,.03)),.074,.066,cc,{rimA:.4,dz:.004}));
   /* 逃逸外勞的脖子毛巾、海倫·凱勒的蕾絲高領 */
   if(CO&&CO.towel){P.push(limb(vadd(R.neck,vmul(U,-.035)),vadd(R.neck,vmul(U,.012)),.094,.086,CO.towel,{rimA:.35,dz:-.003}));const tl=vadd(vadd(R.neck,vmul(R.Fc,.07)),vmul(U,-.03));P.push(limb(tl,vadd(tl,vmul(U,-.13)),.03,.026,shade(CO.towel,-.06),{rimA:.3,dz:-.004}));}
   if(CO&&CO.laceCollar)P.push(fnPrim(vadd(R.neck,vmul(U,.03)),g=>{const c=P3(vadd(R.neck,vmul(U,.03)));if(c.s<8)return;const n=14;g.fillStyle='#fbf8f0';for(let i=0;i<n;i++){const th=i/n*Math.PI*2,p=P3(vadd(vadd(R.neck,vmul(U,.032)),vadd(vmul(R.Fc,Math.cos(th)*.072),vmul(R.Rc,Math.sin(th)*.072))));if(!p.ok)continue;g.beginPath();g.arc(p.x,p.y,Math.max(.6,.016*p.s),0,7);g.fill();}},-.006));}
  P.push(limb(R.neck,vadd(H,vmul(U,-.06)),.056,.05,shade(K.skin,-.08),{rimA:.5}));
  /* 頭：上面是頭顱，下面接一個往前收的下顎，整顆頭變成上寬下窄的蛋形，不再是一顆球插在柱子上 */
  P.push(sph(vadd(vadd(H,vmul(face,.008)),vmul(U,.01)),.092*hs,K.skin,{rimA:.5}));
  P.push(limb(vadd(H,vmul(U,-.01)),vadd(vadd(H,vmul(U,-.088*hs)),vmul(face,.035)),.083*hs,.045*hs,K.skin,{rimA:.4,dz:-.001}));
  const left=vnorm(vcross(face,UP)),flapSide=vmul(left,o.flapR?-1:1),helm=o.helmet;
  P.push(fnPrim(H,g=>{const hc=K.hat,c=P3(vadd(H,vmul(U,helm?.03:.045))),r=(helm?.13:.112)*c.s*hs;if(r<1)return;
    /* 臉部陰影（無臉剪影） */
    const fv0=vdot(face,toCam(H));if(fv0>-.1){const fp=P3(vadd(H,vadd(vmul(face,.075),vmul(U,helm?-.005:.005)))),fr=P3(vadd(H,vadd(vmul(face,.075),vmul(vnorm(vcross(UP,face)),.06))));
      /* 帽簷陰影：一條橫過眼睛的暗帶（轉播遠景裡球員本來就是這樣），加一點鼻樑受光，正面看起來就有臉 */
      const ang0=Math.atan2(fr.y-fp.y,fr.x-fp.x),ew=Math.hypot(fr.x-fp.x,fr.y-fp.y);g.save();g.globalAlpha=clamp((fv0+.1)*2.5,0,1);g.fillStyle=K.noCap&&K.custom?'rgba(8,12,30,.1)':'rgba(8,12,30,.42)';g.beginPath();g.ellipse(fp.x,fp.y,Math.max(1,ew*1.15),.03*fp.s,ang0,0,7);g.fill();
      const np=P3(vadd(H,vadd(vmul(face,.094),vmul(U,-.035))));g.fillStyle='rgba(255,236,215,.22)';g.beginPath();g.ellipse(np.x,np.y,.011*np.s,.022*np.s,ang0,0,7);g.fill();
      const mp=P3(vadd(H,vadd(vmul(face,.085),vmul(U,-.068))));g.fillStyle='rgba(60,30,25,.28)';g.beginPath();g.ellipse(mp.x,mp.y,.02*mp.s,.006*mp.s,ang0,0,7);g.fill();g.restore();}

    const pu=P3(vadd(H,vmul(U,.1))),ph=P3(H),ang=Math.atan2(pu.x-ph.x,-(pu.y-ph.y));
    if(K.noCap&&K.custom){
      const CO=K.custom,side2=vnorm(vcross(UP,face)),fv=vdot(face,toCam(H)),E=(x,y,rx,ry,ro,a0=0,a1=7)=>{if(rx>.4&&ry>.4){g.beginPath();g.ellipse(x,y,rx,ry,ro,a0,a1);g.fill();}};
      const RT=(x,y,fn)=>{g.save();g.translate(x,y);g.rotate(ang);fn();g.restore();};
      const hp=P3(H),hsS=hp.s*hs;
      /* ---- 頭髮（不同髮型不再共用同一顆橢圓）；從背後看會蓋住後腦 ---- */
      const st=CO.hairStyle||'';
      if(st==='bald'){if(fv>-.4&&hsS>10){const sp=P3(vadd(H,vadd(vmul(U,.07*hs),vmul(face,.03))));g.fillStyle=CO.oilSheen?'rgba(255,255,255,.3)':'rgba(255,250,240,.16)';E(sp.x-LIGHT.x*.02*sp.s,sp.y-.01*sp.s,.035*sp.s,.018*sp.s,ang-.3);}}
      else if(st!=='turban'){
        const tp=P3(vadd(H,vmul(U,.058*hs)));g.fillStyle=K.hair;
        if(fv<-.05&&!['fade','kim'].includes(st)){const bk=P3(vadd(H,vadd(vmul(face,-.035),vmul(U,.01))));E(bk.x,bk.y,.09*bk.s*hs,(st==='mj'||st==='lincoln'?.1:.078)*bk.s*hs,ang);}
        if(st==='kim'&&tp.s>2){RT(tp.x,tp.y,()=>{g.fillRect(-.075*tp.s,-.055*tp.s,.15*tp.s,.065*tp.s);g.fillStyle='rgba(120,110,100,.35)';g.fillRect(-.09*tp.s,.0,.18*tp.s,.03*tp.s);});}
        else if(st==='trump'){E(tp.x+.01*tp.s,tp.y-.005*tp.s,.105*tp.s*hs,.058*tp.s*hs,ang-.12);const fl=P3(vadd(H,vadd(vmul(U,.045*hs),vmul(face,.07))));E(fl.x,fl.y,.06*fl.s*hs,.028*fl.s*hs,ang+.25);}
        else if(st==='bun'){E(tp.x,tp.y,.095*tp.s*hs,.065*tp.s*hs,ang);const bn=P3(vadd(H,vadd(vmul(U,.03),vmul(face,-.095))));if(bn.s>2){g.beginPath();g.arc(bn.x,bn.y,Math.max(.5,.045*bn.s),0,7);g.fill();}}
        else if(st==='afro'){const ac=P3(vadd(H,vadd(vmul(U,.05*hs),vmul(face,-.01))));E(ac.x,ac.y,.135*ac.s*hs,.12*ac.s*hs,ang);g.fillStyle='rgba(255,255,255,.06)';E(ac.x-.03*ac.s,ac.y-.04*ac.s,.06*ac.s,.04*ac.s,ang);}
        else if(st==='mj'){E(tp.x,tp.y,.1*tp.s*hs,.06*tp.s*hs,ang);for(const k2 of[-1,1]){const cp=P3(vadd(H,vadd(vadd(vmul(side2,k2*.078),vmul(U,-.045*hs)),vmul(face,-.015))));if(vdot(vmul(side2,k2),toCam(H))>-.5)E(cp.x,cp.y,.02*cp.s*hs,.062*cp.s*hs,ang+k2*.12);}
          if(fv>.2){const cu=P3(vadd(H,vadd(vadd(vmul(face,.088),vmul(U,.035)),vmul(side2,.02))));g.strokeStyle=K.hair;g.lineWidth=Math.max(.6,.01*cu.s);g.beginPath();g.arc(cu.x,cu.y+.012*cu.s,.014*cu.s,-1.2,2.2);g.stroke();}}
        else if(st==='silver'){const sp=P3(vadd(H,vadd(vmul(U,.056*hs),vmul(face,-.012))));E(sp.x,sp.y,.094*sp.s*hs,.055*sp.s*hs,ang);g.fillStyle='rgba(255,255,255,.35)';E(sp.x-.02*sp.s,sp.y-.012*sp.s,.05*sp.s,.012*sp.s,ang-.15);}
        else if(st==='jfk'){E(tp.x,tp.y,.104*tp.s*hs,.07*tp.s*hs,ang);const qf=P3(vadd(H,vadd(vadd(vmul(U,.07*hs),vmul(face,.05)),vmul(side2,.025))));E(qf.x,qf.y,.06*qf.s*hs,.035*qf.s*hs,ang-.3);}
        else if(st==='xi'){const xp=P3(vadd(H,vmul(U,.054*hs)));E(xp.x,xp.y,.097*xp.s*hs,.055*xp.s*hs,ang);if(fv>-.2&&xp.s>14){g.strokeStyle='rgba(255,255,255,.18)';g.lineWidth=Math.max(.5,.006*xp.s);RT(xp.x,xp.y,()=>{g.beginPath();g.moveTo(-.035*xp.s,-.04*xp.s);g.lineTo(-.05*xp.s,.015*xp.s);g.stroke();});}}
        else if(st==='sidepart'){E(tp.x,tp.y,.096*tp.s*hs,.062*tp.s*hs,ang);if(tp.s>14){g.strokeStyle='rgba(0,0,0,.35)';g.lineWidth=Math.max(.5,.006*tp.s);RT(tp.x,tp.y,()=>{g.beginPath();g.moveTo(.03*tp.s,-.055*tp.s);g.lineTo(.04*tp.s,.0);g.stroke();});}}
        else if(st==='fade'){g.save();g.globalAlpha=.88;const fp=P3(vadd(H,vmul(U,.052*hs)));E(fp.x,fp.y,.093*fp.s*hs,.05*fp.s*hs,ang);g.restore();}
        else if(st==='messy'){E(tp.x,tp.y,.098*tp.s*hs,.064*tp.s*hs,ang);if(tp.s>8)RT(tp.x,tp.y,()=>{for(let i=0;i<5;i++){const x=(-.07+i*.035)*tp.s,h2=(.03+(i%2)*.018)*tp.s;g.beginPath();g.moveTo(x-.018*tp.s,-.03*tp.s);g.lineTo(x+.004*tp.s,-.03*tp.s-h2);g.lineTo(x+.02*tp.s,-.03*tp.s);g.fill();}});}
        else if(st==='lincoln'){E(tp.x,tp.y,.1*tp.s*hs,.066*tp.s*hs,ang);for(const k2 of[-1,1]){const ep=P3(vadd(H,vadd(vmul(side2,k2*.085),vmul(U,.0))));E(ep.x,ep.y,.025*ep.s*hs,.04*ep.s*hs,ang);}}
        else E(tp.x,tp.y,.096*tp.s*hs,.064*tp.s*hs,ang);
      }
      /* ---- 鬍子、刺青、眼鏡：全部跟著頭的角度 ang 一起轉 ---- */
      if(CO.beard==='chin'&&fv>-.2){const bp=P3(vadd(H,vadd(vmul(U,-.075*hs),vmul(face,.035))));g.fillStyle=K.hair;E(bp.x,bp.y,.078*bp.s*hs,.042*bp.s*hs,ang,0,Math.PI);}
      if(CO.beard==='long'&&fv>-.2){const bp=P3(vadd(H,vadd(vmul(U,-.11*hs),vmul(face,.04))));g.fillStyle='#5c5a55';E(bp.x,bp.y,.065*bp.s*hs,.095*bp.s*hs,ang);}
      if(CO.beard==='goatee'&&fv>.05){const bp=P3(vadd(H,vadd(vmul(U,-.088*hs),vmul(face,.07))));g.fillStyle='#16110e';E(bp.x,bp.y,.026*bp.s*hs,.03*bp.s*hs,ang);
        if(fv>.25){const mp=P3(vadd(H,vadd(vmul(face,.088),vmul(U,-.056*hs))));g.strokeStyle='#16110e';g.lineWidth=Math.max(.6,.009*mp.s);RT(mp.x,mp.y,()=>{g.beginPath();g.ellipse(0,.012*mp.s,.022*mp.s,.02*mp.s,0,Math.PI*1.05,Math.PI*1.95);g.stroke();});}}
      if(CO.mustache&&fv>.25){const mp=P3(vadd(H,vadd(vmul(face,.09),vmul(U,-.054*hs))));g.fillStyle='#1e1712';RT(mp.x,mp.y,()=>g.fillRect(-.018*mp.s,-.008*mp.s,.036*mp.s,.014*mp.s));}
      if(CO.faceTat&&fv>.15){const tp2=P3(vadd(H,vadd(vadd(vmul(face,.086),vmul(U,.018)),vmul(side2,.05))));if(tp2.s>12){g.save();g.globalAlpha=clamp((fv-.15)*3,0,.85);g.strokeStyle='#1a1b24';g.lineWidth=Math.max(.5,.006*tp2.s);g.lineCap='round';RT(tp2.x,tp2.y,()=>{const s3=tp2.s;g.beginPath();g.arc(-.004*s3,.008*s3,.022*s3,-2.6,-.4);g.moveTo(.014*s3,-.018*s3);g.quadraticCurveTo(.03*s3,-.002*s3,.016*s3,.02*s3);g.moveTo(-.02*s3,-.012*s3);g.quadraticCurveTo(-.03*s3,.01*s3,-.012*s3,.026*s3);g.moveTo(.0,-.028*s3);g.lineTo(.012*s3,-.04*s3);g.stroke();});g.restore();}}
      if(CO.glasses&&fv>.2){let l0=null;for(const k2 of[-1,1]){const lp=P3(vadd(H,vadd(vadd(vmul(face,.092),vmul(U,.004)),vmul(side2,k2*.034)))),lr=.026*lp.s;if(lr<.6)continue;g.strokeStyle='rgba(230,240,255,.85)';g.lineWidth=Math.max(.8,lr*.16);g.beginPath();g.arc(lp.x,lp.y,lr,0,7);g.stroke();if(l0){g.beginPath();g.moveTo(l0.x+(lp.x-l0.x)*.35,l0.y+(lp.y-l0.y)*.35);g.lineTo(l0.x+(lp.x-l0.x)*.65,l0.y+(lp.y-l0.y)*.65);g.stroke();}l0=lp;}}
      if(CO.oilSheen&&fv>-.2&&hsS>12){for(const [ux,uy,uf,rw] of [[.02,.05,.07,.03],[-.04,-.02,.08,.018]]){const op=P3(vadd(H,vadd(vadd(vmul(side2,ux),vmul(U,uy)),vmul(face,uf))));g.fillStyle='rgba(255,255,255,.32)';E(op.x,op.y,rw*op.s,rw*.45*op.s,ang-.4);}}
      /* ---- 帽子：有明暗的立體帽冠＋帽帶＋帽簷 ---- */
      const crown=(b0,b1,w0,w1,col,band,dent)=>{const pb=P3(b0),pt=P3(b1);if(pb.s<2)return;
        /* 帽冠是圓柱：輪廓寬度要取「垂直於視線」的方向，側面看才不會縮成一條線 */let sd=vcross(U,toCam(b0));sd=vlen(sd)>1e-4?vnorm(sd):side2;const q=[P3(vadd(b0,vmul(sd,-w0))),P3(vadd(b0,vmul(sd,w0))),P3(vadd(b1,vmul(sd,w1))),P3(vadd(b1,vmul(sd,-w1)))];
        const lx=LIGHT.x>=0?1:-1,gr=g.createLinearGradient(q[0].x,q[0].y,q[1].x,q[1].y);gr.addColorStop(0,lx<0?litC(col,.22):drkC(col,.35));gr.addColorStop(.45,col);gr.addColorStop(1,lx<0?drkC(col,.35):litC(col,.22));
        g.fillStyle=gr;g.beginPath();q.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.fill();
        g.fillStyle=litC(col,.12);E(pt.x,pt.y,Math.hypot(q[2].x-q[3].x,q[2].y-q[3].y)/2,Math.max(.5,.022*pt.s),ang);
        if(dent){g.fillStyle=drkC(col,.35);E(pt.x,pt.y+.004*pt.s,.03*pt.s,.008*pt.s,ang);}
        if(band){const u2=vadd(b0,vmul(U,.028*hs)),r2=[P3(vadd(b0,vmul(sd,-w0*1.01))),P3(vadd(b0,vmul(sd,w0*1.01))),P3(vadd(u2,vmul(sd,w0*.99))),P3(vadd(u2,vmul(sd,-w0*.99)))];g.fillStyle=band;g.beginPath();r2.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.fill();}};
      const brim=(c3,rx,ry,col)=>{const p=P3(c3);if(p.s<2)return;const fy=Math.max(.25,Math.abs(vdot(U,toCam(c3))));g.fillStyle=drkC(col,.12);E(p.x,p.y,rx*p.s,Math.max(ry,rx*fy*.5)*p.s,ang);g.strokeStyle=litC(col,.18);g.lineWidth=Math.max(.5,.006*p.s);g.beginPath();g.ellipse(p.x,p.y,rx*p.s,Math.max(ry,rx*fy*.5)*p.s,ang,0,Math.PI);g.stroke();};
      if(CO.headwear==='tophat'){const b0=vadd(H,vmul(U,.07*hs)),b1=vadd(H,vmul(U,.27*hs));brim(b0,.15*hs,.036*hs,CO.hat);crown(b0,b1,.086*hs,.082*hs,CO.hat,'#2b2b33');}
      else if(CO.headwear==='porkpie'||CO.headwear==='fedora'){const fe=CO.headwear==='fedora',b0=vadd(H,vmul(U,.062*hs)),b1=vadd(H,vmul(U,(fe?.15:.125)*hs));brim(b0,(fe?.165:.15)*hs,.04*hs,CO.hat);crown(b0,b1,.094*hs,(fe?.074:.088)*hs,CO.hat,fe?'#f1f2f4':drkC(CO.hat,.45),fe);}
      else if(CO.headwear==='turban'){const hb=P3(vadd(H,vmul(U,.065*hs))),col=CO.hat||'#f4f2ea';g.fillStyle=col;E(hb.x,hb.y,.118*hb.s*hs,.092*hb.s*hs,ang);if(hb.s>10){g.strokeStyle=drkC(col,.18);g.lineWidth=Math.max(.6,.008*hb.s);RT(hb.x,hb.y,()=>{for(const k2 of[-.04,0,.04]){g.beginPath();g.ellipse(0,k2*hb.s,.11*hb.s,.035*hb.s,.22,Math.PI*.05,Math.PI*.95);g.stroke();}});}}
      else if(CO.headwear==='hardhat'){/* 往下壓貼合頭顱、補帽頂稜線與帽簷 */const hb=P3(vadd(H,vmul(U,.03*hs))),r=Math.max(.8,.112*hb.s*hs),col=CO.hat||'#f5c518';if(hb.s>2){const gr=g.createRadialGradient(hb.x+LIGHT.x*r*.4,hb.y-r*.55,r*.08,hb.x,hb.y,r*1.1);gr.addColorStop(0,litC(col,.3));gr.addColorStop(.6,col);gr.addColorStop(1,drkC(col,.3));g.fillStyle=gr;g.beginPath();g.arc(hb.x,hb.y,r,Math.PI+ang,ang);g.fill();
          g.fillStyle=drkC(col,.08);E(hb.x,hb.y,r*1.18,.028*hb.s,ang);g.strokeStyle=litC(col,.25);g.lineWidth=Math.max(.7,r*.09);RT(hb.x,hb.y,()=>{g.beginPath();g.moveTo(0,-r*.98);g.lineTo(0,-r*.15);g.stroke();});}}
    }else{
    /* 頭髮：帽緣下方、後腦與兩側露出一點 */
    if(K.hair&&!o.cgear&&vdot(face,toCam(H))<.55){const hp=P3(vadd(H,vadd(vmul(U,helm?-.055:-.04),vmul(face,-.045))));g.fillStyle=K.hair;g.beginPath();g.ellipse(hp.x,hp.y,.092*hp.s*hs,.06*hp.s*hs,0,0,7);g.fill();}
    /* 帽體底部沿頭部軸線裁切：撲接、滑壘頭橫著時帽子不會被切歪 */
    g.save();g.beginPath();g.translate(c.x,c.y);g.rotate(ang);g.rect(-r*1.6,-r*1.6,r*3.2,r*(helm?1.95:1.62));g.rotate(-ang);g.translate(-c.x,-c.y);g.clip();
    const gr=g.createRadialGradient(c.x+LIGHT.x*r*.45,c.y+LIGHT.y*r*.45,r*.05,c.x,c.y,r*1.05);gr.addColorStop(0,litC(hc,helm?.34:.12));gr.addColorStop(.35,litC(hc,helm?.1:.04));gr.addColorStop(.7,hc);gr.addColorStop(1,drkC(hc,.4));
    g.fillStyle=gr;g.beginPath();g.arc(c.x,c.y,r,0,7);g.fill();g.restore();
    if(helm&&!o.cgear){const ep=P3(vadd(H,vadd(vmul(flapSide,.085),vadd(vmul(U,-.035),vmul(face,.01))))),eg=g.createRadialGradient(ep.x+LIGHT.x*r*.2,ep.y+LIGHT.y*r*.2,1,ep.x,ep.y,.08*ep.s);eg.addColorStop(0,litC(hc,.15));eg.addColorStop(1,drkC(hc,.3));
      if(vdot(flapSide,toCam(H))>-.6){g.fillStyle=eg;g.beginPath();g.ellipse(ep.x,ep.y,.055*ep.s,.072*ep.s,0,0,7);g.fill();g.fillStyle='rgba(0,0,0,.35)';g.beginPath();g.arc(ep.x,ep.y,.014*ep.s,0,7);g.fill();}}
    /* 帽簷：朝臉的方向伸出 */
    const side=vnorm(vcross(UP,face)),bb=vadd(H,vmul(U,helm?.005:.03)),b1=P3(vadd(bb,vadd(vmul(face,.08),vmul(side,.085)))),b2=P3(vadd(bb,vadd(vmul(face,.08),vmul(side,-.085)))),bt=P3(vadd(bb,vadd(vmul(face,.2),vmul(U,-.012))));
    g.fillStyle=drkC(hc,.25);g.beginPath();g.moveTo(b1.x,b1.y);g.quadraticCurveTo(2*bt.x-(b1.x+b2.x)/2,2*bt.y-(b1.y+b2.y)/2,b2.x,b2.y);g.closePath();g.fill();
    g.strokeStyle=litC(hc,.25);g.lineWidth=Math.max(.6,.008*c.s);g.beginPath();g.moveTo(b1.x,b1.y);g.quadraticCurveTo(2*bt.x-(b1.x+b2.x)/2,2*bt.y-(b1.y+b2.y)/2,b2.x,b2.y);g.stroke();}
    if(helm&&o.cflap){const cp=P3(vadd(H,vadd(vmul(flapSide,.075),vadd(vmul(face,.075),vmul(U,-.085))))),cr=.042*cp.s;if(cr>1&&vdot(flapSide,toCam(H))>-.5){const cg=g.createRadialGradient(cp.x+LIGHT.x*cr*.4,cp.y+LIGHT.y*cr*.4,cr*.1,cp.x,cp.y,cr*1.3);cg.addColorStop(0,litC(hc,.2));cg.addColorStop(1,drkC(hc,.35));g.fillStyle=cg;g.beginPath();g.ellipse(cp.x,cp.y,cr*1.25,cr*.8,.4,0,7);g.fill();}}
    if(!helm&&K.shades&&vdot(face,toCam(H))>.2){const sd2=vnorm(vcross(UP,face));for(const k2 of[-1,1]){const lp=P3(vadd(H,vadd(vadd(vmul(face,.092),vmul(U,.005)),vmul(sd2,k2*.036)))),lr=.03*lp.s;if(lr<.6)continue;g.fillStyle='#0d1018';g.beginPath();g.ellipse(lp.x,lp.y,lr,lr*.62,ang,0,7);g.fill();g.fillStyle='rgba(130,210,255,.55)';g.beginPath();g.ellipse(lp.x-lr*.35,lp.y-lr*.2,lr*.35,lr*.15,-.3,0,7);g.fill();}}
    /* 帽徽：面向鏡頭時畫在帽子正中 */
    if(K.uni&&!o.cgear&&vdot(face,toCam(H))>.3){const ctr=vadd(H,vadd(vmul(U,helm?.075:.088),vmul(face,helm?.1:.088))),lp=P3(ctr);if(.075*lp.s*hs*CAMZ>=5){const [A,B,C]=affFix(ctr,vnorm(vcross(U,face)),vmul(U,-1),.042*hs);g.save();g.globalAlpha=clamp((vdot(face,toCam(H))-.3)*4,0,1);drawAff(g,capTex(K),A,B,C);g.restore();}}
    else if(K.logoTxt&&!o.cgear&&vdot(face,toCam(H))>.3){const lp=P3(vadd(H,vadd(vmul(U,helm?.075:.088),vmul(face,helm?.1:.088)))),fs=.075*lp.s*hs;if(fs>=4){g.save();g.font=`900 ${fs.toFixed(1)}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.lineWidth=Math.max(.8,fs*.14);g.strokeStyle=drkC(hc,.5);g.strokeText(K.logoTxt,lp.x,lp.y);g.fillStyle=K.logo;g.fillText(K.logoTxt,lp.x,lp.y);g.restore();}}
    /* 捕手面罩：正面是護面鐵條，背面是固定帶 */
    if(o.cgear){const fv=vdot(face,toCam(H));if(fv>-.15){const mc=P3(vadd(H,vadd(vmul(face,.105),vmul(U,-.03)))),mw=.085*mc.s,mh=.11*mc.s;if(mw>1.2){g.save();g.globalAlpha=clamp((fv+.15)*2.5,0,1);g.fillStyle='rgba(18,20,26,.88)';g.beginPath();g.ellipse(mc.x,mc.y,mw,mh,ang,0,7);g.fill();g.strokeStyle=shade(K.gear,.25);g.lineWidth=Math.max(.6,mw*.09);for(const k2 of[-.45,0,.45]){g.beginPath();g.moveTo(mc.x-mw*.85,mc.y+mh*k2);g.lineTo(mc.x+mw*.85,mc.y+mh*k2);g.stroke();}g.beginPath();g.moveTo(mc.x,mc.y-mh*.9);g.lineTo(mc.x,mc.y+mh*.9);g.stroke();g.restore();}}
      if(fv<.2){g.strokeStyle='rgba(15,17,24,.85)';g.lineWidth=Math.max(.8,.016*c.s);for(const k2 of[-1,1]){const s1=P3(vadd(H,vadd(vmul(left,k2*.09),vmul(U,.02)))),s2=P3(vadd(H,vadd(vmul(face,-.1),vmul(U,k2>0?.05:-.03))));g.beginPath();g.moveTo(s1.x,s1.y);g.lineTo(s2.x,s2.y);g.stroke();}}}
    /* 烤漆高光與邊緣光 */
    if(helm){g.fillStyle='rgba(255,255,255,.12)';g.beginPath();g.ellipse(c.x-r*.3,c.y-r*.42,r*.5,r*.24,-.5,0,7);g.fill();
    g.fillStyle='rgba(255,255,255,.42)';g.beginPath();g.ellipse(c.x-r*.42,c.y-r*.6,r*.2,r*.07,-.6,0,7);g.fill();}
    if(!(K.noCap&&K.custom))rimArc(g,c.x,c.y,r*.95,.9,1.15,.75);},-.03));}

/* ================= 連續四肢：髖→膝→踝、肩→肘→腕畫成「一個」外形 =================
   以前每一段是一根獨立膠囊疊起來，膝蓋、手肘看得到接縫。現在沿骨架兩側算出一條連續外緣：
   關節外側沿圓弧繞過去，內側（膝窩、肘窩）收成一個摺角，整條四肢只填一次色，明暗沿著輪廓走，所以不會在關節斷開。
   四肢直直朝鏡頭（透視縮成一團）時算不好，就自動退回舊的膠囊畫法。 */
function segX(p1,p2,p3,p4){const d1x=p2.x-p1.x,d1y=p2.y-p1.y,d2x=p4.x-p3.x,d2y=p4.y-p3.y,den=d1x*d2y-d1y*d2x;if(Math.abs(den)<1e-9)return null;
  const t=((p3.x-p1.x)*d2y-(p3.y-p1.y)*d2x)/den,u=((p3.x-p1.x)*d1y-(p3.y-p1.y)*d1x)/den;if(t<0||t>1||u<0||u>1)return null;return {x:p1.x+d1x*t,y:p1.y+d1y*t};}
function ang3(a,b,c){return Math.acos(clamp(vdot(vnorm(vsub(b,a)),vnorm(vsub(c,b))),-1,1));}
const CH_T=[0,.17,.34,.5,.66,.83,1];
function chainGeo(nodes,segs){
  const N=nodes.length,S=N-1,PP=nodes.map(([p])=>P3(p)),NT=CH_T.length;
  for(let i=0;i<S;i++){const a=PP[i],b=PP[i+1];if(!isFinite(a.x+a.y+b.x+b.y)||a.ok===false||b.ok===false)return null;const L=Math.hypot(b.x-a.x,b.y-a.y),rm=Math.max(nodes[i][1]*a.s,nodes[i+1][1]*b.s);if(L<rm*.6)return null;}
  const seg=[];
  for(let k=0;k<S;k++){const [a3,r1]=nodes[k],[b3,r2]=nodes[k+1],pa=PP[k],pb=PP[k+1],dx=pb.x-pa.x,dy=pb.y-pa.y,L=Math.hypot(dx,dy),n={x:-dy/L,y:dx/L};
    let bl=.05,br=.05,bt=.5,amt=0;const bg=(segs[k]||{}).bulge;
    if(bg){const [dir,t0,am]=bg,m3=vlerp(a3,b3,t0),pm=P3(m3),pq=P3(vadd(m3,vmul(dir,.1))),bx=pq.x-pm.x,by=pq.y-pm.y,bln=Math.hypot(bx,by)||1,c=(bx*n.x+by*n.y)/bln;bt=t0;bl+=am*Math.max(0,c);br+=am*Math.max(0,-c);}
    const pts=CH_T.map(t=>{const c=P3(vlerp(a3,b3,t)),r=lerp(r1,r2,t)*c.s,bump=t<bt?Math.sin(Math.PI/2*t/bt):Math.sin(Math.PI/2*(1-t)/(1-bt)),e=.05*(1-bump);
      return {c,rl:r*(1+bl*bump+e),rr:r*(1+br*bump+e)};});
    seg.push({n,pts});}
  /* 關節：上下兩段在關節點的半徑取平均，外形不會有台階 */
  for(let k=0;k<S-1;k++){const A=seg[k].pts[NT-1],B=seg[k+1].pts[0],l=(A.rl+B.rl)/2,r=(A.rr+B.rr)/2;A.rl=B.rl=l;A.rr=B.rr=r;}
  const creases=[];
  const side=sg=>{let out=[];
    for(let k=0;k<S;k++){const s=seg[k],cur=s.pts.map(p=>{const r=sg>0?p.rl:p.rr;return {x:p.c.x+s.n.x*sg*r,y:p.c.y+s.n.y*sg*r,nx:s.n.x*sg,ny:s.n.y*sg,r};});
      if(k===0){out=cur;continue;}
      const A=out,B=cur,na=A.length,jc=seg[k].pts[0];let hit=null;
      /* 上一段與這一段的邊線在關節附近交叉＝彎曲的內側：剪掉交叉的部分，收成摺角 */
      for(let i=na-1;i>=Math.max(1,na-6)&&!hit;i--)for(let j=0;j<Math.min(B.length-1,5)&&!hit;j++){const X=segX(A[i-1],A[i],B[j],B[j+1]);if(X)hit={i,j,X};}
      if(hit){let nx=A[hit.i].nx+B[hit.j+1].nx,ny=A[hit.i].ny+B[hit.j+1].ny;const nl=Math.hypot(nx,ny)||1;const X={x:hit.X.x,y:hit.X.y,nx:nx/nl,ny:ny/nl,r:A[hit.i].r,crease:true};
        out=[...A.slice(0,hit.i),X,...B.slice(hit.j+1)];creases.push({k,X,c:jc.c,r:(jc.rl+jc.rr)/2});}
      else{/* 外側：沿圓弧繞過關節 */const a=A[na-1],b=B[0],arc=[];for(const t of[.2,.4,.6,.8]){let nx=lerp(a.nx,b.nx,t),ny=lerp(a.ny,b.ny,t);const l=Math.hypot(nx,ny)||1;nx/=l;ny/=l;const r=lerp(a.r,b.r,t);arc.push({x:jc.c.x+nx*r,y:jc.c.y+ny*r,nx,ny,r});}
        out=[...A,...arc,...B];}}
    return out;};
  const L=side(1),R=side(-1),s0=seg[0],sN=seg[S-1],e0=s0.pts[0],eN=sN.pts[NT-1],a0=Math.atan2(s0.n.y,s0.n.x),aN=Math.atan2(sN.n.y,sN.n.x);
  const path=g=>{g.beginPath();smoothTo(g,L,true);g.arc(eN.c.x,eN.c.y,(eN.rl+eN.rr)/2,aN,aN-Math.PI,true);smoothTo(g,[...R].reverse(),false);g.arc(e0.c.x,e0.c.y,(e0.rl+e0.rr)/2,a0+Math.PI,a0,true);g.closePath();};
  const at=u=>{const k=clamp(Math.floor(u),0,S-1);return vlerp(nodes[k][0],nodes[k+1][0],u-k);};
  return {L,R,path,creases,at,S,n:seg.map(q=>q.n),rMax:Math.max(...nodes.map(([p,r])=>r*P3(p).s))};}
/* 明暗：沿骨架切成一片片，每片用「實色」漸層（受光側偏暖白、背光側偏夜空藍），關節附近的切片法線逐步轉向，
   所以明暗沿著彎曲連續轉過去；實色切片互相重疊一點點，不會有半透明疊加的細縫 */
const CH_D=.34,CH_LT=[255,246,232],CH_DK=[26,28,42],CH_CC=new Map();
function chMix(hex,to,t){const k=hex+to[0]+'|'+Math.round(t*40);let v=CH_CC.get(k);if(v)return v;const a=hexRgb(hex);v=rgbHex(a.map((x,i)=>x+(to[i]-x)*t));if(CH_CC.size>4000)CH_CC.clear();CH_CC.set(k,v);return v;}
/* 霧面布料的明暗曲線（取代塑膠感的亮邊）：k＝左側法線與光的夾角 */
function chStops(gr,col,k){const L=Math.max(0,k),D=Math.max(0,-k),lit=t=>chMix(col,CH_LT,t),dk=t=>chMix(col,CH_DK,t);
  if(k>=0){gr.addColorStop(0,lit(.02+.05*L));gr.addColorStop(.24,lit(.03+.11*L));gr.addColorStop(.56,col);gr.addColorStop(.82,dk(.08+.14*L));gr.addColorStop(1,dk(.2+.26*L));}
  else{gr.addColorStop(0,dk(.2+.26*D));gr.addColorStop(.18,dk(.08+.14*D));gr.addColorStop(.44,col);gr.addColorStop(.76,lit(.03+.11*D));gr.addColorStop(1,lit(.02+.05*D));}}
function chEdge(col,k){return k>=0?chMix(col,CH_LT,.08+.3*k):chMix(col,CH_DK,.18+.36*-k);}
function chRad(nodes,u){const S=nodes.length-1,k=clamp(Math.floor(u),0,S-1),t=clamp(u-k,0,1);return lerp(nodes[k][1],nodes[k+1][1],t);}
function chNorm(geo,u){const S=geo.S;for(let j=1;j<S;j++)if(Math.abs(u-j)<CH_D){const t=(u-(j-CH_D))/(2*CH_D),a=geo.n[j-1],b=geo.n[j];let x=lerp(a.x,b.x,t),y=lerp(a.y,b.y,t);const l=Math.hypot(x,y)||1;return {x:x/l,y:y/l};}
  return geo.n[clamp(Math.floor(u),0,S-1)];}
function chSlice(g,geo,nodes,ua,ub,col,ov0){const ca=P3(geo.at(ua)),cb=P3(geo.at(ub)),ma=chNorm(geo,ua),mb=chNorm(geo,ub),rA=chRad(nodes,ua)*ca.s,rB=chRad(nodes,ub)*cb.s,WA=rA*1.7+2,WB=rB*1.7+2;
  let tx=cb.x-ca.x,ty=cb.y-ca.y;const tl=Math.hypot(tx,ty);if(tl<1e-6){tx=-ma.y;ty=ma.x;}else{tx/=tl;ty/=tl;}const ov=ov0??.9;
  let mx=ma.x+mb.x,my=ma.y+mb.y;const ml=Math.hypot(mx,my)||1;mx/=ml;my/=ml;const cx=(ca.x+cb.x)/2,cy=(ca.y+cb.y)/2,r=(rA+rB)/2*1.12,k=mx*LIGHT.x+my*LIGHT.y;
  const gr=g.createLinearGradient(cx+mx*r,cy+my*r,cx-mx*r,cy-my*r),eL=chEdge(col,k),eR=chEdge(col,-k);
  chStops(gr,col,k);
  g.fillStyle=gr;g.beginPath();g.moveTo(ca.x+ma.x*WA-tx*ov,ca.y+ma.y*WA-ty*ov);g.lineTo(cb.x+mb.x*WB+tx*ov,cb.y+mb.y*WB+ty*ov);g.lineTo(cb.x-mb.x*WB+tx*ov,cb.y-mb.y*WB+ty*ov);g.lineTo(ca.x-ma.x*WA-tx*ov,ca.y-ma.y*WA-ty*ov);g.closePath();g.fill();}
function chSlab(g,geo,nodes,ua,ub){const ca=P3(geo.at(ua)),cb=P3(geo.at(ub)),ma=chNorm(geo,Math.abs(ua-Math.round(ua))<.01?ua:ua),mb=chNorm(geo,ub),WA=chRad(nodes,ua)*ca.s*1.8+2,WB=chRad(nodes,ub)*cb.s*1.8+2;
  /* 關節處用兩段法線的平均（角平分線）當分界，上下兩段的條紋剛好在膝蓋接起來 */const mid=(u,m)=>{const j=Math.round(u);if(Math.abs(u-j)<.01&&j>0&&j<geo.S){const a=geo.n[j-1],b=geo.n[j];let x=a.x+b.x,y=a.y+b.y;const l=Math.hypot(x,y)||1;return {x:x/l,y:y/l};}return m;};
  const A=mid(ua,ma),B=mid(ub,mb);g.beginPath();g.moveTo(ca.x+A.x*WA,ca.y+A.y*WA);g.lineTo(cb.x+B.x*WB,cb.y+B.y*WB);g.lineTo(cb.x-B.x*WB,cb.y-B.y*WB);g.lineTo(ca.x-A.x*WA,ca.y-A.y*WA);g.closePath();}
/* 實色切片（改良）：關節的分界線全部通過關節中心——彎曲外側用扇形三角一片片轉過去；
   內側上下兩段各自只畫到角平分線（就是膝窩摺線），切片不會互相交叉折疊 */
function chainSlices(g,geo,nodes,cols,bands){const S=geo.S,PN=nodes.map(([p])=>P3(p)),T=[];
  for(let k=0;k<S;k++){let x=PN[k+1].x-PN[k].x,y=PN[k+1].y-PN[k].y;const l=Math.hypot(x,y)||1;T.push({x:x/l,y:y/l});}
  const nrm=v=>{const l=Math.hypot(v.x,v.y)||1;return {x:v.x/l,y:v.y/l};},neg=v=>({x:-v.x,y:-v.y});
  /* 每個關節：外側方向、內側角平分線、左右兩側哪邊是外側 */
  const J=[];for(let j=1;j<S;j++){const tA=T[j-1],tB=T[j],nA=geo.n[j-1],nB=geo.n[j],ov={x:tA.x-tB.x,y:tA.y-tB.y},st=Math.hypot(ov.x,ov.y)<.06;
    J[j]={c:PN[j],st,nA,nB,bin:nrm({x:tB.x-tA.x,y:tB.y-tA.y}),loA:nA.x*ov.x+nA.y*ov.y>0,loB:nB.x*ov.x+nB.y*ov.y>0,r:chRad(nodes,j)*PN[j].s};}
  const rays=(j,isA)=>{const q=J[j];if(q.st){const n=isA?q.nA:q.nB;return {L:n,R:neg(n)};}if(isA)return q.loA?{L:q.nA,R:q.bin}:{L:q.bin,R:neg(q.nA)};return q.loB?{L:q.nB,R:q.bin}:{L:q.bin,R:neg(q.nB)};};
  const grad=(cx,cy,m,r,col)=>{const k=m.x*LIGHT.x+m.y*LIGHT.y,gr=g.createLinearGradient(cx+m.x*r,cy+m.y*r,cx-m.x*r,cy-m.y*r),eL=chEdge(col,k),eR=chEdge(col,-k);
    chStops(gr,col,k);return gr;};
  const poly=pts=>{g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.fill();};
  const NSUB=4;
  /* 每一段只能畫在「自己那一側」：以關節的角平分線為界（大腿往回折到小腿旁邊時，小腿的切片不會蓋到大腿上） */
  const half=(j,keepB)=>{const q=J[j];if(!q||q.st)return;const tA=T[j-1],tB=T[j];if(tA.x*tB.x+tA.y*tB.y>.6)return;/* 只有彎超過約 50° 時另一段才可能蓋過來，小角度就不裁切，省效能 */const a=nrm({x:tA.x+tB.x,y:tA.y+tB.y}),d={x:-a.y,y:a.x},BIG=q.r*40+400,sg=keepB?1:-1,c=q.c;
    g.beginPath();g.moveTo(c.x+d.x*BIG,c.y+d.y*BIG);g.lineTo(c.x-d.x*BIG,c.y-d.y*BIG);g.lineTo(c.x-d.x*BIG+a.x*BIG*sg,c.y-d.y*BIG+a.y*BIG*sg);g.lineTo(c.x+d.x*BIG+a.x*BIG*sg,c.y+d.y*BIG+a.y*BIG*sg);g.closePath();g.clip();};
  for(let k=0;k<S;k++){const n=geo.n[k],t=T[k],col=cols[k];g.save();if(k>0)half(k,true);if(k<S-1)half(k+1,false);
    for(let i=0;i<NSUB;i++){const ua=k+i/NSUB,ub=k+(i+1)/NSUB,first=i===0,last=i===NSUB-1;
      const bA=first&&k>0?{c:J[k].c,...rays(k,false),joint:true,W:J[k].r*1.8+2}:null,bB=last&&k<S-1?{c:J[k+1].c,...rays(k+1,true),joint:true,W:J[k+1].r*1.8+2}:null;
      const mk=(u,sh)=>{const c=P3(geo.at(u)),W=chRad(nodes,u)*c.s*1.8+2;return {c:{x:c.x+t.x*sh,y:c.y+t.y*sh},L:n,R:neg(n),W};};
      const A=bA||mk(first?-.9+k:ua,-.9),B=bB||mk(last?k+1+.9:ub,.9);
      const pts=[{x:A.c.x+A.L.x*A.W,y:A.c.y+A.L.y*A.W},{x:B.c.x+B.L.x*B.W,y:B.c.y+B.L.y*B.W}];if(B.joint)pts.push(B.c);pts.push({x:B.c.x+B.R.x*B.W,y:B.c.y+B.R.y*B.W},{x:A.c.x+A.R.x*A.W,y:A.c.y+A.R.y*A.W});if(A.joint)pts.push(A.c);
      const um=(ua+ub)/2,cm=P3(geo.at(um));g.fillStyle=grad(cm.x,cm.y,n,chRad(nodes,um)*cm.s*1.12,col);poly(pts);}
    g.restore();
    /* 這一段結束的關節：外側扇形 */
    if(k<S-1){const q=J[k+1];if(q.st)continue;const so=q.loA?1:-1,ang=Math.abs(Math.atan2(q.nA.x*q.nB.y-q.nA.y*q.nB.x,q.nA.x*q.nB.x+q.nA.y*q.nB.y)),m=Math.max(2,Math.min(10,Math.ceil(ang/.12))),W=q.r*1.8+2,ex=1.2/W;
      for(let i=0;i<m;i++){const t0=i/m,t1=(i+1)/m,a=nrm({x:lerp(q.nA.x,q.nB.x,t0),y:lerp(q.nA.y,q.nB.y,t0)}),b=nrm({x:lerp(q.nA.x,q.nB.x,t1),y:lerp(q.nA.y,q.nB.y,t1)}),mm=nrm({x:a.x+b.x,y:a.y+b.y}),
          a2=nrm({x:a.x-(b.x-a.x)*ex*8,y:a.y-(b.y-a.y)*ex*8}),b2=nrm({x:b.x+(b.x-a.x)*ex*8,y:b.y+(b.y-a.y)*ex*8});
        g.fillStyle=grad(q.c.x,q.c.y,mm,q.r*1.12,(t0+t1)/2<.5?cols[k]:cols[k+1]);poly([{x:q.c.x,y:q.c.y},{x:q.c.x+a2.x*so*W,y:q.c.y+a2.y*so*W},{x:q.c.x+b2.x*so*W,y:q.c.y+b2.y*so*W}]);}}}
  for(const b of bands||[])chSlice(g,geo,nodes,b.u0,b.u1,b.col,0);}
/* 布料皺褶（每位球員固定、依名字產生）：褲襠往外斜的拉扯摺、大腿上一道垂墜摺、長褲在腳踝堆起來的橫摺。
   每一道摺都是「暗的一條＋旁邊淡淡亮的一條」，像布料真的隆起，透明度很低 */
function chainWrinkles(g,geo,nodes,w){const S=geo.S,rnd0=srand(w.seed>>>0),pt=(u,f)=>{const c=P3(geo.at(u)),n=chNorm(geo,u),r=chRad(nodes,u)*c.s;return {x:c.x+n.x*r*f,y:c.y+n.y*r*f,r,n};};
  const r0=chRad(nodes,.5)*P3(geo.at(.5)).s;if(r0<6)return;
  /* 大腿外側在螢幕上是法線的哪一邊 */const a=P3(nodes[0][0]),b=P3(vadd(nodes[0][0],vmul(w.lat,.1))),so=Math.sign((b.x-a.x)*geo.n[0].x+(b.y-a.y)*geo.n[0].y)||1;
  const fold=(u0,f0,u1,f1,bend,str)=>{const p0=pt(u0,f0),p1=pt(u1,f1),mx=(p0.x+p1.x)/2+p0.n.x*p0.r*bend,my=(p0.y+p1.y)/2+p0.n.y*p0.r*bend,lw=Math.max(.8,p0.r*.15);
    g.lineCap='round';g.strokeStyle='rgb(16,18,32)';g.globalAlpha=.11*str;g.lineWidth=lw;g.beginPath();g.moveTo(p0.x,p0.y);g.quadraticCurveTo(mx,my,p1.x,p1.y);g.stroke();
    const ox=LIGHT.x*lw*1.1,oy=LIGHT.y*lw*1.1;g.strokeStyle='rgb(255,250,240)';g.globalAlpha=.08*str;g.lineWidth=lw*.8;g.beginPath();g.moveTo(p0.x+ox,p0.y+oy);g.quadraticCurveTo(mx+ox,my+oy,p1.x+ox,p1.y+oy);g.stroke();};
  const j=()=>rnd0()-.5;
  /* 褲襠的拉扯摺：從大腿內側斜斜往外下方 */for(let i=0;i<2;i++){const u=.1+i*.1+j()*.04;fold(u,-so*.75,u+.16+j()*.05,so*(-.05+j()*.2),.12,.9);}
  /* 大腿中段一道垂墜摺 */{const u=.45+j()*.12;fold(u,so*.7,u+.18,-so*(.3+j()*.2),-.15,.7);}
  /* 小腿：一道斜摺 */if(S>=2){const u=1.25+j()*.15;fold(u,-so*.6,u+.12,so*.35,.1,.55);}
  /* 長褲腳踝堆起來的橫摺 */if(w.ankle&&S>=3){for(let i=0;i<3;i++){const u=S-.26+i*.08+j()*.02;fold(u,-.85,u+.02+j()*.03,.85,.18*(i%2?1:-1),.85);}}
  g.globalAlpha=1;}
/* 關節皺摺：彎得越多，膝窩／肘窩越暗、褲管擠出越多摺痕；膝蓋外側被布料繃緊，多一道受光 */
function chainCrease(g,geo,bend,folds){
  for(const c of geo.creases){const w=clamp(((bend[c.k-1]||0)-.3)/1.1,0,1);if(w<=.02)continue;const X=c.X,C=c.c,vl=Math.hypot(C.x-X.x,C.y-X.y)||1,ux=(C.x-X.x)/vl,uy=(C.y-X.y)/vl,r=c.r;
    {/* 膝窩（肘窩）陰影：沒有邊的柔和暗影，貼著摺角往內淡出 */const cx=X.x+ux*r*.25,cy=X.y+uy*r*.25,R0=r*(folds?.75:.5),rg=g.createRadialGradient(cx,cy,0,cx,cy,R0);rg.addColorStop(0,`rgba(10,16,42,${(folds?.32:.14)*w})`);rg.addColorStop(1,'rgba(10,16,42,0)');
      g.save();g.translate(cx,cy);g.rotate(Math.atan2(uy,ux));g.scale(.55,1);g.translate(-cx,-cy);g.fillStyle=rg;g.beginPath();g.arc(cx,cy,R0,0,7);g.fill();g.restore();}
    if(folds&&r>5&&w>.25){/* 一道淡淡的摺痕：從膝窩往大腿方向彎出去 */const px=-uy,py=ux,sd=(px*LIGHT.x+py*LIGHT.y)>0?-1:1;g.strokeStyle='rgb(10,16,42)';g.lineCap='round';g.lineWidth=Math.max(.6,r*.055);g.globalAlpha=.28*w;
      g.beginPath();g.moveTo(X.x+ux*r*.15,X.y+uy*r*.15);g.quadraticCurveTo(X.x+(ux*.4+px*sd*.1)*r,X.y+(uy*.4+py*sd*.1)*r,X.x+(ux*.5+px*sd*.45)*r,X.y+(uy*.5+py*sd*.45)*r);g.stroke();}
    /* 膝蓋（手肘）外側：布料繃緊的受光 */g.strokeStyle='rgb(255,248,236)';g.globalAlpha=.22*w;g.lineWidth=Math.max(.8,r*.22);const ba=Math.atan2(-uy,-ux);g.beginPath();g.arc(C.x,C.y,r*.78,ba-.55,ba+.55);g.stroke();}
  g.globalAlpha=1;}
/* 把一條四肢放進繪製清單。nodes:[[3D 點, 半徑 m]...]，segs[k].bulge 肌肉鼓起；cols 每段的顏色；
   bands 額外色帶 [{u0,u1,col}]；stripe 褲側條紋 {col,lat}；bend 各關節彎曲角；splitAt：四肢一半在身體前、一半在後時，從這個關節分成兩段分別排前後 */
function pushChain(P,R,nodes,segs,cols,o={}){
  const S=nodes.length-1,zs=[];for(let k=0;k<S;k++)zs.push(dep(P3(vlerp(nodes[k][0],nodes[k+1][0],.5))));
  if(o.splitAt&&!o._part){const tz=dep(P3(vadd(R.pel,vmul(R.U,.3*(R.tk||1))))),zA=Math.min(...zs.slice(0,o.splitAt)),zB=Math.min(...zs.slice(o.splitAt));
    if((zA-tz)*(zB-tz)<0&&Math.abs(zA-zB)>.06){const j=o.splitAt,cut=(a,b,sh)=>(o.bands||[]).filter(x=>x.u1>a&&x.u0<b).map(x=>({...x,u0:x.u0-sh,u1:x.u1-sh}));
      pushChain(P,R,nodes.slice(0,j+1),segs.slice(0,j),cols.slice(0,j),{...o,_part:1,bands:cut(0,j,0),bend:(o.bend||[]).slice(0,j-1)});
      pushChain(P,R,nodes.slice(j),segs.slice(j),cols.slice(j),{...o,_part:1,bands:cut(j,S,j),bend:(o.bend||[]).slice(j)});return;}}
  const geo=chainGeo(nodes,segs);
  if(!geo){for(let k=0;k<S;k++)P.push(limb(nodes[k][0],nodes[k+1][0],nodes[k][1],nodes[k+1][1],cols[k],{bulge:(segs[k]||{}).bulge,stripe:o.stripe?[o.stripe.col,o.stripe.lat]:null}));
    for(const b of o.bands||[]){const a=geo0At(nodes,b.u0),c=geo0At(nodes,b.u1);P.push(limb(a,c,nodes[0][1]*.92,nodes[0][1]*.9,b.col,{rimA:.3,dz:-.0005}));}return;}
  const zc=Math.min(...zs)+(o.dz||0);if(o.leg)R._legZ=Math.min(R._legZ??1e9,zc);
  P.push({k:'fn',z:zc,fn:g=>{g.save();geo.path(g);g.fillStyle=cols[0];g.fill();g.clip();
    chainSlices(g,geo,nodes,cols,o.bands);
    fabricFill(g);
    if(o.wr)chainWrinkles(g,geo,nodes,o.wr);
    /* 直條紋球褲：每一段沿著腿的方向畫細線，到膝蓋轉個角度接下去（跟布料一樣） */
    if(o.pin&&P3(nodes[Math.min(1,S)][0]).s>22){for(let k=0;k<S;k++){const a=P3(nodes[k][0]),b2=P3(nodes[k+1][0]);let dx=b2.x-a.x,dy=b2.y-a.y;const dl=Math.hypot(dx,dy)||1;dx/=dl;dy/=dl;const nx=-dy,ny=dx,mx=(a.x+b2.x)/2,my=(a.y+b2.y)/2,s0=(a.s+b2.s)/2,sp=Math.max(2.5,.05*s0),Wd=geo.rMax*1.4,Ln=dl;
      g.save();chSlab(g,geo,nodes,k===0?-.9:k,k===S-1?S+.9:k+1);g.clip();g.strokeStyle=o.pin;g.globalAlpha=.32;g.lineWidth=Math.max(.5,.006*s0);g.beginPath();
      for(let j=-Math.ceil(Wd/sp);j<=Math.ceil(Wd/sp);j++){const cx=mx+nx*j*sp,cy=my+ny*j*sp;g.moveTo(cx-dx*Ln,cy-dy*Ln);g.lineTo(cx+dx*Ln,cy+dy*Ln);}g.stroke();g.restore();}g.globalAlpha=1;}
    if(o.stripe){const vis=vdot(o.stripe.lat,toCam(nodes[Math.min(1,S)][0]));if(vis>-.25&&geo.rMax>3){const pts=[];for(let k=0;k<S;k++){pts.push(nodes[k]);if(k===0)pts.push([vlerp(nodes[0][0],nodes[1][0],.5),lerp(nodes[0][1],nodes[1][1],.5)*1.1]);}pts.push(nodes[S]);
      const v=pts.map(([p,r])=>P3(vadd(p,vmul(o.stripe.lat,r*1.04))));g.globalAlpha=clamp((vis+.25)*3,0,1);g.strokeStyle=o.stripe.col;g.lineWidth=Math.max(.7,.016*P3(nodes[Math.min(1,S)][0]).s);g.lineCap='round';g.lineJoin='round';if(o.stripe.col2)g.lineWidth*=1.7;g.beginPath();smoothTo(g,v,true);g.stroke();if(o.stripe.col2){g.lineWidth*=.36;g.strokeStyle=o.stripe.col2;g.stroke();}g.globalAlpha=1;}}
    chainCrease(g,geo,o.bend||[],o.folds);g.restore();}});}
function geo0At(nodes,u){const S=nodes.length-1,k=clamp(Math.floor(u),0,S-1);return vlerp(nodes[k][0],nodes[k+1][0],u-k);}

/* ---------- 腿與球鞋 ---------- */
function legPrims(R,K,P,o){const b=R.bw||1;for(const s of['R','L']){const hip=R['hip'+s],kn=R['k'+s],an=R['a'+s],ff=R['f'+s],lat=vmul(R.Rh,(s==='R'?1:-1)*(R.mirrored?-1:1)),bk=vmul(R.Fh,-1);
    /* 大腿根改從骨盆裡（皮帶下方）開始：臀部、髖部的外形由腿自己長出來，不再是軀幹底下另外一塊褲子 */
    const sk=K.custom&&K.custom.skirt?.8:1,wa=vadd(vadd(R.pel,vmul(vsub(hip,R.pel),.78)),vmul(R.U,-.006)),cm=vlerp(kn,an,.56),nodes=[[wa,.108*b*sk],[kn,.077*b*sk],[cm,.06*b]],segs=[{bulge:[vnorm(vadd(bk,vmul(lat,.6))),.36,.17]},{bulge:[vnorm(vadd(bk,vmul(lat,.2))),.62,.2]}];
    if(K.longP){nodes.push([an,.043*b]);segs.push({bulge:[bk,.12,.08]});}
    /* 整條腿一個外形：膝蓋不再是兩根膠囊的接縫；彎越多膝窩皺摺越明顯 */
    pushChain(P,R,nodes,segs,nodes.slice(1).map(()=>K.pants),{folds:true,bend:[ang3(wa,kn,cm),0],stripe:K.custom||(K.uni&&K.uni.pant==='none')?null:{col:K.trim,lat,col2:K.uni&&K.uni.pant==='triple'?K.lt.t2:null},splitAt:1,leg:true,pin:K.pin,wr:{seed:hashStr(String(o.name||'')+s),lat,ankle:!!K.longP}});
    if(!K.longP){P.push(limb(cm,an,.056*b,.043*b,K.sock,{bulge:[bk,.12,.08]}));
      /* 高襪的條紋：白－副色－白 */if(K.uni&&K.uni.sock){const t2=K.lt.t2===K.sock?'#f4f2ea':K.lt.t2;for(const [t0,t1,col] of [[.2,.26,'#f4f2ea'],[.275,.315,t2],[.33,.39,'#f4f2ea']]){const r0=lerp(.056,.043,t0)*b*1.04,r1=lerp(.056,.043,t1)*b*1.04;P.push(limb(vlerp(cm,an,t0),vlerp(cm,an,t1),r0,r1,col,{rimA:.3,dz:-.0006}));}}}
    if(K.dirt>0)for(const [pt,rr] of [[vadd(kn,vmul(R.Fh,.05)),.075],[vadd(vlerp(hip,kn,.55),vmul(lat,.06)),.09]])P.push(fnPrim(pt,g=>{const q=P3(pt);if(q.s*CAMZ<8)return;g.fillStyle=`rgba(150,95,48,${.42*K.dirt})`;g.beginPath();g.ellipse(q.x,q.y,rr*q.s,rr*.8*q.s,0,0,7);g.fill();},-.003));/* 膝蓋、大腿外側的紅土 */
    if(o.cgear){P.push(limb(vadd(kn,vadd(vmul(ff,.06),[0,.03,0])),vadd(an,vadd(vmul(ff,.08),[0,.02,0])),.078,.064,K.gear,{lt:.35,rimA:.5,dz:vdot(ff,toCam(kn))>0?-.004:.03}));P.push(sph(vadd(kn,vadd(vmul(ff,.07),[0,.04,0])),.07,shade(K.gear,.12),{rimA:.6,dz:-.005}));}/* 捕手護腿：膝蓋護片＋小腿護具 */
    if(o.guard&&s===o.guard)P.push(limb(vadd(kn,vadd(vmul(ff,.05),[0,-.04,0])),vadd(cm,vadd(vmul(ff,.055),[0,.02,0])),.062,.056,K.gear,{lt:.3,dz:vdot(ff,toCam(kn))>0?-.002:.03}));
    /* 鞋子：踩地時保持水平；離地後（勾腳、撲壘、高抬腿、翻滾）腳掌跟著小腿角度下壓或翹起 */
    const shin=vnorm(vsub(an,kn)),gyl=o.gy||0,wF=clamp((an[1]-gyl-.13)/.14,0,1)*(R.U[1]<.6?1:1);let fd=ff,fu=UP;
    if(wF>0){const pr=vsub(ff,vmul(shin,vdot(ff,shin)));if(vlen(pr)>.05){const tilt=vnorm(pr);fd=vnorm(vlerp(ff,tilt,wF));fu=vnorm(vlerp(UP,vmul(shin,-1),wF));}}
    if(R.U[1]<.6){/* 人橫躺或倒立：腳掌一律垂直於小腿 */const pr=vsub(ff,vmul(shin,vdot(ff,shin)));if(vlen(pr)>.05){fd=vnorm(pr);fu=vmul(shin,-1);}}
    const heel=vadd(an,vadd(vmul(fd,-.07),vmul(fu,-.045))),toe=vadd(an,vadd(vmul(fd,.19),vmul(fu,-.06)));
    P.push(limb(vadd(heel,vmul(fu,-.03)),vadd(toe,vmul(fu,-.022)),.026,.022,'#d5d9e0',{rimA:.3,dz:.0015}));
    P.push(limb(heel,toe,.05,.04,K.shoe,{lt:.35,rimA:.55}));
    P.push(fnPrim(vlerp(heel,toe,.55),g=>{if(P3(an).s*CAMZ<60)return;const sd=vnorm(vcross(fu,fd));g.strokeStyle='rgba(240,242,248,.75)';for(const t of[.42,.55,.68]){const c=vadd(vlerp(an,toe,t-.2),vmul(fu,.035-t*.03)),a=P3(vadd(c,vmul(sd,.022))),b=P3(vsub(c,vmul(sd,.022)));g.lineWidth=Math.max(.5,.008*a.s);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}},-.002));}
  if(K.custom&&K.custom.skirt){
    /* 裙擺底部寬度跟著雙踝距離張開：跨步、跑壘時腿不會從裙子兩側穿出來 */
    const ankM=vlerp(R.aR,R.aL,.5),topM=vadd(R.pel,vmul(R.U,-.04)),spread=vlen(vsub(R.aR,R.aL));
    P.push(limb(topM,vadd(ankM,vmul(R.U,.06)),.175*b,Math.max(.27*b,spread*.5+.1),K.pants,{rimA:.45,dz:-.004}));
  }}

/* ---------- 手臂 ---------- */
function armPrims(R,K,P,o){const b=R.bw||1;for(const s of['R','L']){const sh=R['s'+s],el=R['e'+s],wr=R['w'+s],sl=vlerp(sh,el,.55);
    const slvless=K.arms==='sleeveless',bare=slvless||(K.arms?(K.arms==='short'||(K.arms==='oneR'&&s==='L')||(K.arms==='oneL'&&s==='R')):!!o.bare),c1=bare&&(K.arms==='short'||slvless)?K.skin:K.sleeve,c2=bare?K.skin:K.sleeve;
    /* 整隻手臂一個外形（肩→袖口→手肘→手腕），袖子、袖口滾邊、手臂用換色區塊，不再是一顆肩球加三根膠囊 */
    pushChain(P,R,[[sh,.074*b],[sl,.066*b],[el,.057*b],[wr,.04*b]],[{bulge:[vnorm(vsub(sh,R.neck)),.4,.1]},{},{bulge:[vnorm(vsub(sh,el)),.25,.16]}],[slvless?K.skin:K.jersey,c1,c2],
      {bands:[...(K.uni&&K.uni.sl===3?[{u0:.79,u1:.825,col:K.trim},{u0:.86,u1:.9,col:K.lt.t2}]:K.uni&&K.uni.sl===2?[{u0:.865,u1:.905,col:K.lt.t2}]:[]),...(K.custom?[]:[{u0:.53/.55,u1:1+(.58-.55)/.45,col:K.trim}])],folds:c2!==K.skin,bend:[0,ang3(sl,el,wr)],splitAt:2});
    /* 左臂臂章：順著上臂外側貼一塊繡章 */
    if(s==='L'&&K.uni&&K.uni.patch){const ax=vnorm(vsub(sl,sh)),pc0=vlerp(sh,sl,.5);let out=vsub(pc0,R.neck);out=vnorm(vsub(out,vmul(ax,vdot(out,ax))));const c=vadd(pc0,vmul(out,.066*b));
      P.push(fnPrim(c,g=>{const q=P3(c),vis=vdot(out,toCam(c));if(vis<.15||q.s*CAMZ<34)return;const [A,B,C]=affFix(c,vnorm(vcross(out,ax)),ax,.036);g.save();g.globalAlpha=clamp((vis-.15)*4,0,1);drawAff(g,patchTex(K),A,B,C);g.restore();},-.003));}
    if(K.wb&&bare&&!(o.mitt===s))P.push(limb(vlerp(el,wr,.78),vlerp(el,wr,.88),.047,.045,K.wb,{rimA:.3,dz:-.001}));/* 護腕 */
    if(o.elbowGuard===s)P.push(limb(vlerp(sh,el,.8),vlerp(el,wr,.25),.066,.06,K.gear,{lt:.3,dz:-.002}));
    if(o.noHands)continue;
    if(K.custom&&K.custom.armband&&s==='L'){P.push(limb(vlerp(sh,el,.32),vlerp(sh,el,.58),.072*b,.068*b,K.custom.armband,{rimA:.3,dz:-.002}));}
    if(o.mitt===s){P.push(mittPrim(wr,R,K,el));continue;}
    const og=K.custom&&K.custom.oneGlove===s,bg=o.gloves&&!K.custom,gc=og?(K.custom.gloveCol||'#ffffff'):'#ffffff';
    P.push(sph(wr,.046,(bg||og)?gc:K.skin,{rimA:.5}));if(bg||og)P.push(limb(vlerp(el,wr,.86),vlerp(el,wr,.92),.047,.047,og?shade(gc,-.08):K.trim,{rimA:.2,dz:-.001}));
    if(o.ball===s)P.push(sph(vadd(wr,vmul(R.Fc,.04)),.037,'#f7f7f2',{rimA:.6,dz:-.01}));}}
function mittPrim(c,R,K,el){const col=K.glove;return fnPrim(c,g=>{const p=P3(c),r=.088*p.s;if(r<.8)return;const sq=lerp(.55,1,Math.abs(vdot(R.Fc,toCam(c))));
  /* 手套沿前臂方向（肘→腕）旋轉，手指朝前臂延伸的方向 */let rot=0;if(el){const pe=P3(el),dx=p.x-pe.x,dy=p.y-pe.y;if(Math.hypot(dx,dy)>r*.25)rot=Math.atan2(dy,dx)+Math.PI/2;}
  g.save();g.translate(p.x,p.y);g.rotate(rot);g.translate(-p.x,-p.y);const gr=g.createRadialGradient(p.x+LIGHT.x*r*.4,p.y+LIGHT.y*r*.4,r*.1,p.x,p.y,r*1.2);gr.addColorStop(0,litC(col,.25));gr.addColorStop(.55,col);gr.addColorStop(1,drkC(col,.4));
  g.fillStyle=gr;g.beginPath();g.ellipse(p.x,p.y,r*sq,r*1.15,0,0,7);g.fill();
  if(vdot(R.Fc,toCam(c))>-.2){g.fillStyle=drkC(col,.5);g.beginPath();g.ellipse(p.x+r*.12*sq,p.y+r*.2,r*.45*sq,r*.55,0,0,7);g.fill();}
  if(r>4){g.strokeStyle=drkC(col,.55);g.lineWidth=Math.max(.7,r*.06);g.beginPath();for(const dx of[-.45,-.15,.15]){g.moveTo(p.x+dx*r,p.y-r*1.02);g.lineTo(p.x+dx*r*1.1,p.y-r*.4);}g.stroke();}
  g.restore();rimArc(g,p.x,p.y,r*.95,.7);},-.012);}

/* ---------- 由少量控制點補齊骨架 ---------- */
function finishRig(R,o={}){R.U=R.U||UP;R.Rh=vnorm(vcross(UP,R.Fh));R.Rc=vnorm(vcross(UP,R.Fc));
  R.hipR=vadd(vadd(R.pel,vmul(R.Rh,.1)),vmul(R.U,-.05));R.hipL=vadd(vadd(R.pel,vmul(R.Rh,-.1)),vmul(R.U,-.05));
  for(const s of['R','L']){const lat=vmul(R.Rh,(s==='R'?1:-1)*(R.mirrored?-1:1)),lk=R.lk||1;R['k'+s]=ik3(R['hip'+s],R['a'+s],.46*lk,.45*lk,vnorm(vadd(R['f'+s]||R.Fh,vmul(lat,o.kneeOut??.35))));}
  R.neck=vadd(R.pel,vmul(R.U,.5*(R.tk||1)));R.H=R.H||vadd(R.neck,vadd(vmul(R.U,.17),vmul(R.Fc,.02)));
  R.sR=vadd(vadd(R.neck,vmul(R.U,-.045)),vmul(R.Rc,.188*(R.bw||1)));R.sL=vadd(vadd(R.neck,vmul(R.U,-.045)),vmul(R.Rc,-.188*(R.bw||1)));
  for(const s of['R','L'])R['e'+s]=R['e'+s]||ik3(R['s'+s],R['w'+s],.29*(R.lk||1),.27*(R.lk||1),R['pole'+s]||vnorm(vadd(vmul(R.U,-1),vmul(R.Rc,s==='R'?.5:-.5))));
  return R;}
function mirrorRig(R,cx){const m=v=>[2*cx-v[0],v[1],v[2]],md=v=>[-v[0],v[1],v[2]];for(const k in R){const v=R[k];if(!Array.isArray(v)||v.length!==3)continue;R[k]=['U','Fh','Fc','face','fR','fL','bd'].includes(k)?md(v):k==='Rh'||k==='Rc'?vmul(md(v),-1):m(v);}/* 記住已鏡像：左右腿的外側方向要跟著反過來（褲側條紋、肌肉才不會跑到內側） */R.mirrored=!R.mirrored;return R;}

/* 投手丘地面高度：投手板 0.25 m，往本壘每公尺降 0.08 m */
function moundY(z){return Math.max(0,.25-.08*Math.max(0,18.3-z));}
function shadowsFor(g,R,gy){/* 主光在左上：陰影往右下（+x、靠鏡頭）偏一點；人橫躺（撲接、滑壘）時沿身體拉長 */
  const OX=.12,OZ=-.08;if(R.U[1]<.6&&R.H){const a=P3([R.H[0]+OX,gy,R.H[2]+OZ]),fm=vlerp(R.aR,R.aL,.5),b=P3([fm[0]+OX,gy,fm[2]+OZ]),c0=P3([R.pel[0],gy,R.pel[2]]);if(c0.s>1){const cx=(a.x+b.x)/2,cy=(a.y+b.y)/2,len=Math.hypot(b.x-a.x,b.y-a.y)/2+.22*c0.s,an=Math.atan2(b.y-a.y,b.x-a.x);g.save();g.translate(cx,cy);g.rotate(an);g.fillStyle='rgba(6,10,24,.3)';g.beginPath();g.ellipse(0,0,len,Math.max(1,.2*c0.s*Math.abs(Math.cos(an))+.08*c0.s),0,0,7);g.fill();g.restore();}}
  else{const c=P3([R.pel[0]+OX,gy,R.pel[2]+OZ]);g.fillStyle='rgba(6,10,24,.26)';g.beginPath();g.ellipse(c.x,c.y,.6*c.s,.16*c.s,0,0,7);g.fill();}
  /* 腳底接觸陰影：貼地時又小又深又銳利，腳抬高就擴散變淡 */
  /* 投手丘有斜坡：每隻腳用自己腳下的地面高度，跨步的前腳陰影才會貼在鞋底 */
  for(const s of['R','L']){const a=R['a'+s],f=R['f'+s],fy=gy>.15?moundY(a[2])+gy-.25:gy,h=Math.max(0,a[1]-fy-.09),p=P3(vadd([a[0],fy,a[2]],vmul(f,.06)));if(p.s<2)continue;
    const sp=1+h*3,al=h<.05?.62:.55/(1+h*7),rx=.16*p.s*sp,ry=.048*p.s*sp,gr=g.createRadialGradient(p.x,p.y,0,p.x,p.y,rx);gr.addColorStop(0,`rgba(4,6,16,${al})`);gr.addColorStop(h<.05?.75:.35,`rgba(4,6,16,${al*.85})`);gr.addColorStop(1,'rgba(4,6,16,0)');
    g.save();g.translate(p.x,p.y);g.scale(1,ry/rx);g.translate(-p.x,-p.y);g.fillStyle=gr;g.beginPath();g.arc(p.x,p.y,rx,0,7);g.fill();g.restore();}}

function drawFig3D(g,R,K,o={}){const lw=LOWFX;LOWFX=LOWFX_USER||P3(R.pel).s*CAMZ<35;try{if(!LOWFX&&!PJ)drawFigSil(g,R,K,o);else drawFig3Di(g,R,K,o);}finally{LOWFX=lw;}}
/* 整個人先畫到離屏畫布，再只沿「最外層輪廓」加受光邊與背光暗邊：關節處不會再出現一圈圈接縫，看起來是一整個人而不是一節節拼起來的人偶 */
let FAB_A={x:0,y:0};function fabricFill(g){if(LOWFX)return;const p=g.createPattern(fabricTile(),'repeat');try{p.setTransform(new DOMMatrix([.5,0,0,.5,FAB_A.x,FAB_A.y]));}catch(e){}g.fillStyle=p;g.fillRect(-1e4,-1e4,2e4,2e4);}
let FABRIC=null;function fabricTile(){if(FABRIC)return FABRIC;const c=document.createElement('canvas');c.width=c.height=96;const g=c.getContext('2d'),r=srand(1234);
  /* 斜紋（棉質針織的方向感）＋細小的明暗斑點，透明度都很低：只是打破完美平滑的漸層 */
  g.strokeStyle='rgba(0,0,0,.03)';g.lineWidth=1;for(let i=-96;i<192;i+=3){g.beginPath();g.moveTo(i,0);g.lineTo(i+96,96);g.stroke();}
  for(let i=0;i<700;i++){g.fillStyle=r()<.85?`rgba(0,0,0,${.02+r()*.03})`:`rgba(255,255,255,${.015+r()*.02})`;g.fillRect(r()*96,r()*96,1+r()*1.4,1+r());}
  return FABRIC=c;}
const SILC=document.createElement('canvas'),SILR=document.createElement('canvas'),SILT=document.createElement('canvas');let SIL=false;
function silFit(c,w,h){if(c.width<w||c.height<h){c.width=Math.max(c.width,Math.ceil(w/64)*64);c.height=Math.max(c.height,Math.ceil(h/64)*64);}}
function drawFigSil(g,R,K,o){
  const T=g.getTransform(),cw=g.canvas.width,ch=g.canvas.height,ks=Math.hypot(T.a,T.b);
  let x0=1e9,y0=1e9,x1=-1e9,y1=-1e9;const add=v=>{if(!v)return;const p=P3(v);if(!isFinite(p.x+p.y))return;const X=T.a*p.x+T.c*p.y+T.e,Y=T.b*p.x+T.d*p.y+T.f;if(X<x0)x0=X;if(X>x1)x1=X;if(Y<y0)y0=Y;if(Y>y1)y1=Y;};
  ['pel','neck','H','sR','sL','eR','eL','wR','wL','kR','kL','aR','aL','knob','tip'].forEach(k=>add(R[k]));add(vadd(R.H,vmul(R.U,K.custom&&K.custom.headwear==='tophat'?.48:.3)));
  if(K.custom&&K.custom.wheelchair){const C0=R.chairP||R.pel,gy=o.gy||0,Fw=R.chairF||R.Fh,Rt=vnorm(vcross(UP,Fw));for(const f of[-.75,.55])for(const r of[-.36,.36])for(const y of[0,1.05])add(vadd(vadd([C0[0],gy+y,C0[2]],vmul(Fw,f)),vmul(Rt,r)));}
  if(G&&G.bbp&&G.bbp.p0)add(G.bbp.p0);
  const pad=Math.max(12,.5*P3(R.pel).s*ks),bx=Math.max(0,Math.floor(x0-pad)),by=Math.max(0,Math.floor(y0-pad)),ex=Math.min(cw,Math.ceil(x1+pad)),ey=Math.min(ch,Math.ceil(y1+pad)),bw=ex-bx,bh=ey-by;
  if(!(bw>0&&bh>0)||bw*bh>6e6){drawFig3Di(g,R,K,o);return;}
  silFit(SILC,bw,bh);silFit(SILR,bw,bh);
  const c=SILC.getContext('2d');c.setTransform(1,0,0,1,0,0);c.globalAlpha=1;c.globalCompositeOperation='source-over';c.clearRect(0,0,bw,bh);c.setTransform(T.a,T.b,T.c,T.d,T.e-bx,T.f-by);
  SIL=true;try{drawFig3Di(g,R,K,o,c);}finally{SIL=false;}
  /* 邊光遮罩在（大人物用半）解析度的小畫布上算好，再整張疊上去：全解析度的操作只剩清空、畫人、疊邊光三次 */
  const sz=P3(R.pel).s*ks,rw=clamp(sz*.012,1,4*DPR),q=bw*bh>1.5e5?.5:1,qw=Math.ceil(bw*q),qh=Math.ceil(bh*q);silFit(SILT,qw,qh);
  const mk=(cv2,dx,dy,col)=>{const r=cv2.getContext('2d');r.setTransform(1,0,0,1,0,0);r.globalCompositeOperation='source-over';r.clearRect(0,0,qw,qh);r.drawImage(SILC,0,0,bw,bh,0,0,qw,qh);
    r.globalCompositeOperation='source-in';r.fillStyle=col;r.fillRect(0,0,qw,qh);r.globalCompositeOperation='destination-out';r.drawImage(SILC,0,0,bw,bh,dx*q,dy*q,qw,qh);r.globalCompositeOperation='source-over';return r;};
  /* 背光側一圈很淡的暗邊（有體積、跟背景分開）＋受光側冷白邊光（夜場燈） */
  const r=mk(SILR,LIGHT.x*rw*1.3,LIGHT.y*rw*1.3,'rgba(10,12,24,.26)');mk(SILT,-LIGHT.x*rw,-LIGHT.y*rw,RIMC+'.38)');r.drawImage(SILT,0,0,qw,qh,0,0,qw,qh);
  g.save();g.setTransform(1,0,0,1,0,0);g.drawImage(SILC,0,0,bw,bh,bx,by,bw,bh);g.drawImage(SILR,0,0,qw,qh,bx,by,bw,bh);g.restore();}
function drawFig3Di(g,R,K,o,pg){pg=pg||g;const P=[];{const fp=P3(R.pel);FAB_A={x:fp.x,y:fp.y};}{const x=R.pel[0],z=R.pel[2],d=Math.hypot(x,z),clay=d<9||Math.hypot(x,z-18.4)<3.2||(d>24&&d<42&&Math.abs(Math.atan2(x,z))<.8);BOUNCE=clay?'255,160,95':'110,215,140';}if(o.aura&&!PJ){const c=P3([R.pel[0],o.gy||0,R.pel[2]]),r=.9*c.s,ag=g.createRadialGradient(c.x,c.y,1,c.x,c.y,r);ag.addColorStop(0,o.aura+'.45)');ag.addColorStop(1,o.aura+'0)');g.fillStyle=ag;g.beginPath();g.ellipse(c.x,c.y,r,r*.3,0,0,7);g.fill();}if(!PJ)shadowsFor(g,R,o.gy||0);R._legZ=undefined;legPrims(R,K,P,o);P.push(torsoPrim(R,K,o));P.push(beltPrim(R,K));
  if(K.custom&&K.custom.wheelchair){
    /* 霍金輪椅：真 3D 的輪框（隨鏡頭透視變扁）、坐墊、椅背、扶手、腳踏板；輪子跟移動距離連動，原地不空轉 */
    const CO=K.custom,Fw=vnorm([(R.chairF||R.Fh)[0],0,(R.chairF||R.Fh)[2]]),Rt=vnorm(vcross(UP,Fw)),gy=o.gy||0,C0=R.chairP?[R.chairP[0],gy,R.chairP[2]]:[R.pel[0],gy,R.pel[2]];
    const at=(f,y,r)=>vadd(vadd(vadd(C0,vmul(Fw,f)),vmul(Rt,r)),[0,y,0]),roll=-(C0[0]*Fw[0]+C0[2]*Fw[2])/.32;
    const quad=(g,pts,col)=>{const q=pts.map(P3);if(q.some(p=>p.ok===false))return;g.fillStyle=col;g.beginPath();q.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.fill();};
    const line=(g,a,b,col,w)=>{const p=P3(a),q=P3(b);if(p.ok===false||q.ok===false)return;g.strokeStyle=col;g.lineWidth=Math.max(1,w*p.s);g.lineCap='round';g.beginPath();g.moveTo(p.x,p.y);g.lineTo(q.x,q.y);g.stroke();};
    const wheel=(g,c,r,spk)=>{const pts=[];for(let i=0;i<=24;i++){const a=i/24*Math.PI*2;pts.push(P3(vadd(c,vadd(vmul(Fw,Math.cos(a)*r),[0,Math.sin(a)*r,0]))));}if(pts.some(p=>p.ok===false))return;const pc=P3(c);
      g.strokeStyle='#1c2029';g.lineWidth=Math.max(1.2,r*.16*pc.s);g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.stroke();
      if(spk&&pc.s*r>6){g.strokeStyle='#aeb8c8';g.lineWidth=Math.max(.6,.012*pc.s);g.beginPath();for(let sp=0;sp<6;sp++){const a=sp*Math.PI/3+roll,d=vadd(vmul(Fw,Math.cos(a)*r*.9),[0,Math.sin(a)*r*.9,0]),p=P3(vadd(c,d)),q=P3(vsub(c,d));g.moveTo(p.x,p.y);g.lineTo(q.x,q.y);}g.stroke();
        g.strokeStyle='rgba(190,200,215,.8)';g.lineWidth=Math.max(.6,.01*pc.s);g.beginPath();for(let i=0;i<=24;i++){const a=i/24*Math.PI*2,p=P3(vadd(c,vadd(vmul(Fw,Math.cos(a)*r*.8),[0,Math.sin(a)*r*.8,0])));i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y);}g.stroke();}};
    /* 椅背＋坐墊（在人後面） */
    P.push(fnPrim(at(-.2,.6,0),g=>{if(P3(C0).s<4)return;
      quad(g,[at(-.22,.5,-.22),at(.22,.5,-.22),at(.22,.5,.22),at(-.22,.5,.22)],'#2f3540');
      quad(g,[at(-.24,.48,-.21),at(-.24,.48,.21),at(-.27,.98,.2),at(-.27,.98,-.2)],'#232833');
      line(g,at(-.27,.98,-.2),at(-.36,1.0,-.2),'#9aa3b2',.018);line(g,at(-.27,.98,.2),at(-.36,1.0,.2),'#9aa3b2',.018);},.03));
    /* 兩側大輪＋扶手、前方小輪（各自依深度排序，靠鏡頭那側會擋在大腿前面） */
    for(const sd of[-1,1]){const wc=at(-.06,.33,sd*.29);P.push(fnPrim(wc,g=>{if(P3(C0).s<4)return;wheel(g,wc,.32,true);line(g,at(-.22,.72,sd*.25),at(.14,.72,sd*.25),'#2a2f39',.03);line(g,at(.14,.72,sd*.25),at(.14,.5,sd*.24),'#9aa3b2',.014);wheel(g,at(.3,.07,sd*.2),.07,false);},0));}
    /* 腳踏板 */
    P.push(fnPrim(at(.42,.08,0),g=>{if(P3(C0).s<4)return;quad(g,[at(.36,.08,-.16),at(.5,.08,-.16),at(.5,.08,.16),at(.36,.08,.16)],'#3a414e');line(g,at(.2,.48,-.16),at(.4,.09,-.16),'#9aa3b2',.014);line(g,at(.2,.48,.16),at(.4,.09,.16),'#9aa3b2',.014);},.01));
    /* 藍色噴射火焰：只在真的移動時噴（跑壘、盜壘），停在壘包上就熄火 */
    if(G&&CO._mvT!=null&&G.clock-CO._mvT<.12&&CO._mv>1.2)P.push(fnPrim(at(-.4,.35,0),g=>{const fl=.45+.12*Math.sin(G.clock*40);for(const sd of[-.12,.12]){const a=P3(at(-.3,.36,sd)),b=P3(at(-.3-fl,.36,sd));if(a.ok===false||b.ok===false)continue;const w=.06*a.s,dx=b.x-a.x,dy=b.y-a.y,L=Math.hypot(dx,dy)||1,nx=-dy/L*w,ny=dx/L*w;
      const gr=g.createLinearGradient(a.x,a.y,b.x,b.y);gr.addColorStop(0,'rgba(255,255,255,.95)');gr.addColorStop(.35,'rgba(52,224,230,.85)');gr.addColorStop(1,'rgba(40,120,255,0)');g.fillStyle=gr;g.beginPath();g.moveTo(a.x+nx,a.y+ny);g.lineTo(b.x,b.y);g.lineTo(a.x-nx,a.y-ny);g.closePath();g.fill();}},.04));
  }
  {const nc=vadd(R.neck,vmul(R.U,.07));P.push(fnPrim(nc,g=>{const q=P3(nc);if(q.s*CAMZ<25)return;const gr=g.createRadialGradient(q.x,q.y,0,q.x,q.y,.09*q.s);gr.addColorStop(0,'rgba(8,10,20,.28)');gr.addColorStop(1,'rgba(8,10,20,0)');g.fillStyle=gr;g.beginPath();g.ellipse(q.x,q.y,.09*q.s,.06*q.s,0,0,7);g.fill();},-.001));}/* 下顎與頸部之間的陰影 */if(o.cgear)P.push(chestGear(R,K));armPrims(R,K,P,o);headPrims(R,K,P,o);if(o.extra)o.extra(P);drawPrims(pg,P);}


/* 捕手護胸：正面是一整片護甲，背面只看到交叉的固定帶 */
function chestGear(R,K){const c=vadd(vadd(R.pel,vmul(R.U,.3)),vmul(R.Fc,.1));return fnPrim(c,g=>{const front=vdot(R.Fc,toCam(c))>0,U=R.U,F=R.Fc,Rc=R.Rc;
  if(front){const pts=[[.17,.48,.06],[.07,.53,.11],[-.07,.53,.11],[-.17,.48,.06],[-.16,.22,.12],[-.1,.08,.13],[.1,.08,.13],[.16,.22,.12]].map(([a,b,d])=>P3(vadd(vadd(R.pel,vmul(U,b)),vadd(vmul(Rc,a),vmul(F,d)))));
    const q=P3(c);if(q.s<6)return;const gr=g.createLinearGradient(pts[3].x,pts[3].y,pts[0].x,pts[0].y);gr.addColorStop(0,drkC(K.gear,.25));gr.addColorStop(.6,K.gear);gr.addColorStop(1,litC(K.gear,.15));
    g.fillStyle=gr;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();g.fill();g.strokeStyle='rgba(0,0,0,.25)';g.lineWidth=Math.max(.5,.008*q.s);for(const b of[.2,.32,.43]){const a=P3(vadd(vadd(R.pel,vmul(U,b)),vadd(vmul(Rc,.14),vmul(F,.125)))),e=P3(vadd(vadd(R.pel,vmul(U,b)),vadd(vmul(Rc,-.14),vmul(F,.125))));g.beginPath();g.moveTo(a.x,a.y);g.lineTo(e.x,e.y);g.stroke();}}
  else{const q=P3(c);if(q.s<6)return;g.strokeStyle=drkC(K.gear,.35);g.lineWidth=Math.max(.8,.022*q.s);g.lineCap='round';const B=vmul(F,-1);for(const s of[-1,1]){const a=P3(vadd(vadd(R.pel,vmul(U,.48)),vadd(vmul(Rc,s*.15),vmul(B,.1)))),e=P3(vadd(vadd(R.pel,vmul(U,.16)),vadd(vmul(Rc,-s*.15),vmul(B,.12))));g.beginPath();g.moveTo(a.x,a.y);g.lineTo(e.x,e.y);g.stroke();}}},-.03);}
/* ================= 舊姿勢資料 → 3D 骨架（所有野手、跑者、投手、捕手、主審共用） ================= */
const DEF_FW={pel:0,nek:0,rKn:.07,lKn:.07,rFt:.02,lFt:.02,rHa:.12,lHa:.12,rEl:.03,lEl:.03};
function rigFromJ(J,o){
  const m=o.m||1,tn=clamp(o.turn==null?1:o.turn,-1,1),zs=Math.sqrt(Math.max(0,1-tn*tn)),bw=o.bw||1,hs=o.hs||1,L=o.armL||1;
  let fx=o.fx;if(fx==null){const kx=(J.rKn[0]+J.lKn[0])/2-J.pel[0];fx=Math.abs(kx)>.04?Math.sign(kx):-m;}
  let Rc=vnorm([-m*tn,0,-fx*zs]),F=vcross(Rc,UP);const ex=o.exact||[];
  /* 真 3D 朝向（跑步）：F3＝前進方向，胸口與骨盆各自微扭 */
  const rotY=(v,a)=>{const r=vcross(UP,v);return vnorm(vadd(vmul(v,Math.cos(a)),vmul(r,Math.sin(a))));};
  if(o.F3){F=rotY(o.F3,o.chestTw||0);Rc=vcross(UP,F);}
  const at=(k,side,fw)=>{const j=J[k];if(ex.includes(k))return [j[0],j[1],j[2]];return vadd(vadd([j[0],j[1],j[2]+Rc[2]*side],vmul(F,j[3]!=null?j[3]:fw)),vmul(Rc,j[4]||0));};
  const R={bw,hs,Fh:F,Fc:F,Rh:Rc,Rc,face:F};
  if(o.F3){R.Fh=rotY(o.F3,o.hipTw||0);R.Rh=vcross(UP,R.Fh);}
  else if(o.hipTurn!=null){const th=clamp(o.hipTurn,-1,1),hz=Math.sqrt(Math.max(0,1-th*th));R.Rh=vnorm([-m*th,0,-fx*hz]);R.Fh=vcross(R.Rh,UP);}
  R.pel=at('pel',0,0);const nk=at('nek',0,J.nek[3]!=null?J.nek[3]:0);R.U=vnorm(vsub(nk,R.pel));const sl=vlen(vsub(nk,R.pel));
  R.neck=vadd(R.pel,vmul(R.U,sl-.015));R.tk=(sl-.015)/.5;
  R.hipR=vadd(vadd(R.pel,vmul(R.Rh,.1*bw)),vmul(R.U,-.05));R.hipL=vadd(vadd(R.pel,vmul(R.Rh,-.1*bw)),vmul(R.U,-.05));
  for(const [s,k] of [['R','r'],['L','l']]){const sd=s==='R'?1:-1;R['k'+s]=at(k+'Kn',sd*.09,.07);R['a'+s]=vadd(at(k+'Ft',sd*.1,.02),[0,.07,0]);R['f'+s]=vnorm(vadd(R.Fh,vmul(R.Rh,sd*.25)));/* 腳掌跟著骨盆，不跟胸口 */}
  /* 投手：跨步腳 0.75 起轉向本壘踩穩；軸心腳在拖離投手板前保持側踏投手板 */
  if(o.pitchFeet){const P=o.pitchFeet,t=P.tt,fr=P.front,pv=fr==='L'?'R':'L',kf=sstep((t-.75)/.2);if(kf>0)R['f'+fr]=vnorm(vlerp(R['f'+fr],[0,0,-1],kf));
    const tn0=.1,Rc0=vnorm([-m*tn0,0,-fx*Math.sqrt(1-tn0*tn0)]),F0=vcross(Rc0,UP),kp=sstep(t/.3)*(1-sstep((t-1.12)/.2));if(kp>0)R['f'+pv]=vnorm(vlerp(R['f'+pv],F0,kp));}
  /* 膝蓋保持在大腿與小腿長度內，避免抽長 */
  /* 固定骨長（隨身高縮放）：大腿 0.44、小腿 0.42；腳踝超出可及範圍就沿腿的方向收回，不會抽長 */
  {const uL=.44*L,lL=.42*L;for(const s of['R','L']){const h=R['hip'+s],k=R['k'+s];let a=R['a'+s];const d=vsub(a,h),D=vlen(d),mx=uL+lL-.004;if(D>mx){a=vadd(h,vmul(d,mx/D));R['a'+s]=a;}
    let pole=vsub(k,vlerp(h,a,.5));
    /* 投手跨步腳：0.75 前膝蓋朝胸口前方 F（微向上），之後平滑轉向本壘，左右投都不會往身後反折 */
    if(o.pitchFeet&&s===o.pitchFeet.front){const kf=sstep((o.pitchFeet.tt-.75)/.2),pf=vnorm(vadd(F,[0,.3,0]));pole=vnorm(vlerp(pf,[0,.15,-1],kf));}
    R['k'+s]=ik3(h,a,uL,lL,vlen(pole)>.01?pole:F);}}
  R.sR=vadd(vadd(R.neck,vmul(R.U,-.045)),vmul(Rc,.185*bw));R.sL=vadd(vadd(R.neck,vmul(R.U,-.045)),vmul(Rc,-.185*bw));
  const lk=o.lookX||0;R.H=vadd(vadd(R.neck,vmul(R.U,.17*hs)),vadd([lk,0,0],vmul(F,.02)));if(lk)R.face=vnorm(vadd(F,[lk*4,0,0]));
  /* 頭部鎖定：不論身體怎麼轉，視線都咬住目標（投手看捕手手套） */
  if(o.F3)R.face=vnorm(o.F3);
  if(o.lookAt&&!lk){const d=vsub(o.lookAt,R.H),fh=vnorm([d[0],0,d[2]]);R.face=vdot(fh,F)>-.3?fh:vnorm(vlerp(F,fh,.6));}
  for(const [s,k] of [['R','r'],['L','l']]){const sd=s==='R'?1:-1;R['w'+s]=at(k+'Ha',sd*.12,.12);
    /* 投手引臂（高舉成 L 形）：上臂往身後抬到肩高、手肘彎約 90 度、前臂立起來；不再是整隻手臂打直的一根棍子 */
    let cockE=null;if(o.cock&&o.cock.side===s&&o.cock.k>0){const C=o.cock,S=R['s'+s],W0=R['w'+s],d=vsub(W0,S),hl=Math.hypot(d[0],d[2]),back=vmul(F,-1);let hz=hl>1e-4?vnorm([d[0],0,d[2]]):back;if(hl<.15)hz=vnorm(vlerp(back,hz,hl/.15));/* 手在肩膀正上／正下方時方向不穩：往「身後」靠 */if(o.poleMem){const ph=o.poleMem['hz'+s];if(ph)hz=vnorm(vlerp(ph,hz,.3));o.poleMem['hz'+s]=hz;}
      /* 引臂途中手臂持續上抬、前臂持續往後倒（外旋），手不會靜止 */const pg=C.pg==null?1:C.pg,el=C.el-.55*(1-pg),ua=vnorm(vadd(vmul(hz,Math.cos(el)),[0,Math.sin(el),0])),E=vadd(S,vmul(ua,.3*L)),fa=vnorm(vadd(vadd(vmul(UP,C.up*(.45+.55*pg)),vmul(hz,C.out+.5*(1-pg))),vmul(F,-.55*pg))),Wc0=vadd(E,vmul(fa,.27*L)),ls=Math.sign(S[0]-R.neck[0])||(s==='R'?-1:1),dr=C.drift??0,Wc=vadd(Wc0,[ls*dr*pg,(C.dy??dr*.4)*pg,0]);/* 引臂時手臂往外側打開、往上抬：捕手視角看得到在動 */
      R['w'+s]=vlerp(W0,Wc,C.k);cockE=vadd(E,[ls*dr*.5*pg,(C.dy??dr*.4)*.5*pg,0]);}
    /* 放球點：放球前後手臂幾乎伸直，依投法往斜上方甩到最高、最前面的位置 */
    if(o.rel&&o.rel.side===s&&o.rel.k>0){const S=R['s'+s],ls=Math.sign(S[0]-R.neck[0])||1,dd=o.rel.dir,dir=vnorm([ls*dd[0],dd[1],-dd[2]]);/* 用球場座標：往外、往上、往本壘 */R['w'+s]=vlerp(R['w'+s],vadd(S,vmul(dir,.565*L)),o.rel.k);}
    const up=(o.ikUp||[]).includes(k);
    const poleIK=()=>up?vnorm(vadd(UP,vmul(Rc,sd*.5))):vnorm(vadd(vadd(vmul(UP,-1),vmul(Rc,sd*.55)),vmul(F,-.15)));
    if(o.ikMix!=null&&o.ikMix<1&&J[k+'El']&&!(J[k+'El'][0]===0&&J[k+'El'][1]===0)){/* 自動彎肘 ↔ 動作指定彎肘：切換時讓手肘方向平順轉過去 */const e=at(k+'El',sd*.16,.03);let pj=vsub(e,vlerp(R['s'+s],R['w'+s],.5));if(cockE)pj=vlerp(pj,vsub(cockE,vlerp(R['s'+s],R['w'+s],.5)),Math.min(1,o.cock.k*1.4));const pole=vnorm(vlerp(poleIK(),vlen(pj)>1e-4?vnorm(pj):poleIK(),o.ikMix));R['e'+s]=ik3(R['s'+s],R['w'+s],.3*L,.28*L,pole);}
    else if(o.ik||!J[k+'El']||(J[k+'El'][0]===0&&J[k+'El'][1]===0)){const pole=poleIK();R['e'+s]=ik3(R['s'+s],R['w'+s],.3*L,.28*L,pole);}
    else{const e=at(k+'El',sd*.16,.03);let pole=vsub(e,vlerp(R['s'+s],R['w'+s],.5));if(cockE){const pc=vsub(cockE,vlerp(R['s'+s],R['w'+s],.5));pole=vlerp(pole,pc,Math.min(1,o.cock.k*1.4));}if(o.poleMem){/* 手肘彎的方向逐格平滑，手臂經過伸直時不會翻面 */const pv=o.poleMem[s];if(pv&&vlen(pole)>1e-4){const pn=vnorm(pole);pole=vdot(pn,pv)<-.1?pv:vnorm(vlerp(pv,pn,.35));}o.poleMem[s]=vlen(pole)>1e-4?vnorm(pole):pv;}R['e'+s]=ik3(R['s'+s],R['w'+s],.3*L,.28*L,pole);}}
  return R;}

/* 把在原點、以「+x＝前進／傳球方向」建好的骨架轉到真實 3D 方向 T，再平移到 (x,z) */
const RIG_DIRS=new Set(['U','Fh','Fc','Rh','Rc','face','fR','fL','poleR','poleL','bd']);
function rotRig(R,{T,x,z}){const m=v=>[v[0]*T[0]-v[2]*T[2],v[1],v[0]*T[2]+v[2]*T[0]];for(const k in R){const v=R[k];if(!Array.isArray(v)||v.length!==3||typeof v[0]!=='number')continue;const r=m(v);R[k]=RIG_DIRS.has(k)?r:[r[0]+x,r[1],r[2]+z];}}
function drawPersonTiny(g,J,pt,K,s){const p={};for(const k in J)p[k]=pt(J[k]);const w=v=>v*s,a=p.nek,b=p.pel;g.lineCap='round';g.strokeStyle=K.jersey;g.lineWidth=Math.max(1,w(.3));g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();
  g.strokeStyle=K.pants;g.lineWidth=Math.max(1,w(.24));g.beginPath();g.moveTo(b.x,b.y);g.lineTo((p.lFt.x+p.rFt.x)/2,(p.lFt.y+p.rFt.y)/2);g.stroke();g.fillStyle=K.helmet?K.hat:K.skin;g.beginPath();g.arc(a.x,a.y-w(.2),Math.max(1.5,w(.13)),0,7);g.fill();}

/* 二次動態：每個關節用「有一點阻尼的彈簧」去追動畫給的位置（相對骨盆），
   所以甩手時手會慢半拍、停下來時會晃一下再站穩；腳不套用，不會滑步。另外加上呼吸與重心的微小晃動，人不會完全定格 */
function fixLen(J0,J,a,b){const L=Math.hypot(J0[b][0]-J0[a][0],J0[b][1]-J0[a][1],J0[b][2]-J0[a][2]),d=[J[b][0]-J[a][0],J[b][1]-J[a][1],J[b][2]-J[a][2]],l=Math.hypot(d[0],d[1],d[2])||1e-6;J[b]=[J[a][0]+d[0]/l*L,J[a][1]+d[1]/l*L,J[a][2]+d[2]/l*L];}
function legIK(J0,J,sd){const kn=sd+'Kn',ft=sd+'Ft',P0=J0.pel,P=J.pel;if(!J0[kn]||!J0[ft])return;
  const A=Math.hypot(J0[kn][0]-P0[0],J0[kn][1]-P0[1],J0[kn][2]-P0[2]),B=Math.hypot(J0[ft][0]-J0[kn][0],J0[ft][1]-J0[kn][1],J0[ft][2]-J0[kn][2]);
  let d=[J[ft][0]-P[0],J[ft][1]-P[1],J[ft][2]-P[2]],l=Math.hypot(d[0],d[1],d[2]);const lm=(A+B)*.999;if(l>lm){const f=lm/l;J[ft]=[P[0]+d[0]*f,P[1]+d[1]*f,P[2]+d[2]*f];d=d.map(v=>v*f);l=lm;}
  const u=d.map(v=>v/(l||1e-6)),x=(A*A-B*B+l*l)/(2*(l||1e-6)),h=Math.sqrt(Math.max(0,A*A-x*x));
  /* 膝蓋往哪邊彎：沿用原本姿勢的膝蓋方向 */let w=[J[kn][0]-P[0],J[kn][1]-P[1],J[kn][2]-P[2]];const dt=w[0]*u[0]+w[1]*u[1]+w[2]*u[2];w=[w[0]-u[0]*dt,w[1]-u[1]*dt,w[2]-u[2]*dt];const wl=Math.hypot(w[0],w[1],w[2]);
  if(wl<1e-5)w=[0,0,1];else w=w.map(v=>v/wl);J[kn]=[P[0]+u[0]*x+w[0]*h,P[1]+u[1]*x+w[1]*h,P[2]+u[2]*x+w[2]*h];}
const SPRW={nek:[360,.55,.05],rEl:[300,.48,.07],lEl:[300,.48,.07],rHa:[230,.42,.11],lHa:[230,.42,.11]},SPRS=new WeakMap();
function springJ(J,o){const key=o.key;if(!key||!G||!J.pel)return J;const dt=Math.min(G._rdt||0,.1),P=J.pel;let S=SPRS.get(key);
  if(!S||G.clock-S.t>.3||G.clock<S.t||Math.hypot(P[0]-S.px,P[2]-S.pz)>3||S.cam!==G.cam){S={x:{},v:{},t:G.clock,px:P[0],pz:P[2],cam:G.cam};SPRS.set(key,S);}
  S.t=G.clock;S.px=P[0];S.pz=P[2];const out={};for(const k in J)out[k]=J[k].slice();
  if(!o.run){const ph=(hashStr(String(o.name||''))%628)/100,c=G.clock,br=Math.sin(c*1.7+ph)*.007,sw=Math.sin(c*.55+ph)*.009;
    for(const k in out){if(/Ft$/.test(k))continue;out[k][0]+=sw*(k==='pel'||/Kn$/.test(k)?.5:1);if(k!=='pel'&&!/Kn$/.test(k))out[k][1]+=br*(/Ha$/.test(k)?.6:1);}}
  const n=Math.max(1,Math.ceil(dt/(1/120))),h=dt/n;
  for(const k in SPRW){if(!out[k]||(o.run&&/Kn$/.test(k)))continue;const [K,z,mx]=SPRW[k],tg=[out[k][0]-P[0],out[k][1]-P[1],out[k][2]-P[2]],D=2*Math.sqrt(K)*z;
    let x=S.x[k],v=S.v[k];if(!x){x=tg.slice();v=[0,0,0];}
    for(let it=0;it<n;it++)for(let i=0;i<3;i++){v[i]+=(K*(tg[i]-x[i])-D*v[i])*h;x[i]+=v[i]*h;}
    const dx=x[0]-tg[0],dy=x[1]-tg[1],dz=x[2]-tg[2],dl=Math.hypot(dx,dy,dz);if(dl>mx){const f=mx/dl;x=[tg[0]+dx*f,tg[1]+dy*f,tg[2]+dz*f];}
    S.x[k]=x;S.v[k]=v;out[k][0]=P[0]+x[0];out[k][1]=P[1]+x[1];out[k][2]=P[2]+x[2];}
  for(const sd of['r','l']){if(out[sd+'El']&&out.nek){fixLen(J,out,'nek',sd+'El');if(out[sd+'Ha'])fixLen(J,out,sd+'El',sd+'Ha');}}
  return out;}
function drawPerson(g,J,pt,K,s,o={}){J=springJ(J,o);
  if(o.ortho){const {cx,by,sc}=o.ortho;PJ=v=>({x:cx+v[0]*sc,y:by-v[1]*sc,s:sc,d:v[2]+10});}
  try{
    if(s*CAMZ<7&&!o.ortho&&!o.rot3){drawPersonTiny(g,J,pt,K,s);return;}
    const R=rigFromJ(J,o);if(o.rot3)rotRig(R,o.rot3);o._R=R;
    drawFig3D(g,R,K,{gy:o.gy||0,aura:o.aura,lookAt:o.lookAt,num:o.num,name:backName(o.name),helmet:!!K.helmet,flapR:o.flapR!=null?o.flapR:o.m===-1,guard:K.custom?null:(o.guard||(o.gear?'L':null)),elbowGuard:K.custom?null:(o.elbowGuard||(o.gear?'L':null)),
      mitt:o.glove?(o.gloveR?'R':'L'):null,ball:o.ball?(o.gloveR?'L':'R'):null,gloves:!!o.gloves,bare:!o.longSleeve,cflap:!!o.cflap,cgear:!!o.cgear&&!K.custom,noHands:!!o.noHands});
  }finally{PJ=null;}
}
function drawGlove(g,x,y,r,col){const gr=g.createRadialGradient(x+LIGHT.x*r*.4,y+LIGHT.y*r*.4,r*.1,x,y,r*1.2);gr.addColorStop(0,litC(col,.25));gr.addColorStop(.55,col);gr.addColorStop(1,drkC(col,.4));
  g.fillStyle=gr;g.beginPath();g.ellipse(x,y,r,r*1.18,0,0,7);g.fill();g.fillStyle=drkC(col,.5);g.beginPath();g.ellipse(x+r*.2,y+r*.24,r*.47,r*.6,0,0,7);g.fill();
  if(r>4){g.strokeStyle=drkC(col,.55);g.lineWidth=Math.max(.8,r*.07);g.beginPath();for(const dx of[-.45,-.15,.15]){g.moveTo(x+dx*r,y-r*1.05);g.lineTo(x+dx*r*1.1,y-r*.35);}g.stroke();}rimArc(g,x,y,r*.95,.75);}

/* ================= 打者：3D 站姿與四段式旋轉揮棒 ================= */
const D2R=Math.PI/180,sstep=t=>{t=clamp(t,0,1);return t*t*(3-2*t);},bez=(a,q,b,t)=>vadd(vadd(vmul(a,(1-t)*(1-t)),vmul(q,2*t*(1-t))),vmul(b,t*t));
const dirA=(th,ph)=>[Math.cos(ph*D2R)*Math.cos(th*D2R),Math.sin(ph*D2R),Math.cos(ph*D2R)*Math.sin(th*D2R)];
function yawV(d){return [Math.cos(d*D2R),0,Math.sin(d*D2R)];}
function batterRigFull(side,bt){
  const sw=G.swing,mir=side==='R'?1:-1,pc=sw?sw.pci:G.pci,px=pc.x*mir,py=pc.y,swt=SWT[G.diff],c=G.clock,b=curBatter(),bb=build(b);
  const BS=batStyle(b),SS=BAT_ST[BS.stance]||{},LD=BAT_LD[BS.load]||BAT_LD.def,aL0=[SS.fx??-.97,.09,SS.fz??.44],sX=SS.sx??aL0[0],seated=chairOf(b),kobe=b.n==='柯比·布萊恩';
  let chY=SS.chY??53,hpY=SS.hpY??13,pel=[-1.12,SS.py??.76,-.05],lean=SS.lean??.19,aR=[-1.06,.09,SS.rz??-.4],aL=aL0.slice(),fRy=7,fLy=27,headDn=0;
  let th0=-151+(SS.dth||0),ph0=SS.ph??64,gripOff=SS.grip?SS.grip.slice():[0,0,0];
  /* 待機晃棒 */
  /* 蓄力：抬前腳、手往後拉；投球飛行中前腳跨出踩穩；沒揮棒就慢慢回到站姿 */
  let ld=0,st=0;const P=G.pitch;
  if(G.state==='windup')ld=clamp((G.wclock-.6)/.5,0,1);
  else if(G.state==='flight'||sw){ld=1;st=P&&P.T?clamp(P.clock/(P.T*.55),0,1):1;}
  else if(G.state==='result'&&!G.hit){ld=1-clamp((G.resAge||0)/.45,0,1);st=1;}
  {const wg=((sw||G.hit)?0:1-ld)*(SS.wag||1);th0+=Math.sin(c*1.3)*7*wg;ph0+=Math.sin(c*2.3)*4*wg;gripOff=vadd(gripOff,[0,Math.sin(c*1.7)*.012*wg,Math.sin(c*2.3)*.012*wg]);}
  if(SS.flat)ph0=lerp(ph0,62,ease(clamp(ld*1.4,0,1)));
  const lift=Math.sin(Math.PI*.5*clamp(ld*1.3,0,1))*(1-st)*(seated?0:1);
  const plantZ=aL0[2]+.12*LD.str;
  chY-=(13+LD.ch)*ld;aL=[lerp(aL0[0],sX,st*ld),.09+LD.lift*lift,lerp(aL0[2],aL0[2]-(LD.toe?.1:.06),LD.toe?Math.sin(Math.PI*.5*clamp(ld*1.3,0,1))*(1-st):lift)];aL[2]=lerp(aL[2],plantZ,st*ld);gripOff=vadd(gripOff,[-.02*ld,.03*ld,(-.07+LD.gz)*ld]);th0-=6*ld;
  /* 看球沒揮：前腳收回時抬起一點，不貼地滑回 */if(G.state==='result'&&!G.hit&&!sw&&ld>0&&ld<1)aL[1]+=.07*Math.sin(Math.PI*(1-ld));
  /* 揮棒進度 */
  let u=0,k=0,check=false;
  if(sw&&!sw.bunt){const tt=sw.clock;if(sw.check){check=true;const kc=tt<.06?tt/.06:Math.max(0,1-(tt-.06)/.15);u=.38*kc;}else{u=clamp(tt/swt,0,1);k=ease(clamp((tt-swt)/.22,0,1));}
    st=Math.max(st,clamp(u*2.5,0,1));const s25=clamp(u*2.5,0,1);aL=[lerp(aL[0],sX,s25),lerp(aL[1],.09,s25),lerp(aL[2],aL0[2]+.14*LD.str,s25)];}
  /* 低球撈擊／被低角變化球騙到：收棒時後膝跪地（柳田招牌，一般人只在很低的球偶爾出現） */
  let kn=0;if(sw&&!sw.bunt&&!check&&!seated){if(sw._kn==null)sw._kn=BS.sig==='kneel'?py<.8:py<.5&&Math.random()<.55;if(sw._kn)kn=sstep(clamp((sw.clock-swt*.8)/.2,0,1))*(G.hit&&!G.hit.foul&&G.hit.type!=='HR'?1-sstep(clamp((sw.clock-swt-.35)/.2,0,1)):1);}
  const e=Math.pow(u,1.6);
  hpY=lerp(hpY,62,sstep((u-.05)/.7));chY=lerp(chY,80,sstep((u-.2)/.8));lean=lerp(lean,.3,e);
  pel=vadd(pel,[.13*e,-.03*u,.05*st]);fRy=lerp(fRy,55,sstep((u-.3)/.7));aR=vadd(aR,[.04*e,0,0]);
  if(k>0){hpY=lerp(hpY,92,k);chY=lerp(chY,120,k);lean=lerp(lean,.12,k);fRy=lerp(fRy,85,k);aR=vadd(aR,[.04*k,.05*k,.05*k]);pel=vadd(pel,[.02*k,.03*k,.06*k]);}
  /* 重心轉移：揮出去時骨盆微微下沉；後腳跟離地、以腳尖為軸轉（壓扁蟲子） */
  {const wgt=sstep((u-.15)/.6)*(1-.5*k);pel=vadd(pel,[0,-.035*wgt,0]);const heel=Math.max(sstep((u-.45)/.45),k);aR=vadd(aR,[.03*heel,.075*heel,.03*heel]);}
  /* 收棒之後：不是定格，雙手慢慢放低、上身回正一點、重心落回後面 */
  const rel=sw&&!sw.bunt&&!check&&k>=1?sstep((sw.clock-swt-.24)/.55):0;if(rel>0){chY-=22*rel;lean+=.07*rel;hpY-=8*rel;pel=vadd(pel,[-.03*rel,.015*rel,0]);}
  const thc=10,el=-4+(py-.8)*25,ball=[px,py,.12],bdC=dirA(thc,el),HcG=vsub(ball,vmul(bdC,.66-.045));
  const th=k>0?lerp(thc,205,k):lerp(th0,thc,Math.pow(u,2.1)),ph=k>0?lerp(el,-28,k):lerp(ph0,el,sstep(u/.75));
  let bd=dirA(th,ph);
  /* 補充：觸擊、走出打擊區、被三振垂頭、全壘打甩棒 */
  const bk=G.buntK||0,sk=ease(G.stepK||0),EB=G.emoB,kk=EB&&EB.kind==='k'&&G.state==='result'&&!kobe?ease(clamp((EB.age-(EB.look?1.35:.35))/.4,0,1)):0,glr=EB&&EB.kind==='k'&&EB.look&&G.state==='result'?sstep((EB.age-.3)/.25)*(kobe?1:1-sstep((EB.age-1.3)/.25)):0,post=bt.post,fl=post&&post.flip!=null?clamp(post.flip/.15,0,1):0;
  const mix=(t,o)=>{if(t<=0)return;chY=lerp(chY,o.chY,t);hpY=lerp(hpY,o.hpY,t);lean=lerp(lean,o.lean,t);pel=vlerp(pel,o.pel,t);if(o.aR)aR=vlerp(aR,o.aR,t);if(o.aL)aL=vlerp(aL,o.aL,t);if(o.bd)bd=vnorm(vlerp(bd,o.bd,t));if(o.fRy!=null){fRy=lerp(fRy,o.fRy,t);fLy=lerp(fLy,o.fLy,t);}if(o.hd)headDn=lerp(headDn,o.hd,t);};
  mix(bk,{chY:84,hpY:48,lean:.24,pel:[-1.02,.74,-.02],bd:vnorm([1,.05,.06]),aL:[-.92,.09,.5]});
  if(kn>0){pel=vlerp(pel,[pel[0]+.04,.5,pel[2]+.06],kn);aR=vlerp(aR,[aR[0]-.04,.14,aR[2]-.28],kn);lean=lerp(lean,lean+.12,kn);}
  mix(kk,{chY:40,hpY:20,lean:.3,pel:[-1.15,.88,-.05],bd:vnorm([.35,-1,.35]),hd:1});
  mix(sk,{chY:25,hpY:12,lean:.06,pel:[-1.42,.92,-.04],aR:[-1.5,.09,-.22],aL:[-1.36,.09,.22],bd:vnorm([.3,-1,.3]),fRy:20,fLy:30});
  /* 觸身球：被打到時縮身轉開 */
  const hb=EB&&EB.kind==='hbp'&&G.state==='result'?Math.sin(clamp(EB.age/.25,0,1)*Math.PI/2):0;
  mix(hb,{chY:15,hpY:-10,lean:-.08,pel:[-1.32,.8,-.12],bd:vnorm([-.3,.2,-1]),aL:[-1.15,.09,.32],aR:[-1.2,.09,-.48]});
  /* 近身球／高角度危險球下腰閃躲（林肯、甘迺迪觸發極限下腰） */
  let dk=0;{const P=G.pitch,limboBat=b.n==='亞伯拉罕·林肯'||b.n==='約翰·甘迺迪';if(P&&!sw&&!G.hit&&['flight','result','appeal'].includes(G.state)){const ins=side==='R'?-P.fx:P.fx;if(((ins>.33&&ins<=.5&&P.fy>.35&&P.fy<1.8)||(limboBat&&P.fy>1.22))&&P.clock>P.T-.2&&(!G._duck||G._duck.P!==P)){G._duck={P,t0:G.clock,limbo:limboBat};SND.gasp();G.comment={t:limboBat?'🕺 極限下腰閃避！驚險躲過高角度危險球！':'近身球！打者向後閃身躲過',age:0};}}
    const lb=G._duck&&G._duck.limbo&&!seated;if(G._duck&&G._duck.P===G.pitch){const a=G.clock-G._duck.t0,hold=lb?1.15:.75;dk=a<.16?ease(a/.16):a<hold?1:Math.max(0,1-(a-hold)/.45);}
    /* 林肯／甘迺迪：駭客任務式極限下腰——上身幾乎後仰 45°、骨盆壓低、雙膝前頂，多停留 0.4 秒 */
    mix(dk,lb?{chY:12,hpY:-8,lean:-1.0,pel:[-1.22,.54,-.08],bd:vnorm([-.2,1,-.5]),aL:[-.86,.09,.38],aR:[-.92,.09,-.42]}:{chY:12,hpY:-8,lean:-.16,pel:[-1.42,.84,-.12],bd:vnorm([-.3,1,-.35]),aL:[-1.22,.09,.3],aR:[-1.2,.09,-.45]});}
  /* Soto Shuffle：看壞球後壓低晃身、前腳外點 */
  if(BS.sig==='soto'&&G.state==='result'&&!G.hit&&!sw){const la=(G.abPitches||[]).slice(-1)[0],a=G.resAge||0;if(la&&la.kind==='ball'&&a<.85){const en=Math.sin(Math.PI*a/.85);pel=vadd(pel,[-.03*en,-.07*en,0]);aL=vadd(aL,[-.08*en,.04*Math.max(0,Math.sin(Math.PI*2*a/.42)),0]);chY+=14*en;lean+=.06*en;}}
  if(sk>0&&sk<1&&!seated){aL[1]+=Math.sin(Math.PI*clamp(sk*2,0,1))*.09;aR[1]+=Math.sin(Math.PI*clamp(sk*2-1,0,1))*.09;}
  /* Draymond Green：揮棒收尾時後腳往捕手方向高甩（自然揮棒動作） */
  if(b.n==='Draymond Green'&&sw&&!sw.bunt&&!check&&G.pitch&&(side==='R'?-G.pitch.fx:G.pitch.fx)>.26){const kq=Math.sin(Math.PI*clamp((sw.clock-swt*.85)/.45,0,1));if(kq>0){aR=vadd(aR,[-.08*kq,.62*kq,-.52*kq]);lean+=.12*kq;}}
  /* 霍金：鎖定坐姿——骨盆落在坐墊高度、雙腳擱在腳踏板，揮棒只動上半身 */
  const chairBase=seated?[-1.1,0,-.02]:null;if(seated){const cf=yawV(13),cr=vnorm(vcross(UP,cf)),bh=bb.h||1;pel=[pel[0],.58/bh,pel[2]];lean=Math.min(Math.max(lean,-.1),.16)+.05;
    aR=vadd(vadd([chairBase[0],.09,chairBase[2]],vmul(cf,.44)),vmul(cr,.1));aL=vadd(vadd([chairBase[0],.09,chairBase[2]],vmul(cf,.44)),vmul(cr,-.1));fRy=fLy=13;}
  /* 組骨架 */
  const hh=bb.h||1;pel=[pel[0],pel[1]*hh,pel[2]];const R={pel,Fh:yawV(hpY),Fc:yawV(chY),U:vnorm([lean,1,.02]),aR,aL,fR:yawV(fRy),fL:yawV(fLy),bw:bb.w,tk:hh,lk:hh,hs:lerp(1,hh,.5)};if(seated){R.chairF=yawV(13);R.chairP=[chairBase[0]-.02,0,chairBase[2]];R.Fh=yawV(lerp(13,hpY,.35));}
  R.Rh=vnorm(vcross(UP,R.Fh));R.Rc=vnorm(vcross(UP,R.Fc));
  const reBuild=()=>{R.neck=vadd(R.pel,vmul(R.U,.5*hh));R.sR=vadd(vadd(R.neck,vmul(R.U,-.045)),vmul(R.Rc,.19*R.bw));R.sL=vadd(vadd(R.neck,vmul(R.U,-.045)),vmul(R.Rc,-.19*R.bw));};reBuild();
  const G0=vadd(vadd(vadd(R.sR,vmul(R.Fc,.05)),vmul(R.U,.13)),gripOff);G0[0]=Math.min(G0[0],-.5);/* 待機雙手不越過本壘板 */
  let grip;
  if(k>0){const Hf=vadd(vadd(R.sL,vmul(R.Fc,.14)),vmul(R.U,.16)),Q2=vadd(vlerp(HcG,Hf,.5),[.05,.04,.32]);grip=bez(HcG,Q2,Hf,k);}
  else{const eh=Math.pow(u,1.4),Q=[(G0[0]+HcG[0])/2-.08,Math.min(G0[1],HcG[1])+.02,(G0[2]+HcG[2])/2-.12];grip=u>0?bez(G0,Q,HcG,eh):G0;}
  if(bk>0)grip=vlerp(grip,[px-.5,py+.06,.16],bk);
  if(kk>0)grip=vlerp(grip,vadd(R.pel,[.3,.12,.12]),kk);
  if(sk>0)grip=vlerp(grip,vadd(R.pel,[.26,.14,.08]),sk);
  if(fl>0)grip=vlerp(grip,vadd(R.pel,[.2,.22,.15]),fl);
  if(dk>0)grip=vlerp(grip,vadd(R.pel,[.06,.78,.08]),dk);
  if(hb>0)grip=vlerp(grip,vadd(R.pel,[.08,.45,-.06]),hb);
  if(rel>0){grip=vadd(grip,[.06*rel,-.24*rel,.08*rel]);bd=vnorm(vlerp(bd,[bd[0]*.55,-.8,bd[2]*.55],.5*rel));}
  /* 手搆不到時讓上半身往球的方向靠 */
  for(let it=0;it<2;it++){const d=vsub(grip,R.sL),dl=vlen(d),ex=dl-.55*hh;if(ex<=0)break;const hz=vnorm([d[0],0,d[2]]);if(seated){/* 坐著搆不到：只有上身前傾 */R.U=vnorm(vadd(R.U,vmul(hz,ex*1.4)));reBuild();continue;}R.pel=vadd(R.pel,vmul(hz,ex*.9));R.aL=vadd(R.aL,vmul(hz,ex*.75));R.aR=vadd(R.aR,vmul(hz,ex*.35));reBuild();}/* 身體靠過去時雙腳一起跨 */
  const top=bk>0?.045+.38*bk:.125,knob=vsub(grip,vmul(bd,.045));
  R.knob=knob;R.bd=bd;R.tip=vadd(knob,vmul(bd,.86));R.wL=grip;R.wR=vadd(knob,vmul(bd,top));
  /* 威爾·史密斯奧斯卡巴掌：強化擊球收棒時左手放開球棒、右手單手橫甩出去 */if(b.n==='威爾·史密斯'&&G._slapT!=null&&G.clock-G._slapT<1.6&&k>0){const ks=sstep(k*1.8);R.wL=vlerp(R.wL,vadd(vadd(R.sL,vmul(R.U,-.36)),vadd(vmul(R.Fc,.12),vmul(R.Rc,-.12))),ks);R.wR=vlerp(R.wR,vadd(vadd(R.sR,vmul(R.Fc,.36)),vadd(vmul(R.Rc,-.4),vmul(R.U,.05))),ks*.85);R.knob=vsub(R.wR,vmul(R.bd,.125));R.tip=vadd(R.knob,vmul(R.bd,.86));}
  /* 收棒後上手放開球棒，單手拎著棒子（不再雙手舉著定格） */if(rel>0){const rh=sstep(rel*1.5-.25);if(rh>0)R.wR=vlerp(R.wR,vadd(vadd(R.neck,vmul(R.U,-.32)),vmul(R.Fc,.22)),rh);}
  const pR=vnorm(vadd(vadd(vmul(R.Rc,.9),vmul(R.Fc,-.45)),[0,-.35,0])),pL=vnorm(vadd(vmul(R.Fc,.8),[0,-.6,0]));
  const sv=Math.max(u>.5?(u-.5)*2:0,k);R.poleR=vnorm(vlerp(pR,[0,-1,-.2],sv));R.poleL=vnorm(vlerp(pL,[-.4,-1,.3],sv));
  if(k>0){R.poleR=vnorm(vlerp(R.poleR,[.1,-1,.2],k));R.poleL=vnorm(vlerp(R.poleL,[-.1,-1,.2],k));}
  /* 手肘彎向沿用上一幀，避免 IK 翻轉 */
  {const M=G._bElb||(G._bElb={});for(const sd of['R','L']){const pv=M[sd];if(pv&&vlen(pv)>.01){const tgt=R['pole'+sd];const w=Math.pow(.65,clamp((G._rdt??1/60)*60,0,4));/* 暫停時 _rdt=0 → 不再漂移 */R['pole'+sd]=vnorm(vadd(vmul(tgt,1-w),vmul(vnorm(pv),w)));}}}
  R.H=vadd(vadd(R.neck,vmul(R.U,.17*R.hs)),vadd(vmul(R.Fc,.03+.06*headDn),[0,-.05*headDn,0]));
  const pit=[0,1.7,18.4];R.face=vnorm([pit[0]-R.H[0],0,pit[2]-R.H[2]]);if(headDn)R.face=vnorm(vlerp(R.face,R.Fc,.5*headDn));
  /* 站著被三振：回頭瞪主審、搖搖頭 */if(glr>0){const sh=!kobe&&EB.age>.8&&EB.age<1.25?Math.sin((EB.age-.8)*28)*.35:0,ump=kobe?vnorm([pit[0]-R.H[0],0,pit[2]-R.H[2]]):vnorm([0-R.H[0]+sh,0,-1.4-R.H[2]]);R.face=vnorm(vlerp(R.face,ump,glr*.85));if(kobe)R.H=vadd(R.H,[0,.01*glr,0]);}/* 柯比被三振：全程抬頭死瞪投手丘，不低頭 */
  /* 招牌動作 */
  {const sig=BS.sig;
   if(sig==='ichiro'||sig==='jeter'){const e2=abStartEnv(sig==='ichiro'?1.2:1.0);if(e2>.001){let wLt,wRt,bdt;
     if(sig==='ichiro'){const toP=vnorm([-R.H[0],0,18.4-R.H[2]]);wRt=vadd(vadd(R.sR,vmul(toP,.5)),vmul(R.U,.06));bdt=vnorm([toP[0],.22,toP[2]]);wLt=vadd(vadd(R.sL,vmul(R.Fc,.14)),vmul(R.U,-.16));}
     else{wLt=vadd(R.sL,[.46,.16,-.4]);wRt=vadd(vadd(R.sR,vmul(R.U,.12)),vmul(R.Fc,.04));bdt=vnorm([-.25,1,-.3]);}
     const kt=vsub(wRt,vmul(bdt,.1));R.wL=vlerp(R.wL,wLt,e2);R.wR=vlerp(R.wR,wRt,e2);R.bd=vnorm(vlerp(R.bd,bdt,e2));R.knob=vlerp(R.knob,kt,e2);R.tip=vadd(R.knob,vmul(R.bd,.86));R.sigHand=e2>.5;}}
   if(fl>0&&sig==='ortiz'){const e3=ease(clamp((post.flip-.2)/.18,0,1));R.wL=vlerp(R.wL,vadd(vadd(R.H,vmul(R.U,.38)),vmul(R.Rc,-.15)),e3);R.wR=vlerp(R.wR,vadd(vadd(R.H,vmul(R.U,.4)),vmul(R.Rc,.15)),e3);if(e3>0){R.poleL=vnorm(vadd(vmul(R.Rc,-1),[0,-.3,0]));R.poleR=vnorm(vadd(R.Rc,[0,-.3,0]));}}
   if(fl>0&&sig==='griffey'){R.wL=vlerp(R.wL,vadd(R.sL,[.02,-.5,.06]),fl);R.wR=vlerp(R.wR,vadd(R.sR,[-.18,-.12,-.26]),fl);}}
  finishRig(R,{kneeOut:.12});
  {const M=G._bElb;for(const sd of['R','L']){const sh=R['s'+sd],w=R['w'+sd],e=R['e'+sd];M[sd]=vsub(e,vlerp(sh,w,.5));}}
  if(mir<0)mirrorRig(R,0);
  R.flip=fl>0;return R;}
function batPrims3D(knob,bd,style,P,o={}){const at=t=>vadd(knob,vmul(bd,t)),wood='#d4a66a',dark='#3b2517';
  const hc=style==='black'?'#23262e':wood,bc=style==='black'?'#23262e':style==='two'?dark:wood;
  P.push(sph(at(0),.024,hc,{rimA:.5}));P.push(limb(at(.005),at(.21),.0145,.0155,'#1b1c21',{grip:1,rimA:.5}));
  if(o.barrel){P.push(sph(at(.44),.02,'#e8c89a',{rimA:.4}));P.push(limb(at(.45),at(.84),.024,.034,bc,{rimA:.95,spec:1,lt:.22}));P.push(sph(at(.84),.034,bc,{rimA:.8}));return;}
  /* 斷棒：手上只剩握把到中段的斷口 */if(o.broken){P.push(limb(at(.2),at(.44),.0155,.022,hc,{rimA:.8,spec:1}));P.push(sph(at(.44),.019,'#e8c89a',{rimA:.4}));return;}
  P.push(limb(at(.2),at(.46),.0155,.024,hc,{rimA:.8,spec:1}));P.push(limb(at(.45),at(.84),.024,.034,bc,{rimA:.95,spec:1,lt:.22}));P.push(sph(at(.84),.034,bc,{rimA:.8}));}
function batterGloves(R,K,P){const b=R.bd,CO=K.custom;for(const [c,t,e,key] of [[R.wL,0,R.eL,'L'],[R.wR,1,R.eR,'R']]){
  /* 便服角色：一般是空手（膚色）；麥可·傑克森／O.J. 只有招牌那一隻手戴手套（打擊骨架鏡像過，左右要換回真正的手） */
  const phys=R.mirrored?(key==='L'?'R':'L'):key,og=CO&&CO.oneGlove===phys,hc=CO?(og?(CO.gloveCol||'#ffffff'):K.skin):'#eef1f6';
  /* 手離開球棒時，手套改沿著前臂方向，不再硬貼球棒軸線 */
  const rel=vsub(c,R.knob),al=vdot(rel,b),perp=vlen(vsub(rel,vmul(b,al))),off=Math.max(perp-.04,-al-.04,al-.3,0),s2=R.flip?1:clamp(off/.06,0,1),fore=e?vnorm(vsub(c,e)):b,dir=vnorm(vlerp(b,fore,s2));
  const a=vsub(c,vmul(dir,.04-.02*s2)),e2=vadd(c,vmul(dir,.04+.03*s2));P.push(limb(a,e2,.047,.05-.006*s2,hc,{lt:.1,dz:-.004*t}));if(!CO||og)P.push(limb(vsub(a,vmul(dir,.012)),vadd(a,vmul(dir,.012)),.05,.05,og?shade(hc,-.1):K.trim,{rimA:.3,dz:-.0005}));}}
function drawBat3D(g,knob,bd,style,o){const P=[];batPrims3D(knob,bd,style,P,o);drawPrims(g,P);}

/* ================= 比賽臨場感：纏鬥、上丘、牛棚、噓聲、里程碑、天色 ================= */
 SND.boo=function(){if(!this.ac||!this.on)return;this.noise(1.6,260,.7,.55,'lowpass',.25);this.noise(1.4,420,.9,.25,'bandpass',.3,.1);this.tone(118,1.4,.05,'sawtooth',.05,-25);this.tone(98,1.4,.04,'sawtooth',.12,-20);};
SND.siren=function(){if(!this.ac||!this.on)return;for(let i=0;i<4;i++){this.tone(780,.28,.16,'sawtooth',i*.56,40);this.tone(560,.28,.16,'sawtooth',i*.56+.28,-30);}};
SND.chopper=function(){if(!this.ac||!this.on)return;for(let i=0;i<16;i++){this.noise(.08,140,1.2,.35,'lowpass',.005,i*.13);this.tone(58,.07,.16,'triangle',i*.13);}};
SND.boom=function(){if(!this.ac||!this.on)return;this.noise(1.8,110,.5,1.2,'lowpass',.01);this.noise(1.2,480,.7,.7,'bandpass',.02,.04);this.tone(48,1.5,.8,'sine',0,-28);this.tone(75,.9,.45,'sawtooth',.02,-40);};
SND.slap=function(){if(!this.ac||!this.on)return;this.noise(.09,2800,.9,1.2,'bandpass',.001);this.noise(.06,900,1.2,.9,'lowpass',.001);this.tone(190,.08,.65,'triangle',0,-110);};
SND.blackhole=function(){if(!this.ac||!this.on)return;this.tone(130,1.1,.45,'sine',0,-95);this.noise(1.0,220,1.4,.45,'bandpass',.15);};
SND.heart=function(){if(!this.ac||!this.on)return;this.tone(52,.12,.32,'sine');this.noise(.08,90,.8,.25,'lowpass');this.tone(48,.12,.24,'sine',.22);this.noise(.07,90,.8,.18,'lowpass',.002,.22);};
SND.gasp=function(){if(!this.ac||!this.on)return;this.noise(.7,1100,.7,.4,'bandpass',.04);this.noise(.5,600,.6,.25,'bandpass',.05,.05);};
/* 巨蛋：擊球與號角加一點回音殘響 */
{const c0=SND.crack.bind(SND),h0=SND.horn.bind(SND);
 SND.crack=function(p,solid){c0(p,solid);if(typeof PARK!=='undefined'&&PARK.dome&&this.ac&&this.on){[.11,.24,.4].forEach((d,i)=>{const k=[.32,.16,.07][i]*p;this.noise(.1,solid?1300:3600,1,.8*k,'bandpass',.004,d);if(solid)this.tone(140,.1,.4*k,'sine',d);});}};
 SND.horn=function(){h0();if(typeof PARK!=='undefined'&&PARK.dome&&this.ac&&this.on){[262,330,392,523].forEach((f,i)=>this.tone(f,.5,.03,'triangle',.42+i*.12));}};}

function ticker(t,dur=3.6){if(!G)return;G.ticker={t,age:0,dur};}
function pitStaLeft(p){return clamp(1-(p.pc+(p.fx||0))/(p.sta+25),0,1);}
/* 每個打席結束：上丘安撫、牛棚熱身、連續安打記錄 */
function dramaAB(kind,info){
  if(!G||isDerby())return;const p=curPitcher(),bt=curBatter();if(!p||!bt)return;
  const xbh=kind==='inplay'&&info&&['2B','3B','HR'].includes(info.type),walk=kind==='ball'||kind==='hbp',hit=kind==='inplay'&&info&&HITS.has(info.type);
  p._xbh=xbh?(p._xbh||0)+1:0;p._bbr=walk?(p._bbr||0)+1:0;bt._hitRun=hit?(bt._hitRun||0)+1:0;
  if(p.calm>0)p.calm--;
  if(!G.over&&!p._visited&&(p._xbh>=2||p._bbr>=2)&&G.outs<3){p._visited=true;p.calm=3;G.visit={age:0,n:p.n,c:catcherOf(fld()).n};G.timer=Math.max(G.timer,1.4)+1.2;G.comment={t:`${catcherOf(fld()).n} 上投手丘喊暫停，安撫 ${p.n}`,age:0};}
  const sl=pitStaLeft(p);
  if(sl<.3&&(p._bp||0)<(sl<.15?2:1)){p._bp=(p._bp||0)+1;const T=fld(),late=G.inning>=G.N-1&&Math.abs(G.score[0]-G.score[1])<=3,cand=T.pitchers.filter(q=>!q.used&&!q.rest&&q!==p);
    const pick=(late&&cand.find(q=>q.role==='CL'))||cand.filter(q=>q.role!=='SP').sort((a,b)=>pitRating(b)-pitRating(a))[0]||cand[0];if(pick)G._bpMsg=`牛棚熱身中：${pick.n}`;}
}
/* 新打者上場時的轉播底條 */
function milestoneTick(){
  if(!G||isDerby()||G.mode==='scenario'||G.pchal)return;const bt=curBatter(),p=curPitcher(),T=bat(),msgs=[];
  if(G._bpMsg){msgs.push(G._bpMsg);G._bpMsg=null;}
  const bh=G.hits[G.half];if(G.inning>=inn9(5)&&bh===0&&G.halfStart&&G._nhInn!==G.inning+'_'+G.half){G._nhInn=G.inning+'_'+G.half;msgs.push(`無安打比賽進行中（第 ${G.inning} 局）— ${p.n}`);}
  if(bt.st.hr>=1)msgs.push(`${bt.n} 今日已擊出 ${bt.st.hr} 支全壘打`);
  else if((bt._hitRun||0)>=2)msgs.push(`${bt.n} 連續 ${bt._hitRun} 打席安打`);
  if(p.st.k>=7&&p._kMsg!==p.st.k){p._kMsg=p.st.k;msgs.push(`${p.n} 本場已飆 ${p.st.k} 次三振`);}
  const m=msgs.find(x=>x!==G._lastTick);if(m){G._lastTick=m;ticker(m);}
}
/* 牽制噓聲：客隊防守連續牽制兩次 */
function pickoffBoo(){if(!G||isDerby())return;if(G.half===1&&G.pickCount>=2&&G._booAt!==G.pickCount){G._booAt=G.pickCount;SND.boo();G.comment={t:'主場球迷噓聲四起！',age:0};}}
/* 張力等級（同時給心跳、鏡頭微變焦用） */
function tensionLevel(){if(!G||isDerby()||!G.teams)return 0;const B=G.bases||[],diff=Math.abs(G.score[0]-G.score[1]);
  return (G.inning>=G.N&&G.half===1&&diff===0?1:0)+(B[0]&&B[1]&&B[2]?1:0)+(G.b===3&&G.s===2?1:0)+(G.outs===2&&(B[1]||B[2])&&diff<=1&&G.inning>=inn9(7)?1:0)+(G.abPitches&&G.abPitches.length>=7?1:0);}

/* 天色：1–3 局黃昏、4–6 深藍、7 局後深夜 */
function skyPhase(){if(!G||isDerby())return 1;return G.inning<=inn9(3)?0:G.inning<=inn9(6)?1:2;}
function drawSkyTint(g,k){if(PARK.dome)return;
  const dusk=clamp(1-k,0,1),late=clamp(k-1,0,1);
  if(dusk>.01){const gr=g.createLinearGradient(0,0,0,H*.45);gr.addColorStop(0,`rgba(120,60,140,${.32*dusk})`);gr.addColorStop(.55,`rgba(255,130,70,${.2*dusk})`);gr.addColorStop(1,'rgba(255,150,80,0)');g.fillStyle=gr;g.fillRect(0,0,W,H*.45);
    const gw=g.createLinearGradient(0,0,0,H);gw.addColorStop(0,`rgba(255,170,110,${.05*dusk})`);gw.addColorStop(1,`rgba(255,140,90,${.03*dusk})`);g.fillStyle=gw;g.fillRect(0,0,W,H);}
  if(late>.01){const gr=g.createLinearGradient(0,0,0,H*.5);gr.addColorStop(0,`rgba(0,0,12,${.35*late})`);gr.addColorStop(1,'rgba(0,0,12,0)');g.fillStyle=gr;g.fillRect(0,0,W,H*.5);
    const vg=g.createRadialGradient(W/2,H*.55,H*.2,W/2,H*.55,Math.max(W,H)*.75);vg.addColorStop(0,'rgba(0,0,0,0)');vg.addColorStop(1,`rgba(0,0,10,${.22*late})`);g.fillStyle=vg;g.fillRect(0,0,W,H);
  }}


/* HUD：纏鬥標籤、半揮棒申訴、上丘、轉播底條 */
function drawDramaHUD(g,fs){
  if(!G||isDerby())return;if(G.pchal)drawPchalHUD(g,fs);
  const n=G.abPitches?G.abPitches.length:0;
  if(n>=7&&['wait','windup','flight','aim','meter','handoff'].includes(G.state)&&G.cam==='catcher'){const t=`纏鬥中！第 ${n+1} 球`,pl=.5+.5*Math.sin(G.clock*6);g.save();g.font=`900 ${fs*1.05}px ${FONT}`;const w=g.measureText(t).width+fs*1.6,x=W/2-w/2,y=H*.18;
    rr(g,x,y,w,fs*1.9,fs*.5);g.fillStyle=`rgba(150,20,30,${.8+.15*pl})`;g.fill();g.strokeStyle='rgba(255,210,120,.8)';g.lineWidth=1.5;g.stroke();g.fillStyle='#fff';g.textAlign='center';g.textBaseline='middle';g.fillText(t,W/2,y+fs*.95);g.restore();}
  if(G.state==='appeal'){const t=`向${batSide()==='R'?'一':'三'}壘審裁決…`,a=clamp(G.appeal.age*6,0,1);g.save();g.globalAlpha=a;g.font=`800 ${fs*1.25}px ${FONT}`;const w=g.measureText(t).width+fs*2,x=W/2-w/2,y=H*.3;rr(g,x,y,w,fs*2.2,fs*.6);g.fillStyle='rgba(8,14,30,.9)';g.fill();g.strokeStyle='rgba(245,197,24,.8)';g.lineWidth=2;g.stroke();
    g.fillStyle='#f5c518';g.textAlign='center';g.textBaseline='middle';g.fillText(t+'.'.repeat(1+Math.floor(G.clock*4)%3).slice(1),W/2,y+fs*1.1);g.restore();}
  if(G.visit&&G.visit.age<2.4){const v=G.visit,a=clamp(Math.min(v.age*5,(2.4-v.age)*3),0,1);g.save();g.globalAlpha=a;const w=Math.min(W*.8,fs*20),x=W/2-w/2,y=H*.5;/* 避開結果大字 */rr(g,x,y,w,fs*3,fs*.6);const gr=g.createLinearGradient(x,0,x+w,0);gr.addColorStop(0,'rgba(20,40,80,.95)');gr.addColorStop(1,'rgba(10,18,40,.95)');g.fillStyle=gr;g.fill();
    g.fillStyle='#8fd0ff';g.font=`700 ${fs*.8}px ${FONT}`;g.textAlign='center';g.textBaseline='middle';g.fillText('TIME OUT・捕手上丘',W/2,y+fs*.85);g.fillStyle='#fff';g.font=`800 ${fs*1.05}px ${FONT}`;g.fillText(`${v.c} 安撫 ${v.n}`,W/2,y+fs*2);g.restore();}
  if(G.ticker&&G.ticker.age<G.ticker.dur){const T=G.ticker,a=clamp(Math.min(T.age*4,(T.dur-T.age)*3),0,1),sl=ease(clamp(T.age*3,0,1));g.save();g.globalAlpha=a;g.font=`700 ${fs*.92}px ${FONT}`;const w=g.measureText(T.t).width+fs*3.4,x=W/2-w/2,y=H-CTRL_H-fs*5.2;
    g.translate((1-sl)*-40,0);rr(g,x,y,w,fs*1.9,4);g.fillStyle='rgba(6,12,28,.92)';g.fill();g.fillStyle='#f5c518';g.fillRect(x,y,fs*.35,fs*1.9);g.fillStyle='#f5c518';g.font=`800 ${fs*.7}px ${NUM}`;g.textAlign='left';g.textBaseline='middle';g.fillText('LIVE',x+fs*.7,y+fs*.95);
    g.fillStyle='#fff';g.font=`700 ${fs*.92}px ${FONT}`;g.fillText(T.t,x+fs*2.6,y+fs*.97);g.restore();}
}
function dramaUpdate(dt){if(!G)return;if(G.ticker)G.ticker.age+=dt;if(G.tunnel)G.tunnel.age+=dt;pchalTick(dt);if(G._msDue!=null&&G.clock>=G._msDue){G._msDue=null;if(!G.over)milestoneTick();}if(G.visit)G.visit.age+=dt;
  if(G.state==='appeal'){G.wclock+=dt;G.appeal.age+=dt;if(G.appeal.age>=.6){const r=G.appeal.res;G.appeal=null;G.state='flight';endPitch(r);if(G.state==='result')G.ump={kind:r==='ball'?'chk_no':'chk_yes',age:0};}}
  G._tz=lerp(G._tz||0,(G.cam==='catcher'&&['wait','windup','flight','aim','meter','handoff','appeal'].includes(G.state)&&tensionLevel()>0)?1:0,1-Math.exp(-dt*(G.state==='hit'||G.cam!=='catcher'?10:1.2)));}
function tzZoom(){if(!G||G.cam!=='catcher')return 1;let z=isDerby()?1:1+.055*ease(clamp(G._tz||0,0,1));
  /* 球進壘前最後 0.15 秒鏡頭微微推近 */
  const P=G.pitch;let dl=0;if(P&&G.state==='flight'&&P.T)dl=clamp((P.clock-(P.T-.15))/.15,0,1);G._dl=lerp(G._dl||0,dl,dl>(G._dl||0)?1:1-Math.exp(-(G._rdt||.016)*6));z*=1+.015*ease(G._dl);
  /* 咬中球心時鏡頭往前衝 3% 再彈回（往外拉會露出雙重邊框） */
  if(G._punch!=null){const a=G.clock-G._punch;if(a<.32){const e=a<.08?ease(a/.08):1-ease((a-.08)/.24);z*=1+.03*e;}}
  return z;}
function tzCenter(){return {x:W/2,y:H*.47};}

/* ================= 配球共軌重播：疊加本打席最後兩球軌跡 ================= */
function showTunnel(force){if(!G||isDerby())return false;const L=(G.abPitches||[]).filter(a=>a.P),src=L.length>=2?L:(G._lastAB||[]);if(src.length<2)return false;
  G.tunnel={age:0,list:src.slice(-2)};if(force)G.timer=Math.max(G.timer||0,2.6);return true;}
function drawTunnel(g){const T=G.tunnel;if(!T||T.age>3.2||G.cam!=='catcher')return;const a=clamp(Math.min(T.age*4,(3.2-T.age)*2.5),0,1),cols=['#6fd3ff','#ff8a5c'];
  const paths=T.list.map(e=>{const pts=[];for(let i=0;i<=40;i++){const b=ballPos(e.P,i/40*MITT_T);pts.push(b);}return pts;});
  let split=-1;for(let i=0;i<=40;i++){const p0=paths[0][i],p1=paths[1][i];if(Math.hypot(p0.x-p1.x,p0.y-p1.y)>.15){split=i;break;}}
  const prog=clamp(T.age/1.4,0,1),n=Math.round(40*prog);g.save();g.globalAlpha=a;g.lineCap='round';
  paths.forEach((pts,k)=>{g.strokeStyle=cols[k];g.lineWidth=3;g.shadowColor=cols[k];g.shadowBlur=8;g.beginPath();for(let i=0;i<=n;i++){const q=proj(pts[i].x,pts[i].y,pts[i].z);i?g.lineTo(q.x,q.y):g.moveTo(q.x,q.y);}g.stroke();
    if(n>=40){const q=proj(pts[40].x,pts[40].y,pts[40].z);g.fillStyle=cols[k];g.beginPath();g.arc(q.x,q.y,6,0,7);g.fill();}});
  g.shadowBlur=0;
  if(split>0&&n>=split){const p=paths[0][split],q=proj(p.x,p.y,p.z);g.strokeStyle='#ffd23f';g.lineWidth=2;g.setLineDash([4,3]);g.beginPath();g.arc(q.x,q.y,16,0,7);g.stroke();g.setLineDash([]);
    g.font=`700 13px ${FONT}`;g.fillStyle='#ffd23f';g.textAlign='left';g.textBaseline='middle';g.fillText(`分岔點：距本壘 ${Math.max(0,p.z).toFixed(1)} m`,q.x+22,q.y);}
  const fs=clamp(Math.round(Math.min(H/30,W/40)),11,17),pw=Math.min(fs*17,W*.5),x=batSide()==='R'?Math.min(W-pw-12,W*.6):12,/* 說明卡放在打者的另一側 */y=Math.max(fs*6,Math.min(H*.4,H-CTRL_H-fs*10.5-fs*4.6-12)),cx2=x+pw/2;rr(g,x,y,pw,fs*4.6,6);g.fillStyle='rgba(6,12,28,.9)';g.fill();g.strokeStyle='rgba(255,210,63,.5)';g.lineWidth=1.2;g.stroke();g.font=`800 ${fs}px ${FONT}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle='#ffd23f';g.fillText('配球共軌重播',cx2,y+fs*1);
  T.list.forEach((e,k)=>{g.fillStyle=cols[k];g.font=`700 ${fs*.92}px ${FONT}`;g.fillText(`${k?'決勝球':'前一球'}：${PT[e.type]?PT[e.type].name:e.type} ${Math.round(e.vel)} km/h`,cx2,y+fs*(2.3+k*1.4));});
  g.restore();}

/* ================= 投手挑戰：60 秒九宮格控球 ================= */
function pchalCell(i){const w=ZONE.hw*2/3,h=(ZONE.top-ZONE.bot)/3,c=i%3,r=(i/3)|0;return {i,x:-ZONE.hw+w*(c+.5),y:ZONE.top-h*(r+.5),w,h};}
function pchalNewTarget(){const P=G.pchal;let i;do{i=(Math.random()*9)|0;}while(P.target&&i===P.target.i);P.target=pchalCell(i);}
function startPchal(){const M=MENU;if(G&&!G.over&&G.mode==='game'&&!G.pchal)saveGame();let opp=(M.my+1)%TEAMS.length;
  newGame({mode:'game',away:opp,home:M.my,human:[false,true],pvp:false,inn:99,diff:M.diff,balance:false,tb:false,park:M.park,derbyBat:0,series:null,pchal:true,t:[null,null]});
  const T=G.teams[1],pi=clamp(M.pchalP|0,0,T.pitchers.length-1);T.cur=pi;T.pitchers[pi].used=true;
  G.pchal={t:60,score:0,n:0,streak:0,perfect:0,hits:0,pl:T.pitchers[pi],last:null};pchalNewTarget();
  banner('投手挑戰',`${G.pchal.pl.n}：60 秒內把球投進發光的九宮格`,2.2);}
function endPchalPitch(kind){const C=G.pchal,P=G.pitch,T=C.target;C.target=pchalCell(T.i);const t2=C.target,dx=P.fx-t2.x,dy=P.fy-t2.y,inC=Math.abs(dx)<=t2.w/2&&Math.abs(dy)<=t2.h/2,d=Math.hypot(dx,dy);
  let pts,lab,col;if(d<.05){pts=100;lab='完美！';col='#ffd23f';C.t+=2;C.perfect++;}else if(inC){pts=60;lab='命中！';col='#7fe39a';}else if(d<.16){pts=25;lab='差一點';col='#8fd0ff';}else if(inZone(P.fx,P.fy)){pts=10;lab='好球帶內';col='#cfd8e6';}else{pts=0;lab=kind==='hbp'?'觸身球！':'失投';col='#ff6b6b';}
  if(pts>=60){C.streak++;C.hits++;}else C.streak=0;const bonus=C.streak>=2?(C.streak-1)*15:0;pts+=bonus;C.score+=pts;C.n++;C.last={x:P.fx,y:P.fy};curPitcher().pc=0;curPitcher().fx=0;
  if(pts>=60)SND.cheer(.4,.8);pchalNewTarget();
  showResult(lab,`+${pts} 分${bonus?`（連續命中 +${bonus}）`:''}${d<.05?'｜時間 +2 秒':''}`,col,1.0,false);}
function pchalOver(){const C=G.pchal,bests=LS.get('bd_pchalBest',{}),old=bests[C.pl.n]||0,nb=C.score>old;if(nb){bests[C.pl.n]=C.score;LS.set('bd_pchalBest',bests);}
  G.state='over';G.over=true;updateControls();
  showOverlay(`<div class="panel" style="max-width:560px;text-align:center"><h1>${esc(C.pl.n)}：${C.score} 分</h1><div class="tag">投了 ${C.n} 球，命中 ${C.hits} 球（完美 ${C.perfect} 球）　${nb?'個人新紀錄！':'最佳紀錄 '+old+' 分'}</div>
   <div class="help">完美（離格子中心 5 公分內）100 分並加 2 秒；命中格子 60 分；連續命中每球再加 15 分起跳。</div>
   <button class="go" id="again">再挑戰一次</button><button class="opt sec" id="tomenu">回主選單</button></div>`);
  $('#again').onclick=startPchal;$('#tomenu').onclick=()=>{G=null;showMenu(false);updateControls();};}
function pchalTick(dt){const C=G&&G.pchal;if(!C||G.over)return;if(['aim','meter','windup','flight'].includes(G.state))C.t-=dt;if(C.t<=0&&(['aim','meter','wait','banner'].includes(G.state)||(G.state==='result'&&G.timer<.35)))pchalOver();}
function drawPchalTarget(g){const C=G.pchal;if(!C||!C.target)return;const T=C.target,pl=.5+.5*Math.sin(G.clock*5);
  const a=proj(T.x-T.w/2,T.y+T.h/2,0),b=proj(T.x+T.w/2,T.y-T.h/2,0);g.save();g.fillStyle=`rgba(255,210,63,${.18+.12*pl})`;g.fillRect(a.x,a.y,b.x-a.x,b.y-a.y);g.strokeStyle='#ffd23f';g.lineWidth=2.5;g.shadowColor='#ffd23f';g.shadowBlur=10+6*pl;g.strokeRect(a.x,a.y,b.x-a.x,b.y-a.y);
  g.shadowBlur=0;g.strokeStyle='rgba(255,255,255,.35)';g.lineWidth=1;for(let i=1;i<3;i++){const x=proj(-ZONE.hw+ZONE.hw*2/3*i,0,0).x,y=proj(0,ZONE.top-(ZONE.top-ZONE.bot)/3*i,0).y,t0=proj(0,ZONE.top,0).y,b0=proj(0,ZONE.bot,0).y,l0=proj(-ZONE.hw,0,0).x,r0=proj(ZONE.hw,0,0).x;g.beginPath();g.moveTo(x,t0);g.lineTo(x,b0);g.moveTo(l0,y);g.lineTo(r0,y);g.stroke();}
  if(C.last&&G.state==='result'){const q=proj(C.last.x,C.last.y,0);g.fillStyle='#fff';g.beginPath();g.arc(q.x,q.y,5,0,7);g.fill();}g.restore();}
function drawPchalHUD(g,fs){const C=G.pchal;if(!C)return;const w=fs*16,x=W/2-w/2,y=10;rr(g,x,y,w,fs*2.3,6);g.fillStyle='rgba(6,12,28,.9)';g.fill();g.strokeStyle='rgba(255,210,63,.6)';g.lineWidth=1.5;g.stroke();
  g.textBaseline='middle';g.textAlign='left';g.font=`800 ${fs*.85}px ${FONT}`;g.fillStyle='#ffd23f';g.fillText('投手挑戰',x+fs*.7,y+fs*1.15);g.font=`800 ${fs*1.1}px ${NUM}`;g.fillStyle=C.t<10?'#ff6b6b':'#fff';g.fillText(`⏱ ${Math.max(0,C.t).toFixed(1)}`,x+fs*5,y+fs*1.15);
  g.fillStyle='#fff';g.fillText(`${C.score} 分`,x+fs*9.3,y+fs*1.15);if(C.streak>=2){g.fillStyle='#7fe39a';g.font=`800 ${fs*.8}px ${FONT}`;g.fillText(`連中 ×${C.streak}`,x+fs*13,y+fs*1.15);}}

/* ================= 迷你季賽：6 隊循環＋個人獎項 ================= */
function seasonNew(my,n){const ids=[my,...TEAMS.map((_,i)=>i).filter(i=>i!==my&&!String(TEAMS[i].id).startsWith('fan_'))].slice(0,6);if(ids.length<6)return null;
  const rr1=[];const arr=ids.slice();for(let r=0;r<5;r++){const pr=[];for(let i=0;i<3;i++)pr.push((r+i)%2?[arr[5-i],arr[i]]:[arr[i],arr[5-i]]);/* 主客場輪流 */rr1.push(pr);arr.splice(1,0,arr.pop());}
  const sched=n>=10?[...rr1,...rr1.map(r=>r.map(([a,b])=>[b,a]))]:rr1;const S={my,n:sched.length,ids,sched,round:0,games:[],st:{},done:false,inn:MENU.inn||9};LS.set('bd_season',S);return S;}
function seasonStat(S,ti,p,f){const k=TEAMS[ti].id+'|'+p.n,o=S.st[k]||(S.st[k]={n:p.n,t:ti,ab:0,h:0,hr:0,k:0,g:0});o.rbi=o.rbi||0;o.outs=o.outs||0;o.er=o.er||0;f(o);}
function simBox(S,ti,runs=4,ra=4){const T=TEAMS[ti],inn=S.inn||9,fI=inn/9;let rl=runs;T.lineup.forEach((p,i)=>seasonStat(S,ti,p,o=>{const ab=Math.max(1,Math.round((4-(i>=6?.5:0))*fI+rnd(-.4,.4))-(Math.random()<(p.eye-50)*.004?1:0)),pr=clamp(.2+(p.con-70)*.0045,.14,.36);let h=0;for(let i=0;i<ab;i++)if(Math.random()<pr)h++;let hr=0;for(let i=0;i<h;i++)if(Math.random()<clamp((p.pow-60)*.007,.02,.32))hr++;o.ab+=ab;o.h+=h;o.hr+=hr;o.g++;const rb=Math.min(rl,hr+(h>hr&&Math.random()<.45?1:0));o.rbi+=rb;rl-=rb;}));
  const sps=T.pitchers.filter(p=>p.role==='SP'),sp=sps.length?sps[S.round%sps.length]:T.pitchers[0];const tot=3*inn,spOuts=clamp(Math.round((15+(pitRating(sp)-75)*.25+rnd(-4,4))*fI),Math.min(3,tot),tot);seasonStat(S,ti,sp,o=>{o.k+=poisson(clamp(4+(pitRating(sp)-75)*.18,2,9)*spOuts/27*1.6);o.g++;o.outs+=spOuts;o.er+=Math.round(ra*spOuts/tot*.9);});S.tired=S.tired||{};S.tired[ti]={[sp.n]:95};
  /* 後援也記局數和自責分 */const rem=tot-spOuts,rps=T.pitchers.filter(p=>p.role!=='SP').sort((a,b)=>(a.role==='CL'?1:0)-(b.role==='CL'?1:0)).slice(-2);if(rem>0&&rps.length){let left=rem,erLeft=Math.max(0,ra-Math.round(ra*spOuts/tot*.9));rps.forEach((p,k)=>{const o2=k===rps.length-1?left:Math.min(left,Math.max(1,Math.round(rem/rps.length)));left-=o2;const er=k===rps.length-1?erLeft:Math.min(erLeft,poisson(erLeft*o2/rem));erLeft-=er;seasonStat(S,ti,p,o=>{o.k+=poisson(o2/3*1.1);o.g++;o.outs+=o2;o.er+=Math.max(0,er);});});}}
function seasonTable(S){const t={};S.ids.forEach(i=>t[i]={i,w:0,l:0,tie:0,rf:0,ra:0});S.games.forEach(g=>{const A=t[g.a],B=t[g.b];A.rf+=g.sa;A.ra+=g.sb;B.rf+=g.sb;B.ra+=g.sa;if(g.sa>g.sb){A.w++;B.l++;}else if(g.sb>g.sa){B.w++;A.l++;}else{A.tie++;B.tie++;}});
  return Object.values(t).sort((a,b)=>(b.w-b.l)-(a.w-a.l)||(b.rf-b.ra)-(a.rf-a.ra));}
function seasonNextGame(S){const r=S.sched[S.round];return r?r.find(p=>p.includes(S.my)):null;}
function seasonRecord(sa,sb){const S=LS.get('bd_season',null);if(!S||S.done)return;const [a,b]=seasonNextGame(S);const away=G.teams[0],home=G.teams[1];
  S.games.push({r:S.round,a,b,sa,sb});
  S.tired=S.tired||{};[[a,away],[b,home]].forEach(([ti,T])=>{(()=>{const seen=new Set();return [...T.lineup,...(T.subs||[]).map(s=>s.o),...(T.bench||[])].filter(p=>p&&!seen.has(p.n)&&seen.add(p.n));})().forEach(p=>{if(!p.st||!(p.st.ab||p.st.bb))return;seasonStat(S,ti,p,o=>{o.ab+=p.st.ab;o.h+=p.st.h;o.hr+=p.st.hr;o.rbi+=p.st.rbi||0;o.g++;});});T.pitchers.forEach(p=>{if(p.st&&(p.st.outs||p.st.k))seasonStat(S,ti,p,o=>{o.k+=p.st.k;o.outs+=p.st.outs||0;o.er+=p.st.er||0;o.g++;});});S.tired[ti]=Object.fromEntries(T.pitchers.filter(p=>p.used&&!p.rest).map(p=>[p.n,p.pc]));});
  S.sched[S.round].forEach(([x,y])=>{if(x===S.my||y===S.my)return;const [p,q]=simGame(x,y,S.inn||9);S.games.push({r:S.round,a:x,b:y,sa:p,sb:q});simBox(S,x,p,q);simBox(S,y,q,p);});
  S.round++;if(S.round>=S.n)S.done=true;LS.set('bd_season',S);}
function seasonLeaders(S){const L=Object.values(S.st),gp=Math.max(1,S.round),fI=(S.inn||9)/9,minAB=gp*2.5*fI;
  return {avg:L.filter(o=>o.ab>=minAB).sort((a,b)=>b.h/b.ab-a.h/a.ab).slice(0,5),hr:L.filter(o=>o.hr>0).sort((a,b)=>b.hr-a.hr||b.h-a.h).slice(0,5),k:L.filter(o=>o.k>0).sort((a,b)=>b.k-a.k).slice(0,5),rbi:L.filter(o=>o.rbi>0).sort((a,b)=>b.rbi-a.rbi).slice(0,5),era:L.filter(o=>o.outs>=Math.max(3,gp*3*fI)).sort((a,b)=>a.er/a.outs-b.er/b.outs).slice(0,5)};}
function showSeason(){let S=LS.get('bd_season',null);const nm=i=>esc(TEAMS[i]?TEAMS[i].name:'?');
  if(!S){showOverlay(`<div class="panel" style="max-width:640px"><h1>迷你季賽</h1><div class="tag">6 支球隊循環對戰，沒有你的比賽由電腦模擬。季末頒發打擊王、全壘打王、三振王。</div>
    <div class="row"><button class="go" id="s5">5 場（單循環）</button><button class="go" id="s10">10 場（雙循環）</button></div><button class="opt sec" id="sbk">回選單</button></div>`);
    const go=n=>{if(!seasonNew(MENU.my,n)){alert('季賽需要 6 支球隊（不含夢幻隊），請先到「編輯名單」新增球隊。');return;}showSeason();};$('#s5').onclick=()=>go(5);$('#s10').onclick=()=>go(10);$('#sbk').onclick=()=>showMenu(false);return;}
  const tb=seasonTable(S),Ld=seasonLeaders(S),nx=S.done?null:seasonNextGame(S);
  const lead=(t,arr,f)=>`<div><h3>${t}</h3><table class="ls">${arr.length?arr.map((o,i)=>`<tr><td>${i+1}</td><td class="tm">${esc(o.n)}</td><td>${esc(TEAMS[o.t]?TEAMS[o.t].abbr:'')}</td><td><b>${f(o)}</b></td></tr>`).join(''):'<tr><td>還沒有資料</td></tr>'}</table></div>`;
  const status=S.done?`季賽結束！冠軍：${nm(tb[0].i)}${tb[0].i===S.my?' 🏆':''}`:`第 ${S.round+1} / ${S.n} 場：${nm(nx[0])}（客）vs ${nm(nx[1])}（主）`;
  showOverlay(`<div class="panel"><h1>迷你季賽</h1><div class="tag">${status}</div>
   <h3>戰績</h3><table class="ls"><tr><th>球隊</th><th>勝</th><th>敗</th><th>和</th><th>得失分</th></tr>${tb.map(r=>`<tr${r.i===S.my?' class="now"':''}><td class="tm">${nm(r.i)}</td><td>${r.w}</td><td>${r.l}</td><td>${r.tie}</td><td>${r.rf-r.ra>0?'+':''}${r.rf-r.ra}</td></tr>`).join('')}</table>
   <div class="cols">${lead(S.done?'🏅 打擊王':'打擊率排行',Ld.avg,o=>(o.h/o.ab).toFixed(3).replace(/^0/,''))}${lead(S.done?'🏅 全壘打王':'全壘打排行',Ld.hr,o=>o.hr)}${lead(S.done?'🏅 三振王':'三振排行',Ld.k,o=>o.k)}</div><div class="cols">${lead(S.done?'🏅 打點王':'打點排行',Ld.rbi,o=>o.rbi)}${lead(S.done?'🏅 防禦率王':'防禦率排行',Ld.era,o=>(o.er*27/o.outs).toFixed(2))}</div>
   ${nx?'<button class="go" id="splay">開打下一場</button>':''}<button class="opt" id="squit">${S.done?'結束季賽':'放棄季賽'}</button><button class="opt sec" id="sbk">回選單</button></div>`);
  if($('#splay'))$('#splay').onclick=()=>{SND.init();const [a,b]=nx,me=a===S.my?0:1;/* 先進賽前設定：前幾場投太多的先發會標「休息」，由你自己挑先發 */showPregame(false,null,{away:a,home:b,human:me===0?[true,false]:[false,true],inn:S.inn||MENU.inn,tired:[(S.tired||{})[a]||{},(S.tired||{})[b]||{}],season:{round:S.round},label:`迷你季賽第 ${S.round+1} 場`,onBack:showSeason});};
  $('#squit').onclick=()=>{if(S.done||confirm('確定放棄目前的季賽？')){LS.set('bd_season',null);showSeason();}};$('#sbk').onclick=()=>showMenu(false);}
function pchalMenu(){const M=MENU,T=TEAMS[M.my],ps=T.pitchers;if((M.pchalP|0)>=ps.length)M.pchalP=0;const best=LS.get('bd_pchalBest',{});
  return `<h3>挑戰投手</h3><div class="row">${ps.map((p,i)=>`<button class="opt ${(M.pchalP|0)===i?'sel':''}" data-k="pchalP" data-v="${i}">${esc(p.n)}<small style="opacity:.7">　控${p.ctl}</small></button>`).join('')}</div>
   <div class="tag" style="margin-top:6px">60 秒內（只有投球時倒數）把球投進發光的九宮格：命中 60 分、完美 100 分並加 2 秒，連續命中再加分。這位投手最佳：${best[ps[M.pchalP|0].n]||0} 分</div>`;}
/* 刪除球隊後，進行中的錦標賽／季賽改用新的索引；被刪的隊伍有參賽就結束該賽事 */
function remapAfterTeamDelete(j,silent){const f=x=>typeof x==='number'?(x>j?x-1:x):x,deep=v=>Array.isArray(v)?v.map(deep):f(v);let msg=[];
  const T=LS.get('bd_tour',null);if(T){const used=[...T.A,...T.B];if(used.includes(j)){LS.set('bd_tour',null);msg.push('錦標賽');}else{['my','champ'].forEach(k=>T[k]=f(T[k]));['A','B','sched','semi','final'].forEach(k=>{if(T[k])T[k]=deep(T[k]);});T.games.forEach(g=>{g.a=f(g.a);g.b=f(g.b);});LS.set('bd_tour',T);}}
  const S=LS.get('bd_season',null);if(S){if(S.ids.includes(j)){LS.set('bd_season',null);msg.push('季賽');}else{S.my=f(S.my);S.ids=deep(S.ids);S.sched=deep(S.sched);S.games.forEach(g=>{g.a=f(g.a);g.b=f(g.b);});Object.values(S.st).forEach(o=>o.t=f(o.t));if(S.tired){const nt={};for(const k in S.tired)nt[f(+k)]=S.tired[k];S.tired=nt;}LS.set('bd_season',S);}}
  /* 進行中的比賽與自動存檔也一起處理：存檔是完整複本，只要清掉索引 */const sv=LS.get('bd_save',null);if(sv&&sv.cfg){if(sv.cfg.away===j||sv.cfg.home===j){LS.del('bd_save');msg.push('自動存檔的比賽');}else{sv.cfg.away=f(sv.cfg.away);sv.cfg.home=f(sv.cfg.home);LS.set('bd_save',sv);}}
  try{if(G&&G.cfg){if(G.cfg.away===j||G.cfg.home===j){G.cfg.away=G.cfg.home=-1;}else{G.cfg.away=f(G.cfg.away);G.cfg.home=f(G.cfg.home);}}}catch(_){}
  if(msg.length&&!silent)alert(`這支球隊在進行中的${msg.join('、')}裡，已經結束該賽事。`);}

/* ================= 球場細節：紋理、標線、休息區、看台、四座球場外觀、霧、特效 ================= */
function wallH(d){return PARK.mon&&d<=-15&&d>=-45?9:3;}
function srand(seed){let a=seed>>>0;return ()=>{a=(a+0x6D2B79F5)>>>0;let t=a;t=Math.imul(t^t>>>15,t|1);t^=t+Math.imul(t^t>>>7,t|61);return ((t^t>>>14)>>>0)/4294967296;};}
function bgPhase(){return G&&!isDerby()&&G.teams?skyPhase():1;}
/* 草皮、紅土顆粒（只在背景快取時畫一次） */
/* 顆粒紋理改用一張 256×256 的雜訊圖磚（只產生一次），用 pattern 填色：每張背景從 4 萬次 fillRect 變成 1 次 fill */
const GRAIN={};
function grainTile(key,cols,n,seed,sz){if(GRAIN[key])return GRAIN[key];const c=document.createElement('canvas');c.width=c.height=256;const g=c.getContext('2d'),r=srand(seed);for(let i=0;i<n;i++){g.fillStyle=cols[(r()*cols.length)|0];g.fillRect(r()*256,r()*256,sz*(.6+r()),sz*(.4+r()*.8));}return GRAIN[key]=c;}
function grainOver(g,pathFn,tile){g.save();pathFn();g.clip();const p=g.createPattern(tile,'repeat');g.fillStyle=p;g.fillRect(0,0,W,H);g.restore();}
function groundTexture(g,hz){grainOver(g,()=>{g.beginPath();g.rect(0,hz,W,H-hz);},grainTile('grass',['rgba(255,255,255,.035)','rgba(0,0,0,.05)','rgba(140,220,120,.05)','rgba(0,40,10,.06)'],1200,11,1.4));}
function polyPath(g,pts){pts=pts.filter(p=>p.ok!==false);g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p.x,p.y):g.moveTo(p.x,p.y));g.closePath();}
function dirtTexture(g,pts){grainOver(g,()=>polyPath(g,pts),grainTile('dirt',['rgba(120,64,24,.14)','rgba(255,225,170,.12)','rgba(90,48,18,.1)'],730,23,1.3));
  /* 釘鞋痕 */const r=srand(7);g.save();polyPath(g,pts);g.clip();g.strokeStyle='rgba(95,52,20,.22)';g.lineWidth=1;
  for(const [bx,bz] of [[0,17.6],[19.4,19.4],[0,38.8],[-19.4,19.4],[-.9,0],[.9,0]])for(let i=0;i<14;i++){const p=ground(bx+(r()-.5)*2.4,bz+(r()-.5)*2.2);if(!p.ok)continue;const s=Math.max(1,p.s*.06);g.beginPath();g.arc(p.x,p.y,s,0,Math.PI);g.stroke();}g.restore();}
/* 內野草皮割草紋與草皮邊緣落差 */
function infieldGrass(g,dia){g.save();polyPath(g,dia);g.clip();for(let k=-10;k<10;k++){const c=k*2.4,band=[ground(c,0),ground(c+2.4,0),ground(c+2.4+30,30),ground(c+30,30)];poly(g,band,k%2?'rgba(255,255,255,.04)':'rgba(0,0,0,.05)');}g.restore();
  g.save();polyPath(g,dia);g.strokeStyle='rgba(20,40,20,.45)';g.lineWidth=Math.max(1.2,H/420);g.stroke();g.restore();}
/* 捕手區、打擊準備區、壘指導員區 */
function fieldMarks(g){g.strokeStyle='rgba(242,242,242,.9)';g.lineWidth=Math.max(1.1,H/320);const L=(a,b)=>{const p=ground(a[0],a[1]),q=ground(b[0],b[1]);if(!p.ok||!q.ok)return;g.beginPath();g.moveTo(p.x,p.y);g.lineTo(q.x,q.y);g.stroke();};
  L([-.55,-1],[-.55,-2.45]);L([.55,-1],[.55,-2.45]);L([-.55,-2.45],[.55,-2.45]);
  for(const s of[-1,1]){const c=[s*7.1,-4.2],pts=[];for(let i=0;i<=24;i++){const t=i/24*Math.PI*2;pts.push(ground(c[0]+.76*Math.cos(t),c[1]+.76*Math.sin(t),.01));}poly(g,pts,'rgba(200,140,80,.55)','rgba(242,242,242,.7)',1);
    /* 壘指導員區：一、三壘外側 */const b=s>0?[19.4,19.4]:[-19.4,19.4],o=[s*.707,-.707],al=[s*.707,.707],ctr=[b[0]+o[0]*5.2-al[0]*1.5,b[1]+o[1]*5.2-al[1]*1.5],P=(u,v)=>[ctr[0]+al[0]*u+o[0]*v,ctr[1]+al[1]*u+o[1]*v];
    L(P(-3,-.8),P(3,-.8));L(P(-3,-.8),P(-3,.9));L(P(3,-.8),P(3,.9));}}
/* 界外區：場邊看台前緣離邊線 12.5 m、本壘後方擋球網 */
const FS_V=12.5;
function lineP(s,u,v,y=0){return proj(s*.7071*(u+v),y,.7071*(u-v));}
function foulSeats(g){const col='#222c45';for(const s of[-1,1]){poly(g,[lineP(s,-FS_V,FS_V),lineP(s,140,FS_V),lineP(s,140,70),lineP(s,-FS_V,70)],col);}
  const zb=-FS_V*Math.SQRT2;poly(g,[proj(-60,0,zb),proj(60,0,zb),proj(60,0,-70),proj(-60,0,-70)],col);
  const r=srand(41);for(let i=0;i<900;i++){const s=r()<.5?-1:1,u=-8+r()*110,v=FS_V+1.5+r()*20,p=lineP(s,u,v);if(!p.ok||p.y>H||p.y<0)continue;const sz=Math.max(1,.28*p.s);g.fillStyle=['#c9d0dc','#b54a4a','#3b5aa8','#e0b040','#6b7a90'][(r()*5)|0];g.beginPath();g.arc(p.x,p.y-sz*.4,sz*.42,0,7);g.fill();}
  /* 場邊矮牆 */for(const s of[-1,1]){const a=[],b=[];for(let u=-FS_V;u<=110;u+=4){a.push(lineP(s,u,FS_V,0));b.push(lineP(s,u,FS_V,1.1));}poly(g,[...a,...b.reverse()],'#1d3350');}
  /* 本壘後方擋球網：沿著兩側矮牆往後收成 V 形 */
  g.strokeStyle='rgba(220,226,236,.15)';g.lineWidth=1;for(const s of[-1,1]){for(let u=-FS_V;u<=6;u+=1.5){const a=lineP(s,u,FS_V,1.1),b=lineP(s,u,FS_V,4.6);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}
    for(let y=2.3;y<=4.6;y+=1.15){const a=lineP(s,-FS_V,FS_V,y),b=lineP(s,6,FS_V,y);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}}}
function dugouts(g){for(const s of[-1,1]){const u0=14,u1=30,P=(u,v,y)=>lineP(s,u,v,y);
    poly(g,[P(u0,FS_V,-.9),P(u1,FS_V,-.9),P(u1,FS_V+3.6,-.9),P(u0,FS_V+3.6,-.9)],'#0a0e18');
    poly(g,[P(u0,FS_V+3.6,-.9),P(u1,FS_V+3.6,-.9),P(u1,FS_V+3.6,2.4),P(u0,FS_V+3.6,2.4)],'#121a2c');
    /* 球棒架、運動水桶、隊友剪影（欄杆擋住下半身） */
    {const tc=teamCol(s>0?1:0),bc='#c49a62';g.lineCap='round';for(let i=0;i<9;i++){const u=u0+1+i*.32,a=P(u,FS_V+3.45,.25),b=P(u+.12,FS_V+3.45,1.15);if(!a.ok||!b.ok)continue;g.strokeStyle=i%3?bc:'#2a2a30';g.lineWidth=Math.max(1,a.s*.06);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}
     {const c0=P(u1-2.2,FS_V+2.6,0),c1=P(u1-2.2,FS_V+2.6,.7);if(c0.ok&&c1.ok&&c0.s>.8){const w=.28*c0.s;g.fillStyle='#e0702a';g.fillRect(c0.x-w,c1.y,w*2,c0.y-c1.y);g.fillStyle='#f4f4f4';g.beginPath();g.ellipse(c1.x,c1.y,w,w*.35,0,0,7);g.fill();g.fillStyle='rgba(255,255,255,.25)';g.fillRect(c0.x-w*.7,c1.y+(c0.y-c1.y)*.2,w*.25,(c0.y-c1.y)*.6);}}
     const rr=srand(s>0?31:47);for(let i=0;i<5;i++){const u=u0+3.5+i*2.6+rr()*.8,v=FS_V+1.4+rr()*1.2,sh=P(u,v,1.22),hd=P(u,v,1.55);if(!sh.ok||!hd.ok||sh.s<.8)continue;g.fillStyle=shade(tc,-.35);g.beginPath();g.ellipse(sh.x,sh.y,.26*sh.s,.14*sh.s,0,Math.PI,0);g.lineTo(sh.x+.26*sh.s,sh.y+.2*sh.s);g.lineTo(sh.x-.26*sh.s,sh.y+.2*sh.s);g.fill();
       g.fillStyle='#c79a7a';g.beginPath();g.arc(hd.x,hd.y,.1*hd.s,0,7);g.fill();g.fillStyle=tc;g.beginPath();g.arc(hd.x,hd.y-.03*hd.s,.105*hd.s,Math.PI,0);g.fill();g.fillRect(hd.x-.02*hd.s,hd.y-.03*hd.s,.15*hd.s,.03*hd.s);}}
    poly(g,[P(u0+1.2,FS_V-2.4,0),P(u1+1.2,FS_V-2.4,0),P(u1,FS_V,0),P(u0,FS_V,0)],'rgba(0,4,12,.15)');/* 休息區在地上的斜向投影 */
    poly(g,[P(u0,FS_V,0),P(u1,FS_V,0),P(u1,FS_V,1.05),P(u0,FS_V,1.05)],'#1a2a46');
    poly(g,[P(u0-.3,FS_V+.6,2.4),P(u1+.3,FS_V+.6,2.4),P(u1+.3,FS_V+3.9,2.4),P(u0-.3,FS_V+3.9,2.4)],'#1c2a44','rgba(255,255,255,.14)',1);
    const r0=P(u0,FS_V,1.05),r1=P(u1,FS_V,1.05);if(r0.ok&&r1.ok){g.strokeStyle='rgba(200,210,225,.7)';g.lineWidth=Math.max(1,r0.s*.06);g.beginPath();g.moveTo(r0.x,r0.y);g.lineTo(r1.x,r1.y);g.stroke();}
    const m=P((u0+u1)/2,FS_V+.6,2.0);if(m.ok&&m.s>1.5){g.fillStyle='rgba(240,200,80,.85)';g.font=`700 ${Math.max(6,m.s*.9)}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillText(s>0?'HOME':'VISITOR',m.x,m.y);}}}
/* 天色：依局數烤進背景，只染牆頂以上（看台、天空） */
function bakeSky(g,wt){if(PARK.dome)return;const k=bgPhase();if(k===1)return;const pts=wt.filter(p=>p.ok&&isFinite(p.x+p.y));if(pts.length<2)return;
  g.save();g.beginPath();g.moveTo(-10,-10);g.lineTo(W+10,-10);g.lineTo(W+10,pts[pts.length-1].y);pts.slice().reverse().forEach(p=>g.lineTo(p.x,p.y));g.lineTo(-10,pts[0].y);g.closePath();g.clip();drawSkyTint(g,k);g.restore();
  /* 草皮紅土也跟著變色（淡一點），牆頂不會出現色差斷層 */g.save();g.beginPath();g.moveTo(-10,pts[0].y);pts.forEach(p=>g.lineTo(p.x,p.y));g.lineTo(W+10,pts[pts.length-1].y);g.lineTo(W+10,H+10);g.lineTo(-10,H+10);g.closePath();g.clip();g.globalAlpha=.5;drawSkyTint(g,k);g.restore();}
/* 全壘打牆細節：護墊分格、牆腳投影、標竿護網 */
function wallDetails(g){g.strokeStyle='rgba(255,255,255,.08)';g.lineWidth=1;for(let d=-45;d<=45;d+=2.5){const t=d*Math.PI/180,r=wallDist(d)-.05,a=proj(r*Math.sin(t),.25,r*Math.cos(t)),b=proj(r*Math.sin(t),wallH(d)-.15,r*Math.cos(t));if(!a.ok||!b.ok)continue;g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}
  poly(g,[...arcPts(d=>wallDist(d)-1.3,0,-45,45),...arcPts(wallDist,0,-45,45).reverse()],'rgba(40,20,8,.28)');
  for(const s of[-1,1]){const pl=PARK.l*Math.SQRT1_2,base=[s*pl,pl],toF=[-s*.707,.0],P=(u,y)=>proj(base[0]+toF[0]*u*1.6,y,base[1]+toF[1]*u*1.6+u*.0);
    const y0=(s<0&&PARK.mon?9:3)+.2;g.strokeStyle='rgba(225,230,240,.22)';g.lineWidth=1;for(let i=0;i<=6;i++){const a=P(i/6,y0),b=P(i/6,15);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}
    for(let y=y0;y<=15;y+=1.4){const a=P(0,y),b=P(1,y);if(a.ok&&b.ok){g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}}}
/* 看台走道 */
function aisles(g,skip){g.strokeStyle='rgba(10,14,26,.75)';[[1,3.2,30,16],[34,19,66,40]].forEach(([r0,y0,r1,y1])=>{for(let d=-84;d<=84;d+=10.5){if(skip&&skip(d))continue;const t=d*Math.PI/180,a=proj((wallDist(d)+r0)*Math.sin(t),y0,(wallDist(d)+r0)*Math.cos(t)),b=proj((wallDist(d)+r1)*Math.sin(t),y1,(wallDist(d)+r1)*Math.cos(t));if(!a.ok||!b.ok)continue;g.lineWidth=Math.max(1,a.s*.9);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}});}
/* 遠景：城市大樓（標準）、海灣與吊車大橋（海風） */
function farScenery(g){
  {const cz=fenceDist(0)+3,bk=[proj(-900,0,cz),proj(900,0,cz),proj(900,0,6000),proj(-900,0,6000)];if(bk.every(p=>p.ok)){const gr=g.createLinearGradient(0,bk[2].y-H*.4,0,bk[0].y);gr.addColorStop(0,'#080d22');gr.addColorStop(1,'#101a34');poly(g,bk,gr);}}
  if(PARK.key==='std'||!PARK.key){const r=srand(91);for(let i=0;i<40;i++){const x=-420+i*21+r()*8,w=12+r()*14,h=60+r()*120,z=520;const a=proj(x,0,z),b=proj(x+w,h,z);if(!a.ok||!b.ok)continue;g.fillStyle=i%3?'#0c1226':'#0f1730';g.fillRect(a.x,b.y,b.x-a.x,a.y-b.y);
      const n=Math.floor((a.y-b.y)/5);g.fillStyle='rgba(255,214,140,.5)';for(let k=0;k<n;k++){if(r()<.75)continue;g.fillRect(a.x+r()*(b.x-a.x-1),b.y+k*5,Math.max(1,(b.x-a.x)*.08),1.2);}}}
  if(PARK.wind){const cz=fenceDist(0)+12,sea=[proj(-900,0,cz),proj(900,0,cz),proj(900,0,4000),proj(-900,0,4000)];if(sea.every(p=>p.ok)){const gr=g.createLinearGradient(0,sea[2].y,0,sea[0].y);gr.addColorStop(0,'#0b1a3c');gr.addColorStop(1,'#06102a');poly(g,sea,gr);
      const r=srand(5);g.strokeStyle='rgba(190,215,255,.32)';for(let i=0;i<90;i++){const z=cz+40+Math.pow(r(),2)*1500,x=(r()-.5)*600,a=proj(x,0,z),b=proj(x+6+r()*14,0,z);if(a.ok&&b.ok){g.lineWidth=1;g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}}}
    const sil='#22325a';/* 大橋 */const by=24,bz=900;const d0=proj(-380,by,bz),d1=proj(60,by,bz);if(d0.ok&&d1.ok){g.strokeStyle=sil;g.lineWidth=Math.max(2,d0.s*2.5);g.beginPath();g.moveTo(d0.x,d0.y);g.lineTo(d1.x,d1.y);g.stroke();
      for(const tx of[-260,-60]){const a=proj(tx,0,bz),b=proj(tx,95,bz);g.lineWidth=Math.max(2,a.s*3);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();g.lineWidth=1;for(let k=1;k<=6;k++){const c1=proj(tx-k*18,by,bz),c2=proj(tx+k*18,by,bz);g.beginPath();g.moveTo(b.x,b.y);g.lineTo(c1.x,c1.y);g.moveTo(b.x,b.y);g.lineTo(c2.x,c2.y);g.stroke();}
        g.fillStyle='#ff4040';g.beginPath();g.arc(b.x,b.y,2,0,7);g.fill();}}
    /* 港灣吊車 */for(const cx of[180,240]){const z=700,a=proj(cx,0,z),b=proj(cx,70,z),c=proj(cx-60,70,z),d=proj(cx+25,70,z);if(!a.ok)continue;g.strokeStyle=sil;g.lineWidth=Math.max(2,a.s*2);g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.moveTo(c.x,c.y);g.lineTo(d.x,d.y);g.stroke();g.fillStyle='#ff4040';g.beginPath();g.arc(b.x,b.y,1.8,0,7);g.fill();}}}
/* 外野割草紋：各球場不同風格（標準＝放射狀、復古短牆＝斜格紋、巨蛋＝平行條紋、海風＝棋盤格），都從內野紅土下方開始，不會在二壘後方斷一截 */
function mowing(g){const k=PARK.key||'std',L='rgba(255,255,255,.045)',D='rgba(0,0,0,.05)';
  if(k==='std'){for(let a=-48,i=0;a<48;a+=6,i++){if(i%2)continue;const p=[...arcPts(()=>20,0,a,a+6,2),...arcPts(()=>128,0,a,a+6,2).reverse()];poly(g,p,L);}for(let r=24,i=0;r<128;r+=9,i++){if(i%2)continue;poly(g,[...arcPts(()=>r,0,-50,50,2),...arcPts(()=>r+9,0,-50,50,2).reverse()],D);}}
  else if(k==='short'){for(let c=-150,i=0;c<150;c+=7,i++){if(i%2)continue;poly(g,[ground(c,20),ground(c+7,20),ground(c+7+110,130),ground(c+110,130)],L);poly(g,[ground(-c,20),ground(-c-7,20),ground(-c-7-110,130),ground(-c-110,130)],D);}}
  else if(k==='dome'){for(let z=20,i=0;z<128;z+=5,i++){if(i%2)continue;poly(g,[ground(-90,z),ground(90,z),ground(90,z+5),ground(-90,z+5)],L);}}
  else{for(let z=20,i=0;z<122;z+=6,i++){if(i%2)continue;poly(g,[ground(-90,z),ground(90,z),ground(90,z+6),ground(-90,z+6)],L);}for(let x=-60,i=0;x<60;x+=6,i++){if(i%2)continue;poly(g,[ground(x,20),ground(x+6,20),ground(x+6,125),ground(x,125)],D);}}}
/* 巨蛋：立體桁架與吸頂聚光燈 */
function domeRoof(g,hz){/* 交叉桁架：兩組斜向主樑交錯，主樑較粗 */g.save();for(const dir of[-1,1])for(let i=-16;i<=16;i++){g.strokeStyle=i%4===0?'rgba(190,205,235,.16)':'rgba(190,205,235,.06)';g.lineWidth=i%4===0?2:1;g.beginPath();g.moveTo(W/2+i*W*.06,-H*.05);g.quadraticCurveTo(W/2+(i+dir*6)*W*.06,hz*.45,W/2+(i+dir*10)*W*.06,hz);g.stroke();}g.restore();
  g.strokeStyle='rgba(200,215,240,.08)';g.lineWidth=1;for(let i=-14;i<=14;i++){g.beginPath();g.moveTo(W/2+i*W*.02,-H*.2);g.quadraticCurveTo(W/2+i*W*.09,hz*.4,W/2+i*W*.16,hz*.95);g.stroke();}
  for(let k=0;k<10;k++){const y=hz*(.08+k*.085);g.beginPath();g.ellipse(W/2,-H*.25,W*(.25+k*.09),y+H*.25,0,0,Math.PI);g.stroke();}
  for(let k=0;k<3;k++)for(let i=0;i<9;i++){const x=W*(.1+i*.1),y=hz*(.12+k*.18),r=Math.max(2,W/260*(1+k*.3));const gr=g.createRadialGradient(x,y,0,x,y,r*9);gr.addColorStop(0,'rgba(255,252,235,.6)');gr.addColorStop(.3,'rgba(255,248,220,.18)');gr.addColorStop(1,'rgba(255,252,235,0)');g.fillStyle=gr;g.fillRect(x-r*9,y-r*9,r*18,r*18);g.fillStyle='#fffdf2';g.beginPath();g.arc(x,y,r,0,7);g.fill();}}
/* 地平線薄霧：拉開前中遠景 */
function horizonHaze(g){const t=proj(0,wallH(0),fenceDist(0));if(!t.ok)return;const y=t.y,h=H*.14,gr=g.createLinearGradient(0,y-h,0,y+h*.5);gr.addColorStop(0,'rgba(30,50,95,0)');gr.addColorStop(.6,'rgba(30,50,95,.18)');gr.addColorStop(1,'rgba(30,50,95,0)');g.fillStyle=gr;g.fillRect(0,y-h,W,h*1.5);}

/* ---------- 每幀：環場 LED、海鷗、球落地噴土、擊球氣浪 ---------- */
const LEDG=new Map();
function drawLED(g){if(!G||!G.teams)return;const key=CV;{const c0=LEDG.get(key);if(c0&&(c0.W!==W||c0.H!==H))LEDG.delete(key);}/* 視窗縮放或旋轉後重算 */if(!LEDG.has(key)||LEDG.get(key).park!==PARK){const Q=[];for(let d=-88;d<88;d+=3){if(!PARK.dome&&!PARK.mon&&Math.abs(d+1.5)<(PARK.wind?14:9))continue;Q.push({d,q:[0,1].map(k=>{const t=(d+k*3)*Math.PI/180;return [proj((wallDist(d+k*3)+30.5)*Math.sin(t),16.4,(wallDist(d+k*3)+30.5)*Math.cos(t)),proj((wallDist(d+k*3)+33.5)*Math.sin(t),18.6,(wallDist(d+k*3)+33.5)*Math.cos(t))];})});}LEDG.set(key,{park:PARK,Q,W,H});}const c0=G.teams[1].def.color,c1=G.teams[0].def.color,flash=(G.homeFlash>0||G.flash>0)&&Math.sin(G.clock*14)>-.2,gold='#f5c518',T=G.clock;
  for(const {d,q} of LEDG.get(key).Q){
    if(!q[0][0].ok||!q[1][1].ok)continue;const ph=Math.floor((d+90+T*40)/9)%3,col=flash?(ph===1?gold:G.homeFlash>0?c0:'#ffffff'):(ph===0?c0:ph===1?c1:'#1d2a48');
    g.globalAlpha=flash?.9:.55;g.fillStyle=col;g.beginPath();g.moveTo(q[0][0].x,q[0][0].y);g.lineTo(q[1][0].x,q[1][0].y);g.lineTo(q[1][1].x,q[1][1].y);g.lineTo(q[0][1].x,q[0][1].y);g.closePath();g.fill();}g.globalAlpha=1;}
/* 海風球場：大橋塔頂兩顆紅色警示燈慢慢閃、海面隨時間移動的銀白波光 */
function drawSeaFX(g){if(!PARK.wind||!G)return;const T=G.clock;
  [-260,-60].forEach((tx,i)=>{const b=proj(tx,95,900);if(!b.ok||b.x<-20||b.x>W+20)return;const a=Math.max(0,Math.sin(T*1.6+i*2.1));if(a<.02)return;const R=4+8*a,gr=g.createRadialGradient(b.x,b.y,0,b.x,b.y,R);gr.addColorStop(0,`rgba(255,70,60,${.85*a})`);gr.addColorStop(1,'rgba(255,70,60,0)');g.fillStyle=gr;g.fillRect(b.x-R,b.y-R,R*2,R*2);g.fillStyle=`rgba(255,180,170,${a})`;g.beginPath();g.arc(b.x,b.y,1.6,0,7);g.fill();});
  const cz=fenceDist(0)+12;g.save();g.lineCap='round';for(let i=0;i<26;i++){const z=cz+60+((i*137)%820),x=((i*97)%560)-280+((T*(1.5+i%3*.6)*(i%2?1:-1))%40),a=proj(x,0,z),b=proj(x+5+(i%4)*3,0,z);if(!a.ok||!b.ok||a.y<0||a.y>H)continue;const al=.08+.14*Math.max(0,Math.sin(T*1.3+i*.9));g.strokeStyle=`rgba(225,235,250,${al})`;g.lineWidth=1;g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}g.restore();}
/* 打擊準備區的下一棒：簡化剪影＋慢慢揮棒熱身（依距離縮放，太小就不畫） */
function drawOnDeck(g){if(!G||!G.teams||isDerby()||G.pchal||G.state==='banner')return;if(G.hit&&!G.hit.foul&&G.hit.type==='HR')return;let od;try{od=onDeck();}catch(e){return;}if(!od)return;
  const sd=batSide()==='R'?-1:1,X=sd*7.1,Z=-4.2,f=proj(X,0,Z),hd=proj(X,1.72,Z);if(!f.ok||!hd.ok||f.s<2.2||f.x<-40||f.x>W+40||f.y<0||hd.y>H)return;
  const s2=f.s,col=bat().def.color,ph=Math.sin(G.clock*2.3+.7),k=(ph+1)/2;g.save();g.lineCap='round';
  g.fillStyle='rgba(6,10,24,.3)';g.beginPath();g.ellipse(f.x,f.y,.45*s2,.12*s2,0,0,7);g.fill();
  const hip={x:f.x,y:f.y-.92*s2},nk={x:f.x+.04*s2*sd,y:f.y-1.45*s2};g.strokeStyle='#d9dde6';g.lineWidth=Math.max(1.5,.15*s2);g.beginPath();g.moveTo(f.x-.18*s2,f.y);g.lineTo(hip.x-.06*s2,hip.y);g.moveTo(f.x+.2*s2,f.y);g.lineTo(hip.x+.06*s2,hip.y);g.stroke();
  g.strokeStyle=col;g.lineWidth=Math.max(2,.34*s2);g.beginPath();g.moveTo(hip.x,hip.y);g.lineTo(nk.x,nk.y);g.stroke();
  const hand={x:nk.x-sd*lerp(-.35,.25,k)*s2,y:nk.y+lerp(.05,.25,k)*s2},an=lerp(-2.2,.4,k)*sd,tip={x:hand.x+Math.cos(an-Math.PI/2)*.85*s2*sd,y:hand.y+Math.sin(an-Math.PI/2)*.85*s2};
  g.strokeStyle=col;g.lineWidth=Math.max(1.2,.11*s2);g.beginPath();g.moveTo(nk.x,nk.y+.05*s2);g.lineTo(hand.x,hand.y);g.stroke();
  g.strokeStyle='#c49a62';g.lineWidth=Math.max(1,.06*s2);g.beginPath();g.moveTo(hand.x,hand.y);g.lineTo(tip.x,tip.y);g.stroke();
  g.fillStyle=shade(col,-.25);g.beginPath();g.arc(hd.x,hd.y,Math.max(1.5,.13*s2),0,7);g.fill();g.restore();}
function drawGulls(g){if(!PARK.wind||!G)return;const T=G.clock;for(let i=0;i<2;i++){const cyc=(T*.04+i*.5)%1;if(cyc>.35)continue;const x=lerp(-160,160,cyc/.35)*(i?-1:1),p=proj(x,55+i*8,fenceDist(0)+120+i*40);if(!p.ok)continue;const s=Math.max(3,p.s*2.2),fl=Math.sin(T*9+i)*s*.35;
  g.strokeStyle='rgba(225,232,245,.85)';g.lineWidth=1.3;g.beginPath();g.moveTo(p.x-s,p.y-fl);g.quadraticCurveTo(p.x-s*.4,p.y-s*.5,p.x,p.y);g.quadraticCurveTo(p.x+s*.4,p.y-s*.5,p.x+s,p.y-fl);g.stroke();}}
/* 落地噴土：用世界座標存，畫的時候才投影（換鏡頭也不會錯位） */
function burst(x,z,col,n,up=1){if(!G||G.fx.length>260)return;for(let i=0;i<n;i++)G.fx.push({w:true,wx:x+rnd(-.15,.15),wy:.02,wz:z+rnd(-.15,.15),vx:rnd(-1.4,1.4),vy:rnd(1.2,2.8)*up,vz:rnd(-1.4,1.4),t:0,life:rnd(.4,.75),c:col,rm:rnd(.016,.036)});}
function isClay(x,z){const d=Math.hypot(x,z);return d<9||Math.hypot(x,z-18.4)<3.2||(d>24&&d<42&&Math.abs(Math.atan2(x,z))<.8)||d>wallDist(Math.atan2(x,z)*180/Math.PI)-4.5;}
function ballFx(h,b){if(!h||h.foul||!b||b.hidden)return;const py=h._pby;h._pby=b.y;
  if(py!=null&&py>.14&&b.y<=.14&&simTime(h)>.15){burst(b.x,b.z,isClay(b.x,b.z)?'rgba(206,150,92,.9)':'rgba(120,190,110,.85)',h.ground?6:12);}
  if(h.wall&&!h._wfx&&simTime(h)>=h.T-.02){h._wfx=true;const t=(h.sp||0)*Math.PI/180,r=wallDist(h.sp||0)-.3,wx=r*Math.sin(t),wz=r*Math.cos(t),wy=h.hW||1.5;for(let i=0;i<16;i++)G.fx.push({w:true,wx:wx+rnd(-.3,.3),wy:wy+rnd(-.3,.3),wz,vx:rnd(-1.5,1.5),vy:rnd(-.5,1.8),vz:-rnd(.5,2),t:0,life:rnd(.45,.8),c:'rgba(235,240,250,.75)',rm:rnd(.06,.12)});G.shake=Math.max(G.shake||0,.15);}}

/* 綠色怪物上的手翻計分板：真的跟比賽的每局得分走 */
function drawMonsterBoard(g){if(!PARK.mon||!G||!G.line||isDerby())return;const N=9,inn=G.inning,off=Math.max(0,inn-N);
  for(let row=0;row<2;row++)for(let i=0;i<N;i++){const d=-41+i*2.75,t=d*Math.PI/180,t2=(d+2.2)*Math.PI/180,R2=wallDist(d)-.08,y0=7.6-row*2.2,a=proj(R2*Math.sin(t),y0,R2*Math.cos(t)),b=proj(R2*Math.sin(t2),y0-1.8,R2*Math.cos(t2));if(!a.ok||!b.ok)continue;
    const x0=Math.min(a.x,b.x),w=Math.abs(b.x-a.x),hh=b.y-a.y;g.fillStyle='#163423';g.fillRect(x0,a.y,w,hh);
    /* 內凹立體框：上、左邊緣陰影，下、右邊緣受光 */if(hh>3){const e=Math.max(1,hh*.08);g.fillStyle='rgba(0,0,0,.45)';g.fillRect(x0,a.y,w,e);g.fillRect(x0,a.y,e,hh);g.fillStyle='rgba(180,220,190,.18)';g.fillRect(x0,a.y+hh-e*.7,w,e*.7);g.fillRect(x0+w-e*.7,a.y,e*.7,hh);}const ii=i+off,D=disp();let v=G.line[row]&&G.line[row][ii];/* 跑者還沒回本壘前不先翻牌 */if(v!=null&&row===G.half&&ii===G.inning-1)v-=G.score[row]-D.score[row];const show=ii<inn-1||(ii===inn-1&&(row===0||G.half===1));
    if(v!=null&&show&&hh>4){g.fillStyle='#eef2ee';g.font=`700 ${hh*.78}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillText(String(v),x0+w/2,a.y+hh/2+.5);}}
  for(let row=0;row<2;row++){const d=-45+1.4,t=d*Math.PI/180,R2=wallDist(d)-.08,p=proj(R2*Math.sin(t),6.7-row*2.2,R2*Math.cos(t));if(p.ok&&p.s>1){g.fillStyle='#f5c518';g.font=`700 ${Math.max(6,p.s*1.2)}px ${NUM}`;g.textAlign='center';g.textBaseline='middle';g.fillText(G.teams[row].def.abbr.slice(0,3),p.x,p.y);}}}

/* ================= 傳球系統：出手瞬間最快、依距離算弧度、外野長傳一個彈跳、接球音效與手套回饋 ================= */
const TV_IN=40,TV_OF=36,THIRD={x:-19.0,z:19.8};
SND.glove=function(v=1){this.noise(.06,700,1,.55*v,'lowpass');this.noise(.025,2600,2,.18*v);this.tone(120,.05,.18*v);};
const COVER_KEY={1:'1B',2:null,3:'3B',4:'C'};
/* 中繼傳球的接球者：本壘＝捕手、三壘＝三壘手、二壘／中繼點＝中線野手（避開撿球的人） */
function relayCoverK(h){const bi=baseIdx(h.relay.to),pk=G.fielders[h.fi]&&G.fielders[h.fi].k;if(bi===4)return pk==='C'?'P':'C';if(bi===3)return pk==='3B'?'SS':'3B';let k=h.sp<0?'SS':'2B';if(k===pk)k=k==='SS'?'2B':'SS';return k;}
/* 外野失誤回傳二壘時，提前跑到二壘補位的中線野手（不是撿球的人） */
function errCoverK(h){const ep=errPlan(h);if(baseIdx(ep.seg.b)!==2)return null;const hk=G.fielders[h.fi]&&G.fielders[h.fi].k;let k=h.sp<0?'SS':'2B';if(k===ep.pk||k===hk)k=k==='SS'?'2B':'SS';if(k===ep.pk||k===hk)return null;return k;}
function baseIdx(p){for(let i=1;i<=4;i++){const b=BASES[i];if(Math.hypot(p.x-b[0],p.z-b[1])<2.5)return i;}return 0;}
/* 每一段傳球：起點、終點、開始處理球的時間 t0、球到的時間 t1；可見飛行段 ts→t1 用職棒球速 */
function thrSegs(h){const S=[];if(!h||h.foul||!h.simEnd)return S;
  if(h.ground&&h.throw&&!h.throw.self&&h.type!=='E'){S.push({a:h.L,b:h.throw.to,t0:h.throw.t0,t1:h.throw.t1,first:true});
    if(h.throw.to2)S.push({a:h.throw.to,b:h.throw.to2,t0:h.throw.t1+.12,t1:h.throw.t2});}
  if(h.P2&&h.relay&&h.relay.to)S.push({a:h.P2,b:h.relay.to,t0:h.relay.t0,t1:h.relay.t1,first:true,of:true,kind:'relay'});
  if(h.tagThr)S.push({a:h.L,b:h.tagThr.to,t0:h.tagThr.t0,t1:h.tagThr.t1,first:true,of:true,tag:true});
  if(h.type==='E'&&h.L){const ep=errPlan(h);/* 投手撿到球、目標是投手丘：直接拿著球，不建立自己傳自己 */if(!(ep.pk==='P'&&Math.hypot(ep.seg.b.x,ep.seg.b.z-18.2)<2.5))S.push({...ep.seg,first:true,thK:ep.pk,of:!h.ground,kind:'err'});}
  S.forEach((s,i)=>{s.i=i;s.d=Math.hypot(s.b.x-s.a.x,s.b.z-s.a.z);const V=s.tag?TV_TAG:s.of?TV_OF:TV_IN;s.fl=clamp(s.d/V,.12,Math.max(.12,s.t1-s.t0-.05));s.ts=s.t1-s.fl;s.hop=!!s.of&&s.d>55;});
  return S;}
function segReceiver(h,s){h._rc=h._rc||{};if(h._rc[s.i]!=null)return G.fielders[h._rc[s.i]];const bi=baseIdx(s.b);const p1=h.throw&&h.throw.to2&&!s.first&&G.fielders[h.fi]&&G.fielders[h.fi].k==='1B';let k=bi===1?(h.throw&&h.throw.cover==='P'&&s.first?'P':p1?'P':'1B'):COVER_KEY[bi];
  if(s.kind==='relay')k=relayCoverK(h);else if(s.kind==='err'&&bi===2)k=errCoverK(h);else if(bi===2&&s.first&&h.ground&&(h.type==='DP'||h.type==='FC')){const c=h.sp<0?'2B':'SS';if(G.fielders[h.fi]&&G.fielders[h.fi].k!==c)k=c;}let f=k?G.fielders.find(q=>q.k===k):null;
  if(!f){let bd=1e9;G.fielders.forEach(q=>{if(q===segThrower(h,s))return;const d=Math.hypot(q.x-s.b.x,q.z-s.b.z);if(d<bd){bd=d;f=q;}});}
  h._rc[s.i]=G.fielders.indexOf(f);return f;}
function segThrower(h,s){if(s.thK)return G.fielders.find(q=>q.k===s.thK);if(s.first)return G.fielders[h.fi];const S=thrSegs(h);return segReceiver(h,S[s.i-1]);}
function gloveOf(f){return f?{x:f.x+.22,y:1.15,z:f.z-.05,held:true}:null;}
/* 球的飛行：1-(1-u)^1.18 讓出手瞬間最快；長傳在 75% 處落地彈一下 */
const HOP_U=1-Math.pow(.25,1/1.18);
function flightPos(s,a,u){const sp=1-Math.pow(1-u,1.18),x=lerp(a.x,s.b.x,sp),z=lerp(a.z,s.b.z,sp);let y;
  if(s.hop){if(sp<.75){const q=sp/.75,hg=clamp(s.d*.03,1,2.6);y=lerp(1.75,0,q)+4*hg*q*(1-q);}else{const q=(sp-.75)/.25;y=lerp(0,1.25,q)+4*.35*q*(1-q);}}
  else{const hg=s.of?clamp(s.d*.035,.6,2.5):clamp(s.d*.02,.15,.85);y=lerp(1.7,1.3,sp)+4*hg*sp*(1-sp);}
  return {x,y,z};}
/* 若球目前處於傳球流程，回傳球的位置；mode: hold／fly／glove */
/* 飛行終點對準接球者當下的手套，u＝1 時剛好在手套裡 */
function flyToGlove(s,a,u,g){if(!g)return flightPos(s,a,u);const p=flightPos({...s,b:{x:g.x,z:g.z}},a,u),sp=1-Math.pow(1-clamp(u,0,1),1.18);p.y+=(g.y-(s.hop?1.25:1.3))*sp;return p;}
function throwBall(h,t){const S=thrSegs(h);if(!S.length||t<S[0].t0)return null;let s=null;for(const q of S)if(t>=q.t0)s=q;
  if(t>=s.t1){const rc=segReceiver(h,s),g=gloveOf(rc)||{x:s.b.x,y:1.15,z:s.b.z};return {...g,mode:'glove',seg:s};}
  const th=segThrower(h,s);
  if(t<s.ts){const g=gloveOf(th)||{x:s.a.x,y:1.15,z:s.a.z},k=clamp((t-(s.ts-.28))/.28,0,1);return {x:g.x-k*.15,y:g.y+k*.55,z:g.z-k*.2,mode:'hold',seg:s};}
  const a=th?{x:th.x+.07,z:th.z-.25}:s.a,g=gloveOf(segReceiver(h,s));return {...flyToGlove(s,a,(t-s.ts)/s.fl,g),mode:'fly',seg:g?{...s,b:{x:g.x,z:g.z}}:s,a};}
/* 速度尾跡：4~6 節，由粗到細、由白轉透明 */
function drawThrowTrail(g,h,t,tb){const s=tb.seg,n=5,pts=[];for(let i=0;i<=n;i++){const tt=t-i*.022;if(tt<s.ts)break;pts.push(proj(...(()=>{const p=flightPos(s,tb.a,(tt-s.ts)/s.fl);return [p.x,p.y,p.z];})()));}
  if(pts.length<2)return;g.save();g.lineCap='round';for(let i=1;i<pts.length;i++){const a=pts[i-1],b=pts[i];if(!a.ok||!b.ok)continue;const k=i/pts.length;g.strokeStyle=`rgba(255,255,255,${.75*(1-k)})`;g.lineWidth=Math.max(.6,BR*a.s*2.1*(1-k*.8));g.beginPath();g.moveTo(a.x,a.y);g.lineTo(b.x,b.y);g.stroke();}g.restore();}
/* 盜壘／牽制的傳球（從捕手實際位置或投手丘出手） */
function stealThrow(){const sa=G.stealAnim;if(!sa||sa.t<.42)return null;const b=BASES[sa.to+1],s={a:{x:.1,z:-1.0},b:{x:b[0],z:b[1]},d:Math.hypot(b[0]-.1,b[1]+1)},u=clamp((sa.t-.42)/.6,0,1);s.ts=.42;s.fl=.6;s.of=false;
  const rc=G.fielders.find(q=>q.k===(sa.to===1?'SS':'3B')),g=gloveOf(rc);if(u>=1)return {...(g||{x:b[0],y:1.1,z:b[1]}),mode:'glove'};return {...flyToGlove(s,s.a,u,g),mode:'fly',seg:g?{...s,b:{x:g.x,z:g.z}}:s,a:s.a,u};}
function pickThrow(){const pa=G.pickAnim;if(!pa||pa.t<.18||pa.kind==='balk')return null;/* 投手犯規：沒有傳球 */const b=BASES[pa.base+1],s={a:{x:0,z:18},b:{x:b[0],z:b[1]},of:false},u=clamp((pa.t-.18)/.5,0,1);s.d=Math.hypot(b[0],b[1]-18);s.ts=.18;s.fl=.5;
  /* 暴傳：球飛過壘包，落在後方草皮或界外，再滾一段 */if(pa.kind==='err'){const dx=b[0],dz=b[1]-18,L=Math.hypot(dx,dz)||1,ux=dx/L,uz=dz/L,end={x:b[0]+ux*9,z:b[1]+uz*9};s.b=end;s.d=Math.hypot(end.x,end.z-18);s.fl=.6;const u2=clamp((pa.t-.18)/.6,0,1);
    if(u2>=1){const k=1-Math.pow(1-clamp((pa.t-.78)/.6,0,1),2);return {x:end.x+ux*5*k,y:.06,z:end.z+uz*5*k};}return {...flightPos(s,s.a,u2),mode:'fly',seg:s,a:s.a,u:u2};}
  const rc=G.fielders.find(q=>q.k===(pa.base===0?'1B':pa.base===1?'SS':'3B')),g=gloveOf(rc);if(u>=1)return {...(g||{x:b[0],y:1.1,z:b[1]}),mode:'glove'};return {...flyToGlove(s,s.a,u,g),mode:'fly',seg:g?{...s,b:{x:g.x,z:g.z}}:s,a:s.a,u};}
/* 接球事件（在 update 裡推進）：手套聲、收縮白環、彈跳噴土 */
function catchRing(x,y,z){(G.rings=G.rings||[]).push({x,y,z,age:0});}
function playEvents(h,dt){if(!h||h.foul||!h.simEnd||G.cam==='replay')return;const t=simTime(h),p=h._evT??-1;h._evT=t;if(t<=p)return;const cross=te=>p<te&&t>=te;
  const caught=['FO','LO','PO','SF'].includes(h.type)||(h.type==='DP'&&!h.ground);
  if(!h.ground&&caught&&cross(h.T)){const f=G.fielders[h.fi],g=gloveOf(f);SND.glove(1);if(g)catchRing(g.x,g.y+.3,g.z);}
  if(h.ground&&cross(h.T)&&h.type!=='E'){const f=G.fielders[h.fi],g=gloveOf(f);SND.glove(.6);if(g)catchRing(g.x,.5,g.z);}
  if(h.P2&&h.tF<90&&cross(h.tF)){const f=G.fielders[h.fi];SND.glove(.5);}
  thrSegs(h).forEach(s=>{if(cross(s.t1)){const rc=segReceiver(h,s),g=gloveOf(rc)||{x:s.b.x,y:1.2,z:s.b.z};SND.glove(1);catchRing(g.x,g.y,g.z);}
    if(s.hop&&cross(s.ts+HOP_U*s.fl)){const x=lerp(s.a.x,s.b.x,.75),z=lerp(s.a.z,s.b.z,.75);burst(x,z,isClay(x,z)?'rgba(206,150,92,.9)':'rgba(120,190,110,.85)',8);}});
  ballFx(h,hitBallPos(h));}
function animEvents(){const sa=G.stealAnim;if(sa){const p=sa._p??0;if(p<1.02&&sa.t>=1.02){SND.glove(1);const b=BASES[sa.to+1];catchRing(b[0],1.1,b[1]);}sa._p=sa.t;}
  const pa=G.pickAnim;if(pa){const p=pa._p??0;if(p<.68&&pa.t>=.68&&(pa.kind||'normal')==='normal'){SND.glove(.9);const b=BASES[pa.base+1];catchRing(b[0],1.1,b[1]);}pa._p=pa.t;}}
function tickRings(dt){if(!G.rings)return;G.rings.forEach(r=>r.age+=dt);G.rings=G.rings.filter(r=>r.age<.14);}
function drawRings(g){(G.rings||[]).forEach(r=>{const p=proj(r.x,r.y,r.z);if(!p.ok)return;const k=r.age/.12;g.strokeStyle=`rgba(255,255,255,${.9*(1-k)})`;g.lineWidth=1.6;g.beginPath();g.arc(p.x,p.y,Math.max(3,p.s*.9)*(1.6-k*1.1),0,7);g.stroke();});}
/* 打者姿勢的過渡量（短打擺棒、出打擊區踏步）在 update 裡推進，不放在 render */
function batterStateTick(dt){const sw=G.swing,bunting=(G.bunt&&humanBatting()&&!(sw&&!sw.bunt))||!!(sw&&sw.bunt);
  if(sw&&!sw.bunt)G.buntK=0;else G.buntK=clamp((G.buntK||0)+(bunting?1:-1)*dt/.15,0,1);
  const stepT=G.state==='result'&&!G.hit&&!G.abOver&&(G.resAge||0)>.35;G.stepK=clamp((G.stepK||0)+(stepT?1:-1)*dt/.35,0,1);}

/* 守備失誤的後續：球停下的位置、誰去撿、撿到後回傳（內野回傳投手丘、外野回傳二壘）；傳球失誤是真的傳偏 */
function errPlan(h){if(h._ep)return h._ep;const u={x:Math.sin(h.sp*Math.PI/180),z:Math.cos(h.sp*Math.PI/180)},f=G.fielders[h.fi],ep={pk:f?f.k:'SS'};
  if(h.ground&&h.e2){ep.wild={t0:h.T+.3,t1:h.T+.85,a:h.L,b:{x:FIRST.x+3.5,z:FIRST.z-4}};ep.rest={x:FIRST.x+8,z:FIRST.z-9};ep.rT=h.T+1.6;ep.pk='1B';}
  else if(h.ground){ep.rest={x:h.L.x+u.x*6,z:h.L.z+u.z*6};ep.rT=h.T+.7;}
  else{ep.rest={x:h.L.x+u.x*4,z:h.L.z+u.z*4};ep.rT=h.T+.8;}
  ep.tPick=ep.rT+(h.ground&&h.e2?.9:.55);const deep=Math.hypot(ep.rest.x,ep.rest.z)>45,tg=deep?{x:0,z:38.8}:{x:0,z:18.2},d=Math.hypot(tg.x-ep.rest.x,tg.z-ep.rest.z);
  ep.seg={a:ep.rest,b:tg,t0:ep.tPick,t1:ep.tPick+.3+d/(deep?TV_OF:TV_IN)};return h._ep=ep;}
/* 打擊練習結束畫面（Esc） */
function bpEnd(){if(!G||!isDerby()||!G.derby.bp)return;const S=G.derby.st,was=G.paused;G.paused=true;
  showOverlay(`<div class="panel" style="max-width:460px;text-align:center"><h1>打擊練習</h1><p class="tag">共 ${S.n} 球｜出棒 ${S.sw||0}｜擊中 ${S.ct||0}｜強勁擊球 ${S.hard||0}｜全壘打 ${S.hr||0}</p>
  <div class="row" style="justify-content:center;gap:8px"><button class="go" id="bpgo">繼續練習</button><button class="opt" id="bpre">重新開始</button><button class="opt sec" id="bpmenu">回主選單</button></div></div>`);
  $('#bpgo').onclick=()=>{G.paused=was;hideOverlay();updateControls();};$('#bpre').onclick=()=>{const c={...G.cfg};hideOverlay();newGame(c);};$('#bpmenu').onclick=()=>{G=null;showMenu(false);updateControls();};}
/* Esc：先關掉最上層的視窗 */
function escClose(){const ov=$('#overlay');if(!ov.classList.contains('show'))return false;if(G&&G.boxOpen){closeBox();return true;}
  const b=ov.querySelector('#pcl,#bcl,#rcl,#resume,#bpgo');if(b){b.click();return true;}return false;}

/* ================= 球星姿勢資料表（投手出手風格／打者站姿、蓄力、招牌動作） ================= */
/* 收尾：知名的甩下投手丘／跳步／回守備；其餘依名字固定抽一種 */
const FIN_ASSIGN={'Randy Johnson':'falloff','Chris Sale':'falloff','Pedro Martínez':'falloff','Josh Hader':'falloff','Garrett Crochet':'falloff','曾峻岳':'falloff','郭泓志':'falloff',
 'Tim Lincecum':'hop','Mason Miller':'hop','藤川球兒':'hop','佐佐木朗希':'hop','平良海馬':'hop','徐若熙':'hop',
 'Clayton Kershaw':'square','王建民':'square','Logan Webb':'square','黑田博樹':'square','潘威倫':'square','村上頌樹':'square','黃子鵬':'square'};
const PIT_STYLE={};for(const n in XL_P){const X=XL_P[n];PIT_STYLE[n]={style:X.f||undefined,prep:X.p||undefined,fin:FIN_ASSIGN[n]};}PIT_STYLE['Mariano Rivera'].sig='rivera';
const BAT_STYLE={
  '陳傑憲':{stance: 'classic', load: 'toe'},
  '江坤宇':{stance: 'compact', load: 'nostride'},
  '林立':{stance: 'open', load: 'bigkick'},
  '吉力吉撈·鞏冠':{stance: 'open', load: 'bigkick', sig: 'batflip'},
  '林安可':{stance: 'tall', load: 'bigkick'},
  '王柏融':{stance: 'highhands', load: 'bigkick'},
  '張育成':{stance: 'wide', load: 'toe'},
  '朱育賢':{stance: 'tall', load: 'bigkick'},
  '高宇杰':{stance: 'classic', load: 'short'},
  '林子偉':{stance: 'open', load: 'toe'},
  '陳晨威':{stance: 'squat', load: 'nostride'},
  '劉基鴻':{stance: 'classic', load: 'bigkick'},
  '岳政華':{stance: 'classic', load: 'toe'},
  '王威晨':{stance: 'classic', load: 'nostride'},
  '曾子祐':{stance: 'classic', load: 'toe'},
  '近本光司':{stance: 'classic', load: 'toe'},
  '小園海斗':{stance: 'classic', load: 'bigkick'},
  '近藤健介':{stance: 'compact', load: 'nostride'},
  '佐藤輝明':{stance: 'tall', load: 'bigkick', sig: 'batflip'},
  '山川穗高':{stance: 'wide', load: 'bigkick', sig: 'batflip'},
  '森下翔太':{stance: 'open', load: 'bigkick'},
  '牧秀悟':{stance: 'wide', load: 'toe'},
  '柳田悠岐':{stance: 'highhands', load: 'bigkick', sig: 'kneel'},
  '坂倉將吾':{stance: 'classic', load: 'toe'},
  '周東佑京':{stance: 'squat', load: 'nostride'},
  '頓宮裕真':{stance: 'tall', load: 'bigkick'},
  '中野拓夢':{stance: 'compact', load: 'nostride'},
  '岡林勇希':{stance: 'classic', load: 'toe'},
  '細川成也':{stance: 'wide', load: 'bigkick'},
  '源田壯亮':{stance: 'compact', load: 'nostride'},
  'Shohei Ohtani':{stance: 'tall', load: 'nostride', sig: 'batflip'},
  'Mookie Betts':{stance: 'open', load: 'bigkick'},
  'Aaron Judge':{stance: 'tall', load: 'toe'},
  'Juan Soto':{stance: 'wide', load: 'nostride', sig: 'soto'},
  'José Ramírez':{stance: 'squat', load: 'bigkick'},
  'Cal Raleigh':{stance: 'wide', load: 'toe'},
  'Bobby Witt Jr.':{stance: 'tall', load: 'bigkick'},
  'Freddie Freeman':{stance: 'tall', load: 'nostride'},
  'Julio Rodríguez':{stance: 'wide', load: 'toe'},
  'Kyle Schwarber':{stance: 'wide', load: 'nostride', sig: 'batflip'},
  'Elly De La Cruz':{stance: 'tall', load: 'bigkick'},
  'Jose Altuve':{stance: 'squat', load: 'bigkick'},
  'Vladimir Guerrero Jr.':{stance: 'wide', load: 'toe', sig: 'batflip'},
  'Fernando Tatis Jr.':{stance: 'open', load: 'bigkick', sig: 'batflip'},
  'Bryce Harper':{stance: 'wide', load: 'bigkick', sig: 'batflip'},
  '鈴木一朗':{stance: 'classic', load: 'nostride', sig: 'ichiro'},
  'Derek Jeter':{stance: 'tall', load: 'toe', sig: 'jeter'},
  'Ken Griffey Jr.':{stance: 'tall', load: 'toe', sig: 'griffey'},
  'Albert Pujols':{stance: 'wide', load: 'nostride'},
  'David Ortiz':{stance: 'tall', load: 'bigkick', sig: 'ortiz'},
  '松井秀喜':{stance: 'tall', load: 'toe'},
  '彭政閔':{stance: 'closed', load: 'short'},
  'Mike Piazza':{stance: 'squat', load: 'short'},
  'Roberto Alomar':{stance: 'classic', load: 'toe'},
  '陳金鋒':{stance: 'tall', load: 'bigkick'},
  '張泰山':{stance: 'wide', load: 'bigkick'},
  'Rickey Henderson':{stance: 'squat', load: 'short'},
  'Tony Gwynn':{stance: 'classic', load: 'nostride'},
  'Julio Franco':{stance: 'point', load: 'toe'},
  'Jeff Bagwell':{stance: 'squat', load: 'nostride'},
  'Corbin Carroll':{stance: 'squat', load: 'short'},
  'Gunnar Henderson':{stance: 'tall', load: 'bigkick'},
  'Junior Caminero':{stance: 'wide', load: 'toe', sig: 'batflip'},
  'Nick Kurtz':{stance: 'tall', load: 'toe'},
  'James Wood':{stance: 'tall', load: 'nostride'},
  'Jackson Merrill':{stance: 'classic', load: 'toe'},
  'Pete Crow-Armstrong':{stance: 'open', load: 'bigkick'},
  'Adley Rutschman':{stance: 'wide', load: 'nostride'},
  'Jacob Wilson':{stance: 'open', load: 'short'},
  'Roman Anthony':{stance: 'tall', load: 'toe'},
  'Jackson Chourio':{stance: 'classic', load: 'bigkick'},
  'Wyatt Langford':{stance: 'wide', load: 'toe'},
  'Ezequiel Tovar':{stance: 'classic', load: 'bigkick'},
  'Kristian Campbell':{stance: 'open', load: 'bigkick'},
  'Dylan Crews':{stance: 'wide', load: 'short'},
  '張建銘':{stance: 'classic', load: 'toe'},
  '胡金龍':{stance: 'compact', load: 'nostride'},
  '林益全':{stance: 'tall', load: 'toe'},
  '林智勝':{stance: 'highhands', load: 'bigkick', sig: 'batflip'},
  '高國輝':{stance: 'tall', load: 'bigkick'},
  '周思齊':{stance: 'classic', load: 'toe'},
  '鄭兆行':{stance: 'classic', load: 'bigkick'},
  '林泓育':{stance: 'wide', load: 'nostride'},
  '陳鏞基':{stance: 'classic', load: 'toe'},
  '張志豪':{stance: 'open', load: 'bigkick'},
  '王勝偉':{stance: 'compact', load: 'toe'},
  '蔣智賢':{stance: 'wide', load: 'bigkick'},
  '陳俊秀':{stance: 'wide', load: 'nostride'},
  '謝佳賢':{stance: 'tall', load: 'bigkick'},
  '林哲瑄':{stance: 'open', load: 'toe'},
  '青木宣親':{stance: 'closed', load: 'toe'},
  '松井稼頭央':{stance: 'classic', load: 'bigkick'},
  '長嶋茂雄':{stance: 'tall', load: 'bigkick'},
  '王貞治':{stance: 'tall', load: 'flamingo'},
  '落合博滿':{stance: 'ochiai', load: 'nostride'},
  '福留孝介':{stance: 'open', load: 'toe'},
  '井口資仁':{stance: 'classic', load: 'bigkick'},
  '阿部慎之助':{stance: 'wide', load: 'bigkick'},
  '新庄剛志':{stance: 'open', load: 'bigkick', sig: 'batflip'},
  '小笠原道大':{stance: 'highhands', load: 'bigkick'},
  '中村紀洋':{stance: 'highhands', load: 'bigkick', sig: 'batflip'},
  '高橋由伸':{stance: 'tall', load: 'toe'},
  '古田敦也':{stance: 'classic', load: 'short'},
  '宮本慎也':{stance: 'compact', load: 'nostride'},
  '赤星憲廣':{stance: 'squat', load: 'nostride'}};
/* 投手：各風格覆寫的關鍵影格（索引對應 PK：0 起始、1 抬腳 .45、2 跨步 .9、3 放球 1.1、4 收尾 1.45） */
const PKSTY={
  sub:{2:{turn:.12,pel:[.02,.72],nek:[-.12,1.22],rEl:[-.4,1.0,0,-.2],rHa:[-.62,.86,0,-.35],lEl:[.16,1.2,0,.2],lHa:[.18,1.18,0,.35],lKn:[.14,.42],lFt:[.16,.02],rKn:[-.14,.34],rFt:[-.12,.02]},
       3:{turn:.9,pel:[.04,.68],nek:[-.1,1.14],rEl:[-.38,.74],rHa:[-.5,.52],lEl:[.22,1.0,0,.1],lHa:[.16,.9,0,.15],lKn:[.14,.4],lFt:[.16,.02],rKn:[-.12,.36],rFt:[-.12,.08]},
       4:{pel:[.08,.72],nek:[.12,1.16],rEl:[.18,.92],rHa:[.38,.66]}},
  tornado:{1:{turn:-.4,pel:[.02,.97],nek:[.06,1.6],rEl:[-.2,1.28],rHa:[-.02,1.3,.2],lEl:[.22,1.3],lHa:[.06,1.32,.2],lKn:[.04,1.06],lFt:[0,.7],rKn:[-.06,.47],rFt:[-.1,.02]},
           2:{turn:.12,rEl:[-.4,1.45],rHa:[-.6,1.6]}},
  highleg:{1:{turn:.1,pel:[-.06,.95],nek:[-.1,1.6],lKn:[.03,1.2,.24],lFt:[0,.8,.12],rKn:[-.06,.47]}},
  shortarm:{2:{rEl:[-.22,1.38],rHa:[-.32,1.48]}},
  slingshot:{2:{lFt:[.24,.02],lKn:[.2,.47],rEl:[-.46,1.4],rHa:[-.68,1.5]},3:{lFt:[.22,.02],rEl:[-.38,1.25],rHa:[-.55,1.38]}},
  highover:{3:{nek:[.17,1.38],rEl:[-.24,1.58],rHa:[-.2,1.83]}},
  dropdrive:{1:{pel:[-.05,.82],rKn:[-.1,.38]},2:{pel:[.05,.72],nek:[.1,1.32],rKn:[-.16,.34],lKn:[.12,.42]}},
  /* 頓點抬腿（Kershaw）：抬到頂點停住再出 */
  pause:{1:{turn:.1,pel:[-.04,.95],nek:[-.06,1.6],lKn:[.03,1.12,.2],lFt:[0,.72,.1]}},
  /* 膝蓋頂到下巴的超高抬腿（El Duque） */
  kneechin:{1:{turn:0,pel:[-.03,.93],nek:[-.02,1.5,.1],lKn:[.02,1.36,.32],lFt:[0,.7,.2],rEl:[-.1,1.36,.1],rHa:[0,1.42,.2],lEl:[.1,1.38,.1],lHa:[0,1.44,.2],rKn:[-.04,.5]}},
  /* 大跨步（Lincecum）：重心壓低、前腳跨很遠 */
  longstride:{1:{lKn:[.03,1.08,.22],lFt:[0,.7,.1]},2:{pel:[.04,.72],nek:[.06,1.34],rKn:[-.12,.36]},3:{pel:[.06,.7],nek:[.1,1.3],rKn:[-.1,.4]}},
  /* 快速踏步：前腳幾乎不抬，節奏很快 */
  quick:{1:{turn:.14,pel:[-.01,.9],nek:[-.02,1.54],lKn:[.08,.62,.08],lFt:[.08,.14,.04]}},
  /* 超低側投 */
  lowside:{2:{turn:.15,pel:[.03,.78],rEl:[-.42,1.08,0,-.2],rHa:[-.72,1.02,0,-.3]},3:{turn:.9,pel:[.05,.74],nek:[-.04,1.28],rEl:[-.36,1.12],rHa:[-.6,1.08]}},
  /* 雙手高舉過頭的傳統揮臂 */
  overhead:{1:{rEl:[-.13,1.72,.05],rHa:[-.04,1.98,.1],lEl:[.13,1.72,.05],lHa:[.04,1.98,.1]}},
  /* 天空踢腿（Marichal）：身體後仰、前腳幾乎踢直朝天 */
  marichal:{1:{turn:.05,pel:[-.07,.93],nek:[-.14,1.5],lKn:[.04,1.16,.36],lFt:[.05,1.62,.56],rEl:[-.18,1.55,.05],rHa:[-.08,1.78,.1],lEl:[.16,1.5,.05],lHa:[.06,1.7,.1],rKn:[-.06,.48]}},
  /* 背對打者大扭轉（Tiant）：抬腿時整個背轉向本壘 */
  tiant:{1:{turn:-.75,pel:[.02,.96],nek:[.1,1.6],lKn:[.03,1.04,.18],lFt:[0,.66,.08]}},
  /* 大踢腿＋手套高舉（Dontrelle Willis） */
  dontrelle:{1:{turn:-.3,pel:[-.06,.95],nek:[-.08,1.58],lKn:[.06,1.2,.3],lFt:[.1,.86,.32],lEl:[.3,1.55],lHa:[.36,1.8],rEl:[-.18,1.2],rHa:[-.12,1.05]},2:{lEl:[.24,1.5,0,.2],lHa:[.32,1.7,0,.4]}},
  /* 斜上肩（四分之三）：手臂介於上肩與側投之間 */
  threeq:{2:{rEl:[-.3,1.38,0,-.25],rHa:[-.42,1.5,0,-.4]},3:{rEl:[-.34,1.5],rHa:[-.44,1.66]}},
  /* 斜向藏球跨步：前腳往投球手那一側跨，身體關住，球從身後斜切出來 */
  crossfire:{2:{turn:.02,lKn:[-.08,.47],lFt:[-.13,.02]},3:{turn:.8,lKn:[-.08,.45],lFt:[-.13,.02]},4:{lKn:[-.06,.43],lFt:[-.12,.02]}},
  /* 低抬腿長滑步（山本由伸）：前腳只抬到小腿高，整個人往本壘長距離滑過去 */
  glide:{1:{turn:.12,pel:[-.01,.86],nek:[-.02,1.5],lKn:[.08,.6,.1],lFt:[.07,.18,.05]},2:{pel:[.04,.74],nek:[.08,1.34],rKn:[-.14,.36]}},
  /* 鐘擺腿：前腳先往身後擺、再像鐘擺一樣甩到前面跨出去 */
  pendulum:{1:{turn:.06,pel:[-.02,.94],nek:[-.05,1.58],lKn:[-.12,.86,-.1],lFt:[-.22,.5,-.14]}},
  /* 側傾過頂：上身往手套側大幅傾斜，手臂幾乎垂直從頭頂甩下 */
  tilt:{3:{nek:[.24,1.32],rEl:[-.1,1.62],rHa:[-.06,1.9]},4:{nek:[.26,1.18]}},
  rivera:{1:{lKn:[.03,.83,.18],lFt:[0,.45,.08]},4:{pel:[.05,.84],nek:[.08,1.4],rEl:[.1,1.1],rHa:[.08,1.18],lEl:[.2,1.1],lHa:[.1,1.2],rKn:[-.06,.5],rFt:[-.08,.2]}}};
/* 投球姿勢分兩層：form＝手臂與身體（出手點、位移加成），prep＝準備節奏（抬腿、停頓、固定式）。編輯名單選的 > 設定表 > 依名字固定抽一種節奏 */
const PPREP_AUTO=['','','','','','highleg','pause','quick','hesitate','overhead','highleg','overhead','glide','toetap','pendulum'];
const _pfC={};
function pitStyle(p){if(!p)return {};const T=PIT_STYLE[p.n]||{};let style=T.style,prep=T.prep;
  if(!PIT_STYLE[p.n]){const h=hashStr(p.n+'#pf');prep=_pfC[p.n]??(_pfC[p.n]=p.role!=='SP'&&h%3===0?'stretch':PPREP_AUTO[(h>>3)%PPREP_AUTO.length]);}
  if(p.form&&p.form!=='auto')style=p.form==='std'?undefined:p.form;
  if(p.prep&&p.prep!=='auto')prep=p.prep==='windup'?undefined:p.prep;
  if(p.slot==='sub')style='sub';else if(style==='sub')style=undefined;
  let fin=p.fin&&p.fin!=='auto'?p.fin:T.fin;if(!fin){const h=hashStr(p.n+'#fin');fin=['std','std','std','falloff','hop','square'][h%6];}
  return {style,prep:prep||undefined,sig:T.sig,fin};}
/* 一壘有人、二壘空著：怕盜壘，改用不抬腿的快速滑步 */
function slideOn(){return !!(G&&G.bases&&G.bases[0]&&!G.bases[1]);}
/* 沒有招牌站姿的打者：依名字產生固定的小差異（手的高低、站寬、晃棒），少數人用高舉雙手或大幅晃棒 */
function batStyle(p){if(!p)return {};const o=batStyle0(p);if(!(p.stance||p.load||p.sig))return o;const r={...o};
  if(p.stance&&p.stance!=='auto')r.stance=p.stance;if(p.load&&p.load!=='auto')r.load=p.load;if(p.sig&&p.sig!=='auto')r.sig=p.sig==='none'?undefined:p.sig;return r;}
/* 頭部撲壘：同一次滑壘固定用同一種，大約三分之一（快腿再多一點） */
function headFirst(pl){if(!pl||!G)return false;return (hashStr(pl.n+'#'+G.inning+'#'+G.outs+'#'+(G.abPitches?G.abPitches.length:0)+'#'+G.score.join())%100)<(pl.spd>=85?45:30);}
function batStyle0(p){if(BAT_STYLE[p.n])return BAT_STYLE[p.n];const h=hashStr(p.n),k='auto'+(h%997);
  if(!BAT_ST[k]){const r=srand(h),v=h%9;BAT_ST[k]=v===0?{...BAT_ST.highhands}:v===1?{...BAT_ST.waggle}:{py:.76+(r()-.5)*.06,lean:.19+(r()-.5)*.08,ph:64+(r()-.5)*16,grip:[0,(r()-.5)*.08,0],wag:.7+r()*.8,rz:-.4+(r()-.5)*.08};}
  return {stance:k};}
/* 高抬腿：抬到最高點停一下，再加速跨步，放球時間仍是 1.1 秒 */
const WARPS=new Set(['highleg','pause','kneechin','marichal','dontrelle','tiant','hesitate','toetap','pendulum']);
function pitWarp(t,st){if(t>=1.1)return t;
  /* 頂點停頓不是定格：從 0.43 極慢地推到 0.47（重心還在找平衡），之後再加速跨出去 */
  const H=(a,b)=>t<a?t/a*.43:t<b?.43+.04*sstep((t-a)/(b-a)):.47+(t-b)/(1.1-b)*.63;
  if(st==='highleg')return H(.36,.58);
  if(st==='pause')return H(.38,.6);
  if(st==='marichal'||st==='dontrelle')return H(.38,.6);
  if(st==='tiant')return H(.4,.64);
  /* 二段式：抬到頂點、放下一點、再抬一次才跨出去 */
  if(st==='hesitate'){if(t<.3)return t/.3*.45;if(t<.42)return .45-(t-.3)/.12*.15;if(t<.54)return .3+(t-.42)/.12*.13;if(t<.62)return .43+.04*sstep((t-.54)/.08);return .47+(t-.62)/.48*.63;}
  if(st==='kneechin')return H(.4,.66);
  /* 腳尖點地：抬腿到頂點後腳尖往下點一下再抬起（點地的動作用真實時間畫） */if(st==='toetap')return H(.34,.7);
  /* 鐘擺腿：腿擺到身後那段放慢 */if(st==='pendulum')return H(.36,.6);
  return t;}
/* 打者站姿模板：py 骨盆高、lean 前傾、rz/fz 後腳／前腳前後位置、fx 前腳離本壘距離、sx 跨步後落點、ph 球棒仰角、dth 球棒方位、grip 手部偏移、wag 晃棒幅度 */
const BAT_ST={
  tall:{py:.82,lean:.08,rz:-.33,fz:.36,ph:77},
  crouch:{py:.66,lean:.26,rz:-.48,fz:.55,grip:[0,-.05,-.03]},
  flat:{ph:22,flat:true},
  open:{fx:-1.12,fz:.36,hpY:30,chY:66,sx:-.97},
  wrap:{grip:[0,.06,0],dth:-18,ph:48,wag:1.4},
  closed:{fx:-.86,sx:-.9,hpY:5,chY:38},
  /* 槍口對投手（Julio Franco）：球棒高舉、棒頭指向投手 */point:{ph:30,dth:200,wag:1.3,grip:[.02,.08,.06]},
  /* 深蹲寬站（Jeff Bagwell） */squat:{py:.56,lean:.33,rz:-.64,fz:.68,grip:[0,-.07,-.02]},
  /* 高舉雙手 */highhands:{ph:82,grip:[-.02,.16,.03]},
  /* 大幅晃棒 */waggle:{wag:2.6,ph:70},
  /* 標準平衡 */classic:{},
  /* 寬底盤：雙腳大開、重心低穩 */wide:{py:.7,lean:.22,rz:-.58,fz:.64,grip:[0,-.03,-.02]},
  /* 精簡緊湊：雙手貼近胸口、幾乎不晃 */compact:{py:.78,lean:.17,ph:72,wag:.4,grip:[.03,-.05,.07]},
  /* 神主打法（落合）：球棒直立捧在胸前 */ochiai:{py:.8,lean:.12,ph:88,wag:.3,grip:[.06,-.06,.14]}};
const BAT_LD={def:{lift:.1,str:1,ch:0,gz:0},/* 一本足打法（王貞治）：前腳高高抬起 */flamingo:{lift:.42,str:1,ch:4,gz:-.02},bigkick:{lift:.22,str:1,ch:6,gz:-.04},nostride:{lift:.015,str:.5,ch:0,gz:0},short:{lift:.04,str:.65,ch:0,gz:0},toe:{lift:.03,str:1,ch:0,gz:0,toe:true}};
/* 打席第一球前的招牌儀式：回傳 0~1 的強度 */
function abStartEnv(dur){if(!G||!G.teams)return 0;const key=G.half+'_'+bat().bi+'_'+G.inning,ok=(G.abPitches||[]).length===0&&['wait','aim','handoff'].includes(G.state)&&!(G.big&&G.big.age<(G.big.dur||1.2)*.8);
  if(ok&&G._sigKey!==key){G._sigKey=key;G._sigT0=G.clock;}const a=G.clock-(G._sigT0||0);
  const env=!ok||G._sigKey!==key?0:a<.25?ease(a/.25):a<dur-.35?1:Math.max(0,1-(a-(dur-.35))/.35);
  G._sigK=lerp(G._sigK||0,env,1-Math.exp(-(G._rdt||.016)*14));return G._sigK;}
/* ================= 主迴圈 ================= */
let last=performance.now();
let FPSacc=0,FPSn=0,ERRN=0,LASTERR=null;
/* 任何一幀出錯都不讓遊戲停住：先排下一幀，再把錯誤記下來顯示在畫面角落 */
function reportErr(e,where){ERRN++;const msg=`${where}：${e&&e.message||e}`;if(LASTERR!==msg){LASTERR=msg;console.error(e);try{LS.set('bd_lastErr',{m:msg,st:String(e&&e.stack||'').split('\n').slice(0,4).join(' | '),t:Date.now()});}catch(_){}}}
function drawErr(){if(!LASTERR)return;try{ctx.setTransform(DPR,0,0,DPR,0,0);ctx.font='600 13px sans-serif';const t='⚠ 畫面錯誤（請截圖給我）：'+LASTERR,w=Math.min(W-20,ctx.measureText(t).width+20);ctx.fillStyle='rgba(120,0,20,.9)';ctx.fillRect(10,H-CTRL_H-40,w,28);ctx.fillStyle='#fff';ctx.textAlign='left';ctx.textBaseline='middle';ctx.fillText(t,20,H-CTRL_H-26);}catch(_){}}
function loop(now){requestAnimationFrame(loop);const raw=(now-last)/1000,dt=Math.min(.05,raw);last=now;try{update(dt);}catch(e){reportErr(e,'update');}try{render();}catch(e){reportErr(e,'render');try{ctx.setTransform(1,0,0,1,0,0);ctx.globalAlpha=1;}catch(_){}}if(G&&G.tflash>0){try{ctx.setTransform(DPR,0,0,DPR,0,0);ctx.fillStyle=`rgba(255,255,255,${Math.min(.35,G.tflash*2.5)})`;ctx.fillRect(0,0,W,H);}catch(_){}G.tflash-=dt;}drawErr();if(G&&!G.paused&&raw<.2){FPSacc+=raw;FPSn++;if(FPSn>=120){const avg=FPSacc/FPSn;if(!LOWFX_USER&&avg>1/38&&(SET.gfx||'auto')==='auto'){LOWFX_USER=true;G.toast={t:'畫面偏卡，已自動降低畫質（可在設定的「畫質」切回）',age:0};}FPSacc=0;FPSn=0;}}}
$('#bZone').classList.toggle('off',!SET.zone);$('#bSnd').classList.toggle('off',!SND.on);
/* 「加入主畫面」用的圖示：開檔時用畫布畫一張 PNG */
try{const c=document.createElement('canvas');c.width=c.height=180;const g=c.getContext('2d'),gr=g.createLinearGradient(0,0,0,180);gr.addColorStop(0,'#16224a');gr.addColorStop(1,'#070c18');g.fillStyle=gr;g.fillRect(0,0,180,180);
  g.save();g.translate(90,98);g.rotate(Math.PI/4);g.strokeStyle='#f5c518';g.lineWidth=9;g.strokeRect(-42,-42,84,84);g.restore();
  g.fillStyle='#f7f7f2';g.beginPath();g.arc(90,98,24,0,7);g.fill();g.strokeStyle='#d7263d';g.lineWidth=3;g.beginPath();g.arc(70,98,20,-.9,.9);g.stroke();g.beginPath();g.arc(110,98,20,Math.PI-.9,Math.PI+.9);g.stroke();
  g.fillStyle='#f5c518';g.font='900 26px sans-serif';g.textAlign='center';g.fillText('巔峰對決',90,40);
  /* 只有同目錄沒有 icon.png 時才用畫布產生的備用圖示 */const im=new Image();im.onerror=()=>{const l=document.querySelector('link[rel="apple-touch-icon"]')||document.createElement('link');l.rel='apple-touch-icon';l.href=c.toDataURL('image/png');if(!l.parentNode)document.head.appendChild(l);};im.src='./icon.png';}catch(e){}
resize();showMenu(false);updateControls();requestAnimationFrame(loop);
if(document.fonts&&document.fonts.ready)document.fonts.ready.then(()=>{BGdirty.catcher=BGdirty.wide=BGdirty.replayL=BGdirty.replayR=true;});

/* PWA：註冊 Service Worker（離線遊玩）。直接開檔案（file://）時瀏覽器不支援，會安靜略過 */
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('./sw.js').catch(() => {});
  });
}
</script>
</body>
</html>
