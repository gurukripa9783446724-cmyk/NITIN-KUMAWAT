[<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nasha Stop CRM</title>
<style>
  :root {
    --purple: #7F77DD;
    --purple-dark: #534AB7;
    --purple-light: #EEEDFE;
    --teal: #1D9E75;
    --teal-light: #E1F5EE;
    --amber: #BA7517;
    --amber-light: #FAEEDA;
    --red: #A32D2D;
    --red-light: #FCEBEB;
    --green: #3B6D11;
    --green-light: #EAF3DE;
    --blue: #185FA5;
    --blue-light: #E6F1FB;
    --wa: #25D366;
    --wa-dark: #128C7E;
    --wa-light: #e9fbe9;
    --bg: #F7F6FF;
    --surface: #ffffff;
    --surface2: #F3F2FA;
    --border: rgba(127,119,221,0.15);
    --border2: rgba(127,119,221,0.3);
    --text: #1a1929;
    --text2: #5a5878;
    --text3: #9896b0;
    --radius: 10px;
    --radius-lg: 14px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); font-size: 14px; }

  .app { display: flex; min-height: 100vh; }
  .sidebar { width: 220px; background: var(--surface); border-right: 1px solid var(--border); display: flex; flex-direction: column; position: fixed; top: 0; left: 0; height: 100vh; z-index: 50; overflow-y: auto; }
  .main { margin-left: 220px; flex: 1; padding: 2rem; }

  .sidebar-logo { padding: 1.25rem 1.25rem 1rem; border-bottom: 1px solid var(--border); }
  .logo-mark { display: flex; align-items: center; gap: 10px; }
  .logo-icon { width: 36px; height: 36px; background: var(--purple); border-radius: 10px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
  .logo-name { font-size: 15px; font-weight: 700; color: var(--text); letter-spacing: -0.3px; }
  .logo-tagline { font-size: 11px; color: var(--text3); margin-top: 1px; }
  .nav { padding: 0.75rem; flex: 1; display: flex; flex-direction: column; gap: 2px; }
  .nav-section { font-size: 10px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--text3); font-weight: 600; padding: 8px 12px 4px; margin-top: 4px; }
  .nav-item { display: flex; align-items: center; gap: 10px; padding: 9px 12px; border-radius: var(--radius); font-size: 13px; color: var(--text2); cursor: pointer; transition: all 0.15s; font-weight: 500; }
  .nav-item:hover { background: var(--surface2); color: var(--text); }
  .nav-item.active { background: var(--purple-light); color: var(--purple-dark); }
  .nav-item svg { width: 17px; height: 17px; flex-shrink: 0; }
  .nav-badge { margin-left: auto; background: var(--purple); color: white; font-size: 10px; font-weight: 700; padding: 1px 7px; border-radius: 100px; }
  .nav-badge-amber { background: var(--amber); }
  .sidebar-footer { padding: 1rem; border-top: 1px solid var(--border); font-size: 11px; color: var(--text3); }

  /* WhatsApp number config in sidebar */
  .wa-config { margin: 0.75rem; background: var(--wa-light); border: 1px solid #b2f0b2; border-radius: var(--radius); padding: 10px 12px; }
  .wa-config-label { font-size: 11px; font-weight: 600; color: var(--wa-dark); margin-bottom: 6px; display: flex; align-items: center; gap: 5px; }
  .wa-config input { border: 1px solid #b2f0b2; border-radius: 7px; padding: 6px 9px; font-size: 12px; color: var(--text); background: white; width: 100%; outline: none; }
  .wa-config input:focus { border-color: var(--wa); }
  .wa-config-hint { font-size: 10px; color: var(--wa-dark); margin-top: 5px; opacity: 0.8; }

  .page { display: none; }
  .page.active { display: block; }
  .page-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1.5rem; flex-wrap: wrap; gap: 12px; }
  .page-title { font-size: 20px; font-weight: 700; color: var(--text); letter-spacing: -0.4px; }
  .page-sub { font-size: 13px; color: var(--text3); margin-top: 2px; }

  .btn { display: inline-flex; align-items: center; gap: 6px; padding: 8px 16px; border-radius: var(--radius); font-size: 13px; font-weight: 500; cursor: pointer; transition: all 0.15s; border: 1px solid var(--border2); background: var(--surface); color: var(--text); }
  .btn:hover { background: var(--surface2); }
  .btn:active { transform: scale(0.98); }
  .btn-primary { background: var(--purple); color: white; border-color: var(--purple); }
  .btn-primary:hover { background: var(--purple-dark); }
  .btn-wa { background: var(--wa); color: white; border-color: var(--wa); font-weight: 600; }
  .btn-wa:hover { background: var(--wa-dark); border-color: var(--wa-dark); color: white; }
  .btn-sm { padding: 5px 10px; font-size: 12px; }
  .btn-icon { padding: 7px; }
  .btn-danger { background: var(--red-light); color: var(--red); border-color: transparent; }

  .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 14px; margin-bottom: 1.5rem; }
  .stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 1.25rem; }
  .stat-label { font-size: 11px; color: var(--text3); font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 8px; }
  .stat-value { font-size: 28px; font-weight: 700; color: var(--text); letter-spacing: -0.5px; }
  .stat-sub { font-size: 11px; color: var(--text3); margin-top: 4px; }
  .stat-accent { border-top: 3px solid var(--purple); }
  .stat-wa { border-top: 3px solid var(--wa); }

  .card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 1.25rem; margin-bottom: 1rem; }
  .card-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1rem; }
  .card-title { font-size: 14px; font-weight: 600; color: var(--text); }

  .table-wrap { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); overflow: hidden; }
  table { width: 100%; border-collapse: collapse; }
  thead th { background: var(--surface2); padding: 10px 14px; text-align: left; font-size: 11px; font-weight: 600; color: var(--text3); text-transform: uppercase; letter-spacing: 0.07em; border-bottom: 1px solid var(--border); white-space: nowrap; }
  tbody td { padding: 11px 14px; border-bottom: 1px solid var(--border); vertical-align: middle; }
  tbody tr:last-child td { border-bottom: none; }
  tbody tr:hover td { background: var(--surface2); }

  .badge { display: inline-block; padding: 3px 9px; border-radius: 100px; font-size: 11px; font-weight: 600; white-space: nowrap; }
  .badge-new { background: var(--blue-light); color: var(--blue); }
  .badge-contacted { background: var(--amber-light); color: var(--amber); }
  .badge-enrolled { background: var(--green-light); color: var(--green); }
  .badge-completed { background: var(--purple-light); color: var(--purple-dark); }
  .badge-dropped { background: var(--red-light); color: var(--red); }
  .badge-hot { background: #FAECE7; color: #993C1D; }
  .badge-warm { background: var(--amber-light); color: var(--amber); }
  .badge-cold { background: var(--blue-light); color: var(--blue); }
  .badge-wa { background: var(--wa-light); color: var(--wa-dark); }

  .toolbar { display: flex; gap: 10px; margin-bottom: 1rem; flex-wrap: wrap; align-items: center; }
  .search-box { display: flex; align-items: center; gap: 8px; background: var(--surface); border: 1px solid var(--border2); border-radius: var(--radius); padding: 7px 12px; flex: 1; min-width: 180px; }
  .search-box input { border: none; outline: none; background: transparent; font-size: 13px; color: var(--text); width: 100%; }
  .search-box input::placeholder { color: var(--text3); }
  .filter-select { border: 1px solid var(--border2); border-radius: var(--radius); padding: 7px 10px; font-size: 13px; color: var(--text); background: var(--surface); cursor: pointer; outline: none; }

  .pipeline { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; overflow-x: auto; padding-bottom: 8px; }
  .pipe-col { background: var(--surface2); border-radius: var(--radius-lg); padding: 12px; min-height: 400px; min-width: 160px; }
  .pipe-col-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
  .pipe-col-name { font-size: 12px; font-weight: 600; color: var(--text2); text-transform: uppercase; letter-spacing: 0.06em; }
  .pipe-count { background: var(--surface); border: 1px solid var(--border); border-radius: 100px; font-size: 11px; color: var(--text3); padding: 1px 8px; font-weight: 600; }
  .pipe-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 10px; margin-bottom: 8px; cursor: pointer; transition: box-shadow 0.15s, transform 0.1s; }
  .pipe-card:hover { box-shadow: 0 2px 12px rgba(127,119,221,0.15); transform: translateY(-1px); }
  .pipe-card-name { font-size: 13px; font-weight: 600; color: var(--text); margin-bottom: 3px; }
  .pipe-card-sub { font-size: 11px; color: var(--text3); margin-bottom: 6px; }

  /* ===== WHATSAPP QUICK-ADD PANEL ===== */
  .wa-panel { background: var(--surface); border: 1.5px solid var(--wa); border-radius: var(--radius-lg); padding: 1.5rem; margin-bottom: 1.5rem; }
  .wa-panel-header { display: flex; align-items: center; gap: 12px; margin-bottom: 1rem; }
  .wa-icon-big { width: 44px; height: 44px; background: var(--wa); border-radius: 12px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
  .wa-panel-title { font-size: 15px; font-weight: 700; color: var(--text); }
  .wa-panel-sub { font-size: 12px; color: var(--text3); margin-top: 2px; }
  .wa-steps { display: flex; gap: 10px; margin-bottom: 1.25rem; flex-wrap: wrap; }
  .wa-step { background: var(--wa-light); border: 1px solid #b2f0b2; border-radius: var(--radius); padding: 10px 14px; flex: 1; min-width: 140px; }
  .wa-step-num { font-size: 10px; font-weight: 700; color: var(--wa-dark); text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 4px; }
  .wa-step-text { font-size: 12px; color: var(--text2); font-weight: 500; }

  /* Magic link box */
  .magic-link-box { background: var(--surface2); border: 1px solid var(--border2); border-radius: var(--radius); padding: 10px 14px; display: flex; align-items: center; gap: 10px; margin-bottom: 1rem; }
  .magic-link-url { font-size: 12px; color: var(--purple-dark); font-family: monospace; flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .copy-btn { padding: 5px 12px; font-size: 12px; flex-shrink: 0; }

  /* Quick-add form inline */
  .quick-form { display: grid; grid-template-columns: 1fr 1fr 1fr auto; gap: 10px; align-items: end; }
  .quick-form .form-group { display: flex; flex-direction: column; gap: 4px; }
  .quick-form label { font-size: 11px; font-weight: 500; color: var(--text3); }
  .quick-form input, .quick-form select { border: 1px solid var(--border2); border-radius: var(--radius); padding: 8px 10px; font-size: 13px; color: var(--text); background: var(--surface); outline: none; }
  .quick-form input:focus, .quick-form select:focus { border-color: var(--wa); box-shadow: 0 0 0 3px rgba(37,211,102,0.1); }

  /* Modal */
  .modal-overlay { display: none; position: fixed; inset: 0; background: rgba(26,25,41,0.45); z-index: 200; align-items: flex-start; justify-content: center; padding: 60px 16px; overflow-y: auto; }
  .modal-overlay.open { display: flex; }
  .modal { background: var(--surface); border-radius: var(--radius-lg); border: 1px solid var(--border); width: 100%; max-width: 560px; padding: 1.5rem; box-shadow: 0 8px 40px rgba(0,0,0,0.12); }
  .modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem; }
  .modal-title { font-size: 16px; font-weight: 700; }
  .close-btn { background: var(--surface2); border: none; border-radius: 8px; padding: 6px; cursor: pointer; color: var(--text2); display: flex; }
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .form-group { display: flex; flex-direction: column; gap: 5px; }
  .form-group.full { grid-column: 1 / -1; }
  .form-group label { font-size: 12px; font-weight: 500; color: var(--text2); }
  .form-group input, .form-group select, .form-group textarea { border: 1px solid var(--border2); border-radius: var(--radius); padding: 8px 10px; font-size: 13px; color: var(--text); background: var(--surface); outline: none; transition: border-color 0.15s; font-family: inherit; }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color: var(--purple); box-shadow: 0 0 0 3px rgba(127,119,221,0.12); }
  .form-group textarea { resize: vertical; min-height: 75px; }
  .modal-footer { display: flex; justify-content: flex-end; gap: 8px; margin-top: 1.5rem; padding-top: 1.25rem; border-top: 1px solid var(--border); }

  .funnel-row { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; font-size: 12px; }
  .funnel-label { width: 80px; color: var(--text2); text-align: right; font-weight: 500; flex-shrink: 0; }
  .funnel-track { flex: 1; background: var(--surface2); border-radius: 5px; height: 24px; overflow: hidden; }
  .funnel-fill { height: 100%; border-radius: 5px; display: flex; align-items: center; padding-left: 8px; font-size: 11px; font-weight: 600; color: white; transition: width 0.5s; min-width: 30px; }

  .activity-item { display: flex; gap: 12px; padding: 10px 0; border-bottom: 1px solid var(--border); align-items: flex-start; }
  .activity-item:last-child { border-bottom: none; }
  .activity-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--purple); margin-top: 5px; flex-shrink: 0; }
  .activity-text { font-size: 13px; color: var(--text); }
  .activity-time { font-size: 11px; color: var(--text3); margin-top: 2px; }

  .bar-row { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; }
  .bar-label { width: 120px; font-size: 12px; color: var(--text2); text-align: right; flex-shrink: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .bar-track { flex: 1; background: var(--surface2); border-radius: 5px; height: 26px; overflow: hidden; }
  .bar-fill { height: 100%; border-radius: 5px; display: flex; align-items: center; padding-left: 8px; font-size: 11px; font-weight: 600; color: white; transition: width 0.5s; }
  .bar-val { font-size: 12px; color: var(--text2); font-weight: 600; min-width: 24px; }

  .toast { position: fixed; bottom: 24px; right: 24px; background: var(--text); color: white; padding: 10px 18px; border-radius: var(--radius); font-size: 13px; font-weight: 500; z-index: 999; opacity: 0; transform: translateY(8px); transition: all 0.25s; pointer-events: none; max-width: 300px; }
  .toast.show { opacity: 1; transform: translateY(0); }
  .toast.success { background: var(--wa-dark); }

  .avatar { width: 32px; height: 32px; border-radius: 50%; background: var(--purple-light); display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; color: var(--purple-dark); flex-shrink: 0; }
  .avatar-wa { background: var(--wa-light); color: var(--wa-dark); }

  .overdue { color: var(--red); font-weight: 600; }
  .today-due { color: var(--teal); font-weight: 600; }

  .empty { text-align: center; padding: 2.5rem 1rem; color: var(--text3); }
  .empty-title { font-size: 14px; font-weight: 600; color: var(--text2); margin-bottom: 5px; }
  .empty-sub { font-size: 13px; }

  /* Source tag */
  .source-wa { display: inline-flex; align-items: center; gap: 4px; font-size: 11px; color: var(--wa-dark); background: var(--wa-light); padding: 2px 7px; border-radius: 100px; font-weight: 600; }

  ::-webkit-scrollbar { width: 5px; height: 5px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 5px; }

  @media (max-width: 900px) {
    .sidebar { width: 100%; height: auto; position: relative; }
    .main { margin-left: 0; padding: 1rem; }
    .quick-form { grid-template-columns: 1fr 1fr; }
    .stats-grid { grid-template-columns: repeat(2,1fr); }
  }
</style>
</head>
<body>

<div class="app">
  <nav class="sidebar">
    <div class="sidebar-logo">
      <div class="logo-mark">
        <div class="logo-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="white"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 14H9V8h2v8zm4 0h-2V8h2v8z"/></svg>
        </div>
        <div>
          <div class="logo-name">Nasha Stop</div>
          <div class="logo-tagline">Recovery CRM</div>
        </div>
      </div>
    </div>

    <!-- WhatsApp number config -->
    <div class="wa-config">
      <div class="wa-config-label">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="var(--wa-dark)"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.123.554 4.117 1.526 5.847L.044 23.25a.75.75 0 0 0 .918.903l5.523-1.635A11.944 11.944 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.907 0-3.695-.51-5.228-1.4l-.374-.222-3.878 1.149 1.099-3.786-.243-.389A9.956 9.956 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
        Aapka WhatsApp number
      </div>
      <input id="wa-number" placeholder="+91 98765 43210" oninput="saveWaNumber()">
      <div class="wa-config-hint">Magic link is mein bhejega</div>
    </div>

    <div class="nav">
      <div class="nav-section">Main</div>
      <div class="nav-item active" onclick="showPage('dashboard',this)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
        Dashboard
      </div>
      <div class="nav-item" onclick="showPage('whatsapp',this)">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zM12 0C5.373 0 0 5.373 0 12c0 2.123.554 4.117 1.526 5.847L.044 23.25a.75.75 0 0 0 .918.903l5.523-1.635A11.944 11.944 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.907 0-3.695-.51-5.228-1.4l-.374-.222-3.878 1.149 1.099-3.786-.243-.389A9.956 9.956 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
        WhatsApp Leads
        <span class="nav-badge" id="nav-wa-badge" style="background:var(--wa);display:none">New</span>
      </div>
      <div class="nav-item" onclick="showPage('leads',this)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
        All Leads
        <span class="nav-badge" id="nav-leads-count">0</span>
      </div>
      <div class="nav-item" onclick="showPage('pipeline',this)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="5" height="18" rx="1"/><rect x="10" y="3" width="5" height="12" rx="1"/><rect x="17" y="3" width="5" height="16" rx="1"/></svg>
        Pipeline
      </div>
      <div class="nav-section">Actions</div>
      <div class="nav-item" onclick="showPage('followups',this)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
        Follow-ups
        <span class="nav-badge nav-badge-amber" id="nav-fu-count" style="display:none">0</span>
      </div>
      <div class="nav-item" onclick="showPage('reports',this)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
        Reports
      </div>
    </div>
    <div class="sidebar-footer">Nasha Stop CRM v2.0</div>
  </nav>

  <main class="main">

    <!-- ===== WHATSAPP LEADS PAGE ===== -->
    <div class="page" id="page-whatsapp">
      <div class="page-header">
        <div>
          <div class="page-title">WhatsApp Lead Magic Link</div>
          <div class="page-sub">Jab koi customer WhatsApp pe aaye — yeh link click karo, 10 second mein CRM mein add ho jayega</div>
        </div>
      </div>

      <!-- How it works -->
      <div class="wa-panel">
        <div class="wa-panel-header">
          <div class="wa-icon-big">
            <svg width="26" height="26" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zM12 0C5.373 0 0 5.373 0 12c0 2.123.554 4.117 1.526 5.847L.044 23.25a.75.75 0 0 0 .918.903l5.523-1.635A11.944 11.944 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.907 0-3.695-.51-5.228-1.4l-.374-.222-3.878 1.149 1.099-3.786-.243-.389A9.956 9.956 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>
          </div>
          <div>
            <div class="wa-panel-title">Kaise kaam karta hai?</div>
            <div class="wa-panel-sub">Customer Facebook ad click kare → WhatsApp pe message kare → aap add karo CRM mein</div>
          </div>
        </div>
        <div class="wa-steps">
          <div class="wa-step"><div class="wa-step-num">Step 1</div><div class="wa-step-text">Customer Facebook ad pe click karta hai</div></div>
          <div class="wa-step"><div class="wa-step-num">Step 2</div><div class="wa-step-text">WhatsApp open hota hai, customer message karta hai</div></div>
          <div class="wa-step"><div class="wa-step-num">Step 3</div><div class="wa-step-text">Aap neeche ka Quick Add form bharo — 10 second mein</div></div>
          <div class="wa-step"><div class="wa-step-num">Step 4</div><div class="wa-step-text">Lead seedha CRM mein save, follow-up reminder set</div></div>
        </div>

        <!-- Quick Add Form -->
        <div style="background:white;border:1px solid #b2f0b2;border-radius:var(--radius);padding:1.25rem;">
          <div style="font-size:13px;font-weight:700;color:var(--text);margin-bottom:12px;display:flex;align-items:center;gap:8px;">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--wa)" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
            Quick Add — WhatsApp Lead
          </div>
          <div class="quick-form">
            <div class="form-group">
              <label>Customer naam *</label>
              <input id="q-name" placeholder="e.g. Ramesh Sharma">
            </div>
            <div class="form-group">
              <label>Phone number *</label>
              <input id="q-phone" placeholder="+91 98765 43210">
            </div>
            <div class="form-group">
              <label>City</label>
              <input id="q-city" placeholder="e.g. Jaipur">
            </div>
            <div class="form-group">
              <label>Substance</label>
              <select id="q-substance">
                <option value="">Select...</option>
                <option>Alcohol</option><option>Tobacco / Gutka</option><option>Cannabis</option>
                <option>Opioids</option><option>Prescription drugs</option><option>Multiple</option><option>Other</option>
              </select>
            </div>
          </div>
          <div style="display:flex;gap:10px;margin-top:12px;align-items:center;flex-wrap:wrap;">
            <div class="form-group" style="flex:1;min-width:160px;">
              <label style="font-size:11px;font-weight:500;color:var(--text3);">Follow-up date</label>
              <input id="q-followup" type="date">
            </div>
            <div class="form-group" style="flex:2;min-width:200px;">
              <label style="font-size:11px;font-weight:500;color:var(--text3);">Notes (optional)</label>
              <input id="q-notes" placeholder="Jo customer ne bataya...">
            </div>
            <button class="btn btn-wa" onclick="quickAddLead()" style="margin-top:18px;white-space:nowrap;">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
              CRM mein Add karo
            </button>
          </div>
        </div>
      </div>

      <!-- Facebook Ad Setup Guide -->
      <div class="card">
        <div class="card-header"><div class="card-title">Facebook Ad setup — WhatsApp se jodne ke liye</div></div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;">
          <div style="background:var(--surface2);border-radius:var(--radius);padding:1rem;">
            <div style="font-size:12px;font-weight:700;color:var(--text);margin-bottom:8px;">Facebook Ad mein yeh WhatsApp link lagao:</div>
            <div class="magic-link-box" style="background:white;">
              <span class="magic-link-url" id="fb-wa-link">https://wa.me/919876543210?text=Nasha+Stop+ke+baare+mein+jaanna+chahta+hoon</span>
              <button class="btn btn-sm copy-btn" onclick="copyLink('fb-wa-link')">Copy</button>
            </div>
            <div style="font-size:11px;color:var(--text3);">Sidebar mein apna number daalo — link automatically update hoga</div>
          </div>
          <div style="background:var(--surface2);border-radius:var(--radius);padding:1rem;">
            <div style="font-size:12px;font-weight:700;color:var(--text);margin-bottom:8px;">Facebook Ads Manager mein steps:</div>
            <div style="font-size:12px;color:var(--text2);line-height:1.8;">
              1. Campaign → Objective: <strong>Messages</strong><br>
              2. Ad Set → Messaging app: <strong>WhatsApp</strong><br>
              3. Connect your WhatsApp Business number<br>
              4. Ad → CTA button: <strong>"Send Message"</strong><br>
              5. Greeting message: "Nasha Stop ke baare mein puchna chahta hoon"
            </div>
          </div>
        </div>
      </div>

      <!-- Recent WA leads -->
      <div class="card">
        <div class="card-header">
          <div class="card-title">WhatsApp se aaye leads</div>
          <span class="badge badge-wa" id="wa-leads-count">0 leads</span>
        </div>
        <div id="wa-leads-list"></div>
      </div>
    </div>

    <!-- ===== DASHBOARD ===== -->
    <div class="page active" id="page-dashboard">
      <div class="page-header">
        <div>
          <div class="page-title">Dashboard</div>
          <div class="page-sub" id="dash-date"></div>
        </div>
        <button class="btn btn-primary" onclick="openModal()">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
          Add lead
        </button>
      </div>
      <div class="stats-grid">
        <div class="stat-card stat-accent">
          <div class="stat-label">Total leads</div>
          <div class="stat-value" id="s-total">0</div>
          <div class="stat-sub">All time</div>
        </div>
        <div class="stat-card stat-wa">
          <div class="stat-label">WhatsApp leads</div>
          <div class="stat-value" id="s-wa">0</div>
          <div class="stat-sub">Facebook ad se</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Enrolled</div>
          <div class="stat-value" id="s-enrolled">0</div>
          <div class="stat-sub">Active program</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">Completed</div>
          <div class="stat-value" id="s-completed">0</div>
          <div class="stat-sub">Recovery achieved</div>
        </div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;">
        <div class="card">
          <div class="card-header"><div class="card-title">Conversion funnel</div></div>
          <div id="funnel-chart"></div>
        </div>
        <div class="card">
          <div class="card-header"><div class="card-title">Recent activity</div></div>
          <div id="recent-list"></div>
        </div>
      </div>
      <div class="card" style="margin-top:1rem;">
        <div class="card-header">
          <div class="card-title">Today's follow-ups</div>
          <span class="badge badge-hot" id="today-fu-count">0 due</span>
        </div>
        <div id="today-fu-list"></div>
      </div>
    </div>

    <!-- ===== ALL LEADS ===== -->
    <div class="page" id="page-leads">
      <div class="page-header">
        <div>
          <div class="page-title">All Leads</div>
          <div class="page-sub" id="leads-count-sub"></div>
        </div>
        <div style="display:flex;gap:8px">
          <button class="btn" onclick="exportCSV()">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            Export CSV
          </button>
          <button class="btn btn-primary" onclick="openModal()">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
            Add lead
          </button>
        </div>
      </div>
      <div class="toolbar">
        <div class="search-box">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" style="color:var(--text3)"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
          <input id="search-input" placeholder="Search naam, phone, city..." oninput="renderLeads()">
        </div>
        <select class="filter-select" id="filter-stage" onchange="renderLeads()">
          <option value="">All stages</option>
          <option>New</option><option>Contacted</option><option>Enrolled</option><option>Completed</option><option>Dropped</option>
        </select>
        <select class="filter-select" id="filter-source" onchange="renderLeads()">
          <option value="">All sources</option>
          <option value="WhatsApp">WhatsApp (Facebook Ad)</option>
          <option value="Walk-in">Walk-in</option>
          <option value="Family referral">Family referral</option>
          <option value="Doctor referral">Doctor referral</option>
          <option value="Other">Other</option>
        </select>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr><th>Name</th><th>Phone</th><th>City</th><th>Source</th><th>Substance</th><th>Stage</th><th>Follow-up</th><th>Added</th><th></th></tr>
          </thead>
          <tbody id="leads-body"></tbody>
        </table>
      </div>
    </div>

    <!-- ===== PIPELINE ===== -->
    <div class="page" id="page-pipeline">
      <div class="page-header">
        <div class="page-title">Pipeline</div>
      </div>
      <div class="pipeline" id="pipeline-board"></div>
    </div>

    <!-- ===== FOLLOW-UPS ===== -->
    <div class="page" id="page-followups">
      <div class="page-header">
        <div>
          <div class="page-title">Follow-ups</div>
          <div class="page-sub">Due date ke hisaab se sorted</div>
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Lead</th><th>Phone</th><th>Stage</th><th>Due date</th><th>Notes</th><th></th></tr></thead>
          <tbody id="fu-body"></tbody>
        </table>
      </div>
    </div>

    <!-- ===== REPORTS ===== -->
    <div class="page" id="page-reports">
      <div class="page-header"><div class="page-title">Reports</div></div>
      <div class="stats-grid" style="grid-template-columns:repeat(3,1fr)">
        <div class="stat-card"><div class="stat-label">Drop-off rate</div><div class="stat-value" id="rep-drop">—</div></div>
        <div class="stat-card stat-accent"><div class="stat-label">Success rate</div><div class="stat-value" id="rep-success">—</div></div>
        <div class="stat-card stat-wa"><div class="stat-label">WhatsApp conversion</div><div class="stat-value" id="rep-wa-conv">—</div></div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1rem;">
        <div class="card"><div class="card-header"><div class="card-title">By substance</div></div><div id="chart-substance"></div></div>
        <div class="card"><div class="card-header"><div class="card-title">By source</div></div><div id="chart-source"></div></div>
      </div>
      <div class="card"><div class="card-header"><div class="card-title">By city</div></div><div id="chart-city"></div></div>
    </div>

  </main>
