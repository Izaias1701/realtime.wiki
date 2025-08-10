<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Índices RGB de Folhas — em tempo real</title>
<style>
  :root { --bg:#0b1116; --fg:#e8f0f7; --muted:#93a4b5; --card:#0f1720; --acc:#22c55e; --warn:#f59e0b; }
  *{box-sizing:border-box} html,body{height:100%}
  body{margin:0;background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}
  header{padding:16px 20px;border-bottom:1px solid #1f2a36;background:linear-gradient(180deg,#0f1720,#0b1116)}
  h1{margin:0;font-size:18px}
  .wrap{max-width:1100px;margin:0 auto;padding:20px}
  .grid{display:grid;gap:16px}
  @media (min-width:980px){ .grid{grid-template-columns:1.2fr .8fr} }
  .card{background:var(--card);border:1px solid #1f2a36;border-radius:14px;padding:14px}
  .row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
  button{background:var(--acc);color:#08210f;border:0;border-radius:10px;padding:10px 14px;cursor:pointer;font-weight:600}
  button.secondary{background:#223041;color:var(--fg)}
  button:disabled{opacity:.6;cursor:not-allowed}
  label{font-size:14px;color:var(--muted)}
  small{color:var(--muted)}
  table{width:100%;border-collapse:collapse;margin-top:10px;font-size:14px}
  th,td{border-bottom:1px solid #1f2a36;padding:8px;text-align:left}
  th{color:#c9d6e2}
  .kpi{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:10px}
  .pill{background:#122033;border:1px solid #1f2a36;border-radius:10px;padding:10px}
  .pill b{display:block;font-size:18px}
  .warning{color:var(--warn)}
  video,canvas{width:100%;max-height:60vh;border-radius:12px;border:1px solid #1f2a36;background:#000}
  details{margin-top:10px}
</style>
</head>
<body>
<header><h1>Índices RGB de Folhas — em tempo real</h1></header>

<div class="wrap grid">
  <section class="card">
    <div class="row">
      <button id="btnStart">Iniciar câmera</button>
      <button id="btnStop" class="secondary" disabled>Parar</button>
      <button id="btnSwitch" class="secondary" disabled>Trocar câmera</button>
      <button id="btnSnap" disabled>Capturar & Calcular</button>
      <label><input type="checkbox" id="chkLive" /> calcular continuamente</label>
      <input type="file" id="fileInput" accept="image/*">
    </div>
    <small>O processamento é local no seu aparelho. HTTPS é obrigatório para acesso à câmera (Netlify já fornece).</small>

    <div class="row" style="margin-top:10px">
      <div style="flex:1;min-width:280px">
        <video id="video" playsinline muted></video>
        <canvas id="canvas" hidden></canvas>
      </div>
      <div style="flex:1;min-width:280px">
        <canvas id="mask"></canvas>
      </div>
    </div>

    <details>
      <summary>Opções avançadas de segmentação (HSV)</summary>
      <div class="row" style="margin-top:10px">
        <label>V mín: <input type="number" id="vMin" step="0.01" min="0" max="1" value="0.18"></label>
        <label>S mín: <input type="number" id="sMin" step="0.01" min="0" max="1" value="0.08"></label>
        <label><input type="checkbox" id="enfGreen" checked /> exigir G &gt; R e G &gt; B</label>
        <small>Fallbacks: se <500 px, usa V&gt;0.14/S&gt;0.05; se ainda <500, V&gt;0.12.</small>
      </div>
    </details>

    <div class="row" style="margin-top:10px">
      <small id="status" class="warning"></small>
    </div>
  </section>

  <aside class="card">
    <div class="kpi">
      <div class="pill"><label>R médio</label><b id="rMean">—</b></div>
      <div class="pill"><label>G médio</label><b id="gMean">—</b></div>
      <div class="pill"><label>B médio</label><b id="bMean">—</b></div>
      <div class="pill"><label>Pixels folha</label><b id="pixCnt">—</b></div>
    </div>
    <div class="kpi" style="margin-top:10px">
      <div class="pill"><label>MGRVI</label><b id="mgrvi">—</b></div>
      <div class="pill"><label>RGBVI</label><b id="rgbvi">—</b></div>
      <div class="pill"><label>GLI</label><b id="gli">—</b></div>
      <div class="pill"><label>MExG</label><b id="mexg">—</b></div>
    </div>
    <div class="row" style="margin-top:12px">
      <button id="btnExport">Baixar CSV</button>
    </div>

    <table id="tbl">
      <thead>
        <tr>
          <th>Fonte</th><th>Pixels_folha</th>
          <th>R_médio</th><th>G_médio</th><th>B_médio</th>
          <th>MGRVI</th><th>RGBVI</th><th>GLI</th><th>MExG</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </aside>
</div>

<script>
const video = document.getElementById('video');
const canvas = document.getElementById('canvas');
const maskCV = document.getElementById('mask');
const rOut = document.getElementById('rMean'), gOut = document.getElementById('gMean'), bOut = document.getElementById('bMean');
const pixOut = document.getElementById('pixCnt'), mgrviOut = document.getElementById('mgrvi'), rgbviOut = document.getElementById('rgbvi'), gliOut = document.getElementById('gli'), mexgOut = document.getElementById('mexg');
const btnStart = document.getElementById('btnStart'), btnStop = document.getElementById('btnStop'), btnSnap = document.getElementById('btnSnap'), btnSwitch = document.getElementById('btnSwitch');
const btnExport = document.getElementById('btnExport'), chkLive = document.getElementById('chkLive');
const fileInput = document.getElementById('fileInput');
const statusEl = document.getElementById('status');
const vMinEl = document.getElementById('vMin'), sMinEl = document.getElementById('sMin'), enfGreenEl = document.getElementById('enfGreen');

let stream = null, raf = null, useBack = true;
let rows = []; // para exportar CSV

function toHSV(r,g,b){
  r/=255; g/=255; b/=255;
  const cmax=Math.max(r,g,b), cmin=Math.min(r,g,b), delta=cmax-cmin;
  const s = cmax === 0 ? 0 : (delta / cmax);
  const v = cmax;
  return {s,v};
}

function computeMaskAndStats(imgData){
  const {data, width, height} = imgData;
  const N = width*height;
  const vMin = parseFloat(vMinEl.value||"0.18");
  const sMin = parseFloat(sMinEl.value||"0.08");
  let mask = new Uint8ClampedArray(N);
  let cnt = 0;

  for(let i=0;i<N;i++){
    const r = data[4*i], g = data[4*i+1], b = data[4*i+2];
    const {s,v} = toHSV(r,g,b);
    const greenDominant = enfGreenEl.checked ? (g>r && g>b) : true;
    const ok = (v>vMin) && (s>sMin) && greenDominant;
    if(ok){ mask[i]=1; cnt++; }
  }
  if(cnt<500){
    mask.fill(0); cnt=0;
    for(let i=0;i<N;i++){
      const r = data[4*i], g = data[4*i+1], b = data[4*i+2];
      const {s,v} = toHSV(r,g,b);
      const ok = (v>0.14) && (s>0.05);
      if(ok){ mask[i]=1; cnt++; }
    }
  }
  if(cnt<500){
    mask.fill(0); cnt=0;
    for(let i=0;i<N;i++){
      const r = data[4*i], g = data[4*i+1], b = data[4*i+2];
      const {v} = toHSV(r,g,b);
      const ok = (v>0.12);
      if(ok){ mask[i]=1; cnt++; }
    }
  }

  let R=0,G=0,B=0;
  if(cnt>0){
    for(let i=0;i<N;i++){
      if(mask[i]){
        R += data[4*i];
        G += data[4*i+1];
        B += data[4*i+2];
      }
    }
    R/=cnt; G/=cnt; B/=cnt;
  } else { R=G=B=NaN; }

  function safeDiv(num,den){ return (den && !Number.isNaN(den) && den!==0) ? (num/den) : NaN; }
  const mgrvi = safeDiv(G*G - R*R, G*G + R*R);
  const rgbvi = safeDiv(G - (R*B), G + (R*B));
  const gli   = safeDiv(2*G - R - B, 2*G + R + B);
  const mexg  = 1.62*G - 0.884*R - 0.311*B;

  return {mask, cnt, R, G, B, mgrvi, rgbvi, gli, mexg, width, height};
}

function drawMask(mask, width, height){
  maskCV.width = width; maskCV.height = height;
  const ctx = maskCV.getContext('2d');
  const img = ctx.createImageData(width,height);
  for(let i=0;i<mask.length;i++){
    const v = mask[i] ? 255 : 0;
    img.data[4*i] = v; img.data[4*i+1] = v; img.data[4*i+2] = v; img.data[4*i+3] = 255;
  }
  ctx.putImageData(img,0,0);
}

function fmt(x, dec=6){ return Number.isFinite(x) ? x.toFixed(dec) : "nan"; }

function appendRow(name, res){
  const tr = document.createElement('tr');
  const tb = document.querySelector('#tbl tbody');
  const row = {
    "Fonte": name,
    "Pixels_folha": res.cnt,
    "R_médio": Number.isFinite(res.R)?res.R.toFixed(2):"nan",
    "G_médio": Number.isFinite(res.G)?res.G.toFixed(2):"nan",
    "B_médio": Number.isFinite(res.B)?res.B.toFixed(2):"nan",
    "MGRVI": fmt(res.mgrvi),
    "RGBVI": fmt(res.rgbvi),
    "GLI": fmt(res.gli),
    "MExG": fmt(res.mexg)
  };
  rows.push(row);
  Object.values(row).forEach(v=>{
    const td = document.createElement('td'); td.textContent = v; tr.appendChild(td);
  });
  tb.prepend(tr);
  rOut.textContent = row["R_médio"]; gOut.textContent = row["G_médio"]; bOut.textContent = row["B_médio"];
  pixOut.textContent = row["Pixels_folha"];
  mgrviOut.textContent = row["MGRVI"]; rgbviOut.textContent = row["RGBVI"];
  gliOut.textContent = row["GLI"]; mexgOut.textContent = row["MExG"];
}

async function startCamera(){
  statusEl.textContent = "";
  try{
    const devices = await navigator.mediaDevices.enumerateDevices();
    const cams = devices.filter(d=>d.kind==="videoinput");
    let constraints = { video: { facingMode: useBack ? "environment" : "user" }, audio:false };
    if(cams.length>0){
      // tenta usar a traseira pela label
      const target = cams.find(c=>/back|traseira|rear/i.test(c.label));
      if(target) constraints = { video: { deviceId: { exact: target.deviceId } }, audio:false };
    }
    stream = await navigator.mediaDevices.getUserMedia(constraints);
    video.srcObject = stream;
    await video.play();
    btnStop.disabled = false; btnSnap.disabled = false; btnSwitch.disabled = cams.length>1 ? false : true;
    if(chkLive.checked) loopIfNeeded();
  }catch(err){
    statusEl.textContent = "Não foi possível acessar a câmera: " + err.message;
  }
}
function stopCamera(){
  if(stream){ stream.getTracks().forEach(t=>t.stop()); }
  stream = null; if(raf){ cancelAnimationFrame(raf); raf=null; }
  btnStop.disabled = true; btnSnap.disabled = true;
}
async function switchCamera(){
  useBack = !useBack;
  stopCamera();
  await startCamera();
}
function loopIfNeeded(){
  if(!chkLive.checked || !stream) return;
  raf = requestAnimationFrame(loopIfNeeded);
  if(video.readyState < 2) return;
  canvas.width = video.videoWidth; canvas.height = video.videoHeight;
  const ctx = canvas.getContext('2d', { willReadFrequently: true });
  ctx.drawImage(video,0,0,canvas.width,canvas.height);
  const imgData = ctx.getImageData(0,0,canvas.width,canvas.height);
  const res = computeMaskAndStats(imgData);
  drawMask(res.mask, res.width, res.height);
  rOut.textContent = Number.isFinite(res.R)?res.R.toFixed(2):"—";
  gOut.textContent = Number.isFinite(res.G)?res.G.toFixed(2):"—";
  bOut.textContent = Number.isFinite(res.B)?res.B.toFixed(2):"—";
  pixOut.textContent = res.cnt || "—";
  mgrviOut.textContent = fmt(res.mgrvi);
  rgbviOut.textContent = fmt(res.rgbvi);
  gliOut.textContent = fmt(res.gli);
  mexgOut.textContent = fmt(res.mexg);
}
function captureOnce(){
  if(!stream || video.readyState<2){ statusEl.textContent="Câmera não iniciada."; return; }
  canvas.width = video.videoWidth; canvas.height = video.videoHeight;
  const ctx = canvas.getContext('2d', { willReadFrequently: true });
  ctx.drawImage(video,0,0,canvas.width,canvas.height);
  const imgData = ctx.getImageData(0,0,canvas.width,canvas.height);
  const res = computeMaskAndStats(imgData);
  drawMask(res.mask, res.width, res.height);
  appendRow("camera_"+new Date().toISOString().replace(/[:.]/g,"-")+".png", res);
}
function exportCSV(){
  if(rows.length===0){ statusEl.textContent="Nada para exportar ainda."; return; }
  const cols = Object.keys(rows[0]);
  const csv = [cols.join(",")].concat(rows.map(r=>cols.map(c=>r[c]).join(","))).join("\n");
  const blob = new Blob([csv], {type:"text/csv;charset=utf-8"});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = "indices_rgb_medias_realtime.csv";
  a.click();
  URL.revokeObjectURL(a.href);
}

btnStart.onclick = startCamera;
btnStop.onclick = stopCamera;
btnSwitch.onclick = switchCamera;
btnSnap.onclick = captureOnce;
chkLive.onchange = ()=>{ if(chkLive.checked){ loopIfNeeded(); } else if(raf){ cancelAnimationFrame(raf); raf=null; } };
btnExport.onclick = exportCSV;

fileInput.onchange = (e)=>{
  const f = e.target.files?.[0];
  if(!f) return;
  const img = new Image();
  img.onload = ()=>{
    canvas.width = img.width; canvas.height = img.height;
    const ctx = canvas.getContext('2d', { willReadFrequently: true });
    ctx.drawImage(img,0,0);
    const imgData = ctx.getImageData(0,0,canvas.width,canvas.height);
    const res = computeMaskAndStats(imgData);
    drawMask(res.mask, res.width, res.height);
    appendRow(f.name, res);
    statusEl.textContent = "";
  };
  img.onerror = ()=> statusEl.textContent = "Não foi possível ler a imagem.";
  img.src = URL.createObjectURL(f);
};
</script>
</body>
</html>
