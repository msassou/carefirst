<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CareFirst Home Health Services</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --teal: #0d7c6e;
    --teal-light: #13a896;
    --teal-dark: #085a50;
    --gold: #c9a84c;
    --cream: #faf7f2;
    --warm-white: #fff9f0;
    --charcoal: #1c2b2a;
    --gray: #6b7b79;
    --light-gray: #e8edec;
    --success: #2d8a5e;
    --danger: #c0392b;
    --warning: #e67e22;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--charcoal);
    min-height: 100vh;
  }

  /* ─── NAV ─── */
  nav {
    background: var(--charcoal);
    padding: 0 2rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 64px;
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 2px 20px rgba(0,0,0,.3);
  }

  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    color: var(--gold);
    letter-spacing: .5px;
  }
  .nav-logo span { color: #fff; font-weight: 300; font-size: 1rem; display: block; letter-spacing: 2px; font-family: 'DM Sans', sans-serif; text-transform: uppercase; }

  .nav-links { display: flex; gap: .5rem; }
  .nav-btn {
    background: none;
    border: none;
    color: #ccc;
    padding: .5rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    font-size: .9rem;
    transition: all .2s;
  }
  .nav-btn:hover { background: rgba(255,255,255,.1); color: #fff; }
  .nav-btn.active { background: var(--teal); color: #fff; }

  /* ─── PAGES ─── */
  .page { display: none; min-height: calc(100vh - 64px); }
  .page.active { display: block; }

  /* ─── HERO ─── */
  .hero {
    background: linear-gradient(135deg, var(--charcoal) 0%, var(--teal-dark) 50%, var(--teal) 100%);
    padding: 5rem 2rem 4rem;
    text-align: center;
    color: #fff;
    position: relative;
    overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  }
  .hero h1 { font-family: 'Playfair Display', serif; font-size: clamp(2.2rem, 5vw, 3.5rem); margin-bottom: 1rem; position: relative; }
  .hero p { font-size: 1.1rem; opacity: .85; max-width: 560px; margin: 0 auto 2.5rem; line-height: 1.7; position: relative; }
  .hero-gold { color: var(--gold); }

  .hero-cards {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    position: relative;
  }
  .hero-card {
    background: rgba(255,255,255,.12);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255,255,255,.2);
    border-radius: 12px;
    padding: 1.5rem 2rem;
    cursor: pointer;
    transition: all .25s;
    min-width: 160px;
  }
  .hero-card:hover { background: rgba(255,255,255,.2); transform: translateY(-3px); }
  .hero-card .icon { font-size: 2rem; margin-bottom: .5rem; }
  .hero-card .label { font-weight: 600; font-size: 1rem; }
  .hero-card .sub { font-size: .8rem; opacity: .7; margin-top: .2rem; }

  /* ─── SECTION STYLES ─── */
  .section { padding: 3rem 2rem; max-width: 1000px; margin: 0 auto; }
  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.9rem;
    color: var(--teal-dark);
    margin-bottom: .4rem;
  }
  .section-sub { color: var(--gray); margin-bottom: 2rem; font-size: .95rem; }

  /* ─── CARDS & PANELS ─── */
  .card {
    background: #fff;
    border-radius: 16px;
    box-shadow: 0 2px 20px rgba(0,0,0,.07);
    padding: 2rem;
    margin-bottom: 1.5rem;
  }

  /* ─── FORM ELEMENTS ─── */
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  @media(max-width: 600px) { .form-grid { grid-template-columns: 1fr; } }

  .form-group { display: flex; flex-direction: column; gap: .4rem; }
  .form-group label { font-size: .85rem; font-weight: 600; color: var(--charcoal); text-transform: uppercase; letter-spacing: .5px; }
  .form-group input, .form-group select, .form-group textarea {
    border: 2px solid var(--light-gray);
    border-radius: 8px;
    padding: .7rem 1rem;
    font-family: 'DM Sans', sans-serif;
    font-size: .95rem;
    color: var(--charcoal);
    background: var(--warm-white);
    transition: border-color .2s;
    outline: none;
  }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
    border-color: var(--teal);
  }

  /* ─── BUTTONS ─── */
  .btn {
    display: inline-flex;
    align-items: center;
    gap: .5rem;
    padding: .75rem 1.75rem;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: .95rem;
    font-weight: 600;
    cursor: pointer;
    border: none;
    transition: all .2s;
  }
  .btn-primary { background: var(--teal); color: #fff; }
  .btn-primary:hover { background: var(--teal-dark); transform: translateY(-1px); box-shadow: 0 4px 15px rgba(13,124,110,.3); }
  .btn-gold { background: var(--gold); color: #fff; }
  .btn-gold:hover { background: #b8933e; }
  .btn-outline { background: transparent; color: var(--teal); border: 2px solid var(--teal); }
  .btn-outline:hover { background: var(--teal); color: #fff; }
  .btn-danger { background: var(--danger); color: #fff; }
  .btn-danger:hover { background: #a93226; }
  .btn-success { background: var(--success); color: #fff; }
  .btn-success:hover { background: #226e4a; }
  .btn-lg { padding: 1rem 2.5rem; font-size: 1.05rem; border-radius: 10px; }

  /* ─── STATUS BADGE ─── */
  .badge {
    display: inline-block;
    padding: .25rem .75rem;
    border-radius: 20px;
    font-size: .8rem;
    font-weight: 600;
  }
  .badge-green { background: #d4f0e3; color: #1a6e46; }
  .badge-yellow { background: #fdf0d5; color: #7a5a00; }
  .badge-red { background: #fde8e8; color: #8b0000; }
  .badge-blue { background: #dbeafe; color: #1e40af; }

  /* ─── EVV ─── */
  .evv-container { max-width: 460px; margin: 0 auto; }
  .evv-logo { text-align: center; margin-bottom: 2rem; }
  .evv-logo .circle {
    width: 80px; height: 80px;
    background: linear-gradient(135deg, var(--teal), var(--teal-dark));
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 2rem;
    margin: 0 auto 1rem;
    box-shadow: 0 8px 30px rgba(13,124,110,.3);
  }
  .evv-logo h2 { font-family: 'Playfair Display', serif; font-size: 1.6rem; color: var(--teal-dark); }
  .evv-logo p { color: var(--gray); font-size: .9rem; }

  .clock-display {
    background: var(--charcoal);
    border-radius: 12px;
    padding: 1.5rem;
    text-align: center;
    margin-bottom: 1.5rem;
    color: #fff;
  }
  .clock-display .time { font-size: 2.5rem; font-weight: 700; letter-spacing: 2px; color: var(--gold); }
  .clock-display .date { font-size: .9rem; opacity: .7; margin-top: .3rem; }

  .evv-status {
    background: var(--warm-white);
    border: 2px solid var(--light-gray);
    border-radius: 12px;
    padding: 1rem 1.5rem;
    margin-bottom: 1.5rem;
  }
  .evv-status .row { display: flex; justify-content: space-between; align-items: center; padding: .4rem 0; border-bottom: 1px solid var(--light-gray); }
  .evv-status .row:last-child { border-bottom: none; }
  .evv-status .key { font-size: .85rem; color: var(--gray); }
  .evv-status .val { font-weight: 600; font-size: .9rem; }

  .evv-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  .evv-action-btn {
    padding: 1.2rem;
    border-radius: 12px;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    border: none;
    font-family: 'DM Sans', sans-serif;
    transition: all .2s;
    display: flex; flex-direction: column; align-items: center; gap: .4rem;
  }
  .evv-action-btn .btn-icon { font-size: 1.5rem; }
  .evv-action-btn.clock-in { background: var(--success); color: #fff; }
  .evv-action-btn.clock-in:hover { background: #226e4a; transform: translateY(-2px); }
  .evv-action-btn.clock-out { background: var(--danger); color: #fff; }
  .evv-action-btn.clock-out:hover { background: #a93226; transform: translateY(-2px); }
  .evv-action-btn:disabled { opacity: .4; cursor: not-allowed; transform: none !important; }

  .evv-log {
    margin-top: 1.5rem;
    background: var(--warm-white);
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid var(--light-gray);
  }
  .evv-log-header {
    background: var(--teal);
    color: #fff;
    padding: .8rem 1.2rem;
    font-weight: 600;
    font-size: .9rem;
    display: flex; justify-content: space-between; align-items: center;
  }
  .evv-log-entry {
    padding: .9rem 1.2rem;
    border-bottom: 1px solid var(--light-gray);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .evv-log-entry:last-child { border-bottom: none; }
  .evv-log-entry .entry-info .caregiver { font-weight: 600; font-size: .9rem; }
  .evv-log-entry .entry-info .patient { font-size: .8rem; color: var(--gray); }
  .evv-log-entry .entry-times { text-align: right; font-size: .82rem; }
  .evv-log-entry .entry-times .in { color: var(--success); font-weight: 600; }
  .evv-log-entry .entry-times .out { color: var(--danger); font-weight: 600; }

  /* ─── CARE PLAN ─── */
  .patient-tabs {
    display: flex;
    gap: .5rem;
    margin-bottom: 1.5rem;
    flex-wrap: wrap;
  }
  .patient-tab {
    padding: .5rem 1.2rem;
    border-radius: 20px;
    cursor: pointer;
    border: 2px solid var(--light-gray);
    background: #fff;
    font-family: 'DM Sans', sans-serif;
    font-size: .9rem;
    font-weight: 500;
    transition: all .2s;
    color: var(--gray);
  }
  .patient-tab.active { border-color: var(--teal); background: var(--teal); color: #fff; }
  .patient-tab:hover:not(.active) { border-color: var(--teal); color: var(--teal); }

  .care-plan-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1.5rem;
  }
  .patient-avatar {
    width: 64px; height: 64px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--teal), var(--teal-dark));
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
    color: #fff;
    font-weight: 700;
    font-family: 'Playfair Display', serif;
    flex-shrink: 0;
  }
  .patient-info h3 { font-family: 'Playfair Display', serif; font-size: 1.3rem; }
  .patient-info .meta { font-size: .85rem; color: var(--gray); display: flex; gap: 1rem; flex-wrap: wrap; margin-top: .3rem; }

  .tasks-grid { display: grid; gap: .8rem; }
  .task-item {
    background: var(--warm-white);
    border: 2px solid var(--light-gray);
    border-radius: 10px;
    padding: .9rem 1.2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    cursor: pointer;
    transition: all .2s;
  }
  .task-item:hover { border-color: var(--teal); }
  .task-item.completed { opacity: .65; }
  .task-check {
    width: 24px; height: 24px;
    border-radius: 50%;
    border: 2.5px solid var(--light-gray);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    transition: all .2s;
    font-size: .85rem;
  }
  .task-item.completed .task-check { background: var(--success); border-color: var(--success); color: #fff; }
  .task-item:not(.completed) .task-check:hover { border-color: var(--teal); }
  .task-name { font-weight: 500; font-size: .95rem; }
  .task-freq { margin-left: auto; font-size: .8rem; color: var(--gray); }

  .med-table { width: 100%; border-collapse: collapse; font-size: .9rem; }
  .med-table th { background: var(--teal); color: #fff; padding: .8rem 1rem; text-align: left; font-weight: 600; font-size: .85rem; }
  .med-table tr:nth-child(even) { background: var(--warm-white); }
  .med-table td { padding: .7rem 1rem; border-bottom: 1px solid var(--light-gray); }

  .vitals-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(150px, 1fr)); gap: 1rem; margin-top: .5rem; }
  .vital-box {
    background: var(--warm-white);
    border: 2px solid var(--light-gray);
    border-radius: 10px;
    padding: 1rem;
    text-align: center;
  }
  .vital-box .vital-icon { font-size: 1.5rem; margin-bottom: .4rem; }
  .vital-box .vital-val { font-size: 1.3rem; font-weight: 700; color: var(--teal-dark); }
  .vital-box .vital-label { font-size: .78rem; color: var(--gray); margin-top: .2rem; }

  /* ─── LOCATION ─── */
  .map-container {
    background: #1a2e2d;
    border-radius: 16px;
    height: 340px;
    position: relative;
    overflow: hidden;
    margin-bottom: 1.5rem;
  }
  .map-bg {
    width: 100%; height: 100%;
    background:
      linear-gradient(rgba(0,80,70,.4) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,80,70,.4) 1px, transparent 1px),
      linear-gradient(rgba(0,80,70,.15) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,80,70,.15) 1px, transparent 1px),
      radial-gradient(ellipse at 30% 60%, rgba(13,124,110,.3), transparent 50%),
      radial-gradient(ellipse at 70% 30%, rgba(13,124,110,.2), transparent 50%),
      #162524;
    background-size: 100px 100px, 100px 100px, 20px 20px, 20px 20px, 100% 100%, 100% 100%, 100% 100%;
    position: relative;
  }

  .map-pin {
    position: absolute;
    display: flex; flex-direction: column; align-items: center;
    cursor: pointer;
    transition: transform .2s;
  }
  .map-pin:hover { transform: scale(1.1); z-index: 10; }
  .pin-dot {
    width: 14px; height: 14px;
    border-radius: 50%;
    border: 3px solid #fff;
    box-shadow: 0 0 0 3px rgba(255,255,255,.3), 0 2px 10px rgba(0,0,0,.4);
    position: relative;
  }
  .pin-dot::after {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 28px; height: 28px;
    border-radius: 50%;
    background: inherit;
    opacity: .25;
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%, 100% { transform: translate(-50%, -50%) scale(1); opacity: .25; }
    50% { transform: translate(-50%, -50%) scale(1.8); opacity: 0; }
  }
  .pin-label {
    background: rgba(0,0,0,.8);
    color: #fff;
    font-size: .75rem;
    padding: .3rem .6rem;
    border-radius: 6px;
    margin-top: .3rem;
    white-space: nowrap;
    font-weight: 600;
    backdrop-filter: blur(4px);
  }
  .pin-active .pin-dot { background: var(--gold); }
  .pin-active .pin-label { background: rgba(201,168,76,.9); color: #000; }
  .pin-inactive .pin-dot { background: #6b7b79; }
  .pin-clocked-in .pin-dot { background: #2d8a5e; }

  .map-legend {
    position: absolute;
    bottom: 1rem; left: 1rem;
    background: rgba(0,0,0,.7);
    backdrop-filter: blur(8px);
    border-radius: 8px;
    padding: .6rem 1rem;
    display: flex;
    gap: 1.2rem;
    color: #fff;
    font-size: .78rem;
  }
  .legend-item { display: flex; align-items: center; gap: .4rem; }
  .legend-dot { width: 10px; height: 10px; border-radius: 50%; }

  .caregiver-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1rem; }
  .caregiver-card {
    background: #fff;
    border-radius: 12px;
    padding: 1.2rem;
    border: 2px solid var(--light-gray);
    display: flex;
    align-items: center;
    gap: 1rem;
    transition: border-color .2s;
  }
  .caregiver-card:hover { border-color: var(--teal); }
  .cg-avatar {
    width: 48px; height: 48px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-weight: 700;
    font-size: 1.1rem;
    color: #fff;
    flex-shrink: 0;
  }
  .cg-info .name { font-weight: 600; }
  .cg-info .status { font-size: .82rem; color: var(--gray); }
  .cg-info .location { font-size: .8rem; color: var(--teal); margin-top: .2rem; }
  .cg-time { margin-left: auto; text-align: right; }
  .cg-time .hours { font-size: 1.1rem; font-weight: 700; color: var(--teal-dark); }
  .cg-time .label { font-size: .75rem; color: var(--gray); }

  /* ─── TOAST ─── */
  .toast {
    position: fixed;
    bottom: 2rem; right: 2rem;
    background: var(--charcoal);
    color: #fff;
    padding: 1rem 1.5rem;
    border-radius: 10px;
    box-shadow: 0 8px 30px rgba(0,0,0,.3);
    z-index: 9999;
    transform: translateY(100px);
    opacity: 0;
    transition: all .3s;
    font-size: .95rem;
    border-left: 4px solid var(--teal);
    max-width: 320px;
  }
  .toast.show { transform: translateY(0); opacity: 1; }
  .toast.success { border-left-color: var(--success); }
  .toast.error { border-left-color: var(--danger); }

  /* ─── TABS ─── */
  .tabs { display: flex; gap: 0; border-bottom: 2px solid var(--light-gray); margin-bottom: 1.5rem; }
  .tab {
    padding: .7rem 1.4rem;
    cursor: pointer;
    border: none;
    background: none;
    font-family: 'DM Sans', sans-serif;
    font-size: .9rem;
    color: var(--gray);
    border-bottom: 3px solid transparent;
    margin-bottom: -2px;
    transition: all .2s;
    font-weight: 500;
  }
  .tab.active { color: var(--teal); border-bottom-color: var(--teal); font-weight: 600; }
  .tab-content { display: none; }
  .tab-content.active { display: block; }

  /* ─── HOME PAGE ─── */
  .stats-row {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
    gap: 1rem;
    margin-bottom: 2rem;
  }
  .stat-card {
    background: #fff;
    border-radius: 12px;
    padding: 1.4rem;
    box-shadow: 0 2px 12px rgba(0,0,0,.06);
    border-left: 4px solid var(--teal);
  }
  .stat-card .stat-val { font-size: 2rem; font-weight: 700; color: var(--teal-dark); }
  .stat-card .stat-label { font-size: .85rem; color: var(--gray); margin-top: .2rem; }

  .activity-list { display: flex; flex-direction: column; gap: .8rem; }
  .activity-item {
    background: #fff;
    border-radius: 10px;
    padding: 1rem 1.2rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    box-shadow: 0 1px 8px rgba(0,0,0,.05);
  }
  .activity-icon {
    width: 40px; height: 40px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem;
    flex-shrink: 0;
  }
  .activity-item .activity-text { flex: 1; }
  .activity-item .activity-text .title { font-weight: 500; font-size: .95rem; }
  .activity-item .activity-text .time { font-size: .8rem; color: var(--gray); margin-top: .15rem; }
  .activity-item .activity-status { flex-shrink: 0; }

  /* ─── FOOTER ─── */
  .footer { background: var(--charcoal); color: rgba(255,255,255,.6); text-align: center; padding: 1.5rem; font-size: .85rem; }
  .footer strong { color: var(--gold); }

  .divider { border: none; border-top: 2px solid var(--light-gray); margin: 1.5rem 0; }

  /* ─── LOGIN ─── */
  .login-wrap {
    min-height: calc(100vh - 64px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 2rem;
    background: linear-gradient(135deg, var(--charcoal) 0%, var(--teal-dark) 100%);
  }
  .login-card {
    background: #fff;
    border-radius: 20px;
    padding: 2.5rem;
    width: 100%;
    max-width: 420px;
    box-shadow: 0 20px 60px rgba(0,0,0,.3);
  }
  .login-card h2 { font-family: 'Playfair Display', serif; font-size: 1.8rem; color: var(--teal-dark); text-align: center; margin-bottom: .4rem; }
  .login-card .sub { text-align: center; color: var(--gray); font-size: .9rem; margin-bottom: 2rem; }
  .role-select { display: grid; grid-template-columns: 1fr 1fr; gap: .8rem; margin-bottom: 1.5rem; }
  .role-btn {
    padding: .9rem;
    border-radius: 10px;
    border: 2px solid var(--light-gray);
    background: var(--warm-white);
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    text-align: center;
    transition: all .2s;
  }
  .role-btn .r-icon { font-size: 1.4rem; }
  .role-btn .r-label { font-size: .85rem; font-weight: 600; color: var(--charcoal); margin-top: .3rem; }
  .role-btn.selected { border-color: var(--teal); background: rgba(13,124,110,.07); }

  #loginPage { display: none; }

  .section-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 2rem; }
  .section-header .actions { display: flex; gap: .7rem; flex-wrap: wrap; }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">
    CareFirst
    <span>Home Health Services</span>
  </div>
  <div class="nav-links">
    <button class="nav-btn active" onclick="showPage('home')">🏠 Dashboard</button>
    <button class="nav-btn" onclick="showPage('evv')">⏱️ EVV Sign-In</button>
    <button class="nav-btn" onclick="showPage('careplan')">📋 Care Plans</button>
    <button class="nav-btn" onclick="showPage('location')">📍 Tracker</button>
  </div>
</nav>

<!-- ══════════════════════════════ HOME ══════════════════════════════ -->
<div id="home" class="page active">
  <!-- HERO -->
  <div class="hero">
    <h1>Welcome to <span class="hero-gold">CareFirst</span></h1>
    <p>Compassionate, professional home health care — backed by technology that keeps your team connected and compliant.</p>
    <div class="hero-cards">
      <div class="hero-card" onclick="showPage('evv')">
        <div class="icon">⏱️</div>
        <div class="label">EVV Sign-In</div>
        <div class="sub">Electronic Visit Verification</div>
      </div>
      <div class="hero-card" onclick="showPage('careplan')">
        <div class="icon">📋</div>
        <div class="label">Care Plans</div>
        <div class="sub">Patient Tasks & Medications</div>
      </div>
      <div class="hero-card" onclick="showPage('location')">
        <div class="icon">📍</div>
        <div class="label">Live Tracker</div>
        <div class="sub">Caregiver Locations</div>
      </div>
    </div>
  </div>

  <div class="section">
    <!-- STATS -->
    <div class="stats-row">
      <div class="stat-card">
        <div class="stat-val">12</div>
        <div class="stat-label">Active Patients</div>
      </div>
      <div class="stat-card" style="border-left-color: var(--gold);">
        <div class="stat-val">8</div>
        <div class="stat-label">Caregivers On Duty</div>
      </div>
      <div class="stat-card" style="border-left-color: var(--success);">
        <div class="stat-val">94%</div>
        <div class="stat-label">EVV Compliance</div>
      </div>
      <div class="stat-card" style="border-left-color: #9b59b6;">
        <div class="stat-val">3</div>
        <div class="stat-label">Visits Today</div>
      </div>
    </div>

    <!-- ACTIVITY -->
    <h2 class="section-title">Today's Activity</h2>
    <p class="section-sub">Real-time updates from your care team</p>
    <div class="activity-list">
      <div class="activity-item">
        <div class="activity-icon" style="background:#d4f0e3;">✅</div>
        <div class="activity-text">
          <div class="title">Maria Santos clocked in at 8:04 AM</div>
          <div class="time">Patient: Dorothy Williams · 123 Maple St</div>
        </div>
        <div class="activity-status"><span class="badge badge-green">Active</span></div>
      </div>
      <div class="activity-item">
        <div class="activity-icon" style="background:#dbeafe;">💊</div>
        <div class="activity-text">
          <div class="title">Medication administered — Lisinopril 10mg</div>
          <div class="time">Patient: Robert Chen · 7:55 AM</div>
        </div>
        <div class="activity-status"><span class="badge badge-blue">Done</span></div>
      </div>
      <div class="activity-item">
        <div class="activity-icon" style="background:#fdf0d5;">📋</div>
        <div class="activity-text">
          <div class="title">James Moore: 3 of 7 tasks completed</div>
          <div class="time">Caregiver: Kevin Tran · Est. completion 11:00 AM</div>
        </div>
        <div class="activity-status"><span class="badge badge-yellow">In Progress</span></div>
      </div>
      <div class="activity-item">
        <div class="activity-icon" style="background:#fde8e8;">⚠️</div>
        <div class="activity-text">
          <div class="title">Missed visit alert — Eleanor Davis</div>
          <div class="time">Scheduled 6:30 AM · No EVV check-in detected</div>
        </div>
        <div class="activity-status"><span class="badge badge-red">Alert</span></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ EVV ══════════════════════════════ -->
<div id="evv" class="page">
  <div class="section">
    <div class="evv-container">
      <div class="evv-logo">
        <div class="circle">🏥</div>
        <h2>EVV Sign-In Portal</h2>
        <p>Electronic Visit Verification — Compliant with 21st Century CURES Act</p>
      </div>

      <div class="card">
        <div class="clock-display">
          <div class="time" id="evvClock">--:--:--</div>
          <div class="date" id="evvDate">Loading…</div>
        </div>

        <div class="form-group" style="margin-bottom:1rem;">
          <label>Caregiver ID / Name</label>
          <input type="text" id="evvCaregiver" placeholder="Enter your name or ID" value="Maria Santos" />
        </div>
        <div class="form-group" style="margin-bottom:1rem;">
          <label>Patient</label>
          <select id="evvPatient">
            <option>Dorothy Williams</option>
            <option>Robert Chen</option>
            <option>James Moore</option>
            <option>Eleanor Davis</option>
            <option>Betty Thompson</option>
          </select>
        </div>

        <div class="evv-status" id="evvStatusPanel">
          <div class="row">
            <span class="key">Status</span>
            <span class="val" id="statusText">Not Clocked In</span>
          </div>
          <div class="row">
            <span class="key">Clock-In Time</span>
            <span class="val" id="clockInTime">—</span>
          </div>
          <div class="row">
            <span class="key">GPS Location</span>
            <span class="val" id="gpsLocation">Pending…</span>
          </div>
          <div class="row">
            <span class="key">Visit Duration</span>
            <span class="val" id="visitDuration">—</span>
          </div>
        </div>

        <div class="evv-actions">
          <button class="evv-action-btn clock-in" id="btnClockIn" onclick="evvClockIn()">
            <span class="btn-icon">▶️</span>
            Clock In
          </button>
          <button class="evv-action-btn clock-out" id="btnClockOut" onclick="evvClockOut()" disabled>
            <span class="btn-icon">⏹️</span>
            Clock Out
          </button>
        </div>
      </div>

      <!-- LOG -->
      <div class="evv-log">
        <div class="evv-log-header">
          📋 Today's Visit Log
          <span id="visitCount" style="background:rgba(255,255,255,.2);padding:.2rem .7rem;border-radius:10px;font-size:.8rem;">3 visits</span>
        </div>
        <div id="evvLogEntries">
          <div class="evv-log-entry">
            <div class="entry-info">
              <div class="caregiver">Kevin Tran</div>
              <div class="patient">James Moore</div>
            </div>
            <div class="entry-times">
              <div class="in">In: 7:30 AM</div>
              <div class="out">Out: 9:45 AM</div>
            </div>
          </div>
          <div class="evv-log-entry">
            <div class="entry-info">
              <div class="caregiver">Aisha Brown</div>
              <div class="patient">Robert Chen</div>
            </div>
            <div class="entry-times">
              <div class="in">In: 7:00 AM</div>
              <div class="out">Out: 8:30 AM</div>
            </div>
          </div>
          <div class="evv-log-entry">
            <div class="entry-info">
              <div class="caregiver">Maria Santos</div>
              <div class="patient">Dorothy Williams</div>
            </div>
            <div class="entry-times">
              <div class="in">In: 8:04 AM</div>
              <div class="out" id="currentOut" style="color:var(--warning);">Active ●</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════ CARE PLAN ══════════════════════════════ -->
<div id="careplan" class="page">
  <div class="section">
    <div class="section-header">
      <div>
        <h2 class="section-title">Care Plans</h2>
        <p class="section-sub">Access and manage patient care schedules</p>
      </div>
      <div class="actions">
        <button class="btn btn-outline" onclick="showToast('Feature: Add new patient','success')">+ New Patient</button>
        <button class="btn btn-primary" onclick="showToast('Report downloaded','success')">📥 Export</button>
      </div>
    </div>

    <div class="patient-tabs" id="patientTabs">
      <button class="patient-tab active" onclick="selectPatient(0, this)">Dorothy Williams</button>
      <button class="patient-tab" onclick="selectPatient(1, this)">Robert Chen</button>
      <button class="patient-tab" onclick="selectPatient(2, this)">James Moore</button>
      <button class="patient-tab" onclick="selectPatient(3, this)">Eleanor Davis</button>
    </div>

    <div class="card" id="carePlanContent">
      <!-- populated by JS -->
    </div>
  </div>
</div>

<!-- ══════════════════════════════ LOCATION ══════════════════════════════ -->
<div id="location" class="page">
  <div class="section">
    <div class="section-header">
      <div>
        <h2 class="section-title">Live Location Tracker</h2>
        <p class="section-sub">Real-time caregiver positions & visit status</p>
      </div>
      <div class="actions">
        <button class="btn btn-outline" onclick="refreshLocations()">🔄 Refresh</button>
        <button class="btn btn-primary" onclick="showToast('Alerts configured','success')">🔔 Set Alerts</button>
      </div>
    </div>

    <!-- MAP -->
    <div class="map-container">
      <div class="map-bg" id="mapBg">
        <!-- Pins -->
        <div class="map-pin pin-clocked-in" style="left:22%;top:35%;" onclick="showToast('Maria Santos · 8:04 AM · Dorothy Williams','success')">
          <div class="pin-dot"></div>
          <div class="pin-label">Maria S.</div>
        </div>
        <div class="map-pin pin-clocked-in" style="left:55%;top:25%;" onclick="showToast('Kevin Tran · 7:30 AM · James Moore','success')">
          <div class="pin-dot"></div>
          <div class="pin-label">Kevin T.</div>
        </div>
        <div class="map-pin pin-inactive" style="left:70%;top:55%;" onclick="showToast('Aisha Brown · Shift ended 8:30 AM','')">
          <div class="pin-dot"></div>
          <div class="pin-label">Aisha B.</div>
        </div>
        <div class="map-pin pin-active" style="left:38%;top:62%;" onclick="showToast('Linda Park · En route to Eleanor Davis','success')">
          <div class="pin-dot"></div>
          <div class="pin-label">Linda P.</div>
        </div>
        <div class="map-pin pin-clocked-in" style="left:80%;top:35%;" onclick="showToast('James O. · 9:00 AM · Betty Thompson','success')">
          <div class="pin-dot"></div>
          <div class="pin-label">James O.</div>
        </div>
      </div>

      <div class="map-legend">
        <div class="legend-item"><div class="legend-dot" style="background:#2d8a5e;"></div> On Visit</div>
        <div class="legend-item"><div class="legend-dot" style="background:var(--gold);"></div> En Route</div>
        <div class="legend-item"><div class="legend-dot" style="background:#6b7b79;"></div> Off Duty</div>
      </div>
    </div>

    <!-- CAREGIVER CARDS -->
    <h3 style="font-family:'Playfair Display',serif;font-size:1.3rem;margin-bottom:1rem;color:var(--teal-dark);">Caregiver Status</h3>
    <div class="caregiver-grid">
      <div class="caregiver-card">
        <div class="cg-avatar" style="background:linear-gradient(135deg,#2d8a5e,#1a6e46);">MS</div>
        <div class="cg-info">
          <div class="name">Maria Santos</div>
          <div class="status">🟢 On Visit — Dorothy Williams</div>
          <div class="location">📍 123 Maple St, Unit 4</div>
        </div>
        <div class="cg-time">
          <div class="hours">1h 52m</div>
          <div class="label">Active</div>
        </div>
      </div>
      <div class="caregiver-card">
        <div class="cg-avatar" style="background:linear-gradient(135deg,#2d8a5e,#1a6e46);">KT</div>
        <div class="cg-info">
          <div class="name">Kevin Tran</div>
          <div class="status">🟢 On Visit — James Moore</div>
          <div class="location">📍 456 Oak Ave</div>
        </div>
        <div class="cg-time">
          <div class="hours">2h 26m</div>
          <div class="label">Active</div>
        </div>
      </div>
      <div class="caregiver-card">
        <div class="cg-avatar" style="background:linear-gradient(135deg,var(--gold),#b8933e);">LP</div>
        <div class="cg-info">
          <div class="name">Linda Park</div>
          <div class="status">🟡 En Route — Eleanor Davis</div>
          <div class="location">📍 ETA: ~8 min</div>
        </div>
        <div class="cg-time">
          <div class="hours">—</div>
          <div class="label">Traveling</div>
        </div>
      </div>
      <div class="caregiver-card">
        <div class="cg-avatar" style="background:linear-gradient(135deg,#6b7b79,#4a5a58);">AB</div>
        <div class="cg-info">
          <div class="name">Aisha Brown</div>
          <div class="status">⚫ Shift Ended</div>
          <div class="location">📍 Last seen: Home base</div>
        </div>
        <div class="cg-time">
          <div class="hours">1h 30m</div>
          <div class="label">Today's total</div>
        </div>
      </div>
      <div class="caregiver-card">
        <div class="cg-avatar" style="background:linear-gradient(135deg,#2d8a5e,#1a6e46);">JO</div>
        <div class="cg-info">
          <div class="name">James Okafor</div>
          <div class="status">🟢 On Visit — Betty Thompson</div>
          <div class="location">📍 789 Pine Blvd</div>
        </div>
        <div class="cg-time">
          <div class="hours">56m</div>
          <div class="label">Active</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- FOOTER -->
<footer class="footer">
  <strong>CareFirst Home Health Services</strong> · EVV Compliant · HIPAA Compliant · &copy; 2026
</footer>

<script>
// ─── NAVIGATION ───
function showPage(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  // match nav button
  const buttons = { home: 0, evv: 1, careplan: 2, location: 3 };
  document.querySelectorAll('.nav-btn')[buttons[id]].classList.add('active');
}

// ─── TOAST ───
function showToast(msg, type='') {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = 'toast ' + type + ' show';
  setTimeout(() => t.classList.remove('show'), 3000);
}

// ─── CLOCK ───
let clockInTime = null, clockInTimestamp = null, durationInterval = null;
let clocked = false;

function updateClock() {
  const now = new Date();
  document.getElementById('evvClock').textContent = now.toLocaleTimeString();
  document.getElementById('evvDate').textContent = now.toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric',year:'numeric'});
  if (clocked) {
    const diff = Math.floor((Date.now() - clockInTimestamp) / 1000);
    const h = String(Math.floor(diff / 3600)).padStart(2,'0');
    const m = String(Math.floor((diff % 3600) / 60)).padStart(2,'0');
    const s = String(diff % 60).padStart(2,'0');
    document.getElementById('visitDuration').textContent = `${h}:${m}:${s}`;
  }
}
setInterval(updateClock, 1000);
updateClock();

function evvClockIn() {
  const caregiver = document.getElementById('evvCaregiver').value.trim() || 'Unknown';
  const patient = document.getElementById('evvPatient').value;
  if (!caregiver) { showToast('Please enter your name','error'); return; }

  clocked = true;
  clockInTimestamp = Date.now();
  const t = new Date().toLocaleTimeString();

  document.getElementById('statusText').textContent = '🟢 Clocked In';
  document.getElementById('statusText').style.color = 'var(--success)';
  document.getElementById('clockInTime').textContent = t;
  document.getElementById('btnClockIn').disabled = true;
  document.getElementById('btnClockOut').disabled = false;

  // GPS
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      pos => document.getElementById('gpsLocation').textContent = `${pos.coords.latitude.toFixed(4)}, ${pos.coords.longitude.toFixed(4)}`,
      () => document.getElementById('gpsLocation').textContent = 'GPS unavailable (simulated)'
    );
  } else {
    document.getElementById('gpsLocation').textContent = '42.3601° N, 71.0589° W (simulated)';
  }

  // Add log entry
  const log = document.getElementById('evvLogEntries');
  const entry = document.createElement('div');
  entry.className = 'evv-log-entry';
  entry.id = 'currentEntry';
  entry.innerHTML = `<div class="entry-info"><div class="caregiver">${caregiver}</div><div class="patient">${patient}</div></div>
  <div class="entry-times"><div class="in">In: ${t}</div><div class="out" style="color:var(--warning);">Active ●</div></div>`;
  log.insertBefore(entry, log.firstChild);

  const cnt = document.getElementById('visitCount');
  cnt.textContent = (parseInt(cnt.textContent) + 1) + ' visits';

  showToast(`✅ Clocked in — ${caregiver} → ${patient}`, 'success');
}

function evvClockOut() {
  const t = new Date().toLocaleTimeString();
  clocked = false;

  document.getElementById('statusText').textContent = '⛔ Clocked Out';
  document.getElementById('statusText').style.color = 'var(--danger)';
  document.getElementById('btnClockOut').disabled = true;
  document.getElementById('btnClockIn').disabled = false;

  const cur = document.getElementById('currentEntry');
  if (cur) cur.querySelector('.out').innerHTML = `<span class="out">Out: ${t}</span>`;

  showToast('🏁 Visit completed & EVV record saved', 'success');
}

// ─── CARE PLANS ───
const patients = [
  {
    name: 'Dorothy Williams', age: 78, dob: 'Mar 12, 1947', physician: 'Dr. Sarah Kim',
    diagnoses: 'CHF, Type 2 Diabetes, Hypertension',
    tasks: [
      { name: 'Blood pressure check', freq: 'Daily', done: true },
      { name: 'Assist with bathing & hygiene', freq: 'Daily', done: true },
      { name: 'Prepare low-sodium breakfast', freq: 'Daily', done: false },
      { name: 'Range-of-motion exercises (15 min)', freq: 'Daily', done: false },
      { name: 'Check for edema in lower extremities', freq: 'Daily', done: true },
      { name: 'Escort to front porch (fresh air)', freq: 'Daily', done: false },
    ],
    meds: [
      { name: 'Lisinopril', dose: '10mg', schedule: '8:00 AM', route: 'Oral', notes: 'Take with food' },
      { name: 'Metformin', dose: '500mg', schedule: '8:00 AM, 6:00 PM', route: 'Oral', notes: 'With meals' },
      { name: 'Furosemide', dose: '40mg', schedule: '9:00 AM', route: 'Oral', notes: 'Monitor urine output' },
    ],
    vitals: [
      { icon:'❤️', val:'128/82', label:'Blood Pressure' },
      { icon:'🫀', val:'72 bpm', label:'Heart Rate' },
      { icon:'🌡️', val:'98.4°F', label:'Temperature' },
      { icon:'⚖️', val:'162 lbs', label:'Weight' },
    ]
  },
  {
    name: 'Robert Chen', age: 82, dob: 'Jun 5, 1943', physician: 'Dr. Mark Patel',
    diagnoses: 'COPD, Parkinson\'s (early stage)',
    tasks: [
      { name: 'Nebulizer treatment', freq: 'Twice daily', done: true },
      { name: 'Assist with morning routine', freq: 'Daily', done: true },
      { name: 'Fall prevention safety check', freq: 'Daily', done: true },
      { name: 'Gentle stretching routine', freq: '3x/week', done: false },
      { name: 'Meal prep & feeding assistance', freq: 'Daily', done: false },
    ],
    meds: [
      { name: 'Albuterol (inhaler)', dose: '90mcg', schedule: 'PRN', route: 'Inhalation', notes: 'Max 4x/day' },
      { name: 'Carbidopa-Levodopa', dose: '25-100mg', schedule: '7 AM, 12 PM, 5 PM', route: 'Oral', notes: '' },
    ],
    vitals: [
      { icon:'🫁', val:'91%', label:'O2 Sat' },
      { icon:'❤️', val:'115/70', label:'Blood Pressure' },
      { icon:'🫀', val:'68 bpm', label:'Heart Rate' },
      { icon:'🌡️', val:'98.1°F', label:'Temperature' },
    ]
  },
  {
    name: 'James Moore', age: 75, dob: 'Sep 20, 1950', physician: 'Dr. Emily Torres',
    diagnoses: 'Stroke (post, mild hemiplegia), Dysphagia',
    tasks: [
      { name: 'Speech exercise program (30 min)', freq: 'Daily', done: true },
      { name: 'Left-arm mobility exercises', freq: 'Daily', done: true },
      { name: 'Thickened liquid preparation', freq: '3x daily meals', done: true },
      { name: 'Ambulation assistance (hallway)', freq: 'Twice daily', done: false },
      { name: 'Skin integrity check', freq: 'Daily', done: false },
      { name: 'Emotional support & engagement', freq: 'Daily', done: false },
      { name: 'Bowel/bladder log update', freq: 'Daily', done: false },
    ],
    meds: [
      { name: 'Aspirin', dose: '81mg', schedule: '9:00 AM', route: 'Oral', notes: 'With food' },
      { name: 'Atorvastatin', dose: '40mg', schedule: '9:00 PM', route: 'Oral', notes: '' },
    ],
    vitals: [
      { icon:'❤️', val:'122/76', label:'Blood Pressure' },
      { icon:'🫀', val:'74 bpm', label:'Heart Rate' },
      { icon:'🌡️', val:'98.7°F', label:'Temperature' },
      { icon:'⚖️', val:'178 lbs', label:'Weight' },
    ]
  },
  {
    name: 'Eleanor Davis', age: 88, dob: 'Jan 14, 1938', physician: 'Dr. Alan Nguyen',
    diagnoses: 'Dementia (moderate), Osteoporosis, Anxiety',
    tasks: [
      { name: 'Reality orientation (morning)', freq: 'Daily', done: false },
      { name: 'Medication administration', freq: 'Daily', done: false },
      { name: 'Supervised bathing & grooming', freq: 'Daily', done: false },
      { name: 'Cognitive activity (puzzle/music)', freq: 'Daily', done: false },
      { name: 'Fluid intake monitoring (48 oz)', freq: 'Daily', done: false },
    ],
    meds: [
      { name: 'Donepezil', dose: '10mg', schedule: '9:00 PM', route: 'Oral', notes: '' },
      { name: 'Lorazepam', dose: '0.5mg', schedule: 'PRN anxiety', route: 'Oral', notes: 'Use sparingly' },
      { name: 'Alendronate', dose: '70mg', schedule: 'Weekly Monday', route: 'Oral', notes: '30 min before food' },
    ],
    vitals: [
      { icon:'❤️', val:'134/80', label:'Blood Pressure' },
      { icon:'🫀', val:'78 bpm', label:'Heart Rate' },
      { icon:'🌡️', val:'97.9°F', label:'Temperature' },
    ]
  }
];

let currentPatient = 0;

function selectPatient(idx, btn) {
  currentPatient = idx;
  document.querySelectorAll('.patient-tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  renderCarePlan();
}

function renderCarePlan() {
  const p = patients[currentPatient];
  const initials = p.name.split(' ').map(x=>x[0]).join('');
  const doneCount = p.tasks.filter(t=>t.done).length;

  const vitalsHtml = p.vitals.map(v => `
    <div class="vital-box">
      <div class="vital-icon">${v.icon}</div>
      <div class="vital-val">${v.val}</div>
      <div class="vital-label">${v.label}</div>
    </div>`).join('');

  const tasksHtml = p.tasks.map((t, i) => `
    <div class="task-item ${t.done ? 'completed' : ''}" onclick="toggleTask(${i})" id="task_${i}">
      <div class="task-check">${t.done ? '✓' : ''}</div>
      <span class="task-name" style="${t.done ? 'text-decoration:line-through' : ''}">${t.name}</span>
      <span class="task-freq">${t.freq}</span>
    </div>`).join('');

  const medsHtml = p.meds.map(m => `
    <tr>
      <td><strong>${m.name}</strong></td>
      <td>${m.dose}</td>
      <td>${m.schedule}</td>
      <td>${m.route}</td>
      <td>${m.notes || '—'}</td>
    </tr>`).join('');

  document.getElementById('carePlanContent').innerHTML = `
    <div class="care-plan-header">
      <div class="patient-avatar">${initials}</div>
      <div class="patient-info">
        <h3>${p.name}</h3>
        <div class="meta">
          <span>Age: ${p.age}</span>
          <span>DOB: ${p.dob}</span>
          <span>Physician: ${p.physician}</span>
        </div>
        <div style="margin-top:.4rem;">
          <span class="badge badge-blue">${p.diagnoses}</span>
        </div>
      </div>
      <button class="btn btn-outline" style="margin-left:auto" onclick="showToast('Care plan printed','success')">🖨️ Print</button>
    </div>

    <div class="tabs" id="cpTabs">
      <button class="tab active" onclick="switchCpTab(0,this)">📋 Daily Tasks (${doneCount}/${p.tasks.length})</button>
      <button class="tab" onclick="switchCpTab(1,this)">💊 Medications</button>
      <button class="tab" onclick="switchCpTab(2,this)">🩺 Vitals</button>
    </div>

    <div class="tab-content active" id="cpTab0">
      <div class="tasks-grid">${tasksHtml}</div>
      <div style="margin-top:1rem;display:flex;gap:.7rem;flex-wrap:wrap;">
        <button class="btn btn-success" onclick="markAllDone()">✅ Mark All Done</button>
        <button class="btn btn-outline" onclick="showToast('Task note saved','success')">📝 Add Note</button>
      </div>
    </div>

    <div class="tab-content" id="cpTab1">
      <div style="overflow-x:auto;">
        <table class="med-table">
          <thead><tr><th>Medication</th><th>Dose</th><th>Schedule</th><th>Route</th><th>Notes</th></tr></thead>
          <tbody>${medsHtml}</tbody>
        </table>
      </div>
      <div style="margin-top:1rem;">
        <button class="btn btn-primary" onclick="showToast('Medication administered & logged','success')">💊 Record Administration</button>
      </div>
    </div>

    <div class="tab-content" id="cpTab2">
      <div class="vitals-grid">${vitalsHtml}</div>
      <hr class="divider">
      <div class="form-grid" style="margin-bottom:1rem;">
        <div class="form-group">
          <label>Blood Pressure</label>
          <input type="text" placeholder="e.g. 120/80">
        </div>
        <div class="form-group">
          <label>Heart Rate (bpm)</label>
          <input type="number" placeholder="e.g. 72">
        </div>
        <div class="form-group">
          <label>Temperature (°F)</label>
          <input type="number" placeholder="e.g. 98.6">
        </div>
        <div class="form-group">
          <label>O2 Saturation (%)</label>
          <input type="number" placeholder="e.g. 97">
        </div>
      </div>
      <button class="btn btn-primary" onclick="showToast('Vitals recorded successfully','success')">💾 Save Vitals</button>
    </div>
  `;
}

function switchCpTab(idx, btn) {
  document.querySelectorAll('#cpTabs .tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.tab-content').forEach((tc, i) => {
    tc.classList.toggle('active', i === idx);
  });
}

function toggleTask(idx) {
  patients[currentPatient].tasks[idx].done = !patients[currentPatient].tasks[idx].done;
  renderCarePlan();
}

function markAllDone() {
  patients[currentPatient].tasks.forEach(t => t.done = true);
  renderCarePlan();
  showToast('All tasks marked complete ✅', 'success');
}

// LOCATION REFRESH
function refreshLocations() {
  showToast('📍 Locations refreshed — all caregivers updated','success');
}

// Init care plan
renderCarePlan();
</script>
</body>
</html>