</div>

<!-- FULL MODAL -->
<div class="modal-overlay" id="modal" onclick="closeModalBg(event)">
  <div class="modal">
    <div class="modal-head">
      <div class="modal-title" id="modal-title">Add lead</div>
      <button class="close-btn" onclick="closeModal()">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
      </button>
    </div>
    <div class="form-grid">
      <div class="form-group"><label>Full name *</label><input id="f-name" placeholder="Ramesh Sharma"></div>
      <div class="form-group"><label>Phone *</label><input id="f-phone" placeholder="+91 98765 43210"></div>
      <div class="form-group"><label>City</label><input id="f-city" placeholder="Jaipur"></div>
      <div class="form-group"><label>Age</label><input id="f-age" type="number" placeholder="35"></div>
      <div class="form-group"><label>Gender</label>
        <select id="f-gender"><option value="">Select...</option><option>Male</option><option>Female</option><option>Other</option></select>
      </div>
      <div class="form-group"><label>Source</label>
        <select id="f-source"><option value="">Select...</option><option value="WhatsApp">WhatsApp (Facebook Ad)</option><option>Walk-in</option><option>Family referral</option><option>Doctor referral</option><option>Helpline</option><option>Other</option></select>
      </div>
      <div class="form-group"><label>Substance</label>
        <select id="f-substance"><option value="">Select...</option><option>Alcohol</option><option>Tobacco / Gutka</option><option>Cannabis</option><option>Opioids</option><option>Prescription drugs</option><option>Multiple</option><option>Other</option></select>
      </div>
      <div class="form-group"><label>Stage</label>
        <select id="f-stage"><option>New</option><option>Contacted</option><option>Enrolled</option><option>Completed</option><option>Dropped</option></select>
      </div>
      <div class="form-group"><label>Priority</label>
        <select id="f-priority"><option>Hot</option><option>Warm</option><option>Cold</option></select>
      </div>
      <div class="form-group"><label>Counselor</label><input id="f-counselor" placeholder="Dr. Priya Gupta"></div>
      <div class="form-group"><label>Follow-up date</label><input id="f-followup" type="date"></div>
      <div class="form-group"><label>Program start date</label><input id="f-start" type="date"></div>
      <div class="form-group full"><label>Notes</label><textarea id="f-notes" placeholder="Family situation, treatment plan..."></textarea></div>
    </div>
    <div class="modal-footer">
      <button class="btn" onclick="closeModal()">Cancel</button>
      <button class="btn btn-primary" onclick="saveLead()">Save</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const STAGES = ['New','Contacted','Enrolled','Completed','Dropped'];
