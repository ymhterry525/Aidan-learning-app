<!DOCTYPE html>
<html lang="zh-HK">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>智趣小博士 - 香港小學全科自適應學習樂園 (K3–P6)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Noto+Sans+TC:wght@500;700;900&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Fredoka', 'Noto Sans TC', sans-serif;
      background-color: #FFFBEB;
      background-image: radial-gradient(#FDE68A 1.5px, transparent 1.5px);
      background-size: 24px 24px;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-6px) rotate(2deg); }
    }

    @keyframes popIn {
      0% { transform: scale(0.88); opacity: 0; }
      70% { transform: scale(1.03); opacity: 1; }
      100% { transform: scale(1); opacity: 1; }
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-6px); }
      40%, 80% { transform: translateX(6px); }
    }

    @keyframes pulseStar {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.16); }
    }

    .animate-float { animation: floatSlow 3.5s ease-in-out infinite; }
    .animate-pop { animation: popIn 0.35s cubic-bezier(0.34, 1.56, 0.64, 1) forwards; }
    .animate-shake { animation: shake 0.4s ease-in-out; }
    .animate-star { animation: pulseStar 1.8s ease-in-out infinite; }

    .btn-3d {
      transition: transform 0.12s ease, box-shadow 0.12s ease;
    }
    .btn-3d:active:not(:disabled) {
      transform: translateY(4px);
      box-shadow: 0 1px 0 rgba(0, 0, 0, 0.15) !important;
    }

    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #FEF3C7; border-radius: 10px; }
    ::-webkit-scrollbar-thumb { background: #F59E0B; border-radius: 10px; }
  </style>
</head>
<body class="min-h-screen text-slate-800 flex flex-col">

  <!-- ==================== TOP NAVIGATION HEADER ==================== -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b-4 border-amber-200 shadow-sm">
    <div class="max-w-5xl mx-auto px-3 sm:px-6 py-2.5 flex flex-wrap items-center justify-between gap-2">
      <!-- Brand + Active Child Profile Switcher -->
      <div class="flex items-center gap-2 sm:gap-3">
        <button onclick="switchTab('home')" class="flex items-center gap-2 text-left group focus:outline-none">
          <div id="headerAvatarBox" class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-2xl shadow-md border-2 border-amber-200 group-hover:scale-105 transition-transform">
            🐻
          </div>
          <div>
            <div class="flex items-center gap-1.5">
              <h1 class="text-base sm:text-xl font-black text-amber-600 tracking-tight leading-none">智趣小博士</h1>
              <span id="cloudStatusDot" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-500 border border-slate-200" title="資料儲存狀態">
                💾 本機
              </span>
            </div>
            <p id="headerChildTag" class="text-[11px] sm:text-xs font-bold text-slate-600 mt-0.5">
              小博士 • P1 (6歲)
            </p>
          </div>
        </button>

        <!-- Profile Switch / Edit Button -->
        <button onclick="openProfileModal(false)" class="bg-amber-50 hover:bg-amber-100 border-2 border-amber-300 text-amber-800 px-2.5 py-1.5 rounded-xl text-xs font-black flex items-center gap-1 transition" title="切換或編輯小朋友檔案">
          <span>👤</span>
          <span class="hidden md:inline">切換/設定角色</span>
        </button>
      </div>

      <!-- Status Pills: Timer, Stars, Sound, Parent Mode -->
      <div class="flex items-center gap-1.5 sm:gap-2">
        <!-- Timer Pill -->
        <div id="timerPill" class="flex items-center gap-1 bg-sky-100 border-2 border-sky-300 text-sky-800 px-2.5 py-1.5 rounded-2xl text-xs sm:text-sm font-bold" title="今日剩餘學習時間">
          <span>⏱️</span>
          <span id="timerDisplay">20:00</span>
        </div>

        <!-- Stars Pill -->
        <button onclick="switchTab('rewards')" class="flex items-center gap-1 bg-amber-100 hover:bg-amber-200 border-2 border-amber-400 text-amber-800 px-2.5 sm:px-3 py-1.5 rounded-2xl text-xs sm:text-sm font-black transition">
          <span class="animate-star inline-block">⭐</span>
          <span id="starCountDisplay">0</span>
        </button>

        <!-- Sound Toggle -->
        <button id="soundToggleBtn" onclick="toggleSound()" class="w-9 h-9 rounded-2xl bg-emerald-100 hover:bg-emerald-200 border-2 border-emerald-300 flex items-center justify-center text-base transition" title="開關音效">
          🔊
        </button>

        <!-- Parent Mode Button -->
        <button onclick="openParentModal()" class="flex items-center gap-1 bg-slate-100 hover:bg-slate-200 border-2 border-slate-300 text-slate-700 px-2.5 sm:px-3 py-1.5 rounded-2xl text-xs sm:text-sm font-bold transition" title="家長專區與雲端同步">
          <span>🔒</span>
          <span class="hidden sm:inline">家長/雲端</span>
        </button>
      </div>
    </div>

    <!-- Sub-Navigation Tabs -->
    <nav class="max-w-5xl mx-auto px-3 sm:px-6 pb-2 flex items-center gap-2 overflow-x-auto">
      <button id="nav-home" onclick="switchTab('home')" class="nav-btn flex-1 min-w-[92px] py-2 px-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-amber-500 text-white shadow-sm">
        <span>🏠</span> 學習大廳
      </button>
      <button id="nav-progress" onclick="switchTab('progress')" class="nav-btn flex-1 min-w-[92px] py-2 px-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-white text-slate-600 hover:bg-amber-50 border-2 border-amber-100">
        <span>📊</span> 進度與分析
      </button>
      <button id="nav-rewards" onclick="switchTab('rewards')" class="nav-btn flex-1 min-w-[92px] py-2 px-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-white text-slate-600 hover:bg-amber-50 border-2 border-amber-100">
        <span>🎁</span> 獎勵計劃
      </button>
    </nav>
  </header>

  <!-- ==================== MAIN CONTENT CONTAINER ==================== -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-6">

    <!-- ==================== VIEW 1: HOME & SUBJECT SELECTION ==================== -->
    <section id="view-home" class="space-y-5 animate-pop">
      <!-- Personalized Hero Banner with Adaptive Skill Level -->
      <div id="heroBannerCard" class="bg-gradient-to-r from-amber-400 via-orange-400 to-rose-400 rounded-3xl p-4 sm:p-6 text-white shadow-lg border-4 border-white relative overflow-hidden">
        <div class="flex flex-col md:flex-row items-center justify-between gap-4 relative z-10">
          <div class="flex items-center gap-3.5 sm:gap-4 text-center sm:text-left">
            <button onclick="openProfileModal(false)" id="heroAvatarDisplay" class="text-5xl sm:text-6xl bg-white/25 hover:bg-white/35 p-3.5 rounded-3xl backdrop-blur-xs animate-float shadow-inner transition cursor-pointer" title="點擊更改角色">
              🐻
            </button>
            <div>
              <div class="flex flex-wrap items-center justify-center sm:justify-start gap-1.5 mb-1">
                <span class="bg-white/25 text-white text-[11px] font-bold px-2.5 py-0.5 rounded-full">
                  香港小學全科課程 (K3–P6)
                </span>
                <span id="adaptiveBadgeHero" class="bg-yellow-300 text-amber-950 text-[11px] font-black px-2.5 py-0.5 rounded-full shadow-2xs">
                  ⚡ 挑戰等級：P1 適齡標準
                </span>
              </div>
              <h2 id="heroGreetingTitle" class="text-xl sm:text-2xl font-black drop-shadow-xs">
                你好，小博士！今天想挑戰哪一科？
              </h2>
              <p id="heroGreetingSub" class="text-xs sm:text-sm text-amber-50 font-medium mt-1">
                連續答對題目，系統會自動為你解鎖超越年齡的高難度挑戰 🚀！
              </p>

              <!-- XP / Level Progress Bar -->
              <div class="mt-2.5 max-w-md mx-auto sm:mx-0">
                <div class="flex justify-between text-[11px] font-black text-white/95 mb-1">
                  <span id="xpLevelText">Lv.1 見習小博士</span>
                  <span id="xpProgressText">0 / 100 XP</span>
                </div>
                <div class="w-full bg-black/20 h-2.5 rounded-full overflow-hidden p-0.5">
                  <div id="xpProgressBar" class="bg-yellow-300 h-full rounded-full transition-all duration-500" style="width: 10%"></div>
                </div>
              </div>
            </div>
          </div>

          <!-- Adaptive Challenge Level Override / Quick Selector -->
          <div class="bg-white/95 text-slate-800 p-3 rounded-2xl shadow-md w-full md:w-auto shrink-0">
            <div class="flex items-center justify-between gap-2 mb-1.5">
              <span class="text-xs font-black text-slate-600">🎯 當前題目難度等級</span>
              <button onclick="resetAdaptiveToAge()" class="text-[10px] font-bold text-indigo-600 hover:underline">重設為年齡預設</button>
            </div>
            <div id="gradeSelector" class="grid grid-cols-4 sm:grid-cols-8 md:grid-cols-4 gap-1">
              <!-- Populated by JS: K3, P1, P2, P3, P4, P5, P6, P6+ -->
            </div>
            <p id="gradeComparisonNote" class="text-[11px] font-bold text-slate-500 mt-1.5 text-center">
              年齡：6歲 (對應 P1)
            </p>
          </div>
        </div>
      </div>

      <!-- Featured 5th Category: ALL SUBJECTS MIXED CHALLENGE -->
      <div>
        <button onclick="startQuiz('mixed')" class="btn-3d w-full group text-left bg-gradient-to-r from-violet-600 via-purple-600 to-indigo-600 text-white rounded-3xl p-5 sm:p-6 shadow-[0_6px_0_#3B0764] border-4 border-purple-300 relative overflow-hidden">
          <div class="flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-4 text-center sm:text-left">
              <div class="text-5xl sm:text-6xl bg-white/20 p-3.5 rounded-2xl group-hover:scale-110 transition-transform shrink-0">
                🌈
              </div>
              <div>
                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2 mb-1">
                  <span class="bg-amber-300 text-purple-950 text-xs font-black px-2.5 py-0.5 rounded-full">
                    ⭐ 雙倍獎勵加乘 • 全科制霸
                  </span>
                  <span class="bg-white/20 text-white text-xs font-bold px-2.5 py-0.5 rounded-full">
                    中 + 英 + 數 + 常識 隨機混合
                  </span>
                </div>
                <h3 class="text-2xl sm:text-3xl font-black tracking-wide">全科綜合大挑戰</h3>
                <p class="text-purple-100 text-xs sm:text-sm font-medium mt-1">
                  AI 隨機抽取四科跨學科題目，全面測試反應力與綜合知識，完成可獲額外星星獎賞！
                </p>
              </div>
            </div>
            <div class="shrink-0">
              <span class="inline-block bg-white text-purple-700 px-5 py-2.5 rounded-2xl font-black text-sm sm:text-base shadow-md group-hover:bg-amber-200 transition">
                立即綜合挑戰 🚀
              </span>
            </div>
          </div>
        </button>
      </div>

      <!-- Four Core Categories Grid (中、英、數、常識) -->
      <div>
        <div class="flex items-center justify-between mb-3 px-1">
          <h3 class="text-lg sm:text-xl font-black text-slate-700 flex items-center gap-2">
            <span>📚</span> 四大學習領域 (單科精練)
          </h3>
          <span class="text-xs font-bold text-slate-500 bg-white px-3 py-1 rounded-full border border-slate-200">
            緊貼香港教育局 P1–P6 課程大綱
          </span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-5">
          <!-- Chinese Card -->
          <button onclick="startQuiz('chinese')" class="btn-3d group text-left bg-gradient-to-br from-rose-500 to-red-600 text-white rounded-3xl p-5 sm:p-6 shadow-[0_6px_0_#9F1239] border-4 border-rose-300 relative overflow-hidden">
            <div class="flex items-start justify-between">
              <div>
                <span class="inline-block bg-white/25 text-xs font-bold px-2.5 py-1 rounded-xl mb-2">繁體中文 • K3–P6</span>
                <h4 class="text-2xl sm:text-3xl font-black tracking-wide">中文科</h4>
                <p class="text-rose-100 text-xs sm:text-sm font-medium mt-1.5">
                  部首量詞、成語修辭、標點重組、閱讀理解、文言文基礎(P5-P6)
                </p>
              </div>
              <div class="text-5xl sm:text-6xl bg-white/20 p-3 rounded-2xl group-hover:scale-110 transition-transform">
                🐼
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-white/20 flex items-center justify-between text-xs font-bold">
              <span id="home-stat-chinese">已答 0 題 • 掌握度：0%</span>
              <span class="bg-white text-rose-600 px-3 py-1 rounded-full font-black group-hover:bg-amber-200 transition">開始挑戰 ➜</span>
            </div>
          </button>

          <!-- English Card -->
          <button onclick="startQuiz('english')" class="btn-3d group text-left bg-gradient-to-br from-sky-500 to-blue-600 text-white rounded-3xl p-5 sm:p-6 shadow-[0_6px_0_#1E40AF] border-4 border-sky-300 relative overflow-hidden">
            <div class="flex items-start justify-between">
              <div>
                <span class="inline-block bg-white/25 text-xs font-bold px-2.5 py-1 rounded-xl mb-2">HK Primary English • K3–P6</span>
                <h4 class="text-2xl sm:text-3xl font-black tracking-wide">英文科 English</h4>
                <p class="text-sky-100 text-xs sm:text-sm font-medium mt-1.5">
                  Phonics, Tenses, Prepositions, Connectives, Passive Voice(P5-P6)
                </p>
              </div>
              <div class="text-5xl sm:text-6xl bg-white/20 p-3 rounded-2xl group-hover:scale-110 transition-transform">
                🦉
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-white/20 flex items-center justify-between text-xs font-bold">
              <span id="home-stat-english">已答 0 題 • 掌握度：0%</span>
              <span class="bg-white text-blue-600 px-3 py-1 rounded-full font-black group-hover:bg-amber-200 transition">Start Quiz ➜</span>
            </div>
          </button>

          <!-- Maths Card -->
          <button onclick="startQuiz('maths')" class="btn-3d group text-left bg-gradient-to-br from-amber-400 to-orange-500 text-white rounded-3xl p-5 sm:p-6 shadow-[0_6px_0_#B45309] border-4 border-amber-200 relative overflow-hidden">
            <div class="flex items-start justify-between">
              <div>
                <span class="inline-block bg-white/25 text-xs font-bold px-2.5 py-1 rounded-xl mb-2">邏輯運算 • K3–P6</span>
                <h4 class="text-2xl sm:text-3xl font-black tracking-wide">數學科 Maths</h4>
                <p class="text-amber-50 text-xs sm:text-sm font-medium mt-1.5">
                  四則運算、港元時間、分數小數、百分數、簡易方程與體積(P5-P6)
                </p>
              </div>
              <div class="text-5xl sm:text-6xl bg-white/20 p-3 rounded-2xl group-hover:scale-110 transition-transform">
                🦊
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-white/20 flex items-center justify-between text-xs font-bold">
              <span id="home-stat-maths">已答 0 題 • 掌握度：0%</span>
              <span class="bg-white text-orange-600 px-3 py-1 rounded-full font-black group-hover:bg-amber-100 transition">開始計算 ➜</span>
            </div>
          </button>

          <!-- General Studies Card -->
          <button onclick="startQuiz('gs')" class="btn-3d group text-left bg-gradient-to-br from-emerald-500 to-teal-600 text-white rounded-3xl p-5 sm:p-6 shadow-[0_6px_0_#065F46] border-4 border-emerald-300 relative overflow-hidden">
            <div class="flex items-start justify-between">
              <div>
                <span class="inline-block bg-white/25 text-xs font-bold px-2.5 py-1 rounded-xl mb-2">人文與科學 • K3–P6</span>
                <h4 class="text-2xl sm:text-3xl font-black tracking-wide">常識科</h4>
                <p class="text-emerald-100 text-xs sm:text-sm font-medium mt-1.5">
                  香港地理交通、颱風天氣、健康環保、基本法與天文科學(P5-P6)
                </p>
              </div>
              <div class="text-5xl sm:text-6xl bg-white/20 p-3 rounded-2xl group-hover:scale-110 transition-transform">
                🐢
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-white/20 flex items-center justify-between text-xs font-bold">
              <span id="home-stat-gs">已答 0 題 • 掌握度：0%</span>
              <span class="bg-white text-emerald-700 px-3 py-1 rounded-full font-black group-hover:bg-amber-200 transition">探索世界 ➜</span>
            </div>
          </button>
        </div>
      </div>

      <!-- Quick Sticker Showcase -->
      <div class="bg-white rounded-3xl p-4 sm:p-5 border-4 border-amber-200 shadow-sm flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 rounded-2xl bg-purple-100 text-2xl flex items-center justify-center border-2 border-purple-300">
            🏆
          </div>
          <div>
            <h4 class="font-black text-slate-700 text-base">我的最新貼紙收藏</h4>
            <p class="text-xs text-slate-500 font-medium">答題儲星星，解鎖全部 12 款香港特色小博士貼紙！</p>
          </div>
        </div>
        <div id="homeStickerPreview" class="flex items-center gap-2 flex-wrap justify-center">
          <!-- Populated by JS -->
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 2: INTERACTIVE QUIZ ARENA ==================== -->
    <section id="view-quiz" class="hidden space-y-4 animate-pop">
      <!-- Quiz Top Bar -->
      <div class="bg-white rounded-3xl p-3 sm:p-4 border-4 border-amber-200 shadow-sm flex flex-wrap items-center justify-between gap-3">
        <button onclick="exitQuiz()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold px-3.5 py-2 rounded-2xl text-xs sm:text-sm flex items-center gap-1.5 transition">
          <span>⬅️</span> 返回大廳
        </button>

        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
          <span id="quizSubjectBadge" class="px-3 py-1 rounded-xl text-xs sm:text-sm font-black bg-rose-100 text-rose-700">
            中文科
          </span>
          <span id="quizGradeBadge" class="px-2.5 py-1 rounded-xl text-xs font-bold bg-amber-100 text-amber-800">
            難度：P1
          </span>
          <span id="aiSourceBadge" class="px-2.5 py-1 rounded-xl text-[11px] font-bold bg-purple-100 text-purple-700 flex items-center gap-1">
            ✨ AI 出題模式
          </span>
        </div>

        <div class="flex items-center gap-3">
          <div class="text-xs sm:text-sm font-black text-orange-500 flex items-center gap-1">
            <span>🔥 連勝:</span>
            <span id="quizStreakDisplay">0</span>
          </div>
          <div class="text-xs sm:text-sm font-black text-slate-600 bg-slate-100 px-3 py-1 rounded-xl">
            第 <span id="quizQuestionNum">1 / 6</span> 題
          </div>
        </div>
      </div>

      <!-- Adaptive Level-Up Celebration Banner (Shown dynamically when leveling up!) -->
      <div id="adaptiveLevelUpBanner" class="hidden bg-gradient-to-r from-amber-400 via-orange-500 to-rose-500 text-white rounded-2xl p-3.5 shadow-md border-2 border-yellow-200 flex items-center justify-between gap-3 animate-pop">
        <div class="flex items-center gap-3">
          <span class="text-3xl animate-bounce">🚀</span>
          <div>
            <h4 class="font-black text-sm sm:text-base">能力超越年齡！難度自動升級！</h4>
            <p id="adaptiveLevelUpText" class="text-xs text-amber-50 font-bold">你的表現太出色了，下一題起挑戰更高級別！</p>
          </div>
        </div>
        <button onclick="document.getElementById('adaptiveLevelUpBanner').classList.add('hidden')" class="text-white/80 hover:text-white font-black px-2">✕</button>
      </div>

      <!-- Progress Bar inside Quiz -->
      <div class="w-full bg-amber-100 h-3.5 rounded-full overflow-hidden border-2 border-amber-200">
        <div id="quizProgressBar" class="bg-gradient-to-r from-amber-400 to-emerald-500 h-full transition-all duration-500 rounded-full" style="width: 16%"></div>
      </div>

      <!-- Loading State for AI Generation -->
      <div id="quizLoadingCard" class="hidden bg-white rounded-3xl p-8 sm:p-12 border-4 border-sky-200 shadow-md text-center space-y-4">
        <div id="loadingAvatarIcon" class="text-6xl animate-bounce">🤖✨</div>
        <h3 id="loadingTitleText" class="text-xl sm:text-2xl font-black text-sky-700">AI 小博士正在為你度身訂造新題目...</h3>
        <p id="loadingSubText" class="text-sm text-slate-500 font-medium">根據你的專屬能力等級配對香港小學課程大綱，請稍等！</p>
        <div class="flex justify-center gap-2 pt-2">
          <span class="w-3 h-3 bg-sky-400 rounded-full animate-ping"></span>
          <span class="w-3 h-3 bg-amber-400 rounded-full animate-ping" style="animation-delay: 0.2s"></span>
          <span class="w-3 h-3 bg-emerald-400 rounded-full animate-ping" style="animation-delay: 0.4s"></span>
        </div>
      </div>

      <!-- Question Card -->
      <div id="quizQuestionCard" class="bg-white rounded-3xl p-5 sm:p-8 border-4 border-amber-200 shadow-md space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span id="questionSubjectChip" class="hidden px-2.5 py-1 rounded-lg text-xs font-black bg-rose-100 text-rose-700">
              中文科
            </span>
            <span id="questionTopicTag" class="inline-flex items-center gap-1.5 bg-indigo-50 text-indigo-700 border border-indigo-200 px-3 py-1 rounded-full text-xs font-bold">
              📌 課題：量詞配對
            </span>
          </div>
          <button onclick="speakCurrentQuestion()" class="bg-amber-100 hover:bg-amber-200 text-amber-800 px-3 py-1.5 rounded-xl text-xs font-bold flex items-center gap-1 transition" title="朗讀題目">
            <span>🗣️</span> 讀出題目
          </button>
        </div>

        <div class="bg-amber-50/70 rounded-2xl p-4 sm:p-6 border-2 border-amber-100">
          <h3 id="questionText" class="text-xl sm:text-2xl font-black text-slate-800 leading-relaxed">
            題目載入中...
          </h3>
        </div>

        <div id="optionsContainer" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 sm:gap-4">
          <!-- Populated by JS -->
        </div>

        <div id="feedbackBox" class="hidden rounded-2xl p-4 sm:p-5 border-2 animate-pop space-y-3">
          <div class="flex items-start gap-3">
            <div id="feedbackMascot" class="text-4xl">🎉</div>
            <div class="flex-1">
              <h4 id="feedbackTitle" class="text-lg font-black">太棒了！答對了！</h4>
              <p id="feedbackExplanation" class="text-sm font-medium mt-1 leading-relaxed"></p>
            </div>
          </div>
          <div class="flex justify-end pt-1">
            <button id="nextQuestionBtn" onclick="handleNextQuestion()" class="btn-3d bg-gradient-to-r from-emerald-500 to-teal-600 text-white font-black px-6 py-3 rounded-2xl shadow-[0_4px_0_#065F46] text-sm sm:text-base flex items-center gap-2">
              <span>下一題</span> <span>➡️</span>
            </button>
          </div>
        </div>
      </div>

      <!-- Quiz Round Summary Card -->
      <div id="quizSummaryCard" class="hidden bg-white rounded-3xl p-6 sm:p-8 border-4 border-amber-300 shadow-lg text-center space-y-5 animate-pop">
        <div class="text-6xl sm:text-7xl animate-float">🏆</div>
        <div>
          <span class="bg-amber-100 text-amber-800 text-xs font-black px-3 py-1 rounded-full">回合完成！</span>
          <h3 id="summaryHeadline" class="text-2xl sm:text-3xl font-black text-slate-800 mt-2">挑戰大成功！</h3>
          <p id="summarySubtitle" class="text-sm sm:text-base text-slate-600 font-medium mt-1">你完成了香港小學課程題目！</p>
        </div>

        <div class="grid grid-cols-3 gap-3 max-w-md mx-auto">
          <div class="bg-emerald-50 border-2 border-emerald-200 rounded-2xl p-3">
            <div class="text-xs font-bold text-emerald-600">答對題數</div>
            <div id="summaryCorrect" class="text-2xl font-black text-emerald-700 mt-0.5">5 / 6</div>
          </div>
          <div class="bg-amber-50 border-2 border-amber-200 rounded-2xl p-3">
            <div class="text-xs font-bold text-amber-600">獲得星星</div>
            <div id="summaryStars" class="text-2xl font-black text-amber-600 mt-0.5">+35 ⭐</div>
          </div>
          <div class="bg-sky-50 border-2 border-sky-200 rounded-2xl p-3">
            <div class="text-xs font-bold text-sky-600">準確率</div>
            <div id="summaryAccuracy" class="text-2xl font-black text-sky-700 mt-0.5">83%</div>
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
          <button onclick="restartSameSubject()" class="btn-3d bg-gradient-to-r from-amber-400 to-orange-500 text-white font-black px-6 py-3 rounded-2xl shadow-[0_4px_0_#B45309] text-sm sm:text-base">
            🔄 再玩一局 (AI 新題目)
          </button>
          <button onclick="switchTab('progress')" class="btn-3d bg-sky-500 text-white font-black px-6 py-3 rounded-2xl shadow-[0_4px_0_#0369A1] text-sm sm:text-base">
            📊 查看學習分析
          </button>
          <button onclick="switchTab('home')" class="btn-3d bg-slate-200 text-slate-700 font-black px-5 py-3 rounded-2xl shadow-[0_4px_0_#94A3B8] text-sm sm:text-base">
            🏠 返回主頁
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 3: PROGRESS TRACKER & AI ADVISOR ==================== -->
    <section id="view-progress" class="hidden space-y-6 animate-pop">
      <!-- Child Adaptive Capability Comparison Card -->
      <div class="bg-gradient-to-r from-sky-500 to-indigo-600 rounded-3xl p-5 sm:p-6 text-white shadow-md border-4 border-white flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-4 text-center sm:text-left">
          <div id="progressAvatarIcon" class="text-5xl bg-white/20 p-3 rounded-3xl">🐻</div>
          <div>
            <h3 id="progressChildTitle" class="text-xl sm:text-2xl font-black">小博士的學習能力分析</h3>
            <p id="progressAgeVsLevel" class="text-xs sm:text-sm text-sky-100 font-bold mt-1">
              實際年齡：6歲 (對應 P1) ｜ 當前自適應挑戰難度：P1
            </p>
          </div>
        </div>
        <div class="bg-white/20 backdrop-blur-xs px-4 py-2.5 rounded-2xl text-center">
          <div class="text-[11px] font-bold text-sky-100">累計經驗值</div>
          <div id="progressXpTotal" class="text-2xl font-black">0 XP</div>
        </div>
      </div>

      <!-- Overview Stats -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4">
        <div class="bg-white rounded-3xl p-4 border-4 border-amber-200 shadow-xs text-center">
          <div class="text-2xl mb-1">📝</div>
          <div class="text-xs font-bold text-slate-500">總答題數</div>
          <div id="statTotalAnswered" class="text-2xl sm:text-3xl font-black text-slate-800">0</div>
        </div>
        <div class="bg-white rounded-3xl p-4 border-4 border-emerald-200 shadow-xs text-center">
          <div class="text-2xl mb-1">🎯</div>
          <div class="text-xs font-bold text-slate-500">整體準確率</div>
          <div id="statOverallAccuracy" class="text-2xl sm:text-3xl font-black text-emerald-600">0%</div>
        </div>
        <div class="bg-white rounded-3xl p-4 border-4 border-orange-200 shadow-xs text-center">
          <div class="text-2xl mb-1">🔥</div>
          <div class="text-xs font-bold text-slate-500">最高連勝紀錄</div>
          <div id="statBestStreak" class="text-2xl sm:text-3xl font-black text-orange-500">0</div>
        </div>
        <div class="bg-white rounded-3xl p-4 border-4 border-purple-200 shadow-xs text-center">
          <div class="text-2xl mb-1">⭐</div>
          <div class="text-xs font-bold text-slate-500">累計獲得星星</div>
          <div id="statTotalStarsEarned" class="text-2xl sm:text-3xl font-black text-purple-600">0</div>
        </div>
      </div>

      <!-- Subject Mastery Bars -->
      <div class="bg-white rounded-3xl p-5 sm:p-6 border-4 border-sky-200 shadow-sm space-y-4">
        <h3 class="text-lg sm:text-xl font-black text-slate-800 flex items-center gap-2">
          <span>📈</span> 四大核心科目進度與掌握度
        </h3>
        <div id="subjectProgressList" class="space-y-4">
          <!-- Populated by JS -->
        </div>
      </div>

      <!-- Smart Diagnosis: What to Learn More & How to Improve -->
      <div class="bg-gradient-to-br from-indigo-50 to-purple-50 rounded-3xl p-5 sm:p-6 border-4 border-indigo-200 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h3 class="text-lg sm:text-xl font-black text-indigo-900 flex items-center gap-2">
              <span>🧠</span> 智趣學習診斷：需要加強 & 如何改進
            </h3>
            <p class="text-xs sm:text-sm text-indigo-700 font-medium mt-0.5">
              系統根據答題紀錄自動分析弱項，並提供香港小學課程溫習方法
            </p>
          </div>
          <button id="aiCoachBtn" onclick="generateAICoachAdvice()" class="btn-3d bg-gradient-to-r from-indigo-600 to-purple-600 text-white font-bold px-4 py-2.5 rounded-2xl shadow-[0_4px_0_#3730A3] text-xs sm:text-sm flex items-center gap-1.5">
            <span>✨</span> AI 專屬學習報告
          </button>
        </div>

        <div id="weakTopicsContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Populated by JS -->
        </div>

        <div id="aiCoachOutput" class="hidden bg-white rounded-2xl p-4 sm:p-5 border-2 border-indigo-300 text-sm text-slate-700 leading-relaxed space-y-2">
          <!-- Populated by Gemini API -->
        </div>
      </div>
    </section>

    <!-- ==================== VIEW 4: REWARD SYSTEM (獎勵計劃) ==================== -->
    <section id="view-rewards" class="hidden space-y-6 animate-pop">
      <div class="bg-gradient-to-r from-yellow-400 via-amber-400 to-orange-400 rounded-3xl p-5 sm:p-6 text-white shadow-md border-4 border-white flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-4 text-center sm:text-left">
          <div class="text-5xl bg-white/25 p-3 rounded-3xl animate-star">🌟</div>
          <div>
            <h2 id="rewardsBannerTitle" class="text-xl sm:text-2xl font-black">小博士的星星獎勵計劃</h2>
            <p class="text-xs sm:text-sm text-amber-50 font-medium mt-0.5">
              努力學習儲星星，兌換可愛貼紙或向爸爸媽媽換取現實獎勵！
            </p>
          </div>
        </div>
        <div class="bg-white text-amber-600 px-6 py-3 rounded-2xl shadow-inner text-center">
          <div class="text-xs font-black text-slate-400">可用星星餘額</div>
          <div class="text-3xl font-black flex items-center justify-center gap-1">
            <span>⭐</span>
            <span id="rewardWalletStars">0</span>
          </div>
        </div>
      </div>

      <!-- Real-Life Parent Custom Rewards -->
      <div class="bg-white rounded-3xl p-5 sm:p-6 border-4 border-rose-200 shadow-sm space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h3 class="text-lg sm:text-xl font-black text-rose-700 flex items-center gap-2">
              <span>🎟️</span> 家長自訂現實獎勵 (兌換券)
            </h3>
            <p class="text-xs text-slate-500 font-medium">家長可在「家長/雲端設定」中新增或修改獎勵項目</p>
          </div>
          <button onclick="openParentModal()" class="text-xs font-bold bg-rose-100 hover:bg-rose-200 text-rose-700 px-3 py-1.5 rounded-xl transition">
            ➕ 家長管理獎勵
          </button>
        </div>

        <div id="parentRewardsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
          <!-- Populated by JS -->
        </div>

        <div id="redeemedVouchersSection" class="pt-3 border-t-2 border-dashed border-rose-100 hidden">
          <h4 class="text-sm font-black text-slate-600 mb-2">📜 已兌換的獎勵券 (請向家長出示領獎！)</h4>
          <div id="redeemedVouchersList" class="flex flex-wrap gap-2">
            <!-- Populated by JS -->
          </div>
        </div>
      </div>

      <!-- Virtual Collectible Stickers -->
      <div class="bg-white rounded-3xl p-5 sm:p-6 border-4 border-amber-200 shadow-sm space-y-4">
        <div>
          <h3 class="text-lg sm:text-xl font-black text-amber-700 flex items-center gap-2">
            <span>🏅</span> 香港特色小博士貼紙簿 (12款)
          </h3>
          <p class="text-xs text-slate-500 font-medium">用星星解鎖專屬榮譽徽章，集齊全套成為超級小博士！</p>
        </div>

        <div id="stickersGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4">
          <!-- Populated by JS -->
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== MODAL 1: CHILD PROFILE ONBOARDING & SWITCHER ==================== -->
  <div id="profileModal" class="fixed inset-0 z-50 hidden bg-slate-900/65 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-xl w-full p-5 sm:p-6 border-4 border-amber-300 shadow-2xl max-h-[92vh] overflow-y-auto animate-pop space-y-5">
      <div class="flex items-center justify-between pb-3 border-b-2 border-amber-100">
        <div>
          <h3 class="text-xl font-black text-amber-600 flex items-center gap-2">
            <span>🎒</span> 建立 / 切換小朋友學習檔案
          </h3>
          <p class="text-xs text-slate-500 font-medium">支援多位兄弟姊妹各自獨立記錄進度與星星！</p>
        </div>
        <button id="closeProfileModalBtn" onclick="closeProfileModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center font-bold text-slate-600">
          ✕
        </button>
      </div>

      <!-- Existing Profiles Switcher (if multiple siblings exist) -->
      <div id="existingProfilesSection" class="space-y-2">
        <div class="flex items-center justify-between">
          <label class="text-xs font-black text-slate-500 uppercase">👨‍👩‍👧‍👦 已建立的學習檔案 (點擊切換)</label>
          <button onclick="prepareNewProfileForm()" class="text-xs font-black text-indigo-600 hover:underline">
            ➕ 新增另一位小朋友
          </button>
        </div>
        <div id="profileSwitcherList" class="flex gap-2 overflow-x-auto pb-1">
          <!-- Populated by JS -->
        </div>
      </div>

      <!-- Profile Editor Form -->
      <div class="bg-amber-50/70 rounded-2xl p-4 border-2 border-amber-200 space-y-4">
        <h4 id="profileFormHeading" class="text-sm font-black text-amber-800">✏️ 設定小朋友資料</h4>

        <!-- Name Input -->
        <div>
          <label class="block text-xs font-black text-slate-700 mb-1">1. 小朋友名字或暱稱：</label>
          <input id="profileNameInput" type="text" maxlength="16" placeholder="例如：樂樂 / Anson / 晞晞"
            class="w-full px-4 py-2.5 rounded-2xl border-2 border-amber-300 bg-white font-black text-base text-slate-800 focus:outline-none focus:border-amber-500" />
        </div>

        <!-- Age Selector (5 to 12 -> K3 to P6) -->
        <div>
          <label class="block text-xs font-black text-slate-700 mb-1.5">2. 選擇年齡 (自動配對香港小學年級)：</label>
          <div id="profileAgeGrid" class="grid grid-cols-4 gap-2">
            <!-- Populated by JS: Age 5 to 12 -->
          </div>
        </div>

        <!-- Character Avatar Picker (8 Characters) -->
        <div>
          <label class="block text-xs font-black text-slate-700 mb-1.5">3. 選擇專屬學習夥伴角色：</label>
          <div id="profileAvatarGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2">
            <!-- Populated by JS -->
          </div>
        </div>
      </div>

      <div class="flex items-center justify-end gap-3 pt-1">
        <button id="deleteProfileBtn" onclick="deleteCurrentProfile()" class="hidden mr-auto text-xs font-bold text-rose-500 hover:underline">
          🗑️ 刪除此檔案
        </button>
        <button onclick="saveProfileForm()" class="btn-3d w-full sm:w-auto bg-gradient-to-r from-amber-500 to-orange-500 text-white font-black px-8 py-3 rounded-2xl shadow-[0_4px_0_#B45309] text-base">
          🚀 儲存並開始學習！
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 2: PARENT PIN, SCREEN TIME & FIREBASE CLOUD SYNC ==================== -->
  <div id="parentModal" class="fixed inset-0 z-50 hidden bg-slate-900/65 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-xl w-full p-5 sm:p-6 border-4 border-slate-300 shadow-2xl max-h-[92vh] overflow-y-auto animate-pop">
      <div class="flex items-center justify-between pb-3 border-b-2 border-slate-100">
        <h3 class="text-xl font-black text-slate-800 flex items-center gap-2">
          <span>👨‍👩‍👧‍👦</span> 家長控制與 Firebase 雲端同步
        </h3>
        <button onclick="closeParentModal()" class="w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center font-bold text-slate-600">
          ✕
        </button>
      </div>

      <!-- PIN Gate -->
      <div id="parentPinGate" class="py-6 text-center space-y-4">
        <div class="text-5xl">🔐</div>
        <div>
          <h4 class="text-lg font-black text-slate-700">請輸入家長密碼 (4位數字)</h4>
          <p class="text-xs text-slate-500 mt-1">預設密碼：<span class="font-black text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded">1234</span></p>
        </div>
        <div class="max-w-xs mx-auto">
          <input id="parentPinInput" type="password" inputmode="numeric" maxlength="4" placeholder="••••"
            class="w-full text-center text-2xl tracking-[0.5em] font-black py-3 rounded-2xl border-2 border-slate-300 focus:border-indigo-500 focus:outline-none" />
          <p id="parentPinError" class="text-xs font-bold text-rose-500 mt-1.5 hidden">密碼錯誤，請再試一次！</p>
        </div>
        <button onclick="verifyParentPin()" class="btn-3d bg-indigo-600 text-white font-black px-8 py-3 rounded-2xl shadow-[0_4px_0_#3730A3]">
          解鎖家長設定
        </button>
      </div>

      <!-- Unlocked Parent Controls -->
      <div id="parentControlsContent" class="hidden pt-4 space-y-5">

        <!-- 1. Firebase Cloud Sync (GitHub Pages Friendly) -->
        <div class="bg-indigo-50 rounded-2xl p-4 border-2 border-indigo-200 space-y-3">
          <div class="flex items-center justify-between">
            <h4 class="font-black text-indigo-900 flex items-center gap-1.5">
              <span>☁️</span> Firebase 雲端進度同步 (跨裝置保存)
            </h4>
            <span id="firebaseSyncBadge" class="text-[11px] font-black px-2.5 py-0.5 rounded-full bg-white text-slate-600 border border-indigo-200">
              未連接雲端
            </span>
          </div>
          <p class="text-xs text-indigo-800 leading-relaxed">
            適合部署於 <strong>GitHub Pages</strong>！貼上您的 Firebase Realtime Database 網址（或完整 Firebase Config JSON）並設定家庭同步碼，即可在平板、手機與電腦之間自動同步所有小朋友的學習進度與星星。
          </p>

          <div class="space-y-2">
            <div>
              <label class="block text-[11px] font-black text-indigo-900 mb-1">Firebase Database URL 或 Config JSON：</label>
              <textarea id="firebaseConfigInput" rows="2" placeholder='例如：https://your-project-default-rtdb.asia-southeast1.firebasedatabase.app 或貼上 { "apiKey": "...", "databaseURL": "..." }'
                class="w-full px-3 py-2 rounded-xl border-2 border-indigo-200 text-xs font-mono bg-white focus:outline-none focus:border-indigo-500"></textarea>
            </div>
            <div class="flex flex-col sm:flex-row gap-2">
              <input id="familySyncCodeInput" type="text" placeholder="家庭專屬同步碼 (如: chan-family-888)"
                class="flex-1 px-3 py-2 rounded-xl border-2 border-indigo-200 text-xs font-bold bg-white focus:outline-none focus:border-indigo-500" />
              <button onclick="connectAndSyncFirebase()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-black px-4 py-2 rounded-xl text-xs whitespace-nowrap">
                ☁️ 儲存並立即同步
              </button>
            </div>
            <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
              <button onclick="pullFromFirebaseCloud()" class="text-xs font-bold text-indigo-700 hover:underline">
                ⬇️ 從雲端下載覆蓋本機
              </button>
              <div class="flex items-center gap-2">
                <button onclick="exportBackupJSON()" class="text-xs font-bold bg-white border border-indigo-200 text-indigo-700 px-2.5 py-1 rounded-lg hover:bg-indigo-100">
                  📤 匯出備份檔
                </button>
                <label class="text-xs font-bold bg-white border border-indigo-200 text-indigo-700 px-2.5 py-1 rounded-lg hover:bg-indigo-100 cursor-pointer">
                  📥 匯入備份檔
                  <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
                </label>
              </div>
            </div>
          </div>
        </div>

        <!-- 2. Screen Time Limit Control -->
        <div class="bg-sky-50 rounded-2xl p-4 border-2 border-sky-200 space-y-3">
          <div class="flex items-center justify-between">
            <h4 class="font-black text-sky-900 flex items-center gap-1.5">
              <span>⏱️</span> 每日學習時間限制
            </h4>
            <span id="parentTimeStatus" class="text-xs font-bold bg-white text-sky-700 px-2.5 py-1 rounded-lg border border-sky-200">
              剩餘 20 分鐘
            </span>
          </div>

          <div class="grid grid-cols-5 gap-1.5">
            <button onclick="setDailyTimeLimit(10)" class="bg-white hover:bg-sky-100 border-2 border-sky-300 text-sky-800 font-bold py-2 rounded-xl text-xs">10 分鐘</button>
            <button onclick="setDailyTimeLimit(20)" class="bg-white hover:bg-sky-100 border-2 border-sky-300 text-sky-800 font-bold py-2 rounded-xl text-xs">20 分鐘</button>
            <button onclick="setDailyTimeLimit(30)" class="bg-white hover:bg-sky-100 border-2 border-sky-300 text-sky-800 font-bold py-2 rounded-xl text-xs">30 分鐘</button>
            <button onclick="setDailyTimeLimit(45)" class="bg-white hover:bg-sky-100 border-2 border-sky-300 text-sky-800 font-bold py-2 rounded-xl text-xs">45 分鐘</button>
            <button onclick="setDailyTimeLimit(60)" class="bg-white hover:bg-sky-100 border-2 border-sky-300 text-sky-800 font-bold py-2 rounded-xl text-xs">60 分鐘</button>
          </div>

          <div class="flex items-center gap-2">
            <input id="customMinutesInput" type="number" min="1" max="180" placeholder="自訂分鐘 (例如 15)"
              class="flex-1 px-3 py-2 rounded-xl border-2 border-sky-200 text-sm font-bold bg-white focus:outline-none focus:border-sky-500" />
            <button onclick="applyCustomMinutes()" class="bg-sky-600 hover:bg-sky-700 text-white font-bold px-4 py-2 rounded-xl text-xs sm:text-sm">
              設定並重設時間
            </button>
          </div>
        </div>

        <!-- 3. Manage Custom Rewards -->
        <div class="bg-rose-50 rounded-2xl p-4 border-2 border-rose-200 space-y-3">
          <h4 class="font-black text-rose-900 flex items-center gap-1.5">
            <span>🎁</span> 管理家長獎勵項目 (所有家庭成員共用)
          </h4>
          <div class="flex flex-col sm:flex-row gap-2">
            <input id="newRewardTitle" type="text" placeholder="獎勵名稱 (如: 週末去海洋公園 / 玩遊戲 20 分鐘)"
              class="flex-1 px-3 py-2 rounded-xl border-2 border-rose-200 text-sm font-bold bg-white focus:outline-none focus:border-rose-500" />
            <div class="flex gap-2">
              <input id="newRewardCost" type="number" min="5" max="1000" placeholder="所需⭐"
                class="w-24 px-3 py-2 rounded-xl border-2 border-rose-200 text-sm font-bold bg-white focus:outline-none focus:border-rose-500" />
              <button onclick="addCustomParentReward()" class="bg-rose-600 hover:bg-rose-700 text-white font-bold px-4 py-2 rounded-xl text-sm whitespace-nowrap">
                ➕ 新增
              </button>
            </div>
          </div>

          <div id="parentRewardManageList" class="space-y-2 max-h-36 overflow-y-auto pr-1">
            <!-- Populated by JS -->
          </div>
        </div>

        <!-- 4. Security & Reset -->
        <div class="bg-slate-50 rounded-2xl p-4 border-2 border-slate-200 space-y-3">
          <h4 class="font-black text-slate-800 text-sm">🔧 密碼與資料管理</h4>
          <div class="flex items-center gap-2">
            <input id="newPinInput" type="password" inputmode="numeric" maxlength="4" placeholder="新 4 位數字密碼"
              class="flex-1 px-3 py-2 rounded-xl border-2 border-slate-200 text-sm font-bold bg-white" />
            <button onclick="changeParentPin()" class="bg-slate-700 hover:bg-slate-800 text-white font-bold px-4 py-2 rounded-xl text-xs sm:text-sm">
              更改密碼
            </button>
          </div>
          <div class="pt-1 flex justify-between items-center">
            <span class="text-xs text-slate-500">清除本機所有資料並重新開始：</span>
            <button onclick="confirmResetAllData()" class="text-xs font-bold text-rose-600 hover:underline">
              重設全部資料
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 3: TIME'S UP LOCK SCREEN ==================== -->
  <div id="timeUpOverlay" class="fixed inset-0 z-50 hidden bg-slate-900/85 backdrop-blur-md flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 border-4 border-amber-400 shadow-2xl text-center space-y-5 animate-pop">
      <div class="text-7xl animate-float">😴👀</div>
      <div>
        <span class="bg-amber-100 text-amber-800 text-xs font-black px-3 py-1 rounded-full">護眼小提醒</span>
        <h3 class="text-2xl sm:text-3xl font-black text-slate-800 mt-2">今日學習時間到啦！</h3>
        <p class="text-sm text-slate-600 font-medium mt-2 leading-relaxed">
          你今天已經非常努力學習了！現在讓眼睛休息一下，望遠方看看綠色植物，或者喝杯水吧！
        </p>
      </div>

      <div class="bg-slate-50 p-4 rounded-2xl border-2 border-slate-200 space-y-3">
        <p class="text-xs font-bold text-slate-500">如需繼續學習，請家長輸入密碼延長時間 (預設 1234)：</p>
        <div class="flex gap-2 justify-center">
          <input id="unlockTimePinInput" type="password" inputmode="numeric" maxlength="4" placeholder="密碼"
            class="w-28 text-center text-lg font-black py-2 rounded-xl border-2 border-slate-300 focus:border-amber-500 focus:outline-none" />
          <button onclick="unlockExtraTime(15)" class="bg-amber-500 hover:bg-amber-600 text-white font-black px-4 py-2 rounded-xl text-sm">
            +15 分鐘
          </button>
        </div>
        <p id="unlockTimeError" class="text-xs font-bold text-rose-500 hidden">密碼不正確</p>
      </div>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION ==================== -->
  <div id="toastMessage" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-800 text-white px-5 py-3 rounded-2xl shadow-xl font-bold text-sm flex items-center gap-2 border-2 border-slate-600">
    <span id="toastIcon">✨</span>
    <span id="toastText">訊息提示</span>
  </div>

  <script>
    // =========================================================================
    // 1. CONSTANTS: AGES 5-12, HK GRADES (K3-P6+), CHARACTERS & CURRICULUM
    // =========================================================================
    const STORAGE_KEY = 'hk_kids_learning_v2_multicloud';

    const AGE_OPTIONS = [
      { age: 5, grade: 'K3', label: '5歲 (K3)' },
      { age: 6, grade: 'P1', label: '6歲 (P1)' },
      { age: 7, grade: 'P2', label: '7歲 (P2)' },
      { age: 8, grade: 'P3', label: '8歲 (P3)' },
      { age: 9, grade: 'P4', label: '9歲 (P4)' },
      { age: 10, grade: 'P5', label: '10歲 (P5)' },
      { age: 11, grade: 'P6', label: '11歲 (P6)' },
      { age: 12, grade: 'P6', label: '12歲 (P6)' }
    ];

    const GRADE_LADDER = [
      { id: 'K3', label: 'K3', desc: '幼稚園高班' },
      { id: 'P1', label: 'P1', desc: '小學一年級' },
      { id: 'P2', label: 'P2', desc: '小學二年級' },
      { id: 'P3', label: 'P3', desc: '小學三年級' },
      { id: 'P4', label: 'P4', desc: '小學四年級' },
      { id: 'P5', label: 'P5', desc: '小學五年級' },
      { id: 'P6', label: 'P6', desc: '小學六年級' },
      { id: 'P6+', label: 'P6+ 拔尖', desc: '升中預備挑戰' }
    ];

    const CHARACTERS = [
      { id: 'bear', icon: '🐻', name: '太空小熊', gradient: 'from-amber-400 via-orange-400 to-rose-400' },
      { id: 'owl', icon: '🦉', name: '智慧貓頭鷹', gradient: 'from-sky-500 via-blue-500 to-indigo-500' },
      { id: 'dino', icon: '🦖', name: '閃電小恐龍', gradient: 'from-emerald-500 via-teal-500 to-cyan-600' },
      { id: 'unicorn', icon: '🦄', name: '魔法獨角獸', gradient: 'from-pink-500 via-fuchsia-500 to-purple-500' },
      { id: 'robot', icon: '🤖', name: '科學機械人', gradient: 'from-indigo-500 via-blue-600 to-cyan-500' },
      { id: 'dolphin', icon: '🐬', name: '快樂小海豚', gradient: 'from-cyan-400 via-sky-500 to-blue-600' },
      { id: 'panda', icon: '🐼', name: '功夫小熊貓', gradient: 'from-rose-500 via-red-500 to-orange-500' },
      { id: 'fox', icon: '🦊', name: '探險小狐狸', gradient: 'from-orange-500 via-amber-500 to-yellow-500' }
    ];

    const SUBJECTS = {
      chinese: {
        id: 'chinese',
        name: '中文科',
        badgeClass: 'bg-rose-100 text-rose-700',
        topics: ['部首與字形結構', '量詞與詞語辨析', '成語與諺語運用', '修辭手法(比喻/擬人/排比)', '標點符號與重組句子', '文言文基礎與閱讀理解'],
        tips: {
          '部首與字形結構': '觀察中文字的偏旁部首（「氵」與水有關，「扌」與動作有關），並分辨形近字（如「辨、辯、瓣」）。',
          '量詞與詞語辨析': '留意香港日常語境中的準確量詞（如：一「艘」天星小輪、一「則」新聞），並分清近義詞的感情色彩。',
          '成語與諺語運用': '理解成語背後的典故與褒貶義，避免望文生義（例如「畫蛇添足」是貶義詞）。',
          '修辭手法(比喻/擬人/排比)': '明喻常用「像、好像、彷彿」；擬人把事物寫得像人一樣有動作或感情；排比則連用三個或以上結構相似的句子。',
          '標點符號與重組句子': '掌握「因果、轉折、假設、條件」關聯詞（如「雖然⋯⋯但是」、「只要⋯⋯就」），理清句子邏輯。',
          '文言文基礎與閱讀理解': '高小常考文言虛詞與古今異義（如「走」在古文中解作「跑」，「日」解作「太陽」），多讀寓言故事能大幅提升語感。'
        }
      },
      english: {
        id: 'english',
        name: '英文科 English',
        badgeClass: 'bg-sky-100 text-sky-700',
        topics: ['Phonics & Spelling', 'Prepositions (in/on/at/by)', 'Tenses (Present/Past/Perfect)', 'Connectives & Conditionals', 'Passive Voice & Relative Clauses', 'HK Context Reading'],
        tips: {
          'Phonics & Spelling': 'Practise syllable breakdown and silent letters (e.g. knight, island) to boost spelling accuracy.',
          'Prepositions (in/on/at/by)': 'Remember: "in" for months/years/cities (in Hong Kong), "on" for days/dates (on 1st July), "at" for exact clock time (at 7:30 a.m.).',
          'Tenses (Present/Past/Perfect)': 'Check signal words! "Since / for / already / yet" signal Present Perfect (has/have + past participle).',
          'Connectives & Conditionals': 'Use "although" and "but" separately (never together in one English sentence!). For Type 1 Conditionals: If + Present, will + verb.',
          'Passive Voice & Relative Clauses': 'Passive voice uses "be + past participle" (e.g. Victoria Harbour is visited by millions of tourists). Use "who" for people and "which" for things.',
          'HK Context Reading': 'Skim the passage first for the main idea, then scan for keywords to answer inference questions.'
        }
      },
      maths: {
        id: 'maths',
        name: '數學科 Maths',
        badgeClass: 'bg-amber-100 text-amber-800',
        topics: ['四則混合運算', '香港貨幣與時間計算', '周界、面積與體積', '分數與小數運算', '百分數與折扣應用', '簡易代數方程與速率'],
        tips: {
          '四則混合運算': '緊記「先乘除，後加減，有括號先計括號內」的運算次序，善用結合律與分配律簡化計算。',
          '香港貨幣與時間計算': '計算跨時段經過的時間時，可分段先計到整點再加餘下分鐘；計算港元找續要留意元與毫的換算。',
          '周界、面積與體積': '分清周界（長度單位 cm/m）、面積（平方單位 cm²）與體積（立方單位 cm³）。三角形面積緊記要「底 × 高 ÷ 2」！',
          '分數與小數運算': '異分母分數加減要先通分（找最小公倍數 LCM）；分數除法記得「除號變乘號，除數分子分母顛倒」。',
          '百分數與折扣應用': '在香港購物「八折」即原價的 80%（乘 0.8），「七五折」即 75%（乘 0.75）。',
          '簡易代數方程與速率': '解方程時運用天平原理（兩邊同加、同減、同乘、同除）；速率公式：速率 = 距離 ÷ 時間。'
        }
      },
      gs: {
        id: 'gs',
        name: '常識科',
        badgeClass: 'bg-emerald-100 text-emerald-800',
        topics: ['香港地理與社區交通', '天氣氣候與颱風警告', '健康生活與人體奧秘', '環保能源與可持續發展', '香港歷史與基本法常識', '天文太空與物理科學'],
        tips: {
          '香港地理與社區交通': '認識香港島、九龍、新界及離島的地理分佈、主要隧道大橋及地質公園特色。',
          '天氣氣候與颱風警告': '香港屬亞熱帶季風氣候，夏季炎熱多雨，認識熱帶氣旋警告及暴雨警告的安全守則。',
          '健康生活與人體奧秘': '認識消化系統、呼吸系統及循環系統的主要器官功能，建立均衡飲食與運動習慣。',
          '環保能源與可持續發展': '分辨可再生能源（太陽能、風能）與化石燃料，減少碳排放，實踐減廢回收。',
          '香港歷史與基本法常識': '認識《基本法》與「一國兩制」方針、香港特別行政區區旗區徽的象徵意義。',
          '天文太空與物理科學': '認識太陽系八大行星、地球自轉（日夜交替）與公轉（四季變化），以及簡單力學與電路原理。'
        }
      }
    };

    const STICKERS = [
      { id: 'tram', icon: '🚃', name: '香港叮叮車迷', cost: 20, desc: '認識香港百年電車' },
      { id: 'dimsum', icon: '🥟', name: '點心小食神', cost: 30, desc: '飲茶文化小專家' },
      { id: 'math_wiz', icon: '🧮', name: '港元計算王', cost: 45, desc: '買嘢找續無難度' },
      { id: 'eng_star', icon: '🦉', name: '英文小達人', cost: 60, desc: 'English Superstar' },
      { id: 'chi_poet', icon: '🖌️', name: '成語小狀元', cost: 75, desc: '出口成章真厲害' },
      { id: 'ferry', icon: '⛴️', name: '維港航海家', cost: 90, desc: '乘風破浪天星小輪' },
      { id: 'weather', icon: '⛈️', name: '天文台小博士', cost: 110, desc: '天氣風球全知曉' },
      { id: 'peak', icon: '🚠', name: '山頂纜車探險家', cost: 130, desc: '俯瞰維港璀璨夜景' },
      { id: 'geopark', icon: '🪨', name: '地質公園考察員', cost: 150, desc: '認識六角形岩柱奇觀' },
      { id: 'pct_master', icon: '📊', name: '高小數學精英', cost: 180, desc: '分數百分數全精通' },
      { id: 'space_cadet', icon: '🛸', name: '太陽系太空員', cost: 210, desc: '探索宇宙科學奧秘' },
      { id: 'grand_doctor', icon: '👑', name: '全科至尊小博士', cost: 250, desc: '中英數常全科制霸' }
    ];

    // =========================================================================
    // 2. COMPREHENSIVE HK CURRICULUM FALLBACK BANK (K3 through P6+)
    // =========================================================================
    const FALLBACK_BANK = {
      chinese: {
        K3: [
          { topic: '量詞與詞語辨析', q: '請選出正確的量詞：一（   ）蘋果 🍎', options: ['隻', '個', '條', '張'], ans: 1, exp: '蘋果圓圓的，我們會說「一個蘋果」。' },
          { topic: '部首與字形結構', q: '「河」字的部首是什麼？', options: ['氵（三點水）', '口', '木', '亻（單人旁）'], ans: 0, exp: '「河」有水，所以部首是「氵」（三點水）。' },
          { topic: '標點符號與重組句子', q: '早上回到幼稚園見到老師，最有禮貌應該說什麼？', options: ['晚安', '老師早晨', '對不起', '再見'], ans: 1, exp: '在香港，早上見面問好會說「早晨」！' }
        ],
        P1: [
          { topic: '量詞與詞語辨析', q: '維多利亞港上有一（   ）天星小輪正在航行。', options: ['輛', '艘', '匹', '朵'], ans: 1, exp: '船隻的量詞是「艘」，所以是「一艘天星小輪」。' },
          { topic: '標點符號與重組句子', q: '重組句子：(1) 公園裏  (2) 小朋友在  (3) 開心地玩耍。', options: ['(1)(2)(3)', '(2)(1)(3)', '(3)(2)(1)', '(2)(3)(1)'], ans: 1, exp: '正確語序是：「小朋友在公園裏開心地玩耍。」(2)(1)(3)' },
          { topic: '標點符號與重組句子', q: '你今天帶了八達通嗎（   ）', options: ['。', '！', '？', '、'], ans: 2, exp: '這是一句詢問別人的疑問句，句尾應該用問號「？」。' }
        ],
        P2: [
          { topic: '成語與諺語運用', q: '他做事總是（   ），結果把功課都做錯了。', options: ['一心一意', '三心兩意', '十全十美', '五顏六色'], ans: 1, exp: '「三心兩意」形容不專心，符合做錯功課的語境。' },
          { topic: '部首與字形結構', q: '「晴」字共有多少畫？', options: ['10畫', '11畫', '12畫', '13畫'], ans: 2, exp: '「晴」左邊「日」（4畫）加右邊「青」（8畫），共有 12 畫。' },
          { topic: '量詞與詞語辨析', q: '媽媽買了一（   ）新鮮的香蕉和一（   ）白紙。', options: ['串 / 張', '條 / 隻', '張 / 串', '粒 / 本'], ans: 0, exp: '香蕉連在一起稱「一串香蕉」，紙張稱「一張白紙」。' }
        ],
        P3: [
          { topic: '成語與諺語運用', q: '運動會上，健兒們在跑道上（   ），爭取第一名。', options: ['守株待兔', '你追我趕', '畫蛇添足', '亡羊補牢'], ans: 1, exp: '「你追我趕」形容比賽時大家互不相讓、奮力向前的樣子。' },
          { topic: '標點符號與重組句子', q: '香港的美食真多（   ）有蛋撻（   ）菠蘿包和魚蛋（   ）', options: ['， 、 。', '！ ， ？', '。 、 ！', '？ 、 。'], ans: 0, exp: '並列美食之間用頓號「、」，句子完結用句號「。」。' }
        ],
        P4: [
          { topic: '成語與諺語運用', q: '小明平日不溫習，考試前才（   ），結果成績不理想。', options: ['胸有成竹', '臨急抱佛腳', '鐵杵成針', '溫故知新'], ans: 1, exp: '「臨急抱佛腳」比喻平時不準備，到了緊要關頭才慌忙應付。' },
          { topic: '修辭手法(比喻/擬人/排比)', q: '「春風溫柔地撫摸著我的臉龐。」這句運用了什麼修辭手法？', options: ['明喻', '擬人', '反問', '誇張'], ans: 1, exp: '把「春風」寫得像人一樣會「溫柔地撫摸」，這是擬人法。' }
        ],
        P5: [
          { topic: '修辭手法(比喻/擬人/排比)', q: '「讀書使人明智，讀書使人聰慧，讀書使人高尚。」這句運用了什麼修辭手法？', options: ['排比', '擬人', '設問', '借代'], ans: 0, exp: '連用三個「讀書使人⋯⋯」結構相似、語氣一致的句子，加強語勢，是排比法。' },
          { topic: '標點符號與重組句子', q: '選出關聯詞運用最恰當的一句：', options: ['雖然今天下著大雨，所以我們照常上學。', '既然你已經答應了別人，就要信守承諾。', '因為他每天努力練習，但是獲得了冠軍。', '只有努力溫習，才一定不會考得不好。'], ans: 1, exp: '「既然⋯⋯就」表示推論因果關係，語氣通順自然。A項「雖然」應配「但是」；C項應為「所以」。' },
          { topic: '文言文基礎與閱讀理解', q: '文言文《守株待兔》中，「兔走觸株，折頸而死」的「走」字是什麼意思？', options: ['散步', '奔跑', '離開', '跳躍'], ans: 1, exp: '在古漢語中，「走」的意思是「跑」，「行」才是現代的「走」。' }
        ],
        P6: [
          { topic: '文言文基礎與閱讀理解', q: '成語「葉公好龍」中的「好」字讀音及意思是什麼？', options: ['hǎo，美好', 'hào，喜愛', 'hǎo，善良', 'hào，好奇'], ans: 1, exp: '「好」在此處作動詞，讀作「hào」（粵音：耗），解作「喜愛、愛好」。' },
          { topic: '量詞與詞語辨析', q: '「老師的一番話令我＿＿＿，終於明白了解題的關鍵。」橫線上應填哪個成語？', options: ['茅塞頓開', '杞人憂天', '掩耳盜鈴', '杯弓蛇影'], ans: 0, exp: '「茅塞頓開」形容原來心裏有疑惑，聽了指點後忽然明白過來。' },
          { topic: '修辭手法(比喻/擬人/排比)', q: '「難道我們不應該珍惜香港得來不易的繁榮嗎？」這句屬於哪種問句？', options: ['疑問句', '設問句（自問自答）', '反問句（明知故問）', '祈使句'], ans: 2, exp: '答案已包含在問句之中（意思即「我們應該珍惜」），用疑問語氣加強肯定，是反問句。' }
        ],
        'P6+': [
          { topic: '文言文基礎與閱讀理解', q: '古文《學弈》中「思援弓繳而射之」的「援」字解作什麼？', options: ['援助', '拉、引', '攀爬', '緩慢'], ans: 1, exp: '「援弓」即「拉弓」，指心裏想著拉開弓箭去射天鵝，形容學習不專心。' }
        ]
      },
      english: {
        K3: [
          { topic: 'HK Context Reading', q: 'Which animal says "Meow" and likes fish? 🐱', options: ['A dog', 'A cat', 'A duck', 'A pig'], ans: 1, exp: 'A cat (貓咪) says "Meow"!' },
          { topic: 'Phonics & Spelling', q: 'What is the first letter of "Apple"? 🍎', options: ['B', 'C', 'A', 'D'], ans: 2, exp: 'Apple starts with the letter "A" (/æ/).' }
        ],
        P1: [
          { topic: 'Prepositions (in/on/at/by)', q: 'The school bag is _____ the chair.', options: ['in', 'on', 'under', 'at'], ans: 1, exp: 'When something rests on top of a surface, we use "on" (on the chair).' },
          { topic: 'HK Context Reading', q: 'We take the _____ to cross Victoria Harbour from Tsim Sha Tsui to Central.', options: ['Star Ferry', 'School bus', 'Bicycle', 'Taxi'], ans: 0, exp: 'The Star Ferry (天星小輪) crosses Victoria Harbour!' }
        ],
        P2: [
          { topic: 'Tenses (Present/Past/Perfect)', q: 'Look! The birds _____ in the sky now.', options: ['fly', 'flies', 'are flying', 'flew'], ans: 2, exp: '"Look!" and "now" signal Present Continuous Tense: "are flying".' },
          { topic: 'Prepositions (in/on/at/by)', q: 'My birthday is _____ October.', options: ['at', 'on', 'in', 'to'], ans: 2, exp: 'We always use "in" before months (in October).' }
        ],
        P3: [
          { topic: 'Tenses (Present/Past/Perfect)', q: 'Yesterday, Siu Ming _____ to Ocean Park with his family.', options: ['go', 'goes', 'went', 'going'], ans: 2, exp: '"Yesterday" shows Past Tense. The past tense of "go" is "went".' },
          { topic: 'HK Context Reading', q: '"Amy always brings her reusable water bottle to school." Why does Amy do this?', options: ['She hates water', 'She wants to protect the environment', 'She lost her money', 'She likes juice'], ans: 1, exp: 'Using a reusable bottle reduces plastic waste and protects the environment!' }
        ],
        P4: [
          { topic: 'Connectives & Conditionals', q: 'If it _____ tomorrow, we will stay at home and read books.', options: ['rain', 'rains', 'rained', 'will rain'], ans: 1, exp: 'In a Type 1 conditional sentence ("If + present tense, will + verb"), we use "rains" for "it".' },
          { topic: 'Prepositions (in/on/at/by)', q: 'The Dragon Boat Festival is usually _____ May or June.', options: ['on', 'at', 'in', 'by'], ans: 2, exp: 'We use "in" for months of the year.' }
        ],
        P5: [
          { topic: 'Tenses (Present/Past/Perfect)', q: 'Mrs. Wong _____ English at our primary school in Kowloon for ten years.', options: ['teaches', 'has taught', 'taught', 'is teaching'], ans: 1, exp: '"For ten years" (up to now) requires the Present Perfect Tense: "has taught".' },
          { topic: 'Connectives & Conditionals', q: '_____ the typhoon signal No. 8 was hoisted, all schools in Hong Kong were closed.', options: ['Although', 'Since', 'Unless', 'However'], ans: 1, exp: '"Since" here means "because", showing the cause-and-effect relationship.' },
          { topic: 'Passive Voice & Relative Clauses', q: 'The boy _____ won the Hong Kong Youth Science Competition is my classmate.', options: ['which', 'who', 'whose', 'whom'], ans: 1, exp: 'We use the relative pronoun "who" to refer to a person ("The boy").' }
        ],
        P6: [
          { topic: 'Passive Voice & Relative Clauses', q: 'Every year, millions of mooncakes _____ during the Mid-Autumn Festival in Hong Kong.', options: ['eat', 'are eaten', 'ate', 'have eaten'], ans: 1, exp: 'Mooncakes cannot eat by themselves! We use Simple Present Passive Voice: "are eaten".' },
          { topic: 'Connectives & Conditionals', q: 'If I _____ a bird, I would fly high above Victoria Peak.', options: ['am', 'was', 'were', 'will be'], ans: 2, exp: 'In a Type 2 conditional sentence (an imaginary/unreal situation), we use "were" after "If I".' },
          { topic: 'Prepositions (in/on/at/by)', q: 'We should not look down _____ people who do manual jobs; every worker contributes to society.', options: ['up', 'on', 'for', 'after'], ans: 1, exp: 'The phrasal verb "look down on" means to think someone is less important.' }
        ],
        'P6+': [
          { topic: 'Tenses (Present/Past/Perfect)', q: 'By the time we arrived at the Kai Tak Cruise Terminal, the ship _____ already _____.', options: ['has / left', 'had / left', 'was / leaving', 'will / leave'], ans: 1, exp: 'An action completed before another past action ("arrived") uses the Past Perfect Tense: "had left".' }
        ]
      },
      maths: {
        K3: [
          { topic: '四則混合運算', q: '盤子裏有 4 粒燒賣，媽媽再夾給你 3 粒，現在共有多少粒燒賣？', options: ['6 粒', '7 粒', '8 粒', '5 粒'], ans: 1, exp: '4 + 3 = 7，現在共有 7 粒燒賣！' },
          { topic: '周界、面積與體積', q: '八達通卡是什麼形狀的？', options: ['圓形', '三角形', '長方形', '星形'], ans: 2, exp: '八達通卡有四條邊和四個直角，對邊相等，是長方形。' }
        ],
        P1: [
          { topic: '香港貨幣與時間計算', q: '小明有 1 個 $5 硬幣和 2 個 $2 硬幣，他一共有多少元？', options: ['$7', '$8', '$9', '$10'], ans: 2, exp: '$5 + $2 + $2 = $9，一共有 9 元。' },
          { topic: '香港貨幣與時間計算', q: '鐘面上，短針指著 8，長針指著 12，現在是幾時？', options: ['12時正', '8時正', '8時半', '6時正'], ans: 1, exp: '長針指著 12 代表整點，短針指著 8，所以是 8 時正。' }
        ],
        P2: [
          { topic: '四則混合運算', q: '每盒蛋撻有 6 個，爸爸買了 4 盒，一共有蛋撻多少個？', options: ['10 個', '20 個', '24 個', '18 個'], ans: 2, exp: '6 × 4 = 24，一共有 24 個蛋撻。' },
          { topic: '香港貨幣與時間計算', q: '一本故事書售 $38，小華付了一張 $50 紙幣，應找回多少元？', options: ['$12', '$22', '$18', '$8'], ans: 0, exp: '$50 - $38 = $12，應找回 12 元。' }
        ],
        P3: [
          { topic: '香港貨幣與時間計算', q: '港鐵列車在上午 9 時 15 分開出，25 分鐘後到達中環站，到達時間是？', options: ['上午 9 時 30 分', '上午 9 時 40 分', '上午 9 時 50 分', '上午 10 時 00 分'], ans: 1, exp: '15 分 + 25 分 = 40 分，所以到達時間是上午 9 時 40 分。' },
          { topic: '四則混合運算', q: '把 42 粒魚蛋平均分給 6 位同學，每位同學分得多少粒？', options: ['6 粒', '7 粒', '8 粒', '9 粒'], ans: 1, exp: '42 ÷ 6 = 7，每位同學分得 7 粒魚蛋。' }
        ],
        P4: [
          { topic: '周界、面積與體積', q: '一個正方形的邊長是 7 厘米，它的周界是多少厘米？', options: ['14 厘米', '21 厘米', '28 厘米', '49 厘米'], ans: 2, exp: '正方形有 4 條相等的邊，周界 = 7 × 4 = 28 厘米。' },
          { topic: '四則混合運算', q: '文具店每支原子筆售 $8，買 3 送 1。陳老師想得到 8 支原子筆，最少要付多少元？', options: ['$64', '$48', '$56', '$32'], ans: 1, exp: '買 3 送 1 即付 3 支錢得 4 支；要得 8 支只需付 6 支的錢：6 × $8 = $48。' }
        ],
        P5: [
          { topic: '分數與小數運算', q: '計算：2/3 + 1/6 = ？', options: ['3/9', '5/6', '1/2', '3/6'], ans: 1, exp: '通分母為 6：2/3 = 4/6，4/6 + 1/6 = 5/6。' },
          { topic: '周界、面積與體積', q: '一個平行四邊形的底是 12 厘米，高是 5 厘米，它的面積是多少平方厘米？', options: ['17 cm²', '34 cm²', '60 cm²', '30 cm²'], ans: 2, exp: '平行四邊形面積 = 底 × 高 = 12 × 5 = 60 平方厘米。' },
          { topic: '簡易代數方程與速率', q: '解方程：3y + 5 = 20，y 等於多少？', options: ['3', '5', '15', '25'], ans: 1, exp: '3y = 20 - 5 = 15，所以 y = 15 ÷ 3 = 5。' }
        ],
        P6: [
          { topic: '百分數與折扣應用', q: '一雙運動鞋原價 $400，現以「七五折」出售，售價是多少元？', options: ['$300', '$325', '$100', '$375'], ans: 0, exp: '七五折即原價的 75%：$400 × 75% = $400 × 0.75 = $300。' },
          { topic: '簡易代數方程與速率', q: '一輛巴士以平均速率 60 公里/小時行駛，2.5 小時共行駛了多少公里？', options: ['120 公里', '150 公里', '180 公里', '24 公里'], ans: 1, exp: '距離 = 速率 × 時間 = 60 × 2.5 = 150 公里。' },
          { topic: '周界、面積與體積', q: '一個長方體水箱長 50 cm、闊 20 cm、高 30 cm，它的容量是多少升 (L)？', options: ['3 升', '30 升', '300 升', '3000 升'], ans: 1, exp: '體積 = 50 × 20 × 30 = 30,000 cm³。因為 1000 cm³ = 1 升，所以容量是 30 升。' }
        ],
        'P6+': [
          { topic: '百分數與折扣應用', q: '某商品先加價 20%，其後再減價 20%，最終售價與原價相比有什麼變化？', options: ['與原價相同', '比原價便宜了 4%', '比原價貴了 4%', '比原價便宜了 2%'], ans: 1, exp: '設原價為 100：加價 20% 後為 120；再減價 20% 即 120 × 0.8 = 96，比原價 100 便宜了 4%！' }
        ]
      },
      gs: {
        K3: [
          { topic: '健康生活與人體奧秘', q: '過馬路時，看到行人過路燈亮起什麼顏色才可以安全走過斑馬線？', options: ['紅色人像', '綠色人像', '黃色燈', '熄滅的燈'], ans: 1, exp: '「紅燈停，綠燈行」，看到綠色人像才可安全過馬路。' },
          { topic: '香港地理與社區交通', q: '香港特別行政區的區花是什麼？', options: ['玫瑰花', '向日葵', '洋紫荊', '鬱金香'], ans: 2, exp: '香港的區花是紫紅色的「洋紫荊」（Bauhinia）。' }
        ],
        P1: [
          { topic: '香港地理與社區交通', q: '下列哪一種交通工具主要在香港島北岸行走，並發出「叮叮」的聲響？', options: ['輕鐵', '電車', '天星小輪', '山頂纜車'], ans: 1, exp: '香港電車歷史悠久，行駛時會發出「叮叮」聲，所以又稱「叮叮車」。' },
          { topic: '環保能源與可持續發展', q: '喝完的鋁罐汽水應該放進哪種顏色的回收箱？', options: ['藍色', '黃色', '啡色', '綠色'], ans: 1, exp: '口訣：「藍廢紙、黃鋁罐、啡膠樽」，鋁罐應放進黃色回收箱！' }
        ],
        P2: [
          { topic: '天氣氣候與颱風警告', q: '當香港天文台發出幾號熱帶氣旋警告信號時，所有小學及幼稚園通常會停課？', options: ['1號戒備信號', '3號強風信號', '8號烈風或暴風信號', '黃色暴雨警告'], ans: 2, exp: '發出 8 號烈風或暴風信號（8號風球）時，全港學校停課，大家應留在安全室內。' },
          { topic: '健康生活與人體奧秘', q: '在「健康飲食金字塔」中，我們應該吃最多的是哪一類食物？', options: ['油、鹽、糖類', '穀物類（如飯、粉麵、麵包）', '肉類', '奶類'], ans: 1, exp: '穀物類位於金字塔最底層，為身體提供主要能量，應該吃最多。' }
        ],
        P3: [
          { topic: '香港地理與社區交通', q: '下列哪一個地點位於「九龍區」？', options: ['銅鑼灣', '尖沙咀', '沙田', '中環'], ans: 1, exp: '尖沙咀位於九龍半島南端；銅鑼灣與中環在香港島，沙田在新界。' },
          { topic: '環保能源與可持續發展', q: '下列哪一種動物是香港大嶼山海域常見的受保護海洋哺乳類動物？', options: ['北極熊', '中華白海豚', '企鵝', '袋鼠'], ans: 1, exp: '中華白海豚主要棲息在香港大嶼山一帶的珠江口水域。' }
        ],
        P4: [
          { topic: '天文太空與物理科學', q: '純水在標準大氣壓下，攝氏多少度會沸騰變成水蒸氣？', options: ['0°C', '50°C', '100°C', '37°C'], ans: 2, exp: '純水在 0°C 結冰，在 100°C 沸騰並蒸發成水蒸氣。' },
          { topic: '香港地理與社區交通', q: '連接香港、珠海和澳門的大型跨海通道叫什麼名字？', options: ['青馬大橋', '港珠澳大橋', '汀九橋', '紅磡海底隧道'], ans: 1, exp: '「港珠澳大橋」全長約 55 公里，連接香港大嶼山、澳門和珠海。' }
        ],
        P5: [
          { topic: '健康生活與人體奧秘', q: '人體血液循環系統中，負責把血液泵送到全身各部分的主要器官是什麼？', options: ['肺部', '心臟', '肝臟', '胃部'], ans: 1, exp: '心臟就像一個強有力的水泵，日夜不停地跳動，推動血液在血管中循環流動。' },
          { topic: '天文太空與物理科學', q: '地球自轉一圈大約需要多長時間，並形成什麼自然現象？', options: ['24小時，形成日夜交替', '365天，形成四季變化', '30天，形成月相盈虧', '12小時，形成潮汐'], ans: 0, exp: '地球自西向東自轉一圈約需 24 小時（一天），造成晝夜（日夜）交替。' },
          { topic: '香港歷史與基本法常識', q: '香港特別行政區區旗上的洋紫荊花共有多少塊花瓣？每塊花瓣上都有什麼圖案？', options: ['5塊花瓣，各有1顆五角星', '6塊花瓣，各有1個圓點', '5塊花瓣，沒有任何圖案', '4塊花瓣，各有1顆五角星'], ans: 0, exp: '區旗上有 5 塊白色洋紫荊花瓣，每塊花瓣中央各有一顆紅色五角星及花蕊。' }
        ],
        P6: [
          { topic: '環保能源與可持續發展', q: '下列哪一種屬於「可再生能源」，使用時不會產生溫室氣體？', options: ['天然氣', '煤炭', '太陽能與風能', '石油'], ans: 2, exp: '太陽能和風能取之不盡且清潔環保，屬於可再生能源；煤、石油和天然氣則屬化石燃料。' },
          { topic: '天文太空與物理科學', q: '在太陽系八大行星中，體積最大的是哪一顆行星？', options: ['地球', '火星', '木星', '水星'], ans: 2, exp: '木星（Jupiter）是太陽系中體積和質量都最大的氣態巨行星。' },
          { topic: '香港歷史與基本法常識', q: '《香港特別行政區基本法》規定，香港特別行政區實行什麼制度，保持原有的資本主義制度和生活方式？', options: ['一國兩制', '聯邦制', '單一市場制', '議會制'], ans: 0, exp: '根據《基本法》，國家對香港實行「一國兩制」、「港人治港」、高度自治的方針。' }
        ],
        'P6+': [
          { topic: '天文太空與物理科學', q: '我們在晴朗的夜晚看到天上的星星一閃一閃，主要是因為什麼物理現象？', options: ['星星自己忽明忽暗', '星光穿過地球大氣層時發生折射', '太空船遮擋了星光', '月亮反射的光線干擾'], ans: 1, exp: '地球大氣層空氣密度不均且不斷流動，星光穿過時發生多次折射，使我們看到星星「眨眼」。' }
        ]
      }
    };

    // =========================================================================
    // 3. MULTI-CHILD STATE & FIREBASE CLOUD SYNC ENGINE
    // =========================================================================
    function createChildProfile(name, age, avatarId) {
      const ageObj = AGE_OPTIONS.find(a => a.age === age) || AGE_OPTIONS[1];
      return {
        id: 'child_' + Date.now() + '_' + Math.floor(Math.random() * 1000),
        name: name || '小博士',
        age: ageObj.age,
        baseGrade: ageObj.grade,
        adaptiveGrade: ageObj.grade, // Can exceed baseGrade when performing well!
        avatar: avatarId || 'bear',
        stars: 25,
        totalStarsEarned: 25,
        xp: 0,
        bestStreak: 0,
        recentResults: [], // Rolling window of last 8 answers (1=correct, 0=wrong) for adaptive scaling
        unlockedStickers: ['tram'],
        redeemedVouchers: [],
        stats: {
          chinese: { correct: 0, total: 0, topicWrong: {} },
          english: { correct: 0, total: 0, topicWrong: {} },
          maths: { correct: 0, total: 0, topicWrong: {} },
          gs: { correct: 0, total: 0, topicWrong: {} }
        }
      };
    }

    let appState = {
      activeProfileId: null,
      profiles: [],
      soundEnabled: true,
      parentPin: '1234',
      dailyLimitMinutes: 20,
      remainingSeconds: 20 * 60,
      lastActiveDate: new Date().toDateString(),
      parentRewards: [
        { id: 'r1', title: '看卡通片 / 玩遊戲 20 分鐘 🎮', cost: 30 },
        { id: 'r2', title: '去公園放電玩耍 30 分鐘 🛝', cost: 50 },
        { id: 'r3', title: '自選一本新圖書或文具 📚', cost: 100 },
        { id: 'r4', title: '週末自選晚餐餐廳 🍕', cost: 160 }
      ],
      firebase: {
        enabled: false,
        databaseURL: '',
        familyCode: ''
      },
      updatedAt: Date.now()
    };

    let quizSession = {
      subject: 'chinese', // 'chinese' | 'english' | 'maths' | 'gs' | 'mixed'
      questions: [],
      currentIndex: 0,
      roundCorrect: 0,
      roundStars: 0,
      streak: 0,
      answered: false,
      isAI: true
    };

    function getActiveProfile() {
      let p = appState.profiles.find(item => item.id === appState.activeProfileId);
      if (!p) {
        if (appState.profiles.length === 0) {
          p = createChildProfile('小博士', 6, 'bear');
          appState.profiles.push(p);
        } else {
          p = appState.profiles[0];
        }
        appState.activeProfileId = p.id;
      }
      return p;
    }

    function loadAppState() {
      let isFirstTime = false;
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          appState = { ...appState, ...parsed };
          const today = new Date().toDateString();
          if (appState.lastActiveDate !== today) {
            appState.lastActiveDate = today;
            appState.remainingSeconds = appState.dailyLimitMinutes * 60;
          }
        } else {
          isFirstTime = true;
          const defaultChild = createChildProfile('小博士', 6, 'bear');
          appState.profiles = [defaultChild];
          appState.activeProfileId = defaultChild.id;
        }
      } catch (e) {
        isFirstTime = true;
      }
      return isFirstTime;
    }

    let cloudSyncDebounce = null;
    function saveAppState(triggerCloud = true) {
      appState.updatedAt = Date.now();
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        console.warn('LocalStorage save failed:', e);
      }

      if (triggerCloud && appState.firebase?.enabled && appState.firebase?.databaseURL && appState.firebase?.familyCode) {
        clearTimeout(cloudSyncDebounce);
        cloudSyncDebounce = setTimeout(() => {
          pushToFirebaseCloud(true);
        }, 1200);
      }
    }

    // Parse either raw Firebase Realtime Database URL or full Firebase Config JSON
    function parseFirebaseURL(rawInput) {
      const trimmed = rawInput.trim();
      if (!trimmed) return '';
      if (trimmed.startsWith('http://') || trimmed.startsWith('https://')) {
        return trimmed.replace(/\/+$/, '');
      }
      // Try extracting databaseURL from pasted JSON or JS object snippet
      const urlMatch = trimmed.match(/https:\/\/[a-zA-Z0-9.-]+firebaseio\.com|https:\/\/[a-zA-Z0-9.-]+firebasedatabase\.app/);
      if (urlMatch) {
        return urlMatch[0].replace(/\/+$/, '');
      }
      return '';
    }

    function sanitizeFamilyCode(code) {
      return code.trim().toLowerCase().replace(/[^a-z0-9_-]/g, '_');
    }

    async function pushToFirebaseCloud(silent = false) {
      const dbUrl = appState.firebase.databaseURL;
      const famCode = sanitizeFamilyCode(appState.firebase.familyCode);
      if (!dbUrl || !famCode) return false;

      updateCloudBadge('syncing');
      try {
        const endpoint = `${dbUrl}/hk_kids_learning/${famCode}.json`;
        const res = await fetch(endpoint, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(appState)
        });
        if (!res.ok) throw new Error('HTTP ' + res.status);
        updateCloudBadge('synced');
        if (!silent) showToast('已成功將所有進度同步至 Firebase 雲端！', '☁️');
        return true;
      } catch (err) {
        updateCloudBadge('error');
        if (!silent) showToast('雲端同步失敗，請檢查 Firebase Database URL 或規則權限', '⚠️');
        return false;
      }
    }

    async function pullFromFirebaseCloud() {
      const rawUrl = document.getElementById('firebaseConfigInput').value;
      const rawCode = document.getElementById('familySyncCodeInput').value;
      const dbUrl = parseFirebaseURL(rawUrl) || appState.firebase.databaseURL;
      const famCode = sanitizeFamilyCode(rawCode || appState.firebase.familyCode);

      if (!dbUrl || !famCode) {
        showToast('請先填寫 Firebase 網址和家庭同步碼', '⚠️');
        return;
      }

      updateCloudBadge('syncing');
      try {
        const endpoint = `${dbUrl}/hk_kids_learning/${famCode}.json`;
        const res = await fetch(endpoint);
        if (!res.ok) throw new Error('HTTP ' + res.status);
        const cloudData = await res.json();
        if (cloudData && Array.isArray(cloudData.profiles) && cloudData.profiles.length > 0) {
          appState = {
            ...appState,
            ...cloudData,
            firebase: { enabled: true, databaseURL: dbUrl, familyCode: famCode }
          };
          saveAppState(false);
          updateCloudBadge('synced');
          renderAllViews();
          showToast('已成功從雲端還原家庭學習進度！', '⬇️');
        } else {
          showToast('雲端上暫無此家庭代碼的紀錄，已為你建立新紀錄！', 'ℹ️');
          appState.firebase = { enabled: true, databaseURL: dbUrl, familyCode: famCode };
          await pushToFirebaseCloud(false);
        }
      } catch (err) {
        updateCloudBadge('error');
        showToast('無法讀取雲端資料，請確認網址與 Firebase 權限設定', '⚠️');
      }
    }

    async function connectAndSyncFirebase() {
      const rawUrl = document.getElementById('firebaseConfigInput').value;
      const rawCode = document.getElementById('familySyncCodeInput').value;
      const dbUrl = parseFirebaseURL(rawUrl);
      const famCode = sanitizeFamilyCode(rawCode);

      if (!dbUrl) {
        showToast('請輸入有效的 Firebase Realtime Database 網址 (https://...firebasedatabase.app)', '⚠️');
        return;
      }
      if (!famCode || famCode.length < 3) {
        showToast('請輸入至少 3 個英數字元的家庭專屬同步碼', '⚠️');
        return;
      }

      appState.firebase = {
        enabled: true,
        databaseURL: dbUrl,
        familyCode: famCode
      };
      saveAppState(false);
      await pushToFirebaseCloud(false);
    }

    function updateCloudBadge(status) {
      const headerDot = document.getElementById('cloudStatusDot');
      const panelBadge = document.getElementById('firebaseSyncBadge');
      if (status === 'synced' || (status === 'init' && appState.firebase?.enabled)) {
        headerDot.textContent = '☁️ 已雲端同步';
        headerDot.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 border border-emerald-300';
        if (panelBadge) {
          panelBadge.textContent = `✅ 已連接 (${appState.firebase.familyCode})`;
          panelBadge.className = 'text-[11px] font-black px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800 border border-emerald-300';
        }
      } else if (status === 'syncing') {
        headerDot.textContent = '🔄 同步中...';
        headerDot.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-sky-100 text-sky-700 border border-sky-300';
      } else if (status === 'error') {
        headerDot.textContent = '⚠️ 雲端離線';
        headerDot.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700 border border-rose-300';
      } else {
        headerDot.textContent = '💾 本機儲存';
        headerDot.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-500 border border-slate-200';
      }
    }

    function exportBackupJSON() {
      const dataStr = 'data:text/json;charset=utf-8,' + encodeURIComponent(JSON.stringify(appState, null, 2));
      const dl = document.createElement('a');
      dl.setAttribute('href', dataStr);
      dl.setAttribute('download', `hk_kids_learning_backup_${new Date().toISOString().slice(0, 10)}.json`);
      document.body.appendChild(dl);
      dl.click();
      dl.remove();
      showToast('已下載 JSON 學習進度備份檔！', '📤');
    }

    function importBackupJSON(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const imported = JSON.parse(e.target.result);
          if (imported && Array.isArray(imported.profiles)) {
            appState = { ...appState, ...imported };
            saveAppState(true);
            renderAllViews();
            showToast('成功匯入學習進度備份！', '📥');
          } else {
            showToast('備份檔案格式不正確', '⚠️');
          }
        } catch (err) {
          showToast('讀取備份檔案失敗', '⚠️');
        }
      };
      reader.readAsText(file);
    }

    // =========================================================================
    // 4. SOUND EFFECTS & TOASTS
    // =========================================================================
    let audioCtx = null;
    function playSound(type) {
      if (!appState.soundEnabled) return;
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === 'suspended') audioCtx.resume();
        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);

        if (type === 'click') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(520, now);
          osc.frequency.exponentialRampToValueAtTime(680, now + 0.08);
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.08);
          osc.start(now);
          osc.stop(now + 0.09);
        } else if (type === 'correct') {
          [523.25, 659.25, 783.99, 1046.50].forEach((freq, idx) => {
            const o = audioCtx.createOscillator();
            const g = audioCtx.createGain();
            o.type = 'triangle';
            o.frequency.setValueAtTime(freq, now + idx * 0.07);
            g.gain.setValueAtTime(0.18, now + idx * 0.07);
            g.gain.exponentialRampToValueAtTime(0.01, now + idx * 0.07 + 0.25);
            o.connect(g);
            g.connect(audioCtx.destination);
            o.start(now + idx * 0.07);
            o.stop(now + idx * 0.07 + 0.26);
          });
        } else if (type === 'wrong') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(240, now);
          osc.frequency.linearRampToValueAtTime(170, now + 0.28);
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.01, now + 0.28);
          osc.start(now);
          osc.stop(now + 0.3);
        } else if (type === 'reward' || type === 'levelup') {
          [587.33, 739.99, 880, 1174.66, 1318.5].forEach((freq, idx) => {
            const o = audioCtx.createOscillator();
            const g = audioCtx.createGain();
            o.type = 'sine';
            o.frequency.setValueAtTime(freq, now + idx * 0.08);
            g.gain.setValueAtTime(0.2, now + idx * 0.08);
            g.gain.exponentialRampToValueAtTime(0.01, now + idx * 0.08 + 0.32);
            o.connect(g);
            g.connect(audioCtx.destination);
            o.start(now + idx * 0.08);
            o.stop(now + idx * 0.08 + 0.34);
          });
        }
      } catch (e) {}
    }

    function toggleSound() {
      appState.soundEnabled = !appState.soundEnabled;
      saveAppState(false);
      updateHeaderUI();
      showToast(appState.soundEnabled ? '🔊 音效已開啟' : '🔇 音效已靜音');
    }

    function showToast(text, icon = '✨') {
      const toast = document.getElementById('toastMessage');
      document.getElementById('toastIcon').textContent = icon;
      document.getElementById('toastText').textContent = text;
      toast.classList.remove('hidden');
      toast.classList.add('animate-pop');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 3000);
    }

    // =========================================================================
    // 5. ADAPTIVE DIFFICULTY ENGINE (LEVEL EXCEEDS AGE AUTOMATICALLY)
    // =========================================================================
    function getGradeIndex(gradeId) {
      const idx = GRADE_LADDER.findIndex(g => g.id === gradeId);
      return idx >= 0 ? idx : 1;
    }

    function evaluateAdaptiveDifficulty(profile, isCorrect) {
      profile.recentResults = profile.recentResults || [];
      profile.recentResults.push(isCorrect ? 1 : 0);
      if (profile.recentResults.length > 6) {
        profile.recentResults.shift();
      }

      const currentIdx = getGradeIndex(profile.adaptiveGrade);
      const baseIdx = getGradeIndex(profile.baseGrade);

      // Level Up check: If 4+ streak OR >= 83% accuracy across last 6 questions
      const sumRecent = profile.recentResults.reduce((a, b) => a + b, 0);
      if ((quizSession.streak >= 4 || (profile.recentResults.length >= 6 && sumRecent >= 5)) && currentIdx < GRADE_LADDER.length - 1) {
        const nextGrade = GRADE_LADDER[currentIdx + 1];
        profile.adaptiveGrade = nextGrade.id;
        profile.recentResults = []; // Reset window for new tier
        playSound('levelup');

        const banner = document.getElementById('adaptiveLevelUpBanner');
        const text = document.getElementById('adaptiveLevelUpText');
        const exceedsAge = (currentIdx + 1) > baseIdx;
        text.textContent = exceedsAge
          ? `太厲害了 ${profile.name}！你的表現超越 ${profile.age} 歲同齡水平，自動升級挑戰【${nextGrade.label} ${nextGrade.desc}】題目！`
          : `表現出色！自動提升至【${nextGrade.label} ${nextGrade.desc}】難度！`;
        banner.classList.remove('hidden');
        return true;
      }

      // Gentle Level Down check: If 4 wrong answers out of last 5 AND above K3
      if (profile.recentResults.length >= 5 && sumRecent <= 1 && currentIdx > 0) {
        const prevGrade = GRADE_LADDER[currentIdx - 1];
        profile.adaptiveGrade = prevGrade.id;
        profile.recentResults = [];
        showToast(`已貼心為你調整至 ${prevGrade.label} 難度，穩打穩紮繼續加油！`, '💪');
      }
      return false;
    }

    function resetAdaptiveToAge() {
      playSound('click');
      const profile = getActiveProfile();
      profile.adaptiveGrade = profile.baseGrade;
      profile.recentResults = [];
      saveAppState();
      renderHome();
      showToast(`已重設為 ${profile.age} 歲對應年級 (${profile.baseGrade}) 難度`, '🎯');
    }

    // =========================================================================
    // 6. CHILD PROFILE ONBOARDING & SIBLING SWITCHER
    // =========================================================================
    let editingProfileId = null;
    let draftAge = 6;
    let draftAvatar = 'bear';

    function openProfileModal(isInitialSetup = false) {
      playSound('click');
      const modal = document.getElementById('profileModal');
      modal.classList.remove('hidden');

      const active = getActiveProfile();
      editingProfileId = active.id;
      draftAge = active.age;
      draftAvatar = active.avatar;

      document.getElementById('profileNameInput').value = isInitialSetup && active.name === '小博士' ? '' : active.name;
      document.getElementById('profileFormHeading').textContent = `✏️ 編輯「${active.name}」的檔案`;
      document.getElementById('deleteProfileBtn').classList.toggle('hidden', appState.profiles.length <= 1);

      renderProfileSwitcherList();
      renderProfileAgeGrid();
      renderProfileAvatarGrid();
    }

    function closeProfileModal() {
      document.getElementById('profileModal').classList.add('hidden');
    }

    function prepareNewProfileForm() {
      playSound('click');
      editingProfileId = null;
      draftAge = 7;
      draftAvatar = 'owl';
      document.getElementById('profileNameInput').value = '';
      document.getElementById('profileFormHeading').textContent = '➕ 建立新的小朋友檔案';
      document.getElementById('deleteProfileBtn').classList.add('hidden');
      renderProfileAgeGrid();
      renderProfileAvatarGrid();
    }

    function switchActiveProfile(profileId) {
      playSound('click');
      appState.activeProfileId = profileId;
      saveAppState();
      renderAllViews();
      openProfileModal(false);
      const p = getActiveProfile();
      showToast(`已切換至 ${p.name} (${p.age}歲 • ${p.adaptiveGrade}) 的學習檔案！`, '👋');
    }

    function renderProfileSwitcherList() {
      const container = document.getElementById('profileSwitcherList');
      container.innerHTML = appState.profiles.map(p => {
        const charObj = CHARACTERS.find(c => c.id === p.avatar) || CHARACTERS[0];
        const isSelected = p.id === appState.activeProfileId;
        return `
          <button onclick="switchActiveProfile('${p.id}')"
            class="shrink-0 flex items-center gap-2 px-3 py-2 rounded-2xl border-2 transition ${
              isSelected ? 'bg-amber-100 border-amber-500 shadow-2xs' : 'bg-white border-slate-200 hover:bg-slate-50'
            }">
            <span class="text-2xl">${charObj.icon}</span>
            <div class="text-left">
              <div class="text-xs font-black text-slate-800">${p.name}</div>
              <div class="text-[10px] font-bold text-slate-500">${p.age}歲 • ${p.adaptiveGrade}</div>
            </div>
          </button>
        `;
      }).join('');
    }

    function renderProfileAgeGrid() {
      const container = document.getElementById('profileAgeGrid');
      container.innerHTML = AGE_OPTIONS.map(opt => {
        const active = draftAge === opt.age;
        return `
          <button type="button" onclick="selectDraftAge(${opt.age})"
            class="py-2 px-2 rounded-xl border-2 text-center transition ${
              active ? 'bg-amber-500 text-white border-amber-600 font-black shadow-xs' : 'bg-white hover:bg-amber-100 text-slate-700 border-slate-200 font-bold'
            }">
            <div class="text-xs sm:text-sm">${opt.age} 歲</div>
            <div class="text-[10px] ${active ? 'text-amber-100' : 'text-slate-400'}">對應 ${opt.grade}</div>
          </button>
        `;
      }).join('');
    }

    function selectDraftAge(age) {
      playSound('click');
      draftAge = age;
      renderProfileAgeGrid();
    }

    function renderProfileAvatarGrid() {
      const container = document.getElementById('profileAvatarGrid');
      container.innerHTML = CHARACTERS.map(c => {
        const active = draftAvatar === c.id;
        return `
          <button type="button" onclick="selectDraftAvatar('${c.id}')"
            class="p-2.5 rounded-2xl border-2 text-center transition flex flex-col items-center gap-1 ${
              active ? 'bg-amber-100 border-amber-500 scale-105 shadow-xs' : 'bg-white hover:bg-slate-50 border-slate-200'
            }">
            <span class="text-3xl">${c.icon}</span>
            <span class="text-[11px] font-black text-slate-700">${c.name}</span>
          </button>
        `;
      }).join('');
    }

    function selectDraftAvatar(avatarId) {
      playSound('click');
      draftAvatar = avatarId;
      renderProfileAvatarGrid();
    }

    function saveProfileForm() {
      const rawName = document.getElementById('profileNameInput').value.trim();
      const name = rawName || '小博士';
      const ageObj = AGE_OPTIONS.find(a => a.age === draftAge) || AGE_OPTIONS[1];

      if (editingProfileId) {
        const existing = appState.profiles.find(p => p.id === editingProfileId);
        if (existing) {
          existing.name = name;
          const ageChanged = existing.age !== ageObj.age;
          existing.age = ageObj.age;
          existing.baseGrade = ageObj.grade;
          if (ageChanged) {
            existing.adaptiveGrade = ageObj.grade;
          }
          existing.avatar = draftAvatar;
          appState.activeProfileId = existing.id;
        }
      } else {
        const created = createChildProfile(name, ageObj.age, draftAvatar);
        appState.profiles.push(created);
        appState.activeProfileId = created.id;
      }

      saveAppState();
      closeProfileModal();
      renderAllViews();
      playSound('reward');
      showToast(`歡迎你，${name}！已準備好 ${ageObj.grade} 專屬課程！`, '🎉');
    }

    function deleteCurrentProfile() {
      if (appState.profiles.length <= 1) return;
      appState.profiles = appState.profiles.filter(p => p.id !== editingProfileId);
      appState.activeProfileId = appState.profiles[0].id;
      saveAppState();
      closeProfileModal();
      renderAllViews();
      showToast('已刪除該學習檔案', '🗑️');
    }

    // =========================================================================
    // 7. SCREEN TIME LIMIT TIMER
    // =========================================================================
    let timerInterval = null;
    function startScreenTimer() {
      if (timerInterval) clearInterval(timerInterval);
      timerInterval = setInterval(() => {
        if (appState.remainingSeconds > 0) {
          appState.remainingSeconds--;
          updateTimerDisplay();
          if (appState.remainingSeconds % 15 === 0) saveAppState(false);
        } else {
          document.getElementById('timeUpOverlay').classList.remove('hidden');
        }
      }, 1000);
    }

    function updateTimerDisplay() {
      const mins = Math.floor(appState.remainingSeconds / 60);
      const secs = appState.remainingSeconds % 60;
      document.getElementById('timerDisplay').textContent = `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
      const parentStatus = document.getElementById('parentTimeStatus');
      if (parentStatus) parentStatus.textContent = `剩餘 ${mins} 分 ${secs} 秒`;

      const pill = document.getElementById('timerPill');
      if (appState.remainingSeconds <= 120) {
        pill.className = 'flex items-center gap-1 bg-rose-100 border-2 border-rose-400 text-rose-800 px-2.5 py-1.5 rounded-2xl text-xs sm:text-sm font-black animate-pulse';
      } else {
        pill.className = 'flex items-center gap-1 bg-sky-100 border-2 border-sky-300 text-sky-800 px-2.5 py-1.5 rounded-2xl text-xs sm:text-sm font-bold';
      }

      if (appState.remainingSeconds <= 0) {
        document.getElementById('timeUpOverlay').classList.remove('hidden');
      }
    }

    function unlockExtraTime(extraMins) {
      const input = document.getElementById('unlockTimePinInput').value.trim();
      const err = document.getElementById('unlockTimeError');
      if (input === appState.parentPin) {
        err.classList.add('hidden');
        document.getElementById('unlockTimePinInput').value = '';
        appState.remainingSeconds = extraMins * 60;
        saveAppState(false);
        updateTimerDisplay();
        document.getElementById('timeUpOverlay').classList.add('hidden');
        playSound('reward');
        showToast(`已延長 ${extraMins} 分鐘學習時間！`, '⏱️');
      } else {
        err.classList.remove('hidden');
        playSound('wrong');
      }
    }

    // =========================================================================
    // 8. NAVIGATION & RENDERING ALL VIEWS
    // =========================================================================
    function switchTab(tabName) {
      playSound('click');
      ['home', 'quiz', 'progress', 'rewards'].forEach(v => {
        document.getElementById(`view-${v}`).classList.add('hidden');
      });
      document.getElementById(`view-${tabName}`).classList.remove('hidden');

      ['home', 'progress', 'rewards'].forEach(btn => {
        const el = document.getElementById(`nav-${btn}`);
        if (btn === tabName) {
          el.className = 'nav-btn flex-1 min-w-[92px] py-2 px-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-amber-500 text-white shadow-sm';
        } else {
          el.className = 'nav-btn flex-1 min-w-[92px] py-2 px-3 rounded-2xl font-bold text-xs sm:text-sm flex items-center justify-center gap-1.5 transition bg-white text-slate-600 hover:bg-amber-50 border-2 border-amber-100';
        }
      });

      if (tabName === 'home') renderHome();
      if (tabName === 'progress') renderProgress();
      if (tabName === 'rewards') renderRewards();
    }

    function renderAllViews() {
      updateHeaderUI();
      renderHome();
      if (!document.getElementById('view-progress').classList.contains('hidden')) renderProgress();
      if (!document.getElementById('view-rewards').classList.contains('hidden')) renderRewards();
    }

    function updateHeaderUI() {
      const profile = getActiveProfile();
      const charObj = CHARACTERS.find(c => c.id === profile.avatar) || CHARACTERS[0];

      document.getElementById('headerAvatarBox').textContent = charObj.icon;
      document.getElementById('headerChildTag').textContent = `${profile.name} • ${profile.age}歲 (挑戰 ${profile.adaptiveGrade})`;
      document.getElementById('starCountDisplay').textContent = profile.stars;
      document.getElementById('soundToggleBtn').textContent = appState.soundEnabled ? '🔊' : '🔇';
      updateCloudBadge('init');
      updateTimerDisplay();
    }

    function renderGradeSelector() {
      const profile = getActiveProfile();
      const container = document.getElementById('gradeSelector');
      container.innerHTML = GRADE_LADDER.map(g => {
        const active = profile.adaptiveGrade === g.id;
        return `
          <button onclick="manualSelectAdaptiveGrade('${g.id}')"
            class="py-1 px-1.5 rounded-xl text-center transition border-2 ${
              active
                ? 'bg-amber-500 text-white border-amber-600 shadow-xs scale-105 font-black'
                : 'bg-slate-50 hover:bg-amber-50 text-slate-700 border-slate-200 font-bold'
            }">
            <div class="text-[11px] sm:text-xs">${g.label}</div>
          </button>
        `;
      }).join('');
    }

    function manualSelectAdaptiveGrade(gradeId) {
      playSound('click');
      const profile = getActiveProfile();
      profile.adaptiveGrade = gradeId;
      profile.recentResults = [];
      saveAppState();
      renderHome();
      updateHeaderUI();
      const gObj = GRADE_LADDER.find(g => g.id === gradeId);
      showToast(`已手動設定挑戰等級為【${gObj.label} ${gObj.desc}】！`, '🎯');
    }

    function renderHome() {
      updateHeaderUI();
      renderGradeSelector();

      const profile = getActiveProfile();
      const charObj = CHARACTERS.find(c => c.id === profile.avatar) || CHARACTERS[0];

      // Personalize Hero Card Theme & Greeting
      const heroCard = document.getElementById('heroBannerCard');
      heroCard.className = `bg-gradient-to-r ${charObj.gradient} rounded-3xl p-4 sm:p-6 text-white shadow-lg border-4 border-white relative overflow-hidden`;
      document.getElementById('heroAvatarDisplay').textContent = charObj.icon;
      document.getElementById('heroGreetingTitle').textContent = `你好，${profile.name}！今天想挑戰哪一科？`;

      const baseIdx = getGradeIndex(profile.baseGrade);
      const currIdx = getGradeIndex(profile.adaptiveGrade);
      const adaptiveBadge = document.getElementById('adaptiveBadgeHero');
      if (currIdx > baseIdx) {
        adaptiveBadge.textContent = `🚀 能力超越年齡！挑戰等級：${profile.adaptiveGrade} (高於 ${profile.baseGrade})`;
        adaptiveBadge.className = 'bg-yellow-300 text-amber-950 text-[11px] font-black px-2.5 py-0.5 rounded-full shadow-xs';
      } else {
        adaptiveBadge.textContent = `⚡ 挑戰等級：${profile.adaptiveGrade} (${profile.age}歲適齡)`;
        adaptiveBadge.className = 'bg-white/25 text-white text-[11px] font-black px-2.5 py-0.5 rounded-full';
      }

      document.getElementById('gradeComparisonNote').textContent =
        `實際年齡：${profile.age}歲 (${profile.baseGrade}) ｜ 當前難度：${profile.adaptiveGrade}`;

      // XP & Level calculation
      const level = Math.floor((profile.xp || 0) / 100) + 1;
      const xpInLevel = (profile.xp || 0) % 100;
      document.getElementById('xpLevelText').textContent = `Lv.${level} ${charObj.name}`;
      document.getElementById('xpProgressText').textContent = `${xpInLevel} / 100 XP`;
      document.getElementById('xpProgressBar').style.width = `${Math.max(8, xpInLevel)}%`;

      // Update subject mastery on home cards
      Object.keys(SUBJECTS).forEach(subKey => {
        const st = profile.stats[subKey];
        const acc = st.total > 0 ? Math.round((st.correct / st.total) * 100) : 0;
        const el = document.getElementById(`home-stat-${subKey}`);
        if (el) el.textContent = `已答 ${st.total} 題 • 掌握度：${acc}%`;
      });

      // Sticker preview
      const preview = document.getElementById('homeStickerPreview');
      preview.innerHTML = STICKERS.slice(0, 6).map(s => {
        const unlocked = profile.unlockedStickers.includes(s.id);
        return `
          <div class="w-10 h-10 rounded-xl flex items-center justify-center text-xl border-2 ${
            unlocked ? 'bg-amber-50 border-amber-300 shadow-2xs' : 'bg-slate-100 border-slate-200 opacity-40 grayscale'
          }" title="${s.name}">
            ${s.icon}
          </div>
        `;
      }).join('') + `
        <button onclick="switchTab('rewards')" class="text-xs font-black text-amber-600 hover:underline px-2">
          全部 (${profile.unlockedStickers.length}/${STICKERS.length}) ➜
        </button>
      `;
    }

    // =========================================================================
    // 9. GEMINI AI QUESTION GENERATOR (ADAPTIVE GRADE + ALL SUBJECTS MIX)
    // =========================================================================
    async function fetchAIQuestions(subjectId, targetGradeId, childAge) {
      const gradeObj = GRADE_LADDER.find(g => g.id === targetGradeId) || GRADE_LADDER[1];
      const isMixed = subjectId === 'mixed';
      const questionCount = isMixed ? 6 : 5;

      const subjectInstruction = isMixed
        ? `This is an "All Subjects Mixed Challenge" (全科綜合大挑戰). Generate ${questionCount} questions mixing all 4 core Hong Kong primary subjects:
           - Chinese (中文科 - Traditional Chinese)
           - English (英文科 - HK Primary English)
           - Maths (數學科 - Traditional Chinese with HKD/metric units)
           - General Studies (常識科 - Traditional Chinese with HK geography/science/society)
           Each question object MUST include "subjectId" set to one of: "chinese", "english", "maths", or "gs".`
        : `Generate ${questionCount} fresh, non-repeating questions for the subject "${SUBJECTS[subjectId].name}" covering topics from: ${SUBJECTS[subjectId].topics.join(', ')}. Set "subjectId" to "${subjectId}" for every question.`;

      const systemPrompt = `You are an expert Hong Kong primary school curriculum specialist (香港教育局小學課程專家, K3 to P6).
