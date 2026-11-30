<!DOCTYPE html>
<html lang="ku" dir="rtl" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wood Sheet Cutting Optimizer — ZAVAR3D</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
    };
  </script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Noto+Sans+Arabic:wght@400;500;600;700;800;900&display=swap"
    rel="stylesheet"
  />
  <style>
    body {
      font-family: 'Inter', 'Noto Sans Arabic', sans-serif;
    }

    .placed-piece-group {
      cursor: pointer;
      transition: opacity 0.15s ease;
    }

    .placed-piece-group:hover .placed-piece-rect {
      filter: brightness(1.07);
    }

    @keyframes pieceFlashPulse {
      0% {
        background-color: rgba(245, 158, 11, 0.28);
        transform: scale(1.01);
      }
      100% {
        background-color: transparent;
        transform: scale(1);
      }
    }

    .piece-flash-highlight {
      animation: pieceFlashPulse 1.15s ease-out;
    }

    /* Dedicated Print Stylesheet for Workshop Print Sheet / PDF */
    @media print {
      @page {
        size: A4 portrait;
        margin: 10mm;
      }

      body * {
        visibility: hidden !important;
      }

      #workshopPrintModal,
      #workshopPrintModal * {
        visibility: visible !important;
      }

      #workshopPrintModal {
        position: static !important;
        inset: auto !important;
        display: block !important;
        background: #ffffff !important;
        padding: 0 !important;
        overflow: visible !important;
      }

      .no-print {
        display: none !important;
      }

      #workshopPrintSheetContent {
        box-shadow: none !important;
        border: none !important;
        max-width: 100% !important;
        width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
        background: #ffffff !important;
        color: #0f172a !important;
      }

      .print-sheet-page {
        break-inside: avoid;
        page-break-inside: avoid;
      }

      .print-sheet-break {
        page-break-before: always;
        break-before: page;
      }
    }
  </style>
