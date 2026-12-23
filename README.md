# -LAST-CALLSIGN-102

<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>BİN 102 - Şehir FPS</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; touch-action: none; -webkit-user-select: none; user-select: none; }
    html, body { width: 100%; height: 100%; overflow: hidden; background: #87a6c9; font-family: system-ui, -apple-system, sans-serif; color: #f8fafc; }

    #kunye-screen {
      position: fixed; inset: 0; z-index: 95;
      display: flex; align-items: center; justify-content: center;
      background: radial-gradient(circle at 50% 25%, rgba(30, 58, 95, 0.96), rgba(8, 12, 18, 0.98));
      backdrop-filter: blur(12px); padding: 20px;
      touch-action: auto; -webkit-user-select: auto; user-select: auto;
    }
    #kunye-screen.hidden { display: none; }
    .kunye-box {
      width: 100%; max-width: 390px;
      background: rgba(15, 23, 42, 0.94); border: 1.5px solid rgba(56, 189, 248, 0.35);
      border-radius: 18px; padding: 24px; box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
      display: flex; flex-direction: column; gap: 14px;
    }
    .kunye-box h1 { font-size: 22px; font-weight: 900; letter-spacing: 1.4px; text-align: center; color: #facc15; }
    .kunye-box p { font-size: 12px; color: #cbd5e1; text-align: center; line-height: 1.45; }
    .kunye-input {
      width: 100%; padding: 13px 14px; border-radius: 12px;
      border: 1.5px solid rgba(255, 255, 255, 0.22); background: rgba(2, 6, 23, 0.85);
      color: #fff; font-size: 15px; font-weight: 700; outline: none;
      touch-action: auto; -webkit-user-select: text; user-select: text;
    }
    .kunye-input:focus { border-color: #38bdf8; }
    .kunye-error { min-height: 18px; font-size: 12px; color: #f87171; font-weight: 700; text-align: center; }
    .kunye-btn { width: 100%; padding: 13px; border-radius: 12px; border: 0; background: #ea580c; color: #fff; font-size: 14px; font-weight: 900; letter-spacing: 0.6px; }

    #hud-top {
      position: fixed; top: 12px; left: 12px; right: 12px; z-index: 30;
      display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; pointer-events: none;
    }
    .hud-pill {
      pointer-events: auto; background: rgba(12, 17, 23, 0.78); border: 1px solid rgba(255, 255, 255, 0.16);
      backdrop-filter: blur(8px); color: #f8fafc; border-radius: 12px; padding: 8px 13px; font-size: 12px; font-weight: 800;
    }
    #top-actions { display: flex; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }
    .hud-btn {
      pointer-events: auto; background: rgba(15, 23, 42, 0.86); border: 1px solid rgba(255, 255, 255, 0.25);
      color: #f8fafc; border-radius: 10px; padding: 8px 12px; font-size: 11px; font-weight: 700;
    }
    .hud-btn.active { background: rgba(234, 88, 12, 0.92); border-color: #fed7aa; }

    #fps-badge {
      left: 12px; top: 56px; background: rgba(12, 17, 23, 0.82); border: 1px solid rgba(74, 222, 128, 0.45);
      color: #4ade80; border-radius: 10px; padding: 5px 10px; font-size: 12px; font-weight: 800; backdrop-filter: blur(6px);
    }

    #action-toast {
      display: none; position: fixed; left: 50%; top: 68px; transform: translateX(-50%);
      z-index: 70; background: rgba(15, 23, 42, 0.92); border: 1.5px solid #38bdf8;
      color: #f8fafc; padding: 9px 16px; border-radius: 12px; font-size: 13px; font-weight: 800; box-shadow: 0 8px 24px rgba(0,0,0,0.5);
    }
    #action-toast.show { display: block; }

    #crosshair {
      position: fixed; left: 50%; top: 50%; z-index: 20; width: 20px; height: 20px;
      transform: translate(-50%, -50%); pointer-events: none; opacity: 0.88;
    }
    #crosshair::before, #crosshair::after {
      content: ""; position: absolute; background: rgba(255, 255, 255, 0.92); box-shadow: 0 0 6px rgba(0, 0, 0, 0.85);
    }
    #crosshair::before { left: 9px; top: 0; width: 2px; height: 20px; }
    #crosshair::after  { top: 9px; left: 0; height: 2px; width: 20px; }

    .prompt-btn {
      display: none; position: fixed; left: 50%; transform: translateX(-50%);
      z-index: 32; color: #fff; padding: 9px 18px; border-radius: 12px; font-size: 12px; font-weight: 800; box-shadow: 0 8px 22px rgba(0,0,0,0.45);
    }
    .prompt-btn.show { display: block; }
    #market-prompt { bottom: 88px; background: rgba(15, 118, 110, 0.95); border: 1.5px solid #5eead4; }
    #search-prompt { bottom: 134px; background: rgba(180, 83, 9, 0.95); border: 1.5px solid #fde68a; }

    #hotbar {
      position: fixed; left: 50%; bottom: 18px; transform: translateX(-50%);
      z-index: 28; display: flex; gap: 8px; background: rgba(12, 17, 23, 0.78);
      border: 1px solid rgba(255, 255, 255, 0.18); backdrop-filter: blur(8px); padding: 6px; border-radius: 14px;
    }
    .slot-btn {
      width: 84px; height: 48px; border-radius: 10px; border: 1.5px solid rgba(255,255,255,0.2);
      background: rgba(30, 41, 59, 0.75); color: #e2e8f0; font-size: 11px; font-weight: 800;
      display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
    }
    .slot-btn.active { border-color: #fb923c; background: rgba(234, 88, 12, 0.88); color: #fff; }

    .movable { position: fixed; z-index: 25; }
    body.editing-layout .movable { outline: 2px dashed #38bdf8; outline-offset: 4px; cursor: move; }
    #layout-banner {
      display: none; position: fixed; top: 64px; left: 50%; transform: translateX(-50%);
      z-index: 45; background: rgba(2, 132, 199, 0.94); color: #fff; padding: 8px 14px; border-radius: 10px; font-size: 12px; font-weight: 700; gap: 10px; align-items: center;
    }
    body.editing-layout #layout-banner { display: flex; }

    #joystick-zone {
      left: 24px; bottom: 24px; width: 146px; height: 146px; border-radius: 50%;
      background: radial-gradient(circle at 50% 50%, rgba(255,255,255,0.06) 0%, rgba(15,23,42,0.58) 70%, rgba(15,23,42,0.82) 100%);
      border: 1.5px solid rgba(255, 255, 255, 0.26);
    }
    #joy-ring-ticks { position: absolute; inset: 8px; border-radius: 50%; border: 1px dashed rgba(255,255,255,0.16); pointer-events: none; }
    #joy-forward-arrow {
      position: absolute; left: 50%; top: 6px; transform: translateX(-50%) rotate(var(--arrow-rot, 0deg));
      transform-origin: 50% 67px; width: 0; height: 0; border-left: 10px solid transparent; border-right: 10px solid transparent; border-bottom: 16px solid rgba(255, 255, 255, 0.45); pointer-events: none;
    }
    #joy-forward-arrow.lit { border-bottom-color: #fb923c; filter: drop-shadow(0 0 10px rgba(251, 146, 60, 0.9)); }
    #joystick-knob {
      position: absolute; left: 50%; top: 50%; width: 56px; height: 56px; border-radius: 50%; transform: translate(-50%, -50%);
      background: radial-gradient(circle at 35% 30%, rgba(255,255,255,0.92), rgba(148,163,184,0.65)); border: 1.5px solid rgba(255,255,255,0.7); pointer-events: none;
    }

    .ctrl-btn {
      border-radius: 999px; border: 1.5px solid rgba(255, 255, 255, 0.35); background: rgba(15, 23, 42, 0.78); backdrop-filter: blur(6px);
      color: #f8fafc; font-weight: 800; letter-spacing: 0.4px; display: flex; align-items: center; justify-content: center; text-align: center;
    }
    .ctrl-btn:active, .ctrl-btn.active { transform: scale(0.94); background: rgba(234, 88, 12, 0.92); border-color: #fed7aa; }

    #btn-fire-mode { display: none; right: 190px; bottom: 118px; width: 78px; height: 38px; font-size: 10px; border-radius: 12px; background: rgba(30, 64, 175, 0.86); }
    #btn-fire-mode.show { display: flex; }
    #btn-sprint-lock { right: 24px; bottom: 184px; width: 128px; height: 40px; font-size: 10px; }
    #btn-prone { right: 24px; bottom: 124px; width: 62px; height: 52px; font-size: 10px; border-radius: 14px; }
    #btn-punch { right: 190px; bottom: 32px; width: 78px; height: 78px; font-size: 12px; background: rgba(153, 27, 27, 0.84); border-color: rgba(254, 202, 202, 0.45); }
    #btn-crouch { right: 114px; bottom: 36px; width: 64px; height: 64px; font-size: 11px; }
    #btn-jump { right: 22px; bottom: 26px; width: 82px; height: 82px; font-size: 12px; }
    #btn-bag { left: 190px; bottom: 34px; width: 64px; height: 64px; font-size: 11px; }
    #btn-watch { left: 190px; bottom: 110px; width: 64px; height: 64px; font-size: 11px; background: rgba(15, 118, 110, 0.85); border-color: rgba(94, 234, 212, 0.5); }

    .overlay-panel {
      display: none; position: fixed; inset: 0; z-index: 60; background: rgba(8, 12, 18, 0.92); backdrop-filter: blur(10px); padding: 18px; overflow-y: auto;
    }
    .overlay-panel.open { display: flex; flex-direction: column; }
    .panel-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid rgba(255,255,255,0.14); padding-bottom: 10px; margin-bottom: 14px; }
    .panel-title { font-size: 16px; font-weight: 800; }
    .close-btn { background: rgba(185, 28, 28, 0.9); border: 1px solid rgba(254, 202, 202, 0.4); color: #fff; border-radius: 8px; padding: 8px 14px; font-size: 12px; font-weight: 700; }

    .settings-grid, .market-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
    .setting-card, .shop-item { background: rgba(15, 23, 42, 0.86); border: 1px solid rgba(255,255,255,0.14); border-radius: 14px; padding: 14px; display: flex; flex-direction: column; gap: 10px; }
    .setting-card h3 { font-size: 13px; color: #38bdf8; text-transform: uppercase; }
    .setting-row { display: flex; justify-content: space-between; align-items: center; gap: 10px; font-size: 13px; }
    .toggle-btn, .buy-btn { padding: 7px 12px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.22); background: rgba(51, 65, 85, 0.85); color: #e2e8f0; font-size: 11px; font-weight: 700; }
    .toggle-btn.on, .buy-btn { background: rgba(22, 163, 74, 0.92); border-color: #bbf7d0; color: #fff; }

    .bag-meta { font-size: 12px; color: #cbd5e1; margin-bottom: 10px; }
    .bag-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; max-width: 480px; width: 100%; }
    .bag-slot {
      aspect-ratio: 1 / 1; background: rgba(15, 23, 42, 0.82); border: 1.5px solid rgba(148, 163, 184, 0.28); border-radius: 10px;
      display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 4px; text-align: center; gap: 2px; font-size: 10px; color: rgba(148, 163, 184, 0.45); font-weight: 700;
    }
    .bag-slot.filled { border-color: rgba(251, 146, 60, 0.65); color: #f8fafc; background: rgba(30, 41, 59, 0.92); }
    .bag-slot .icon { font-size: 20px; }

    #watch-center { flex: 1; display: flex; align-items: center; justify-content: center; }
    .soldier-card {
      width: 100%; max-width: 440px; background: rgba(15, 23, 42, 0.9); border: 1px solid rgba(94, 234, 212, 0.35);
      border-radius: 18px; padding: 20px; display: flex; flex-direction: column; align-items: center; gap: 14px;
    }
    .watch-kunye-tag {
      padding: 6px 16px; border-radius: 999px; background: rgba(15, 118, 110, 0.35); border: 1px solid rgba(94, 234, 212, 0.65);
      color: #99f6e4; font-size: 14px; font-weight: 900; letter-spacing: 0.8px;
    }
    .soldier-svg { width: 142px; height: 215px; }
    .vital-list { width: 100%; display: flex; flex-direction: column; gap: 10px; }
    .vital-item { display: flex; flex-direction: column; gap: 4px; font-size: 12px; font-weight: 700; }
    .vital-head { display: flex; justify-content: space-between; }
    .vital-bar { height: 10px; background: rgba(30,41,59,0.9); border-radius: 999px; overflow: hidden; border: 1px solid rgba(255,255,255,0.12); }
    .vital-fill { height: 100%; border-radius: 999px; transition: width 0.2s; }
  </style>
</head>
<body>
  <div id="kunye-screen">
    <div class="kunye-box">
      <h1>KÜNYE</h1>
      <p>En az 2, en fazla 17 harflik ismini yaz. Bu oturum boyunca değişmez.</p>
      <input id="kunye-input" class="kunye-input" type="text" maxlength="17" placeholder="İsmin..." autocomplete="off" />
      <div id="kunye-error" class="kunye-error"></div>
      <button id="kunye-submit" class="kunye-btn" type="button">GÖREVE BAŞLA</button>
    </div>
  </div>

  <div id="hud-top">
    <div class="hud-pill" id="kunye-hud">KÜNYE: -</div>
    <div id="top-actions"><button class="hud-btn" id="btn-settings" type="button">AYARLAR</button></div>
  </div>

  <div id="fps-badge" class="movable" data-id="fps-badge">FPS: --</div>
  <div id="action-toast"></div>
  <div id="layout-banner"><span>FPS sayacı dahil tüm tuşları sürükleyip konumlandır</span><button class="hud-btn active" id="btn-save-layout" type="button">KAYDET</button></div>
  <div id="crosshair"></div>

  <button id="search-prompt" class="prompt-btn" type="button">🔍 ARAŞTIR</button>
  <button id="market-prompt" class="prompt-btn" type="button">🛒 BİN 102 RAFLARINI AÇ (ÜCRETSİZ)</button>

  <div id="hotbar">
    <button class="slot-btn active" id="slot-fist" type="button"><span>1</span><span>YUMRUK</span></button>
    <button class="slot-btn" id="slot-m4" type="button"><span>2</span><span>M4</span></button>
  </div>

  <div id="joystick-zone" class="movable" data-id="joystick-zone"><div id="joy-ring-ticks"></div><div id="joy-forward-arrow"></div><div id="joystick-knob"></div></div>
  <button class="ctrl-btn movable" id="btn-fire-mode" data-id="btn-fire-mode" type="button">MOD: OTO</button>
  <button class="ctrl-btn movable" id="btn-sprint-lock" data-id="btn-sprint-lock" type="button">KOŞU KİLİDİ: OFF</button>
  <button class="ctrl-btn movable" id="btn-prone" data-id="btn-prone" type="button">YAT</button>
  <button class="ctrl-btn movable" id="btn-punch" data-id="btn-punch" type="button">VUR</button>
  <button class="ctrl-btn movable" id="btn-crouch" data-id="btn-crouch" type="button">EĞİL</button>
  <button class="ctrl-btn movable" id="btn-jump" data-id="btn-jump" type="button">ZIPLA</button>
  <button class="ctrl-btn movable" id="btn-bag" data-id="btn-bag" type="button">ÇANTA</button>
  <button class="ctrl-btn movable" id="btn-watch" data-id="btn-watch" type="button">SAAT</button>

  <div id="panel-settings" class="overlay-panel">
    <div class="panel-header"><div class="panel-title">AYARLAR</div><button class="close-btn" id="close-settings" type="button">KAPAT</button></div>
    <div class="settings-grid">
      <div class="setting-card">
        <h3>Kontrol & Yerleşim</h3>
        <div class="setting-row"><span>Tuşları & FPS Konumlandır</span><button class="toggle-btn" id="btn-edit-layout" type="button">DÜZENLE</button></div>
        <div class="setting-row"><span>Yerleşimi Sıfırla</span><button class="toggle-btn" id="btn-reset-layout" type="button">SIFIRLA</button></div>
      </div>
      <div class="setting-card">
        <h3>Grafikler & Ses</h3>
        <div class="setting-row"><span>FPS Göstergesi</span><button class="toggle-btn on" id="tog-fps" type="button">AÇIK</button></div>
        <div class="setting-row"><span>Gölgeler</span><button class="toggle-btn on" id="tog-shadows" type="button">AÇIK</button></div>
        <div class="setting-row"><span>Sis</span><button class="toggle-btn on" id="tog-fog" type="button">AÇIK</button></div>
        <div class="setting-row"><span>Ses</span><button class="toggle-btn on" id="tog-sound" type="button">AÇIK</button></div>
        <div class="setting-row"><span>Çözünürlük</span><button class="toggle-btn on" id="tog-quality" type="button">YÜKSEK</button></div>
      </div>
    </div>
  </div>

  <div id="panel-market" class="overlay-panel">
    <div class="panel-header"><div class="panel-title">🛒 BİN 102 MARKET · ÜCRETSİZ TEDARİK</div><button class="close-btn" id="close-market" type="button">KAPAT</button></div>
    <div class="market-grid" id="market-list"></div>
  </div>

  <div id="panel-bag" class="overlay-panel">
    <div class="panel-header"><div class="panel-title">ÇANTA</div><button class="close-btn" id="close-bag" type="button">KAPAT</button></div>
    <div class="bag-meta" id="bag-meta-only">Hacim: <b>4 / 12</b></div>
    <div class="bag-grid" id="bag-grid-only"></div>
  </div>

  <div id="panel-watch" class="overlay-panel">
    <div class="panel-header"><div class="panel-title">SAAT</div><button class="close-btn" id="close-watch" type="button">KAPAT</button></div>
    <div id="watch-center">
      <div class="soldier-card">
        <div class="watch-kunye-tag" id="watch-kunye-name">-</div>
        <svg class="soldier-svg" viewBox="0 0 180 280" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="helmetG" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#5d6647"/><stop offset="100%" stop-color="#2e3523"/></linearGradient>
            <linearGradient id="vestG" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stop-color="#4c523b"/><stop offset="100%" stop-color="#2a2d21"/></linearGradient>
            <pattern id="camoP" width="24" height="24" patternUnits="userSpaceOnUse">
              <rect width="24" height="24" fill="#555a3e"/><ellipse cx="6" cy="7" rx="7" ry="4" fill="#323624"/><ellipse cx="18" cy="15" rx="6" ry="5" fill="#776f50"/><ellipse cx="10" cy="20" rx="5" ry="3" fill="#23251a"/>
            </pattern>
          </defs>
          <path d="M62 42 Q90 8 118 42 L120 56 Q90 48 60 56 Z" fill="url(#helmetG)" stroke="#1e2217" stroke-width="2"/>
          <rect x="65" y="45" width="50" height="15" rx="6" fill="#0f172a" stroke="#475569" stroke-width="2"/>
          <path d="M68 60 Q90 76 112 60 L108 74 Q90 82 72 74 Z" fill="#c69c72"/>
          <path d="M54 84 L126 84 L132 162 L48 162 Z" fill="url(#camoP)" stroke="#23251a" stroke-width="2"/>
          <path d="M60 88 L120 88 L123 154 L57 154 Z" fill="url(#vestG)" stroke="#181a14" stroke-width="2"/>
          <path d="M54 86 L34 148 L48 156 L62 110 Z" fill="url(#camoP)" stroke="#1f2119" stroke-width="2"/>
          <path d="M126 86 L146 148 L132 156 L118 110 Z" fill="url(#camoP)" stroke="#1f2119" stroke-width="2"/>
          <rect x="30" y="146" width="18" height="22" rx="6" fill="#6b6248"/><rect x="132" y="146" width="18" height="22" rx="6" fill="#6b6248"/>
          <rect x="50" y="156" width="80" height="12" rx="3" fill="#2a2923"/>
          <path d="M52 168 L87 168 L84 246 L56 246 Z" fill="url(#camoP)" stroke="#1f2119" stroke-width="2"/>
          <path d="M93 168 L128 168 L124 246 L96 246 Z" fill="url(#camoP)" stroke="#1f2119" stroke-width="2"/>
          <path d="M52 246 L86 246 L88 266 L48 266 Z" fill="#22211d"/><path d="M94 246 L128 246 L132 266 L92 266 Z" fill="#22211d"/>
        </svg>
        <div class="vital-list">
          <div class="vital-item"><div class="vital-head"><span>SAĞLIK</span><span id="val-health">20%</span></div><div class="vital-bar"><div class="vital-fill" id="bar-health" style="width:20%; background:#22c55e;"></div></div></div>
          <div class="vital-item"><div class="vital-head"><span>SU</span><span id="val-water">20%</span></div><div class="vital-bar"><div class="vital-fill" id="bar-water" style="width:20%; background:#38bdf8;"></div></div></div>
          <div class="vital-item"><div class="vital-head"><span>UYKU</span><span id="val-sleep">20%</span></div><div class="vital-bar"><div class="vital-fill" id="bar-sleep" style="width:20%; background:#a78bfa;"></div></div></div>
          <div class="vital-item"><div class="vital-head"><span>AÇLIK</span><span id="val-hunger">20%</span></div><div class="vital-bar"><div class="vital-fill" id="bar-hunger" style="width:20%; background:#fb923c;"></div></div></div>
        </div>
      </div>
    </div>
  </div>

  <script type="module">
    import * as THREE from 'https://unpkg.com/three@0.160.0/build/three.module.js';

    const LAYOUT_KEY = 'bin102_layout_v2';
    const SESSION_KUNYE_KEY = 'bin102_session_kunye';

    const kunyeScreen = document.getElementById('kunye-screen'), kunyeInput = document.getElementById('kunye-input');
    const kunyeError = document.getElementById('kunye-error'), kunyeSubmit = document.getElementById('kunye-submit');
    const kunyeHud = document.getElementById('kunye-hud'), watchKunyeName = document.getElementById('watch-kunye-name');
    const toastEl = document.getElementById('action-toast'), fpsBadge = document.getElementById('fps-badge');

    let kunyeName = '';
    function applyKunye(name) { kunyeName = name; kunyeHud.textContent = `KÜNYE: ${name}`; watchKunyeName.textContent = name; kunyeScreen.classList.add('hidden'); }
    const existingSessionKunye = sessionStorage.getItem(SESSION_KUNYE_KEY);
    if (existingSessionKunye && existingSessionKunye.length >= 2 && existingSessionKunye.length <= 17) applyKunye(existingSessionKunye);

    kunyeSubmit.addEventListener('click', () => {
      const val = kunyeInput.value.trim();
      if (val.length < 2 || val.length > 17) { kunyeError.textContent = 'İsim en az 2, en fazla 17 harf olmalı.'; return; }
      sessionStorage.setItem(SESSION_KUNYE_KEY, val); applyKunye(val); playUi(760);
    });

    let toastTimer = null;
    function showToast(msg) { toastEl.textContent = msg; toastEl.classList.add('show'); clearTimeout(toastTimer); toastTimer = setTimeout(() => toastEl.classList.remove('show'), 1800); }

    // === SES MOTORU ===
    let audioCtx = null, soundEnabled = true;
    function ensureAudio() {
      if (!soundEnabled) return null;
      if (!audioCtx) { const AC = window.AudioContext || window.webkitAudioContext; if (AC) audioCtx = new AC(); }
      if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
      return audioCtx;
    }
    function playShot() {
      const ctx = ensureAudio(); if (!ctx) return;
      const now = ctx.currentTime, buf = ctx.createBuffer(1, ctx.sampleRate * 0.19, ctx.sampleRate), data = buf.getChannelData(0);
      for (let i = 0; i < data.length; i++) data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (ctx.sampleRate * 0.02));
      const src = ctx.createBufferSource(); src.buffer = buf;
      const hp = ctx.createBiquadFilter(); hp.type = 'highpass'; hp.frequency.setValueAtTime(360, now);
      const punch = ctx.createOscillator(); punch.type = 'sawtooth'; punch.frequency.setValueAtTime(235, now); punch.frequency.exponentialRampToValueAtTime(30, now + 0.09);
      const pGain = ctx.createGain(); pGain.gain.setValueAtTime(0.58, now); pGain.gain.exponentialRampToValueAtTime(0.001, now + 0.095);
      const gain = ctx.createGain(); gain.gain.setValueAtTime(0.88, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);
      src.connect(hp); hp.connect(gain); gain.connect(ctx.destination); punch.connect(pGain); pGain.connect(ctx.destination); src.start(now); punch.start(now); punch.stop(now + 0.1);
    }
    function playPunch() {
      const ctx = ensureAudio(); if (!ctx) return;
      const now = ctx.currentTime, osc = ctx.createOscillator(); osc.type = 'triangle'; osc.frequency.setValueAtTime(175, now); osc.frequency.exponentialRampToValueAtTime(48, now + 0.11);
      const gain = ctx.createGain(); gain.gain.setValueAtTime(0.32, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12); osc.connect(gain); gain.connect(ctx.destination); osc.start(now); osc.stop(now + 0.12);
    }
    function playStep(sprint = false) {
      const ctx = ensureAudio(); if (!ctx) return;
      const now = ctx.currentTime, osc = ctx.createOscillator(); osc.type = 'sine'; osc.frequency.setValueAtTime(sprint ? 120 : 92, now); osc.frequency.exponentialRampToValueAtTime(36, now + 0.07);
      const gain = ctx.createGain(); gain.gain.setValueAtTime(sprint ? 0.12 : 0.07, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.075); osc.connect(gain); gain.connect(ctx.destination); osc.start(now); osc.stop(now + 0.08);
    }
    function playUi(freq = 640) {
      const ctx = ensureAudio(); if (!ctx) return;
      const now = ctx.currentTime, osc = ctx.createOscillator(); osc.type = 'sine'; osc.frequency.setValueAtTime(freq, now);
      const gain = ctx.createGain(); gain.gain.setValueAtTime(0.08, now); gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06); osc.connect(gain); gain.connect(ctx.destination); osc.start(now); osc.stop(now + 0.065);
    }

    // === EŞYALAR (UYKU TULUMU KALDIRILDI) ===
    const ITEMS = {
      water:   { id: 'water',   name: 'Su 500ml',       icon: '💧', animText: 'Su içiliyor...',            animType: 'drink',   animSec: 1.3 },
      bar:     { id: 'bar',     name: 'Enerji Barı',    icon: '🍫', animText: 'Enerji barı yeniyor...',     animType: 'eat',     animSec: 1.2 },
      energy:  { id: 'energy',  name: 'Enerji İçeceği', icon: '⚡', animText: 'Enerji içeceği içiliyor...', animType: 'drink',   animSec: 1.3 },
      bandage: { id: 'bandage', name: 'Bandaj',         icon: '🩹', animText: 'Bandaj uygulanıyor...',      animType: 'bandage', animSec: 1.5 }
    };
    const inventory = ['water', 'bar', 'energy', 'bandage'];
    const vitals = { health: 20, water: 20, sleep: 20, hunger: 20 };

    const player = {
      x: 0, y: 0, z: 12, vx: 0, vz: 0, velY: 0, isGrounded: true, stance: 'stand', sprintLocked: false,
      weapon: 'fist', pendingWeapon: null, swapTimer: 0, fireMode: 'auto', firingHeld: false, fireCooldown: 0, stepDist: 0,
      camYaw: 0, camPitch: 0.02, eyeHeight: 1.72, bobTime: 0, shake: 0, recoil: 0, spread: 0, flashTimer: 0,
      punchSide: 1, punchTimer: 0, punchDuration: 0.28, useAnimType: null, useAnimTimer: 0, useAnimDuration: 1.2, editingLayout: false
    };

    function saveLayout() {
      try {
        const layout = {};
        document.querySelectorAll('.movable').forEach((el) => { if (el.style.left || el.style.top) layout[el.dataset.id] = { left: el.style.left, top: el.style.top }; });
        localStorage.setItem(LAYOUT_KEY, JSON.stringify(layout));
      } catch (_) {}
    }
    function loadLayout() {
      try {
        const raw = localStorage.getItem(LAYOUT_KEY); if (!raw) return;
        const layout = JSON.parse(raw);
        document.querySelectorAll('.movable').forEach((el) => {
          const pos = layout[el.dataset.id];
          if (pos && pos.left && pos.top) { el.style.left = pos.left; el.style.top = pos.top; el.style.right = 'auto'; el.style.bottom = 'auto'; }
        });
      } catch (_) {}
    }
    loadLayout();

    function updateVitalsUI() {
      ['health', 'water', 'sleep', 'hunger'].forEach((k) => {
        vitals[k] = Math.max(0, Math.min(100, vitals[k]));
        document.getElementById(`val-${k}`).textContent = `${Math.round(vitals[k])}%`;
        document.getElementById(`bar-${k}`).style.width = `${vitals[k]}%`;
      });
    }

    function tryUseItem(index) {
      const id = inventory[index], it = ITEMS[id]; if (!it) return;
      if (id === 'water') {
        if (vitals.water >= 100) { showToast('Su zaten %100, içemezsin!'); return; }
        vitals.water = Math.min(100, vitals.water + 60);
      } else if (id === 'bar') {
        if (vitals.hunger >= 100) { showToast('Açlık zaten %100!'); return; }
        vitals.hunger = Math.min(100, vitals.hunger + 50); vitals.water = Math.max(0, vitals.water - 5);
      } else if (id === 'energy') {
        vitals.sleep = Math.min(100, vitals.sleep + 25); vitals.hunger = Math.max(0, vitals.hunger - 30); vitals.water = Math.max(0, vitals.water - 30);
      } else if (id === 'bandage') {
        const missing = 100 - vitals.health;
        if (missing <= 0) { showToast('Sağlık zaten %100!'); return; }
        if (missing < 100 && vitals.health > 0) { showToast(`Canın %${Math.round(vitals.health)} — bandajın %${Math.round(vitals.health)}'i boşa gider!`); return; }
        vitals.health = 100;
      }
      inventory.splice(index, 1);
      updateVitalsUI(); renderBag(); refreshHud(); closeAllPanels();
      playUi(820); showToast(it.animText);
      player.useAnimType = it.animType; player.useAnimTimer = it.animSec; player.useAnimDuration = it.animSec;
    }

    function renderBag() {
      const grid = document.getElementById('bag-grid-only'); grid.innerHTML = '';
      for (let i = 0; i < 12; i++) {
        const div = document.createElement('div'), itemId = inventory[i];
        if (itemId && ITEMS[itemId]) {
          const it = ITEMS[itemId]; div.className = 'bag-slot filled';
          div.innerHTML = `<span class="icon">${it.icon}</span><span>${it.name}</span>`;
          div.addEventListener('click', () => tryUseItem(i));
        } else { div.className = 'bag-slot'; div.textContent = i + 1; }
        grid.appendChild(div);
      }
      document.getElementById('bag-meta-only').innerHTML = `Hacim: <b>${inventory.length} / 12</b>`;
    }
    function renderMarket() {
      const list = document.getElementById('market-list'); list.innerHTML = '';
      Object.values(ITEMS).forEach((it) => {
        const card = document.createElement('div'); card.className = 'shop-item';
        card.innerHTML = `<div style="font-size:22px">${it.icon} <b>${it.name}</b></div><div style="font-size:12px;color:#5eead4">Ücretsiz Tedarik</div><button class="buy-btn" type="button">AL</button>`;
        card.querySelector('.buy-btn').addEventListener('click', () => {
          if (inventory.length < 12) { inventory.push(it.id); playUi(920); renderBag(); showToast(`${it.name} çantaya eklendi.`); }
          else showToast('Çanta dolu (12/12)!');
        });
        list.appendChild(card);
      });
    }

    // === DOKULAR & FARKLI EV STİLLERİ ===
    function makeTex(size, draw, repeat = [1, 1], isColor = true) {
      const c = document.createElement('canvas'); c.width = c.height = size; draw(c.getContext('2d'), size);
      const t = new THREE.CanvasTexture(c); t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(repeat[0], repeat[1]);
      if (isColor) t.colorSpace = THREE.SRGBColorSpace; return t;
    }
    const noiseDraw = (ctx, s, base, spread) => {
      ctx.fillStyle = `rgb(${base},${base},${base})`; ctx.fillRect(0, 0, s, s);
      for (let i = 0; i < 3600; i++) { const g = Math.max(0, Math.min(255, base + (Math.random() - 0.5) * spread)); ctx.fillStyle = `rgb(${g|0},${g|0},${g|0})`; ctx.fillRect(Math.random() * s, Math.random() * s, 3, 3); }
    };
    const camoTex = makeTex(512, (ctx, s) => {
      ctx.fillStyle = '#5c6040'; ctx.fillRect(0, 0, s, s);
      const colors = ['#2c3020', '#443626', '#8a815f', '#394129', '#1e1f16'];
      for (let i = 0; i < 200; i++) { ctx.fillStyle = colors[i % colors.length]; ctx.beginPath(); ctx.ellipse(Math.random() * s, Math.random() * s, 16 + Math.random() * 52, 10 + Math.random() * 30, Math.random() * Math.PI, 0, Math.PI * 2); ctx.fill(); }
    }, [1.2, 1.2], true);
    const fabricBump = makeTex(256, (ctx, s) => noiseDraw(ctx, s, 128, 70), [2, 2], false);
    const wallBump = makeTex(256, (ctx, s) => noiseDraw(ctx, s, 128, 95), [2, 2], false);

    function makeBrickTex(base, mortar) {
      return makeTex(512, (ctx, s) => {
        ctx.fillStyle = mortar; ctx.fillRect(0, 0, s, s);
        const bh = 32, bw = 64;
        for (let y = 0; y < s; y += bh) {
          const offset = ((y / bh) % 2) * (bw / 2);
          for (let x = -bw; x < s + bw; x += bw) {
            ctx.fillStyle = base; ctx.fillRect(x + offset + 2, y + 2, bw - 4, bh - 4);
            ctx.fillStyle = 'rgba(0,0,0,0.12)'; ctx.fillRect(x + offset + 2, y + bh - 8, bw - 4, 6);
          }
        }
      }, [2, 2], true);
    }

    const houseStyles = [
      { wallMat: new THREE.MeshStandardMaterial({ map: makeBrickTex('#c88a65', '#6b5b4e'), bumpMap: wallBump, bumpScale: 0.05, roughness: 0.85 }), roofColor: 0x7c2d12 },
      { wallMat: new THREE.MeshStandardMaterial({ map: makeTex(512, (ctx, s) => { ctx.fillStyle = '#d6d3c9'; ctx.fillRect(0, 0, s, s); for (let i = 0; i < 1200; i++) { ctx.fillStyle = 'rgba(120,113,108,0.16)'; ctx.fillRect(Math.random() * s, Math.random() * s, 8, 8); } }, [2, 2], true), bumpMap: wallBump, bumpScale: 0.03, roughness: 0.86 }), roofColor: 0x334155 },
      { wallMat: new THREE.MeshStandardMaterial({ map: makeTex(512, (ctx, s) => { ctx.fillStyle = '#8fa399'; ctx.fillRect(0, 0, s, s); for (let y = 0; y < s; y += 24) { ctx.fillStyle = 'rgba(0,0,0,0.14)'; ctx.fillRect(0, y, s, 2); } }, [2, 2], true), bumpMap: wallBump, bumpScale: 0.04, roughness: 0.82 }), roofColor: 0x57534e },
      { wallMat: new THREE.MeshStandardMaterial({ map: makeTex(512, (ctx, s) => { ctx.fillStyle = '#c29b52'; ctx.fillRect(0, 0, s, s); for (let i = 0; i < 1600; i++) { ctx.fillStyle = 'rgba(68,44,18,0.12)'; ctx.fillRect(Math.random() * s, Math.random() * s, 6, 4); } }, [2, 2], true), bumpMap: wallBump, bumpScale: 0.04, roughness: 0.84 }), roofColor: 0x451a03 }
    ];

    const woodMap = makeTex(512, (ctx, s) => {
      ctx.fillStyle = '#6f4e37'; ctx.fillRect(0, 0, s, s);
      for (let y = 0; y < s; y += 32) { ctx.fillStyle = (y / 32) % 2 === 0 ? '#79553c' : '#664631'; ctx.fillRect(0, y, s, 30); ctx.fillStyle = 'rgba(30,18,10,0.35)'; ctx.fillRect(0, y + 30, s, 2); }
    }, [2, 2], true);
    const asphaltTex = makeTex(512, (ctx, s) => {
      ctx.fillStyle = '#3c4046'; ctx.fillRect(0, 0, s, s);
      for (let i = 0; i < 4200; i++) { const g = 45 + Math.floor(Math.random() * 35); ctx.fillStyle = `rgba(${g},${g},${g + 2},0.35)`; ctx.fillRect(Math.random() * s, Math.random() * s, 3, 3); }
    }, [24, 24], true);
    const gloveTex = makeTex(256, (ctx, s) => {
      ctx.fillStyle = '#746a4f'; ctx.fillRect(0, 0, s, s); ctx.strokeStyle = 'rgba(28,24,16,0.34)'; ctx.lineWidth = 2;
      for (let i = -s; i < s * 2; i += 8) { ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i + s, s); ctx.stroke(); ctx.beginPath(); ctx.moveTo(i + s, 0); ctx.lineTo(i, s); ctx.stroke(); }
    }, [1, 1], true);

    const signCanvas = document.createElement('canvas'); signCanvas.width = 1024; signCanvas.height = 256;
    const sCtx = signCanvas.getContext('2d'); sCtx.fillStyle = '#0f172a'; sCtx.fillRect(0, 0, 1024, 256);
    sCtx.strokeStyle = '#38bdf8'; sCtx.lineWidth = 18; sCtx.strokeRect(12, 12, 1000, 232);
    sCtx.fillStyle = '#facc15'; sCtx.font = '900 132px system-ui, sans-serif'; sCtx.textAlign = 'center'; sCtx.textBaseline = 'middle'; sCtx.fillText('BİN 102', 512, 134);
    const bin102Tex = new THREE.CanvasTexture(signCanvas); bin102Tex.colorSpace = THREE.SRGBColorSpace;

    // === SAHNE ===
    const scene = new THREE.Scene(); scene.background = new THREE.Color(0x9bc0e3);
    const defaultFog = new THREE.FogExp2(0x9bc0e3, 0.0065); scene.fog = defaultFog;
    const camera = new THREE.PerspectiveCamera(64, innerWidth / innerHeight, 0.04, 300); scene.add(camera);
    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(innerWidth, innerHeight); renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
    renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 1.08;
    document.body.appendChild(renderer.domElement);

    const pmrem = new THREE.PMREMGenerator(renderer);
    const envScene = new THREE.Scene(); envScene.background = new THREE.Color(0xc7ddf2);
    scene.environment = pmrem.fromScene(envScene, 0.04).texture;

    scene.add(new THREE.HemisphereLight(0xf0f9ff, 0x475569, 1.15));
    const sun = new THREE.DirectionalLight(0xfffbeb, 1.85); sun.position.set(60, 95, 45); sun.castShadow = true; sun.shadow.mapSize.set(1024, 1024);
    const sd = 95; sun.shadow.camera.left = -sd; sun.shadow.camera.right = sd; sun.shadow.camera.top = sd; sun.shadow.camera.bottom = -sd; scene.add(sun);
    const armFill = new THREE.PointLight(0xfff7ed, 0.75, 3.2); armFill.position.set(0, 0.14, 0.2); camera.add(armFill);

    // === KOLLAR (DAHA ÖNDE) + M4 + YİYECEK/İÇECEK/BANDAJ PROPLARI ===
    const camoMat = new THREE.MeshStandardMaterial({ map: camoTex, bumpMap: fabricBump, bumpScale: 0.012, roughness: 0.88 });
    const cuffMat = new THREE.MeshStandardMaterial({ color: 0x4b5638, bumpMap: fabricBump, bumpScale: 0.01, roughness: 0.86 });
    const gloveMat = new THREE.MeshStandardMaterial({ map: gloveTex, bumpMap: fabricBump, bumpScale: 0.018, roughness: 0.76 });
    const knuckleMat = new THREE.MeshStandardMaterial({ color: 0x2d2920, roughness: 0.42, metalness: 0.35 });
    const gunMetal = new THREE.MeshStandardMaterial({ color: 0x25282d, roughness: 0.34, metalness: 0.88 });
    const gunDark = new THREE.MeshStandardMaterial({ color: 0x17191c, roughness: 0.52, metalness: 0.62 });
    const bootMat = new THREE.MeshStandardMaterial({ color: 0x23201b, roughness: 0.82 });

    function buildFpsArm(side) {
      const root = new THREE.Group();
      const sleeve = new THREE.Mesh(new THREE.CapsuleGeometry(0.068, 0.46, 8, 14), camoMat); sleeve.rotation.x = Math.PI / 2; sleeve.position.set(0, -0.02, 0.22); root.add(sleeve);
      const cuff = new THREE.Mesh(new THREE.CylinderGeometry(0.072, 0.072, 0.09, 14), cuffMat); cuff.rotation.x = Math.PI / 2; cuff.position.set(0, -0.012, -0.04); root.add(cuff);
      const fist = new THREE.Group(); fist.position.set(0, 0, -0.165);
      fist.add(new THREE.Mesh(new THREE.CapsuleGeometry(0.052, 0.045, 6, 12), gloveMat));
      const guard = new THREE.Mesh(new THREE.BoxGeometry(0.112, 0.032, 0.046), knuckleMat); guard.position.set(0, 0.041, -0.016); fist.add(guard);
      for (let i = 0; i < 4; i++) { const f = new THREE.Mesh(new THREE.CapsuleGeometry(0.013, 0.042, 5, 8), gloveMat); f.position.set(-0.039 + i * 0.026, -0.008, -0.058); f.rotation.x = 0.25; fist.add(f); }
      const thumb = new THREE.Mesh(new THREE.CapsuleGeometry(0.015, 0.04, 5, 8), gloveMat); thumb.position.set(-side * 0.052, -0.022, -0.028); thumb.rotation.set(0.55, side * 0.35, -side * 0.9); fist.add(thumb);
      root.add(fist); return root;
    }

    function buildM4() {
      const gun = new THREE.Group();
      gun.add(new THREE.Mesh(new THREE.BoxGeometry(0.072, 0.095, 0.32), gunMetal));
      const rail = new THREE.Mesh(new THREE.BoxGeometry(0.042, 0.018, 0.42), gunDark); rail.position.set(0, 0.056, -0.04); gun.add(rail);
      const handguard = new THREE.Mesh(new THREE.BoxGeometry(0.062, 0.068, 0.24), gunDark); handguard.position.set(0, 0.008, -0.28); gun.add(handguard);
      const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.013, 0.013, 0.26, 12), gunMetal); barrel.rotation.x = Math.PI / 2; barrel.position.set(0, 0.014, -0.49); gun.add(barrel);
      const mag = new THREE.Mesh(new THREE.BoxGeometry(0.036, 0.16, 0.068), gunDark); mag.position.set(0, -0.11, -0.06); mag.rotation.x = 0.22; gun.add(mag);
      const stock = new THREE.Mesh(new THREE.BoxGeometry(0.05, 0.11, 0.22), gunDark); stock.position.set(0, -0.01, 0.26); gun.add(stock);
      const optic = new THREE.Mesh(new THREE.BoxGeometry(0.048, 0.048, 0.085), gunDark); optic.position.set(0, 0.086, 0.02); gun.add(optic);
      const flash = new THREE.Mesh(new THREE.ConeGeometry(0.11, 0.28, 6), new THREE.MeshBasicMaterial({ color: 0xfb923c, transparent: true, opacity: 0 })); flash.rotation.x = -Math.PI / 2; flash.position.set(0, 0.014, -0.78); gun.add(flash);
      gun.userData.flash = flash; return gun;
    }

    const viewModel = new THREE.Group();
    const leftArm = buildFpsArm(-1), rightArm = buildFpsArm(1), m4Model = buildM4(); m4Model.visible = false;
    const bottleProp = new THREE.Mesh(new THREE.CylinderGeometry(0.036, 0.036, 0.19, 12), new THREE.MeshStandardMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.82, roughness: 0.2 })); bottleProp.visible = false;
    const barProp = new THREE.Mesh(new THREE.BoxGeometry(0.095, 0.032, 0.055), new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.65 })); barProp.visible = false;
    const bandageProp = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.045, 0.11, 12), new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.9 })); bandageProp.rotation.z = Math.PI / 2; bandageProp.visible = false;

    const leftBase = { x: -0.22, y: -0.16, z: -0.41, rx: 0.2, ry: 0.26, rz: -0.16 };
    const rightBase = { x: 0.22, y: -0.16, z: -0.41, rx: 0.2, ry: -0.26, rz: 0.16 };
    viewModel.add(leftArm, rightArm, m4Model, bottleProp, barProp, bandageProp); camera.add(viewModel);

    // === EŞİT & DİZDEN KIRILAN BACAKLAR ===
    const lowerBody = new THREE.Group();
    function makeEqualLeg(sx) {
      const hip = new THREE.Group(); hip.position.set(sx, 0.88, 0.04);
      const thigh = new THREE.Mesh(new THREE.CapsuleGeometry(0.09, 0.34, 6, 12), camoMat); thigh.position.set(0, -0.21, 0); thigh.castShadow = true; hip.add(thigh);
      const kneePivot = new THREE.Group(); kneePivot.position.set(0, -0.44, 0);
      kneePivot.add(new THREE.Mesh(new THREE.SphereGeometry(0.08, 10, 8), knuckleMat));
      const shin = new THREE.Mesh(new THREE.CapsuleGeometry(0.074, 0.32, 6, 12), camoMat); shin.position.set(0, -0.21, 0); shin.castShadow = true; kneePivot.add(shin);
      const boot = new THREE.Mesh(new THREE.CapsuleGeometry(0.068, 0.16, 6, 10), bootMat); boot.rotation.x = Math.PI / 2; boot.position.set(0, -0.41, -0.07); boot.castShadow = true; kneePivot.add(boot);
      hip.add(kneePivot); return { hip, kneePivot };
    }
    const legL = makeEqualLeg(-0.145), legR = makeEqualLeg(0.145); lowerBody.add(legL.hip, legR.hip); scene.add(lowerBody);

    // === FARKLI FARKLI EVLER ===
    const ground = new THREE.Mesh(new THREE.PlaneGeometry(360, 360), new THREE.MeshStandardMaterial({ map: asphaltTex, roughness: 0.92 }));
    ground.rotation.x = -Math.PI / 2; ground.receiveShadow = true; scene.add(ground);

    const stripeMat = new THREE.MeshBasicMaterial({ color: 0xe2e8f0 });
    for (let z = -80; z <= 80; z += 10) { const s = new THREE.Mesh(new THREE.PlaneGeometry(0.35, 4.2), stripeMat); s.rotation.x = -Math.PI / 2; s.position.set(0, 0.02, z); scene.add(s); }

    const floorMat = new THREE.MeshStandardMaterial({ map: woodMap, roughness: 0.82 });
    const glassMat = new THREE.MeshStandardMaterial({ color: 0x7dd3fc, transparent: true, opacity: 0.45, roughness: 0.15, metalness: 0.3 });
    const furnitureMat = new THREE.MeshStandardMaterial({ color: 0x5c4028, roughness: 0.8 });
    const mattressMat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.9 });
    const metalMat = new THREE.MeshStandardMaterial({ color: 0x334155, metalness: 0.7, roughness: 0.4 });

    const wallBoxes = [], floorSlabs = [], ramps = [], inspectables = [], hitTargets = [];
    function addWallBox(cx, cz, w, d, baseY, h) { wallBoxes.push({ minX: cx - w / 2, maxX: cx + w / 2, minZ: cz - d / 2, maxZ: cz + d / 2, baseY, topY: baseY + h }); }

    function createUniqueHouse(x, z, w, d, floorH, styleIdx, hasBalcony) {
      const st = houseStyles[styleIdx % houseStyles.length];
      const roofMat = new THREE.MeshStandardMaterial({ color: st.roofColor, roughness: 0.78 });
      const g = new THREE.Group(), wt = 0.55, doorW = 2.6, sideW = (w - doorW) / 2, totalH = floorH * 2;

      const f1 = new THREE.Mesh(new THREE.BoxGeometry(w, 0.3, d), floorMat); f1.position.set(0, 0.15, 0); f1.receiveShadow = true; g.add(f1);
      floorSlabs.push({ minX: x - w / 2, maxX: x + w / 2, minZ: z - d / 2, maxZ: z + d / 2, y: 0.3 });

      const frontL = new THREE.Mesh(new THREE.BoxGeometry(sideW, totalH, wt), st.wallMat); frontL.position.set(-(doorW / 2 + sideW / 2), totalH / 2, d / 2 - wt / 2); frontL.castShadow = true; g.add(frontL);
      const frontR = new THREE.Mesh(new THREE.BoxGeometry(sideW, totalH, wt), st.wallMat); frontR.position.set(doorW / 2 + sideW / 2, totalH / 2, d / 2 - wt / 2); frontR.castShadow = true; g.add(frontR);
      const lintel = new THREE.Mesh(new THREE.BoxGeometry(doorW, totalH - 2.6, wt), st.wallMat); lintel.position.set(0, 2.6 + (totalH - 2.6) / 2, d / 2 - wt / 2); g.add(lintel);
      hitTargets.push(frontL, frontR, lintel);
      addWallBox(x - (doorW / 2 + sideW / 2), z + d / 2 - wt / 2, sideW, wt, 0, totalH);
      addWallBox(x + (doorW / 2 + sideW / 2), z + d / 2 - wt / 2, sideW, wt, 0, totalH);

      const backW = new THREE.Mesh(new THREE.BoxGeometry(w, totalH, wt), st.wallMat); backW.position.set(0, totalH / 2, -d / 2 + wt / 2); backW.castShadow = true; g.add(backW);
      const leftW = new THREE.Mesh(new THREE.BoxGeometry(wt, totalH, d), st.wallMat); leftW.position.set(-w / 2 + wt / 2, totalH / 2, 0); leftW.castShadow = true; g.add(leftW);
      const rightW = new THREE.Mesh(new THREE.BoxGeometry(wt, totalH, d), st.wallMat); rightW.position.set(w / 2 - wt / 2, totalH / 2, 0); rightW.castShadow = true; g.add(rightW);
      hitTargets.push(backW, leftW, rightW);
      addWallBox(x, z - d / 2 + wt / 2, w, wt, 0, totalH);
      addWallBox(x - w / 2 + wt / 2, z, wt, d, 0, totalH);
      addWallBox(x + w / 2 - wt / 2, z, wt, d, 0, totalH);

      [[-w * 0.3, 1.8], [w * 0.3, 1.8], [-w * 0.3, floorH + 1.8], [w * 0.3, floorH + 1.8]].forEach(([wx, wy]) => {
        const win = new THREE.Mesh(new THREE.BoxGeometry(2.0, 1.4, 0.12), glassMat); win.position.set(wx, wy, d / 2 + 0.02); g.add(win);
      });

      if (hasBalcony) {
        const balc = new THREE.Mesh(new THREE.BoxGeometry(w * 0.55, 0.25, 1.3), roofMat); balc.position.set(0, floorH, d / 2 + 0.65); g.add(balc);
        const rail = new THREE.Mesh(new THREE.BoxGeometry(w * 0.55, 0.95, 0.12), metalMat); rail.position.set(0, floorH + 0.55, d / 2 + 1.25); g.add(rail);
      }

      const div1 = new THREE.Mesh(new THREE.BoxGeometry(wt, floorH, d * 0.44), st.wallMat); div1.position.set(0.5, floorH / 2, -d * 0.25); g.add(div1);
      addWallBox(x + 0.5, z - d * 0.25, wt, d * 0.44, 0, floorH);

      const f2L = new THREE.Mesh(new THREE.BoxGeometry(w * 0.62, 0.3, d), floorMat); f2L.position.set(-w * 0.19, floorH, 0); f2L.receiveShadow = true; g.add(f2L);
      const f2R = new THREE.Mesh(new THREE.BoxGeometry(w * 0.38, 0.3, d * 0.48), floorMat); f2R.position.set(w * 0.31, floorH, -d * 0.26); f2R.receiveShadow = true; g.add(f2R);
      floorSlabs.push({ minX: x - w / 2, maxX: x + w * 0.12, minZ: z - d / 2, maxZ: z + d / 2, y: floorH + 0.15 });
      floorSlabs.push({ minX: x + w * 0.12, maxX: x + w / 2, minZ: z - d / 2, maxZ: z - d * 0.02, y: floorH + 0.15 });

      const stairLen = 5.4, stairW = 2.0, stair = new THREE.Mesh(new THREE.BoxGeometry(stairW, 0.28, stairLen), furnitureMat);
      stair.position.set(w * 0.28, floorH * 0.5, d * 0.18); stair.rotation.x = 0.56; stair.castShadow = true; g.add(stair);
      ramps.push({ minX: x + w * 0.28 - stairW / 2, maxX: x + w * 0.28 + stairW / 2, minZ: z + d * 0.18 - stairLen / 2, maxZ: z + d * 0.18 + stairLen / 2, y0: 0, y1: floorH + 0.15 });

      const roof = new THREE.Mesh(new THREE.BoxGeometry(w + 0.9, 0.5, d + 0.9), roofMat); roof.position.set(0, totalH + 0.25, 0); roof.castShadow = true; g.add(roof);

      function addBed(bx, by, bz, isBunk = false) {
        const frame = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.45, 2.3), furnitureMat); frame.position.set(bx, by + 0.22, bz); g.add(frame);
        const pad = new THREE.Mesh(new THREE.BoxGeometry(1.25, 0.22, 2.15), mattressMat); pad.position.set(bx, by + 0.52, bz); g.add(pad);
        if (isBunk) {
          const postGeo = new THREE.CylinderGeometry(0.06, 0.06, 1.7, 6);
          [[-0.65, -1.05], [0.65, -1.05], [-0.65, 1.05], [0.65, 1.05]].forEach(([px, pz]) => { const p = new THREE.Mesh(postGeo, metalMat); p.position.set(bx + px, by + 0.85, bz + pz); g.add(p); });
          const topPad = new THREE.Mesh(new THREE.BoxGeometry(1.25, 0.22, 2.15), mattressMat); topPad.position.set(bx, by + 1.55, bz); g.add(topPad);
        }
        addWallBox(x + bx, z + bz, 1.4, 2.3, by, isBunk ? 1.8 : 0.7);
        inspectables.push({ x: x + bx, y: by, z: z + bz, label: isBunk ? 'Ranza' : 'Yatak' });
      }
      function addCabinet(cx, cy, cz) {
        const cab = new THREE.Mesh(new THREE.BoxGeometry(1.45, 1.9, 0.7), furnitureMat); cab.position.set(cx, cy + 0.95, cz); cab.castShadow = true; g.add(cab);
        const handle = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.08, 0.08), metalMat); handle.position.set(cx, cy + 1.05, cz + 0.37); g.add(handle);
        addWallBox(x + cx, z + cz, 1.45, 0.7, cy, 1.9);
        inspectables.push({ x: x + cx, y: cy, z: z + cz, label: 'Dolap / Çekmece' });
      }
      addBed(-w * 0.28, 0.3, -d * 0.24, true); addCabinet(-w * 0.28, 0.3, d * 0.22);
      addBed(-w * 0.25, floorH + 0.15, -d * 0.18, false); addCabinet(-w * 0.28, floorH + 0.15, d * 0.24);
      g.position.set(x, 0, z); scene.add(g);
    }

    [
      [-22, -24, 13, 12, 3.4, 0, true],
      [22, -24, 15, 13, 3.6, 1, false],
      [-22, 22, 14, 12, 3.3, 2, true],
      [22, 22, 13, 14, 3.5, 3, false],
      [0, -48, 16, 12, 3.6, 1, true],
      [46, -4, 14, 12, 3.4, 2, false],
      [-46, -4, 15, 13, 3.5, 3, true],
      [0, 48, 15, 12, 3.4, 0, false]
    ].forEach(h => createUniqueHouse(...h));

    const marketPos = { x: 0, z: -10 }, mMat = new THREE.MeshStandardMaterial({ color: 0x1e3a5f, roughness: 0.78 }), mGroup = new THREE.Group();
    const mFloor = new THREE.Mesh(new THREE.BoxGeometry(9.4, 0.25, 7.4), floorMat); mFloor.position.set(0, 0.125, 0); mFloor.receiveShadow = true; mGroup.add(mFloor);
    const mBack = new THREE.Mesh(new THREE.BoxGeometry(9, 3.8, 0.5), mMat); mBack.position.set(0, 1.9, -3.5); mGroup.add(mBack);
    const mLeft = new THREE.Mesh(new THREE.BoxGeometry(0.5, 3.8, 7), mMat); mLeft.position.set(-4.25, 1.9, 0); mGroup.add(mLeft);
    const mRight = new THREE.Mesh(new THREE.BoxGeometry(0.5, 3.8, 7), mMat); mRight.position.set(4.25, 1.9, 0); mGroup.add(mRight);
    const mRoof = new THREE.Mesh(new THREE.BoxGeometry(9.8, 0.4, 7.8), mMat); mRoof.position.set(0, 4.0, 0); mGroup.add(mRoof);
    const mShelf = new THREE.Mesh(new THREE.BoxGeometry(7.2, 1.2, 0.9), furnitureMat); mShelf.position.set(0, 0.72, -2.5); mGroup.add(mShelf);
    const mSign = new THREE.Mesh(new THREE.BoxGeometry(5.8, 1.35, 0.22), new THREE.MeshBasicMaterial({ map: bin102Tex })); mSign.position.set(0, 4.85, 3.75); mGroup.add(mSign);
    mGroup.position.set(marketPos.x, 0, marketPos.z); scene.add(mGroup);
    addWallBox(marketPos.x, marketPos.z - 3.5, 9, 0.6, 0, 3.8); addWallBox(marketPos.x - 4.25, marketPos.z, 0.6, 7, 0, 3.8);
    addWallBox(marketPos.x + 4.25, marketPos.z, 0.6, 7, 0, 3.8); addWallBox(marketPos.x, marketPos.z - 2.5, 7.2, 0.9, 0, 1.4);

    const sparks = [], sparkGeo = new THREE.BoxGeometry(0.14, 0.14, 0.14), sparkMat = new THREE.MeshBasicMaterial({ color: 0xfbbf24 }), tracers = [];
    function spawnImpact(pos, origin) {
      for (let i = 0; i < 6; i++) { const m = new THREE.Mesh(sparkGeo, sparkMat); m.position.copy(pos); scene.add(m); sparks.push({ m, vx: (Math.random() - 0.5) * 8, vy: 2 + Math.random() * 6, vz: (Math.random() - 0.5) * 8, life: 0.35 }); }
      const line = new THREE.Line(new THREE.BufferGeometry().setFromPoints([origin.clone(), pos.clone()]), new THREE.LineBasicMaterial({ color: 0xfde047, transparent: true, opacity: 0.85 }));
      scene.add(line); tracers.push({ line, life: 0.08 });
    }

    // === UI & KONTROLLER ===
    const btnSettings = document.getElementById('btn-settings'), btnFireMode = document.getElementById('btn-fire-mode'), btnSprintLock = document.getElementById('btn-sprint-lock');
    const btnProne = document.getElementById('btn-prone'), btnCrouch = document.getElementById('btn-crouch'), btnJump = document.getElementById('btn-jump'), btnPunch = document.getElementById('btn-punch');
    const btnBag = document.getElementById('btn-bag'), btnWatch = document.getElementById('btn-watch'), slotFist = document.getElementById('slot-fist'), slotM4 = document.getElementById('slot-m4');
    const arrowEl = document.getElementById('joy-forward-arrow'), marketPrompt = document.getElementById('market-prompt'), searchPrompt = document.getElementById('search-prompt');

    function refreshHud() {
      btnSprintLock.textContent = player.sprintLocked ? 'KOŞU KİLİDİ: ON' : 'KOŞU KİLİDİ: OFF';
      btnSprintLock.classList.toggle('active', player.sprintLocked); btnCrouch.classList.toggle('active', player.stance === 'crouch'); btnProne.classList.toggle('active', player.stance === 'prone');
      slotFist.classList.toggle('active', (player.pendingWeapon || player.weapon) === 'fist'); slotM4.classList.toggle('active', (player.pendingWeapon || player.weapon) === 'm4');
      btnPunch.textContent = player.weapon === 'm4' ? 'ATEŞ' : 'VUR';
      btnFireMode.classList.toggle('show', player.weapon === 'm4'); btnFireMode.textContent = player.fireMode === 'auto' ? 'MOD: OTO' : 'MOD: TEKLİ';
      m4Model.visible = player.weapon === 'm4' && player.useAnimTimer <= 0;
    }

    function requestSwap(target) { if (player.weapon === target && !player.pendingWeapon) return; player.firingHeld = false; player.pendingWeapon = target; player.swapTimer = 0.26; playUi(520); refreshHud(); }
    slotFist.addEventListener('pointerdown', (e) => { e.stopPropagation(); requestSwap('fist'); });
    slotM4.addEventListener('pointerdown', (e) => { e.stopPropagation(); requestSwap('m4'); });
    btnFireMode.addEventListener('pointerdown', (e) => { e.stopPropagation(); player.fireMode = player.fireMode === 'auto' ? 'single' : 'auto'; playUi(740); refreshHud(); });

    searchPrompt.addEventListener('click', (e) => { e.stopPropagation(); const near = inspectables.find(it => Math.hypot(player.x - it.x, player.z - it.z) < 3.0 && Math.abs(player.y - it.y) < 1.8); playUi(620); showToast(near ? `${near.label} boş.` : 'Eşya boş.'); });

    const panelSettings = document.getElementById('panel-settings'), panelBag = document.getElementById('panel-bag'), panelWatch = document.getElementById('panel-watch'), panelMarket = document.getElementById('panel-market');
    const closeAllPanels = () => [panelSettings, panelBag, panelWatch, panelMarket].forEach(p => p.classList.remove('open'));
    btnSettings.addEventListener('click', (e) => { e.stopPropagation(); const open = panelSettings.classList.contains('open'); closeAllPanels(); if (!open) panelSettings.classList.add('open'); });
    document.getElementById('close-settings').addEventListener('click', closeAllPanels);
    btnBag.addEventListener('click', (e) => { e.stopPropagation(); if (player.editingLayout) return; renderBag(); closeAllPanels(); panelBag.classList.add('open'); });
    document.getElementById('close-bag').addEventListener('click', closeAllPanels);
    btnWatch.addEventListener('click', (e) => { e.stopPropagation(); if (player.editingLayout) return; updateVitalsUI(); closeAllPanels(); panelWatch.classList.add('open'); });
    document.getElementById('close-watch').addEventListener('click', closeAllPanels);
    marketPrompt.addEventListener('click', (e) => { e.stopPropagation(); renderMarket(); closeAllPanels(); panelMarket.classList.add('open'); });
    document.getElementById('close-market').addEventListener('click', closeAllPanels);

    const toggleBtn = (id, fn) => document.getElementById(id).addEventListener('click', function () { fn(this); });
    toggleBtn('tog-fps', (b) => { const on = fpsBadge.style.display === 'none'; fpsBadge.style.display = on ? 'block' : 'none'; b.classList.toggle('on', on); b.textContent = on ? 'AÇIK' : 'KAPALI'; });
    toggleBtn('tog-shadows', (b) => { renderer.shadowMap.enabled = !renderer.shadowMap.enabled; sun.castShadow = renderer.shadowMap.enabled; b.classList.toggle('on', renderer.shadowMap.enabled); b.textContent = renderer.shadowMap.enabled ? 'AÇIK' : 'KAPALI'; });
    toggleBtn('tog-fog', (b) => { const on = !scene.fog; scene.fog = on ? defaultFog : null; b.classList.toggle('on', on); b.textContent = on ? 'AÇIK' : 'KAPALI'; });
    toggleBtn('tog-sound', (b) => { soundEnabled = !soundEnabled; b.classList.toggle('on', soundEnabled); b.textContent = soundEnabled ? 'AÇIK' : 'KAPALI'; });
    const qualities = ['YÜKSEK', 'ORTA', 'DÜŞÜK']; let qIdx = 0;
    toggleBtn('tog-quality', (b) => { qIdx = (qIdx + 1) % 3; renderer.setPixelRatio([Math.min(devicePixelRatio, 2), 1.0, 0.7][qIdx]); renderer.setSize(innerWidth, innerHeight); b.textContent = qualities[qIdx]; });

    const movables = document.querySelectorAll('.movable');
    document.getElementById('btn-edit-layout').addEventListener('click', () => { closeAllPanels(); player.editingLayout = true; document.body.classList.add('editing-layout'); });
    document.getElementById('btn-save-layout').addEventListener('click', () => { saveLayout(); player.editingLayout = false; document.body.classList.remove('editing-layout'); showToast('Yerleşim kaydedildi.'); });
    document.getElementById('btn-reset-layout').addEventListener('click', () => { localStorage.removeItem(LAYOUT_KEY); location.reload(); });

    movables.forEach((el) => {
      let dragId = null, ox = 0, oy = 0;
      el.addEventListener('pointerdown', (e) => { if (!player.editingLayout) return; e.stopPropagation(); dragId = e.pointerId; el.setPointerCapture(dragId); const r = el.getBoundingClientRect(); ox = e.clientX - r.left; oy = e.clientY - r.top; });
      el.addEventListener('pointermove', (e) => { if (!player.editingLayout || e.pointerId !== dragId) return; e.stopPropagation(); el.style.left = `${Math.max(4, Math.min(innerWidth - 40, e.clientX - ox))}px`; el.style.top = `${Math.max(4, Math.min(innerHeight - 40, e.clientY - oy))}px`; el.style.right = 'auto'; el.style.bottom = 'auto'; });
      const endDrag = (e) => { if (e.pointerId === dragId) dragId = null; };
      el.addEventListener('pointerup', endDrag); el.addEventListener('pointercancel', endDrag);
    });

    const zone = document.getElementById('joystick-zone'), knob = document.getElementById('joystick-knob');
    let joyId = null; const joyVec = { x: 0, y: 0 }; const maxRadius = 46;
    function updateJoystick(cx, cy) {
      const rect = zone.getBoundingClientRect(); let dx = cx - (rect.left + rect.width / 2), dy = cy - (rect.top + rect.height / 2);
      const dist = Math.hypot(dx, dy); if (dist > maxRadius) { dx = (dx / dist) * maxRadius; dy = (dy / dist) * maxRadius; }
      knob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`; joyVec.x = dx / maxRadius; joyVec.y = dy / maxRadius;
    }
    zone.addEventListener('pointerdown', (e) => { if (player.editingLayout) return; e.stopPropagation(); joyId = e.pointerId; zone.setPointerCapture(joyId); updateJoystick(e.clientX, e.clientY); });
    zone.addEventListener('pointermove', (e) => { if (e.pointerId === joyId) { e.stopPropagation(); updateJoystick(e.clientX, e.clientY); } });
    const releaseJoy = (e) => { if (e.pointerId === joyId) { joyId = null; joyVec.x = 0; joyVec.y = 0; knob.style.transform = 'translate(-50%, -50%)'; } };
    zone.addEventListener('pointerup', releaseJoy); zone.addEventListener('pointercancel', releaseJoy);

    const raycaster = new THREE.Raycaster();
    function fireM4Shot() {
      const spreadAmt = Math.min(0.065, player.spread + (player.sprintLocked ? 0.028 : 0.008));
      player.recoil = 0.13; player.spread = Math.min(0.055, player.spread + 0.014); player.shake = 0.052; player.flashTimer = 0.06; playShot();
      raycaster.setFromCamera(new THREE.Vector2((Math.random() - 0.5) * spreadAmt * 8, (Math.random() - 0.5) * spreadAmt * 8), camera);
      const hits = raycaster.intersectObjects(hitTargets, false);
      const muzzleWorld = new THREE.Vector3(0, 0, -0.75).applyMatrix4(m4Model.matrixWorld);
      if (hits.length && hits[0].distance < 130) spawnImpact(hits[0].point, muzzleWorld);
    }

    btnSprintLock.addEventListener('pointerdown', (e) => { if (player.editingLayout) return; e.stopPropagation(); player.sprintLocked = !player.sprintLocked; if (player.sprintLocked) player.stance = 'stand'; playUi(580); refreshHud(); });
    btnCrouch.addEventListener('pointerdown', (e) => { if (player.editingLayout) return; e.stopPropagation(); player.stance = player.stance === 'crouch' ? 'stand' : 'crouch'; player.sprintLocked = false; playUi(440); refreshHud(); });
    btnProne.addEventListener('pointerdown', (e) => { if (player.editingLayout) return; e.stopPropagation(); player.stance = player.stance === 'prone' ? 'stand' : 'prone'; player.sprintLocked = false; playUi(380); refreshHud(); });
    btnJump.addEventListener('pointerdown', (e) => { if (player.editingLayout) return; e.stopPropagation(); if (player.isGrounded && player.stance !== 'prone') { player.velY = 9.6; player.isGrounded = false; player.stance = 'stand'; playStep(true); refreshHud(); } });
    btnPunch.addEventListener('pointerdown', (e) => {
      if (player.editingLayout || player.swapTimer > 0 || player.useAnimTimer > 0) return; e.stopPropagation();
      if (player.weapon === 'm4') { if (player.fireMode === 'auto') { player.firingHeld = true; if (player.fireCooldown <= 0) { fireM4Shot(); player.fireCooldown = 0.11; } } else if (player.fireCooldown <= 0) { fireM4Shot(); player.fireCooldown = 0.22; } }
      else if (player.punchTimer <= 0.04) { player.punchSide *= -1; player.punchTimer = player.punchDuration; player.shake = 0.024; playPunch(); }
    });
    const stopFire = () => { player.firingHeld = false; };
    btnPunch.addEventListener('pointerup', stopFire); btnPunch.addEventListener('pointercancel', stopFire);

    const lookPointers = new Map();
    window.addEventListener('pointerdown', (e) => { if (!kunyeName || player.editingLayout) return; if (e.target.closest('#joystick-zone, .ctrl-btn, .slot-btn, .hud-btn, .overlay-panel, .prompt-btn')) return; lookPointers.set(e.pointerId, { x: e.clientX, y: e.clientY }); });
    window.addEventListener('pointermove', (e) => { const prev = lookPointers.get(e.pointerId); if (!prev) return; player.camYaw -= (e.clientX - prev.x) * 0.0062; player.camPitch = Math.max(-1.25, Math.min(1.05, player.camPitch - (e.clientY - prev.y) * 0.0048)); prev.x = e.clientX; prev.y = e.clientY; });
    const removeLook = (e) => lookPointers.delete(e.pointerId);
    window.addEventListener('pointerup', removeLook); window.addEventListener('pointercancel', removeLook);

    const collidesAt = (nx, nz, yFoot, r = 0.58) => wallBoxes.some(b => yFoot < b.topY - 0.18 && yFoot + 1.2 > b.baseY && nx + r > b.minX && nx - r < b.maxX && nz + r > b.minZ && nz - r < b.maxZ);
    function getSupportY(x, z, curY) {
      let sup = 0;
      for (const f of floorSlabs) { if (x >= f.minX && x <= f.maxX && z >= f.minZ && z <= f.maxZ && curY >= f.y - 0.85 && f.y > sup) sup = f.y; }
      for (const rm of ramps) { if (x >= rm.minX && x <= rm.maxX && z >= rm.minZ && z <= rm.maxZ) { const t = Math.max(0, Math.min(1, (rm.maxZ - z) / (rm.maxZ - rm.minZ))); const ry = rm.y0 + (rm.y1 - rm.y0) * t; if (curY >= ry - 0.9 && ry > sup) sup = ry; } }
      return sup;
    }

    let lastTime = performance.now(), fpsFrames = 0, fpsLast = performance.now();

    function animate(now) {
      const dt = Math.min(0.05, (now - lastTime) / 1000); lastTime = now;

      fpsFrames++;
      if (now - fpsLast >= 500) {
        const fps = Math.round((fpsFrames * 1000) / (now - fpsLast));
        fpsBadge.textContent = `FPS: ${fps}`; fpsBadge.style.color = fps >= 50 ? '#4ade80' : (fps >= 30 ? '#facc15' : '#f87171');
        fpsFrames = 0; fpsLast = now;
      }

      if (player.fireCooldown > 0) player.fireCooldown = Math.max(0, player.fireCooldown - dt);
      if (player.weapon === 'm4' && player.fireMode === 'auto' && player.firingHeld && player.swapTimer <= 0 && player.useAnimTimer <= 0 && player.fireCooldown <= 0) { fireM4Shot(); player.fireCooldown = 0.11; }

      for (let i = sparks.length - 1; i >= 0; i--) { const s = sparks[i]; s.life -= dt; s.vy -= 18 * dt; s.m.position.x += s.vx * dt; s.m.position.y += s.vy * dt; s.m.position.z += s.vz * dt; if (s.life <= 0) { scene.remove(s.m); sparks.splice(i, 1); } }
      for (let i = tracers.length - 1; i >= 0; i--) { const tr = tracers[i]; tr.life -= dt; if (tr.life <= 0) { scene.remove(tr.line); tracers.splice(i, 1); } }

      marketPrompt.classList.toggle('show', Math.hypot(player.x - marketPos.x, player.z - marketPos.z) < 7.2 && player.y < 2.2 && !player.editingLayout);
      const nearItem = inspectables.find(it => Math.hypot(player.x - it.x, player.z - it.z) < 3.0 && Math.abs(player.y - it.y) < 1.8);
      searchPrompt.classList.toggle('show', !!nearItem && !player.editingLayout);
      if (nearItem) searchPrompt.textContent = `🔍 ${nearItem.label.toUpperCase()} ARAŞTIR`;

      let moveX = joyVec.x, moveY = joyVec.y, targetSpeed = 7.2;
      if (player.sprintLocked) { if (moveY > 0.55) { player.sprintLocked = false; refreshHud(); } else { moveY = -1; moveX *= 0.45; targetSpeed = 11.4; } }
      else if (player.stance === 'crouch') targetSpeed = 3.8;
      else if (player.stance === 'prone') targetSpeed = 1.9;

      const mag = Math.hypot(moveX, moveY); let desiredVx = 0, desiredVz = 0;
      if (mag > 0.08 && kunyeName) {
        const forward = new THREE.Vector3(-Math.sin(player.camYaw), 0, -Math.cos(player.camYaw)), right = new THREE.Vector3(Math.cos(player.camYaw), 0, -Math.sin(player.camYaw));
        const dir = new THREE.Vector3().addScaledVector(forward, -moveY).addScaledVector(right, moveX).normalize();
        desiredVx = dir.x * targetSpeed * Math.min(1, mag); desiredVz = dir.z * targetSpeed * Math.min(1, mag);
        arrowEl.style.setProperty('--arrow-rot', `${(Math.atan2(moveX, -moveY) * 180) / Math.PI}deg`); arrowEl.classList.add('lit');
      } else { arrowEl.style.setProperty('--arrow-rot', '0deg'); arrowEl.classList.toggle('lit', player.sprintLocked); }

      const accel = player.isGrounded ? 10.5 : 3.2;
      player.vx += (desiredVx - player.vx) * Math.min(1, dt * accel); player.vz += (desiredVz - player.vz) * Math.min(1, dt * accel);

      const prevX = player.x, prevZ = player.z;
      if (!collidesAt(player.x + player.vx * dt, player.z, player.y)) player.x += player.vx * dt; else player.vx = 0;
      if (!collidesAt(player.x, player.z + player.vz * dt, player.y)) player.z += player.vz * dt; else player.vz = 0;

      const supportY = getSupportY(player.x, player.z, player.y), wasGrounded = player.isGrounded;
      player.velY += -23 * dt; player.y += player.velY * dt;
      if (player.y <= supportY) { if (!wasGrounded && player.velY < -6) { player.shake = Math.min(0.06, -player.velY * 0.004); playStep(true); } player.y = supportY; player.velY = 0; player.isGrounded = true; }

      const speedNow = Math.hypot(player.vx, player.vz), isMoving = speedNow > 0.35;
      if (isMoving) { player.bobTime += dt * (speedNow * 1.25); player.stepDist += Math.hypot(player.x - prevX, player.z - prevZ); if (player.isGrounded && player.stepDist > (player.sprintLocked ? 3.2 : 2.3)) { player.stepDist = 0; playStep(player.sprintLocked); } }

      player.eyeHeight += ((player.stance === 'prone' ? 0.42 : (player.stance === 'crouch' ? 1.02 : 1.72)) - player.eyeHeight) * Math.min(1, dt * 11);

      lowerBody.position.set(player.x, player.y + (player.stance === 'prone' ? -0.45 : (player.stance === 'crouch' ? -0.32 : 0)), player.z);
      lowerBody.rotation.set(player.stance === 'prone' ? Math.PI * 0.44 : 0, player.camYaw, 0);
      const swingL = isMoving ? Math.sin(player.bobTime) * 0.42 : 0, swingR = isMoving ? Math.sin(player.bobTime + Math.PI) * 0.42 : 0;
      legL.hip.rotation.x = swingL - 0.12; legR.hip.rotation.x = swingR - 0.12;
      const kneeBend = player.stance === 'crouch' ? 0.85 : (player.stance === 'prone' ? 0.2 : 0.3);
      legL.kneePivot.rotation.x = Math.max(0, -swingL * 0.85) + kneeBend; legR.kneePivot.rotation.x = Math.max(0, -swingR * 0.85) + kneeBend;

      let slingOffsetY = 0, slingRotZ = 0;
      if (player.swapTimer > 0) { player.swapTimer = Math.max(0, player.swapTimer - dt); if (player.swapTimer < 0.13 && player.pendingWeapon) { player.weapon = player.pendingWeapon; player.pendingWeapon = null; refreshHud(); } const ph = Math.sin((player.swapTimer / 0.26) * Math.PI); slingOffsetY = ph * 0.36; slingRotZ = ph * 0.72; }
      if (player.useAnimTimer > 0) { player.useAnimTimer = Math.max(0, player.useAnimTimer - dt); if (player.useAnimTimer === 0) { player.useAnimType = null; bottleProp.visible = false; barProp.visible = false; bandageProp.visible = false; refreshHud(); } }
      if (player.punchTimer > 0) player.punchTimer = Math.max(0, player.punchTimer - dt);

      const punchPhase = player.punchTimer > 0 ? Math.sin((player.punchTimer / player.punchDuration) * Math.PI) : 0;
      const bobAmp = isMoving ? (player.sprintLocked ? 0.032 : 0.016) : 0.004, breath = now * 0.0022, bobX = isMoving ? Math.cos(player.bobTime * 0.5) * (bobAmp * 0.7) : 0;
      const swayX = Math.sin(now * 0.0045) * (player.recoil * 0.28), swayY = Math.cos(now * 0.007) * (player.recoil * 0.18);

      player.recoil = Math.max(0, player.recoil - dt * 0.62); player.spread = Math.max(0, player.spread - dt * 0.12); player.flashTimer = Math.max(0, player.flashTimer - dt);
      m4Model.userData.flash.material.opacity = player.flashTimer > 0 ? 0.96 : 0;

      if (player.useAnimTimer > 0) {
        const prog = 1 - player.useAnimTimer / player.useAnimDuration;
        const pulse = Math.sin(prog * Math.PI * 3);
        bottleProp.visible = player.useAnimType === 'drink';
        barProp.visible = player.useAnimType === 'eat';
        bandageProp.visible = player.useAnimType === 'bandage';

        if (bottleProp.visible) {
          rightArm.position.set(0.11, -0.06 + Math.abs(pulse) * 0.08, -0.49);
          rightArm.rotation.set(-0.85 - Math.abs(pulse) * 0.35, -0.5, 0.22);
          bottleProp.position.set(0.06, -0.01 + Math.abs(pulse) * 0.07, -0.54);
          bottleProp.rotation.set(-1.1 - Math.abs(pulse) * 0.4, 0, 0.2);
          leftArm.position.set(-0.22, -0.21, -0.41); leftArm.rotation.set(0.2, 0.26, -0.16);
        } else if (barProp.visible) {
          rightArm.position.set(0.1, -0.12 + pulse * 0.04, -0.52 - Math.abs(pulse) * 0.05);
          rightArm.rotation.set(-0.65, -0.4, 0.18);
          barProp.position.set(0.04, -0.08 + pulse * 0.03, -0.57);
          barProp.rotation.set(0.2, pulse * 0.4, 0.1);
          leftArm.position.set(-0.22, -0.21, -0.41); leftArm.rotation.set(0.2, 0.26, -0.16);
        } else if (bandageProp.visible) {
          rightArm.position.set(0.12, -0.18, -0.48); rightArm.rotation.set(-0.35, -0.6, 0.2);
          leftArm.position.set(-0.14, -0.2, -0.46); leftArm.rotation.set(0.25, 0.55, -0.2);
          bandageProp.position.set(0.0, -0.19, -0.52); bandageProp.rotation.y = prog * Math.PI * 4;
        }
      } else if (player.weapon === 'm4') {
        m4Model.position.set(0.13 + bobX * 0.5 + swayX, -0.15 + slingOffsetY + swayY + (isMoving ? Math.sin(player.bobTime) * bobAmp * 0.5 : Math.sin(breath) * 0.004), -0.51 + player.recoil);
        m4Model.rotation.set(player.recoil * 1.15 + slingRotZ * 0.7, swayX * 0.4, slingRotZ);
        leftArm.position.set(-0.04 + bobX * 0.5, -0.2 + slingOffsetY, -0.51 + player.recoil); leftArm.rotation.set(0.32 + slingRotZ * 0.5, -0.52, -0.18);
        rightArm.position.set(0.21 + bobX * 0.5, -0.23 + slingOffsetY, -0.31 + player.recoil); rightArm.rotation.set(0.14 + player.recoil * 0.7 + slingRotZ * 0.5, 0.12, 0.08);
      } else {
        const lPunch = player.punchSide === -1 ? punchPhase : 0, rPunch = player.punchSide === 1 ? punchPhase : 0;
        leftArm.position.set(leftBase.x + bobX + lPunch * 0.15, leftBase.y - slingOffsetY * 0.5 + (isMoving ? Math.sin(player.bobTime) * bobAmp : Math.sin(breath) * 0.006) + lPunch * 0.09, leftBase.z - lPunch * 0.28);
        leftArm.rotation.set(leftBase.rx - lPunch * 0.18, leftBase.ry - lPunch * 0.35, leftBase.rz);
        rightArm.position.set(rightBase.x + bobX - rPunch * 0.15, rightBase.y - slingOffsetY * 0.5 + (isMoving ? Math.sin(player.bobTime + Math.PI) * bobAmp : Math.sin(breath + 0.5) * 0.006) + rPunch * 0.09, rightBase.z - rPunch * 0.28);
        rightArm.rotation.set(rightBase.rx - rPunch * 0.18, rightBase.ry + rPunch * 0.35, rightBase.rz);
      }

      player.shake = Math.max(0, player.shake - dt * 0.18);
      camera.position.set(player.x + (Math.random() - 0.5) * player.shake, player.y + player.eyeHeight + (isMoving ? Math.abs(Math.sin(player.bobTime)) * 0.032 : 0) + (Math.random() - 0.5) * player.shake, player.z);
      camera.lookAt(camera.position.x - Math.sin(player.camYaw) * Math.cos(player.camPitch), camera.position.y + Math.sin(player.camPitch), camera.position.z - Math.cos(player.camYaw) * Math.cos(player.camPitch));

      renderer.render(scene, camera); requestAnimationFrame(animate);
    }

    updateVitalsUI(); renderBag(); refreshHud(); requestAnimationFrame(animate);
    addEventListener('resize', () => { camera.aspect = innerWidth / innerHeight; camera.updateProjectionMatrix(); renderer.setSize(innerWidth, innerHeight); });
  </script>
</body>
</html>
