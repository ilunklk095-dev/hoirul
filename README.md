<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Scanner Barcode Kasir TU Sekolah</title>
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
  <style>
    :root{--primary:#2563eb;--green:#16a34a;--danger:#dc2626;--text:#0f172a;--muted:#64748b;--bg:#f8fafc;--card:#ffffff;--border:#e2e8f0}
    *{box-sizing:border-box}body{margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Arial,sans-serif;background:linear-gradient(135deg,#eef6ff,#f8fafc);color:var(--text);min-height:100vh;padding:16px}.wrap{max-width:460px;margin:0 auto}.card{background:var(--card);border:1px solid var(--border);border-radius:24px;box-shadow:0 20px 50px rgba(15,23,42,.12);padding:18px}h1{font-size:22px;margin:0 0 6px}p{color:var(--muted);line-height:1.45}.reader{min-height:320px;border:2px dashed #bfdbfe;border-radius:18px;display:grid;place-items:center;overflow:hidden;background:#f8fbff;margin:14px 0}.buttons{display:flex;gap:10px;flex-wrap:wrap}.btn{border:0;border-radius:14px;padding:11px 14px;font-weight:800;cursor:pointer}.primary{background:var(--primary);color:white}.green{background:var(--green);color:white}.danger{background:var(--danger);color:white}.ghost{background:#eef2ff;color:#1e3a8a}.status{padding:12px;border-radius:16px;background:#eff6ff;color:#1d4ed8;margin-top:12px;font-weight:700}.manual{display:flex;gap:8px;margin-top:14px}.manual input{flex:1;border:1px solid var(--border);border-radius:14px;padding:12px;font-size:16px}.ok{background:#ecfdf5;color:#047857}.err{background:#fef2f2;color:#b91c1c}.small{font-size:12px}.cameraSelect{width:100%;padding:12px;border-radius:14px;border:1px solid var(--border);margin:10px 0;background:white}
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>Scanner Barcode</h1>
      <p>Halaman ini dibuat terpisah dari Google Apps Script agar kamera tidak diblokir sandbox. Setelah barcode terbaca, kode otomatis dikirim ke aplikasi kasir yang membuka halaman ini.</p>
      <select id="cameraSelect" class="cameraSelect"><option value="">Memuat kamera...</option></select>
      <div id="reader" class="reader">Klik Mulai Scan lalu izinkan kamera.</div>
      <div class="buttons">
        <button class="btn primary" onclick="startScan()">Mulai Scan</button>
        <button class="btn danger" onclick="stopScan()">Berhenti</button>
        <button class="btn ghost" onclick="window.close()">Tutup</button>
      </div>
      <div class="manual">
        <input id="manualCode" placeholder="Ketik barcode manual">
        <button class="btn green" onclick="sendManual()">Kirim</button>
      </div>
      <div id="status" class="status">Siap digunakan.</div>
      <p class="small">Pastikan halaman ini dibuka melalui HTTPS, misalnya Blogger, GitHub Pages, Netlify, atau hosting HTTPS lain.</p>
    </div>
  </div>
<script>
let scanner = null;
let running = false;
let cameras = [];
let last = '';
let lastAt = 0;
const statusEl = document.getElementById('status');
const cameraSelect = document.getElementById('cameraSelect');
function setStatus(msg, type='info'){
  statusEl.textContent = msg;
  statusEl.className = 'status ' + (type === 'ok' ? 'ok' : type === 'err' ? 'err' : '');
}
async function loadCameras(){
  try{
    if(typeof Html5Qrcode === 'undefined') throw new Error('Library html5-qrcode belum termuat.');
    cameras = await Html5Qrcode.getCameras();
    cameraSelect.innerHTML = cameras.length ? cameras.map((c,i)=>`<option value="${c.id}">${c.label || 'Camera ' + (i+1)}</option>`).join('') : '<option value="">Kamera tidak ditemukan</option>';
  }catch(e){
    cameraSelect.innerHTML = '<option value="">Kamera belum diizinkan</option>';
    setStatus('Klik Mulai Scan lalu izinkan kamera. Detail: ' + (e.message || e), 'err');
  }
}
async function startScan(){
  try{
    if(running) return;
    if(!window.isSecureContext) throw new Error('Halaman harus HTTPS agar kamera bisa dipakai.');
    scanner = new Html5Qrcode('reader');
    if(!cameras.length) cameras = await Html5Qrcode.getCameras();
    if(!cameras.length) throw new Error('Kamera tidak ditemukan.');
    const selected = cameraSelect.value || cameras[0].id;
    await scanner.start(selected, {fps:10, qrbox:{width:260,height:140}, aspectRatio:1.6}, decoded => {
      const now = Date.now();
      if(decoded === last && now - lastAt < 1500) return;
      last = decoded; lastAt = now;
      sendCode(decoded);
    }, () => {});
    running = true;
    setStatus('Kamera aktif. Arahkan ke barcode.', 'ok');
  }catch(e){
    setStatus('Kamera gagal dibuka: ' + (e.message || e) + '. Aktifkan izin kamera browser atau gunakan input manual.', 'err');
  }
}
async function stopScan(){
  try{ if(scanner && running){ await scanner.stop(); await scanner.clear(); } }catch(e){}
  running = false; scanner = null; setStatus('Scanner berhenti.');
}
function sendCode(code){
  code = String(code || '').trim();
  if(!code) return;
  if(window.opener){
    window.opener.postMessage({type:'KASIR_SCAN', barcode: code}, '*');
    setStatus('Barcode terkirim ke aplikasi: ' + code, 'ok');
  }else{
    setStatus('Barcode terbaca: ' + code + '. Salin ke aplikasi kasir secara manual.', 'ok');
  }
}
function sendManual(){ sendCode(document.getElementById('manualCode').value); }
loadCameras();
</script>
</body>
</html>