Target Student Age: ${childAge} years old.
Target Difficulty Grade Level: ${gradeObj.label} (${gradeObj.desc}).
CRITICAL: Calibrate the cognitive complexity strictly to Hong Kong ${gradeObj.label} standard! If ${gradeObj.label} is higher than the student's age grade, make sure the questions genuinely reflect advanced ${gradeObj.label} Hong Kong syllabus rigor (e.g., P5-P6 fractions/percentages/algebra, passive voice/conditionals, idioms/classical Chinese basics, HK Basic Law/astronomy).
Rules:
1. Use Traditional Chinese (繁體字) and authentic Hong Kong terminology (港元, 八達通, 港鐵, 天星小輪, 香港天文台) for Chinese, Maths, and General Studies.
2. Each question must have 4 distinct options, 1 correct answer index (0-3), and an encouraging 1-2 sentence explanation.`;

      const userQuery = `${subjectInstruction}\nRandomization seed: ${Date.now()}-${Math.random()}`;

      const payload = {
        contents: [{ parts: [{ text: userQuery }] }],
        systemInstruction: { parts: [{ text: systemPrompt }] },
        generationConfig: {
          responseMimeType: 'application/json',
          responseSchema: {
            type: 'ARRAY',
            items: {
              type: 'OBJECT',
              properties: {
                subjectId: { type: 'STRING' },
                topic: { type: 'STRING' },
                q: { type: 'STRING' },
                options: { type: 'ARRAY', items: { type: 'STRING' } },
                ans: { type: 'INTEGER' },
                exp: { type: 'STRING' }
              },
              required: ['subjectId', 'topic', 'q', 'options', 'ans', 'exp']
            }
          }
        }
      };

      const apiKey = '';
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      let delay = 800;
      for (let attempt = 0; attempt < 2; attempt++) {
        try {
          const controller = new AbortController();
          const timeoutId = setTimeout(() => controller.abort(), 9500);
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
            signal: controller.signal
          });
          clearTimeout(timeoutId);

          if (!response.ok) throw new Error('HTTP ' + response.status);
          const result = await response.json();
          const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (text) {
            const parsed = JSON.parse(text);
            if (Array.isArray(parsed) && parsed.length >= 4) {
              return { questions: parsed.slice(0, questionCount), isAI: true };
            }
          }
        } catch (err) {
          if (attempt === 0) {
            await new Promise(r => setTimeout(r, delay));
            delay *= 2;
          }
        }
      }

      return { questions: getFallbackQuestions(subjectId, targetGradeId, questionCount), isAI: false };
    }

    function getFallbackQuestions(subjectId, targetGradeId, count) {
      const targetIdx = getGradeIndex(targetGradeId);
      const subKeys = subjectId === 'mixed' ? ['chinese', 'english', 'maths', 'gs'] : [subjectId];
      let pool = [];

      subKeys.forEach(sKey => {
        const bank = FALLBACK_BANK[sKey];
        // Prioritize exact targetGradeId first
        const exact = (bank[targetGradeId] || []).map(item => ({ ...item, subjectId: sKey }));
        pool = pool.concat(exact);

        // If more questions needed, pull from closest adjacent grades
        GRADE_LADDER.forEach((g, idx) => {
          if (g.id !== targetGradeId && Math.abs(idx - targetIdx) <= 1 && bank[g.id]) {
            pool = pool.concat(bank[g.id].map(item => ({ ...item, subjectId: sKey })));
          }
        });
      });

      // Shuffle pool
      for (let i = pool.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [pool[i], pool[j]] = [pool[j], pool[i]];
      }
      return pool.slice(0, count);
    }

    // =========================================================================
    // 10. QUIZ GAMEPLAY ENGINE
    // =========================================================================
    async function startQuiz(subjectId) {
      if (appState.remainingSeconds <= 0) {
        document.getElementById('timeUpOverlay').classList.remove('hidden');
        return;
      }

      playSound('click');
      const profile = getActiveProfile();
      const charObj = CHARACTERS.find(c => c.id === profile.avatar) || CHARACTERS[0];

      quizSession = {
        subject: subjectId,
        questions: [],
        currentIndex: 0,
        roundCorrect: 0,
        roundStars: 0,
        streak: 0,
        answered: false,
        isAI: true
      };

      ['home', 'progress', 'rewards'].forEach(v => document.getElementById(`view-${v}`).classList.add('hidden'));
      document.getElementById('view-quiz').classList.remove('hidden');
      document.getElementById('quizLoadingCard').classList.remove('hidden');
      document.getElementById('quizQuestionCard').classList.add('hidden');
      document.getElementById('quizSummaryCard').classList.add('hidden');
      document.getElementById('adaptiveLevelUpBanner').classList.add('hidden');

      const subTitle = subjectId === 'mixed' ? '🌈 全科綜合大挑戰' : SUBJECTS[subjectId].name;
      const gradeObj = GRADE_LADDER.find(g => g.id === profile.adaptiveGrade) || GRADE_LADDER[1];

      document.getElementById('quizSubjectBadge').textContent = subTitle;
      document.getElementById('quizGradeBadge').textContent = `難度：${gradeObj.label} (${gradeObj.desc})`;
      document.getElementById('loadingAvatarIcon').textContent = `${charObj.icon}✨`;
      document.getElementById('loadingTitleText').textContent = `AI 小博士正在為 ${profile.name} 準備 ${gradeObj.label} 新題目...`;

      const { questions, isAI } = await fetchAIQuestions(subjectId, profile.adaptiveGrade, profile.age);
      quizSession.questions = questions;
      quizSession.isAI = isAI;

      const aiBadge = document.getElementById('aiSourceBadge');
      if (isAI) {
        aiBadge.innerHTML = '✨ AI 實時出題';
        aiBadge.className = 'px-2.5 py-1 rounded-xl text-[11px] font-bold bg-purple-100 text-purple-700 flex items-center gap-1';
      } else {
        aiBadge.innerHTML = '📚 精選課程題庫';
        aiBadge.className = 'px-2.5 py-1 rounded-xl text-[11px] font-bold bg-amber-100 text-amber-700 flex items-center gap-1';
      }

      document.getElementById('quizLoadingCard').classList.add('hidden');
      document.getElementById('quizQuestionCard').classList.remove('hidden');
      renderCurrentQuestion();
    }

    function renderCurrentQuestion() {
      const qObj = quizSession.questions[quizSession.currentIndex];
      const total = quizSession.questions.length;
      quizSession.answered = false;

      document.getElementById('quizQuestionNum').textContent = `${quizSession.currentIndex + 1} / ${total}`;
      document.getElementById('quizStreakDisplay').textContent = quizSession.streak;
      document.getElementById('quizProgressBar').style.width = `${((quizSession.currentIndex + 1) / total) * 100}%`;

      // Show subject chip when inside All-Subjects Mixed mode
      const subChip = document.getElementById('questionSubjectChip');
      const actualSub = SUBJECTS[qObj.subjectId] || SUBJECTS.chinese;
      if (quizSession.subject === 'mixed') {
        subChip.textContent = actualSub.name;
        subChip.className = `px-2.5 py-1 rounded-lg text-xs font-black ${actualSub.badgeClass}`;
        subChip.classList.remove('hidden');
      } else {
        subChip.classList.add('hidden');
      }

      document.getElementById('questionTopicTag').textContent = `📌 課題：${qObj.topic}`;
      document.getElementById('questionText').textContent = qObj.q;
      document.getElementById('feedbackBox').classList.add('hidden');

      const labels = ['A', 'B', 'C', 'D'];
      const optionsContainer = document.getElementById('optionsContainer');
      optionsContainer.innerHTML = qObj.options.map((opt, idx) => `
        <button onclick="submitAnswer(${idx})" id="opt-btn-${idx}"
          class="btn-3d text-left p-4 rounded-2xl bg-white hover:bg-amber-50 border-3 border-slate-200 hover:border-amber-400 shadow-[0_4px_0_#E2E8F0] flex items-center gap-3 transition">
          <span class="w-9 h-9 rounded-xl bg-amber-100 text-amber-800 font-black flex items-center justify-center shrink-0 text-base">
            ${labels[idx]}
          </span>
          <span class="text-base sm:text-lg font-bold text-slate-800">${opt}</span>
        </button>
      `).join('');
    }

    function submitAnswer(selectedIndex) {
      if (quizSession.answered) return;
      quizSession.answered = true;

      const profile = getActiveProfile();
      const charObj = CHARACTERS.find(c => c.id === profile.avatar) || CHARACTERS[0];
      const qObj = quizSession.questions[quizSession.currentIndex];
      const actualSubjectId = qObj.subjectId && SUBJECTS[qObj.subjectId] ? qObj.subjectId : (quizSession.subject === 'mixed' ? 'chinese' : quizSession.subject);
      const isCorrect = selectedIndex === qObj.ans;

      const subStat = profile.stats[actualSubjectId];
      subStat.total += 1;

      qObj.options.forEach((_, idx) => {
        const btn = document.getElementById(`opt-btn-${idx}`);
        btn.disabled = true;
        if (idx === qObj.ans) {
          btn.className = 'p-4 rounded-2xl bg-emerald-100 border-3 border-emerald-500 shadow-[0_4px_0_#10B981] flex items-center gap-3 scale-[1.02] transition';
        } else if (idx === selectedIndex && !isCorrect) {
          btn.className = 'p-4 rounded-2xl bg-rose-100 border-3 border-rose-500 flex items-center gap-3 animate-shake';
        } else {
          btn.className = 'p-4 rounded-2xl bg-slate-50 border-2 border-slate-200 opacity-55 flex items-center gap-3';
        }
      });

      const feedbackBox = document.getElementById('feedbackBox');
      const feedbackMascot = document.getElementById('feedbackMascot');
      const feedbackTitle = document.getElementById('feedbackTitle');
      const feedbackExp = document.getElementById('feedbackExplanation');

      if (isCorrect) {
        playSound('correct');
        subStat.correct += 1;
        quizSession.roundCorrect += 1;
        quizSession.streak += 1;
        if (quizSession.streak > profile.bestStreak) profile.bestStreak = quizSession.streak;

        // Higher rewards for Mixed Challenge & higher grade tiers
        const gradeBonus = Math.max(0, getGradeIndex(profile.adaptiveGrade) - 1);
        const mixedBonus = quizSession.subject === 'mixed' ? 2 : 0;
        const streakBonus = quizSession.streak >= 3 ? 3 : 0;
        const earnedStars = 5 + gradeBonus + mixedBonus + streakBonus;
        const earnedXP = 15 + gradeBonus * 3 + streakBonus * 2;

        quizSession.roundStars += earnedStars;
        profile.stars += earnedStars;
        profile.totalStarsEarned += earnedStars;
        profile.xp = (profile.xp || 0) + earnedXP;

        feedbackBox.className = 'rounded-2xl p-4 sm:p-5 border-2 border-emerald-300 bg-emerald-50 text-emerald-900 animate-pop space-y-3';
        feedbackMascot.textContent = quizSession.streak >= 3 ? `🔥${charObj.icon}` : `🎉${charObj.icon}`;
        feedbackTitle.textContent = quizSession.streak >= 3
          ? `${profile.name} 太厲害啦！連勝 ${quizSession.streak} 題！(+${earnedStars} ⭐, +${earnedXP} XP)`
          : `答對了！${profile.name} 真棒！(+${earnedStars} ⭐, +${earnedXP} XP)`;
      } else {
        playSound('wrong');
        quizSession.streak = 0;
        const t = qObj.topic || '綜合練習';
        subStat.topicWrong[t] = (subStat.topicWrong[t] || 0) + 1;

        feedbackBox.className = 'rounded-2xl p-4 sm:p-5 border-2 border-rose-300 bg-rose-50 text-rose-900 animate-pop space-y-3';
        feedbackMascot.textContent = `💪${charObj.icon}`;
        feedbackTitle.textContent = `差一點點，${profile.name} 加油！我們一起看看解析：`;
      }

      // Run Adaptive Difficulty Evaluation
      evaluateAdaptiveDifficulty(profile, isCorrect);
      document.getElementById('quizGradeBadge').textContent = `難度：${profile.adaptiveGrade}`;

      feedbackExp.textContent = qObj.exp;
      feedbackBox.classList.remove('hidden');
      document.getElementById('quizStreakDisplay').textContent = quizSession.streak;

      const isLast = quizSession.currentIndex >= quizSession.questions.length - 1;
      document.getElementById('nextQuestionBtn').innerHTML = isLast
        ? '<span>查看成績單</span> <span>🏆</span>'
        : '<span>下一題</span> <span>➡️</span>';

      saveAppState();
      updateHeaderUI();
    }

    function handleNextQuestion() {
      playSound('click');
      if (quizSession.currentIndex < quizSession.questions.length - 1) {
        quizSession.currentIndex++;
        renderCurrentQuestion();
      } else {
        showQuizSummary();
      }
    }

    function showQuizSummary() {
      playSound('reward');
      const profile = getActiveProfile();
      document.getElementById('quizQuestionCard').classList.add('hidden');
      document.getElementById('quizSummaryCard').classList.remove('hidden');

      const total = quizSession.questions.length;
      const acc = Math.round((quizSession.roundCorrect / total) * 100);
      const isMixed = quizSession.subject === 'mixed';
      const bonus = (quizSession.roundCorrect === total ? 12 : 6) + (isMixed ? 6 : 0);

      profile.stars += bonus;
      profile.totalStarsEarned += bonus;
      profile.xp = (profile.xp || 0) + 25;
      saveAppState();
      updateHeaderUI();

      document.getElementById('summaryHeadline').textContent = `${profile.name}，挑戰大成功！`;
      document.getElementById('summaryCorrect').textContent = `${quizSession.roundCorrect} / ${total}`;
      document.getElementById('summaryStars').textContent = `+${quizSession.roundStars + bonus} ⭐`;
      document.getElementById('summaryAccuracy').textContent = `${acc}%`;
      document.getElementById('summarySubtitle').textContent =
        isMixed
          ? `完成【全科綜合大挑戰】獲得雙倍加乘獎賞 +${bonus} ⭐！當前能力等級：${profile.adaptiveGrade}`
          : `完成回合獲得額外鼓勵獎賞 +${bonus} ⭐！當前能力等級：${profile.adaptiveGrade}`;
    }

    function restartSameSubject() {
      startQuiz(quizSession.subject);
    }

    function exitQuiz() {
      switchTab('home');
    }

    function speakCurrentQuestion() {
      if (!('speechSynthesis' in window)) {
        showToast('你的瀏覽器暫不支援語音朗讀', '🗣️');
        return;
      }
      window.speechSynthesis.cancel();
      const qObj = quizSession.questions[quizSession.currentIndex];
      const utter = new SpeechSynthesisUtterance(qObj.q);
      const isEng = qObj.subjectId === 'english' || quizSession.subject === 'english';
      utter.lang = isEng ? 'en-US' : 'zh-HK';
      utter.rate = 0.9;
      window.speechSynthesis.speak(utter);
    }

    // =========================================================================
    // 11. PROGRESS TRACKER & AI LEARNING ADVISOR
    // =========================================================================
    function renderProgress() {
      const profile = getActiveProfile();
      const charObj = CHARACTERS.find(c => c.id === profile.avatar) || CHARACTERS[0];

      document.getElementById('progressAvatarIcon').textContent = charObj.icon;
      document.getElementById('progressChildTitle').textContent = `${profile.name} 的學習能力分析報告`;
      document.getElementById('progressAgeVsLevel').textContent =
        `實際年齡：${profile.age}歲 (對應 ${profile.baseGrade}) ｜ 當前自適應挑戰難度：${profile.adaptiveGrade}`;
      document.getElementById('progressXpTotal').textContent = `${profile.xp || 0} XP`;

      let totalAns = 0;
      let totalCorr = 0;
      Object.values(profile.stats).forEach(s => {
        totalAns += s.total;
        totalCorr += s.correct;
      });

      const overallAcc = totalAns > 0 ? Math.round((totalCorr / totalAns) * 100) : 0;
      document.getElementById('statTotalAnswered').textContent = totalAns;
      document.getElementById('statOverallAccuracy').textContent = `${overallAcc}%`;
      document.getElementById('statBestStreak').textContent = profile.bestStreak;
      document.getElementById('statTotalStarsEarned').textContent = profile.totalStarsEarned;

      const barColors = {
        chinese: 'bg-rose-500',
        english: 'bg-sky-500',
        maths: 'bg-amber-500',
        gs: 'bg-emerald-500'
      };

      const progressList = document.getElementById('subjectProgressList');
      progressList.innerHTML = Object.values(SUBJECTS).map(sub => {
        const st = profile.stats[sub.id];
        const acc = st.total > 0 ? Math.round((st.correct / st.total) * 100) : 0;
        let levelTag = '🌱 剛起步';
        if (st.total >= 3 && acc >= 85) levelTag = '👑 表現優異';
        else if (st.total >= 1 && acc >= 60) levelTag = '🚀 穩步進步';
        else if (st.total >= 1) levelTag = '💪 需要多練習';

        return `
          <div class="bg-slate-50 rounded-2xl p-4 border-2 border-slate-100">
            <div class="flex items-center justify-between mb-2">
              <div class="flex items-center gap-2">
                <span class="font-black text-slate-800 text-base">${sub.name}</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-white border border-slate-200 text-slate-600">${levelTag}</span>
              </div>
              <div class="text-xs sm:text-sm font-black text-slate-700">
                答對 ${st.correct} / ${st.total} 題 (${acc}%)
              </div>
            </div>
            <div class="w-full bg-slate-200 h-3.5 rounded-full overflow-hidden">
              <div class="${barColors[sub.id]} h-full rounded-full transition-all duration-500" style="width: ${acc}%"></div>
            </div>
          </div>
        `;
      }).join('');

      // Diagnose Weak Topics
      const weakContainer = document.getElementById('weakTopicsContainer');
      const weakItems = [];

      Object.values(SUBJECTS).forEach(sub => {
        const wrongs = profile.stats[sub.id].topicWrong || {};
        Object.entries(wrongs).forEach(([topic, count]) => {
          if (count > 0) {
            const tip = sub.tips[topic] || `多做「${topic}」相關練習題，並細心閱讀題目解釋。`;
            weakItems.push({ subject: sub.name, subjectId: sub.id, topic, count, tip });
          }
        });
      });

      weakItems.sort((a, b) => b.count - a.count);

      if (weakItems.length === 0) {
        weakContainer.innerHTML = `
          <div class="col-span-full bg-white rounded-2xl p-5 border-2 border-indigo-100 text-center space-y-2">
            <div class="text-4xl">🌟</div>
            <h4 class="font-black text-indigo-900">暫時未發現明顯弱項！</h4>
            <p class="text-xs sm:text-sm text-slate-600">
              去學習大廳多挑戰「全科綜合大挑戰」或各個單科，系統就會自動幫 ${profile.name} 分析需要加強的課題同改進方法！
            </p>
          </div>
        `;
      } else {
        weakContainer.innerHTML = weakItems.slice(0, 4).map(item => `
          <div class="bg-white rounded-2xl p-4 border-2 border-rose-200 shadow-2xs flex flex-col justify-between gap-3">
            <div>
              <div class="flex items-center justify-between gap-2 mb-1.5">
                <span class="text-xs font-black bg-rose-100 text-rose-700 px-2.5 py-0.5 rounded-lg">
                  ${item.subject} • 錯題 ${item.count} 次
                </span>
                <span class="text-xs font-bold text-slate-400">重點加強</span>
              </div>
              <h4 class="font-black text-slate-800 text-base">📌 課題：${item.topic}</h4>
              <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed bg-amber-50 p-2.5 rounded-xl border border-amber-100">
                <strong class="text-amber-800">💡 如何改進：</strong>${item.tip}
              </p>
            </div>
            <button onclick="startQuiz('${item.subjectId}')" class="w-full py-2 rounded-xl bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-black text-xs transition">
              🎯 立即針對「${item.subject}」再練習 ➜
            </button>
          </div>
        `).join('');
      }
    }

    async function generateAICoachAdvice() {
      playSound('click');
      const profile = getActiveProfile();
      const btn = document.getElementById('aiCoachBtn');
      const output = document.getElementById('aiCoachOutput');
      btn.disabled = true;
      btn.innerHTML = '<span>⏳</span> AI 導師分析中...';
      output.classList.remove('hidden');
      output.innerHTML = `<p class="text-indigo-600 font-bold animate-pulse">🤖 正在分析 ${profile.name} (${profile.age}歲，挑戰等級 ${profile.adaptiveGrade}) 的香港小學課程學習數據...</p>`;

      const summaryData = Object.values(SUBJECTS).map(s => {
        const st = profile.stats[s.id];
        return `${s.name}: ${st.correct}/${st.total} correct, weak topics: ${JSON.stringify(st.topicWrong)}`;
      }).join('; ');

      const prompt = `你是一位親切專業的香港小學教育顧問。學生名字叫「${profile.name}」，今年 ${profile.age} 歲（對應年級 ${profile.baseGrade}），目前的自適應挑戰等級為「${profile.adaptiveGrade}」。
