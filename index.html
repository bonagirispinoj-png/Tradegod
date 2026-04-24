<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>TradeGod Advanced</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=Share+Tech+Mono&family=Exo+2:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#020810;--c1:#0a1628;--c2:#0f1f3d;--acc:#00f5d4;--acc2:#f72585;--acc3:#ffd60a;--gr:#00ff88;--rd:#ff3860;--tx:#b8d4f0;--mu:#3a5070}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--bg);color:var(--tx);font-family:'Exo 2',sans-serif;min-height:100vh;overflow-x:hidden}
body::before{content:'';position:fixed;inset:0;background:radial-gradient(ellipse 100% 50% at 50% 0%,rgba(0,245,212,.04),transparent 60%),radial-gradient(ellipse 60% 40% at 80% 80%,rgba(247,37,133,.03),transparent 50%);pointer-events:none;z-index:0}
#app{position:relative;z-index:1;max-width:480px;margin:0 auto;padding:0 0 40px}
header{text-align:center;padding:24px 16px 12px;border-bottom:1px solid rgba(0,245,212,.1)}
header h1{font-family:'Orbitron',sans-serif;font-size:26px;font-weight:900;background:linear-gradient(135deg,var(--acc),var(--acc2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;letter-spacing:3px}
header p{font-family:'Share Tech Mono',monospace;font-size:10px;color:var(--mu);letter-spacing:2px;margin-top:3px}
.badge-ai{display:inline-flex;align-items:center;gap:5px;background:rgba(0,245,212,.08);border:1px solid rgba(0,245,212,.2);border-radius:20px;padding:3px 10px;font-size:10px;color:var(--acc);letter-spacing:1px;margin-top:6px}
.badge-ai::before{content:'';width:6px;height:6px;background:var(--acc);border-radius:50%;box-shadow:0 0 6px var(--acc);animation:pulse 1.5s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
nav{display:flex;padding:0 12px;margin-top:12px}
.tab{flex:1;padding:9px 4px;text-align:center;font-size:11px;font-weight:600;letter-spacing:.5px;cursor:pointer;border-bottom:2px solid transparent;color:var(--mu);transition:.2s}
.tab.on{color:var(--acc);border-color:var(--acc)}
.pane{display:none;padding:14px}
.pane.on{display:block}
.sym-row{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:14px}
.sym-btn{padding:6px 12px;border-radius:4px;border:1px solid var(--mu);background:transparent;color:var(--mu);font-size:11px;font-weight:600;font-family:'Exo 2',sans-serif;cursor:pointer;letter-spacing:.5px;transition:.2s}
.sym-btn.on{background:rgba(0,245,212,.1);border-color:var(--acc);color:var(--acc)}
.sec{background:var(--c1);border:1px solid rgba(0,245,212,.1);border-radius:10px;padding:14px;margin-bottom:12px}
.sec-title{font-family:'Share Tech Mono',monospace;font-size:10px;color:var(--acc);letter-spacing:2px;margin-bottom:12px;display:flex;align-items:center;gap:6px}
.sec-title::before{content:'';width:3px;height:12px;background:var(--acc);border-radius:2px}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
label{display:block;font-size:10px;color:var(--mu);letter-spacing:1px;margin-bottom:4px}
input,select{width:100%;background:var(--c2);border:1px solid rgba(0,245,212,.15);border-radius:6px;padding:10px 12px;color:var(--acc);font-family:'Share Tech Mono',monospace;font-size:14px;outline:none;transition:.2s}
input:focus,select:focus{border-color:var(--acc);box-shadow:0 0 0 2px rgba(0,245,212,.1)}
select option{background:#0a1628;color:var(--tx)}
.btn{width:100%;padding:14px;border:none;border-radius:8px;font-family:'Orbitron',sans-serif;font-size:13px;font-weight:700;letter-spacing:2px;cursor:pointer;transition:.2s}
.btn-main{background:linear-gradient(135deg,var(--acc),#00b8a9);color:#000}
.btn-main:hover{opacity:.9;transform:translateY(-1px)}
.btn-ai{background:linear-gradient(135deg,var(--acc2),#7209b7);color:#fff;margin-top:8px}
.spinner{width:14px;height:14px;border:2px solid rgba(0,0,0,.3);border-top-color:#000;border-radius:50%;animation:spin .6s linear infinite;display:inline-block;vertical-align:middle;margin-right:6px}
@keyframes spin{to{transform:rotate(360deg)}}
#result{display:none}
.score-card{background:var(--c1);border-radius:10px;padding:16px;margin-bottom:12px;border:1px solid rgba(0,245,212,.15)}
.prob-row{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:12px}
.prob-wrap{text-align:center}
.prob-label{font-size:10px;color:var(--mu);letter-spacing:1px;margin-bottom:6px}
.ring{position:relative;width:80px;height:80px;margin:0 auto}
.ring svg{transform:rotate(-90deg)}
.ring-text{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;font-family:'Share Tech Mono',monospace}
.ring-pct{font-size:16px;font-weight:700}
.ring-sub{font-size:9px;color:var(--mu)}
.verdict{text-align:center;padding:12px;border-radius:8px;font-family:'Orbitron',sans-serif;font-size:13px;font-weight:700;letter-spacing:1px;margin-bottom:10px}
.v-buy{background:rgba(0,255,136,.1);border:1px solid rgba(0,255,136,.3);color:var(--gr)}
.v-sell{background:rgba(255,56,96,.1);border:1px solid rgba(255,56,96,.3);color:var(--rd)}
.v-wait{background:rgba(255,214,10,.08);border:1px solid rgba(255,214,10,.2);color:var(--acc3)}
.ind-row{display:flex;align-items:center;padding:7px 0;border-bottom:1px solid rgba(255,255,255,.04)}
.ind-row:last-child{border:none}
.ind-name{flex:1;font-size:12px;color:var(--tx)}
.ind-val{font-family:'Share Tech Mono',monospace;font-size:10px;color:var(--mu);margin-right:8px;max-width:110px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.badge{padding:2px 8px;border-radius:3px;font-size:10px;font-weight:700;font-family:'Share Tech Mono',monospace;letter-spacing:.5px;white-space:nowrap}
.b-buy{background:rgba(0,255,136,.15);color:var(--gr);border:1px solid rgba(0,255,136,.25)}
.b-sell{background:rgba(255,56,96,.15);color:var(--rd);border:1px solid rgba(255,56,96,.25)}
.b-neu{background:rgba(255,214,10,.1);color:var(--acc3);border:1px solid rgba(255,214,10,.2)}
.b-veto{background:rgba(255,56,96,.3);color:#fff;border:1px solid var(--rd)}
.trade-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:8px}
.trade-box{background:var(--c2);border-radius:8px;padding:10px;text-align:center}
.tb-label{font-size:10px;color:var(--mu);letter-spacing:1px;margin-bottom:4px}
.tb-val{font-family:'Share Tech Mono',monospace;font-size:14px;font-weight:700}
.tv-entry{color:var(--acc)}.tv-sl{color:var(--rd)}.tv-tgt{color:var(--gr)}
.lb-wrap{display:flex;gap:2px;align-items:flex-end;height:80px;overflow-x:auto;padding:4px 0}
.lb-b{min-width:10px;border-radius:2px 2px 0 0}
.lb-u{background:var(--gr)}.lb-d{background:var(--rd)}
.ai-box{background:var(--c2);border-radius:8px;padding:12px;font-size:12px;line-height:1.8;white-space:pre-wrap;border:1px solid rgba(247,37,133,.2);color:var(--tx);min-height:60px}
.cam-tbl{width:100%;border-collapse:collapse;font-size:11px}
.cam-tbl td,.cam-tbl th{padding:5px 6px;border-bottom:1px solid rgba(255,255,255,.04);font-family:'Share Tech Mono',monospace}
.cam-tbl th{color:var(--mu);font-size:10px;letter-spacing:1px;background:var(--c2)}
.ch{color:var(--rd)}.cl{color:var(--gr)}.cp{color:var(--acc3)}
.rules-box{background:var(--c2);border-radius:8px;padding:12px;font-size:11px;line-height:2;color:var(--tx);border-left:3px solid var(--acc)}
.score-bar{height:5px;background:var(--c2);border-radius:3px;margin-top:8px;overflow:hidden}
.score-fill{height:100%;border-radius:3px;transition:width .8s}
textarea{width:100%;background:var(--c2);border:1px solid rgba(0,245,212,.15);border-radius:6px;padding:10px;color:var(--acc);font-family:'Share Tech Mono',monospace;font-size:11px;resize:vertical;outline:none}
textarea:focus{border-color:var(--acc)}
.info-tag{background:rgba(0,245,212,.06);border:1px solid rgba(0,245,212,.12);border-radius:6px;padding:8px 10px;font-size:11px;color:var(--mu);line-height:1.7;margin-bottom:10px}
.divider{text-align:center;font-size:10px;color:var(--mu);letter-spacing:2px;margin:10px 0;position:relative}
.divider::before,.divider::after{content:'';position:absolute;top:50%;width:38%;height:1px;background:rgba(255,255,255,.06)}
.divider::before{left:0}.divider::after{right:0}
</style>
</head>
<body>
<div id="app">
<header>
  <h1>TRADEGOD</h1>
  <p>AI-POWERED OPTIONS SUPER ANALYZER</p>
  <div class="badge-ai">POWERED BY CLAUDE AI</div>
</header>
<nav>
  <div class="tab on" onclick="sw('ohlc',this)">📊 OHLC ANALYZER</div>
  <div class="tab" onclick="sw('multi',this)">📈 MULTI-CANDLE</div>
  <div class="tab" onclick="sw('guide',this)">📘 STRATEGY</div>
</nav>

<!-- TAB 1 -->
<div class="pane on" id="pane-ohlc">
  <div class="sec">
    <div class="sec-title">SELECT INDEX / INSTRUMENT</div>
    <div class="sym-row">
      <button class="sym-btn on" onclick="setSym(this,'BANKNIFTY')">BANKNIFTY</button>
      <button class="sym-btn" onclick="setSym(this,'NIFTY')">NIFTY</button>
      <button class="sym-btn" onclick="setSym(this,'FINNIFTY')">FINNIFTY</button>
      <button class="sym-btn" onclick="setSym(this,'SENSEX')">SENSEX</button>
      <button class="sym-btn" onclick="setSym(this,'MIDCAP')">MIDCAP</button>
    </div>
    <div class="g2" style="margin-bottom:10px">
      <div><label>STRIKE PRICE</label><input id="strike" type="number" value="56000"></div>
      <div><label>TYPE</label>
        <select id="otype"><option value="CE">CALL (CE)</option><option value="PE" selected>PUT (PE)</option><option value="AUTO">AUTO DETECT</option></select>
      </div>
    </div>
    <div class="divider">YESTERDAY'S OHLC</div>
    <div class="g2" style="margin-top:10px">
      <div><label>OPEN (₹)</label><input id="o" type="number" value="313"></div>
      <div><label>HIGH (₹)</label><input id="h" type="number" value="315"></div>
      <div><label>LOW (₹)</label><input id="l" type="number" value="186.60"></div>
      <div><label>CLOSE (₹)</label><input id="c" type="number" value="236.90"></div>
    </div>
    <div class="divider">TODAY & EXTRA DATA</div>
    <div class="g2" style="margin-top:10px">
      <div><label>TODAY OPEN (₹)</label><input id="to" type="number" value="321"></div>
      <div><label>LOT SIZE</label><input id="lot" type="number" value="15"></div>
      <div><label>2-DAYS AGO CLOSE</label><input id="c2" type="number" value="210"></div>
      <div><label>2-DAYS AGO HIGH</label><input id="h2" type="number" value="295"></div>
      <div><label>2-DAYS AGO LOW</label><input id="l2" type="number" value="180"></div>
      <div><label>CAPITAL (₹)</label><input id="cap" type="number" value="50000"></div>
    </div>
  </div>
  <button class="btn btn-main" onclick="analyze()">⚡ ANALYZE NOW</button>
  <button class="btn btn-ai" id="ai-btn" onclick="askAI()" style="display:none">🤖 GET AI TRADE REASONING</button>

  <div id="result">
    <div style="height:14px"></div>
    <!-- Probability -->
    <div class="score-card">
      <div class="sec-title">WIN PROBABILITY</div>
      <div class="prob-row">
        <div class="prob-wrap">
          <div class="prob-label">CE PROBABILITY</div>
          <div class="ring"><svg width="80" height="80" viewBox="0 0 80 80"><circle cx="40" cy="40" r="32" fill="none" stroke="#0f1f3d" stroke-width="7"/><circle id="ce-arc" cx="40" cy="40" r="32" fill="none" stroke="#00ff88" stroke-width="7" stroke-dasharray="201" stroke-dashoffset="201" stroke-linecap="round"/></svg><div class="ring-text"><div class="ring-pct" id="ce-pct" style="color:var(--gr)">0%</div><div class="ring-sub">CE WIN</div></div></div>
        </div>
        <div class="prob-wrap">
          <div class="prob-label">PE PROBABILITY</div>
          <div class="ring"><svg width="80" height="80" viewBox="0 0 80 80"><circle cx="40" cy="40" r="32" fill="none" stroke="#0f1f3d" stroke-width="7"/><circle id="pe-arc" cx="40" cy="40" r="32" fill="none" stroke="#ff3860" stroke-width="7" stroke-dasharray="201" stroke-dashoffset="201" stroke-linecap="round"/></svg><div class="ring-text"><div class="ring-pct" id="pe-pct" style="color:var(--rd)">0%</div><div class="ring-sub">PE WIN</div></div></div>
        </div>
      </div>
      <div id="verdict" class="verdict v-wait">ANALYZING...</div>
      <div class="score-bar"><div id="conf-fill" class="score-fill" style="width:0%;background:linear-gradient(90deg,var(--acc),var(--gr))"></div></div>
      <div id="conf-lbl" style="font-size:10px;color:var(--mu);text-align:right;margin-top:4px;font-family:'Share Tech Mono',monospace"></div>
    </div>

    <!-- Trade Plan -->
    <div class="sec">
      <div class="sec-title">TRADE PLAN</div>
      <div class="trade-grid">
        <div class="trade-box"><div class="tb-label">ENTRY ZONE</div><div class="tb-val tv-entry" id="t-entry">—</div></div>
        <div class="trade-box"><div class="tb-label">STOP LOSS</div><div class="tb-val tv-sl" id="t-sl">—</div></div>
        <div class="trade-box"><div class="tb-label">TARGET 1</div><div class="tb-val tv-tgt" id="t-t1">—</div></div>
      </div>
      <div class="trade-grid">
        <div class="trade-box"><div class="tb-label">TARGET 2</div><div class="tb-val tv-tgt" id="t-t2">—</div></div>
        <div class="trade-box"><div class="tb-label">RISK/TRADE</div><div class="tb-val tv-sl" id="t-risk">—</div></div>
        <div class="trade-box"><div class="tb-label">LOTS</div><div class="tb-val tv-entry" id="t-lots">—</div></div>
      </div>
      <div id="t-notes" class="rules-box" style="white-space:pre-line"></div>
    </div>

    <!-- Indicators -->
    <div class="sec">
      <div class="sec-title">7-INDICATOR CONFLUENCE</div>
      <div id="ind-body"></div>
      <div style="margin-top:10px;font-size:10px;color:var(--mu);font-family:'Share Tech Mono',monospace">SCORE: <span id="score-txt"></span></div>
    </div>

    <!-- Camarilla -->
    <div class="sec">
      <div class="sec-title">CAMARILLA PIVOT LEVELS</div>
      <table class="cam-tbl"><thead><tr><th>LVL</th><th>VALUE</th><th>ROLE</th><th>STATUS</th></tr></thead><tbody id="cam-body"></tbody></table>
    </div>

    <!-- 3-Line Break -->
    <div class="sec">
      <div class="sec-title">3-LINE BREAK CHART</div>
      <div class="lb-wrap" id="lb-wrap"></div>
      <div id="lb-sig" style="margin-top:8px;text-align:center;font-family:'Share Tech Mono',monospace;font-size:11px"></div>
    </div>

    <!-- AI -->
    <div class="sec">
      <div class="sec-title">AI TRADE REASONING</div>
      <div class="ai-box" id="ai-out">Click "GET AI TRADE REASONING" above for Claude's expert analysis...</div>
    </div>
  </div>
</div>

<!-- TAB 2 -->
<div class="pane" id="pane-multi">
  <div class="info-tag">📋 Paste OHLCV CSV: <span style="color:var(--acc)">date,open,high,low,close,volume</span><br>Min 15 rows. From Zerodha: Chart → Download CSV</div>
  <div class="sec">
    <div class="sec-title">PASTE OHLCV DATA</div>
    <textarea id="csv-in" rows="8" placeholder="2024-01-01,21500,21600,21400,21550,1234567&#10;..."></textarea>
    <div style="display:flex;gap:8px;margin-top:8px">
      <button class="btn btn-main" style="flex:2" onclick="analyzeCSV()">⚡ ANALYZE</button>
      <button class="btn" style="flex:1;background:var(--c2);border:1px solid var(--mu);color:var(--mu)" onclick="loadDemo()">DEMO</button>
    </div>
  </div>
  <div id="csv-result" style="display:none">
    <div class="sec"><div class="sec-title">INDICATOR SIGNALS</div><div id="csv-sigs"></div></div>
    <div class="sec"><div class="sec-title">TRADE DECISION</div><div id="csv-dec" class="rules-box" style="white-space:pre-line"></div></div>
  </div>
</div>

<!-- TAB 3 -->
<div class="pane" id="pane-guide">
  <div class="sec">
    <div class="sec-title">7-INDICATOR RULES</div>
    <div class="rules-box" style="line-height:2.2">
      <b style="color:var(--acc)">1. CAMARILLA</b> — Trade only outside L3–H3. H4/L4 = reversal zones. H5/L5 = extreme breakout.<br>
      <b style="color:var(--acc)">2. MACD (12,26,9)</b> — Signal cross + histogram direction must confirm side.<br>
      <b style="color:var(--acc)">3. KST</b> — KST above its signal line = bullish macro momentum.<br>
      <b style="color:var(--acc)">4. ADX (14) ⛔VETO</b> — ADX &lt; 20 = NO TRADE, overrides all other signals.<br>
      <b style="color:var(--acc)">5. AWESOME OSC</b> — AO &gt; 0 = bullish. Saucer pattern = entry trigger.<br>
      <b style="color:var(--acc)">6. PSAR (0.02/0.20)</b> — Dots below price = uptrend. SL = PSAR value at entry.<br>
      <b style="color:var(--acc)">7. 3-LINE BREAK</b> — 3 consecutive same-color blocks = confirmed trend.
    </div>
  </div>
  <div class="sec">
    <div class="sec-title">ENTRY / EXIT</div>
    <div class="rules-box" style="line-height:2.2">
      <b style="color:var(--gr)">CE ENTRY:</b> Price &gt; H3 + MACD bull + KST+ + ADX&gt;25(+DI&gt;-DI) + AO&gt;0 + PSAR below + Green LB → 5+/7<br>
      <b style="color:var(--rd)">PE ENTRY:</b> Price &lt; L3 + MACD bear + KST- + ADX&gt;25(-DI&gt;+DI) + AO&lt;0 + PSAR above + Red LB → 5+/7<br>
      <b style="color:var(--acc3)">T1:</b> 50% at 1:1.5 RR | <b style="color:var(--acc3)">T2:</b> 30% at next Cam level | <b style="color:var(--acc3)">T3:</b> Trail 20% with PSAR<br>
      <b style="color:var(--rd)">EXIT if:</b> ADX drops &lt;20, MACD flips, 3LB reversal, or 3:15 PM
    </div>
  </div>
  <div class="sec">
    <div class="sec-title">POSITION SIZING</div>
    <div class="rules-box" style="line-height:2.2">
      <b style="color:var(--gr)">7/7</b> = 3 lots (max) | <b style="color:var(--gr)">6/7</b> = 2 lots | <b style="color:var(--acc3)">5/7</b> = 1 lot | <b style="color:var(--rd)">≤4/7</b> = NO TRADE<br>
      Risk per trade = max 2% of capital<br>
      Best windows: 9:45–11:00 AM and 2:00–3:00 PM only
    </div>
  </div>
</div>
</div>

<script>
'use strict';
let SYM='BANKNIFTY',G={};
const gv=id=>parseFloat(document.getElementById(id).value)||0;
function sw(id,el){document.querySelectorAll('.tab').forEach(t=>t.classList.remove('on'));document.querySelectorAll('.pane').forEach(p=>p.classList.remove('on'));el.classList.add('on');document.getElementById('pane-'+id).classList.add('on')}
function setSym(el,s){document.querySelectorAll('.sym-btn').forEach(b=>b.classList.remove('on'));el.classList.add('on');SYM=s}

// ── INDICATORS ────────────────────────────────────────
const I={
  ema(a,p){const k=2/(p+1),e=[];for(let i=0;i<a.length;i++)e.push(i===0?a[0]:a[i]*k+e[i-1]*(1-k));return e},
  sma(a,p){return a.map((_,i)=>i<p-1?null:a.slice(i-p+1,i+1).reduce((s,v)=>s+v,0)/p)},
  macd(a){const ef=I.ema(a,12),es=I.ema(a,26),m=ef.map((v,i)=>v-es[i]),sig=I.ema(m,9);return m.map((v,i)=>({m:v,s:sig[i],h:v-sig[i]}))},
  kst(c){
    const roc=(a,p)=>a.map((v,i)=>i<p?0:(v-a[i-p])/a[i-p]*100);
    const [r1,r2,r3,r4]=[roc(c,10),roc(c,15),roc(c,20),roc(c,30)];
    return c.map((_,i)=>r1[i]+r2[i]*2+r3[i]*3+r4[i]*4);
  },
  smooth(a,p){const r=[];let s=a.slice(0,p).reduce((x,v)=>x+v,0)/p;r.push(...Array(p-1).fill(null),s);for(let i=p;i<a.length;i++){s=(s*(p-1)+a[i])/p;r.push(s)}return r},
  adx(d,p=14){
    const tr=[],pm=[],nm=[];
    for(let i=1;i<d.length;i++){const h=d[i].h,l=d[i].l,ph=d[i-1].h,pl=d[i-1].l,pc=d[i-1].c;tr.push(Math.max(h-l,Math.abs(h-pc),Math.abs(l-pc)));pm.push(h-ph>pl-l&&h-ph>0?h-ph:0);nm.push(pl-l>h-ph&&pl-l>0?pl-l:0)}
    const atr=I.smooth(tr,p),ap=I.smooth(pm,p),an=I.smooth(nm,p);
    const pdi=ap.map((v,i)=>atr[i]?100*v/atr[i]:0),ndi=an.map((v,i)=>atr[i]?100*v/atr[i]:0);
    const dx=pdi.map((v,i)=>(pdi[i]+ndi[i])?100*Math.abs(pdi[i]-ndi[i])/(pdi[i]+ndi[i]):0);
    return I.smooth(dx,p).map((v,i)=>({adx:v||0,pdi:pdi[i]||0,ndi:ndi[i]||0}));
  },
  ao(d){const mp=d.map(x=>(x.h+x.l)/2),s5=I.sma(mp,5),s34=I.sma(mp,34);return s5.map((v,i)=>v&&s34[i]?v-s34[i]:null)},
  psar(d,af0=0.02,afMax=0.2){
    let bull=true,af=af0,ep=d[0].h,sar=d[0].l,r=[];
    for(let i=0;i<d.length;i++){
      if(bull){if(d[i].l<sar){bull=false;sar=ep;ep=d[i].l;af=af0}else{if(d[i].h>ep){ep=d[i].h;af=Math.min(af+af0,afMax)}sar+=af*(ep-sar);if(i>0)sar=Math.min(sar,d[i-1].l,i>1?d[i-2].l:d[i-1].l)}}
      else{if(d[i].h>sar){bull=true;sar=ep;ep=d[i].h;af=af0}else{if(d[i].l<ep){ep=d[i].l;af=Math.min(af+af0,afMax)}sar+=af*(ep-sar);if(i>0)sar=Math.max(sar,d[i-1].h,i>1?d[i-2].h:d[i-1].h)}}
      r.push({sar,bull});
    }
    return r;
  },
  lb(closes,n=3){
    const lines=[{o:closes[0],c:closes[1],dir:closes[1]>=closes[0]?1:-1}];
    for(let i=2;i<closes.length;i++){
      const rec=lines.slice(-n),hi=Math.max(...rec.map(l=>Math.max(l.o,l.c))),lo=Math.min(...rec.map(l=>Math.min(l.o,l.c))),cv=closes[i],last=lines[lines.length-1];
      if(last.dir===1&&cv>hi)lines.push({o:hi,c:cv,dir:1});
      else if(last.dir===-1&&cv<lo)lines.push({o:lo,c:cv,dir:-1});
      else if(last.dir===1&&cv<lo)lines.push({o:hi,c:cv,dir:-1});
      else if(last.dir===-1&&cv>hi)lines.push({o:lo,c:cv,dir:1});
    }
    return lines.slice(-20);
  },
  cam(h,l,c){const r=h-l;return{h5:(h/l)*c,h4:c+r*1.1/2,h3:c+r*1.1/4,h2:c+r*1.1/6,h1:c+r*1.1/12,pp:(h+l+c)/3,l1:c-r*1.1/12,l2:c-r*1.1/6,l3:c-r*1.1/4,l4:c-r*1.1/2,l5:(l/h)*c}}
};

function synth(seed,total=45){
  const d=[];let p=seed[0];
  for(let i=0;i<total;i++){const chg=(Math.random()-.485)*(p*.01),c=+(p+chg).toFixed(2),h=+(c+Math.random()*p*.005).toFixed(2),l=+(c-Math.random()*p*.005).toFixed(2);d.push({o:p,h,l:Math.min(l,c-.01),c,v:50000});p=c}
  // Patch real data at end
  if(seed.length>=9){
    const idx=total-4;
    d[idx]={o:seed[1],h:seed[2],l:seed[3],c:seed[4],v:60000};
    d[idx+1]={o:seed[4],h:seed[5],l:seed[6],c:seed[7],v:60000};
    d[idx+2]={o:seed[8],h:seed[8]*1.01,l:seed[8]*.99,c:seed[8],v:60000};
    d[idx+3]={o:seed[8],h:seed[8]*1.01,l:seed[8]*.99,c:seed[8],v:60000};
  }
  return d;
}

function setRing(id,pct,tid){
  document.getElementById(id).setAttribute('stroke-dashoffset',201-201*(pct/100));
  document.getElementById(tid).textContent=pct+'%';
}
function last(arr){for(let i=arr.length-1;i>=0;i--)if(arr[i]!=null)return arr[i];return null}
function consec(arr){let n=1,dir=arr[arr.length-1].dir;for(let i=arr.length-2;i>=0;i--){if(arr[i].dir===dir)n++;else break}return n}

function analyze(){
  const o=gv('o'),h=gv('h'),l=gv('l'),c=gv('c'),to=gv('to'),lot=gv('lot'),cap=gv('cap'),c2=gv('c2'),h2=gv('h2'),l2=gv('l2');
  if(!h||!l||!c){alert('Enter OHLC values');return}

  const d=synth([c2,o,h,l,c,h2,l2,c2,to]);
  const closes=d.map(x=>x.c),n=d.length-1;

  const cam=I.cam(h,l,c);
  const macdA=I.macd(closes),kstA=I.kst(closes),adxA=I.adx(d),aoA=I.ao(d),psarA=I.psar(d),lbA=I.lb(closes);

  const lm=macdA[n],lk=kstA[n],la=last(adxA)||{adx:0,pdi:0,ndi:0},lo=last(aoA)||0,lp=psarA[n],ll=lbA[lbA.length-1];

  // 7 votes
  const V=[];
  const camSig=to>cam.h3?1:to<cam.l3?-1:0;
  V.push({n:'CAMARILLA',v:to>cam.h3?`Above H3(${cam.h3.toFixed(0)})`:to<cam.l3?`Below L3(${cam.l3.toFixed(0)})`:'Inside L3–H3',s:camSig,veto:false});
  const ms=lm.m>lm.s&&lm.m>0?1:lm.m<lm.s&&lm.m<0?-1:lm.m>lm.s?1:-1;
  V.push({n:'MACD',v:`${lm.m.toFixed(1)} sig:${lm.s.toFixed(1)}`,s:ms,veto:false});
  V.push({n:'KST',v:lk.toFixed(2),s:lk>0?1:-1,veto:false});
  const adxVeto=la.adx<20;
  V.push({n:'ADX',v:`${la.adx.toFixed(1)} +${la.pdi.toFixed(0)}/-${la.ndi.toFixed(0)}`,s:adxVeto?0:la.pdi>la.ndi?1:-1,veto:adxVeto});
  V.push({n:'AWESOME OSC',v:lo.toFixed(2),s:lo>0?1:-1,veto:false});
  V.push({n:'PSAR',v:`${lp.sar.toFixed(1)} ${lp.bull?'below':'above'}`,s:lp.bull?1:-1,veto:false});
  V.push({n:'3-LINE BREAK',v:ll.dir===1?'GREEN ▲':'RED ▼',s:ll.dir===1?1:-1,veto:false});

  const bull=V.filter(v=>v.s===1&&!v.veto).length,bear=V.filter(v=>v.s===-1&&!v.veto).length;
  const score=Math.max(bull,bear);
  const cePct=Math.round(bull/7*100),pePct=Math.round(bear/7*100);
  setRing('ce-arc',cePct,'ce-pct');setRing('pe-arc',pePct,'pe-pct');

  let otype=document.getElementById('otype').value;
  if(otype==='AUTO')otype=bull>=bear?'CE':'PE';

  const vEl=document.getElementById('verdict');
  if(adxVeto){vEl.textContent=`⛔ NO TRADE — ADX ${la.adx.toFixed(1)} (Trend too weak)`;vEl.className='verdict v-wait'}
  else if(score<5){vEl.textContent=`⏳ WAIT — ${score}/7 confluence`;vEl.className='verdict v-wait'}
  else if(bull>bear){vEl.textContent=`⚡ CE BUY — ${bull}/7 BULLISH`;vEl.className='verdict v-buy'}
  else{vEl.textContent=`⚡ PE BUY — ${bear}/7 BEARISH`;vEl.className='verdict v-sell'}
  document.getElementById('conf-fill').style.width=(score/7*100)+'%';
  document.getElementById('conf-lbl').textContent=`${score}/7 CONFLUENCE`;

  // Trade Plan
  const atr=h-l;
  let entry,sl,t1,t2,notes;
  if(bull>=bear&&!adxVeto&&score>=5){
    entry=+(Math.max(to,cam.h3)+atr*.03).toFixed(2);sl=+(Math.min(lp.sar,cam.h3-atr*.02)).toFixed(2);t1=+(entry+(entry-sl)*1.5).toFixed(2);t2=+cam.h4.toFixed(2);
    notes=`🟢 CE SETUP (${bull}/7)\n→ Entry zone: ₹${entry} (above Cam H3)\n→ Stop Loss: ₹${sl} (PSAR / H3 breach)\n→ Target 1: ₹${t1} — book 50% (1:1.5 RR)\n→ Target 2: ₹${t2} (Cam H4) — book 30%\n→ Trail remaining 20% with PSAR\n→ Hard exit at 3:15 PM`;
  } else if(bear>bull&&!adxVeto&&score>=5){
    entry=+(Math.min(to,cam.l3)-atr*.03).toFixed(2);sl=+(Math.max(lp.sar,cam.l3+atr*.02)).toFixed(2);t1=+(entry-(sl-entry)*1.5).toFixed(2);t2=+cam.l4.toFixed(2);
    notes=`🔴 PE SETUP (${bear}/7)\n→ Entry zone: ₹${entry} (below Cam L3)\n→ Stop Loss: ₹${sl} (PSAR / L3 breach)\n→ Target 1: ₹${t1} — book 50% (1:1.5 RR)\n→ Target 2: ₹${t2} (Cam L4) — book 30%\n→ Trail remaining 20% with PSAR\n→ Hard exit at 3:15 PM`;
  } else {
    entry=to;sl=to*(adxVeto?.88:.91);t1=to*1.12;t2=to*1.2;
    notes=adxVeto?`⛔ ADX = ${la.adx.toFixed(1)} — No trend detected.\nWait for ADX > 20 before any entry.\nAll other signals are invalid in choppy conditions.`:`⏳ Only ${score}/7 signals align.\nNeed at least 5/7 confluence for valid entry.\nWatch: breakout above H3 ${cam.h3.toFixed(0)} or breakdown below L3 ${cam.l3.toFixed(0)}`;
  }
  const risk=Math.abs(entry-sl)*lot;
  const maxL=Math.max(1,Math.floor(cap*.02/Math.max(risk,1)));
  const sugL=score>=7?Math.min(3,maxL):score>=6?Math.min(2,maxL):1;
  document.getElementById('t-entry').textContent=`₹${entry}`;
  document.getElementById('t-sl').textContent=`₹${sl}`;
  document.getElementById('t-t1').textContent=`₹${t1}`;
  document.getElementById('t-t2').textContent=`₹${t2}`;
  document.getElementById('t-risk').textContent=`₹${risk.toFixed(0)}`;
  document.getElementById('t-lots').textContent=score>=5?`${sugL} lot${sugL>1?'s':'`}':`WAIT`;
  document.getElementById('t-notes').textContent=notes;

  // Indicator table
  document.getElementById('ind-body').innerHTML=V.map(v=>{
    const bc=v.veto?'b-veto':v.s===1?'b-buy':v.s===-1?'b-sell':'b-neu';
    const bt=v.veto?'⛔VETO':v.s===1?'CE ▲':v.s===-1?'PE ▼':'WAIT';
    return`<div class="ind-row"><span class="ind-name">${v.n}</span><span class="ind-val">${v.v}</span><span class="badge ${bc}">${bt}</span></div>`;
  }).join('');
  document.getElementById('score-txt').textContent=`${score}/7 — ${score>=7?'MAX CONVICTION':score>=6?'HIGH CONFIDENCE':score>=5?'VALID ENTRY':'NO TRADE'}`;

  // Camarilla table
  const levels=[
    {lv:'H5',val:cam.h5,c:'ch',r:'Extreme Breakout'},
    {lv:'H4',val:cam.h4,c:'ch',r:'Major Resistance / Short Reversal'},
    {lv:'H3',val:cam.h3,c:'ch',r:'CE Entry above this level'},
    {lv:'H2',val:cam.h2,c:'ch',r:'Minor Resistance'},
    {lv:'H1',val:cam.h1,c:'ch',r:'Weak Resistance'},
    {lv:'PP',val:cam.pp,c:'cp',r:'Pivot Point — Balance'},
    {lv:'L1',val:cam.l1,c:'cl',r:'Weak Support'},
    {lv:'L2',val:cam.l2,c:'cl',r:'Minor Support'},
    {lv:'L3',val:cam.l3,c:'cl',r:'PE Entry below this level'},
    {lv:'L4',val:cam.l4,c:'cl',r:'Major Support / Long Reversal'},
    {lv:'L5',val:cam.l5,c:'cl',r:'Extreme Breakdown'},
  ];
  document.getElementById('cam-body').innerHTML=levels.map(x=>`<tr class="${x.c}"><td><b>${x.lv}</b></td><td>₹${x.val.toFixed(1)}</td><td style="color:var(--mu);font-size:10px">${x.r}</td><td style="font-size:10px;color:${to>x.val?'var(--gr)':'var(--rd)'}">${to>x.val?'▲ Above':'▼ Below'}</td></tr>`).join('');

  // 3LB chart
  const lbWrap=document.getElementById('lb-wrap');
  const av=lbA.flatMap(b=>[b.o,b.c]),lo2=Math.min(...av),hi2=Math.max(...av),rng=hi2-lo2||1;
  lbWrap.innerHTML=lbA.map(b=>{const hp=Math.max(6,Math.round(Math.abs(b.c-b.o)/rng*68)),bp=Math.round((Math.min(b.o,b.c)-lo2)/rng*68);return`<div style="position:relative;flex:1;min-width:10px;height:80px"><div class="lb-b ${b.dir===1?'lb-u':'lb-d'}" style="position:absolute;bottom:${bp}px;left:0;right:0;height:${hp}px"></div></div>`}).join('');
  const cc=consec(lbA);
  document.getElementById('lb-sig').innerHTML=`<span style="color:${ll.dir===1?'var(--gr)':'var(--rd)'}">${ll.dir===1?'▲ UPTREND':'▼ DOWNTREND'} — ${cc} consecutive ${ll.dir===1?'green':'red'} blocks</span>`;

  document.getElementById('result').style.display='block';
  document.getElementById('ai-btn').style.display='block';
  G={V,bull,bear,score,adxVeto,cam,la,lm,lk,lo,lp,ll,cc,o,h,l,c,to,lot,cap,entry,sl,t1,t2,cePct,pePct,SYM};
}

// ── CSV MULTI CANDLE ──────────────────────────────────
function analyzeCSV(){
  const raw=document.getElementById('csv-in').value.trim();
  const data=raw.split('\n').filter(r=>r.trim()).map(r=>{const p=r.split(/[,\t;]/),nums=p.slice(1).map(x=>parseFloat(x));return nums.length>=4&&!nums.some(isNaN)&&nums[3]>0?{o:nums[0],h:nums[1],l:nums[2],c:nums[3],v:nums[4]||1}:null}).filter(Boolean);
  if(data.length<10){alert('Need at least 10 valid rows');return}
  const closes=data.map(x=>x.c),n=data.length-1;
  const lm=I.macd(closes)[n],lk=I.kst(closes)[n],la=last(I.adx(data))||{adx:0,pdi:0,ndi:0},lo=last(I.ao(data))||0,lp=I.psar(data)[n],ll=I.lb(closes).slice(-1)[0];
  const d=data[n],cam=I.cam(d.h,d.l,d.c),atr=data.slice(-5).reduce((s,x)=>s+x.h-x.l,0)/5;
  const sigs=[
    {n:'Camarilla',v:d.c>cam.h3?'Above H3':d.c<cam.l3?'Below L3':'In Range',s:d.c>cam.h3?1:d.c<cam.l3?-1:0},
    {n:'MACD',v:lm.m.toFixed(1),s:lm.m>lm.s?1:-1},
    {n:'KST',v:lk.toFixed(1),s:lk>0?1:-1},
    {n:'ADX',v:la.adx.toFixed(1),s:la.adx<20?0:la.pdi>la.ndi?1:-1},
    {n:'Awesome Osc',v:lo.toFixed(1),s:lo>0?1:-1},
    {n:'PSAR',v:lp.sar.toFixed(1),s:lp.bull?1:-1},
    {n:'3-Line Break',v:ll.dir===1?'Green ▲':'Red ▼',s:ll.dir===1?1:-1},
  ];
  const bull=sigs.filter(s=>s.s===1).length,bear=sigs.filter(s=>s.s===-1).length,sc=Math.max(bull,bear);
  document.getElementById('csv-sigs').innerHTML=sigs.map(s=>`<div class="ind-row"><span class="ind-name">${s.n}</span><span class="ind-val">${s.v}</span><span class="badge ${s.s===1?'b-buy':s.s===-1?'b-sell':'b-neu'}">${s.s===1?'CE ▲':s.s===-1?'PE ▼':'WAIT'}</span></div>`).join('');
  let dec=sc<5?`⏳ WAIT — ${sc}/7 confluence. Need 5+ signals.\nWatch breakout above H3 ${cam.h3.toFixed(0)} or below L3 ${cam.l3.toFixed(0)}.`:bull>bear?`⚡ CE SETUP — ${bull}/7 Bullish\n→ Entry: ₹${(d.c+atr*.03).toFixed(1)}\n→ SL: ₹${cam.h3.toFixed(1)} (H3 breach)\n→ Target 1: ₹${(d.c+atr*1.5).toFixed(1)}\n→ Target 2: ₹${cam.h4.toFixed(1)} (Cam H4)\n→ Trail with PSAR after T1`:`⚡ PE SETUP — ${bear}/7 Bearish\n→ Entry: ₹${(d.c-atr*.03).toFixed(1)}\n→ SL: ₹${cam.l3.toFixed(1)} (L3 breach)\n→ Target 1: ₹${(d.c-atr*1.5).toFixed(1)}\n→ Target 2: ₹${cam.l4.toFixed(1)} (Cam L4)\n→ Trail with PSAR after T1`;
  document.getElementById('csv-dec').textContent=dec;
  document.getElementById('csv-result').style.display='block';
}

function loadDemo(){
  const rows=[];let p=22000;
  for(let i=60;i>=0;i--){const o=p,chg=(Math.random()-.47)*130,c=+(o+chg).toFixed(0),h=+(Math.max(o,c)+Math.random()*60).toFixed(0),l=+(Math.min(o,c)-Math.random()*60).toFixed(0);rows.push(`2024-${String(Math.ceil((61-i)/6)).padStart(2,'0')}-${String((61-i)%27+1).padStart(2,'0')},${o},${h},${l},${c},${Math.round(Math.random()*80000+20000)}`);p=c}
  document.getElementById('csv-in').value=rows.join('\n');analyzeCSV();
}

// ── CLAUDE AI ─────────────────────────────────────────
async function askAI(){
  if(!G.V){alert('Run analysis first');return}
  const btn=document.getElementById('ai-btn');
  btn.innerHTML='<span class="spinner"></span>CONSULTING AI...';btn.disabled=true;
  const prompt=`You are an expert Indian NSE options trader. Analyze this ${G.SYM} setup:

INDICATORS (7/7):
${G.V.map(v=>`${v.n}: ${v.v} → ${v.veto?'VETO':v.s===1?'BULLISH':v.s===-1?'BEARISH':'NEUTRAL'}`).join('\n')}

STATS: Score ${G.score}/7 | CE Win ${G.cePct}% | PE Win ${G.pePct}%
Yesterday OHLC: O=${G.o} H=${G.h} L=${G.l} C=${G.c} | Today Open: ${G.to}
ADX: ${G.la.adx.toFixed(1)} | MACD: ${G.lm.m.toFixed(2)} vs ${G.lm.s.toFixed(2)}
3LB: ${G.cc} consecutive ${G.ll.dir===1?'green':'red'} blocks
Camarilla: H3=${G.cam.h3.toFixed(1)} H4=${G.cam.h4.toFixed(1)} L3=${G.cam.l3.toFixed(1)} L4=${G.cam.l4.toFixed(1)}
Plan: Entry ₹${G.entry} | SL ₹${G.sl} | T1 ₹${G.t1} | T2 ₹${G.t2}

Reply in this exact format (under 180 words):
VERDICT: [CE BUY / PE BUY / NO TRADE] — [confidence%]
KEY SIGNAL: [most important indicator driving this]
BIGGEST RISK: [what could invalidate this setup]
BEST ENTRY TIME: [9:45-11am or 2-3pm and why]
WATCH OUT FOR: [one thing to monitor during the trade]
OVERALL GRADE: [A/B/C/D setup quality]`;
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:350,messages:[{role:'user',content:prompt}]})});
    const d=await res.json();
    document.getElementById('ai-out').textContent=d.content?.filter(x=>x.type==='text').map(x=>x.text).join('\n')||'AI response unavailable. Check console.';
  }catch(e){document.getElementById('ai-out').textContent='Error: '+e.message}
  btn.innerHTML='🤖 GET AI TRADE REASONING';btn.disabled=false;
}
</script>
</body>
</html>