const STAGE_CLS = {New:'badge-new',Contacted:'badge-contacted',Enrolled:'badge-enrolled',Completed:'badge-completed',Dropped:'badge-dropped'};
const PRI_CLS = {Hot:'badge-hot',Warm:'badge-warm',Cold:'badge-cold'};
const FUNNEL_COLORS = ['#378ADD','#EF9F27','#1D9E75','#7F77DD','#E24B4A'];

let leads = [];
let editId = null;
let nextId = 1;

function loadData(){
  try {
    const d = localStorage.getItem('nasha-stop-v2');
    if(d){ leads = JSON.parse(d); }
  } catch(e){}
  if(!leads.length) leads = getSampleData();
  nextId = leads.reduce((m,l)=>Math.max(m,l.id),0)+1;

  // Load WA number
  const wn = localStorage.getItem('nasha-wa-number');
  if(wn){ document.getElementById('wa-number').value = wn; updateWaLink(); }
}

function saveData(){ localStorage.setItem('nasha-stop-v2', JSON.stringify(leads)); }

function saveWaNumber(){
  const val = document.getElementById('wa-number').value.trim();
  localStorage.setItem('nasha-wa-number', val);
  updateWaLink();
}

function updateWaLink(){
  const raw = document.getElementById('wa-number').value.trim();
  const digits = raw.replace(/\D/g,'');
  const num = digits || '919876543210';
  const msg = encodeURIComponent('Nasha Stop ke baare mein jaanna chahta hoon, please help karo');
  document.getElementById('fb-wa-link').textContent = `https://wa.me/${num}?text=${msg}`;
}

