<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GHẾ NÓNG: Đế Chế Bóng Đêm — CEO Tycoon & Drama</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Playfair Display -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            serif: ['Playfair Display', 'serif'],
          },
          colors: {
            obsidian: '#090b10',
            slateDark: '#11151f',
            slateCard: '#171c29',
            gold: {
              300: '#f3d999',
              400: '#e5be67',
              500: '#d4a23e',
              600: '#b38225',
            },
          },
        },
      },
    };
  </script>

  <style>
    body {
      background: #07090e;
      color: #e2e8f0;
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    /* Nền đồ họa nghệ thuật: Thành phố đêm + Bokeh vàng + Lưới tài chính */
    .luxury-backdrop {
      position: fixed;
      inset: 0;
      z-index: -2;
      pointer-events: none;
      background:
        radial-gradient(ellipse at 18% 12%, rgba(212, 162, 62, 0.14) 0%, transparent 45%),
        radial-gradient(ellipse at 85% 20%, rgba(56, 189, 248, 0.08) 0%, transparent 42%),
        radial-gradient(ellipse at 50% 90%, rgba(16, 185, 129, 0.06) 0%, transparent 50%),
        linear-gradient(180deg, #0b101b 0%, #07090e 58%, #040508 100%);
      overflow: hidden;
    }

    .luxury-grid-overlay {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background-image:
        linear-gradient(rgba(212, 162, 62, 0.04) 1px, transparent 1px),
        linear-gradient(90deg, rgba(212, 162, 62, 0.04) 1px, transparent 1px);
      background-size: 48px 48px;
      mask-image: radial-gradient(circle at center, rgba(0,0,0,0.65) 0%, transparent 80%);
    }

    /* Hạt ánh sáng bokeh bay lơ lửng */
    @keyframes floatBokeh {
      0% { transform: translateY(0) translateX(0) scale(1); opacity: 0.25; }
      50% { transform: translateY(-28px) translateX(14px) scale(1.15); opacity: 0.65; }
      100% { transform: translateY(0) translateX(0) scale(1); opacity: 0.25; }
    }
    .bokeh-orb {
      position: absolute;
      border-radius: 9999px;
      filter: blur(2px);
      animation: floatBokeh 9s ease-in-out infinite;
    }

    /* Thanh cuộn tinh tế */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0d111a;
    }
    ::-webkit-scrollbar-thumb {
      background: #2d3748;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #d4a23e;
    }

    /* Hiệu ứng viền vàng glassmorphism sang trọng */
    .luxury-border {
      border: 1px solid rgba(212, 162, 62, 0.28);
      background: linear-gradient(160deg, rgba(23, 28, 41, 0.88) 0%, rgba(12, 16, 26, 0.92) 100%);
      backdrop-filter: blur(14px);
      box-shadow:
        0 18px 40px -14px rgba(0, 0, 0, 0.8),
        inset 0 1px 0 rgba(243, 217, 153, 0.14);
    }

    .luxury-btn {
      background: linear-gradient(135deg, #f3d999 0%, #d4a23e 45%, #b38225 100%);
      color: #090b10;
      font-weight: 800;
      transition: all 0.22s ease;
      box-shadow: 0 6px 22px rgba(212, 162, 62, 0.34), inset 0 1px 0 rgba(255,255,255,0.45);
    }
    .luxury-btn:hover:not(:disabled) {
      filter: brightness(1.08);
      transform: translateY(-2px);
      box-shadow: 0 10px 28px rgba(212, 162, 62, 0.5);
    }
    .luxury-btn:active:not(:disabled) {
      transform: translateY(0);
    }
    .luxury-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    /* Khung chân dung Visual Novel cao cấp */
    .vn-portrait-frame {
      position: relative;
      border-radius: 1.25rem;
      overflow: hidden;
      border: 1px solid rgba(243, 217, 153, 0.45);
      box-shadow:
        0 14px 36px rgba(0, 0, 0, 0.75),
        0 0 24px rgba(212, 162, 62, 0.18),
        inset 0 0 0 1px rgba(255, 255, 255, 0.08);
      background: linear-gradient(180deg, #1b2234 0%, #090b10 100%);
    }
    .vn-portrait-frame::after {
      content: '';
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: linear-gradient(180deg, transparent 58%, rgba(7, 9, 14, 0.92) 100%);
    }

    /* Animation chuyển cảnh */
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(14px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-panel {
      animation: fadeSlideUp 0.38s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 16px rgba(212, 162, 62, 0.25); }
      50% { box-shadow: 0 0 28px rgba(212, 162, 62, 0.5); }
    }
    .glow-gold {
      animation: pulseGlow 3.2s ease-in-out infinite;
    }

    /* Hiệu ứng floating toast thông báo chỉ số */
    @keyframes floatToast {
      0% {
        opacity: 0;
        transform: translateY(16px) scale(0.95);
      }
      15% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
      85% {
        opacity: 1;
        transform: translateY(-6px) scale(1);
      }
      100% {
        opacity: 0;
        transform: translateY(-20px) scale(0.96);
      }
    }
    .toast-item {
      animation: floatToast 2.8s ease forwards;
    }

    /* Biểu đồ tròn cổ phần CSS */
    .share-donut {
      width: 152px;
      height: 152px;
      border-radius: 50%;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 28px rgba(0, 0, 0, 0.7), inset 0 0 0 1px rgba(255,255,255,0.08);
    }
    .share-donut::after {
      content: '';
      width: 104px;
      height: 104px;
      border-radius: 50%;
      background: #121724;
      position: absolute;
      border: 1px solid rgba(212, 162, 62, 0.22);
    }
    .share-donut-center {
      position: relative;
      z-index: 1;
      text-align: center;
    }
  </style>
</head>
<body class="font-sans antialiased selection:bg-gold-500 selection:text-obsidian">

  <!-- Nền đồ họa Thành phố đêm SVG & Bokeh -->
  <div class="luxury-backdrop" aria-hidden="true">
    <div class="bokeh-orb w-3 h-3 bg-gold-300/40" style="left:12%; top:24%; animation-delay:0s;"></div>
    <div class="bokeh-orb w-2 h-2 bg-amber-400/35" style="left:28%; top:62%; animation-delay:1.8s;"></div>
    <div class="bokeh-orb w-4 h-4 bg-gold-400/20" style="left:72%; top:18%; animation-delay:0.9s;"></div>
    <div class="bokeh-orb w-2.5 h-2.5 bg-sky-300/30" style="left:86%; top:52%; animation-delay:2.6s;"></div>
    <div class="bokeh-orb w-3 h-3 bg-emerald-300/25" style="left:52%; top:76%; animation-delay:3.4s;"></div>

    <!-- Silhouette Skyscraper thành phố đêm -->
    <svg class="absolute bottom-0 left-0 right-0 w-full h-56 opacity-25" viewBox="0 0 1440 260" preserveAspectRatio="none" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M0 260V150H58V110H98V260H0Z" fill="#0d1322"/>
      <path d="M88 260V85H136V42H164V85H190V260H88Z" fill="#11192b"/>
      <path d="M180 260V135H245V102H292V260H180Z" fill="#0c1220"/>
      <path d="M280 260V70H342V22H362V70H392V260H280Z" fill="#131c30"/>
      <path d="M385 260V128H465V260H385Z" fill="#0d1322"/>
      <path d="M452 260V92H515V55H562V260H452Z" fill="#101829"/>
      <path d="M555 260V140H650V260H555Z" fill="#0c1220"/>
      <path d="M635 260V60H690V14H718V60H760V260H635Z" fill="#141e33"/>
      <path d="M750 260V115H845V260H750Z" fill="#0d1322"/>
      <path d="M830 260V78H895V40H935V78H975V260H830Z" fill="#11192b"/>
      <path d="M965 260V130H1075V260H965Z" fill="#0c1220"/>
      <path d="M1060 260V65H1118V28H1155V65H1210V260H1060Z" fill="#131c30"/>
      <path d="M1200 260V118H1310V260H1200Z" fill="#0f1626"/>
      <path d="M1295 260V82H1368V52H1440V260H1295Z" fill="#11192b"/>
      <!-- Ánh đèn cửa sổ tòa nhà -->
      <rect x="108" y="102" width="6" height="6" fill="#f3d999" fill-opacity="0.45"/>
      <rect x="122" y="122" width="6" height="6" fill="#f3d999" fill-opacity="0.35"/>
      <rect x="304" y="88" width="7" height="7" fill="#f3d999" fill-opacity="0.5"/>
      <rect x="322" y="114" width="7" height="7" fill="#38bdf8" fill-opacity="0.35"/>
      <rect x="658" y="78" width="8" height="8" fill="#f3d999" fill-opacity="0.55"/>
      <rect x="680" y="102" width="8" height="8" fill="#f3d999" fill-opacity="0.35"/>
      <rect x="855" y="96" width="6" height="6" fill="#f3d999" fill-opacity="0.4"/>
      <rect x="1084" y="84" width="7" height="7" fill="#f3d999" fill-opacity="0.45"/>
      <rect x="1102" y="112" width="7" height="7" fill="#38bdf8" fill-opacity="0.3"/>
      <rect x="1320" y="104" width="6" height="6" fill="#f3d999" fill-opacity="0.4"/>
    </svg>
  </div>
  <div class="luxury-grid-overlay" aria-hidden="true"></div>

  <!-- Container thông báo nổi thay đổi chỉ số -->
  <div id="toast-container" class="fixed top-20 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs w-full"></div>

  <!-- Màn hình Bắt đầu (Intro Overlay) -->
  <div id="intro-modal" class="fixed inset-0 z-40 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md overflow-y-auto">
    <div class="max-w-3xl w-full luxury-border rounded-3xl p-6 sm:p-9 text-center animate-panel relative overflow-hidden my-auto">
      <div class="absolute -top-24 -right-24 w-72 h-72 bg-gold-500/15 rounded-full blur-3xl pointer-events-none"></div>
      <div class="absolute -bottom-24 -left-24 w-72 h-72 bg-sky-500/10 rounded-full blur-3xl pointer-events-none"></div>

      <p class="text-xs sm:text-sm uppercase tracking-[0.35em] text-gold-400 font-semibold mb-2">
        Visual Novel • CEO Tycoon &amp; Corporate Drama
      </p>
      <h1 class="font-serif text-4xl sm:text-5xl font-bold text-white tracking-tight mb-1">
        GHẾ NÓNG
      </h1>
      <p class="text-lg sm:text-xl text-gold-300 font-serif italic mb-5">
        Đế Chế Bóng Đêm
      </p>

      <!-- Dải chân dung 4 nhân vật chính ngay màn hình giới thiệu -->
      <div class="grid grid-cols-4 gap-2.5 sm:gap-3 mb-6">
        <div class="vn-portrait-frame aspect-[3/4] group">
          <img src="3fe5fbf6.png" alt="Minh Khôi" class="w-full h-full object-cover object-top transition duration-500 group-hover:scale-105" onerror="handleImgFallback(this, 'MK', '#f59e0b')" />
          <div class="absolute bottom-1.5 left-1.5 right-1.5 z-10 text-left">
            <div class="text-[11px] sm:text-xs font-bold text-white leading-tight truncate">Minh Khôi</div>
            <div class="text-[9px] sm:text-[10px] text-gold-300 truncate">Chú ruột • 18%</div>
          </div>
        </div>
        <div class="vn-portrait-frame aspect-[3/4] group">
          <img src="1b6bf71f.png" alt="Lan Anh" class="w-full h-full object-cover object-top transition duration-500 group-hover:scale-105" onerror="handleImgFallback(this, 'LA', '#a855f7')" />
          <div class="absolute bottom-1.5 left-1.5 right-1.5 z-10 text-left">
            <div class="text-[11px] sm:text-xs font-bold text-white leading-tight truncate">Lan Anh</div>
            <div class="text-[9px] sm:text-[10px] text-purple-300 truncate">Thư ký trưởng</div>
          </div>
        </div>
        <div class="vn-portrait-frame aspect-[3/4] group">
          <img src="10317ca7.png" alt="Trần Hạo" class="w-full h-full object-cover object-top transition duration-500 group-hover:scale-105" onerror="handleImgFallback(this, 'TH', '#3b82f6')" />
          <div class="absolute bottom-1.5 left-1.5 right-1.5 z-10 text-left">
            <div class="text-[11px] sm:text-xs font-bold text-white leading-tight truncate">Trần Hạo</div>
            <div class="text-[9px] sm:text-[10px] text-sky-300 truncate">CFO • 5%</div>
          </div>
        </div>
        <div class="vn-portrait-frame aspect-[3/4] group">
          <img src="2b8c6828.png" alt="Hạ Vy" class="w-full h-full object-cover object-top transition duration-500 group-hover:scale-105" onerror="handleImgFallback(this, 'HV', '#14b8a6')" />
          <div class="absolute bottom-1.5 left-1.5 right-1.5 z-10 text-left">
            <div class="text-[11px] sm:text-xs font-bold text-white leading-tight truncate">Hạ Vy</div>
            <div class="text-[9px] sm:text-[10px] text-teal-300 truncate">Phóng viên • 10%</div>
          </div>
        </div>
      </div>

      <div class="text-sm text-slate-300 leading-relaxed space-y-2 text-left bg-obsidian/65 border border-slate-800 rounded-2xl p-4 sm:p-5 mb-6">
        <p>
          Cha bạn đột ngột nhập viện, để lại tập đoàn <strong class="text-gold-300">Vạn Thịnh Phát</strong> đang chao đảo giữa nợ xấu và những kẻ săn mồi trong Hội đồng quản trị.
        </p>
        <p>
          Bạn có đúng <strong class="text-white">12 tuần (1 quý)</strong> để sống sót, điều hành dòng tiền, thu thập <strong class="text-indigo-300">Tình báo (Intel)</strong> và giành ít nhất <strong class="text-emerald-400">51% cổ phần ủng hộ</strong> trước cuộc bỏ phiếu tín nhiệm định mệnh.
        </p>
      </div>

      <button id="start-game-btn" class="luxury-btn glow-gold px-10 py-4 rounded-2xl text-base tracking-wide w-full sm:w-auto">
        TIẾP QUẢN TẬP ĐOÀN
      </button>
    </div>
  </div>

  <!-- Khung chính của ứng dụng -->
  <div class="max-w-7xl mx-auto px-3 sm:px-6 py-4 flex flex-col gap-4">

    <!-- HEADER DASHBOARD -->
    <header class="bg-slateCard/90 backdrop-blur-md luxury-border rounded-2xl p-3 sm:p-4 sticky top-2 z-30">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-3 pb-3 border-b border-slate-800/80">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-gold-400 to-gold-600 flex items-center justify-center text-obsidian font-serif font-extrabold text-xl shadow-lg">
            G
          </div>
          <div>
            <h1 class="font-serif text-lg sm:text-xl font-bold text-white leading-tight">
              GHẾ NÓNG <span class="text-gold-400 hidden sm:inline">• Đế Chế Bóng Đêm</span>
            </h1>
            <div class="flex items-center gap-2 text-xs text-slate-400">
              <span id="ui-week" class="text-gold-300 font-semibold">Tuần 1 / 12</span>
              <span>•</span>
              <span id="ui-phase-badge" class="px-2 py-0.5 rounded-full bg-gold-500/15 text-gold-300 border border-gold-500/30 font-medium">
                Sáng Thứ 2
              </span>
              <span>•</span>
              <span>Cổ phiếu: <strong id="ui-stock" class="text-emerald-400">42.5k</strong></span>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <!-- Nút Intel Badge -->
          <div class="flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-indigo-950/70 border border-indigo-500/30 text-indigo-200 text-xs font-semibold" title="Bằng chứng ẩn dùng trong đàm phán">
            <span>🕵️</span>
            <span>Intel: <strong id="ui-intel" class="text-white">0</strong></span>
          </div>
          <!-- Nút bật/tắt âm thanh -->
          <button id="audio-toggle-btn" class="px-3 py-1.5 rounded-xl bg-slate-800/80 hover:bg-slate-700 border border-slate-700 text-xs font-medium text-slate-200 transition flex items-center gap-1.5">
            <span id="audio-icon">🔊</span>
            <span class="hidden sm:inline" id="audio-label">Âm thanh</span>
          </button>
          <!-- Nút chơi lại nhanh -->
          <button id="quick-restart-btn" class="px-3 py-1.5 rounded-xl bg-slate-800/80 hover:bg-rose-900/60 border border-slate-700 hover:border-rose-500/50 text-xs font-medium text-slate-300 hover:text-rose-200 transition">
            ↺ Làm lại
          </button>
        </div>
      </div>

      <!-- 4 Chỉ số cốt lõi có thanh tiến trình -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-3">
        <!-- Tiền mặt -->
        <div class="bg-obsidian/60 border border-slate-800/90 rounded-xl p-2.5">
          <div class="flex justify-between items-center text-xs mb-1">
            <span class="text-slate-400 font-medium">💰 Tiền mặt</span>
            <span id="ui-cash" class="font-bold text-gold-300">120 tỷ</span>
          </div>
          <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
            <div id="bar-cash" class="h-full bg-gradient-to-r from-gold-600 to-gold-300 rounded-full transition-all duration-500" style="width: 48%"></div>
          </div>
        </div>

        <!-- Cổ phần ủng hộ -->
        <div class="bg-obsidian/60 border border-slate-800/90 rounded-xl p-2.5">
          <div class="flex justify-between items-center text-xs mb-1">
            <span class="text-slate-400 font-medium">📈 Cổ phần ủng hộ</span>
            <span class="font-bold text-emerald-400"><span id="ui-shares">32</span>% <span class="text-[10px] text-slate-500">/ 51%</span></span>
          </div>
          <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden relative">
            <div class="absolute top-0 bottom-0 left-[51%] w-0.5 bg-white/70 z-10" title="Mốc 51%"></div>
            <div id="bar-shares" class="h-full bg-gradient-to-r from-emerald-600 to-emerald-400 rounded-full transition-all duration-500" style="width: 32%"></div>
          </div>
        </div>

        <!-- Uy tín -->
        <div class="bg-obsidian/60 border border-slate-800/90 rounded-xl p-2.5">
          <div class="flex justify-between items-center text-xs mb-1">
            <span class="text-slate-400 font-medium">🛡️ Uy tín</span>
            <span id="ui-brand" class="font-bold text-sky-400">65%</span>
          </div>
          <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
            <div id="bar-brand" class="h-full bg-gradient-to-r from-sky-600 to-sky-400 rounded-full transition-all duration-500" style="width: 65%"></div>
          </div>
        </div>

        <!-- Áp lực / Căng thẳng -->
        <div class="bg-obsidian/60 border border-slate-800/90 rounded-xl p-2.5">
          <div class="flex justify-between items-center text-xs mb-1">
            <span class="text-slate-400 font-medium">🔥 Áp lực (Stress)</span>
            <span id="ui-stress" class="font-bold text-rose-400">25%</span>
          </div>
          <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
            <div id="bar-stress" class="h-full bg-gradient-to-r from-amber-500 via-orange-500 to-rose-600 rounded-full transition-all duration-500" style="width: 25%"></div>
          </div>
        </div>
      </div>
    </header>

    <!-- LAYOUT CHÍNH: 2 CỘT (Trái: Gameplay chính / Phải: Cổ phần, Phe cánh, Nhật ký) -->
    <main class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">

      <!-- CỘT TRÁI (8/12): Khu vực chơi theo 3 Pha -->
      <section class="lg:col-span-8 flex flex-col gap-4">
        <div id="phase-container" class="bg-slateCard luxury-border rounded-3xl p-4 sm:p-6 min-h-[460px] flex flex-col justify-between">
          <!-- Nội dung động render bởi JS -->
        </div>
      </section>

      <!-- CỘT PHẢI (4/12): Phe cánh, Biểu đồ cổ phần & Nhật ký -->
      <aside class="lg:col-span-4 flex flex-col gap-4">

        <!-- 3 Nhóm Lòng trung thành (Phe cánh) -->
        <div class="bg-slateCard luxury-border rounded-2xl p-4">
          <h2 class="text-xs uppercase tracking-widest text-gold-400 font-bold mb-3 flex items-center justify-between">
            <span>Lòng trung thành (Phe cánh)</span>
            <span id="ui-avg-loyalty" class="text-slate-400 font-normal">TB: --%</span>
          </h2>
          <div class="space-y-2.5 text-xs">
            <div>
              <div class="flex justify-between mb-1">
                <span class="text-slate-300">👥 Nhân sự nội bộ</span>
                <span id="ui-loy-staff" class="font-semibold text-teal-300">60%</span>
              </div>
              <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                <div id="bar-loy-staff" class="h-full bg-teal-400 transition-all duration-500" style="width: 60%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between mb-1">
                <span class="text-slate-300">🏛️ Hội đồng quản trị (HĐQT)</span>
                <span id="ui-loy-board" class="font-semibold text-gold-300">45%</span>
              </div>
              <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                <div id="bar-loy-board" class="h-full bg-gold-400 transition-all duration-500" style="width: 45%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between mb-1">
                <span class="text-slate-300">📰 Truyền thông &amp; Công luận</span>
                <span id="ui-loy-media" class="font-semibold text-violet-300">55%</span>
              </div>
              <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
                <div id="bar-loy-media" class="h-full bg-violet-400 transition-all duration-500" style="width: 55%"></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Biểu đồ & Danh sách Cổ phần 100% -->
        <div class="bg-slateCard luxury-border rounded-2xl p-4">
          <h2 class="text-xs uppercase tracking-widest text-gold-400 font-bold mb-3">
            Cơ cấu Cổ phần (100%)
          </h2>

          <div class="flex items-center justify-center mb-4">
            <div id="share-donut" class="share-donut">
              <div class="share-donut-center">
                <div id="donut-shares-text" class="text-2xl font-extrabold text-emerald-400">32%</div>
                <div class="text-[10px] text-slate-400 uppercase tracking-wider">Phe bạn</div>
              </div>
            </div>
          </div>

          <div id="characters-list" class="space-y-2">
            <!-- Render bằng JS -->
          </div>
        </div>

        <!-- Nhật ký sự kiện (Event Log) -->
        <div class="bg-slateCard luxury-border rounded-2xl p-4">
          <div class="flex items-center justify-between mb-2">
            <h2 class="text-xs uppercase tracking-widest text-gold-400 font-bold">
              Nhật ký sự kiện
            </h2>
            <span class="text-[10px] text-slate-500">Mới nhất ở trên</span>
          </div>
          <div id="event-log" class="space-y-1.5 max-h-48 overflow-y-auto pr-1 text-xs">
            <!-- Render bằng JS -->
          </div>
        </div>

      </aside>
    </main>
  </div>

  <!-- MODAL KẾT THÚC GAME (Multiple Endings) -->
  <div id="ending-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/90 backdrop-blur-md">
    <div class="max-w-xl w-full bg-slateCard luxury-border rounded-3xl p-6 sm:p-8 text-center animate-panel">
      <div id="ending-icon" class="text-5xl mb-3">👑</div>
      <p class="text-xs uppercase tracking-[0.3em] text-gold-400 font-semibold mb-1">Hồi kết sau 1 quý</p>
      <h2 id="ending-title" class="font-serif text-3xl font-bold text-white mb-3">Kết cục</h2>
      <p id="ending-desc" class="text-sm sm:text-base text-slate-300 leading-relaxed mb-6 bg-obsidian/60 border border-slate-800 rounded-2xl p-4">
        Mô tả kết cục
      </p>

      <div id="ending-stats" class="grid grid-cols-2 sm:grid-cols-4 gap-2 mb-6 text-xs">
        <!-- Render stats tổng kết -->
      </div>

      <button id="ending-restart-btn" class="luxury-btn px-8 py-3.5 rounded-2xl text-sm tracking-wide w-full sm:w-auto">
        ↺ CHƠI LẠI TỪ TUẦN 1
      </button>
    </div>
  </div>

  <!-- JAVASCRIPT GAME ENGINE -->
  <script>
    /* =====================================================================
       1. ÂM THANH GIẢ LẬP BẰNG WEB AUDIO API (Không cần file ngoài)
       ===================================================================== */
    const SoundFX = {
      enabled: true,
      ctx: null,
      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      },
      playTone(freq, type = 'sine', duration = 0.12, gainVal = 0.08, slideTo = null) {
        if (!this.enabled) return;
        try {
          this.init();
          if (!this.ctx) return;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
          if (slideTo) {
            osc.frequency.exponentialRampToValueAtTime(slideTo, this.ctx.currentTime + duration);
          }
          gain.gain.setValueAtTime(gainVal, this.ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start();
          osc.stop(this.ctx.currentTime + duration);
        } catch (e) {
          // Bỏ qua lỗi audio nếu trình duyệt chặn
        }
      },
      click() { this.playTone(520, 'triangle', 0.07, 0.06, 620); },
      good() { this.playTone(523.25, 'sine', 0.14, 0.08, 783.99); },
      bad() { this.playTone(220, 'sawtooth', 0.18, 0.05, 140); },
      intel() { this.playTone(660, 'sine', 0.1, 0.06, 990); },
      phase() { this.playTone(392, 'triangle', 0.2, 0.07, 523.25); },
      win() {
        this.playTone(523.25, 'triangle', 0.18, 0.08);
        setTimeout(() => this.playTone(659.25, 'triangle', 0.18, 0.08), 140);
        setTimeout(() => this.playTone(783.99, 'triangle', 0.35, 0.1), 280);
      }
    };

    /* =====================================================================
       2. DỮ LIỆU TIN NÓNG, HÀNH ĐỘNG, SỰ KIỆN DRAMA (12+) & ĐÀM PHÁN 1v1
       ===================================================================== */
    const NEWS_POOL = [
      { title: "Ngân hàng trung ương siết tín dụng bất động sản", text: "Chi phí vốn vay tăng nhẹ trong quý này, các cổ đông đang để mắt sát sao đến dòng tiền của Vạn Thịnh Phát.", impact: { stock: -1.5, brand: 0 }, label: "Vĩ mô" },
      { title: "Tin đồn quỹ ngoại muốn mua lại công ty con", text: "Một tờ báo tài chính úp mở việc chú ruột Minh Khôi đang ăn tối cùng đại diện quỹ đầu tư ngoại quốc.", impact: { stock: 2.0, board: -3 }, label: "Tin đồn" },
      { title: "Đối thủ lớn dính lùm xùm giao hàng chậm", text: "Thị phần bán lẻ đang mở ra cơ hội vàng cho những doanh nghiệp có Uy tín cao.", impact: { brand: 3, stock: 1.5 }, label: "Cơ hội" },
      { title: "Làn sóng nhân sự cấp cao nhảy việc", text: "Nhiều tập đoàn tung gói thưởng khủng để săn người. Bạn cần chú ý Lòng trung thành nội bộ.", impact: { staff: -3 }, label: "Nhân sự" },
      { title: "Cổ phiếu ngành công nghệ tăng nóng", text: "Nhà đầu tư kỳ vọng vào các dự án R&D và chuyển đổi số trong năm nay.", impact: { stock: 2.5 }, label: "Thị trường" },
      { title: "Cơ quan thuế mở đợt rà soát chuyên đề", text: "Các hồ sơ tài chính cũ có thể bị soi kỹ. Vai trò của CFO Trần Hạo trở nên cực kỳ nhạy cảm.", impact: { stress: 4 }, label: "Pháp lý" },
      { title: "Phóng viên Hạ Vy đăng bài phỏng vấn gây bão", text: "Công luận đang quan tâm đến thế hệ lãnh đạo trẻ kế nhiệm tập đoàn gia tộc.", impact: { media: 3, brand: 2 }, label: "Truyền thông" },
      { title: "Giá nguyên vật liệu đầu vào giảm 8%", text: "Biên lợi nhuận tuần này dự kiến cải thiện nếu chuỗi cung ứng vận hành ổn định.", impact: { cash: 6 }, label: "Chuỗi cung ứng" },
      { title: "Diễn đàn doanh nhân trẻ gửi thư mời", text: "Sự hiện diện của tổng tài trên mặt báo có thể củng cố hình ảnh với giới đầu tư nhỏ lẻ.", impact: { brand: 2, media: 2 }, label: "PR" },
      { title: "Xuất hiện tài khoản ẩn danh tung tin thất thiệt", text: "Một số bài viết bôi nhọ lãnh đạo xuất hiện trên mạng xã hội từ đêm qua.", impact: { brand: -3, media: -4 }, label: "Khủng hoảng" },
      { title: "Khối ngoại quay lại mua ròng trên sàn", text: "Thanh khoản tăng giúp cổ phiếu dễ phục hồi nhưng giá gom cổ phần cũng đắt hơn.", impact: { stock: 3.0 }, label: "Chứng khoán" },
      { title: "Hội đồng quản trị yêu cầu báo cáo tiến độ gấp", text: "Áp lực từ cuộc bỏ phiếu tín nhiệm tuần 12 đang nóng lên từng ngày.", impact: { stress: 5, board: -2 }, label: "Nội bộ" }
    ];

    const ACTIONS = [
      {
        id: "expand",
        icon: "🚀",
        name: "Mở rộng / R&D",
        costText: "-25 tỷ",
        desc: "Tăng doanh thu tuần (+8 tỷ/tuần) & đẩy giá cổ phiếu.",
        canRun: (s) => s.cash >= 25,
        effectDesc: "+8 tỷ/tuần • +3.5k cổ phiếu • +6% Áp lực"
      },
      {
        id: "pr",
        icon: "📣",
        name: "Chiến dịch PR / Dập phốt",
        costText: "-18 tỷ",
        desc: "Củng cố thương hiệu, xoay chuyển dư luận báo chí.",
        canRun: (s) => s.cash >= 18,
        effectDesc: "+10% Uy tín • +12% Truyền thông"
      },
      {
        id: "intel",
        icon: "🕵️",
        name: "Điều tra tình báo",
        costText: "-12 tỷ",
        desc: "Thu thập bằng chứng mật (Intel) để thắng đàm phán 1v1.",
        canRun: (s) => s.cash >= 12,
        effectDesc: "+1 Intel • +5% Áp lực"
      },
      {
        id: "meet",
        icon: "🥂",
        name: "Gặp gỡ riêng / Tặng thưởng",
        costText: "-15 tỷ",
        desc: "Xây dựng phe cánh nội bộ & xoa dịu HĐQT.",
        canRun: (s) => s.cash >= 15,
        effectDesc: "+10% Nhân sự • +8% HĐQT • -5% Áp lực"
      },
      {
        id: "buyShares",
        icon: "🏦",
        name: "Gom cổ phiếu trên sàn",
        costText: "-35 tỷ",
        desc: "Mua trực tiếp quyền biểu quyết trên thị trường.",
        canRun: (s) => s.cash >= 35,
        effectDesc: "+5% Cổ phần ủng hộ • +3k cổ phiếu"
      },
      {
        id: "rest",
        icon: "🧘",
        name: "Nghỉ ngơi / Giải tỏa",
        costText: "Miễn phí",
        desc: "Tạm rời khỏi bàn làm việc để lấy lại sự tỉnh táo.",
        canRun: () => true,
        effectDesc: "-24% Áp lực • +3% Uy tín cá nhân"
      }
    ];

    const DRAMA_EVENTS = [
      {
        id: "khoi_sell",
        charId: "khoi",
        speaker: "Minh Khôi",
        role: "Chú ruột • 18% cổ phần",
        avatar: "3fe5fbf6.png",
        initials: "MK",
        accent: "#f59e0b",
        title: "Bữa tối với Chú ruột",
        text: "“Cháu còn trẻ, áp lực nợ nần quá lớn. Hãy ký bán mảng bất động sản nghỉ dưỡng cho quỹ ngoại đi, chú sẽ ủng hộ cháu ngồi ghế Chủ tịch.”",
        choices: [
          {
            label: "Từ chối thẳng thừng và công khai chiến lược giữ lại",
            sub: "+5% Uy tín, +4% Cổ phần (từ cổ đông nhỏ), -10% HĐQT, +8% Áp lực",
            fx: { brand: 5, shares: 4, board: -10, stress: 8, charRel: { khoi: -12 } },
            log: "Từ chối đề nghị bán công ty con của chú Minh Khôi."
          },
          {
            label: "Bán một phần cổ phần lẻ của công ty con để lấy tiền mặt",
            sub: "+45 tỷ Tiền mặt, -6% Uy tín, +8% HĐQT",
            fx: { cash: 45, brand: -6, board: 8, charRel: { khoi: 10 } },
            log: "Nhượng bộ một phần với Minh Khôi để bơm 45 tỷ tiền mặt."
          },
          {
            label: "Dùng Intel chất vấn về khoản hoa hồng ẩn của chú ấy",
            requireIntel: 1,
            sub: "Tốn 1 Intel • +7% Cổ phần, +15% HĐQT, -5% Áp lực",
            fx: { intel: -1, shares: 7, board: 15, stress: -5, charRel: { khoi: 18 } },
            log: "Tung bằng chứng mật khiến Minh Khôi phải quy phục."
          }
        ]
      },
      {
        id: "lan_anh_secret",
        charId: "lananh",
        speaker: "Lan Anh",
        role: "Thư ký trưởng • Nắm Intel",
        avatar: "1b6bf71f.png",
        initials: "LA",
        accent: "#a855f7",
        title: "Chiếc USB dưới bàn làm việc",
        text: "Lan Anh phát hiện ai đó trong phòng Tài chính đã sao chép danh sách khách hàng VIP vào lúc 1 giờ sáng. Cô ấy hỏi bạn nên xử lý thế nào?",
        choices: [
          {
            label: "Phong tỏa ngay và thưởng nóng cho Lan Anh",
            sub: "-10 tỷ, +1 Intel, +12% Nhân sự, +4% Uy tín",
            fx: { cash: -10, intel: 1, staff: 12, brand: 4, charRel: { lananh: 15 } },
            log: "Thưởng nóng Lan Anh và thu giữ được bằng chứng rò rỉ."
          },
          {
            label: "Âm thầm cài dữ liệu giả để bẫy kẻ phản bội",
            sub: "+1 Intel, +10% Áp lực, +5% Cổ phần",
            fx: { intel: 1, stress: 10, shares: 5, charRel: { lananh: 5 } },
            log: "Dùng mưu kế bẫy kẻ rò rỉ thông tin trong nội bộ."
          }
        ]
      },
      {
        id: "tran_hao_debt",
        charId: "tranhao",
        speaker: "Trần Hạo",
        role: "Giám đốc Tài chính • 5% cổ phần",
        avatar: "10317ca7.png",
        initials: "TH",
        accent: "#3b82f6",
        title: "Lỗ hổng 20 tỷ trong báo cáo quý",
        text: "CFO Trần Hạo đổ mồ hôi hột: anh ta lỡ dùng một khoản thanh khoản ngắn hạn đầu tư trái phiếu rủi ro và đang bị kẹt vốn.",
        choices: [
          {
            label: "Bơm tiền cứu lỗ nhưng buộc anh ta chuyển giao quyền biểu quyết",
            sub: "-20 tỷ, +5% Cổ phần, +10% Nhân sự, -5% Áp lực",
            fx: { cash: -20, shares: 5, staff: 10, stress: -5, charRel: { tranhao: 15 } },
            log: "Cứu CFO Trần Hạo và thu về 5% cổ phần ủng hộ."
          },
          {
            label: "Kỷ luật công khai, báo cáo lên HĐQT",
            sub: "+10% Uy tín, +8% Truyền thông, -12% Nhân sự, +10% Áp lực",
            fx: { brand: 10, media: 8, staff: -12, stress: 10, charRel: { tranhao: -25 } },
            log: "Công khai sai phạm của CFO để bảo vệ uy tín tập đoàn."
          }
        ]
      },
      {
        id: "ha_vy_interview",
        charId: "havy",
        speaker: "Hạ Vy",
        role: "Phóng viên / Nhà đầu tư • 10% cổ phần",
        avatar: "2b8c6828.png",
        initials: "HV",
        accent: "#14b8a6",
        title: "Cuộc phỏng vấn độc quyền",
        text: "Hạ Vy đề nghị một bài viết trang nhất: “Tôi không nhận tiền PR. Tôi chỉ muốn biết bạn sẽ minh bạch thế nào với các dự án cũ của tập đoàn.”",
        choices: [
          {
            label: "Mở toàn bộ sổ sách minh bạch trước ống kính",
            sub: "+12% Uy tín, +15% Truyền thông, +5% Cổ phần, +6% Áp lực",
            fx: { brand: 12, media: 15, shares: 5, stress: 6, charRel: { havy: 20 } },
            log: "Minh bạch hóa sổ sách trước Hạ Vy, ghi điểm tuyệt đối."
          },
          {
            label: "Trả lời khéo léo, né tránh câu hỏi nhạy cảm",
            sub: "+3% Uy tín, -5% Truyền thông, -5% Áp lực",
            fx: { brand: 3, media: -5, stress: -5, charRel: { havy: -8 } },
            log: "Trả lời an toàn với Hạ Vy để giữ sự ổn định."
          }
        ]
      },
      {
        id: "rival_poach",
        charId: "lananh",
        speaker: "Đối thủ cạnh tranh",
        role: "Tập đoàn Thiên Long",
        avatar: "1b6bf71f.png",
        initials: "TL",
        accent: "#ef4444",
        title: "Chiến dịch săn nhân tài",
        text: "Lan Anh báo khẩn: đối thủ vừa gửi thư mời với mức lương gấp rưỡi cho toàn bộ đội ngũ kỹ sư chủ chốt của bạn ngay trước khi ra mắt sản phẩm mới.",
        choices: [
          {
            label: "Tăng lương & phát hành thưởng giữ chân người tài",
            sub: "-22 tỷ, +15% Nhân sự, +4k Giá cổ phiếu",
            fx: { cash: -22, staff: 15, stock: 4 },
            log: "Giữ chân thành công đội ngũ kỹ sư chủ chốt."
          },
          {
            label: "Đàm phán giữ người bằng tầm nhìn, cắt bỏ người dao động",
            sub: "+5% Uy tín, -10% Nhân sự, +8% Áp lực",
            fx: { brand: 5, staff: -10, stress: 8 },
            log: "Tái cấu trúc mạnh tay khi đối thủ săn người."
          }
        ]
      },
      {
        id: "tax_audit",
        charId: "tranhao",
        speaker: "Đoàn Kiểm toán",
        role: "Cơ quan Thanh tra",
        avatar: "10317ca7.png",
        initials: "KT",
        accent: "#3b82f6",
        title: "Kiểm tra đột xuất lúc 9 giờ sáng",
        text: "Đoàn thanh tra yêu cầu đối chiếu ngay các hợp đồng quảng cáo từ hai năm trước. Một vài chứng từ đang nằm ở kho lưu trữ cũ.",
        choices: [
          {
            label: "Thuê hãng kiểm toán độc lập xử lý xuyên đêm",
            sub: "-16 tỷ, +8% Uy tín, -8% Áp lực",
            fx: { cash: -16, brand: 8, stress: -8 },
            log: "Vượt qua đợt kiểm toán một cách sạch sẽ và chuyên nghiệp."
          },
          {
            label: "Tự đội ngũ nội bộ giải trình",
            sub: "+14% Áp lực, -4% Uy tín, +1 Intel (phát hiện sai sót cũ)",
            fx: { stress: 14, brand: -4, intel: 1 },
            log: "Tự giải trình kiểm toán và phát hiện thêm manh mối cũ."
          }
        ]
      },
      {
        id: "supplier_strike",
        charId: "tranhao",
        speaker: "Hội Nhà cung cấp",
        role: "Chuỗi cung ứng",
        avatar: "10317ca7.png",
        initials: "NC",
        accent: "#f59e0b",
        title: "Dọa ngừng giao hàng",
        text: "Ba nhà cung cấp lớn đòi thanh toán sớm 100% công nợ do lo ngại tin đồn Vạn Thịnh Phát mất thanh khoản.",
        choices: [
          {
            label: "Thanh toán dứt điểm để dập tan tin đồn",
            sub: "-28 tỷ, +10% Uy tín, +6% HĐQT",
            fx: { cash: -28, brand: 10, board: 6 },
            log: "Thanh toán sớm cho nhà cung cấp, củng cố niềm tin."
          },
          {
            label: "Ký cam kết bảo lãnh bằng cổ phiếu",
            sub: "-3% Cổ phần, +5% Áp lực, +5% Nhân sự",
            fx: { shares: -3, stress: 5, staff: 5 },
            log: "Dùng cổ phiếu bảo lãnh nợ ngắn hạn cho nhà cung cấp."
          }
        ]
      },
      {
        id: "viral_clip",
        charId: "havy",
        speaker: "Mạng xã hội",
        role: "Khủng hoảng truyền thông",
        avatar: "2b8c6828.png",
        initials: "PR",
        accent: "#14b8a6",
        title: "Clip nóng trong thang máy",
        text: "Một đoạn video cắt ghép cho thấy quản lý chi nhánh to tiếng với khách hàng đang lan truyền chóng mặt với 200.000 lượt xem.",
        choices: [
          {
            label: "Tổng tài trực tiếp xin lỗi & đền bù khách hàng",
            sub: "-12 tỷ, +12% Uy tín, +15% Truyền thông",
            fx: { cash: -12, brand: 12, media: 15 },
            log: "Xử lý khủng hoảng truyền thông mẫu mực, xoay ngược dư luận."
          },
          {
            label: "Thuê đội xử lý truyền thông im lặng gỡ bài",
            sub: "-8 tỷ, -8% Uy tín, -6% Truyền thông, +10% Áp lực",
            fx: { cash: -8, brand: -8, media: -6, stress: 10 },
            log: "Gỡ bài bị động, khiến công chúng càng thêm nghi ngờ."
          }
        ]
      },
      {
        id: "angel_investor",
        charId: "khoi",
        speaker: "Quỹ Đầu Tư Mạo Hiểm",
        role: "Đối tác chiến lược",
        avatar: "3fe5fbf6.png",
        initials: "QI",
        accent: "#d4a23e",
        title: "Đề nghị rót vốn 60 tỷ",
        text: "Một quỹ ngoại sẵn sàng bơm ngay 60 tỷ tiền mặt để đồng hành cùng bạn, nhưng yêu cầu 1 ghế quan sát viên trong HĐQT.",
        choices: [
          {
            label: "Đồng ý hợp tác chiến lược",
            sub: "+60 tỷ Tiền mặt, +4% Cổ phần, -8% HĐQT (chú Khôi không vui)",
            fx: { cash: 60, shares: 4, board: -8, stock: 3 },
            log: "Gọi vốn thành công 60 tỷ từ quỹ đầu tư chiến lược."
          },
          {
            label: "Từ chối để giữ quyền tự chủ tuyệt đối",
            sub: "+6% Uy tín, +8% HĐQT, -4% Áp lực",
            fx: { brand: 6, board: 8, stress: -4 },
            log: "Giữ vững quyền tự chủ trước đề nghị rót vốn ngoại."
          }
        ]
      },
      {
        id: "board_rumor",
        charId: "khoi",
        speaker: "Hội đồng quản trị",
        role: "Cuộc họp khẩn",
        avatar: "3fe5fbf6.png",
        initials: "HD",
        accent: "#f59e0b",
        title: "Đề xuất tạm hoãn đầu tư mới",
        text: "Một nhóm cổ đông bảo thủ muốn đóng băng toàn bộ ngân sách R&D để dồn tiền chia cổ tức tiền mặt ngay lập tức.",
        choices: [
          {
            label: "Chia cổ tức nhỏ để xoa dịu phe bảo thủ",
            sub: "-20 tỷ, +14% HĐQT, +4% Cổ phần",
            fx: { cash: -20, board: 14, shares: 4 },
            log: "Chia cổ tức sớm, giữ vững sự ủng hộ từ HĐQT."
          },
          {
            label: "Bảo vệ tầm nhìn dài hạn bằng bài thuyết trình đanh thép",
            sub: "+6% Uy tín, +3k Cổ phiếu, -8% HĐQT, +10% Áp lực",
            fx: { brand: 6, stock: 3, board: -8, stress: 10 },
            log: "Bảo vệ ngân sách R&D trước sức ép của phe bảo thủ."
          }
        ]
      }
    ];

    const NEGOTIATIONS = [
      {
        opponent: "Đại diện Quỹ Ngoại (Trần Hạo đồng hành)",
        avatar: "10317ca7.png",
        initials: "TH",
        accent: "#3b82f6",
        title: "Đàm phán tái cơ cấu khoản nợ 50 tỷ",
        goal: "Hạ vị thế đối phương xuống 0 để thắng gói ưu đãi lãi suất & +6% cổ phần.",
        enemyPos: 100,
        enemyPatience: 100,
        reward: { cash: 35, shares: 6, brand: 5, stress: -5 },
        failPenalty: { cash: -15, brand: -6, stress: 12 }
      },
      {
        opponent: "Minh Khôi (Chú ruột)",
        avatar: "3fe5fbf6.png",
        initials: "MK",
        accent: "#f59e0b",
        title: "Cuộc thương lượng kín về quyền biểu quyết",
        goal: "Thuyết phục hoặc áp chế ông chú nhường lại một phần ảnh hưởng trong HĐQT.",
        enemyPos: 100,
        enemyPatience: 90,
        reward: { shares: 8, board: 14, stress: -4 },
        failPenalty: { board: -10, shares: -2, stress: 14 }
      },
      {
        opponent: "Hạ Vy & Nhóm Nhà đầu tư trẻ",
        avatar: "2b8c6828.png",
        initials: "HV",
        accent: "#14b8a6",
        title: "Đàm phán liên minh cổ đông minh bạch",
        goal: "Chứng minh năng lực lãnh đạo để nhận hậu thuẫn lớn trên sàn chứng khoán.",
        enemyPos: 95,
        enemyPatience: 100,
        reward: { shares: 7, media: 15, brand: 8, stock: 4 },
        failPenalty: { media: -8, brand: -5, stress: 10 }
      }
    ];

    /* =====================================================================
       3. TRẠNG THÁI GAME (STATE)
       ===================================================================== */
    let state = {};

    function createInitialState() {
      return {
        week: 1,
        maxWeeks: 12,
        phase: 1, // 1: Sáng Thứ 2, 2: Giữa tuần (AP), 3: Thứ 6 (Drama/Đàm phán)
        ap: 3,
        maxAp: 3,
        weeklyIncome: 12, // doanh thu ròng mỗi tuần
        cash: 120, // tỷ VND
        shares: 32, // %
        brand: 65, // %
        stress: 25, // %
        stock: 42.5, // nghìn VND
        intel: 0,
        loyalty: {
          staff: 60,
          board: 45,
          media: 55
        },
        characters: [
          { id: "khoi", name: "Minh Khôi", role: "Chú ruột", shares: 18, rel: 40, color: "#f59e0b", avatar: "3fe5fbf6.png", initials: "MK" },
          { id: "lananh", name: "Lan Anh", role: "Thư ký trưởng", shares: 0, rel: 72, color: "#a855f7", avatar: "1b6bf71f.png", initials: "LA", note: "Nắm Intel" },
          { id: "tranhao", name: "Trần Hạo", role: "CFO", shares: 5, rel: 52, color: "#3b82f6", avatar: "10317ca7.png", initials: "TH" },
          { id: "havy", name: "Hạ Vy", role: "Phóng viên / NĐT", shares: 10, rel: 55, color: "#14b8a6", avatar: "2b8c6828.png", initials: "HV" }
        ],
        logs: [],
        currentNews: [],
        usedEventIds: [],
        activeEvent: null,
        negotiation: null,
        gameOver: false
      };
    }

    /* =====================================================================
       4. HÀM TIỆN ÍCH & HIỆU ỨNG THÔNG BÁO
       ===================================================================== */
    function handleImgFallback(imgEl, initials = 'VIP', accentColor = '#d4a23e') {
      if (!imgEl || imgEl.dataset.fallbackDone === '1') return;
      imgEl.dataset.fallbackDone = '1';
      const parent = imgEl.parentElement;
      if (!parent) return;
      imgEl.style.display = 'none';
      const fallback = document.createElement('div');
      fallback.className = 'w-full h-full flex items-center justify-center font-serif font-extrabold text-white select-none';
      fallback.style.background = `radial-gradient(circle at 30% 25%, ${accentColor}55, #121726 72%)`;
      fallback.style.color = '#f3d999';
      fallback.style.fontSize = parent.offsetWidth < 50 ? '0.85rem' : '2.25rem';
      fallback.textContent = initials;
      parent.insertBefore(fallback, parent.firstChild);
    }

    function clamp(v, min, max) {
      return Math.max(min, Math.min(max, v));
    }

    function showToast(text, type = 'gold') {
      const container = document.getElementById('toast-container');
      const div = document.createElement('div');
      const colors = {
        good: 'bg-emerald-950/90 border-emerald-500/50 text-emerald-200',
        bad: 'bg-rose-950/90 border-rose-500/50 text-rose-200',
        gold: 'bg-amber-950/90 border-gold-500/50 text-gold-200',
        intel: 'bg-indigo-950/90 border-indigo-500/50 text-indigo-200'
      };
      div.className = `toast-item px-3.5 py-2 rounded-xl border shadow-xl text-xs font-semibold backdrop-blur-md ${colors[type] || colors.gold}`;
      div.textContent = text;
      container.appendChild(div);
      setTimeout(() => div.remove(), 2900);
    }

    function addLog(text, tag = 'Hệ thống') {
      state.logs.unshift({ week: state.week, tag, text });
      if (state.logs.length > 25) state.logs.pop();
      renderLogs();
    }

    function applyEffects(fx = {}) {
      const changes = [];
      if (fx.cash) {
        state.cash = Math.round((state.cash + fx.cash) * 10) / 10;
        changes.push(`${fx.cash > 0 ? '+' : ''}${fx.cash} tỷ`);
      }
      if (fx.shares) {
        state.shares = clamp(state.shares + fx.shares, 0, 100);
        changes.push(`${fx.shares > 0 ? '+' : ''}${fx.shares}% Cổ phần`);
      }
      if (fx.brand) {
        state.brand = clamp(state.brand + fx.brand, 0, 100);
        changes.push(`${fx.brand > 0 ? '+' : ''}${fx.brand}% Uy tín`);
      }
      if (fx.stress) {
        state.stress = clamp(state.stress + fx.stress, 0, 100);
        changes.push(`${fx.stress > 0 ? '+' : ''}${fx.stress}% Áp lực`);
      }
      if (fx.stock) {
        state.stock = Math.max(5, Math.round((state.stock + fx.stock) * 10) / 10);
        changes.push(`${fx.stock > 0 ? '+' : ''}${fx.stock}k Cổ phiếu`);
      }
      if (fx.intel) {
        state.intel = Math.max(0, state.intel + fx.intel);
        changes.push(`${fx.intel > 0 ? '+' : ''}${fx.intel} Intel`);
      }
      if (fx.staff) {
        state.loyalty.staff = clamp(state.loyalty.staff + fx.staff, 0, 100);
        changes.push(`${fx.staff > 0 ? '+' : ''}${fx.staff}% Nhân sự`);
      }
      if (fx.board) {
        state.loyalty.board = clamp(state.loyalty.board + fx.board, 0, 100);
        changes.push(`${fx.board > 0 ? '+' : ''}${fx.board}% HĐQT`);
      }
      if (fx.media) {
        state.loyalty.media = clamp(state.loyalty.media + fx.media, 0, 100);
        changes.push(`${fx.media > 0 ? '+' : ''}${fx.media}% Truyền thông`);
      }
      if (fx.charRel) {
        Object.entries(fx.charRel).forEach(([cid, val]) => {
          const ch = state.characters.find(c => c.id === cid);
          if (ch) ch.rel = clamp(ch.rel + val, 0, 100);
        });
      }

      if (changes.length > 0) {
        const isGood = (fx.cash > 0 || fx.shares > 0 || fx.brand > 0 || fx.intel > 0 || fx.stress < 0);
        showToast(changes.join(' • '), fx.intel > 0 ? 'intel' : isGood ? 'good' : 'bad');
      }

      updateHeaderAndSidebar();
      checkImmediateFailure();
    }

    /* =====================================================================
       5. RENDER HEADER, BIỂU ĐỒ CỔ PHẦN & NHẬT KÝ
       ===================================================================== */
    function updateHeaderAndSidebar() {
      document.getElementById('ui-week').textContent = `Tuần ${state.week} / ${state.maxWeeks}`;
      const phaseNames = { 1: 'Sáng Thứ 2', 2: `Giữa tuần (${state.ap}/${state.maxAp} AP)`, 3: 'Thứ 6 • Drama' };
      document.getElementById('ui-phase-badge').textContent = phaseNames[state.phase];
      document.getElementById('ui-stock').textContent = `${state.stock.toFixed(1)}k`;
      document.getElementById('ui-intel').textContent = state.intel;

      // Tiền mặt
      const cashEl = document.getElementById('ui-cash');
      cashEl.textContent = `${state.cash} tỷ`;
      cashEl.className = state.cash < 20 ? 'font-bold text-rose-400' : 'font-bold text-gold-300';
      document.getElementById('bar-cash').style.width = `${clamp((state.cash / 250) * 100, 0, 100)}%`;

      // Cổ phần
      document.getElementById('ui-shares').textContent = state.shares;
      document.getElementById('bar-shares').style.width = `${clamp(state.shares, 0, 100)}%`;

      // Uy tín
      document.getElementById('ui-brand').textContent = `${state.brand}%`;
      document.getElementById('bar-brand').style.width = `${state.brand}%`;

      // Stress
      document.getElementById('ui-stress').textContent = `${state.stress}%`;
      document.getElementById('bar-stress').style.width = `${state.stress}%`;

      // Phe cánh
      const avg = Math.round((state.loyalty.staff + state.loyalty.board + state.loyalty.media) / 3);
      document.getElementById('ui-avg-loyalty').textContent = `TB: ${avg}%`;
      document.getElementById('ui-loy-staff').textContent = `${state.loyalty.staff}%`;
      document.getElementById('bar-loy-staff').style.width = `${state.loyalty.staff}%`;
      document.getElementById('ui-loy-board').textContent = `${state.loyalty.board}%`;
      document.getElementById('bar-loy-board').style.width = `${state.loyalty.board}%`;
      document.getElementById('ui-loy-media').textContent = `${state.loyalty.media}%`;
      document.getElementById('bar-loy-media').style.width = `${state.loyalty.media}%`;

      // Donut biểu đồ cổ phần 100%
      const playerPct = clamp(state.shares, 0, 100);
      const khoiPct = 18;
      const havyPct = 10;
      const haoPct = 5;
      const p1 = playerPct;
      const p2 = clamp(p1 + khoiPct, 0, 100);
      const p3 = clamp(p2 + havyPct, 0, 100);
      const p4 = clamp(p3 + haoPct, 0, 100);

      document.getElementById('share-donut').style.background =
        `conic-gradient(#10b981 0% ${p1}%, #f59e0b ${p1}% ${p2}%, #14b8a6 ${p2}% ${p3}%, #3b82f6 ${p3}% ${p4}%, #334155 ${p4}% 100%)`;
      // Danh sách nhân vật với ảnh chân dung sắc nét
      const charList = document.getElementById('characters-list');
      charList.innerHTML = state.characters.map(c => {
        const relColor = c.rel >= 70 ? 'text-emerald-400' : c.rel >= 45 ? 'text-gold-300' : 'text-rose-400';
        const statusText = c.rel >= 70 ? 'Thân thiết' : c.rel >= 45 ? 'Trung lập' : 'Dè chừng';
        return `
          <div class="flex items-center justify-between bg-obsidian/65 hover:bg-slate-900/90 border border-slate-800/90 hover:border-gold-500/35 rounded-xl p-2 text-xs transition">
            <div class="flex items-center gap-2.5">
              <div class="w-10 h-10 rounded-xl overflow-hidden border border-gold-500/40 shrink-0 shadow-md bg-slate-800">
                <img src="${c.avatar}" alt="${c.name}" class="w-full h-full object-cover object-top" onerror="handleImgFallback(this, '${c.initials}', '${c.color}')" />
              </div>
              <div>
                <div class="font-semibold text-slate-100 leading-tight">
                  ${c.name}
                  <span class="text-[10px] font-normal text-slate-400">(${c.shares > 0 ? c.shares + '%' : c.note})</span>
                </div>
                <div class="text-[10px] text-slate-400">${c.role}</div>
              </div>
            </div>
            <div class="text-right">
              <div class="font-bold ${relColor}">${c.rel}%</div>
              <div class="text-[10px] text-slate-500">${statusText}</div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderLogs() {
      const logEl = document.getElementById('event-log');
      if (state.logs.length === 0) {
        logEl.innerHTML = `<div class="text-slate-500 italic">Chưa có sự kiện nào được ghi nhận.</div>`;
        return;
      }
      logEl.innerHTML = state.logs.map(item => `
        <div class="bg-obsidian/50 border-l-2 border-gold-500/70 pl-2.5 pr-2 py-1.5 rounded-r-lg">
          <div class="flex justify-between text-[10px] text-gold-400 font-semibold">
            <span>Tuần ${item.week}</span>
            <span class="text-slate-500">${item.tag}</span>
          </div>
          <div class="text-slate-300 leading-snug">${item.text}</div>
        </div>
      `).join('');
    }

    /* =====================================================================
       6. LOGIC 3 PHA TRONG TUẦN
       ===================================================================== */
    function startWeek() {
      state.phase = 1;
      state.ap = state.maxAp;
      // Chọn ngẫu nhiên 2 mẩu tin nóng
      const shuffled = [...NEWS_POOL].sort(() => Math.random() - 0.5);
      state.currentNews = shuffled.slice(0, 2);
      SoundFX.phase();
      renderPhase();
      updateHeaderAndSidebar();
    }

    function renderPhase() {
      const container = document.getElementById('phase-container');
      container.classList.remove('animate-panel');
      void container.offsetWidth; // trigger reflow
      container.classList.add('animate-panel');

      if (state.phase === 1) renderPhase1News(container);
      else if (state.phase === 2) renderPhase2Actions(container);
      else if (state.phase === 3) renderPhase3Friday(container);
    }

    // PHA 1: Sáng Thứ 2 (Tin nóng & Báo cáo)
    function renderPhase1News(container) {
      container.innerHTML = `
        <div>
          <div class="flex items-center justify-between mb-4">
            <div>
              <p class="text-xs uppercase tracking-widest text-gold-400 font-bold">Pha 1 / 3 • Sáng Thứ 2</p>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-0.5">Tin nóng &amp; Báo cáo Đầu tuần</h2>
            </div>
            <div class="text-right hidden sm:block">
              <div class="text-xs text-slate-400">Doanh thu ròng dự kiến</div>
              <div class="text-lg font-bold text-emerald-400">+${state.weeklyIncome} tỷ / tuần</div>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
            ${state.currentNews.map(n => `
              <div class="bg-obsidian/70 border border-slate-800 hover:border-gold-500/40 transition rounded-2xl p-4 flex flex-col justify-between">
                <div>
                  <span class="inline-block text-[10px] uppercase tracking-wider px-2 py-0.5 rounded-full bg-gold-500/15 text-gold-300 border border-gold-500/30 font-semibold mb-2">
                    ${n.label}
                  </span>
                  <h3 class="font-bold text-white text-sm sm:text-base mb-2 leading-snug">${n.title}</h3>
                  <p class="text-xs sm:text-sm text-slate-400 leading-relaxed">${n.text}</p>
                </div>
              </div>
            `).join('')}
          </div>

          <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 text-xs sm:text-sm text-slate-300 flex items-center gap-3">
            <span class="text-2xl">💡</span>
            <div>
              Mỗi tuần bạn có <strong class="text-gold-300">3 Điểm Hành Động (AP)</strong> ở Giữa tuần để điều hành, gom cổ phần hoặc thu thập <strong class="text-indigo-300">Intel</strong> trước khi bước vào sự kiện Drama Thứ 6.
            </div>
          </div>
        </div>

        <div class="mt-6 flex justify-end">
          <button onclick="confirmMorningNews()" class="luxury-btn px-7 py-3.5 rounded-2xl text-sm tracking-wide w-full sm:w-auto">
            BẮT ĐẦU GIỮA TUẦN (3 AP) →
          </button>
        </div>
      `;
    }

    function confirmMorningNews() {
      SoundFX.click();
      // Áp dụng nhẹ tác động của tin nóng
      state.currentNews.forEach(n => {
        if (n.impact) applyEffects(n.impact);
      });
      if (state.gameOver) return;
      addLog(`Đã điểm tin sáng Thứ 2 (Tuần ${state.week}).`, 'Tin nóng');
      state.phase = 2;
      renderPhase();
      updateHeaderAndSidebar();
    }

    // PHA 2: Giữa tuần (3 Điểm Hành Động)
    function renderPhase2Actions(container) {
      container.innerHTML = `
        <div>
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <div>
              <p class="text-xs uppercase tracking-widest text-gold-400 font-bold">Pha 2 / 3 • Giữa tuần</p>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white mt-0.5">Điều hành &amp; Phân bổ nguồn lực</h2>
            </div>
            <div class="px-4 py-2 rounded-2xl bg-gold-500/15 border border-gold-500/40 text-gold-300 font-bold text-sm">
              Còn lại: <span class="text-white text-lg">${state.ap}</span> / ${state.maxAp} AP
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
            ${ACTIONS.map(act => {
              const disabled = state.ap <= 0 || !act.canRun(state);
              return `
                <button onclick="performAction('${act.id}')" ${disabled ? 'disabled' : ''}
                  class="text-left bg-obsidian/70 hover:bg-slate-900 border border-slate-800 hover:border-gold-500/50 rounded-2xl p-4 transition flex flex-col justify-between group ${disabled ? 'opacity-45 cursor-not-allowed' : ''}">
                  <div>
                    <div class="flex items-center justify-between mb-2">
                      <span class="text-2xl">${act.icon}</span>
                      <span class="text-[11px] font-bold px-2 py-0.5 rounded-lg bg-slate-800 text-gold-300 border border-slate-700">${act.costText}</span>
                    </div>
                    <h3 class="font-bold text-white text-sm group-hover:text-gold-300 transition mb-1">${act.name}</h3>
                    <p class="text-xs text-slate-400 leading-relaxed mb-3">${act.desc}</p>
                  </div>
                  <div class="text-[10px] font-medium text-emerald-300/90 bg-emerald-950/40 border border-emerald-900/50 rounded-lg px-2 py-1">
                    ${act.effectDesc}
                  </div>
                </button>
              `;
            }).join('')}
          </div>
        </div>

        <div class="mt-6 flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-slate-800/80">
          <div class="text-xs text-slate-400">
            Bạn có thể bỏ qua AP còn lại để tiến thẳng đến sự kiện cuối tuần.
          </div>
          <button onclick="goToFridayPhase()" class="luxury-btn px-7 py-3 rounded-2xl text-sm tracking-wide w-full sm:w-auto">
            TỚI THỨ 6: SỰ KIỆN / ĐÀM PHÁN →
          </button>
        </div>
      `;
    }

    function performAction(actionId) {
      if (state.ap <= 0 || state.gameOver) return;
      const act = ACTIONS.find(a => a.id === actionId);
      if (!act || !act.canRun(state)) {
        SoundFX.bad();
        showToast('Không đủ Tiền mặt để thực hiện!', 'bad');
        return;
      }

      state.ap -= 1;
      if (actionId === 'expand') {
        SoundFX.good();
        state.weeklyIncome += 8;
        applyEffects({ cash: -25, stock: 3.5, stress: 6 });
        addLog('Đầu tư Mở rộng / R&D (+8 tỷ/tuần).', 'Hành động');
      } else if (actionId === 'pr') {
        SoundFX.good();
        applyEffects({ cash: -18, brand: 10, media: 12 });
        addLog('Triển khai chiến dịch PR / Dập phốt.', 'Hành động');
      } else if (actionId === 'intel') {
        SoundFX.intel();
        applyEffects({ cash: -12, intel: 1, stress: 5 });
        addLog('Thu thập thành công 1 Bằng chứng ẩn (Intel).', 'Tình báo');
      } else if (actionId === 'meet') {
        SoundFX.good();
        applyEffects({ cash: -15, staff: 10, board: 8, stress: -5, charRel: { lananh: 6, khoi: 4 } });
        addLog('Gặp gỡ riêng & tặng thưởng củng cố phe cánh.', 'Quan hệ');
      } else if (actionId === 'buyShares') {
        SoundFX.good();
        applyEffects({ cash: -35, shares: 5, stock: 3 });
        addLog('Gom thành công 5% cổ phần trên sàn.', 'Chứng khoán');
      } else if (actionId === 'rest') {
        SoundFX.phase();
        applyEffects({ stress: -24, brand: 3 });
        addLog('Dành thời gian nghỉ ngơi, giảm mạnh áp lực.', 'Cá nhân');
      }

      if (state.gameOver) return;
      if (state.ap === 0) {
        goToFridayPhase();
      } else {
        renderPhase();
        updateHeaderAndSidebar();
      }
    }

    // PHA 3: Thứ 6 (Luân phiên Drama phân nhánh & Đàm phán 1v1)
    function goToFridayPhase() {
      SoundFX.phase();
      state.phase = 3;
      // Các tuần chẵn (2, 4, 6, 8, 10) hoặc chia hết cho 3 là Mini-game Đàm phán 1v1
      const isNegotiation = (state.week % 3 === 0);
      if (isNegotiation) {
        const template = NEGOTIATIONS[(Math.floor(state.week / 3) - 1) % NEGOTIATIONS.length];
        state.negotiation = {
          ...template,
          curEnemyPos: template.enemyPos,
          curEnemyPatience: template.enemyPatience,
          turnLog: 'Cuộc đàm phán bắt đầu. Hãy chọn nước đi tâm lý đầu tiên!'
        };
        state.activeEvent = null;
      } else {
        let pool = DRAMA_EVENTS.filter(e => !state.usedEventIds.includes(e.id));
        if (pool.length === 0) {
          state.usedEventIds = [];
          pool = [...DRAMA_EVENTS];
        }
        const ev = pool[Math.floor(Math.random() * pool.length)];
        state.usedEventIds.push(ev.id);
        state.activeEvent = ev;
        state.negotiation = null;
      }
      renderPhase();
      updateHeaderAndSidebar();
    }

    function renderPhase3Friday(container) {
      if (state.negotiation) {
        renderNegotiationUI(container);
      } else if (state.activeEvent) {
        renderDramaEventUI(container);
      }
    }

    function renderDramaEventUI(container) {
      const ev = state.activeEvent;
      container.innerHTML = `
        <div>
          <div class="flex items-center justify-between mb-3">
            <div>
              <p class="text-xs uppercase tracking-widest text-rose-400 font-bold mb-0.5">Pha 3 / 3 • Drama Thứ 6</p>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white">${ev.title}</h2>
            </div>
          </div>

          <!-- Bố cục Visual Novel: Chân dung lớn bên trái + Hộp thoại bên phải -->
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 mb-6 items-stretch">
            <div class="sm:col-span-4 vn-portrait-frame aspect-[3/4] sm:aspect-auto min-h-[210px] max-h-[290px]">
              <img src="${ev.avatar}" alt="${ev.speaker}" class="w-full h-full object-cover object-top" onerror="handleImgFallback(this, '${ev.initials || 'VN'}', '${ev.accent || '#d4a23e'}')" />
              <div class="absolute bottom-3 left-3 right-3 z-10">
                <div class="font-serif font-bold text-white text-base leading-tight">${ev.speaker}</div>
                <div class="text-[11px] text-gold-300 font-medium">${ev.role}</div>
              </div>
            </div>

            <div class="sm:col-span-8 bg-obsidian/75 border border-gold-500/25 rounded-2xl p-5 flex flex-col justify-between shadow-inner">
              <div>
                <div class="inline-flex items-center gap-1.5 text-[11px] uppercase tracking-wider text-gold-400 font-semibold mb-3">
                  <span class="w-2 h-2 rounded-full bg-rose-500 animate-pulse"></span>
                  Tình huống trực tiếp
                </div>
                <p class="text-sm sm:text-base text-slate-100 leading-relaxed italic">
                  ${ev.text}
                </p>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-800/80 text-[11px] text-slate-400">
                Hãy cân nhắc kỹ trước khi ra quyết định — mỗi lựa chọn đều ảnh hưởng trực tiếp tới phe cánh và cổ phiếu.
              </div>
            </div>
          </div>

          <div class="space-y-3">
            ${ev.choices.map((ch, idx) => {
              const locked = ch.requireIntel && state.intel < ch.requireIntel;
              return `
                <button onclick="chooseDramaOption(${idx})" ${locked ? 'disabled' : ''}
                  class="w-full text-left p-4 rounded-2xl border transition ${locked
                    ? 'bg-slate-900/40 border-slate-800 opacity-50 cursor-not-allowed'
                    : 'bg-slate-900/85 hover:bg-slate-800/95 border-slate-700 hover:border-gold-400 hover:shadow-[0_0_20px_rgba(212,162,62,0.18)]'}">
                  <div class="font-semibold text-white text-sm sm:text-base flex items-center justify-between gap-2">
                    <span>${ch.label}</span>
                    ${ch.requireIntel ? `<span class="text-[10px] px-2 py-0.5 rounded-full bg-indigo-900/80 border border-indigo-400/50 text-indigo-200 shrink-0">Cần ${ch.requireIntel} Intel</span>` : ''}
                  </div>
                  <div class="text-xs text-gold-300/90 mt-1">${ch.sub}</div>
                </button>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    function chooseDramaOption(idx) {
      const ch = state.activeEvent.choices[idx];
      if (!ch) return;
      if (ch.requireIntel && state.intel < ch.requireIntel) return;
      SoundFX.click();
      applyEffects(ch.fx);
      addLog(ch.log, 'Drama');
      if (state.gameOver) return;
      endWeekAndAdvance();
    }

    /* =====================================================================
       7. MINI-GAME ĐÀM PHÁN 1v1 BẰNG THẺ TÂM LÝ
       ===================================================================== */
    function renderNegotiationUI(container) {
      const n = state.negotiation;
      container.innerHTML = `
        <div>
          <p class="text-xs uppercase tracking-widest text-indigo-400 font-bold mb-1">Pha 3 / 3 • Mini-game Đàm phán 1v1</p>
          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white mb-1">${n.title}</h2>
          <p class="text-xs text-slate-400 mb-5">${n.goal}</p>

          <!-- Bàn đàm phán Visual Novel: Đối thủ chân dung lớn -->
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 bg-obsidian/80 border border-gold-500/25 rounded-2xl p-4 sm:p-5 mb-5 items-center">
            <div class="sm:col-span-4 vn-portrait-frame aspect-[3/4] max-h-[250px] mx-auto w-full">
              <img src="${n.avatar}" alt="${n.opponent}" class="w-full h-full object-cover object-top" onerror="handleImgFallback(this, '${n.initials || 'DT'}', '${n.accent || '#d4a23e'}')" />
              <div class="absolute bottom-2.5 left-2.5 right-2.5 z-10">
                <div class="font-serif font-bold text-white text-sm leading-tight">${n.opponent}</div>
                <div class="text-[10px] text-rose-300 uppercase tracking-wider font-semibold">Đối thủ bàn đàm phán</div>
              </div>
            </div>

            <div class="sm:col-span-8 flex flex-col justify-between gap-4">
              <div class="text-xs text-slate-300">
                Hạ <span class="text-rose-300 font-semibold">Vị thế đối phương</span> về 0% trước khi hết <span class="text-sky-300 font-semibold">Kiên nhẫn</span> để thắng lớn.
              </div>

              <div class="space-y-3">
                <div>
                  <div class="flex justify-between text-xs mb-1">
                    <span class="text-rose-300 font-medium">⚔️ Vị thế đối phương</span>
                    <span class="font-bold text-white">${n.curEnemyPos}%</span>
                  </div>
                  <div class="w-full h-3 bg-slate-800 rounded-full overflow-hidden border border-slate-700">
                    <div class="h-full bg-gradient-to-r from-rose-600 to-orange-400 transition-all duration-300" style="width:${n.curEnemyPos}%"></div>
                  </div>
                </div>
                <div>
                  <div class="flex justify-between text-xs mb-1">
                    <span class="text-sky-300 font-medium">⏳ Kiên nhẫn đối phương</span>
                    <span class="font-bold text-white">${n.curEnemyPatience}%</span>
                  </div>
                  <div class="w-full h-3 bg-slate-800 rounded-full overflow-hidden border border-slate-700">
                    <div class="h-full bg-gradient-to-r from-sky-600 to-cyan-400 transition-all duration-300" style="width:${n.curEnemyPatience}%"></div>
                  </div>
                </div>
              </div>

              <div class="text-xs sm:text-sm text-gold-200 bg-slate-900/90 border border-gold-500/25 rounded-xl px-3.5 py-3 italic">
                “${n.turnLog}”
              </div>
            </div>
          </div>

          <!-- 4 Thẻ tâm lý -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <button onclick="playNegMove('pressure')" class="p-3.5 rounded-2xl bg-rose-950/55 hover:bg-rose-900/70 border border-rose-500/45 hover:shadow-[0_0_18px_rgba(244,63,94,0.25)] text-left transition">
              <div class="font-bold text-rose-200 text-sm">🔥 Áp lực (Cứng rắn)</div>
              <div class="text-[11px] text-slate-300 mt-0.5">-35% Vị thế • -28% Kiên nhẫn • +4% Áp lực</div>
            </button>
            <button onclick="playNegMove('soft')" class="p-3.5 rounded-2xl bg-sky-950/55 hover:bg-sky-900/70 border border-sky-500/45 hover:shadow-[0_0_18px_rgba(56,189,248,0.25)] text-left transition">
              <div class="font-bold text-sky-200 text-sm">🤝 Mềm dẻo (Nhượng bộ nhỏ)</div>
              <div class="text-[11px] text-slate-300 mt-0.5">-18% Vị thế • +12% Kiên nhẫn</div>
            </button>
            <button onclick="playNegMove('intel')" ${state.intel <= 0 ? 'disabled' : ''}
              class="p-3.5 rounded-2xl bg-indigo-950/55 hover:bg-indigo-900/70 border border-indigo-500/45 hover:shadow-[0_0_18px_rgba(129,140,248,0.28)] text-left transition ${state.intel <= 0 ? 'opacity-40 cursor-not-allowed' : ''}">
              <div class="font-bold text-indigo-200 text-sm">🕵️ Tung bằng chứng (1 Intel)</div>
              <div class="text-[11px] text-slate-300 mt-0.5">Đánh thẳng điểm yếu → Thắng áp đảo ngay!</div>
            </button>
            <button onclick="playNegMove('swap')" ${state.cash < 15 ? 'disabled' : ''}
              class="p-3.5 rounded-2xl bg-amber-950/55 hover:bg-amber-900/70 border border-gold-500/45 hover:shadow-[0_0_18px_rgba(212,162,62,0.25)] text-left transition ${state.cash < 15 ? 'opacity-40 cursor-not-allowed' : ''}">
              <div class="font-bold text-gold-200 text-sm">💰 Đổi lợi ích (-15 tỷ)</div>
              <div class="text-[11px] text-slate-300 mt-0.5">-40% Vị thế • -10% Kiên nhẫn</div>
            </button>
          </div>
        </div>
      `;
    }

    function playNegMove(move) {
      const n = state.negotiation;
      if (!n) return;

      if (move === 'pressure') {
        SoundFX.click();
        n.curEnemyPos = Math.max(0, n.curEnemyPos - 35);
        n.curEnemyPatience = Math.max(0, n.curEnemyPatience - 28);
        state.stress = clamp(state.stress + 4, 0, 100);
        n.turnLog = 'Bạn tung đòn phủ đầu sắc lạnh. Đối phương dao động nhưng bắt đầu khó chịu!';
      } else if (move === 'soft') {
        SoundFX.click();
        n.curEnemyPos = Math.max(0, n.curEnemyPos - 18);
        n.curEnemyPatience = Math.min(100, n.curEnemyPatience + 12);
        n.turnLog = 'Lời nói mềm mỏng giúp không khí dịu lại, đối phương chịu lắng nghe hơn.';
      } else if (move === 'intel') {
        if (state.intel <= 0) return;
        SoundFX.intel();
        state.intel -= 1;
        n.curEnemyPos = 0;
        n.turnLog = 'Bằng chứng mật được đặt lên bàn! Đối phương tái mặt và chấp nhận mọi điều kiện.';
      } else if (move === 'swap') {
        if (state.cash < 15) return;
        SoundFX.click();
        state.cash -= 15;
        n.curEnemyPos = Math.max(0, n.curEnemyPos - 40);
        n.curEnemyPatience = Math.max(0, n.curEnemyPatience - 10);
        n.turnLog = 'Bạn đưa ra nhượng bộ tài chính hấp dẫn, thế cờ nghiêng hẳn về phía bạn.';
      }

      if (n.curEnemyPos <= 0) {
        SoundFX.win();
        showToast('Đàm phán THẮNG LỢI!', 'good');
        applyEffects(n.reward);
        addLog(`Đàm phán thành công: ${n.title}.`, 'Đàm phán');
        state.negotiation = null;
        if (!state.gameOver) endWeekAndAdvance();
        return;
      }

      if (n.curEnemyPatience <= 0) {
        SoundFX.bad();
        showToast('Đối phương bỏ về! Đàm phán thất bại.', 'bad');
        applyEffects(n.failPenalty);
        addLog(`Đàm phán thất bại: ${n.title}.`, 'Đàm phán');
        state.negotiation = null;
        if (!state.gameOver) endWeekAndAdvance();
        return;
      }

      updateHeaderAndSidebar();
      renderPhase();
    }

    /* =====================================================================
       8. CHỐT SỔ TUẦN & KIỂM TRA ĐA KẾT THÚC
       ===================================================================== */
    function endWeekAndAdvance() {
      // Doanh thu cuối tuần
      state.cash = Math.round((state.cash + state.weeklyIncome) * 10) / 10;
      addLog(`Chốt sổ Tuần ${state.week}: Doanh thu ròng +${state.weeklyIncome} tỷ.`, 'Chốt sổ');

      if (checkImmediateFailure()) return;

      if (state.week >= state.maxWeeks) {
        triggerEnding();
        return;
      }

      state.week += 1;
      startWeek();
    }

    function checkImmediateFailure() {
      if (state.cash < 0) {
        showEndingModal(
          '💀',
          'Phá sản & Bị siết nợ',
          'Dòng tiền của Vạn Thịnh Phát đã cạn kiệt dưới mức 0. Ngân hàng lập tức phong tỏa tài sản và bạn buộc phải rời khỏi chiếc ghế nóng trong ê chề.'
        );
        return true;
      }
      if (state.stress >= 100) {
        showEndingModal(
          '🧠',
          'Sụp đổ tinh thần',
          'Áp lực thương trường chạm ngưỡng 100%. Bạn đưa ra hàng loạt quyết định sai lầm trong buổi họp và bị Hội đồng quản trị bãi nhiệm khẩn cấp.'
        );
        return true;
      }
      return false;
    }

    function triggerEnding() {
      const avgLoyalty = Math.round((state.loyalty.staff + state.loyalty.board + state.loyalty.media) / 3);
      if (state.shares >= 51 && state.brand >= 60 && avgLoyalty >= 50) {
        showEndingModal(
          '👑',
          'Đế Chế Bất Khả Xâm Phạm',
          'Xuất sắc! Bạn vượt qua cuộc bỏ phiếu tín nhiệm ở Tuần 12 với trên 51% cổ phần, Uy tín rực sáng và đội ngũ đồng lòng. Kỷ nguyên của bạn tại Vạn Thịnh Phát chính thức bắt đầu.'
        );
      } else if (state.shares >= 51) {
        showEndingModal(
          '🗡️',
          'Bạo Chúa Cô Độc',
          'Bạn giữ vững chiếc ghế Chủ tịch với trên 51% cổ phần, nhưng Uy tín hoặc Lòng trung thành quá thấp. Bạn giàu có và quyền lực nhất, song xung quanh không còn ai thực sự đáng tin.'
        );
      } else if (state.cash >= 220) {
        showEndingModal(
          '💎',
          'Kẻ Phản Diện Sạch Tay',
          'Dù không đạt 51% cổ phần biểu quyết, bạn đã khéo léo tích trữ khối tiền mặt khổng lồ và rút lui an toàn khỏi thương trường đầy cạm bẫy.'
        );
      } else {
        showEndingModal(
          '🥀',
          'Ngã Ngựa Trước Cửa Thiên Đường',
          'Trong cuộc bỏ phiếu tín nhiệm Tuần 12, bạn không giành đủ 51% cổ phần ủng hộ. Chiếc ghế nóng đổi chủ ngay trước mắt bạn.'
        );
      }
    }

    function showEndingModal(icon, title, desc) {
      state.gameOver = true;
      if (title.includes('Đế Chế') || title.includes('Sạch Tay')) SoundFX.win();
      else SoundFX.bad();

      document.getElementById('ending-icon').textContent = icon;
      document.getElementById('ending-title').textContent = title;
      document.getElementById('ending-desc').textContent = desc;
      document.getElementById('ending-stats').innerHTML = `
        <div class="bg-obsidian/70 border border-slate-800 rounded-xl p-2.5">
          <div class="text-slate-400">Tiền mặt</div>
          <div class="text-gold-300 font-bold text-base">${state.cash} tỷ</div>
        </div>
        <div class="bg-obsidian/70 border border-slate-800 rounded-xl p-2.5">
          <div class="text-slate-400">Cổ phần</div>
          <div class="text-emerald-400 font-bold text-base">${state.shares}%</div>
        </div>
        <div class="bg-obsidian/70 border border-slate-800 rounded-xl p-2.5">
          <div class="text-slate-400">Uy tín</div>
          <div class="text-sky-400 font-bold text-base">${state.brand}%</div>
        </div>
        <div class="bg-obsidian/70 border border-slate-800 rounded-xl p-2.5">
          <div class="text-slate-400">Tuần trụ vững</div>
          <div class="text-white font-bold text-base">${state.week} / 12</div>
        </div>
      `;
      const modal = document.getElementById('ending-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function resetGame() {
      state = createInitialState();
      document.getElementById('ending-modal').classList.add('hidden');
      document.getElementById('ending-modal').classList.remove('flex');
      addLog('Bạn chính thức tiếp quản tập đoàn Vạn Thịnh Phát.', 'Khởi đầu');
      startWeek();
    }

    /* =====================================================================
       9. SỰ KIỆN NÚT BẤM KHỞI TẠO
       ===================================================================== */
    document.getElementById('start-game-btn').addEventListener('click', () => {
      SoundFX.init();
      SoundFX.phase();
      document.getElementById('intro-modal').classList.add('hidden');
      resetGame();
    });

    document.getElementById('quick-restart-btn').addEventListener('click', () => {
      SoundFX.click();
      resetGame();
    });

    document.getElementById('ending-restart-btn').addEventListener('click', () => {
      SoundFX.click();
      resetGame();
    });

    document.getElementById('audio-toggle-btn').addEventListener('click', () => {
      SoundFX.enabled = !SoundFX.enabled;
      document.getElementById('audio-icon').textContent = SoundFX.enabled ? '🔊' : '🔇';
      document.getElementById('audio-label').textContent = SoundFX.enabled ? 'Âm thanh' : 'Đã tắt';