學習數據如下：${summaryData}。
請用繁體中文（適合香港家長與小朋友一起閱讀的溫暖鼓勵語氣），提供：
1. 【${profile.name} 的學習亮點讚賞】
2. 【需要重點加強的香港小學課程課題】
3. 【三個具體可行的日常溫習與改進方法】
請保持條理清晰（約 180-220 字）。`;

      try {
        const apiKey = '';
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
        const response = await fetch(apiUrl, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] })
        });
        const result = await response.json();
        const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (text) {
          output.innerHTML = `<div class="whitespace-pre-line font-medium text-slate-700">${text}</div>`;
        } else {
          throw new Error('Empty AI response');
        }
      } catch (e) {
        output.innerHTML = `
          <p class="font-black text-indigo-800">🌟 給 ${profile.name} 與家長的專屬學習建議：</p>
          <ul class="list-disc pl-5 space-y-1 text-slate-700">
            <li><strong>保持每天 15–20 分鐘定時練習：</strong>善用「全科綜合大挑戰」訓練跨學科思維轉換。</li>
            <li><strong>錯題重溫三步曲：</strong>答錯後先大聲朗讀解釋，再口頭複述一次解題步驟。</li>
            <li><strong>生活化應用：</strong>在日常購物、乘搭港鐵或閱讀新聞時，結合中英數常知識加深記憶。</li>
          </ul>
        `;
      } finally {
        btn.disabled = false;
        btn.innerHTML = '<span>✨</span> AI 專屬學習報告';
      }
    }

    // =========================================================================
    // 12. REWARD SYSTEM (STICKERS & CUSTOM PARENT VOUCHERS)
    // =========================================================================
    function renderRewards() {
      const profile = getActiveProfile();
      document.getElementById('rewardsBannerTitle').textContent = `${profile.name} 的星星獎勵計劃`;
      document.getElementById('rewardWalletStars').textContent = profile.stars;

      const rewardsGrid = document.getElementById('parentRewardsGrid');
      if (appState.parentRewards.length === 0) {
        rewardsGrid.innerHTML = `<p class="col-span-full text-sm text-slate-500">暫未設定家長獎勵，請家長點擊右上角「家長管理獎勵」新增。</p>`;
      } else {
        rewardsGrid.innerHTML = appState.parentRewards.map(r => {
          const canAfford = profile.stars >= r.cost;
          return `
            <div class="rounded-2xl p-4 border-3 ${canAfford ? 'bg-rose-50/60 border-rose-300' : 'bg-slate-50 border-slate-200'} flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between">
                  <span class="text-xs font-black bg-amber-100 text-amber-800 px-2.5 py-0.5 rounded-full">所需：${r.cost} ⭐</span>
                  <span class="text-xl">🎁</span>
                </div>
                <h4 class="font-black text-slate-800 text-base mt-2">${r.title}</h4>
              </div>
              <button onclick="redeemParentReward('${r.id}')" ${canAfford ? '' : 'disabled'}
                class="btn-3d w-full py-2.5 rounded-xl font-black text-xs sm:text-sm transition ${
                  canAfford
                    ? 'bg-gradient-to-r from-rose-500 to-pink-600 text-white shadow-[0_3px_0_#9F1239]'
                    : 'bg-slate-200 text-slate-400 cursor-not-allowed'
                }">
                ${canAfford ? '✨ 立即兌換獎勵券' : `還差 ${r.cost - profile.stars} ⭐`}
              </button>
            </div>
          `;
        }).join('');
      }

      const voucherSection = document.getElementById('redeemedVouchersSection');
      const voucherList = document.getElementById('redeemedVouchersList');
      if (profile.redeemedVouchers.length > 0) {
        voucherSection.classList.remove('hidden');
        voucherList.innerHTML = profile.redeemedVouchers.slice().reverse().map(v => `
          <div class="bg-amber-50 border-2 border-amber-300 px-3 py-2 rounded-xl text-xs font-bold text-amber-900 flex items-center gap-2">
            <span>🎟️ ${v.title}</span>
            <span class="text-[10px] text-amber-600">(${v.date})</span>
          </div>
        `).join('');
      } else {
        voucherSection.classList.add('hidden');
      }

      const stickersGrid = document.getElementById('stickersGrid');
      stickersGrid.innerHTML = STICKERS.map(s => {
        const unlocked = profile.unlockedStickers.includes(s.id);
        const canAfford = profile.stars >= s.cost;
        return `
          <div class="rounded-2xl p-4 border-3 text-center flex flex-col justify-between gap-2 transition ${
            unlocked
              ? 'bg-gradient-to-b from-amber-50 to-yellow-100 border-amber-400 shadow-xs'
              : 'bg-white border-slate-200'
          }">
            <div>
              <div class="text-4xl sm:text-5xl my-2 ${unlocked ? 'animate-float' : 'grayscale opacity-40'}">${s.icon}</div>
              <h4 class="font-black text-slate-800 text-sm">${s.name}</h4>
              <p class="text-[11px] text-slate-500 mt-0.5">${s.desc}</p>
            </div>
            ${
              unlocked
                ? `<span class="inline-block w-full py-1.5 rounded-xl bg-emerald-100 text-emerald-700 font-black text-xs">✅ 已收集</span>`
                : `<button onclick="unlockSticker('${s.id}')" ${canAfford ? '' : 'disabled'}
                    class="btn-3d w-full py-2 rounded-xl font-black text-xs ${
                      canAfford
                        ? 'bg-amber-500 hover:bg-amber-600 text-white shadow-[0_3px_0_#B45309]'
                        : 'bg-slate-100 text-slate-400 cursor-not-allowed'
                    }">
                    ${s.cost} ⭐ 解鎖
                  </button>`
            }
          </div>
        `;
      }).join('');
    }

    function unlockSticker(stickerId) {
      const profile = getActiveProfile();
      const sticker = STICKERS.find(s => s.id === stickerId);
      if (!sticker || profile.unlockedStickers.includes(stickerId) || profile.stars < sticker.cost) return;

      profile.stars -= sticker.cost;
      profile.unlockedStickers.push(stickerId);
      saveAppState();
      playSound('reward');
      updateHeaderUI();
      renderRewards();
      showToast(`恭喜 ${profile.name} 解鎖「${sticker.name}」貼紙！`, sticker.icon);
    }

    function redeemParentReward(rewardId) {
      const profile = getActiveProfile();
      const reward = appState.parentRewards.find(r => r.id === rewardId);
      if (!reward || profile.stars < reward.cost) return;

      profile.stars -= reward.cost;
      const now = new Date();
      const dateStr = `${now.getMonth() + 1}/${now.getDate()} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
      profile.redeemedVouchers.push({ title: reward.title, date: dateStr });

      saveAppState();
      playSound('reward');
      updateHeaderUI();
      renderRewards();
      showToast(`已兌換「${reward.title}」！快拿給爸爸媽媽看吧！`, '🎟️');
    }

    // =========================================================================
    // 13. PARENT MODAL LOGIC
    // =========================================================================
    function openParentModal() {
      playSound('click');
      document.getElementById('parentModal').classList.remove('hidden');
      document.getElementById('parentPinGate').classList.remove('hidden');
      document.getElementById('parentControlsContent').classList.add('hidden');
      document.getElementById('parentPinInput').value = '';
      document.getElementById('parentPinError').classList.add('hidden');
    }

    function closeParentModal() {
      document.getElementById('parentModal').classList.add('hidden');
    }

    function verifyParentPin() {
      const entered = document.getElementById('parentPinInput').value.trim();
      if (entered === appState.parentPin) {
        playSound('correct');
        document.getElementById('parentPinGate').classList.add('hidden');
        document.getElementById('parentControlsContent').classList.remove('hidden');

        // Pre-fill Firebase fields
        document.getElementById('firebaseConfigInput').value = appState.firebase?.databaseURL || '';
        document.getElementById('familySyncCodeInput').value = appState.firebase?.familyCode || '';
        updateCloudBadge('init');

        renderParentRewardManageList();
        updateTimerDisplay();
      } else {
        playSound('wrong');
        document.getElementById('parentPinError').classList.remove('hidden');
      }
    }

    function setDailyTimeLimit(mins) {
      playSound('click');
      appState.dailyLimitMinutes = mins;
      appState.remainingSeconds = mins * 60;
      saveAppState(false);
      updateTimerDisplay();
      document.getElementById('timeUpOverlay').classList.add('hidden');
      showToast(`已設定每日學習時間為 ${mins} 分鐘！`, '⏱️');
    }

    function applyCustomMinutes() {
      const val = parseInt(document.getElementById('customMinutesInput').value, 10);
      if (!val || val < 1 || val > 180) {
        showToast('請輸入 1 至 180 之間的分鐘數', '⚠️');
        return;
      }
      setDailyTimeLimit(val);
      document.getElementById('customMinutesInput').value = '';
    }

    function renderParentRewardManageList() {
      const list = document.getElementById('parentRewardManageList');
      list.innerHTML = appState.parentRewards.map(r => `
        <div class="flex items-center justify-between bg-white px-3 py-2 rounded-xl border border-rose-200 text-xs sm:text-sm">
          <span class="font-bold text-slate-700">${r.title} <strong class="text-amber-600">(${r.cost}⭐)</strong></span>
          <button onclick="deleteParentReward('${r.id}')" class="text-rose-500 hover:text-rose-700 font-black px-2 py-1">
            🗑️ 刪除
          </button>
        </div>
      `).join('');
    }

    function addCustomParentReward() {
      const title = document.getElementById('newRewardTitle').value.trim();
      const cost = parseInt(document.getElementById('newRewardCost').value, 10);
      if (!title || !cost || cost < 1) {
        showToast('請輸入完整的獎勵名稱與星星數量', '⚠️');
        return;
      }
      appState.parentRewards.push({ id: 'r_' + Date.now(), title, cost });
      saveAppState();
      document.getElementById('newRewardTitle').value = '';
      document.getElementById('newRewardCost').value = '';
      renderParentRewardManageList();
      if (!document.getElementById('view-rewards').classList.contains('hidden')) renderRewards();
      playSound('correct');
      showToast('已新增家長獎勵項目！', '🎁');
    }

    function deleteParentReward(id) {
      appState.parentRewards = appState.parentRewards.filter(r => r.id !== id);
      saveAppState();
      renderParentRewardManageList();
      if (!document.getElementById('view-rewards').classList.contains('hidden')) renderRewards();
      showToast('已刪除該獎勵項目', '🗑️');
    }

    function changeParentPin() {
      const newPin = document.getElementById('newPinInput').value.trim();
      if (!/^\d{4}$/.test(newPin)) {
        showToast('請輸入 4 位數字密碼', '⚠️');
        return;
      }
      appState.parentPin = newPin;
      saveAppState();
      document.getElementById('newPinInput').value = '';
      showToast('家長密碼已成功更新！', '🔐');
    }

    function confirmResetAllData() {
      localStorage.removeItem(STORAGE_KEY);
      location.reload();
    }

    // =========================================================================
    // 14. INITIALIZATION
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      const isFirstTime = loadAppState();
      renderAllViews();
      startScreenTimer();

      // Open welcome profile onboarding automatically on very first visit
      if (isFirstTime) {
        setTimeout(() => openProfileModal(true), 350);
      }
    });
  </script>
</body>
</html>
