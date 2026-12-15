<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROAD//SCOPE AI 道路巡檢系統</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;600;700&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">

<script src="https://cdn.jsdelivr.net/npm/onnxruntime-web/dist/ort.min.js"></script>

<style>
:root {
  --bg:#080b16;
  --panel:#11182a;
  --line:#263452;
  --text:#edf3ff;
  --muted:#9aa9c7;
  --cyan:#42e8ff;
  --purple:#9c72ff;
  --green:#008f45;
  --orange:#c96a00;
  --red:#c51f37;
  --gray:#586477;
}

* {
  box-sizing:border-box;
}

html {
  scroll-behavior:smooth;
}

body {
  margin:0;
  background:
    radial-gradient(ellipse at 80% 0%,#202052 0,transparent 36%),
    radial-gradient(ellipse at 0% 35%,#0a3445 0,transparent 32%),
    var(--bg);
  color:var(--text);
  font-family:"Noto Sans TC",Arial,sans-serif;
  line-height:1.7;
}

a {
  color:inherit;
  text-decoration:none;
}

button,input {
  font:inherit;
}

.wrap {
  width:min(1160px,calc(100% - 40px));
  margin:auto;
}

.mono,.eyebrow,.nav-brand,.score,.metric-value {
  font-family:"IBM Plex Mono",monospace;
}

.topbar {
  position:sticky;
  top:0;
  z-index:10;
  background:#080b16ee;
  backdrop-filter:blur(16px);
  border-bottom:1px solid var(--line);
}

.nav {
  height:70px;
  display:flex;
  align-items:center;
  justify-content:space-between;
}

.nav-brand {
  color:var(--cyan);
  font-weight:700;
  letter-spacing:.13em;
}

.nav-links {
  display:flex;
  gap:22px;
  color:var(--muted);
  font-size:13px;
}

.btn {
  display:inline-flex;
  align-items:center;
  justify-content:center;
  padding:12px 18px;
  border:1px solid var(--cyan);
  background:linear-gradient(110deg,#14394a,#28204a);
  color:white;
  border-radius:8px;
  font-weight:700;
  cursor:pointer;
  transition:.2s;
}

.btn:hover {
  transform:translateY(-2px);
  box-shadow:0 0 24px #42e8ff35;
}

.btn:disabled {
  opacity:.35;
  cursor:not-allowed;
}

.hero {
  padding:90px 0;
}

.hero-grid {
  display:grid;
  grid-template-columns:1.15fr .85fr;
  gap:42px;
  align-items:center;
}

.eyebrow {
  color:var(--cyan);
  font-size:12px;
  letter-spacing:.2em;
}

.hero h1 {
  font-size:clamp(38px,6vw,70px);
  line-height:1.2;
}

.hero h1 span {
  color:var(--cyan);
}

.hero p,.lead {
  color:var(--muted);
}

.hero-art {
  min-height:300px;
  border:1px solid #33466d;
  border-radius:18px;
  background:linear-gradient(145deg,#111b32,#111126);
  display:grid;
  place-items:center;
}

.radar {
  width:210px;
  height:210px;
  border:1px solid var(--cyan);
  border-radius:50%;
  background:repeating-radial-gradient(
    circle,transparent 0 32px,#42e8ff22 33px 34px
  );
}

.section {
  padding:70px 0;
  border-top:1px solid #26345288;
}

.section h2 {
  font-size:35px;
}

.cards {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:14px;
}

.card,.panel {
  background:linear-gradient(145deg,#141d32,#0e1424);
  border:1px solid var(--line);
  border-radius:13px;
  padding:20px;
}

.card p {
  color:var(--muted);
  font-size:13px;
}

.card .num {
  color:var(--cyan);
  font-family:monospace;
}

.legend {
  display:flex;
  flex-wrap:wrap;
  gap:15px;
  margin-top:20px;
}

.legend span {
  color:var(--muted);
  font-size:13px;
}

.swatch {
  display:inline-block;
  width:13px;
  height:13px;
  border-radius:3px;
  margin-right:5px;
}

.green {background:#00ff00}
.orange {background:#e47700}
.red {background:#d9273e}
.gray {background:#657084}

.table-wrap {
  overflow:auto;
  border:1px solid var(--line);
  border-radius:12px;
}

table {
  width:100%;
  border-collapse:collapse;
  min-width:700px;
  background:#10182a;
}

th,td {
  padding:14px;
  text-align:left;
  border-bottom:1px solid var(--line);
  font-size:13px;
}

th {
  background:#1a2540;
  color:var(--cyan);
}

.notice {
  padding:14px;
  border-left:3px solid var(--purple);
  background:#211b3b;
  color:#d6caff;
  margin-top:18px;
  font-size:13px;
}

.steps,.feature-grid {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:14px;
}

.step,.feature {
  padding:18px;
  border:1px solid var(--line);
  background:#10182a;
  border-radius:10px;
}

.step b,.feature .glyph {
  color:var(--cyan);
  font-family:monospace;
}

.test-panel {
  padding:24px;
  background:#11182a;
  border:1px solid #3a527e;
  border-radius:16px;
}

.test-grid {
  display:grid;
  grid-template-columns:.8fr 1.2fr;
  gap:22px;
}

.upload-zone {
  border:1px dashed #536b99;
  border-radius:12px;
  padding:22px;
  background:#0a1120;
  text-align:center;
}

.upload-zone p {
  color:var(--muted);
  font-size:13px;
}

#imageInput {
  max-width:100%;
  color:var(--muted);
}

#status {
  padding:12px;
  border-radius:8px;
  background:#0b1526;
  color:var(--cyan);
  font:12px monospace;
  margin:14px 0;
  min-height:42px;
}

.canvas-shell {
  background:#060a12;
  border:1px solid #31405e;
  border-radius:12px;
  overflow:hidden;
  min-height:270px;
}

#outputCanvas {
  width:100%;
  height:auto;
  display:block;
}

#report {
  display:none;
  margin-top:22px;
}

.report-top {
  display:flex;
  align-items:center;
  justify-content:space-between;
  flex-wrap:wrap;
}

.score {
  font-size:42px;
  color:var(--cyan);
  font-weight:700;
}

.risk {
  display:inline-block;
  padding:4px 10px;
  border-radius:4px;
  color:white;
  font-size:12px;
  font-weight:bold;
}

.risk.low {background:var(--green)}
.risk.mid {background:var(--orange)}
.risk.high {background:var(--red)}
.risk.na {background:var(--gray)}

.report-grid {
  display:grid;
  grid-template-columns:repeat(5,1fr);
  gap:10px;
  margin:18px 0;
}

.metric {
  background:#0a1222;
  border:1px solid #273957;
  padding:13px;
  border-radius:9px;
}

.metric label {
  display:block;
  color:var(--muted);
  font-size:11px;
}

.metric-value {
  font-size:22px;
  font-weight:700;
}

.report-copy {
  color:var(--muted);
  font-size:13px;
}

.report-actions {
  display:flex;
  gap:10px;
  flex-wrap:wrap;
}

.history {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin-top:18px;
}

.history-item {
  display:flex;
  gap:12px;
  align-items:center;
  border:1px solid var(--line);
  border-radius:9px;
  padding:10px;
}

.history-item img {
  width:74px;
  height:58px;
  object-fit:cover;
}

.foot {
  padding:34px 0;
  color:var(--muted);
  font-size:12px;
  border-top:1px solid var(--line);
}

@media(max-width:850px) {
  .hero-grid,.test-grid {
    grid-template-columns:1fr;
  }

  .cards,.steps,.feature-grid {
    grid-template-columns:repeat(2,1fr);
  }

  .report-grid {
    grid-template-columns:repeat(2,1fr);
  }

  .nav-links {
    display:none;
  }
}

@media(max-width:520px) {
  .cards,.steps,.feature-grid {
    grid-template-columns:1fr;
  }
}

@media(prefers-reduced-motion:reduce) {
  *,*::before,*::after {
    scroll-behavior:auto!important;
    transition:none!important;
    animation:none!important;
  }
}
</style>
</head>

<body>

<header class="topbar">
<div class="wrap nav">
<a class="nav-brand" href="#">ROAD//SCOPE AI</a>

<nav class="nav-links">
<a href="#ability">辨識能力</a>
<a href="#standards">評估標準</a>
<a href="#architecture">系統架構</a>
<a href="#test">實作測試</a>
</nav>

<a class="btn" href="#test">啟動測試 ↘</a>
</div>
</header>

<main>

<section class="hero">
<div class="wrap hero-grid">
<div>
<div class="eyebrow">ROAD SAFETY / VISION ANALYTICS</div>

<h1>
讓道路標線，<br>
<span>看得見風險。</span>
</h1>

<p>
以 YOLO 斑馬線辨識與原始影像像素分析，
評估標線狀態、駕駛視角完整度及道路空間風險。
所有照片推論皆在本機瀏覽器執行。
</p>

<a class="btn" href="#test">進入影像分析區 →</a>
</div>

<div class="hero-art">
<div class="radar"></div>
</div>
</div>
</section>

<section class="section" id="ability">
<div class="wrap">
<div class="eyebrow">01 / CORE CAPABILITIES</div>
<h2>核心 AI 辨識能力</h2>

<p class="lead">
本系統聚焦於斑馬線與駕駛視角的影像分析。
</p>

<div class="cards">

<div class="card">
<div class="num">CAPABILITY 01</div>
<h3>斑馬線偵測</h3>
<p>使用 YOLO 模型定位影像中的斑馬線候選區域。</p>
</div>

<div class="card">
<div class="num">CAPABILITY 02</div>
<h3>標線狀態分析</h3>
<p>從原始影像取樣分析亮度與局部對比。</p>
</div>

<div class="card">
<div class="num">CAPABILITY 03</div>
<h3>駕駛視角空間評估</h3>
<p>依偵測框位置、大小與影像邊界估算風險。</p>
</div>

<div class="card">
<div class="num">CAPABILITY 04</div>
<h3>風險分級報告</h3>
<p>依五項指標計分，彙整總分與改善建議。</p>
</div>

</div>

<div class="legend">
<span><i class="swatch green"></i>綠框：斑馬線偵測框</span>
<span>百分比：模型信心程度</span>
<span><i class="swatch green"></i>低風險</span>
<span><i class="swatch orange"></i>中風險</span>
<span><i class="swatch red"></i>高風險</span>
<span><i class="swatch gray"></i>未能判定</span>
</div>
</div>
</section>

<section class="section" id="standards">
<div class="wrap">
<div class="eyebrow">02 / SCORING RULES</div>
<h2>評估標準與分級</h2>

<p class="lead">
每項指標最高 20 分，總分 100 分。以下門檻為初版暫定值。
</p>

<div class="table-wrap">
<table>
<thead>
<tr>
<th>指標</th>
<th>暫定門檻</th>
<th>計分方式</th>
</tr>
</thead>

<tbody>
<tr>
<td>斑馬線偵測信心</td>
<td>≥ 0.50 / ≥ 0.35 / ≥ 0.25</td>
<td>20 / 15 / 10 分</td>
</tr>

<tr>
<td>標線清晰度</td>
<td>≥ 0.55 / ≥ 0.35</td>
<td>20 / 15 / 8 分</td>
</tr>

<tr>
<td>駕駛視角完整度</td>
<td>≥ 0.80 / ≥ 0.60</td>
<td>20 / 15 / 8 分</td>
</tr>

<tr>
<td>視線盲區比例</td>
<td>≤ 0.15 / ≤ 0.25</td>
<td>20 / 12 / 5 分</td>
</tr>

<tr>
<td>空間壓迫比例</td>
<td>≤ 0.30 / ≤ 0.45</td>
<td>20 / 12 / 5 分</td>
</tr>

<tr>
<td>總分分級</td>
<td>≥ 80 / ≥ 60 / &lt; 60</td>
<td>低 / 中 / 高風險</td>
</tr>
</tbody>
</table>
</div>

<div class="notice">
門檻為暫定值，不是道路工程法規標準。
可修改程式最上方 THRESHOLDS 常數。
</div>
</div>
</section>

<section class="section" id="scenarios">
<div class="wrap">
<div class="eyebrow">03 / RISK SCENARIOS</div>
<h2>交通風險與辨識場景</h2>

<div class="table-wrap">
<table>
<thead>
<tr>
<th>風險類別</th>
<th>辨識場景</th>
<th>偵測方式與結果</th>
</tr>
</thead>

<tbody>
<tr>
<td>標線褪色或磨損</td>
<td>白色區塊與路面對比偏低</td>
<td>分析偵測框內灰階對比。</td>
</tr>

<tr>
<td>光線過暗或過曝</td>
<td>整體亮度極端</td>
<td>以像素亮度與對比作為參考。</td>
</tr>

<tr>
<td>斑馬線被切掉或遮住</td>
<td>偵測框靠近影像邊界</td>
<td>依框的位置估算完整度。</td>
</tr>

<tr>
<td>視線盲區</td>
<td>目標落在影像邊緣</td>
<td>以周邊區域比例估算。</td>
</tr>

<tr>
<td>空間壓迫</td>
<td>偵測框占畫面比例偏大</td>
<td>以框面積占比估算。</td>
</tr>

<tr>
<td>綜合分級</td>
<td>五項指標加總</td>
<td>80 以上低風險，60–79 中風險，低於 60 高風險。</td>
</tr>

<tr>
<td>未偵測到斑馬線</td>
<td>沒有信心值達標的偵測框</td>
<td>顯示灰色未能判定。</td>
</tr>
</tbody>
</table>
</div>
</div>
</section>

<section class="section" id="limits">
<div class="wrap">
<div class="eyebrow">04 / CURRENT LIMITATIONS</div>
<h2>尚未支援的辨識項目</h2>

<div class="cards">

<div class="card">
<h3>紅綠燈號誌</h3>
<p>目前沒有號誌與燈色分類模型。</p>
</div>

<div class="card">
<h3>行人與車輛偵測</h3>
<p>目前模型未提供相關偵測類別。</p>
</div>

<div class="card">
<h3>未禮讓行人、違規停車</h3>
<p>需要新增行為辨識與時序資料。</p>
</div>

<div class="card">
<h3>機車未戴安全帽</h3>
<p>需要新增安全帽訓練類別與資料。</p>
</div>

</div>

<div class="notice">
上述功能需新增訓練類別與資料才能實現。
</div>
</div>
</section>

<section class="section" id="architecture">
<div class="wrap">
<div class="eyebrow">05 / MODEL PIPELINE</div>
<h2>教學與系統架構</h2>

<div class="steps">

<div class="step">
<b>STEP 01</b>
<strong>Roboflow 標註</strong>
<p>建立斑馬線資料集。</p>
</div>

<div class="step">
<b>STEP 02</b>
<strong>Google Colab 訓練 YOLO</strong>
<p>訓練並驗證模型。</p>
</div>

<div class="step">
<b>STEP 03</b>
<strong>匯出 ONNX</strong>
<p>輸出 best.onnx。</p>
</div>

<div class="step">
<b>STEP 04</b>
<strong>前端推論</strong>
<p>使用 ONNX Runtime Web。</p>
</div>

</div>

<div class="notice">
可修改程式最上方的 THRESHOLDS、MODEL_URL 與 MODEL_INPUT_SIZE。
</div>
</div>
</section>

<section class="section">
<div class="wrap">
<div class="eyebrow">06 / TECH FEATURES</div>
<h2>技術特色</h2>

<div class="feature-grid">

<div class="feature">
<div class="glyph">01 / LOCAL</div>
<h3>純地端推論</h3>
<p>照片不會由本頁上傳到伺服器。</p>
</div>

<div class="feature">
<div class="glyph">02 / YOLO</div>
<h3>YOLO 空間標定</h3>
<p>Letterbox、座標還原與 NMS。</p>
</div>

<div class="feature">
<div class="glyph">03 / PIXEL</div>
<h3>像素分析</h3>
<p>使用原始影像進行清晰度分析。</p>
</div>

</div>
</div>
</section>

<section class="section" id="test">
<div class="wrap">

<div class="eyebrow">07 / LIVE TEST BENCH</div>
<h2>實作測試區</h2>

<p class="lead">
請使用行車記錄器視角，鏡頭朝前水平拍攝。
</p>

<div class="test-panel">

<div class="legend">
<span><i class="swatch green"></i>斑馬線偵測框</span>
<span>百分比 = 模型信心程度</span>
</div>

<div class="test-grid">

<div>

<div class="upload-zone">
<h3>載入道路照片</h3>
<p>模型載入成功後才可上傳照片。</p>

<input
id="imageInput"
type="file"
accept="image/*"
disabled
>

<p class="mono">MODEL: best(1).onnx</p>
</div>

<div id="status" role="status">
MODEL // 正在載入模型…
</div>

<div class="notice">
拍攝提示：<br>
✓ 駕駛視角<br>
✓ 鏡頭朝前水平拍攝<br>
✓ 斑馬線完整入鏡<br>
✕ 避免俯拍或側拍<br>
✕ 避免逆光與夜間模糊
</div>

</div>

<div>

<div class="canvas-shell">
<canvas id="outputCanvas" width="640" height="360"></canvas>
</div>

<div id="report" class="panel">

<div class="report-top">
<div>
<h3>道路影像評估</h3>
<div id="reportLevel" class="risk na">未能判定</div>
</div>

<div>
<div class="score" id="reportScore">--</div>
<div>TOTAL / 100</div>
</div>
</div>

<div class="report-grid">

<div class="metric">
<label>斑馬線信心</label>
<div class="metric-value" id="mConfidence">--</div>
</div>

<div class="metric">
<label>標線清晰度</label>
<div class="metric-value" id="mClarity">--</div>
</div>

<div class="metric">
<label>視角完整度</label>
<div class="metric-value" id="mCompleteness">--</div>
</div>

<div class="metric">
<label>視線盲區比例</label>
<div class="metric-value" id="mBlind">--</div>
</div>

<div class="metric">
<label>空間壓迫比例</label>
<div class="metric-value" id="mPressure">--</div>
</div>

</div>

<p class="report-copy" id="reportTargets"></p>
<p class="report-copy" id="reportDetail"></p>
<p class="report-copy" id="reportAdvice"></p>

<div class="report-actions">
<button class="btn" id="downloadPng">下載 PNG</button>
<button class="btn" id="downloadTxt">下載 TXT</button>
</div>

</div>
</div>
</div>

<div style="margin-top:22px">
<h3>歷史紀錄</h3>
<div id="history" class="history">
<p>尚無辨識紀錄。</p>
</div>
</div>

</div>
</div>
</section>

</main>

<footer class="foot">
<div class="wrap">
<strong>ROAD//SCOPE AI</strong><br>
道路斑馬線影像分析原型。<br>
本系統為輔助分析展示，不構成正式道路安全鑑定。
</div>
</footer>

<script>
"use strict";

/* =============================
   可調整常數
============================= */

const MODEL_URL = "./best(1).onnx";

const MODEL_INPUT_SIZE = 640;

const THRESHOLDS = {
  confidence: 0.25,
  nmsIou: 0.45,

  confidenceHigh: 0.50,
  confidenceMid: 0.35,

  clarityHigh: 0.55,
  clarityMid: 0.35,

  blindLow: 0.15,
  blindMid: 0.25,

  pressureLow: 0.30,
  pressureMid: 0.45,

  completenessHigh: 0.80,
  completenessMid: 0.60
};

/* =============================
   全域變數
============================= */

const $ = id => document.getElementById(id);

const imageInput = $("imageInput");
const statusEl = $("status");
const canvas = $("outputCanvas");
const ctx = canvas.getContext("2d");
const report = $("report");

let session = null;
let inputName = null;

let originalImage = null;
let lastDetections = [];
let lastReport = null;
let lastObjectUrl = null;

const historyItems = [];

/* =============================
   基礎函式
============================= */

function setStatus(message) {
  statusEl.textContent = message;
}

function clamp(v,min,max) {
  return Math.max(min,Math.min(max,v));
}

function area(b) {
  return Math.max(0,b.x2-b.x1) *
         Math.max(0,b.y2-b.y1);
}

function iou(a,b) {

  const x1 = Math.max(a.x1,b.x1);
  const y1 = Math.max(a.y1,b.y1);
  const x2 = Math.min(a.x2,b.x2);
  const y2 = Math.min(a.y2,b.y2);

  const inter =
    Math.max(0,x2-x1) *
    Math.max(0,y2-y1);

  return inter /
    (area(a)+area(b)-inter+1e-8);
}

/* =============================
   單類別 NMS
============================= */

function nms(boxes,threshold) {

  const sorted = [...boxes].sort(
    (a,b) => b.score-a.score
  );

  const keep = [];

  while(sorted.length) {

    const b = sorted.shift();
    keep.push(b);

    for(let i=sorted.length-1;i>=0;i--) {

      if(iou(b,sorted[i])>threshold) {
        sorted.splice(i,1);
      }
    }
  }

  return keep;
}

/* =============================
   Letterbox 前處理
============================= */

function letterbox(image,size) {

  const scale = Math.min(
    size/image.width,
    size/image.height
  );

  const nw = Math.round(image.width*scale);
  const nh = Math.round(image.height*scale);

  const dx = (size-nw)/2;
  const dy = (size-nh)/2;

  const c = document.createElement("canvas");

  c.width = size;
  c.height = size;

  const x = c.getContext("2d");

  x.fillStyle = "rgb(114,114,114)";
  x.fillRect(0,0,size,size);

  x.drawImage(image,dx,dy,nw,nh);

  const data = x.getImageData(
    0,0,size,size
  ).data;

  const input = new Float32Array(
    3*size*size
  );

  for(let i=0;i<size*size;i++) {

    input[i] = data[i*4]/255;

    input[size*size+i] =
      data[i*4+1]/255;

    input[2*size*size+i] =
      data[i*4+2]/255;
  }

  return {
    tensor:input,
    scale,
    dx,
    dy
  };
}

/* =============================
   YOLO 輸出解碼
============================= */

function decodeOutput(
  tensor,
  meta,
  lb,
  imgW,
  imgH
) {

  const dims = meta.dims.map(Number);

  if(dims.length!==3) {
    throw new Error(
      "模型輸出不是支援的三維 YOLO 格式。"
    );
  }

  const d1 = dims[1];
  const d2 = dims[2];

  const transposed =
    d1<=256 && d2>d1;

  const features =
    transposed ? d1 : d2;

  const count =
    transposed ? d2 : d1;

  if(features<5) {
    throw new Error(
      "模型輸出特徵數不足。"
    );
  }

  const data = tensor.data;
  const boxes = [];

  const get = (r,c) =>
    transposed
      ? data[c*count+r]
      : data[r*features+c];

  for(let r=0;r<count;r++) {

    const cx = get(r,0);
    const cy = get(r,1);
    const w = get(r,2);
    const h = get(r,3);

    let score = 0;

    if(features===5) {
      score = get(r,4);
    } else {
      for(let k=4;k<features;k++) {
        score = Math.max(
          score,
          get(r,k)
        );
      }
    }

    if(!Number.isFinite(score)) continue;

    if(score>1) {
      score = 1/(1+Math.exp(-score));
    }

    if(score<THRESHOLDS.confidence) {
      continue;
    }

    // 座標還原至原始圖片

    const x1 =
      (cx-w/2-lb.dx)/lb.scale;

    const y1 =
      (cy-h/2-lb.dy)/lb.scale;

    const x2 =
      (cx+w/2-lb.dx)/lb.scale;

    const y2 =
      (cy+h/2-lb.dy)/lb.scale;

    const b = {
      x1:clamp(x1,0,imgW),
      y1:clamp(y1,0,imgH),
      x2:clamp(x2,0,imgW),
      y2:clamp(y2,0,imgH),
      score
    };

    if(area(b)>4) {
      boxes.push(b);
    }
  }

  return nms(
    boxes,
    THRESHOLDS.nmsIou
  );
}

/* =============================
   原圖像素分析
============================= */

function clarityFromOriginal(box) {

  const c = document.createElement("canvas");

  const w = 128;
  const h = 128;

  c.width = w;
  c.height = h;

  const x = c.getContext("2d",{
    willReadFrequently:true
  });

  x.drawImage(
    originalImage,
    box.x1,
    box.y1,
    Math.max(1,box.x2-box.x1),
    Math.max(1,box.y2-box.y1),
    0,0,w,h
  );

  const d = x.getImageData(
    0,0,w,h
  ).data;

  const gray = new Float32Array(w*h);

  let mean = 0;

  for(let i=0;i<w*h;i++) {

    gray[i] =
      .299*d[i*4] +
      .587*d[i*4+1] +
      .114*d[i*4+2];

    mean += gray[i];
  }

  mean /= w*h;

  let variance = 0;
  let edge = 0;
  let n = 0;

  for(let y=1;y<h-1;y++) {

    for(let xx=1;xx<w-1;xx++) {

      const i = y*w+xx;

      variance +=
        (gray[i]-mean)**2;

      edge +=
        Math.abs(gray[i+1]-gray[i-1])+
        Math.abs(gray[i+w]-gray[i-w]);

      n++;
    }
  }

  const contrast =
    Math.sqrt(variance/n)/64;

  const gradient =
    (edge/n)/90;

  return clamp(
    .55*contrast+.45*gradient,
    0,1
  );
}

/* =============================
   五項指標評分
============================= */

function scoreBand(value,high,mid) {

  return value>=high ? 20 :
         value>=mid ? 15 : 8;
}

function analyze(dets) {

  const b = dets[0];

  const conf = b.score;

  const clarity =
    clarityFromOriginal(b);

  const W = originalImage.width;
  const H = originalImage.height;

  const bw = b.x2-b.x1;
  const bh = b.y2-b.y1;

  const margin = Math.min(
    b.x1/W,
    b.y1/H,
    (W-b.x2)/W,
    (H-b.y2)/H
  );

  const completeness =
    clamp(margin/.12,0,1);

  const edgeBand = .12;

  const edgeArea =
    Math.max(
      0,
      Math.min(b.x2,W*edgeBand)-b.x1
    )*bh +

    Math.max(
      0,
      b.x2-Math.max(b.x1,W*(1-edgeBand))
    )*bh +

    Math.max(
      0,
      Math.min(b.y2,H*edgeBand)-b.y1
    )*bw +

    Math.max(
      0,
      b.y2-Math.max(b.y1,H*(1-edgeBand))
    )*bw;

  const blind = clamp(
    edgeArea/(area(b)+1e-8),
    0,1
  );

  const pressure = clamp(
    area(b)/(W*H),
    0,1
  );

  const s1 =
    conf>=THRESHOLDS.confidenceHigh ? 20 :
    conf>=THRESHOLDS.confidenceMid ? 15 : 10;

  const s2 = scoreBand(
    clarity,
    THRESHOLDS.clarityHigh,
    THRESHOLDS.clarityMid
  );

  const s3 = scoreBand(
    completeness,
    THRESHOLDS.completenessHigh,
    THRESHOLDS.completenessMid
  );

  const s4 =
    blind<=THRESHOLDS.blindLow ? 20 :
    blind<=THRESHOLDS.blindMid ? 12 : 5;

  const s5 =
    pressure<=THRESHOLDS.pressureLow ? 20 :
    pressure<=THRESHOLDS.pressureMid ? 12 : 5;

  const total =
    s1+s2+s3+s4+s5;

  const level =
    total>=80 ? "低風險" :
    total>=60 ? "中風險" :
    "高風險";

  const advice = [];

  if(clarity<THRESHOLDS.clarityMid) {
    advice.push("標線對比偏低，建議改善標線維護。");
  }

  if(completeness<THRESHOLDS.completenessMid) {
    advice.push("斑馬線可能未完整入鏡。");
  }

  if(blind>THRESHOLDS.blindMid) {
    advice.push("偵測區域靠近畫面邊緣。");
  }

  if(pressure>THRESHOLDS.pressureMid) {
    advice.push("偵測框占畫面比例偏高。");
  }

  if(!advice.length) {
    advice.push(
      "目前五項影像指標未觸發較低分門檻。"
    );
  }

  return {
    conf,
    clarity,
    completeness,
    blind,
    pressure,
    scores:[s1,s2,s3,s4,s5],
    total,
    level,
    advice
  };
}

/* =============================
   畫面標註
============================= */

function drawResult(dets) {

  canvas.width = originalImage.width;
  canvas.height = originalImage.height;

  ctx.drawImage(originalImage,0,0);

  ctx.lineWidth = Math.max(
    3,
    Math.round(canvas.width/300)
  );

  ctx.font =
    `bold ${Math.max(16,canvas.width/45)}px Arial`;

  dets.forEach(b=>{

    ctx.strokeStyle = "#00FF00";
    ctx.fillStyle = "#00FF00";

    ctx.strokeRect(
      b.x1,
      b.y1,
      b.x2-b.x1,
      b.y2-b.y1
    );

    const label =
      `ZEBRA ${Math.round(b.score*100)}%`;

    const tw =
      ctx.measureText(label).width+14;

    const th =
      Math.max(25,canvas.width/32);

    ctx.fillRect(
      b.x1,
      Math.max(0,b.y1-th),
      tw,
      th
    );

    ctx.fillStyle = "#07120a";

    ctx.fillText(
      label,
      b.x1+7,
      Math.max(18,b.y1-7)
    );
  });
}

/* =============================
   報告產生
============================= */

function renderReport(dets) {

  report.style.display = "block";

  if(!dets.length) {

    $("reportLevel").className = "risk na";
    $("reportLevel").textContent = "未能判定";

    $("reportScore").textContent = "--";

    [
      "mConfidence",
      "mClarity",
      "mCompleteness",
      "mBlind",
      "mPressure"
    ].forEach(id=>{
      $(id).textContent = "--";
    });

    $("reportTargets").textContent =
      "未偵測到信心值達標的斑馬線框。";

    $("reportDetail").textContent =
      "可能原因：拍攝角度、遮擋、光線或模型限制。";

    $("reportAdvice").textContent =
      "建議使用駕駛視角重新拍攝。";

    lastReport = null;
    return;
  }

  const r = analyze(dets);

  lastReport = r;

  $("reportLevel").className =
    "risk "+
    (r.total>=80 ? "low" :
     r.total>=60 ? "mid" : "high");

  $("reportLevel").textContent = r.level;

  $("reportScore").textContent = r.total;

  $("mConfidence").textContent =
    (r.conf*100).toFixed(1)+"%";

  $("mClarity").textContent =
    (r.clarity*100).toFixed(0)+"%";

  $("mCompleteness").textContent =
    (r.completeness*100).toFixed(0)+"%";

  $("mBlind").textContent =
    (r.blind*100).toFixed(0)+"%";

  $("mPressure").textContent =
    (r.pressure*100).toFixed(0)+"%";

  $("reportTargets").textContent =
    `偵測到 ${dets.length} 個候選框；`+
    `最高信心 ${(r.conf*100).toFixed(1)}%。`+
    `各項得分：${r.scores.join(" / ")}。`;

  $("reportDetail").textContent =
    `清晰度 ${r.clarity.toFixed(2)}、`+
    `視角完整度 ${r.completeness.toFixed(2)}、`+
    `盲區代理比例 ${r.blind.toFixed(2)}、`+
    `空間壓迫比例 ${r.pressure.toFixed(2)}。`;

  $("reportAdvice").textContent =
    "建議："+r.advice.join(" ");
}

/* =============================
   歷史紀錄
============================= */

function addHistory() {

  const item = {
    thumb:canvas.toDataURL("image/jpeg",.55),
    level:lastReport ? lastReport.level : "未能判定",
    score:lastReport ? lastReport.total : "--",
    time:new Date().toLocaleTimeString("zh-TW")
  };

  historyItems.unshift(item);

  if(historyItems.length>6) {
    historyItems.pop();
  }

  $("history").innerHTML = "";

  historyItems.forEach(h=>{

    const div = document.createElement("div");
    div.className = "history-item";

    const img = document.createElement("img");
    img.src = h.thumb;

    const txt = document.createElement("div");

    const strong = document.createElement("strong");
    strong.textContent =
      `${h.level} / ${h.score}`;

    const small = document.createElement("small");
    small.textContent = h.time;

    txt.append(strong,small);
    div.append(img,txt);

    $("history").append(div);
  });
}

/* =============================
   下載功能
============================= */

function downloadBlob(blob,name) {

  const url = URL.createObjectURL(blob);

  const a = document.createElement("a");

  a.href = url;
  a.download = name;
  a.click();

  setTimeout(()=>{
    URL.revokeObjectURL(url);
  },1000);
}

$("downloadPng").addEventListener(
  "click",
  ()=>{
    canvas.toBlob(blob=>{
      if(blob) {
        downloadBlob(
          blob,
          "road-scope-annotated.png"
        );
      }
    },"image/png");
  }
);

$("downloadTxt").addEventListener(
  "click",
  ()=>{

    const r = lastReport;

    const content = r
      ? `ROAD//SCOPE AI 道路影像評估報告

時間：${new Date().toLocaleString("zh-TW")}
風險等級：${r.level}
總分：${r.total}/100

斑馬線信心：${(r.conf*100).toFixed(1)}%
標線清晰度：${(r.clarity*100).toFixed(0)}%
視角完整度：${(r.completeness*100).toFixed(0)}%
視線盲區比例：${(r.blind*100).toFixed(0)}%
空間壓迫比例：${(r.pressure*100).toFixed(0)}%

各項得分：${r.scores.join(", ")}

建議：
${r.advice.join("\n")}

注意：本報告為影像代理指標。
`
      : "未偵測到斑馬線，無法判定總分。";

    downloadBlob(
      new Blob([content],{
        type:"text/plain;charset=utf-8"
      }),
      "road-scope-report.txt"
    );
  }
);

/* =============================
   ONNX 模型載入
============================= */

async function loadModel() {

  try {

    if(!window.ort) {
      throw new Error(
        "ONNX Runtime Web 載入失敗。"
      );
    }

    ort.env.wasm.wasmPaths =
      "https://cdn.jsdelivr.net/npm/onnxruntime-web/dist/";

    session = await ort.InferenceSession.create(
      MODEL_URL,
      {
        executionProviders:["wasm"],
        graphOptimizationLevel:"all"
      }
    );

    inputName = session.inputNames[0];

    imageInput.disabled = false;

    setStatus(
      "MODEL // 載入完成，請選擇道路照片。"
    );

  } catch(err) {

    setStatus(
      "MODEL ERROR // "+err.message+
      "。請確認模型檔案與 index.html 位於同一資料夾。"
    );
  }
}

/* =============================
   使用者選擇圖片
============================= */

imageInput.addEventListener(
  "change",
  async e=>{

    const file = e.target.files?.[0];

    if(!file) return;

    if(!session) {
      setStatus("模型尚未載入。");
      return;
    }

    try {

      setStatus("IMAGE // 正在讀取影像…");

      if(lastObjectUrl) {
        URL.revokeObjectURL(lastObjectUrl);
      }

      lastObjectUrl =
        URL.createObjectURL(file);

      const img = new Image();

      img.src = lastObjectUrl;

      await img.decode();

      originalImage = img;

      setStatus(
        "INFERENCE // Letterbox 前處理與模型推論中…"
      );

      const lb = letterbox(
        img,
        MODEL_INPUT_SIZE
      );

      const inputTensor = new ort.Tensor(
        "float32",
        lb.tensor,
        [1,3,MODEL_INPUT_SIZE,MODEL_INPUT_SIZE]
      );

      const feeds = {
        [inputName]:inputTensor
      };

      const results = await session.run(feeds);

      const outputName = session.outputNames[0];

      const output = results[outputName];

      lastDetections = decodeOutput(
        output,
        {dims:output.dims},
        lb,
        img.width,
        img.height
      );

      drawResult(lastDetections);

      renderReport(lastDetections);

      addHistory();

      setStatus(
        `DONE // ${lastDetections.length} 個候選框。`
      );

    } catch(err) {

      console.error(err);

      setStatus(
        "INFERENCE ERROR // "+err.message
      );
    }
  }
);

/* =============================
   初始化
============================= */

ctx.fillStyle = "#9aa9c7";
ctx.font = "14px monospace";
ctx.textAlign = "center";

ctx.fillText(
  "WAITING FOR IMAGE INPUT",
  canvas.width/2,
  canvas.height/2
);

loadModel();

</script>
</body>
</html>