function getSampleData(){
  return [
    {id:1,name:'Ramesh Sharma',phone:'+91 98765 43210',city:'Jaipur',age:38,gender:'Male',source:'WhatsApp',substance:'Alcohol',stage:'Enrolled',priority:'Hot',counselor:'Dr. Priya',followup:'2026-06-12',start:'2026-06-01',notes:'Facebook ad se aaya. Family supportive.',added:'2026-06-01'},
    {id:2,name:'Suresh Kumar',phone:'+91 70000 11122',city:'Ajmer',age:45,gender:'Male',source:'WhatsApp',substance:'Tobacco / Gutka',stage:'New',priority:'Warm',counselor:'',followup:'2026-06-11',start:'',notes:'WhatsApp pe enquiry ki.',added:'2026-06-03'},
    {id:3,name:'Mohit Verma',phone:'+91 99887 66554',city:'Jodhpur',age:29,gender:'Male',source:'Doctor referral',substance:'Opioids',stage:'Contacted',priority:'Hot',counselor:'Rajan Mehta',followup:'2026-06-10',start:'',notes:'Doctor referred.',added:'2026-06-05'},
    {id:4,name:'Deepak Meena',phone:'+91 88776 55443',city:'Kota',age:52,gender:'Male',source:'Walk-in',substance:'Alcohol',stage:'Completed',priority:'Cold',counselor:'Dr. Priya',followup:'',start:'2026-02-01',notes:'90-day program completed.',added:'2026-02-01'},
    {id:5,name:'Kiran Bhat',phone:'+91 99001 23456',city:'Jaipur',age:27,gender:'Female',source:'WhatsApp',substance:'Multiple',stage:'Enrolled',priority:'Warm',counselor:'Dr. Priya',followup:'2026-06-15',start:'2026-06-05',notes:'Facebook ad se. Complex case.',added:'2026-06-05'},
  ];
}

