<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>小豬存股儀表板</title>

  <!-- PWA 與 iPhone 全螢幕 App 設定 -->
  <link rel="manifest" href="./manifest.json" />
  <meta name="theme-color" content="#FFF9F2" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="小豬存股" />
  <link rel="icon" type="image/svg+xml" href="./icon.svg" />
  <link rel="apple-touch-icon" id="appleTouchIcon" href="./icon.svg" />

  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg-cream: #FFF9F2;
      --card-bg: rgba(255, 255, 255, 0.93);
      --border-warm: #F2DFCE;
      --text-main: #4A3B32;
      --text-sub: #8A7568;
      --coral: #FF7E6B;
      --coral-dark: #E85D4A;
      --shadow-warm: 0 8px 24px rgba(173, 126, 92, 0.10);
    }

    * { box-sizing: border-box; font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      color: var(--text-main);
      background-color: var(--bg-cream);
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='220' height='220' viewBox='0 0 220 220'%3E%3Cg fill='none' stroke-linecap='round' stroke-linejoin='round' opacity='0.34'%3E%3Cg stroke='%23E89C84' stroke-width='2'%3E%3Cellipse cx='48' cy='50' rx='18' ry='13' fill='%23FFE6DC'/%3E%3Ccircle cx='65' cy='49' r='4' fill='%23FFD3C2'/%3E%3Cpath d='M40 38 l-4 -7 l7 3 M54 38 l4 -6 l2 6 M30 48 q-5 -4 -2 -8 M39 62 v5 M55 62 v5 M43 43 h9'/%3E%3Ccircle cx='57' cy='46' r='1.2' fill='%23E89C84'/%3E%3C/g%3E%3Cg stroke='%2378C2A4' stroke-width='2'%3E%3Cpath d='M165 62 v-18 M165 48 c-10 -2 -14 -12 -4 -14 c8 -2 10 8 4 14 M165 44 c10 -2 15 -10 6 -13 c-7 -2 -10 7 -6 13' fill='%23DFF5EC'/%3E%3Cpath d='M155 63 q10 -4 20 0'/%3E%3C/g%3E%3Cg stroke='%23E8B44C' stroke-width='2'%3E%3Ccircle cx='52' cy='162' r='13' fill='%23FFF0C7'/%3E%3Cpath d='M47 160 h0.1 M57 160 h0.1 M48 166 q4 4 8 0'/%3E%3C/g%3E%3Cg stroke='%238DBBE0' stroke-width='2'%3E%3Cpath d='M145 168 h32 a9 9 0 0 0 0 -18 a12 12 0 0 0 -23 -3 a8 8 0 0 0 -9 21 z' fill='%23E8F4FC'/%3E%3C/g%3E%3Cpath d='M110 26 l2 6 l6 2 l-6 2 l-2 6 l-2 -6 l-6 -2 l6 -2 z' fill='%23FAD48B' stroke='%23E6B450' stroke-width='1.2'/%3E%3Cpath d='M112 112 l2 5 l5 2 l-5 2 l-2 5 l-2 -5 l-5 -2 l5 -2 z' fill='%23F7B5A7' stroke='%23E88E7B' stroke-width='1.2'/%3E%3Ccircle cx='22' cy='112' r='3' fill='%23F3D1B0'/%3E%3Ccircle cx='196' cy='110' r='3.5' fill='%23C9E8D9'/%3E%3Ccircle cx='106' cy='198' r='3' fill='%23D6C7F0'/%3E%3C/g%3E%3C/svg%3E");
      min-height: 100vh;
      padding: calc(16px + env(safe-area-inset-top)) 14px calc(52px + env(safe-area-inset-bottom));
    }

    .container { max-width: 1280px; margin: 0 auto; }

    .header {
      background: var(--card-bg);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1.5px solid var(--border-warm);
      border-radius: 24px;
      padding: 16px 20px;
      box-shadow: var(--shadow-warm);
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px;
      margin-bottom: 18px;
    }
    .brand { display: flex; align-items: center; gap: 12px; }
    .brand-icon {
      width: 46px; height: 46px; border-radius: 16px;
      background: linear-gradient(135deg, #FFD2C4, #FFE8B6);
      display: flex; align-items: center; justify-content: center;
      font-size: 24px; box-shadow: 0 4px 10px rgba(255, 126, 107, 0.2);
    }
    .brand h1 { margin: 0; font-size: 20px; font-weight: 900; }
    .brand small { color: var(--text-sub); font-size: 12px; display: block; margin-top: 2px; }

    .header-meta { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    .pill {
      background: #FFF4EA; border: 1px solid var(--border-warm);
      border-radius: 999px; padding: 6px 12px; font-size: 12px;
      color: var(--text-main); display: inline-flex; align-items: center; gap: 6px;
    }
    .pill.clickable { cursor: pointer; transition: 0.2s; }
    .pill.clickable:hover { background: #FFE8D4; }

    .btn {
      border: none; border-radius: 14px; padding: 9px 15px;
      font-size: 13px; font-weight: 700; cursor: pointer;
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      transition: transform 0.12s, opacity 0.2s, background 0.2s;
    }
    .btn:active { transform: scale(0.97); }
    .btn-primary { background: linear-gradient(135deg, #FF8E7B, #FF705B); color: #fff; box-shadow: 0 4px 12px rgba(255, 112, 91, 0.28); }
    .btn-mint { background: linear-gradient(135deg, #6BC7A4, #4EB38D); color: #fff; box-shadow: 0 4px 12px rgba(78, 179, 141, 0.25); }
    .btn-soft { background: #FFF2E6; color: var(--text-main); border: 1px solid var(--border-warm); }
    .btn-soft:hover { background: #FFE6D1; }
    .btn-privacy-on { background: #4A3B32; color: #FFF9F2; box-shadow: 0 4px 12px rgba(74, 59, 50, 0.22); }
    .btn-privacy-on:hover { opacity: 0.92; }
    .btn-danger { background: #FF6B6B; color: #fff; padding: 5px 10px; border-radius: 10px; font-size: 12px; }
    .btn-danger:hover { background: #E84E4E; }
    .btn-edit { background: #FFF0D4; color: #8F5C00; padding: 5px 10px; border-radius: 10px; font-size: 12px; }
    .btn-edit:hover { background: #FFE3B0; }

    .tabs {
      display: flex; gap: 10px; margin-bottom: 18px;
      background: rgba(255, 255, 255, 0.78);
      padding: 6px; border-radius: 18px; border: 1.5px solid var(--border-warm);
      width: fit-content;
    }
    .tab-btn {
      border: none; background: transparent; color: var(--text-sub);
      padding: 10px 22px; border-radius: 13px; font-size: 14px; font-weight: 700; cursor: pointer; transition: 0.2s;
    }
    .tab-btn.active { background: #fff; color: var(--coral-dark); box-shadow: 0 4px 12px rgba(173, 126, 92, 0.14); }

    .tab2-toolbar {
      display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px;
      margin-bottom: 16px; padding: 11px 18px;
      background: var(--card-bg);
      backdrop-filter: blur(8px);
      border: 1.5px solid var(--border-warm);
      border-radius: 18px;
      box-shadow: var(--shadow-warm);
    }
    .toolbar-hint { font-size: 12px; color: var(--text-sub); font-weight: 500; }

    .card {
      background: var(--card-bg);
      backdrop-filter: blur(8px);
      border: 1.5px solid var(--border-warm);
      border-radius: 22px;
      padding: 20px 22px;
      box-shadow: var(--shadow-warm);
      margin-bottom: 18px;
    }
    .card-title {
      margin: 0 0 14px; font-size: 16px; font-weight: 800;
      display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px;
    }
    .title-left { display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }
    .year-select {
      padding: 6px 12px;
      border-radius: 12px;
      border: 1.5px solid #E8C5A8;
      background: #FFF6EE;
      color: var(--coral-dark);
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      outline: none;
      transition: 0.2s;
    }
    .year-select:hover { background: #FFEAD8; }
    .year-select:focus { border-color: var(--coral); box-shadow: 0 0 0 3px rgba(255, 126, 107, 0.15); }

    .type-selector {
      display: flex; flex-wrap: wrap; gap: 10px;
      margin-bottom: 16px; padding: 8px;
      background: #FFF5EC; border: 1.5px solid var(--border-warm); border-radius: 16px;
    }
    .type-btn {
      flex: 1; min-width: 96px;
      border: 1.5px solid transparent; background: transparent;
      color: var(--text-sub); padding: 10px 12px; border-radius: 12px;
      font-size: 14px; font-weight: 800; cursor: pointer; transition: 0.2s;
      display: flex; align-items: center; justify-content: center; gap: 6px;
    }
    .type-btn:hover { background: rgba(255, 255, 255, 0.6); }
    .type-btn.active-tw { background: #E7F7F0; color: #247A58; border-color: #9EDBC1; box-shadow: 0 3px 10px rgba(91, 185, 149, 0.16); }
    .type-btn.active-us { background: #EAF3FC; color: #2B69A3; border-color: #A6CCF0; box-shadow: 0 3px 10px rgba(107, 174, 214, 0.18); }
    .type-btn.active-fund { background: #FFF0D9; color: #9C5F08; border-color: #F2CB8D; box-shadow: 0 3px 10px rgba(245, 184, 65, 0.18); }

    .type-hint {
      font-size: 12px; color: var(--text-sub); margin: -6px 0 14px;
      padding: 8px 12px; border-radius: 10px; background: #FFFBF7; border-left: 3px solid var(--coral);
    }

    .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(155px, 1fr)); gap: 12px; }
    .field label {
      display: flex; align-items: center; gap: 6px;
      font-size: 12px; font-weight: 700; color: var(--text-sub); margin-bottom: 5px;
    }
    .field input, .field select {
      width: 100%; padding: 9px 12px; border-radius: 12px;
      border: 1.5px solid #EBD7C5; background: #FFFDFB;
      color: var(--text-main); font-size: 16px; outline: none; transition: 0.2s;
    }
    .field input:focus, .field select:focus { border-color: var(--coral); box-shadow: 0 0 0 3px rgba(255, 126, 107, 0.15); }
    .field input[readonly] { background: #F9F2EB; color: #7A6356; font-weight: 700; cursor: not-allowed; }

    .mini-badge { font-size: 10px; padding: 1px 6px; border-radius: 999px; font-weight: 800; }
    .badge-manual { background: #FFE6DF; color: #C94836; }
    .badge-auto { background: #E3F5ED; color: #267D5B; }

    .preview-bar {
      margin-top: 14px; padding: 12px 16px; border-radius: 14px;
      background: #FFF5EC; border: 1px dashed #F0C4A8;
      display: flex; flex-wrap: wrap; gap: 14px; align-items: center; justify-content: space-between;
      font-size: 13px;
    }
    .preview-bar strong { color: var(--coral-dark); font-size: 15px; }

    .chips { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-top: 10px; }
    .chip {
      background: #FFF1E4; border: 1px solid #F0D2BA; border-radius: 999px;
      padding: 5px 12px; font-size: 12px; font-weight: 700;
      display: inline-flex; align-items: center; gap: 6px;
    }
    .chip button {
      border: none; background: #F5B5A8; color: #fff; width: 18px; height: 18px;
      border-radius: 50%; cursor: pointer; font-size: 11px; line-height: 1; padding: 0;
    }

    .table-wrap {
      overflow: auto;
      -webkit-overflow-scrolling: touch;
      max-height: 550px;
      border-radius: 14px;
      border: 1.5px solid var(--border-warm);
      background: #fff;
    }
    .table-wrap::-webkit-scrollbar { width: 9px; height: 9px; }
    .table-wrap::-webkit-scrollbar-track { background: #FFF6EE; border-radius: 8px; }
    .table-wrap::-webkit-scrollbar-thumb { background: #E7C3AA; border-radius: 8px; }

    table { width: 100%; border-collapse: separate; border-spacing: 0; min-width: 1140px; background: #fff; font-size: 13px; }
    table.summary-table { min-width: 840px; }
    thead th {
      position: sticky; top: 0; z-index: 3;
      height: 42px;
      background: #FFF3E8; color: var(--text-main); font-weight: 800;
      padding: 0 10px; text-align: left;
      border-bottom: 1.5px solid var(--border-warm); white-space: nowrap;
    }
    th.sortable { cursor: pointer; user-select: none; transition: background 0.15s; }
    th.sortable:hover { background: #FFE6D1; }
    th.sort-active { background: #FFE3CB; color: var(--coral-dark); }
    .sort-icon { font-size: 11px; margin-left: 4px; opacity: 0.45; }
    th.sort-active .sort-icon { opacity: 1; color: var(--coral-dark); }

    tbody tr { height: 46px; }
    tbody td { padding: 6px 10px; border-bottom: 1px solid #F7EBE0; vertical-align: middle; white-space: nowrap; }
    tbody tr:hover td { background: #FFFBF7; }

    tfoot td {
      position: sticky; bottom: 0; z-index: 3;
      height: 44px;
      background: #FFF6EE; font-weight: 800; padding: 0 10px;
      border-top: 2px solid var(--border-warm); white-space: nowrap;
    }

    .price-cell { display: inline-flex; align-items: center; gap: 5px; }
    .price-input {
      width: 84px; padding: 4px 7px; border-radius: 8px;
      border: 1.5px solid #EBD7C5; font-size: 14px; text-align: right; background: #FFFDFB;
    }
    .icon-btn {
      border: none; background: #FFF0E3; border-radius: 8px; width: 28px; height: 28px;
      cursor: pointer; font-size: 12px; display: inline-flex; align-items: center; justify-content: center;
    }
    .icon-btn:hover { background: #FFE0C7; }

    .pos { color: #2E9A70; font-weight: 800; }
    .neg { color: #E05252; font-weight: 800; }
    .tag-tw { background: #E9F6F0; color: #247A58; padding: 2px 7px; border-radius: 6px; font-size: 11px; font-weight: 800; }
    .tag-us { background: #EAF2FC; color: #2B69A3; padding: 2px 7px; border-radius: 6px; font-size: 11px; font-weight: 800; }
    .tag-fund { background: #FFF0D9; color: #9C5F08; padding: 2px 7px; border-radius: 6px; font-size: 11px; font-weight: 800; }

    .kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-bottom: 18px; }
    .kpi-card {
      background: var(--card-bg); border: 1.5px solid var(--border-warm);
      border-radius: 20px; padding: 15px 16px; box-shadow: var(--shadow-warm);
    }
    .kpi-label { font-size: 12px; color: var(--text-sub); font-weight: 700; }
    .kpi-val { font-size: 22px; font-weight: 900; margin-top: 6px; word-break: break-all; }
    .kpi-sub { font-size: 11px; color: var(--text-sub); margin-top: 4px; }

    .charts-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 340px), 1fr)); gap: 18px; margin-bottom: 18px; }
    .chart-box { position: relative; height: 480px; }
    .roi-chart-box { position: relative; height: 310px; }
    .trend-box { position: relative; height: 340px; }
    .roi-trend-box { position: relative; height: 300px; }

    .roi-list { margin-top: 12px; display: grid; gap: 6px; max-height: 240px; overflow-y: auto; }
    .roi-item {
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
      padding: 6px 10px; border-radius: 10px; background: #FFF8F2; font-size: 12px;
    }
    .roi-item-name { display: inline-flex; align-items: center; gap: 7px; }
    .roi-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; border: 1px solid rgba(74, 59, 50, 0.15); }

    .empty-state { text-align: center; padding: 38px 16px; color: var(--text-sub); font-size: 14px; }

    .loading-pill {
      position: fixed; bottom: 20px; right: 20px; z-index: 999;
      background: #4A3B32; color: #FFF9F2; padding: 10px 18px; border-radius: 999px;
      font-size: 13px; font-weight: 700; box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      display: none; align-items: center; gap: 8px;
    }
    .toast {
      position: fixed; top: calc(18px + env(safe-area-inset-top)); left: 50%; transform: translateX(-50%); z-index: 1000;
      background: #4A3B32; color: #fff; padding: 10px 20px; border-radius: 999px;
      font-size: 13px; font-weight: 700; opacity: 0; pointer-events: none; transition: 0.25s;
      max-width: 90vw; text-align: center;
    }
    .toast.show { opacity: 1; }

    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(74, 59, 50, 0.4);
      backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px); z-index: 998;
      display: none; align-items: center; justify-content: center; padding: 16px;
    }
    .modal-backdrop.show { display: flex; }
    .modal {
      background: #FFFDFB; border: 2px solid var(--border-warm); border-radius: 22px;
      max-width: 420px; width: 100%; padding: 22px; box-shadow: 0 18px 40px rgba(74, 59, 50, 0.2);
      text-align: center;
    }
    .modal h3 { margin: 0 0 8px; font-size: 18px; }
    .modal p { margin: 0 0 16px; color: var(--text-sub); font-size: 13px; line-height: 1.5; }
    .modal-input {
      width: 100%; padding: 10px 12px; border-radius: 12px;
      border: 1.5px solid #EBD7C5; font-size: 15px; margin-bottom: 12px; outline: none;
    }
    .modal-input:focus { border-color: var(--coral); }
    .modal-actions { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; }

    .hidden { display: none !important; }

    /* 手機版 App 化：底部固定分頁導覽列（類似 iOS 原生 App） */
    @media (max-width: 768px) {
      body { padding-bottom: calc(96px + env(safe-area-inset-bottom)); }
      .header { padding: 14px 16px; border-radius: 20px; }
      .brand h1 { font-size: 18px; }
      .card { padding: 16px 15px; border-radius: 20px; }
      .chart-box { height: 380px; }
      .tabs {
        position: fixed;
        left: 12px;
        right: 12px;
        bottom: calc(10px + env(safe-area-inset-bottom));
        width: auto;
        z-index: 900;
        margin: 0;
        padding: 6px;
        background: rgba(255, 252, 248, 0.92);
        backdrop-filter: blur(14px);
        -webkit-backdrop-filter: blur(14px);
        box-shadow: 0 10px 30px rgba(74, 59, 50, 0.18);
        justify-content: space-around;
      }
      .tab-btn { flex: 1; padding: 12px 10px; font-size: 14px; }
      .loading-pill { bottom: calc(82px + env(safe-area-inset-bottom)); right: 14px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <div class="brand">
        <div class="brand-icon">🐷</div>
        <div>
          <h1>小豬存股儀表板</h1>
          <small>📱 PWA 獨立版 ｜ ☁️ Google Sheets 雲端同步 ｜ 每日 18:00 更新</small>
        </div>
      </div>
      <div class="header-meta">
        <span class="pill" id="twClock">🕒 --:--:--</span>
        <span class="pill clickable" onclick="openFxModal()" title="點擊修改或恢復自動匯率">
          💱 USD/TWD: <strong id="fxVal">--</strong>
        </span>
        <span class="pill">🔄 <span id="lastUpdateText">--</span></span>
        <button class="btn btn-mint" onclick="handleRefreshAll()">✨ 更新報價</button>
        <button class="btn btn-soft" onclick="openApiModal()" title="設定後端 GAS API 網址與密碼">⚙️</button>
      </div>
    </div>

    <!-- 分頁切換列（手機版自動固定於畫面底部） -->
    <div class="tabs">
      <button class="tab-btn active" id="tabBtn2" onclick="switchTab(2)">📊 資產圖表與趨勢</button>
      <button class="tab-btn" id="tabBtn1" onclick="switchTab(1)">📝 投入紀錄與管理</button>
    </div>

    <!-- 分頁一（預設顯示）：資產圖表與趨勢 -->
    <div id="tab2">
      <div class="tab2-toolbar">
        <span class="toolbar-hint">🔒 一鍵隱藏／顯示本頁所有 NT$、目前實際金額、目前實際價值與目前單位數</span>
        <button type="button" class="btn btn-soft" id="privacyToggleBtn" onclick="toggleHideAmounts()">🙈 隱藏金額／單位數</button>
      </div>

      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-label">💰 總投入成本（含手續費）</div>
          <div class="kpi-val" id="kpiCost">NT$ 0</div>
          <div class="kpi-sub">含台美股與基金手續費</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">🌟 目前總市值</div>
          <div class="kpi-val" id="kpiValue">NT$ 0</div>
          <div class="kpi-sub" id="kpiCountSub">共 0 檔標的</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">📈 未實現總損益</div>
          <div class="kpi-val" id="kpiPnl">NT$ 0</div>
          <div class="kpi-sub">目前市值 − 總投入成本</div>
        </div>
        <div class="kpi-card">
          <div class="kpi-label">🎯 總報酬率</div>
          <div class="kpi-val" id="kpiRoi">0.00%</div>
          <div class="kpi-sub">整體資產報酬表現</div>
        </div>
      </div>

      <div class="charts-row">
        <div class="card" style="margin-bottom:0;">
          <div class="card-title"><span>🥧 已投入比例圓餅圖</span></div>
          <div class="chart-box"><canvas id="allocChart"></canvas></div>
        </div>
        <div class="card" style="margin-bottom:0;">
          <div class="card-title"><span>🍩 報酬率圓餅圖與明細</span></div>
          <div class="roi-chart-box"><canvas id="roiChart"></canvas></div>
          <div class="roi-list" id="roiDetailList"></div>
        </div>
      </div>

      <div class="card">
        <div class="card-title">
          <div class="title-left">
            <select id="trendYearSelect" class="year-select" aria-label="選擇資產成長趨勢圖年份" onchange="renderTrendChart()"></select>
            <span>📈 資產成長趨勢圖 <small id="trendSubHint" style="font-size:12px; color:var(--text-sub); font-weight:500;"></small></span>
          </div>
          <button class="btn btn-soft" onclick="handleRebuildSnapshots()">🔄 統計 2026 起 1/15 日快照</button>
        </div>
        <div class="trend-box"><canvas id="trendChart"></canvas></div>
      </div>

      <div class="card">
        <div class="card-title">
          <div class="title-left">
            <select id="roiTrendYearSelect" class="year-select" aria-label="選擇報酬率走勢圖年份" onchange="renderRoiTrendChart()"></select>
            <span>🎯 報酬率走勢圖 <small id="roiTrendSubHint" style="font-size:12px; color:var(--text-sub); font-weight:500;"></small></span>
          </div>
        </div>
        <div class="roi-trend-box"><canvas id="roiTrendChart"></canvas></div>
      </div>

      <div class="card">
        <div class="card-title">
          <span>💼 各標的目前持股與實際價值 <small id="holdingsFxHint" style="font-size:12px; color:var(--text-sub); font-weight:500;"></small></span>
        </div>
        <div class="table-wrap" id="holdingsSummaryContainer"></div>
      </div>
    </div>

    <!-- 分頁二：投入紀錄與管理 -->
    <div id="tab1" class="hidden">
      <div class="card">
        <div class="card-title">
          <span>🏷️ 自訂欄位管理</span>
          <div style="display:flex; gap:8px; flex-wrap:wrap;">
            <input id="newFieldInput" type="text" placeholder="輸入欄位名稱（如：券商、策略）"
              style="padding:7px 12px; border-radius:12px; border:1.5px solid #EBD7C5; font-size:15px; width:200px;">
            <button class="btn btn-soft" onclick="addCustomField()">➕ 添加欄位</button>
          </div>
        </div>
        <div class="chips" id="customFieldChips"></div>
      </div>

      <div class="card">
        <div class="card-title">
          <span id="formTitle">🌱 新增投入紀錄</span>
          <span style="font-size:12px; color:var(--text-sub); font-weight:500;">請先選擇資產類別</span>
        </div>

        <div class="type-selector">
          <button type="button" class="type-btn active-tw" id="btnTypeTW" onclick="setAssetType('TW')">🇹🇼 台股</button>
          <button type="button" class="type-btn" id="btnTypeUS" onclick="setAssetType('US')">🇺🇸 美股</button>
          <button type="button" class="type-btn" id="btnTypeFUND" onclick="setAssetType('FUND')">🏦 基金</button>
        </div>
        <div class="type-hint" id="typeHint"></div>

        <input type="hidden" id="editId" value="">
        <div class="form-grid">
          <div class="field">
            <label id="lblSymbol">台股代號 *</label>
            <input id="fSymbol" type="text" placeholder="例：0050、0052、00713" oninput="updateCalcPreview()">
          </div>
          <div class="field">
            <label>中文名稱 <span class="mini-badge badge-auto">留空自動查</span></label>
            <input id="fCustomName" type="text" placeholder="例：元大台灣50（可不填）" oninput="updateCalcPreview()">
          </div>
          <div class="field">
            <label>投入日期 *</label>
            <input id="fDate" type="date">
          </div>
          <div class="field">
            <label>幣別</label>
            <select id="fCurrency" onchange="updateCalcPreview()">
              <option value="TWD">新台幣 (TWD)</option>
              <option value="USD">美元 (USD)</option>
            </select>
          </div>
          <div class="field">
            <label id="lblPrice">投入價格 (TWD) *</label>
            <input id="fPrice" type="number" step="any" min="0" placeholder="成交單價" oninput="onPriceOrUnitsInput()">
          </div>
          <div class="field">
            <label id="lblUnits">單位數 / 股數 * <span class="mini-badge badge-manual">手填整數</span></label>
            <input id="fUnits" type="number" step="1" min="0" placeholder="請輸入整數股數" oninput="onPriceOrUnitsInput()">
          </div>
          <div class="field">
            <label id="lblAmount">投入金額 (TWD) *</label>
            <input id="fAmount" type="number" step="any" min="0" placeholder="不含手續費" oninput="onAmountInput()">
          </div>
          <div class="field">
            <label id="lblFee">手續費 (TWD)</label>
            <input id="fFee" type="number" step="any" min="0" value="0" oninput="updateCalcPreview()">
          </div>
        </div>

        <div class="form-grid" id="dynamicFormFields" style="margin-top:12px;"></div>

        <div class="preview-bar">
          <div id="previewText"></div>
          <div style="display:flex; gap:8px;">
            <button class="btn btn-soft hidden" id="cancelEditBtn" onclick="resetForm()">取消編輯</button>
            <button class="btn btn-primary" id="submitBtn" onclick="submitTransaction()">➕ 加入紀錄</button>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-title">
          <span>📋 投入明細表 <small id="tableCountHint" style="font-size:12px; color:var(--text-sub); font-weight:500;"></small></span>
          <div style="display:flex; gap:8px; align-items:center; flex-wrap:wrap;">
            <select id="filterType" onchange="renderTable()"
              style="padding:7px 12px; border-radius:12px; border:1.5px solid #EBD7C5; font-size:14px; background:#fff;">
              <option value="ALL">全部類別</option>
              <option value="TW">🇹🇼 台股</option>
              <option value="US">🇺🇸 美股</option>
              <option value="FUND">🏦 基金</option>
            </select>
            <select id="filterSymbol" onchange="renderTable()"
              style="padding:7px 12px; border-radius:12px; border:1.5px solid #EBD7C5; font-size:14px; background:#fff;">
              <option value="ALL">全部標的</option>
            </select>
          </div>
        </div>
        <div class="table-wrap" id="tableContainer"></div>
      </div>
    </div>
  </div>

  <!-- 刪除確認彈窗 -->
  <div class="modal-backdrop" id="deleteModal">
    <div class="modal">
      <div style="font-size:36px; margin-bottom:6px;">🗑️</div>
      <h3>確定要刪除這筆紀錄嗎？</h3>
      <p id="deleteModalDesc"></p>
      <div class="modal-actions">
        <button class="btn btn-soft" onclick="closeDeleteModal()">先不要</button>
        <button class="btn btn-danger" style="padding:9px 18px; font-size:13px;" onclick="confirmDelete()">確定刪除</button>
      </div>
    </div>
  </div>

  <!-- 匯率修改彈窗 -->
  <div class="modal-backdrop" id="fxModal">
    <div class="modal">
      <div style="font-size:32px; margin-bottom:6px;">💱</div>
      <h3>設定美元匯率 (USD/TWD)</h3>
      <p>用於換算美股與美元基金的成本與目前市值；平時由 Google Finance 自動抓取。</p>
      <input id="fxInput" class="modal-input" type="number" step="0.01" style="width:160px; text-align:center;">
      <div class="modal-actions">
        <button class="btn btn-soft" onclick="closeFxModal()">取消</button>
        <button class="btn btn-soft" onclick="saveFx(true)">恢復自動</button>
        <button class="btn btn-primary" onclick="saveFx(false)">儲存</button>
      </div>
    </div>
  </div>

  <!-- 後端 GAS API 連線設定彈窗 -->
  <div class="modal-backdrop" id="apiModal">
    <div class="modal">
      <div style="font-size:32px; margin-bottom:6px;">🔗</div>
      <h3>連線設定（GAS 後端）</h3>
      <p>請貼上 Google Apps Script 部署後的 <code>/exec</code> 網址；若後端有設 <code>API_SECRET</code> 請一併輸入（僅存於本機）。</p>
      <input id="apiUrlInput" class="modal-input" type="url" placeholder="https://script.google.com/macros/s/.../exec">
      <input id="apiSecretInput" class="modal-input" type="password" placeholder="存取密碼（若後端未設可留空）">
      <div class="modal-actions">
        <button class="btn btn-soft" onclick="closeApiModal()">關閉</button>
        <button class="btn btn-primary" onclick="saveApiConfig()">儲存並同步</button>
      </div>
    </div>
  </div>

  <div class="loading-pill" id="loadingPill">🐷 雲端同步中...</div>
  <div class="toast" id="toast"></div>

  <script>
    // ★ 可直接把你的 GAS 部署網址貼在這裡（也可留空，打開網頁後透過右上角 ⚙️ 貼上）
    const DEFAULT_GAS_URL = '';

    const STORAGE_KEYS = {
      API_URL: 'piggy_gas_api_url',
      API_SECRET: 'piggy_gas_api_secret',
      HIDE: 'piggy_hide_amounts',
      CACHE: 'piggy_cached_state'
    };

    let STATE = {
      exchangeRate: 32.5,
      lastUpdate: '尚未更新',
      customFields: ['備註'],
      nameMap: {},
      transactions: [],
      quotes: {},
      snapshots: []
    };
    let currentAssetType = 'TW';
    let pendingDeleteId = null;
    let hideAmounts = false;
    let sortState = { key: 'date', dir: 'desc' };
    let holdingsSortState = { key: 'valTwd', dir: 'desc' };
    let charts = { alloc: null, roi: null, trend: null, roiTrend: null };

    const YEAR_MIN = 2026;
    const YEAR_MAX = 2060;
    const MASK_DIGITS = '••••••';
    const MACARON = ['#FF8B7B', '#F7C259', '#6BC7A4', '#72B4E8', '#B195E3', '#F598B8', '#8BD3C7', '#F4A261', '#A3C962', '#D9A7C7'];
    const TYPE_LABELS = { TW: '台股', US: '美股', FUND: '基金' };
    const TEXT_SORT_KEYS = ['assetType', 'displayName', 'currency'];

    window.onload = function () {
      initAppleTouchIcon();
      if ('serviceWorker' in navigator) {
        navigator.serviceWorker.register('./sw.js').catch(() => {});
      }

      document.getElementById('fDate').value = getTodayTW();
      try { hideAmounts = localStorage.getItem(STORAGE_KEYS.HIDE) === '1'; } catch (e) {}
      updatePrivacyBtnUI();
      initYearSelectors();
      setAssetType('TW');
      startClock();

      // 先載入上次快取秒開畫面，再於背景向 GAS 同步最新資料
      try {
        const cached = localStorage.getItem(STORAGE_KEYS.CACHE);
        if (cached) {
          STATE = JSON.parse(cached);
          renderAll();
        }
      } catch (e) {}

      if (!getApiUrl()) {
        openApiModal();
      } else {
        runServer('getAllData', [], '🐷 同步雲端最新資料中...');
      }
    };

    /** 動態生成 180x180 PNG 圖示，確保 iPhone 加入主畫面顯示可愛小豬圖示 */
    function initAppleTouchIcon() {
      try {
        const c = document.createElement('canvas');
        c.width = 180; c.height = 180;
        const ctx = c.getContext('2d');
        const g = ctx.createLinearGradient(0, 0, 180, 180);
        g.addColorStop(0, '#FFD2C4');
        g.addColorStop(1, '#FFE8B6');
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, 180, 180);
        ctx.font = '108px "Apple Color Emoji", "Segoe UI Emoji", sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText('🐷', 90, 96);
        document.getElementById('appleTouchIcon').href = c.toDataURL('image/png');
      } catch (e) {}
    }

    function getApiUrl() {
      let saved = '';
      try { saved = localStorage.getItem(STORAGE_KEYS.API_URL) || ''; } catch (e) {}
      return (saved || DEFAULT_GAS_URL || '').trim();
    }

    function getApiSecret() {
      try { return localStorage.getItem(STORAGE_KEYS.API_SECRET) || ''; } catch (e) { return ''; }
    }

    function openApiModal() {
      document.getElementById('apiUrlInput').value = getApiUrl();
      document.getElementById('apiSecretInput').value = getApiSecret();
      document.getElementById('apiModal').classList.add('show');
    }

    function closeApiModal() {
      document.getElementById('apiModal').classList.remove('show');
    }

    function saveApiConfig() {
      const url = document.getElementById('apiUrlInput').value.trim();
      const secret = document.getElementById('apiSecretInput').value.trim();
      if (!url || !url.startsWith('https://script.google.com/')) {
        return showToast('請輸入正確的 Google Apps Script 部署網址（https://script.google.com/...）');
      }
      try {
        localStorage.setItem(STORAGE_KEYS.API_URL, url);
        localStorage.setItem(STORAGE_KEYS.API_SECRET, secret);
      } catch (e) {}
      closeApiModal();
      runServer('getAllData', [], '🐷 連線至試算表中...', '連線成功！');
    }

    /** 改用 Fetch API 呼叫 GAS 後端（以 text/plain 避開 CORS preflight） */
    async function runServer(fnName, args, loadingMsg, successToast, onDone) {
      const apiUrl = getApiUrl();
      if (!apiUrl) {
        openApiModal();
        return;
      }
      setLoading(true, loadingMsg);
      try {
        const res = await fetch(apiUrl, {
          method: 'POST',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify({ action: fnName, args: args || [], secret: getApiSecret() }),
          redirect: 'follow'
        });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const json = await res.json();
        if (!json.ok) {
          if (json.code === 'UNAUTHORIZED') {
            setLoading(false);
            showToast('請輸入正確的存取密碼');
            openApiModal();
            return;
          }
          throw new Error(json.error || '後端發生錯誤');
        }
        STATE = json.data;
        try { localStorage.setItem(STORAGE_KEYS.CACHE, JSON.stringify(STATE)); } catch (e) {}
        if (onDone) onDone();
        renderAll();
        setLoading(false);
        if (successToast) showToast(successToast);
      } catch (err) {
        setLoading(false);
        showToast('同步失敗：' + err.message);
      }
    }

    /** 依照「中文文字 → 數字 → 英文」排序 */
    function getLabelGroup(str) {
      const ch = String(str || '').trim()[0];
      if (!ch) return 3;
      if (/[\u4e00-\u9fff\u3400-\u4dbf\uf900-\ufaff]/.test(ch)) return 0;
      if (/[0-9]/.test(ch)) return 1;
      if (/[A-Za-z]/.test(ch)) return 2;
      return 3;
    }

    function compareLabelZhNumEn(a, b) {
      const sa = String(a || '').trim();
      const sb = String(b || '').trim();
      const ga = getLabelGroup(sa);
      const gb = getLabelGroup(sb);
      if (ga !== gb) return ga - gb;
      return ga === 0 ? sa.localeCompare(sb, 'zh-Hant') : sa.localeCompare(sb, 'en', { sensitivity: 'base' });
    }

    function getRoiSliceColor(roi, maxPos, maxNeg, posCount, negCount) {
      if (Math.abs(roi) < 0.0001) return '#E2D6CA';
      if (roi > 0) {
        const ratio = posCount <= 1 ? Math.min(roi / 25, 1) : (maxPos > 0 ? Math.min(roi / maxPos, 1) : 1);
        return `hsl(2, ${(86 - ratio * 8).toFixed(0)}%, ${(80 - ratio * 44).toFixed(0)}%)`;
      }
      const absRoi = Math.abs(roi);
      const ratio = negCount <= 1 ? Math.min(absRoi / 25, 1) : (maxNeg > 0 ? Math.min(absRoi / maxNeg, 1) : 1);
      return `hsl(148, ${(54 + ratio * 20).toFixed(0)}%, ${(78 - ratio * 46).toFixed(0)}%)`;
    }

    /** 報酬率百分比：小數點後 3 位無條件進入法（遠離 0，對應 Excel ROUNDUP） */
    function fmtRoiPct(val, decimals = 3) {
      const n = Number(val) || 0;
      if (Math.abs(n) < 1e-12) return (0).toFixed(decimals) + '%';
      const factor = Math.pow(10, decimals);
      const roundedAbs = Math.ceil(Math.abs(n) * factor - 1e-9) / factor;
      return `${n > 0 ? '+' : '-'}${roundedAbs.toFixed(decimals)}%`;
    }

    function toggleHideAmounts() {
      hideAmounts = !hideAmounts;
      try { localStorage.setItem(STORAGE_KEYS.HIDE, hideAmounts ? '1' : '0'); } catch (e) {}
      updatePrivacyBtnUI();
      renderCharts();
      showToast(hideAmounts ? '已隱藏金額與目前單位數' : '已恢復顯示金額與目前單位數');
    }

    function updatePrivacyBtnUI() {
      const btn = document.getElementById('privacyToggleBtn');
      btn.className = hideAmounts ? 'btn btn-privacy-on' : 'btn btn-soft';
      btn.textContent = hideAmounts ? '👁️ 顯示金額／單位數' : '🙈 隱藏金額／單位數';
    }

    function fmtTwd(num, showSign) {
      if (hideAmounts) return `NT$ ${MASK_DIGITS}`;
      const rounded = Math.round(Number(num) || 0);
      const sign = showSign ? (rounded >= 0 ? '+' : '-') : (rounded < 0 ? '-' : '');
      return `${sign}NT$ ${Math.abs(rounded).toLocaleString()}`;
    }

    function fmtUsd(num) {
      if (hideAmounts) return `USD ${MASK_DIGITS}`;
      return `USD ${Number(num || 0).toLocaleString(undefined, { maximumFractionDigits: 2 })}`;
    }

    function fmtUnits(units, assetType, allowMask) {
      if (allowMask && hideAmounts) return MASK_DIGITS;
      const n = Number(units) || 0;
      return assetType === 'TW' ? Math.trunc(n).toLocaleString() : n.toFixed(4);
    }

    function formatSymbolLabel(sym, cn) {
      if (!cn || cn.toUpperCase() === sym.toUpperCase()) return sym;
      return (/[\u4e00-\u9fa5]/.test(sym) && cn.indexOf(sym) === 0) ? cn : `${sym}(${cn})`;
    }

    function getSymbolDisplay(symbol) {
      const sym = String(symbol || '').trim();
      if (!sym) return '';
      const q = STATE.quotes[sym];
      if (q && q.displayName) return q.displayName;
      return formatSymbolLabel(sym, (q && q.name) || (STATE.nameMap && STATE.nameMap[sym.toUpperCase()]) || '');
    }

    function initYearSelectors() {
      const nowYear = Number(getTodayTW().slice(0, 4));
      const defaultYear = String(Math.min(Math.max(nowYear, YEAR_MIN), YEAR_MAX));
      let opts = '';
      for (let y = YEAR_MIN; y <= YEAR_MAX; y++) opts += `<option value="${y}">${y} 年</option>`;
      opts += '<option value="ALL">全部年份</option>';

      ['trendYearSelect', 'roiTrendYearSelect'].forEach(id => {
        const el = document.getElementById(id);
        el.innerHTML = opts;
        el.value = defaultYear;
      });
    }

    function getTodayTW() {
      const tw = new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Taipei' }));
      return `${tw.getFullYear()}-${String(tw.getMonth() + 1).padStart(2, '0')}-${String(tw.getDate()).padStart(2, '0')}`;
    }

    function startClock() {
      const update = () => {
        document.getElementById('twClock').textContent =
          `🕒 ${new Date().toLocaleTimeString('zh-TW', { timeZone: 'Asia/Taipei', hour12: false })}`;
      };
      update();
      setInterval(update, 1000);
    }

    function setLoading(show, msg) {
      const el = document.getElementById('loadingPill');
      el.textContent = msg || '🐷 雲端同步中...';
      el.style.display = show ? 'flex' : 'none';
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.add('show');
      setTimeout(() => t.classList.remove('show'), 2800);
    }

    function switchTab(n) {
      document.getElementById('tab1').classList.toggle('hidden', n !== 1);
      document.getElementById('tab2').classList.toggle('hidden', n !== 2);
      document.getElementById('tabBtn1').classList.toggle('active', n === 1);
      document.getElementById('tabBtn2').classList.toggle('active', n === 2);
      window.scrollTo({ top: 0, behavior: 'smooth' });
      if (n === 2) renderCharts();
    }

    /* ==================== 類別切換與動態表單 ==================== */

    function setAssetType(type, keepValues) {
      currentAssetType = type;
      document.getElementById('btnTypeTW').className = 'type-btn' + (type === 'TW' ? ' active-tw' : '');
      document.getElementById('btnTypeUS').className = 'type-btn' + (type === 'US' ? ' active-us' : '');
      document.getElementById('btnTypeFUND').className = 'type-btn' + (type === 'FUND' ? ' active-fund' : '');

      const fSymbol = document.getElementById('fSymbol');
      const fCurrency = document.getElementById('fCurrency');
      const fUnits = document.getElementById('fUnits');
      const hint = document.getElementById('typeHint');

      if (!keepValues) {
        fUnits.value = '';
        document.getElementById('fCustomName').value = '';
      }

      if (type === 'TW') {
        fCurrency.value = 'TWD';
        fCurrency.disabled = true;
        fSymbol.placeholder = '例：0050、0052、00713、2330';
        document.getElementById('lblSymbol').textContent = '台股代號 *';
        document.getElementById('lblPrice').textContent = '投入價格 (TWD) *';
        document.getElementById('lblAmount').textContent = '投入金額 (TWD) *';
        document.getElementById('lblFee').textContent = '手續費 (TWD)';
        document.getElementById('lblUnits').innerHTML = '單位數 / 股數 * <span class="mini-badge badge-manual">手填整數</span>';
        fUnits.readOnly = false;
        fUnits.step = '1';
        fUnits.placeholder = '請輸入整數股數';
        if (fUnits.value && fUnits.value.includes('.')) fUnits.value = fUnits.value.split('.')[0];
        hint.textContent = '🇹🇼 台股模式：輸入代號自動顯示「代號(中文名稱)」，股數為整數手填（無小數點），含費成本自動加上手續費。';
      } else if (type === 'US') {
        fCurrency.value = 'USD';
        fCurrency.disabled = true;
        fSymbol.placeholder = '例：QQQ、IWM、XLV、GOOG';
        document.getElementById('lblSymbol').textContent = '美股代號 *';
        document.getElementById('lblPrice').textContent = '投入價格 (USD，選填)';
        document.getElementById('lblAmount').textContent = '投入金額 (USD) *';
        document.getElementById('lblFee').textContent = '手續費 (USD)';
        document.getElementById('lblUnits').innerHTML = '單位數 / 股數 * <span class="mini-badge badge-manual">手填</span>';
        fUnits.readOnly = false;
        fUnits.step = 'any';
        fUnits.placeholder = '支援碎股（例：0.5234）';
        hint.textContent = '🇺🇸 美股模式：輸入投入金額 (USD)、手續費 (USD) 與單位數，自動依「Σ(投入金額+手續費) ÷ Σ單位數」計算平均成本 (USD)。';
      } else {
        fCurrency.disabled = false;
        if (!keepValues) fCurrency.value = 'TWD';
        fSymbol.placeholder = '例：ACDD04、安聯台灣科技';
        document.getElementById('lblSymbol').textContent = '基金代號 / 名稱 *';
        document.getElementById('lblPrice').textContent = '買進淨值 (原幣) *';
        document.getElementById('lblAmount').textContent = '投入金額 (原幣) *';
        document.getElementById('lblFee').textContent = '手續費 (原幣)';
        document.getElementById('lblUnits').innerHTML = '單位數 <span class="mini-badge badge-auto">自動計算</span>';
        fUnits.readOnly = true;
        fUnits.step = 'any';
        fUnits.placeholder = '依投入金額 ÷ 淨值自動換算';
        hint.textContent = '🏦 基金模式：輸入代號自動補上基金名稱並從 MoneyDJ 抓淨值，單位數自動計算。';
        onAmountInput();
      }
      updateCalcPreview();
    }

    function onPriceOrUnitsInput() {
      const fUnits = document.getElementById('fUnits');
      if (currentAssetType === 'TW' && fUnits.value.includes('.')) {
        fUnits.value = fUnits.value.split('.')[0];
      }
      const price = Number(document.getElementById('fPrice').value) || 0;
      const units = Number(fUnits.value) || 0;
      if (currentAssetType === 'FUND') {
        onAmountInput();
      } else if (price > 0 && units > 0) {
        document.getElementById('fAmount').value =
          currentAssetType === 'TW' ? Math.round(price * units) : Number((price * units).toFixed(2));
      }
      updateCalcPreview();
    }

    function onAmountInput() {
      if (currentAssetType === 'FUND') {
        const amount = Number(document.getElementById('fAmount').value) || 0;
        const price = Number(document.getElementById('fPrice').value) || 0;
        document.getElementById('fUnits').value = (amount > 0 && price > 0) ? (amount / price).toFixed(4) : '';
      }
      updateCalcPreview();
    }

    function getTxOrigCost(tx) {
      const orig = (Number(tx.amount) || 0) + (Number(tx.fee) || 0);
      if (orig > 0) return orig;
      if (tx.assetType === 'US' && tx.legacyCostTwd > 0) return tx.legacyCostTwd / STATE.exchangeRate;
      return 0;
    }

    function getTxCostTwd(tx) {
      const orig = (Number(tx.amount) || 0) + (Number(tx.fee) || 0);
      if (tx.assetType === 'US') {
        if (orig > 0) return orig * STATE.exchangeRate;
        return tx.legacyCostTwd > 0 ? tx.legacyCostTwd : 0;
      }
      return orig * (tx.currency === 'USD' ? STATE.exchangeRate : 1);
    }

    function getTxMarketTwd(tx) {
      const fx = tx.currency === 'USD' ? STATE.exchangeRate : 1;
      const q = STATE.quotes[tx.symbol];
      if (q && q.price > 0) return tx.units * q.price * fx;
      if (tx.buyPrice > 0) return tx.units * tx.buyPrice * fx;
      return getTxCostTwd(tx);
    }

    function updateCalcPreview() {
      const sym = document.getElementById('fSymbol').value.trim().toUpperCase();
      const customName = document.getElementById('fCustomName').value.trim();
      const amount = Number(document.getElementById('fAmount').value) || 0;
      const price = Number(document.getElementById('fPrice').value) || 0;
      const fee = Number(document.getElementById('fFee').value) || 0;
      const units = currentAssetType === 'FUND'
        ? (price > 0 ? amount / price : 0)
        : (Number(document.getElementById('fUnits').value) || 0);
      const cur = document.getElementById('fCurrency').value;

      let namePreview = '尚未輸入';
      if (sym) {
        const knownCn = customName || (STATE.quotes[sym] && STATE.quotes[sym].name) || (STATE.nameMap && STATE.nameMap[sym]) || '';
        namePreview = knownCn ? formatSymbolLabel(sym, knownCn) : `${sym}（儲存時自動查中文名）`;
      }

      const el = document.getElementById('previewText');
      if (currentAssetType === 'US') {
        const editId = document.getElementById('editId').value;
        let prevUsdCost = 0, prevUnits = 0;
        if (sym) {
          STATE.transactions.forEach(tx => {
            if (tx.symbol === sym && tx.assetType === 'US' && tx.id !== editId) {
              prevUsdCost += getTxOrigCost(tx);
              prevUnits += Number(tx.units) || 0;
            }
          });
        }
        const txCostUsd = amount + fee;
        const totalUnits = prevUnits + units;
        const avgCostUsd = totalUnits > 0 ? (prevUsdCost + txCostUsd) / totalUnits : 0;
        const costTwd = txCostUsd * STATE.exchangeRate;

        el.innerHTML = `🏷️ 標的：<strong>${escapeHtml(namePreview)}</strong> ｜ 💰 本筆含費：<strong>USD ${txCostUsd.toLocaleString(undefined, { maximumFractionDigits: 2 })}</strong>（NT$ ${Math.round(costTwd).toLocaleString()}） ｜ 📊 累計平均成本：<strong>USD ${avgCostUsd.toFixed(4)} / 股</strong>`;
      } else {
        const costTwd = (amount + fee) * (cur === 'USD' ? STATE.exchangeRate : 1);
        const unitLabel = currentAssetType === 'FUND' ? '自動換算單位數' : '手填股數';
        const unitSuffix = currentAssetType === 'TW' ? '股' : '單位';
        el.innerHTML = `🏷️ 標的：<strong>${escapeHtml(namePreview)}</strong> ｜ 📐 ${unitLabel}：<strong>${fmtUnits(units, currentAssetType)}</strong> ${unitSuffix} ｜ 💰 含費成本：<strong>NT$ ${Math.round(costTwd).toLocaleString()}</strong>`;
      }
    }

    /* ==================== 渲染與排序 ==================== */

    function renderAll() {
      document.getElementById('fxVal').textContent = Number(STATE.exchangeRate).toFixed(2);
      document.getElementById('lastUpdateText').textContent = STATE.lastUpdate || '尚未更新';
      renderCustomFields();
      renderFilterOptions();
      renderTable();
      updateCalcPreview();
      if (!document.getElementById('tab2').classList.contains('hidden')) renderCharts();
    }

    function renderCustomFields() {
      const currentVals = {};
      STATE.customFields.forEach(f => {
        const el = document.getElementById('cf_' + encodeURIComponent(f));
        if (el) currentVals[f] = el.value;
      });

      document.getElementById('customFieldChips').innerHTML = STATE.customFields.length
        ? STATE.customFields.map(f => `
            <span class="chip">${escapeHtml(f)}
              <button title="移除欄位" onclick="removeCustomField('${escapeAttr(f)}')">×</button>
            </span>`).join('')
        : '<span style="font-size:12px; color:var(--text-sub);">尚未設定自訂欄位</span>';

      document.getElementById('dynamicFormFields').innerHTML = STATE.customFields.map(f => `
        <div class="field">
          <label>${escapeHtml(f)}</label>
          <input id="cf_${encodeURIComponent(f)}" type="text" placeholder="選填" value="${escapeAttr(currentVals[f] || '')}">
        </div>`).join('');
    }

    function addCustomField() {
      const input = document.getElementById('newFieldInput');
      const name = input.value.trim();
      if (!name) return showToast('請輸入欄位名稱');
      if (STATE.customFields.includes(name)) return showToast('這個欄位已經存在囉！');
      input.value = '';
      runServer('saveCustomFields', [[...STATE.customFields, name]], '🏷️ 新增欄位中...', '已新增欄位：' + name);
    }

    function removeCustomField(name) {
      if (sortState.key === 'cf:' + name) sortState = { key: 'date', dir: 'desc' };
      runServer('saveCustomFields', [STATE.customFields.filter(f => f !== name)], '🏷️ 更新欄位中...', '已移除欄位：' + name);
    }

    function submitTransaction() {
      const assetType = currentAssetType;
      const symbol = document.getElementById('fSymbol').value.trim().toUpperCase();
      const customName = document.getElementById('fCustomName').value.trim();
      const date = document.getElementById('fDate').value;
      const currency = document.getElementById('fCurrency').value;
      const amount = Number(document.getElementById('fAmount').value) || 0;
      const buyPrice = Number(document.getElementById('fPrice').value) || 0;
      const fee = Number(document.getElementById('fFee').value) || 0;
      let units = Number(document.getElementById('fUnits').value) || 0;
      if (assetType === 'TW') units = Math.trunc(units);
      const id = document.getElementById('editId').value;

      if (!symbol || !date) return showToast('請填寫標的代號與投入日期！');
      if (assetType === 'TW' && (!(units > 0) || (!(amount > 0) && !(buyPrice > 0)))) {
        return showToast('台股請填寫整數「單位數(股數)」以及「投入價格」或「投入金額」！');
      }
      if (assetType === 'US' && (!(units > 0) || (!(amount > 0) && !(buyPrice > 0)))) {
        return showToast('美股請填寫「單位數(股數)」以及「投入金額 (USD)」或「投入價格」！');
      }
      if (assetType === 'FUND' && (!(amount > 0) || !(buyPrice > 0))) {
        return showToast('基金請填寫「投入金額」與「買進淨值」，以自動換算單位數！');
      }

      const custom = {};
      STATE.customFields.forEach(f => {
        const el = document.getElementById('cf_' + encodeURIComponent(f));
        if (el && el.value.trim()) custom[f] = el.value.trim();
      });

      runServer(
        'saveTransaction',
        [{ id, assetType, symbol, customName, date, currency, amount, buyPrice, fee, units, custom }],
        id ? '💾 更新紀錄中...' : '🌱 儲存紀錄並查詢名稱與報價中...',
        id ? '紀錄已更新！' : '已新增紀錄並自動寫入試算表！',
        resetForm
      );
    }

    function editTransaction(id) {
      const tx = STATE.transactions.find(t => t.id === id);
      if (!tx) return;
      document.getElementById('editId').value = tx.id;
      setAssetType(tx.assetType || 'TW', true);
      document.getElementById('fSymbol').value = tx.symbol;
      document.getElementById('fCustomName').value = (STATE.quotes[tx.symbol] && STATE.quotes[tx.symbol].name) || (STATE.nameMap && STATE.nameMap[tx.symbol]) || '';
      document.getElementById('fDate').value = tx.date;
      document.getElementById('fCurrency').value = tx.currency;
      document.getElementById('fAmount').value = tx.amount || '';
      document.getElementById('fPrice').value = tx.buyPrice || '';
      document.getElementById('fFee').value = tx.fee || 0;
      document.getElementById('fUnits').value = tx.units ? (tx.assetType === 'TW' ? Math.trunc(tx.units) : tx.units) : '';
      STATE.customFields.forEach(f => {
        const el = document.getElementById('cf_' + encodeURIComponent(f));
        if (el) el.value = (tx.custom && tx.custom[f]) ? tx.custom[f] : '';
      });
      document.getElementById('formTitle').textContent = '✏️ 編輯投入紀錄';
      document.getElementById('submitBtn').textContent = '💾 儲存修改';
      document.getElementById('cancelEditBtn').classList.remove('hidden');
      updateCalcPreview();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function resetForm() {
      document.getElementById('editId').value = '';
      document.getElementById('fSymbol').value = '';
      document.getElementById('fCustomName').value = '';
      document.getElementById('fDate').value = getTodayTW();
      document.getElementById('fAmount').value = '';
      document.getElementById('fPrice').value = '';
      document.getElementById('fFee').value = '0';
      document.getElementById('fUnits').value = '';
      STATE.customFields.forEach(f => {
        const el = document.getElementById('cf_' + encodeURIComponent(f));
        if (el) el.value = '';
      });
      document.getElementById('formTitle').textContent = '🌱 新增投入紀錄';
      document.getElementById('submitBtn').textContent = '➕ 加入紀錄';
      document.getElementById('cancelEditBtn').classList.add('hidden');
      setAssetType(currentAssetType, true);
    }

    function openDeleteModal(id) {
      const tx = STATE.transactions.find(t => t.id === id);
      if (!tx) return;
      pendingDeleteId = id;
      document.getElementById('deleteModalDesc').innerHTML =
        `類別：<strong>${TYPE_LABELS[tx.assetType] || tx.assetType}</strong> ｜ 標的：<strong>${escapeHtml(tx.displayName || getSymbolDisplay(tx.symbol))}</strong><br>日期：${escapeHtml(tx.date)} ｜ 含費成本：NT$ ${Math.round(getTxCostTwd(tx)).toLocaleString()}`;
      document.getElementById('deleteModal').classList.add('show');
    }

    function closeDeleteModal() {
      pendingDeleteId = null;
      document.getElementById('deleteModal').classList.remove('show');
    }

    function confirmDelete() {
      if (!pendingDeleteId) return;
      const targetId = pendingDeleteId;
      closeDeleteModal();
      runServer('deleteTransaction', [targetId], '🗑️ 刪除紀錄中...', '已刪除該筆紀錄');
    }

    function renderFilterOptions() {
      const sel = document.getElementById('filterSymbol');
      const prev = sel.value;
      const symbols = [...new Set(STATE.transactions.map(t => t.symbol))]
        .sort((a, b) => compareLabelZhNumEn(getSymbolDisplay(a), getSymbolDisplay(b)));
      sel.innerHTML = '<option value="ALL">全部標的</option>' +
        symbols.map(s => `<option value="${escapeAttr(s)}">${escapeHtml(getSymbolDisplay(s))}</option>`).join('');
      if (symbols.includes(prev)) sel.value = prev;
    }

    function toggleSort(key) {
      if (sortState.key === key) {
        sortState.dir = sortState.dir === 'asc' ? 'desc' : 'asc';
      } else {
        sortState = { key, dir: (TEXT_SORT_KEYS.includes(key) || key.startsWith('cf:')) ? 'asc' : 'desc' };
      }
      renderTable();
    }

    function sortTh(key, label) {
      const active = sortState.key === key;
      const icon = active ? (sortState.dir === 'asc' ? '▲' : '▼') : '⇅';
      return `<th class="sortable ${active ? 'sort-active' : ''}" onclick="toggleSort('${escapeAttr(key)}')">${escapeHtml(label)}<span class="sort-icon">${icon}</span></th>`;
    }

    function compareRows(a, b) {
      const k = sortState.key;
      const mul = sortState.dir === 'asc' ? 1 : -1;
      if (k.startsWith('cf:')) {
        const f = k.slice(3);
        return ((a.tx.custom && a.tx.custom[f]) || '').localeCompare((b.tx.custom && b.tx.custom[f]) || '', 'zh-Hant', { numeric: true }) * mul;
      }
      if (k === 'date') return a.tx.date.localeCompare(b.tx.date) * mul;
      if (k === 'assetType') return (TYPE_LABELS[a.tx.assetType] || a.tx.assetType).localeCompare(TYPE_LABELS[b.tx.assetType] || b.tx.assetType, 'zh-Hant') * mul;
      if (k === 'displayName') return compareLabelZhNumEn(a.label, b.label) * mul;
      if (k === 'curPrice') {
        if (a.curPrice === null && b.curPrice === null) return 0;
        if (a.curPrice === null) return 1;
        if (b.curPrice === null) return -1;
        return (a.curPrice - b.curPrice) * mul;
      }
      if (['buyPrice', 'units', 'amount', 'fee'].includes(k)) return (a.tx[k] - b.tx[k]) * mul;
      return (a[k] - b[k]) * mul;
    }

    function renderTable() {
      const container = document.getElementById('tableContainer');
      const countHint = document.getElementById('tableCountHint');
      const fType = document.getElementById('filterType').value;
      const fSym = document.getElementById('filterSymbol').value;

      const items = STATE.transactions
        .filter(t => (fType === 'ALL' || t.assetType === fType) && (fSym === 'ALL' || t.symbol === fSym))
        .map(tx => {
          const q = STATE.quotes[tx.symbol];
          const curPrice = (q && q.price !== null) ? q.price : null;
          const costTwd = getTxCostTwd(tx);
          const valTwd = getTxMarketTwd(tx);
          const pnlTwd = valTwd - costTwd;
          const roi = costTwd > 0 ? (pnlTwd / costTwd) * 100 : 0;
          return { tx, label: tx.displayName || getSymbolDisplay(tx.symbol), curPrice, costTwd, valTwd, pnlTwd, roi };
        })
        .sort(compareRows);

      countHint.textContent = items.length > 10
        ? `（共 ${items.length} 筆，畫面顯示 10 列，右側可上下捲動）`
        : (items.length ? `（共 ${items.length} 筆，點表頭可排序）` : '');

      if (items.length === 0) {
        container.innerHTML = '<div class="empty-state">🐾 目前還沒有任何投入紀錄，請先選擇類別（台股／美股／基金）並新增第一筆投資！</div>';
        return;
      }

      let sumCostTwd = 0, sumValTwd = 0;
      const rowsHtml = items.map(item => {
        const { tx, label, curPrice, costTwd, valTwd, pnlTwd, roi } = item;
        sumCostTwd += costTwd;
        sumValTwd += valTwd;

        const typeTagClass = tx.assetType === 'US' ? 'tag-us' : (tx.assetType === 'FUND' ? 'tag-fund' : 'tag-tw');
        const usdCostNote = tx.currency === 'USD'
          ? ` <small style="color:var(--text-sub);">(USD ${getTxOrigCost(tx).toLocaleString(undefined, { maximumFractionDigits: 2 })})</small>`
          : '';
        const customCells = STATE.customFields.map(f =>
          `<td>${escapeHtml((tx.custom && tx.custom[f]) ? tx.custom[f] : '-')}</td>`).join('');

        return `
          <tr>
            <td>${escapeHtml(tx.date)}</td>
            <td><span class="${typeTagClass}">${TYPE_LABELS[tx.assetType] || tx.assetType}</span></td>
            <td><strong>${escapeHtml(label)}</strong> <small style="color:var(--text-sub);">${tx.currency}</small></td>
            <td>${tx.buyPrice > 0 ? tx.buyPrice.toLocaleString(undefined, { maximumFractionDigits: 4 }) : '-'}</td>
            <td><strong>${fmtUnits(tx.units, tx.assetType)}</strong></td>
            <td>${tx.amount > 0 ? tx.amount.toLocaleString(undefined, { maximumFractionDigits: 2 }) : '-'}</td>
            <td>${tx.fee > 0 ? tx.fee.toLocaleString(undefined, { maximumFractionDigits: 2 }) : '0'}</td>
            <td>
              <div class="price-cell">
                <input class="price-input" type="number" step="any" value="${curPrice !== null ? curPrice : ''}"
                  placeholder="手填現價" onchange="handleManualPrice('${escapeAttr(tx.symbol)}', this.value)">
                <button class="icon-btn" title="重新查詢最新價格與名稱" onclick="handleSingleRefresh('${escapeAttr(tx.symbol)}')">🔄</button>
              </div>
            </td>
            <td>NT$ ${Math.round(costTwd).toLocaleString()}${usdCostNote}</td>
            <td>NT$ ${Math.round(valTwd).toLocaleString()}</td>
            <td class="${pnlTwd >= 0 ? 'pos' : 'neg'}">${pnlTwd >= 0 ? '+' : ''}${Math.round(pnlTwd).toLocaleString()}</td>
            <td class="${roi >= 0 ? 'pos' : 'neg'}">${roi >= 0 ? '+' : ''}${roi.toFixed(2)}%</td>
            ${customCells}
            <td>
              <div style="display:flex; gap:6px;">
                <button class="btn btn-edit" onclick="editTransaction('${escapeAttr(tx.id)}')">✏️ 編輯</button>
                <button class="btn btn-danger" onclick="openDeleteModal('${escapeAttr(tx.id)}')">🗑️ 刪除</button>
              </div>
            </td>
          </tr>`;
      }).join('');

      const sumPnl = sumValTwd - sumCostTwd;
      const sumRoi = sumCostTwd > 0 ? (sumPnl / sumCostTwd) * 100 : 0;
      const customHeaders = STATE.customFields.map(f => sortTh('cf:' + f, f)).join('');

      container.innerHTML = `
        <table>
          <thead>
            <tr>
              ${sortTh('date', '日期')}
              ${sortTh('assetType', '類別')}
              ${sortTh('displayName', '標的名稱')}
              ${sortTh('buyPrice', '投入價格')}
              ${sortTh('units', '單位數')}
              ${sortTh('amount', '投入金額')}
              ${sortTh('fee', '手續費')}
              ${sortTh('curPrice', '目前價格')}
              ${sortTh('costTwd', '含費成本(NT$)')}
              ${sortTh('valTwd', '目前市值(NT$)')}
              ${sortTh('pnlTwd', '未實現損益')}
              ${sortTh('roi', '報酬率')}
              ${customHeaders}
              <th>操作</th>
            </tr>
          </thead>
          <tbody>${rowsHtml}</tbody>
          <tfoot>
            <tr>
              <td colspan="8">合計（${items.length} 筆）</td>
              <td>NT$ ${Math.round(sumCostTwd).toLocaleString()}</td>
              <td>NT$ ${Math.round(sumValTwd).toLocaleString()}</td>
              <td class="${sumPnl >= 0 ? 'pos' : 'neg'}">${sumPnl >= 0 ? '+' : ''}${Math.round(sumPnl).toLocaleString()}</td>
              <td class="${sumRoi >= 0 ? 'pos' : 'neg'}">${sumRoi >= 0 ? '+' : ''}${sumRoi.toFixed(2)}%</td>
              <td colspan="${STATE.customFields.length + 1}"></td>
            </tr>
          </tfoot>
        </table>`;
    }

    function handleManualPrice(symbol, val) {
      const num = Number(val);
      if (!(num > 0)) return;
      const name = getSymbolDisplay(symbol);
      runServer('updateManualPrice', [symbol, num], `✏️ 更新 ${name} 現價中...`, `已更新 ${name} 現價為 ${num}`);
    }

    function handleSingleRefresh(symbol) {
      const name = getSymbolDisplay(symbol);
      runServer('refreshSingleQuote', [symbol], `🔍 查詢 ${name} 最新報價中...`, `已重新查詢 ${name} 報價`);
    }

    function handleRefreshAll() {
      runServer('refreshAllPrices', [], '✨ 更新全部最新報價中...', '已完成報價更新！');
    }

    function handleRebuildSnapshots() {
      runServer('rebuildPeriodicSnapshots', [], '📅 正在抓取歷史股價與淨值並統計 2026/01 起（每月 1、15 日）快照...', '已完成 1、15 日趨勢與報酬率統計！');
    }

    function openFxModal() {
      document.getElementById('fxInput').value = Number(STATE.exchangeRate).toFixed(2);
      document.getElementById('fxModal').classList.add('show');
    }
    function closeFxModal() { document.getElementById('fxModal').classList.remove('show'); }
    function saveFx(resetAuto) {
      const val = resetAuto ? null : Number(document.getElementById('fxInput').value);
      closeFxModal();
      runServer('updateExchangeRate', [val], '💱 更新匯率中...', resetAuto ? '已恢復自動抓匯率' : '已更新匯率');
    }

    /* ==================== 分頁二：KPI、圖表與各標的現況表 ==================== */

    function renderCharts() {
      const grouped = {};
      let totalCost = 0, totalVal = 0;

      STATE.transactions.forEach(tx => {
        const costTwd = getTxCostTwd(tx);
        const valTwd = getTxMarketTwd(tx);
        totalCost += costTwd;
        totalVal += valTwd;
        if (!grouped[tx.symbol]) grouped[tx.symbol] = { label: tx.displayName || getSymbolDisplay(tx.symbol), cost: 0, val: 0 };
        grouped[tx.symbol].cost += costTwd;
        grouped[tx.symbol].val += valTwd;
      });

      const totalPnl = totalVal - totalCost;
      const totalRoi = totalCost > 0 ? (totalPnl / totalCost) * 100 : 0;
      const symbols = Object.keys(grouped);

      document.getElementById('kpiCost').textContent = fmtTwd(totalCost);
      document.getElementById('kpiValue').textContent = fmtTwd(totalVal);
      document.getElementById('kpiCountSub').textContent = `共 ${symbols.length} 檔標的`;

      const pnlEl = document.getElementById('kpiPnl');
      pnlEl.textContent = fmtTwd(totalPnl, true);
      pnlEl.className = 'kpi-val ' + (totalPnl >= 0 ? 'pos' : 'neg');

      const roiEl = document.getElementById('kpiRoi');
      roiEl.textContent = `${totalRoi >= 0 ? '+' : ''}${totalRoi.toFixed(2)}%`;
      roiEl.className = 'kpi-val ' + (totalRoi >= 0 ? 'pos' : 'neg');

      const isMobile = window.innerWidth <= 768;

      // 1. 已投入比例圓餅圖
      const allocStats = symbols
        .map(s => ({ label: grouped[s].label, cost: grouped[s].cost }))
        .sort((a, b) => (b.cost - a.cost) || compareLabelZhNumEn(a.label, b.label));

      if (charts.alloc) charts.alloc.destroy();
      charts.alloc = new Chart(document.getElementById('allocChart'), {
        type: 'doughnut',
        data: {
          labels: allocStats.length ? allocStats.map(x => x.label) : ['尚無資料'],
          datasets: [{
            data: allocStats.length ? allocStats.map(x => Math.round(x.cost)) : [1],
            backgroundColor: allocStats.length ? allocStats.map((_, i) => MACARON[i % MACARON.length]) : ['#F2DFCE'],
            borderWidth: 2, borderColor: '#FFFDFB'
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          cutout: '56%',
          plugins: {
            legend: {
              position: isMobile ? 'bottom' : 'right',
              labels: { font: { size: 11 }, sort: (a, b) => compareLabelZhNumEn(a.text, b.text) }
            },
            tooltip: {
              callbacks: {
                label: ctx => allocStats.length
                  ? ` ${ctx.label}：${fmtTwd(ctx.raw)} (${totalCost > 0 ? ((ctx.raw / totalCost) * 100).toFixed(1) : 0}%)`
                  : '尚無資料'
              }
            }
          }
        }
      });

      // 2. 報酬率圓餅圖與明細
      const roiStats = symbols.map(s => {
        const g = grouped[s];
        const pnl = g.val - g.cost;
        return { label: g.label, pnl, roi: g.cost > 0 ? (pnl / g.cost) * 100 : 0 };
      }).sort((a, b) => (b.roi - a.roi) || compareLabelZhNumEn(a.label, b.label));

      const posItems = roiStats.filter(x => x.roi > 0);
      const negItems = roiStats.filter(x => x.roi < 0);
      const maxPos = posItems.length ? Math.max(...posItems.map(x => x.roi)) : 0;
      const maxNeg = negItems.length ? Math.max(...negItems.map(x => Math.abs(x.roi))) : 0;
      roiStats.forEach(x => {
        x.color = getRoiSliceColor(x.roi, maxPos, maxNeg, posItems.length, negItems.length);
      });

      if (charts.roi) charts.roi.destroy();
      charts.roi = new Chart(document.getElementById('roiChart'), {
        type: 'pie',
        data: {
          labels: roiStats.length ? roiStats.map(x => `${x.label} (${fmtRoiPct(x.roi)})`) : ['尚無資料'],
          datasets: [{
            data: roiStats.length ? roiStats.map(() => 1) : [1],
            backgroundColor: roiStats.length ? roiStats.map(x => x.color) : ['#F2DFCE'],
            borderWidth: 2, borderColor: '#FFFDFB'
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: isMobile ? 'bottom' : 'right',
              labels: { font: { size: 11 } }
            },
            tooltip: {
              callbacks: {
                label: ctx => {
                  if (!roiStats.length) return '尚無資料';
                  const x = roiStats[ctx.dataIndex];
                  return ` ${x.label}：${fmtRoiPct(x.roi)} (損益 ${fmtTwd(x.pnl, true)})`;
                }
              }
            }
          }
        }
      });

      document.getElementById('roiDetailList').innerHTML = roiStats.length
        ? roiStats.map(x => `
            <div class="roi-item">
              <span class="roi-item-name">
                <span class="roi-dot" style="background:${x.color};"></span>
                <strong>${escapeHtml(x.label)}</strong>
              </span>
              <span class="${x.pnl >= 0 ? 'pos' : 'neg'}">
                ${fmtRoiPct(x.roi)} （${fmtTwd(x.pnl, true)}）
              </span>
            </div>`).join('')
        : '<div style="text-align:center; font-size:12px; color:var(--text-sub); padding:8px;">新增紀錄後即顯示各標的報酬率</div>';

      renderTrendChart();
      renderRoiTrendChart();
      renderHoldingsSummaryTable();
    }

    function getYearSubHint(yearVal, count) {
      if (yearVal === 'ALL') return `（全部年份每月 1、15 日｜共 ${count} 筆統計點）`;
      return count > 0 ? `（${yearVal} 年每月 1、15 日｜已統計 ${count} / 24 點）` : `（${yearVal} 年尚無統計紀錄）`;
    }

    function getPeriodicSeriesByYear(yearVal) {
      const snaps = STATE.snapshots || [];
      if (yearVal === 'ALL') {
        return {
          labels: snaps.length ? snaps.map(s => s.date) : ['2026-01-01'],
          fullDates: snaps.length ? snaps.map(s => s.date) : ['2026-01-01'],
          invested: snaps.length ? snaps.map(s => s.invested) : [null],
          marketValue: snaps.length ? snaps.map(s => s.marketValue) : [null],
          roi: snaps.length ? snaps.map(s => s.roi) : [null],
          count: snaps.length
        };
      }

      const snapMap = {};
      snaps.forEach(s => { snapMap[s.date] = s; });

      const labels = [], fullDates = [], invested = [], marketValue = [], roi = [];
      let count = 0;
      for (let m = 1; m <= 12; m++) {
        const mm = String(m).padStart(2, '0');
        [1, 15].forEach(d => {
          const dd = String(d).padStart(2, '0');
          const full = `${yearVal}-${mm}-${dd}`;
          const s = snapMap[full];
          labels.push(`${mm}/${dd}`);
          fullDates.push(full);
          if (s) {
            count++;
            invested.push(s.invested);
            marketValue.push(s.marketValue);
            roi.push(s.roi);
          } else {
            invested.push(null);
            marketValue.push(null);
            roi.push(null);
          }
        });
      }
      return { labels, fullDates, invested, marketValue, roi, count };
    }

    function renderTrendChart() {
      const yearVal = document.getElementById('trendYearSelect').value;
      const series = getPeriodicSeriesByYear(yearVal);
      document.getElementById('trendSubHint').textContent = getYearSubHint(yearVal, series.count);

      if (charts.trend) charts.trend.destroy();
      charts.trend = new Chart(document.getElementById('trendChart'), {
        type: 'line',
        data: {
          labels: series.labels,
          datasets: [
            {
              label: '目前投入資金 (NT$)',
              data: series.invested,
              borderColor: '#F5B841',
              backgroundColor: 'rgba(245, 184, 65, 0.12)',
              pointBackgroundColor: '#F5B841',
              pointBorderColor: '#FFFDFB',
              pointBorderWidth: 2,
              pointRadius: 5,
              pointHoverRadius: 7,
              borderWidth: 2.5,
              tension: 0.2
            },
            {
              label: '目前實際金額 (NT$)',
              data: series.marketValue,
              borderColor: '#5BB995',
              backgroundColor: 'rgba(91, 185, 149, 0.15)',
              pointBackgroundColor: '#5BB995',
              pointBorderColor: '#FFFDFB',
              pointBorderWidth: 2,
              pointRadius: 5,
              pointHoverRadius: 7,
              borderWidth: 3,
              fill: true,
              tension: 0.2
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: 'index', intersect: false },
          plugins: {
            tooltip: {
              callbacks: {
                title: items => items.length ? series.fullDates[items[0].dataIndex] : '',
                label: ctx => ` ${ctx.dataset.label}：${fmtTwd(ctx.raw)}`,
                afterBody: items => {
                  if (items.length < 2 || items[0].raw === null || items[1].raw === null) return '';
                  return `\n 當期損益差額：${fmtTwd(Number(items[1].raw) - Number(items[0].raw), true)}`;
                }
              }
            }
          },
          scales: {
            x: {
              title: { display: true, text: yearVal === 'ALL' ? '日期（每月 1 日、15 日）' : `${yearVal} 年（每月 1 日、15 日）` },
              ticks: { maxRotation: 45, autoSkip: yearVal === 'ALL', maxTicksLimit: 24 }
            },
            y: {
              title: { display: true, text: '金額 (NT$)' },
              ticks: { callback: v => hideAmounts ? 'NT$ ••••' : 'NT$ ' + Number(v).toLocaleString() }
            }
          }
        }
      });
    }

    function renderRoiTrendChart() {
      const yearVal = document.getElementById('roiTrendYearSelect').value;
      const series = getPeriodicSeriesByYear(yearVal);
      document.getElementById('roiTrendSubHint').textContent = getYearSubHint(yearVal, series.count);

      if (charts.roiTrend) charts.roiTrend.destroy();
      charts.roiTrend = new Chart(document.getElementById('roiTrendChart'), {
        type: 'line',
        data: {
          labels: series.labels,
          datasets: [{
            label: '累積報酬率 (%)',
            data: series.roi,
            borderColor: '#FF705B',
            backgroundColor: 'rgba(255, 112, 91, 0.12)',
            pointBackgroundColor: series.roi.map(v => v === null ? 'transparent' : (v >= 0 ? '#2E9A70' : '#E05252')),
            pointBorderColor: '#FFFDFB',
            pointBorderWidth: 2,
            pointRadius: 5,
            pointHoverRadius: 7,
            borderWidth: 2.5,
            fill: true,
            tension: 0.2
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: 'index', intersect: false },
          plugins: {
            tooltip: {
              callbacks: {
                title: items => items.length ? series.fullDates[items[0].dataIndex] : '',
                label: ctx => {
                  const v = Number(ctx.raw);
                  return ` 報酬率：${v >= 0 ? '+' : ''}${v.toFixed(2)}%`;
                }
              }
            }
          },
          scales: {
            x: {
              title: { display: true, text: yearVal === 'ALL' ? '日期（每月 1 日、15 日）' : `${yearVal} 年（每月 1 日、15 日）` },
              ticks: { maxRotation: 45, autoSkip: yearVal === 'ALL', maxTicksLimit: 24 }
            },
            y: {
              title: { display: true, text: '報酬率 (%)' },
              ticks: { callback: v => `${v > 0 ? '+' : ''}${v}%` },
              grid: {
                color: ctx => (ctx.tick && ctx.tick.value === 0) ? 'rgba(74, 59, 50, 0.45)' : 'rgba(74, 59, 50, 0.08)',
                lineWidth: ctx => (ctx.tick && ctx.tick.value === 0) ? 1.8 : 1
              }
            }
          }
        }
      });
    }

    function toggleHoldingsSort(key) {
      if (holdingsSortState.key === key) {
        holdingsSortState.dir = holdingsSortState.dir === 'asc' ? 'desc' : 'asc';
      } else {
        holdingsSortState = { key, dir: TEXT_SORT_KEYS.includes(key) ? 'asc' : 'desc' };
      }
      renderHoldingsSummaryTable();
    }

    function holdingsSortTh(key, label) {
      const active = holdingsSortState.key === key;
      const icon = active ? (holdingsSortState.dir === 'asc' ? '▲' : '▼') : '⇅';
      return `<th class="sortable ${active ? 'sort-active' : ''}" onclick="toggleHoldingsSort('${escapeAttr(key)}')">${escapeHtml(label)}<span class="sort-icon">${icon}</span></th>`;
    }

    function renderHoldingsSummaryTable() {
      const container = document.getElementById('holdingsSummaryContainer');
      const fx = Number(STATE.exchangeRate) || 32.5;
      document.getElementById('holdingsFxHint').textContent = `（平均成本 = Σ(投入金額+手續費) ÷ Σ單位數｜美股依匯率 ${fx.toFixed(2)} 換算）`;

      const map = {};
      STATE.transactions.forEach(tx => {
        if (!map[tx.symbol]) {
          const q = STATE.quotes[tx.symbol];
          map[tx.symbol] = {
            displayName: tx.displayName || getSymbolDisplay(tx.symbol),
            assetType: tx.assetType || 'TW',
            currency: tx.currency || 'TWD',
            units: 0,
            totalOrigCost: 0,
            curPrice: (q && q.price > 0) ? q.price : null,
            valTwd: 0
          };
        }
        map[tx.symbol].units += Number(tx.units) || 0;
        map[tx.symbol].totalOrigCost += getTxOrigCost(tx);
        map[tx.symbol].valTwd += getTxMarketTwd(tx);
      });

      const list = Object.values(map);
      if (list.length === 0) {
        container.innerHTML = '<div class="empty-state">🐾 尚無持股資料，新增投入紀錄後將自動彙總各標的單位數、平均成本與目前實際價值。</div>';
        return;
      }

      const grandTotalTwd = list.reduce((sum, item) => sum + item.valTwd, 0);
      list.forEach(item => {
        item.avgCost = item.units > 0 ? (item.totalOrigCost / item.units) : 0;
        item.sharePct = grandTotalTwd > 0 ? (item.valTwd / grandTotalTwd) * 100 : 0;
        item.origVal = item.currency === 'USD' ? (item.valTwd / fx) : item.valTwd;
      });

      const { key, dir } = holdingsSortState;
      const mul = dir === 'asc' ? 1 : -1;
      list.sort((a, b) => {
        if (key === 'assetType') return (TYPE_LABELS[a.assetType] || a.assetType).localeCompare(TYPE_LABELS[b.assetType] || b.assetType, 'zh-Hant') * mul;
        if (key === 'displayName') return compareLabelZhNumEn(a.displayName, b.displayName) * mul;
        if (key === 'currency') return a.currency.localeCompare(b.currency) * mul;
        if (key === 'curPrice') {
          if (a.curPrice === null && b.curPrice === null) return 0;
          if (a.curPrice === null) return 1;
          if (b.curPrice === null) return -1;
          return (a.curPrice - b.curPrice) * mul;
        }
        return (a[key] - b[key]) * mul;
      });

      const rowsHtml = list.map(item => {
        const typeTagClass = item.assetType === 'US' ? 'tag-us' : (item.assetType === 'FUND' ? 'tag-fund' : 'tag-tw');
        const avgCostDisplay = item.avgCost > 0
          ? `${item.currency} ${item.avgCost.toLocaleString(undefined, { maximumFractionDigits: 4 })}`
          : '-';
        const priceDisplay = item.curPrice !== null
          ? `${item.currency} ${item.curPrice.toLocaleString(undefined, { maximumFractionDigits: 4 })}`
          : `<span style="color:var(--text-sub);">尚未查價（暫以成本估）</span>`;
        const usdNote = item.currency === 'USD'
          ? ` <small style="color:var(--text-sub);">(${fmtUsd(item.origVal)})</small>`
          : '';

        return `
          <tr>
            <td><span class="${typeTagClass}">${TYPE_LABELS[item.assetType] || item.assetType}</span></td>
            <td><strong>${escapeHtml(item.displayName)}</strong></td>
            <td>${escapeHtml(item.currency)}</td>
            <td><strong>${fmtUnits(item.units, item.assetType, true)}</strong></td>
            <td>${avgCostDisplay}</td>
            <td>${priceDisplay}</td>
            <td><strong>${fmtTwd(item.valTwd)}</strong>${usdNote}</td>
            <td>${item.sharePct.toFixed(1)}%</td>
          </tr>`;
      }).join('');

      container.innerHTML = `
        <table class="summary-table">
          <thead>
            <tr>
              ${holdingsSortTh('assetType', '類別')}
              ${holdingsSortTh('displayName', '標的名稱')}
              ${holdingsSortTh('currency', '幣別')}
              ${holdingsSortTh('units', '目前單位數')}
              ${holdingsSortTh('avgCost', '平均成本(原幣)')}
              ${holdingsSortTh('curPrice', '目前價格(原幣)')}
              ${holdingsSortTh('valTwd', '目前實際價值(NT$)')}
              ${holdingsSortTh('sharePct', '市值佔比')}
            </tr>
          </thead>
          <tbody>${rowsHtml}</tbody>
          <tfoot>
            <tr>
              <td colspan="6">合計（共 ${list.length} 檔標的）</td>
              <td>${fmtTwd(grandTotalTwd)}</td>
              <td>100.0%</td>
            </tr>
          </tfoot>
        </table>`;
    }

    function escapeHtml(s) {
      return String(s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
    }
    function escapeAttr(s) {
      return String(s).replace(/'/g, "\\'").replace(/"/g, '&quot;');
    }
  </script>
</body>
</html>
