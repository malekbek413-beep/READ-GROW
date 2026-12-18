<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>READ & GROW | اقرأ وانمو 🌱</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cairo & Tajawal & Fredoka -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800;900&family=Fredoka:wght@600;700&family=Tajawal:wght@500;700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      --sky-blue: #38BDF8;
      --light-yellow: #FDE047;
      --mint-green: #34D399;
      --warm-orange: #FB923C;
      --cosmic-dark: #070B24;
    }

    body {
      font-family: 'Cairo', 'Tajawal', sans-serif;
      background-color: #070B24;
      color: #1E293B;
      overflow-x: hidden;
      user-select: none;
    }

    .font-english {
      font-family: 'Fredoka', 'Cairo', sans-serif;
    }

    /* Full-bleed Hero Background using the user's provided 3rd image */
    .hero-bg-scene {
      background-image: linear-gradient(
          to bottom,
          rgba(7, 11, 36, 0.15) 0%,
          rgba(7, 11, 36, 0.25) 60%,
          rgba(7, 11, 36, 0.92) 100%
        ),
        url('WhatsApp Image 2026-12-11 at 8.43.34 PM.jpeg');
      background-size: cover;
      background-position: center center;
      background-repeat: no-repeat;
    }

    /* Subtle cosmic stars pattern for inner sections */
    .cosmic-backdrop {
      background: radial-gradient(circle at 15% 20%, rgba(56, 189, 248, 0.16), transparent 35%),
                  radial-gradient(circle at 85% 30%, rgba(168, 85, 247, 0.18), transparent 40%),
                  radial-gradient(circle at 50% 80%, rgba(52, 211, 153, 0.12), transparent 45%),
                  linear-gradient(180deg, #090E2C 0%, #111947 50%, #090E2C 100%);
    }

    /* Bubbly 3D Child-Friendly Buttons */
    .btn-bubble {
      transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
      box-shadow: 0 7px 0 rgba(0, 0, 0, 0.25), 0 12px 20px rgba(0, 0, 0, 0.25);
    }
    .btn-bubble:hover {
      transform: translateY(-3px) scale(1.02);
    }
    .btn-bubble:active {
      transform: translateY(4px) scale(0.98);
      box-shadow: 0 2px 0 rgba(0, 0, 0, 0.25);
    }

    /* Glowing Central Platform Effect */
    .platform-glow {
      background: radial-gradient(ellipse at center, rgba(14, 24, 68, 0.84) 0%, rgba(14, 24, 68, 0.62) 65%, rgba(14, 24, 68, 0) 100%);
      backdrop-filter: blur(6px);
    }

    /* Animations */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }
    .animate-float {
      animation: floatSlow 3.2s ease-in-out infinite;
    }

    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 20px rgba(56, 189, 248, 0.45); }
      50% { box-shadow: 0 0 38px rgba(253, 224, 71, 0.75); }
    }
    .animate-glow {
      animation: pulseGlow 2.8s infinite;
    }

    @keyframes popIn {
      0% { transform: scale(0.8); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popIn 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    /* Word Highlighting in Stories */
    .story-word {
      display: inline-block;
      padding: 4px 10px;
      margin: 3px 2px;
      border-radius: 14px;
      transition: all 0.2s ease;
      cursor: pointer;
    }
    .story-word:hover {
      background-color: #E0F2FE;
    }
    .story-word.active-word {
      background-color: #FDE047;
      color: #0F172A;
      transform: scale(1.14);
      box-shadow: 0 4px 14px rgba(250, 204, 21, 0.65);
      font-weight: 900;
    }

    /* Focus Mode Styling */
    body.focus-mode-active .distraction-element {
      display: none !important;
    }
    body.focus-mode-active .focus-container {
      max-width: 780px !important;
      margin: 2rem auto !important;
      background: #FFFFFF !important;
      box-shadow: 0 25px 60px rgba(0,0,0,0.6) !important;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 10px; }
    ::-webkit-scrollbar-track { background: #090E2C; }
    ::-webkit-scrollbar-thumb { background: #38BDF8; border-radius: 999px; }

    /* ========================================== */
    /* DEEP SPACE IMMERSIVE EFFECTS               */
    /* ========================================== */
    #spaceCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
      opacity: 0.78;
    }

    main, header, footer {
      position: relative;
      z-index: 10;
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.35; transform: scale(0.85); }
      50% { opacity: 1; transform: scale(1.25); }
    }

    @keyframes shootingStar {
      0% { transform: translateX(0) translateY(0) rotate(-35deg); opacity: 0; }
      10% { opacity: 1; }
      70% { opacity: 1; }
      100% { transform: translateX(-520px) translateY(320px) rotate(-35deg); opacity: 0; }
    }

    @keyframes planetDrift {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-16px) rotate(4deg); }
    }

    .shooting-star {
      position: fixed;
      top: 12%;
      right: 15%;
      width: 130px;
      height: 2px;
      background: linear-gradient(90deg, rgba(255,255,255,0), #7DD3FC, #FFFFFF);
      border-radius: 999px;
      filter: drop-shadow(0 0 8px #38BDF8);
      pointer-events: none;
      z-index: 2;
      animation: shootingStar 7s linear infinite;
    }

    .shooting-star-2 {
      top: 28%;
      right: 55%;
      animation-delay: 3.5s;
      animation-duration: 9s;
    }

    .floating-planet {
      position: fixed;
      pointer-events: none;
      z-index: 1;
      opacity: 0.22;
      animation: planetDrift 8s ease-in-out infinite;
    }

    .neon-space-border {
      box-shadow: 0 0 28px rgba(56, 189, 248, 0.35), inset 0 0 20px rgba(124, 58, 237, 0.25);
    }

    /* ========================================== */
    /* SPACE ANIMATED LOGO & SLOGAN EFFECTS       */
    /* ========================================== */
    @keyframes logoOrbitGlow {
      0%, 100% {
        box-shadow: 0 0 12px rgba(56, 189, 248, 0.65), 0 0 24px rgba(124, 58, 237, 0.35);
        transform: translateY(0px) scale(1);
      }
      50% {
        box-shadow: 0 0 22px rgba(253, 224, 71, 0.8), 0 0 38px rgba(56, 189, 248, 0.65);
        transform: translateY(-3px) scale(1.04);
      }
    }

    @keyframes cosmicShimmer {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    @keyframes sloganPulseSpace {
      0%, 100% {
        transform: translateY(0px);
        box-shadow: 0 0 14px rgba(168, 85, 247, 0.55), 0 0 26px rgba(56, 189, 248, 0.25);
      }
      50% {
        transform: translateY(-4px);
        box-shadow: 0 0 24px rgba(56, 189, 248, 0.85), 0 0 40px rgba(253, 224, 71, 0.45);
      }
    }

    .space-logo-orbit {
      position: relative;
      animation: logoOrbitGlow 3.2s ease-in-out infinite;
    }

    .space-logo-orbit::after {
      content: '';
      position: absolute;
      inset: -5px;
      border-radius: 1.25rem;
      border: 2px dashed rgba(125, 211, 252, 0.75);
      animation: spin 10s linear infinite;
      pointer-events: none;
    }

    @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .space-title-animated {
      background: linear-gradient(90deg, #FEF08A, #38BDF8, #C084FC, #34D399, #FEF08A);
      background-size: 300% 300%;
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      animation: cosmicShimmer 5s ease infinite, floatSlow 3.5s ease-in-out infinite;
      filter: drop-shadow(0 0 14px rgba(56, 189, 248, 0.5));
    }

    .space-slogan-pill {
      animation: sloganPulseSpace 3s ease-in-out infinite;
      background: linear-gradient(120deg, rgba(109, 40, 217, 0.9), rgba(14, 116, 144, 0.9), rgba(109, 40, 217, 0.9));
      background-size: 200% 200%;
      animation: cosmicShimmer 4s ease infinite, sloganPulseSpace 3s ease-in-out infinite;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-yellow-300 selection:text-slate-900">

  <!-- Animated Starfield Canvas & Ambient Space Decor -->
  <canvas id="spaceCanvas" class="distraction-element"></canvas>
  <div class="shooting-star distraction-element"></div>
  <div class="shooting-star shooting-star-2 distraction-element"></div>

  <!-- Subtle Floating Ringed Planet -->
  <div class="floating-planet top-24 left-6 w-24 h-24 sm:w-32 sm:h-32 distraction-element">
    <svg viewBox="0 0 120 120" class="w-full h-full">
      <defs>
        <radialGradient id="planetGrad" cx="35%" cy="35%" r="65%">
          <stop offset="0%" stop-color="#7DD3FC"/>
          <stop offset="60%" stop-color="#4F46E5"/>
          <stop offset="100%" stop-color="#1E1B4B"/>
        </radialGradient>
      </defs>
      <ellipse cx="60" cy="60" rx="52" ry="15" fill="none" stroke="#FDE047" stroke-width="4" transform="rotate(-18 60 60)" opacity="0.8"/>
      <circle cx="60" cy="60" r="28" fill="url(#planetGrad)"/>
    </svg>
  </div>

  <!-- Subtle Floating Rocket -->
  <div class="floating-planet bottom-28 right-8 text-5xl sm:text-6xl distraction-element" style="animation-duration: 6s;">
    🚀
  </div>

  <!-- TOP NAVIGATION BAR (Simple, Big Icons, Zero Clutter) -->
  <header class="sticky top-0 z-40 bg-[#070B24]/90 backdrop-blur-md border-b border-sky-400/25 px-3 sm:px-6 py-2.5 distraction-element">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <!-- Brand Logo + Title -->
      <button onclick="navigateTo('home')" class="flex items-center gap-3 text-right group focus:outline-none">
        <div class="space-logo-orbit w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-white p-1 shadow-lg border-2 border-sky-300 overflow-visible flex items-center justify-center group-hover:scale-105 transition">
          <img
            src="WhatsApp Image 2026-12-11 at 5.19.28 PM.jpeg"
            alt="READ & GROW Logo"
            class="w-full h-full object-contain"
            onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
          />
          <!-- Fallback SVG Logo matching the open book + purple swoosh + star -->
          <div style="display:none" class="w-full h-full items-center justify-center bg-indigo-50 rounded-xl">
            <svg viewBox="0 0 64 64" class="w-10 h-10">
              <path d="M10 22 C20 18, 28 22, 32 26 C36 22, 44 18, 54 22 L54 44 C44 40, 36 44, 32 48 C28 44, 20 40, 10 44 Z" fill="#1E1B4B"/>
              <path d="M8 46 Q32 58 56 30" stroke="#7C3AED" stroke-width="4" fill="none" stroke-linecap="round"/>
              <polygon points="52,10 54,16 60,18 54,20 52,26 50,20 44,18 50,16" fill="#7C3AED"/>
            </svg>
          </div>
        </div>
        <div>
          <div class="flex items-center gap-1.5">
            <span class="font-english font-bold text-lg sm:text-2xl text-white tracking-wide">READ & GROW</span>
            <span class="text-xl">🌱</span>
          </div>
          <p class="text-xs sm:text-sm text-sky-300 font-bold">اقرأ وانمو • كل كلمة تُنمّيك</p>
        </div>
      </button>

      <!-- Quick Action Pills (Big, Visual, Child-Friendly) -->
      <nav class="flex items-center gap-2 sm:gap-3">
        <button onclick="navigateTo('home')" class="btn-bubble bg-sky-400 hover:bg-sky-300 text-slate-950 font-extrabold px-3.5 py-2 sm:px-4 sm:py-2.5 rounded-2xl text-sm sm:text-base flex items-center gap-1.5">
          <span>🏠</span>
          <span class="hidden sm:inline">الرئيسية</span>
        </button>

        <button onclick="openPlacementModal()" class="btn-bubble bg-emerald-400 hover:bg-emerald-300 text-slate-950 font-extrabold px-3.5 py-2 sm:px-4 sm:py-2.5 rounded-2xl text-sm sm:text-base flex items-center gap-1.5">
          <span>🧭</span>
          <span>ابدأ رحلتي</span>
        </button>

        <button onclick="openTranslatorModal()" class="btn-bubble bg-purple-400 hover:bg-purple-300 text-slate-950 font-extrabold px-3.5 py-2 sm:px-4 sm:py-2.5 rounded-2xl text-sm sm:text-base flex items-center gap-1.5">
          <span>🌍</span>
          <span class="hidden sm:inline">مترجم GROW</span>
        </button>

        <button onclick="navigateTo('progress')" class="btn-bubble bg-yellow-300 hover:bg-yellow-200 text-slate-950 font-extrabold px-3.5 py-2 sm:px-4 sm:py-2.5 rounded-2xl text-sm sm:text-base flex items-center gap-1.5">
          <span>⭐</span>
          <span id="headerStarsCount">0</span>
        </button>

        <button onclick="toggleSoundMute()" id="muteBtn" title="تشغيل / كتم الصوت" class="btn-bubble bg-white/95 hover:bg-white text-slate-900 font-extrabold p-2.5 rounded-2xl text-base">
          🔊
        </button>
      </nav>
    </div>
  </header>

  <!-- MAIN CONTENT AREA -->
  <main class="flex-grow">

    <!-- ========================================================= -->
    <!-- VIEW 1: HERO / LANDING SCREEN (الصورة الثالثة خلفية رئيسية) -->
    <!-- ========================================================= -->
    <section id="view-home" class="block">
      <!-- Hero Full-Bleed Scene preserving Left Girl & Right Robot GROW -->
      <div class="hero-bg-scene relative min-h-[78vh] sm:min-h-[84vh] flex flex-col items-center justify-center px-4 py-10 text-center">
        
        <!-- Top Floating Badge -->
        <div class="mb-4 inline-flex items-center gap-2 bg-slate-950/75 border border-sky-400/50 text-sky-200 px-4 py-1.5 rounded-full text-xs sm:text-sm font-bold shadow-lg backdrop-blur-sm">
          <span>✨ منصة تفاعلية ذكية لتعلم القراءة للأطفال</span>
        </div>

        <!-- Central Glowing Platform Content (Positioned cleanly in center so side characters shine!) -->
        <div class="platform-glow neon-space-border max-w-2xl w-full mx-auto rounded-[2.5rem] p-6 sm:p-10 border border-sky-400/50 shadow-2xl animate-pop">
          <h1 class="font-english space-title-animated text-4xl sm:text-6xl md:text-7xl font-extrabold tracking-wide mb-2">
            READ & GROW 🌱
          </h1>

          <p class="font-english space-slogan-pill text-lg sm:text-2xl font-bold text-white inline-block px-6 py-1.5 rounded-full border-2 border-sky-300/70 shadow-md mb-4">
            Every Word Makes You Grow!
          </p>

          <p class="text-sky-100 text-base sm:text-xl font-bold mb-7 leading-relaxed">
            أهلاً بك يا بطل مع صديقك <span class="text-emerald-300 font-black">GROW 🤖</span>! هيا نتعلم الحروف، نكوّن الكلمات، ونستمتع بأجمل القصص والألعاب.
          </p>

          <!-- 3 Large Primary Action Buttons as requested -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <button onclick="startReadingAction()" class="btn-bubble bg-gradient-to-b from-sky-300 to-sky-500 text-slate-950 font-black text-lg sm:text-xl py-4 px-5 rounded-3xl border-4 border-white flex flex-col items-center justify-center gap-1.5">
              <span class="text-3xl sm:text-4xl">📖</span>
              <span>ابدأ القراءة</span>
            </button>

            <button onclick="navigateTo('games')" class="btn-bubble bg-gradient-to-b from-emerald-300 to-emerald-500 text-slate-950 font-black text-lg sm:text-xl py-4 px-5 rounded-3xl border-4 border-white flex flex-col items-center justify-center gap-1.5">
              <span class="text-3xl sm:text-4xl">🎮</span>
              <span>العب وتعلم</span>
            </button>

            <button onclick="navigateTo('progress')" class="btn-bubble bg-gradient-to-b from-yellow-200 to-amber-400 text-slate-950 font-black text-lg sm:text-xl py-4 px-5 rounded-3xl border-4 border-white flex flex-col items-center justify-center gap-1.5">
              <span class="text-3xl sm:text-4xl">🏆</span>
              <span>رحلتي وإنجازاتي</span>
            </button>
          </div>

          <!-- Audio Welcome Prompt -->
          <div class="mt-6">
            <button onclick="growSpeak('أهلاً بك في اقرأ وانمو! أنا صديقك جرو. اضغط على ابدأ القراءة أو اختر أي عالم تحبه!')" class="inline-flex items-center gap-2 bg-white/95 hover:bg-yellow-200 text-slate-900 font-extrabold px-5 py-2.5 rounded-full text-sm sm:text-base shadow-md transition">
              <span class="text-xl">🔊</span>
              <span>اسمع ترحيب صديقك GROW</span>
            </button>
          </div>
        </div>
      </div>

      <!-- 6 CORE SECTIONS GRID (Matching the Display Board's 6 Colorful Cards!) -->
      <div class="cosmic-backdrop py-12 px-4 sm:px-6 border-t border-sky-400/20">
        <div class="max-w-7xl mx-auto">
          <div class="text-center mb-8">
            <span class="inline-block bg-yellow-300 text-slate-950 font-black px-4 py-1 rounded-full text-sm mb-2">🌟 عوالم التعلم الممتعة</span>
            <h2 class="text-2xl sm:text-4xl font-black text-white">اختر عالمك المفضل وابدأ المغامرة</h2>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- 1. عالم الحروف -->
            <button onclick="navigateTo('letters')" class="btn-bubble text-right bg-gradient-to-br from-sky-300 to-sky-500 p-6 rounded-[2rem] border-4 border-white flex items-center gap-5 group">
              <div class="w-20 h-20 rounded-3xl bg-white/95 flex items-center justify-center text-5xl shadow-inner shrink-0 group-hover:rotate-6 transition">
                🔤
              </div>
              <div>
                <h3 class="text-2xl font-black text-slate-950 mb-1">1. عالم الحروف</h3>
                <p class="text-slate-900 font-bold text-sm sm:text-base">تعرّف على الحروف، حركاتها (بَ بِ بُ)، وأصواتها بالصور.</p>
              </div>
            </button>

            <!-- 2. عالم تكوين الكلمات -->
            <button onclick="navigateTo('wordbuilder')" class="btn-bubble text-right bg-gradient-to-br from-emerald-300 to-emerald-500 p-6 rounded-[2rem] border-4 border-white flex items-center gap-5 group">
              <div class="w-20 h-20 rounded-3xl bg-white/95 flex items-center justify-center text-5xl shadow-inner shrink-0 group-hover:rotate-6 transition">
                🧩
              </div>
              <div>
                <h3 class="text-2xl font-black text-slate-950 mb-1">2. عالم تكوين الكلمات</h3>
                <p class="text-slate-900 font-bold text-sm sm:text-base">رتّب الحروف المتفرقة لتصنع كلمات جديدة وتسمع نطقها.</p>
              </div>
            </button>

            <!-- 3. عالم القصص -->
            <button onclick="navigateTo('stories')" class="btn-bubble text-right bg-gradient-to-br from-yellow-200 to-amber-400 p-6 rounded-[2rem] border-4 border-white flex items-center gap-5 group">
              <div class="w-20 h-20 rounded-3xl bg-white/95 flex items-center justify-center text-5xl shadow-inner shrink-0 group-hover:rotate-6 transition">
                📖
              </div>
              <div>
                <h3 class="text-2xl font-black text-slate-950 mb-1">3. عالم القصص</h3>
                <p class="text-slate-900 font-bold text-sm sm:text-base">قصص قصيرة مصورة مع تظليل الكلمات ووضع التركيز.</p>
              </div>
            </button>

            <!-- 4. ألعاب القراءة -->
            <button onclick="navigateTo('games')" class="btn-bubble text-right bg-gradient-to-br from-purple-300 to-indigo-400 p-6 rounded-[2rem] border-4 border-white flex items-center gap-5 group">
              <div class="w-20 h-20 rounded-3xl bg-white/95 flex items-center justify-center text-5xl shadow-inner shrink-0 group-hover:rotate-6 transition">
                🎮
              </div>
              <div>
                <h3 class="text-2xl font-black text-slate-950 mb-1">4. ألعاب القراءة</h3>
                <p class="text-slate-900 font-bold text-sm sm:text-base">6 ألعاب تفاعلية: صائد الحروف، اسمع واختار، واكتشف الفرق!</p>
              </div>
            </button>

            <!-- 5. تحديات القراءة -->
            <button onclick="navigateTo('challenges')" class="btn-bubble text-right bg-gradient-to-br from-orange-300 to-orange-500 p-6 rounded-[2rem] border-4 border-white flex items-center gap-5 group">
              <div class="w-20 h-20 rounded-3xl bg-white/95 flex items-center justify-center text-5xl shadow-inner shrink-0 group-hover:rotate-6 transition">
                🦸
              </div>
              <div>
                <h3 class="text-2xl font-black text-slate-950 mb-1">5. تحديات القراءة</h3>
                <p class="text-slate-900 font-bold text-sm sm:text-base">مهام يومية ممتعة تمنحك النجوم والأوسمة الذهبية.</p>
              </div>
            </button>

            <!-- 6. متابعة التقدم & Smart Learning -->
            <button onclick="navigateTo('progress')" class="btn-bubble text-right bg-gradient-to-br from-teal-200 to-cyan-400 p-6 rounded-[2rem] border-4 border-white flex items-center gap-5 group">
              <div class="w-20 h-20 rounded-3xl bg-white/95 flex items-center justify-center text-5xl shadow-inner shrink-0 group-hover:rotate-6 transition">
                📊
              </div>
              <div>
                <h3 class="text-2xl font-black text-slate-950 mb-1">6. متابعة التقدم</h3>
                <p class="text-slate-900 font-bold text-sm sm:text-base">خريطة رحلة الطفل + لوحة ولي الأمر ونظام Smart Learning.</p>
              </div>
            </button>
          </div>

          <!-- Smart Learning Banner -->
          <div class="mt-10 bg-white/95 rounded-[2rem] p-6 sm:p-8 border-4 border-sky-400 shadow-2xl flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="flex items-center gap-4">
              <div class="w-16 h-16 sm:w-20 sm:h-20 rounded-3xl bg-sky-100 flex items-center justify-center text-4xl sm:text-5xl shrink-0">
                🧠
              </div>
              <div>
                <span class="bg-emerald-100 text-emerald-800 font-black px-3 py-1 rounded-full text-xs sm:text-sm">READ & GROW – SMART LEARNING</span>
                <h3 class="text-xl sm:text-2xl font-black text-slate-900 mt-1">تعلّم ذكي يناسب كل طفل بدون إحباط!</h3>
                <p class="text-slate-700 font-bold text-sm sm:text-base mt-1">
                  نساعد الأطفال على التمييز بين الحروف المتشابهة، دمج المقاطع، والفهم القرائي خطوة بخطوة مع تشجيع مستمر.
                </p>
              </div>
            </div>
            <button onclick="openPlacementModal()" class="btn-bubble bg-orange-400 hover:bg-orange-300 text-slate-950 font-black px-6 py-4 rounded-2xl text-base sm:text-lg shrink-0 border-2 border-slate-900/10">
              🚀 اكتشف مستواك الآن
            </button>
          </div>

          <!-- Dedicated GROW Companion Section (moved from floating widget) -->
          <div id="growCompanionSection" class="mt-8 bg-gradient-to-l from-indigo-950/90 via-slate-900/90 to-sky-950/90 rounded-[2rem] p-6 sm:p-8 border-4 border-emerald-400/70 shadow-2xl flex flex-col md:flex-row items-center justify-between gap-6 neon-space-border">
            <div class="flex flex-col sm:flex-row items-center gap-5 text-center sm:text-right">
              <!-- Animated Robot GROW Avatar -->
              <div class="w-24 h-24 sm:w-28 sm:h-28 rounded-full bg-gradient-to-b from-sky-100 to-white border-4 border-emerald-400 shadow-xl flex items-center justify-center shrink-0 animate-float">
                <svg viewBox="0 0 100 100" class="w-20 h-20 sm:w-24 sm:h-24">
                  <!-- Green Sprout on Head -->
                  <path d="M50 26 L50 14" stroke="#16A34A" stroke-width="4" stroke-linecap="round"/>
                  <path d="M50 16 C40 6, 30 12, 36 20 C42 24, 48 20, 50 16 Z" fill="#4ADE80" stroke="#15803D" stroke-width="2"/>
                  <path d="M50 14 C60 4, 70 10, 64 18 C58 22, 52 18, 50 14 Z" fill="#22C55E" stroke="#15803D" stroke-width="2"/>
                  <!-- Robot Ear Pods -->
                  <rect x="14" y="42" width="10" height="20" rx="5" fill="#38BDF8" stroke="#1E293B" stroke-width="2.5"/>
                  <rect x="76" y="42" width="10" height="20" rx="5" fill="#38BDF8" stroke="#1E293B" stroke-width="2.5"/>
                  <!-- Robot Head -->
                  <rect x="22" y="26" width="56" height="48" rx="22" fill="#FFFFFF" stroke="#1E293B" stroke-width="3"/>
                  <!-- Visor Screen -->
                  <rect x="29" y="34" width="42" height="30" rx="14" fill="#0F172A"/>
                  <!-- Happy Glowing Eyes -->
                  <path d="M36 48 Q41 41 46 48" stroke="#38BDF8" stroke-width="3.5" fill="none" stroke-linecap="round"/>
                  <path d="M54 48 Q59 41 64 48" stroke="#38BDF8" stroke-width="3.5" fill="none" stroke-linecap="round"/>
                  <!-- Cute Smile -->
                  <path d="M46 55 Q50 59 54 55" stroke="#34D399" stroke-width="2.5" fill="none" stroke-linecap="round"/>
                  <!-- Body -->
                  <rect x="32" y="76" width="36" height="18" rx="9" fill="#FFFFFF" stroke="#1E293B" stroke-width="3"/>
                  <path d="M44 82 L50 85 L56 82 L56 90 L50 92 L44 90 Z" fill="#3B82F6"/>
                </svg>
              </div>

              <div>
                <span class="inline-block bg-emerald-400 text-slate-950 font-black px-3.5 py-1 rounded-full text-xs sm:text-sm mb-2">
                  🤖 صديقك الذكي في رحلة الفضاء
                </span>
                <h3 class="text-2xl sm:text-3xl font-black text-white mb-2">تعرّف على صديقك <span class="text-emerald-300 font-english">GROW</span> 🌱</h3>
                <p id="growMessageText" class="bg-white/95 text-slate-900 px-4 py-2.5 rounded-2xl border-2 border-emerald-400 shadow font-extrabold text-sm sm:text-base max-w-xl">
                  أهلاً يا بطل! أنا <span class="text-emerald-600">GROW 🌱</span>، اضغط على الزر لأسمّعك نصيحة جديدة وممتعة!
                </p>
              </div>
            </div>

            <button onclick="triggerGrowHelp()" class="btn-bubble bg-gradient-to-b from-emerald-300 to-emerald-500 hover:from-emerald-200 hover:to-emerald-400 text-slate-950 font-black px-6 py-4 rounded-2xl text-base sm:text-lg shrink-0 border-2 border-white flex items-center gap-2">
              <span class="text-2xl">💬</span>
              <span>تحدث مع GROW</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 2: عالم الحروف (LETTERS WORLD)                       -->
    <!-- ========================================================= -->
    <section id="view-letters" class="hidden cosmic-backdrop py-10 px-4 sm:px-6 min-h-[82vh]">
      <div class="max-w-6xl mx-auto">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <div>
            <span class="inline-block bg-sky-300 text-slate-950 font-black px-3 py-1 rounded-full text-xs mb-1">القسم 1 من 6</span>
            <h2 class="text-3xl sm:text-4xl font-black text-white">🔤 عالم الحروف التفاعلي</h2>
          </div>
          <button onclick="navigateTo('home')" class="btn-bubble bg-white text-slate-900 font-black px-5 py-2.5 rounded-2xl">⬅️ العودة للرئيسية</button>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div class="lg:col-span-5 bg-white/95 rounded-[2rem] p-5 border-4 border-sky-400 shadow-2xl">
            <h3 class="text-lg font-black text-slate-800 mb-4 text-center">اختر حرفاً لتتعلمه وتسمع صوته:</h3>
            <div id="lettersGrid" class="grid grid-cols-4 gap-3"></div>
          </div>
          <div class="lg:col-span-7 bg-white/95 rounded-[2rem] p-6 sm:p-8 border-4 border-yellow-300 shadow-2xl">
            <div id="letterDetailCard"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 3: عالم تكوين الكلمات (WORD BUILDER)                 -->
    <!-- ========================================================= -->
    <section id="view-wordbuilder" class="hidden cosmic-backdrop py-10 px-4 sm:px-6 min-h-[82vh]">
      <div class="max-w-4xl mx-auto">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <div>
            <span class="inline-block bg-emerald-300 text-slate-950 font-black px-3 py-1 rounded-full text-xs mb-1">القسم 2 من 6</span>
            <h2 class="text-3xl sm:text-4xl font-black text-white">🧩 عالم تكوين الكلمات</h2>
          </div>
          <button onclick="navigateTo('home')" class="btn-bubble bg-white text-slate-900 font-black px-5 py-2.5 rounded-2xl">⬅️ العودة للرئيسية</button>
        </div>

        <div class="bg-white/95 rounded-[2.5rem] p-6 sm:p-10 border-4 border-emerald-400 shadow-2xl text-center">
          <div class="flex items-center justify-between mb-4">
            <span id="wbProgressText" class="bg-emerald-100 text-emerald-800 font-black px-4 py-1.5 rounded-full text-sm">1 / 6</span>
            <button onclick="speakCurrentBuilderWord()" class="btn-bubble bg-yellow-300 text-slate-950 font-black px-4 py-2 rounded-2xl text-sm flex items-center gap-1.5">
              <span>🔊</span><span>اسمع الكلمة</span>
            </button>
          </div>

          <div id="wbEmoji" class="text-8xl my-4 animate-float">🚪</div>
          <p class="text-slate-700 font-extrabold text-lg mb-4">اضغط على الحروف بالترتيب الصحيح لتكوّن الكلمة:</p>

          <div id="wbSyllableBox" class="hidden inline-block bg-sky-100 border-2 border-sky-400 text-sky-900 font-black text-2xl px-6 py-2 rounded-2xl mb-5"></div>

          <div id="wbSlots" class="flex flex-wrap items-center justify-center gap-3 mb-8"></div>
          <div id="wbTiles" class="flex flex-wrap items-center justify-center gap-3 mb-8"></div>

          <div class="flex flex-wrap items-center justify-center gap-3">
            <button onclick="toggleSyllableHint()" class="btn-bubble bg-sky-300 text-slate-950 font-black px-5 py-3 rounded-2xl">💡 تقسيم لمقاطع</button>
            <button onclick="resetCurrentWordBuilder()" class="btn-bubble bg-slate-200 text-slate-900 font-black px-5 py-3 rounded-2xl">🔄 إعادة المحاولة</button>
            <button onclick="nextWordBuilder()" class="btn-bubble bg-emerald-400 text-slate-950 font-black px-6 py-3 rounded-2xl">الكلمة التالية ➡️</button>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 4: عالم القصص (STORIES WORLD + FOCUS MODE)           -->
    <!-- ========================================================= -->
    <section id="view-stories" class="hidden cosmic-backdrop py-10 px-4 sm:px-6 min-h-[82vh]">
      <div class="max-w-5xl mx-auto focus-container rounded-[2.5rem]">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6 distraction-element">
          <div>
            <span class="inline-block bg-yellow-300 text-slate-950 font-black px-3 py-1 rounded-full text-xs mb-1">القسم 3 من 6</span>
            <h2 class="text-3xl sm:text-4xl font-black text-white">📖 عالم القصص المصورة</h2>
          </div>
          <button onclick="navigateTo('home')" class="btn-bubble bg-white text-slate-900 font-black px-5 py-2.5 rounded-2xl">⬅️ العودة للرئيسية</button>
        </div>

        <div class="bg-white/95 rounded-[2.5rem] p-6 sm:p-8 border-4 border-amber-400 shadow-2xl">
          <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
            <div id="storySelectorBtns" class="flex flex-wrap gap-2 distraction-element"></div>
            <button id="focusModeBtn" onclick="toggleFocusMode()" class="btn-bubble bg-yellow-300 text-slate-950 font-black px-4 py-2 rounded-2xl text-sm">
              تفعيل وضع التركيز
            </button>
          </div>

          <div class="text-center mb-5">
            <div id="storyIllustration" class="text-6xl sm:text-7xl mb-2">🐢🐇</div>
            <h3 id="storyTitle" class="text-2xl sm:text-3xl font-black text-slate-900"></h3>
            <span id="sentenceCounter" class="inline-block mt-2 bg-sky-100 text-sky-800 font-bold text-xs px-3 py-1 rounded-full"></span>
          </div>

          <div id="storyTextContainer" class="bg-slate-50 border-2 border-slate-200 rounded-3xl p-5 sm:p-7 text-center text-2xl sm:text-3xl font-bold text-slate-900 leading-loose mb-6"></div>

          <div class="flex flex-wrap items-center justify-center gap-3 mb-6">
            <button onclick="prevStorySentence()" class="btn-bubble bg-slate-200 text-slate-900 font-black px-4 py-2.5 rounded-2xl">⏮️ السابقة</button>
            <button onclick="replayCurrentSentence()" class="btn-bubble bg-sky-400 text-slate-950 font-black px-5 py-2.5 rounded-2xl">🔊 اسمع الجملة</button>
            <button onclick="readStoryAloud()" class="btn-bubble bg-emerald-400 text-slate-950 font-black px-5 py-2.5 rounded-2xl">▶️ اقرأ القصة كاملة</button>
            <button onclick="startVoiceReadingPractice()" class="btn-bubble bg-purple-300 text-slate-950 font-black px-5 py-2.5 rounded-2xl">🎤 اقرأ بصوتك</button>
            <button onclick="nextStorySentence()" class="btn-bubble bg-slate-200 text-slate-900 font-black px-4 py-2.5 rounded-2xl">التالية ⏭️</button>
          </div>

          <div id="voiceFeedbackBox" class="hidden bg-purple-50 border-2 border-purple-300 rounded-2xl p-4 text-center font-black text-purple-900 mb-6"></div>

          <div class="bg-amber-50 border-2 border-amber-300 rounded-3xl p-5 text-center distraction-element">
            <h4 class="text-lg font-black text-amber-900 mb-2">❓ سؤال الفهم بعد القصة:</h4>
            <p id="storyQuestionText" class="text-xl font-black text-slate-900 mb-4"></p>
            <div id="storyQuestionOptions" class="grid grid-cols-1 sm:grid-cols-3 gap-3"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 5: ألعاب القراءة (6 INTERACTIVE GAMES)               -->
    <!-- ========================================================= -->
    <section id="view-games" class="hidden cosmic-backdrop py-10 px-4 sm:px-6 min-h-[82vh]">
      <div class="max-w-5xl mx-auto">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <div>
            <span class="inline-block bg-purple-300 text-slate-950 font-black px-3 py-1 rounded-full text-xs mb-1">القسم 4 من 6</span>
            <h2 class="text-3xl sm:text-4xl font-black text-white">🎮 ألعاب القراءة الممتعة</h2>
          </div>
          <button onclick="navigateTo('home')" class="btn-bubble bg-white text-slate-900 font-black px-5 py-2.5 rounded-2xl">⬅️ العودة للرئيسية</button>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5 mb-6">
          <button id="gameTab-catcher" onclick="selectGame('catcher')" class="btn-bubble bg-sky-400 text-slate-950 font-black py-3 px-2 rounded-2xl text-xs sm:text-sm">🎯 صائد الحروف</button>
          <button id="gameTab-listen" onclick="selectGame('listen')" class="btn-bubble bg-white text-slate-900 font-black py-3 px-2 rounded-2xl text-xs sm:text-sm">🎧 اسمع واختار</button>
          <button id="gameTab-order" onclick="selectGame('order')" class="btn-bubble bg-white text-slate-900 font-black py-3 px-2 rounded-2xl text-xs sm:text-sm">🔤 رتب الكلمة</button>
          <button id="gameTab-missing" onclick="selectGame('missing')" class="btn-bubble bg-white text-slate-900 font-black py-3 px-2 rounded-2xl text-xs sm:text-sm">🧩 الكلمة المفقودة</button>
          <button id="gameTab-readwin" onclick="selectGame('readwin')" class="btn-bubble bg-white text-slate-900 font-black py-3 px-2 rounded-2xl text-xs sm:text-sm">🌱 اقرأ واربح</button>
          <button id="gameTab-spotdiff" onclick="selectGame('spotdiff')" class="btn-bubble bg-white text-slate-900 font-black py-3 px-2 rounded-2xl text-xs sm:text-sm">🔍 اكتشف الفرق</button>
        </div>

        <div id="gameStageContainer" class="bg-white/95 rounded-[2.5rem] p-6 sm:p-10 border-4 border-purple-400 shadow-2xl flex flex-col items-center justify-center text-center min-h-[380px]"></div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 6: تحديات القراءة (DAILY CHALLENGES)                 -->
    <!-- ========================================================= -->
    <section id="view-challenges" class="hidden cosmic-backdrop py-10 px-4 sm:px-6 min-h-[82vh]">
      <div class="max-w-4xl mx-auto">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <div>
            <span class="inline-block bg-orange-300 text-slate-950 font-black px-3 py-1 rounded-full text-xs mb-1">القسم 5 من 6</span>
            <h2 class="text-3xl sm:text-4xl font-black text-white">🦸 تحديات القراءة اليومية</h2>
          </div>
          <button onclick="navigateTo('home')" class="btn-bubble bg-white text-slate-900 font-black px-5 py-2.5 rounded-2xl">⬅️ العودة للرئيسية</button>
        </div>
        <div id="challengesList" class="space-y-4"></div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 7: متابعة التقدم (CHILD MAP & PARENT DASHBOARD)      -->
    <!-- ========================================================= -->
    <section id="view-progress" class="hidden cosmic-backdrop py-10 px-4 sm:px-6 min-h-[82vh]">
      <div class="max-w-5xl mx-auto">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <div>
            <span class="inline-block bg-teal-300 text-slate-950 font-black px-3 py-1 rounded-full text-xs mb-1">القسم 6 من 6</span>
            <h2 class="text-3xl sm:text-4xl font-black text-white">📊 متابعة التقدم والإنجازات</h2>
          </div>
          <div class="flex items-center gap-2 bg-slate-900/70 p-1.5 rounded-2xl border border-sky-400/30">
            <button id="tabProgressChild" onclick="switchProgressTab('child')" class="px-4 py-2 rounded-xl font-black text-sm sm:text-base bg-yellow-300 text-slate-950 transition">🏆 رحلة الطفل</button>
            <button id="tabProgressParent" onclick="switchProgressTab('parent')" class="px-4 py-2 rounded-xl font-black text-sm sm:text-base text-white transition">👨‍👩‍👧 ولي الأمر</button>
          </div>
        </div>

        <!-- Child Journey View -->
        <div id="progressChildView" class="bg-white/95 rounded-[2.5rem] p-6 sm:p-8 border-4 border-yellow-300 shadow-2xl">
          <div class="flex flex-wrap items-center justify-between gap-4 mb-6 bg-amber-50 p-5 rounded-3xl border-2 border-amber-300">
            <div>
              <p class="text-sm font-bold text-slate-600">مستواك الحالي:</p>
              <h3 id="childLevelTitle" class="text-2xl sm:text-3xl font-black text-slate-900">المستكشف الصغير 🌱</h3>
            </div>
            <div class="bg-yellow-300 border-4 border-white px-6 py-3 rounded-3xl text-center shadow">
              <div class="text-xs font-black text-slate-800">مجموع النجوم</div>
              <div class="text-3xl font-black text-slate-950">⭐ <span id="mapTotalStars">0</span></div>
            </div>
          </div>

          <h4 class="font-black text-slate-800 text-lg mb-3">🗺️ خريطة رحلتك في READ & GROW</h4>
          <div id="journeyNodes" class="grid grid-cols-2 sm:grid-cols-4 gap-4 mb-6"></div>

          <h4 class="font-black text-slate-800 text-lg mb-3">🏅 أوسمتك وشاراتك</h4>
          <div id="badgesContainer" class="grid grid-cols-2 sm:grid-cols-4 gap-4"></div>
        </div>

        <!-- Parent / Teacher Dashboard View -->
        <div id="progressParentView" class="hidden bg-white/95 rounded-[2.5rem] p-6 sm:p-8 border-4 border-sky-400 shadow-2xl">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6">
            <div class="bg-sky-50 border-2 border-sky-200 p-4 rounded-3xl">
              <div class="text-sm font-bold text-sky-800">الحروف المتقنة</div>
              <div id="statMasteredLetters" class="text-3xl font-black text-slate-900 mt-1">0 / 16</div>
              <div id="statLettersList" class="text-xs font-bold text-slate-600 mt-1"></div>
            </div>
            <div class="bg-emerald-50 border-2 border-emerald-200 p-4 rounded-3xl">
              <div class="text-sm font-bold text-emerald-800">الكلمات المقروءة</div>
              <div id="statWordsRead" class="text-3xl font-black text-slate-900 mt-1">0 كلمات</div>
            </div>
            <div class="bg-amber-50 border-2 border-amber-200 p-4 rounded-3xl">
              <div class="text-sm font-bold text-amber-800">المهارة التي تحتاج تدريباً</div>
              <div id="statFocusSkill" class="text-lg font-black text-slate-900 mt-1"></div>
            </div>
          </div>

          <div class="space-y-4 mb-6">
            <div>
              <div class="flex justify-between font-black text-sm mb-1"><span>إتقان الحروف</span><span id="barLettersPct">0%</span></div>
              <div class="w-full bg-slate-200 rounded-full h-4 overflow-hidden"><div id="barLettersFill" class="bg-sky-400 h-full rounded-full transition-all" style="width:0%"></div></div>
            </div>
            <div>
              <div class="flex justify-between font-black text-sm mb-1"><span>تكوين الكلمات</span><span id="barWordsPct">0%</span></div>
              <div class="w-full bg-slate-200 rounded-full h-4 overflow-hidden"><div id="barWordsFill" class="bg-emerald-400 h-full rounded-full transition-all" style="width:0%"></div></div>
            </div>
            <div>
              <div class="flex justify-between font-black text-sm mb-1"><span>فهم القصص والمقروء</span><span id="barStoriesPct">0%</span></div>
              <div class="w-full bg-slate-200 rounded-full h-4 overflow-hidden"><div id="barStoriesFill" class="bg-amber-400 h-full rounded-full transition-all" style="width:0%"></div></div>
            </div>
          </div>

          <h4 class="font-black text-slate-900 text-lg mb-3">🧠 توصيات نظام SMART LEARNING</h4>
          <div id="smartLearningRecommendations" class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4"></div>
          <p class="text-xs font-bold text-slate-500 bg-slate-100 p-3 rounded-2xl">
            ملاحظة مهمة: الموقع يساعد على التدريب واكتشاف الصعوبات، لكنه لا يشخّص عسر القراءة أو أي اضطراب تعلّم. عند استمرار الصعوبة، يُفضّل تقييم الطفل بواسطة مختص.
          </p>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================= -->
  <!-- MODAL 1: SMART LEARNING PLACEMENT QUIZ (ابدأ رحلتي)       -->
  <!-- ========================================================= -->
  <div id="placementModal" class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-[2.5rem] max-w-2xl w-full p-6 sm:p-8 border-4 border-emerald-400 shadow-2xl relative animate-pop text-center">
      <button onclick="closePlacementModal()" class="absolute top-4 left-4 w-10 h-10 rounded-full bg-slate-100 hover:bg-rose-100 text-slate-800 font-black text-xl">✕</button>
      <div class="inline-block bg-emerald-100 text-emerald-800 font-black px-4 py-1 rounded-full text-xs mb-3">🧭 اختبار تحديد المستوى البسيط</div>
      <div id="placementStepContent"></div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODAL 2: GROW SMART TRANSLATOR BOT (مترجم GROW الذكي)     -->
  <!-- ========================================================= -->
  <div id="translatorModal" class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-[2.5rem] max-w-xl w-full p-6 sm:p-8 border-4 border-purple-400 shadow-2xl relative animate-pop">
      <button onclick="closeTranslatorModal()" class="absolute top-4 left-4 w-10 h-10 rounded-full bg-slate-100 hover:bg-rose-100 text-slate-800 font-black text-xl">✕</button>
      <div class="text-center mb-5">
        <div class="text-5xl mb-2">🤖🌍</div>
        <h3 class="text-2xl font-black text-slate-900">مترجم GROW الذكي</h3>
        <p class="text-sm font-bold text-slate-600">تكلّم أو اكتب أي شيء وسأترجمه وأنطقه لك فوراً!</p>
      </div>

      <div class="grid grid-cols-2 gap-2.5 mb-5">
        <button id="transDir-ar-en" onclick="setTranslatorDirection('ar-en')" class="btn-bubble bg-purple-400 text-slate-950 font-black py-2.5 px-3 rounded-2xl text-xs sm:text-sm border-2 border-purple-600">🇪🇬 عربي ⬅️ 🇬🇧 إنجليزي</button>
        <button id="transDir-en-ar" onclick="setTranslatorDirection('en-ar')" class="btn-bubble bg-slate-100 text-slate-800 font-black py-2.5 px-3 rounded-2xl text-xs sm:text-sm border-2 border-slate-200">🇬🇧 إنجليزي ⬅️ 🇪🇬 عربي</button>
      </div>

      <div class="text-center mb-5">
        <button id="translatorMicBtn" onclick="startTranslatorVoice()" class="btn-bubble w-20 h-20 rounded-full bg-gradient-to-b from-emerald-300 to-emerald-500 border-4 border-white text-4xl mx-auto flex items-center justify-center">🎙️</button>
        <p id="translatorStatus" class="text-xs sm:text-sm font-bold text-slate-600 mt-2">اضغط على المايك وتكلّم يا بطل!</p>
      </div>

      <div class="flex gap-2 mb-4">
        <input id="translatorInput" type="text" placeholder="أو اكتب الكلمة أو الجملة هنا..." class="flex-1 bg-sky-50 border-2 border-sky-300 rounded-2xl px-4 py-3 font-bold text-slate-900 focus:outline-none focus:border-purple-500" onkeydown="if(event.key==='Enter') translateUserText()" />
        <button onclick="translateUserText()" class="btn-bubble bg-yellow-300 text-slate-950 font-black px-5 py-3 rounded-2xl">ترجم ✨</button>
      </div>

      <div id="translatorResultBox" class="hidden bg-emerald-50 border-2 border-emerald-400 rounded-3xl p-4 text-center">
        <p id="translatorOriginalText" class="text-sm font-bold text-slate-600 mb-1"></p>
        <p id="translatorOutputText" class="text-2xl sm:text-3xl font-black text-slate-950 font-english mb-3"></p>
        <button onclick="speakTranslatorOutput()" class="btn-bubble bg-sky-400 text-slate-950 font-black px-4 py-2 rounded-2xl text-sm">🔊 اسمع النطق</button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- FOOTER WITH EXACT REQUESTED COPYRIGHT                     -->
  <!-- ========================================================= -->
  <footer class="bg-[#05081B] border-t border-sky-400/25 text-center py-6 px-4 text-white distraction-element">
    <div class="max-w-5xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
      <div class="flex items-center gap-2">
        <span class="text-xl">🌱</span>
        <span class="font-english font-bold text-sky-300">READ & GROW</span>
        <span class="text-slate-400 text-sm">— Every Word Makes You Grow!</span>
      </div>

      <!-- Exact Requested Rights Text -->
      <div class="space-slogan-pill border border-sky-400/50 px-5 py-2 rounded-full font-english font-bold tracking-wider text-yellow-300 text-sm sm:text-base shadow">
        © TEAM TECHNICIALS GENERATION
      </div>
    </div>
  </footer>

  <!-- ========================================================= -->
  <!-- JAVASCRIPT LOGIC: AUDIO, TTS, GAMES, PROGRESS, SMART PATH -->
  <!-- ========================================================= -->
  <script>
    // ==========================================
    // 1. STATE & LOCALSTORAGE PERSISTENCE
    // ==========================================
    const defaultState = {
      stars: 10,
      muted: false,
      masteredLetters: ['ب', 'أ', 'ت', 'ج', 'ر', 'م'],
      wordsBuiltCount: 2,
      storiesReadCount: 1,
      comprehensionCorrect: 1,
      gamesWonCount: 1,
      focusSkill: 'التمييز بين الحروف المتشابهة',
      recommendedSection: 'games',
      challengesDone: {
        read5Words: false,
        listenStory: false,
        build3Words: false,
        answerQuestion: false
      }
    };

    let appState = JSON.parse(localStorage.getItem('readAndGrowState')) || defaultState;

    function saveState() {
      localStorage.setItem('readAndGrowState', JSON.stringify(appState));
      updateGlobalUI();
    }

    // ==========================================
    // 2. SOUND EFFECTS (WEB AUDIO) & ARABIC TTS
    // ==========================================
    let audioCtx = null;

    function playTone(freq = 520, type = 'sine', duration = 0.15) {
      if (appState.muted) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.12, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (e) {}
    }

    function playSuccessChime() {
      playTone(523.25, 'triangle', 0.14);
      setTimeout(() => playTone(659.25, 'triangle', 0.14), 110);
      setTimeout(() => playTone(783.99, 'triangle', 0.25), 220);
    }

    function playGentleEncourageSound() {
      playTone(392.0, 'sine', 0.18);
      setTimeout(() => playTone(440.0, 'sine', 0.22), 150);
    }

    function speakArabic(text, onEndCallback = null) {
      if (appState.muted) {
        if (onEndCallback) onEndCallback();
        return;
      }
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = 'ar-SA';
        utterance.rate = 0.88; // Slightly slower for clear child comprehension
        utterance.pitch = 1.1;
        if (onEndCallback) {
          utterance.onend = onEndCallback;
          utterance.onerror = onEndCallback;
        }
        window.speechSynthesis.speak(utterance);
      } else if (onEndCallback) {
        setTimeout(onEndCallback, 900);
      }
    }

    function growSpeak(message, alsoTTS = true) {
      const msgEl = document.getElementById('growMessageText');
      if (msgEl) {
        msgEl.innerHTML = message;
      }
      if (alsoTTS) {
        // Strip HTML tags for speech
        const cleanText = message.replace(/<[^>]*>?/gm, '');
        speakArabic(cleanText);
      }
    }

    function toggleSoundMute() {
      appState.muted = !appState.muted;
      if (appState.muted && 'speechSynthesis' in window) {
        window.speechSynthesis.cancel();
      }
      saveState();
      document.getElementById('muteBtn').textContent = appState.muted ? '🔇' : '🔊';
    }

    function addStars(amount, reasonText) {
      appState.stars += amount;
      playSuccessChime();
      saveState();
      if (reasonText) {
        growSpeak(`رائع يا بطل! حصلت على ${amount} نجوم ⭐ ${reasonText}`);
      }
    }

    // ==========================================
    // 3. NAVIGATION & VIEW MANAGEMENT
    // ==========================================
    const views = ['home', 'letters', 'wordbuilder', 'stories', 'games', 'challenges', 'progress'];

    function navigateTo(viewName) {
      playTone(480, 'sine', 0.08);
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();

      // Exit focus mode if leaving stories
      if (viewName !== 'stories' && document.body.classList.contains('focus-mode-active')) {
        toggleFocusMode();
      }

      views.forEach(v => {
        const el = document.getElementById(`view-${v}`);
        if (el) {
          el.classList.toggle('hidden', v !== viewName);
          el.classList.toggle('block', v === viewName);
        }
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });

      if (viewName === 'letters') renderLettersSection();
      if (viewName === 'wordbuilder') renderWordBuilder();
      if (viewName === 'stories') renderStoriesSection();
      if (viewName === 'games') selectGame('catcher');
      if (viewName === 'challenges') renderChallengesSection();
      if (viewName === 'progress') renderProgressSection();
    }

    function startReadingAction() {
      playSuccessChime();
      growSpeak('هيا نبدأ رحلة القراءة! اختر عالماً من العوالم الستة أو جرّب تحديد مستواك!');
      const gridSection = document.querySelector('#view-home .cosmic-backdrop');
      if (gridSection) {
        gridSection.scrollIntoView({ behavior: 'smooth' });
      }
    }

    function triggerGrowHelp() {
      const tips = [
        'أنا هنا معك دائماً! كل كلمة تقرأها تجعلك تكبر وتصبح أذكى 🌱',
        'هل جربت وضع التركيز في عالم القصص؟ يساعدك على قراءة جملة واحدة بوضوح!',
        'لا تقلق إذا أخطأت، المحاولة هي سر النجاح! هيا نلعب معاً 🎮',
        'اضغط على زر ابدأ رحلتي لنكتشف أفضل الأنشطة المناسبة لك 🧭'
      ];
      const randomTip = tips[Math.floor(Math.random() * tips.length)];
      playTone(600, 'triangle', 0.12);
      growSpeak(randomTip);
    }

    // ==========================================
    // 4. SECTION 1: عالم الحروف (LETTERS WORLD)
    // ==========================================
    const arabicLettersData = [
      {
        letter: 'ب',
        name: 'حرف الباء',
        sound: 'بَ',
        harakat: [
          { mark: 'بَ', word: 'بَطة', emoji: '🦆' },
          { mark: 'بِ', word: 'بِنت', emoji: '👧' },
          { mark: 'بُ', word: 'بُرتقال', emoji: '🍊' }
        ],
        quizOptions: ['ب', 'ت', 'ث'],
        similarNote: 'نقطة واحدة تحت الطبق!'
      },
      {
        letter: 'أ',
        name: 'حرف الألف',
        sound: 'أَ',
        harakat: [
          { mark: 'أَ', word: 'أَسد', emoji: '🦁' },
          { mark: 'إِ', word: 'إِبرة', emoji: '🪡' },
          { mark: 'أُ', word: 'أُذن', emoji: '👂' }
        ],
        quizOptions: ['أ', 'ل', 'ك'],
        similarNote: 'عصا مستقيمة وفوقها همزة!'
      },
      {
        letter: 'ت',
        name: 'حرف التاء',
        sound: 'تَ',
        harakat: [
          { mark: 'تَ', word: 'تَمر', emoji: '🌴' },
          { mark: 'تِ', word: 'تِمساح', emoji: '🐊' },
          { mark: 'تُ', word: 'تُفاح', emoji: '🍎' }
        ],
        quizOptions: ['ب', 'ت', 'ن'],
        similarNote: 'نقطتان جميلتان داخل الطبق!'
      },
      {
        letter: 'ث',
        name: 'حرف الثاء',
        sound: 'ثَ',
        harakat: [
          { mark: 'ثَ', word: 'ثَعلب', emoji: '🦊' },
          { mark: 'ثِ', word: 'ثِمار', emoji: '🍇' },
          { mark: 'ثُ', word: 'ثُعبان', emoji: '🐍' }
        ],
        quizOptions: ['ت', 'ث', 'ش'],
        similarNote: 'ثلاث نقاط فوق الطبق!'
      },
      {
        letter: 'ج',
        name: 'حرف الجيم',
        sound: 'جَ',
        harakat: [
          { mark: 'جَ', word: 'جَمل', emoji: '🐪' },
          { mark: 'جِ', word: 'جِسر', emoji: '🌉' },
          { mark: 'جُ', word: 'جُبن', emoji: '🧀' }
        ],
        quizOptions: ['ج', 'ح', 'خ'],
        similarNote: 'نقطة واحدة في بطنه!'
      },
      {
        letter: 'ح',
        name: 'حرف الحاء',
        sound: 'حَ',
        harakat: [
          { mark: 'حَ', word: 'حَمامة', emoji: '🕊️' },
          { mark: 'حِ', word: 'حِصان', emoji: '🐴' },
          { mark: 'حُ', word: 'حُوت', emoji: '🐋' }
        ],
        quizOptions: ['ج', 'ح', 'خ'],
        similarNote: 'بدون أي نقاط!'
      },
      {
        letter: 'خ',
        name: 'حرف الخاء',
        sound: 'خَ',
        harakat: [
          { mark: 'خَ', word: 'خَروف', emoji: '🐑' },
          { mark: 'خِ', word: 'خِيار', emoji: '🥒' },
          { mark: 'خُ', word: 'خُبز', emoji: '🍞' }
        ],
        quizOptions: ['ح', 'خ', 'غ'],
        similarNote: 'نقطة واحدة فوق رأسه!'
      },
      {
        letter: 'د',
        name: 'حرف الدال',
        sound: 'دَ',
        harakat: [
          { mark: 'دَ', word: 'دَجاجة', emoji: '🐔' },
          { mark: 'دِ', word: 'دِيك', emoji: '🐓' },
          { mark: 'دُ', word: 'دُب', emoji: '🐻' }
        ],
        quizOptions: ['د', 'ذ', 'ر'],
        similarNote: 'يجلس على السطر بدون نقطة!'
      },
      {
        letter: 'ر',
        name: 'حرف الراء',
        sound: 'رَ',
        harakat: [
          { mark: 'رَ', word: 'رَجل', emoji: '👨' },
          { mark: 'رِ', word: 'رِيشة', emoji: '🪶' },
          { mark: 'رُ', word: 'رُمان', emoji: '🍎' }
        ],
        quizOptions: ['ر', 'ز', 'و'],
        similarNote: 'يتزحلق تحت السطر!'
      },
      {
        letter: 'س',
        name: 'حرف السين',
        sound: 'سَ',
        harakat: [
          { mark: 'سَ', word: 'سَمكة', emoji: '🐟' },
          { mark: 'سِ', word: 'سِنجاب', emoji: '🐿️' },
          { mark: 'سُ', word: 'سُلحفاة', emoji: '🐢' }
        ],
        quizOptions: ['س', 'ش', 'ص'],
        similarNote: 'ثلاث أسنان بدون نقاط!'
      },
      {
        letter: 'ش',
        name: 'حرف الشين',
        sound: 'شَ',
        harakat: [
          { mark: 'شَ', word: 'شَمس', emoji: '☀️' },
          { mark: 'شِ', word: 'شِراع', emoji: '⛵' },
          { mark: 'شُ', word: 'شُباك', emoji: '🪟' }
        ],
        quizOptions: ['س', 'ش', 'ث'],
        similarNote: 'ثلاث أسنان وفوقها ثلاث نقاط!'
      },
      {
        letter: 'ق',
        name: 'حرف القاف',
        sound: 'قَ',
        harakat: [
          { mark: 'قَ', word: 'قَمر', emoji: '🌙' },
          { mark: 'قِ', word: 'قِطة', emoji: '🐱' },
          { mark: 'قُ', word: 'قُبعة', emoji: '🎩' }
        ],
        quizOptions: ['ف', 'ق', 'ك'],
        similarNote: 'نقطتان فوق رأسه!'
      },
      {
        letter: 'ك',
        name: 'حرف الكاف',
        sound: 'كَ',
        harakat: [
          { mark: 'كَ', word: 'كَلب', emoji: '🐶' },
          { mark: 'كِ', word: 'كِتاب', emoji: '📖' },
          { mark: 'كُ', word: 'كُرة', emoji: '⚽' }
        ],
        quizOptions: ['ك', 'ل', 'أ'],
        similarNote: 'بداخله همزة صغيرة جميلة!'
      },
      {
        letter: 'ل',
        name: 'حرف اللام',
        sound: 'لَ',
        harakat: [
          { mark: 'لَ', word: 'لَيمون', emoji: '🍋' },
          { mark: 'لِ', word: 'لِسان', emoji: '👅' },
          { mark: 'لُ', word: 'لُعبة', emoji: '🧸' }
        ],
        quizOptions: ['أ', 'ل', 'ن'],
        similarNote: 'يشبه العصا المعقوفة!'
      },
      {
        letter: 'م',
        name: 'حرف الميم',
        sound: 'مَ',
        harakat: [
          { mark: 'مَ', word: 'مَوز', emoji: '🍌' },
          { mark: 'مِ', word: 'مِفتاح', emoji: '🔑' },
          { mark: 'مُ', word: 'مُعلمة', emoji: '👩‍🏫' }
        ],
        quizOptions: ['م', 'ن', 'هـ'],
        similarNote: 'دائرة صغيرة وينزل ذيلها!'
      },
      {
        letter: 'ن',
        name: 'حرف النون',
        sound: 'نَ',
        harakat: [
          { mark: 'نَ', word: 'نَحلة', emoji: '🐝' },
          { mark: 'نِ', word: 'نِمر', emoji: '🐯' },
          { mark: 'نُ', word: 'نُجوم', emoji: '⭐' }
        ],
        quizOptions: ['ب', 'ت', 'ن'],
        similarNote: 'طبق عميق وبداخله نقطة!'
      }
    ];

    let currentLetterIndex = 0;

    function renderLettersSection() {
      const grid = document.getElementById('lettersGrid');
      const current = arabicLettersData[currentLetterIndex];
      const detail = document.getElementById('letterDetailCard');
      if (!grid || !detail || !current) return;

      grid.innerHTML = arabicLettersData.map((item, idx) => {
        const isSelected = idx === currentLetterIndex;
        const isMastered = appState.masteredLetters.includes(item.letter);
        return `
          <button onclick="selectLetter(${idx})" class="btn-bubble relative py-3.5 rounded-2xl font-black text-2xl sm:text-3xl border-2 transition ${
            isSelected
              ? 'bg-yellow-300 border-amber-500 text-slate-950 scale-105'
              : 'bg-sky-50 hover:bg-sky-100 border-sky-200 text-slate-800'
          }">
            ${item.letter}
            ${isMastered ? '<span class="absolute top-1 right-1 text-xs">⭐</span>' : ''}
          </button>
        `;
      }).join('');

      detail.innerHTML = `
        <div>
          <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
            <div class="flex items-center gap-4">
              <div class="w-24 h-24 sm:w-28 sm:h-28 rounded-3xl bg-gradient-to-br from-sky-300 to-sky-500 border-4 border-sky-100 flex items-center justify-center text-6xl sm:text-7xl font-black text-slate-950 shadow-lg">
                ${current.letter}
              </div>
              <div>
                <h3 class="text-2xl sm:text-3xl font-black text-slate-900">${current.name}</h3>
                <p class="text-emerald-700 font-extrabold text-sm sm:text-base mt-1">💡 ${current.similarNote}</p>
                <button onclick="speakArabic('${current.name}.. ${current.sound}')" class="mt-2 btn-bubble bg-yellow-300 text-slate-950 font-black px-4 py-1.5 rounded-xl text-sm inline-flex items-center gap-1.5">
                  <span>🔊</span>
                  <span>اسمع صوت الحرف</span>
                </button>
              </div>
            </div>
          </div>

          <!-- Harakat Cards (بَ / بِ / بُ) -->
          <h4 class="font-black text-slate-700 mb-3">اضغط على كل بطاقة لتسمع الكلمة:</h4>
          <div class="grid grid-cols-3 gap-3 sm:gap-4 mb-6">
            ${current.harakat.map(h => `
              <button onclick="speakArabic('${h.mark}.. ${h.word}')" class="btn-bubble bg-gradient-to-b from-amber-50 to-yellow-100 hover:from-yellow-200 hover:to-yellow-300 border-2 border-amber-300 p-4 rounded-3xl text-center">
                <div class="text-4xl sm:text-5xl mb-2">${h.emoji}</div>
                <div class="text-2xl sm:text-3xl font-black text-indigo-900">${h.mark}</div>
                <div class="text-lg sm:text-xl font-extrabold text-slate-900 mt-1">${h.word}</div>
                <div class="text-xs text-sky-700 font-bold mt-1">🔊 اضغط</div>
              </button>
            `).join('')}
          </div>
        </div>

        <!-- Mini Recognition Game -->
        <div class="bg-emerald-50 border-2 border-emerald-300 rounded-3xl p-4 sm:p-5">
          <div class="font-black text-slate-900 text-base sm:text-lg mb-3 text-center">
            🎯 لعبة سريعة: أين هو <span class="text-emerald-700 underline">${current.name}</span>؟
          </div>
          <div class="flex items-center justify-center gap-4">
            ${current.quizOptions.map(opt => `
              <button onclick="checkLetterMiniQuiz('${opt}', '${current.letter}')" class="btn-bubble w-16 h-16 sm:w-20 sm:h-20 rounded-2xl bg-white border-2 border-emerald-400 text-3xl sm:text-4xl font-black text-slate-900 hover:bg-emerald-200">
                ${opt}
              </button>
            `).join('')}
          </div>
        </div>
      `;
    }

    function selectLetter(idx) {
      currentLetterIndex = idx;
      const item = arabicLettersData[idx];
      speakArabic(`${item.name}.. ${item.harakat[0].word}`);
      renderLettersSection();
    }

    function checkLetterMiniQuiz(picked, target) {
      if (picked === target) {
        if (!appState.masteredLetters.includes(target)) {
          appState.masteredLetters.push(target);
        }
        addStars(2, `أحسنت! تعرّفت على حرف ${target} بنجاح!`);
        renderLettersSection();
      } else {
        playGentleEncourageSound();
        growSpeak(`محاولة جميلة! هذا حرف (${picked})، تعالى نبحث معاً عن حرف (${target}) 🌱`);
      }
    }

    // ==========================================
    // 5. SECTION 2: عالم تكوين الكلمات (WORD BUILDER)
    // ==========================================
    const wordBuilderList = [
      { word: 'باب', letters: ['ب', 'ا', 'ب'], scrambled: ['ا', 'ب', 'ب'], syllables: 'بَا - ب', emoji: '🚪' },
      { word: 'بطة', letters: ['ب', 'ط', 'ة'], scrambled: ['ة', 'ب', 'ط'], syllables: 'بَطْ - طَة', emoji: '🦆' },
      { word: 'قمر', letters: ['ق', 'م', 'ر'], scrambled: ['ر', 'ق', 'م'], syllables: 'قَ - مَ - ر', emoji: '🌙' },
      { word: 'شمس', letters: ['ش', 'م', 'س'], scrambled: ['س', 'ش', 'م'], syllables: 'شَمْ - س', emoji: '☀️' },
      { word: 'أسد', letters: ['أ', 'س', 'د'], scrambled: ['د', 'أ', 'س'], syllables: 'أَ - سَ - د', emoji: '🦁' },
      { word: 'كتاب', letters: ['ك', 'ت', 'ا', 'ب'], scrambled: ['ب', 'ك', 'ا', 'ت'], syllables: 'كِ - تَا - ب', emoji: '📖' }
    ];

    let wbIndex = 0;
    let wbUserSlots = [];
    let wbUsedIndices = [];

    function renderWordBuilder() {
      const current = wordBuilderList[wbIndex];
      const progressEl = document.getElementById('wbProgressText');
      const emojiEl = document.getElementById('wbEmoji');
      const sylBox = document.getElementById('wbSyllableBox');
      const slotsContainer = document.getElementById('wbSlots');
      const tilesContainer = document.getElementById('wbTiles');
      if (!current || !progressEl || !emojiEl || !sylBox || !slotsContainer || !tilesContainer) return;

      progressEl.textContent = `${wbIndex + 1} / ${wordBuilderList.length}`;
      emojiEl.textContent = current.emoji;
      sylBox.textContent = current.syllables;
      sylBox.classList.add('hidden');

      // Render Slots
      slotsContainer.innerHTML = current.letters.map((_, i) => {
        const filledChar = wbUserSlots[i] || '';
        return `
          <div class="w-16 h-16 sm:w-20 sm:h-20 rounded-2xl border-4 ${
            filledChar ? 'bg-emerald-300 border-emerald-600 text-slate-950 animate-pop' : 'bg-slate-100 border-dashed border-sky-400 text-slate-400'
          } flex items-center justify-center text-3xl sm:text-4xl font-black shadow-inner">
            ${filledChar || '؟'}
          </div>
        `;
      }).join('');

      // Render Scrambled Tiles
      tilesContainer.innerHTML = current.scrambled.map((char, idx) => {
        const isUsed = wbUsedIndices.includes(idx);
        return `
          <button onclick="pickBuilderTile(${idx})" ${isUsed ? 'disabled' : ''} class="btn-bubble w-16 h-16 sm:w-20 sm:h-20 rounded-2xl font-black text-3xl sm:text-4xl border-4 ${
            isUsed
              ? 'bg-slate-200 border-slate-300 text-slate-400 opacity-40 cursor-not-allowed'
              : 'bg-yellow-300 hover:bg-yellow-200 border-amber-500 text-slate-950'
          }">
            ${char}
          </button>
        `;
      }).join('');
    }

    function pickBuilderTile(tileIdx) {
      const current = wordBuilderList[wbIndex];
      const chosenChar = current.scrambled[tileIdx];
      const expectedChar = current.letters[wbUserSlots.length];

      if (chosenChar === expectedChar) {
        playTone(580, 'triangle', 0.12);
        speakArabic(chosenChar);
        wbUserSlots.push(chosenChar);
        wbUsedIndices.push(tileIdx);
        renderWordBuilder();

        // Check completion
        if (wbUserSlots.length === current.letters.length) {
          appState.wordsBuiltCount += 1;
          if (appState.wordsBuiltCount >= 3) appState.challengesDone.build3Words = true;
          if (appState.wordsBuiltCount >= 5) appState.challengesDone.read5Words = true;
          setTimeout(() => {
            speakArabic(`ممتاز! كوّنت كلمة ${current.word}`);
            addStars(3, `كوّنت كلمة «${current.word}» بنجاح!`);
          }, 350);
        }
      } else {
        playGentleEncourageSound();
        growSpeak(`محاولة جميلة! جرّب حرفاً آخر يبدأ به صوت كلمة «${current.word}» 🌱`);
      }
    }

    function resetCurrentWordBuilder() {
      wbUserSlots = [];
      wbUsedIndices = [];
      renderWordBuilder();
    }

    function nextWordBuilder() {
      wbIndex = (wbIndex + 1) % wordBuilderList.length;
      resetCurrentWordBuilder();
      speakCurrentBuilderWord();
    }

    function speakCurrentBuilderWord() {
      const current = wordBuilderList[wbIndex];
      speakArabic(`كوّن كلمة.. ${current.word}`);
    }

    function toggleSyllableHint() {
      const box = document.getElementById('wbSyllableBox');
      box.classList.toggle('hidden');
      const current = wordBuilderList[wbIndex];
      speakArabic(current.syllables.replace(/-/g, ' '));
    }

    // ==========================================
    // 6. SECTION 3: عالم القصص (STORIES + FOCUS MODE)
    // ==========================================
    const storiesData = [
      {
        title: 'الأرنب السريع والسلحفاة الذكية',
        emoji: '🐢🐇',
        sentences: [
          'تَسَابَقَ الأَرْنَبُ السَّرِيعُ مَعَ السُّلَحْفَاةِ الصَّغِيرَةِ.',
          'نَامَ الأَرْنَبُ تَحْتَ الشَّجَرَةِ وَتَرَكَ السِّبَاقَ.',
          'مَشَتِ السُّلَحْفَاةُ بِهُدُوءٍ وَفَازَتْ بِالْكَأْسِ!'
        ],
        question: 'مَنْ فَازَ فِي السِّبَاقِ؟',
        options: ['السُّلَحْفَاةُ الصَّغِيرَةُ 🐢', 'الأَرْنَبُ السَّرِيعُ 🐇', 'العُصْفُورُ 🐦'],
        correctIndex: 0
      },
      {
        title: 'نَحْلَةٌ تَبْحَثُ عَنِ الزُّهُورِ',
        emoji: '🐝🌻',
        sentences: [
          'طَارَتِ النَّحْلَةُ النَّشِيطَةُ فِي الصَّبَاحِ الْجَمِيلِ.',
          'وَجَدَتْ زَهْرَةً صَفْرَاءَ مَلِيئَةً بِالرَّحِيقِ.',
          'صَنَعَتِ النَّحْلَةُ عَسَلاً لَذِيذًا وَمُفِيدًا!'
        ],
        question: 'مَاذَا صَنَعَتِ النَّحْلَةُ؟',
        options: ['عَسَلاً لَذِيذًا 🍯', 'خُبْزًا سَاخِنًا 🍞', 'عَصِيرًا 🧃'],
        correctIndex: 0
      },
      {
        title: 'سَامِي يَقْرَأُ كِتَابًا جَدِيدًا',
        emoji: '👦📖',
        sentences: [
          'فَتَحَ سَامِي كِتَابَهُ الْجَدِيدَ بِسَعَادَةٍ كَبِيرَةٍ.',
          'قَرَأَ كَلِمَاتٍ جَمِيلَةً عَنِ النُّجُومِ وَالْقَمَرِ.',
          'قَالَ سَامِي: القِرَاءَةُ تَجْعَلُ عَقْلِي يَكْبُرُ!'
        ],
        question: 'عَنْ مَاذَا قَرَأَ سَامِي فِي الكِتَابِ؟',
        options: ['النُّجُومِ وَالْقَمَرِ 🌙', 'السَّيَّارَاتِ 🚗', 'الأَسْمَاكِ 🐟'],
        correctIndex: 0
      }
    ];

    let currentStoryIdx = 0;
    let currentSentenceIdx = 0;
    let isFocusMode = false;
    let highlightTimer = null;

    function renderStoriesSection() {
      const selector = document.getElementById('storySelectorBtns');
      const illustrationEl = document.getElementById('storyIllustration');
      const titleEl = document.getElementById('storyTitle');
      const counterEl = document.getElementById('sentenceCounter');
      const container = document.getElementById('storyTextContainer');
      const questionEl = document.getElementById('storyQuestionText');
      const optBox = document.getElementById('storyQuestionOptions');
      const story = storiesData[currentStoryIdx];

      if (!selector || !illustrationEl || !titleEl || !counterEl || !container || !questionEl || !optBox || !story) {
        return;
      }

      selector.innerHTML = storiesData.map((s, idx) => `
        <button onclick="selectStory(${idx})" class="btn-bubble px-4 py-2 rounded-2xl font-black text-sm ${
          idx === currentStoryIdx ? 'bg-yellow-300 text-slate-950' : 'bg-white/90 text-slate-800'
        }">
          قصة ${idx + 1}
        </button>
      `).join('');

      illustrationEl.textContent = story.emoji;
      titleEl.textContent = story.title;
      counterEl.textContent = `جملة ${currentSentenceIdx + 1} من ${story.sentences.length}`;

      // Render Words with Spans for Synchronized Highlighting
      if (isFocusMode) {
        // Show only the current sentence very large
        const words = story.sentences[currentSentenceIdx].split(' ');
        container.innerHTML = `<div class="py-4 text-3xl sm:text-5xl leading-relaxed">${words
          .map((w, wIdx) => `<span id="sword-${currentSentenceIdx}-${wIdx}" onclick="speakArabic('${w}')" class="story-word">${w}</span>`)
          .join(' ')}</div>`;
      } else {
        // Show all sentences
        container.innerHTML = story.sentences
          .map((sent, sIdx) => {
            const words = sent.split(' ');
            const activeSentBg = sIdx === currentSentenceIdx ? 'bg-sky-50/90 rounded-2xl px-2' : '';
            return `<div class="mb-2 ${activeSentBg}">${words
              .map((w, wIdx) => `<span id="sword-${sIdx}-${wIdx}" onclick="speakArabic('${w}')" class="story-word">${w}</span>`)
              .join(' ')}</div>`;
          })
          .join('');
      }

      // Render Question
      questionEl.textContent = story.question;
      optBox.innerHTML = story.options
        .map(
          (opt, oIdx) => `
        <button onclick="answerStoryQuestion(${oIdx})" class="btn-bubble bg-white hover:bg-emerald-100 border-2 border-amber-300 p-3.5 rounded-2xl font-black text-slate-900 text-base">
          ${opt}
        </button>
      `
        )
        .join('');
    }

    function selectStory(idx) {
      clearInterval(highlightTimer);
      currentStoryIdx = idx;
      currentSentenceIdx = 0;
      renderStoriesSection();
    }

    function prevStorySentence() {
      clearInterval(highlightTimer);
      const story = storiesData[currentStoryIdx];
      currentSentenceIdx = (currentSentenceIdx - 1 + story.sentences.length) % story.sentences.length;
      renderStoriesSection();
    }

    function nextStorySentence() {
      clearInterval(highlightTimer);
      const story = storiesData[currentStoryIdx];
      currentSentenceIdx = (currentSentenceIdx + 1) % story.sentences.length;
      renderStoriesSection();
    }

    function replayCurrentSentence() {
      clearInterval(highlightTimer);
      const story = storiesData[currentStoryIdx];
      const sentence = story.sentences[currentSentenceIdx];
      highlightSentenceWords(currentSentenceIdx, sentence);
    }

    function highlightSentenceWords(sIdx, sentenceText, onDone = null) {
      const words = sentenceText.split(' ');
      let wIdx = 0;

      // Clear previous highlights
      document.querySelectorAll('.story-word').forEach(el => el.classList.remove('active-word'));

      speakArabic(sentenceText);

      const stepDuration = Math.max(420, Math.min(700, 2600 / words.length));
      const firstEl = document.getElementById(`sword-${sIdx}-0`);
      if (firstEl) firstEl.classList.add('active-word');

      highlightTimer = setInterval(() => {
        const prevEl = document.getElementById(`sword-${sIdx}-${wIdx}`);
        if (prevEl) prevEl.classList.remove('active-word');
        wIdx++;
        if (wIdx < words.length) {
          const currEl = document.getElementById(`sword-${sIdx}-${wIdx}`);
          if (currEl) currEl.classList.add('active-word');
        } else {
          clearInterval(highlightTimer);
          if (onDone) onDone();
        }
      }, stepDuration);
    }

    function readStoryAloud() {
      clearInterval(highlightTimer);
      const story = storiesData[currentStoryIdx];
      let sIdx = isFocusMode ? currentSentenceIdx : 0;

      function playNextInSequence() {
        if (sIdx >= story.sentences.length) {
          appState.storiesReadCount += 1;
          appState.challengesDone.listenStory = true;
          addStars(3, 'استمعت إلى القصة كاملة!');
          return;
        }
        currentSentenceIdx = sIdx;
        renderStoriesSection();
        highlightSentenceWords(sIdx, story.sentences[sIdx], () => {
          sIdx++;
          if (!isFocusMode) {
            setTimeout(playNextInSequence, 350);
          }
        });
      }

      playNextInSequence();
    }

    function toggleFocusMode() {
      isFocusMode = !isFocusMode;
      document.body.classList.toggle('focus-mode-active', isFocusMode);
      const btn = document.getElementById('focusModeBtn');
      btn.textContent = isFocusMode ? 'إنهاء وضع التركيز' : 'تفعيل وضع التركيز';
      btn.classList.toggle('bg-emerald-400', isFocusMode);
      btn.classList.toggle('bg-yellow-300', !isFocusMode);
      renderStoriesSection();
      if (isFocusMode) {
        growSpeak('وضع التركيز مُفعّل الآن! ركّز على الجملة الواضحة أمامك 🎯', false);
      }
    }

    function startVoiceReadingPractice() {
      const feedbackBox = document.getElementById('voiceFeedbackBox');
      const story = storiesData[currentStoryIdx];
      const targetSentence = story.sentences[currentSentenceIdx];

      feedbackBox.classList.remove('hidden');
      feedbackBox.innerHTML = '🎤 استمع أولاً ثم اقرأ الجملة بصوتك الجميل...';
      speakArabic(targetSentence, () => {
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (SpeechRecognition) {
          try {
            const recognition = new SpeechRecognition();
            recognition.lang = 'ar-SA';
            recognition.start();
            feedbackBox.innerHTML = '🎙️ تكلّم الآن... أنا أسمعك يا بطل!';
            recognition.onresult = event => {
              const spoken = event.results[0][0].transcript;
              feedbackBox.innerHTML = `🌟 رائع! سمعتك تقول: «${spoken}» — قراءة شجاعة وجميلة!`;
              addStars(2, 'قرأت بصوتك الجميل!');
            };
            recognition.onerror = () => {
              feedbackBox.innerHTML = '🌟 محاولة قراءة صوتية رائعة! استمر يا بطل في التدريب!';
              addStars(1, 'تدريب صوتي ممتاز!');
            };
          } catch (e) {
            feedbackBox.innerHTML = '🌟 أحسنت القراءة بصوت مرتفع! حصلت على نجمة التشجيع!';
            addStars(1, 'قراءة بصوت واضح!');
          }
        } else {
          // Friendly fallback if browser doesn't support SpeechRecognition
          setTimeout(() => {
            feedbackBox.innerHTML = '🌟 قراءة صوتية رائعة! صوتك واضح وجميل يا بطل!';
            addStars(2, 'تدريب القراءة الصوتية!');
          }, 1500);
        }
      });
    }

    function answerStoryQuestion(selectedIdx) {
      const story = storiesData[currentStoryIdx];
      if (selectedIdx === story.correctIndex) {
        appState.comprehensionCorrect += 1;
        appState.challengesDone.answerQuestion = true;
        addStars(3, 'إجابة صحيحة! فهمت القصة ببراعة!');
      } else {
        playGentleEncourageSound();
        growSpeak('محاولة جميلة! تعالى نسمع القصة مرة أخرى لنكتشف الإجابة معاً 🌱');
      }
    }

    // ==========================================
    // 7. SECTION 4: ألعاب القراءة (6 MINI-GAMES)
    // ==========================================
    let currentActiveGame = 'catcher';

    function selectGame(gameKey) {
      currentActiveGame = gameKey;
      const keys = ['catcher', 'listen', 'order', 'missing', 'readwin', 'spotdiff'];
      keys.forEach(k => {
        const tab = document.getElementById(`gameTab-${k}`);
        if (tab) {
          tab.classList.toggle('bg-sky-400', k === gameKey);
          tab.classList.toggle('text-slate-950', k === gameKey);
          tab.classList.toggle('bg-white', k !== gameKey);
          tab.classList.toggle('text-slate-900', k !== gameKey);
        }
      });

      const stage = document.getElementById('gameStageContainer');
      if (gameKey === 'catcher') renderGameCatcher(stage);
      if (gameKey === 'listen') renderGameListen(stage);
      if (gameKey === 'order') renderGameOrder(stage);
      if (gameKey === 'missing') renderGameMissing(stage);
      if (gameKey === 'readwin') renderGameReadWin(stage);
      if (gameKey === 'spotdiff') renderGameSpotDiff(stage);
    }

    // Game 1: صائد الحروف
    function renderGameCatcher(stage) {
      const targets = [
        { target: 'ب', pool: ['ب', 'ت', 'ث', 'ب', 'ن', 'ب', 'س', 'ب'] },
        { target: 'ج', pool: ['ح', 'ج', 'خ', 'ج', 'ع', 'ج', 'ح', 'ج'] },
        { target: 'ش', pool: ['س', 'ش', 'ص', 'ش', 'ث', 'ش', 'س', 'ش'] }
      ];
      const round = targets[Math.floor(Math.random() * targets.length)];
      let caught = 0;
      const totalNeeded = round.pool.filter(x => x === round.target).length;

      stage.innerHTML = `
        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mb-2">🎯 لعبة صائد الحروف</h3>
        <p class="text-lg font-bold text-slate-700 mb-4">اصطد كل بالونات حرف <span class="bg-yellow-300 px-4 py-1 rounded-2xl text-2xl font-black text-slate-950">${round.target}</span></p>
        <div class="grid grid-cols-4 gap-3 sm:gap-4 max-w-md w-full my-4" id="catcherBubbles">
          ${round.pool
            .map(
              (char, idx) => `
            <button id="cbub-${idx}" onclick="catchBubble(${idx}, '${char}', '${round.target}', ${totalNeeded})" class="btn-bubble h-20 rounded-full bg-gradient-to-b from-sky-300 to-sky-500 border-4 border-white text-3xl font-black text-slate-950 flex items-center justify-center">
              ${char}
            </button>
          `
            )
            .join('')}
        </div>
        <div id="catcherStatus" class="font-black text-emerald-700 text-lg">اصطدت 0 من ${totalNeeded}</div>
      `;
      window._catcherCount = 0;
    }

    function catchBubble(idx, char, target, totalNeeded) {
      const btn = document.getElementById(`cbub-${idx}`);
      if (!btn || btn.disabled) return;
      if (char === target) {
        btn.disabled = true;
        btn.classList.remove('from-sky-300', 'to-sky-500');
        btn.classList.add('bg-emerald-400', 'scale-90');
        btn.textContent = '⭐';
        playTone(620, 'triangle', 0.12);
        window._catcherCount++;
        document.getElementById('catcherStatus').textContent = `اصطدت ${window._catcherCount} من ${totalNeeded}`;
        if (window._catcherCount === totalNeeded) {
          appState.gamesWonCount++;
          addStars(3, `اصطدت كل حروف (${target}) ببراعة!`);
          setTimeout(() => renderGameCatcher(document.getElementById('gameStageContainer')), 1400);
        }
      } else {
        playGentleEncourageSound();
        growSpeak(`محاولة جميلة! هذا حرف (${char})، نحن نبحث عن حرف (${target}) 🌱`);
      }
    }

    // Game 2: اسمع واختار
    function renderGameListen(stage) {
      const rounds = [
        { word: 'تُفاح', correct: 'ت', options: ['ب', 'ت', 'ث'] },
        { word: 'خَروف', correct: 'خ', options: ['ج', 'ح', 'خ'] },
        { word: 'قَمر', correct: 'ق', options: ['ف', 'ق', 'ك'] }
      ];
      const r = rounds[Math.floor(Math.random() * rounds.length)];
      stage.innerHTML = `
        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mb-2">🎧 لعبة اسمع واختار</h3>
        <p class="text-slate-700 font-bold mb-4">استمع للكلمة واختر الحرف الذي تبدأ به:</p>
        <button onclick="speakArabic('${r.word}')" class="btn-bubble bg-yellow-300 text-slate-950 font-black text-xl px-8 py-4 rounded-3xl mb-6 flex items-center gap-2">
          <span class="text-3xl">🔊</span>
          <span>اسمع الكلمة (${r.word})</span>
        </button>
        <div class="flex gap-4">
          ${r.options
            .map(
              opt => `
            <button onclick="checkListenChoice('${opt}', '${r.correct}', '${r.word}')" class="btn-bubble w-20 h-20 sm:w-24 sm:h-24 rounded-3xl bg-sky-100 hover:bg-sky-300 border-4 border-sky-400 text-4xl font-black text-slate-950">
              ${opt}
            </button>
          `
            )
            .join('')}
        </div>
      `;
      speakArabic(r.word);
    }

    function checkListenChoice(picked, correct, word) {
      if (picked === correct) {
        appState.gamesWonCount++;
        addStars(2, `رائع! كلمة ${word} تبدأ بحرف ${correct}!`);
        renderGameListen(document.getElementById('gameStageContainer'));
      } else {
        playGentleEncourageSound();
        growSpeak(`محاولة جميلة! اسمع أول صوت في كلمة «${word}» وحاول مرة ثانية 🌱`);
      }
    }

    // Game 3: رتب الكلمة
    function renderGameOrder(stage) {
      const items = [
        { emoji: '🐟', word: 'سمك', choices: ['سمك', 'مسك', 'كمس'] },
        { emoji: '🐻', word: 'دب', choices: ['بد', 'دب', 'رب'] },
        { emoji: '🌙', word: 'قمر', choices: ['مرق', 'رمق', 'قمر'] }
      ];
      const item = items[Math.floor(Math.random() * items.length)];
      stage.innerHTML = `
        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mb-2">🔤 لعبة رتب الكلمة</h3>
        <div class="text-7xl my-3 animate-float">${item.emoji}</div>
        <p class="text-slate-700 font-bold mb-5">اختر الكلمة المرتبة بشكل صحيح للصورة:</p>
        <div class="flex flex-wrap justify-center gap-4">
          ${item.choices
            .map(
              c => `
            <button onclick="checkOrderGame('${c}', '${item.word}')" class="btn-bubble bg-emerald-100 hover:bg-emerald-300 border-4 border-emerald-400 px-8 py-4 rounded-3xl text-2xl sm:text-3xl font-black text-slate-950">
              ${c}
            </button>
          `
            )
            .join('')}
        </div>
      `;
    }

    function checkOrderGame(picked, correct) {
      if (picked === correct) {
        appState.gamesWonCount++;
        addStars(2, `أحسنت! الكلمة الصحيحة هي «${correct}»!`);
        renderGameOrder(document.getElementById('gameStageContainer'));
      } else {
        playGentleEncourageSound();
        growSpeak('محاولة جميلة! انظر إلى الحرف الأول للصورة وحاول مجدداً 🌱');
      }
    }

    // Game 4: الكلمة المفقودة
    function renderGameMissing(stage) {
      const sentences = [
        { text: 'تَسْبَحُ السَّمَكَةُ فِي ...... 🌊', answer: 'الْمَاءِ', options: ['الْمَاءِ', 'الشَّجَرَةِ', 'السَّمَاءِ'] },
        { text: 'تُشْرِقُ ...... فِي الصَّبَاحِ ☀️', answer: 'الشَّمْسُ', options: ['الْقَمَرُ', 'الشَّمْسُ', 'الْكُرَةُ'] }
      ];
      const s = sentences[Math.floor(Math.random() * sentences.length)];
      stage.innerHTML = `
        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mb-3">🧩 لعبة الكلمة المفقودة</h3>
        <div class="bg-amber-50 border-2 border-amber-300 px-6 py-5 rounded-3xl text-2xl sm:text-3xl font-black text-slate-900 mb-6">
          ${s.text}
        </div>
        <div class="flex flex-wrap justify-center gap-4">
          ${s.options
            .map(
              opt => `
            <button onclick="checkMissingWord('${opt}', '${s.answer}')" class="btn-bubble bg-yellow-300 hover:bg-yellow-200 border-4 border-amber-400 px-6 py-3.5 rounded-2xl text-xl sm:text-2xl font-black text-slate-950">
              ${opt}
            </button>
          `
            )
            .join('')}
        </div>
      `;
    }

    function checkMissingWord(picked, answer) {
      if (picked === answer) {
        appState.gamesWonCount++;
        addStars(3, 'ممتاز! أكملت الجملة بالمعنى الصحيح!');
        renderGameMissing(document.getElementById('gameStageContainer'));
      } else {
        playGentleEncourageSound();
        growSpeak('محاولة جميلة! اقرأ الجملة وتخيل المشهد معي 🌱');
      }
    }

    // Game 5: اقرأ واربح (Grow the Plant!)
    let plantGrowthLevel = 1;
    function renderGameReadWin(stage) {
      const stagesEmoji = ['🌱', '🌿', '🪴', '🌳', '🌸🌳🌸'];
      const words = [
        { word: 'أَسَد', emoji: '🦁', options: ['🦁', '🐟', '🍎'] },
        { word: 'مَوْز', emoji: '🍌', options: ['🌙', '🍌', '🦆'] },
        { word: 'قِطَّة', emoji: '🐱', options: ['🐱', '🐪', '☀️'] }
      ];
      const item = words[Math.floor(Math.random() * words.length)];
      const plantIcon = stagesEmoji[Math.min(plantGrowthLevel - 1, stagesEmoji.length - 1)];

      stage.innerHTML = `
        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mb-1">🌱 لعبة اقرأ واربح</h3>
        <p class="text-slate-600 font-bold mb-3">اقرأ الكلمة واختر صورتها لتكبر شجرتك!</p>
        <div class="text-6xl mb-3">${plantIcon}</div>
        <div class="bg-sky-100 border-4 border-sky-400 px-8 py-3 rounded-3xl text-3xl sm:text-4xl font-black text-slate-950 mb-5">
          ${item.word}
        </div>
        <div class="flex gap-4">
          ${item.options
            .map(
              em => `
            <button onclick="checkReadWin('${em}', '${item.emoji}', '${item.word}')" class="btn-bubble w-20 h-20 sm:w-24 sm:h-24 rounded-3xl bg-white border-4 border-emerald-400 text-5xl flex items-center justify-center">
              ${em}
            </button>
          `
            )
            .join('')}
        </div>
      `;
    }

    function checkReadWin(picked, correctEmoji, word) {
      if (picked === correctEmoji) {
        plantGrowthLevel++;
        appState.gamesWonCount++;
        addStars(3, `قرأت كلمة «${word}» وكبرت شجرتك!`);
        renderGameReadWin(document.getElementById('gameStageContainer'));
      } else {
        playGentleEncourageSound();
        growSpeak(`محاولة جميلة! هيا ننطق كلمة «${word}» معاً ونبحث عن صورتها 🌱`);
      }
    }

    // Game 6: اكتشف الفرق (Anti-Confusion for Similar Letters)
    function renderGameSpotDiff(stage) {
      const puzzles = [
        { title: 'أين الحرف المختلف بين الحروف المتشابهة؟', grid: ['ب', 'ب', 'ت', 'ب'], diff: 'ت', hint: 'حرف التاء له نقطتان من فوق!' },
        { title: 'اكتشف الحرف المختلف يا بطل!', grid: ['ح', 'ج', 'ح', 'ح'], diff: 'ج', hint: 'حرف الجيم له نقطة في بطنه!' },
        { title: 'ركّز في النقاط واكتشف المختلف!', grid: ['س', 'س', 'س', 'ش'], diff: 'ش', hint: 'حرف الشين له ثلاث نقاط!' }
      ];
      const p = puzzles[Math.floor(Math.random() * puzzles.length)];
      stage.innerHTML = `
        <h3 class="text-2xl sm:text-3xl font-black text-slate-900 mb-2">🔍 لعبة اكتشف الفرق</h3>
        <p class="text-slate-700 font-bold mb-5">${p.title}</p>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 max-w-lg w-full">
          ${p.grid
            .map(
              char => `
            <button onclick="checkSpotDiff('${char}', '${p.diff}', '${p.hint}')" class="btn-bubble h-24 rounded-3xl bg-orange-100 hover:bg-orange-200 border-4 border-orange-400 text-5xl font-black text-slate-950">
              ${char}
            </button>
          `
            )
            .join('')}
        </div>
      `;
    }

    function checkSpotDiff(picked, diff, hint) {
      if (picked === diff) {
        appState.gamesWonCount++;
        addStars(3, `ملاحظة قوية! ${hint}`);
        renderGameSpotDiff(document.getElementById('gameStageContainer'));
      } else {
        playGentleEncourageSound();
        growSpeak(`محاولة جميلة! انظر جيداً إلى عدد النقاط ومكانها 🌱`);
      }
    }

    // ==========================================
    // 8. SECTION 5: تحديات القراءة (CHALLENGES)
    // ==========================================
    function renderChallengesSection() {
      const challenges = [
        {
          id: 'build3Words',
          title: 'كوّن 3 كلمات في عالم تكوين الكلمات 🧩',
          reward: '5 نجوم + وسام صانع الكلمات',
          done: appState.wordsBuiltCount >= 3 || appState.challengesDone.build3Words,
          action: () => navigateTo('wordbuilder')
        },
        {
          id: 'listenStory',
          title: 'اسمع قصة قصيرة كاملة بالتظليل 📖',
          reward: '5 نجوم + وسام المستمع الذكي',
          done: appState.storiesReadCount >= 1 || appState.challengesDone.listenStory,
          action: () => navigateTo('stories')
        },
        {
          id: 'answerQuestion',
          title: 'جاوب عن سؤال الفهم بعد القصة ❓',
          reward: '5 نجوم + وسام القارئ الفاهم',
          done: appState.comprehensionCorrect >= 1 || appState.challengesDone.answerQuestion,
          action: () => navigateTo('stories')
        },
        {
          id: 'read5Words',
          title: 'العب واربح في ألعاب القراءة مرتين 🎮',
          reward: '5 نجوم + وسام بطل الألعاب',
          done: appState.gamesWonCount >= 2,
          action: () => navigateTo('games')
        }
      ];

      const list = document.getElementById('challengesList');
      list.innerHTML = challenges
        .map(
          (ch, idx) => `
        <div class="bg-white rounded-3xl p-5 sm:p-6 border-4 ${
          ch.done ? 'border-emerald-400 bg-emerald-50/95' : 'border-orange-300'
        } shadow-xl flex flex-col sm:flex-row items-center justify-between gap-4">
          <div class="flex items-center gap-4">
            <div class="w-14 h-14 rounded-2xl ${
              ch.done ? 'bg-emerald-400 text-slate-950' : 'bg-orange-100 text-orange-700'
            } flex items-center justify-center text-3xl font-black shrink-0">
              ${ch.done ? '✅' : idx + 1}
            </div>
            <div>
              <h3 class="text-lg sm:text-xl font-black text-slate-900">${ch.title}</h3>
              <p class="text-sm font-bold text-amber-700">🎁 المكافأة: ${ch.reward}</p>
            </div>
          </div>
          ${
            ch.done
              ? '<span class="bg-emerald-500 text-white font-black px-5 py-2.5 rounded-2xl">مكتمل 🌟</span>'
              : `<button onclick="navigateTo('${
                  idx === 0 ? 'wordbuilder' : idx === 3 ? 'games' : 'stories'
                }')" class="btn-bubble bg-orange-400 text-slate-950 font-black px-5 py-2.5 rounded-2xl">ابدأ التحدي 🚀</button>`
          }
        </div>
      `
        )
        .join('');
    }

    // ==========================================
    // 9. SECTION 6: متابعة التقدم (CHILD MAP & PARENT DASHBOARD)
    // ==========================================
    function switchProgressTab(tab) {
      const isChild = tab === 'child';
      document.getElementById('progressChildView').classList.toggle('hidden', !isChild);
      document.getElementById('progressParentView').classList.toggle('hidden', isChild);

      document.getElementById('tabProgressChild').className = isChild
        ? 'px-4 py-2 rounded-xl font-black text-sm sm:text-base bg-yellow-300 text-slate-950 transition'
        : 'px-4 py-2 rounded-xl font-black text-sm sm:text-base text-white transition';

      document.getElementById('tabProgressParent').className = !isChild
        ? 'px-4 py-2 rounded-xl font-black text-sm sm:text-base bg-sky-400 text-slate-950 transition'
        : 'px-4 py-2 rounded-xl font-black text-sm sm:text-base text-white transition';
    }

    function renderProgressSection() {
      document.getElementById('mapTotalStars').textContent = appState.stars;

      // Determine Level Title
      let levelName = 'المستكشف الصغير 🌱';
      if (appState.stars >= 20) levelName = 'صائد الكلمات الذكي 🌿';
      if (appState.stars >= 35) levelName = 'بطل القراءة والقصص 🌳';
      document.getElementById('childLevelTitle').textContent = levelName;

      // Journey Nodes
      const nodes = [
        { step: '1. البداية', icon: '🌱', desc: 'التعرف على الحروف', unlocked: true },
        { step: '2. التعلّم', icon: '🧩', desc: 'تكوين الكلمات', unlocked: appState.stars >= 10 },
        { step: '3. النمو', icon: '📖', desc: 'قراءة القصص', unlocked: appState.stars >= 18 },
        { step: '4. الإنجاز', icon: '👑', desc: 'بطل READ & GROW', unlocked: appState.stars >= 28 }
      ];

      document.getElementById('journeyNodes').innerHTML = nodes
        .map(
          n => `
        <div class="p-5 rounded-3xl border-4 text-center ${
          n.unlocked ? 'bg-emerald-50 border-emerald-400' : 'bg-slate-100 border-slate-200 opacity-60'
        }">
          <div class="text-4xl mb-2">${n.icon}</div>
          <div class="font-black text-slate-900">${n.step}</div>
          <div class="text-xs font-bold text-slate-600 mt-1">${n.desc}</div>
        </div>
      `
        )
        .join('');

      // Badges
      const badges = [
        { name: 'صديق الحروف', icon: '🔤', earned: appState.masteredLetters.length >= 6 },
        { name: 'مهندس الكلمات', icon: '🧩', earned: appState.wordsBuiltCount >= 2 },
        { name: 'قارئ القصص', icon: '📖', earned: appState.storiesReadCount >= 1 },
        { name: 'نجم التحديات', icon: '🏅', earned: appState.stars >= 15 }
      ];

      document.getElementById('badgesContainer').innerHTML = badges
        .map(
          b => `
        <div class="p-4 rounded-3xl border-2 text-center ${
          b.earned ? 'bg-yellow-50 border-amber-400 shadow-md' : 'bg-slate-50 border-slate-200 opacity-50'
        }">
          <div class="text-4xl mb-1">${b.icon}</div>
          <div class="font-black text-sm text-slate-900">${b.name}</div>
          <div class="text-xs font-bold ${b.earned ? 'text-emerald-700' : 'text-slate-500'} mt-1">
            ${b.earned ? 'مُكتسب ⭐' : 'قريباً'}
          </div>
        </div>
      `
        )
        .join('');

      // Parent/Teacher Metrics
      document.getElementById('statMasteredLetters').textContent = `${appState.masteredLetters.length} / ${arabicLettersData.length}`;
      document.getElementById('statLettersList').textContent = appState.masteredLetters.join('، ');
      document.getElementById('statWordsRead').textContent = `${appState.wordsBuiltCount + 2} كلمات`;
      document.getElementById('statFocusSkill').textContent = appState.focusSkill;

      const lettersPct = Math.min(100, Math.round((appState.masteredLetters.length / arabicLettersData.length) * 100));
      const wordsPct = Math.min(100, 45 + appState.wordsBuiltCount * 10);
      const storiesPct = Math.min(100, 50 + appState.comprehensionCorrect * 15);

      document.getElementById('barLettersPct').textContent = `${lettersPct}%`;
      document.getElementById('barLettersFill').style.width = `${lettersPct}%`;
      document.getElementById('barWordsPct').textContent = `${wordsPct}%`;
      document.getElementById('barWordsFill').style.width = `${wordsPct}%`;
      document.getElementById('barStoriesPct').textContent = `${storiesPct}%`;
      document.getElementById('barStoriesFill').style.width = `${storiesPct}%`;

      // Smart Learning Tailored Cards
      document.getElementById('smartLearningRecommendations').innerHTML = `
        <div class="bg-white p-4 rounded-2xl border border-sky-200">
          <div class="font-black text-sky-800 mb-1">🎯 التركيز المقترح: ${appState.focusSkill}</div>
          <p class="text-sm font-bold text-slate-700">ننصح بلعب «اكتشف الفرق» و«صائد الحروف» لمدة 5 دقائق يومياً لتعزيز التمييز البصري.</p>
        </div>
        <div class="bg-white p-4 rounded-2xl border border-emerald-200">
          <div class="font-black text-emerald-800 mb-1">📖 نصيحة القراءة المريحة</div>
          <p class="text-sm font-bold text-slate-700">استخدم «وضع التركيز» داخل عالم القصص لعرض جملة واحدة كبيرة وتقليل الإجهاد البصري.</p>
        </div>
      `;
    }

    // ==========================================
    // 10. SMART LEARNING PLACEMENT MODAL (ابدأ رحلتي)
    // ==========================================
    let placementStep = 0;
    let placementAnswers = [];

    const placementQuestions = [
      {
        q: 'السؤال 1 من 3: أي حرف من هذه الحروف له نقطة واحدة من تحت؟',
        options: [
          { label: 'ب', skill: 'ok' },
          { label: 'ت', skill: 'التمييز بين الحروف المتشابهة' },
          { label: 'ن', skill: 'التمييز بين الحروف المتشابهة' }
        ],
        correct: 'ب'
      },
      {
        q: 'السؤال 2 من 3: إذا جمعنا الحروف (ب + ا + ب) نحصل على كلمة:',
        options: [
          { label: 'باب 🚪', skill: 'ok' },
          { label: 'ناب', skill: 'دمج الحروف وتكوين الكلمات' },
          { label: 'تاب', skill: 'دمج الحروف وتكوين الكلمات' }
        ],
        correct: 'باب 🚪'
      },
      {
        q: 'السؤال 3 من 3: «شَرِبَ الْقِطُّ الْحَلِيبَ» — مَاذَا شَرِبَ الْقِطُّ؟',
        options: [
          { label: 'الْحَلِيبَ 🥛', skill: 'ok' },
          { label: 'الْعَصِيرَ 🧃', skill: 'فهم المقروء والجمل' },
          { label: 'الْمَاءَ 💧', skill: 'فهم المقروء والجمل' }
        ],
        correct: 'الْحَلِيبَ 🥛'
      }
    ];

    function openPlacementModal() {
      const modal = document.getElementById('placementModal');
      if (!modal) return;
      placementStep = 0;
      placementAnswers = [];
      modal.classList.remove('hidden');
      renderPlacementStep();
      growSpeak('تعالى نلعب 3 أسئلة بسيطة لنختار لك أفضل مغامرة في READ & GROW!');
    }

    function closePlacementModal() {
      document.getElementById('placementModal').classList.add('hidden');
    }

    function renderPlacementStep() {
      const box = document.getElementById('placementStepContent');
      if (placementStep < placementQuestions.length) {
        const curr = placementQuestions[placementStep];
        box.innerHTML = `
          <h3 class="text-xl sm:text-2xl font-black text-slate-900 mb-6 leading-relaxed">${curr.q}</h3>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            ${curr.options
              .map(
                opt => `
              <button onclick="answerPlacement('${opt.label}', '${curr.correct}', '${opt.skill}')" class="btn-bubble bg-sky-100 hover:bg-yellow-300 border-2 border-sky-400 py-4 px-3 rounded-2xl text-xl font-black text-slate-950">
                ${opt.label}
              </button>
            `
              )
              .join('')}
          </div>
        `;
      } else {
        // Show Smart Learning Result
        const weakSkill = placementAnswers.find(s => s !== 'ok') || 'تطوير الطلاقة والفهم القرائي';
        appState.focusSkill = weakSkill;
        saveState();

        let targetView = 'stories';
        let targetName = 'عالم القصص المصورة 📖';
        if (weakSkill.includes('الحروف')) {
          targetView = 'games';
          targetName = 'ألعاب التمييز بين الحروف 🎮';
        } else if (weakSkill.includes('دمج')) {
          targetView = 'wordbuilder';
          targetName = 'عالم تكوين الكلمات 🧩';
        }

        box.innerHTML = `
          <div class="text-6xl mb-3">🎉🤖</div>
          <h3 class="text-2xl font-black text-slate-900 mb-2">خريطة تعلّمك الذكية جاهزة!</h3>
          <p class="text-slate-700 font-bold mb-4">
            نظام <span class="text-emerald-700 font-black">SMART LEARNING</span> جهّز لك مساراً ممتعاً يركّز على:
            <br/><span class="inline-block mt-2 bg-yellow-200 px-4 py-1 rounded-xl text-slate-950 font-black">${weakSkill}</span>
          </p>
          <button onclick="closePlacementModal(); navigateTo('${targetView}')" class="btn-bubble bg-emerald-400 text-slate-950 font-black text-lg px-8 py-4 rounded-2xl w-full">
            🚀 انطلق إلى ${targetName}
          </button>
        `;
        addStars(3, 'أكملت رحلة التعرف الذكية!');
      }
    }

    function answerPlacement(picked, correct, skill) {
      playTone(540, 'triangle', 0.12);
      placementAnswers.push(picked === correct ? 'ok' : skill);
      placementStep++;
      renderPlacementStep();
    }

    // ==========================================
    // 11. INITIALIZE ON WINDOW LOAD
    // ==========================================
    function updateGlobalUI() {
      const starBadge = document.getElementById('headerStarsCount');
      if (starBadge) starBadge.textContent = appState.stars;
      const muteBtn = document.getElementById('muteBtn');
      if (muteBtn) muteBtn.textContent = appState.muted ? '🔇' : '🔊';
    }

    window.onload = function () {
      updateGlobalUI();
      renderLettersSection();
      renderWordBuilder();
      renderStoriesSection();
      initSpaceStarfield();
    };

    // ==========================================
    // 13. INTERACTIVE SPACE STARFIELD CANVAS
    // ==========================================
    function initSpaceStarfield() {
      const canvas = document.getElementById('spaceCanvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      let width = canvas.width = window.innerWidth;
      let height = canvas.height = window.innerHeight;

      const starsCount = Math.min(130, Math.floor((width * height) / 10000));
      const stars = Array.from({ length: starsCount }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 1.8 + 0.4,
        alpha: Math.random(),
        speed: Math.random() * 0.018 + 0.004,
        drift: Math.random() * 0.25 + 0.05,
        color: Math.random() > 0.8 ? '#FDE047' : (Math.random() > 0.5 ? '#7DD3FC' : '#FFFFFF')
      }));

      window.addEventListener('resize', () => {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      });

      function animateStars() {
        ctx.clearRect(0, 0, width, height);
        for (const s of stars) {
          s.alpha += s.speed;
          if (s.alpha > 1 || s.alpha < 0.2) s.speed = -s.speed;
          s.y += s.drift;
          if (s.y > height) {
            s.y = 0;
            s.x = Math.random() * width;
          }
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fillStyle = s.color;
          ctx.globalAlpha = Math.max(0.15, Math.min(1, s.alpha));
          ctx.fill();
        }
        ctx.globalAlpha = 1;
        requestAnimationFrame(animateStars);
      }
      animateStars();
    }

    // ==========================================
    // 14. GROW TRANSLATOR MODAL VARIABLES & OPEN
    // ==========================================
    let translatorDir = 'ar-en';
    let lastTranslatedText = '';
    let lastTranslatedLang = 'en-US';

    function openTranslatorModal() {
      const modal = document.getElementById('translatorModal');
      if (modal) modal.classList.remove('hidden');
    }

    function closeTranslatorModal() {
      const modal = document.getElementById('translatorModal');
      if (modal) modal.classList.add('hidden');
    }

    function setTranslatorDirection(dir) {
      translatorDir = dir;
      const arEnBtn = document.getElementById('transDir-ar-en');
      const enArBtn = document.getElementById('transDir-en-ar');
      if (dir === 'ar-en') {
        arEnBtn.className = 'btn-bubble bg-purple-400 text-slate-950 font-black py-2.5 px-3 rounded-2xl text-xs sm:text-sm border-2 border-purple-600';
        enArBtn.className = 'btn-bubble bg-slate-100 text-slate-800 font-black py-2.5 px-3 rounded-2xl text-xs sm:text-sm border-2 border-slate-200';
      } else {
        enArBtn.className = 'btn-bubble bg-purple-400 text-slate-950 font-black py-2.5 px-3 rounded-2xl text-xs sm:text-sm border-2 border-purple-600';
        arEnBtn.className = 'btn-bubble bg-slate-100 text-slate-800 font-black py-2.5 px-3 rounded-2xl text-xs sm:text-sm border-2 border-slate-200';
      }
      playTone(500, 'sine', 0.08);
    }

    function startTranslatorVoice() {
      const statusEl = document.getElementById('translatorStatus');
      const micBtn = document.getElementById('translatorMicBtn');
      const inputEl = document.getElementById('translatorInput');
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

      if (!SpeechRecognition) {
        statusEl.textContent = 'متصفحك لا يدعم المايك مباشرة، يمكنك الكتابة بالأسفل ✍️';
        return;
      }

      try {
        const recognition = new SpeechRecognition();
        recognition.lang = translatorDir === 'ar-en' ? 'ar-SA' : 'en-US';
        recognition.interimResults = false;
        recognition.maxAlternatives = 1;

        statusEl.textContent = '🎙️ أسمعك الآن... تكلّم يا بطل!';
        micBtn.classList.add('animate-pulse', 'ring-4', 'ring-yellow-300');

        recognition.onresult = (event) => {
          const spokenText = event.results[0][0].transcript;
          inputEl.value = spokenText;
          statusEl.textContent = '✨ جاري الترجمة...';
          translateUserText(spokenText);
        };

        recognition.onerror = () => {
          statusEl.textContent = 'لم أسمعك جيداً، اضغط وتكلم مرة أخرى أو اكتب الكلمة.';
        };

        recognition.onend = () => {
          micBtn.classList.remove('animate-pulse', 'ring-4', 'ring-yellow-300');
        };

        recognition.start();
      } catch (err) {
        statusEl.textContent = 'تعذر تشغيل المايك، يمكنك الكتابة بالأسفل ✍️';
      }
    }

    async function callGeminiWithBackoff(payload, maxRetries = 3) {
      const apiKey = '';
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
      let delay = 1000;
      for (let i = 0; i <= maxRetries; i++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!response.ok) throw new Error('API Error');
          return await response.json();
        } catch (err) {
          if (i === maxRetries) throw err;
          await new Promise(res => setTimeout(res, delay));
          delay *= 2;
        }
      }
    }

    async function translateUserText(overrideText = null) {
      const inputEl = document.getElementById('translatorInput');
      const statusEl = document.getElementById('translatorStatus');
      const resultBox = document.getElementById('translatorResultBox');
      const originalEl = document.getElementById('translatorOriginalText');
      const outputEl = document.getElementById('translatorOutputText');

      const textToTranslate = (overrideText !== null ? overrideText : inputEl.value).trim();
      if (!textToTranslate) {
        statusEl.textContent = 'اكتب أو قل كلمة أولاً يا بطل 😊';
        return;
      }

      statusEl.textContent = '⏳ GROW يفكر ويترجم...';
      const targetLangName = translatorDir === 'ar-en' ? 'English' : 'Egyptian/Simple Arabic';
      lastTranslatedLang = translatorDir === 'ar-en' ? 'en-US' : 'ar-SA';

      try {
        const payload = {
          contents: [{ parts: [{ text: textToTranslate }] }],
          systemInstruction: {
            parts: [{
              text: `You are GROW, a friendly kids' translator bot inside READ & GROW. Translate whatever the child says into ${targetLangName}. Keep the translation accurate, simple, and child-friendly. Return ONLY the translated text with no extra explanation or quotes.`
            }]
          }
        };

        const result = await callGeminiWithBackoff(payload);
        const translated = result?.candidates?.[0]?.content?.parts?.[0]?.text?.trim();

        if (translated) {
          lastTranslatedText = translated;
          originalEl.textContent = textToTranslate;
          outputEl.textContent = translated;
          resultBox.classList.remove('hidden');
          statusEl.textContent = '✅ تمت الترجمة بنجاح!';
          playSuccessChime();
          speakTranslatorOutput();
        } else {
          statusEl.textContent = 'حاول مرة أخرى يا بطل!';
        }
      } catch (e) {
        statusEl.textContent = 'حدث خطأ بسيط في الاتصال، تأكد من الإنترنت وحاول مرة أخرى.';
      }
    }

    function speakTranslatorOutput() {
      if (!lastTranslatedText || appState.muted) return;
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
        const utt = new SpeechSynthesisUtterance(lastTranslatedText);
        utt.lang = lastTranslatedLang;
        utt.rate = 0.88;
        utt.pitch = 1.1;
        window.speechSynthesis.speak(utt);
      }
    }
  </script>
</body>
</html>