function initials(name){ return name.split(' ').map(w=>w[0]).join('').slice(0,2).toUpperCase(); }
function badge(cls,text){ return `<span class="badge ${cls}">${text}</span>`; }

function updateNavBadges(){
  document.getElementById('nav-leads-count').textContent = leads.length;
  const today = new Date().toISOString().slice(0,10);
  const fu = leads.filter(l=>l.followup && l.followup <= today).length;
  const fuBadge = document.getElementById('nav-fu-count');
  fuBadge.textContent = fu; fuBadge.style.display = fu ? 'inline' : 'none';
  const waLeads = leads.filter(l=>l.source==='WhatsApp').length;
  const waBadge = document.getElementById('nav-wa-badge');
  waBadge.style.display = waLeads ? 'inline' : 'none';
  document.getElementById('wa-leads-count').textContent = waLeads + ' leads';
}

function showPage(id, el){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  el.classList.add('active');
  const renders = {dashboard:renderDashboard, leads:renderLeads, pipeline:renderPipeline, followups:renderFollowups, reports:renderReports, whatsapp:renderWaPage};
  if(renders[id]) renders[id]();
}

function quickAddLead(){
  const name = document.getElementById('q-name').value.trim();
  const phone = document.getElementById('q-phone').value.trim();
  if(!name||!phone){ showToast('Naam aur phone zaruri hai'); return; }
  const l = {
    id: nextId++,
    name, phone,
    city: document.getElementById('q-city').value.trim(),
    age: '', gender: '', source: 'WhatsApp',
    substance: document.getElementById('q-substance').value,
    stage: 'New', priority: 'Hot', counselor: '',
    followup: document.getElementById('q-followup').value,
    start: '',
    notes: document.getElementById('q-notes').value.trim(),
    added: new Date().toISOString().slice(0,10)
  };
  leads.unshift(l);
  saveData(); updateNavBadges();
  ['q-name','q-phone','q-city','q-notes'].forEach(id=>document.getElementById(id).value='');
  document.getElementById('q-substance').value='';
  document.getElementById('q-followup').value='';
  renderWaPage(); renderDashboard();
  showToast('✅ WhatsApp lead add ho gaya!', 'success');
}

