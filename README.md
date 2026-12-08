<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kalkulator Titik Didih Larutan</title>
<style>
  :root{
    --bg1:#0f172a; --bg2:#1e3a8a; --card:#ffffff; --text:#0f172a; --muted:#64748b;
    --primary:#2563eb; --primary-d:#1d4ed8; --accent:#f97316; --line:#e2e8f0;
    --ok:#16a34a; --err:#dc2626; --soft:#eff6ff;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{
    font-family:"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif;
    min-height:100vh; color:var(--text);
    background:linear-gradient(135deg,var(--bg1),var(--bg2));
    padding:24px 16px 48px;
  }
  .wrap{max-width:860px;margin:0 auto}
  header{text-align:center;color:#fff;margin-bottom:24px}
  header .badge{display:inline-block;background:rgba(255,255,255,.15);padding:6px 14px;border-radius:999px;font-size:13px;letter-spacing:.5px;margin-bottom:12px}
  header h1{font-size:clamp(26px,5vw,40px);line-height:1.15}
  header p{margin-top:10px;color:#cbd5e1;font-size:15px}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:20px}
  @media(max-width:760px){.grid{grid-template-columns:1fr}}
  .card{background:var(--card);border-radius:20px;padding:22px;box-shadow:0 20px 40px rgba(0,0,0,.25)}
  .card h2{font-size:18px;margin-bottom:16px;display:flex;align-items:center;gap:8px}
  .field{margin-bottom:14px}
  label{display:block;font-size:13px;font-weight:600;color:#334155;margin-bottom:6px}
  input,select{
    width:100%;padding:12px 14px;font-size:15px;border:2px solid var(--line);border-radius:12px;
    background:#fff;color:var(--text);outline:none;transition:.2s;
  }
  input:focus,select:focus{border-color:var(--primary);box-shadow:0 0 0 4px rgba(37,99,235,.15)}
  input[readonly]{background:#f8fafc;color:var(--muted)}
  .row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  .hint{font-size:12px;color:var(--muted);margin-top:4px}
  .btns{display:flex;gap:10px;margin-top:6px}
  button{
    flex:1;padding:13px;font-size:15px;font-weight:700;border:none;border-radius:12px;cursor:pointer;transition:.2s;
  }
  .btn-main{background:linear-gradient(135deg,var(--primary),var(--primary-d));color:#fff}
  .btn-main:hover{transform:translateY(-2px);box-shadow:0 8px 18px rgba(37,99,235,.4)}
  .btn-sub{background:#f1f5f9;color:#334155;max-width:110px}
  .btn-sub:hover{background:#e2e8f0}
  .hidden{display:none}
  .error{background:#fef2f2;color:var(--err);border:1px solid #fecaca;padding:10px 12px;border-radius:10px;font-size:13px;margin-bottom:12px}
  .empty{color:var(--muted);text-align:center;padding:40px 10px;font-size:14px}
  .empty .big{font-size:44px;display:block;margin-bottom:8px}
  .result-main{
    background:linear-gradient(135deg,#fff7ed,#ffedd5);border:2px solid #fdba74;border-radius:16px;
    padding:16px;text-align:center;margin-bottom:14px;
  }
  .result-main small{color:#9a3412;font-weight:600}
  .result-main .val{font-size:34px;font-weight:800;color:var(--accent);margin-top:4px}
  .stats{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px}
  .stat{background:var(--soft);border-radius:12px;padding:12px;text-align:center}
  .stat small{display:block;color:var(--muted);font-size:12px}
  .stat b{font-size:18px;color:var(--primary-d)}
  .thermo{margin:14px 0}
  .thermo .bar{height:14px;background:#e2e8f0;border-radius:999px;overflow:hidden;position:relative}
  .thermo .fill{height:100%;width:0;background:linear-gradient(90deg,#38bdf8,#f97316,#ef4444);border-radius:999px;transition:width .8s ease}
  .thermo .labels{display:flex;justify-content:space-between;font-size:12px;color:var(--muted);margin-top:6px}
  details{margin-top:6px;border:1px solid var(--line);border-radius:12px;padding:10px 14px;background:#f8fafc}
  summary{cursor:pointer;font-weight:700;font-size:14px;color:#334155}
  .steps{margin-top:10px;font-size:14px;line-height:1.7}
  .steps div{padding:6px 0;border-bottom:1px dashed var(--line)}
  .steps div:last-child{border:none}
  .steps code{background:#e0e7ff;color:#3730a3;padding:2px 6px;border-radius:6px;font-family:Consolas,monospace;font-size:13px}
  .formula{background:#0f172a;color:#e2e8f0;border-radius:14px;padding:14px 16px;margin-top:20px;font-size:14px;line-height:1.8}
  .formula b{color:#fbbf24}
  footer{text-align:center;color:#94a3b8;font-size:12px;margin-top:22px}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <span class="badge">🧪 Kimia • Sifat Koligatif Larutan</span>
    <h1>Kalkulator Titik Didih Larutan</h1>
    <p>Hitung kenaikan titik didih (ΔTb) dan titik didih larutan dengan langkah-langkah yang jelas.</p>
  </header>

  <div class="grid">
    <!-- INPUT -->
    <section class="card">
      <h2>⚙️ Data Larutan</h2>
      <div id="error" class="error hidden"></div>

      <div class="field">
        <label for="solvent">Pelarut</label>
        <select id="solvent"></select>
        <div class="hint" id="solventInfo"></div>
      </div>

      <div class="field">
        <label for="solute">Zat Terlarut</label>
        <select id="solute"></select>
      </div>

      <div class="row">
        <div class="field">
          <label for="mr">Mr Zat Terlarut</label>
          <input type="number" id="mr" min="0" step="any" placeholder="mis. 180">
        </div>
        <div class="field">
          <label for="type">Jenis Zat</label>
          <select id="type">
            <option value="non">Nonelektrolit</option>
            <option value="elek">Elektrolit</option>
          </select>
        </div>
      </div>

      <div id="elekBox" class="row hidden">
        <div class="field">
          <label for="ion">Jumlah ion (n)</label>
          <input type="number" id="ion" min="2" step="1" value="2">
        </div>
        <div class="field">
          <label for="alpha">Derajat ionisasi (α)</label>
          <input type="number" id="alpha" min="0" max="1" step="any" value="1">
          <div class="hint">0 sampai 1</div>
        </div>
      </div>

      <div class="row">
        <div class="field">
          <label for="massSolute">Massa zat terlarut (g)</label>
          <input type="number" id="massSolute" min="0" step="any" placeholder="mis. 18">
        </div>
        <div class="field">
          <label for="massSolvent">Massa pelarut (g)</label>
          <input type="number" id="massSolvent" min="0" step="any" placeholder="mis. 500">
        </div>
      </div>

      <div class="field">
        <label for="kb">Tetapan Kb (°C kg/mol)</label>
        <input type="number" id="kb" min="0" step="any">
        <div class="hint">Terisi otomatis sesuai pelarut, dapat diubah manual.</div>
      </div>

      <div class="btns">
        <button class="btn-main" id="btnCalc">Hitung</button>
        <button class="btn-sub" id="btnReset">Reset</button>
      </div>
    </section>

    <!-- OUTPUT -->
    <section class="card">
      <h2>📊 Hasil Perhitungan</h2>
      <div id="empty" class="empty">
        <span class="big">🌡️</span>
        Isi data di samping lalu tekan <b>Hitung</b>.
      </div>
      <div id="result" class="hidden">
        <div class="result-main">
          <small>Titik didih larutan (Tb)</small>
          <div class="val" id="outTb">-</div>
        </div>
        <div class="stats">
          <div class="stat"><small>Kenaikan (ΔTb)</small><b id="outDt">-</b></div>
          <div class="stat"><small>Molalitas (m)</small><b id="outM">-</b></div>
          <div class="stat"><small>Faktor van't Hoff (i)</small><b id="outI">-</b></div>
          <div class="stat"><small>Mol zat terlarut</small><b id="outMol">-</b></div>
        </div>
        <div class="thermo">
          <div class="bar"><div class="fill" id="fill"></div></div>
          <div class="labels"><span id="lblPure"></span><span id="lblSol"></span></div>
        </div>
        <details open>
          <summary>📝 Langkah penyelesaian</summary>
          <div class="steps" id="steps"></div>
        </details>
      </div>
    </section>
  </div>

  <div class="formula">
    <b>Rumus:</b><br>
    Molalitas: <b>m = (massa / Mr) × (1000 / massa pelarut dalam g)</b><br>
    Nonelektrolit: <b>ΔTb = Kb × m</b><br>
    Elektrolit: <b>ΔTb = Kb × m × i</b>, dengan <b>i = 1 + (n − 1)α</b><br>
    Titik didih larutan: <b>Tb = Tb pelarut + ΔTb</b>
  </div>

  <footer>Nilai Kb dan titik didih pelarut diambil dari data umum pada tekanan 1 atm.</footer>
</div>

<script>
  const solvents = [
    {name:"Air (H₂O)", tb:100, kb:0.52},
    {name:"Etanol (C₂H₅OH)", tb:78.4, kb:1.22},
    {name:"Benzena (C₆H₆)", tb:80.1, kb:2.53},
    {name:"Asam asetat (CH₃COOH)", tb:118.1, kb:3.07},
    {name:"Kloroform (CHCl₃)", tb:61.2, kb:3.63},
    {name:"Karbon tetraklorida (CCl₄)", tb:76.7, kb:5.03}
  ];
  const solutes = [
    {name:"Glukosa (C₆H₁₂O₆)", mr:180, type:"non", n:1},
    {name:"Urea (CO(NH₂)₂)", mr:60, type:"non", n:1},
    {name:"Sukrosa (C₁₂H₂₂O₁₁)", mr:342, type:"non", n:1},
    {name:"NaCl", mr:58.5, type:"elek", n:2},
    {name:"KCl", mr:74.5, type:"elek", n:2},
    {name:"MgCl₂", mr:95, type:"elek", n:3},
    {name:"CaCl₂", mr:111, type:"elek", n:3},
    {name:"Al₂(SO₄)₃", mr:342, type:"elek", n:5},
    {name:"Lainnya (isi manual)", mr:"", type:"non", n:2}
  ];

  const $ = id => document.getElementById(id);
  const fmt = (x, d=4) => Number(x.toFixed(d)).toString();

  solvents.forEach((s,i)=>$("solvent").add(new Option(s.name,i)));
  solutes.forEach((s,i)=>$("solute").add(new Option(s.name,i)));

  function applySolvent(){
    const s = solvents[$("solvent").value];
    $("kb").value = s.kb;
    $("solventInfo").textContent = `Titik didih murni: ${s.tb} °C • Kb: ${s.kb} °C kg/mol`;
  }
  function toggleElek(){
    $("elekBox").classList.toggle("hidden", $("type").value !== "elek");
  }
  function applySolute(){
    const s = solutes[$("solute").value];
    $("mr").value = s.mr;
    $("type").value = s.type;
    if(s.type === "elek"){ $("ion").value = s.n; if(!$("alpha").value) $("alpha").value = 1; }
    toggleElek();
  }
  function showError(msg){
    const e = $("error");
    if(msg){ e.textContent = msg; e.classList.remove("hidden"); }
    else e.classList.add("hidden");
  }

  function hitung(){
    showError("");
    const sv = solvents[$("solvent").value];
    const mr = parseFloat($("mr").value);
    const gt = parseFloat($("massSolute").value);
    const gp = parseFloat($("massSolvent").value);
    const kb = parseFloat($("kb").value);
    const elek = $("type").value === "elek";
    const n = parseFloat($("ion").value);
    const alpha = parseFloat($("alpha").value);

    if([mr,gt,gp,kb].some(v => isNaN(v) || v <= 0)){
      return showError("Mr, massa zat terlarut, massa pelarut, dan Kb harus diisi dengan angka lebih dari 0.");
    }
    if(elek){
      if(isNaN(n) || n < 2) return showError("Jumlah ion (n) untuk elektrolit minimal 2.");
      if(isNaN(alpha) || alpha < 0 || alpha > 1) return showError("Derajat ionisasi (α) harus antara 0 dan 1.");
    }

    const mol = gt / mr;
    const m = mol * 1000 / gp;
    const i = elek ? 1 + (n - 1) * alpha : 1;
    const dTb = kb * m * i;
    const tb = sv.tb + dTb;

    $("outTb").textContent = fmt(tb, 3) + " °C";
    $("outDt").textContent = fmt(dTb, 4) + " °C";
    $("outM").textContent = fmt(m, 4) + " m";
    $("outI").textContent = fmt(i, 3);
    $("outMol").textContent = fmt(mol, 4) + " mol";
    $("lblPure").textContent = `Pelarut murni: ${sv.tb} °C`;
    $("lblSol").textContent = `Larutan: ${fmt(tb,2)} °C`;

    let steps = `
      <div><b>1.</b> Mol zat terlarut = massa / Mr = <code>${fmt(gt)} / ${fmt(mr)} = ${fmt(mol)} mol</code></div>
      <div><b>2.</b> Molalitas = mol × 1000 / massa pelarut = <code>${fmt(mol)} × 1000 / ${fmt(gp)} = ${fmt(m)} m</code></div>`;
    if(elek){
      steps += `<div><b>3.</b> Faktor van't Hoff = 1 + (n − 1)α = <code>1 + (${fmt(n)} − 1) × ${fmt(alpha)} = ${fmt(i,3)}</code></div>
      <div><b>4.</b> ΔTb = Kb × m × i = <code>${fmt(kb)} × ${fmt(m)} × ${fmt(i,3)} = ${fmt(dTb)} °C</code></div>
      <div><b>5.</b> Tb larutan = <code>${sv.tb} + ${fmt(dTb)} = ${fmt(tb,3)} °C</code></div>`;
    } else {
      steps += `<div><b>3.</b> ΔTb = Kb × m = <code>${fmt(kb)} × ${fmt(m)} = ${fmt(dTb)} °C</code></div>
      <div><b>4.</b> Tb larutan = <code>${sv.tb} + ${fmt(dTb)} = ${fmt(tb,3)} °C</code></div>`;
    }
    $("steps").innerHTML = steps;

    $("empty").classList.add("hidden");
    $("result").classList.remove("hidden");

    // visual bar: seberapa besar kenaikan relatif terhadap titik didih murni
    const pct = Math.min(100, Math.max(8, (dTb / (sv.tb * 0.1)) * 100));
    $("fill").style.width = "0";
    requestAnimationFrame(()=>{ setTimeout(()=>{ $("fill").style.width = pct + "%"; },30); });
  }

  function reset(){
    ["massSolute","massSolvent"].forEach(id => $(id).value = "");
    $("solvent").value = 0; $("solute").value = 0;
    $("alpha").value = 1;
    applySolvent(); applySolute(); showError("");
    $("result").classList.add("hidden");
    $("empty").classList.remove("hidden");
  }

  $("solvent").addEventListener("change", applySolvent);
  $("solute").addEventListener("change", applySolute);
  $("type").addEventListener("change", toggleElek);
  $("btnCalc").addEventListener("click", hitung);
  $("btnReset").addEventListener("click", reset);
  document.addEventListener("keydown", e => { if(e.key === "Enter") hitung(); });

  applySolvent(); applySolute();
</script>
</body>
</html>
