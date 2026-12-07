<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>I Can Speak Bravely - Mindfulness Game</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      font-family: 'Fredoka', 'Noto Sans TC', sans-serif;
      background: linear-gradient(180deg, #e0f2fe 0%, #f0f9ff 38%, #fefce8 78%, #fdf2f8 100%);
      min-height: 100vh;
      color: #1e293b;
      overflow-x: hidden;
      position: relative;
    }

    /* Decorative Sun, Clouds & Rainbow matching the original canvas */
    .bg-decor-sun {
      position: fixed;
      top: -14px;
      left: -14px;
      width: 132px;
      height: 132px;
      pointer-events: none;
      z-index: 0;
    }

    .bg-decor-rainbow {
      position: fixed;
      top: 18px;
      right: -18px;
      width: 195px;
      height: 120px;
      pointer-events: none;
      z-index: 0;
    }

    .bg-decor-cloud {
      position: fixed;
      top: 170px;
      left: -20px;
      width: 110px;
      height: 60px;
      pointer-events: none;
      z-index: 0;
      opacity: 0.9;
    }

    .game-shell {
      position: relative;
      z-index: 1;
      max-width: 980px;
      margin: 0 auto;
      padding: 16px 18px 44px;
    }

    /* Top Bar matching screenshot */
    .top-nav-row {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 18px;
      padding: 0 12px;
    }

    .nav-pill-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #ffffff;
      border-radius: 999px;
      padding: 8px 16px;
      font-weight: 700;
      font-size: 0.9rem;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.07);
      border: 2px solid #e2e8f0;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .nav-pill-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 16px rgba(15, 23, 42, 0.11);
    }

    .nav-pill-btn:active {
      transform: translateY(1px);
    }

    .brave-stars-box {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #fffbeb;
      border: 2px solid #fde68a;
      border-radius: 999px;
      padding: 8px 16px;
      font-weight: 700;
      font-size: 0.9rem;
      color: #92400e;
      box-shadow: 0 4px 12px rgba(245, 158, 11, 0.1);
    }

    .star-icon-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 26px;
      height: 26px;
      border-radius: 50%;
      font-size: 0.95rem;
      filter: grayscale(1) opacity(0.38);
      transition: all 0.3s ease;
    }

    .star-icon-badge.earned {
      filter: grayscale(0) opacity(1);
      transform: scale(1.18);
      background: #fef08a;
      box-shadow: 0 2px 8px rgba(250, 204, 21, 0.45);
    }

    /* Main White Frame Container */
    .main-white-frame {
      background: rgba(255, 255, 255, 0.96);
      border-radius: 32px;
      padding: 22px;
      box-shadow: 0 14px 36px rgba(15, 23, 42, 0.08);
      border: 3px solid #ffffff;
    }

    /* Dashed Gradient Hero Card matching screenshot */
    .hero-dashed-card {
      background: linear-gradient(135deg, #fefce8 0%, #f0f9ff 52%, #fdf2f8 100%);
      border: 2.5px dashed #bae6fd;
      border-radius: 26px;
      padding: 24px 20px;
      text-align: center;
      margin-bottom: 20px;
    }

    .rainbow-gradient-title {
      background: linear-gradient(90deg, #ea580c 0%, #eab308 32%, #16a34a 64%, #7c3aed 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-weight: 900;
      letter-spacing: -0.01em;
    }

    .story-quote-pill {
      background: #fff1f2;
      border: 2px solid #fecdd3;
      border-radius: 18px;
      padding: 12px 18px;
      max-width: 720px;
      margin: 12px auto 14px;
      color: #9f1239;
      font-weight: 700;
      font-style: italic;
      line-height: 1.55;
    }

    .screen {
      display: none;
      animation: fadeSlideIn 0.3s ease;
    }

    .screen.active {
      display: block;
    }

    @keyframes fadeSlideIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .chapter-card {
      background: #ffffff;
      border-radius: 24px;
      padding: 18px;
      border: 2.5px solid #e2e8f0;
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.04);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      text-align: center;
    }

    .chapter-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 24px rgba(15, 23, 42, 0.09);
    }

    .icon-square-badge {
      width: 68px;
      height: 68px;
      border-radius: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 12px;
      box-shadow: 0 6px 14px rgba(15, 23, 42, 0.06);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-family: 'Fredoka', 'Noto Sans TC', sans-serif;
      font-weight: 700;
      border-radius: 999px;
      padding: 12px 22px;
      border: none;
      cursor: pointer;
      transition: transform 0.14s ease, box-shadow 0.14s ease, filter 0.14s ease;
      user-select: none;
      text-align: center;
      line-height: 1.35;
    }

    .btn:hover {
      transform: translateY(-2px);
      filter: brightness(1.03);
    }

    .btn:active {
      transform: translateY(2px) scale(0.98);
    }

    .btn-lg {
      padding: 14px 28px;
      font-size: 1.05rem;
    }

    .btn-purple {
      background: linear-gradient(135deg, #8b5cf6, #6d28d9);
      color: #fff;
      box-shadow: 0 5px 0 #4c1d95, 0 8px 18px rgba(109, 40, 217, 0.22);
    }

    .btn-blue {
      background: linear-gradient(135deg, #38bdf8, #0284c7);
      color: #fff;
      box-shadow: 0 5px 0 #0369a1, 0 8px 18px rgba(2, 132, 199, 0.22);
    }

    .btn-green {
      background: linear-gradient(135deg, #4ade80, #16a34a);
      color: #fff;
      box-shadow: 0 5px 0 #15803d, 0 8px 18px rgba(22, 163, 74, 0.22);
    }

    .btn-amber {
      background: linear-gradient(135deg, #fbbf24, #d97706);
      color: #fff;
      box-shadow: 0 5px 0 #b45309, 0 8px 18px rgba(217, 119, 6, 0.22);
    }

    .btn-pink {
      background: linear-gradient(135deg, #f472b6, #db2777);
      color: #fff;
      box-shadow: 0 5px 0 #9d174d, 0 8px 18px rgba(219, 39, 119, 0.22);
    }

    .btn-soft {
      background: #f1f5f9;
      color: #334155;
      border: 2px solid #cbd5e1;
      box-shadow: 0 4px 0 #cbd5e1;
    }

    .parent-tip-box {
      background: linear-gradient(135deg, #fdf4ff, #fae8ff);
      border: 2px dashed #d946ef;
      border-radius: 20px;
      padding: 12px 16px;
      color: #701a75;
      font-size: 0.95rem;
    }

    .meter-track {
      width: 100%;
      max-width: 420px;
      height: 22px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      border: 3px solid #ffffff;
      box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.12);
    }

    .meter-fill {
      height: 100%;
      width: 0%;
      border-radius: 999px;
      transition: width 0.25s ease;
    }

    @keyframes rockShake {
      0%, 100% { transform: translate(0, 0) rotate(0deg); }
      25% { transform: translate(-4px, 1px) rotate(-2deg); }
      50% { transform: translate(4px, -1px) rotate(2deg); }
      75% { transform: translate(-3px, -1px) rotate(-1deg); }
    }

    .rock-shaking {
      animation: rockShake 0.28s infinite;
    }

    @keyframes lemonSquish {
      0%, 100% { transform: scale(1, 1); }
      50% { transform: scale(0.76, 1.18); }
    }

    .lemon-squeezing {
      animation: lemonSquish 0.7s infinite ease-in-out;
    }

    @keyframes handShakeAnim {
      0%, 100% { transform: rotate(0deg) translateX(0); }
      25% { transform: rotate(-14deg) translateX(-8px); }
      75% { transform: rotate(14deg) translateX(8px); }
    }

    .hands-shaking {
      animation: handShakeAnim 0.22s infinite;
    }

    .breath-bubble {
      width: 140px;
      height: 140px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #ffffff, #7dd3fc 55%, #38bdf8 100%);
      box-shadow: 0 10px 30px rgba(56, 189, 248, 0.45);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #0c4a6e;
      font-weight: 800;
      transition: transform 0.8s ease-in-out, background 0.8s ease;
    }

    .speak-prompt-card {
      background: #f8fafc;
      border: 3px solid #e2e8f0;
      border-radius: 20px;
      padding: 14px;
      cursor: pointer;
      transition: all 0.2s ease;
      text-align: left;
    }

    .speak-prompt-card:hover {
      border-color: #a855f7;
      background: #faf5ff;
    }

    .speak-prompt-card.active {
      border-color: #7c3aed;
      background: linear-gradient(135deg, #f3e8ff, #e0f2fe);
      box-shadow: 0 6px 16px rgba(124, 58, 237, 0.16);
    }

    #confettiCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 999;
    }
  </style>
</head>
<body>
  <!-- Decorative Sun, Cloud & Rainbow SVG Elements -->
  <svg class="bg-decor-sun" viewBox="0 0 140 140" aria-hidden="true">
    <g stroke="#facc15" stroke-width="5" stroke-linecap="round">
      <line x1="65" y1="6" x2="65" y2="18" />
      <line x1="106" y1="22" x2="98" y2="30" />
      <line x1="124" y1="62" x2="112" y2="62" />
      <line x1="108" y1="102" x2="100" y2="94" />
      <line x1="65" y1="122" x2="65" y2="110" />
      <line x1="22" y1="102" x2="30" y2="94" />
    </g>
    <circle cx="65" cy="62" r="36" fill="#fde047" stroke="#facc15" stroke-width="4" />
    <path d="M51 56 Q55 51 59 56" stroke="#92400e" stroke-width="3" fill="none" stroke-linecap="round" />
    <path d="M71 56 Q75 51 79 56" stroke="#92400e" stroke-width="3" fill="none" stroke-linecap="round" />
    <path d="M58 68 Q65 75 72 68" stroke="#92400e" stroke-width="3" fill="none" stroke-linecap="round" />
    <circle cx="48" cy="64" r="4" fill="#fca5a5" opacity="0.7" />
    <circle cx="82" cy="64" r="4" fill="#fca5a5" opacity="0.7" />
  </svg>

  <svg class="bg-decor-cloud" viewBox="0 0 130 70" aria-hidden="true">
    <path d="M20 55 Q8 55 8 43 Q8 32 20 31 Q25 16 42 16 Q58 16 64 29 Q78 28 82 40 Q86 55 70 55 Z" fill="#ffffff" />
  </svg>

  <svg class="bg-decor-rainbow" viewBox="0 0 220 130" aria-hidden="true">
    <path d="M 20 120 A 95 95 0 0 1 210 120" fill="none" stroke="#fda4af" stroke-width="10" stroke-linecap="round" />
    <path d="M 30 120 A 85 85 0 0 1 200 120" fill="none" stroke="#fdba74" stroke-width="10" stroke-linecap="round" />
    <path d="M 40 120 A 75 75 0 0 1 190 120" fill="none" stroke="#fde047" stroke-width="10" stroke-linecap="round" />
    <path d="M 50 120 A 65 65 0 0 1 180 120" fill="none" stroke="#86efac" stroke-width="10" stroke-linecap="round" />
    <path d="M 60 120 A 55 55 0 0 1 170 120" fill="none" stroke="#93c5fd" stroke-width="10" stroke-linecap="round" />
  </svg>

  <canvas id="confettiCanvas"></canvas>

  <div class="game-shell">
    <!-- Top Bar matching original screenshot -->
    <header class="top-nav-row">
      <div class="flex flex-col gap-2">
        <div>
          <button class="nav-pill-btn text-sky-800 border-sky-200" onclick="goHome()" data-i18n="homeBtn">
            🏠 Story Hub 故事主頁
          </button>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button id="langToggleBtn" class="nav-pill-btn text-purple-800 border-purple-200" onclick="cycleLanguage()">
            🌐 雙語 EN+繁中
          </button>
          <button id="soundToggleBtn" class="nav-pill-btn text-sky-700 border-sky-200" onclick="toggleSound()">
            🔊 Sound On 音效開
          </button>
        </div>
      </div>

      <div class="brave-stars-box" aria-label="Brave Stars">
        <span data-i18n="braveStarsLabel">Brave Stars 勇敢星星:</span>
        <span id="star-rock" class="star-icon-badge" title="Break the Rock 打破大石頭">🪨</span>
        <span id="star-rainbow" class="star-icon-badge" title="Rainbow Breathing 彩虹呼吸">🌈</span>
        <span id="star-lemon" class="star-icon-badge" title="Lemon Squeezing 擠檸檬">🍋</span>
        <span id="star-brave" class="star-icon-badge" title="Speak Bravely 勇敢說話">⭐</span>
      </div>
    </header>

    <!-- Main White Canvas Frame -->
    <div class="main-white-frame">
      <!-- SCREEN 0: STORY HUB -->
      <main id="screen-hub" class="screen active">
        <div class="hero-dashed-card">
          <div class="inline-block px-5 py-1.5 rounded-full bg-purple-600 text-white font-bold text-xs sm:text-sm shadow-sm mb-3" data-i18n="hubBadge">
            Parent & Child Mindfulness Adventure 親子靜觀小冒險
          </div>

          <h1 class="text-2xl sm:text-4xl rainbow-gradient-title mb-2" data-i18n="hubTitle">
            I Can Speak Bravely! 我可以勇敢說話！
          </h1>

          <p class="text-slate-700 font-bold text-sm sm:text-base" data-i18n="sometimesShy">
            Sometimes when we feel shy, 害羞的時候，
          </p>

          <div class="story-quote-pill text-sm sm:text-base" data-i18n="storyQuote">
            “My body becomes stiff like a rock, I want to hide behind Mom and Dad, and I feel afraid to talk.” 「我的身體變得像石頭一樣僵硬，想躲在爸爸媽媽身後，害怕說話。」
          </div>

          <p class="text-slate-700 font-bold text-sm sm:text-base max-w-2xl mx-auto" data-i18n="hubSubtitle">
            Let's play together to notice our feelings, relax our tight muscles, and let our brave voice shine!
            <br>讓我們一起玩遊戲，覺察情緒、放鬆緊繃肌肉，勇敢說出心聲！
          </p>
        </div>

        <!-- 3 Activity Cards + Finale Card -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-4">
          <!-- Card 1: Break the Rock -->
          <div class="chapter-card border-amber-300" onclick="startChapter1()">
            <div>
              <div class="icon-square-badge bg-slate-100 border border-slate-200">
                <svg width="46" height="46" viewBox="0 0 60 60">
                  <path d="M12 48 Q10 24 24 16 Q38 10 48 24 Q52 38 48 48 Z" fill="#94a3b8" stroke="#475569" stroke-width="3" />
                  <circle cx="25" cy="33" r="2.2" fill="#1e293b" />
                  <circle cx="35" cy="33" r="2.2" fill="#1e293b" />
                  <path d="M27 40 Q30 37 33 40" stroke="#1e293b" stroke-width="2.2" fill="none" stroke-linecap="round" />
                </svg>
              </div>
              <span class="inline-block px-3 py-0.5 rounded-full bg-amber-100 text-amber-800 font-bold text-xs mb-1" data-i18n="ch1Tag">Activity 1 活動一</span>
              <h2 class="text-lg font-extrabold text-slate-800 mb-1" data-i18n="ch1Title">Break the Rock 打破大石頭</h2>
              <p class="text-slate-600 text-xs sm:text-sm mb-3" data-i18n="ch1Desc">
                Pretend to be a stiff rock, notice body tension, and use Rainbow Breathing to break free!
                <br>扮演僵硬石頭，覺察身體緊繃，用彩虹呼吸打破石頭！
              </p>
            </div>
            <button class="btn btn-amber w-full text-sm" data-i18n="ch1Btn">▶ Start 開始</button>
          </div>

          <!-- Card 2: Rainbow Breathing -->
          <div class="chapter-card border-sky-300" onclick="startChapter2()">
            <div>
              <div class="icon-square-badge bg-sky-50 border border-sky-200">
                <svg width="48" height="48" viewBox="0 0 60 60">
                  <path d="M 10 44 A 20 20 0 0 1 50 44" fill="none" stroke="#ef4444" stroke-width="4" stroke-linecap="round" />
                  <path d="M 15 44 A 15 15 0 0 1 45 44" fill="none" stroke="#facc15" stroke-width="4" stroke-linecap="round" />
                  <path d="M 20 44 A 10 10 0 0 1 40 44" fill="none" stroke="#22c55e" stroke-width="4" stroke-linecap="round" />
                  <path d="M 25 44 A 5 5 0 0 1 35 44" fill="none" stroke="#3b82f6" stroke-width="4" stroke-linecap="round" />
                </svg>
              </div>
              <span class="inline-block px-3 py-0.5 rounded-full bg-sky-100 text-sky-800 font-bold text-xs mb-1" data-i18n="ch2Tag">Activity 2 活動二</span>
              <h2 class="text-lg font-extrabold text-slate-800 mb-1" data-i18n="ch2Title">Rainbow Breathing 彩虹呼吸法</h2>
              <p class="text-slate-600 text-xs sm:text-sm mb-3" data-i18n="ch2Desc">
                Trace a rainbow in the air: 5s Inhale up, 5s Hold across, and 5s Exhale down!
                <br>空中畫彩虹：吸氣5秒向上、屏氣5秒橫過、呼氣5秒向下！
              </p>
            </div>
            <button class="btn btn-blue w-full text-sm" data-i18n="ch2Btn">▶ Practice 練習</button>
          </div>

          <!-- Card 3: Lemon Squeezing -->
          <div class="chapter-card border-yellow-300" onclick="startChapter3()">
            <div>
              <div class="icon-square-badge bg-yellow-50 border border-yellow-200">
                <svg width="48" height="48" viewBox="0 0 60 60">
                  <ellipse cx="30" cy="30" rx="20" ry="15" transform="rotate(-20 30 30)" fill="#facc15" stroke="#ca8a04" stroke-width="3" />
                  <circle cx="11" cy="37" r="4" fill="#facc15" stroke="#ca8a04" stroke-width="2.5" />
                  <circle cx="49" cy="23" r="4" fill="#facc15" stroke="#ca8a04" stroke-width="2.5" />
                  <circle cx="26" cy="30" r="2" fill="#713f12" />
                  <circle cx="34" cy="30" r="2" fill="#713f12" />
                  <path d="M27 35 Q30 38 33 35" stroke="#713f12" stroke-width="2" fill="none" stroke-linecap="round" />
                </svg>
              </div>
              <span class="inline-block px-3 py-0.5 rounded-full bg-yellow-100 text-yellow-800 font-bold text-xs mb-1" data-i18n="ch3Tag">Activity 3 活動三</span>
              <h2 class="text-lg font-extrabold text-slate-800 mb-1" data-i18n="ch3Title">Lemon Squeezing 擠檸檬放鬆法</h2>
              <p class="text-slate-600 text-xs sm:text-sm mb-3" data-i18n="ch3Desc">
                Tighten your fists to squeeze lemons for 3 rounds, then shake your hands to relax!
                <br>握緊拳頭擠檸檬 3 個回合，再甩甩手釋放害羞僵硬感！
              </p>
            </div>
            <button class="btn btn-green w-full text-sm" data-i18n="ch3Btn">▶ Start 開始</button>
          </div>
        </div>

        <!-- Finale Card: Speak Bravely -->
        <div class="chapter-card border-purple-300 bg-gradient-to-r from-purple-50 via-pink-50 to-sky-50" onclick="startFinale()">
          <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
            <div class="flex flex-col sm:flex-row items-center gap-4">
              <div class="icon-square-badge bg-white border border-purple-200 mb-0 shrink-0 text-3xl">
                🎤
              </div>
              <div>
                <span class="inline-block px-3 py-0.5 rounded-full bg-purple-100 text-purple-800 font-bold text-xs mb-1" data-i18n="ch4Tag">Finale 終極挑戰</span>
                <h2 class="text-xl font-extrabold text-purple-900 mb-1" data-i18n="ch4Title">I Can Speak Bravely! 我可以勇敢說話！</h2>
                <p class="text-slate-600 text-xs sm:text-sm" data-i18n="ch4Desc">
                  Tap 🔊 to hear Cantonese, Putonghua, or English pronunciation, then speak into the microphone to earn your certificate!
                  <br>點擊 🔊 聆聽粵語、普通話或英語讀音，再用麥克風讀出句子獲得獎狀！
                </p>
              </div>
            </div>
            <button class="btn btn-purple btn-lg shrink-0" data-i18n="ch4Btn">🎤 Speak Bravely 勇敢說話</button>
          </div>
        </div>
      </main>

      <!-- SCREEN 1: CHAPTER 1 - BREAK THE ROCK -->
      <section id="screen-ch1" class="screen">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <span class="px-4 py-1.5 rounded-full bg-amber-100 text-amber-900 font-extrabold text-sm" id="ch1StepPill">
            Step 1 of 4 第 1 步（共 4 步）
          </span>
          <button class="btn btn-soft" style="padding: 8px 16px; font-size: 0.88rem;" onclick="goHome()" data-i18n="backHub">
            ← Back to Hub 返回主頁
          </button>
        </div>

        <h2 class="text-2xl sm:text-3xl font-extrabold text-amber-900 text-center mb-2" data-i18n="ch1Header">
          🪨 Break the Rock 打破大石頭
        </h2>

        <div class="parent-tip-box mb-4 text-center" id="ch1ParentTip">
          👨‍👩‍👧 Parent Tip 家長提示：Invite your child to squat down, hug both legs tight, and hide their head between their knees!
        </div>

        <div class="flex flex-col items-center justify-center bg-amber-50/80 rounded-3xl p-5 border-2 border-amber-200 mb-4">
          <div id="rockGraphicWrap" class="mb-3 transition-transform duration-300">
            <svg id="rockSvg" width="190" height="150" viewBox="0 0 200 160">
              <g id="rockIntactGroup">
                <ellipse cx="100" cy="142" rx="70" ry="12" fill="rgba(100,116,139,0.22)" />
                <path d="M35 130 Q25 80 58 52 Q95 26 142 52 Q175 80 165 130 Z" fill="#94a3b8" stroke="#475569" stroke-width="4" />
                <path d="M55 75 Q85 55 115 70" stroke="#cbd5e1" stroke-width="4" fill="none" stroke-linecap="round" />
                <circle cx="100" cy="95" r="20" fill="#fed7aa" stroke="#9a3412" stroke-width="2.5" />
                <path d="M82 90 Q100 72 118 90" fill="#78350f" />
                <circle cx="93" cy="96" r="2.5" fill="#1e293b" />
                <circle cx="107" cy="96" r="2.5" fill="#1e293b" />
                <path d="M95 104 Q100 101 105 104" stroke="#9a3412" stroke-width="2.5" fill="none" stroke-linecap="round" />
              </g>
              <g id="rockBrokenGroup" style="display:none;">
                <ellipse cx="100" cy="144" rx="78" ry="12" fill="rgba(250,204,21,0.28)" />
                <path d="M22 135 L48 92 L65 135 Z" fill="#94a3b8" stroke="#475569" stroke-width="3" />
                <path d="M135 135 L155 90 L178 135 Z" fill="#94a3b8" stroke="#475569" stroke-width="3" />
                <circle cx="100" cy="62" r="24" fill="#fed7aa" stroke="#9a3412" stroke-width="2.5" />
                <path d="M78 56 Q100 32 122 56" fill="#78350f" />
                <path d="M89 60 Q93 55 97 60" stroke="#1e293b" stroke-width="2.5" fill="none" stroke-linecap="round" />
                <path d="M103 60 Q107 55 111 60" stroke="#1e293b" stroke-width="2.5" fill="none" stroke-linecap="round" />
                <path d="M91 70 Q100 80 109 70" stroke="#9a3412" stroke-width="3" fill="none" stroke-linecap="round" />
                <path d="M76 92 L52 72 M124 92 L148 72" stroke="#22c55e" stroke-width="8" stroke-linecap="round" />
                <rect x="82" y="84" width="36" height="44" rx="12" fill="#4ade80" stroke="#15803d" stroke-width="2.5" />
                <text x="34" y="48" font-size="20">✨</text>
                <text x="148" y="48" font-size="20">🌟</text>
              </g>
            </svg>
          </div>

          <p id="ch1Instruction" class="text-center font-bold text-slate-800 text-lg max-w-xl mb-3">
            Step 1: Squat down, hug your legs tight, and tap below to hold your rock strong!
          </p>

          <!-- Sub-stage 1 & 2: Rock Strength Meter -->
          <div id="ch1HoldControls" class="w-full flex flex-col items-center gap-3">
            <div class="meter-track">
              <div id="rockStrengthFill" class="meter-fill" style="background: linear-gradient(90deg, #f59e0b, #ef4444);"></div>
            </div>
            <div id="rockStrengthLabel" class="font-bold text-amber-800 text-sm">Rock Tightness 石頭緊繃度: 0%</div>
            <button id="rockHoldBtn" class="btn btn-amber btn-lg" onclick="pumpRockStrength()">
              🪨 Hold Tight Like a Rock! 像石頭一樣緊緊抱住！
            </button>
          </div>

          <!-- Sub-stage 3: Feeling Check-in (Before) -->
          <div id="ch1FeelingBefore" style="display:none;" class="w-full max-w-lg text-center">
            <p class="font-bold text-purple-900 mb-3" data-i18n="feelBeforeQ">
              How did your body feel when pretending to be a rock? 扮演石頭時，你的身體有什麼感覺？
            </p>
            <div class="flex flex-wrap justify-center gap-3">
              <button class="btn btn-amber" onclick="answerRockFeeling('tight')" data-i18n="feelTightBtn">
                🪨 Tight & Stiff 緊繃又僵硬
              </button>
              <button class="btn btn-soft" onclick="answerRockFeeling('relaxed')" data-i18n="feelSoftBtn">
                ☁️ Soft & Relaxed 柔軟又放鬆
              </button>
            </div>
            <p id="ch1FeelingFeedback" class="mt-3 font-bold text-emerald-700 text-base"></p>
          </div>

          <!-- Sub-stage 4: Rainbow Breathing inside Break the Rock -->
          <div id="ch1RainbowStage" style="display:none;" class="w-full flex flex-col items-center gap-3">
            <div id="ch1BreathBubble" class="breath-bubble">
              <span id="ch1BreathPhase" class="text-sm text-center px-2">Ready 準備</span>
              <span id="ch1BreathTimer" class="text-3xl">5</span>
            </div>
            <button id="ch1StartRainbowBtn" class="btn btn-blue btn-lg" onclick="runRockRainbowBreathing()" data-i18n="ch1BreathBtn">
              🌈 Draw Rainbow & Breathe to Break the Rock! 畫彩虹呼吸打破石頭！
            </button>
          </div>

          <!-- Sub-stage 5: Feeling Check-in (After) -->
          <div id="ch1FeelingAfter" style="display:none;" class="w-full max-w-lg text-center">
            <p class="font-extrabold text-emerald-800 text-lg mb-2" data-i18n="rockBrokenBanner">
              🎉 CRACK! The rock broke open! 咔嚓！大石頭打開了！
            </p>
            <p class="font-bold text-slate-700 mb-3" data-i18n="feelAfterQ">
              Now that you exhaled, how does your body feel? 呼氣之後，現在你的身體感覺怎樣？
            </p>
            <div class="flex flex-wrap justify-center gap-3">
              <button class="btn btn-green btn-lg" onclick="finishChapter1()" data-i18n="feelAfterRelaxedBtn">
                🌈 Relaxed & Calm! 放鬆又平靜！
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- SCREEN 2: CHAPTER 2 - RAINBOW BREATHING STUDIO -->
      <section id="screen-ch2" class="screen">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <span class="px-4 py-1.5 rounded-full bg-sky-100 text-sky-900 font-extrabold text-sm" data-i18n="ch2Pill">
            5-5-5 Calming Technique 5-5-5 靜心呼吸法
          </span>
          <button class="btn btn-soft" style="padding: 8px 16px; font-size: 0.88rem;" onclick="goHome()" data-i18n="backHub">
            ← Back to Hub 返回主頁
          </button>
        </div>

        <h2 class="text-2xl sm:text-3xl font-extrabold text-sky-900 text-center mb-2" data-i18n="ch2Header">
          🌈 Rainbow Breathing Practice 彩虹呼吸練習室
        </h2>

        <div class="parent-tip-box mb-4 text-center" data-i18n="ch2ParentTip">
          ☝️ Lift your index finger and trace a big rainbow in the air: 5s Inhale Up → 5s Hold Across → 5s Exhale Down!
          <br>舉起食指在空中畫大彩虹：吸氣5秒向上 → 屏氣5秒橫過 → 呼氣5秒向下！
        </div>

        <div class="flex flex-col items-center bg-sky-50/80 rounded-3xl p-5 border-2 border-sky-200">
          <svg width="100%" height="190" viewBox="0 0 360 190" class="max-w-md mb-2">
            <path d="M 40 160 A 140 140 0 0 1 320 160" fill="none" stroke="#f87171" stroke-width="12" stroke-linecap="round" />
            <path d="M 54 160 A 126 126 0 0 1 306 160" fill="none" stroke="#fb923c" stroke-width="12" stroke-linecap="round" />
            <path d="M 68 160 A 112 112 0 0 1 292 160" fill="none" stroke="#facc15" stroke-width="12" stroke-linecap="round" />
            <path d="M 82 160 A 98 98 0 0 1 278 160" fill="none" stroke="#4ade80" stroke-width="12" stroke-linecap="round" />
            <path d="M 96 160 A 84 84 0 0 1 264 160" fill="none" stroke="#38bdf8" stroke-width="12" stroke-linecap="round" />
            <path d="M 110 160 A 70 70 0 0 1 250 160" fill="none" stroke="#a855f7" stroke-width="12" stroke-linecap="round" />

            <text x="48" y="88" font-size="12" font-weight="800" fill="#0369a1">1. Inhale 吸氣 (5s)</text>
            <text x="142" y="18" font-size="12" font-weight="800" fill="#7c3aed">2. Hold 屏氣 (5s)</text>
            <text x="242" y="88" font-size="12" font-weight="800" fill="#15803d">3. Exhale 呼氣 (5s)</text>

            <g id="rainbowGuideStar" transform="translate(40, 160)">
              <circle cx="0" cy="0" r="16" fill="#ffffff" stroke="#f59e0b" stroke-width="3" />
              <text x="-10" y="6" font-size="18">☝️</text>
            </g>
          </svg>

          <div id="ch2BreathBubble" class="breath-bubble mb-4">
            <span id="ch2PhaseLabel" class="text-sm text-center px-2" data-i18n="readyLabel">Ready 準備</span>
            <span id="ch2TimerLabel" class="text-3xl">5</span>
          </div>

          <div class="flex flex-wrap justify-center gap-3">
            <button id="ch2StartBtn" class="btn btn-blue btn-lg" onclick="startRainbowPractice()" data-i18n="ch2StartBtn">
              🌈 Start 5-5-5 Rainbow Breath 開始 5-5-5 彩虹呼吸
            </button>
            <button id="ch2NextBtn" style="display:none;" class="btn btn-green btn-lg" onclick="startChapter3()" data-i18n="ch2NextBtn">
              🍋 Next: Lemon Squeezing 下一步：擠檸檬放鬆 →
            </button>
          </div>
        </div>
      </section>

      <!-- SCREEN 3: CHAPTER 3 - LEMON SQUEEZING EXERCISE -->
      <section id="screen-ch3" class="screen">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <span id="ch3RoundPill" class="px-4 py-1.5 rounded-full bg-yellow-100 text-yellow-900 font-extrabold text-sm">
            Round 1 of 3 第 1 回合（共 3 回合）
          </span>
          <button class="btn btn-soft" style="padding: 8px 16px; font-size: 0.88rem;" onclick="goHome()" data-i18n="backHub">
            ← Back to Hub 返回主頁
          </button>
        </div>

        <h2 class="text-2xl sm:text-3xl font-extrabold text-yellow-800 text-center mb-2" data-i18n="ch3Header">
          🍋 Lemon Squeezing Exercise 擠檸檬放鬆練習
        </h2>

        <div class="parent-tip-box mb-4 text-center" id="ch3PromptBox" data-i18n="ch3ParentTip">
          ✊ Pretend you have a lemon in each hand! Tighten your fists hard as you inhale (5s), hold tight (5s), then open your fists & relax as you exhale (5s)!
          <br>想像雙手各握著一顆檸檬！吸氣時用力「握緊拳頭」（5秒），保持緊握（5秒），呼氣時鬆開拳頭放鬆（5秒）！
        </div>

        <!-- Squeeze Stage -->
        <div id="lemonSqueezeStage" class="flex flex-col items-center bg-yellow-50/90 rounded-3xl p-5 border-2 border-yellow-300">
          <div class="inline-flex items-center gap-3 px-5 py-2.5 rounded-full bg-white border-2 border-yellow-400 shadow-sm mb-4">
            <span id="lemonLiveStatus" class="font-extrabold text-amber-900 text-base sm:text-lg">
              Ready: Tighten your fists to squeeze! 準備：握緊拳頭擠檸檬！
            </span>
            <span id="lemonTimerBadge" class="w-9 h-9 rounded-full bg-amber-400 text-white font-extrabold flex items-center justify-center text-lg">
              5
            </span>
          </div>

          <div class="flex items-center justify-center gap-8 my-2">
            <div id="lemonLeft" class="cursor-pointer select-none transition-transform" onclick="squishLemonTap(this)" title="Tap to squeeze! 點擊擠檸檬！">
              <svg width="96" height="96" viewBox="0 0 100 100">
                <ellipse cx="50" cy="50" rx="34" ry="26" transform="rotate(-20 50 50)" fill="#facc15" stroke="#ca8a04" stroke-width="4" />
                <circle cx="18" cy="62" r="7" fill="#facc15" stroke="#ca8a04" stroke-width="3.5" />
                <circle cx="82" cy="38" r="7" fill="#facc15" stroke="#ca8a04" stroke-width="3.5" />
                <path d="M34 38 Q50 30 66 36" stroke="#fef9c3" stroke-width="4" fill="none" stroke-linecap="round" />
                <circle cx="43" cy="50" r="3" fill="#713f12" />
                <circle cx="57" cy="50" r="3" fill="#713f12" />
                <path d="M45 58 Q50 63 55 58" stroke="#713f12" stroke-width="3" fill="none" stroke-linecap="round" />
              </svg>
            </div>

            <div id="lemonRight" class="cursor-pointer select-none transition-transform" onclick="squishLemonTap(this)" title="Tap to squeeze! 點擊擠檸檬！">
              <svg width="96" height="96" viewBox="0 0 100 100">
                <ellipse cx="50" cy="50" rx="34" ry="26" transform="rotate(20 50 50)" fill="#facc15" stroke="#ca8a04" stroke-width="4" />
                <circle cx="18" cy="38" r="7" fill="#facc15" stroke="#ca8a04" stroke-width="3.5" />
                <circle cx="82" cy="62" r="7" fill="#facc15" stroke="#ca8a04" stroke-width="3.5" />
                <path d="M34 36 Q50 30 66 38" stroke="#fef9c3" stroke-width="4" fill="none" stroke-linecap="round" />
                <circle cx="43" cy="50" r="3" fill="#713f12" />
                <circle cx="57" cy="50" r="3" fill="#713f12" />
                <path d="M45 58 Q50 63 55 58" stroke="#713f12" stroke-width="3" fill="none" stroke-linecap="round" />
              </svg>
            </div>
          </div>

          <div id="fistCueBadge" class="px-4 py-2 rounded-2xl bg-amber-100 text-amber-900 font-extrabold text-base mb-4">
            ✊✊ Tighten your fists! 用力握緊拳頭！
          </div>

          <button id="lemonStartRoundBtn" class="btn btn-amber btn-lg" onclick="runLemonRound()">
            🍋 Grab Lemons & Tighten Fists (Round 1) 握緊拳頭開始第 1 回合
          </button>
        </div>

        <!-- Step 6: Shake It Off Mini-Game (Shown after 3 rounds) -->
        <div id="shakeItOffBox" style="display:none;" class="flex flex-col items-center bg-emerald-50 rounded-3xl p-6 border-2 border-emerald-300 text-center">
          <span class="px-4 py-1 rounded-full bg-emerald-200 text-emerald-900 font-extrabold text-xs mb-2" data-i18n="step6Tag">
            STEP 6: SHAKE IT OFF 第 6 步：甩甩手放鬆
          </span>
          <h3 class="text-2xl font-extrabold text-emerald-900 mb-2" data-i18n="shakeHeader">
            🙌 Shake, Shake, Shake Your Hands! 甩甩手、放輕鬆！
          </h3>
          <p class="text-slate-700 font-semibold mb-3" data-i18n="shakeDesc">
            You squeezed 3 times! Now tap the button or shake your hands fast to shake off all shyness!
            <br>你已經擠了 3 次檸檬！現在快點按鈕並一起甩甩手，把害羞全部甩掉！
          </p>
          <div id="shakeHandsGraphic" class="text-6xl my-3 select-none">🙌</div>
          <div class="meter-track mb-3">
            <div id="shakeMeterFill" class="meter-fill" style="background: linear-gradient(90deg, #34d399, #10b981);"></div>
          </div>
          <button id="shakeTapBtn" class="btn btn-green btn-lg" onclick="shakeHandsAction()" data-i18n="shakeBtn">
            🙌 Shake Hands! 甩甩手！
          </button>
        </div>
      </section>

      <!-- SCREEN 4: CHAPTER 4 / FINALE - SPEAK BRAVELY -->
      <section id="screen-ch4" class="screen">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <span class="px-4 py-1.5 rounded-full bg-purple-100 text-purple-900 font-extrabold text-sm" data-i18n="ch4Pill">
            🎤 Cantonese, Putonghua & English Voice Sensor 粵語、普通話及英語語音感應
          </span>
          <button class="btn btn-soft" style="padding: 8px 16px; font-size: 0.88rem;" onclick="goHome()" data-i18n="backHub">
            ← Back to Hub 返回主頁
          </button>
        </div>

        <h2 class="text-2xl sm:text-3xl font-extrabold text-purple-900 text-center mb-2" data-i18n="ch4Header">
          ⭐ I Can Speak Bravely! 我可以勇敢說話！
        </h2>

        <!-- Practice Stage -->
        <div id="bravePracticeStage" class="flex flex-col gap-4">
          <div class="parent-tip-box text-center" data-i18n="ch4ParentTip">
            🌟 Pick a brave phrase below, tap a speaker 🔊 to hear it, then tap the microphone and say it in Cantonese, Putonghua, or English!
            <br>選擇下方一句勇敢的話，點擊喇叭 🔊 聆聽讀音，再按麥克風用廣東話、普通話或英語大聲讀出來！
          </div>

          <!-- 4 Phrase Options -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3" id="phraseGrid">
            <div class="speak-prompt-card active" onclick="selectSpeakPrompt(this, 0)">
              <div class="text-xs font-bold text-purple-600 mb-1" data-i18n="p0Cat">👋 Greeting 打招呼</div>
              <div class="font-extrabold text-slate-800 text-base" data-i18n="p0Text">“Hello, nice to meet you!”<br>「你好，很高興認識你！」</div>
            </div>
            <div class="speak-prompt-card" onclick="selectSpeakPrompt(this, 1)">
              <div class="text-xs font-bold text-sky-600 mb-1" data-i18n="p1Cat">🙋 Asking Politely 禮貌發問</div>
              <div class="font-extrabold text-slate-800 text-base" data-i18n="p1Text">“Excuse me, may I have a turn?”<br>「唔好意思，請問可以輪到我嗎？」</div>
            </div>
            <div class="speak-prompt-card" onclick="selectSpeakPrompt(this, 2)">
              <div class="text-xs font-bold text-emerald-600 mb-1" data-i18n="p2Cat">💖 Saying Thanks 表達感謝</div>
              <div class="font-extrabold text-slate-800 text-base" data-i18n="p2Text">“Thank you very much!”<br>「非常多謝你！」</div>
            </div>
            <div class="speak-prompt-card" onclick="selectSpeakPrompt(this, 3)">
              <div class="text-xs font-bold text-pink-600 mb-1" data-i18n="p3Cat">🌈 Sharing About Me 分享自己</div>
              <div class="font-extrabold text-slate-800 text-base" data-i18n="p3Text">“My favorite color is rainbow!”<br>「我最喜歡的顏色是彩虹色！」</div>
            </div>
          </div>

          <!-- Active Target & Microphone Box -->
          <div class="bg-purple-50/90 rounded-3xl p-5 border-2 border-purple-200 text-center">
            <div class="text-xs font-extrabold uppercase tracking-wider text-purple-700 mb-1" data-i18n="yourBravePhraseLabel">
              YOUR BRAVE PHRASE 你的勇敢句子：
            </div>
            <div id="selectedPhraseDisplay" class="text-xl sm:text-2xl font-extrabold text-slate-900 mb-3">
              “Hello, nice to meet you!” 「你好，很高興認識你！」
            </div>

            <!-- Three Speaker Pronunciation Buttons (Cantonese, Putonghua, English) -->
            <div class="flex flex-wrap items-center justify-center gap-2 mb-3" aria-label="Listen to Pronunciation">
              <button type="button" id="ttsBtn-zh-HK" class="btn btn-amber" style="padding: 8px 14px; font-size: 0.9rem;" onclick="speakBravePhrase('zh-HK')">
                🔊 Cantonese 粵語
              </button>
              <button type="button" id="ttsBtn-zh-CN" class="btn btn-pink" style="padding: 8px 14px; font-size: 0.9rem;" onclick="speakBravePhrase('zh-CN')">
                🔊 Putonghua 普通話
              </button>
              <button type="button" id="ttsBtn-en-US" class="btn btn-blue" style="padding: 8px 14px; font-size: 0.9rem;" onclick="speakBravePhrase('en-US')">
                🔊 English 英語
              </button>
            </div>
            <div id="speakerStatusBanner" style="display:none; font-size:0.86rem; font-weight:700; color:#6d28d9; margin-bottom:10px;"></div>

            <!-- Voice Energy Meter -->
            <div class="meter-track mx-auto mb-4">
              <div id="braveVoiceMeter" class="meter-fill" style="background: linear-gradient(90deg, #a855f7, #ec4899, #f59e0b);"></div>
            </div>

            <!-- Primary Microphone Button & Parent Confirm Button -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3 mb-2">
              <button type="button" id="micListenBtn" class="btn btn-purple btn-lg" onclick="toggleMicListener()" data-i18n="useMicBtn">
                🎤 Speak into Microphone (粵語 / 普通話 / EN) 開咪說話
              </button>
              <button type="button" id="fallbackCompleteBtn" class="btn btn-green btn-lg" onclick="boostBraveVoice(100)" data-i18n="fallbackCompleteBtn">
                ✓ Parent Confirm: Child Said It Bravely 家長確認已勇敢讀出
              </button>
            </div>

            <div id="speechTranscriptBox" style="display:none; margin-top:12px; padding:14px 18px; border-radius:18px; background:#f8fafc; border:2px solid #cbd5e1; font-size:0.98rem; font-weight:700; color:#334155;">
              <div style="font-size:0.8rem; text-transform:uppercase; letter-spacing:0.04em; color:#475569; margin-bottom:6px;" data-i18n="liveSttTitle">
                🎙️ Live Speech-to-Text (Cantonese / Putonghua / English) 即時語音轉文字：
              </div>
              <div id="liveSttWholeText" class="text-lg sm:text-xl font-extrabold text-slate-800 py-2 px-3 rounded-xl bg-white border border-slate-200 min-h-[2.75rem] flex items-center justify-center">
                —
              </div>
              <div id="speechHeardLabel" class="text-center mt-2 text-sm"></div>
            </div>

            <div id="nextStepBraveWrap" style="display:none; margin-top:14px;">
              <button type="button" id="nextStepBraveBtn" class="btn btn-amber btn-lg" onclick="goToBraveCertificate()" data-i18n="nextStepCertBtn">
                🏆 Next Step: Claim Brave Speaker Certificate! 下一步：領取勇敢說話獎狀！ →
              </button>
            </div>

            <div id="micStatusNote" style="font-size:0.88rem; color:#64748b; margin-top:8px;" data-i18n="micNoteDefault">
              Tap a speaker 🔊 to listen, then speak into the microphone or tap Parent Confirm! 點擊喇叭 🔊 聆聽讀音，再使用麥克風或按家長確認！
            </div>
            <div id="micDiagnosticBanner" style="display:none; margin-top:10px; padding:10px 14px; border-radius:14px; background:#fef2f2; border:1.5px solid #fecaca; color:#991b1b; font-size:0.84rem; font-weight:600; line-height:1.45;"></div>
          </div>
        </div>

        <!-- Certificate Stage -->
        <div id="braveCertificateStage" style="display:none;" class="text-center bg-gradient-to-br from-amber-50 via-yellow-50 to-purple-50 rounded-3xl p-6 border-4 border-amber-300 shadow-lg">
          <div class="text-5xl mb-2">🏆🌈⭐</div>
          <h3 class="text-2xl sm:text-3xl font-extrabold text-amber-900 mb-2" data-i18n="certTitle">
            Brave Speaker Certificate 勇敢說話小勇士獎狀
          </h3>
          <p class="text-slate-700 font-bold text-base sm:text-lg max-w-xl mx-auto mb-4" data-i18n="certBody">
            You noticed your shy feelings, calmed your body like breaking a rock, practiced rainbow breathing & lemon squeezing, and spoke up bravely!
            <br>你察覺了害羞的感覺，像打破石頭一樣放鬆身體，練習了彩虹呼吸與擠檸檬，並勇敢地開聲說話！
          </p>
          <div class="inline-block px-5 py-2 rounded-full bg-emerald-100 text-emerald-900 font-extrabold text-sm mb-5" data-i18n="certFooter">
            💖 “You are strong. You can breathe. You can speak bravely. We’re proud of you!”
            <br>「你很堅強，你會深呼吸，你可以勇敢說話。我們為你感到驕傲！」
          </div>
          <div class="flex flex-wrap justify-center gap-3">
            <button class="btn btn-purple btn-lg" onclick="startFinale()" data-i18n="practiceAnotherBtn">
              🎤 Practice Another Phrase 再練習另一句
            </button>
            <button class="btn btn-amber btn-lg" onclick="goHome()" data-i18n="backHub">
              🏠 Back to Story Hub 返回主頁
            </button>
          </div>
        </div>
      </section>
    </div>
  </div>

  <!-- Microphone Permission Prompt Modal -->
  <div id="micPermissionModal" style="display:none; position:fixed; inset:0; background:rgba(15,23,42,0.55); z-index:1000; align-items:center; justify-content:center; padding:16px;">
    <div style="background:#ffffff; border-radius:28px; max-width:440px; width:100%; padding:24px; text-align:center; border:3px solid #c084fc; box-shadow:0 20px 45px rgba(15,23,42,0.22);">
      <div style="font-size:3rem; margin-bottom:8px;">🎤✨</div>
      <h3 style="font-size:1.35rem; font-weight:800; color:#581c87; margin:0 0 8px;" data-i18n="micModalTitle">
        Allow Microphone Access? 允許開啟麥克風嗎？
      </h3>
      <p style="font-size:0.96rem; color:#475569; line-height:1.55; margin:0 0 18px;" data-i18n="micModalDesc">
        We need your permission to turn on the microphone so we can listen to your brave voice in Cantonese, Putonghua, or English! Please click <strong>“Allow”</strong> in your browser pop-up.
        <br>我們需要你的同意開啟麥克風，才能聆聽你用廣東話、普通話或英語勇敢說話！請在瀏覽器提示中按<strong>「允許 (Allow)」</strong>。
      </p>
      <div style="display:flex; flex-wrap:wrap; gap:10px; justify-content:center;">
        <button type="button" class="btn btn-purple" onclick="confirmAndRequestMicPermission()" data-i18n="micModalAllowBtn">
          ✅ Allow & Open Mic 同意並開啟
        </button>
        <button type="button" class="btn btn-soft" onclick="closeMicPermissionModal()" data-i18n="micModalCancelBtn">
          Cancel 取消
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. GLOBAL STATE & DUAL-LANGUAGE DICTIONARY (BILINGUAL / ZH-HK / EN)
    // =========================================================================
    let currentLang = 'bilingual'; // 'bilingual' | 'zh' | 'en'
    let soundEnabled = true;
    let audioCtx = null;

    const earnedStars = {
      rock: false,
      rainbow: false,
      lemon: false,
      brave: false
    };

    let rockStrength = 0;
    let ch1Step = 1;
    let ch1Timer = null;
    let ch2Timer = null;
    let lemonRound = 1;
    let lemonTimer = null;
    let shakeCount = 0;

    let selectedPhraseIdx = 0;
    let braveVoiceScore = 0;
    let isListeningSpeech = false;
    let activeSpeechRec = null;
    let activeRecLangIdx = 0;
    let micPermissionGranted = false;
    let micInterval = null;
    let activeTtsAudio = null;

    const I18N = {
      bilingual: {
        langBtn: '🌐 雙語 EN+繁中',
        soundOn: '🔊 Sound On 音效開',
        soundOff: '🔇 Muted 靜音',
        homeBtn: '🏠 Story Hub 故事主頁',
        backHub: '← Back to Hub 返回主頁',
        braveStarsLabel: 'Brave Stars 勇敢星星:',
        hubBadge: 'Parent & Child Mindfulness Adventure 親子靜觀小冒險',
        hubTitle: 'I Can Speak Bravely! 我可以勇敢說話！',
        sometimesShy: 'Sometimes when we feel shy, 害羞的時候，',
        storyQuote: '“My body becomes stiff like a rock, I want to hide behind Mom and Dad, and I feel afraid to talk.” 「我的身體變得像石頭一樣僵硬，想躲在爸爸媽媽身後，害怕說話。」',
        hubSubtitle: 'Let\'s play together to notice our feelings, relax our tight muscles, and let our brave voice shine!<br>讓我們一起玩遊戲，覺察情緒、放鬆緊繃肌肉，勇敢說出心聲！',
        ch1Tag: 'Activity 1 活動一',
        ch1Title: 'Break the Rock 打破大石頭',
        ch1Desc: 'Pretend to be a stiff rock, notice body tension, and use Rainbow Breathing to break free!<br>扮演僵硬石頭，覺察身體緊繃，用彩虹呼吸打破石頭！',
        ch1Btn: '▶ Start 開始',
        ch2Tag: 'Activity 2 活動二',
        ch2Title: 'Rainbow Breathing 彩虹呼吸法',
        ch2Desc: 'Trace a rainbow in the air: 5s Inhale up, 5s Hold across, and 5s Exhale down!<br>空中畫彩虹：吸氣5秒向上、屏氣5秒橫過、呼氣5秒向下！',
        ch2Btn: '▶ Practice 練習',
        ch3Tag: 'Activity 3 活動三',
        ch3Title: 'Lemon Squeezing 擠檸檬放鬆法',
        ch3Desc: 'Tighten your fists to squeeze lemons for 3 rounds, then shake your hands to relax!<br>握緊拳頭擠檸檬 3 個回合，再甩甩手釋放害羞僵硬感！',
        ch3Btn: '▶ Start 開始',
        ch4Tag: 'Finale 終極挑戰',
        ch4Title: 'I Can Speak Bravely! 我可以勇敢說話！',
        ch4Desc: 'Tap 🔊 to hear Cantonese, Putonghua, or English pronunciation, then speak into the microphone to earn your certificate!<br>點擊 🔊 聆聽粵語、普通話或英語讀音，再用麥克風讀出句子獲得獎狀！',
        ch4Btn: '🎤 Speak Bravely 勇敢說話',
        ch1Header: '🪨 Break the Rock 打破大石頭',
        feelBeforeQ: 'How did your body feel when pretending to be a rock? 扮演石頭時，你的身體有什麼感覺？',
        feelTightBtn: '🪨 Tight & Stiff 緊繃又僵硬',
        feelSoftBtn: '☁️ Soft & Relaxed 柔軟又放鬆',
        ch1BreathBtn: '🌈 Draw Rainbow & Breathe to Break the Rock! 畫彩虹呼吸打破石頭！',
        rockBrokenBanner: '🎉 CRACK! The rock broke open! 咔嚓！大石頭打開了！',
        feelAfterQ: 'Now that you exhaled, how does your body feel? 呼氣之後，現在你的身體感覺怎樣？',
        feelAfterRelaxedBtn: '🌈 Relaxed & Calm! 放鬆又平靜！',
        ch2Pill: '5-5-5 Calming Technique 5-5-5 靜心呼吸法',
        ch2Header: '🌈 Rainbow Breathing Practice 彩虹呼吸練習室',
        ch2ParentTip: '☝️ Lift your index finger and trace a big rainbow in the air: 5s Inhale Up → 5s Hold Across → 5s Exhale Down!<br>舉起食指在空中畫大彩虹：吸氣5秒向上 → 屏氣5秒橫過 → 呼氣5秒向下！',
        readyLabel: 'Ready 準備',
        ch2StartBtn: '🌈 Start 5-5-5 Rainbow Breath 開始 5-5-5 彩虹呼吸',
        ch2NextBtn: '🍋 Next: Lemon Squeezing 下一步：擠檸檬放鬆 →',
        ch3Header: '🍋 Lemon Squeezing Exercise 擠檸檬放鬆練習',
        ch3ParentTip: '✊ Pretend you have a lemon in each hand! Tighten your fists hard as you inhale (5s), hold tight (5s), then open your fists & relax as you exhale (5s)!<br>想像雙手各握著一顆檸檬！吸氣時用力「握緊拳頭」（5秒），保持緊握（5秒），呼氣時鬆開拳頭放鬆（5秒）！',
        step6Tag: 'STEP 6: SHAKE IT OFF 第 6 步：甩甩手放鬆',
        shakeHeader: '🙌 Shake, Shake, Shake Your Hands! 甩甩手、放輕鬆！',
        shakeDesc: 'You squeezed 3 times! Now tap the button or shake your hands fast to shake off all shyness!<br>你已經擠了 3 次檸檬！現在快點按鈕並一起甩甩手，把害羞全部甩掉！',
        shakeBtn: '🙌 Shake Hands! 甩甩手！',
        ch4Pill: '🎤 Cantonese, Putonghua & English Voice Sensor 粵語、普通話及英語語音感應',
        ch4Header: '⭐ I Can Speak Bravely! 我可以勇敢說話！',
        ch4ParentTip: '🌟 Pick a brave phrase below, tap a speaker 🔊 to hear it, then tap the microphone and say it in Cantonese, Putonghua, or English!<br>選擇下方一句勇敢的話，點擊喇叭 🔊 聆聽讀音，再按麥克風用廣東話、普通話或英語大聲讀出來！',
        p0Cat: '👋 Greeting 打招呼',
        p0Text: '“Hello, nice to meet you!”<br>「你好，很高興認識你！」',
        p1Cat: '🙋 Asking Politely 禮貌發問',
        p1Text: '“Excuse me, may I have a turn?”<br>「唔好意思，請問可以輪到我嗎？」',
        p2Cat: '💖 Saying Thanks 表達感謝',
        p2Text: '“Thank you very much!”<br>「非常多謝你！」',
        p3Cat: '🌈 Sharing About Me 分享自己',
        p3Text: '“My favorite color is rainbow!”<br>「我最喜歡的顏色是彩虹色！」',
        yourBravePhraseLabel: 'YOUR BRAVE PHRASE 你的勇敢句子：',
        useMicBtn: '🎤 Speak into Microphone (粵語 / 普通話 / EN) 開咪說話',
        micListeningBtn: '🎤 Listening (粵語 / 普通話 / EN)... Read the Phrase! 正在聆聽請讀出句子！',
        micNoteDefault: 'Tap a speaker 🔊 to listen, then speak into the microphone or tap Parent Confirm! 點擊喇叭 🔊 聆聽讀音，再使用麥克風或按家長確認！',
        micNoteActive: 'Listening now! Say the phrase in Cantonese, Putonghua, or English. 正在聆聽！請用廣東話、普通話或英語讀出上面的句子。',
        micNoteError: 'Microphone permission was not granted. You can tap “Parent Confirm” above! 未獲得麥克風權限，你可以按上方的「家長確認已勇敢讀出」！',
        micModalTitle: 'Parent Declaration & Mic Permission 家長同意及開啟麥克風',
        micModalDesc: 'Parent/Guardian declares permission to turn on the microphone so the child can speak bravely in Cantonese, Putonghua, or English. Please click <strong>“Allow”</strong> in your browser pop-up.<br>家長／監護人確認同意開啟麥克風，讓孩子用廣東話、普通話或英語勇敢說話！請在瀏覽器提示中按<strong>「允許 (Allow)」</strong>。',
        micModalAllowBtn: '✅ Parent Approves & Open Mic 家長同意並開啟麥克風',
        micModalCancelBtn: 'Cancel 取消',
        fallbackCompleteBtn: '✓ Parent Confirm: Child Said It Bravely 家長確認已勇敢讀出',
        liveSttTitle: '🎙️ Live Speech-to-Text (Cantonese / Putonghua / English) 即時語音轉文字：',
        nextStepCertBtn: '🏆 Next Step: Claim Brave Speaker Certificate! 下一步：領取勇敢說話獎狀！ →',
        heardPrefix: '👂 Speech-to-Text 語音文字:',
        heardMatched: 'Correct! Tap "Next Step" below! 正確！請按下方「下一步」！',
        heardTryAgain: 'Listening... keep speaking or try saying the phrase clearly! 繼續讀出句子或再試一次！',
        certTitle: 'Brave Speaker Certificate 勇敢說話小勇士獎狀',
        certBody: 'You noticed your shy feelings, calmed your body like breaking a rock, practiced rainbow breathing & lemon squeezing, and spoke up bravely!<br>你察覺了害羞的感覺，像打破石頭一樣放鬆身體，練習了彩虹呼吸與擠檸檬，並勇敢地開聲說話！',
        certFooter: '💖 “You are strong. You can breathe. You can speak bravely. We’re proud of you!”<br>「你很堅強，你會深呼吸，你可以勇敢說話。我們為你感到驕傲！」',
        practiceAnotherBtn: '🎤 Practice Another Phrase 再練習另一句'
      },
      zh: {
        langBtn: '🌐 繁體中文',
        soundOn: '🔊 音效開',
        soundOff: '🔇 靜音',
        homeBtn: '🏠 故事主頁',
        backHub: '← 返回主頁',
        braveStarsLabel: '勇敢星星:',
        hubBadge: '親子靜觀小冒險',
        hubTitle: '我可以勇敢說話！',
        sometimesShy: '害羞的時候，',
        storyQuote: '「我的身體變得像石頭一樣僵硬，想躲在爸爸媽媽身後，害怕說話。」',
        hubSubtitle: '讓我們一起玩遊戲，覺察情緒、放鬆緊繃肌肉，勇敢說出心聲！',
        ch1Tag: '活動一',
        ch1Title: '打破大石頭',
        ch1Desc: '扮演僵硬石頭，覺察身體緊繃，用彩虹呼吸打破石頭！',
        ch1Btn: '▶ 開始',
        ch2Tag: '活動二',
        ch2Title: '彩虹呼吸法',
        ch2Desc: '空中畫彩虹：吸氣5秒向上、屏氣5秒橫過、呼氣5秒向下！',
        ch2Btn: '▶ 練習',
        ch3Tag: '活動三',
        ch3Title: '擠檸檬放鬆法',
        ch3Desc: '握緊拳頭擠檸檬 3 個回合，再甩甩手釋放害羞僵硬感！',
        ch3Btn: '▶ 開始',
        ch4Tag: '終極挑戰',
        ch4Title: '我可以勇敢說話！',
        ch4Desc: '點擊 🔊 聆聽粵語、普通話或英語讀音，再用麥克風讀出句子獲得獎狀！',
        ch4Btn: '🎤 勇敢說話',
        ch1Header: '🪨 打破大石頭',
        feelBeforeQ: '扮演石頭時，你的身體有什麼感覺？',
        feelTightBtn: '🪨 緊繃又僵硬',
        feelSoftBtn: '☁️ 柔軟又放鬆',
        ch1BreathBtn: '🌈 畫彩虹呼吸打破石頭！',
        rockBrokenBanner: '🎉 咔嚓！大石頭打開了！',
        feelAfterQ: '呼氣之後，現在你的身體感覺怎樣？',
        feelAfterRelaxedBtn: '🌈 放鬆又平靜！',
        ch2Pill: '5-5-5 靜心呼吸法',
        ch2Header: '🌈 彩虹呼吸練習室',
        ch2ParentTip: '☝️ 舉起食指在空中畫大彩虹：吸氣5秒向上 → 屏氣5秒橫過 → 呼氣5秒向下！',
        readyLabel: '準備',
        ch2StartBtn: '🌈 開始 5-5-5 彩虹呼吸',
        ch2NextBtn: '🍋 下一步：擠檸檬放鬆 →',
        ch3Header: '🍋 擠檸檬放鬆練習',
        ch3ParentTip: '✊ 想像雙手各握著一顆檸檬！吸氣時用力「握緊拳頭」（5秒），保持緊握（5秒），呼氣時鬆開拳頭放鬆（5秒）！',
        step6Tag: '第 6 步：甩甩手放鬆',
        shakeHeader: '🙌 甩甩手、放輕鬆！',
        shakeDesc: '你已經擠了 3 次檸檬！現在快點按鈕並一起甩甩手，把害羞全部甩掉！',
        shakeBtn: '🙌 甩甩手！',
        ch4Pill: '🎤 粵語、普通話及英語語音感應',
        ch4Header: '⭐ 我可以勇敢說話！',
        ch4ParentTip: '🌟 選擇下方一句勇敢的話，點擊喇叭 🔊 聆聽讀音，再按麥克風用廣東話、普通話或英語大聲讀出來！',
        p0Cat: '👋 打招呼',
        p0Text: '「你好，很高興認識你！」',
        p1Cat: '🙋 禮貌發問',
        p1Text: '「唔好意思，請問可以輪到我嗎？」',
        p2Cat: '💖 表達感謝',
        p2Text: '「非常多謝你！」',
        p3Cat: '🌈 分享自己',
        p3Text: '「我最喜歡的顏色是彩虹色！」',
        yourBravePhraseLabel: '你的勇敢句子：',
        useMicBtn: '🎤 開咪讀出句子（粵語 / 普通話 / 英語）',
        micListeningBtn: '🎤 正在聆聽（粵語 / 普通話 / 英語）...請讀出句子！',
        micNoteDefault: '點擊喇叭 🔊 聆聽讀音，再使用麥克風或按家長確認！',
        micNoteActive: '正在聆聽！請用廣東話、普通話或英語清楚讀出上面的句子。',
        micNoteError: '未獲得麥克風權限，你可以按上方的「家長確認已勇敢讀出」！',
        micModalTitle: '家長同意及開啟麥克風',
        micModalDesc: '家長／監護人確認同意開啟麥克風，讓孩子用廣東話、普通話或英語勇敢說話！請在瀏覽器提示中按<strong>「允許 (Allow)」</strong>。',
        micModalAllowBtn: '✅ 家長同意並開啟麥克風',
        micModalCancelBtn: '取消',
        fallbackCompleteBtn: '✓ 家長確認孩子已勇敢讀出',
        liveSttTitle: '🎙️ 即時語音轉文字（廣東話 / 普通話 / 英語）：',
        nextStepCertBtn: '🏆 下一步：領取勇敢說話獎狀！ →',
        heardPrefix: '👂 語音文字:',
        heardMatched: '讀對了！請按下方「下一步」！',
        heardTryAgain: '正在辨識…請繼續清楚讀出句子！',
        certTitle: '勇敢說話小勇士獎狀',
        certBody: '你察覺了害羞的感覺，像打破石頭一樣放鬆身體，練習了彩虹呼吸與擠檸檬，並勇敢地開聲說話！',
        certFooter: '💖「你很堅強，你會深呼吸，你可以勇敢說話。我們為你感到驕傲！」',
        practiceAnotherBtn: '🎤 再練習另一句'
      },
      en: {
        langBtn: '🌐 English',
        soundOn: '🔊 Sound On',
        soundOff: '🔇 Muted',
        homeBtn: '🏠 Story Hub',
        backHub: '← Back to Hub',
        braveStarsLabel: 'Brave Stars:',
        hubBadge: 'Parent & Child Mindfulness Adventure',
        hubTitle: 'I Can Speak Bravely!',
        sometimesShy: 'Sometimes when we feel shy,',
        storyQuote: '“My body becomes stiff like a rock, I want to hide behind Mom and Dad, and I feel afraid to talk.”',
        hubSubtitle: 'Let\'s play together to notice our feelings, relax our tight muscles, and let our brave voice shine!',
        ch1Tag: 'Activity 1',
        ch1Title: 'Break the Rock',
        ch1Desc: 'Pretend to be a stiff rock, notice body tension, and use Rainbow Breathing to break free!',
        ch1Btn: '▶ Start',
        ch2Tag: 'Activity 2',
        ch2Title: 'Rainbow Breathing',
        ch2Desc: 'Trace a rainbow in the air: 5s Inhale up, 5s Hold across, and 5s Exhale down!',
        ch2Btn: '▶ Practice',
        ch3Tag: 'Activity 3',
        ch3Title: 'Lemon Squeezing',
        ch3Desc: 'Tighten your fists to squeeze lemons for 3 rounds, then shake your hands to relax!',
        ch3Btn: '▶ Start',
        ch4Tag: 'Finale',
        ch4Title: 'I Can Speak Bravely!',
        ch4Desc: 'Tap 🔊 to hear Cantonese, Putonghua, or English pronunciation, then speak into the microphone to earn your certificate!',
        ch4Btn: '🎤 Speak Bravely',
        ch1Header: '🪨 Break the Rock',
        feelBeforeQ: 'How did your body feel when pretending to be a rock?',
        feelTightBtn: '🪨 Tight & Stiff',
        feelSoftBtn: '☁️ Soft & Relaxed',
        ch1BreathBtn: '🌈 Draw Rainbow & Breathe to Break the Rock!',
        rockBrokenBanner: '🎉 CRACK! The rock broke open!',
        feelAfterQ: 'Now that you exhaled, how does your body feel?',
        feelAfterRelaxedBtn: '🌈 Relaxed & Calm!',
        ch2Pill: '5-5-5 Calming Technique',
        ch2Header: '🌈 Rainbow Breathing Practice',
        ch2ParentTip: '☝️ Lift your index finger and trace a big rainbow in the air: 5s Inhale Up → 5s Hold Across → 5s Exhale Down!',
        readyLabel: 'Ready',
        ch2StartBtn: '🌈 Start 5-5-5 Rainbow Breath',
        ch2NextBtn: '🍋 Next: Lemon Squeezing →',
        ch3Header: '🍋 Lemon Squeezing Exercise',
        ch3ParentTip: '✊ Pretend you have a lemon in each hand! Tighten your fists hard as you inhale (5s), hold tight (5s), then open your fists & relax as you exhale (5s)!',
        step6Tag: 'STEP 6: SHAKE IT OFF',
        shakeHeader: '🙌 Shake, Shake, Shake Your Hands!',
        shakeDesc: 'You squeezed 3 times! Now tap the button or shake your hands fast to shake off all shyness!',
        shakeBtn: '🙌 Shake Hands!',
        ch4Pill: '🎤 Cantonese, Putonghua & English Voice Sensor',
        ch4Header: '⭐ I Can Speak Bravely!',
        ch4ParentTip: '🌟 Pick a brave phrase below, tap a speaker 🔊 to hear it, then tap the microphone and say it in Cantonese, Putonghua, or English!',
        p0Cat: '👋 Greeting',
        p0Text: '“Hello, nice to meet you!”',
        p1Cat: '🙋 Asking Politely',
        p1Text: '“Excuse me, may I have a turn?”',
        p2Cat: '💖 Saying Thanks',
        p2Text: '“Thank you very much!”',
        p3Cat: '🌈 Sharing About Me',
        p3Text: '“My favorite color is rainbow!”',
        yourBravePhraseLabel: 'YOUR BRAVE PHRASE:',
        useMicBtn: '🎤 Speak into Microphone (Cantonese / Putonghua / EN)',
        micListeningBtn: '🎤 Listening (Cantonese / Putonghua / EN)... Read the Phrase!',
        micNoteDefault: 'Tap a speaker 🔊 to listen, then speak into the microphone or tap Parent Confirm!',
        micNoteActive: 'Listening now! Say the exact phrase shown above in Cantonese, Putonghua, or English.',
        micNoteError: 'Microphone permission was not granted. You can tap “Parent Confirm” above!',
        micModalTitle: 'Parent Declaration & Mic Permission',
        micModalDesc: 'Parent/Guardian declares permission to turn on the microphone so the child can speak bravely in Cantonese, Putonghua, or English. Please click <strong>“Allow”</strong> in your browser pop-up.',
        micModalAllowBtn: '✅ Parent Approves & Open Mic',
        micModalCancelBtn: 'Cancel',
        fallbackCompleteBtn: '✓ Parent Confirm: Child Said It Bravely',
        liveSttTitle: '🎙️ Live Speech-to-Text (Cantonese / Putonghua / English):',
        nextStepCertBtn: '🏆 Next Step: Claim Brave Speaker Certificate! →',
        heardPrefix: '👂 Speech-to-Text:',
        heardMatched: 'Correct! Tap "Next Step" below!',
        heardTryAgain: 'Listening... keep speaking or say the phrase clearly!',
        certTitle: 'Brave Speaker Certificate',
        certBody: 'You noticed your shy feelings, calmed your body like breaking a rock, practiced rainbow breathing & lemon squeezing, and spoke up bravely!',
        certFooter: '💖 “You are strong. You can breathe. You can speak bravely. We’re proud of you!”',
        practiceAnotherBtn: '🎤 Practice Another Phrase'
      }
    };

    function t(key) {
      const dict = I18N[currentLang] || I18N.bilingual;
      return dict[key] || I18N.bilingual[key] || key;
    }

    function applyTranslations() {
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        const val = t(key);
        if (val.includes('<br>') || val.includes('<strong>')) {
          el.innerHTML = val;
        } else {
          el.textContent = val;
        }
      });

      const langBtn = document.getElementById('langToggleBtn');
      if (langBtn) langBtn.textContent = t('langBtn');

      const soundBtn = document.getElementById('soundToggleBtn');
      if (soundBtn) soundBtn.textContent = soundEnabled ? t('soundOn') : t('soundOff');

      updateSelectedPhraseDisplay();
    }

    function cycleLanguage() {
      playPopSound(600);
      if (currentLang === 'bilingual') {
        currentLang = 'zh';
      } else if (currentLang === 'zh') {
        currentLang = 'en';
      } else {
        currentLang = 'bilingual';
      }
      applyTranslations();
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      const soundBtn = document.getElementById('soundToggleBtn');
      if (soundBtn) soundBtn.textContent = soundEnabled ? t('soundOn') : t('soundOff');
      if (soundEnabled) playPopSound(660);
    }

    // =========================================================================
    // 2. PLAYFUL WEB AUDIO SOUND EFFECTS
    // =========================================================================
    function ensureAudioCtx() {
      if (!soundEnabled) return null;
      if (!audioCtx) {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (AudioContext) audioCtx = new AudioContext();
      }
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
      return audioCtx;
    }

    function playPopSound(freq = 520, duration = 0.12) {
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      try {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(freq, ctx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(freq * 1.35, ctx.currentTime + duration);
        gain.gain.setValueAtTime(0.18, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + duration);
      } catch (_) {}
    }

    function playRockRumble() {
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      try {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(110, ctx.currentTime);
        osc.frequency.linearRampToValueAtTime(75, ctx.currentTime + 0.18);
        gain.gain.setValueAtTime(0.22, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.18);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.18);
      } catch (_) {}
    }

    function playSparkleFanfare() {
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      const notes = [523.25, 659.25, 783.99, 1046.5];
      notes.forEach((n, idx) => {
        setTimeout(() => playPopSound(n, 0.2), idx * 95);
      });
    }

    function playBreathTone(phase) {
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      try {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        const now = ctx.currentTime;
        if (phase === 'inhale') {
          osc.frequency.setValueAtTime(280, now);
          osc.frequency.linearRampToValueAtTime(520, now + 0.7);
        } else if (phase === 'hold') {
          osc.frequency.setValueAtTime(520, now);
        } else {
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.linearRampToValueAtTime(260, now + 0.7);
        }
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.75);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(now + 0.75);
      } catch (_) {}
    }

    // =========================================================================
    // 3. SCREEN NAVIGATION & STAR TRACKER
    // =========================================================================
    function clearAllTimers() {
      if (ch1Timer) { clearInterval(ch1Timer); ch1Timer = null; }
      if (ch2Timer) { clearInterval(ch2Timer); ch2Timer = null; }
      if (lemonTimer) { clearInterval(lemonTimer); lemonTimer = null; }
      stopSpeechRecognition();
      stopAllPronunciationAudio();
    }

    function stopAllPronunciationAudio() {
      if (activeTtsAudio) {
        try {
          activeTtsAudio.pause();
          activeTtsAudio.currentTime = 0;
        } catch (_) {}
        activeTtsAudio = null;
      }
      if ('speechSynthesis' in window) {
        try { window.speechSynthesis.cancel(); } catch (_) {}
      }
      const banner = document.getElementById('speakerStatusBanner');
      if (banner) banner.style.display = 'none';
    }

    function showScreen(screenId) {
      clearAllTimers();
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      const target = document.getElementById(screenId);
      if (target) target.classList.add('active');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function goHome() {
      playPopSound(480);
      showScreen('screen-hub');
    }

    function awardStar(key) {
      earnedStars[key] = true;
      const badge = document.getElementById(`star-${key}`);
      if (badge) badge.classList.add('earned');
      playSparkleFanfare();
      launchConfetti();
    }

    // =========================================================================
    // 4. CHAPTER 1: BREAK THE ROCK
    // =========================================================================
    function startChapter1() {
      playPopSound(540);
      showScreen('screen-ch1');
      rockStrength = 0;
      ch1Step = 1;

      document.getElementById('rockIntactGroup').style.display = 'block';
      document.getElementById('rockBrokenGroup').style.display = 'none';
      document.getElementById('rockGraphicWrap').classList.remove('rock-shaking');

      document.getElementById('ch1HoldControls').style.display = 'flex';
      document.getElementById('ch1FeelingBefore').style.display = 'none';
      document.getElementById('ch1RainbowStage').style.display = 'none';
      document.getElementById('ch1FeelingAfter').style.display = 'none';

      document.getElementById('rockStrengthFill').style.width = '0%';
      document.getElementById('rockStrengthLabel').textContent = 'Rock Tightness 石頭緊繃度: 0%';
      document.getElementById('ch1StepPill').textContent = 'Step 1 & 2 of 4 第 1-2 步（共 4 步）';
      document.getElementById('ch1ParentTip').innerHTML =
        '👨‍👩‍👧 Parent Tip 家長提示：Invite your child to squat down, hug both legs tight, and hide their head between their knees! Gently test if the rock holds strong.<br>邀請孩子蹲下來，雙手緊抱雙腿、低頭藏在膝蓋間，家長輕輕測試石頭是否緊緊抱住！';
      document.getElementById('ch1Instruction').innerHTML =
        'Squat down, hug your legs tight, and tap the button to hold your rock strong against the wind!<br>蹲下來緊抱雙腿，點擊按鈕像大石頭一樣抵擋強風！';
    }

    function pumpRockStrength() {
      playRockRumble();
      rockStrength = Math.min(100, rockStrength + 20);
      document.getElementById('rockStrengthFill').style.width = `${rockStrength}%`;
      document.getElementById('rockStrengthLabel').textContent = `Rock Tightness 石頭緊繃度: ${rockStrength}%`;

      const wrap = document.getElementById('rockGraphicWrap');
      wrap.classList.add('rock-shaking');
      setTimeout(() => wrap.classList.remove('rock-shaking'), 350);

      if (rockStrength >= 40 && rockStrength < 100) {
        document.getElementById('ch1Instruction').innerHTML =
          '💨 Whoosh! Strong wind is blowing! Keep holding tight like a rock!<br>呼呼！大風吹來了！繼續像石頭一樣緊緊抱住！';
      } else if (rockStrength >= 100) {
        setTimeout(() => {
          ch1Step = 3;
          document.getElementById('ch1StepPill').textContent = 'Step 3 of 4 第 3 步（共 4 步）';
          document.getElementById('ch1HoldControls').style.display = 'none';
          document.getElementById('ch1FeelingBefore').style.display = 'block';
          document.getElementById('ch1FeelingFeedback').textContent = '';
          document.getElementById('ch1ParentTip').innerHTML =
            '💬 Parent Tip 家長提示：Explain: “When you feel nervous or shy, your body becomes tight like a rock.”<br>向孩子說明：「當你感到緊張或害羞時，身體就會變得像石頭一樣緊繃。」';
          document.getElementById('ch1Instruction').innerHTML =
            'Great job holding tight! Now notice how your body feels.<br>做得好！現在一起覺察身體的感覺。';
        }, 400);
      }
    }

    function answerRockFeeling(choice) {
      playPopSound(600);
      const fb = document.getElementById('ch1FeelingFeedback');
      if (choice === 'tight') {
        fb.innerHTML = '✅ Yes! When we feel shy or nervous, our muscles become tight like a rock. Let’s use Rainbow Breathing to break the rock!<br>沒錯！害羞或緊張時，肌肉會像石頭一樣緊繃。現在用彩虹呼吸打破石頭吧！';
      } else {
        fb.innerHTML = '🌟 Good noticing! Holding tight makes our muscles work hard. Let’s use Rainbow Breathing to soften and break the rock!<br>觀察得很好！緊抱時肌肉很用力，現在用彩虹呼吸讓身體放鬆並打破石頭！';
      }

      setTimeout(() => {
        ch1Step = 4;
        document.getElementById('ch1StepPill').textContent = 'Step 4 of 4 第 4 步（共 4 步）';
        document.getElementById('ch1FeelingBefore').style.display = 'none';
        document.getElementById('ch1RainbowStage').style.display = 'flex';
        document.getElementById('ch1StartRainbowBtn').style.display = 'inline-flex';
        document.getElementById('ch1BreathPhase').textContent = 'Ready 準備';
        document.getElementById('ch1BreathTimer').textContent = '5';
        document.getElementById('ch1Instruction').innerHTML =
          'Draw a rainbow in the air: Inhale up (5s), Hold across (5s), Exhale down (5s) to break the rock!<br>在空中畫彩虹：吸氣向上（5秒）、屏氣橫過（5秒）、呼氣向下（5秒）打破石頭！';
      }, 1500);
    }

    function runRockRainbowBreathing() {
      const btn = document.getElementById('ch1StartRainbowBtn');
      const bubble = document.getElementById('ch1BreathBubble');
      const phaseEl = document.getElementById('ch1BreathPhase');
      const timerEl = document.getElementById('ch1BreathTimer');
      btn.style.display = 'none';

      const phases = [
        { name: 'Inhale Up 吸氣向上', type: 'inhale', scale: 1.28, bg: 'radial-gradient(circle at 30% 30%, #ffffff, #7dd3fc 55%, #0284c7 100%)' },
        { name: 'Hold Across 屏氣橫過', type: 'hold', scale: 1.28, bg: 'radial-gradient(circle at 30% 30%, #ffffff, #e9d5ff 55%, #9333ea 100%)' },
        { name: 'Exhale Down 呼氣向下', type: 'exhale', scale: 0.92, bg: 'radial-gradient(circle at 30% 30%, #ffffff, #bbf7d0 55%, #16a34a 100%)' }
      ];

      let pIdx = 0;
      let sec = 5;

      function applyPhase() {
        const p = phases[pIdx];
        phaseEl.textContent = p.name;
        timerEl.textContent = sec;
        bubble.style.transform = `scale(${p.scale})`;
        bubble.style.background = p.bg;
        playBreathTone(p.type);
      }

      applyPhase();
      ch1Timer = setInterval(() => {
        sec--;
        if (sec > 0) {
          timerEl.textContent = sec;
        } else {
          pIdx++;
          if (pIdx < phases.length) {
            sec = 5;
            applyPhase();
          } else {
            clearInterval(ch1Timer);
            ch1Timer = null;
            bubble.style.transform = 'scale(1)';
            document.getElementById('rockIntactGroup').style.display = 'none';
            document.getElementById('rockBrokenGroup').style.display = 'block';
            document.getElementById('ch1RainbowStage').style.display = 'none';
            document.getElementById('ch1FeelingAfter').style.display = 'block';
            playSparkleFanfare();
          }
        }
      }, 1000);
    }

    function finishChapter1() {
      awardStar('rock');
      setTimeout(() => startChapter2(), 1100);
    }

    // =========================================================================
    // 5. CHAPTER 2: RAINBOW BREATHING STUDIO
    // =========================================================================
    function startChapter2() {
      playPopSound(560);
      showScreen('screen-ch2');
      document.getElementById('ch2StartBtn').style.display = 'inline-flex';
      document.getElementById('ch2NextBtn').style.display = 'none';
      document.getElementById('ch2PhaseLabel').textContent = t('readyLabel');
      document.getElementById('ch2TimerLabel').textContent = '5';
      document.getElementById('ch2BreathBubble').style.transform = 'scale(1)';
      document.getElementById('rainbowGuideStar').setAttribute('transform', 'translate(40, 160)');
    }

    function startRainbowPractice() {
      const startBtn = document.getElementById('ch2StartBtn');
      const nextBtn = document.getElementById('ch2NextBtn');
      const phaseEl = document.getElementById('ch2PhaseLabel');
      const timerEl = document.getElementById('ch2TimerLabel');
      const bubble = document.getElementById('ch2BreathBubble');
      const star = document.getElementById('rainbowGuideStar');

      startBtn.style.display = 'none';
      nextBtn.style.display = 'none';

      const arcPoints = [
        // 5 steps up (Inhale)
        { x: 48, y: 120 }, { x: 64, y: 86 }, { x: 88, y: 58 }, { x: 118, y: 38 }, { x: 150, y: 26 },
        // 5 steps across (Hold)
        { x: 165, y: 22 }, { x: 180, y: 20 }, { x: 195, y: 22 }, { x: 210, y: 26 }, { x: 225, y: 32 },
        // 5 steps down (Exhale)
        { x: 252, y: 46 }, { x: 278, y: 68 }, { x: 298, y: 96 }, { x: 312, y: 128 }, { x: 320, y: 160 }
      ];

      let tick = 0;

      function updateTick() {
        const pt = arcPoints[tick];
        star.setAttribute('transform', `translate(${pt.x}, ${pt.y})`);

        if (tick < 5) {
          phaseEl.textContent = 'Inhale Up 吸氣向上';
          timerEl.textContent = 5 - tick;
          bubble.style.transform = 'scale(1.26)';
          bubble.style.background = 'radial-gradient(circle at 30% 30%, #ffffff, #7dd3fc 55%, #0284c7 100%)';
          if (tick === 0) playBreathTone('inhale');
        } else if (tick < 10) {
          phaseEl.textContent = 'Hold Across 屏氣橫過';
          timerEl.textContent = 10 - tick;
          bubble.style.transform = 'scale(1.26)';
          bubble.style.background = 'radial-gradient(circle at 30% 30%, #ffffff, #e9d5ff 55%, #9333ea 100%)';
          if (tick === 5) playBreathTone('hold');
        } else {
          phaseEl.textContent = 'Exhale Down 呼氣向下';
          timerEl.textContent = 15 - tick;
          bubble.style.transform = 'scale(0.92)';
          bubble.style.background = 'radial-gradient(circle at 30% 30%, #ffffff, #bbf7d0 55%, #16a34a 100%)';
          if (tick === 10) playBreathTone('exhale');
        }
      }

      updateTick();
      ch2Timer = setInterval(() => {
        tick++;
        if (tick < 15) {
          updateTick();
        } else {
          clearInterval(ch2Timer);
          ch2Timer = null;
          phaseEl.textContent = 'Calm & Relaxed! 平靜放鬆！';
          timerEl.textContent = '🌈';
          bubble.style.transform = 'scale(1)';
          startBtn.style.display = 'inline-flex';
          nextBtn.style.display = 'inline-flex';
          awardStar('rainbow');
        }
      }, 1000);
    }

    // =========================================================================
    // 6. CHAPTER 3: LEMON SQUEEZING EXERCISE
    // =========================================================================
    function startChapter3() {
      playPopSound(580);
      showScreen('screen-ch3');
      lemonRound = 1;
      shakeCount = 0;

      document.getElementById('lemonSqueezeStage').style.display = 'flex';
      document.getElementById('shakeItOffBox').style.display = 'none';
      document.getElementById('lemonLeft').classList.remove('lemon-squeezing');
      document.getElementById('lemonRight').classList.remove('lemon-squeezing');

      document.getElementById('ch3RoundPill').textContent = 'Round 1 of 3 第 1 回合（共 3 回合）';
      document.getElementById('lemonLiveStatus').textContent = 'Ready: Tighten your fists to squeeze! 準備：握緊拳頭擠檸檬！';
      document.getElementById('lemonTimerBadge').textContent = '5';
      document.getElementById('fistCueBadge').textContent = '✊✊ Tighten your fists! 用力握緊拳頭！';
      document.getElementById('lemonStartRoundBtn').style.display = 'inline-flex';
      document.getElementById('lemonStartRoundBtn').textContent = '🍋 Grab Lemons & Tighten Fists (Round 1) 握緊拳頭開始第 1 回合';
    }

    function squishLemonTap(el) {
      playPopSound(680, 0.14);
      el.style.transform = 'scale(0.75, 1.2)';
      setTimeout(() => { el.style.transform = 'scale(1, 1)'; }, 220);
    }

    function runLemonRound() {
      const btn = document.getElementById('lemonStartRoundBtn');
      const statusEl = document.getElementById('lemonLiveStatus');
      const badgeEl = document.getElementById('lemonTimerBadge');
      const fistCue = document.getElementById('fistCueBadge');
      const leftL = document.getElementById('lemonLeft');
      const rightL = document.getElementById('lemonRight');

      btn.style.display = 'none';

      const steps = [
        {
          label: `Round ${lemonRound}: INHALE & TIGHTEN FISTS! 吸氣並握緊拳頭擠檸檬！`,
          cue: '✊✊ Tighten your fists hard! 用力握緊雙拳！',
          squeezing: true,
          tone: 'inhale'
        },
        {
          label: `Round ${lemonRound}: HOLD TIGHT! 保持緊握拳頭！`,
          cue: '✊✊ Keep fists tight! 繼續緊握拳頭！',
          squeezing: true,
          tone: 'hold'
        },
        {
          label: `Round ${lemonRound}: EXHALE & OPEN FISTS! 呼氣並鬆開拳頭放鬆！`,
          cue: '🖐️🖐️ Open your fists & relax! 鬆開拳頭放輕鬆！',
          squeezing: false,
          tone: 'exhale'
        }
      ];

      let sIdx = 0;
      let sec = 5;

      function applyStep() {
        const st = steps[sIdx];
        statusEl.textContent = st.label;
        badgeEl.textContent = sec;
        fistCue.textContent = st.cue;
        if (st.squeezing) {
          leftL.classList.add('lemon-squeezing');
          rightL.classList.add('lemon-squeezing');
        } else {
          leftL.classList.remove('lemon-squeezing');
          rightL.classList.remove('lemon-squeezing');
        }
        playBreathTone(st.tone);
      }

      applyStep();
      lemonTimer = setInterval(() => {
        sec--;
        if (sec > 0) {
          badgeEl.textContent = sec;
        } else {
          sIdx++;
          if (sIdx < steps.length) {
            sec = 5;
            applyStep();
          } else {
            clearInterval(lemonTimer);
            lemonTimer = null;
            leftL.classList.remove('lemon-squeezing');
            rightL.classList.remove('lemon-squeezing');

            if (lemonRound < 3) {
              lemonRound++;
              document.getElementById('ch3RoundPill').textContent = `Round ${lemonRound} of 3 第 ${lemonRound} 回合（共 3 回合）`;
              statusEl.textContent = `Great! Ready for Round ${lemonRound}: Tighten your fists! 很棒！準備第 ${lemonRound} 回合：握緊拳頭！`;
              badgeEl.textContent = '5';
              fistCue.textContent = '✊✊ Tighten your fists! 用力握緊拳頭！';
              btn.textContent = `🍋 Tighten Fists for Round ${lemonRound} 握緊拳頭開始第 ${lemonRound} 回合`;
              btn.style.display = 'inline-flex';
              playPopSound(640);
            } else {
              // Proceed to Step 6: Shake It Off
              document.getElementById('lemonSqueezeStage').style.display = 'none';
              document.getElementById('shakeItOffBox').style.display = 'flex';
              document.getElementById('shakeMeterFill').style.width = '0%';
              playSparkleFanfare();
            }
          }
        }
      }, 1000);
    }

    function shakeHandsAction() {
      shakeCount++;
      playPopSound(440 + shakeCount * 45, 0.1);
      const pct = Math.min(100, shakeCount * 20);
      document.getElementById('shakeMeterFill').style.width = `${pct}%`;

      const hands = document.getElementById('shakeHandsGraphic');
      hands.classList.add('hands-shaking');
      setTimeout(() => hands.classList.remove('hands-shaking'), 300);

      if (pct >= 100) {
        awardStar('lemon');
        setTimeout(() => startFinale(), 1100);
      }
    }

    // =========================================================================
    // 7. CHAPTER 4 / FINALE: SPEAK BRAVELY (TRILINGUAL TTS + MIC SENSOR)
    // =========================================================================
    const PHRASE_DATA = [
      {
        display: '“Hello, nice to meet you!” 「你好，很高興認識你！」',
        tts: {
          'zh-HK': '你好，很高興認識你！',
          'zh-CN': '你好，很高兴认识你！',
          'en-US': 'Hello, nice to meet you!'
        },
        wholeTargets: [
          'hellonicetomeetyou',
          '你好很高興認識你',
          '你好很高兴认识你',
          '你好我好高興認識你',
          '你好我好高兴认识你'
        ]
      },
      {
        display: '“Excuse me, may I have a turn?” 「唔好意思，請問可以輪到我嗎？」',
        tts: {
          'zh-HK': '唔好意思，請問可以輪到我嗎？',
          'zh-CN': '不好意思，请问可以轮到我吗？',
          'en-US': 'Excuse me, may I have a turn?'
        },
        wholeTargets: [
          'excusememayihaveaturn',
          '唔好意思請問可以輪到我嗎',
          '唔好意思请问可以轮到我吗',
          '唔好意思請問可唔可以輪到我',
          '唔好意思请问可不可以轮到我',
          '不好意思請問可以輪到我嗎',
          '不好意思请问可以轮到我吗'
        ]
      },
      {
        display: '“Thank you very much!” 「非常多謝你！」',
        tts: {
          'zh-HK': '非常多謝你！',
          'zh-CN': '非常谢谢你！',
          'en-US': 'Thank you very much!'
        },
        wholeTargets: [
          'thankyouverymuch',
          '非常多謝你',
          '非常多谢你',
          '非常謝謝你',
          '非常谢谢你',
          '非常唔該你',
          '非常唔该你'
        ]
      },
      {
        display: '“My favorite color is rainbow!” 「我最喜歡的顏色是彩虹色！」',
        tts: {
          'zh-HK': '我最鍾意嘅顏色係彩虹色！',
          'zh-CN': '我最喜欢的颜色是彩虹色！',
          'en-US': 'My favorite color is rainbow!'
        },
        wholeTargets: [
          'myfavoritecolorisrainbow',
          'myfavouritecolorisrainbow',
          '我最喜歡的顏色是彩虹色',
          '我最喜欢的颜色是彩虹色',
          '我最鍾意嘅顏色係彩虹色',
          '我最钟意的颜色是彩虹色',
          '我最喜歡的顏色是彩虹',
          '我最喜欢的颜色是彩虹',
          '我最鍾意嘅顏色係彩虹'
        ]
      }
    ];

    function updateSelectedPhraseDisplay() {
      const disp = document.getElementById('selectedPhraseDisplay');
      if (disp && PHRASE_DATA[selectedPhraseIdx]) {
        disp.textContent = PHRASE_DATA[selectedPhraseIdx].display;
      }
    }

    function selectSpeakPrompt(cardEl, idx) {
      playPopSound(580);
      selectedPhraseIdx = idx;
      document.querySelectorAll('.speak-prompt-card').forEach(c => c.classList.remove('active'));
      if (cardEl) cardEl.classList.add('active');
      updateSelectedPhraseDisplay();

      resetThreeLangSttDisplay();
      const txBox = document.getElementById('speechTranscriptBox');
      if (txBox) txBox.style.display = 'none';
      const nextWrap = document.getElementById('nextStepBraveWrap');
      if (nextWrap) nextWrap.style.display = 'none';
      braveVoiceScore = 0;
      const meterEl = document.getElementById('braveVoiceMeter');
      if (meterEl) meterEl.style.width = '0%';
    }

    function resetThreeLangSttDisplay() {
      const wholeTextEl = document.getElementById('liveSttWholeText');
      if (wholeTextEl) {
        wholeTextEl.textContent = '—';
        wholeTextEl.style.background = '#ffffff';
        wholeTextEl.style.borderColor = '#e2e8f0';
        wholeTextEl.style.color = '#1e293b';
      }
      const heardLabel = document.getElementById('speechHeardLabel');
      if (heardLabel) heardLabel.textContent = '';
    }

    function speakBravePhrase(langCode) {
      const item = PHRASE_DATA[selectedPhraseIdx];
      if (!item) return;

      ensureAudioCtx();
      stopAllPronunciationAudio();

      const textToSpeak = item.tts[langCode] || item.tts['en-US'];
      const langNames = {
        'zh-HK': 'Cantonese 粵語',
        'zh-CN': 'Putonghua 普通話',
        'en-US': 'English 英語'
      };

      const banner = document.getElementById('speakerStatusBanner');
      if (banner) {
        banner.style.display = 'block';
        banner.textContent = `🔊 Playing (${langNames[langCode] || langCode}): ${textToSpeak}`;
      }

      // Build fallback online TTS URLs (works inside sandboxed iframes where speechSynthesis is blocked)
      const tlMap = { 'zh-HK': 'zh-HK', 'zh-CN': 'zh-CN', 'en-US': 'en' };
      const tl = tlMap[langCode] || 'en';
      const fallbackUrls = [
        `https://translate.googleapis.com/translate_tts?ie=UTF-8&client=gtx&tl=${encodeURIComponent(tl)}&q=${encodeURIComponent(textToSpeak)}`,
        `https://dict.youdao.com/dictvoice?audio=${encodeURIComponent(textToSpeak)}&le=${langCode === 'en-US' ? 'eng' : 'zh'}`
      ];

      function playFallbackAudio(urlIndex = 0) {
        if (urlIndex >= fallbackUrls.length) {
          playPopSound(580, 0.16);
          if (banner) {
            banner.textContent = `💬 Read aloud 一起讀 (${langNames[langCode]}): ${textToSpeak}`;
          }
          return;
        }
        try {
          const audio = new Audio();
          audio.crossOrigin = 'anonymous';
          audio.src = fallbackUrls[urlIndex];
          activeTtsAudio = audio;
          audio.onended = () => {
            if (banner) banner.style.display = 'none';
          };
          audio.onerror = () => {
            playFallbackAudio(urlIndex + 1);
          };
          const playPromise = audio.play();
          if (playPromise && typeof playPromise.catch === 'function') {
            playPromise.catch(() => playFallbackAudio(urlIndex + 1));
          }
        } catch (_) {
          playFallbackAudio(urlIndex + 1);
        }
      }

      // Try native Web Speech Synthesis first if supported & has matching voice, otherwise fall back immediately
      if ('speechSynthesis' in window) {
        try {
          const voices = window.speechSynthesis.getVoices();
          const matchedVoice =
            voices.find(v => v.lang.toLowerCase() === langCode.toLowerCase()) ||
            voices.find(v => v.lang.toLowerCase().startsWith(langCode.toLowerCase())) ||
            (langCode === 'zh-HK'
              ? voices.find(v => /cantonese|hong\s*kong|zh-hk|yue/i.test(`${v.name} ${v.lang}`))
              : voices.find(v => v.lang.toLowerCase().startsWith(langCode.slice(0, 2).toLowerCase())));

          // If browser has no voice for this language (common on desktop/Android for Cantonese), use audio fallback
          if (voices.length > 0 && !matchedVoice) {
            playFallbackAudio(0);
            return;
          }

          const utter = new SpeechSynthesisUtterance(textToSpeak);
          utter.lang = langCode;
          utter.rate = 0.92;
          utter.pitch = 1.06;
          if (matchedVoice) utter.voice = matchedVoice;

          let started = false;
          utter.onstart = () => { started = true; };
          utter.onend = () => {
            if (banner) banner.style.display = 'none';
          };
          utter.onerror = () => {
            playFallbackAudio(0);
          };

          window.speechSynthesis.speak(utter);

          // If sandboxed iframe silently blocks speechSynthesis without firing onerror, trigger audio fallback after 450ms
          setTimeout(() => {
            if (!started && !window.speechSynthesis.speaking) {
              try { window.speechSynthesis.cancel(); } catch (_) {}
              playFallbackAudio(0);
            }
          }, 450);
          return;
        } catch (_) {
          playFallbackAudio(0);
          return;
        }
      }

      playFallbackAudio(0);
    }

    function normalizeForCompare(str) {
      return str
        .toLowerCase()
        .replace(/[.,!?;:'"“”「」，。！？、\s]/g, '');
    }

    function checkPhraseMatch(spokenRaw) {
      const normSpoken = normalizeForCompare(spokenRaw);
      if (!normSpoken) return false;
      const item = PHRASE_DATA[selectedPhraseIdx];
      if (!item || !item.wholeTargets) return false;
      return item.wholeTargets.some(target => {
        const normTarget = normalizeForCompare(target);
        return normSpoken.includes(normTarget);
      });
    }

    function boostBraveVoice(score) {
      braveVoiceScore = Math.min(100, score);
      const meterEl = document.getElementById('braveVoiceMeter');
      if (meterEl) meterEl.style.width = `${braveVoiceScore}%`;
      if (braveVoiceScore >= 100) {
        stopSpeechRecognition(true);
        awardStar('brave');
        const note = document.getElementById('micStatusNote');
        if (note) {
          note.textContent = `✅ Correct! Microphone stopped. Tap "Next Step" below! 正確！麥克風已停止感應，請按下方「下一步」！`;
        }
        const nextWrap = document.getElementById('nextStepBraveWrap');
        if (nextWrap) {
          nextWrap.style.display = 'block';
        }
      }
    }

    function goToBraveCertificate() {
      playSparkleFanfare();
      document.getElementById('bravePracticeStage').style.display = 'none';
      document.getElementById('braveCertificateStage').style.display = 'block';
    }

    function startFinale() {
      playPopSound(620);
      showScreen('screen-ch4');
      braveVoiceScore = 0;
      const practiceStage = document.getElementById('bravePracticeStage');
      const certStage = document.getElementById('braveCertificateStage');
      const meterEl = document.getElementById('braveVoiceMeter');
      const txBox = document.getElementById('speechTranscriptBox');
      const nextWrap = document.getElementById('nextStepBraveWrap');
      const micNote = document.getElementById('micStatusNote');
      const diagBanner = document.getElementById('micDiagnosticBanner');

      if (practiceStage) practiceStage.style.display = 'flex';
      if (certStage) certStage.style.display = 'none';
      if (meterEl) meterEl.style.width = '0%';
      resetThreeLangSttDisplay();
      if (txBox) txBox.style.display = 'none';
      if (nextWrap) nextWrap.style.display = 'none';
      if (diagBanner) diagBanner.style.display = 'none';
      if (micNote) micNote.textContent = t('micNoteDefault');
      updateSelectedPhraseDisplay();
    }

    function showMicDiagnostic(reasonCode) {
      const diagBanner = document.getElementById('micDiagnosticBanner');
      if (!diagBanner) return;

      const inIframe = (() => {
        try { return window.self !== window.top; } catch (_) { return true; }
      })();

      let msg = '';
      if (inIframe) {
        msg = `🔒 Embedded Frame Notice (${reasonCode}): This page is inside a restricted preview/embed iframe without microphone hardware permission. To use the live microphone, open this HTML file directly in Chrome/Edge or host it on an HTTPS page—or tap the green “Parent Confirm” button above right now!<br>嵌入式視窗提示（${reasonCode}）：目前頁面位於受安全限制的預覽或嵌入框架中，瀏覽器會封鎖麥克風。請在 Chrome/Edge 直接開啟檔案或上載至 HTTPS 網頁以使用即時收音，或直接按上方綠色「家長確認已勇敢讀出」按鈕！`;
      } else {
        msg = `⚠️ Microphone Status (${reasonCode}): Please allow microphone permission in your browser address bar (🔒) or system settings, or tap “Parent Confirm” above.<br>麥克風狀態（${reasonCode}）：請在瀏覽器網址列（🔒）或系統設定中允許麥克風權限，或按上方「家長確認已勇敢讀出」。`;
      }
      diagBanner.innerHTML = msg;
      diagBanner.style.display = 'block';
    }

    function toggleMicListener() {
      if (isListeningSpeech) {
        stopSpeechRecognition();
        return;
      }

      const diagBanner = document.getElementById('micDiagnosticBanner');
      if (diagBanner) diagBanner.style.display = 'none';

      if (!micPermissionGranted) {
        openMicPermissionModal();
      } else {
        startSpeechRecognition();
      }
    }

    function openMicPermissionModal() {
      playPopSound(560);
      const modal = document.getElementById('micPermissionModal');
      if (modal) modal.style.display = 'flex';
    }

    function closeMicPermissionModal() {
      playPopSound(440);
      const modal = document.getElementById('micPermissionModal');
      if (modal) modal.style.display = 'none';
    }

    async function confirmAndRequestMicPermission() {
      closeMicPermissionModal();

      if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
        try {
          const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
          // Stop the raw audio stream immediately so SpeechRecognition can claim the mic cleanly
          stream.getTracks().forEach(track => track.stop());
          micPermissionGranted = true;
          startSpeechRecognition();
        } catch (err) {
          micPermissionGranted = false;
          const note = document.getElementById('micStatusNote');
          if (note) note.textContent = t('micNoteError');
          showMicDiagnostic(err && err.name ? err.name : 'NotAllowedError');
        }
      } else {
        micPermissionGranted = true;
        startSpeechRecognition();
      }
    }

    function startSpeechRecognition() {
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      const note = document.getElementById('micStatusNote');
      const btn = document.getElementById('micListenBtn');
      const txBox = document.getElementById('speechTranscriptBox');
      const heardLabel = document.getElementById('speechHeardLabel');

      if (!SpeechRecognition) {
        note.textContent = t('micNoteError');
        showMicDiagnostic('SpeechRecognitionUnsupported');
        return;
      }

      if (!micPermissionGranted) {
        openMicPermissionModal();
      } else {
        startSpeechRecognition();
      }
    }

    function openMicPermissionModal() {
      playPopSound(560);
      const modal = document.getElementById('micPermissionModal');
      if (modal) modal.style.display = 'flex';
    }

    function closeMicPermissionModal() {
      playPopSound(440);
      const modal = document.getElementById('micPermissionModal');
      if (modal) modal.style.display = 'none';
    }

    async function confirmAndRequestMicPermission() {
      closeMicPermissionModal();
      const note = document.getElementById('micStatusNote');

      if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
        try {
          const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
          // Stop the raw audio stream immediately so SpeechRecognition can claim the mic cleanly
          stream.getTracks().forEach(track => track.stop());
          micPermissionGranted = true;
          startSpeechRecognition();
        } catch (err) {
          // Even if getUserMedia throws inside a restricted frame, attempt SpeechRecognition directly
          micPermissionGranted = true;
          startSpeechRecognition();
        }
      } else {
        micPermissionGranted = true;
        startSpeechRecognition();
      }
    }

    function startSpeechRecognition() {
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      const note = document.getElementById('micStatusNote');
      const btn = document.getElementById('micListenBtn');
      const txBox = document.getElementById('speechTranscriptBox');
      const heardLabel = document.getElementById('speechHeardLabel');

      if (!SpeechRecognition) {
        note.textContent = t('micNoteError');
        return;
      }

      stopSpeechRecognition();
      isListeningSpeech = true;
      btn.textContent = t('micListeningBtn');
      note.textContent = t('micNoteActive');
      resetThreeLangSttDisplay();
      txBox.style.display = 'block';
      txBox.style.background = '#f8fafc';
      txBox.style.borderColor = '#cbd5e1';
      txBox.style.color = '#334155';
      heardLabel.textContent = t('heardTryAgain');

      let pulseVal = 15;
      micInterval = setInterval(() => {
        pulseVal = pulseVal === 15 ? 35 : 15;
        const meterEl = document.getElementById('braveVoiceMeter');
        if (braveVoiceScore < 100 && meterEl) {
          meterEl.style.width = `${pulseVal}%`;
        }
      }, 450);

      // Cycle across Cantonese (zh-HK), Putonghua (zh-CN), and English (en-US)
      const recognitionLangs = [
        { code: 'zh-HK', label: 'Cantonese 粵語' },
        { code: 'zh-CN', label: 'Putonghua 普通話' },
        { code: 'en-US', label: 'English 英語' }
      ];
      activeRecLangIdx = 0;

      function launchSingleRecognizer() {
        if (!isListeningSpeech) return;
        const langObj = recognitionLangs[activeRecLangIdx % recognitionLangs.length];
        const rec = new SpeechRecognition();
        rec.lang = langObj.code;
        rec.continuous = false;
        rec.interimResults = true;

        rec.onresult = (event) => {
          if (!isListeningSpeech) return;
          let combinedTranscript = '';
          for (let i = event.resultIndex; i < event.results.length; i++) {
            combinedTranscript += event.results[i][0].transcript + ' ';
          }
          const trimmed = combinedTranscript.trim();
          if (!trimmed) return;

          txBox.style.display = 'block';
          const wholeTextEl = document.getElementById('liveSttWholeText');
          if (wholeTextEl) {
            wholeTextEl.textContent = `“${trimmed}”`;
          }

          const matched = checkPhraseMatch(trimmed);

          if (matched) {
            if (wholeTextEl) {
              wholeTextEl.style.background = '#dcfce7';
              wholeTextEl.style.borderColor = '#16a34a';
              wholeTextEl.style.color = '#065f46';
              wholeTextEl.textContent = `✅ “${trimmed}”`;
            }
            txBox.style.background = '#ecfdf5';
            txBox.style.borderColor = '#34d399';
            txBox.style.color = '#065f46';
            heardLabel.textContent = `✅ Correct! 正確！`;
            playPopSound(780);
            boostBraveVoice(100);
          } else {
            if (wholeTextEl) {
              wholeTextEl.style.background = '#ffffff';
              wholeTextEl.style.borderColor = '#fbbf24';
              wholeTextEl.style.color = '#92400e';
            }
            txBox.style.background = '#fffbeb';
            txBox.style.borderColor = '#fbbf24';
            txBox.style.color = '#92400e';
            heardLabel.textContent = t('heardTryAgain');
            const meterEl = document.getElementById('braveVoiceMeter');
            if (meterEl) meterEl.style.width = '50%';
          }
        };

        rec.onerror = (e) => {
          const errCode = e && e.error ? e.error : 'mic-error';
          if (errCode === 'not-allowed' || errCode === 'service-not-allowed' || errCode === 'audio-capture') {
            micPermissionGranted = false;
            note.textContent = t('micNoteError');
            showMicDiagnostic(errCode);
            stopSpeechRecognition();
          }
        };

        rec.onend = () => {
          if (isListeningSpeech && braveVoiceScore < 100) {
            activeRecLangIdx++;
            setTimeout(launchSingleRecognizer, 120);
          }
        };

        activeSpeechRec = rec;
        try {
          rec.start();
        } catch (err) {
          note.textContent = t('micNoteError');
          showMicDiagnostic(err && err.name ? err.name : 'StartError');
          stopSpeechRecognition();
        }
      }

      launchSingleRecognizer();
    }

    function stopSpeechRecognition(keepSuccessNote = false) {
      isListeningSpeech = false;
      if (micInterval) {
        clearInterval(micInterval);
        micInterval = null;
      }
      if (activeSpeechRec) {
        activeSpeechRec.onend = null;
        try { activeSpeechRec.abort(); } catch (_) {
          try { activeSpeechRec.stop(); } catch (__) {}
        }
        activeSpeechRec = null;
      }

      const btn = document.getElementById('micListenBtn');
      const note = document.getElementById('micStatusNote');
      if (btn) btn.textContent = t('useMicBtn');
      if (note && !keepSuccessNote) note.textContent = t('micNoteDefault');
    }

    // =========================================================================
    // 8. CONFETTI CELEBRATION ANIMATION
    // =========================================================================
    function launchConfetti() {
      const canvas = document.getElementById('confettiCanvas');
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const colors = ['#f87171', '#fbbf24', '#4ade80', '#38bdf8', '#c084fc', '#f472b6'];
      const pieces = Array.from({ length: 70 }, () => ({
        x: Math.random() * canvas.width,
        y: -20 - Math.random() * 140,
        r: 5 + Math.random() * 6,
        color: colors[Math.floor(Math.random() * colors.length)],
        vy: 3 + Math.random() * 4,
        vx: -2 + Math.random() * 4,
        rot: Math.random() * Math.PI * 2
      }));

      let frame = 0;
      function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pieces.forEach(p => {
          p.x += p.vx;
          p.y += p.vy;
          p.rot += 0.08;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.r, -p.r * 0.6, p.r * 2, p.r * 1.2);
          ctx.restore();
        });
        frame++;
        if (frame < 120) {
          requestAnimationFrame(draw);
        } else {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
      }
      draw();
    }

    window.addEventListener('resize', () => {
      const canvas = document.getElementById('confettiCanvas');
      if (canvas) {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }
    });

    window.onload = function () {
      if ('speechSynthesis' in window) {
        window.speechSynthesis.getVoices();
      }
      applyTranslations();
    };
  </script>
</body>
</html>
