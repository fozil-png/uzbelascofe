<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="description" content="UZBELAS Coffee — O'zbekistondagi eng kreativ va mazali kofe.">
<meta name="theme-color" content="#2C1A0E">
<title>UZBELAS Coffee • Toshkent</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --coffee: #6B4E31;
    --dark: #2C1A0E;
    --amber: #f59e0b;
    --cream: #f8f1e3;
    --menu-bg: #1a0f07;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }
  body { font-family: 'DM Sans', sans-serif; background: var(--dark); overflow-x: hidden; }
  .heading-font { font-family: 'Playfair Display', serif; }
  .mono { font-family: 'DM Mono', monospace; }

  /* ── HERO ── */
  .hero-bg {
    background: linear-gradient(160deg, rgba(107,78,49,0.92) 0%, rgba(44,26,14,0.88) 100%),
      url('https://avatars.mds.yandex.net/get-altay/15288133/2a000001975644eab1fead83107035bbf87e/L_height') center/cover no-repeat;
  }

  /* ── NAV ── */
  .nav-link { position: relative; }
  .nav-link::after {
    content: ''; position: absolute;
    width: 0; height: 2px; bottom: -3px; left: 0;
    background: var(--amber); transition: width 0.3s;
  }
  .nav-link:hover::after { width: 100%; }

  /* ── LANGUAGE SWITCHER ── */
  .lang-switcher {
    display: flex; align-items: center; gap: 2px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.14);
    border-radius: 100px; padding: 3px;
  }
  .lang-btn {
    padding: 4px 10px; border-radius: 100px;
    font-size: 10px; font-weight: 700;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.5px; cursor: pointer;
    border: none; background: transparent;
    color: rgba(255,255,255,0.45);
    transition: all 0.2s; white-space: nowrap;
    -webkit-tap-highlight-color: transparent;
  }
  .lang-btn:hover, .lang-btn:active { color: rgba(255,255,255,0.85); }
  .lang-btn.active { background: var(--amber); color: #1a0f07; }

  /* ── BEAN ANIMATION ── */
  .bean { animation: beanFloat 6s infinite ease-in-out; }
  @keyframes beanFloat {
    0%,100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-12px) rotate(8deg); }
  }

  /* ── CATEGORY TABS (scrollable on mobile) ── */
  .cat-tabs-wrap {
    overflow-x: auto; -webkit-overflow-scrolling: touch;
    scrollbar-width: none; padding-bottom: 4px;
  }
  .cat-tabs-wrap::-webkit-scrollbar { display: none; }
  .cat-tabs { display: flex; gap: 6px; width: max-content; }
  .cat-tab {
    padding: 8px 14px; border-radius: 100px;
    font-size: 11px; font-weight: 500; cursor: pointer;
    border: 1px solid rgba(245,158,11,0.22);
    background: transparent; color: rgba(255,255,255,0.45);
    font-family: 'DM Mono', monospace; letter-spacing: 0.4px;
    transition: all 0.2s; white-space: nowrap;
    -webkit-tap-highlight-color: transparent;
  }
  .cat-tab:active { opacity: 0.8; }
  .cat-tab.active { background: var(--amber); color: #1a0f07; border-color: var(--amber); font-weight: 700; }

  /* ── MENU GRID ── */
  .menu-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(min(280px, 100%), 1fr));
    gap: 1px;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.05);
    border-radius: 16px; overflow: hidden;
  }

  /* ── MENU CARD ── */
  .menu-card {
    background: var(--menu-bg);
    display: flex; flex-direction: column;
    transition: background 0.25s;
    position: relative; overflow: hidden;
    cursor: pointer;
  }
  @media (hover: hover) {
    .menu-card:hover { background: #221408; }
    .menu-card:hover .card-img { transform: scale(1.06); }
    .menu-card:hover .order-btn { opacity: 1; transform: translateY(0); }
  }
  .menu-card:active { background: #1f1208; }

  .card-img-wrap {
    width: 100%; aspect-ratio: 4/3;
    overflow: hidden; position: relative; background: #2a1a0a;
  }
  .card-img {
    width: 100%; height: 100%; object-fit: cover;
    transition: transform 0.5s cubic-bezier(0.25,0.46,0.45,0.94); display: block;
  }
  .card-img-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(26,15,7,0.75) 0%, transparent 55%);
  }
  .card-badge {
    position: absolute; top: 10px; left: 10px;
    background: rgba(245,158,11,0.93); color: #1a0f07;
    font-size: 8px; font-weight: 700;
    font-family: 'DM Mono', monospace; letter-spacing: 1px;
    padding: 4px 9px; border-radius: 100px;
    text-transform: uppercase; backdrop-filter: blur(4px);
  }
  .card-badge.tea   { background: rgba(134,239,172,0.93); color: #052e16; }
  .card-badge.lemon { background: rgba(250,204,21,0.93);  color: #422006; }
  .card-badge.fresh { background: rgba(110,231,183,0.93); color: #022c22; }
  .card-badge.shake { background: rgba(216,180,254,0.93); color: #2e1065; }

  .card-body { padding: 16px 18px 18px; display: flex; flex-direction: column; flex: 1; }
  .card-name { font-family: 'Playfair Display', serif; font-size: 18px; font-weight: 700; color: #fff; margin-bottom: 6px; line-height: 1.25; }
  .card-desc { font-size: 12px; color: rgba(255,255,255,0.42); line-height: 1.6; flex: 1; margin-bottom: 14px; }
  .card-footer { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
  .card-price { font-family: 'DM Mono', monospace; font-size: 15px; font-weight: 600; color: var(--amber); }

  /* Mobile: always show order button */
  .order-btn {
    padding: 8px 14px;
    background: var(--amber); color: #1a0f07;
    border: none; border-radius: 100px;
    font-size: 11px; font-weight: 700;
    font-family: 'DM Mono', monospace; letter-spacing: 0.4px;
    cursor: pointer; white-space: nowrap;
    transition: all 0.2s; flex-shrink: 0;
    -webkit-tap-highlight-color: transparent;
  }
  @media (hover: hover) {
    .order-btn { opacity: 0; transform: translateY(5px); }
    .menu-card:hover .order-btn { opacity: 1; transform: translateY(0); }
  }
  .order-btn:active { transform: scale(0.96); }
  .order-btn.tea-btn   { background: #4ade80; }
  .order-btn.lemon-btn { background: #facc15; }
  .order-btn.fresh-btn { background: #6ee7b7; }
  .order-btn.shake-btn { background: #d8b4fe; }

  /* ── SECTION HEADING ── */
  .cat-section-head { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
  .cat-icon-box {
    width: 36px; height: 36px; flex-shrink: 0;
    background: rgba(245,158,11,0.12);
    border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 17px;
  }
  .cat-icon-box.green  { background: rgba(74,222,128,0.1); }
  .cat-icon-box.yellow { background: rgba(250,204,21,0.1); }
  .cat-icon-box.teal   { background: rgba(110,231,183,0.1); }
  .cat-icon-box.purple { background: rgba(216,180,254,0.1); }
  .cat-section-name { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 700; color: #fff; }
  .cat-count { font-family: 'DM Mono', monospace; font-size: 9px; color: rgba(255,255,255,0.2); letter-spacing: 2px; margin-left: auto; }

  /* ── DIVIDERS ── */
  .sec-divider { display: flex; align-items: center; gap: 14px; margin-bottom: 14px; }
  .sec-divider-line { flex: 1; height: 1px; }
  .sec-divider-line.green  { background: rgba(74,222,128,0.15); }
  .sec-divider-line.yellow { background: rgba(250,204,21,0.15); }
  .sec-divider-line.teal   { background: rgba(110,231,183,0.15); }
  .sec-divider-line.purple { background: rgba(216,180,254,0.15); }
  .sec-divider-label { font-family: 'DM Mono', monospace; font-size: 9px; letter-spacing: 3px; text-transform: uppercase; white-space: nowrap; }
  .sec-divider-label.green  { color: rgba(74,222,128,0.5); }
  .sec-divider-label.yellow { color: rgba(250,204,21,0.5); }
  .sec-divider-label.teal   { color: rgba(110,231,183,0.5); }
  .sec-divider-label.purple { color: rgba(216,180,254,0.5); }

  /* ── ADDON GRID ── */
  .addon-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(min(185px, 100%), 1fr));
    gap: 1px;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.05);
    border-radius: 14px; overflow: hidden;
  }
  .addon-card {
    background: var(--menu-bg); padding: 14px 16px;
    display: flex; align-items: center; gap: 12px;
    transition: background 0.2s; cursor: pointer;
    -webkit-tap-highlight-color: transparent;
  }
  .addon-card:active { background: #221408; }
  .addon-icon {
    width: 40px; height: 40px; flex-shrink: 0;
    background: rgba(245,158,11,0.1);
    border-radius: 11px; display: flex; align-items: center; justify-content: center; font-size: 18px;
  }
  .addon-icon.tea-icon { background: rgba(74,222,128,0.1); }
  .addon-info { flex: 1; min-width: 0; }
  .addon-name  { font-size: 13px; font-weight: 500; color: #fff; margin-bottom: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .addon-price { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--amber); }
  .addon-add {
    width: 28px; height: 28px; flex-shrink: 0;
    border-radius: 50%; border: 1px solid rgba(245,158,11,0.3);
    background: transparent; color: var(--amber);
    font-size: 18px; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s; line-height: 1;
    -webkit-tap-highlight-color: transparent;
  }
  .addon-add:active { background: var(--amber); color: #1a0f07; transform: scale(0.92); }
  .addon-add.tea-add { border-color: rgba(74,222,128,0.3); color: #4ade80; }
  .addon-add.tea-add:active { background: #4ade80; color: #052e16; }

  .section-label { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 3px; color: var(--amber); text-transform: uppercase; }
  .sub-note { font-size: 11px; color: rgba(255,255,255,0.22); font-family: 'DM Mono', monospace; letter-spacing: 1px; margin-bottom: 18px; margin-top: -8px; }

  /* ── MENU SECTION ── */
  .menu-section { background: var(--menu-bg); position: relative; overflow: hidden; }
  .menu-section::before {
    content: ''; position: absolute; inset: 0; pointer-events: none;
    background-image:
      radial-gradient(circle at 20% 50%, rgba(245,158,11,0.04) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(107,78,49,0.06) 0%, transparent 40%);
  }

  /* ── MOBILE MENU DRAWER ── */
  #mobile-menu {
    transform: translateY(-10px); opacity: 0;
    transition: transform 0.25s, opacity 0.25s;
    pointer-events: none;
  }
  #mobile-menu.open {
    transform: translateY(0); opacity: 1; pointer-events: all;
  }

  /* ── FLOATING CART BUTTON (mobile) ── */
  .float-cart {
    position: fixed; bottom: 20px; right: 16px; z-index: 999;
    background: var(--amber); color: #1a0f07;
    border-radius: 100px; padding: 12px 18px;
    font-family: 'DM Mono', monospace; font-weight: 700; font-size: 12px;
    box-shadow: 0 8px 24px rgba(245,158,11,0.5);
    display: none; align-items: center; gap: 8px;
    transition: all 0.3s; cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    border: none;
  }
  .float-cart.visible { display: flex; }
  .float-cart:active { transform: scale(0.96); }
  .float-cart-badge {
    background: #1a0f07; color: var(--amber);
    border-radius: 50%; width: 20px; height: 20px;
    font-size: 10px; display: flex; align-items: center; justify-content: center;
  }

  /* ── TOAST ── */
  #toast {
    position: fixed; z-index: 1000;
    bottom: 80px; left: 50%; transform: translateX(-50%) translateY(20px);
    padding: 12px 20px; border-radius: 100px;
    font-size: 13px; font-weight: 700;
    font-family: 'DM Mono', monospace;
    box-shadow: 0 8px 32px rgba(0,0,0,0.4);
    opacity: 0; pointer-events: none;
    transition: all 0.3s cubic-bezier(0.34,1.56,0.64,1);
    display: flex; align-items: center; gap: 8px;
    white-space: nowrap; max-width: 90vw;
    overflow: hidden; text-overflow: ellipsis;
  }
  #toast.show {
    opacity: 1; transform: translateX(-50%) translateY(0);
  }

  /* ── FORM INPUTS ── */
  .form-input {
    width: 100%;
    border: 1px solid rgba(255,255,255,0.15);
    border-radius: 16px; padding: 14px 18px;
    font-size: 14px; font-family: 'DM Sans', sans-serif;
    color: #fff; background: rgba(255,255,255,0.06);
    transition: border-color 0.2s, background 0.2s;
    outline: none; -webkit-appearance: none; appearance: none;
  }
  .form-input::placeholder { color: rgba(255,255,255,0.3); }
  .form-input:focus { border-color: var(--amber); background: rgba(255,255,255,0.09); }

  /* ── SCROLL INDICATOR ── */
  @keyframes bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(6px); } }
  .bounce { animation: bounce 1.2s infinite; }

  /* ── STAT CARD ── */
  .stat-card { text-align: center; }

  /* ── RESPONSIVE TWEAKS ── */
  @media (max-width: 640px) {
    .hero-title { font-size: clamp(2.4rem, 11vw, 4rem); line-height: 1.05; }
    .menu-section-pad { padding: 48px 0; }
    .section-pad { padding: 56px 0; }
  }
  @media (min-width: 641px) {
    .hero-title { font-size: clamp(3.5rem, 7vw, 5rem); }
    .menu-section-pad { padding: 80px 0; }
    .section-pad { padding: 80px 0; }
  }

  /* ── SMOOTH SECTION REVEAL ── */
  .reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.5s, transform 0.5s; }
  .reveal.in-view { opacity: 1; transform: translateY(0); }

  /* ── ACTIVE STATES FOR MOBILE ── */
  a, button { -webkit-tap-highlight-color: transparent; }
  textarea { resize: none; }
</style>
</head>
<body>

<!-- ═══════════════ NAVBAR ═══════════════ -->
<nav id="navbar" class="bg-[#2C1A0E] text-white sticky top-0 z-50 shadow-xl border-b border-white/5 transition-all">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 sm:py-4 flex items-center justify-between gap-3">

    <!-- Logo -->
    <a href="#home" class="flex items-center gap-2.5 flex-shrink-0">
      <img src="https://yt3.googleusercontent.com/gGr8qZyMBYbSYxTOyfIViMGbMh1DlXYp6uXyb9oOKK3Utnt50Kgpf3MJQZa2kIYPlP5Whc9RsQ=s900-c-k-c0x00ffffff-no-rj"
           alt="UZBELAS" class="w-9 h-9 sm:w-10 sm:h-10 object-cover rounded-2xl bean">
      <div>
        <h1 class="heading-font text-xl sm:text-2xl font-bold tracking-tight leading-none">UZBELAS COFFEE</h1>
        <p class="text-[#f59e0b] text-[9px] font-medium mono tracking-widest">COFFEE • O'ZBEKISTON</p>
      </div>
    </a>

    <!-- Desktop Nav -->
    <div class="hidden lg:flex items-center gap-7 text-sm font-medium">
      <a href="#home"      class="nav-link text-white/80 hover:text-white" data-i18n="nav_home">Bosh sahifa</a>
      <a href="#menu"      class="nav-link text-white/80 hover:text-white" data-i18n="nav_menu">Menyu</a>
      <a href="#about"     class="nav-link text-white/80 hover:text-white" data-i18n="nav_about">Biz haqimizda</a>
      <a href="#locations" class="nav-link text-white/80 hover:text-white" data-i18n="nav_locations">Joylashuv</a>
      <a href="#contact"   class="nav-link text-white/80 hover:text-white" data-i18n="nav_contact">Aloqa</a>
    </div>

    <!-- Right Controls -->
    <div class="flex items-center gap-2">
      <div class="lang-switcher">
        <button class="lang-btn active" onclick="setLang('uz',this)">UZ</button>
        <button class="lang-btn" onclick="setLang('ru',this)">RU</button>
        <button class="lang-btn" onclick="setLang('en',this)">EN</button>
      </div>
      <a href="#menu" class="hidden sm:flex px-4 py-2 bg-[#f59e0b] hover:bg-amber-400 text-[#2C1A0E] font-semibold rounded-full items-center gap-1.5 text-xs sm:text-sm transition-all">
        <i class="fas fa-mug-hot text-xs"></i>
        <span data-i18n="btn_order">Buyurtma</span>
      </a>
      <!-- Hamburger -->
      <button id="hamburger" class="lg:hidden w-10 h-10 flex items-center justify-center rounded-xl bg-white/8 text-white/80 transition-all active:bg-white/15" aria-label="Menu">
        <i class="fas fa-bars text-lg" id="ham-icon"></i>
      </button>
    </div>
  </div>

  <!-- Mobile Drawer -->
  <div id="mobile-menu" class="lg:hidden bg-[#2C1A0E]/98 backdrop-blur-xl border-t border-white/5 px-4 pb-5 pt-3">
    <div class="flex flex-col gap-1">
      <a href="#home"      class="mobile-nav-item flex items-center gap-3 py-3 px-4 rounded-xl text-white/75 hover:text-white hover:bg-white/5 text-sm font-medium transition-all" data-i18n="nav_home">Bosh sahifa</a>
      <a href="#menu"      class="mobile-nav-item flex items-center gap-3 py-3 px-4 rounded-xl text-white/75 hover:text-white hover:bg-white/5 text-sm font-medium transition-all" data-i18n="nav_menu">Menyu</a>
      <a href="#about"     class="mobile-nav-item flex items-center gap-3 py-3 px-4 rounded-xl text-white/75 hover:text-white hover:bg-white/5 text-sm font-medium transition-all" data-i18n="nav_about">Biz haqimizda</a>
      <a href="#locations" class="mobile-nav-item flex items-center gap-3 py-3 px-4 rounded-xl text-white/75 hover:text-white hover:bg-white/5 text-sm font-medium transition-all" data-i18n="nav_locations">Joylashuv</a>
      <a href="#contact"   class="mobile-nav-item flex items-center gap-3 py-3 px-4 rounded-xl text-white/75 hover:text-white hover:bg-white/5 text-sm font-medium transition-all" data-i18n="nav_contact">Aloqa</a>
    </div>
    <a href="#menu" class="mt-3 flex w-full py-3 bg-[#f59e0b] text-[#2C1A0E] font-bold rounded-2xl items-center justify-center gap-2 text-sm">
      <i class="fas fa-mug-hot"></i>
      <span data-i18n="btn_order">Buyurtma</span>
    </a>
  </div>
</nav>

<!-- ═══════════════ HERO ═══════════════ -->
<section id="home" class="hero-bg min-h-[100dvh] flex items-center text-white relative overflow-hidden">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-8 items-center py-20 sm:py-24 w-full">
    <div class="space-y-5 sm:space-y-7">
      <div class="inline-flex items-center gap-2.5 bg-white/15 backdrop-blur-xl px-4 py-2 rounded-full text-xs font-medium mono tracking-widest">
        <div class="w-2 h-2 bg-green-400 rounded-full animate-pulse flex-shrink-0"></div>
        TOSHKENT • O'ZBEKISTON
      </div>
      <h1 class="heading-font hero-title font-black leading-none tracking-tight">
        UZBELAS<br>COFFEE —<br>
        <span data-i18n="hero_with_you">SIZLAR BILAN</span><br>
        <span class="text-[#f59e0b]" data-i18n="hero_together">HAMNAFAS</span>
      </h1>
      <p class="text-base sm:text-lg text-white/70 max-w-md leading-relaxed" data-i18n="hero_desc">
        Mehr bilan tayyorlangan kofe, mazali lahzalar va do'stlar bilan o'tkaziladigan eng yaxshi vaqt.
      </p>
      <div class="flex flex-wrap gap-3 pt-1">
        <a href="#menu" class="px-6 py-3.5 sm:px-8 sm:py-4 bg-[#f59e0b] hover:bg-amber-300 active:bg-amber-500 text-[#2C1A0E] text-sm sm:text-base font-bold rounded-full flex items-center gap-2 shadow-xl transition-all">
          <i class="fas fa-mug-hot"></i>
          <span data-i18n="btn_see_menu">Menyuni ko'rish</span>
        </a>
        <a href="#locations" class="px-6 py-3.5 sm:px-8 sm:py-4 border border-white/30 hover:bg-white/10 active:bg-white/20 text-sm sm:text-base font-medium rounded-full transition-all" data-i18n="btn_find_us">Bizni toping</a>
      </div>
      <div class="flex items-center gap-4 text-sm pt-1">
        <div class="flex -space-x-1.5">
          <div class="w-8 h-8 bg-white/20 rounded-xl flex items-center justify-center text-sm backdrop-blur">☕</div>
          <div class="w-8 h-8 bg-white/20 rounded-xl flex items-center justify-center text-sm backdrop-blur">🍵</div>
          <div class="w-8 h-8 bg-white/20 rounded-xl flex items-center justify-center text-sm backdrop-blur">🥤</div>
        </div>
        <p class="text-white/75 text-xs sm:text-sm">
          4.98 ★ — 100 <span data-i18n="reviews">ta sharh</span><br>
          <span class="text-[#f59e0b]" data-i18n="hero_rank">O'zbekistonda #1 kofe joyi</span>
        </p>
      </div>
    </div>
    <div class="hidden md:flex justify-end">
      <div class="w-64 h-64 lg:w-80 lg:h-80 bg-white/10 backdrop-blur-3xl rounded-[3rem] border border-white/20 flex items-center justify-center text-[120px] lg:text-[160px] shadow-2xl">☕</div>
    </div>
  </div>
  <div class="absolute bottom-6 left-1/2 -translate-x-1/2 flex flex-col items-center text-white/40 text-xs mono">
    <p class="mb-1 tracking-widest text-[10px]" data-i18n="scroll_down">PASTGA SURING</p>
    <i class="fas fa-chevron-down bounce text-base"></i>
  </div>
</section>

<!-- ═══════════════ ABOUT ═══════════════ -->
<section id="about" class="section-pad bg-[#f8f1e3]">
  <div class="max-w-7xl mx-auto px-4 sm:px-6">
    <div class="grid md:grid-cols-2 gap-10 lg:gap-16 items-center">
      <div class="reveal">
        <span class="inline-block px-4 py-1.5 bg-[#2C1A0E] text-white text-xs mono tracking-widest rounded-full" data-i18n="about_since">2026-YILDAN BERI</span>
        <h2 class="heading-font text-4xl sm:text-5xl font-black text-[#2C1A0E] mt-4 leading-tight" data-i18n="about_title">O'zbekistondagi yangi kofe brendi</h2>
        <p class="mt-5 text-sm sm:text-base text-[#6B4E31] leading-relaxed" data-i18n="about_desc">
          Toshkentning markazida joylashgan UZBELAS Coffee — bu shunchaki kofe do'koni emas. Bu do'stlar, mashinalar va mazali lahzalar joyi.
        </p>
        <div class="mt-8 grid grid-cols-3 gap-4">
          <div class="stat-card">
            <div class="heading-font text-3xl sm:text-4xl font-black text-[#f59e0b]">100+</div>
            <div class="text-xs text-[#6B4E31] mt-1 mono tracking-wide" data-i18n="stat_guests">MEHMONLAR</div>
          </div>
          <div class="stat-card">
            <div class="heading-font text-3xl sm:text-4xl font-black text-[#f59e0b]">25+</div>
            <div class="text-xs text-[#6B4E31] mt-1 mono tracking-wide" data-i18n="stat_drinks">ICHIMLIK TURI</div>
          </div>
          <div class="stat-card">
            <div class="heading-font text-3xl sm:text-4xl font-black text-[#f59e0b]">1</div>
            <div class="text-xs text-[#6B4E31] mt-1 mono tracking-wide" data-i18n="stat_branches">FILIAL</div>
          </div>
        </div>
      </div>
      <div class="relative reveal">
        <div class="bg-white rounded-3xl p-4 sm:p-6 shadow-2xl">
          <img src="https://static56.tgcnt.ru/posts/_0/a1/a11773c5c35169b7016e81f763ca7a95.jpg"
               alt="UZBELAS" class="w-full rounded-2xl">
          <div class="absolute -bottom-4 -right-4 sm:-bottom-5 sm:-right-5 bg-[#2C1A0E] text-white px-4 py-2.5 sm:px-5 sm:py-3 rounded-2xl flex items-center gap-2.5 shadow-xl">
            <i class="fas fa-award text-xl sm:text-2xl text-[#f59e0b]"></i>
            <div>
              <p class="font-semibold text-xs sm:text-sm" data-i18n="award_title">Best Coffee in Uzbekistan</p>
        
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════ MENU ═══════════════ -->
<section id="menu" class="menu-section menu-section-pad">
  <div class="max-w-7xl mx-auto px-4 sm:px-6">

    <!-- Header -->
    <div class="flex flex-col gap-6 mb-8 sm:mb-12 reveal">
      <div>
        <p class="section-label mb-2" data-i18n="menu_label">— To'liq menyu —</p>
        <h2 class="heading-font text-5xl sm:text-6xl font-black text-white leading-none" data-i18n="menu_title">Menyu</h2>
        <p class="text-white/40 text-sm mt-2 leading-relaxed" data-i18n="menu_subtitle">Har bir ichimlik — o'z hikoyasiga ega.</p>
      </div>
      <!-- Scrollable Tabs -->
      <div class="cat-tabs-wrap">
        <div class="cat-tabs">
          <button class="cat-tab active" data-cat="all" data-i18n="tab_all">Barchasi</button>
          <button class="cat-tab" data-cat="hot" data-i18n="tab_hot">☕ Issiq kofe</button>
          <button class="cat-tab" data-cat="cold" data-i18n="tab_cold">🧊 Sovuq kofe</button>
          <button class="cat-tab" data-cat="tea" data-i18n="tab_tea">🍵 Choy</button>
          <button class="cat-tab" data-cat="lemon" data-i18n="tab_lemon">🍋 Limonad</button>
          <button class="cat-tab" data-cat="fresh" data-i18n="tab_fresh">🍊 Fresh</button>
          <button class="cat-tab" data-cat="shake" data-i18n="tab_shake">🥤 Milkshek</button>
          <button class="cat-tab" data-cat="addon" data-i18n="tab_addon">✦ Qo'shimcha</button>
        </div>
      </div>
    </div>

    <!-- HOT COFFEE -->
    <div data-section="hot" class="mb-12 reveal">
      <div class="cat-section-head">
        <div class="cat-icon-box">☕</div>
        <span class="cat-section-name" data-i18n="hot_title">Issiq Kofe</span>
        <span class="cat-count" data-i18n="hot_count">7 TA TAOM</span>
      </div>
      <div class="menu-grid">
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1510591509098-f4fdc6d0ff04?w=600&q=80" alt="Espresso" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
            <div class="card-badge" data-i18n="badge_popular">Eng mashhur</div>
          </div>
          <div class="card-body">
            <div class="card-name">Espresso</div>
            <div class="card-desc" data-i18n="espresso_desc">O'zbekistonning o'ziga xos brend — kardamon notalari bilan boyitilgan.</div>
            <div class="card-footer">
              <div class="card-price">25 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Espresso','25 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1551030173-122aabc4489c?w=600&q=80" alt="Americano" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name">Americano</div>
            <div class="card-desc" data-i18n="americano_desc">Klassik espresso va toza suv — har doim to'g'ri tanlov.</div>
            <div class="card-footer">
              <div class="card-price">30 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Americano','30 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1561882468-9110e03e0f78?w=600&q=80" alt="Latte" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name">Latte</div>
            <div class="card-desc" data-i18n="latte_desc">Yumshoq sut ko'pigi va espresso — baxt bir chashkada.</div>
            <div class="card-footer">
              <div class="card-price">35 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Latte','35 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://thumbs.dreamstime.com/b/raf-coffee-lavender-syrup-flowers-glass-goblet-selective-focus-copy-space-252327723.jpg" alt="Raf Lavanda" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
            <div class="card-badge">Signature</div>
          </div>
          <div class="card-body">
            <div class="card-name">Raf Lavanda</div>
            <div class="card-desc" data-i18n="raf_desc">Lavanda sirop va qaymoq — boshqa joylarda topa olmaysiz.</div>
            <div class="card-footer">
              <div class="card-price">45 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Raf Lavanda','45 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1542990253-0d0f5be5f0ed?w=600&q=80" alt="Issiq Shokolad" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name" data-i18n="hotchoc_name">Issiq Shokolad</div>
            <div class="card-desc" data-i18n="hotchoc_desc">Shokolad va sutli krem — qish kunlarining eng yaxshi do'sti.</div>
            <div class="card-footer">
              <div class="card-price">40 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Issiq Shokolad','40 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1498804103079-a6351b050096?w=600&q=80" alt="Glyase" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name">Glyase</div>
            <div class="card-desc" data-i18n="glyase_desc">Issiq espresso va muzqaymoq — kontrast ta'mning maftuni.</div>
            <div class="card-footer">
              <div class="card-price">35 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Glyase','35 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=600&q=80" alt="Cappuccino" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name">Cappuccino</div>
            <div class="card-desc" data-i18n="capp_desc">Qalin sut ko'pigi, espresso va asal — italyan klassikasining O'zbek versiyasi.</div>
            <div class="card-footer">
              <div class="card-price">35 000 so'm</div>
              <button class="order-btn" onclick="addToCart('Cappuccino','35 000')" data-i18n="btn_add">+ Buyurtma</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- COLD COFFEE -->
    <div data-section="cold" class="mb-12 reveal">
      <div class="cat-section-head">
        <div class="cat-icon-box">🧊</div>
        <span class="cat-section-name" data-i18n="cold_title">Sovuq Kofe</span>
        <span class="cat-count" data-i18n="cold_count">4 TA TAOM</span>
      </div>
      <div class="menu-grid">
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1559496417-e7f25cb247f3?w=600&q=80" alt="Ice Americano" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
            <div class="card-badge" data-i18n="badge_popular">Eng mashhur</div>
          </div>
          <div class="card-body">
            <div class="card-name">Ice Americano</div>
            <div class="card-desc" data-i18n="iceam_desc">Sovuq muz va yangi espresso — yozgi dam olishning eng yaxshi tanlovi.</div>
            <div class="card-footer"><div class="card-price">35 000 so'm</div><button class="order-btn" onclick="addToCart('Ice Americano','35 000')" data-i18n="btn_add">+ Buyurtma</button></div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=600&q=80" alt="Ice Cappuccino" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name">Ice Cappuccino</div>
            <div class="card-desc" data-i18n="icecapp_desc">Sovuq sut ko'pigi va espresso — yozgi kafe madaniyatining ramzi.</div>
            <div class="card-footer"><div class="card-price">40 000 so'm</div><button class="order-btn" onclick="addToCart('Ice Cappuccino','40 000')" data-i18n="btn_add">+ Buyurtma</button></div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://simplyhomecooked.com/wp-content/uploads/2025/07/caramel-frappuccino-recipe-2.jpg" alt="Frappuccino" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
            <div class="card-badge">Signature</div>
          </div>
          <div class="card-body">
            <div class="card-name">Frappuccino</div>
            <div class="card-desc" data-i18n="frapp_desc">Krem, muz va espresso — bir qultumda yoz.</div>
            <div class="card-footer"><div class="card-price">55 000 so'm</div><button class="order-btn" onclick="addToCart('Frappuccino','55 000')" data-i18n="btn_add">+ Buyurtma</button></div>
          </div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap">
            <img src="https://images.unsplash.com/photo-1527156231393-7023794f363c?w=600&q=80" alt="Ice Latte" class="card-img" loading="lazy">
            <div class="card-img-overlay"></div>
          </div>
          <div class="card-body">
            <div class="card-name">Ice Latte</div>
            <div class="card-desc" data-i18n="icelatte_desc">Sovuq sut va espresso — yumshoq, silliq va ruhlantirgich.</div>
            <div class="card-footer"><div class="card-price">45 000 so'm</div><button class="order-btn" onclick="addToCart('Ice Latte','45 000')" data-i18n="btn_add">+ Buyurtma</button></div>
          </div>
        </div>
      </div>
    </div>

    <!-- TEA -->
    <div data-section="tea" class="mb-12 reveal">
      <div class="sec-divider"><div class="sec-divider-line green"></div><span class="sec-divider-label green" data-i18n="tea_divider">choy bo'limi</span><div class="sec-divider-line green"></div></div>
      <div class="cat-section-head">
        <div class="cat-icon-box green">🍵</div>
        <span class="cat-section-name" data-i18n="tea_title">Choylar</span>
        <span class="cat-count" data-i18n="tea_count">5 TA TAOM</span>
      </div>
      <p class="sub-note" data-i18n="tea_subnote">Tabiiy mevalar va o'tlardan tayyorlangan issiq choylar</p>
      <div class="menu-grid">
        <div class="menu-card">
          <div class="card-img-wrap"><img src="https://xabar.uz/static/crop/2/1/736_736_95_21080187.png" alt="Limon choy" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge tea">Classic</div></div>
          <div class="card-body"><div class="card-name" data-i18n="lemontea_name">Limon Choy</div><div class="card-desc" data-i18n="lemontea_desc">Yangi limon bilan qaynatilgan issiq choy — har kuni boshlanishning eng yaxshi yo'li.</div><div class="card-footer"><div class="card-price">20 000 so'm</div><button class="order-btn tea-btn" onclick="addToCart('Limon Choy','20 000')" data-i18n="btn_add">+ Buyurtma</button></div></div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap"><img src="https://miramandirestaurant.uz/images/products/big/2024-08-09-14-39-04_1a3dd67ea195bc7e5824409dcc3bff50.png" alt="Mevali choy" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge tea" data-i18n="badge_fav">Eng sevimli</div></div>
          <div class="card-body"><div class="card-name" data-i18n="fruittea_name">Mevali Choy</div><div class="card-desc" data-i18n="fruittea_desc">Malina va yovvoyi meva aralashmasi — rang-barang va shirin, nozik va xushbo'y.</div><div class="card-footer"><div class="card-price">30 000 so'm</div><button class="order-btn tea-btn" onclick="addToCart('Mevali Choy','30 000')" data-i18n="btn_add">+ Buyurtma</button></div></div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap"><img src="https://images.unsplash.com/photo-1571934811356-5cc061b6821f?w=600&q=80" alt="Imbir choy" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge tea" data-i18n="badge_healthy">Foydali</div></div>
          <div class="card-body"><div class="card-name" data-i18n="gingertea_name">Imbir Choyi</div><div class="card-desc" data-i18n="gingertea_desc">Yangi imbir — immunitetni mustahkamlovchi va ruhlantirgich issiq ichimlik.</div><div class="card-footer"><div class="card-price">30 000 so'm</div><button class="order-btn tea-btn" onclick="addToCart('Imbir Choy','30 000')" data-i18n="btn_add">+ Buyurtma</button></div></div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap"><img src="https://icecream.market/upload/resize_cache/iblock/b82/500_500_1/06hr007nbxrb4729movd66h9a69mgsym.webp" alt="Mango Marakuya" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge tea">Signature</div></div>
          <div class="card-body"><div class="card-name">Mango Marakuya</div><div class="card-desc" data-i18n="mango_desc">Tropik mango va marakuya mevalari — egzotik ta'm, bir qultumda sayohat.</div><div class="card-footer"><div class="card-price">35 000 so'm</div><button class="order-btn tea-btn" onclick="addToCart('Mango Marakuya','35 000')" data-i18n="btn_add">+ Buyurtma</button></div></div>
        </div>
        <div class="menu-card">
          <div class="card-img-wrap"><img src="https://images.unsplash.com/photo-1544787219-7f47ccb76574?w=600&q=80" alt="Shipovnik" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge tea" data-i18n="badge_vitamin">Vitaminli</div></div>
          <div class="card-body"><div class="card-name" data-i18n="rosehip_name">Shipovnik Choy</div><div class="card-desc" data-i18n="rosehip_desc">Vitamin C ga boy shipovnik mevasidan tayyorlangan — mazali va shifobaxsh ichimlik.</div><div class="card-footer"><div class="card-price">30 000 so'm</div><button class="order-btn tea-btn" onclick="addToCart('Shipovnik Choy','30 000')" data-i18n="btn_add">+ Buyurtma</button></div></div>
        </div>
      </div>
      <!-- Tea addons -->
      <div class="mt-6">
        <div class="flex items-center gap-3 mb-4">
          <div class="cat-icon-box green" style="width:30px;height:30px;font-size:13px">✦</div>
          <span style="font-family:'Playfair Display',serif;font-size:17px;font-weight:700;color:#fff" data-i18n="tea_addons_title">Choy uchun qo'shimchalar</span>
          <span class="cat-count" data-i18n="tea_addons_count">3 TA</span>
        </div>
        <div class="addon-grid">
          <div class="addon-card"><div class="addon-icon tea-icon">🥛</div><div class="addon-info"><div class="addon-name" data-i18n="addon_milk">Sut</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add tea-add" onclick="addToCart('Sut','10 000')">+</button></div>
          <div class="addon-card"><div class="addon-icon tea-icon">🍯</div><div class="addon-info"><div class="addon-name" data-i18n="addon_honey">Asal</div><div class="addon-price">7 000 so'm</div></div><button class="addon-add tea-add" onclick="addToCart('Asal','7 000')">+</button></div>
          <div class="addon-card"><div class="addon-icon tea-icon">🫚</div><div class="addon-info"><div class="addon-name" data-i18n="addon_ginger">Imbir</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add tea-add" onclick="addToCart('Imbir','10 000')">+</button></div>
        </div>
      </div>
    </div>

    <!-- LEMONADE -->
    <div data-section="lemon" class="mb-12 reveal">
      <div class="sec-divider"><div class="sec-divider-line yellow"></div><span class="sec-divider-label yellow" data-i18n="lemon_divider">limonad bo'limi</span><div class="sec-divider-line yellow"></div></div>
      <div class="cat-section-head"><div class="cat-icon-box yellow">🍋</div><span class="cat-section-name" data-i18n="lemon_title">Limonadlar</span><span class="cat-count" data-i18n="lemon_count">4 TA TAOM</span></div>
      <p class="sub-note" data-i18n="lemon_subnote">Yangi mevalardan tayyorlangan sovuq limonadlar</p>
      <div class="menu-grid">
        <div class="menu-card"><div class="card-img-wrap"><img src="https://www.techikgroup.com/uploads/e1eef3071.png" alt="Mevali mix" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge lemon" data-i18n="badge_popular">Eng mashhur</div></div><div class="card-body"><div class="card-name" data-i18n="fruitmix_name">Mevali Mix</div><div class="card-desc" data-i18n="fruitmix_desc">Turli xil yangi mevalar aralashmasi — ranglar va ta'mlar bir stakanda.</div><div class="card-footer"><div class="card-price">40 000 so'm</div><button class="order-btn lemon-btn" onclick="addToCart('Mevali Mix','40 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRTbzM6j6tAYEWwJhrXyEymeb5SVZgyyhF11A&s" alt="Mango Marakuya limonad" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge lemon">Signature</div></div><div class="card-body"><div class="card-name">Mango-Marakuya</div><div class="card-desc" data-i18n="mangolemon_desc">Tropik mango va ekzotik marakuya — yozgi ta'mning eng yorqin ifodasi.</div><div class="card-footer"><div class="card-price">45 000 so'm</div><button class="order-btn lemon-btn" onclick="addToCart('Mango-Marakuya limonad','45 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="https://img.freepik.com/free-photo/glass-aloe-vera-juice-put-dark-floor_1150-28052.jpg?semt=ais_hybrid&w=740&q=80" alt="Aloe" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge lemon" data-i18n="badge_new">Yangi</div></div><div class="card-body"><div class="card-name">Aloe-Lemongrass</div><div class="card-desc" data-i18n="aloe_desc">Toza aloe — yangilanadigan, yengil va foydali ichimlik.</div><div class="card-footer"><div class="card-price">45 000 so'm</div><button class="order-btn lemon-btn" onclick="addToCart('Aloe-Lemongrass','45 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="https://leplaincanvas.com/wp-content/uploads/2017/03/molm_01.jpg" alt="Mandarin malina" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge lemon" data-i18n="badge_winter">Qishki ta'm</div></div><div class="card-body"><div class="card-name" data-i18n="mandarin_name">Mandarin va Malina</div><div class="card-desc" data-i18n="mandarin_desc">Shirin mandarin va nordon malina — issiq-sovuq kontrast bir piyolada.</div><div class="card-footer"><div class="card-price">45 000 so'm</div><button class="order-btn lemon-btn" onclick="addToCart('Mandarin va Malina','45 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
      </div>
    </div>

    <!-- FRESH -->
    <div data-section="fresh" class="mb-12 reveal">
      <div class="sec-divider"><div class="sec-divider-line teal"></div><span class="sec-divider-label teal" data-i18n="fresh_divider">fresh bo'limi</span><div class="sec-divider-line teal"></div></div>
      <div class="cat-section-head"><div class="cat-icon-box teal">🍊</div><span class="cat-section-name" data-i18n="fresh_title">Fresh Sharbatlar</span><span class="cat-count" data-i18n="fresh_count">4 TA TAOM</span></div>
      <p class="sub-note" data-i18n="fresh_subnote">Yangi siqilgan tabiiy meva sharbatlari — hech qanday qo'shimchasiz</p>
      <div class="menu-grid">
        <div class="menu-card"><div class="card-img-wrap"><img src="https://images.unsplash.com/photo-1600271886742-f049cd451bba?w=600&q=80" alt="Apelsin" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge fresh" data-i18n="badge_popular">Eng mashhur</div></div><div class="card-body"><div class="card-name" data-i18n="orange_name">Apelsin</div><div class="card-desc" data-i18n="orange_desc">Yangi siqilgan apelsin sharbati — vitamin C va kuch manbai, har kuni.</div><div class="card-footer"><div class="card-price">60 000 so'm</div><button class="order-btn fresh-btn" onclick="addToCart('Apelsin Fresh','60 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="data:image/jpeg;base64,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" alt="Olma" class="card-img" loading="lazy"><div class="card-img-overlay"></div></div><div class="card-body"><div class="card-name" data-i18n="apple_name">Olma</div><div class="card-desc" data-i18n="apple_desc">Toza olma sharbati — shirin, foydali va hushtak chalgan ta'm.</div><div class="card-footer"><div class="card-price">50 000 so'm</div><button class="order-btn fresh-btn" onclick="addToCart('Olma Fresh','50 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="data:image/jpeg;base64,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" alt="Apelsin Olma" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge fresh">Mix</div></div><div class="card-body"><div class="card-name" data-i18n="orangeapple_name">Apelsin va Olma</div><div class="card-desc" data-i18n="orangeapple_desc">Apelsin va olma birikmasidan tayyorlangan foydali va mazali fresh.</div><div class="card-footer"><div class="card-price">55 000 so'm</div><button class="order-btn fresh-btn" onclick="addToCart('Apelsin va Olma Fresh','55 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="https://images.unsplash.com/photo-1623065422902-30a2d299bbe4?w=600&q=80" alt="Sabzi Olma" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge fresh" data-i18n="badge_healthy">Foydali</div></div><div class="card-body"><div class="card-name" data-i18n="carrotapple_name">Sabzi va Olma</div><div class="card-desc" data-i18n="carrotapple_desc">Sabzi va olma kombinatsiyasi — organizmni tozalovchi va ruhlantirgich.</div><div class="card-footer"><div class="card-price">45 000 so'm</div><button class="order-btn fresh-btn" onclick="addToCart('Sabzi va Olma Fresh','45 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
      </div>
    </div>

    <!-- MILKSHAKE -->
    <div data-section="shake" class="mb-12 reveal">
      <div class="sec-divider"><div class="sec-divider-line purple"></div><span class="sec-divider-label purple" data-i18n="shake_divider">milkshek bo'limi</span><div class="sec-divider-line purple"></div></div>
      <div class="cat-section-head"><div class="cat-icon-box purple">🥤</div><span class="cat-section-name" data-i18n="shake_title">Milksheklar</span><span class="cat-count" data-i18n="shake_count">3 TA TAOM</span></div>
      <p class="sub-note" data-i18n="shake_subnote">Qalin sut va muzqaymoqdan tayyorlangan kreml ichimliklar</p>
      <div class="menu-grid">
        <div class="menu-card"><div class="card-img-wrap"><img src="data:image/jpeg;base64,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" alt="Classic Milkshake" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge shake">Classic</div></div><div class="card-body"><div class="card-name" data-i18n="classicshake_name">Classic Milkshek</div><div class="card-desc" data-i18n="classicshake_desc">Sof sut va vanilya muzqaymoqdan — to'yimli, qalin va har doim to'g'ri tanlov.</div><div class="card-footer"><div class="card-price">40 000 so'm</div><button class="order-btn shake-btn" onclick="addToCart('Classic Milkshek','40 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="data:image/jpeg;base64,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" alt="Bananli" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge shake" data-i18n="badge_fav">Eng sevimli</div></div><div class="card-body"><div class="card-name" data-i18n="bananashake_name">Bananli Milkshek</div><div class="card-desc" data-i18n="bananashake_desc">Pishiq banan va sutli muzqaymoq — qo'shimcha energiya uchun eng yaxshi tanlov.</div><div class="card-footer"><div class="card-price">45 000 so'm</div><button class="order-btn shake-btn" onclick="addToCart('Bananli Milkshek','45 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
        <div class="menu-card"><div class="card-img-wrap"><img src="https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=600&q=80" alt="OREO" class="card-img" loading="lazy"><div class="card-img-overlay"></div><div class="card-badge shake">Signature</div></div><div class="card-body"><div class="card-name">OREO Milkshek</div><div class="card-desc" data-i18n="oreoshake_desc">OREO pecheneyi va sutli krem — bolalardan kattalargacha hamma yoqtiradigan ta'm.</div><div class="card-footer"><div class="card-price">50 000 so'm</div><button class="order-btn shake-btn" onclick="addToCart('OREO Milkshek','50 000')" data-i18n="btn_add">+ Buyurtma</button></div></div></div>
      </div>
    </div>

    <!-- ADD-ONS -->
    <div data-section="addon" class="reveal">
      <div class="cat-section-head"><div class="cat-icon-box">✦</div><span class="cat-section-name" data-i18n="addons_title">Qo'shimchalar & Siroplar</span><span class="cat-count" data-i18n="addons_count">5 TA</span></div>
      <div class="addon-grid">
        <div class="addon-card"><div class="addon-icon">🍮</div><div class="addon-info"><div class="addon-name" data-i18n="addon_caramel">Achchiq Caramel</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add" onclick="addToCart('Caramel sirop','10 000')">+</button></div>
        <div class="addon-card"><div class="addon-icon">💜</div><div class="addon-info"><div class="addon-name" data-i18n="addon_lavender">Lavanda</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add" onclick="addToCart('Lavanda sirop','10 000')">+</button></div>
        <div class="addon-card"><div class="addon-icon">🥥</div><div class="addon-info"><div class="addon-name" data-i18n="addon_coconut">Kakos suti</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add" onclick="addToCart('Kakos suti','10 000')">+</button></div>
        <div class="addon-card"><div class="addon-icon">🌰</div><div class="addon-info"><div class="addon-name" data-i18n="addon_hazelnut">O'rmon yong'og'i</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add" onclick="addToCart('Yongok sirop','10 000')">+</button></div>
        <div class="addon-card"><div class="addon-icon">🥛</div><div class="addon-info"><div class="addon-name" data-i18n="addon_lactose">Laktozasiz sut</div><div class="addon-price">10 000 so'm</div></div><button class="addon-add" onclick="addToCart('Laktozasiz sut','10 000')">+</button></div>
      </div>
    </div>

  </div>
</section>

<!-- ═══════════════ LOCATIONS ═══════════════ -->
<section id="locations" class="section-pad bg-[#f8f1e3]">
  <div class="max-w-7xl mx-auto px-4 sm:px-6">
    <h2 class="heading-font text-4xl sm:text-5xl font-black text-center text-[#2C1A0E] mb-8 sm:mb-12 reveal" data-i18n="locations_title">Joylashuvimiz</h2>
    <div class="max-w-sm mx-auto bg-white rounded-3xl p-6 sm:p-8 shadow-xl reveal">
      <div class="flex items-start gap-3 mb-4">
        <div class="w-10 h-10 bg-amber-100 rounded-2xl flex items-center justify-center text-lg flex-shrink-0 mt-0.5">📍</div>
        <div>
          <h3 class="text-base sm:text-lg font-semibold text-[#2C1A0E]" data-i18n="branch_name">Mirzo Ulug'bek Filiali</h3>
          <p class="text-xs text-[#6B4E31] mono tracking-wide mt-0.5">TOSHKENT</p>
        </div>
      </div>
      <p class="text-[#6B4E31] text-sm" data-i18n="branch_address">Toshkent, Mirzo Ulug'bek, Issiqsuv ko'chasi, 25/19</p>
      <div class="flex items-center gap-2 mt-4 text-sm text-[#6B4E31]">
        <i class="fas fa-clock text-amber-500 flex-shrink-0"></i>
        <span>10:00 — 02:00</span>
      
      </div>
      <a href="https://maps.app.goo.gl/uB4XGvR1JXhLnBTU7" target="_blank" class="mt-5 flex items-center justify-center gap-2 py-3 bg-[#2C1A0E] text-white rounded-2xl text-sm font-semibold hover:bg-[#3d2514] transition-colors active:opacity-80">
        <i class="fas fa-map-marker-alt text-amber-400"></i>
        <span data-i18n="open_maps">Xaritada ochish</span>
      </a>
    </div>
  </div>
</section>

<!-- ═══════════════ CONTACT ═══════════════ -->
<section id="contact" class="section-pad bg-[#2C1A0E] text-white">
  <div class="max-w-7xl mx-auto px-4 sm:px-6">
    <div class="grid md:grid-cols-2 gap-10 lg:gap-16">
      <div class="reveal">
        <p class="section-label mb-3" data-i18n="contact_label">— Xabar yuboring —</p>
        <h2 class="heading-font text-4xl sm:text-5xl font-black mb-5" data-i18n="contact_title">Biz bilan bog'laning</h2>
        <p class="text-white/50 mb-8 text-sm leading-relaxed" data-i18n="contact_desc">Kofe ichishni xohlaysizmi? Yoki shunchaki suhbatlashamizmi? ☕</p>
        <form class="space-y-4" onsubmit="handleSubmit(event)">
          <input type="text" data-i18n-ph="form_name" placeholder="Ismingiz" class="form-input">
          <input type="tel" placeholder="+998 __ ___ __ __" class="form-input">
          <textarea data-i18n-ph="form_msg" placeholder="Xabaringiz..." rows="4" class="form-input"></textarea>
          <button type="submit" class="w-full py-4 bg-[#f59e0b] hover:bg-amber-400 active:bg-amber-600 text-[#2C1A0E] text-sm font-bold rounded-2xl flex items-center justify-center gap-3 transition-all">
            <span data-i18n="btn_send">Yuborish</span>
            <i class="fas fa-paper-plane"></i>
          </button>
        </form>
      </div>
      <div class="flex items-center justify-center reveal">
        <div class="text-center">
          <div class="text-8xl sm:text-[120px] leading-none mb-5">☕</div>
          <p class="text-xl sm:text-2xl font-medium heading-font" data-i18n="contact_cta">Toshkentda biz bilan<br>uchrashishni istaysizmi?</p>
          <a href="tel:+998908200890" class="block mt-5 text-amber-400 mono text-sm tracking-wide hover:text-amber-300 transition-colors">+998 (90) 788-77-16</a>
          <p class="text-white/30 text-xs mt-2 mono tracking-widest">coffeebyuzbelas</p>
          <div class="flex justify-center gap-5 mt-6 text-xl">
            <a href="#" class="text-white/40 hover:text-[#f59e0b] active:text-amber-400 transition-colors"><i class="fab fa-instagram"></i></a>
            <a href="#" class="text-white/40 hover:text-[#f59e0b] active:text-amber-400 transition-colors"><i class="fab fa-telegram"></i></a>
            <a href="#" class="text-white/40 hover:text-[#f59e0b] active:text-amber-400 transition-colors"><i class="fab fa-tiktok"></i></a>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══════════════ FOOTER ═══════════════ -->
<footer class="bg-[#1a0f07] text-white/40 py-10 border-t border-white/5">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center">
    <div class="flex items-center justify-center gap-3 mb-5">
      <img src="https://yt3.googleusercontent.com/gGr8qZyMBYbSYxTOyfIViMGbMh1DlXYp6uXyb9oOKK3Utnt50Kgpf3MJQZa2kIYPlP5Whc9RsQ=s900-c-k-c0x00ffffff-no-rj"
           alt="UZBELAS" class="w-7 h-7 object-cover rounded-xl">
      <h1 class="heading-font text-2xl font-bold text-white">UZBELAS</h1>
    </div>
    <p class="text-xs mono tracking-widest" data-i18n="footer_copy">© 2026 UZBELAS COFFEE</p>
    <p class="text-xs mt-1.5 mono tracking-widest">O'ZBEKISTON • TOSHKENT</p>
    <p class="text-xs mt-1 mono tracking-widest opacity-60">MADE BY ERGASHEV FOZILJON • telegram @Ergashev_Foziljon</p>
  </div>
</footer>

<!-- FLOATING CART (mobile) -->
<button id="float-cart" class="float-cart" onclick="scrollToMenu()">
  <i class="fas fa-mug-hot text-base"></i>
  <span id="float-label" data-i18n="btn_order">Buyurtma</span>
  <div class="float-cart-badge" id="cart-count">0</div>
</button>

<!-- TOAST -->
<div id="toast">
  <i class="fas fa-check-circle flex-shrink-0"></i>
  <span id="toast-msg"></span>
</div>

<script>
// ══════════════════════════════════════════════
//  TRANSLATIONS
// ══════════════════════════════════════════════
const T = {
  uz: {
    nav_home:"Bosh sahifa",nav_menu:"Menyu",nav_about:"Biz haqimizda",nav_locations:"Joylashuv",nav_contact:"Aloqa",
    btn_order:"Buyurtma",hero_with_you:"SIZLAR BILAN",hero_together:"HAMNAFAS",
    hero_desc:"Mehr bilan tayyorlangan kofe, mazali lahzalar va do'stlar bilan o'tkaziladigan eng yaxshi joy.",
    btn_see_menu:"Menyuni ko'rish",btn_find_us:"Bizni toping",reviews:"ta sharh",
    hero_rank:"O'zbekistonda #1 kofe joyi",scroll_down:"PASTGA SURING",
    about_since:"2026-YILDAN BERI",about_title:"O'zbekistondagi yangi kofe brendi",
    about_desc:"Toshkentning markazida joylashgan UZBELAS Coffee — bu shunchaki kofe do'koni emas. Bu do'stlar, mashinalar va mazali lahzalar joyi.",
    stat_guests:"MEHMONLAR",stat_drinks:"ICHIMLIK TURI",stat_branches:"FILIAL",
    award_title:"Best Coffee in Uzbekistan",award_source:"— TripAdvisor & Google 2025",
    menu_label:"— To'liq menyu —",menu_title:"Menyu",menu_subtitle:"Har bir ichimlik — o'z hikoyasiga ega.",
    tab_all:"Barchasi",tab_hot:"☕ Issiq kofe",tab_cold:"🧊 Sovuq kofe",tab_tea:"🍵 Choy",
    tab_lemon:"🍋 Limonad",tab_fresh:"🍊 Fresh",tab_shake:"🥤 Milkshek",tab_addon:"✦ Qo'shimcha",
    hot_title:"Issiq Kofe",hot_count:"7 TA TAOM",badge_popular:"Eng mashhur",btn_add:"+ Buyurtma",
    espresso_desc:"O'zbekistonning o'ziga xos brend — kardamon notalari bilan boyitilgan.",
    americano_desc:"Classic espresso va toza suv — har doim to'g'ri tanlov.",
    latte_desc:"Yumshoq sut ko'pigi va espresso — baxt bir chashkada.",
    raf_desc:"Lavanda sirop va qaymoq — boshqa joylarda topa olmaysiz.",
    hotchoc_name:"Issiq Shokolad",hotchoc_desc:"Shokolad va sutli krem — qish kunlarining eng yaxshi ichimligi.",
    glyase_desc:"Issiq espresso va muzqaymoq — kontrast ta'mning maftuni.",
    capp_desc:"Qalin sut ko'pigi, espresso va asal — italyan klassikasining O'zbek versiyasi.",
    cold_title:"Sovuq Kofe",cold_count:"4 TA TAOM",
    iceam_desc:"Sovuq muz va yangi espresso — yozgi dam olishning eng yaxshi yo'ldoshi.",
    icecapp_desc:"Sovuq sut ko'pigi va espresso — yozgi kafe madaniyatining ramzi.",
    frapp_desc:"Krem, muz va espresso — bir qultumda yoz.",
    icelatte_desc:"Sovuq sut va espresso — yumshoq, silliq va ruhlantirgich.",
    tea_divider:"choy bo'limi",tea_title:"Choylar",tea_count:"5 TA TAOM",
    tea_subnote:"Tabiiy mevalar va o'tlardan tayyorlangan issiq choylar",
    lemontea_name:"Limon Choy",lemontea_desc:"Yangi limon va asal bilan qaynatilgan issiq choy — har kuni boshlanishning eng yaxshi yo'li.",
    badge_fav:"Eng sevimli",fruittea_name:"Mevali Choy",fruittea_desc:"Malina va yovvoyi meva aralashmasi — rang-barang va shirin, nozik va xushbo'y.",
    badge_healthy:"Foydali",gingertea_name:"Imbir Choyi",gingertea_desc:"Yangi imbir — immunitetni mustahkamlovchi va ruhlantirgich issiq ichimlik.",
    mango_desc:"Tropik mango va marakuya mevalari — egzotik ta'm, bir qultumda sayohat.",
    badge_vitamin:"Vitaminli",rosehip_name:"Shipovnik Choy",rosehip_desc:"Vitamin C ga boy qizil itburun mevasidan tayyorlangan — mazali va shifobaxsh.",
    tea_addons_title:"Choy uchun qo'shimchalar",tea_addons_count:"3 TA",addon_milk:"Sut",addon_honey:"Asal",addon_ginger:"Imbir",
    lemon_divider:"limonad bo'limi",lemon_title:"Limonadlar",lemon_count:"4 TA TAOM",
    lemon_subnote:"Yangi mevalardan tayyorlangan sovuq limonadlar",
    fruitmix_name:"Mevali Mix",fruitmix_desc:"Turli xil yangi mevalar aralashmasi — ranglar va ta'mlar bir stakanda.",
    mangolemon_desc:"Tropik mango va ekzotik marakuya — yozgi ta'mning eng yorqin ifodasi.",
    badge_new:"Yangi",aloe_desc:"Toza aloe — yangilanadigan, yengil va foydali ichimlik.",
    badge_winter:"Qishki ta'm",mandarin_name:"Mandarin va Malina",mandarin_desc:"Shirin mandarin va nordon malina — issiq-sovuq kontrast bir piyolada.",
    fresh_divider:"fresh bo'limi",fresh_title:"Fresh Sharbatlar",fresh_count:"4 TA TAOM",
    fresh_subnote:"Yangi siqilgan tabiiy meva sharbatlari — hech qanday qo'shimchasiz",
    orange_name:"Apelsin",orange_desc:"Yangi siqilgan apelsin sharbati — vitamin C va kuch manbai, har kuni.",
    apple_name:"Olma",apple_desc:"Toza olma sharbati — shirin, foydali va hushtak chalgan ta'm.",
    orangeapple_name:"Apelsin & Olma",orangeapple_desc:"Apelsin va olma birikmasidan tayyorlangan foydali va mazali fresh.",
    carrotapple_name:"Sabzi va Olma",carrotapple_desc:"Sabzi va olma kombinatsiyasi — organizmni tozalovchi va ruhlantirgich.",
    shake_divider:"milkshek bo'limi",shake_title:"Milksheklar",shake_count:"3 TA TAOM",
    shake_subnote:"Qalin sut va muzqaymoqdan tayyorlangan kreml ichimliklar",
    classicshake_name:"Classic Milkshek",classicshake_desc:"Sof sut va vanilya muzqaymoqdan — to'yimli, qalin va har doim to'g'ri tanlov.",
    bananashake_name:"Bananli Milkshek",bananashake_desc:"Pishiq banan va sutli muzqaymoq — qo'shimcha energiya uchun eng yaxshi tanlov.",
    oreoshake_desc:"OREO pecheneyi va sutli krem — bolalardan kattalargacha hamma yoqtiradigan ta'm.",
    addons_title:"Qo'shimchalar & Siroplar",addons_count:"5 TA",
    addon_caramel:"Achchiq Caramel",addon_lavender:"Lavanda",addon_coconut:"Kakos suti",addon_hazelnut:"O'rmon yong'og'i",addon_lactose:"Laktozasiz sut",
    locations_title:"Joylashuvimiz",branch_name:"Mirzo Ulug'bek",
    branch_address:"Toshkent, Mirzo Ulug'bek, Issiqsuv ko'chasi, 25/19",
    open_maps:"Xaritada ochish",
    contact_label:"— Xabar yuboring —",contact_title:"Biz bilan bog'laning",
    contact_desc:"Kofe ichishni xohlaysizmi? Yoki shunchaki suhbatlashamizmi? ☕",
    form_name:"Ismingiz",form_msg:"Xabaringiz...",btn_send:"Yuborish",
    contact_cta:"Toshkentda biz bilan<br>uchrashishni istaysizmi?",
    footer_copy:"© 2026 UZBELAS COFFEE",
    toast_added:"qo'shildi ✓",toast_sent:"Xabar yuborildi ✓",
  },
  ru: {
    nav_home:"Главная",nav_menu:"Меню",nav_about:"О нас",nav_locations:"Расположение",nav_contact:"Контакты",
    btn_order:"Заказать",hero_with_you:"ВСЕГДА",hero_together:"С ВАМИ",
    hero_desc:"Кофе с любовью, вкусные моменты и лучшее время с друзьями.",
    btn_see_menu:"Смотреть меню",btn_find_us:"Найти нас",reviews:"отзывов",
    hero_rank:"#1 кофейня в Узбекистане",scroll_down:"ЛИСТАЙТЕ ВНИЗ",
    about_since:"С 2026 ГОДА",about_title:"Новый кофейный бренд в Узбекистане",
    about_desc:"UZBELAS Coffee в центре Ташкента — это не просто кофейня. Это место для друзей и вкусных моментов.",
    stat_guests:"ГОСТЕЙ",stat_drinks:"ВИДОВ НАПИТКОВ",stat_branches:"ФИЛИАЛ",
    award_title:"Лучший кофе в Узбекистане",award_source:"— TripAdvisor & Google 2025",
    menu_label:"— Полное меню —",menu_title:"Меню",menu_subtitle:"Каждый напиток — своя история.",
    tab_all:"Все",tab_hot:"☕ Горячий кофе",tab_cold:"🧊 Холодный кофе",tab_tea:"🍵 Чай",
    tab_lemon:"🍋 Лимонад",tab_fresh:"🍊 Фреш",tab_shake:"🥤 Милкшейк",tab_addon:"✦ Добавки",
    hot_title:"Горячий Кофе",hot_count:"7 ПОЗИЦИЙ",badge_popular:"Самый популярный",btn_add:"+ Заказать",
    espresso_desc:"Уникальный бленд Узбекистана — обогащённый нотками кардамона.",
    americano_desc:"Классический эспрессо и чистая вода — всегда правильный выбор.",
    latte_desc:"Нежная молочная пенка и эспрессо — счастье в одной чашке.",
    raf_desc:"Лавандовый сироп и сливки — не найдёте больше нигде.",
    hotchoc_name:"Горячий Шоколад",hotchoc_desc:"Шоколад и сливочный крем — лучший друг зимних дней.",
    glyase_desc:"Горячий эспрессо и мороженое — контраст вкусов.",
    capp_desc:"Густая молочная пенка, эспрессо и мёд — узбекская версия итальянской классики.",
    cold_title:"Холодный Кофе",cold_count:"4 ПОЗИЦИИ",
    iceam_desc:"Холодный лёд и свежий эспрессо — лучший компаньон летнего отдыха.",
    icecapp_desc:"Холодная молочная пенка и эспрессо — символ летней кофейной культуры.",
    frapp_desc:"Крем, лёд и эспрессо — лето в одном глотке.",
    icelatte_desc:"Холодное молоко и эспрессо — мягко, нежно и освежающе.",
    tea_divider:"раздел чая",tea_title:"Чаи",tea_count:"5 ПОЗИЦИЙ",
    tea_subnote:"Горячие чаи из натуральных фруктов и трав",
    lemontea_name:"Лимонный Чай",lemontea_desc:"Горячий чай с лимоном и мёдом — лучший старт каждого утра.",
    badge_fav:"Самый любимый",fruittea_name:"Фруктовый Чай",fruittea_desc:"Смесь малины и лесных ягод — яркий, сладкий и ароматный.",
    badge_healthy:"Полезный",gingertea_name:"Имбирный Чай",gingertea_desc:"Свежий имбирь — укрепляет иммунитет и заряжает энергией.",
    mango_desc:"Тропическое манго и маракуйя — экзотический вкус.",
    badge_vitamin:"Витаминный",rosehip_name:"Шиповниковый Чай",rosehip_desc:"Из плодов шиповника, богатых витамином C — вкусный и целебный.",
    tea_addons_title:"Добавки к чаю",tea_addons_count:"3 ШТ",addon_milk:"Молоко",addon_honey:"Мёд",addon_ginger:"Имбирь",
    lemon_divider:"раздел лимонада",lemon_title:"Лимонады",lemon_count:"4 ПОЗИЦИИ",
    lemon_subnote:"Холодные лимонады из свежих фруктов",
    fruitmix_name:"Фруктовый Микс",fruitmix_desc:"Смесь различных свежих фруктов — цвета и вкусы в одном стакане.",
    mangolemon_desc:"Тропическое манго и маракуйя — яркое воплощение летнего вкуса.",
    badge_new:"Новинка",aloe_desc:"Чистое алоэ — освежающий, лёгкий и полезный напиток.",
    badge_winter:"Зимний вкус",mandarin_name:"Мандарин и Малина",mandarin_desc:"Сладкий мандарин и кислая малина — контраст в одном бокале.",
    fresh_divider:"раздел фреш",fresh_title:"Свежие Соки",fresh_count:"4 ПОЗИЦИИ",
    fresh_subnote:"Свежевыжатые натуральные соки — без добавок",
    orange_name:"Апельсин",orange_desc:"Свежевыжатый апельсиновый сок — источник витамина C каждый день.",
    apple_name:"Яблоко",apple_desc:"Чистый яблочный сок — сладкий, полезный и освежающий.",
    orangeapple_name:"Апельсин & Яблоко",orangeapple_desc:"Из сочетания апельсина и яблока — полезный и вкусный фреш.",
    carrotapple_name:"Морковь и Яблоко",carrotapple_desc:"Комбинация моркови и яблока — очищающий и заряжающий напиток.",
    shake_divider:"раздел милкшейков",shake_title:"Милкшейки",shake_count:"3 ПОЗИЦИИ",
    shake_subnote:"Кремовые напитки из густого молока и мороженого",
    classicshake_name:"Классический Милкшейк",classicshake_desc:"Из чистого молока и ванильного мороженого — сытный, густой и правильный.",
    bananashake_name:"Банановый Милкшейк",bananashake_desc:"Спелый банан и молочное мороженое — лучший выбор для энергии.",
    oreoshake_desc:"Печенье OREO и сливочный крем — вкус для всей семьи.",
    addons_title:"Добавки & Сиропы",addons_count:"5 ШТ",
    addon_caramel:"Горький Карамель",addon_lavender:"Лаванда",addon_coconut:"Кокосовое молоко",addon_hazelnut:"Лесной орех",addon_lactose:"Безлактозное молоко",
    locations_title:"Наш Адрес",branch_name:"Мирзо Улугбек",
    branch_address:"Ташкент, Мирзо Улугбек, ул. Иссиксув, 25/19",
    open_maps:"Открыть на карте",
    contact_label:"— Напишите нам —",contact_title:"Свяжитесь с нами",
    contact_desc:"Хотите выпить кофе? Или просто поговорим? ☕",
    form_name:"Ваше имя",form_msg:"Ваше сообщение...",btn_send:"Отправить",
    contact_cta:"Хотите встретиться с нами<br>в Ташкенте?",
    footer_copy:"© 2026 UZBELAS COFFEE",
    toast_added:"добавлено ✓",toast_sent:"Сообщение отправлено ✓",
  },
  en: {
    nav_home:"Home",nav_menu:"Menu",nav_about:"About Us",nav_locations:"Locations",nav_contact:"Contact",
    btn_order:"Order",hero_with_you:"ALWAYS",hero_together:"WITH YOU",
    hero_desc:"Coffee made with love, delicious moments, and the best time with friends.",
    btn_see_menu:"View Menu",btn_find_us:"Find Us",reviews:"reviews",
    hero_rank:"#1 coffee spot in Uzbekistan",scroll_down:"SCROLL DOWN",
    about_since:"SINCE 2026",about_title:"A new coffee brand in Uzbekistan",
    about_desc:"Located in the heart of Tashkent, UZBELAS Coffee is more than a coffee shop — it's a place for friends and unforgettable moments.",
    stat_guests:"GUESTS",stat_drinks:"DRINK TYPES",stat_branches:"BRANCH",
    award_title:"Best Coffee in Uzbekistan",award_source:"— TripAdvisor & Google 2025",
    menu_label:"— Full menu —",menu_title:"Menu",menu_subtitle:"Every drink has its own story.",
    tab_all:"All",tab_hot:"☕ Hot Coffee",tab_cold:"🧊 Cold Coffee",tab_tea:"🍵 Tea",
    tab_lemon:"🍋 Lemonade",tab_fresh:"🍊 Fresh",tab_shake:"🥤 Milkshake",tab_addon:"✦ Add-ons",
    hot_title:"Hot Coffee",hot_count:"7 ITEMS",badge_popular:"Most Popular",btn_add:"+ Order",
    espresso_desc:"Uzbekistan's unique blend — enriched with notes of cardamom.",
    americano_desc:"Classic espresso and pure water — always the right choice.",
    latte_desc:"Soft milk foam and espresso — happiness in one cup.",
    raf_desc:"Lavender syrup and cream — you won't find this anywhere else.",
    hotchoc_name:"Hot Chocolate",hotchoc_desc:"Chocolate and cream — the best companion on winter days.",
    glyase_desc:"Hot espresso and ice cream — contrasting flavours in harmony.",
    capp_desc:"Thick milk foam, espresso and honey — the Uzbek take on an Italian classic.",
    cold_title:"Cold Coffee",cold_count:"4 ITEMS",
    iceam_desc:"Cold ice and fresh espresso — the perfect summer companion.",
    icecapp_desc:"Cold milk foam and espresso — the icon of summer café culture.",
    frapp_desc:"Cream, ice and espresso — summer in one sip.",
    icelatte_desc:"Cold milk and espresso — smooth, silky and refreshing.",
    tea_divider:"tea section",tea_title:"Teas",tea_count:"5 ITEMS",
    tea_subnote:"Hot teas made from natural fruits and herbs",
    lemontea_name:"Lemon Tea",lemontea_desc:"Hot tea with fresh lemon and honey — the best way to start every day.",
    badge_fav:"Most Loved",fruittea_name:"Fruit Tea",fruittea_desc:"A mix of raspberries and wild berries — colourful, sweet and fragrant.",
    badge_healthy:"Healthy",gingertea_name:"Ginger Tea",gingertea_desc:"Fresh ginger — boosts immunity and energises the body.",
    mango_desc:"Tropical mango and passion fruit — exotic flavour, a journey in one sip.",
    badge_vitamin:"Vitamin-rich",rosehip_name:"Rosehip Tea",rosehip_desc:"Made from vitamin C-rich rosehips — delicious and healing.",
    tea_addons_title:"Tea Add-ons",tea_addons_count:"3 ITEMS",addon_milk:"Milk",addon_honey:"Honey",addon_ginger:"Ginger",
    lemon_divider:"lemonade section",lemon_title:"Lemonades",lemon_count:"4 ITEMS",
    lemon_subnote:"Cold lemonades made from fresh fruits",
    fruitmix_name:"Fruit Mix",fruitmix_desc:"A variety of fresh fruits blended — colours and flavours in one glass.",
    mangolemon_desc:"Tropical mango and exotic passion fruit — the brightest summer taste.",
    badge_new:"New",aloe_desc:"Pure aloe — a refreshing, light and healthy drink.",
    badge_winter:"Winter Flavour",mandarin_name:"Mandarin & Raspberry",mandarin_desc:"Sweet mandarin and tangy raspberry — a bold contrast in one glass.",
    fresh_divider:"fresh section",fresh_title:"Fresh Juices",fresh_count:"4 ITEMS",
    fresh_subnote:"Freshly squeezed natural fruit juices — no additives",
    orange_name:"Orange",orange_desc:"Freshly squeezed orange juice — a daily source of vitamin C and energy.",
    apple_name:"Apple",apple_desc:"Pure apple juice — sweet, healthy and flavourful.",
    orangeapple_name:"Orange & Apple",orangeapple_desc:"A blend of orange and apple — healthy and delicious.",
    carrotapple_name:"Carrot & Apple",carrotapple_desc:"A combination of carrot and apple — detoxifying and energising.",
    shake_divider:"milkshake section",shake_title:"Milkshakes",shake_count:"3 ITEMS",
    shake_subnote:"Creamy drinks made from thick milk and ice cream",
    classicshake_name:"Classic Milkshake",classicshake_desc:"Pure milk and vanilla ice cream — filling, thick and always the right pick.",
    bananashake_name:"Banana Milkshake",bananashake_desc:"Ripe banana and milk ice cream — the best choice for extra energy.",
    oreoshake_desc:"OREO cookies and cream — loved by everyone, kids and adults alike.",
    addons_title:"Add-ons & Syrups",addons_count:"5 ITEMS",
    addon_caramel:"Bitter Caramel",addon_lavender:"Lavender",addon_coconut:"Coconut Milk",addon_hazelnut:"Hazelnut",addon_lactose:"Lactose-free Milk",
    locations_title:"Location",branch_name:"Mirzo Ulugbek",
    branch_address:"Tashkent, Mirzo Ulugbek, Issiqsuv St, 25/19",
    open_maps:"Open on Maps",
    contact_label:"— Send a Message —",contact_title:"Contact Us",
    contact_desc:"Want to grab a coffee? Or just have a chat? ☕",
    form_name:"Your Name",form_msg:"Your message...",btn_send:"Send",
    contact_cta:"Want to meet us<br>in Tashkent?",
    footer_copy:"© 2026 UZBELAS COFFEE",
    toast_added:"added ✓",toast_sent:"Message sent ✓",
  }
};

let currentLang = 'uz';

function setLang(lang, btn) {
  currentLang = lang;
  document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
  if (btn) btn.classList.add('active');
  const t = T[lang];
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const k = el.getAttribute('data-i18n');
    if (t[k] !== undefined) el.innerHTML = t[k];
  });
  document.querySelectorAll('[data-i18n-ph]').forEach(el => {
    const k = el.getAttribute('data-i18n-ph');
    if (t[k] !== undefined) el.setAttribute('placeholder', t[k]);
  });
  // Update float cart label
  const fl = document.getElementById('float-label');
  if (fl && t['btn_order']) fl.textContent = t['btn_order'];
}

// ── HAMBURGER ──
const hamburger = document.getElementById('hamburger');
const mobileMenu = document.getElementById('mobile-menu');
const hamIcon = document.getElementById('ham-icon');
let menuOpen = false;

hamburger.addEventListener('click', () => {
  menuOpen = !menuOpen;
  if (menuOpen) {
    mobileMenu.classList.add('open');
    mobileMenu.classList.remove('hidden');
    hamIcon.className = 'fas fa-xmark text-lg';
  } else {
    closeMobileMenu();
  }
});

function closeMobileMenu() {
  menuOpen = false;
  mobileMenu.classList.remove('open');
  hamIcon.className = 'fas fa-bars text-lg';
  setTimeout(() => { if (!menuOpen) mobileMenu.classList.add('hidden'); }, 260);
}

// Close on link click
document.querySelectorAll('.mobile-nav-item, #mobile-menu a').forEach(a => {
  a.addEventListener('click', closeMobileMenu);
});

// ── SMOOTH SCROLL ──
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', e => {
    const href = a.getAttribute('href');
    if (href === '#' || !href) return;
    e.preventDefault();
    const target = document.querySelector(href);
    if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
});

// ── CATEGORY FILTER ──
document.querySelectorAll('.cat-tab').forEach(tab => {
  tab.addEventListener('click', () => {
    document.querySelectorAll('.cat-tab').forEach(t => t.classList.remove('active'));
    tab.classList.add('active');
    const cat = tab.dataset.cat;
    document.querySelectorAll('[data-section]').forEach(sec => {
      sec.style.display = (cat === 'all' || sec.dataset.section === cat) ? '' : 'none';
    });
    // Scroll tabs into view
    tab.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
  });
});

// ── TOAST ──
let cartCount = 0;
let toastTimer;
const toastColors = {
  choy: ['#4ade80','#052e16'], tea:['#4ade80','#052e16'],
  limonad:['#facc15','#422006'], lemonade:['#facc15','#422006'],
  fresh:['#6ee7b7','#022c22'],
  milkshek:['#d8b4fe','#2e1065'], milkshake:['#d8b4fe','#2e1065'],
  default:['#f59e0b','#1a0f07']
};

function addToCart(name, price) {
  cartCount++;
  const countEl = document.getElementById('cart-count');
  if (countEl) countEl.textContent = cartCount;
  const floatBtn = document.getElementById('float-cart');
  if (floatBtn && window.innerWidth < 1024) floatBtn.classList.add('visible');

  const t = T[currentLang];
  const n = name.toLowerCase();
  let [bg, col] = toastColors.default;
  if (n.includes('choy')||n.includes('tea')||n.includes('asal')||n.includes('honey')||n.includes('sut')&&!n.includes('milkshek')||n.includes('imbir')||n.includes('ginger')) [bg,col]=toastColors.choy;
  else if (n.includes('limonad')||n.includes('lemonade')) [bg,col]=toastColors.limonad;
  else if (n.includes('fresh')) [bg,col]=toastColors.fresh;
  else if (n.includes('milkshek')||n.includes('milkshake')) [bg,col]=toastColors.milkshek;

  const toast = document.getElementById('toast');
  const msg = document.getElementById('toast-msg');
  toast.style.background = bg;
  toast.style.color = col;
  msg.textContent = `${name} — ${price} so'm ${t.toast_added}`;
  toast.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove('show'), 2800);
}

function handleSubmit(e) {
  e.preventDefault();
  const t = T[currentLang];
  const toast = document.getElementById('toast');
  const msg = document.getElementById('toast-msg');
  toast.style.background = '#f59e0b';
  toast.style.color = '#1a0f07';
  msg.textContent = t.toast_sent;
  toast.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove('show'), 2800);
  e.target.reset();
}

function scrollToMenu() {
  document.getElementById('menu')?.scrollIntoView({ behavior: 'smooth' });
}

// ── SCROLL REVEAL ──
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('in-view');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.08 });

document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

// ── NAVBAR SCROLL SHADOW ──
window.addEventListener('scroll', () => {
  const nav = document.getElementById('navbar');
  if (window.scrollY > 20) nav.style.boxShadow = '0 4px 30px rgba(0,0,0,0.4)';
  else nav.style.boxShadow = '';
}, { passive: true });

// ── CLOSE MOBILE MENU ON OUTSIDE CLICK ──
document.addEventListener('click', e => {
  if (menuOpen && !hamburger.contains(e.target) && !mobileMenu.contains(e.target)) {
    closeMobileMenu();
  }
});
</script>
</body>
</html>
