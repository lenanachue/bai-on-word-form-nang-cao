<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Word Forms – Phân Tích & Bài Tập | English Practice</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Playfair+Display:wght@700;800&display=swap');

  :root {
    --cream:       #fffbf0;
    --parchment:   #fdf3d0;
    --amber:       #f5a623;
    --amber-dark:  #c47d00;
    --amber-light: #ffeaa0;
    --amber-pale:  #fff8dc;
    --brown:       #5c3d1e;
    --brown-mid:   #7a5230;
    --brown-light: #b07d4a;
    --ink:         #2c1f0e;
    --ink-mid:     #4a3520;
    --border:      #e8d090;
    --green:       #2d7d46;
    --green-light: #d4f4dd;
    --red:         #c0392b;
    --red-light:   #fde8e6;
    --blue:        #1a5fa8;
    --blue-light:  #dbeafe;
    --pink:        #9b2c8a;
    --pink-light:  #fce7f3;
    --white:       #ffffff;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--cream);
    color: var(--ink);
    min-height: 100vh;
    background-image:
      radial-gradient(circle at 10% 20%, rgba(245,166,35,0.06) 0%, transparent 50%),
      radial-gradient(circle at 90% 80%, rgba(245,166,35,0.06) 0%, transparent 50%);
  }

  /* ─── HERO ─── */
  .hero {
    background: linear-gradient(135deg, #5c3d1e 0%, #8b5e2e 40%, #c47d00 100%);
    padding: 52px 24px 90px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute; inset: 0;
    background-image: repeating-linear-gradient(
      45deg,
      transparent,
      transparent 30px,
      rgba(255,255,255,.03) 30px,
      rgba(255,255,255,.03) 60px
    );
  }
  .hero::after {
    content: '';
    position: absolute;
    bottom: -2px; left: 0; right: 0; height: 56px;
    background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1440 56'%3E%3Cpath fill='%23fffbf0' d='M0,30 C360,0 720,56 1080,20 C1260,0 1380,30 1440,18 L1440,56 L0,56 Z'/%3E%3C/svg%3E") center/cover no-repeat;
  }

  /* floating books */
  .hero-deco {
    position: absolute; font-size: 2rem; opacity: .18;
    animation: floatBook 6s ease-in-out infinite;
    pointer-events: none;
  }
  .hero-deco:nth-child(1) { left: 5%;  top: 15%; animation-delay: 0s; }
  .hero-deco:nth-child(2) { left: 90%; top: 20%; animation-delay: 1.5s; font-size: 1.5rem; }
  .hero-deco:nth-child(3) { left: 15%; top: 65%; animation-delay: 3s; font-size: 1.2rem; }
  .hero-deco:nth-child(4) { left: 80%; top: 60%; animation-delay: 0.8s; }
  .hero-deco:nth-child(5) { left: 50%; top: 10%; animation-delay: 2.2s; font-size: 1.6rem; }
  @keyframes floatBook {
    0%, 100% { transform: translateY(0) rotate(-3deg); }
    50% { transform: translateY(-12px) rotate(3deg); }
  }

  .hero-badge {
    display: inline-block;
    background: rgba(255,255,255,.15);
    color: #ffe9a0;
    font-size: .78rem; font-weight: 800; letter-spacing: .14em; text-transform: uppercase;
    padding: 5px 16px; border-radius: 20px;
    border: 1px solid rgba(255,255,255,.25);
    margin-bottom: 20px;
  }
  .hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2rem, 5vw, 3rem);
    color: #fff; font-weight: 800; line-height: 1.2;
    text-shadow: 0 2px 14px rgba(0,0,0,.3);
    margin-bottom: 10px;
  }
  .hero h1 span { color: var(--amber-light); }
  .hero p { color: #fde9b8; font-size: 1rem; max-width: 520px; margin: 0 auto 28px; line-height: 1.7; }
  .hero-icons { font-size: 2.4rem; letter-spacing: 10px; }

  /* ─── NAV ─── */
  .nav-wrap {
    background: var(--white);
    border-bottom: 2px solid var(--border);
    position: sticky; top: 0; z-index: 99;
    box-shadow: 0 2px 8px rgba(92,61,30,.08);
  }
  .nav-pills {
    display: flex; gap: 6px; overflow-x: auto;
    padding: 10px 20px; max-width: 1100px; margin: 0 auto;
    scrollbar-width: none;
  }
  .nav-pills::-webkit-scrollbar { display: none; }
  .nav-pill {
    flex-shrink: 0; padding: 6px 16px;
    border-radius: 20px; font-size: .82rem; font-weight: 800;
    cursor: pointer; border: 2px solid var(--border);
    background: var(--cream); color: var(--brown-mid);
    transition: all .2s; text-decoration: none; display: inline-block;
  }
  .nav-pill:hover, .nav-pill.active {
    background: var(--amber-dark); color: #fff; border-color: var(--amber-dark);
  }

  /* ─── LAYOUT ─── */
  .main { max-width: 980px; margin: 0 auto; padding: 40px 20px 80px; }

  .section-title {
    display: flex; align-items: center; gap: 12px;
    font-size: 1.45rem; font-weight: 900; color: var(--brown);
    margin: 52px 0 24px; padding-bottom: 10px;
    border-bottom: 3px solid var(--amber);
  }
  .section-title .icon { font-size: 1.8rem; }

  /* ─── WORD FORM DIAGRAM ─── */
  .diagram-container {
    background: var(--white);
    border: 2px solid var(--border);
    border-radius: 20px;
    padding: 32px 24px;
    box-shadow: 0 4px 24px rgba(92,61,30,.08);
    margin-bottom: 32px;
  }

  .wf-tabs {
    display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 24px;
  }
  .wf-tab {
    padding: 8px 20px; border-radius: 20px;
    font-size: .85rem; font-weight: 800; cursor: pointer;
    border: 2px solid var(--border);
    background: var(--cream); color: var(--brown-mid);
    transition: all .2s;
  }
  .wf-tab.active { background: var(--amber); color: var(--brown); border-color: var(--amber); }
  .wf-tab:hover:not(.active) { border-color: var(--amber); color: var(--amber-dark); }

  .wf-panel { display: none; }
  .wf-panel.active { display: block; }

  .wf-center {
    text-align: center; margin-bottom: 28px;
  }
  .root-word {
    display: inline-block;
    background: linear-gradient(135deg, var(--brown), var(--brown-light));
    color: #fff; font-size: 1.4rem; font-weight: 900;
    padding: 14px 40px; border-radius: 50px;
    box-shadow: 0 4px 18px rgba(92,61,30,.25);
    letter-spacing: .06em;
    font-family: 'Playfair Display', serif;
  }
  .wf-arrow {
    text-align: center; color: var(--amber-dark); font-size: 1.6rem;
    font-weight: 900; margin: 8px 0;
  }
  .wf-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
    gap: 14px;
  }
  .wf-card {
    border-radius: 14px; padding: 18px 16px; text-align: center;
    cursor: pointer; transition: transform .15s, box-shadow .15s;
    position: relative;
  }
  .wf-card:hover { transform: translateY(-3px); box-shadow: 0 8px 24px rgba(0,0,0,.12); }
  .wf-card.noun   { background: linear-gradient(135deg,#dbeafe,#bfdbfe); border: 2px solid #93c5fd; }
  .wf-card.verb   { background: linear-gradient(135deg,#dcfce7,#bbf7d0); border: 2px solid #86efac; }
  .wf-card.adj    { background: linear-gradient(135deg,#fef3c7,#fde68a); border: 2px solid #fcd34d; }
  .wf-card.adv    { background: linear-gradient(135deg,#fce7f3,#fbcfe8); border: 2px solid #f9a8d4; }
  .wf-pos-label {
    font-size: .72rem; font-weight: 900; letter-spacing: .14em;
    text-transform: uppercase; margin-bottom: 10px; opacity: .7;
  }
  .wf-card.noun .wf-pos-label { color: #1d4ed8; }
  .wf-card.verb .wf-pos-label { color: #166534; }
  .wf-card.adj  .wf-pos-label { color: #92400e; }
  .wf-card.adv  .wf-pos-label { color: #9d174d; }

  .wf-word {
    font-size: 1.1rem; font-weight: 900; font-family: 'Playfair Display', serif;
    color: var(--ink); margin-bottom: 4px;
  }
  .wf-meaning { font-size: .78rem; color: var(--ink-mid); opacity: .85; }
  .wf-suffix-tag {
    display: inline-block; font-size: .72rem; font-weight: 800;
    font-family: monospace; padding: 2px 8px; border-radius: 8px; margin-top: 6px;
  }
  .wf-card.noun .wf-suffix-tag { background: #1d4ed8; color: #fff; }
  .wf-card.verb .wf-suffix-tag { background: #166534; color: #fff; }
  .wf-card.adj  .wf-suffix-tag { background: #92400e; color: #fff; }
  .wf-card.adv  .wf-suffix-tag { background: #9d174d; color: #fff; }

  /* tooltip popup */
  .wf-tooltip {
    display: none; position: fixed; z-index: 200;
    background: var(--brown); color: #fff;
    padding: 10px 16px; border-radius: 12px;
    font-size: .82rem; line-height: 1.6; max-width: 220px;
    box-shadow: 0 6px 20px rgba(0,0,0,.25);
    pointer-events: none;
  }

  /* summary suffix table */
  .suffix-ref {
    background: var(--parchment);
    border: 1.5px solid var(--border);
    border-radius: 14px; padding: 20px 20px 16px;
    margin-top: 20px;
  }
  .suffix-ref h4 {
    font-size: .9rem; font-weight: 900; color: var(--brown);
    margin-bottom: 14px; display: flex; align-items: center; gap: 8px;
  }
  .suffix-chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .suffix-chip {
    display: flex; align-items: center; gap: 6px;
    background: var(--white); border: 1.5px solid var(--border);
    border-radius: 20px; padding: 5px 14px;
    font-size: .8rem; font-weight: 700;
  }
  .chip-pos {
    font-size: .68rem; font-weight: 900; letter-spacing: .08em;
    text-transform: uppercase; padding: 2px 7px; border-radius: 8px;
  }
  .chip-n { background: #dbeafe; color: #1d4ed8; }
  .chip-v { background: #dcfce7; color: #166534; }
  .chip-a { background: #fef3c7; color: #92400e; }
  .chip-d { background: #fce7f3; color: #9d174d; }
  .chip-suffix { font-family: monospace; color: var(--red); font-weight: 900; }

  /* ─── ANALYSIS SECTION ─── */
  .analysis-intro {
    background: linear-gradient(135deg, #fff8dc, #ffeaa0);
    border: 2px solid var(--amber);
    border-radius: 16px; padding: 20px 24px; margin-bottom: 28px;
  }
  .analysis-intro h3 { font-size: 1rem; font-weight: 900; color: var(--amber-dark); margin-bottom: 8px; }
  .analysis-intro p { font-size: .9rem; color: var(--ink-mid); line-height: 1.7; }

  .analysis-table-wrap {
    background: var(--white); border-radius: 16px;
    border: 1.5px solid var(--border);
    overflow: hidden;
    box-shadow: 0 4px 16px rgba(92,61,30,.06);
    margin-bottom: 32px;
  }
  .analysis-table {
    width: 100%; border-collapse: collapse; font-size: .88rem;
  }
  .analysis-table thead th {
    background: linear-gradient(90deg, var(--brown), var(--brown-light));
    color: #fff; padding: 12px 14px; text-align: left;
    font-weight: 800; font-size: .82rem; letter-spacing: .04em;
  }
  .analysis-table tbody tr:nth-child(even) td { background: var(--amber-pale); }
  .analysis-table tbody tr:hover td { background: #fff3cc; }
  .analysis-table td {
    padding: 11px 14px; border-bottom: 1px solid var(--border);
    vertical-align: top; line-height: 1.6;
  }
  .td-num {
    font-weight: 900; color: var(--amber-dark);
    font-family: 'Playfair Display', serif; width: 36px;
  }
  .td-sentence { color: var(--ink); font-weight: 600; }
  .td-sentence .blank { color: var(--red); font-weight: 900; }
  .td-root {
    font-family: monospace; font-weight: 900; font-size: .85rem;
    color: var(--brown); background: var(--parchment);
    padding: 2px 8px; border-radius: 6px; display: inline-block;
  }
  .td-pos-needed {
    font-size: .8rem; font-weight: 800; padding: 3px 10px; border-radius: 10px;
    display: inline-block;
  }
  .pos-n  { background: var(--blue-light);  color: var(--blue); }
  .pos-v  { background: var(--green-light); color: var(--green); }
  .pos-a  { background: #fef3c7; color: #92400e; }
  .pos-adv{ background: var(--pink-light);  color: var(--pink); }
  .td-clue { font-size: .8rem; color: var(--ink-mid); font-style: italic; }
  .td-hint {
    font-size: .78rem; color: var(--brown-mid);
    cursor: pointer; text-decoration: underline dotted;
  }
  .hint-revealed { font-weight: 800; color: var(--green); cursor: default; text-decoration: none; }

  /* ─── EXERCISE SECTION ─── */
  .exercise-header {
    background: linear-gradient(135deg, var(--brown), var(--brown-light));
    color: #fff; border-radius: 14px 14px 0 0;
    padding: 18px 24px; display: flex; align-items: center; gap: 10px;
  }
  .exercise-header h3 { font-size: 1.1rem; font-weight: 900; }
  .exercise-body {
    background: var(--white); border: 1.5px solid var(--border);
    border-top: none; border-radius: 0 0 14px 14px;
    padding: 28px; margin-bottom: 28px;
  }

  .ex-item {
    display: flex; gap: 12px; margin-bottom: 22px;
    align-items: flex-start;
  }
  .ex-num {
    min-width: 32px; height: 32px; border-radius: 50%;
    background: var(--amber); color: var(--brown);
    display: flex; align-items: center; justify-content: center;
    font-size: .85rem; font-weight: 900; flex-shrink: 0; margin-top: 4px;
  }
  .ex-content { flex: 1; }
  .ex-sentence-row {
    display: flex; align-items: center; flex-wrap: wrap; gap: 4px;
    font-size: .95rem; font-weight: 600; color: var(--ink);
    line-height: 1.8; margin-bottom: 6px;
  }
  .ex-input {
    border: none; border-bottom: 2px solid var(--amber);
    background: transparent; font-family: 'Nunito', sans-serif;
    font-size: .95rem; font-weight: 800; color: var(--brown);
    width: 130px; text-align: center; outline: none;
    padding: 2px 4px; transition: border-color .2s;
  }
  .ex-input:focus { border-color: var(--amber-dark); }
  .ex-input.correct { border-color: var(--green); color: var(--green); background: var(--green-light); border-bottom-width: 2px; border-radius: 4px; }
  .ex-input.wrong   { border-color: var(--red); color: var(--red); background: var(--red-light); border-bottom-width: 2px; border-radius: 4px; }
  .ex-hint-word {
    font-size: .8rem; color: var(--brown-mid); font-weight: 700;
    background: var(--parchment); padding: 2px 8px; border-radius: 8px;
  }
  .ex-feedback-row {
    font-size: .82rem; font-weight: 700; margin-top: 4px;
    padding: 4px 10px; border-radius: 8px; display: none;
  }
  .ex-feedback-row.ok  { display: block; background: var(--green-light); color: var(--green); }
  .ex-feedback-row.err { display: block; background: var(--red-light);   color: var(--red); }

  .submit-btn {
    background: linear-gradient(135deg, var(--amber-dark), var(--amber));
    color: var(--brown); border: none; border-radius: 24px;
    padding: 13px 32px; font-size: 1rem; font-weight: 900;
    cursor: pointer; transition: all .2s; margin-top: 8px;
    display: inline-flex; align-items: center; gap: 10px;
    box-shadow: 0 4px 16px rgba(196,125,0,.3);
    font-family: 'Nunito', sans-serif;
  }
  .submit-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 22px rgba(196,125,0,.4); }
  .submit-btn:active { transform: translateY(0); }

  .reset-btn {
    background: var(--white); color: var(--brown-mid);
    border: 2px solid var(--border); border-radius: 24px;
    padding: 11px 26px; font-size: .9rem; font-weight: 800;
    cursor: pointer; transition: all .2s; margin-top: 8px; margin-left: 10px;
    font-family: 'Nunito', sans-serif;
  }
  .reset-btn:hover { border-color: var(--amber); color: var(--amber-dark); }

  /* score card */
  .score-card {
    background: linear-gradient(135deg, var(--brown), var(--brown-light));
    border-radius: 18px; padding: 28px 24px; text-align: center;
    color: #fff; margin-top: 20px; display: none;
  }
  .score-big { font-size: 2.6rem; font-weight: 900; font-family: 'Playfair Display', serif; }
  .score-label { opacity: .8; font-size: .9rem; margin-top: 4px; }
  .score-msg { font-size: 1rem; font-weight: 800; margin-top: 14px; }
  .score-bar-outer {
    background: rgba(255,255,255,.2); border-radius: 20px;
    height: 10px; margin: 14px 0 0; overflow: hidden;
  }
  .score-bar-fill {
    height: 100%; border-radius: 20px;
    background: var(--amber-light);
    transition: width 1s ease;
  }

  /* ─── ANSWER KEY ─── */
  .key-btn {
    display: inline-flex; align-items: center; gap: 8px;
    background: var(--white); border: 2px solid var(--border);
    color: var(--brown-mid); border-radius: 20px;
    padding: 8px 20px; font-size: .85rem; font-weight: 800;
    cursor: pointer; transition: all .2s; margin-top: 16px;
    font-family: 'Nunito', sans-serif;
  }
  .key-btn:hover { border-color: var(--amber); color: var(--amber-dark); }

  .key-panel {
    display: none;
    background: var(--parchment); border: 1.5px solid var(--border);
    border-radius: 14px; padding: 20px 24px; margin-top: 16px;
  }
  .key-panel.open { display: block; }
  .key-grid {
    display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 8px; margin-top: 12px;
  }
  .key-item {
    display: flex; gap: 8px; align-items: baseline;
    font-size: .85rem;
  }
  .key-n { font-weight: 900; color: var(--amber-dark); min-width: 24px; }
  .key-ans { font-weight: 800; color: var(--green); font-family: monospace; }

  /* ─── FOOTER ─── */
  .footer {
    background: var(--brown); color: #fde9b8;
    text-align: center; padding: 32px 20px; font-size: .88rem;
  }
  .footer-icons { font-size: 1.8rem; letter-spacing: 8px; margin-bottom: 10px; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 640px) {
    .wf-grid { grid-template-columns: 1fr 1fr; }
    .analysis-table th:nth-child(4),
    .analysis-table td:nth-child(4) { display: none; }
    .exercise-body { padding: 16px; }
    .key-grid { grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>

<!-- TOOLTIP -->
<div class="wf-tooltip" id="wf-tooltip"></div>

<!-- ═══ HERO ═══ -->
<header class="hero">
  <div class="hero-deco">📚</div>
  <div class="hero-deco">✏️</div>
  <div class="hero-deco">📖</div>
  <div class="hero-deco">🖊️</div>
  <div class="hero-deco">📝</div>
  <div style="position:relative;z-index:2">
    <div class="hero-badge">✏️ English Grammar – Word Forms</div>
    <h1>Phân Tích &amp; Luyện Tập<br><span>Word Forms</span></h1>
    <p>Ôn tập sơ đồ từ loại, phân tích từng câu, rồi điền đúng dạng từ vào chỗ trống.</p>
    <div class="hero-icons">📚 📖 ✏️ 🖊️ 📝</div>
  </div>
</header>

<!-- ═══ NAV ═══ -->
<nav class="nav-wrap">
  <div class="nav-pills">
    <a class="nav-pill" href="#so-do">📊 Sơ Đồ Từ Loại</a>
    <a class="nav-pill" href="#phan-tich">🔍 Phân Tích</a>
    <a class="nav-pill" href="#bai-tap">✏️ Làm Bài</a>
  </div>
</nav>

<!-- ═══ MAIN ═══ -->
<main class="main">

  <!-- ════ PHẦN 1: SƠ ĐỒ ════ -->
  <section id="so-do">
    <div class="section-title"><span class="icon">📊</span> Phần 1 – Sơ Đồ Từ Loại (Word Family)</div>

    <div class="diagram-container">
      <p style="font-size:.9rem;color:var(--ink-mid);margin-bottom:20px;line-height:1.7;">
        Nhấn vào từng tab để xem họ từ của mỗi từ gốc trong bài. Nhấn vào thẻ từ để xem ví dụ.
      </p>

      <!-- TABS -->
      <div class="wf-tabs" id="wf-tabs">
        <button class="wf-tab active" data-tab="friend">FRIEND</button>
        <button class="wf-tab" data-tab="humor">HUMOR</button>
        <button class="wf-tab" data-tab="extreme">EXTREME</button>
        <button class="wf-tab" data-tab="peace">PEACE</button>
        <button class="wf-tab" data-tab="social">SOCIAL</button>
        <button class="wf-tab" data-tab="differ">DIFFER</button>
        <button class="wf-tab" data-tab="luck">LUCK</button>
        <button class="wf-tab" data-tab="ease">EASE</button>
        <button class="wf-tab" data-tab="reserve">RESERVE</button>
        <button class="wf-tab" data-tab="orphan">ORPHAN</button>
        <button class="wf-tab" data-tab="general">GENERAL</button>
      </div>

      <!-- PANELS -->
      <div id="wf-panels">

        <!-- FRIEND -->
        <div class="wf-panel active" id="panel-friend">
          <div class="wf-center"><div class="root-word">FRIEND</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card noun" data-ex="She is a good friend of mine. (Cô ấy là bạn tốt của tôi.)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">friend</div>
              <div class="wf-meaning">bạn bè (gốc)</div>
            </div>
            <div class="wf-card adj" data-ex="Vietnamese people are very warm and friendly. (Người VN rất thân thiện.)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">friendly</div>
              <div class="wf-meaning">thân thiện</div>
              <div class="wf-suffix-tag">+ -ly</div>
            </div>
            <div class="wf-card noun" data-ex="Their friendship lasted 20 years. (Tình bạn kéo dài 20 năm.)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">friendship</div>
              <div class="wf-meaning">tình bạn</div>
              <div class="wf-suffix-tag">+ -ship</div>
            </div>
            <div class="wf-card adv" data-ex="She smiled at me in a friendly way. (→ dùng 'in a friendly way')">
              <div class="wf-pos-label">Note ⚠️</div>
              <div class="wf-word">in a friendly way</div>
              <div class="wf-meaning">không có 'friendlily'</div>
            </div>
          </div>
        </div>

        <!-- HUMOR -->
        <div class="wf-panel" id="panel-humor">
          <div class="wf-center"><div class="root-word">HUMOR / HUMOUR</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card noun" data-ex="He has a great sense of humor. (Anh ấy có khiếu hài hước.)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">humor / humour</div>
              <div class="wf-meaning">sự hài hước (gốc)</div>
            </div>
            <div class="wf-card adj" data-ex="She is a humorous writer. (Cô ấy là nhà văn hài hước.)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">humorous</div>
              <div class="wf-meaning">hài hước (tính từ)</div>
              <div class="wf-suffix-tag">+ -ous</div>
            </div>
            <div class="wf-card adv" data-ex="He spoke humorously about his mistakes.">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">humorously</div>
              <div class="wf-meaning">một cách hài hước</div>
              <div class="wf-suffix-tag">+ -ously</div>
            </div>
            <div class="wf-card noun" data-ex="He has a sense of humour. → humour = danh từ, dùng sau 'sense of'">
              <div class="wf-pos-label">Key phrase 💡</div>
              <div class="wf-word">sense of humor</div>
              <div class="wf-meaning">khiếu hài hước</div>
            </div>
          </div>
        </div>

        <!-- EXTREME -->
        <div class="wf-panel" id="panel-extreme">
          <div class="wf-center"><div class="root-word">EXTREME</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card adj" data-ex="The weather is extreme. (Thời tiết khắc nghiệt.) – tính từ gốc.">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">extreme</div>
              <div class="wf-meaning">cực độ, mạnh mẽ (gốc)</div>
            </div>
            <div class="wf-card adv" data-ex="I'm extremely sorry for coming late. (Tôi rất lấy làm tiếc...)">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">extremely</div>
              <div class="wf-meaning">vô cùng, cực kỳ</div>
              <div class="wf-suffix-tag">+ -ly</div>
            </div>
            <div class="wf-card noun" data-ex="They went to extremes to fix the problem.">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">extremity</div>
              <div class="wf-meaning">mức độ cực đoan</div>
              <div class="wf-suffix-tag">+ -ity</div>
            </div>
          </div>
        </div>

        <!-- PEACE -->
        <div class="wf-panel" id="panel-peace">
          <div class="wf-center"><div class="root-word">PEACE / PEACEFUL</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card noun" data-ex="We need peace in the world. (Chúng ta cần hòa bình.)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">peace</div>
              <div class="wf-meaning">hòa bình, sự bình yên</div>
            </div>
            <div class="wf-card adj" data-ex="The countryside is very peaceful. (Vùng nông thôn rất bình yên.)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">peaceful</div>
              <div class="wf-meaning">yên bình, thanh thản</div>
              <div class="wf-suffix-tag">+ -ful</div>
            </div>
            <div class="wf-card adv" data-ex="She sat peacefully by the river.">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">peacefully</div>
              <div class="wf-meaning">một cách yên bình</div>
              <div class="wf-suffix-tag">+ -fully</div>
            </div>
            <div class="wf-card noun" data-ex="I love the peacefulness of the summer evenings. (Tôi yêu sự bình yên của buổi tối mùa hè.)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">peacefulness</div>
              <div class="wf-meaning">sự bình yên (trừu tượng)</div>
              <div class="wf-suffix-tag">+ -fulness</div>
            </div>
          </div>
        </div>

        <!-- SOCIAL -->
        <div class="wf-panel" id="panel-social">
          <div class="wf-center"><div class="root-word">SOCIAL / SOCIETY</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card adj" data-ex="Bao is very sociable and friendly. (tính từ = hòa đồng)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">sociable</div>
              <div class="wf-meaning">hòa đồng, thích giao tiếp</div>
              <div class="wf-suffix-tag">soci- + -able</div>
            </div>
            <div class="wf-card adj" data-ex="He does social work. (adj: thuộc về xã hội)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">social</div>
              <div class="wf-meaning">thuộc về xã hội</div>
            </div>
            <div class="wf-card noun" data-ex="He is a philanthropist / a social man. (người sống có trách nhiệm xã hội)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">society</div>
              <div class="wf-meaning">xã hội</div>
              <div class="wf-suffix-tag">+ -ety</div>
            </div>
            <div class="wf-card adv" data-ex="She is socially active. (Cô ấy tích cực về mặt xã hội.)">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">socially</div>
              <div class="wf-meaning">về mặt xã hội</div>
              <div class="wf-suffix-tag">+ -ally</div>
            </div>
          </div>
        </div>

        <!-- DIFFER -->
        <div class="wf-panel" id="panel-differ">
          <div class="wf-center"><div class="root-word">DIFFER</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card verb" data-ex="We differ in opinion. (Chúng tôi khác quan điểm.) – động từ gốc.">
              <div class="wf-pos-label">Verb 🟢</div>
              <div class="wf-word">differ</div>
              <div class="wf-meaning">khác nhau (gốc)</div>
            </div>
            <div class="wf-card adj" data-ex="Each friend has a different character. (tính từ – mỗi người có tính cách khác nhau)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">different</div>
              <div class="wf-meaning">khác nhau</div>
              <div class="wf-suffix-tag">+ -ent</div>
            </div>
            <div class="wf-card noun" data-ex="The difference between them is clear. (danh từ – sự khác biệt)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">difference</div>
              <div class="wf-meaning">sự khác biệt</div>
              <div class="wf-suffix-tag">+ -ence</div>
            </div>
            <div class="wf-card adv" data-ex="They behave differently. (trạng từ)">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">differently</div>
              <div class="wf-meaning">một cách khác nhau</div>
              <div class="wf-suffix-tag">+ -ently</div>
            </div>
          </div>
        </div>

        <!-- LUCK -->
        <div class="wf-panel" id="panel-luck">
          <div class="wf-center"><div class="root-word">LUCK</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card noun" data-ex="Good luck! (Chúc may mắn!) – danh từ gốc.">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">luck</div>
              <div class="wf-meaning">sự may mắn (gốc)</div>
            </div>
            <div class="wf-card adj" data-ex="They were very lucky to survive a fire. (tính từ = may mắn)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">lucky</div>
              <div class="wf-meaning">may mắn</div>
              <div class="wf-suffix-tag">+ -y</div>
            </div>
            <div class="wf-card adj" data-ex="What an unlucky day! (adj = không may mắn)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">unlucky</div>
              <div class="wf-meaning">không may mắn</div>
              <div class="wf-suffix-tag">un- + lucky</div>
            </div>
            <div class="wf-card adv" data-ex="Luckily, her sister passed the test. (trạng từ = may thay)">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">luckily</div>
              <div class="wf-meaning">may thay, may mắn là</div>
              <div class="wf-suffix-tag">+ -ily</div>
            </div>
          </div>
        </div>

        <!-- EASE -->
        <div class="wf-panel" id="panel-ease">
          <div class="wf-center"><div class="root-word">EASE / EASY</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card noun" data-ex="Do it with ease. (Làm điều đó dễ dàng.) – danh từ gốc.">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">ease</div>
              <div class="wf-meaning">sự dễ dàng (gốc)</div>
            </div>
            <div class="wf-card adj" data-ex="This exercise is easy. (Bài tập này dễ.)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">easy</div>
              <div class="wf-meaning">dễ dàng</div>
              <div class="wf-suffix-tag">ease → easy</div>
            </div>
            <div class="wf-card adv" data-ex="Nam makes friends very easily. (trạng từ = một cách dễ dàng)">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">easily</div>
              <div class="wf-meaning">một cách dễ dàng</div>
              <div class="wf-suffix-tag">easy → easily</div>
            </div>
            <div class="wf-card adj" data-ex="I find it difficult for me to answer. (tính từ = khó)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">difficult / hard</div>
              <div class="wf-meaning">khó (đối lập)</div>
            </div>
          </div>
        </div>

        <!-- RESERVE -->
        <div class="wf-panel" id="panel-reserve">
          <div class="wf-center"><div class="root-word">RESERVE</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card verb" data-ex="Please reserve a table for us. (Xin hãy đặt bàn cho chúng tôi.)">
              <div class="wf-pos-label">Verb 🟢</div>
              <div class="wf-word">reserve</div>
              <div class="wf-meaning">đặt trước, dự trữ (gốc)</div>
            </div>
            <div class="wf-card adj" data-ex="Hoa is very reserved. She doesn't talk to anybody. (tính từ = dè dặt, ít nói)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">reserved</div>
              <div class="wf-meaning">dè dặt, kín đáo</div>
              <div class="wf-suffix-tag">+ -d (past p.)</div>
            </div>
            <div class="wf-card noun" data-ex="She spoke without reservation. (Cô ấy nói không dè dặt.)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">reservation</div>
              <div class="wf-meaning">sự dè dặt; đặt chỗ</div>
              <div class="wf-suffix-tag">+ -ation</div>
            </div>
          </div>
        </div>

        <!-- ORPHAN -->
        <div class="wf-panel" id="panel-orphan">
          <div class="wf-center"><div class="root-word">ORPHAN</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card noun" data-ex="A child whose parents have died is called an orphan. (danh từ = trẻ mồ côi)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">orphan</div>
              <div class="wf-meaning">trẻ mồ côi (người)</div>
            </div>
            <div class="wf-card noun" data-ex="My uncle volunteers at a local orphanage. (danh từ = trại mồ côi)">
              <div class="wf-pos-label">Noun 🔵</div>
              <div class="wf-word">orphanage</div>
              <div class="wf-meaning">trại mồ côi (nơi chốn)</div>
              <div class="wf-suffix-tag">+ -age</div>
            </div>
          </div>
          <div style="background:#fff3cc;border:1.5px solid var(--amber);border-radius:10px;padding:12px 16px;margin-top:16px;font-size:.85rem;color:var(--brown);line-height:1.7;">
            💡 <strong>Lưu ý:</strong> <br>
            • <strong>orphan</strong> = người mồ côi (child) <br>
            • <strong>orphanage</strong> = nơi nuôi dưỡng trẻ mồ côi (building/place) <br>
            Không nhầm lẫn hai từ này!
          </div>
        </div>

        <!-- GENERAL -->
        <div class="wf-panel" id="panel-general">
          <div class="wf-center"><div class="root-word">INTEREST / ANNOY / SURPRISE / BEAUTY / CARE / DIFFICULTY / GENEROUS</div></div>
          <div class="wf-arrow">↓</div>
          <div class="wf-grid">
            <div class="wf-card adj" data-ex="I find learning a language very interesting. (adj -ing = gây ra cảm giác)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">interesting</div>
              <div class="wf-meaning">thú vị (gây ra)</div>
              <div class="wf-suffix-tag">interest + -ing</div>
            </div>
            <div class="wf-card adj" data-ex="She gets annoyed when people smoke. (adj -ed = cảm thấy)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">annoyed</div>
              <div class="wf-meaning">bực bội (cảm thấy)</div>
              <div class="wf-suffix-tag">annoy + -ed</div>
            </div>
            <div class="wf-card adj" data-ex="It was surprising that she didn't go to school. (adj)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">surprising</div>
              <div class="wf-meaning">đáng ngạc nhiên</div>
              <div class="wf-suffix-tag">surprise + -ing</div>
            </div>
            <div class="wf-card adv" data-ex="He always does his homework carefully.">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">carefully</div>
              <div class="wf-meaning">cẩn thận</div>
              <div class="wf-suffix-tag">careful + -ly</div>
            </div>
            <div class="wf-card adj" data-ex="She looks happy because she gets good marks.">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">happy</div>
              <div class="wf-meaning">hạnh phúc, vui</div>
              <div class="wf-suffix-tag">happiness → happy</div>
            </div>
            <div class="wf-card adj" data-ex="I find it difficult for me to answer her question.">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">difficult</div>
              <div class="wf-meaning">khó khăn</div>
              <div class="wf-suffix-tag">difficulty → difficult</div>
            </div>
            <div class="wf-card adj" data-ex="Nga is generous. She helps poor people. (generous = rộng lượng)">
              <div class="wf-pos-label">Adjective 🟡</div>
              <div class="wf-word">generous</div>
              <div class="wf-meaning">rộng lượng</div>
              <div class="wf-suffix-tag">generosity → generous</div>
            </div>
            <div class="wf-card adv" data-ex="Her sister plays the violin very beautifully.">
              <div class="wf-pos-label">Adverb 🩷</div>
              <div class="wf-word">beautifully</div>
              <div class="wf-meaning">một cách đẹp đẽ</div>
              <div class="wf-suffix-tag">beautiful + -ly</div>
            </div>
          </div>
        </div>

      </div><!-- end panels -->

      <!-- SUFFIX REFERENCE -->
      <div class="suffix-ref">
        <h4>📌 Bảng hậu tố nhanh (Quick Suffix Cheat Sheet)</h4>
        <div class="suffix-chips">
          <div class="suffix-chip"><span class="chip-pos chip-n">N</span><span class="chip-suffix">-tion/-ation</span> → action, reservation</div>
          <div class="suffix-chip"><span class="chip-pos chip-n">N</span><span class="chip-suffix">-ness</span> → peacefulness, happiness</div>
          <div class="suffix-chip"><span class="chip-pos chip-n">N</span><span class="chip-suffix">-ity</span> → generosity, extremity</div>
          <div class="suffix-chip"><span class="chip-pos chip-n">N</span><span class="chip-suffix">-ship</span> → friendship</div>
          <div class="suffix-chip"><span class="chip-pos chip-n">N</span><span class="chip-suffix">-age</span> → orphanage</div>
          <div class="suffix-chip"><span class="chip-pos chip-a">ADJ</span><span class="chip-suffix">-ful</span> → peaceful, careful</div>
          <div class="suffix-chip"><span class="chip-pos chip-a">ADJ</span><span class="chip-suffix">-ous</span> → humorous, generous</div>
          <div class="suffix-chip"><span class="chip-pos chip-a">ADJ</span><span class="chip-suffix">-able</span> → sociable</div>
          <div class="suffix-chip"><span class="chip-pos chip-a">ADJ</span><span class="chip-suffix">-ed/-ing</span> → annoyed / interesting</div>
          <div class="suffix-chip"><span class="chip-pos chip-a">ADJ</span><span class="chip-suffix">-ent/-ant</span> → different</div>
          <div class="suffix-chip"><span class="chip-pos chip-d">ADV</span><span class="chip-suffix">-ly</span> → extremely, easily, luckily</div>
          <div class="suffix-chip"><span class="chip-pos chip-d">ADV</span><span class="chip-suffix">-ally</span> → socially</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ════ PHẦN 2: PHÂN TÍCH ════ -->
  <section id="phan-tich">
    <div class="section-title"><span class="icon">🔍</span> Phần 2 – Phân Tích Từng Câu</div>

    <div class="analysis-intro">
      <h3>🎯 Hướng dẫn phân tích</h3>
      <p>Trước khi làm bài, hãy phân tích từng câu: <strong>vị trí trống cần loại từ gì?</strong> dựa vào ngữ cảnh xung quanh (sau <em>very</em> → tính từ, sau <em>the</em> → danh từ, bổ nghĩa động từ → trạng từ…). Nhấn <strong>"Xem gợi ý"</strong> nếu cần.</p>
    </div>

    <div class="analysis-table-wrap">
      <table class="analysis-table">
        <thead>
          <tr>
            <th>#</th>
            <th>Câu (chỗ trống = ___)</th>
            <th>Từ gốc</th>
            <th>Cần loại từ</th>
            <th>Dấu hiệu nhận biết / Gợi ý</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="td-num">1</td>
            <td class="td-sentence">Vietnamese people are very warm and <span class="blank">___</span>.</td>
            <td><span class="td-root">friend</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>very</em> và <em>and</em> nối với <em>warm</em> (adj) → cần ADJ.<br><span class="td-hint" onclick="revealHint(this,'friendly')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">2</td>
            <td class="td-sentence">La Hill is a <span class="blank">___</span> writer.</td>
            <td><span class="td-root">humor</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Đứng trước danh từ <em>writer</em>, sau mạo từ <em>a</em> → cần ADJ bổ nghĩa.<br><span class="td-hint" onclick="revealHint(this,'humorous')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">3</td>
            <td class="td-sentence">I'm <span class="blank">___</span> sorry for coming late.</td>
            <td><span class="td-root">extreme</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Bổ nghĩa cho tính từ <em>sorry</em> → cần ADV.<br><span class="td-hint" onclick="revealHint(this,'extremely')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">4</td>
            <td class="td-sentence">I love the <span class="blank">___</span> of the atmosphere in the countryside.</td>
            <td><span class="td-root">peaceful</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Sau <em>the</em>, trước <em>of</em> → vị trí danh từ. <em>Love the ___</em> → cần N.<br><span class="td-hint" onclick="revealHint(this,'peacefulness')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">5</td>
            <td class="td-sentence">Bao is very <span class="blank">___</span>, kind and generous.</td>
            <td><span class="td-root">social</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>very</em>, song song với <em>kind, generous</em> (đều là adj) → cần ADJ = hòa đồng.<br><span class="td-hint" onclick="revealHint(this,'sociable')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">6</td>
            <td class="td-sentence">Each of my friend has a <span class="blank">___</span> character.</td>
            <td><span class="td-root">difference</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Đứng trước N <em>character</em>, sau mạo từ <em>a</em> → ADJ bổ nghĩa.<br><span class="td-hint" onclick="revealHint(this,'different')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">7</td>
            <td class="td-sentence">We are good friends although each has a different <span class="blank">___</span>.</td>
            <td><span class="td-root">characteristic</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Sau tính từ <em>different</em>, cuối câu → cần N. "characteristic" vừa là N vừa là ADJ.<br><span class="td-hint" onclick="revealHint(this,'characteristic')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">8</td>
            <td class="td-sentence">He spends time doing charity work. He's a <span class="blank">___</span> man.</td>
            <td><span class="td-root">social</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>a</em>, trước <em>man</em> → ADJ bổ nghĩa. Nghĩa: người có ý thức xã hội.<br><span class="td-hint" onclick="revealHint(this,'social')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">9</td>
            <td class="td-sentence">He has a sense of <span class="blank">___</span> because he often tells jokes.</td>
            <td><span class="td-root">humorous</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Cụm cố định: <em>sense of ___</em> → cần N. "sense of humour".<br><span class="td-hint" onclick="revealHint(this,'humour')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">10</td>
            <td class="td-sentence">Nam makes friends very <span class="blank">___</span> because he is very sociable.</td>
            <td><span class="td-root">ease</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Bổ nghĩa cho động từ <em>makes</em>, sau <em>very</em> → cần ADV.<br><span class="td-hint" onclick="revealHint(this,'easily')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">11</td>
            <td class="td-sentence">Hoa is very <span class="blank">___</span>. She doesn't talk to anybody.</td>
            <td><span class="td-root">reservation</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>very</em> → cần ADJ. Nghĩa từ ngữ cảnh: dè dặt, ít nói.<br><span class="td-hint" onclick="revealHint(this,'reserved')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">12</td>
            <td class="td-sentence">A(n) <span class="blank">___</span> is a child who lost his parents.</td>
            <td><span class="td-root">orphanage</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Chủ ngữ của câu → N. "A(n) ___ is a child" → danh từ chỉ người.<br><span class="td-hint" onclick="revealHint(this,'orphan')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">13</td>
            <td class="td-sentence">They were very <span class="blank">___</span> to survive a fire.</td>
            <td><span class="td-root">luck</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>very</em>, <em>were ___</em> → tính từ vị ngữ.<br><span class="td-hint" onclick="revealHint(this,'lucky')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">14</td>
            <td class="td-sentence">Nga often helps poor people. She is <span class="blank">___</span>.</td>
            <td><span class="td-root">generosity</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>She is</em> → tính từ vị ngữ. generosity (N) → generous (ADJ).<br><span class="td-hint" onclick="revealHint(this,'generous')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">15</td>
            <td class="td-sentence"><span class="blank">___</span>, her sister passed the driving test.</td>
            <td><span class="td-root">luck</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Đầu câu, ngăn cách bởi dấu phẩy, bổ nghĩa cả câu → Sentence Adverb.<br><span class="td-hint" onclick="revealHint(this,'Luckily')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">16</td>
            <td class="td-sentence">My uncle volunteers at a local <span class="blank">___</span>.</td>
            <td><span class="td-root">orphan</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Sau tính từ <em>local</em>, vị trí cuối câu → N chỉ nơi chốn.<br><span class="td-hint" onclick="revealHint(this,'orphanage')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">17</td>
            <td class="td-sentence">I love the <span class="blank">___</span> of the summer evenings in the countryside.</td>
            <td><span class="td-root">peaceful</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Giống câu 4 – Sau <em>the</em>, trước <em>of</em> → N trừu tượng.<br><span class="td-hint" onclick="revealHint(this,'peacefulness')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">18</td>
            <td class="td-sentence">My father is loved because of his sense of <span class="blank">___</span>.</td>
            <td><span class="td-root">humorous</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Cụm cố định <em>sense of ___</em> → cần N. Giống câu 9.<br><span class="td-hint" onclick="revealHint(this,'humour')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">19</td>
            <td class="td-sentence">A child whose parents have died is called an <span class="blank">___</span>.</td>
            <td><span class="td-root">orphanage</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Bị động <em>is called an ___</em> → N sau <em>an</em>. Chỉ người (child).<br><span class="td-hint" onclick="revealHint(this,'orphan')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">20</td>
            <td class="td-sentence">An <span class="blank">___</span> is a home for children whose parents were dead.</td>
            <td><span class="td-root">orphan</span></td>
            <td><span class="td-pos-needed pos-n">Noun</span></td>
            <td class="td-clue">Chủ ngữ <em>An ___</em>, nghĩa "là ngôi nhà cho trẻ em" → N chỉ nơi chốn.<br><span class="td-hint" onclick="revealHint(this,'orphanage')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">21</td>
            <td class="td-sentence">I find him quite <span class="blank">___</span> in class.</td>
            <td><span class="td-root">reserve</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue"><em>find him + ___</em> → Object Complement → cần ADJ. Giống câu 11.<br><span class="td-hint" onclick="revealHint(this,'reserved')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">22</td>
            <td class="td-sentence">I think learning a language is very <span class="blank">___</span>.</td>
            <td><span class="td-root">interest</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue">Sau <em>very</em>, vị ngữ sau <em>is</em> → ADJ. Chủ thể (học ngôn ngữ) → gây ra cảm giác thú vị → dùng <em>-ing</em>.<br><span class="td-hint" onclick="revealHint(this,'interesting')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">23</td>
            <td class="td-sentence">She gets <span class="blank">___</span> when people smoke in the restaurants.</td>
            <td><span class="td-root">annoy</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue"><em>gets ___</em> → linking verb → ADJ. Chủ thể (cô ấy) cảm thấy → dùng <em>-ed</em>.<br><span class="td-hint" onclick="revealHint(this,'annoyed')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">24</td>
            <td class="td-sentence">It was <span class="blank">___</span> that she didn't go to school.</td>
            <td><span class="td-root">surprise</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue"><em>It was ___</em> → vị ngữ tính từ. Sự kiện gây ngạc nhiên → <em>-ing</em>.<br><span class="td-hint" onclick="revealHint(this,'surprising')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">25</td>
            <td class="td-sentence">He always does his homework <span class="blank">___</span>.</td>
            <td><span class="td-root">careful</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Bổ nghĩa cho động từ <em>does</em>, cuối câu → ADV.<br><span class="td-hint" onclick="revealHint(this,'carefully')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">26</td>
            <td class="td-sentence">I can do all of these exercises <span class="blank">___</span>.</td>
            <td><span class="td-root">ease</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Bổ nghĩa cho động từ <em>can do</em>, cuối câu → ADV.<br><span class="td-hint" onclick="revealHint(this,'easily')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">27</td>
            <td class="td-sentence">Her sister plays the violin very <span class="blank">___</span>.</td>
            <td><span class="td-root">beautiful</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Sau <em>very</em>, bổ nghĩa cho động từ <em>plays</em> → ADV.<br><span class="td-hint" onclick="revealHint(this,'beautifully')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">28</td>
            <td class="td-sentence">Paul works very <span class="blank">___</span> in his new job.</td>
            <td><span class="td-root">hard</span></td>
            <td><span class="td-pos-needed pos-adv">Adverb</span></td>
            <td class="td-clue">Bổ nghĩa cho <em>works</em>, sau <em>very</em> → ADV. <em>hard</em> vừa là ADJ vừa là ADV (không dùng <em>hardly</em>!).<br><span class="td-hint" onclick="revealHint(this,'hard')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">29</td>
            <td class="td-sentence">She looks <span class="blank">___</span> because she gets good marks.</td>
            <td><span class="td-root">happiness</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue"><em>looks ___</em> → linking verb → ADJ vị ngữ.<br><span class="td-hint" onclick="revealHint(this,'happy')">🔍 Xem gợi ý</span></td>
          </tr>
          <tr>
            <td class="td-num">30</td>
            <td class="td-sentence">I find it <span class="blank">___</span> for me to answer her question.</td>
            <td><span class="td-root">difficulty</span></td>
            <td><span class="td-pos-needed pos-a">Adjective</span></td>
            <td class="td-clue"><em>find it + ___</em> → Object Complement → ADJ. difficulty (N) → difficult (ADJ).<br><span class="td-hint" onclick="revealHint(this,'difficult')">🔍 Xem gợi ý</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ════ PHẦN 3: BÀI TẬP ════ -->
  <section id="bai-tap">
    <div class="section-title"><span class="icon">✏️</span> Phần 3 – Làm Bài: Điền Đúng Dạng Từ</div>

    <div class="exercise-header">
      <span style="font-size:1.5rem">✍️</span>
      <h3>Fill in the blank with the correct word form of the word in brackets</h3>
    </div>
    <div class="exercise-body">
      <!-- Q1 -->
      <div class="ex-item">
        <div class="ex-num">1</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Vietnamese people are very warm and
            <input class="ex-input" id="ans1" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(friend)</span>
          </div>
          <div class="ex-feedback-row" id="fb1"></div>
        </div>
      </div>
      <!-- Q2 -->
      <div class="ex-item">
        <div class="ex-num">2</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            La Hill is a
            <input class="ex-input" id="ans2" placeholder="..." autocomplete="off">
            writer. <span class="ex-hint-word">(humor)</span>
          </div>
          <div class="ex-feedback-row" id="fb2"></div>
        </div>
      </div>
      <!-- Q3 -->
      <div class="ex-item">
        <div class="ex-num">3</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I'm
            <input class="ex-input" id="ans3" placeholder="..." autocomplete="off">
            sorry for coming late. <span class="ex-hint-word">(extreme)</span>
          </div>
          <div class="ex-feedback-row" id="fb3"></div>
        </div>
      </div>
      <!-- Q4 -->
      <div class="ex-item">
        <div class="ex-num">4</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I love the
            <input class="ex-input" id="ans4" placeholder="..." autocomplete="off">
            of the atmosphere in the countryside. <span class="ex-hint-word">(peaceful)</span>
          </div>
          <div class="ex-feedback-row" id="fb4"></div>
        </div>
      </div>
      <!-- Q5 -->
      <div class="ex-item">
        <div class="ex-num">5</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Bao is very
            <input class="ex-input" id="ans5" placeholder="..." autocomplete="off">
            , kind and generous. <span class="ex-hint-word">(social)</span>
          </div>
          <div class="ex-feedback-row" id="fb5"></div>
        </div>
      </div>
      <!-- Q6 -->
      <div class="ex-item">
        <div class="ex-num">6</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Each of my friend has a
            <input class="ex-input" id="ans6" placeholder="..." autocomplete="off">
            character. <span class="ex-hint-word">(difference)</span>
          </div>
          <div class="ex-feedback-row" id="fb6"></div>
        </div>
      </div>
      <!-- Q7 -->
      <div class="ex-item">
        <div class="ex-num">7</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            We are good friends although each of us has a different
            <input class="ex-input" id="ans7" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(characteristic)</span>
          </div>
          <div class="ex-feedback-row" id="fb7"></div>
        </div>
      </div>
      <!-- Q8 -->
      <div class="ex-item">
        <div class="ex-num">8</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            He spends most of his time doing charity work. He's a
            <input class="ex-input" id="ans8" placeholder="..." autocomplete="off">
            man. <span class="ex-hint-word">(social)</span>
          </div>
          <div class="ex-feedback-row" id="fb8"></div>
        </div>
      </div>
      <!-- Q9 -->
      <div class="ex-item">
        <div class="ex-num">9</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            He has a sense of
            <input class="ex-input" id="ans9" placeholder="..." autocomplete="off">
            because he often tells jokes. <span class="ex-hint-word">(humorous)</span>
          </div>
          <div class="ex-feedback-row" id="fb9"></div>
        </div>
      </div>
      <!-- Q10 -->
      <div class="ex-item">
        <div class="ex-num">10</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Nam makes friends very
            <input class="ex-input" id="ans10" placeholder="..." autocomplete="off">
            because he is very sociable. <span class="ex-hint-word">(ease)</span>
          </div>
          <div class="ex-feedback-row" id="fb10"></div>
        </div>
      </div>
      <!-- Q11 -->
      <div class="ex-item">
        <div class="ex-num">11</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Hoa is very
            <input class="ex-input" id="ans11" placeholder="..." autocomplete="off">
            . She doesn't talk to anybody in her class. <span class="ex-hint-word">(reservation)</span>
          </div>
          <div class="ex-feedback-row" id="fb11"></div>
        </div>
      </div>
      <!-- Q12 -->
      <div class="ex-item">
        <div class="ex-num">12</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            A(n)
            <input class="ex-input" id="ans12" placeholder="..." autocomplete="off">
            is a child who lost his parents. <span class="ex-hint-word">(orphanage)</span>
          </div>
          <div class="ex-feedback-row" id="fb12"></div>
        </div>
      </div>
      <!-- Q13 -->
      <div class="ex-item">
        <div class="ex-num">13</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            They were very
            <input class="ex-input" id="ans13" placeholder="..." autocomplete="off">
            to survive a fire. <span class="ex-hint-word">(luck)</span>
          </div>
          <div class="ex-feedback-row" id="fb13"></div>
        </div>
      </div>
      <!-- Q14 -->
      <div class="ex-item">
        <div class="ex-num">14</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Nga often helps poor and homeless people. She is
            <input class="ex-input" id="ans14" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(generosity)</span>
          </div>
          <div class="ex-feedback-row" id="fb14"></div>
        </div>
      </div>
      <!-- Q15 -->
      <div class="ex-item">
        <div class="ex-num">15</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            <input class="ex-input" id="ans15" placeholder="..." autocomplete="off">
            , her sister passed the driving test. <span class="ex-hint-word">(luck)</span>
          </div>
          <div class="ex-feedback-row" id="fb15"></div>
        </div>
      </div>
      <!-- Q16 -->
      <div class="ex-item">
        <div class="ex-num">16</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            My uncle often spends his free time doing volunteer at a local
            <input class="ex-input" id="ans16" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(orphan)</span>
          </div>
          <div class="ex-feedback-row" id="fb16"></div>
        </div>
      </div>
      <!-- Q17 -->
      <div class="ex-item">
        <div class="ex-num">17</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I love the
            <input class="ex-input" id="ans17" placeholder="..." autocomplete="off">
            of the summer evenings in the countryside. <span class="ex-hint-word">(peaceful)</span>
          </div>
          <div class="ex-feedback-row" id="fb17"></div>
        </div>
      </div>
      <!-- Q18 -->
      <div class="ex-item">
        <div class="ex-num">18</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            My father is loved by his colleagues because of his sense of
            <input class="ex-input" id="ans18" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(humorous)</span>
          </div>
          <div class="ex-feedback-row" id="fb18"></div>
        </div>
      </div>
      <!-- Q19 -->
      <div class="ex-item">
        <div class="ex-num">19</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            A child whose parents have died is called an
            <input class="ex-input" id="ans19" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(orphanage)</span>
          </div>
          <div class="ex-feedback-row" id="fb19"></div>
        </div>
      </div>
      <!-- Q20 -->
      <div class="ex-item">
        <div class="ex-num">20</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            An
            <input class="ex-input" id="ans20" placeholder="..." autocomplete="off">
            is a home for children whose parents were dead. <span class="ex-hint-word">(orphan)</span>
          </div>
          <div class="ex-feedback-row" id="fb20"></div>
        </div>
      </div>
      <!-- Q21 -->
      <div class="ex-item">
        <div class="ex-num">21</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I find him quite
            <input class="ex-input" id="ans21" placeholder="..." autocomplete="off">
            in class. <span class="ex-hint-word">(reserve)</span>
          </div>
          <div class="ex-feedback-row" id="fb21"></div>
        </div>
      </div>
      <!-- Q22 -->
      <div class="ex-item">
        <div class="ex-num">22</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I think learning a language is very
            <input class="ex-input" id="ans22" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(interest)</span>
          </div>
          <div class="ex-feedback-row" id="fb22"></div>
        </div>
      </div>
      <!-- Q23 -->
      <div class="ex-item">
        <div class="ex-num">23</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            She gets
            <input class="ex-input" id="ans23" placeholder="..." autocomplete="off">
            when people smoke in the restaurants. <span class="ex-hint-word">(annoy)</span>
          </div>
          <div class="ex-feedback-row" id="fb23"></div>
        </div>
      </div>
      <!-- Q24 -->
      <div class="ex-item">
        <div class="ex-num">24</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            It was
            <input class="ex-input" id="ans24" placeholder="..." autocomplete="off">
            that she didn't go to school. <span class="ex-hint-word">(surprise)</span>
          </div>
          <div class="ex-feedback-row" id="fb24"></div>
        </div>
      </div>
      <!-- Q25 -->
      <div class="ex-item">
        <div class="ex-num">25</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            He always does his homework
            <input class="ex-input" id="ans25" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(careful)</span>
          </div>
          <div class="ex-feedback-row" id="fb25"></div>
        </div>
      </div>
      <!-- Q26 -->
      <div class="ex-item">
        <div class="ex-num">26</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I can do all of these exercises
            <input class="ex-input" id="ans26" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(ease)</span>
          </div>
          <div class="ex-feedback-row" id="fb26"></div>
        </div>
      </div>
      <!-- Q27 -->
      <div class="ex-item">
        <div class="ex-num">27</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Her sister plays the violin very
            <input class="ex-input" id="ans27" placeholder="..." autocomplete="off">
            . <span class="ex-hint-word">(beautiful)</span>
          </div>
          <div class="ex-feedback-row" id="fb27"></div>
        </div>
      </div>
      <!-- Q28 -->
      <div class="ex-item">
        <div class="ex-num">28</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            Paul works very
            <input class="ex-input" id="ans28" placeholder="..." autocomplete="off">
            in his new job. <span class="ex-hint-word">(hard)</span>
          </div>
          <div class="ex-feedback-row" id="fb28"></div>
        </div>
      </div>
      <!-- Q29 -->
      <div class="ex-item">
        <div class="ex-num">29</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            She looks
            <input class="ex-input" id="ans29" placeholder="..." autocomplete="off">
            because she gets good marks. <span class="ex-hint-word">(happiness)</span>
          </div>
          <div class="ex-feedback-row" id="fb29"></div>
        </div>
      </div>
      <!-- Q30 -->
      <div class="ex-item">
        <div class="ex-num">30</div>
        <div class="ex-content">
          <div class="ex-sentence-row">
            I find it
            <input class="ex-input" id="ans30" placeholder="..." autocomplete="off">
            for me to answer her question. <span class="ex-hint-word">(difficulty)</span>
          </div>
          <div class="ex-feedback-row" id="fb30"></div>
        </div>
      </div>

      <!-- BUTTONS -->
      <div style="margin-top:24px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;">
        <button class="submit-btn" onclick="submitAll()">✅ Kiểm Tra Tất Cả (30 câu)</button>
        <button class="reset-btn" onclick="resetAll()">🔄 Làm Lại</button>
      </div>

      <!-- SCORE -->
      <div class="score-card" id="scoreCard">
        <div style="font-size:2rem;margin-bottom:8px;" id="scoreEmoji">🏆</div>
        <div class="score-big" id="scoreNum">0/30</div>
        <div class="score-label">Số câu đúng / Tổng số câu</div>
        <div class="score-bar-outer"><div class="score-bar-fill" id="scoreBarFill" style="width:0%"></div></div>
        <div class="score-msg" id="scoreMsg"></div>
      </div>

      <!-- ANSWER KEY -->
      <button class="key-btn" onclick="toggleKey()">🗝️ Xem Đáp Án</button>
      <div class="key-panel" id="keyPanel">
        <div style="font-weight:900;color:var(--brown);margin-bottom:4px;">📋 Đáp Án Tham Khảo</div>
        <div class="key-grid">
          <div class="key-item"><span class="key-n">1.</span><span class="key-ans">friendly</span></div>
          <div class="key-item"><span class="key-n">2.</span><span class="key-ans">humorous</span></div>
          <div class="key-item"><span class="key-n">3.</span><span class="key-ans">extremely</span></div>
          <div class="key-item"><span class="key-n">4.</span><span class="key-ans">peacefulness</span></div>
          <div class="key-item"><span class="key-n">5.</span><span class="key-ans">sociable</span></div>
          <div class="key-item"><span class="key-n">6.</span><span class="key-ans">different</span></div>
          <div class="key-item"><span class="key-n">7.</span><span class="key-ans">characteristic</span></div>
          <div class="key-item"><span class="key-n">8.</span><span class="key-ans">social</span></div>
          <div class="key-item"><span class="key-n">9.</span><span class="key-ans">humour / humor</span></div>
          <div class="key-item"><span class="key-n">10.</span><span class="key-ans">easily</span></div>
          <div class="key-item"><span class="key-n">11.</span><span class="key-ans">reserved</span></div>
          <div class="key-item"><span class="key-n">12.</span><span class="key-ans">orphan</span></div>
          <div class="key-item"><span class="key-n">13.</span><span class="key-ans">lucky</span></div>
          <div class="key-item"><span class="key-n">14.</span><span class="key-ans">generous</span></div>
          <div class="key-item"><span class="key-n">15.</span><span class="key-ans">Luckily</span></div>
          <div class="key-item"><span class="key-n">16.</span><span class="key-ans">orphanage</span></div>
          <div class="key-item"><span class="key-n">17.</span><span class="key-ans">peacefulness</span></div>
          <div class="key-item"><span class="key-n">18.</span><span class="key-ans">humour / humor</span></div>
          <div class="key-item"><span class="key-n">19.</span><span class="key-ans">orphan</span></div>
          <div class="key-item"><span class="key-n">20.</span><span class="key-ans">orphanage</span></div>
          <div class="key-item"><span class="key-n">21.</span><span class="key-ans">reserved</span></div>
          <div class="key-item"><span class="key-n">22.</span><span class="key-ans">interesting</span></div>
          <div class="key-item"><span class="key-n">23.</span><span class="key-ans">annoyed</span></div>
          <div class="key-item"><span class="key-n">24.</span><span class="key-ans">surprising</span></div>
          <div class="key-item"><span class="key-n">25.</span><span class="key-ans">carefully</span></div>
          <div class="key-item"><span class="key-n">26.</span><span class="key-ans">easily</span></div>
          <div class="key-item"><span class="key-n">27.</span><span class="key-ans">beautifully</span></div>
          <div class="key-item"><span class="key-n">28.</span><span class="key-ans">hard</span></div>
          <div class="key-item"><span class="key-n">29.</span><span class="key-ans">happy</span></div>
          <div class="key-item"><span class="key-n">30.</span><span class="key-ans">difficult</span></div>
        </div>
      </div>
    </div>
  </section>

</main>

<!-- ═══ FOOTER ═══ -->
<footer class="footer">
  <div class="footer-icons">📚 ✏️ 📖 🖊️ 📝</div>
  <div style="font-weight:800;margin-bottom:6px;">Word Forms – Phân Tích &amp; Bài Tập</div>
  <div style="opacity:.7;">English Grammar · Luyện Tập Từ Loại</div>
</footer>

<script>
// ─── ANSWER MAP ───
const answers = {
  1:'friendly', 2:'humorous', 3:'extremely', 4:'peacefulness',
  5:'sociable', 6:'different', 7:'characteristic', 8:'social',
  9:'humour', 10:'easily', 11:'reserved', 12:'orphan',
  13:'lucky', 14:'generous', 15:'luckily', 16:'orphanage',
  17:'peacefulness', 18:'humour', 19:'orphan', 20:'orphanage',
  21:'reserved', 22:'interesting', 23:'annoyed', 24:'surprising',
  25:'carefully', 26:'easily', 27:'beautifully', 28:'hard',
  29:'happy', 30:'difficult'
};

// allow alternate spellings
const alts = {
  9: ['humour','humor'],
  18: ['humour','humor'],
  15: ['luckily']
};

const explanations = {
  1:'friend + -ly → friendly (adj = thân thiện). Sau "very" và song song với "warm" → cần tính từ.',
  2:'humor + -ous → humorous (adj = hài hước). Đứng trước danh từ "writer" → tính từ.',
  3:'extreme + -ly → extremely (adv = cực kỳ). Bổ nghĩa cho tính từ "sorry" → trạng từ.',
  4:'peaceful + -ness → peacefulness (n = sự bình yên). Sau "the" trước "of" → danh từ.',
  5:'social + -able → sociable (adj = hòa đồng). Sau "very", song song với "kind, generous" → tính từ.',
  6:'differ + -ent → different (adj = khác nhau). Đứng trước "character" → tính từ.',
  7:'"characteristic" vừa là danh từ vừa là tính từ. Sau "different" → danh từ (tính cách).',
  8:'"social" ở đây = có ý thức xã hội. Đứng trước "man" → tính từ. Không phải "sociable" vì đây nói về việc làm từ thiện.',
  9:'humour/humor là danh từ. Cụm cố định "sense of humour" = khiếu hài hước.',
  10:'ease → easy → easily (adv). Bổ nghĩa cho động từ "makes" → trạng từ.',
  11:'reserve → reserved (adj = dè dặt, kín đáo). Sau "very" → tính từ.',
  12:'orphanage → orphan (n = trẻ mồ côi, chỉ người). "is a child" xác nhận chỉ người.',
  13:'luck → lucky (adj). Sau "very" và "were" → tính từ vị ngữ.',
  14:'generosity → generous (adj = rộng lượng). Sau "She is" → tính từ.',
  15:'luck → luckily (adv). Đầu câu, bổ nghĩa cả câu → Sentence Adverb. Viết hoa chữ L.',
  16:'orphan → orphanage (n = trại mồ côi, nơi chốn). Sau "local" → danh từ chỉ nơi.',
  17:'peaceful + -ness → peacefulness (n). Giống câu 4.',
  18:'humour/humor là danh từ. Cụm cố định "sense of humour".',
  19:'orphanage → orphan (n = trẻ mồ côi). "is called an ___" → sau "an" → danh từ chỉ người.',
  20:'orphan → orphanage (n = nơi nuôi trẻ mồ côi). Chủ ngữ "An ___" + "is a home" → chỉ nơi chốn.',
  21:'reserve → reserved (adj). "find him ___" → Object Complement → tính từ.',
  22:'interest + -ing → interesting (adj). Chủ thể "learning" gây ra cảm giác → dùng -ing.',
  23:'annoy + -ed → annoyed (adj). Chủ thể (cô ấy) cảm thấy → dùng -ed.',
  24:'surprise + -ing → surprising (adj). "It was ___" + mệnh đề → sự kiện gây ngạc nhiên → -ing.',
  25:'careful + -ly → carefully (adv). Bổ nghĩa cho động từ "does" → trạng từ.',
  26:'ease → easily (adv). Bổ nghĩa cho "can do" → trạng từ.',
  27:'beautiful + -ly → beautifully (adv). Bổ nghĩa cho "plays" → trạng từ.',
  28:'"hard" là trạng từ đặc biệt: không dùng "hardly" (hardly = gần như không). Bổ nghĩa "works" → hard.',
  29:'happiness → happy (adj). "looks ___" → linking verb → tính từ.',
  30:'difficulty → difficult (adj). "find it ___" → Object Complement → tính từ.'
};

function normalize(str) {
  return str.trim().toLowerCase().replace(/[^a-z]/g,'');
}

function submitAll() {
  let score = 0;
  for (let i = 1; i <= 30; i++) {
    const inp = document.getElementById('ans' + i);
    const fb  = document.getElementById('fb' + i);
    const userVal = normalize(inp.value);
    const correctVals = alts[i] ? alts[i].map(normalize) : [normalize(answers[i])];
    const isCorrect = correctVals.includes(userVal);

    inp.disabled = true;
    if (isCorrect) {
      inp.classList.add('correct');
      inp.value = answers[i]; // show canonical
      fb.textContent = '✅ ' + (explanations[i] || 'Chính xác!');
      fb.className = 'ex-feedback-row ok';
      score++;
    } else {
      inp.classList.add('wrong');
      fb.textContent = '❌ Đáp án: ' + (alts[i] ? alts[i].join(' / ') : answers[i]) + ' – ' + (explanations[i] || '');
      fb.className = 'ex-feedback-row err';
    }
  }

  // Show score card
  const card = document.getElementById('scoreCard');
  card.style.display = 'block';
  document.getElementById('scoreNum').textContent = score + '/30';
  const pct = Math.round(score/30*100);
  setTimeout(()=>{ document.getElementById('scoreBarFill').style.width = pct + '%'; }, 100);

  let emoji, msg;
  if (score === 30)       { emoji='🏆'; msg='Tuyệt vời! Em làm đúng tất cả 30 câu! Thần đồng Word Forms!'; }
  else if (score >= 25)   { emoji='⭐'; msg='Xuất sắc! Chỉ còn một vài chỗ nhỏ để hoàn thiện.'; }
  else if (score >= 20)   { emoji='👍'; msg='Khá tốt! Xem lại phần phân tích những câu sai nhé.'; }
  else if (score >= 15)   { emoji='💪'; msg='Cố gắng hơn! Ôn lại sơ đồ từ loại và thử lại.'; }
  else                    { emoji='📚'; msg='Hãy đọc kỹ lại phần sơ đồ và phân tích rồi làm lại em nhé!'; }

  document.getElementById('scoreEmoji').textContent = emoji;
  document.getElementById('scoreMsg').textContent = msg;
  card.scrollIntoView({ behavior:'smooth', block:'center' });
}

function resetAll() {
  for (let i = 1; i <= 30; i++) {
    const inp = document.getElementById('ans' + i);
    const fb  = document.getElementById('fb' + i);
    inp.value = '';
    inp.disabled = false;
    inp.className = 'ex-input';
    fb.className = 'ex-feedback-row';
    fb.textContent = '';
  }
  const card = document.getElementById('scoreCard');
  card.style.display = 'none';
  document.getElementById('scoreBarFill').style.width = '0%';
  document.getElementById('keyPanel').classList.remove('open');
  document.getElementById('ans1').focus();
}

function toggleKey() {
  document.getElementById('keyPanel').classList.toggle('open');
}

// ─── HINT REVEAL ───
function revealHint(el, hint) {
  el.textContent = '💡 Đáp án: ' + hint;
  el.className = 'hint-revealed';
}

// ─── TABS ───
document.getElementById('wf-tabs').addEventListener('click', function(e) {
  const btn = e.target.closest('.wf-tab');
  if (!btn) return;
  document.querySelectorAll('.wf-tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.wf-panel').forEach(p => p.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById('panel-' + btn.dataset.tab).classList.add('active');
});

// ─── WORD CARD TOOLTIP ───
const tooltip = document.getElementById('wf-tooltip');
document.querySelectorAll('.wf-card[data-ex]').forEach(card => {
  card.addEventListener('mouseenter', function(e) {
    tooltip.textContent = '📌 ' + this.dataset.ex;
    tooltip.style.display = 'block';
    positionTooltip(e);
  });
  card.addEventListener('mousemove', positionTooltip);
  card.addEventListener('mouseleave', () => { tooltip.style.display = 'none'; });
});

function positionTooltip(e) {
  let x = e.clientX + 12, y = e.clientY + 12;
  if (x + 240 > window.innerWidth) x = e.clientX - 240;
  if (y + 80 > window.innerHeight) y = e.clientY - 80;
  tooltip.style.left = x + 'px';
  tooltip.style.top  = y + 'px';
}

// ─── ENTER key moves to next input ───
document.querySelectorAll('.ex-input').forEach((inp, idx, all) => {
  inp.addEventListener('keydown', function(e) {
    if (e.key === 'Enter') {
      e.preventDefault();
      const next = all[idx + 1];
      if (next) next.focus();
    }
  });
});

// ─── NAV ACTIVE ───
document.querySelectorAll('.nav-pill').forEach(pill => {
  pill.addEventListener('click', function() {
    document.querySelectorAll('.nav-pill').forEach(p => p.classList.remove('active'));
    this.classList.add('active');
  });
});
window.addEventListener('scroll', () => {
  const sections = [
    { id: 'so-do',     href: '#so-do' },
    { id: 'phan-tich', href: '#phan-tich' },
    { id: 'bai-tap',   href: '#bai-tap' }
  ];
  let current = '';
  sections.forEach(s => {
    const el = document.getElementById(s.id);
    if (el && el.getBoundingClientRect().top < 140) current = s.href;
  });
  document.querySelectorAll('.nav-pill').forEach(p => {
    p.classList.remove('active');
    if (p.getAttribute('href') === current) p.classList.add('active');
  });
});
</script>
</body>
</html>
