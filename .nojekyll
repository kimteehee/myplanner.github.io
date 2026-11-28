<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="MyPlan" />
  <title>MyPlan — 주간 · 카테고리 · 태그 플래너</title>
  <link id="dynamicFavicon" rel="icon" type="image/svg+xml" href="" />
  <link id="dynamicAppleIcon" rel="apple-touch-icon" href="" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Pretendard', 'Inter', '-apple-system', 'BlinkMacSystemFont', 'sans-serif']
          }
        }
      }
    };
  </script>
  <style>
    :root {
      --accent-primary: #4f46e5;
      --accent-secondary: #6366f1;
      --accent-soft: rgba(79, 70, 229, 0.12);
      --accent-ring: rgba(79, 70, 229, 0.28);
    }
    html, body {
      font-family: 'Pretendard', 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes alarmPulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.015); }
    }
    .animate-fade-up { animation: fadeSlideUp 0.2s ease-out forwards; }
    .animate-alarm-pulse { animation: alarmPulse 1.8s ease-in-out infinite; }
    .accent-bg { background-color: var(--accent-primary) !important; }
    .accent-text { color: var(--accent-primary) !important; }
    .accent-border { border-color: var(--accent-primary) !important; }
    .accent-soft-bg { background-color: var(--accent-soft) !important; }
    .drag-handle {
      touch-action: none;
      cursor: grab;
    }
    .drag-handle:active { cursor: grabbing; }
    .dragging-source {
      opacity: 0.4 !important;
      transform: scale(0.98);
    }
    .drop-zone-active {
      border-color: var(--accent-primary) !important;
      background-color: var(--accent-soft) !important;
      box-shadow: 0 0 0 2px var(--accent-ring) !important;
    }
    .drop-subtask-target {
      border-color: #10b981 !important;
      background-color: rgba(16, 185, 129, 0.12) !important;
      box-shadow: 0 0 0 2px rgba(16, 185, 129, 0.32) !important;
    }
    .drop-pos-before { box-shadow: 0 -3px 0 0 var(--accent-primary) !important; }
    .drop-pos-after { box-shadow: 0 3px 0 0 var(--accent-primary) !important; }
    .touch-drag-ghost {
      position: fixed;
      pointer-events: none;
      z-index: 9999;
      opacity: 0.96;
      transform: rotate(1.5deg) scale(1.03);
      box-shadow: 0 20px 38px -8px rgba(15, 23, 42, 0.35);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-200 min-h-screen flex flex-col md:flex-row">

  <!-- ==================== 데스크톱 사이드바 ==================== -->
  <aside class="hidden md:flex md:w-72 md:flex-col md:fixed md:inset-y-0 bg-white dark:bg-slate-900 border-r border-slate-200 dark:border-slate-800 z-30">
    <div class="p-5 border-b border-slate-100 dark:border-slate-800">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-9 h-9 rounded-xl accent-bg flex items-center justify-center text-white shadow-sm shrink-0">
            <i data-lucide="calendar-check-2" class="w-5 h-5"></i>
          </div>
          <div class="min-w-0">
            <h1 id="brandTitleDesktop" class="font-bold text-base tracking-tight truncate">MyPlan</h1>
            <p id="brandSubtitleDesktop" class="text-[11px] text-slate-400 font-medium truncate">주간 · 카테고리 · 태그 플래너</p>
          </div>
        </div>
        <div class="flex items-center gap-1 shrink-0">
          <button type="button" onclick="openReminderCenter()" class="relative p-2 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 transition" title="시간 리마인더">
            <i data-lucide="bell" class="w-4 h-4"></i>
            <span id="reminderBadgeDesktop" class="hidden absolute top-1.5 right-1.5 w-2 h-2 rounded-full bg-rose-500"></span>
          </button>
          <button type="button" onclick="openCustomizeModal()" class="p-2 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 transition" title="홈페이지 꾸미기">
            <i data-lucide="palette" class="w-4 h-4"></i>
          </button>
          <button type="button" id="desktopThemeBtn" class="p-2 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 transition" title="다크 모드 전환">
            <i data-lucide="moon" class="w-4 h-4 dark:hidden"></i>
            <i data-lucide="sun" class="w-4 h-4 hidden dark:block text-amber-400"></i>
          </button>
        </div>
      </div>

      <!-- GitHub & 저장 상태 배지 -->
      <div class="mt-3.5 p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800/80 border border-slate-200/70 dark:border-slate-700/70 space-y-2">
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2 min-w-0">
            <span id="syncDotDesktop" class="w-2 h-2 rounded-full bg-slate-400 shrink-0"></span>
            <span id="syncBadgeDesktop" class="text-[11px] font-extrabold truncate">로컬 저장됨</span>
          </div>
          <div class="flex items-center gap-1 shrink-0">
            <button type="button" onclick="pullFromGitHub()" class="px-2 py-0.5 rounded-lg bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-[10px] font-bold hover:border-indigo-400 transition">불러오기</button>
            <button type="button" onclick="pushToGitHub(true)" class="px-2 py-0.5 rounded-lg accent-bg text-white text-[10px] font-bold transition">저장</button>
          </div>
        </div>
        <p id="syncDetailDesktop" class="text-[10px] text-slate-500 dark:text-slate-400 truncate">GitHub 저장소 미연결 · 기기 자동 저장 중</p>
      </div>
    </div>

    <!-- 뷰 탭 -->
    <nav class="flex-1 p-4 space-y-1.5 overflow-y-auto">
      <button type="button" onclick="switchViewTab('weekly')" id="tab-weekly-desktop" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm transition accent-soft-bg accent-text">
        <i data-lucide="calendar-days" class="w-4 h-4"></i>
        <span>주간 계획</span>
      </button>
      <button type="button" onclick="switchViewTab('category')" id="tab-category-desktop" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl font-semibold text-sm transition text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800">
        <i data-lucide="folder-kanban" class="w-4 h-4"></i>
        <span>카테고리별</span>
      </button>
      <button type="button" onclick="switchViewTab('tags')" id="tab-tags-desktop" class="w-full flex items-center gap-3 px-4 py-3 rounded-xl font-semibold text-sm transition text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800">
        <i data-lucide="hash" class="w-4 h-4"></i>
        <span>태그별</span>
      </button>

      <!-- 태그 바로가기 -->
      <div class="pt-4 mt-4 border-t border-slate-100 dark:border-slate-800">
        <div class="flex items-center justify-between px-2 mb-2">
          <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">빠른 태그 필터</span>
          <button type="button" onclick="openTagManagerModal()" class="text-[11px] font-bold accent-text hover:underline">관리</button>
        </div>
        <div id="sidebarTagChips" class="flex flex-wrap gap-1.5 px-1"></div>
      </div>
    </nav>

    <!-- 하단 GitHub & 백업 액션 -->
    <div class="p-4 border-t border-slate-100 dark:border-slate-800 space-y-2">
      <button type="button" onclick="openGitHubModal()" class="w-full py-2.5 px-3 rounded-xl bg-slate-900 dark:bg-slate-800 hover:bg-slate-800 dark:hover:bg-slate-700 text-white text-xs font-bold flex items-center justify-center gap-2 transition">
        <i data-lucide="git-branch" class="w-4 h-4"></i>
        <span>GitHub 저장소 연동</span>
      </button>
      <button type="button" onclick="openBackupModal()" class="w-full py-2 px-3 rounded-xl bg-slate-100 dark:bg-slate-800/70 hover:bg-slate-200 dark:hover:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-semibold flex items-center justify-center gap-1.5 transition">
        <i data-lucide="database" class="w-3.5 h-3.5"></i>
        <span>JSON 백업 / 복원 / 샘플 초기화</span>
      </button>
    </div>
  </aside>

  <!-- ==================== 모바일 상단 헤더 ==================== -->
  <header class="md:hidden sticky top-0 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 px-3 py-2.5 flex items-center justify-between gap-2">
    <div class="flex items-center gap-2 min-w-0">
      <div class="w-8 h-8 rounded-xl accent-bg flex items-center justify-center text-white shrink-0">
        <i data-lucide="calendar-check-2" class="w-4 h-4"></i>
      </div>
      <div class="min-w-0">
        <h1 id="brandTitleMobile" class="font-bold text-sm leading-tight truncate">MyPlan</h1>
        <div class="flex items-center gap-1.5 text-[10px] text-slate-500 dark:text-slate-400 truncate">
          <span id="syncDotMobile" class="w-1.5 h-1.5 rounded-full bg-slate-400 shrink-0"></span>
          <span id="syncBadgeMobile" class="font-bold text-slate-700 dark:text-slate-200 shrink-0">로컬 저장됨</span>
          <span id="syncDetailMobile" class="truncate"></span>
        </div>
      </div>
    </div>

    <div class="flex items-center gap-1 shrink-0">
      <button type="button" onclick="pullFromGitHub()" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300" title="GitHub 불러오기">
        <i data-lucide="refresh-cw" class="w-4 h-4"></i>
      </button>
      <button type="button" onclick="openReminderCenter()" class="relative p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300" title="리마인더">
        <i data-lucide="bell" class="w-4 h-4"></i>
        <span id="reminderBadgeMobile" class="hidden absolute top-1.5 right-1.5 w-2 h-2 rounded-full bg-rose-500"></span>
      </button>
      <button type="button" onclick="openCustomizeModal()" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300" title="꾸미기">
        <i data-lucide="palette" class="w-4 h-4"></i>
      </button>
      <button type="button" onclick="openGitHubModal()" class="px-2.5 py-1.5 rounded-xl accent-bg text-white text-xs font-bold shrink-0">
        GitHub
      </button>
    </div>
  </header>

  <!-- ==================== 메인 콘텐츠 ==================== -->
  <main class="flex-1 md:pl-72 pb-24 md:pb-12 min-w-0">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-5 space-y-5">

      <!-- 상태 / 오류 안내 배너 -->
      <div id="statusBanner" class="hidden rounded-2xl p-4 border text-xs sm:text-sm flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-rose-50 dark:bg-rose-950/40 border-rose-300 dark:border-rose-800 text-rose-950 dark:text-rose-100">
        <div class="flex items-start gap-2.5">
          <i data-lucide="alert-circle" class="w-5 h-5 text-rose-600 dark:text-rose-400 shrink-0 mt-0.5"></i>
          <div>
            <p id="statusBannerTitle" class="font-bold">연동 안내</p>
            <p id="statusBannerDetail" class="text-xs mt-0.5 opacity-90 leading-relaxed"></p>
          </div>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" onclick="openGitHubModal()" class="px-3 py-1.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold">GitHub 설정</button>
          <button type="button" onclick="hideStatusBanner()" class="px-2.5 py-1.5 rounded-xl bg-white dark:bg-slate-900 border border-rose-300 dark:border-rose-700 text-xs font-bold">닫기</button>
        </div>
      </div>

      <!-- 실시간 시간 리마인더 알림 영역 -->
      <div id="activeAlarmContainer" class="space-y-2.5"></div>

      <!-- 모바일 뷰 전환 세그먼트 탭 -->
      <div class="md:hidden grid grid-cols-3 gap-1.5 bg-white dark:bg-slate-900 p-1.5 rounded-2xl border border-slate-200 dark:border-slate-800">
        <button type="button" onclick="switchViewTab('weekly')" id="tab-weekly-mobile" class="py-2 rounded-xl text-xs font-bold transition accent-bg text-white">주간 계획</button>
        <button type="button" onclick="switchViewTab('category')" id="tab-category-mobile" class="py-2 rounded-xl text-xs font-semibold transition text-slate-600 dark:text-slate-300">카테고리별</button>
        <button type="button" onclick="switchViewTab('tags')" id="tab-tags-mobile" class="py-2 rounded-xl text-xs font-semibold transition text-slate-600 dark:text-slate-300">태그별</button>
      </div>

      <!-- 공통 필터 & 툴바 -->
      <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 border border-slate-200 dark:border-slate-800 shadow-sm space-y-3">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5" id="globalCategoryFilterBar"></div>
          <div class="flex flex-wrap items-center gap-2 shrink-0">
            <button type="button" onclick="openReminderCenter()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-amber-50 dark:bg-amber-500/15 text-amber-700 dark:text-amber-300 text-xs font-bold border border-amber-200/70 dark:border-amber-500/30 hover:bg-amber-100 transition">
              <i data-lucide="bell-ring" class="w-3.5 h-3.5"></i>
              <span id="reminderSummaryChip">오늘 알림 0건</span>
            </button>
            <button type="button" onclick="openBackupModal()" class="md:hidden inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 text-xs font-bold">
              <i data-lucide="database" class="w-3.5 h-3.5"></i>
              <span>백업</span>
            </button>
          </div>
        </div>

        <div class="pt-2.5 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between gap-2">
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar flex-1" id="globalTagFilterBar"></div>
          <button type="button" id="resetFilterBtn" onclick="resetAllFilters()" class="hidden shrink-0 text-xs font-bold text-rose-600 dark:text-rose-400 hover:underline px-2 py-1">
            필터 초기화
          </button>
        </div>
      </div>

      <!-- ==================== VIEW 1: 주간 계획 ==================== -->
      <section id="view-weekly" class="animate-fade-up space-y-6">
        <!-- 주간 요약 & 이번 주 목표 (최대 10개) -->
        <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200 dark:border-slate-800 shadow-sm space-y-5">
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div>
              <div class="flex items-center gap-2 text-xs font-bold accent-text uppercase tracking-wider mb-1">
                <i data-lucide="calendar" class="w-3.5 h-3.5"></i>
                <span id="weekSubtitleLabel">2026년 11월</span>
              </div>
              <div class="flex items-center flex-wrap gap-3">
                <h2 id="weekRangeHeading" class="text-xl sm:text-2xl font-bold">11월 23일 — 11월 29일</h2>
                <div class="flex items-center bg-slate-100 dark:bg-slate-800 rounded-xl p-1">
                  <button type="button" onclick="shiftWeek(-1)" class="p-1.5 rounded-lg hover:bg-white dark:hover:bg-slate-700 transition" title="이전 주">
                    <i data-lucide="chevron-left" class="w-4 h-4"></i>
                  </button>
                  <button type="button" onclick="resetToCurrentWeek()" class="px-2.5 py-1 text-xs font-bold hover:bg-white dark:hover:bg-slate-700 rounded-lg transition">
                    이번 주
                  </button>
                  <button type="button" onclick="shiftWeek(1)" class="p-1.5 rounded-lg hover:bg-white dark:hover:bg-slate-700 transition" title="다음 주">
                    <i data-lucide="chevron-right" class="w-4 h-4"></i>
                  </button>
                </div>
              </div>
            </div>

            <div class="w-full lg:w-80 bg-slate-50 dark:bg-slate-800/70 p-3.5 rounded-xl border border-slate-100 dark:border-slate-800">
              <div class="flex items-center justify-between text-xs font-semibold mb-1.5">
                <span class="text-slate-600 dark:text-slate-300">주간 할 일 달성률</span>
                <span id="weeklyCompletionLabel" class="accent-text font-extrabold">0% (0/0)</span>
              </div>
              <div class="w-full h-2.5 bg-slate-200 dark:bg-slate-700 rounded-full overflow-hidden">
                <div id="weeklyCompletionBar" class="h-full accent-bg rounded-full transition-all duration-300" style="width: 0%"></div>
              </div>
            </div>
          </div>

          <!-- 이번 주 목표 (최대 10개, 카테고리별 추가 & 드래그) -->
          <div class="pt-5 border-t border-slate-100 dark:border-slate-800">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-3">
              <div class="flex items-center flex-wrap gap-2">
                <h3 class="text-sm font-bold flex items-center gap-2">
                  <span class="w-5 h-5 rounded-md bg-amber-100 dark:bg-amber-500/20 text-amber-600 dark:text-amber-400 flex items-center justify-center">
                    <i data-lucide="target" class="w-3.5 h-3.5"></i>
                  </span>
                  <span>이번 주 목표</span>
                </h3>
                <span id="weeklyGoalsCountBadge" class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-amber-100 dark:bg-amber-500/20 text-amber-800 dark:text-amber-300">
                  0 / 10
                </span>
                <span class="hidden lg:inline text-[11px] text-slate-400">
                  · 요일 컬럼에 드래그해 일정 배치 · 카드 위로 드래그하면 하위 할일로 편입
                </span>
              </div>

              <div class="flex items-center gap-2">
                <select id="quickGoalCategorySelect" class="bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-2.5 py-1.5 text-xs font-bold focus:outline-none"></select>
                <button type="button" id="addWeeklyGoalBtn" onclick="openGoalModal()" class="px-3 py-1.5 rounded-xl accent-bg text-white text-xs font-bold flex items-center gap-1 shadow-sm transition">
                  <i data-lucide="plus" class="w-3.5 h-3.5"></i>
                  <span>목표 추가</span>
                </button>
              </div>
            </div>

            <!-- 목표 드롭존 (상위 목표 추가 및 하위 할일 승격 대상) -->
            <div id="weeklyGoalsDropZone" data-drop-zone="goals-zone" class="dnd-dropzone rounded-2xl border-2 border-dashed border-transparent p-1 transition">
              <div id="weeklyGoalsContainer" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3"></div>
            </div>
          </div>
        </div>

        <!-- 모바일 요일 선택기 -->
        <div class="md:hidden">
          <div class="flex items-center justify-between gap-1.5 overflow-x-auto no-scrollbar pb-1" id="mobileDaySelector"></div>
        </div>

        <!-- 요일별 실행 계획 헤더 -->
        <div class="flex items-center justify-between gap-2">
          <h3 class="font-bold text-base flex items-center gap-2">
            <span>요일별 실행 계획</span>
            <span id="weeklyTasksCountBadge" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-300">0건</span>
          </h3>
          <div class="flex items-center gap-2">
            <button type="button" id="mobileAllDaysToggleBtn" onclick="toggleMobileAllDays()" class="md:hidden text-xs font-semibold px-3 py-1.5 rounded-xl bg-slate-200/70 dark:bg-slate-800 text-slate-700 dark:text-slate-300">
              전체 요일 보기
            </button>
            <button type="button" onclick="openTaskModal()" class="accent-bg text-white text-xs sm:text-sm font-bold px-3.5 py-2 rounded-xl shadow-sm flex items-center gap-1.5 transition">
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span>할 일 추가</span>
            </button>
          </div>
        </div>

        <!-- 월~일 7일 그리드 -->
        <div id="weeklyDaysGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </section>

      <!-- ==================== VIEW 2: 카테고리별 보기 ==================== -->
      <section id="view-category" class="hidden animate-fade-up space-y-6">
        <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <span class="text-xs font-bold accent-text uppercase tracking-wider">CATEGORY BOARD</span>
            <h2 class="text-xl sm:text-2xl font-bold mt-0.5">카테고리별 목표 & 일정</h2>
            <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1">카드를 다른 카테고리로 드래그하면 분류가 즉시 변경됩니다.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" onclick="openCategoryModal()" class="bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 text-xs sm:text-sm font-bold px-3.5 py-2.5 rounded-xl flex items-center gap-1.5 transition">
              <i data-lucide="folder-plus" class="w-4 h-4"></i>
              <span>카테고리 추가</span>
            </button>
            <button type="button" onclick="openTaskModal()" class="accent-bg text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-xl shadow-sm flex items-center gap-1.5 transition">
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span>새 일정 추가</span>
            </button>
          </div>
        </div>

        <div id="categorySummaryCards" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3"></div>
        <div id="categoryBoardColumns" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </section>

      <!-- ==================== VIEW 3: 태그별 보기 ==================== -->
      <section id="view-tags" class="hidden animate-fade-up space-y-6">
        <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200 dark:border-slate-800 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <span class="text-xs font-bold accent-text uppercase tracking-wider">TAG EXPLORER</span>
            <h2 class="text-xl sm:text-2xl font-bold mt-0.5">#태그별 목표 & 일정 모아보기</h2>
            <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-1">태그를 클릭해 필터링하거나 새 태그를 추가·관리하세요.</p>
          </div>
          <button type="button" onclick="openTagManagerModal()" class="accent-bg text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-xl shadow-sm flex items-center gap-1.5 self-start sm:self-auto">
            <i data-lucide="tags" class="w-4 h-4"></i>
            <span>태그 추가/관리</span>
          </button>
        </div>

        <div id="tagExplorerGroups" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
      </section>

    </div>
  </main>

  <!-- ==================== 모바일 하단 바 ==================== -->
  <nav class="md:hidden fixed bottom-0 inset-x-0 bg-white/95 dark:bg-slate-900/95 backdrop-blur-lg border-t border-slate-200 dark:border-slate-800 z-30 px-2 py-2 flex items-center justify-around">
    <button type="button" onclick="switchViewTab('weekly')" class="flex flex-col items-center gap-1 py-1 px-3 rounded-xl text-xs font-bold accent-text">
      <i data-lucide="calendar-days" class="w-5 h-5"></i>
      <span class="text-[10px]">주간</span>
    </button>
    <button type="button" onclick="openTaskModal()" class="w-12 h-12 -mt-6 rounded-full accent-bg text-white shadow-lg flex items-center justify-center active:scale-95 transition" title="할 일 추가">
      <i data-lucide="plus" class="w-6 h-6"></i>
    </button>
    <button type="button" onclick="switchViewTab('category')" class="flex flex-col items-center gap-1 py-1 px-3 rounded-xl text-xs font-medium text-slate-500 dark:text-slate-400">
      <i data-lucide="folder-kanban" class="w-5 h-5"></i>
      <span class="text-[10px]">카테고리</span>
    </button>
    <button type="button" onclick="switchViewTab('tags')" class="flex flex-col items-center gap-1 py-1 px-3 rounded-xl text-xs font-medium text-slate-500 dark:text-slate-400">
      <i data-lucide="hash" class="w-5 h-5"></i>
      <span class="text-[10px]">태그</span>
    </button>
  </nav>

  <!-- ==================== 모달 1: 이번 주 목표 추가/수정 ==================== -->
  <div id="goalModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-lg rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h3 id="goalModalTitle" class="text-lg font-bold">이번 주 목표 추가</h3>
        <button type="button" onclick="closeModal('goalModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="handleGoalSubmit(event)" class="space-y-4">
        <input type="hidden" id="goalIdInput" />
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">목표 내용 *</label>
          <input type="text" id="goalTitleInput" required placeholder="예: 타입스크립트 강의 완강하기" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">카테고리</label>
            <select id="goalCategoryInput" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2.5 text-sm focus:outline-none"></select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">리마인더 시각 (선택)</label>
            <div class="flex items-center gap-2">
              <input type="time" id="goalReminderTimeInput" class="flex-1 bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none" />
              <label class="inline-flex items-center gap-1 text-xs font-semibold cursor-pointer shrink-0">
                <input type="checkbox" id="goalReminderActiveInput" class="w-4 h-4 accent-indigo-600 rounded" />
                <span>활성</span>
              </label>
            </div>
          </div>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">태그 (쉼표 구분)</label>
          <input type="text" id="goalTagsInput" placeholder="예: 중요, 집중, 공부" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">하위 할일 초기 항목 (줄바꿈 또는 쉼표로 구분, 선택)</label>
          <textarea id="goalSubtasksInput" rows="2" placeholder="1강~3강 시청&#10;실습 코드 작성" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-xs sm:text-sm focus:outline-none"></textarea>
        </div>
        <div class="pt-2 flex gap-2">
          <button type="button" onclick="closeModal('goalModal')" class="flex-1 py-3 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-semibold">취소</button>
          <button type="submit" class="flex-1 py-3 rounded-xl accent-bg text-white text-sm font-bold shadow-sm">저장하기</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== 모달 2: 요일별 할 일 추가/수정 ==================== -->
  <div id="taskModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-lg rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h3 id="taskModalTitle" class="text-lg font-bold">요일별 할 일 추가</h3>
        <button type="button" onclick="closeModal('taskModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="handleTaskSubmit(event)" class="space-y-4">
        <input type="hidden" id="taskIdInput" />
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">할 일 제목 *</label>
          <input type="text" id="taskTitleInput" required placeholder="예: 주간 보고서 작성 및 검토" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none" />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">요일</label>
            <select id="taskDayInput" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2.5 text-sm focus:outline-none">
              <option value="0">월요일</option>
              <option value="1">화요일</option>
              <option value="2">수요일</option>
              <option value="3">목요일</option>
              <option value="4">금요일</option>
              <option value="5">토요일</option>
              <option value="6">일요일</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">카테고리</label>
            <select id="taskCategoryInput" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2.5 text-sm focus:outline-none"></select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">우선순위</label>
            <select id="taskPriorityInput" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2.5 text-sm focus:outline-none">
              <option value="high">상 (높음)</option>
              <option value="medium" selected>중 (보통)</option>
              <option value="low">하 (낮음)</option>
            </select>
          </div>
        </div>
        <div class="bg-amber-50/70 dark:bg-amber-950/25 rounded-xl p-3.5 border border-amber-200/70 dark:border-amber-800/40 space-y-2">
          <div class="flex items-center justify-between">
            <label class="text-xs font-bold text-amber-800 dark:text-amber-300 flex items-center gap-1.5">
              <i data-lucide="bell" class="w-3.5 h-3.5"></i>
              <span>시간 리마인더</span>
            </label>
            <label class="inline-flex items-center gap-1.5 text-xs font-bold cursor-pointer">
              <input type="checkbox" id="taskReminderActiveInput" class="w-4 h-4 accent-indigo-600 rounded" />
              <span>알림 켜기</span>
            </label>
          </div>
          <input type="time" id="taskReminderTimeInput" class="w-full bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2 text-sm focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">태그 (쉼표 구분)</label>
          <input type="text" id="taskTagsInput" placeholder="예: 중요, 아이폰, 노트북" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">메모</label>
          <input type="text" id="taskMemoInput" placeholder="참고 메모" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>
        <div class="pt-2 flex gap-2">
          <button type="button" onclick="closeModal('taskModal')" class="flex-1 py-3 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-semibold">취소</button>
          <button type="submit" class="flex-1 py-3 rounded-xl accent-bg text-white text-sm font-bold shadow-sm">저장하기</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== 모달 3: GitHub 저장소 직접 연동 ==================== -->
  <div id="githubModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-lg rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold flex items-center gap-2">
          <i data-lucide="git-branch" class="w-5 h-5 accent-text"></i>
          <span>GitHub 저장소 직접 연동</span>
        </h3>
        <button type="button" onclick="closeModal('githubModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div class="space-y-3.5">
        <div class="p-3 rounded-xl bg-indigo-50/70 dark:bg-indigo-950/30 border border-indigo-200/70 dark:border-indigo-800/50 text-xs text-slate-700 dark:text-slate-200 leading-relaxed">
          외부 중계 서버 없이 GitHub Contents API로 <strong>data/plan.json</strong>을 직접 읽고 씁니다.
          <strong>Personal Access Token(PAT)</strong>은 이 기기 브라우저의 <code>localStorage</code>에만 저장됩니다.
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1">저장소 (owner/repo) *</label>
          <input type="text" id="ghRepoInput" placeholder="예: myusername/myplan" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1">브랜치</label>
            <input type="text" id="ghBranchInput" placeholder="main" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1">파일 경로</label>
            <input type="text" id="ghPathInput" placeholder="data/plan.json" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1">Personal Access Token (Contents Read & Write)</label>
          <input type="password" id="ghTokenInput" placeholder="github_pat_... 또는 ghp_..." class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>

        <label class="flex items-center gap-2 text-xs font-bold cursor-pointer pt-1">
          <input type="checkbox" id="ghAutoSaveCheckbox" class="w-4 h-4 accent-indigo-600 rounded" />
          <span>변경 시 GitHub 저장소에 자동 저장 (Auto-Save)</span>
        </label>

        <div id="ghTestResultBox" class="hidden p-3 rounded-xl text-xs font-semibold border"></div>

        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 pt-2">
          <button type="button" onclick="saveGitHubConfigFromModal(true)" class="py-2.5 px-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold">
            연결 테스트
          </button>
          <button type="button" onclick="saveGitHubConfigFromModal(false); pullFromGitHub();" class="py-2.5 px-2.5 rounded-xl bg-indigo-50 dark:bg-indigo-500/20 text-indigo-700 dark:text-indigo-300 text-xs font-bold">
            불러오기
          </button>
          <button type="button" onclick="saveGitHubConfigFromModal(false); pushToGitHub(true);" class="py-2.5 px-2.5 rounded-xl accent-bg text-white text-xs font-bold">
            저장(Push)
          </button>
          <button type="button" onclick="clearGitHubConnection()" class="py-2.5 px-2.5 rounded-xl bg-rose-50 dark:bg-rose-950/40 text-rose-600 dark:text-rose-400 text-xs font-bold">
            연결 해제
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 모달 4: 홈페이지 꾸미기 ==================== -->
  <div id="customizeModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold flex items-center gap-2">
          <i data-lucide="palette" class="w-5 h-5 accent-text"></i>
          <span>홈페이지 꾸미기</span>
        </h3>
        <button type="button" onclick="closeModal('customizeModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">사이트 이름</label>
          <input type="text" id="customSiteNameInput" maxlength="24" placeholder="MyPlan" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">부제 / 슬로건</label>
          <input type="text" id="customSubtitleInput" maxlength="40" placeholder="주간 · 카테고리 · 태그 플래너" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-2">포인트 테마 컬러</label>
          <div id="accentPresetButtons" class="grid grid-cols-3 gap-2"></div>
        </div>
        <button type="button" onclick="saveCustomizationFromModal()" class="w-full py-3 rounded-xl accent-bg text-white text-sm font-bold shadow-sm">
          적용하기
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 모달 5: 카테고리 추가 ==================== -->
  <div id="categoryModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-sm rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold">새 카테고리 추가</h3>
        <button type="button" onclick="closeModal('categoryModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="handleCategoryCreate(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-1.5">카테고리 이름 *</label>
          <input type="text" id="newCategoryNameInput" required placeholder="예: 사이드프로젝트, 독서" class="w-full bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-500 dark:text-slate-400 mb-2">색상</label>
          <div id="newCategoryColorChoices" class="flex items-center gap-2 flex-wrap"></div>
          <input type="hidden" id="newCategoryColorVal" value="indigo" />
        </div>
        <div class="flex gap-2 pt-1">
          <button type="button" onclick="closeModal('categoryModal')" class="flex-1 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-sm font-semibold">취소</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl accent-bg text-white text-sm font-bold">추가</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== 모달 6: 태그 관리 ==================== -->
  <div id="tagManagerModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up max-h-[88vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold flex items-center gap-2">
          <i data-lucide="tags" class="w-5 h-5 accent-text"></i>
          <span>태그 관리</span>
        </h3>
        <button type="button" onclick="closeModal('tagManagerModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <form onsubmit="handleTagCreateModal(event)" class="flex gap-2 mb-4">
        <input type="text" id="newTagNameModalInput" placeholder="새 태그 이름 (예: 중요, 아이폰)" class="flex-1 bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm focus:outline-none" />
        <button type="submit" class="px-4 py-2 rounded-xl accent-bg text-white text-xs font-bold shrink-0">추가</button>
      </form>
      <div id="tagManagerRows" class="space-y-2"></div>
    </div>
  </div>

  <!-- ==================== 모달 7: 시간 리마인더 센터 ==================== -->
  <div id="reminderCenterModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up max-h-[88vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold flex items-center gap-2">
          <i data-lucide="bell-ring" class="w-5 h-5 text-amber-500"></i>
          <span>시간 리마인더</span>
        </h3>
        <button type="button" onclick="closeModal('reminderCenterModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 mb-4">
        <label class="inline-flex items-center gap-2 text-xs font-bold cursor-pointer">
          <input type="checkbox" id="chimeToggleCheckbox" onchange="toggleChimeBell(this.checked)" class="w-4 h-4 accent-indigo-600 rounded" />
          <span>차임벨 사운드</span>
        </label>
        <div class="flex items-center gap-1.5">
          <button type="button" onclick="requestBrowserNotificationPerm()" class="px-2.5 py-1.5 rounded-lg bg-slate-200 dark:bg-slate-700 text-xs font-bold">알림 권한</button>
          <button type="button" onclick="triggerSampleAlarm()" class="px-2.5 py-1.5 rounded-lg bg-amber-100 dark:bg-amber-500/20 text-amber-800 dark:text-amber-300 text-xs font-bold">테스트 알림</button>
        </div>
      </div>
      <div id="reminderItemsList" class="space-y-2"></div>
    </div>
  </div>

  <!-- ==================== 모달 8: 백업 / 복원 / 샘플 초기화 ==================== -->
  <div id="backupModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white dark:bg-slate-900 w-full sm:max-w-md rounded-t-3xl sm:rounded-2xl p-6 border border-slate-200 dark:border-slate-800 shadow-2xl animate-fade-up">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold flex items-center gap-2">
          <i data-lucide="database" class="w-5 h-5 accent-text"></i>
          <span>JSON 백업 & 데이터 관리</span>
        </h3>
        <button type="button" onclick="closeModal('backupModal')" class="p-1.5 rounded-xl text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div class="space-y-3">
        <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed">
          전체 플래너 데이터를 JSON 파일로 내보내거나 가져올 수 있습니다.
        </p>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" onclick="exportPlanJson()" class="py-2.5 px-3 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold flex items-center justify-center gap-1.5">
            <i data-lucide="download" class="w-4 h-4 accent-text"></i>
            <span>JSON 내보내기</span>
          </button>
          <label class="py-2.5 px-3 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-xs font-bold flex items-center justify-center gap-1.5 cursor-pointer">
            <i data-lucide="upload" class="w-4 h-4 text-emerald-600"></i>
            <span>JSON 가져오기</span>
            <input type="file" accept="application/json,.json" onchange="importPlanJson(event)" class="hidden" />
          </label>
        </div>
        <div class="pt-3 border-t border-slate-100 dark:border-slate-800">
          <button type="button" onclick="resetToSampleData()" class="w-full py-2.5 px-3 rounded-xl bg-rose-50 dark:bg-rose-950/40 hover:bg-rose-100 text-rose-600 dark:text-rose-400 text-xs font-bold flex items-center justify-center gap-1.5">
            <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
            <span>샘플 데이터로 초기화</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 토스트 컨테이너 -->
  <div id="toastContainer" class="fixed top-16 md:top-6 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs"></div>

  <!-- ==================== 애플리케이션 스크립트 ==================== -->
  <script>
    const MAX_WEEKLY_GOALS = 10;
    const DAY_NAMES = ['월요일', '화요일', '수요일', '목요일', '금요일', '토요일', '일요일'];
    const DAY_SHORT = ['월', '화', '수', '목', '금', '토', '일'];
    const DEFAULT_CATEGORIES = ['업무/학업', '건강/운동', '재테크', '자기계발', '취미/생활'];
    const DEFAULT_CAT_COLORS = {
      '업무/학업': 'indigo',
      '건강/운동': 'emerald',
      '재테크': 'amber',
      '자기계발': 'violet',
      '취미/생활': 'rose'
    };
    const COLOR_MAP = {
      indigo: { dot: 'bg-indigo-500', pill: 'bg-indigo-100 text-indigo-700 dark:bg-indigo-500/20 dark:text-indigo-300', bar: 'bg-indigo-600' },
      emerald: { dot: 'bg-emerald-500', pill: 'bg-emerald-100 text-emerald-700 dark:bg-emerald-500/20 dark:text-emerald-300', bar: 'bg-emerald-600' },
      amber: { dot: 'bg-amber-500', pill: 'bg-amber-100 text-amber-800 dark:bg-amber-500/20 dark:text-amber-300', bar: 'bg-amber-500' },
      violet: { dot: 'bg-violet-500', pill: 'bg-violet-100 text-violet-700 dark:bg-violet-500/20 dark:text-violet-300', bar: 'bg-violet-600' },
      rose: { dot: 'bg-rose-500', pill: 'bg-rose-100 text-rose-700 dark:bg-rose-500/20 dark:text-rose-300', bar: 'bg-rose-600' },
      sky: { dot: 'bg-sky-500', pill: 'bg-sky-100 text-sky-700 dark:bg-sky-500/20 dark:text-sky-300', bar: 'bg-sky-600' }
    };
    const ACCENT_PRESETS = [
      { key: 'indigo', label: 'Indigo', primary: '#4f46e5', secondary: '#6366f1', soft: 'rgba(79,70,229,0.12)', ring: 'rgba(79,70,229,0.28)' },
      { key: 'emerald', label: 'Emerald', primary: '#059669', secondary: '#10b981', soft: 'rgba(5,150,105,0.12)', ring: 'rgba(5,150,105,0.28)' },
      { key: 'rose', label: 'Rose', primary: '#e11d48', secondary: '#f43f5e', soft: 'rgba(225,29,72,0.12)', ring: 'rgba(225,29,72,0.28)' },
      { key: 'amber', label: 'Amber', primary: '#d97706', secondary: '#f59e0b', soft: 'rgba(217,119,6,0.14)', ring: 'rgba(217,119,6,0.28)' },
      { key: 'sky', label: 'Sky', primary: '#0284c7', secondary: '#0ea5e9', soft: 'rgba(2,132,199,0.12)', ring: 'rgba(2,132,199,0.28)' },
      { key: 'slate', label: 'Slate', primary: '#334155', secondary: '#475569', soft: 'rgba(51,65,85,0.14)', ring: 'rgba(51,65,85,0.28)' }
    ];

    const STORAGE_KEYS = {
      PLAN: 'myplan_data_v1',
      GH_CONFIG: 'myplan_github_config_v1',
      GH_SHA: 'myplan_github_sha_v1'
    };

    function uid(prefix = 'id') {
      return `${prefix}_${Date.now().toString(36)}_${Math.random().toString(36).slice(2, 7)}`;
    }

    function getMonday(dateObj) {
      const d = new Date(dateObj);
      const day = d.getDay();
      const diff = d.getDate() - day + (day === 0 ? -6 : 1);
      d.setDate(diff);
      d.setHours(0, 0, 0, 0);
      return d;
    }

    function formatWeekKey(mondayDate) {
      const y = mondayDate.getFullYear();
      const m = String(mondayDate.getMonth() + 1).padStart(2, '0');
      const d = String(mondayDate.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function getTodayDayIndex() {
      const d = new Date().getDay();
      return d === 0 ? 6 : d - 1;
    }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function escapeJs(str) {
      if (str === null || str === undefined) return '';
      return String(str).replace(/\\/g, '\\\\').replace(/'/g, "\\'");
    }

    function normalizeSubtask(st) {
      return {
        id: st.id || uid('sub'),
        title: String(st.title || '').trim(),
        done: Boolean(st.done)
      };
    }

    function normalizeGoal(g) {
      return {
        id: g.id || uid('goal'),
        title: String(g.title || '').trim(),
        category: g.category || DEFAULT_CATEGORIES[0],
        tags: Array.isArray(g.tags) ? g.tags.map(t => String(t).replace(/^#+/, '').trim()).filter(Boolean) : [],
        reminderTime: g.reminderTime ? String(g.reminderTime) : '',
        reminderActive: Boolean(g.reminderActive && g.reminderTime),
        done: Boolean(g.done),
        subtasks: Array.isArray(g.subtasks) ? g.subtasks.map(normalizeSubtask).filter(s => s.title) : []
      };
    }

    function normalizeTask(tk) {
      return {
        id: tk.id || uid('task'),
        day: Math.max(0, Math.min(6, Number(tk.day) || 0)),
        category: tk.category || DEFAULT_CATEGORIES[0],
        title: String(tk.title || '').trim(),
        priority: ['high', 'medium', 'low'].includes(tk.priority) ? tk.priority : 'medium',
        tags: Array.isArray(tk.tags) ? tk.tags.map(t => String(t).replace(/^#+/, '').trim()).filter(Boolean) : [],
        reminderTime: tk.reminderTime ? String(tk.reminderTime) : '',
        reminderActive: Boolean(tk.reminderActive && tk.reminderTime),
        memo: String(tk.memo || '').trim(),
        done: Boolean(tk.done),
        subtasks: Array.isArray(tk.subtasks) ? tk.subtasks.map(normalizeSubtask).filter(s => s.title) : []
      };
    }

    function createSamplePlanData() {
      const currentWk = formatWeekKey(getMonday(new Date()));
      return {
        version: 1,
        updatedAt: new Date().toISOString(),
        appearance: {
          siteName: 'MyPlan',
          subtitle: '주간 · 카테고리 · 태그 플래너',
          accent: 'indigo',
          darkMode: false
        },
        reminderSettings: {
          chimeEnabled: true
        },
        categories: [...DEFAULT_CATEGORIES],
        categoryColors: { ...DEFAULT_CAT_COLORS },
        tags: ['중요', '집중', '건강', '아이폰', '노트북'],
        weeks: {
          [currentWk]: {
            goals: [
              normalizeGoal({
                id: 'g_1',
                title: '주간 핵심 프로젝트 1차 마일스톤 완료',
                category: '업무/학업',
                tags: ['중요', '노트북'],
                reminderTime: '09:30',
                reminderActive: true,
                done: false,
                subtasks: [
                  { id: 's_1', title: '요구사항 체크리스트 정리', done: true },
                  { id: 's_2', title: '핵심 기능 구현 및 테스트', done: false }
                ]
              }),
              normalizeGoal({
                id: 'g_2',
                title: '주 3회 규칙적인 유산소 & 근력 운동',
                category: '건강/운동',
                tags: ['건강', '아이폰'],
                reminderTime: '18:30',
                reminderActive: true,
                done: false,
                subtasks: [
                  { id: 's_3', title: '러닝 30분 기록', done: false }
                ]
              }),
              normalizeGoal({
                id: 'g_3',
                title: '가계부 점검 및 월간 예산 리밸런싱',
                category: '재테크',
                tags: ['집중'],
                reminderTime: '',
                reminderActive: false,
                done: true,
                subtasks: []
              })
            ],
            tasks: [
              normalizeTask({
                id: 'tk_1',
                day: 0,
                category: '업무/학업',
                title: '월간 기획안 초안 작성',
                priority: 'high',
                tags: ['중요', '노트북'],
                reminderTime: '10:00',
                reminderActive: true,
                memo: '노트북에서 작업',
                done: false,
                subtasks: [
                  { id: 's_4', title: '레퍼런스 자료 수집', done: true },
                  { id: 's_5', title: '목차 및 일정표 구성', done: false }
                ]
              }),
              normalizeTask({
                id: 'tk_2',
                day: 2,
                category: '건강/운동',
                title: '저녁 조깅 4km',
                priority: 'medium',
                tags: ['건강', '아이폰'],
                reminderTime: '19:00',
                reminderActive: true,
                memo: '',
                done: false,
                subtasks: []
              }),
              normalizeTask({
                id: 'tk_3',
                day: 4,
                category: '자기계발',
                title: '기술 블로그 글 발행',
                priority: 'low',
                tags: ['집중', '노트북'],
                reminderTime: '',
                reminderActive: false,
                memo: '',
                done: false,
                subtasks: []
              })
            ]
          }
        }
      };
    }

    function loadGitHubConfig() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.GH_CONFIG);
        if (!raw) return { repo: '', branch: 'main', path: 'data/plan.json', token: '', autoSave: false };
        const parsed = JSON.parse(raw);
        return {
          repo: String(parsed.repo || '').trim(),
          branch: String(parsed.branch || 'main').trim() || 'main',
          path: String(parsed.path || 'data/plan.json').trim() || 'data/plan.json',
          token: String(parsed.token || '').trim(),
          autoSave: Boolean(parsed.autoSave)
        };
      } catch (e) {
        return { repo: '', branch: 'main', path: 'data/plan.json', token: '', autoSave: false };
      }
    }

    function saveGitHubConfig(cfg) {
      localStorage.setItem(STORAGE_KEYS.GH_CONFIG, JSON.stringify({
        repo: String(cfg.repo || '').trim(),
        branch: String(cfg.branch || 'main').trim() || 'main',
        path: String(cfg.path || 'data/plan.json').trim() || 'data/plan.json',
        token: String(cfg.token || '').trim(),
        autoSave: Boolean(cfg.autoSave)
      }));
    }

    function getStoredFileSha() {
      try { return localStorage.getItem(STORAGE_KEYS.GH_SHA) || ''; } catch (e) { return ''; }
    }

    function setStoredFileSha(sha) {
      try {
        if (sha) localStorage.setItem(STORAGE_KEYS.GH_SHA, sha);
        else localStorage.removeItem(STORAGE_KEYS.GH_SHA);
      } catch (e) {}
    }

    const appState = {
      activeView: 'weekly', // 'weekly' | 'category' | 'tags'
      currentMonday: getMonday(new Date()),
      selectedMobileDay: getTodayDayIndex(),
      mobileShowAllDays: false,
      selectedCategoryFilter: '전체',
      selectedTagFilter: '전체',
      ghConfig: loadGitHubConfig(),
      lastSavedAt: '',
      firedAlarmKeys: {},
      activeAlarms: [],
      inlineSubtaskInputs: {}, // { [parentId]: draftText }
      data: createSamplePlanData()
    };

    function normalizePlanData(raw) {
      const base = createSamplePlanData();
      if (!raw || typeof raw !== 'object') return base;

      const appearance = {
        siteName: String(raw.appearance?.siteName || base.appearance.siteName).trim() || 'MyPlan',
        subtitle: String(raw.appearance?.subtitle || base.appearance.subtitle).trim(),
        accent: ACCENT_PRESETS.some(a => a.key === raw.appearance?.accent) ? raw.appearance.accent : 'indigo',
        darkMode: Boolean(raw.appearance?.darkMode)
      };

      const categories = Array.isArray(raw.categories) && raw.categories.length > 0
        ? Array.from(new Set(raw.categories.map(c => String(c).trim()).filter(Boolean)))
        : [...DEFAULT_CATEGORIES];

      const categoryColors = { ...DEFAULT_CAT_COLORS, ...(raw.categoryColors || {}) };
      categories.forEach(c => {
        if (!categoryColors[c]) categoryColors[c] = 'indigo';
      });

      const tags = Array.isArray(raw.tags)
        ? Array.from(new Set(raw.tags.map(t => String(t).replace(/^#+/, '').trim()).filter(Boolean)))
        : [...base.tags];

      const weeks = {};
      if (raw.weeks && typeof raw.weeks === 'object') {
        Object.entries(raw.weeks).forEach(([wk, wObj]) => {
          const goals = Array.isArray(wObj?.goals)
            ? wObj.goals.map(normalizeGoal).filter(g => g.title).slice(0, MAX_WEEKLY_GOALS)
            : [];
          const tasks = Array.isArray(wObj?.tasks)
            ? wObj.tasks.map(normalizeTask).filter(t => t.title)
            : [];
          weeks[wk] = { goals, tasks };
        });
      }

      const normalized = {
        version: 1,
        updatedAt: raw.updatedAt || new Date().toISOString(),
        appearance,
        reminderSettings: {
          chimeEnabled: raw.reminderSettings?.chimeEnabled !== false
        },
        categories,
        categoryColors,
        tags,
        weeks
      };
      ensureCurrentWeekExists(normalized);
      collectTagsFromState(normalized);
      return normalized;
    }

    function ensureCurrentWeekExists(targetData = appState.data, wkKey = formatWeekKey(appState.currentMonday)) {
      if (!targetData.weeks) targetData.weeks = {};
      if (!targetData.weeks[wkKey]) {
        targetData.weeks[wkKey] = { goals: [], tasks: [] };
      } else {
        targetData.weeks[wkKey].goals = (targetData.weeks[wkKey].goals || []).map(normalizeGoal).slice(0, MAX_WEEKLY_GOALS);
        targetData.weeks[wkKey].tasks = (targetData.weeks[wkKey].tasks || []).map(normalizeTask);
      }
      return targetData.weeks[wkKey];
    }

    function getActiveWeek() {
      return ensureCurrentWeekExists(appState.data, formatWeekKey(appState.currentMonday));
    }

    function collectTagsFromState(d = appState.data) {
      const set = new Set(d.tags || []);
      Object.values(d.weeks || {}).forEach(w => {
        (w.goals || []).forEach(g => (g.tags || []).forEach(t => set.add(t)));
        (w.tasks || []).forEach(tk => (tk.tags || []).forEach(t => set.add(t)));
      });
      d.tags = Array.from(set);
    }

    function saveLocalState() {
      appState.data.updatedAt = new Date().toISOString();
      try {
        localStorage.setItem(STORAGE_KEYS.PLAN, JSON.stringify(appState.data));
        appState.lastSavedAt = new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' });
      } catch (e) {
        console.error('localStorage save error:', e);
      }
    }

    function loadLocalState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.PLAN);
        if (raw) {
          appState.data = normalizePlanData(JSON.parse(raw));
          appState.lastSavedAt = '복원됨';
          return true;
        }
      } catch (e) {
        console.error('localStorage load error:', e);
      }
      appState.data = createSamplePlanData();
      saveLocalState();
      return false;
    }

    // ==================== 저장 & GitHub Contents API 연동 ====================
    async function commitChanges(toastText = null, skipAutoGitHub = false) {
      collectTagsFromState();
      ensureCurrentWeekExists();
      saveLocalState();
      applyAppearance();
      renderAll();

      if (toastText) showToast(toastText, 'success');

      if (!skipAutoGitHub && appState.ghConfig.autoSave && appState.ghConfig.repo && appState.ghConfig.token) {
        await pushToGitHub(false);
      }
    }

    function showStatusBanner(title, detail) {
      document.getElementById('statusBannerTitle').textContent = title;
      document.getElementById('statusBannerDetail').textContent = detail;
      document.getElementById('statusBanner').classList.remove('hidden');
      lucide.createIcons();
    }

    function hideStatusBanner() {
      document.getElementById('statusBanner').classList.add('hidden');
    }

    function updateSyncIndicators(tone, badgeText, detailText) {
      const dotCls = {
        ok: 'bg-emerald-500',
        sync: 'bg-amber-400 animate-pulse',
        local: 'bg-sky-500',
        err: 'bg-rose-500'
      }[tone] || 'bg-slate-400';

      ['Desktop', 'Mobile'].forEach(suf => {
        const dot = document.getElementById(`syncDot${suf}`);
        const badge = document.getElementById(`syncBadge${suf}`);
        const detail = document.getElementById(`syncDetail${suf}`);
        if (dot) dot.className = `${suf === 'Desktop' ? 'w-2 h-2' : 'w-1.5 h-1.5'} rounded-full shrink-0 ${dotCls}`;
        if (badge) badge.textContent = badgeText;
        if (detail) detail.textContent = detailText;
      });
    }

    function refreshSyncIndicatorFromConfig() {
      const cfg = appState.ghConfig;
      if (!cfg.repo || !cfg.token) {
        updateSyncIndicators('local', '로컬 저장됨', `기기 저장 완료${appState.lastSavedAt ? ' · ' + appState.lastSavedAt : ''}`);
      } else {
        updateSyncIndicators('ok', 'GitHub 연결됨', `${cfg.repo} (${cfg.branch}:${cfg.path})`);
      }
    }

    function encodeUtf8Base64(str) {
      const bytes = new TextEncoder().encode(str);
      let bin = '';
      for (let i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
      return btoa(bin);
    }

    function decodeUtf8Base64(b64) {
      const clean = String(b64 || '').replace(/\s+/g, '');
      const bin = atob(clean);
      const bytes = new Uint8Array(bin.length);
      for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
      return new TextDecoder().decode(bytes);
    }

    function buildContentsApiUrl(cfg, includeRef = true) {
      const cleanRepo = cfg.repo.replace(/^\/+|\/+$/g, '');
      const cleanPath = cfg.path.replace(/^\/+/, '');
      const encodedPath = cleanPath.split('/').map(encodeURIComponent).join('/');
      const base = `https://api.github.com/repos/${cleanRepo}/contents/${encodedPath}`;
      return includeRef && cfg.branch ? `${base}?ref=${encodeURIComponent(cfg.branch)}` : base;
    }

    window.openGitHubModal = function() {
      const cfg = appState.ghConfig;
      document.getElementById('ghRepoInput').value = cfg.repo;
      document.getElementById('ghBranchInput').value = cfg.branch || 'main';
      document.getElementById('ghPathInput').value = cfg.path || 'data/plan.json';
      document.getElementById('ghTokenInput').value = cfg.token;
      document.getElementById('ghAutoSaveCheckbox').checked = Boolean(cfg.autoSave);
      document.getElementById('ghTestResultBox').classList.add('hidden');
      openModal('githubModal');
    };

    function showGitHubTestResult(ok, msg) {
      const box = document.getElementById('ghTestResultBox');
      box.className = `p-3 rounded-xl text-xs font-semibold border ${
        ok
          ? 'bg-emerald-50 dark:bg-emerald-950/40 border-emerald-300 dark:border-emerald-800 text-emerald-900 dark:text-emerald-100'
          : 'bg-rose-50 dark:bg-rose-950/40 border-rose-300 dark:border-rose-800 text-rose-900 dark:text-rose-100'
      }`;
      box.textContent = msg;
      box.classList.remove('hidden');
    }

    window.saveGitHubConfigFromModal = async function(runTest = false) {
      const nextCfg = {
        repo: document.getElementById('ghRepoInput').value.trim(),
        branch: document.getElementById('ghBranchInput').value.trim() || 'main',
        path: document.getElementById('ghPathInput').value.trim() || 'data/plan.json',
        token: document.getElementById('ghTokenInput').value.trim(),
        autoSave: document.getElementById('ghAutoSaveCheckbox').checked
      };
      appState.ghConfig = nextCfg;
      saveGitHubConfig(nextCfg);
      refreshSyncIndicatorFromConfig();

      if (!runTest) return;

      if (!nextCfg.repo || !nextCfg.token) {
        showGitHubTestResult(false, '저장소(owner/repo)와 Personal Access Token을 모두 입력해 주세요.');
        return;
      }

      showGitHubTestResult(true, 'GitHub 저장소 연결을 확인하는 중입니다...');
      try {
        const res = await fetch(buildContentsApiUrl(nextCfg, true), {
          headers: {
            'Authorization': `Bearer ${nextCfg.token}`,
            'Accept': 'application/vnd.github+json'
          }
        });
        if (res.ok) {
          const json = await res.json();
          if (json.sha) setStoredFileSha(json.sha);
          showGitHubTestResult(true, `연결 성공! "${nextCfg.repo}"의 ${nextCfg.path} 파일을 확인했습니다.`);
        } else if (res.status === 404) {
          showGitHubTestResult(true, `저장소 접근 확인됨! 아직 ${nextCfg.path} 파일이 없으며, 저장 시 자동 생성됩니다.`);
        } else {
          const errJson = await res.json().catch(() => ({}));
          showGitHubTestResult(false, `연결 실패 (${res.status}): ${errJson.message || '토큰 권한(Contents Read/Write) 또는 저장소 이름을 확인하세요.'}`);
        }
      } catch (err) {
        showGitHubTestResult(false, `네트워크 오류: ${err.message}`);
      }
    };

    window.clearGitHubConnection = function() {
      appState.ghConfig = { repo: '', branch: 'main', path: 'data/plan.json', token: '', autoSave: false };
      saveGitHubConfig(appState.ghConfig);
      setStoredFileSha('');
      document.getElementById('ghRepoInput').value = '';
      document.getElementById('ghTokenInput').value = '';
      document.getElementById('ghAutoSaveCheckbox').checked = false;
      refreshSyncIndicatorFromConfig();
      showGitHubTestResult(true, 'GitHub 연결 정보가 이 기기에서 삭제되었습니다. 로컬 저장소는 유지됩니다.');
    };

    window.pullFromGitHub = async function() {
      const cfg = appState.ghConfig;
      if (!cfg.repo || !cfg.token) {
        showToast('먼저 GitHub 저장소와 토큰을 설정해 주세요.', 'info');
        openGitHubModal();
        return;
      }

      updateSyncIndicators('sync', '불러오는 중...', `${cfg.repo}/${cfg.path}`);
      try {
        const res = await fetch(buildContentsApiUrl(cfg, true), {
          headers: {
            'Authorization': `Bearer ${cfg.token}`,
            'Accept': 'application/vnd.github+json'
          }
        });

        if (res.status === 404) {
          refreshSyncIndicatorFromConfig();
          showToast('저장소에 아직 plan.json이 없습니다. [저장]을 눌러 생성하세요.', 'info');
          return;
        }
        if (!res.ok) {
          const errBody = await res.json().catch(() => ({}));
          throw new Error(errBody.message || `HTTP ${res.status}`);
        }

        const payload = await res.json();
        if (payload.sha) setStoredFileSha(payload.sha);
        const decoded = decodeUtf8Base64(payload.content || '');
        appState.data = normalizePlanData(JSON.parse(decoded));
        saveLocalState();
        applyAppearance();
        renderAll();
        hideStatusBanner();
        updateSyncIndicators('ok', '동기화 완료', `${new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' })} 불러옴`);
        showToast('GitHub 저장소에서 최신 계획을 불러왔습니다.', 'success');
      } catch (err) {
        console.error('GitHub pull error:', err);
        updateSyncIndicators('err', '불러오기 실패', err.message);
        showStatusBanner('GitHub 불러오기 오류', `저장소(${cfg.repo}) 또는 토큰 권한을 확인해 주세요. (${err.message})`);
        showToast('GitHub 불러오기에 실패했습니다.', 'error');
      }
    };

    window.pushToGitHub = async function(showSuccessToast = true) {
      const cfg = appState.ghConfig;
      saveLocalState();
      if (!cfg.repo || !cfg.token) {
        if (showSuccessToast) {
          showToast('로컬에 저장되었습니다. GitHub 저장소 연동 시 클라우드에도 반영됩니다.', 'info');
        }
        return;
      }

      updateSyncIndicators('sync', 'GitHub 저장 중...', cfg.path);
      try {
        let sha = getStoredFileSha();
        const getUrl = buildContentsApiUrl(cfg, true);
        const headRes = await fetch(getUrl, {
          headers: {
            'Authorization': `Bearer ${cfg.token}`,
            'Accept': 'application/vnd.github+json'
          }
        });
        if (headRes.ok) {
          const headJson = await headRes.json();
          if (headJson.sha) sha = headJson.sha;
        }

        const body = {
          message: `chore(plan): update ${cfg.path} (${new Date().toISOString()})`,
          content: encodeUtf8Base64(JSON.stringify(appState.data, null, 2)),
          branch: cfg.branch || 'main'
        };
        if (sha) body.sha = sha;

        const putRes = await fetch(buildContentsApiUrl(cfg, false), {
          method: 'PUT',
          headers: {
            'Authorization': `Bearer ${cfg.token}`,
            'Accept': 'application/vnd.github+json',
            'Content-Type': 'application/json'
          },
          body: JSON.stringify(body)
        });

        if (!putRes.ok) {
          const errBody = await putRes.json().catch(() => ({}));
          throw new Error(errBody.message || `HTTP ${putRes.status}`);
        }

        const putJson = await putRes.json();
        if (putJson.content?.sha) setStoredFileSha(putJson.content.sha);
        hideStatusBanner();
        updateSyncIndicators('ok', 'GitHub 저장됨', `${new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' })} 커밋 완료`);
        if (showSuccessToast) showToast('GitHub 저장소에 저장되었습니다.', 'success');
      } catch (err) {
        console.error('GitHub push error:', err);
        updateSyncIndicators('err', '저장 실패', '로컬 백업 보관 중');
        showStatusBanner('GitHub 저장 오류', `파일 저장 중 문제가 발생했습니다: ${err.message}`);
        if (showSuccessToast) showToast('GitHub 저장에 실패했습니다. 로컬 데이터는 안전합니다.', 'error');
      }
    };

    // ==================== 홈페이지 꾸미기 ====================
    function applyAppearance() {
      const appCfg = appState.data.appearance || {};
      const preset = ACCENT_PRESETS.find(p => p.key === appCfg.accent) || ACCENT_PRESETS[0];

      document.documentElement.style.setProperty('--accent-primary', preset.primary);
      document.documentElement.style.setProperty('--accent-secondary', preset.secondary);
      document.documentElement.style.setProperty('--accent-soft', preset.soft);
      document.documentElement.style.setProperty('--accent-ring', preset.ring);
      document.documentElement.classList.toggle('dark', Boolean(appCfg.darkMode));

      const siteName = appCfg.siteName || 'MyPlan';
      const subtitle = appCfg.subtitle || '주간 · 카테고리 · 태그 플래너';
      document.title = `${siteName} — ${subtitle}`;
      const dTitle = document.getElementById('brandTitleDesktop');
      const mTitle = document.getElementById('brandTitleMobile');
      const dSub = document.getElementById('brandSubtitleDesktop');
      if (dTitle) dTitle.textContent = siteName;
      if (mTitle) mTitle.textContent = siteName;
      if (dSub) dSub.textContent = subtitle;

      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" rx="16" fill="${preset.primary}"/><path d="M18 22h28v4H18zm0 10h28v4H18zm0 10h18v4H18z" fill="#ffffff"/></svg>`;
      const iconUrl = `data:image/svg+xml,${encodeURIComponent(svg)}`;
      const fav = document.getElementById('dynamicFavicon');
      const apple = document.getElementById('dynamicAppleIcon');
      if (fav) fav.href = iconUrl;
      if (apple) apple.href = iconUrl;
    }

    function toggleDarkMode() {
      appState.data.appearance.darkMode = !appState.data.appearance.darkMode;
      commitChanges();
    }

    window.openCustomizeModal = function() {
      const appCfg = appState.data.appearance;
      document.getElementById('customSiteNameInput').value = appCfg.siteName || 'MyPlan';
      document.getElementById('customSubtitleInput').value = appCfg.subtitle || '';
      renderAccentPresetChoices(appCfg.accent || 'indigo');
      openModal('customizeModal');
    };

    function renderAccentPresetChoices(selectedKey) {
      const container = document.getElementById('accentPresetButtons');
      container.innerHTML = ACCENT_PRESETS.map(p => {
        const active = p.key === selectedKey;
        return `
          <button type="button" onclick="selectAccentPreset('${p.key}')" class="flex items-center gap-2 px-3 py-2 rounded-xl border text-xs font-bold transition ${
            active
              ? 'border-slate-900 dark:border-white bg-slate-100 dark:bg-slate-800 ring-2 ring-indigo-500/30'
              : 'border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-800/60'
          }">
            <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background:${p.primary}"></span>
            <span>${p.label}</span>
          </button>
        `;
      }).join('');
    }

    let pendingAccentChoice = 'indigo';
    window.selectAccentPreset = function(key) {
      pendingAccentChoice = key;
      renderAccentPresetChoices(key);
    };

    window.saveCustomizationFromModal = function() {
      const nameVal = document.getElementById('customSiteNameInput').value.trim() || 'MyPlan';
      const subVal = document.getElementById('customSubtitleInput').value.trim();
      appState.data.appearance.siteName = nameVal;
      appState.data.appearance.subtitle = subVal;
      appState.data.appearance.accent = pendingAccentChoice || appState.data.appearance.accent || 'indigo';
      closeModal('customizeModal');
      commitChanges('홈페이지 꾸미기 설정이 적용되었습니다.');
    };

    // ==================== 필터 & 뷰 전환 ====================
    function matchesActiveFilters(item) {
      const catOk = appState.selectedCategoryFilter === '전체' || (item.category || DEFAULT_CATEGORIES[0]) === appState.selectedCategoryFilter;
      const tags = Array.isArray(item.tags) ? item.tags : [];
      const tagOk = appState.selectedTagFilter === '전체' || tags.includes(appState.selectedTagFilter);
      return catOk && tagOk;
    }

    window.setCategoryFilter = function(cat) {
      appState.selectedCategoryFilter = cat;
      renderAll();
    };

    window.setTagFilter = function(tag) {
      appState.selectedTagFilter = (appState.selectedTagFilter === tag && tag !== '전체') ? '전체' : tag;
      renderAll();
    };

    window.resetAllFilters = function() {
      appState.selectedCategoryFilter = '전체';
      appState.selectedTagFilter = '전체';
      renderAll();
    };

    window.switchViewTab = function(viewKey) {
      appState.activeView = viewKey;
      ['weekly', 'category', 'tags'].forEach(k => {
        const sec = document.getElementById(`view-${k}`);
        if (sec) sec.classList.toggle('hidden', k !== viewKey);

        const dBtn = document.getElementById(`tab-${k}-desktop`);
        if (dBtn) {
          dBtn.className = k === viewKey
            ? 'w-full flex items-center gap-3 px-4 py-3 rounded-xl font-bold text-sm transition accent-soft-bg accent-text'
            : 'w-full flex items-center gap-3 px-4 py-3 rounded-xl font-semibold text-sm transition text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800';
        }

        const mBtn = document.getElementById(`tab-${k}-mobile`);
        if (mBtn) {
          mBtn.className = k === viewKey
            ? 'py-2 rounded-xl text-xs font-bold transition accent-bg text-white'
            : 'py-2 rounded-xl text-xs font-semibold transition text-slate-600 dark:text-slate-300';
        }
      });
      renderAll();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    };

    window.shiftWeek = function(deltaWeeks) {
      const next = new Date(appState.currentMonday);
      next.setDate(next.getDate() + deltaWeeks * 7);
      appState.currentMonday = next;
      ensureCurrentWeekExists();
      renderAll();
    };

    window.resetToCurrentWeek = function() {
      appState.currentMonday = getMonday(new Date());
      appState.selectedMobileDay = getTodayDayIndex();
      ensureCurrentWeekExists();
      renderAll();
    };

    window.selectMobileDay = function(dayIdx) {
      appState.selectedMobileDay = dayIdx;
      appState.mobileShowAllDays = false;
      document.getElementById('mobileAllDaysToggleBtn').textContent = '전체 요일 보기';
      renderWeeklySection();
      lucide.createIcons();
    };

    window.toggleMobileAllDays = function() {
      appState.mobileShowAllDays = !appState.mobileShowAllDays;
      document.getElementById('mobileAllDaysToggleBtn').textContent = appState.mobileShowAllDays ? '선택 요일만 보기' : '전체 요일 보기';
      renderWeeklySection();
      lucide.createIcons();
    };

    // ==================== 이번 주 목표 (최대 10개) CRUD ====================
    function populateCategorySelect(selectEl, selectedVal) {
      if (!selectEl) return;
      selectEl.innerHTML = appState.data.categories.map(cat =>
        `<option value="${escapeHtml(cat)}" ${cat === selectedVal ? 'selected' : ''}>${escapeHtml(cat)}</option>`
      ).join('');
    }

    window.openGoalModal = function(goalId = null, presetCategory = null) {
      const wk = getActiveWeek();
      if (!goalId && wk.goals.length >= MAX_WEEKLY_GOALS) {
        showToast(`이번 주 목표는 최대 ${MAX_WEEKLY_GOALS}개까지 추가할 수 있습니다.`, 'error');
        return;
      }

      const quickCat = presetCategory || document.getElementById('quickGoalCategorySelect')?.value || appState.data.categories[0];
      if (goalId) {
        const g = wk.goals.find(item => item.id === goalId);
        if (!g) return;
        document.getElementById('goalModalTitle').textContent = '이번 주 목표 수정';
        document.getElementById('goalIdInput').value = g.id;
        document.getElementById('goalTitleInput').value = g.title;
        populateCategorySelect(document.getElementById('goalCategoryInput'), g.category);
        document.getElementById('goalReminderTimeInput').value = g.reminderTime || '';
        document.getElementById('goalReminderActiveInput').checked = Boolean(g.reminderActive);
        document.getElementById('goalTagsInput').value = (g.tags || []).join(', ');
        document.getElementById('goalSubtasksInput').value = '';
      } else {
        document.getElementById('goalModalTitle').textContent = `이번 주 목표 추가 (${wk.goals.length}/${MAX_WEEKLY_GOALS})`;
        document.getElementById('goalIdInput').value = '';
        document.getElementById('goalTitleInput').value = '';
        populateCategorySelect(document.getElementById('goalCategoryInput'), quickCat);
        document.getElementById('goalReminderTimeInput').value = '';
        document.getElementById('goalReminderActiveInput').checked = false;
        document.getElementById('goalTagsInput').value = appState.selectedTagFilter !== '전체' ? appState.selectedTagFilter : '';
        document.getElementById('goalSubtasksInput').value = '';
      }
      openModal('goalModal');
    };

    window.handleGoalSubmit = function(e) {
      e.preventDefault();
      const wk = getActiveWeek();
      const existingId = document.getElementById('goalIdInput').value;
      const title = document.getElementById('goalTitleInput').value.trim();
      const category = document.getElementById('goalCategoryInput').value || DEFAULT_CATEGORIES[0];
      const reminderTime = document.getElementById('goalReminderTimeInput').value;
      const reminderActive = Boolean(document.getElementById('goalReminderActiveInput').checked && reminderTime);
      const tags = document.getElementById('goalTagsInput').value
        .split(',')
        .map(t => t.replace(/^#+/, '').trim())
        .filter(Boolean)
        .slice(0, 6);

      const rawSubs = document.getElementById('goalSubtasksInput').value
        .split(/[\n,]/)
        .map(s => s.trim())
        .filter(Boolean)
        .map(stTitle => ({ id: uid('sub'), title: stTitle, done: false }));

      if (!title) return;

      if (existingId) {
        const idx = wk.goals.findIndex(g => g.id === existingId);
        if (idx > -1) {
          wk.goals[idx] = {
            ...wk.goals[idx],
            title,
            category,
            reminderTime,
            reminderActive,
            tags,
            subtasks: [...(wk.goals[idx].subtasks || []), ...rawSubs]
          };
        }
        closeModal('goalModal');
        commitChanges('이번 주 목표가 수정되었습니다.');
      } else {
        if (wk.goals.length >= MAX_WEEKLY_GOALS) {
          showToast(`이번 주 목표는 최대 ${MAX_WEEKLY_GOALS}개까지만 등록할 수 있습니다.`, 'error');
          return;
        }
        wk.goals.push({
          id: uid('goal'),
          title,
          category,
          tags,
          reminderTime,
          reminderActive,
          done: false,
          subtasks: rawSubs
        });
        closeModal('goalModal');
        commitChanges('이번 주 목표가 추가되었습니다.');
      }
    };

    window.toggleGoalDone = function(goalId) {
      const wk = getActiveWeek();
      const g = wk.goals.find(item => item.id === goalId);
      if (g) {
        g.done = !g.done;
        commitChanges();
      }
    };

    window.deleteGoal = function(goalId) {
      const wk = getActiveWeek();
      wk.goals = wk.goals.filter(item => item.id !== goalId);
      commitChanges('이번 주 목표가 삭제되었습니다.');
    };

    // ==================== 요일별 할 일 CRUD ====================
    window.openTaskModal = function(presetDay = null, presetCategory = null) {
      document.getElementById('taskModalTitle').textContent = '요일별 할 일 추가';
      document.getElementById('taskIdInput').value = '';
      document.getElementById('taskTitleInput').value = '';
      document.getElementById('taskDayInput').value = presetDay !== null ? String(presetDay) : String(appState.selectedMobileDay);
      const cat = presetCategory || (appState.selectedCategoryFilter !== '전체' ? appState.selectedCategoryFilter : appState.data.categories[0]);
      populateCategorySelect(document.getElementById('taskCategoryInput'), cat);
      document.getElementById('taskPriorityInput').value = 'medium';
      document.getElementById('taskReminderTimeInput').value = '';
      document.getElementById('taskReminderActiveInput').checked = false;
      document.getElementById('taskTagsInput').value = appState.selectedTagFilter !== '전체' ? appState.selectedTagFilter : '';
      document.getElementById('taskMemoInput').value = '';
      openModal('taskModal');
    };

    window.editTaskModal = function(taskId) {
      const wk = getActiveWeek();
      const tk = wk.tasks.find(item => item.id === taskId);
      if (!tk) return;
      document.getElementById('taskModalTitle').textContent = '요일별 할 일 수정';
      document.getElementById('taskIdInput').value = tk.id;
      document.getElementById('taskTitleInput').value = tk.title;
      document.getElementById('taskDayInput').value = String(tk.day);
      populateCategorySelect(document.getElementById('taskCategoryInput'), tk.category);
      document.getElementById('taskPriorityInput').value = tk.priority || 'medium';
      document.getElementById('taskReminderTimeInput').value = tk.reminderTime || '';
      document.getElementById('taskReminderActiveInput').checked = Boolean(tk.reminderActive);
      document.getElementById('taskTagsInput').value = (tk.tags || []).join(', ');
      document.getElementById('taskMemoInput').value = tk.memo || '';
      openModal('taskModal');
    };

    window.handleTaskSubmit = function(e) {
      e.preventDefault();
      const wk = getActiveWeek();
      const existingId = document.getElementById('taskIdInput').value;
      const title = document.getElementById('taskTitleInput').value.trim();
      const day = Number(document.getElementById('taskDayInput').value);
      const category = document.getElementById('taskCategoryInput').value || DEFAULT_CATEGORIES[0];
      const priority = document.getElementById('taskPriorityInput').value;
      const reminderTime = document.getElementById('taskReminderTimeInput').value;
      const reminderActive = Boolean(document.getElementById('taskReminderActiveInput').checked && reminderTime);
      const tags = document.getElementById('taskTagsInput').value
        .split(',')
        .map(t => t.replace(/^#+/, '').trim())
        .filter(Boolean)
        .slice(0, 6);
      const memo = document.getElementById('taskMemoInput').value.trim();

      if (!title) return;

      if (existingId) {
        const idx = wk.tasks.findIndex(t => t.id === existingId);
        if (idx > -1) {
          wk.tasks[idx] = {
            ...wk.tasks[idx],
            title, day, category, priority, reminderTime, reminderActive, tags, memo
          };
        }
        closeModal('taskModal');
        commitChanges('할 일이 수정되었습니다.');
      } else {
        wk.tasks.push({
          id: uid('task'),
          day, category, title, priority, reminderTime, reminderActive, tags, memo,
          done: false,
          subtasks: []
        });
        closeModal('taskModal');
        commitChanges('새 할 일이 추가되었습니다.');
      }
    };

    window.toggleTaskDone = function(taskId) {
      const wk = getActiveWeek();
      const tk = wk.tasks.find(t => t.id === taskId);
      if (tk) {
        tk.done = !tk.done;
        commitChanges();
      }
    };

    window.deleteTask = function(taskId) {
      const wk = getActiveWeek();
      wk.tasks = wk.tasks.filter(t => t.id !== taskId);
      commitChanges('할 일이 삭제되었습니다.');
    };

    // ==================== 하위 할일(SUBTASK) CRUD & 승격 ====================
    function findParentItem(parentKind, parentId) {
      const wk = getActiveWeek();
      if (parentKind === 'goal') return wk.goals.find(g => g.id === parentId) || null;
      return wk.tasks.find(t => t.id === parentId) || null;
    }

    window.setInlineSubtaskDraft = function(parentId, val) {
      appState.inlineSubtaskInputs[parentId] = val;
    };

    window.addInlineSubtask = function(parentKind, parentId) {
      const draft = String(appState.inlineSubtaskInputs[parentId] || '').trim();
      if (!draft) return;
      const parent = findParentItem(parentKind, parentId);
      if (!parent) return;
      parent.subtasks = Array.isArray(parent.subtasks) ? parent.subtasks : [];
      parent.subtasks.push({ id: uid('sub'), title: draft, done: false });
      appState.inlineSubtaskInputs[parentId] = '';
      commitChanges('하위 할일이 추가되었습니다.');
    };

    window.toggleSubtaskDone = function(parentKind, parentId, subId) {
      const parent = findParentItem(parentKind, parentId);
      if (!parent || !Array.isArray(parent.subtasks)) return;
      const st = parent.subtasks.find(s => s.id === subId);
      if (st) {
        st.done = !st.done;
        commitChanges();
      }
    };

    window.deleteSubtask = function(parentKind, parentId, subId) {
      const parent = findParentItem(parentKind, parentId);
      if (!parent || !Array.isArray(parent.subtasks)) return;
      parent.subtasks = parent.subtasks.filter(s => s.id !== subId);
      commitChanges('하위 할일이 삭제되었습니다.');
    };

    // 하위 할일을 상위 목표/할일로 승격
    window.promoteSubtaskToTopLevel = function(parentKind, parentId, subId, targetMode = 'auto', targetDay = null, targetCategory = null) {
      const wk = getActiveWeek();
      const parent = findParentItem(parentKind, parentId);
      if (!parent || !Array.isArray(parent.subtasks)) return false;
      const idx = parent.subtasks.findIndex(s => s.id === subId);
      if (idx === -1) return false;

      const [promoted] = parent.subtasks.splice(idx, 1);
      const cat = targetCategory || parent.category || appState.data.categories[0];
      const day = targetDay !== null ? Number(targetDay) : (parentKind === 'task' ? Number(parent.day) : 0);

      const shouldBecomeGoal = targetMode === 'goal' || (targetMode === 'auto' && parentKind === 'goal' && wk.goals.length < MAX_WEEKLY_GOALS);

      if (shouldBecomeGoal) {
        if (wk.goals.length >= MAX_WEEKLY_GOALS) {
          parent.subtasks.splice(idx, 0, promoted);
          showToast(`이번 주 목표 한도(${MAX_WEEKLY_GOALS}개)에 도달해 요일 할 일로 추가합니다.`, 'info');
          wk.tasks.push({
            id: uid('task'),
            day,
            category: cat,
            title: promoted.title,
            priority: 'medium',
            tags: [...(parent.tags || [])],
            reminderTime: '',
            reminderActive: false,
            memo: `하위 할일에서 승격 (${parent.title})`,
            done: promoted.done,
            subtasks: []
          });
          commitChanges(`"${promoted.title}"을(를) ${DAY_NAMES[day]} 할 일로 올렸습니다.`);
          return true;
        }
        wk.goals.push({
          id: uid('goal'),
          title: promoted.title,
          category: cat,
          tags: [...(parent.tags || [])],
          reminderTime: '',
          reminderActive: false,
          done: promoted.done,
          subtasks: []
        });
        commitChanges(`"${promoted.title}"을(를) 이번 주 목표로 올렸습니다.`);
        return true;
      } else {
        wk.tasks.push({
          id: uid('task'),
          day,
          category: cat,
          title: promoted.title,
          priority: 'medium',
          tags: [...(parent.tags || [])],
          reminderTime: '',
          reminderActive: false,
          memo: `하위 할일에서 승격 (${parent.title})`,
          done: promoted.done,
          subtasks: []
        });
        commitChanges(`"${promoted.title}"을(를) ${DAY_NAMES[day]} 할 일로 올렸습니다.`);
        return true;
      }
    };

    // 상위 항목(목표 또는 할 일)을 다른 목표/할 일 카드의 하위 할일로 편입
    function demoteTopLevelIntoSubtask(sourceKind, sourceId, targetKind, targetId) {
      if (sourceKind === targetKind && sourceId === targetId) return false;
      const wk = getActiveWeek();
      const targetParent = findParentItem(targetKind, targetId);
      if (!targetParent) return false;

      let movedTitle = '';
      let movedDone = false;
      let nestedSubtasks = [];

      if (sourceKind === 'goal') {
        const idx = wk.goals.findIndex(g => g.id === sourceId);
        if (idx === -1) return false;
        const [removedGoal] = wk.goals.splice(idx, 1);
        movedTitle = removedGoal.title;
        movedDone = removedGoal.done;
        nestedSubtasks = Array.isArray(removedGoal.subtasks) ? removedGoal.subtasks : [];
      } else {
        const idx = wk.tasks.findIndex(t => t.id === sourceId);
        if (idx === -1) return false;
        const [removedTask] = wk.tasks.splice(idx, 1);
        movedTitle = removedTask.title;
        movedDone = removedTask.done;
        nestedSubtasks = Array.isArray(removedTask.subtasks) ? removedTask.subtasks : [];
      }

      targetParent.subtasks = Array.isArray(targetParent.subtasks) ? targetParent.subtasks : [];
      targetParent.subtasks.push({ id: uid('sub'), title: movedTitle, done: movedDone });
      nestedSubtasks.forEach(ns => {
        targetParent.subtasks.push({ id: ns.id || uid('sub'), title: ns.title, done: Boolean(ns.done) });
      });

      commitChanges(`"${movedTitle}"을(를) "${targetParent.title}"의 하위 할일로 이동했습니다.`);
      return true;
    }

    // ==================== 카테고리 & 태그 관리 ====================
    window.openCategoryModal = function() {
      document.getElementById('newCategoryNameInput').value = '';
      document.getElementById('newCategoryColorVal').value = 'indigo';
      renderNewCategoryColorChoices('indigo');
      openModal('categoryModal');
    };

    function renderNewCategoryColorChoices(selectedKey) {
      const box = document.getElementById('newCategoryColorChoices');
      box.innerHTML = Object.entries(COLOR_MAP).map(([key, meta]) => {
        const active = key === selectedKey;
        return `
          <button type="button" onclick="pickNewCategoryColor('${key}')" class="w-8 h-8 rounded-full ${meta.dot} flex items-center justify-center text-white transition ${active ? 'ring-2 ring-offset-2 ring-indigo-500 scale-110' : 'opacity-75 hover:opacity-100'}" title="${key}">
            ${active ? '<i data-lucide="check" class="w-4 h-4"></i>' : ''}
          </button>
        `;
      }).join('');
      lucide.createIcons();
    }

    window.pickNewCategoryColor = function(key) {
      document.getElementById('newCategoryColorVal').value = key;
      renderNewCategoryColorChoices(key);
    };

    window.handleCategoryCreate = function(e) {
      e.preventDefault();
      const name = document.getElementById('newCategoryNameInput').value.trim();
      const color = document.getElementById('newCategoryColorVal').value || 'indigo';
      if (!name) return;
      if (!appState.data.categories.includes(name)) {
        appState.data.categories.push(name);
      }
      appState.data.categoryColors[name] = color;
      closeModal('categoryModal');
      commitChanges(`"${name}" 카테고리가 추가되었습니다.`);
    };

    window.renameCategoryPrompt = function(oldName) {
      const next = prompt(`"${oldName}" 카테고리의 새 이름을 입력하세요:`, oldName);
      if (!next) return;
      const trimmed = next.trim();
      if (!trimmed || trimmed === oldName) return;

      appState.data.categories = Array.from(new Set(appState.data.categories.map(c => c === oldName ? trimmed : c)));
      appState.data.categoryColors[trimmed] = appState.data.categoryColors[oldName] || 'indigo';
      delete appState.data.categoryColors[oldName];

      Object.values(appState.data.weeks || {}).forEach(w => {
        (w.goals || []).forEach(g => { if (g.category === oldName) g.category = trimmed; });
        (w.tasks || []).forEach(tk => { if (tk.category === oldName) tk.category = trimmed; });
      });
      if (appState.selectedCategoryFilter === oldName) appState.selectedCategoryFilter = trimmed;
      commitChanges(`카테고리가 "${trimmed}"(으)로 변경되었습니다.`);
    };

    window.deleteCategoryItem = function(catName) {
      if (DEFAULT_CATEGORIES.includes(catName)) return;
      const fallback = DEFAULT_CATEGORIES[0];
      appState.data.categories = appState.data.categories.filter(c => c !== catName);
      delete appState.data.categoryColors[catName];
      Object.values(appState.data.weeks || {}).forEach(w => {
        (w.goals || []).forEach(g => { if (g.category === catName) g.category = fallback; });
        (w.tasks || []).forEach(tk => { if (tk.category === catName) tk.category = fallback; });
      });
      if (appState.selectedCategoryFilter === catName) appState.selectedCategoryFilter = '전체';
      commitChanges(`"${catName}" 카테고리가 삭제되었습니다.`);
    };

    window.openTagManagerModal = function() {
      document.getElementById('newTagNameModalInput').value = '';
      renderTagManagerRows();
      openModal('tagManagerModal');
    };

    function renderTagManagerRows() {
      const box = document.getElementById('tagManagerRows');
      const wk = getActiveWeek();
      if (appState.data.tags.length === 0) {
        box.innerHTML = `<p class="text-xs text-slate-400 text-center py-6">등록된 태그가 없습니다.</p>`;
        return;
      }
      box.innerHTML = appState.data.tags.map(tg => {
        const count = (wk.goals || []).filter(g => (g.tags || []).includes(tg)).length +
                      (wk.tasks || []).filter(t => (t.tags || []).includes(tg)).length;
        return `
          <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700/70">
            <div class="flex items-center gap-2 min-w-0">
              <span class="px-2.5 py-1 rounded-lg bg-violet-100 dark:bg-violet-500/20 text-violet-700 dark:text-violet-300 text-xs font-bold truncate">#${escapeHtml(tg)}</span>
              <span class="text-[11px] text-slate-400 shrink-0">${count}건</span>
            </div>
            <div class="flex items-center gap-1 shrink-0">
              <button type="button" onclick="renameTagPrompt('${escapeJs(tg)}')" class="px-2 py-1 rounded-lg text-xs font-semibold hover:bg-slate-200 dark:hover:bg-slate-700">이름변경</button>
              <button type="button" onclick="removeTagItem('${escapeJs(tg)}')" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-500" title="삭제">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');
      lucide.createIcons();
    }

    window.handleTagCreateModal = function(e) {
      e.preventDefault();
      const input = document.getElementById('newTagNameModalInput');
      const cleaned = input.value.replace(/^#+/, '').trim();
      if (!cleaned) return;
      if (!appState.data.tags.includes(cleaned)) {
        appState.data.tags.push(cleaned);
        input.value = '';
        commitChanges(`#${cleaned} 태그가 추가되었습니다.`);
        renderTagManagerRows();
      }
    };

    window.renameTagPrompt = function(oldTag) {
      const next = prompt(`"#${oldTag}" 태그의 새 이름을 입력하세요:`, oldTag);
      if (!next) return;
      const cleaned = next.replace(/^#+/, '').trim();
      if (!cleaned || cleaned === oldTag) return;

      appState.data.tags = Array.from(new Set(appState.data.tags.map(t => t === oldTag ? cleaned : t)));
      Object.values(appState.data.weeks || {}).forEach(w => {
        (w.goals || []).forEach(g => { if (Array.isArray(g.tags)) g.tags = Array.from(new Set(g.tags.map(t => t === oldTag ? cleaned : t))); });
        (w.tasks || []).forEach(tk => { if (Array.isArray(tk.tags)) tk.tags = Array.from(new Set(tk.tags.map(t => t === oldTag ? cleaned : t))); });
      });
      if (appState.selectedTagFilter === oldTag) appState.selectedTagFilter = cleaned;
      commitChanges(`#${oldTag} → #${cleaned}로 변경되었습니다.`);
      renderTagManagerRows();
    };

    window.removeTagItem = function(targetTag) {
      appState.data.tags = appState.data.tags.filter(t => t !== targetTag);
      Object.values(appState.data.weeks || {}).forEach(w => {
        (w.goals || []).forEach(g => { if (Array.isArray(g.tags)) g.tags = g.tags.filter(t => t !== targetTag); });
        (w.tasks || []).forEach(tk => { if (Array.isArray(tk.tags)) tk.tags = tk.tags.filter(t => t !== targetTag); });
      });
      if (appState.selectedTagFilter === targetTag) appState.selectedTagFilter = '전체';
      commitChanges(`#${targetTag} 태그가 삭제되었습니다.`);
      renderTagManagerRows();
    };

    // ==================== 시간 리마인더 ====================
    function playChimeBell() {
      if (!appState.data.reminderSettings?.chimeEnabled) return;
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        [523.25, 659.25, 783.99].forEach((freq, i) => {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.value = freq;
          gain.gain.setValueAtTime(0.001, ctx.currentTime + i * 0.14);
          gain.gain.exponentialRampToValueAtTime(0.12, ctx.currentTime + i * 0.14 + 0.03);
          gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + i * 0.14 + 0.45);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(ctx.currentTime + i * 0.14);
          osc.stop(ctx.currentTime + i * 0.14 + 0.5);
        });
      } catch (e) {}
    }

    function sendNativeNotification(title, body) {
      if (!('Notification' in window)) return;
      if (Notification.permission === 'granted') {
        try { new Notification(title, { body }); } catch (e) {}
      }
    }

    function pushAlarmAlert(item) {
      if (appState.activeAlarms.some(a => a.id === item.id)) return;
      appState.activeAlarms.unshift(item);
      renderActiveAlarms();
      playChimeBell();
      sendNativeNotification('MyPlan 리마인더', `${item.title} (${item.timeStr})`);
    }

    function checkRemindersTick() {
      const now = new Date();
      const hh = String(now.getHours()).padStart(2, '0');
      const mm = String(now.getMinutes()).padStart(2, '0');
      const currentHHMM = `${hh}:${mm}`;
      const todayIdx = getTodayDayIndex();
      const thisWkKey = formatWeekKey(getMonday(now));
      const wk = appState.data.weeks?.[thisWkKey];
      if (!wk) return;

      (wk.tasks || []).forEach(tk => {
        if (!tk.reminderActive || !tk.reminderTime || tk.done) return;
        if (Number(tk.day) !== todayIdx) return;
        if (tk.reminderTime === currentHHMM) {
          const key = `${thisWkKey}_task_${tk.id}_${currentHHMM}`;
          if (!appState.firedAlarmKeys[key]) {
            appState.firedAlarmKeys[key] = true;
            pushAlarmAlert({
              id: `alm_${tk.id}_${Date.now()}`,
              kind: 'task',
              itemId: tk.id,
              weekKey: thisWkKey,
              title: tk.title,
              timeStr: tk.reminderTime
            });
          }
        }
      });

      (wk.goals || []).forEach(g => {
        if (!g.reminderActive || !g.reminderTime || g.done) return;
        if (g.reminderTime === currentHHMM) {
          const key = `${thisWkKey}_goal_${g.id}_${currentHHMM}`;
          if (!appState.firedAlarmKeys[key]) {
            appState.firedAlarmKeys[key] = true;
            pushAlarmAlert({
              id: `alm_${g.id}_${Date.now()}`,
              kind: 'goal',
              itemId: g.id,
              weekKey: thisWkKey,
              title: g.title,
              timeStr: g.reminderTime
            });
          }
        }
      });
    }

    function renderActiveAlarms() {
      const box = document.getElementById('activeAlarmContainer');
      if (!box) return;
      if (appState.activeAlarms.length === 0) {
        box.innerHTML = '';
        return;
      }
      box.innerHTML = appState.activeAlarms.map(alm => `
        <div class="animate-alarm-pulse bg-amber-50 dark:bg-amber-950/50 border-2 border-amber-400 dark:border-amber-500 rounded-2xl p-4 shadow-lg flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-10 h-10 rounded-xl bg-amber-400 text-slate-950 flex items-center justify-center shrink-0">
              <i data-lucide="bell-ring" class="w-5 h-5"></i>
            </div>
            <div class="min-w-0">
              <span class="text-[11px] font-extrabold text-amber-700 dark:text-amber-300">${escapeHtml(alm.timeStr)} 알림</span>
              <p class="font-bold text-sm sm:text-base truncate">${escapeHtml(alm.title)}</p>
            </div>
          </div>
          <div class="flex items-center gap-2 shrink-0">
            <button type="button" onclick="snoozeAlarmByMinutes('${alm.id}', 10)" class="px-3 py-1.5 rounded-xl bg-white dark:bg-slate-800 border border-amber-300 dark:border-amber-700 text-xs font-bold">
              10분 뒤 알림
            </button>
            <button type="button" onclick="dismissAlarmById('${alm.id}')" class="px-3 py-1.5 rounded-xl accent-bg text-white text-xs font-bold">
              확인
            </button>
          </div>
        </div>
      `).join('');
      lucide.createIcons();
    }

    window.dismissAlarmById = function(alarmId) {
      appState.activeAlarms = appState.activeAlarms.filter(a => a.id !== alarmId);
      renderActiveAlarms();
    };

    window.snoozeAlarmByMinutes = function(alarmId, mins) {
      const alm = appState.activeAlarms.find(a => a.id === alarmId);
      if (alm) {
        const wk = appState.data.weeks?.[alm.weekKey] || getActiveWeek();
        const target = alm.kind === 'goal'
          ? (wk.goals || []).find(g => g.id === alm.itemId)
          : (wk.tasks || []).find(t => t.id === alm.itemId);
        if (target) {
          const dt = new Date();
          dt.setMinutes(dt.getMinutes() + mins);
          const nextTime = `${String(dt.getHours()).padStart(2, '0')}:${String(dt.getMinutes()).padStart(2, '0')}`;
          target.reminderTime = nextTime;
          target.reminderActive = true;
          delete appState.firedAlarmKeys[`${alm.weekKey}_${alm.kind}_${target.id}_${nextTime}`];
          commitChanges(`${mins}분 뒤(${nextTime})로 다시 알림이 설정되었습니다.`);
        }
      }
      dismissAlarmById(alarmId);
    };

    window.openReminderCenter = function() {
      document.getElementById('chimeToggleCheckbox').checked = Boolean(appState.data.reminderSettings?.chimeEnabled);
      const todayIdx = getTodayDayIndex();
      const thisWk = appState.data.weeks?.[formatWeekKey(getMonday(new Date()))] || { goals: [], tasks: [] };
      const items = [
        ...(thisWk.goals || []).filter(g => g.reminderTime).map(g => ({ ...g, label: '주간 목표' })),
        ...(thisWk.tasks || []).filter(t => t.reminderTime && Number(t.day) === todayIdx).map(t => ({ ...t, label: DAY_NAMES[todayIdx] }))
      ].sort((a, b) => String(a.reminderTime).localeCompare(String(b.reminderTime)));

      const listEl = document.getElementById('reminderItemsList');
      if (items.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-6">설정된 시간 리마인더가 없습니다.</p>`;
      } else {
        listEl.innerHTML = items.map(it => `
          <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200/70 dark:border-slate-700/70">
            <div class="min-w-0">
              <p class="text-xs font-bold text-amber-600 dark:text-amber-400">${escapeHtml(it.reminderTime)} · ${escapeHtml(it.label)}</p>
              <p class="text-sm font-medium truncate ${it.done ? 'line-through text-slate-400' : ''}">${escapeHtml(it.title)}</p>
            </div>
            <span class="px-2 py-0.5 rounded-full text-[10px] font-bold shrink-0 ${it.reminderActive ? 'bg-emerald-100 text-emerald-700 dark:bg-emerald-500/20 dark:text-emerald-300' : 'bg-slate-200 text-slate-500'}">
              ${it.reminderActive ? '활성' : '꺼짐'}
            </span>
          </div>
        `).join('');
      }
      openModal('reminderCenterModal');
    };

    window.toggleChimeBell = function(enabled) {
      appState.data.reminderSettings.chimeEnabled = Boolean(enabled);
      commitChanges();
    };

    window.requestBrowserNotificationPerm = async function() {
      if (!('Notification' in window)) {
        showToast('인앱 알림 팝업과 차임벨이 동작합니다.', 'info');
        return;
      }
      const res = await Notification.requestPermission();
      showToast(res === 'granted' ? '브라우저 알림이 허용되었습니다.' : '인앱 알림 팝업으로 동작합니다.', 'info');
    };

    window.triggerSampleAlarm = function() {
      pushAlarmAlert({
        id: `sample_${Date.now()}`,
        kind: 'task',
        itemId: 'sample',
        weekKey: formatWeekKey(getMonday(new Date())),
        title: '시간 리마인더 테스트 알림입니다',
        timeStr: '테스트'
      });
    };

    // ==================== JSON 백업 & 샘플 초기화 ====================
    window.openBackupModal = function() {
      openModal('backupModal');
    };

    window.exportPlanJson = function() {
      try {
        const blob = new Blob([JSON.stringify(appState.data, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `myplan-${formatWeekKey(new Date())}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        showToast('JSON 백업 파일을 내보냈습니다.', 'success');
      } catch (e) {
        showToast('내보내기에 실패했습니다.', 'error');
      }
    };

    window.importPlanJson = function(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async (ev) => {
        try {
          const parsed = JSON.parse(String(ev.target.result || '{}'));
          appState.data = normalizePlanData(parsed);
          closeModal('backupModal');
          await commitChanges('JSON 백업 데이터를 불러왔습니다.');
        } catch (err) {
          showToast('올바른 JSON 파일이 아닙니다.', 'error');
        } finally {
          e.target.value = '';
        }
      };
      reader.readAsText(file);
    };

    window.resetToSampleData = async function() {
      appState.data = createSamplePlanData();
      appState.currentMonday = getMonday(new Date());
      closeModal('backupModal');
      await commitChanges('샘플 데이터로 초기화되었습니다.');
    };

    // ==================== 렌더링 ====================
    function renderAll() {
      renderFilterBars();
      renderSidebarTags();
      renderWeeklySection();
      renderCategorySection();
      renderTagsSection();
      renderReminderSummary();
      lucide.createIcons();
    }

    function renderFilterBars() {
      const catBar = document.getElementById('globalCategoryFilterBar');
      const allCats = ['전체', ...appState.data.categories];
      catBar.innerHTML = allCats.map(cat => {
        const active = appState.selectedCategoryFilter === cat;
        const meta = cat !== '전체' ? (COLOR_MAP[appState.data.categoryColors[cat]] || COLOR_MAP.indigo) : null;
        return `
          <button type="button" onclick="setCategoryFilter('${escapeJs(cat)}')" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold whitespace-nowrap transition ${
            active ? 'accent-bg text-white shadow-sm' : 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700'
          }">
            ${meta ? `<span class="w-2 h-2 rounded-full ${active ? 'bg-white' : meta.dot}"></span>` : ''}
            <span>${escapeHtml(cat)}</span>
          </button>
        `;
      }).join('');

      const tagBar = document.getElementById('globalTagFilterBar');
      const allTags = ['전체', ...appState.data.tags];
      tagBar.innerHTML = `<span class="text-[11px] font-bold text-slate-400 mr-1 shrink-0">#태그:</span>` + allTags.map(tg => {
        const active = appState.selectedTagFilter === tg;
        const label = tg === '전체' ? '전체' : `#${tg}`;
        return `
          <button type="button" onclick="setTagFilter('${escapeJs(tg)}')" class="px-2.5 py-1 rounded-lg text-xs font-semibold whitespace-nowrap transition ${
            active
              ? 'bg-violet-600 text-white'
              : 'bg-violet-50/90 dark:bg-violet-500/10 text-violet-700 dark:text-violet-300 hover:bg-violet-100'
          }">
            ${escapeHtml(label)}
          </button>
        `;
      }).join('');

      document.getElementById('resetFilterBtn').classList.toggle(
        'hidden',
        appState.selectedCategoryFilter === '전체' && appState.selectedTagFilter === '전체'
      );
    }

    function renderSidebarTags() {
      const el = document.getElementById('sidebarTagChips');
      if (!el) return;
      if (appState.data.tags.length === 0) {
        el.innerHTML = `<span class="text-xs text-slate-400">태그 없음</span>`;
        return;
      }
      el.innerHTML = appState.data.tags.map(tg => {
        const active = appState.selectedTagFilter === tg;
        return `
          <button type="button" onclick="setTagFilter('${escapeJs(tg)}')" class="px-2 py-1 rounded-lg text-[11px] font-semibold transition ${
            active ? 'bg-violet-600 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-violet-50 dark:hover:bg-violet-900/30'
          }">#${escapeHtml(tg)}</button>
        `;
      }).join('');
    }

    function renderSubtaskBlock(parentKind, parentItem) {
      const subs = Array.isArray(parentItem.subtasks) ? parentItem.subtasks : [];
      const draftVal = appState.inlineSubtaskInputs[parentItem.id] || '';
      const doneCount = subs.filter(s => s.done).length;

      return `
        <div class="mt-2.5 pt-2 border-t border-slate-200/70 dark:border-slate-700/70 space-y-1.5">
          <div class="flex items-center justify-between text-[11px] text-slate-500 dark:text-slate-400">
            <span class="font-bold flex items-center gap-1">
              <i data-lucide="list-checks" class="w-3 h-3"></i>
              <span>하위 할일</span>
            </span>
            <span class="font-extrabold">${doneCount}/${subs.length}</span>
          </div>
          ${subs.map(st => `
            <div
              draggable="true"
              data-drag-type="subtask"
              data-parent-kind="${parentKind}"
              data-parent-id="${parentItem.id}"
              data-subtask-id="${st.id}"
              class="dnd-item flex items-center justify-between gap-1.5 px-2 py-1 rounded-lg bg-white/80 dark:bg-slate-900/70 border border-slate-200/60 dark:border-slate-700/60 text-xs"
            >
              <div class="flex items-center gap-1.5 min-w-0 flex-1">
                <span class="drag-handle text-slate-400 hover:text-indigo-500 p-0.5 shrink-0" title="드래그하여 상위 항목/요일로 이동">
                  <i data-lucide="grip-vertical" class="w-3 h-3"></i>
                </span>
                <button type="button" onclick="toggleSubtaskDone('${parentKind}', '${parentItem.id}', '${st.id}')" class="w-3.5 h-3.5 rounded flex items-center justify-center shrink-0 ${
                  st.done ? 'bg-emerald-600 text-white' : 'border border-slate-300 dark:border-slate-600'
                }">
                  ${st.done ? '<i data-lucide="check" class="w-2.5 h-2.5"></i>' : ''}
                </button>
                <span class="truncate ${st.done ? 'line-through text-slate-400' : ''}">${escapeHtml(st.title)}</span>
              </div>
              <div class="flex items-center gap-0.5 shrink-0">
                <button type="button" onclick="promoteSubtaskToTopLevel('${parentKind}', '${parentItem.id}', '${st.id}', 'auto')" class="p-1 rounded text-slate-400 hover:text-indigo-600" title="상위 할일로 올리기">
                  <i data-lucide="arrow-up-from-line" class="w-3 h-3"></i>
                </button>
                <button type="button" onclick="deleteSubtask('${parentKind}', '${parentItem.id}', '${st.id}')" class="p-1 rounded text-slate-400 hover:text-rose-500" title="하위 할일 삭제">
                  <i data-lucide="x" class="w-3 h-3"></i>
                </button>
              </div>
            </div>
          `).join('')}
          <div class="flex items-center gap-1.5 pt-0.5">
            <input
              type="text"
              value="${escapeHtml(draftVal)}"
              oninput="setInlineSubtaskDraft('${parentItem.id}', this.value)"
              onkeydown="if(event.key==='Enter'){event.preventDefault();addInlineSubtask('${parentKind}','${parentItem.id}');}"
              placeholder="하위 할일 추가..."
              class="flex-1 min-w-0 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-lg px-2 py-1 text-xs focus:outline-none"
            />
            <button type="button" onclick="addInlineSubtask('${parentKind}', '${parentItem.id}')" class="px-2 py-1 rounded-lg bg-slate-200/80 dark:bg-slate-700 hover:bg-slate-300 dark:hover:bg-slate-600 text-[11px] font-bold shrink-0">
              추가
            </button>
          </div>
        </div>
      `;
    }

    function renderGoalCard(goal) {
      const catName = goal.category || DEFAULT_CATEGORIES[0];
      const catMeta = COLOR_MAP[appState.data.categoryColors[catName]] || COLOR_MAP.indigo;
      const tags = Array.isArray(goal.tags) ? goal.tags : [];

      return `
        <div
          draggable="true"
          data-drag-type="goal"
          data-goal-id="${goal.id}"
          data-category="${escapeHtml(catName)}"
          data-drop-zone="parent-card"
          data-target-kind="goal"
          data-target-id="${goal.id}"
          class="dnd-item dnd-dropzone p-3.5 rounded-2xl border ${
            goal.done
              ? 'bg-slate-50/70 dark:bg-slate-800/30 border-slate-200/60 dark:border-slate-800'
              : 'bg-slate-50 dark:bg-slate-800/65 border-slate-200/80 dark:border-slate-700/80'
          } transition select-none flex flex-col justify-between"
        >
          <div>
            <div class="flex items-start gap-2">
              <span class="drag-handle mt-0.5 text-slate-400 hover:text-indigo-500 p-0.5 shrink-0" title="드래그하여 요일 배치 또는 하위 할일 이동">
                <i data-lucide="grip-vertical" class="w-4 h-4"></i>
              </span>
              <button type="button" onclick="toggleGoalDone('${goal.id}')" class="mt-0.5 w-5 h-5 rounded-md flex items-center justify-center shrink-0 transition ${
                goal.done ? 'accent-bg text-white' : 'border-2 border-slate-300 dark:border-slate-600'
              }">
                ${goal.done ? '<i data-lucide="check" class="w-3.5 h-3.5"></i>' : ''}
              </button>
              <div class="flex-1 min-w-0">
                <p class="text-sm font-bold leading-snug break-words cursor-pointer ${goal.done ? 'line-through text-slate-400' : ''}" onclick="openGoalModal('${goal.id}')">${escapeHtml(goal.title)}</p>
                <div class="flex flex-wrap items-center gap-1 mt-1.5">
                  <span class="px-2 py-0.5 rounded-md text-[10px] font-bold ${catMeta.pill}">${escapeHtml(catName)}</span>
                  ${goal.reminderActive && goal.reminderTime ? `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded text-[10px] font-bold bg-amber-100 text-amber-800 dark:bg-amber-500/20 dark:text-amber-300"><i data-lucide="bell" class="w-2.5 h-2.5"></i>${escapeHtml(goal.reminderTime)}</span>` : ''}
                  ${tags.map(tg => `<span onclick="setTagFilter('${escapeJs(tg)}')" class="cursor-pointer px-1.5 py-0.5 rounded bg-violet-100 dark:bg-violet-500/20 text-violet-700 dark:text-violet-300 text-[10px] font-bold">#${escapeHtml(tg)}</span>`).join('')}
                </div>
              </div>
              <div class="flex items-center gap-0.5 shrink-0">
                <button type="button" onclick="openGoalModal('${goal.id}')" class="p-1 rounded-lg text-slate-400 hover:text-indigo-500" title="수정">
                  <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                </button>
                <button type="button" onclick="deleteGoal('${goal.id}')" class="p-1 rounded-lg text-slate-400 hover:text-rose-500" title="삭제">
                  <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                </button>
              </div>
            </div>
          </div>
          ${renderSubtaskBlock('goal', goal)}
        </div>
      `;
    }

    function renderTaskCard(task, showCatBadge) {
      const catName = task.category || DEFAULT_CATEGORIES[0];
      const catMeta = COLOR_MAP[appState.data.categoryColors[catName]] || COLOR_MAP.indigo;
      const tags = Array.isArray(task.tags) ? task.tags : [];
      const prioBadge = {
        high: '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-rose-100 text-rose-700 dark:bg-rose-500/20 dark:text-rose-300">상</span>',
        medium: '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-amber-100 text-amber-800 dark:bg-amber-500/20 dark:text-amber-300">중</span>',
        low: '<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-emerald-100 text-emerald-700 dark:bg-emerald-500/20 dark:text-emerald-300">하</span>'
      }[task.priority || 'medium'];

      return `
        <div
          draggable="true"
          data-drag-type="task"
          data-task-id="${task.id}"
          data-day="${task.day}"
          data-category="${escapeHtml(catName)}"
          data-drop-zone="parent-card"
          data-target-kind="task"
          data-target-id="${task.id}"
          class="dnd-item dnd-dropzone p-3 rounded-xl border ${
            task.done
              ? 'bg-slate-50/70 dark:bg-slate-800/30 border-slate-100 dark:border-slate-800'
              : 'bg-slate-50 dark:bg-slate-800/70 border-slate-200/70 dark:border-slate-700/70'
          } transition select-none"
        >
          <div class="flex items-start gap-2">
            <span class="drag-handle mt-0.5 text-slate-400 hover:text-indigo-500 p-0.5 shrink-0" title="드래그하여 이동">
              <i data-lucide="grip-vertical" class="w-3.5 h-3.5"></i>
            </span>
            <button type="button" onclick="toggleTaskDone('${task.id}')" class="mt-0.5 w-4 h-4 rounded flex items-center justify-center shrink-0 ${
              task.done ? 'accent-bg text-white' : 'border-2 border-slate-300 dark:border-slate-600'
            }">
              ${task.done ? '<i data-lucide="check" class="w-3 h-3"></i>' : ''}
            </button>
            <div class="flex-1 min-w-0">
              <p class="text-xs sm:text-sm font-semibold leading-snug break-words cursor-pointer ${task.done ? 'line-through text-slate-400' : ''}" onclick="editTaskModal('${task.id}')">${escapeHtml(task.title)}</p>
              <div class="flex flex-wrap items-center gap-1 mt-1.5">
                ${prioBadge}
                ${showCatBadge ? `<span class="px-1.5 py-0.5 rounded text-[10px] font-bold ${catMeta.pill}">${escapeHtml(catName)}</span>` : `<span class="px-1.5 py-0.5 rounded text-[10px] font-semibold bg-slate-200/80 dark:bg-slate-700 text-slate-600 dark:text-slate-300">${DAY_SHORT[Number(task.day) || 0]}</span>`}
                ${task.reminderActive && task.reminderTime ? `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded text-[10px] font-bold bg-amber-100 text-amber-800 dark:bg-amber-500/20 dark:text-amber-300"><i data-lucide="bell" class="w-2.5 h-2.5"></i>${escapeHtml(task.reminderTime)}</span>` : ''}
                ${tags.map(tg => `<span onclick="setTagFilter('${escapeJs(tg)}')" class="cursor-pointer px-1.5 py-0.5 rounded bg-violet-100 dark:bg-violet-500/20 text-violet-700 dark:text-violet-300 text-[10px] font-bold">#${escapeHtml(tg)}</span>`).join('')}
              </div>
              ${task.memo ? `<p class="text-[11px] text-slate-400 truncate mt-1">${escapeHtml(task.memo)}</p>` : ''}
            </div>
            <button type="button" onclick="deleteTask('${task.id}')" class="p-1 text-slate-400 hover:text-rose-500 shrink-0" title="삭제">
              <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
            </button>
          </div>
          ${renderSubtaskBlock('task', task)}
        </div>
      `;
    }

    function renderWeeklySection() {
      const wk = getActiveWeek();
      const mon = new Date(appState.currentMonday);
      const sun = new Date(mon);
      sun.setDate(mon.getDate() + 6);

      document.getElementById('weekSubtitleLabel').textContent = `${mon.getFullYear()}년 ${mon.getMonth() + 1}월 · 주간(${formatWeekKey(mon)})`;
      document.getElementById('weekRangeHeading').textContent = `${mon.getMonth() + 1}월 ${mon.getDate()}일 — ${sun.getMonth() + 1}월 ${sun.getDate()}일`;

      const quickGoalCat = document.getElementById('quickGoalCategorySelect');
      const prevQuickVal = quickGoalCat.value || appState.data.categories[0];
      populateCategorySelect(quickGoalCat, prevQuickVal);

      const goalsCount = wk.goals.length;
      const countBadge = document.getElementById('weeklyGoalsCountBadge');
      countBadge.textContent = `${goalsCount} / ${MAX_WEEKLY_GOALS}`;
      const addGoalBtn = document.getElementById('addWeeklyGoalBtn');
      addGoalBtn.disabled = goalsCount >= MAX_WEEKLY_GOALS;
      addGoalBtn.classList.toggle('opacity-50', goalsCount >= MAX_WEEKLY_GOALS);

      const filteredGoals = wk.goals.filter(matchesActiveFilters);
      const goalsContainer = document.getElementById('weeklyGoalsContainer');
      if (filteredGoals.length === 0) {
        goalsContainer.innerHTML = `
          <div class="col-span-full py-6 px-4 rounded-xl bg-slate-50 dark:bg-slate-800/40 text-center text-xs text-slate-400">
            등록된 이번 주 목표가 없습니다. [목표 추가]를 눌러 카테고리별로 최대 ${MAX_WEEKLY_GOALS}개까지 추가해 보세요.
          </div>
        `;
      } else {
        goalsContainer.innerHTML = filteredGoals.map(renderGoalCard).join('');
      }

      const filteredTasks = wk.tasks.filter(matchesActiveFilters);
      const totalTasks = filteredTasks.length;
      const doneTasks = filteredTasks.filter(t => t.done).length;
      const pct = totalTasks === 0 ? 0 : Math.round((doneTasks / totalTasks) * 100);
      document.getElementById('weeklyCompletionLabel').textContent = `${pct}% (${doneTasks}/${totalTasks})`;
      document.getElementById('weeklyCompletionBar').style.width = `${pct}%`;
      document.getElementById('weeklyTasksCountBadge').textContent = `${totalTasks}건`;

      const mobileSel = document.getElementById('mobileDaySelector');
      mobileSel.innerHTML = DAY_SHORT.map((sName, idx) => {
        const d = new Date(mon);
        d.setDate(mon.getDate() + idx);
        const isSelected = !appState.mobileShowAllDays && appState.selectedMobileDay === idx;
        const cnt = filteredTasks.filter(t => Number(t.day) === idx).length;
        return `
          <button
            type="button"
            onclick="selectMobileDay(${idx})"
            data-drop-zone="day-tab"
            data-day="${idx}"
            class="dnd-dropzone flex-1 min-w-[44px] py-2 px-1 rounded-xl flex flex-col items-center gap-0.5 border transition ${
              isSelected ? 'accent-bg text-white border-transparent shadow-sm' : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300'
            }"
          >
            <span class="text-[11px] font-bold pointer-events-none">${sName}</span>
            <span class="text-xs font-semibold pointer-events-none ${isSelected ? 'text-white/90' : 'text-slate-400'}">${d.getDate()}</span>
            <span class="w-1.5 h-1.5 rounded-full pointer-events-none ${cnt > 0 ? (isSelected ? 'bg-white' : 'bg-indigo-500') : 'bg-transparent'}"></span>
          </button>
        `;
      }).join('');

      const todayStr = new Date().toDateString();
      const daysGrid = document.getElementById('weeklyDaysGrid');
      daysGrid.innerHTML = DAY_NAMES.map((dayName, idx) => {
        const d = new Date(mon);
        d.setDate(mon.getDate() + idx);
        const isToday = d.toDateString() === todayStr;
        const dayTasks = filteredTasks.filter(t => Number(t.day) === idx);
        const hiddenMobile = (!appState.mobileShowAllDays && appState.selectedMobileDay !== idx) ? 'hidden md:flex' : 'flex';

        return `
          <div
            data-drop-zone="day-col"
            data-day="${idx}"
            class="dnd-dropzone ${hiddenMobile} flex-col bg-white dark:bg-slate-900 rounded-2xl border ${
              isToday ? 'border-indigo-400 dark:border-indigo-500 ring-1 ring-indigo-400/30' : 'border-slate-200 dark:border-slate-800'
            } p-4 shadow-sm min-h-[240px] transition"
          >
            <div class="flex items-center justify-between pb-3 mb-3 border-b border-slate-100 dark:border-slate-800">
              <div class="flex items-center gap-2">
                <span class="font-bold text-sm ${idx >= 5 ? 'text-rose-500' : ''}">${dayName}</span>
                <span class="text-xs text-slate-400">${d.getMonth() + 1}/${d.getDate()}</span>
                ${isToday ? '<span class="text-[10px] font-bold px-1.5 py-0.5 rounded accent-soft-bg accent-text">오늘</span>' : ''}
              </div>
              <button type="button" onclick="openTaskModal(${idx})" class="p-1 rounded-lg text-slate-400 hover:text-indigo-600 hover:bg-slate-100 dark:hover:bg-slate-800" title="${dayName} 할 일 추가">
                <i data-lucide="plus" class="w-4 h-4"></i>
              </button>
            </div>
            <div class="flex-1 space-y-2">
              ${dayTasks.length === 0
                ? `<div class="h-full flex flex-col items-center justify-center py-8 text-center text-xs text-slate-400">일정이나 목표를 이곳에 드래그하세요</div>`
                : dayTasks.map(tk => renderTaskCard(tk, true)).join('')
              }
            </div>
          </div>
        `;
      }).join('');
    }

    function renderCategorySection() {
      const wk = getActiveWeek();
      const allGoals = wk.goals || [];
      const allTasks = wk.tasks || [];

      const summaryEl = document.getElementById('categorySummaryCards');
      summaryEl.innerHTML = appState.data.categories.map(cat => {
        const gList = allGoals.filter(g => g.category === cat);
        const tList = allTasks.filter(t => t.category === cat);
        const total = gList.length + tList.length;
        const done = gList.filter(g => g.done).length + tList.filter(t => t.done).length;
        const pct = total === 0 ? 0 : Math.round((done / total) * 100);
        const meta = COLOR_MAP[appState.data.categoryColors[cat]] || COLOR_MAP.indigo;

        return `
          <button type="button" onclick="setCategoryFilter('${escapeJs(cat)}')" class="text-left p-3.5 rounded-2xl border transition ${
            appState.selectedCategoryFilter === cat
              ? 'border-indigo-500 bg-indigo-50/60 dark:bg-indigo-950/30'
              : 'bg-white dark:bg-slate-900 border-slate-200 dark:border-slate-800'
          }">
            <div class="flex items-center justify-between gap-1 mb-1.5">
              <span class="inline-flex items-center gap-1.5 text-xs font-bold truncate">
                <span class="w-2 h-2 rounded-full ${meta.dot} shrink-0"></span>
                <span class="truncate">${escapeHtml(cat)}</span>
              </span>
              <span class="text-xs font-extrabold accent-text">${pct}%</span>
            </div>
            <div class="w-full h-1.5 bg-slate-200 dark:bg-slate-700 rounded-full overflow-hidden mb-1">
              <div class="h-full ${meta.bar} rounded-full" style="width:${pct}%"></div>
            </div>
            <span class="text-[11px] text-slate-400">${done}/${total} 완료</span>
          </button>
        `;
      }).join('');

      const colsEl = document.getElementById('categoryBoardColumns');
      const visibleCats = appState.selectedCategoryFilter === '전체'
        ? appState.data.categories
        : appState.data.categories.filter(c => c === appState.selectedCategoryFilter);

      colsEl.innerHTML = visibleCats.map(cat => {
        const meta = COLOR_MAP[appState.data.categoryColors[cat]] || COLOR_MAP.indigo;
        const catGoals = allGoals.filter(g => g.category === cat && matchesActiveFilters(g));
        const catTasks = allTasks.filter(t => t.category === cat && matchesActiveFilters(t));
        const isDefault = DEFAULT_CATEGORIES.includes(cat);

        return `
          <div
            data-drop-zone="category-col"
            data-category="${escapeHtml(cat)}"
            class="dnd-dropzone bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-4 shadow-sm flex flex-col min-h-[240px] transition"
          >
            <div class="flex items-center justify-between pb-3 mb-3 border-b border-slate-100 dark:border-slate-800 gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="px-2.5 py-0.5 rounded-lg text-xs font-bold truncate ${meta.pill}">${escapeHtml(cat)}</span>
                <span class="text-xs font-bold text-slate-400 shrink-0">${catGoals.length + catTasks.length}건</span>
              </div>
              <div class="flex items-center gap-1 shrink-0">
                <button type="button" onclick="renameCategoryPrompt('${escapeJs(cat)}')" class="p-1 rounded-lg text-slate-400 hover:text-indigo-500" title="이름 변경">
                  <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                </button>
                ${!isDefault ? `
                  <button type="button" onclick="deleteCategoryItem('${escapeJs(cat)}')" class="p-1 rounded-lg text-slate-400 hover:text-rose-500" title="카테고리 삭제">
                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                  </button>
                ` : ''}
                <button type="button" onclick="openTaskModal(null, '${escapeJs(cat)}')" class="p-1 rounded-lg text-slate-400 hover:text-indigo-500" title="일정 추가">
                  <i data-lucide="plus" class="w-4 h-4"></i>
                </button>
              </div>
            </div>
            <div class="flex-1 space-y-2.5">
              ${catGoals.map(renderGoalCard).join('')}
              ${catTasks.map(tk => renderTaskCard(tk, false)).join('')}
              ${(catGoals.length + catTasks.length) === 0 ? `<div class="py-8 text-center text-xs text-slate-400">이 영역으로 드래그해 카테고리를 변경하세요</div>` : ''}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderTagsSection() {
      const wk = getActiveWeek();
      const targetTags = appState.selectedTagFilter === '전체'
        ? appState.data.tags
        : appState.data.tags.filter(t => t === appState.selectedTagFilter);

      const container = document.getElementById('tagExplorerGroups');
      if (!targetTags || targetTags.length === 0) {
        container.innerHTML = `<div class="col-span-full bg-white dark:bg-slate-900 rounded-2xl p-8 text-center text-xs text-slate-400 border border-slate-200 dark:border-slate-800">표시할 태그가 없습니다.</div>`;
        return;
      }

      container.innerHTML = targetTags.map(tg => {
        const matchedGoals = (wk.goals || []).filter(g => (g.tags || []).includes(tg) && (appState.selectedCategoryFilter === '전체' || g.category === appState.selectedCategoryFilter));
        const matchedTasks = (wk.tasks || []).filter(t => (t.tags || []).includes(tg) && (appState.selectedCategoryFilter === '전체' || t.category === appState.selectedCategoryFilter));

        return `
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 p-4 shadow-sm space-y-3">
            <div class="flex items-center justify-between pb-2.5 border-b border-slate-100 dark:border-slate-800">
              <button type="button" onclick="setTagFilter('${escapeJs(tg)}')" class="px-2.5 py-1 rounded-lg bg-violet-100 dark:bg-violet-500/20 text-violet-700 dark:text-violet-300 text-xs font-extrabold">
                #${escapeHtml(tg)}
              </button>
              <span class="text-xs font-bold text-slate-400">${matchedGoals.length + matchedTasks.length}건</span>
            </div>
            <div class="space-y-2">
              ${matchedGoals.map(renderGoalCard).join('')}
              ${matchedTasks.map(tk => renderTaskCard(tk, true)).join('')}
              ${(matchedGoals.length + matchedTasks.length) === 0 ? `<p class="text-xs text-slate-400 py-4 text-center">연결된 항목이 없습니다.</p>` : ''}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderReminderSummary() {
      const todayIdx = getTodayDayIndex();
      const thisWk = appState.data.weeks?.[formatWeekKey(getMonday(new Date()))] || { goals: [], tasks: [] };
      const cnt = (thisWk.goals || []).filter(g => g.reminderActive && g.reminderTime && !g.done).length +
                  (thisWk.tasks || []).filter(t => t.reminderActive && t.reminderTime && Number(t.day) === todayIdx && !t.done).length;
      document.getElementById('reminderSummaryChip').textContent = `오늘 알림 ${cnt}건`;
      ['Desktop', 'Mobile'].forEach(suf => {
        const b = document.getElementById(`reminderBadge${suf}`);
        if (b) b.classList.toggle('hidden', cnt === 0);
      });
    }

    // ==================== 마우스 & 터치 드래그 앤 드롭 ====================
    const dnd = {
      active: false,
      payload: null,
      sourceEl: null,
      ghostEl: null,
      dropZone: null,
      dropPos: 'after'
    };

    function clearDragState() {
      document.querySelectorAll('.dragging-source').forEach(el => el.classList.remove('dragging-source'));
      document.querySelectorAll('.drop-zone-active, .drop-subtask-target, .drop-pos-before, .drop-pos-after').forEach(el => {
        el.classList.remove('drop-zone-active', 'drop-subtask-target', 'drop-pos-before', 'drop-pos-after');
      });
      if (dnd.ghostEl) {
        dnd.ghostEl.remove();
        dnd.ghostEl = null;
      }
      dnd.active = false;
      dnd.payload = null;
      dnd.sourceEl = null;
      dnd.dropZone = null;
    }

    function readDragPayload(el) {
      const type = el?.dataset?.dragType;
      if (!type) return null;
      if (type === 'goal') {
        return { type: 'goal', goalId: el.dataset.goalId, category: el.dataset.category };
      }
      if (type === 'task') {
        return { type: 'task', taskId: el.dataset.taskId, day: Number(el.dataset.day), category: el.dataset.category };
      }
      if (type === 'subtask') {
        return {
          type: 'subtask',
          parentKind: el.dataset.parentKind,
          parentId: el.dataset.parentId,
          subtaskId: el.dataset.subtaskId
        };
      }
      return null;
    }

    function canDropOnZone(dragType, zoneType) {
      if (dragType === 'goal') return ['day-col', 'day-tab', 'category-col', 'parent-card'].includes(zoneType);
      if (dragType === 'task') return ['day-col', 'day-tab', 'category-col', 'parent-card'].includes(zoneType);
      if (dragType === 'subtask') return ['day-col', 'day-tab', 'category-col', 'goals-zone'].includes(zoneType);
      return false;
    }

    function updateDropHighlight(zoneEl, clientY) {
      document.querySelectorAll('.drop-zone-active, .drop-subtask-target, .drop-pos-before, .drop-pos-after').forEach(el => {
        el.classList.remove('drop-zone-active', 'drop-subtask-target', 'drop-pos-before', 'drop-pos-after');
      });
      dnd.dropZone = null;
      if (!dnd.active || !dnd.payload || !zoneEl) return;

      const zoneType = zoneEl.dataset.dropZone;
      if (!canDropOnZone(dnd.payload.type, zoneType)) return;

      if (zoneType === 'parent-card') {
        if (dnd.payload.type === 'goal' && zoneEl.dataset.targetKind === 'goal' && zoneEl.dataset.targetId === dnd.payload.goalId) return;
        if (dnd.payload.type === 'task' && zoneEl.dataset.targetKind === 'task' && zoneEl.dataset.targetId === dnd.payload.taskId) return;
        dnd.dropZone = zoneEl;
        zoneEl.classList.add('drop-subtask-target');
        return;
      }

      dnd.dropZone = zoneEl;
      const rect = zoneEl.getBoundingClientRect();
      dnd.dropPos = clientY < rect.top + rect.height / 2 ? 'before' : 'after';
      zoneEl.classList.add('drop-zone-active');
    }

    function applyDropResult() {
      const p = dnd.payload;
      const z = dnd.dropZone;
      if (!p || !z) return;
      const zType = z.dataset.dropZone;
      const wk = getActiveWeek();

      if (p.type === 'subtask') {
        if (zType === 'goals-zone') {
          promoteSubtaskToTopLevel(p.parentKind, p.parentId, p.subtaskId, 'goal');
        } else if (zType === 'day-col' || zType === 'day-tab') {
          const targetDay = Number(z.dataset.day);
          promoteSubtaskToTopLevel(p.parentKind, p.parentId, p.subtaskId, 'task', targetDay, null);
        } else if (zType === 'category-col') {
          promoteSubtaskToTopLevel(p.parentKind, p.parentId, p.subtaskId, 'auto', null, z.dataset.category);
        }
        return;
      }

      if (zType === 'parent-card') {
        demoteTopLevelIntoSubtask(p.type, p.type === 'goal' ? p.goalId : p.taskId, z.dataset.targetKind, z.dataset.targetId);
        return;
      }

      if (p.type === 'goal') {
        const idx = wk.goals.findIndex(g => g.id === p.goalId);
        if (idx === -1) return;
        const goalItem = wk.goals[idx];

        if (zType === 'category-col') {
          goalItem.category = z.dataset.category;
          commitChanges(`목표 카테고리를 "${goalItem.category}"(으)로 변경했습니다.`);
        } else if (zType === 'day-col' || zType === 'day-tab') {
          const targetDay = Number(z.dataset.day);
          wk.tasks.push({
            id: uid('task'),
            day: targetDay,
            category: goalItem.category || DEFAULT_CATEGORIES[0],
            title: goalItem.title,
            priority: 'high',
            tags: [...(goalItem.tags || [])],
            reminderTime: goalItem.reminderTime || '',
            reminderActive: Boolean(goalItem.reminderActive && goalItem.reminderTime),
            memo: `이번 주 목표에서 일정 배치`,
            done: goalItem.done,
            subtasks: (goalItem.subtasks || []).map(s => ({ id: uid('sub'), title: s.title, done: s.done }))
          });
          if (zType === 'day-tab' && !appState.mobileShowAllDays) appState.selectedMobileDay = targetDay;
          commitChanges(`"${goalItem.title}" 목표를 ${DAY_NAMES[targetDay]} 일정에 추가했습니다.`);
        }
        return;
      }

      if (p.type === 'task') {
        const idx = wk.tasks.findIndex(t => t.id === p.taskId);
        if (idx === -1) return;
        const [taskItem] = wk.tasks.splice(idx, 1);

        if (zType === 'day-col' || zType === 'day-tab') {
          const targetDay = Number(z.dataset.day);
          taskItem.day = targetDay;
          wk.tasks.push(taskItem);
          if (zType === 'day-tab' && !appState.mobileShowAllDays) appState.selectedMobileDay = targetDay;
          commitChanges(`"${taskItem.title}"을(를) ${DAY_NAMES[targetDay]}로 이동했습니다.`);
        } else if (zType === 'category-col') {
          taskItem.category = z.dataset.category;
          wk.tasks.push(taskItem);
          commitChanges(`"${taskItem.title}"을(를) "${taskItem.category}" 카테고리로 이동했습니다.`);
        }
      }
    }

    document.addEventListener('dragstart', (e) => {
      const item = e.target.closest('.dnd-item');
      if (!item) return;
      const payload = readDragPayload(item);
      if (!payload) return;
      dnd.active = true;
      dnd.payload = payload;
      dnd.sourceEl = item;
      e.dataTransfer.effectAllowed = 'move';
      e.dataTransfer.setData('text/plain', JSON.stringify(payload));
      setTimeout(() => item.classList.add('dragging-source'), 0);
    });

    document.addEventListener('dragover', (e) => {
      if (!dnd.active) return;
      const zone = e.target.closest('.dnd-dropzone');
      if (zone) {
        e.preventDefault();
        e.dataTransfer.dropEffect = 'move';
        updateDropHighlight(zone, e.clientY);
      }
    });

    document.addEventListener('drop', (e) => {
      if (!dnd.active) return;
      e.preventDefault();
      applyDropResult();
      clearDragState();
    });

    document.addEventListener('dragend', clearDragState);

    document.addEventListener('touchstart', (e) => {
      const handle = e.target.closest('.drag-handle');
      if (!handle) return;
      const item = handle.closest('.dnd-item');
      if (!item) return;
      const payload = readDragPayload(item);
      if (!payload) return;

      e.preventDefault();
      const touch = e.touches[0];
      const rect = item.getBoundingClientRect();

      dnd.active = true;
      dnd.payload = payload;
      dnd.sourceEl = item;

      const ghost = item.cloneNode(true);
      ghost.classList.add('touch-drag-ghost');
      ghost.style.width = `${rect.width}px`;
      ghost.style.left = `${touch.clientX - rect.width * 0.25}px`;
      ghost.style.top = `${touch.clientY - 24}px`;
      document.body.appendChild(ghost);
      dnd.ghostEl = ghost;
      item.classList.add('dragging-source');
    }, { passive: false });

    document.addEventListener('touchmove', (e) => {
      if (!dnd.active || !dnd.ghostEl) return;
      e.preventDefault();
      const touch = e.touches[0];
      const w = dnd.ghostEl.offsetWidth;
      dnd.ghostEl.style.left = `${touch.clientX - w * 0.25}px`;
      dnd.ghostEl.style.top = `${touch.clientY - 24}px`;

      const below = document.elementFromPoint(touch.clientX, touch.clientY);
      const zone = below ? below.closest('.dnd-dropzone') : null;
      updateDropHighlight(zone, touch.clientY);
    }, { passive: false });

    document.addEventListener('touchend', () => {
      if (!dnd.active) return;
      applyDropResult();
      clearDragState();
    });

    document.addEventListener('touchcancel', clearDragState);

    // ==================== 모달 & 토스트 ====================
    window.openModal = function(id) {
      document.getElementById(id).classList.remove('hidden');
      lucide.createIcons();
    };

    window.closeModal = function(id) {
      document.getElementById(id).classList.add('hidden');
    };

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toastContainer');
      const el = document.createElement('div');
      const cls = type === 'success'
        ? 'bg-slate-900 dark:bg-indigo-600 text-white'
        : (type === 'error' ? 'bg-rose-600 text-white' : 'bg-slate-800 text-white');
      el.className = `${cls} px-4 py-2.5 rounded-xl shadow-lg text-xs sm:text-sm font-semibold animate-fade-up`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transition = 'opacity 0.25s';
        setTimeout(() => el.remove(), 250);
      }, 2400);
    }

    document.getElementById('desktopThemeBtn').addEventListener('click', toggleDarkMode);

    window.addEventListener('beforeunload', () => {
      saveLocalState();
    });

    window.addEventListener('DOMContentLoaded', () => {
      loadLocalState();
      applyAppearance();
      refreshSyncIndicatorFromConfig();
      renderAll();
      checkRemindersTick();
      setInterval(checkRemindersTick, 20000);
    });
  </script>
</body>
</html>