function renderWaPage(){
  const waLeads = leads.filter(l=>l.source==='WhatsApp');
  const list = document.getElementById('wa-leads-list');
  if(!waLeads.length){
    list.innerHTML = `<div class="empty"><div class="empty-title">Abhi koi WhatsApp lead nahi</div><div class="empty-sub">Upar ka Quick Add form use karo jab koi customer message kare.</div></div>`;
    return;
  }
  const today = new Date().toISOString().slice(0,10);
  list.innerHTML = waLeads.map(l=>`
    <div class="activity-item">
      <div class="avatar avatar-wa">${initials(l.name)}</div>
      <div style="flex:1">
        <div class="activity-text"><strong>${l.name}</strong> · ${l.phone} · ${badge(STAGE_CLS[l.stage]||'badge-new',l.stage)}</div>
        <div class="activity-time">${l.city||''} ${l.substance?'· '+l.substance:''} · Added ${l.added}${l.followup?` · Follow-up: <span class="${l.followup<today?'overdue':l.followup===today?'today-due':''}">${l.followup}</span>`:''}</div>
        ${l.notes?`<div style="font-size:12px;color:var(--text3);margin-top:2px">${l.notes}</div>`:''}
      </div>
      <button class="btn btn-sm" onclick="openModal(${l.id})">Edit</button>
    </div>`).join('');
}