</head>
<body class="min-h-screen bg-slate-100 dark:bg-slate-950 text-slate-900 dark:text-slate-100 transition-colors duration-200">
  <div id="app" class="max-w-7xl mx-auto px-3 sm:px-6 py-4 sm:py-6">
    <!-- Top Header -->
    <header class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4 pb-5 border-b border-slate-200 dark:border-slate-800">
      <div>
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-black text-lg shadow-sm">
            Z3
          </div>
          <div>
            <h1 id="appTitle" class="text-xl sm:text-2xl font-extrabold tracking-tight">بەرنامێ برینا تەبەقا داری</h1>
            <p id="appSubtitle" class="text-xs sm:text-sm text-slate-600 dark:text-slate-400">سیستەمێ رێکخستنا برینێ و کێمکرنا تەلەفێ بۆ وەرشێن داری</p>
          </div>
        </div>
      </div>

      <!-- Controls: Workshop Print/PDF, Locked Unit Selector (cm/mm), Language, Dark Mode -->
      <div class="flex flex-wrap items-center gap-2 sm:gap-3">
        <!-- Dedicated Workshop Print / PDF Trigger -->
        <button
          type="button"
          onclick="openWorkshopPrintModal()"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-amber-500 hover:bg-amber-400 text-slate-950 shadow-sm transition cursor-pointer flex items-center gap-1.5"
        >
          <span>🖨️</span>
          <span data-i18n="workshopPrintBtn">چاپکرنا PDF / وەرشێ</span>
        </button>

        <!-- Locked Workshop Unit Selector (cm / mm only, no meters, no auto-number conversion) -->
        <div class="flex items-center rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 p-1 shadow-sm">
          <button
            type="button"
            data-unit="cm"
            onclick="setUnit('cm')"
            class="unit-btn px-2.5 py-1 rounded-lg text-xs font-bold transition cursor-pointer"
          >
            cm
          </button>
          <button
            type="button"
            data-unit="mm"
            onclick="setUnit('mm')"
            class="unit-btn px-2.5 py-1 rounded-lg text-xs font-bold transition cursor-pointer"
          >
            mm
          </button>
          <button
            type="button"
            id="unitLockBtn"
            onclick="toggleUnitLock()"
            class="ms-1 px-2 py-1 rounded-lg text-xs font-extrabold border transition cursor-pointer flex items-center gap-1"
            title="قفلکرنا یەکەیا پیڤانێ د ناڤ وەرشێ دا"
          >
            <span id="unitLockIcon">🔓</span>
            <span id="unitLockText" class="hidden sm:inline" data-i18n="unitLockedBadge">یەکە قفلە</span>
          </button>
        </div>

        <!-- Language Switcher -->
        <div class="flex items-center rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 p-1 shadow-sm">
          <button
            type="button"
            data-lang="ku"
            onclick="setLanguage('ku')"
            class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition cursor-pointer"
          >
            کوردی
          </button>
          <button
            type="button"
            data-lang="ar"
            onclick="setLanguage('ar')"
            class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition cursor-pointer"
          >
            عربي
          </button>
          <button
            type="button"
            data-lang="en"
            onclick="setLanguage('en')"
            class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition cursor-pointer"
          >
            EN
          </button>
        </div>

        <!-- Dark Mode Toggle -->
        <button
          type="button"
          id="darkModeToggle"
          onclick="toggleDarkMode()"
          class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-xs sm:text-sm font-bold shadow-sm hover:bg-slate-50 dark:hover:bg-slate-800 transition cursor-pointer flex items-center gap-1.5"
          aria-label="Toggle Dark Mode"
        >
          <span id="themeIcon">🌙</span>
          <span id="themeLabel">Dark</span>
        </button>
      </div>
    </header>

    <!-- Notification Banner -->
    <div id="messageBox" class="hidden mt-4 rounded-xl px-4 py-3 text-xs sm:text-sm font-semibold border"></div>

    <!-- Main Content -->
    <main id="mainContent" class="mt-6">
      <!-- Top Summary Cards -->
      <section class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4 mb-6">
        <div class="rounded-2xl p-4 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-xs font-bold text-slate-500 dark:text-slate-400" data-i18n="totalSheetsLabel">کۆمێ تەبەقان</div>
          <div id="statTotalSheets" class="text-2xl font-black mt-1 text-amber-600 dark:text-amber-400">0</div>
          <div id="statTotalSheetsSub" class="text-xs text-slate-500 dark:text-slate-400 mt-1"></div>
        </div>

        <div class="rounded-2xl p-4 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-xs font-bold text-slate-500 dark:text-slate-400" data-i18n="reusableOffcutsCardLabel">پارچەیێن تەلەفی یێن مەزن (عەمبار)</div>
          <div id="statReusableOffcuts" class="text-2xl font-black mt-1 text-emerald-600 dark:text-emerald-400">0</div>
          <div id="statReusableOffcutsSub" class="text-xs text-slate-500 dark:text-slate-400 mt-1"></div>
        </div>

        <div class="rounded-2xl p-4 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-xs font-bold text-slate-500 dark:text-slate-400" data-i18n="sawScrapCardLabel">تەلەفێن بچووک یێن بەر منشاری</div>
          <div id="statSawScraps" class="text-2xl font-black mt-1 text-slate-700 dark:text-slate-300">0</div>
          <div id="statSawScrapsSub" class="text-xs text-slate-500 dark:text-slate-400 mt-1"></div>
        </div>

        <div class="rounded-2xl p-4 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
          <div class="text-xs font-bold text-slate-500 dark:text-slate-400" data-i18n="totalBandingLabel">کۆمێ شریتی لێڤێ (ب مەتر)</div>
          <div id="statTotalBanding" class="text-2xl font-black mt-1 text-sky-600 dark:text-sky-400">0.00 m</div>
          <div id="statTotalBandingSub" class="text-xs text-slate-500 dark:text-slate-400 mt-1"></div>
        </div>
      </section>

      <!-- Main Grid: Controls & Pieces on one side, Sheet Cutting Diagram & Offcuts on the other -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Left Column: Sheet/Saw Settings + Fast Piece Entry + Piece List -->
        <section class="lg:col-span-5 space-y-6">
          <!-- Sheet & Saw Settings Card -->
          <div class="rounded-2xl p-4 sm:p-5 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex items-center justify-between mb-4">
              <h2 class="text-base font-extrabold" data-i18n="sheetSettingsTitle">پێزانینێن تەبەقێ و منشاری</h2>
              <button
                type="button"
                onclick="resetDefaults()"
                class="text-xs font-bold px-2.5 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition cursor-pointer"
                data-i18n="resetDefaultsBtn"
              >
                قیاسێ بنەرەت
              </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
              <div>
                <label for="sheetLengthInput" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
                  <span data-i18n="sheetLengthLabel">درێژیا تەبەقێ</span> (<span class="unit-label">cm</span>)
                </label>
                <input
                  id="sheetLengthInput"
                  type="number"
                  step="any"
                  min="1"
                  value="366"
                  oninput="updateSheetDimensions()"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                />
              </div>

              <div>
                <label for="sheetWidthInput" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
                  <span data-i18n="sheetWidthLabel">فرەهیا تەبەقێ</span> (<span class="unit-label">cm</span>)
                </label>
                <input
                  id="sheetWidthInput"
                  type="number"
                  step="any"
                  min="1"
                  value="183"
                  oninput="updateSheetDimensions()"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                />
              </div>

              <div>
                <label for="boardThicknessInput" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
                  <span data-i18n="boardThicknessLabel">ئەستووریا داری</span> (<span class="unit-label">cm</span>)
                </label>
                <input
                  id="boardThicknessInput"
                  type="number"
                  step="any"
                  min="0.1"
                  value="1.8"
                  oninput="updateBoardThickness(this.value)"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                />
              </div>

              <div>
                <label for="sawTypeSelect" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1" data-i18n="sawTypeLabel">
                  جورێ منشاری
                </label>
                <select
                  id="sawTypeSelect"
                  onchange="handleSawTypeChange(this.value)"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                >
                  <option value="panel_saw" data-i18n="sawPanelSaw">منشارا مێزێ / پانێل (3.2 mm)</option>
                  <option value="circular_saw" data-i18n="sawCircular">منشارا دەستی / Circular (2.5 mm)</option>
                  <option value="cnc_router" data-i18n="sawCnc">CNC Router (4.0 mm)</option>
                  <option value="custom" data-i18n="sawCustom">دەستکاری (Custom)</option>
                </select>
              </div>

              <div>
                <label for="kerfInput" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
                  <span data-i18n="kerfLabel">ئەستووریا ددانێ منشاری (Kerf)</span> (<span class="unit-label">cm</span>)
                </label>
                <input
                  id="kerfInput"
                  type="number"
                  step="any"
                  min="0"
                  value="0.32"
                  oninput="handleCustomKerfInput(this.value)"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                />
              </div>

              <div>
                <label for="edgeTrimInput" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
                  <span data-i18n="edgeTrimLabel">حافە برین (4 لێڤ)</span> (<span class="unit-label">cm</span>)
                </label>
                <input
                  id="edgeTrimInput"
                  type="number"
                  step="any"
                  min="0"
                  value="1"
                  oninput="updateEdgeTrim(this.value)"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                />
                <div id="netSheetPreview" class="text-[11px] font-bold text-amber-700 dark:text-amber-300 mt-1"></div>
              </div>

              <div>
                <label for="reusableThresholdInput" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1">
                  <span data-i18n="reusableThresholdLabel">سنوورێ پارچەیا تەلەفی یا مەزن</span> (<span class="unit-label">cm</span>)
                </label>
                <input
                  id="reusableThresholdInput"
                  type="number"
                  step="any"
                  min="1"
                  value="25"
                  oninput="updateReusableThreshold(this.value)"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500"
                />
                <div id="reusableThresholdHint" class="text-[11px] font-bold text-emerald-700 dark:text-emerald-300 mt-1"></div>
              </div>

              <div>
                <label for="cutModeSelect" class="block text-xs font-bold text-slate-600 dark:text-slate-300 mb-1" data-i18n="cutModeLabel">
                  شێوازێ برینێ (Cut Direction)
                </label>
                <select
                  id="cutModeSelect"
                  onchange="updateCutMode(this.value)"
                  class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                >
                  <option value="length" data-i18n="cutModeLength">ل سەر درێژیێ بهێتە برین</option>
                  <option value="width" data-i18n="cutModeWidth">ل سەر فرەهیێ بهێتە برین</option>
                  <option value="auto" data-i18n="cutModeAuto">ئۆتۆماتیک بهێتە برین</option>
                </select>
              </div>
            </div>
          </div>

          <!-- Fast Quick-Entry Piece Card (Length × Width × Qty + Enter Flow) -->
          <div class="rounded-2xl p-4 sm:p-5 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex items-center justify-between gap-2 mb-3">
              <div>
                <h2 class="text-base font-extrabold" data-i18n="addPieceTitle">زێدەکرنا پارچەیێن برینێ</h2>
                <p id="quickEnterHint" class="text-[11px] font-semibold text-slate-500 dark:text-slate-400 mt-0.5" data-i18n="quickEnterFlowHint">
                  درێژی → Enter → فرەهی → Enter → ژمارە → Enter (زێدەکرنا راستەوخۆ)
                </p>
              </div>
              <button
                type="button"
                id="toggleMoreOptionsBtn"
                onclick="toggleMorePieceOptions()"
                aria-expanded="false"
                class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 border border-slate-300 dark:border-slate-700 transition cursor-pointer flex items-center gap-1.5 shrink-0"
              >
                <span id="moreOptionsSummaryDot" class="w-2 h-2 rounded-full bg-sky-500"></span>
                <span data-i18n="moreOptionsBtn">زیاتر / دەمار و شریت</span>
                <span id="moreOptionsArrow">▾</span>
              </button>
            </div>

            <form id="addPieceForm" onsubmit="handleAddPiece(event)" class="space-y-3">
              <!-- Primary Fast Row: Length × Width × Qty + Optional Name -->
              <div class="grid grid-cols-12 gap-2 items-end">
                <div class="col-span-4 sm:col-span-3">
                  <label for="pieceLengthInput" class="block text-[11px] font-extrabold text-slate-600 dark:text-slate-300 mb-1">
                    <span data-i18n="pieceLengthLabel">درێژی</span>
                  </label>
                  <input
                    id="pieceLengthInput"
                    type="number"
                    step="any"
                    min="0.1"
                    placeholder="80"
                    onkeydown="handleQuickFieldKeyDown(event, 'length')"
                    class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-extrabold focus:outline-none focus:ring-2 focus:ring-amber-500"
                  />
                </div>

                <div class="col-span-4 sm:col-span-3">
                  <label for="pieceWidthInput" class="block text-[11px] font-extrabold text-slate-600 dark:text-slate-300 mb-1">
                    <span data-i18n="pieceWidthLabel">فرەهی</span>
                  </label>
                  <input
                    id="pieceWidthInput"
                    type="number"
                    step="any"
                    min="0.1"
                    placeholder="45"
                    onkeydown="handleQuickFieldKeyDown(event, 'width')"
                    class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-extrabold focus:outline-none focus:ring-2 focus:ring-amber-500"
                  />
                </div>

                <div class="col-span-4 sm:col-span-2">
                  <label for="pieceQtyInput" class="block text-[11px] font-extrabold text-slate-600 dark:text-slate-300 mb-1">
                    <span data-i18n="pieceQtyLabel">ژمارە</span>
                  </label>
                  <input
                    id="pieceQtyInput"
                    type="number"
                    step="1"
                    min="1"
                    value="1"
                    onkeydown="handleQuickFieldKeyDown(event, 'qty')"
                    class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-sm font-extrabold focus:outline-none focus:ring-2 focus:ring-amber-500"
                  />
                </div>

                <div class="col-span-8 sm:col-span-2">
                  <label for="pieceNameInput" class="block text-[11px] font-bold text-slate-500 dark:text-slate-400 mb-1 truncate">
                    <span data-i18n="pieceNameShortLabel">ناڤ (ئیختیاری)</span>
                  </label>
                  <input
                    id="pieceNameInput"
                    type="text"
                    onkeydown="handleQuickFieldKeyDown(event, 'name')"
                    class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
                  />
                </div>

                <div class="col-span-4 sm:col-span-2">
                  <button
                    type="submit"
                    id="quickAddSubmitBtn"
                    class="w-full py-2.5 px-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-xs sm:text-sm shadow-sm transition cursor-pointer"
                    data-i18n="addBtn"
                  >
                    زێدە بکە
                  </button>
                </div>
              </div>

              <!-- Compact Inline Quick Toggles Strip (Grain Lock + Edge Preset) -->
              <div class="flex flex-wrap items-center justify-between gap-2 pt-1 text-xs">
                <label class="inline-flex items-center gap-1.5 cursor-pointer select-none font-bold text-slate-700 dark:text-slate-300">
                  <input
                    id="pieceGrainLockInput"
                    type="checkbox"
                    onchange="syncMoreOptionsSummary()"
                    class="w-4 h-4 rounded accent-amber-500 cursor-pointer"
                  />
                  <span data-i18n="grainLockShortLabel">قفلکرنا دەمارێ 🔒</span>
                </label>

                <div class="flex items-center gap-1 flex-wrap">
                  <span class="text-[11px] font-bold text-slate-500 dark:text-slate-400 me-1" data-i18n="edgeBandingShortLabel">شریت:</span>
                  <button
                    type="button"
                    onclick="applyEdgePreset('none')"
                    class="px-2 py-1 rounded-lg text-[11px] font-bold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition cursor-pointer"
                    data-i18n="edgePresetNone"
                  >
                    بێ شریت
                  </button>
                  <button
                    type="button"
                    onclick="applyEdgePreset('long2')"
                    class="px-2 py-1 rounded-lg text-[11px] font-bold bg-sky-500/15 text-sky-700 dark:text-sky-300 hover:bg-sky-500/25 transition cursor-pointer"
                    data-i18n="edgePresetLong2"
                  >
                    2 درێژی
                  </button>
                  <button
                    type="button"
                    onclick="applyEdgePreset('all4')"
                    class="px-2 py-1 rounded-lg text-[11px] font-bold bg-sky-500/15 text-sky-700 dark:text-sky-300 hover:bg-sky-500/25 transition cursor-pointer"
                    data-i18n="edgePresetAll4"
                  >
                    4 لێڤ
                  </button>
                </div>
              </div>

              <!-- Collapsible Secondary Options: Per-Side Edge Banding & Banding Allowance -->
              <div id="morePieceOptionsPanel" class="hidden pt-2.5 border-t border-slate-200 dark:border-slate-800 space-y-2.5">
                <div class="flex items-center justify-between gap-2">
                  <span class="text-xs font-bold text-slate-600 dark:text-slate-300" data-i18n="edgeBandingLabel">
                    شریتێ لێڤێ (Edge Banding)
                  </span>
                </div>

                <div class="grid grid-cols-4 gap-1.5">
                  <label class="flex items-center justify-center gap-1 px-2 py-1.5 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-bold cursor-pointer select-none">
                    <input id="edgeTopInput" type="checkbox" checked onchange="syncFormEdgeBandingFromInputs()" class="accent-sky-500 cursor-pointer" />
                    <span data-i18n="edgeTop">سەر</span>
                  </label>
                  <label class="flex items-center justify-center gap-1 px-2 py-1.5 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-bold cursor-pointer select-none">
                    <input id="edgeBottomInput" type="checkbox" checked onchange="syncFormEdgeBandingFromInputs()" class="accent-sky-500 cursor-pointer" />
                    <span data-i18n="edgeBottom">بن</span>
                  </label>
                  <label class="flex items-center justify-center gap-1 px-2 py-1.5 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-bold cursor-pointer select-none">
                    <input id="edgeLeftInput" type="checkbox" onchange="syncFormEdgeBandingFromInputs()" class="accent-sky-500 cursor-pointer" />
                    <span data-i18n="edgeLeft">چەپ</span>
                  </label>
                  <label class="flex items-center justify-center gap-1 px-2 py-1.5 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-xs font-bold cursor-pointer select-none">
                    <input id="edgeRightInput" type="checkbox" onchange="syncFormEdgeBandingFromInputs()" class="accent-sky-500 cursor-pointer" />
                    <span data-i18n="edgeRight">راست</span>
                  </label>
                </div>

                <div class="flex items-center justify-between gap-2 pt-1">
                  <label for="bandingAllowanceSelect" class="text-xs font-bold text-slate-600 dark:text-slate-300" data-i18n="bandingAllowanceLabel">
                    زیادەیا شریتی
                  </label>
                  <select
                    id="bandingAllowanceSelect"
                    onchange="updateBandingAllowance(this.value)"
                    class="px-2.5 py-1 rounded-lg bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-sky-500"
                  >
                    <option value="0">0%</option>
                    <option value="5" selected>5%</option>
                    <option value="10">10%</option>
                    <option value="15">15%</option>
                  </select>
                </div>
              </div>
            </form>

            <!-- Pieces List -->
            <div class="mt-5 pt-4 border-t border-slate-200 dark:border-slate-800">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
                <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-500 dark:text-slate-400" data-i18n="piecesListTitle">
                  لیستا پارچەیێن داخلبووی
                </h3>
                <div class="flex items-center gap-1.5 flex-wrap">
                  <button
                    type="button"
                    onclick="setAllPiecesGrainLock(true)"
                    class="text-[11px] font-bold px-2 py-1 rounded-lg bg-amber-500/15 text-amber-700 dark:text-amber-300 hover:bg-amber-500/25 transition cursor-pointer"
                    data-i18n="lockAllGrainBtn"
                  >
                    قفلکرنا هەمی دەماران 🔒
                  </button>
                  <button
                    type="button"
                    onclick="setAllPiecesGrainLock(false)"
                    class="text-[11px] font-bold px-2 py-1 rounded-lg bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition cursor-pointer"
                    data-i18n="unlockAllGrainBtn"
                  >
                    ڤەکرنا هەمی دەماران 🔓
                  </button>
                  <button
                    type="button"
                    onclick="clearAllPieces()"
                    class="text-xs font-bold text-rose-600 dark:text-rose-400 hover:underline cursor-pointer ms-1"
                    data-i18n="clearAllBtn"
                  >
                    پاککرنا هەمیان
                  </button>
                </div>
              </div>
              <div id="piecesList" class="space-y-2 max-h-80 overflow-y-auto pe-1"></div>
            </div>
          </div>
        </section>

        <!-- Right Column: Visual Cutting Diagram & Offcuts -->
        <section class="lg:col-span-7 space-y-6">
          <!-- Visual Sheet Cutting Diagram & Offcuts -->
          <div class="rounded-2xl p-4 sm:p-5 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <div>
                <h2 class="text-base font-extrabold" data-i18n="diagramTitle">نەخشێ برینا تەبەقێ و پارچەیێن تەلەفی</h2>
                <p id="diagramSubtitle" class="text-xs text-slate-500 dark:text-slate-400 mt-0.5"></p>
              </div>
              <div id="sheetTabs" class="flex items-center gap-1.5 flex-wrap"></div>
            </div>

            <!-- Selected / Manual Rotation Action Bar -->
            <div id="manualRotationBar" class="mb-3 p-3 rounded-xl bg-slate-100 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700 flex flex-wrap items-center justify-between gap-2 text-xs">
              <div id="selectedPieceStatus" class="font-bold text-slate-700 dark:text-slate-200" data-i18n="selectPieceToRotateHint">
                ل سەر پارچەیەکێ د نەخشەی دا کلیک بکە دا ب دەست (90°) بزڤڕینیت.
              </div>
              <div class="flex items-center gap-2 flex-wrap">
                <button
                  type="button"
                  id="rotateSelectedBtn"
                  onclick="rotateSelectedPiece(false)"
                  disabled
                  class="px-3 py-1.5 rounded-lg font-extrabold bg-amber-500 disabled:bg-slate-300 disabled:dark:bg-slate-700 disabled:text-slate-500 text-slate-950 hover:bg-amber-400 transition cursor-pointer disabled:cursor-not-allowed"
                  data-i18n="rotate90Btn"
                >
                  زڤڕاندن 90° ↻
                </button>
                <button
                  type="button"
                  id="forceRotateSelectedBtn"
                  onclick="rotateSelectedPiece(true)"
                  class="hidden px-3 py-1.5 rounded-lg font-extrabold bg-rose-600 hover:bg-rose-500 text-white transition cursor-pointer"
                  data-i18n="forceSwapBtn"
                >
                  ب زۆری بزڤڕینە (Override 🔒)
                </button>
                <button
                  type="button"
                  id="resetManualRotationsBtn"
                  onclick="resetManualRotations()"
                  class="hidden px-3 py-1.5 rounded-lg font-bold bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-600 text-slate-700 dark:text-slate-200 hover:bg-slate-50 dark:hover:bg-slate-800 transition cursor-pointer"
                  data-i18n="resetManualRotateBtn"
                >
                  زڤڕاندنا ئۆتۆماتیک
                </button>
              </div>
            </div>

            <!-- SVG Container -->
            <div id="sheetSvgContainer" class="w-full overflow-x-auto rounded-xl border border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-950 p-3"></div>

            <!-- Legend -->
            <div class="mt-3 flex flex-wrap items-center gap-4 text-[11px] font-bold text-slate-600 dark:text-slate-400">
              <span class="flex items-center gap-1.5">
                <span class="inline-block w-3.5 h-3.5 rounded-sm bg-amber-400/50 border border-amber-600"></span>
                <span data-i18n="legendPiece">پارچەیا برکری</span>
              </span>
              <span class="flex items-center gap-1.5">
                <span class="inline-block w-3.5 h-3.5 rounded-sm bg-emerald-500/25 border border-emerald-500"></span>
                <span data-i18n="legendReusableOffcut">تەلەفێ مەزن (بۆ عەمبارێ)</span>
              </span>
              <span class="flex items-center gap-1.5">
                <span class="inline-block w-3.5 h-3.5 rounded-sm bg-slate-400/20 border border-dashed border-slate-500"></span>
                <span data-i18n="legendSawScrap">تەلەفێ بچووک (بەر منشاری)</span>
              </span>
              <span class="flex items-center gap-1.5">
                <span class="inline-block w-4 h-0 border-t-2 border-dashed border-orange-500"></span>
                <span data-i18n="legendTrim">حافە برین</span>
              </span>
              <span class="flex items-center gap-1.5">
                <span class="inline-block w-4 h-1 rounded-full bg-sky-500"></span>
                <span data-i18n="legendEdgeBand">شریتێ لێڤێ</span>
              </span>
              <span class="flex items-center gap-1.5">
                <span>🔒</span>
                <span data-i18n="legendLocked">دەمار قفلە</span>
              </span>
            </div>

            <!-- Offcuts Breakdown for Active Sheet (Reusable vs Small Saw Scrap) -->
            <div class="mt-4 pt-4 border-t border-slate-200 dark:border-slate-800">
              <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                <h3 class="text-xs font-extrabold text-slate-700 dark:text-slate-300" data-i18n="offcutsTitle">
                  پارچەیێن تەلەفی یێن ڤێ تەبەقێ
                </h3>
                <span id="offcutRuleBadge" class="text-[11px] font-bold text-emerald-700 dark:text-emerald-300"></span>
              </div>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                <div class="rounded-xl p-3 bg-emerald-500/5 border border-emerald-500/30">
                  <div class="text-xs font-extrabold text-emerald-700 dark:text-emerald-300 mb-2" data-i18n="reusableOffcutsListTitle">
                    پارچەیێن مەزن بۆ هەلگرتنێ ل عەمباری
                  </div>
                  <div id="reusableOffcutsList" class="flex flex-wrap gap-2"></div>
                </div>
                <div class="rounded-xl p-3 bg-slate-100 dark:bg-slate-800/50 border border-slate-200 dark:border-slate-700">
                  <div class="text-xs font-extrabold text-slate-600 dark:text-slate-300 mb-2" data-i18n="sawScrapsListTitle">
                    تەلەفێن بچووک یێن بەر منشاری (ناچنە عەمباری)
                  </div>
                  <div id="sawScrapsList" class="flex flex-wrap gap-2"></div>
                </div>
              </div>
            </div>
          </div>
        </section>
      </div>
    </main>
  </div>

  <!-- Dedicated Workshop Print Sheet / PDF Modal -->
  <div
    id="workshopPrintModal"
    class="hidden fixed inset-0 z-50 bg-slate-950/75 backdrop-blur-xs overflow-y-auto p-3 sm:p-6"
    role="dialog"
    aria-modal="true"
  >
    <div class="max-w-5xl mx-auto">
      <!-- Top Bar (Hidden when printing) -->
      <div class="no-print rounded-2xl p-3.5 sm:p-4 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-xl mb-4 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div>
          <h2 id="workshopPrintModalTitle" class="text-base sm:text-lg font-black text-slate-900 dark:text-white" data-i18n="workshopPrintModalTitle">
            نەخشێ چاپکرنا PDF یێ تایبەت ب وەرشێ
          </h2>
          <p class="text-xs text-slate-500 dark:text-slate-400" data-i18n="workshopPrintSubtitle">
            خەتێ مەزن و رۆهن بۆ خویندنێ ژ دویر ڤە و ل بەر تۆزا منشاری
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <div class="flex items-center gap-1.5">
            <label for="workshopJobTitleInput" class="text-xs font-bold text-slate-600 dark:text-slate-300" data-i18n="workshopJobLabel">
              ناڤێ پرۆژەی:
            </label>
            <input
              id="workshopJobTitleInput"
              type="text"
              oninput="updateWorkshopJobTitle(this.value)"
              class="px-2.5 py-1.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-amber-500"
            />
          </div>

          <button
            type="button"
            onclick="togglePrintFontScale()"
            id="printFontScaleBtn"
            class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 border border-slate-300 dark:border-slate-700 transition cursor-pointer"
          >
            XL
          </button>

          <button
            type="button"
            onclick="togglePrintOffcuts()"
            id="printOffcutsToggleBtn"
            class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 border border-slate-300 dark:border-slate-700 transition cursor-pointer"
          >
            Offcuts
          </button>

          <button
            type="button"
            onclick="triggerWorkshopPrint()"
            class="px-3.5 py-1.5 rounded-xl text-xs font-black bg-emerald-600 hover:bg-emerald-500 text-white shadow-sm transition cursor-pointer flex items-center gap-1.5"
          >
            <span>📄</span>
            <span data-i18n="printSavePdfBtn">چاپکرن / Save PDF</span>
          </button>

          <button
            type="button"
            onclick="closeWorkshopPrintModal()"
            class="px-3 py-1.5 rounded-xl text-xs font-extrabold bg-rose-600 hover:bg-rose-500 text-white transition cursor-pointer"
            data-i18n="closeBtn"
          >
            داخستن
          </button>
        </div>
      </div>

      <!-- Printable Workshop Sheet Container -->
      <div
        id="workshopPrintSheetContent"
        class="rounded-2xl p-4 sm:p-6 bg-white text-slate-900 border border-slate-300 shadow-2xl"
      ></div>
    </div>
  </div>

  <script>
    const SAW_PRESETS_MM = {
      panel_saw: 3.2,
      circular_saw: 2.5,
      cnc_router: 4.0,
    };

    const TRANSLATIONS = {
      ku: {
        appTitle: 'بەرنامێ برینا تەبەقا داری',
        appSubtitle: 'سیستەمێ رێکخستنا برینێ و کێمکرنا تەلەفێ بۆ وەرشێن داری',
        totalSheetsLabel: 'کۆمێ تەبەقان',
        totalSheetsSubPrefix: 'تەبەق بۆ برینێ پێدڤینە',
        reusableOffcutsCardLabel: 'پارچەیێن تەلەفی یێن مەزن (عەمبار)',
        reusableOffcutsSub: 'پارچەیێن گونجای بۆ هەلگرتنێ',
        sawScrapCardLabel: 'تەلەفێن بچووک یێن بەر منشاری',
        sawScrapSub: 'تەلەفێن بچووک (ناچنە عەمباری)',
        totalBandingLabel: 'کۆمێ شریتی لێڤێ (ب مەتر)',
        sheetSettingsTitle: 'پێزانینێن تەبەقێ و منشاری',
        resetDefaultsBtn: 'قیاسێ بنەرەت',
        sheetLengthLabel: 'درێژیا تەبەقێ',
        sheetWidthLabel: 'فرەهیا تەبەقێ',
        boardThicknessLabel: 'ئەستووریا داری',
        sawTypeLabel: 'جورێ منشاری',
        sawPanelSaw: 'منشارا مێزێ / پانێل (3.2 mm)',
        sawCircular: 'منشارا دەستی / Circular (2.5 mm)',
        sawCnc: 'CNC Router (4.0 mm)',
        sawCustom: 'دەستکاری (Custom)',
        kerfLabel: 'ئەستووریا ددانێ منشاری (Kerf)',
        edgeTrimLabel: 'حافە برین (4 لێڤ)',
        reusableThresholdLabel: 'سنوورێ پارچەیا تەلەفی یا مەزن',
        reusableThresholdHint: 'هەر دوو لایێن پارچەیێ یان لایێ سەرەکی ژ {min} {unit} کێمتر نەبیت',
        netSheetLabel: 'قیاسێ صافی پشتی حافە برینێ',
        cutModeLabel: 'شێوازێ برینێ (Cut Direction)',
        cutModeLength: 'ل سەر درێژیێ بهێتە برین',
        cutModeWidth: 'ل سەر فرەهیێ بهێتە برین',
        cutModeAuto: 'ئۆتۆماتیک بهێتە برین',
        addPieceTitle: 'زێدەکرنا پارچەیێن برینێ',
        quickEnterFlowHint: 'درێژی → Enter → فرەهی → Enter → ژمارە → Enter (زێدەکرنا راستەوخۆ)',
        moreOptionsBtn: 'زیاتر / دەمار و شریت',
        pieceNameLabel: 'ناڤێ پارچەیێ (بۆ نموونە: دەرگەهـ)',
        pieceNameShortLabel: 'ناڤ (ئیختیاری)',
        defaultPiecePrefix: 'پارچە',
        pieceLengthLabel: 'درێژی',
        pieceWidthLabel: 'فرەهی',
        pieceQtyLabel: 'ژمارە',
        grainLockCheckboxLabel: 'قفلکرنا دەمارێ داری (نابیت بزڤڕیت 🔒)',
        grainLockShortLabel: 'قفلکرنا دەمارێ 🔒',
        lockAllGrainBtn: 'قفلکرنا هەمی دەماران 🔒',
        unlockAllGrainBtn: 'ڤەکرنا هەمی دەماران 🔓',
        grainLockedBadge: 'دەمار قفلە 🔒',
        grainFreeBadge: 'دزڤڕیت 🔓',
        edgeBandingLabel: 'شریتێ لێڤێ (Edge Banding)',
        edgeBandingShortLabel: 'شریت:',
        edgeTop: 'سەر',
        edgeBottom: 'بن',
        edgeLeft: 'چەپ',
        edgeRight: 'راست',
        edgePresetNone: 'بێ شریت',
        edgePresetAll4: '4 لێڤ',
        edgePresetLong2: '2 درێژی',
        bandingAllowanceLabel: 'زیادەیا شریتی',
        piecesListTitle: 'لیستا پارچەیێن داخلبووی',
        clearAllBtn: 'پاککرنا هەمیان',
        diagramTitle: 'نەخشێ برینا تەبەقێ و پارچەیێن تەلەفی',
        diagramSubtitle: 'تەبەقا {index} ژ {total} • قیاسێ تەبەقێ: {size} • شێواز: {mode}',
        legendPiece: 'پارچەیا برکری',
        legendReusableOffcut: 'تەلەفێ مەزن (بۆ عەمبارێ)',
        legendSawScrap: 'تەلەفێ بچووک (بەر منشاری)',
        legendTrim: 'حافە برین',
        legendEdgeBand: 'شریتێ لێڤێ',
        legendLocked: 'دەمار قفلە',
        offcutsTitle: 'پارچەیێن تەلەفی یێن ڤێ تەبەقێ',
        reusableOffcutsListTitle: 'پارچەیێن مەزن بۆ هەلگرتنێ ل عەمباری',
        sawScrapsListTitle: 'تەلەفێن بچووک یێن بەر منشاری (ناچنە عەمباری)',
        reusableBadge: 'عەمبار ✓',
        sawScrapBadge: 'بەر منشاری',
        reusableRuleText: 'سنوورێ مەزناتیێ: کەمترین لا ≥ {min} {unit}',
        noReusableOffcuts: 'چ پارچەیێن تەلەفی یێن مەزن ل ڤێ تەبەقێ نینن.',
        noSawScraps: 'چ تەلەفێن بچووک ل ڤێ تەبەقێ نینن.',
        sheetLabel: 'تەبەقا',
        piecesUnit: 'پارچە',
        sheetsUnit: 'تەبەق',
        emptyPieces: 'چ پارچە نەهاتینە زێدەکرن. درێژی و فرەهیێ داخل بکە و Enter لێبدە.',
        selectPieceToRotateHint: 'ل سەر پارچەیەکێ د نەخشەی دا کلیک بکە دا ب دەست (90°) بزڤڕینیت.',
        selectedPieceInfo: 'هەلبژارتی: {name} ({dims}) • {grainStatus}',
        rotate90Btn: 'زڤڕاندن 90° ↻',
        resetManualRotateBtn: 'زڤڕاندنا ئۆتۆماتیک',
        manualRotatedTag: 'ب دەست زڤڕاندی',
        manualRotatedToast: 'پارچە ب دەست 90° هاتە زڤڕاندن و نەخشە نویکرەوە.',
        manualRotateResetToast: 'هەمی زڤڕاندنێن دەستی بۆ ئۆتۆماتیک هاتنە زڤڕاندن.',
        grainLockedWarning: 'دەمارێ ڤێ پارچەیێ قفلە (🔒)! بۆ زڤڕاندنێ، ئۆڤەرراید یان ڤەکرنا دەمارێ بکاربینە.',
        forceSwapBtn: 'ب زۆری بزڤڕینە (Override 🔒)',
        unlockGrainBtn: 'دەمارێ ڤەکە (🔓)',
        rotateCollisionBounds: 'نابیت ل ڤی جهی بزڤڕیت: ژ سنوورێ صافی یێ تەبەقێ دەردکەڤیت.',
        rotateCollisionOverlap: 'نابیت ل ڤی جهی بزڤڕیت: ل گەل پارچەکا دی یان منشارێ (Kerf) دکەڤیتە سەر ئێک.',
        workshopPrintBtn: 'چاپکرنا PDF / وەرشێ',
        workshopPrintModalTitle: 'نەخشێ چاپکرنا PDF یێ تایبەت ب وەرشێ',
        workshopPrintSubtitle: 'خەتێ مەزن و رۆهن بۆ خویندنێ ژ دویر ڤە و ل بەر تۆزا منشاری',
        printSavePdfBtn: 'چاپکرن / Save PDF',
        closeBtn: 'داخستن',
        workshopJobLabel: 'ناڤێ پرۆژەی / وەجبەیا برینێ:',
        defaultWorkshopJob: 'برینا تەبەقێن وەرشێ - ZAVAR3D',
        printScaleXL: 'قەبارێ خەتی: زێدە مەزن (XL)',
        printScaleL: 'قەبارێ خەتی: مەزن (L)',
        printOffcutsOn: 'قیاسێ تەلەفی: دیارە ✓',
        printOffcutsOff: 'قیاسێ تەلەفی: ڤەشارتی ✕',
        printSheetHeaderTitle: 'نەخشێ برینا تەبەقێ بۆ وەرشێ',
        printSheetNumber: 'تەبەقا ژمارە',
        printSummaryTitle: 'خشتەیا گشتی یا پارچە و شریتان بۆ وەرشێ',
        printColPiece: 'ناڤێ پارچەیێ',
        printColDim: 'قیاس (درێژی × فرەهی)',
        printColQty: 'ژمارە',
        printColGrain: 'دەمار',
        printColEdges: 'شریتێ لێڤێ',
        printColBandLen: 'درێژیا شریتی (m)',
        printTotalSheetsLbl: 'کۆمێ تەبەقان',
        printTotalBandingLbl: 'کۆمێ شریتی (ب مەتر)',
        printBoardThickLbl: 'ئەستووری',
        printKerfLbl: 'منشار (Kerf)',
        printTrimLbl: 'حافە برین',
        printNetSizeLbl: 'قیاسێ صافی',
        printModeLbl: 'شێوازێ برینێ',
        printOffcutTitle: 'پارچەیێن تەلەفی (Offcuts)',
        addBtn: 'زێدە بکە',
        deleteBtn: 'ژێبە',
        unitLockedBadge: 'یەکە قفلە',
        unitLockTitle: 'قفلکرنا یەکەیا پیڤانێ د ناڤ وەرشێ دا',
        unitUnlockTitle: 'ڤەکرنا قفلکرنا یەکەیا پیڤانێ',
        unitLockedToast: 'یەکەیا پیڤانێ ({unit}) هاتە قفلکرن.',
        unitUnlockedToast: 'قفلکرنا یەکەیا پیڤانێ هاتە ڤەکرن.',
        errInvalidSheet: 'هیڤیدارین درێژی و فرەهیا تەبەقێ ب دروستی داخل بکەی.',
        errInvalidPiece: 'هیڤیدارین درێژی و فرەهیێ ب دروستی داخل بکەی.',
        errPieceTooLarge: 'ئەڤ پارچەیە ژ قیاسێ صافی یێ تەبەقێ مەزنترە: {name}',
        errPieceTooLargeShort: 'مەزنترە ژ قیاسێ صافی یێ تەبەقێ',
        addedToast: 'پارچە هاتە زێدەکرن: {name} ({dims} × {qty})',
        resetToast: 'قیاسێن بنەرەت هاتنە زڤڕاندن.',
      },
      ar: {
        appTitle: 'برنامج قص ألواح الخشب',
        appSubtitle: 'نظام تنظيم القص وتقليل الهدر لورش النجارة',
        totalSheetsLabel: 'إجمالي الألواح المطلوبة',
        totalSheetsSubPrefix: 'لوح مطلوب للقص',
        reusableOffcutsCardLabel: 'بقايا كبيرة صالحة (المخزن)',
        reusableOffcutsSub: 'قطع مناسبة للتخزين والاستخدام لاحقاً',
        sawScrapCardLabel: 'بقايا صغيرة للمنشار',
        sawScrapSub: 'فضلات صغيرة لا تُحسب كمخزون',
        totalBandingLabel: 'إجمالي شريط الحواف (بالمتر)',
        sheetSettingsTitle: 'إعدادات اللوح والمنشار',
        resetDefaultsBtn: 'الافتراضي',
        sheetLengthLabel: 'طول اللوح',
        sheetWidthLabel: 'عرض اللوح',
        boardThicknessLabel: 'سماكة الخشب',
        sawTypeLabel: 'نوع المنشار',
        sawPanelSaw: 'منشار طاولة / بانل (3.2 mm)',
        sawCircular: 'منشار دائري يدوي (2.5 mm)',
        sawCnc: 'راوتر CNC (4.0 mm)',
        sawCustom: 'مخصص (Custom)',
        kerfLabel: 'سمك سن المنشار (Kerf)',
        edgeTrimLabel: 'قص الحواف (4 جوانب)',
        reusableThresholdLabel: 'حد البقايا الكبيرة الصالحة',
        reusableThresholdHint: 'أقل ضلع أو بُعد رئيسي لا يقل عن {min} {unit}',
        netSheetLabel: 'الأبعاد الصافية بعد قص الحواف',
        cutModeLabel: 'اتجاه القص (Cut Direction)',
        cutModeLength: 'القص على اتجاه الطول',
        cutModeWidth: 'القص على اتجاه العرض',
        cutModeAuto: 'القص التلقائي الأفضل',
        addPieceTitle: 'إضافة قطع القص',
        quickEnterFlowHint: 'الطول ← Enter ← العرض ← Enter ← العدد ← Enter (إضافة فورية)',
        moreOptionsBtn: 'المزيد / الاتجاه والشريط',
        pieceNameLabel: 'اسم القطعة (مثال: باب خزانة)',
        pieceNameShortLabel: 'الاسم (اختياري)',
        defaultPiecePrefix: 'قطعة',
        pieceLengthLabel: 'الطول',
        pieceWidthLabel: 'العرض',
        pieceQtyLabel: 'العدد',
        grainLockCheckboxLabel: 'قفل اتجاه الخشب (منع التدوير 🔒)',
        grainLockShortLabel: 'قفل الاتجاه 🔒',
        lockAllGrainBtn: 'قفل جميع الاتجاهات 🔒',
        unlockAllGrainBtn: 'فتح قفل جميع الاتجاهات 🔓',
        grainLockedBadge: 'اتجاه مقفل 🔒',
        grainFreeBadge: 'قابل للتدوير 🔓',
        edgeBandingLabel: 'شريط الحواف (Edge Banding)',
        edgeBandingShortLabel: 'شريط:',
        edgeTop: 'أعلى',
        edgeBottom: 'أسفل',
        edgeLeft: 'يسار',
        edgeRight: 'يمين',
        edgePresetNone: 'بدون شريط',
        edgePresetAll4: '4 جوانب',
        edgePresetLong2: 'طولان',
        bandingAllowanceLabel: 'هامش الشريط',
        piecesListTitle: 'قائمة القطع المضافة',
        clearAllBtn: 'مسح الكل',
        diagramTitle: 'مخطط قص اللوح وبقايا الخشب',
        diagramSubtitle: 'اللوح {index} من {total} • أبعاد اللوح: {size} • الوضع: {mode}',
        legendPiece: 'قطعة مقصوصة',
        legendReusableOffcut: 'بقية كبيرة (للمخزن)',
        legendSawScrap: 'بقية صغيرة (للمنشار)',
        legendTrim: 'قص الحواف',
        legendEdgeBand: 'شريط الحواف',
        legendLocked: 'اتجاه مقفل',
        offcutsTitle: 'بقايا هذا اللوح',
        reusableOffcutsListTitle: 'بقايا كبيرة صالحة لحفظها في المخزن',
        sawScrapsListTitle: 'بقايا صغيرة للمنشار (لا تُخزّن)',
        reusableBadge: 'للمخزن ✓',
        sawScrapBadge: 'للمنشار',
        reusableRuleText: 'حد القطعة الكبيرة: أقل بُعد ≥ {min} {unit}',
        noReusableOffcuts: 'لا توجد بقايا كبيرة صالحة في هذا اللوح.',
        noSawScraps: 'لا توجد بقايا صغيرة في هذا اللوح.',
        sheetLabel: 'اللوح',
        piecesUnit: 'قطع',
        sheetsUnit: 'ألواح',
        emptyPieces: 'لم تتم إضافة أي قطع بعد. أدخل الطول والعرض واضغط Enter.',
        selectPieceToRotateHint: 'انقر على قطعة في المخطط لتدويرها يدوياً (90°).',
        selectedPieceInfo: 'المحدد: {name} ({dims}) • {grainStatus}',
        rotate90Btn: 'تدوير 90° ↻',
        resetManualRotateBtn: 'إعادة التدوير التلقائي',
        manualRotatedTag: 'تدوير يدوي',
        manualRotatedToast: 'تم تدوير القطعة يدوياً 90° وتحديث المخطط.',
        manualRotateResetToast: 'تمت إعادة جميع التدوير اليدوي إلى التلقائي.',
        grainLockedWarning: 'اتجاه الخشب مقفل (🔒) لهذه القطعة! استخدم التجاوز أو فك القفل للتدوير.',
        forceSwapBtn: 'تدوير قسري (تجاوز 🔒)',
        unlockGrainBtn: 'فك القفل (🔓)',
        rotateCollisionBounds: 'لا يمكن التدوير هنا: يتجاوز حدود المساحة الصافية للوح.',
        rotateCollisionOverlap: 'لا يمكن التدوير هنا: يتداخل مع قطعة مجاورة أو سمك المنشار (Kerf).',
        workshopPrintBtn: 'طباعة PDF / الورشة',
        workshopPrintModalTitle: 'مخطط الطباعة PDF المخصص للورشة',
        workshopPrintSubtitle: 'خط كبير وعالي التباين للقراءة عن بُعد وقرب غبار المنشار',
        printSavePdfBtn: 'طباعة / حفظ PDF',
        closeBtn: 'إغلاق',
        workshopJobLabel: 'اسم المشروع / دفعة القص:',
        defaultWorkshopJob: 'قص ألواح الورشة - ZAVAR3D',
        printScaleXL: 'حجم الخط: كبير جداً (XL)',
        printScaleL: 'حجم الخط: كبير (L)',
        printOffcutsOn: 'أبعاد الهدر: ظاهرة ✓',
        printOffcutsOff: 'أبعاد الهدر: مخفية ✕',
        printSheetHeaderTitle: 'مخطط قص اللوح للورشة',
        printSheetNumber: 'لوح رقم',
        printSummaryTitle: 'جدول ملخص القطع وشريط الحواف للورشة',
        printColPiece: 'اسم القطعة',
        printColDim: 'الأبعاد (الطول × العرض)',
        printColQty: 'العدد',
        printColGrain: 'الاتجاه',
        printColEdges: 'شريط الحواف',
        printColBandLen: 'طول الشريط (m)',
        printTotalSheetsLbl: 'إجمالي الألواح',
        printTotalBandingLbl: 'إجمالي الشريط (متر)',
        printBoardThickLbl: 'السماكة',
        printKerfLbl: 'المنشار (Kerf)',
        printTrimLbl: 'قص الحواف',
        printNetSizeLbl: 'الأبعاد الصافية',
        printModeLbl: 'اتجاه القص',
        printOffcutTitle: 'أبعاد الهدر (Offcuts)',
        addBtn: 'إضافة',
        deleteBtn: 'حذف',
        unitLockedBadge: 'الوحدة مقفلة',
        unitLockTitle: 'قفل وحدة القياس داخل الورشة',
        unitUnlockTitle: 'إلغاء قفل وحدة القياس',
        unitLockedToast: 'تم قفل وحدة القياس ({unit}).',
        unitUnlockedToast: 'تم فتح قفل وحدة القياس.',
        errInvalidSheet: 'يرجى إدخال طول وعرض اللوح بشكل صحيح.',
        errInvalidPiece: 'يرجى إدخال طول وعرض القطعة بشكل صحيح.',
        errPieceTooLarge: 'هذه القطعة أكبر من الأبعاد الصافية للوح: {name}',
        errPieceTooLargeShort: 'أكبر من الأبعاد الصافية للوح',
        addedToast: 'تمت إضافة القطعة: {name} ({dims} × {qty})',
        resetToast: 'تمت استعادة الإعدادات الافتراضية.',
      },
      en: {
        appTitle: 'Wood Sheet Cutting Optimizer',
        appSubtitle: 'Sheet cutting layout & offcut planning for woodworking workshops',
        totalSheetsLabel: 'Total Sheets Needed',
        totalSheetsSubPrefix: 'sheets required to cut',
        reusableOffcutsCardLabel: 'Large Reusable Offcuts (Stock)',
        reusableOffcutsSub: 'Usable offcuts worth storing for later',
        sawScrapCardLabel: 'Small Saw Scraps',
        sawScrapSub: 'Small offcuts not counted as stock',
        totalBandingLabel: 'Total Edge Banding (Meters)',
        sheetSettingsTitle: 'Sheet & Saw Configuration',
        resetDefaultsBtn: 'Defaults',
        sheetLengthLabel: 'Sheet Length',
        sheetWidthLabel: 'Sheet Width',
        boardThicknessLabel: 'Board Thickness',
        sawTypeLabel: 'Saw Type',
        sawPanelSaw: 'Panel / Table Saw (3.2 mm)',
        sawCircular: 'Circular Saw (2.5 mm)',
        sawCnc: 'CNC Router (4.0 mm)',
        sawCustom: 'Custom',
        kerfLabel: 'Saw Kerf Thickness',
        edgeTrimLabel: '4-Side Edge Trim',
        reusableThresholdLabel: 'Min Reusable Offcut Size',
        reusableThresholdHint: 'Minimum side dimension ≥ {min} {unit} to keep as stock',
        netSheetLabel: 'Usable net sheet after edge trim',
        cutModeLabel: 'Cutting Direction Mode',
        cutModeLength: 'Cut Along Length',
        cutModeWidth: 'Cut Along Width',
        cutModeAuto: 'Automatic Best Cut',
        addPieceTitle: 'Add Cut Pieces',
        quickEnterFlowHint: 'Length → Enter → Width → Enter → Qty → Enter (instant add)',
        moreOptionsBtn: 'More / Grain & Edge',
        pieceNameLabel: 'Piece Name (e.g. Cabinet Door)',
        pieceNameShortLabel: 'Name (Opt.)',
        defaultPiecePrefix: 'Part',
        pieceLengthLabel: 'Length',
        pieceWidthLabel: 'Width',
        pieceQtyLabel: 'Qty',
        grainLockCheckboxLabel: 'Lock Grain Direction (No Rotation 🔒)',
        grainLockShortLabel: 'Lock Grain 🔒',
        lockAllGrainBtn: 'Lock All Grain 🔒',
        unlockAllGrainBtn: 'Unlock All Grain 🔓',
        grainLockedBadge: 'Grain Locked 🔒',
        grainFreeBadge: 'Rotatable 🔓',
        edgeBandingLabel: 'Edge Banding',
        edgeBandingShortLabel: 'Edge:',
        edgeTop: 'Top',
        edgeBottom: 'Bottom',
        edgeLeft: 'Left',
        edgeRight: 'Right',
        edgePresetNone: 'None',
        edgePresetAll4: 'All 4',
        edgePresetLong2: '2 Long',
        bandingAllowanceLabel: 'Banding Buffer',
        piecesListTitle: 'Cut Pieces List',
        clearAllBtn: 'Clear All',
        diagramTitle: 'Sheet Cutting Layout & Offcuts',
        diagramSubtitle: 'Sheet {index} of {total} • Sheet Size: {size} • Mode: {mode}',
        legendPiece: 'Cut Piece',
        legendReusableOffcut: 'Reusable Offcut (Stock)',
        legendSawScrap: 'Small Saw Scrap',
        legendTrim: 'Edge Trim',
        legendEdgeBand: 'Edge Banding',
        legendLocked: 'Grain Locked',
        offcutsTitle: 'Offcuts on This Sheet',
        reusableOffcutsListTitle: 'Large Offcuts for Warehouse Storage',
        sawScrapsListTitle: 'Small Saw Scraps (Not Reusable Stock)',
        reusableBadge: 'Store ✓',
        sawScrapBadge: 'Scrap',
        reusableRuleText: 'Reusable threshold: min side ≥ {min} {unit}',
        noReusableOffcuts: 'No large reusable offcuts on this sheet.',
        noSawScraps: 'No small saw scraps on this sheet.',
        sheetLabel: 'Sheet',
        piecesUnit: 'pieces',
        sheetsUnit: 'sheets',
        emptyPieces: 'No pieces added yet. Type Length & Width and press Enter.',
        selectPieceToRotateHint: 'Click a placed piece on the diagram to manually rotate it (90°).',
        selectedPieceInfo: 'Selected: {name} ({dims}) • {grainStatus}',
        rotate90Btn: 'Rotate 90° ↻',
        resetManualRotateBtn: 'Reset Auto Rotation',
        manualRotatedTag: 'Manual 90°',
        manualRotatedToast: 'Piece manually rotated 90° and layout updated.',
        manualRotateResetToast: 'All manual piece rotations reset to automatic.',
        grainLockedWarning: 'Grain is locked (🔒) on this piece! Override or unlock grain to rotate.',
        forceSwapBtn: 'Force Swap (Override 🔒)',
        unlockGrainBtn: 'Unlock Grain (🔓)',
        rotateCollisionBounds: 'Cannot rotate in place: rotated piece exceeds usable trimmed sheet bounds.',
        rotateCollisionOverlap: 'Cannot rotate in place: overlaps an adjacent piece or saw kerf.',
        workshopPrintBtn: 'Workshop Print / PDF',
        workshopPrintModalTitle: 'Workshop Print Sheet & PDF Layout',
        workshopPrintSubtitle: 'High-contrast, large-print layout for sawdust-heavy shops & viewing at a distance',
        printSavePdfBtn: 'Print / Save PDF',
        closeBtn: 'Close',
        workshopJobLabel: 'Project / Cutting Batch Name:',
        defaultWorkshopJob: 'Workshop Sheet Cut - ZAVAR3D',
        printScaleXL: 'Print Font: Extra-Large (XL)',
        printScaleL: 'Print Font: Large (L)',
        printOffcutsOn: 'Offcut Dims: Shown ✓',
        printOffcutsOff: 'Offcut Dims: Hidden ✕',
        printSheetHeaderTitle: 'Workshop Sheet Cutting Plan',
        printSheetNumber: 'Sheet #',
        printSummaryTitle: 'Workshop Cut & Edge Banding Summary',
        printColPiece: 'Piece Name',
        printColDim: 'Dimensions (L × W)',
        printColQty: 'Qty',
        printColGrain: 'Grain',
        printColEdges: 'Edge Banding',
        printColBandLen: 'Edge Band (m)',
        printTotalSheetsLbl: 'Total Sheets',
        printTotalBandingLbl: 'Total Banding (m)',
        printBoardThickLbl: 'Thickness',
        printKerfLbl: 'Saw Kerf',
        printTrimLbl: 'Edge Trim',
        printNetSizeLbl: 'Net Usable',
        printModeLbl: 'Cut Mode',
        printOffcutTitle: 'Offcut / Waste Dims',
        addBtn: 'Add Piece',
        deleteBtn: 'Delete',
        unitLockedBadge: 'Unit Locked',
        unitLockTitle: 'Lock workshop measurement unit',
        unitUnlockTitle: 'Unlock workshop measurement unit',
        unitLockedToast: 'Measurement unit ({unit}) is now locked.',
        unitUnlockedToast: 'Measurement unit lock released.',
        errInvalidSheet: 'Please enter valid sheet length and width.',
        errInvalidPiece: 'Please enter valid piece length and width.',
        errPieceTooLarge: 'Piece exceeds usable trimmed sheet size: {name}',
        errPieceTooLargeShort: 'Larger than usable sheet size',
        addedToast: 'Added piece: {name} ({dims} × {qty})',
        resetToast: 'Default settings restored.',
      },
    };

    const state = {
      darkMode: localStorage.getItem('zavar_dark') !== 'false',
      lang: ['ku', 'ar', 'en'].includes(localStorage.getItem('zavar_lang'))
        ? localStorage.getItem('zavar_lang')
        : 'ku',
      unit: ['mm', 'cm'].includes(localStorage.getItem('zavar_unit'))
        ? localStorage.getItem('zavar_unit')
        : 'cm',
      unitLocked: localStorage.getItem('zavar_unit_locked') === 'true',
      sheetLength: 366,
      sheetWidth: 183,
      boardThickness: 1.8,
      sawType: 'panel_saw',
      kerf: 0.32, // 3.2 mm in cm
      edgeTrim: 1, // 1 cm (10 mm) 4-sided edge cleanup trim
      reusableThreshold: 25, // Minimum side dimension (in active unit, e.g. 25 cm) to count as reusable warehouse offcut
      bandingAllowancePct: 5, // 5% edge banding allowance/buffer
      cutMode: ['length', 'width', 'auto'].includes(localStorage.getItem('zavar_cut_mode'))
        ? localStorage.getItem('zavar_cut_mode')
        : 'auto',
      moreOptionsOpen: false,
      lastAddedPieceId: null,
      formEdgeBanding: { top: true, bottom: true, left: false, right: false },
      manualRotations: {},
      workshopPrint: {
        isOpen: false,
        jobTitle: '',
        largeScale: true,
        showOffcuts: true,
      },
      pieces: [
        {
          id: 1,
          name: 'دەرگەهـ / Door',
          length: 120,
          width: 60,
          qty: 4,
          grainLocked: true,
          edgeBanding: { top: true, bottom: true, left: true, right: true },
        },
        {
          id: 2,
          name: 'ڕەف / Shelf',
          length: 90,
          width: 45,
          qty: 6,
          grainLocked: false,
          edgeBanding: { top: true, bottom: false, left: false, right: false },
        },
        {
          id: 3,
          name: 'لایێ کەوانتەری / Side',
          length: 210,
          width: 58,
          qty: 2,
          grainLocked: true,
          edgeBanding: { top: true, bottom: true, left: true, right: false },
        },
      ],
      nextPieceId: 4,
      activeSheetIndex: 0,
      selectedPlacementKey: null,
      lastRotationNotice: null,
    };

    let messageTimeout = null;
    let flashTimeout = null;

    function showMessage(text, type = 'info') {
      const box = document.getElementById('messageBox');
      if (!box) return;
      const styles = {
        info: 'bg-sky-500/10 border-sky-500/40 text-sky-800 dark:text-sky-200',
        success: 'bg-emerald-500/10 border-emerald-500/40 text-emerald-800 dark:text-emerald-200',
        error: 'bg-rose-500/10 border-rose-500/40 text-rose-800 dark:text-rose-200',
        warning: 'bg-amber-500/10 border-amber-500/40 text-amber-800 dark:text-amber-200',
      };
      box.className = `mt-4 rounded-xl px-4 py-3 text-xs sm:text-sm font-semibold border ${styles[type] || styles.info}`;
      box.textContent = text;
      box.classList.remove('hidden');

      clearTimeout(messageTimeout);
      messageTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 4500);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function roundPrecision(num, decimals = 4) {
      const factor = Math.pow(10, decimals);
      return Math.round((Number(num) + Number.EPSILON) * factor) / factor;
    }

    function formatNum(num) {
      const n = Number(num);
      if (!Number.isFinite(n)) return '0';
      return Number(n.toFixed(2)).toString();
    }

    function getNetSheetDimensions() {
      const grossL = Math.max(0, Number(state.sheetLength) || 0);
      const grossW = Math.max(0, Number(state.sheetWidth) || 0);
      const trim = Math.max(0, Number(state.edgeTrim) || 0);
      const netL = roundPrecision(Math.max(0, grossL - trim * 2), 4);
      const netW = roundPrecision(Math.max(0, grossW - trim * 2), 4);
      return { grossL, grossW, trim, netL, netW };
    }

    function getEdgeBandingList(eb) {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const obj = eb || { top: false, bottom: false, left: false, right: false };
      const labels = [];
      if (obj.top) labels.push(t.edgeTop);
      if (obj.bottom) labels.push(t.edgeBottom);
      if (obj.left) labels.push(t.edgeLeft);
      if (obj.right) labels.push(t.edgeRight);
      return labels;
    }

    function getPhysicalEdgeBanding(piece, rotated) {
      const eb = piece.edgeBanding || { top: false, bottom: false, left: false, right: false };
      if (!rotated) {
        return {
          top: Boolean(eb.top),
          bottom: Boolean(eb.bottom),
          left: Boolean(eb.left),
          right: Boolean(eb.right),
        };
      }
      return {
        top: Boolean(eb.right),
        bottom: Boolean(eb.left),
        left: Boolean(eb.top),
        right: Boolean(eb.bottom),
      };
    }

    function computeEdgeBandingSummary(pieces) {
      const unitToMeters = state.unit === 'mm' ? 0.001 : 0.01;
      const allowanceMultiplier = 1 + (Number(state.bandingAllowancePct) || 0) / 100;
      let totalRawInUnit = 0;
      const perPiece = [];

      pieces.forEach((p) => {
        const eb = p.edgeBanding || { top: false, bottom: false, left: false, right: false };
        const qty = Math.max(1, parseInt(p.qty, 10) || 1);
        const l = Number(p.length) || 0;
        const w = Number(p.width) || 0;

        const topLen = eb.top ? l : 0;
        const bottomLen = eb.bottom ? l : 0;
        const leftLen = eb.left ? w : 0;
        const rightLen = eb.right ? w : 0;

        const singlePieceUnitLen = topLen + bottomLen + leftLen + rightLen;
        const totalPieceUnitLen = singlePieceUnitLen * qty;
        const metersWithAllowance = totalPieceUnitLen * unitToMeters * allowanceMultiplier;

        totalRawInUnit += totalPieceUnitLen;
        perPiece.push({
          id: p.id,
          name: p.name,
          qty,
          edges: eb,
          meters: metersWithAllowance,
        });
      });

      const totalMeters = totalRawInUnit * unitToMeters * allowanceMultiplier;
      return {
        totalMeters,
        perPiece,
      };
    }

    function toggleDarkMode() {
      state.darkMode = !state.darkMode;
      localStorage.setItem('zavar_dark', String(state.darkMode));
      applyTheme();
    }

    function applyTheme() {
      const root = document.documentElement;
      if (state.darkMode) {
        root.classList.add('dark');
      } else {
        root.classList.remove('dark');
      }
      const icon = document.getElementById('themeIcon');
      const label = document.getElementById('themeLabel');
      if (icon && label) {
        icon.textContent = state.darkMode ? '🌙' : '☀️';
        label.textContent = state.darkMode ? 'Dark' : 'Light';
      }
    }

    function setLanguage(lang) {
      if (!['ku', 'ar', 'en'].includes(lang)) return;
      state.lang = lang;
      localStorage.setItem('zavar_lang', lang);
      applyLanguage();
      renderAll();
    }

    function applyLanguage() {
      const isRtl = state.lang === 'ku' || state.lang === 'ar';
      document.documentElement.lang = state.lang;
      document.documentElement.dir = isRtl ? 'rtl' : 'ltr';

      document.querySelectorAll('.lang-btn').forEach((btn) => {
        const active = btn.dataset.lang === state.lang;
        btn.className = active
          ? 'lang-btn px-2.5 py-1 rounded-lg text-xs font-extrabold bg-amber-500 text-slate-950 transition cursor-pointer'
          : 'lang-btn px-2.5 py-1 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition cursor-pointer';
      });

      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      document.querySelectorAll('[data-i18n]').forEach((el) => {
        const key = el.getAttribute('data-i18n');
        if (t[key]) {
          el.textContent = t[key];
        }
      });

      const jobInput = document.getElementById('workshopJobTitleInput');
      if (jobInput && !state.workshopPrint.jobTitle) {
        jobInput.placeholder = t.defaultWorkshopJob;
      }

      applyUnitLockUi();
      syncMoreOptionsSummary();
    }

    function setUnit(newUnit) {
      if (!['mm', 'cm'].includes(newUnit)) return;
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      if (state.unitLocked && newUnit !== state.unit) {
        showMessage(`${t.unitLockedBadge} (${state.unit})`, 'warning');
        return;
      }
      state.unit = newUnit;
      localStorage.setItem('zavar_unit', newUnit);
      applyUnitUI();
      renderAll();
    }

    function toggleUnitLock() {
      state.unitLocked = !state.unitLocked;
      localStorage.setItem('zavar_unit_locked', String(state.unitLocked));
      applyUnitLockUi();
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      showMessage(
        state.unitLocked
          ? t.unitLockedToast.replace('{unit}', state.unit)
          : t.unitUnlockedToast,
        'info'
      );
    }

    function applyUnitLockUi() {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const lockBtn = document.getElementById('unitLockBtn');
      const lockIcon = document.getElementById('unitLockIcon');
      if (lockBtn) {
        lockBtn.title = state.unitLocked ? t.unitUnlockTitle : t.unitLockTitle;
        lockBtn.className = state.unitLocked
          ? 'ms-1 px-2 py-1 rounded-lg text-xs font-extrabold border border-amber-500 bg-amber-500/20 text-amber-800 dark:text-amber-300 transition cursor-pointer flex items-center gap-1'
          : 'ms-1 px-2 py-1 rounded-lg text-xs font-extrabold border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700 transition cursor-pointer flex items-center gap-1';
      }
      if (lockIcon) {
        lockIcon.textContent = state.unitLocked ? '🔒' : '🔓';
      }
    }

    function applyUnitUI() {
      document.querySelectorAll('.unit-btn').forEach((btn) => {
        const active = btn.dataset.unit === state.unit;
        const disabledByLock = state.unitLocked && !active;
        if (active) {
          btn.className = 'unit-btn px-2.5 py-1 rounded-lg text-xs font-extrabold bg-amber-500 text-slate-950 transition cursor-pointer';
        } else if (disabledByLock) {
          btn.className = 'unit-btn px-2.5 py-1 rounded-lg text-xs font-bold text-slate-400 dark:text-slate-600 opacity-50 cursor-not-allowed transition';
        } else {
          btn.className = 'unit-btn px-2.5 py-1 rounded-lg text-xs font-bold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition cursor-pointer';
        }
      });

      document.querySelectorAll('.unit-label').forEach((el) => {
        el.textContent = state.unit;
      });
      applyUnitLockUi();
    }

    function updateSheetDimensions() {
      const lVal = Number(document.getElementById('sheetLengthInput').value);
      const wVal = Number(document.getElementById('sheetWidthInput').value);
      if (Number.isFinite(lVal) && lVal > 0) state.sheetLength = lVal;
      if (Number.isFinite(wVal) && wVal > 0) state.sheetWidth = wVal;
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function updateBoardThickness(val) {
      const num = Number(val);
      if (Number.isFinite(num) && num > 0) {
        state.boardThickness = num;
      }
    }

    function handleSawTypeChange(type) {
      state.sawType = type;
      const kerfInput = document.getElementById('kerfInput');
      if (type !== 'custom' && SAW_PRESETS_MM[type] !== undefined) {
        const presetMm = SAW_PRESETS_MM[type];
        const presetInUnit = state.unit === 'mm' ? presetMm : roundPrecision(presetMm / 10, 3);
        state.kerf = presetInUnit;
        if (kerfInput) kerfInput.value = presetInUnit;
      }
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function handleCustomKerfInput(val) {
      const num = Number(val);
      if (Number.isFinite(num) && num >= 0) {
        state.kerf = num;
        state.sawType = 'custom';
        const select = document.getElementById('sawTypeSelect');
        if (select) select.value = 'custom';
        state.activeSheetIndex = 0;
        state.selectedPlacementKey = null;
        state.lastRotationNotice = null;
        renderAll();
      }
    }

    function updateEdgeTrim(val) {
      const num = Number(val);
      state.edgeTrim = Number.isFinite(num) && num >= 0 ? num : 0;
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function updateReusableThreshold(val) {
      const num = Number(val);
      state.reusableThreshold = Number.isFinite(num) && num > 0 ? num : 1;
      renderAll();
    }

    function isReusableOffcut(rect) {
      const threshold = Math.max(0.1, Number(state.reusableThreshold) || 25);
      const minSide = Math.min(Number(rect.l) || 0, Number(rect.w) || 0);
      return minSide >= threshold;
    }

    function classifySheetOffcuts(freeRects) {
      const reusable = [];
      const scraps = [];
      (freeRects || []).forEach((r) => {
        if (r.l <= 0.05 || r.w <= 0.05) return;
        if (isReusableOffcut(r)) {
          reusable.push(r);
        } else {
          scraps.push(r);
        }
      });
      return { reusable, scraps };
    }

    function updateBandingAllowance(val) {
      const pct = Number(val);
      state.bandingAllowancePct = Number.isFinite(pct) && pct >= 0 ? pct : 0;
      renderAll();
    }

    function updateCutMode(mode) {
      if (!['length', 'width', 'auto'].includes(mode)) return;
      state.cutMode = mode;
      localStorage.setItem('zavar_cut_mode', mode);
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function toggleMorePieceOptions() {
      state.moreOptionsOpen = !state.moreOptionsOpen;
      syncMoreOptionsUi();
    }

    function syncMoreOptionsUi() {
      const panel = document.getElementById('morePieceOptionsPanel');
      const btn = document.getElementById('toggleMoreOptionsBtn');
      const arrow = document.getElementById('moreOptionsArrow');
      if (panel) {
        panel.classList.toggle('hidden', !state.moreOptionsOpen);
      }
      if (btn) {
        btn.setAttribute('aria-expanded', String(state.moreOptionsOpen));
      }
      if (arrow) {
        arrow.textContent = state.moreOptionsOpen ? '▴' : '▾';
      }
      syncMoreOptionsSummary();
    }

    function syncMoreOptionsSummary() {
      const dot = document.getElementById('moreOptionsSummaryDot');
      const grainLocked = Boolean(document.getElementById('pieceGrainLockInput')?.checked);
      const eb = state.formEdgeBanding;
      const hasEdge = Boolean(eb.top || eb.bottom || eb.left || eb.right);
      if (!dot) return;
      if (grainLocked) {
        dot.className = 'w-2 h-2 rounded-full bg-amber-500';
      } else if (hasEdge) {
        dot.className = 'w-2 h-2 rounded-full bg-sky-500';
      } else {
        dot.className = 'w-2 h-2 rounded-full bg-slate-400';
      }
    }

    function syncFormEdgeBandingFromInputs() {
      state.formEdgeBanding = {
        top: Boolean(document.getElementById('edgeTopInput')?.checked),
        bottom: Boolean(document.getElementById('edgeBottomInput')?.checked),
        left: Boolean(document.getElementById('edgeLeftInput')?.checked),
        right: Boolean(document.getElementById('edgeRightInput')?.checked),
      };
      syncMoreOptionsSummary();
    }

    function applyFormEdgeBandingToInputs() {
      const topEl = document.getElementById('edgeTopInput');
      const bottomEl = document.getElementById('edgeBottomInput');
      const leftEl = document.getElementById('edgeLeftInput');
      const rightEl = document.getElementById('edgeRightInput');
      if (topEl) topEl.checked = Boolean(state.formEdgeBanding.top);
      if (bottomEl) bottomEl.checked = Boolean(state.formEdgeBanding.bottom);
      if (leftEl) leftEl.checked = Boolean(state.formEdgeBanding.left);
      if (rightEl) rightEl.checked = Boolean(state.formEdgeBanding.right);
      syncMoreOptionsSummary();
    }

    function applyEdgePreset(preset) {
      if (preset === 'none') {
        state.formEdgeBanding = { top: false, bottom: false, left: false, right: false };
      } else if (preset === 'all4') {
        state.formEdgeBanding = { top: true, bottom: true, left: true, right: true };
      } else if (preset === 'long2') {
        state.formEdgeBanding = { top: true, bottom: true, left: false, right: false };
      }
      applyFormEdgeBandingToInputs();
    }

    function focusLengthAndSelect() {
      const lengthEl = document.getElementById('pieceLengthInput');
      if (lengthEl) {
        lengthEl.focus();
        lengthEl.select();
      }
    }

    /**
     * Fast keyboard navigation for workshop speed:
     * - Length + Enter -> Width (or adds immediately if Width already has a valid value)
     * - Width + Enter -> Qty (or adds immediately if Length & Width are valid)
     * - Qty + Enter -> Adds piece and returns focus to Length
     * - Name + Enter -> Adds piece and returns focus to Length
     */
    function handleQuickFieldKeyDown(event, field) {
      if (event.key !== 'Enter') return;
      event.preventDefault();

      const lengthVal = Number(document.getElementById('pieceLengthInput')?.value);
      const widthVal = Number(document.getElementById('pieceWidthInput')?.value);
      const hasValidLength = Number.isFinite(lengthVal) && lengthVal > 0;
      const hasValidWidth = Number.isFinite(widthVal) && widthVal > 0;

      if (field === 'length') {
        if (hasValidLength && hasValidWidth) {
          addPieceFromQuickForm();
          return;
        }
        const widthEl = document.getElementById('pieceWidthInput');
        if (widthEl) {
          widthEl.focus();
          widthEl.select();
        }
        return;
      }

      if (field === 'width') {
        if (hasValidLength && hasValidWidth) {
          addPieceFromQuickForm();
          return;
        }
        const qtyEl = document.getElementById('pieceQtyInput');
        if (qtyEl) {
          qtyEl.focus();
          qtyEl.select();
        }
        return;
      }

      addPieceFromQuickForm();
    }

    function addPieceFromQuickForm() {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const nameInput = document.getElementById('pieceNameInput');
      const lengthInput = document.getElementById('pieceLengthInput');
      const widthInput = document.getElementById('pieceWidthInput');
      const qtyInput = document.getElementById('pieceQtyInput');
      const grainLockInput = document.getElementById('pieceGrainLockInput');

      const rawName = (nameInput?.value || '').trim();
      const length = Number(lengthInput?.value);
      const width = Number(widthInput?.value);
      const qty = Math.max(1, parseInt(qtyInput?.value, 10) || 1);
      const grainLocked = Boolean(grainLockInput?.checked);

      const { netL, netW } = getNetSheetDimensions();
      if (netL <= 0 || netW <= 0) {
        showMessage(t.errInvalidSheet, 'error');
        return;
      }

      if (!Number.isFinite(length) || length <= 0 || !Number.isFinite(width) || width <= 0) {
        showMessage(t.errInvalidPiece, 'error');
        if (!Number.isFinite(length) || length <= 0) {
          lengthInput?.focus();
        } else {
          widthInput?.focus();
        }
        return;
      }

      const displayName = rawName || `${t.defaultPiecePrefix} #${state.nextPieceId}`;

      const fitsNormal = length <= netL && width <= netW;
      const fitsRotated = !grainLocked && width <= netL && length <= netW;
      if (!fitsNormal && !fitsRotated) {
        showMessage(t.errPieceTooLarge.replace('{name}', displayName), 'error');
        return;
      }

      const newId = state.nextPieceId++;
      syncFormEdgeBandingFromInputs();

      state.pieces.push({
        id: newId,
        name: displayName,
        length,
        width,
        qty,
        grainLocked,
        edgeBanding: { ...state.formEdgeBanding },
      });

      state.lastAddedPieceId = newId;
      clearTimeout(flashTimeout);
      flashTimeout = setTimeout(() => {
        state.lastAddedPieceId = null;
      }, 1300);

      // Clear Length, Width, and optional Name for the next piece while keeping Qty & quick toggles ready
      if (lengthInput) lengthInput.value = '';
      if (widthInput) widthInput.value = '';
      if (nameInput) nameInput.value = '';
      if (qtyInput) qtyInput.value = String(qty);

      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();

      showMessage(
        t.addedToast
          .replace('{name}', displayName)
          .replace('{dims}', `${formatNum(length)} × ${formatNum(width)}`)
          .replace('{qty}', String(qty)),
        'success'
      );

      focusLengthAndSelect();
    }

    function handleAddPiece(event) {
      event.preventDefault();
      addPieceFromQuickForm();
    }

    function togglePieceGrainLock(pieceId) {
      const piece = state.pieces.find((p) => p.id === pieceId);
      if (!piece) return;
      piece.grainLocked = !piece.grainLocked;
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function setAllPiecesGrainLock(locked) {
      state.pieces.forEach((p) => {
        p.grainLocked = Boolean(locked);
      });
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function deletePiece(id) {
      state.pieces = state.pieces.filter((p) => p.id !== id);
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function clearAllPieces() {
      state.pieces = [];
      state.manualRotations = {};
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      renderAll();
    }

    function resetDefaults() {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      state.sheetLength = 366;
      state.sheetWidth = 183;
      state.boardThickness = 1.8;
      state.sawType = 'panel_saw';
      state.kerf = state.unit === 'mm' ? 3.2 : 0.32;
      state.edgeTrim = state.unit === 'mm' ? 10 : 1;
      state.reusableThreshold = state.unit === 'mm' ? 250 : 25;
      state.bandingAllowancePct = 5;
      state.cutMode = 'auto';
      state.formEdgeBanding = { top: true, bottom: true, left: false, right: false };
      state.manualRotations = {};
      state.activeSheetIndex = 0;
      state.selectedPlacementKey = null;
      state.lastRotationNotice = null;
      localStorage.setItem('zavar_cut_mode', state.cutMode);
      applyFormEdgeBandingToInputs();
      const allowSelect = document.getElementById('bandingAllowanceSelect');
      if (allowSelect) allowSelect.value = String(state.bandingAllowancePct);
      renderAll();
      showMessage(t.resetToast, 'info');
    }

    function buildFreeRectsFromPlacements(placed, sheetL, sheetW, kerf) {
      const k = Math.max(0, Number(kerf) || 0);
      let free = [{ x: 0, y: 0, l: sheetL, w: sheetW }];

      const overlaps = (a, b) =>
        a.x < b.x + b.l - 1e-6 &&
        a.x + a.l > b.x + 1e-6 &&
        a.y < b.y + b.w - 1e-6 &&
        a.y + a.w > b.y + 1e-6;

      const splitFreeRect = (fr, cut) => {
        if (!overlaps(fr, cut)) return [fr];
        const parts = [];
        if (cut.x > fr.x + 1e-6) {
          parts.push({ x: fr.x, y: fr.y, l: cut.x - fr.x, w: fr.w });
        }
        if (cut.x + cut.l < fr.x + fr.l - 1e-6) {
          parts.push({ x: cut.x + cut.l, y: fr.y, l: fr.x + fr.l - (cut.x + cut.l), w: fr.w });
        }
        if (cut.y > fr.y + 1e-6) {
          parts.push({ x: fr.x, y: fr.y, l: fr.l, w: cut.y - fr.y });
        }
        if (cut.y + cut.w < fr.y + fr.w - 1e-6) {
          parts.push({ x: fr.x, y: cut.y + cut.w, l: fr.l, w: fr.y + fr.w - (cut.y + cut.w) });
        }
        return parts.filter((r) => r.l > 0.05 && r.w > 0.05);
      };

      const isContained = (a, b) =>
        a.x >= b.x - 1e-6 &&
        a.y >= b.y - 1e-6 &&
        a.x + a.l <= b.x + b.l + 1e-6 &&
        a.y + a.w <= b.y + b.w + 1e-6;

      placed.forEach((p) => {
        const cut = {
          x: p.x,
          y: p.y,
          l: Math.min(sheetL - p.x, p.l + k),
          w: Math.min(sheetW - p.y, p.w + k),
        };
        let nextFree = [];
        free.forEach((fr) => {
          nextFree = nextFree.concat(splitFreeRect(fr, cut));
        });

        const pruned = [];
        for (let i = 0; i < nextFree.length; i++) {
          let redundant = false;
          for (let j = 0; j < nextFree.length; j++) {
            if (i !== j && isContained(nextFree[i], nextFree[j])) {
              redundant = true;
              break;
            }
          }
          if (!redundant) pruned.push(nextFree[i]);
        }
        free = pruned;
      });

      return free
        .map((r) => ({
          x: roundPrecision(r.x, 2),
          y: roundPrecision(r.y, 2),
          l: roundPrecision(Math.max(0, Math.min(sheetL - r.x, r.l)), 2),
          w: roundPrecision(Math.max(0, Math.min(sheetW - r.y, r.w)), 2),
        }))
        .filter((r) => r.l > 0.05 && r.w > 0.05)
        .sort((a, b) => b.l * b.w - a.l * a.w);
    }

    function packItemsSingleStrategy(items, sheetL, sheetW, kerf, mode) {
      const k = Math.max(0, Number(kerf) || 0);
      const sheets = [];
      let totalPlacedPieces = 0;

      const sortedItems = [...items].sort((a, b) => {
        const areaDiff = b.length * b.width - a.length * a.width;
        if (Math.abs(areaDiff) > 1e-6) return areaDiff;
        return Math.max(b.length, b.width) - Math.max(a.length, a.width);
      });

      function getOrientations(item, effectiveMode) {
        const canRotate = !item.grainLocked;
        const normal = { l: item.length, w: item.width, rotated: false };
        const swapped = { l: item.width, w: item.length, rotated: true };

        if (!canRotate) {
          return item.length <= sheetL + 1e-6 && item.width <= sheetW + 1e-6 ? [normal] : [];
        }

        const list = [];
        if (effectiveMode === 'length') {
          if (normal.l >= normal.w) {
            if (normal.l <= sheetL + 1e-6 && normal.w <= sheetW + 1e-6) list.push(normal);
            if (swapped.l <= sheetL + 1e-6 && swapped.w <= sheetW + 1e-6) list.push(swapped);
          } else {
            if (swapped.l <= sheetL + 1e-6 && swapped.w <= sheetW + 1e-6) list.push(swapped);
            if (normal.l <= sheetL + 1e-6 && normal.w <= sheetW + 1e-6) list.push(normal);
          }
        } else if (effectiveMode === 'width') {
          if (normal.w >= normal.l) {
            if (normal.l <= sheetL + 1e-6 && normal.w <= sheetW + 1e-6) list.push(normal);
            if (swapped.l <= sheetL + 1e-6 && swapped.w <= sheetW + 1e-6) list.push(swapped);
          } else {
            if (swapped.l <= sheetL + 1e-6 && swapped.w <= sheetW + 1e-6) list.push(swapped);
            if (normal.l <= sheetL + 1e-6 && normal.w <= sheetW + 1e-6) list.push(normal);
          }
        } else {
          if (normal.l <= sheetL + 1e-6 && normal.w <= sheetW + 1e-6) list.push(normal);
          if (swapped.l <= sheetL + 1e-6 && swapped.w <= sheetW + 1e-6) list.push(swapped);
        }
        return list;
      }

      function createSheet() {
        return {
          placed: [],
          freeRects: [{ x: 0, y: 0, l: sheetL, w: sheetW }],
        };
      }

      function scoreCandidate(fr, orient, effectiveMode) {
        const leftoverL = Math.max(0, fr.l - orient.l);
        const leftoverW = Math.max(0, fr.w - orient.w);
        const minSideFit = Math.min(leftoverL, leftoverW);
        const maxSideFit = Math.max(leftoverL, leftoverW);
        const primaryCoord = effectiveMode === 'width' ? fr.y * 1000 + fr.x : fr.x * 1000 + fr.y;
        return primaryCoord + minSideFit * 10 + maxSideFit * 0.1;
      }

      function findBestPlacementInSheet(sheet, item, effectiveMode) {
        const orientations = getOrientations(item, effectiveMode);
        let best = null;

        for (const orient of orientations) {
          for (const fr of sheet.freeRects) {
            const fitsL = orient.l <= fr.l + 1e-6;
            const fitsW = orient.w <= fr.w + 1e-6;
            if (fitsL && fitsW) {
              const score = scoreCandidate(fr, orient, effectiveMode);
              if (!best || score < best.score) {
                best = {
                  x: roundPrecision(fr.x, 2),
                  y: roundPrecision(fr.y, 2),
                  l: roundPrecision(orient.l, 2),
                  w: roundPrecision(orient.w, 2),
                  rotated: orient.rotated,
                  score,
                };
              }
            }
          }
        }
        return best;
      }

      for (const item of sortedItems) {
        const effectiveMode =
          mode === 'auto'
            ? item.length >= item.width
              ? 'length'
              : 'width'
            : mode;

        let placedFlag = false;
        for (let sIdx = 0; sIdx < sheets.length; sIdx++) {
          const candidate = findBestPlacementInSheet(sheets[sIdx], item, effectiveMode);
          if (candidate) {
            sheets[sIdx].placed.push({
              ...item,
              x: candidate.x,
              y: candidate.y,
              l: candidate.l,
              w: candidate.w,
              autoRotated: candidate.rotated,
              rotated: candidate.rotated,
              manualOverride: false,
            });
            sheets[sIdx].freeRects = buildFreeRectsFromPlacements(sheets[sIdx].placed, sheetL, sheetW, k);
            totalPlacedPieces += 1;
            placedFlag = true;
            break;
          }
        }

        if (!placedFlag) {
          const newSheet = createSheet();
          const candidate = findBestPlacementInSheet(newSheet, item, effectiveMode);
          if (candidate) {
            newSheet.placed.push({
              ...item,
              x: candidate.x,
              y: candidate.y,
              l: candidate.l,
              w: candidate.w,
              autoRotated: candidate.rotated,
              rotated: candidate.rotated,
              manualOverride: false,
            });
            newSheet.freeRects = buildFreeRectsFromPlacements(newSheet.placed, sheetL, sheetW, k);
            sheets.push(newSheet);
            totalPlacedPieces += 1;
          }
        }
      }

      let usedArea = 0;
      sheets.forEach((s) => {
        s.placed.forEach((p) => {
          usedArea += p.l * p.w;
        });
      });
      const totalSheetArea = sheets.length * sheetL * sheetW;
      const wasteArea = Math.max(0, totalSheetArea - usedArea);

      return {
        sheets,
        totalPlacedPieces,
        usedArea,
        wasteArea,
      };
    }

    function applyManualRotationsToResult(result, netL, netW, kerf) {
      const k = Math.max(0, Number(kerf) || 0);
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const cleanedOverrides = {};

      result.sheets.forEach((sheet, sIdx) => {
        sheet.placed.forEach((p, pIdx) => {
          const key = `${sIdx}:${p.instanceKey || `${p.id}-${pIdx}`}`;
          p.placementKey = key;
          const wantsToggle = Boolean(state.manualRotations[key]);
          if (!wantsToggle) return;

          const targetRotated = !p.autoRotated;
          const targetL = targetRotated ? p.width : p.length;
          const targetW = targetRotated ? p.length : p.width;

          const withinBounds =
            p.x >= -1e-6 &&
            p.y >= -1e-6 &&
            p.x + targetL <= netL + 1e-6 &&
            p.y + targetW <= netW + 1e-6;

          const hasOverlap = sheet.placed.some((other, oIdx) => {
            if (oIdx === pIdx) return false;
            const aLeft = p.x;
            const aRight = p.x + targetL + k;
            const aTop = p.y;
            const aBottom = p.y + targetW + k;

            const bLeft = other.x;
            const bRight = other.x + other.l + k;
            const bTop = other.y;
            const bBottom = other.y + other.w + k;

            return (
              aLeft < bRight - 1e-6 &&
              aRight > bLeft + 1e-6 &&
              aTop < bBottom - 1e-6 &&
              aBottom > bTop + 1e-6
            );
          });

          if (!withinBounds) {
            if (state.selectedPlacementKey === key) {
              state.lastRotationNotice = { type: 'error', text: t.rotateCollisionBounds };
            }
            return;
          }

          if (hasOverlap) {
            if (state.selectedPlacementKey === key) {
              state.lastRotationNotice = { type: 'error', text: t.rotateCollisionOverlap };
            }
            return;
          }

          p.rotated = targetRotated;
          p.l = roundPrecision(targetL, 2);
          p.w = roundPrecision(targetW, 2);
          p.manualOverride = true;
          cleanedOverrides[key] = true;
        });

        if (sheet.placed.some((item) => item.manualOverride)) {
          sheet.freeRects = buildFreeRectsFromPlacements(sheet.placed, netL, netW, k);
        }
      });

      state.manualRotations = cleanedOverrides;

      let usedArea = 0;
      result.sheets.forEach((s) => {
        s.placed.forEach((p) => {
          usedArea += p.l * p.w;
        });
      });
      const totalSheetArea = result.sheets.length * netL * netW;
      result.usedArea = usedArea;
      result.wasteArea = Math.max(0, totalSheetArea - usedArea);
      return result;
    }

    function calculateCuttingPlan() {
      const { netL, netW } = getNetSheetDimensions();
      const kerf = Math.max(0, Number(state.kerf) || 0);
      const banding = computeEdgeBandingSummary(state.pieces);

      const expandedItems = [];
      state.pieces.forEach((piece) => {
        const qty = Math.max(1, parseInt(piece.qty, 10) || 1);
        for (let i = 0; i < qty; i++) {
          expandedItems.push({
            id: piece.id,
            instanceKey: `${piece.id}-${i}`,
            name: piece.name,
            length: Number(piece.length),
            width: Number(piece.width),
            grainLocked: Boolean(piece.grainLocked),
            edgeBanding: piece.edgeBanding || { top: false, bottom: false, left: false, right: false },
          });
        }
      });

      if (expandedItems.length === 0 || netL <= 0 || netW <= 0) {
        return {
          sheets: [],
          totalPlacedPieces: 0,
          usedArea: 0,
          wasteArea: 0,
          banding,
        };
      }

      let chosen;
      if (state.cutMode === 'auto') {
        const candidates = [
          packItemsSingleStrategy(expandedItems, netL, netW, kerf, 'auto'),
          packItemsSingleStrategy(expandedItems, netL, netW, kerf, 'length'),
          packItemsSingleStrategy(expandedItems, netL, netW, kerf, 'width'),
        ];
        candidates.sort((a, b) => {
          if (a.sheets.length !== b.sheets.length) return a.sheets.length - b.sheets.length;
          return a.wasteArea - b.wasteArea;
        });
        chosen = candidates[0];
      } else {
        chosen = packItemsSingleStrategy(expandedItems, netL, netW, kerf, state.cutMode);
      }

      return {
        ...applyManualRotationsToResult(chosen, netL, netW, kerf),
        banding,
      };
    }

    function selectPlacedPiece(placementKey) {
      state.lastRotationNotice = null;
      state.selectedPlacementKey = state.selectedPlacementKey === placementKey ? null : placementKey;
      renderAll();
    }

    function rotateSelectedPiece(forceOverride = false) {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const key = state.selectedPlacementKey;
      if (!key) return;

      const result = calculateCuttingPlan();
      let foundPiece = null;
      for (const sheet of result.sheets) {
        const match = sheet.placed.find((p) => p.placementKey === key);
        if (match) {
          foundPiece = match;
          break;
        }
      }
      if (!foundPiece) return;

      if (foundPiece.grainLocked && !forceOverride) {
        state.lastRotationNotice = {
          type: 'warning',
          text: t.grainLockedWarning,
          pieceId: foundPiece.id,
        };
        renderAll();
        return;
      }

      if (forceOverride && foundPiece.grainLocked) {
        const sourcePiece = state.pieces.find((p) => p.id === foundPiece.id);
        if (sourcePiece) {
          sourcePiece.grainLocked = false;
        }
      }

      const currentlyManual = Boolean(state.manualRotations[key]);
      if (currentlyManual) {
        delete state.manualRotations[key];
      } else {
        state.manualRotations[key] = true;
      }

      state.lastRotationNotice = { type: 'success', text: t.manualRotatedToast };
      renderAll();
    }

    function unlockSelectedPieceGrain(pieceId) {
      const piece = state.pieces.find((p) => p.id === pieceId);
      if (!piece) return;
      piece.grainLocked = false;
      state.lastRotationNotice = null;
      renderAll();
    }

    function resetManualRotations() {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      state.manualRotations = {};
      state.lastRotationNotice = { type: 'info', text: t.manualRotateResetToast };
      renderAll();
    }

    function renderAll() {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const { grossL, grossW, netL, netW } = getNetSheetDimensions();

      const lengthInput = document.getElementById('sheetLengthInput');
      const widthInput = document.getElementById('sheetWidthInput');
      const thickInput = document.getElementById('boardThicknessInput');
      const kerfInput = document.getElementById('kerfInput');
      const edgeTrimInput = document.getElementById('edgeTrimInput');
      const reusableThresholdInput = document.getElementById('reusableThresholdInput');
      const sawSelect = document.getElementById('sawTypeSelect');
      const cutModeSelect = document.getElementById('cutModeSelect');
      const bandingAllowanceSelect = document.getElementById('bandingAllowanceSelect');

      if (lengthInput && document.activeElement !== lengthInput) {
        lengthInput.value = state.sheetLength;
      }
      if (widthInput && document.activeElement !== widthInput) {
        widthInput.value = state.sheetWidth;
      }
      if (thickInput && document.activeElement !== thickInput) {
        thickInput.value = state.boardThickness;
      }
      if (kerfInput && document.activeElement !== kerfInput) {
        kerfInput.value = state.kerf;
      }
      if (edgeTrimInput && document.activeElement !== edgeTrimInput) {
        edgeTrimInput.value = state.edgeTrim;
      }
      if (reusableThresholdInput && document.activeElement !== reusableThresholdInput) {
        reusableThresholdInput.value = state.reusableThreshold;
      }
      if (sawSelect) {
        sawSelect.value = state.sawType;
      }
      if (cutModeSelect) {
        cutModeSelect.value = state.cutMode;
      }
      if (bandingAllowanceSelect) {
        bandingAllowanceSelect.value = String(state.bandingAllowancePct);
      }

      const netSheetPreview = document.getElementById('netSheetPreview');
      if (netSheetPreview) {
        netSheetPreview.textContent = `${t.netSheetLabel}: ${formatNum(netL)} × ${formatNum(netW)} ${state.unit}`;
      }

      const reusableThresholdHint = document.getElementById('reusableThresholdHint');
      if (reusableThresholdHint) {
        reusableThresholdHint.textContent = t.reusableThresholdHint
          .replace('{min}', formatNum(state.reusableThreshold))
          .replace('{unit}', state.unit);
      }

      const modeText =
        state.cutMode === 'length'
          ? t.cutModeLength
          : state.cutMode === 'width'
            ? t.cutModeWidth
            : t.cutModeAuto;

      const result = calculateCuttingPlan();

      if (state.activeSheetIndex >= result.sheets.length) {
        state.activeSheetIndex = Math.max(0, result.sheets.length - 1);
      }

      renderPiecesList(result.banding, netL, netW);
      renderSummaryCards(result);
      renderDiagramAndWaste(result, grossL, grossW, netL, netW, modeText);

      if (state.workshopPrint.isOpen) {
        renderWorkshopPrintSheet(result, grossL, grossW, netL, netW, modeText);
      }
    }

    function renderPiecesList(bandingSummary, netL, netW) {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const container = document.getElementById('piecesList');
      if (!container) return;

      if (!state.pieces.length) {
        container.innerHTML = `<div class="text-xs text-slate-500 dark:text-slate-400 py-4 text-center">${escapeHtml(t.emptyPieces)}</div>`;
        return;
      }

      const bandingMap = new Map();
      (bandingSummary?.perPiece || []).forEach((item) => {
        bandingMap.set(item.id, item.meters);
      });

      container.innerHTML = state.pieces
        .map((p) => {
          const fitsNormal = p.length <= netL + 1e-6 && p.width <= netW + 1e-6;
          const fitsRotated = !p.grainLocked && p.width <= netL + 1e-6 && p.length <= netW + 1e-6;
          const tooBig = netL > 0 && netW > 0 && !fitsNormal && !fitsRotated;

          const edgeLabels = getEdgeBandingList(p.edgeBanding);
          const edgeBadgeText = edgeLabels.length
            ? `${t.edgeBandingShortLabel} ${edgeLabels.join('·')}`
            : t.edgePresetNone;
          const bandMeters = bandingMap.get(p.id) || 0;
          const isFlashing = state.lastAddedPieceId === p.id;

          return `
            <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800/70 border ${
              tooBig
                ? 'border-rose-500/70'
                : isFlashing
                  ? 'border-amber-500 piece-flash-highlight'
                  : 'border-slate-200 dark:border-slate-700'
            }">
              <div class="min-w-0">
                <div class="text-xs sm:text-sm font-bold truncate">${escapeHtml(p.name)}</div>
                <div class="flex flex-wrap items-center gap-1.5 text-[11px] text-slate-500 dark:text-slate-400 mt-0.5">
                  <span class="font-bold text-slate-700 dark:text-slate-200">${formatNum(p.length)} × ${formatNum(p.width)} ${state.unit}</span>
                  <span>•</span>
                  <span class="font-extrabold text-amber-600 dark:text-amber-400">×${p.qty}</span>
                  <span>•</span>
                  <span class="px-1.5 py-0.5 rounded bg-sky-500/15 text-sky-700 dark:text-sky-300 font-bold">
                    ${escapeHtml(edgeBadgeText)} (${bandMeters.toFixed(2)}m)
                  </span>
                  ${tooBig ? `<span class="text-rose-600 dark:text-rose-400 font-bold">• ${escapeHtml(t.errPieceTooLargeShort)}</span>` : ''}
                </div>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                <button
                  type="button"
                  onclick="togglePieceGrainLock(${p.id})"
                  class="px-2 py-1 rounded-lg text-[11px] font-extrabold border transition cursor-pointer ${
                    p.grainLocked
                      ? 'bg-amber-500/20 border-amber-500 text-amber-800 dark:text-amber-300'
                      : 'bg-white dark:bg-slate-900 border-slate-300 dark:border-slate-600 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800'
                  }"
                >
                  ${escapeHtml(p.grainLocked ? t.grainLockedBadge : t.grainFreeBadge)}
                </button>
                <button
                  type="button"
                  onclick="deletePiece(${p.id})"
                  class="px-2.5 py-1 rounded-lg text-xs font-bold bg-rose-500/10 text-rose-600 dark:text-rose-400 hover:bg-rose-500/20 transition cursor-pointer"
                >
                  ${escapeHtml(t.deleteBtn)}
                </button>
              </div>
            </div>
          `;
        })
        .join('');
    }

    function renderSummaryCards(result) {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      let totalReusableCount = 0;
      let totalScrapCount = 0;

      result.sheets.forEach((sheet) => {
        const classified = classifySheetOffcuts(sheet.freeRects);
        totalReusableCount += classified.reusable.length;
        totalScrapCount += classified.scraps.length;
      });

      document.getElementById('statTotalSheets').textContent = result.sheets.length;
      document.getElementById('statTotalSheetsSub').textContent = `${result.totalPlacedPieces} ${t.piecesUnit} ${t.totalSheetsSubPrefix}`;
      document.getElementById('statReusableOffcuts').textContent = totalReusableCount;
      document.getElementById('statReusableOffcutsSub').textContent = `${t.reusableOffcutsSub} (≥ ${formatNum(state.reusableThreshold)} ${state.unit})`;
      document.getElementById('statSawScraps').textContent = totalScrapCount;
      document.getElementById('statSawScrapsSub').textContent = `${t.sawScrapSub} (< ${formatNum(state.reusableThreshold)} ${state.unit})`;
      document.getElementById('statTotalBanding').textContent = `${result.banding.totalMeters.toFixed(2)} m`;
      document.getElementById('statTotalBandingSub').textContent = `${t.bandingAllowanceLabel}: +${state.bandingAllowancePct}%`;
    }

    function buildSheetSvgMarkup(sheet, grossL, grossW, netL, netW, options = {}) {
      const interactive = Boolean(options.interactive);
      const showOffcuts = options.showOffcuts !== false;
      const fontMultiplier = options.fontMultiplier || 1;
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;

      const totalL = Math.max(1, Number(grossL) || netL || 1);
      const totalW = Math.max(1, Number(grossW) || netW || 1);
      const trimOffsetX = roundPrecision(Math.max(0, (totalL - netL) / 2), 2);
      const trimOffsetY = roundPrecision(Math.max(0, (totalW - netW) / 2), 2);
      const hasTrim = trimOffsetX > 0.01 || trimOffsetY > 0.01;

      const trimOverlaySvg = hasTrim
        ? `
          <rect
            x="0"
            y="0"
            width="${totalL}"
            height="${totalW}"
            fill="rgba(249, 115, 22, 0.08)"
          />
          <rect
            x="${trimOffsetX}"
            y="${trimOffsetY}"
            width="${netL}"
            height="${netW}"
            fill="#ffffff"
            stroke="#ea580c"
            stroke-width="${Math.max(0.8, Math.min(totalL, totalW) * 0.0032)}"
            stroke-dasharray="${Math.max(3, Math.min(totalL, totalW) * 0.012)}"
          />
        `
        : '';

      const offcutsSvg = showOffcuts
        ? sheet.freeRects
            .map((r) => {
              const absX = roundPrecision(trimOffsetX + r.x, 2);
              const absY = roundPrecision(trimOffsetY + r.y, 2);
              const isReusable = isReusableOffcut(r);
              const oFont =
                Math.max(
                  4.5,
                  Math.min(r.l * 0.14, r.w * 0.22, Math.min(totalL, totalW) * 0.032)
                ) * fontMultiplier;
              const fill = isReusable ? 'rgba(16, 185, 129, 0.16)' : 'rgba(148, 163, 184, 0.11)';
              const stroke = isReusable ? '#059669' : '#64748b';
              const textColor = isReusable ? '#047857' : '#475569';
              const dashAttr = isReusable ? '' : `stroke-dasharray="${Math.max(2, Math.min(totalL, totalW) * 0.01)}"`;
              return `
                <g>
                  <rect
                    x="${absX}"
                    y="${absY}"
                    width="${r.l}"
                    height="${r.w}"
                    fill="${fill}"
                    stroke="${stroke}"
                    stroke-width="${Math.max(0.65, Math.min(totalL, totalW) * 0.0028)}"
                    ${dashAttr}
                  />
                  <text
                    x="${absX + r.l / 2}"
                    y="${absY + r.w / 2}"
                    text-anchor="middle"
                    dominant-baseline="middle"
                    fill="${textColor}"
                    font-size="${oFont}"
                    font-weight="800"
                  >${formatNum(r.l)} × ${formatNum(r.w)}</text>
                </g>
              `;
            })
            .join('')
        : '';

      const piecesSvg = sheet.placed
        .map((p, idx) => {
          const absX = roundPrecision(trimOffsetX + p.x, 2);
          const absY = roundPrecision(trimOffsetY + p.y, 2);
          const isSelected = interactive && state.selectedPlacementKey === p.placementKey;
          const fontSize =
            Math.max(
              5,
              Math.min(p.l * 0.13, p.w * 0.22, Math.min(totalL, totalW) * 0.035)
            ) * fontMultiplier;
          const subFontSize = Math.max(4, fontSize * 0.78);
          const bandStrokeW = Math.max(1.4, Math.min(totalL, totalW) * 0.0065) * fontMultiplier;
          const physEdges = getPhysicalEdgeBanding(p, p.rotated);

          const grainLinesSvg = p.grainLocked
            ? `
              <g opacity="0.28" pointer-events="none">
                <line x1="${absX + p.l * 0.15}" y1="${absY + 2}" x2="${absX + p.l * 0.15}" y2="${absY + p.w - 2}" stroke="#92400e" stroke-width="${Math.max(0.4, Math.min(totalL, totalW) * 0.0016)}" stroke-dasharray="2,2" />
                <line x1="${absX + p.l * 0.5}" y1="${absY + 2}" x2="${absX + p.l * 0.5}" y2="${absY + p.w - 2}" stroke="#92400e" stroke-width="${Math.max(0.4, Math.min(totalL, totalW) * 0.0016)}" stroke-dasharray="2,2" />
                <line x1="${absX + p.l * 0.85}" y1="${absY + 2}" x2="${absX + p.l * 0.85}" y2="${absY + p.w - 2}" stroke="#92400e" stroke-width="${Math.max(0.4, Math.min(totalL, totalW) * 0.0016)}" stroke-dasharray="2,2" />
              </g>
            `
            : '';

          const edgeBandsSvg = `
            ${physEdges.top ? `<line x1="${absX}" y1="${absY + bandStrokeW / 2}" x2="${absX + p.l}" y2="${absY + bandStrokeW / 2}" stroke="#0284c7" stroke-width="${bandStrokeW}" stroke-linecap="round" pointer-events="none" />` : ''}
            ${physEdges.bottom ? `<line x1="${absX}" y1="${absY + p.w - bandStrokeW / 2}" x2="${absX + p.l}" y2="${absY + p.w - bandStrokeW / 2}" stroke="#0284c7" stroke-width="${bandStrokeW}" stroke-linecap="round" pointer-events="none" />` : ''}
            ${physEdges.left ? `<line x1="${absX + bandStrokeW / 2}" y1="${absY}" x2="${absX + bandStrokeW / 2}" y2="${absY + p.w}" stroke="#0284c7" stroke-width="${bandStrokeW}" stroke-linecap="round" pointer-events="none" />` : ''}
            ${physEdges.right ? `<line x1="${absX + p.l - bandStrokeW / 2}" y1="${absY}" x2="${absX + p.l - bandStrokeW / 2}" y2="${absY + p.w}" stroke="#0284c7" stroke-width="${bandStrokeW}" stroke-linecap="round" pointer-events="none" />` : ''}
          `;

          const lockBadgeSvg = p.grainLocked
            ? `
              <text
                x="${absX + p.l - Math.max(3, fontSize * 0.55)}"
                y="${absY + Math.max(4, fontSize * 0.75)}"
                text-anchor="end"
                dominant-baseline="hanging"
                font-size="${Math.max(4.5, fontSize * 0.85)}"
                pointer-events="none"
              >🔒</text>
            `
            : '';

          const manualBadgeSvg = p.manualOverride
            ? `
              <text
                x="${absX + Math.max(3, fontSize * 0.45)}"
                y="${absY + Math.max(4, fontSize * 0.75)}"
                text-anchor="start"
                dominant-baseline="hanging"
                fill="#0369a1"
                font-size="${Math.max(4, fontSize * 0.72)}"
                font-weight="900"
                pointer-events="none"
              >↻</text>
            `
            : '';

          const fillColor = isSelected
            ? 'rgba(245, 158, 11, 0.72)'
            : p.manualOverride
              ? 'rgba(56, 189, 248, 0.42)'
              : p.grainLocked
                ? 'rgba(251, 191, 36, 0.52)'
                : 'rgba(245, 158, 11, 0.36)';

          const strokeColor = isSelected
            ? '#dc2626'
            : p.manualOverride
              ? '#0284c7'
              : '#b45309';

          const strokeWidth = isSelected
            ? Math.max(1.2, Math.min(totalL, totalW) * 0.005)
            : Math.max(0.7, Math.min(totalL, totalW) * 0.003);

          const clickHandler = interactive
            ? `onclick="selectPlacedPiece('${escapeHtml(p.placementKey)}')"`
            : '';

          const isNarrowPiece = p.w < p.l * 0.36 && p.l > p.w * 2.1;
          const labelLines = isNarrowPiece
            ? [
                {
                  text: `#${idx + 1} ${p.name} • ${formatNum(p.l)}×${formatNum(p.w)}`,
                  y: absY + p.w / 2,
                  size: Math.max(4.5, Math.min(p.w * 0.44, fontSize * 0.92)),
                  weight: '800',
                  fill: '#0f172a',
                },
              ]
            : [
                {
                  text: `#${idx + 1} ${p.name}`,
                  y: absY + p.w / 2 - subFontSize * 0.55,
                  size: fontSize,
                  weight: '800',
                  fill: '#0f172a',
                },
                {
                  text: `${formatNum(p.l)} × ${formatNum(p.w)} ${state.unit}`,
                  y: absY + p.w / 2 + fontSize * 0.65,
                  size: subFontSize,
                  weight: '700',
                  fill: '#1e293b',
                },
              ];

          const labelsSvg = labelLines
            .map(
              (line) => `
                <text
                  x="${absX + p.l / 2}"
                  y="${line.y}"
                  text-anchor="middle"
                  dominant-baseline="middle"
                  fill="${line.fill}"
                  font-size="${line.size}"
                  font-weight="${line.weight}"
                  pointer-events="none"
                >${escapeHtml(line.text)}</text>
              `
            )
            .join('');

          return `
            <g class="${interactive ? 'placed-piece-group' : ''}" ${clickHandler}>
              <rect
                class="placed-piece-rect"
                x="${absX}"
                y="${absY}"
                width="${p.l}"
                height="${p.w}"
                fill="${fillColor}"
                stroke="${strokeColor}"
                stroke-width="${strokeWidth}"
              />
              ${grainLinesSvg}
              ${edgeBandsSvg}
              ${lockBadgeSvg}
              ${manualBadgeSvg}
              ${labelsSvg}
            </g>
          `;
        })
        .join('');

      return `
        <svg
          viewBox="0 0 ${totalL} ${totalW}"
          class="w-full h-auto max-h-[520px] select-none bg-white"
          role="img"
          aria-label="${escapeHtml(t.diagramTitle)}"
        >
          <rect x="0" y="0" width="${totalL}" height="${totalW}" fill="#ffffff" stroke="#334155" stroke-width="${Math.max(1, Math.min(totalL, totalW) * 0.004)}" />
          ${trimOverlaySvg}
          ${offcutsSvg}
          ${piecesSvg}
        </svg>
      `;
    }

    function renderDiagramAndWaste(result, grossL, grossW, netL, netW, modeText) {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const tabsEl = document.getElementById('sheetTabs');
      const svgContainer = document.getElementById('sheetSvgContainer');
      const subtitleEl = document.getElementById('diagramSubtitle');
      const statusEl = document.getElementById('selectedPieceStatus');
      const rotateBtn = document.getElementById('rotateSelectedBtn');
      const forceRotateBtn = document.getElementById('forceRotateSelectedBtn');
      const resetManualBtn = document.getElementById('resetManualRotationsBtn');

      const hasManualOverrides = Object.keys(state.manualRotations).length > 0;
      if (resetManualBtn) {
        resetManualBtn.classList.toggle('hidden', !hasManualOverrides);
      }

      if (!result.sheets.length) {
        if (tabsEl) tabsEl.innerHTML = '';
        if (subtitleEl) subtitleEl.textContent = '';
        if (svgContainer) {
          svgContainer.innerHTML = buildSheetSvgMarkup(
            { placed: [], freeRects: [] },
            grossL,
            grossW,
            netL,
            netW,
            { interactive: false, showOffcuts: true }
          );
        }
        if (statusEl) statusEl.textContent = t.selectPieceToRotateHint;
        if (rotateBtn) rotateBtn.disabled = true;
        if (forceRotateBtn) forceRotateBtn.classList.add('hidden');

        const ruleBadge = document.getElementById('offcutRuleBadge');
        if (ruleBadge) {
          ruleBadge.textContent = t.reusableRuleText
            .replace('{min}', formatNum(state.reusableThreshold))
            .replace('{unit}', state.unit);
        }
        const reusableList = document.getElementById('reusableOffcutsList');
        const sawScrapsList = document.getElementById('sawScrapsList');
        if (reusableList) {
          reusableList.innerHTML = `<span class="text-xs font-semibold text-slate-500 dark:text-slate-400">${escapeHtml(t.noReusableOffcuts)}</span>`;
        }
        if (sawScrapsList) {
          sawScrapsList.innerHTML = `<span class="text-xs font-semibold text-slate-500 dark:text-slate-400">${escapeHtml(t.noSawScraps)}</span>`;
        }
        return;
      }

      tabsEl.innerHTML = result.sheets
        .map((_, idx) => {
          const active = idx === state.activeSheetIndex;
          return `
            <button
              type="button"
              onclick="state.activeSheetIndex = ${idx}; state.selectedPlacementKey = null; state.lastRotationNotice = null; renderAll();"
              class="px-3 py-1 rounded-xl text-xs font-extrabold transition cursor-pointer ${
                active
                  ? 'bg-amber-500 text-slate-950 shadow-sm'
                  : 'bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700'
              }"
            >
              ${escapeHtml(t.sheetLabel)} ${idx + 1}
            </button>
          `;
        })
        .join('');

      const activeSheet = result.sheets[state.activeSheetIndex] || result.sheets[0];
      const totalL = Math.max(1, Number(grossL) || netL || 1);
      const totalW = Math.max(1, Number(grossW) || netW || 1);

      subtitleEl.textContent = t.diagramSubtitle
        .replace('{index}', String(state.activeSheetIndex + 1))
        .replace('{total}', String(result.sheets.length))
        .replace('{size}', `${formatNum(totalL)} × ${formatNum(totalW)} ${state.unit}`)
        .replace('{mode}', modeText);

      let selectedPiece = null;
      for (const s of result.sheets) {
        const hit = s.placed.find((p) => p.placementKey === state.selectedPlacementKey);
        if (hit) {
          selectedPiece = hit;
          break;
        }
      }

      if (selectedPiece) {
        const grainStatus = selectedPiece.grainLocked ? t.grainLockedBadge : t.grainFreeBadge;
        const dimsText = `${formatNum(selectedPiece.l)} × ${formatNum(selectedPiece.w)} ${state.unit}`;
        let infoText = t.selectedPieceInfo
          .replace('{name}', selectedPiece.name)
          .replace('{dims}', dimsText)
          .replace('{grainStatus}', grainStatus);
        if (selectedPiece.manualOverride) {
          infoText += ` • ${t.manualRotatedTag}`;
        }
        if (state.lastRotationNotice && state.lastRotationNotice.text) {
          infoText += ` — ${state.lastRotationNotice.text}`;
        }
        statusEl.textContent = infoText;
        statusEl.className =
          state.lastRotationNotice?.type === 'error'
            ? 'font-extrabold text-rose-600 dark:text-rose-400'
            : state.lastRotationNotice?.type === 'warning'
              ? 'font-extrabold text-amber-700 dark:text-amber-300'
              : 'font-bold text-slate-800 dark:text-slate-100';

        if (rotateBtn) rotateBtn.disabled = false;
        if (forceRotateBtn) {
          forceRotateBtn.classList.toggle('hidden', !selectedPiece.grainLocked);
        }
      } else {
        statusEl.textContent =
          state.lastRotationNotice && state.lastRotationNotice.text
            ? state.lastRotationNotice.text
            : t.selectPieceToRotateHint;
        statusEl.className = 'font-bold text-slate-700 dark:text-slate-200';
        if (rotateBtn) rotateBtn.disabled = true;
        if (forceRotateBtn) forceRotateBtn.classList.add('hidden');
      }

      svgContainer.innerHTML = buildSheetSvgMarkup(activeSheet, grossL, grossW, netL, netW, {
        interactive: true,
        showOffcuts: true,
        fontMultiplier: 1,
      });

      const offcutRuleBadge = document.getElementById('offcutRuleBadge');
      if (offcutRuleBadge) {
        offcutRuleBadge.textContent = t.reusableRuleText
          .replace('{min}', formatNum(state.reusableThreshold))
          .replace('{unit}', state.unit);
      }

      const classified = classifySheetOffcuts(activeSheet.freeRects);
      const reusableList = document.getElementById('reusableOffcutsList');
      const sawScrapsList = document.getElementById('sawScrapsList');

      if (reusableList) {
        reusableList.innerHTML = classified.reusable.length
          ? classified.reusable
              .map(
                (r) => `
                  <span class="px-3 py-1.5 rounded-xl text-xs font-extrabold bg-emerald-500/15 text-emerald-800 dark:text-emerald-200 border border-emerald-500/40 flex items-center gap-1.5">
                    <span>${formatNum(r.l)} × ${formatNum(r.w)} ${state.unit}</span>
                    <span class="px-1.5 py-0.5 rounded bg-emerald-600 text-white text-[10px]">${escapeHtml(t.reusableBadge)}</span>
                  </span>
                `
              )
              .join('')
          : `<span class="text-xs font-semibold text-slate-500 dark:text-slate-400">${escapeHtml(t.noReusableOffcuts)}</span>`;
      }

      if (sawScrapsList) {
        sawScrapsList.innerHTML = classified.scraps.length
          ? classified.scraps
              .map(
                (r) => `
                  <span class="px-2.5 py-1 rounded-xl text-[11px] font-bold bg-slate-200/70 dark:bg-slate-800 text-slate-600 dark:text-slate-400 border border-slate-300 dark:border-slate-700 flex items-center gap-1.5">
                    <span>${formatNum(r.l)} × ${formatNum(r.w)} ${state.unit}</span>
                    <span class="text-[10px] opacity-80">(${escapeHtml(t.sawScrapBadge)})</span>
                  </span>
                `
              )
              .join('')
          : `<span class="text-xs font-semibold text-slate-500 dark:text-slate-400">${escapeHtml(t.noSawScraps)}</span>`;
      }
    }

    function openWorkshopPrintModal() {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      state.workshopPrint.isOpen = true;
      const modal = document.getElementById('workshopPrintModal');
      const jobInput = document.getElementById('workshopJobTitleInput');
      if (jobInput && !jobInput.value.trim()) {
        jobInput.value = state.workshopPrint.jobTitle || t.defaultWorkshopJob;
      }
      if (modal) {
        modal.classList.remove('hidden');
      }
      renderAll();
    }

    function closeWorkshopPrintModal() {
      state.workshopPrint.isOpen = false;
      const modal = document.getElementById('workshopPrintModal');
      if (modal) {
        modal.classList.add('hidden');
      }
    }

    function updateWorkshopJobTitle(val) {
      state.workshopPrint.jobTitle = val;
      if (state.workshopPrint.isOpen) {
        renderAll();
      }
    }

    function togglePrintFontScale() {
      state.workshopPrint.largeScale = !state.workshopPrint.largeScale;
      renderAll();
    }

    function togglePrintOffcuts() {
      state.workshopPrint.showOffcuts = !state.workshopPrint.showOffcuts;
      renderAll();
    }

    function triggerWorkshopPrint() {
      window.print();
    }

    function renderWorkshopPrintSheet(result, grossL, grossW, netL, netW, modeText) {
      const t = TRANSLATIONS[state.lang] || TRANSLATIONS.ku;
      const container = document.getElementById('workshopPrintSheetContent');
      const scaleBtn = document.getElementById('printFontScaleBtn');
      const offcutsBtn = document.getElementById('printOffcutsToggleBtn');
      if (!container) return;

      const isXL = Boolean(state.workshopPrint.largeScale);
      const showOffcuts = Boolean(state.workshopPrint.showOffcuts);
      const jobTitle =
        (document.getElementById('workshopJobTitleInput')?.value || '').trim() ||
        state.workshopPrint.jobTitle ||
        t.defaultWorkshopJob;

      if (scaleBtn) {
        scaleBtn.textContent = isXL ? t.printScaleXL : t.printScaleL;
      }
      if (offcutsBtn) {
        offcutsBtn.textContent = showOffcuts ? t.printOffcutsOn : t.printOffcutsOff;
      }

      const fontMultiplier = isXL ? 1.25 : 1.05;
      const totalL = Math.max(1, Number(grossL) || netL || 1);
      const totalW = Math.max(1, Number(grossW) || netW || 1);

      const headerMetaHtml = `
        <div class="pb-4 mb-5 border-b-2 border-slate-900">
          <div class="flex flex-wrap items-baseline justify-between gap-2">
            <h1 class="${isXL ? 'text-2xl sm:text-3xl' : 'text-xl sm:text-2xl'} font-black text-slate-950">
              ${escapeHtml(jobTitle)}
            </h1>
            <span class="${isXL ? 'text-base' : 'text-sm'} font-extrabold px-3 py-1 rounded-lg bg-slate-900 text-white">
              ${state.unit.toUpperCase()} • ${escapeHtml(modeText)}
            </span>
          </div>
          <div class="mt-3 grid grid-cols-2 sm:grid-cols-5 gap-2.5 ${isXL ? 'text-sm' : 'text-xs'} font-extrabold">
            <div class="p-2 rounded-lg bg-slate-100 border border-slate-300">
              <div class="text-slate-600">${escapeHtml(t.printTotalSheetsLbl)}</div>
              <div class="${isXL ? 'text-xl' : 'text-lg'} text-slate-950">${result.sheets.length}</div>
            </div>
            <div class="p-2 rounded-lg bg-slate-100 border border-slate-300">
              <div class="text-slate-600">${escapeHtml(t.printTotalBandingLbl)}</div>
              <div class="${isXL ? 'text-xl' : 'text-lg'} text-slate-950">${result.banding.totalMeters.toFixed(2)} m</div>
            </div>
            <div class="p-2 rounded-lg bg-slate-100 border border-slate-300">
              <div class="text-slate-600">${escapeHtml(t.sheetLengthLabel)} × ${escapeHtml(t.sheetWidthLabel)}</div>
              <div class="${isXL ? 'text-lg' : 'text-base'} text-slate-950">${formatNum(totalL)} × ${formatNum(totalW)}</div>
            </div>
            <div class="p-2 rounded-lg bg-slate-100 border border-slate-300">
              <div class="text-slate-600">${escapeHtml(t.printBoardThickLbl)} / ${escapeHtml(t.printKerfLbl)}</div>
              <div class="${isXL ? 'text-lg' : 'text-base'} text-slate-950">${formatNum(state.boardThickness)} / ${formatNum(state.kerf)}</div>
            </div>
            <div class="p-2 rounded-lg bg-slate-100 border border-slate-300">
              <div class="text-slate-600">${escapeHtml(t.printTrimLbl)} / ${escapeHtml(t.reusableThresholdLabel)}</div>
              <div class="${isXL ? 'text-lg' : 'text-base'} text-slate-950">${formatNum(state.edgeTrim)} / ≥${formatNum(state.reusableThreshold)}</div>
            </div>
          </div>
        </div>
      `;

      const sheetsHtml = result.sheets.length
        ? result.sheets
            .map((sheet, idx) => {
              const svgMarkup = buildSheetSvgMarkup(sheet, grossL, grossW, netL, netW, {
                interactive: false,
                showOffcuts,
                fontMultiplier,
              });
              const classified = classifySheetOffcuts(sheet.freeRects);
              const offcutBadgesHtml =
                showOffcuts && classified.reusable.length
                  ? `
                    <div class="mt-3 pt-2.5 border-t border-slate-300 flex flex-wrap items-center gap-2 ${isXL ? 'text-sm' : 'text-xs'} font-extrabold">
                      <span class="text-emerald-900">${escapeHtml(t.reusableOffcutsListTitle)}:</span>
                      ${classified.reusable
                        .slice(0, 8)
                        .map(
                          (r) =>
                            `<span class="px-2.5 py-1 rounded-lg bg-emerald-50 text-emerald-950 border border-emerald-500">${formatNum(r.l)} × ${formatNum(r.w)} ${state.unit}</span>`
                        )
                        .join('')}
                    </div>
                  `
                  : '';

              return `
                <section class="print-sheet-page ${idx > 0 ? 'print-sheet-break mt-6' : 'mb-6'} p-4 rounded-xl border-2 border-slate-800 bg-white">
                  <div class="flex flex-wrap items-center justify-between gap-2 mb-3 pb-2 border-b border-slate-300">
                    <div class="${isXL ? 'text-xl' : 'text-lg'} font-black text-slate-950">
                      ${escapeHtml(t.printSheetHeaderTitle)} — ${escapeHtml(t.printSheetNumber)} ${idx + 1} / ${result.sheets.length}
                    </div>
                    <div class="flex flex-wrap items-center gap-3 font-extrabold text-slate-800 ${isXL ? 'text-sm' : 'text-xs'}">
                      <span>${escapeHtml(t.printNetSizeLbl)}: ${formatNum(netL)} × ${formatNum(netW)} ${state.unit}</span>
                      <span>•</span>
                      <span>${sheet.placed.length} ${escapeHtml(t.piecesUnit)}</span>
                      <span>•</span>
                      <span>${escapeHtml(t.reusableOffcutsCardLabel)}: ${classified.reusable.length}</span>
                    </div>
                  </div>
                  <div class="w-full">
                    ${svgMarkup}
                  </div>
                  ${offcutBadgesHtml}
                </section>
              `;
            })
            .join('')
        : `<div class="py-8 text-center font-bold text-slate-600 ${isXL ? 'text-base' : 'text-sm'}">${escapeHtml(t.emptyPieces)}</div>`;

      const bandMap = new Map();
      (result.banding?.perPiece || []).forEach((b) => bandMap.set(b.id, b.meters));

      const summaryRowsHtml = state.pieces
        .map((p) => {
          const edgesText = getEdgeBandingList(p.edgeBanding).join(' • ') || t.edgePresetNone;
          const bandLen = (bandMap.get(p.id) || 0).toFixed(2);
          return `
            <tr class="border-b border-slate-300">
              <td class="py-2 px-2.5 font-extrabold text-slate-950">${escapeHtml(p.name)}</td>
              <td class="py-2 px-2.5 font-extrabold text-slate-900">${formatNum(p.length)} × ${formatNum(p.width)} ${state.unit}</td>
              <td class="py-2 px-2.5 font-black text-slate-950">${p.qty}</td>
              <td class="py-2 px-2.5 font-bold text-slate-800">${escapeHtml(p.grainLocked ? t.grainLockedBadge : t.grainFreeBadge)}</td>
              <td class="py-2 px-2.5 font-bold text-slate-800">${escapeHtml(edgesText)}</td>
              <td class="py-2 px-2.5 font-extrabold text-slate-950">${bandLen} m</td>
            </tr>
          `;
        })
        .join('');

      const summaryTableHtml = state.pieces.length
        ? `
          <section class="mt-6 pt-4 border-t-2 border-slate-900">
            <h2 class="${isXL ? 'text-xl' : 'text-lg'} font-black text-slate-950 mb-3">
              ${escapeHtml(t.printSummaryTitle)}
            </h2>
            <div class="overflow-x-auto">
              <table class="w-full text-start border-collapse ${isXL ? 'text-sm' : 'text-xs'}">
                <thead>
                  <tr class="bg-slate-200 text-slate-950 border-b-2 border-slate-800">
                    <th class="py-2 px-2.5 text-start font-black">${escapeHtml(t.printColPiece)}</th>
                    <th class="py-2 px-2.5 text-start font-black">${escapeHtml(t.printColDim)}</th>
                    <th class="py-2 px-2.5 text-start font-black">${escapeHtml(t.printColQty)}</th>
                    <th class="py-2 px-2.5 text-start font-black">${escapeHtml(t.printColGrain)}</th>
                    <th class="py-2 px-2.5 text-start font-black">${escapeHtml(t.printColEdges)}</th>
                    <th class="py-2 px-2.5 text-start font-black">${escapeHtml(t.printColBandLen)}</th>
                  </tr>
                </thead>
                <tbody>
                  ${summaryRowsHtml}
                </tbody>
              </table>
            </div>
          </section>
        `
        : '';

      container.innerHTML = `${headerMetaHtml}${sheetsHtml}${summaryTableHtml}`;
    }

    document.addEventListener('DOMContentLoaded', () => {
      applyTheme();
      applyUnitUI();
      applyLanguage();
      applyFormEdgeBandingToInputs();
      syncMoreOptionsUi();
      renderAll();
    });
  </script>
</body>
</html>