function renderDashboard(){
  document.getElementById('dash-date').textContent = new Date().toLocaleDateString('en-IN',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
  const today = new Date().toISOString().slice(0,10);
  document.getElementById('s-total').textContent = leads.length;
  document.getElementById('s-wa').textContent = leads.filter(l=>l.source==='WhatsApp').length;
  document.getElementById('s-enrolled').textContent = leads.filter(l=>l.stage==='Enrolled').length;
  document.getElementById('s-completed').textContent = leads.filter(l=>l.stage==='Completed').length;
  const total = leads.length||1;
  document.getElementById('funnel-chart').innerHTML = STAGES.map((s,i)=>{
    const c = leads.filter(l=>l.stage===s).length;
    return `<div class="funnel-row"><div class="funnel-label">${s}</div><div class="funnel-track"><div class="funnel-fill" style="width:${Math.max(Math.round((c/total)*100),5)}%;background:${FUNNEL_COLORS[i]}">${c}</div></div></div>`;
  }).join('');
  document.getElementById('recent-list').innerHTML = leads.slice(0,6).map(l=>`
    <div class="activity-item">
      <div class="activity-dot" style="background:${l.source==='WhatsApp'?'var(--wa)':'var(--purple)'}"></div>
      <div>
        <div class="activity-text"><strong>${l.name}</strong> ${l.source==='WhatsApp'?'<span class="source-wa"><svg width="11" height="11" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zM12 0C5.373 0 0 5.373 0 12c0 2.123.554 4.117 1.526 5.847L.044 23.25a.75.75 0 0 0 .918.903l5.523-1.635A11.944 11.944 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.907 0-3.695-.51-5.228-1.4l-.374-.222-3.878 1.149 1.099-3.786-.243-.389A9.956 9.956 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>WA</span>':''} · ${badge(STAGE_CLS[l.stage]||'badge-new',l.stage)}</div>
        <div class="activity-time">${l.city||''} · ${l.added}</div>
      </div>
    </div>`).join('');
  const todayFu = leads.filter(l=>l.followup && l.followup <= today);
  document.getElementById('today-fu-count').textContent = todayFu.length + ' due';
  document.getElementById('today-fu-list').innerHTML = todayFu.length ? todayFu.map(l=>`
    <div class="activity-item">
      <div class="activity-dot" style="background:var(--amber)"></div>
      <div style="flex:1">
        <div class="activity-text"><strong>${l.name}</strong> · ${l.phone}</div>
        <div class="activity-time">${l.followup < today ? '⚠ Overdue' : '✓ Today'} · ${l.notes||'No notes'}</div>
      </div>
      <button class="btn btn-sm" onclick="openModal(${l.id})">Edit</button>
    </div>`).join('') : `<div class="empty" style="padding:1rem 0"><div class="empty-sub">Aaj koi follow-up due nahi 🎉</div></div>`;
}

function renderLeads(){
  const q = document.getElementById('search-input').value.toLowerCase();
  const fS = document.getElementById('filter-stage').value;
  const fSrc = document.getElementById('filter-source').value;
  let f = leads.filter(l=>[l.name,l.phone,l.city,l.substance,l.notes].join(' ').toLowerCase().includes(q) && (!fS||l.stage===fS) && (!fSrc||l.source===fSrc));
  document.getElementById('leads-count-sub').textContent = f.length + ' leads';
  const today = new Date().toISOString().slice(0,10);
  document.getElementById('leads-body').innerHTML = f.length ? f.map(l=>`<tr>
    <td style="display:flex;align-items:center;gap:9px">
      <div class="avatar ${l.source==='WhatsApp'?'avatar-wa':''}">${initials(l.name)}</div>
      <div><div style="font-weight:600;font-size:13px">${l.name}</div><div style="font-size:11px;color:var(--text3)">${l.age?l.age+'y':''}</div></div>
    </td>
    <td style="font-size:13px">${l.phone}</td>
    <td style="font-size:13px">${l.city||'—'}</td>
    <td>${l.source==='WhatsApp'?'<span class="source-wa"><svg width="11" height="11" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347zM12 0C5.373 0 0 5.373 0 12c0 2.123.554 4.117 1.526 5.847L.044 23.25a.75.75 0 0 0 .918.903l5.523-1.635A11.944 11.944 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 22c-1.907 0-3.695-.51-5.228-1.4l-.374-.222-3.878 1.149 1.099-3.786-.243-.389A9.956 9.956 0 0 1 2 12C2 6.477 6.477 2 12 2s10 4.477 10 10-4.477 10-10 10z"/></svg>WhatsApp</span>':(l.source||'—')}</td>
    <td style="font-size:12px">${l.substance||'—'}</td>
    <td>${badge(STAGE_CLS[l.stage]||'badge-new',l.stage)}</td>
    <td style="font-size:12px">${!l.followup?'—':`<span class="${l.followup<today?'overdue':l.followup===today?'today-due':''}">${l.followup}</span>`}</td>
    <td style="font-size:11px;color:var(--text3)">${l.added}</td>
    <td style="display:flex;gap:5px">
      <button class="btn btn-sm btn-icon" onclick="openModal(${l.id})"><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></svg></button>
      <button class="btn btn-sm btn-icon btn-danger" onclick="deleteLead(${l.id})"><svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/></svg></button>
    </td>
  </tr>`).join('') : `<tr><td colspan="9"><div class="empty"><div class="empty-title">Koi lead nahi mila</div></div></td></tr>`;
}

function renderPipeline(){
  document.getElementById('pipeline-board').innerHTML = STAGES.map(s=>{
    const col = leads.filter(l=>l.stage===s);
    return `<div class="pipe-col">
      <div class="pipe-col-head"><div class="pipe-col-name">${s}</div><div class="pipe-count">${col.length}</div></div>
      ${col.map(l=>`<div class="pipe-card" onclick="openModal(${l.id})">
        <div class="pipe-card-name">${l.name}</div>
        <div class="pipe-card-sub">${[l.city,l.substance].filter(Boolean).join(' · ')}</div>
        <div style="display:flex;gap:5px;flex-wrap:wrap;margin-top:6px">${badge(PRI_CLS[l.priority]||'badge-cold',l.priority)}${l.source==='WhatsApp'?'<span class="source-wa" style="font-size:10px">WA</span>':''}</div>
      </div>`).join('')}
    </div>`;
  }).join('');
}

function renderFollowups(){
  const today = new Date().toISOString().slice(0,10);
  const fu = leads.filter(l=>l.followup).sort((a,b)=>a.followup.localeCompare(b.followup));
  document.getElementById('fu-body').innerHTML = fu.length ? fu.map(l=>`<tr>
    <td style="display:flex;align-items:center;gap:9px"><div class="avatar ${l.source==='WhatsApp'?'avatar-wa':''}">${initials(l.name)}</div><div style="font-weight:600;font-size:13px">${l.name}</div></td>
    <td style="font-size:13px">${l.phone}</td>
    <td>${badge(STAGE_CLS[l.stage]||'badge-new',l.stage)}</td>
    <td><span class="${l.followup<today?'overdue':l.followup===today?'today-due':''}" style="font-size:13px">${l.followup}${l.followup<today?' ⚠':l.followup===today?' ✓':''}</span></td>
    <td style="font-size:12px;color:var(--text3);max-width:180px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">${l.notes||'—'}</td>
    <td><button class="btn btn-sm" onclick="openModal(${l.id})">Edit</button></td>
  </tr>`).join('') : `<tr><td colspan="6"><div class="empty"><div class="empty-title">Koi follow-up set nahi hai</div></div></td></tr>`;
}

function renderReports(){
  const enrolled = leads.filter(l=>['Enrolled','Completed','Dropped'].includes(l.stage)).length||1;
  document.getElementById('rep-drop').textContent = Math.round((leads.filter(l=>l.stage==='Dropped').length/enrolled)*100)+'%';
  document.getElementById('rep-success').textContent = Math.round((leads.filter(l=>l.stage==='Completed').length/enrolled)*100)+'%';
  const waTotal = leads.filter(l=>l.source==='WhatsApp').length||1;
  const waEnrolled = leads.filter(l=>l.source==='WhatsApp' && ['Enrolled','Completed'].includes(l.stage)).length;
  document.getElementById('rep-wa-conv').textContent = Math.round((waEnrolled/waTotal)*100)+'%';
  function barChart(id, data, color){
    const max = Math.max(...Object.values(data),1);
    document.getElementById(id).innerHTML = Object.entries(data).sort((a,b)=>b[1]-a[1]).map(([k,v])=>`<div class="bar-row"><div class="bar-label">${k}</div><div class="bar-track"><div class="bar-fill" style="width:${Math.round((v/max)*100)}%;background:${color}">${v}</div></div><div class="bar-val">${v}</div></div>`).join('');
  }
  const sub={}, src={}, city={};
  leads.forEach(l=>{
    if(l.substance) sub[l.substance]=(sub[l.substance]||0)+1;
    const s=l.source||'Unknown'; src[s]=(src[s]||0)+1;
    if(l.city) city[l.city]=(city[l.city]||0)+1;
  });
  barChart('chart-substance',sub,'#7F77DD');
  barChart('chart-source',src,'#25D366');
  barChart('chart-city',city,'#1D9E75');
}

function openModal(id){
  editId=id||null;
  const fields=['name','phone','city','age','gender','source','substance','stage','priority','counselor','followup','start','notes'];
  if(id){
    const l=leads.find(x=>x.id===id);
    document.getElementById('modal-title').textContent='Lead edit karo';
    fields.forEach(f=>{const el=document.getElementById('f-'+f);if(el)el.value=l[f]||'';});
  } else {
    document.getElementById('modal-title').textContent='Naya lead add karo';
    fields.forEach(f=>{const el=document.getElementById('f-'+f);if(el)el.value='';});
    document.getElementById('f-stage').value='New';
    document.getElementById('f-priority').value='Hot';
  }
  document.getElementById('modal').classList.add('open');
}
function closeModal(){ document.getElementById('modal').classList.remove('open'); editId=null; }
function closeModalBg(e){ if(e.target===document.getElementById('modal')) closeModal(); }

function saveLead(){
  const name=document.getElementById('f-name').value.trim();
  const phone=document.getElementById('f-phone').value.trim();
  if(!name||!phone){ showToast('Naam aur phone zaruri hai'); return; }
  const l={id:editId||nextId++,name,phone,city:document.getElementById('f-city').value.trim(),age:document.getElementById('f-age').value||'',gender:document.getElementById('f-gender').value,source:document.getElementById('f-source').value,substance:document.getElementById('f-substance').value,stage:document.getElementById('f-stage').value,priority:document.getElementById('f-priority').value,counselor:document.getElementById('f-counselor').value.trim(),followup:document.getElementById('f-followup').value,start:document.getElementById('f-start').value,notes:document.getElementById('f-notes').value.trim(),added:editId?leads.find(x=>x.id===editId).added:new Date().toISOString().slice(0,10)};
  if(editId){ leads=leads.map(x=>x.id===editId?l:x); showToast('Lead update ho gaya'); }
  else { leads.unshift(l); showToast('Lead add ho gaya'); }
  saveData(); closeModal(); updateNavBadges();
  const act=document.querySelector('.page.active').id.replace('page-','');
  const renders={dashboard:renderDashboard,leads:renderLeads,pipeline:renderPipeline,followups:renderFollowups,reports:renderReports,whatsapp:renderWaPage};
  if(renders[act]) renders[act]();
}

function deleteLead(id){
  if(!confirm('Is lead ko delete karo?')) return;
  leads=leads.filter(x=>x.id!==id);
  saveData(); updateNavBadges(); renderLeads(); renderDashboard();
  showToast('Lead delete ho gaya');
}

function copyLink(id){
  const text=document.getElementById(id).textContent;
  navigator.clipboard.writeText(text).then(()=>showToast('Link copy ho gaya!','success')).catch(()=>{
    const ta=document.createElement('textarea');ta.value=text;document.body.appendChild(ta);ta.select();document.execCommand('copy');document.body.removeChild(ta);showToast('Link copy ho gaya!','success');
  });
}

function exportCSV(){
  const h=['Name','Phone','City','Age','Gender','Source','Substance','Stage','Priority','Counselor','Follow-up','Start','Notes','Added'];
  const rows=leads.map(l=>[l.name,l.phone,l.city,l.age,l.gender,l.source,l.substance,l.stage,l.priority,l.counselor,l.followup,l.start,`"${(l.notes||'').replace(/"/g,"'")}"`,l.added]);
  const csv=[h,...rows].map(r=>r.join(',')).join('\n');
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download='nasha-stop-leads.csv';a.click();
  showToast('CSV export ho gaya');
}

function showToast(msg, type=''){
  const t=document.getElementById('toast');
  t.textContent=msg; t.className='toast'+(type?' '+type:'')+' show';
  setTimeout(()=>t.classList.remove('show'),2800);
}

loadData(); updateNavBadges(); renderDashboard();
</script>
</body>
</html>
](https://wa.me/9929545238?text=Nasha%20Stop%20ke%20baare%20mein%20jaanna%20chahta%20hoon%2C%20please%20help%20karo)
