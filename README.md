<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>E-LKPD Pewarisan Sifat (Hukum Mendel) - IPA Kelas IX</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Lucide Icons CDN -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            brand: {
              blue: '#2563eb',
              blueLight: '#3b82f6',
              purple: '#7c3aed',
              purpleLight: '#8b5cf6',
              surface: '#f8fafc',
            }
          }
        }
      }
    }
  </script>
  <style>
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
    }

    /* Transisi halaman halus */
    .step-section {
      display: none;
      animation: fadeSlideIn 0.35s ease-out;
    }
    .step-section.active {
      display: block;
    }
    @keyframes fadeSlideIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Flip card untuk Data Collection */
    .flip-card {
      perspective: 1000px;
      height: 190px;
      cursor: pointer;
    }
    .flip-card-inner {
      position: relative;
      width: 100%;
      height: 100%;
      transition: transform 0.55s;
      transform-style: preserve-3d;
    }
    .flip-card.flipped .flip-card-inner {
      transform: rotateY(180deg);
    }
    .flip-card-front, .flip-card-back {
      position: absolute;
      width: 100%;
      height: 100%;
      backface-visibility: hidden;
      border-radius: 1rem;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 1.25rem;
    }
    .flip-card-back {
      transform: rotateY(180deg);
    }

    /* Hilangkan scrollbar horizontal di nav tab */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    /* Tabel Punnett input focus */
    .punnett-input:focus {
      outline: none;
      border-color: #7c3aed;
      box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.2);
    }

    /* Optimasi Cetak / PDF */
    @media print {
      body { background: #ffffff !important; }
      header, .no-print, #nav-tabs-wrapper, .step-footer-nav, #toast-container, #confirm-modal {
        display: none !important;
      }
      main { padding: 0 !important; max-width: 100% !important; }
      .step-section { display: none !important; }
      #step-hasil { display: block !important; animation: none !important; }
      .print-card {
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Sticky Header & Progress Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm no-print">
    <div class="max-w-6xl mx-auto px-4 pt-3 pb-2">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-blue-600 to-purple-600 flex items-center justify-center text-white shadow-sm">
            <i data-lucide="dna" class="w-5 h-5"></i>
          </div>
          <div>
            <h1 class="text-sm sm:text-base font-bold leading-tight text-slate-900">E-LKPD Pewarisan Sifat</h1>
            <p class="text-[11px] sm:text-xs text-slate-500 font-medium">IPA Kelas IX / Fase D &bull; Hukum Mendel</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <span id="save-indicator" class="hidden sm:inline-flex items-center gap-1 text-[11px] font-medium text-emerald-700 bg-emerald-50 border border-emerald-200 px-2.5 py-1 rounded-full">
            <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i> Tersimpan otomatis
          </span>
          <button type="button" onclick="openResetModal()" class="inline-flex items-center gap-1.5 text-xs font-semibold text-rose-600 bg-rose-50 hover:bg-rose-100 border border-rose-200 px-3 py-1.5 rounded-xl transition">
            <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
            <span class="hidden sm:inline">Reset</span>
          </button>
          <button type="button" onclick="goToStep(8); setTimeout(() => window.print(), 250);" class="inline-flex items-center gap-1.5 text-xs font-semibold text-white bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700 px-3 py-1.5 rounded-xl shadow-sm transition">
            <i data-lucide="printer" class="w-3.5 h-3.5"></i>
            <span class="hidden sm:inline">Cetak PDF</span>
          </button>
        </div>
      </div>

      <!-- Progress Bar -->
      <div class="flex items-center gap-3 mb-2">
        <div class="flex-1 h-2 bg-slate-100 rounded-full overflow-hidden">
          <div id="progress-bar" class="h-full bg-gradient-to-r from-blue-600 via-indigo-500 to-purple-600 transition-all duration-500 rounded-full" style="width: 0%"></div>
        </div>
        <span id="progress-text" class="text-xs font-bold text-purple-700 w-10 text-right">0%</span>
      </div>

      <!-- Navigation Tabs -->
      <div id="nav-tabs-wrapper" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1">
        <!-- Diisi via JavaScript -->
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 w-full max-w-6xl mx-auto px-4 py-6 sm:py-8">

    <!-- ==================== STEP 0: BERANDA ==================== -->
    <section id="step-beranda" class="step-section active space-y-6">
      <!-- Hero Banner -->
      <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-blue-600 via-indigo-600 to-purple-700 text-white p-6 sm:p-10 shadow-xl">
        <div class="absolute -top-20 -right-20 w-72 h-72 bg-white/10 rounded-full blur-2xl pointer-events-none"></div>
        <div class="absolute -bottom-24 -left-16 w-72 h-72 bg-purple-400/20 rounded-full blur-2xl pointer-events-none"></div>

        <div class="relative z-10 grid lg:grid-cols-12 gap-8 items-center">
          <div class="lg:col-span-7 space-y-4">
            <div class="inline-flex items-center gap-2 bg-white/15 backdrop-blur px-3.5 py-1.5 rounded-full text-xs font-semibold tracking-wide">
              <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
              Model Discovery Learning &bull; 2 JP (80 Menit)
            </div>
            <h2 class="text-2xl sm:text-4xl font-extrabold leading-tight">
              E-LKPD Pewarisan Sifat<br />
              <span class="text-blue-200">(Hukum Mendel I &amp; II)</span>
            </h2>
            <p class="text-sm sm:text-base text-blue-50/95 leading-relaxed max-w-xl">
              Mari menyelidiki bagaimana sifat-sifat makhluk hidup diwariskan dari induk ke keturunannya melalui simulasi interaktif persilangan monohibrid dan dihibrid tanaman kacang ercis!
            </p>
            <div class="flex flex-wrap gap-2 pt-1 text-xs font-medium">
              <span class="bg-white/15 px-3 py-1.5 rounded-xl flex items-center gap-1.5"><i data-lucide="book-open" class="w-3.5 h-3.5"></i> IPA SMP Kelas IX / Fase D</span>
              <span class="bg-white/15 px-3 py-1.5 rounded-xl flex items-center gap-1.5"><i data-lucide="clock" class="w-3.5 h-3.5"></i> Alokasi: 80 Menit</span>
              <span class="bg-white/15 px-3 py-1.5 rounded-xl flex items-center gap-1.5"><i data-lucide="check-square" class="w-3.5 h-3.5"></i> Interaktif &amp; Auto-Save</span>
            </div>
          </div>

          <!-- SVG Ilustrasi Hero: Gregor Mendel + Kacang Ercis -->
          <div class="lg:col-span-5 flex justify-center">
            <div class="bg-white/10 backdrop-blur-md border border-white/20 rounded-3xl p-4 w-full max-w-sm shadow-lg">
              <svg viewBox="0 0 320 220" class="w-full h-auto" role="img" aria-label="Ilustrasi edukatif Gregor Mendel dan tanaman kacang ercis">
                <!-- Background circle -->
                <circle cx="160" cy="110" r="92" fill="#ffffff" fill-opacity="0.14"/>
                <!-- Gregor Mendel (Ramah & Edukatif) -->
                <g transform="translate(38, 22)">
                  <!-- Bahu / Jubah -->
                  <path d="M22,166 C22,126 118,126 118,166 Z" fill="#1e293b"/>
                  <path d="M56,126 L70,152 L84,126 Z" fill="#f8fafc"/>
                  <!-- Salib kecil / kalung sederhana -->
                  <rect x="68" y="138" width="4" height="14" rx="1" fill="#94a3b8"/>
                  <rect x="63" y="142" width="14" height="4" rx="1" fill="#94a3b8"/>
                  <!-- Leher & Kepala -->
                  <rect x="60" y="108" width="20" height="22" rx="8" fill="#fed7aa"/>
                  <circle cx="70" cy="78" r="36" fill="#fed7aa"/>
                  <!-- Rambut samping -->
                  <path d="M34,76 C33,48 52,40 70,40 C88,40 107,48 106,76 C100,56 88,52 70,52 C52,52 40,56 34,76 Z" fill="#cbd5e1"/>
                  <!-- Kacamata bulat khas Mendel -->
                  <circle cx="56" cy="78" r="10" fill="#e0f2fe" fill-opacity="0.5" stroke="#334155" stroke-width="2.5"/>
                  <circle cx="84" cy="78" r="10" fill="#e0f2fe" fill-opacity="0.5" stroke="#334155" stroke-width="2.5"/>
                  <line x1="66" y1="78" x2="74" y2="78" stroke="#334155" stroke-width="2.5"/>
                  <!-- Mata -->
                  <circle cx="56" cy="78" r="3" fill="#0f172a"/>
                  <circle cx="84" cy="78" r="3" fill="#0f172a"/>
                  <!-- Senyum ramah -->
                  <path d="M58,96 Q70,106 82,96" fill="none" stroke="#9a3412" stroke-width="2.5" stroke-linecap="round"/>
                  <!-- Pipi merona -->
                  <circle cx="46" cy="89" r="4" fill="#fb7185" fill-opacity="0.4"/>
                  <circle cx="94" cy="89" r="4" fill="#fb7185" fill-opacity="0.4"/>
                  <!-- Tag Nama -->
                  <rect x="20" y="168" width="100" height="22" rx="11" fill="#ffffff"/>
                  <text x="70" y="183" text-anchor="middle" font-size="10.5" font-weight="700" fill="#4f46e5">Gregor Mendel</text>
                </g>
                <!-- Polong Kacang Ercis -->
                <g transform="translate(185, 36)">
                  <!-- Tangkai -->
                  <path d="M55,10 Q60,30 48,44" fill="none" stroke="#22c55e" stroke-width="5" stroke-linecap="round"/>
                  <!-- Polong -->
                  <path d="M22,58 C10,98 30,148 76,158 C95,122 86,68 50,42 C36,42 26,48 22,58 Z" fill="#4ade80" stroke="#16a34a" stroke-width="3"/>
                  <!-- Biji di dalam polong -->
                  <circle cx="44" cy="68" r="13" fill="#facc15" stroke="#ca8a04" stroke-width="2"/>
                  <circle cx="40" cy="64" r="3.5" fill="#fef08a"/>
                  <circle cx="52" cy="96" r="13" fill="#facc15" stroke="#ca8a04" stroke-width="2"/>
                  <circle cx="48" cy="92" r="3.5" fill="#fef08a"/>
                  <circle cx="62" cy="126" r="13" fill="#22c55e" stroke="#15803d" stroke-width="2"/>
                  <circle cx="58" cy="122" r="3.5" fill="#bbf7d0"/>
                  <!-- Label -->
                  <rect x="4" y="162" width="108" height="22" rx="11" fill="#ffffff"/>
                  <text x="58" y="177" text-anchor="middle" font-size="10" font-weight="700" fill="#15803d">Pisum sativum</text>
                </g>
              </svg>
            </div>
          </div>
        </div>
      </div>

      <!-- Grid Tujuan Pembelajaran & Form Identitas -->
      <div class="grid lg:grid-cols-12 gap-6">
        <!-- Tujuan Pembelajaran -->
        <div class="lg:col-span-7 bg-white rounded-3xl border border-slate-200 shadow-sm p-6 space-y-4">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl bg-blue-100 text-blue-700 flex items-center justify-center">
              <i data-lucide="target" class="w-5 h-5"></i>
            </div>
            <div>
              <h3 class="text-lg font-bold text-slate-900">Tujuan Pembelajaran</h3>
              <p class="text-xs text-slate-500">Setelah mengikuti kegiatan E-LKPD ini, peserta didik mampu:</p>
            </div>
          </div>

          <ul class="space-y-3">
            <li class="flex items-start gap-3 p-3 rounded-2xl bg-blue-50/60 border border-blue-100">
              <span class="w-6 h-6 rounded-full bg-blue-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">1</span>
              <span class="text-sm text-slate-700">Menjelaskan percobaan <strong>Gregor Mendel</strong> menggunakan tanaman kacang ercis.</span>
            </li>
            <li class="flex items-start gap-3 p-3 rounded-2xl bg-indigo-50/60 border border-indigo-100">
              <span class="w-6 h-6 rounded-full bg-indigo-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">2</span>
              <span class="text-sm text-slate-700">Menjelaskan istilah <strong>gen, alel, genotipe, fenotipe, dominan, resesif, homozigot,</strong> dan <strong>heterozigot</strong>.</span>
            </li>
            <li class="flex items-start gap-3 p-3 rounded-2xl bg-purple-50/60 border border-purple-100">
              <span class="w-6 h-6 rounded-full bg-purple-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">3</span>
              <span class="text-sm text-slate-700">Menganalisis persilangan <strong>monohibrid</strong> berdasarkan <strong>Hukum Mendel I</strong>.</span>
            </li>
            <li class="flex items-start gap-3 p-3 rounded-2xl bg-violet-50/60 border border-violet-100">
              <span class="w-6 h-6 rounded-full bg-violet-600 text-white text-xs font-bold flex items-center justify-center shrink-0 mt-0.5">4</span>
              <span class="text-sm text-slate-700">Menganalisis persilangan <strong>dihibrid</strong> berdasarkan <strong>Hukum Mendel II</strong>.</span>
            </li>
          </ul>
        </div>

        <!-- Form Identitas Peserta Didik -->
        <div class="lg:col-span-5 bg-white rounded-3xl border border-slate-200 shadow-sm p-6 flex flex-col justify-between space-y-5">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-2xl bg-purple-100 text-purple-700 flex items-center justify-center">
                <i data-lucide="user-check" class="w-5 h-5"></i>
              </div>
              <div>
                <h3 class="text-lg font-bold text-slate-900">Identitas Peserta Didik</h3>
                <p class="text-xs text-slate-500">Lengkapi sebelum memulai kegiatan belajar</p>
              </div>
            </div>

            <div class="space-y-3.5">
              <div>
                <label for="input-nama" class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap</label>
                <input type="text" id="input-nama" data-save="nama" placeholder="Contoh: Siti Rahmawati" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-purple-500 transition" />
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label for="input-kelas" class="block text-xs font-semibold text-slate-700 mb-1">Kelas</label>
                  <input type="text" id="input-kelas" data-save="kelas" placeholder="Contoh: IX-A" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-purple-500 transition" />
                </div>
                <div>
                  <label for="input-kelompok" class="block text-xs font-semibold text-slate-700 mb-1">Kelompok</label>
                  <input type="text" id="input-kelompok" data-save="kelompok" placeholder="Contoh: Kelompok 2" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-purple-500 transition" />
                </div>
              </div>
            </div>
          </div>

          <button type="button" onclick="startLearning()" class="w-full inline-flex items-center justify-center gap-2 bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700 text-white font-bold py-3.5 px-6 rounded-2xl shadow-md hover:shadow-lg transition active:scale-[0.98]">
            <span>Mulai Belajar</span>
            <i data-lucide="arrow-right" class="w-5 h-5"></i>
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== STEP 1: STIMULATION ==================== -->
    <section id="step-stimulation" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <span class="w-10 h-10 rounded-2xl bg-blue-600 text-white font-extrabold flex items-center justify-center">1</span>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Stimulation (Pemberian Rangsangan)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Amati ilustrasi dan bacaan berikut dengan saksama</p>
            </div>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-blue-700 bg-blue-50 border border-blue-200 px-3 py-1.5 rounded-full">
            <i data-lucide="lightbulb" class="w-3.5 h-3.5"></i> Sintaks 1 dari 6
          </span>
        </div>

        <!-- Petunjuk -->
        <div class="bg-blue-50 border-l-4 border-blue-600 rounded-r-2xl p-4 text-sm text-blue-900">
          <strong>Petunjuk Pengerjaan:</strong> Perhatikan gambar variasi biji tanaman kacang ercis dan bacalah kisah singkat percobaan Gregor Mendel di bawah ini. Kemudian, jawablah tiga pertanyaan pemantik berdasarkan pengamatanmu!
        </div>

        <!-- Ilustrasi 4 Variasi Biji Kacang Ercis -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <!-- Bulat Kuning -->
          <div class="bg-gradient-to-b from-amber-50 to-white border border-amber-200 rounded-2xl p-4 text-center space-y-2 hover:shadow-md transition">
            <svg viewBox="0 0 100 100" class="w-20 h-20 mx-auto">
              <circle cx="50" cy="50" r="38" fill="#facc15" stroke="#ca8a04" stroke-width="4"/>
              <ellipse cx="38" cy="36" rx="10" ry="6" fill="#fef08a" transform="rotate(-25 38 36)"/>
            </svg>
            <h4 class="font-bold text-slate-800 text-sm">Bulat Kuning</h4>
            <p class="text-xs text-slate-500 font-medium">Dominan penuh (B_K_)</p>
          </div>
          <!-- Bulat Hijau -->
          <div class="bg-gradient-to-b from-emerald-50 to-white border border-emerald-200 rounded-2xl p-4 text-center space-y-2 hover:shadow-md transition">
            <svg viewBox="0 0 100 100" class="w-20 h-20 mx-auto">
              <circle cx="50" cy="50" r="38" fill="#22c55e" stroke="#15803d" stroke-width="4"/>
              <ellipse cx="38" cy="36" rx="10" ry="6" fill="#bbf7d0" transform="rotate(-25 38 36)"/>
            </svg>
            <h4 class="font-bold text-slate-800 text-sm">Bulat Hijau</h4>
            <p class="text-xs text-slate-500 font-medium">Kombinasi (B_kk)</p>
          </div>
          <!-- Keriput Kuning -->
          <div class="bg-gradient-to-b from-yellow-50 to-white border border-yellow-200 rounded-2xl p-4 text-center space-y-2 hover:shadow-md transition">
            <svg viewBox="0 0 100 100" class="w-20 h-20 mx-auto">
              <path d="M50,12 C62,10 68,18 78,22 C88,28 90,42 86,52 C92,64 82,78 72,82 C62,90 48,88 38,84 C26,88 18,74 14,64 C10,52 16,40 16,30 C22,18 36,16 50,12 Z" fill="#eab308" stroke="#a16207" stroke-width="4"/>
              <path d="M32,42 Q46,52 54,40" fill="none" stroke="#a16207" stroke-width="2.5" stroke-linecap="round"/>
              <path d="M40,62 Q58,54 68,66" fill="none" stroke="#a16207" stroke-width="2.5" stroke-linecap="round"/>
            </svg>
            <h4 class="font-bold text-slate-800 text-sm">Keriput Kuning</h4>
            <p class="text-xs text-slate-500 font-medium">Kombinasi (bbK_)</p>
          </div>
          <!-- Keriput Hijau -->
          <div class="bg-gradient-to-b from-green-50 to-white border border-green-200 rounded-2xl p-4 text-center space-y-2 hover:shadow-md transition">
            <svg viewBox="0 0 100 100" class="w-20 h-20 mx-auto">
              <path d="M50,12 C62,10 68,18 78,22 C88,28 90,42 86,52 C92,64 82,78 72,82 C62,90 48,88 38,84 C26,88 18,74 14,64 C10,52 16,40 16,30 C22,18 36,16 50,12 Z" fill="#16a34a" stroke="#14532d" stroke-width="4"/>
              <path d="M32,42 Q46,52 54,40" fill="none" stroke="#14532d" stroke-width="2.5" stroke-linecap="round"/>
              <path d="M40,62 Q58,54 68,66" fill="none" stroke="#14532d" stroke-width="2.5" stroke-linecap="round"/>
            </svg>
            <h4 class="font-bold text-slate-800 text-sm">Keriput Hijau</h4>
            <p class="text-xs text-slate-500 font-medium">Resesif penuh (bbkk)</p>
          </div>
        </div>

        <!-- Bacaan Singkat -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 sm:p-6 space-y-3">
          <div class="flex items-center gap-2 text-purple-700 font-bold">
            <i data-lucide="book-open-text" class="w-5 h-5"></i>
            <h3>Mengapa Gregor Mendel Memilih Kacang Ercis (<em>Pisum sativum</em>)?</h3>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">
            Pada abad ke-19, <strong>Gregor Johann Mendel</strong> (dikenal sebagai <em>Bapak Genetika</em>) melakukan percobaan persilangan pada tanaman kacang ercis di kebun biaranya. Ia mengamati mengapa tanaman kacang ercis memiliki sifat yang sangat beragam, seperti biji bulat vs. keriput dan warna kuning vs. hijau.
          </p>
          <div class="grid sm:grid-cols-2 gap-2.5 pt-1 text-xs sm:text-sm text-slate-700">
            <div class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200"><i data-lucide="check" class="w-4 h-4 text-emerald-600 shrink-0"></i> Memiliki pasangan sifat kontras yang mudah diamati</div>
            <div class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200"><i data-lucide="check" class="w-4 h-4 text-emerald-600 shrink-0"></i> Daur hidup pendek dan mudah ditanam</div>
            <div class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200"><i data-lucide="check" class="w-4 h-4 text-emerald-600 shrink-0"></i> Mampu melakukan penyerbukan sendiri (<em>autogami</em>)</div>
            <div class="flex items-center gap-2 bg-white p-2.5 rounded-xl border border-slate-200"><i data-lucide="check" class="w-4 h-4 text-emerald-600 shrink-0"></i> Menghasilkan banyak keturunan dalam sekali persilangan</div>
          </div>
        </div>

        <!-- 3 Pertanyaan Pemantik -->
        <div class="space-y-4">
          <h3 class="text-base font-bold text-slate-900 flex items-center gap-2">
            <i data-lucide="help-circle" class="w-5 h-5 text-blue-600"></i> Pertanyaan Pemantik
          </h3>
          <div class="space-y-4">
            <div class="p-4 rounded-2xl border border-slate-200 bg-white space-y-2">
              <label for="stim-1" class="block text-sm font-semibold text-slate-800">1. Mengapa tanaman kacang ercis dapat memiliki bentuk dan warna biji yang berbeda?</label>
              <textarea id="stim-1" data-save="stim1" rows="2" placeholder="Tuliskan pendapatmu di sini..." class="w-full p-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition"></textarea>
            </div>
            <div class="p-4 rounded-2xl border border-slate-200 bg-white space-y-2">
              <label for="stim-2" class="block text-sm font-semibold text-slate-800">2. Mengapa keturunan dapat memiliki sifat yang mirip dengan induknya?</label>
              <textarea id="stim-2" data-save="stim2" rows="2" placeholder="Tuliskan pendapatmu di sini..." class="w-full p-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition"></textarea>
            </div>
            <div class="p-4 rounded-2xl border border-slate-200 bg-white space-y-2">
              <label for="stim-3" class="block text-sm font-semibold text-slate-800">3. Apakah semua keturunan memiliki sifat yang sama dengan induknya?</label>
              <textarea id="stim-3" data-save="stim3" rows="2" placeholder="Tuliskan pendapatmu di sini..." class="w-full p-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 transition"></textarea>
            </div>
          </div>
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Selanjutnya <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 2: PROBLEM STATEMENT ==================== -->
    <section id="step-problem" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <span class="w-10 h-10 rounded-2xl bg-indigo-600 text-white font-extrabold flex items-center justify-center">2</span>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Problem Statement (Identifikasi Masalah)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Rumuskan masalah dan susun dugaan sementara (hipotesis)</p>
            </div>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-indigo-700 bg-indigo-50 border border-indigo-200 px-3 py-1.5 rounded-full">
            <i data-lucide="compass" class="w-3.5 h-3.5"></i> Sintaks 2 dari 6
          </span>
        </div>

        <div class="bg-indigo-50 border-l-4 border-indigo-600 rounded-r-2xl p-4 text-sm text-indigo-900">
          <strong>Petunjuk Pengerjaan:</strong> Berdasarkan fenomena variasi biji kacang ercis pada tahap sebelumnya, diskusikan bersama kelompokmu untuk menuliskan rumusan masalah dan dugaan sementara (hipotesis).
        </div>

        <!-- Kotak Pertanyaan Utama -->
        <div class="rounded-2xl bg-gradient-to-r from-blue-600 to-purple-600 text-white p-6 shadow-md">
          <p class="text-xs uppercase tracking-wider font-bold text-blue-100 mb-1.5">Pertanyaan Utama Penyelidikan</p>
          <p class="text-lg sm:text-xl font-bold leading-snug">
            “Bagaimana cara menentukan kemungkinan sifat yang muncul pada keturunan melalui persilangan monohibrid dan dihibrid?”
          </p>
        </div>

        <!-- Form Rumusan & Hipotesis -->
        <div class="grid md:grid-cols-2 gap-5">
          <div class="p-5 rounded-2xl border border-slate-200 bg-slate-50/70 space-y-2.5">
            <label for="prob-rumusan" class="flex items-center gap-2 text-sm font-bold text-slate-800">
              <i data-lucide="help-circle" class="w-4 h-4 text-blue-600"></i> Rumusan Masalah
            </label>
            <p class="text-xs text-slate-500">Tuliskan pertanyaan penelitian dengan kalimat yang jelas (contoh: dimulai dengan “Bagaimana...” atau “Apakah...”).</p>
            <textarea id="prob-rumusan" data-save="probRumusan" rows="5" placeholder="Tuliskan rumusan masalah kelompokmu di sini..." class="w-full p-3.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 transition"></textarea>
          </div>

          <div class="p-5 rounded-2xl border border-slate-200 bg-slate-50/70 space-y-2.5">
            <label for="prob-hipotesis" class="flex items-center gap-2 text-sm font-bold text-slate-800">
              <i data-lucide="sparkles" class="w-4 h-4 text-purple-600"></i> Dugaan Sementara (Hipotesis)
            </label>
            <p class="text-xs text-slate-500">Tuliskan jawaban sementara yang menurutmu akan terbukti setelah melakukan analisis persilangan.</p>
            <textarea id="prob-hipotesis" data-save="probHipotesis" rows="5" placeholder="Tuliskan hipotesis kelompokmu di sini..." class="w-full p-3.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-purple-500 transition"></textarea>
          </div>
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Selanjutnya <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 3: DATA COLLECTION ==================== -->
    <section id="step-data" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <span class="w-10 h-10 rounded-2xl bg-purple-600 text-white font-extrabold flex items-center justify-center">3</span>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Data Collection (Pengumpulan Data)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Pelajari kartu informasi genetika &amp; selesaikan aktivitas mencocokkan</p>
            </div>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-purple-700 bg-purple-50 border border-purple-200 px-3 py-1.5 rounded-full">
            <i data-lucide="layers" class="w-3.5 h-3.5"></i> Sintaks 3 dari 6
          </span>
        </div>

        <div class="bg-purple-50 border-l-4 border-purple-600 rounded-r-2xl p-4 text-sm text-purple-900">
          <strong>Petunjuk Pengerjaan:</strong> Klik setiap kartu informasi di bawah ini untuk membaliknya dan membaca penjelasan istilah genetika. Setelah itu, kerjakan aktivitas mencocokkan istilah!
        </div>

        <!-- Flip Cards Istilah Genetika -->
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
          <!-- Card 1 -->
          <div class="flip-card" onclick="this.classList.toggle('flipped')">
            <div class="flip-card-inner">
              <div class="flip-card-front bg-gradient-to-br from-blue-600 to-blue-700 text-white shadow-md">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-xs font-semibold uppercase bg-white/20 px-2.5 py-0.5 rounded-full">Kartu 1</span>
                  <i data-lucide="rotate-cw" class="w-4 h-4 opacity-80"></i>
                </div>
                <h3 class="text-lg font-extrabold">Gen &amp; Alel</h3>
                <p class="text-xs text-blue-100 mt-1">Klik untuk membalik kartu</p>
              </div>
              <div class="flip-card-back bg-blue-50 border-2 border-blue-200 text-slate-800 shadow-inner">
                <p class="text-xs leading-relaxed"><strong>Gen:</strong> Unit pembawa sifat keturunan berupa segmen DNA pada kromosom.</p>
                <p class="text-xs leading-relaxed mt-2"><strong>Alel:</strong> Variasi/bentuk alternatif dari suatu gen (contoh: <strong>B</strong> untuk bulat, <strong>b</strong> untuk keriput).</p>
              </div>
            </div>
          </div>

          <!-- Card 2 -->
          <div class="flip-card" onclick="this.classList.toggle('flipped')">
            <div class="flip-card-inner">
              <div class="flip-card-front bg-gradient-to-br from-indigo-600 to-indigo-700 text-white shadow-md">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-xs font-semibold uppercase bg-white/20 px-2.5 py-0.5 rounded-full">Kartu 2</span>
                  <i data-lucide="rotate-cw" class="w-4 h-4 opacity-80"></i>
                </div>
                <h3 class="text-lg font-extrabold">Genotipe &amp; Fenotipe</h3>
                <p class="text-xs text-indigo-100 mt-1">Klik untuk membalik kartu</p>
              </div>
              <div class="flip-card-back bg-indigo-50 border-2 border-indigo-200 text-slate-800 shadow-inner">
                <p class="text-xs leading-relaxed"><strong>Genotipe:</strong> Susunan genetik/simbol huruf (contoh: <strong>BB, Bb, bb</strong>).</p>
                <p class="text-xs leading-relaxed mt-2"><strong>Fenotipe:</strong> Sifat fisik yang tampak dan dapat diamati (contoh: <strong>Bulat, Keriput, Kuning</strong>).</p>
              </div>
            </div>
          </div>

          <!-- Card 3 -->
          <div class="flip-card" onclick="this.classList.toggle('flipped')">
            <div class="flip-card-inner">
              <div class="flip-card-front bg-gradient-to-br from-purple-600 to-purple-700 text-white shadow-md">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-xs font-semibold uppercase bg-white/20 px-2.5 py-0.5 rounded-full">Kartu 3</span>
                  <i data-lucide="rotate-cw" class="w-4 h-4 opacity-80"></i>
                </div>
                <h3 class="text-lg font-extrabold">Dominan &amp; Resesif</h3>
                <p class="text-xs text-purple-100 mt-1">Klik untuk membalik kartu</p>
              </div>
              <div class="flip-card-back bg-purple-50 border-2 border-purple-200 text-slate-800 shadow-inner">
                <p class="text-xs leading-relaxed"><strong>Dominan:</strong> Sifat kuat yang menutupi sifat pasangannya (huruf kapital: <strong>B, K</strong>).</p>
                <p class="text-xs leading-relaxed mt-2"><strong>Resesif:</strong> Sifat lemah yang tertutup oleh alel dominan (huruf kecil: <strong>b, k</strong>).</p>
              </div>
            </div>
          </div>

          <!-- Card 4 -->
          <div class="flip-card" onclick="this.classList.toggle('flipped')">
            <div class="flip-card-inner">
              <div class="flip-card-front bg-gradient-to-br from-violet-600 to-purple-800 text-white shadow-md">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-xs font-semibold uppercase bg-white/20 px-2.5 py-0.5 rounded-full">Kartu 4</span>
                  <i data-lucide="rotate-cw" class="w-4 h-4 opacity-80"></i>
                </div>
                <h3 class="text-lg font-extrabold">Homozigot &amp; Heterozigot</h3>
                <p class="text-xs text-violet-100 mt-1">Klik untuk membalik kartu</p>
              </div>
              <div class="flip-card-back bg-violet-50 border-2 border-violet-200 text-slate-800 shadow-inner">
                <p class="text-xs leading-relaxed"><strong>Homozigot:</strong> Pasangan alel sama (<strong>BB</strong> atau <strong>bb</strong>).</p>
                <p class="text-xs leading-relaxed mt-2"><strong>Heterozigot:</strong> Pasangan alel berbeda (<strong>Bb</strong> atau <strong>Kk</strong>).</p>
              </div>
            </div>
          </div>

          <!-- Card 5 -->
          <div class="flip-card sm:col-span-2 lg:col-span-2" onclick="this.classList.toggle('flipped')">
            <div class="flip-card-inner">
              <div class="flip-card-front bg-gradient-to-br from-sky-600 to-indigo-700 text-white shadow-md">
                <div class="flex items-center justify-between mb-2">
                  <span class="text-xs font-semibold uppercase bg-white/20 px-2.5 py-0.5 rounded-full">Kartu 5</span>
                  <i data-lucide="rotate-cw" class="w-4 h-4 opacity-80"></i>
                </div>
                <h3 class="text-lg font-extrabold">Parental (P), Gamet (G), &amp; Filial (F)</h3>
                <p class="text-xs text-sky-100 mt-1">Klik untuk membalik kartu</p>
              </div>
              <div class="flip-card-back bg-sky-50 border-2 border-sky-200 text-slate-800 shadow-inner">
                <div class="grid sm:grid-cols-3 gap-2 text-xs leading-relaxed">
                  <div><strong>Parental (P):</strong> Induk yang disilangkan pada awal persilangan.</div>
                  <div><strong>Gamet (G):</strong> Sel kelamin hasil pembelahan meiosis yang membawa separuh alel (misal: B, b).</div>
                  <div><strong>Filial (F):</strong> Keturunan hasil persilangan (F1 = keturunan pertama, F2 = kedua).</div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Diagram Alur Persilangan SVG -->
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5">
          <h3 class="text-sm font-bold text-slate-800 mb-3 flex items-center gap-2">
            <i data-lucide="git-merge" class="w-4 h-4 text-blue-600"></i> Contoh Diagram Alur Persilangan Monohibrid
          </h3>
          <svg viewBox="0 0 640 130" class="w-full max-w-2xl mx-auto h-auto">
            <!-- Parental 1 -->
            <rect x="20" y="18" width="150" height="44" rx="12" fill="#dbeafe" stroke="#2563eb" stroke-width="2"/>
            <text x="95" y="38" text-anchor="middle" font-size="12" font-weight="700" fill="#1e3a8a">P: Bulat (BB)</text>
            <text x="95" y="54" text-anchor="middle" font-size="10" fill="#2563eb">Homozigot Dominan</text>
            <!-- Cross Symbol -->
            <text x="205" y="46" text-anchor="middle" font-size="22" font-weight="800" fill="#7c3aed">×</text>
            <!-- Parental 2 -->
            <rect x="240" y="18" width="150" height="44" rx="12" fill="#f3e8ff" stroke="#7c3aed" stroke-width="2"/>
            <text x="315" y="38" text-anchor="middle" font-size="12" font-weight="700" fill="#581c87">P: Keriput (bb)</text>
            <text x="315" y="54" text-anchor="middle" font-size="10" fill="#7c3aed">Homozigot Resesif</text>
            <!-- Arrows to Gametes -->
            <line x1="95" y1="62" x2="155" y2="90" stroke="#64748b" stroke-width="2"/>
            <line x1="315" y1="62" x2="255" y2="90" stroke="#64748b" stroke-width="2"/>
            <!-- Gametes -->
            <circle cx="165" cy="95" r="18" fill="#2563eb"/>
            <text x="165" y="100" text-anchor="middle" font-size="13" font-weight="800" fill="#ffffff">B</text>
            <circle cx="245" cy="95" r="18" fill="#7c3aed"/>
            <text x="245" y="100" text-anchor="middle" font-size="13" font-weight="800" fill="#ffffff">b</text>
            <!-- Arrow to F1 -->
            <line x1="395" y1="95" x2="435" y2="95" stroke="#0f172a" stroke-width="2.5" stroke-dasharray="4 3"/>
            <text x="330" y="99" text-anchor="middle" font-size="12" font-weight="700" fill="#475569">Menghasilkan →</text>
            <!-- F1 -->
            <rect x="445" y="64" width="175" height="58" rx="14" fill="#dcfce7" stroke="#16a34a" stroke-width="2.5"/>
            <text x="532" y="88" text-anchor="middle" font-size="13" font-weight="800" fill="#14532d">F1: Bb (100%)</text>
            <text x="532" y="106" text-anchor="middle" font-size="11" font-weight="600" fill="#166534">Fenotipe: Biji Bulat</text>
          </svg>
        </div>

        <!-- Aktivitas Mencocokkan Istilah Genetika -->
        <div class="border border-slate-200 rounded-2xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-base font-bold text-slate-900">Aktivitas: Mencocokkan Istilah Genetika</h3>
              <p class="text-xs text-slate-500">Pilih pengertian yang paling tepat untuk setiap istilah di bawah ini.</p>
            </div>
            <span id="match-score-badge" class="hidden text-xs font-bold px-3 py-1.5 rounded-full"></span>
          </div>

          <div id="matching-container" class="grid md:grid-cols-2 gap-3">
            <!-- Diisi via JS -->
          </div>

          <div class="flex flex-wrap items-center gap-3 pt-2">
            <button type="button" onclick="checkMatching()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
              <i data-lucide="check-circle" class="w-4 h-4"></i> Periksa Pencocokan
            </button>
            <div id="match-feedback" class="text-sm font-medium text-slate-600"></div>
          </div>
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Selanjutnya <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 4: DATA PROCESSING ==================== -->
    <section id="step-processing" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-8">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <span class="w-10 h-10 rounded-2xl bg-violet-600 text-white font-extrabold flex items-center justify-center">4</span>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Data Processing (Pengolahan Data)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Isi tabel Punnett interaktif untuk persilangan monohibrid dan dihibrid</p>
            </div>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-violet-700 bg-violet-50 border border-violet-200 px-3 py-1.5 rounded-full">
            <i data-lucide="table-2" class="w-3.5 h-3.5"></i> Sintaks 4 dari 6
          </span>
        </div>

        <div class="bg-violet-50 border-l-4 border-violet-600 rounded-r-2xl p-4 text-sm text-violet-900">
          <strong>Petunjuk Pengerjaan:</strong> Lengkapi kotak-kotak tabel Punnett sesuai kombinasi gamet induk (tulis huruf dominan/kapital di depan huruf resesif/kecil, misalnya <strong>Bb</strong> atau <strong>BbKk</strong>). Klik tombol periksa untuk melihat hasil validasi otomatis!
        </div>

        <!-- AKTIVITAS 1: MONOHIBRID -->
        <div class="border border-blue-200 rounded-2xl overflow-hidden shadow-sm">
          <div class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white px-5 py-3.5 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="font-bold text-base">Aktivitas 1: Persilangan Monohibrid (Hukum Mendel I)</h3>
              <p class="text-xs text-blue-100">Bulat Homozigot Dominan (BB) &times; Keriput Homozigot Resesif (bb)</p>
            </div>
            <span id="mono-badge" class="hidden text-xs font-bold px-3 py-1 rounded-full bg-white/20"></span>
          </div>

          <div class="p-5 space-y-5 bg-white">
            <div class="grid md:grid-cols-2 gap-6 items-center">
              <!-- Info & Punnett 2x2 -->
              <div class="space-y-3">
                <div class="text-sm text-slate-700 bg-blue-50 p-3 rounded-xl border border-blue-100">
                  <p><strong>Parental (P):</strong> <span class="font-mono font-bold text-blue-700">BB</span> (Bulat) &times; <span class="font-mono font-bold text-purple-700">bb</span> (Keriput)</p>
                  <p><strong>Gamet (G):</strong> Induk 1 = <span class="font-mono font-bold">B, B</span> &nbsp;|&nbsp; Induk 2 = <span class="font-mono font-bold">b, b</span></p>
                </div>

                <div class="overflow-x-auto">
                  <table class="w-full max-w-xs mx-auto border-collapse text-center">
                    <thead>
                      <tr>
                        <th class="w-16 h-12 bg-slate-100 border border-slate-300 text-xs font-bold text-slate-600">♀ / ♂</th>
                        <th class="w-24 h-12 bg-blue-100 border border-slate-300 text-sm font-extrabold text-blue-800">B</th>
                        <th class="w-24 h-12 bg-blue-100 border border-slate-300 text-sm font-extrabold text-blue-800">B</th>
                      </tr>
                    </thead>
                    <tbody>
                      <tr>
                        <th class="h-14 bg-purple-100 border border-slate-300 text-sm font-extrabold text-purple-800">b</th>
                        <td class="border border-slate-300 p-1.5">
                          <input type="text" id="mono-0" data-save="mono0" maxlength="4" placeholder="?" class="punnett-input w-full h-11 text-center font-mono font-bold text-sm rounded-lg border-2 border-slate-200 transition" />
                        </td>
                        <td class="border border-slate-300 p-1.5">
                          <input type="text" id="mono-1" data-save="mono1" maxlength="4" placeholder="?" class="punnett-input w-full h-11 text-center font-mono font-bold text-sm rounded-lg border-2 border-slate-200 transition" />
                        </td>
                      </tr>
                      <tr>
                        <th class="h-14 bg-purple-100 border border-slate-300 text-sm font-extrabold text-purple-800">b</th>
                        <td class="border border-slate-300 p-1.5">
                          <input type="text" id="mono-2" data-save="mono2" maxlength="4" placeholder="?" class="punnett-input w-full h-11 text-center font-mono font-bold text-sm rounded-lg border-2 border-slate-200 transition" />
                        </td>
                        <td class="border border-slate-300 p-1.5">
                          <input type="text" id="mono-3" data-save="mono3" maxlength="4" placeholder="?" class="punnett-input w-full h-11 text-center font-mono font-bold text-sm rounded-lg border-2 border-slate-200 transition" />
                        </td>
                      </tr>
                    </tbody>
                  </table>
                </div>
              </div>

              <!-- Input Analisis Hasil F1 -->
              <div class="space-y-3.5 bg-slate-50 p-4 rounded-2xl border border-slate-200">
                <div>
                  <label for="mono-genotipe" class="block text-xs font-bold text-slate-700 mb-1">Hasil Genotipe Keturunan F1:</label>
                  <input type="text" id="mono-genotipe" data-save="monoGenotipe" placeholder="Contoh: 100% Bb" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
                </div>
                <div>
                  <label for="mono-fenotipe" class="block text-xs font-bold text-slate-700 mb-1">Perbandingan Fenotipe Keturunan F1:</label>
                  <input type="text" id="mono-fenotipe" data-save="monoFenotipe" placeholder="Contoh: 100% Bulat" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
                </div>
                <button type="button" onclick="checkMonohibrid()" class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm shadow-sm transition">
                  <i data-lucide="check-square" class="w-4 h-4"></i> Periksa Monohibrid
                </button>
                <div id="mono-feedback" class="text-xs font-medium text-slate-600"></div>
              </div>
            </div>
          </div>
        </div>

        <!-- AKTIVITAS 2: DIHIBRID -->
        <div class="border border-purple-200 rounded-2xl overflow-hidden shadow-sm">
          <div class="bg-gradient-to-r from-purple-600 to-indigo-700 text-white px-5 py-3.5 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="font-bold text-base">Aktivitas 2: Persilangan Dihibrid (Hukum Mendel II)</h3>
              <p class="text-xs text-purple-100">P1: Bulat Kuning (BBKK) &times; Keriput Hijau (bbkk) &rarr; F1: BbKk &rarr; F2: BbKk &times; BbKk</p>
            </div>
            <span id="di-badge" class="hidden text-xs font-bold px-3 py-1 rounded-full bg-white/20"></span>
          </div>

          <div class="p-5 space-y-5 bg-white">
            <div class="text-sm text-slate-700 bg-purple-50 p-3.5 rounded-xl border border-purple-100 flex flex-wrap justify-between gap-2">
              <p><strong>Kombinasi Gamet F1 (BbKk):</strong> <span class="font-mono font-bold text-purple-700">BK, Bk, bK, bk</span></p>
              <p class="text-xs text-purple-800 self-center">Aturan penulisan: <strong>B/b</strong> sebelum <strong>K/k</strong>, huruf besar di depan huruf kecil (cth: BbKk).</p>
            </div>

            <!-- Tabel Punnett 4x4 -->
            <div class="overflow-x-auto pb-2">
              <table class="w-full min-w-[420px] border-collapse text-center">
                <thead>
                  <tr>
                    <th class="w-16 h-11 bg-slate-100 border border-slate-300 text-xs font-bold text-slate-600">♀ / ♂</th>
                    <th class="h-11 bg-blue-100 border border-slate-300 text-sm font-extrabold text-blue-800">BK</th>
                    <th class="h-11 bg-blue-100 border border-slate-300 text-sm font-extrabold text-blue-800">Bk</th>
                    <th class="h-11 bg-blue-100 border border-slate-300 text-sm font-extrabold text-blue-800">bK</th>
                    <th class="h-11 bg-blue-100 border border-slate-300 text-sm font-extrabold text-blue-800">bk</th>
                  </tr>
                </thead>
                <tbody id="dihybrid-tbody">
                  <!-- Diisi via JS -->
                </tbody>
              </table>
            </div>

            <div class="flex flex-wrap gap-3">
              <button type="button" onclick="checkDihybrid()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-purple-600 hover:bg-purple-700 text-white font-semibold text-sm shadow-sm transition">
                <i data-lucide="check-square" class="w-4 h-4"></i> Periksa Tabel 4&times;4
              </button>
              <button type="button" onclick="fillDihybridHint()" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm border border-slate-300 transition">
                <i data-lucide="key-round" class="w-4 h-4"></i> Tampilkan Kunci / Bantuan
              </button>
            </div>
            <div id="di-feedback" class="text-sm font-medium text-slate-600"></div>

            <!-- Input Perbandingan Fenotipe F2 -->
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-3">
              <h4 class="text-sm font-bold text-slate-800">Hitung Jumlah Fenotipe Keturunan F2 (Total = 16):</h4>
              <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                <div>
                  <label for="f2-bk" class="block text-xs font-semibold text-slate-700 mb-1">Bulat Kuning</label>
                  <input type="number" min="0" max="16" id="f2-bk" data-save="f2BK" placeholder="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-center font-bold text-sm focus:outline-none focus:ring-2 focus:ring-purple-500" />
                </div>
                <div>
                  <label for="f2-bh" class="block text-xs font-semibold text-slate-700 mb-1">Bulat Hijau</label>
                  <input type="number" min="0" max="16" id="f2-bh" data-save="f2BH" placeholder="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-center font-bold text-sm focus:outline-none focus:ring-2 focus:ring-purple-500" />
                </div>
                <div>
                  <label for="f2-kk" class="block text-xs font-semibold text-slate-700 mb-1">Keriput Kuning</label>
                  <input type="number" min="0" max="16" id="f2-kk" data-save="f2KK" placeholder="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-center font-bold text-sm focus:outline-none focus:ring-2 focus:ring-purple-500" />
                </div>
                <div>
                  <label for="f2-kh" class="block text-xs font-semibold text-slate-700 mb-1">Keriput Hijau</label>
                  <input type="number" min="0" max="16" id="f2-kh" data-save="f2KH" placeholder="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-center font-bold text-sm focus:outline-none focus:ring-2 focus:ring-purple-500" />
                </div>
              </div>
              <div class="flex flex-wrap items-center gap-3">
                <button type="button" onclick="checkRatioF2()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-xs transition">
                  <i data-lucide="calculator" class="w-3.5 h-3.5"></i> Cek Perbandingan Fenotipe
                </button>
                <span id="ratio-feedback" class="text-xs font-semibold"></span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Selanjutnya <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 5: VERIFICATION ==================== -->
    <section id="step-verification" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <span class="w-10 h-10 rounded-2xl bg-sky-600 text-white font-extrabold flex items-center justify-center">5</span>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Verification (Pembuktian)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Periksa kembali hasil analisis dan buktikan hipotesismu</p>
            </div>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-sky-700 bg-sky-50 border border-sky-200 px-3 py-1.5 rounded-full">
            <i data-lucide="shield-check" class="w-3.5 h-3.5"></i> Sintaks 5 dari 6
          </span>
        </div>

        <div class="bg-sky-50 border-l-4 border-sky-600 rounded-r-2xl p-4 text-sm text-sky-900">
          <strong>Petunjuk Pengerjaan:</strong> Bandingkan hasil tabel Punnett yang kamu peroleh dengan prinsip <strong>Hukum Mendel I</strong> dan <strong>Hukum Mendel II</strong>, lalu tuliskan hasil analisis kelompokmu dan kesimpulan sementara.
        </div>

        <div class="space-y-4">
          <div class="p-4 rounded-2xl border border-slate-200 space-y-2">
            <label for="ver-analisis" class="block text-sm font-bold text-slate-800">1. Hasil Analisis Kelompok</label>
            <textarea id="ver-analisis" data-save="verAnalisis" rows="3" placeholder="Jelaskan temuan kelompokmu dari persilangan monohibrid dan dihibrid..." class="w-full p-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500"></textarea>
          </div>

          <div class="p-4 rounded-2xl border border-slate-200 space-y-2">
            <label for="ver-pertanyaan" class="block text-sm font-bold text-slate-800">2. Apakah hasil persilangan yang kalian peroleh sudah sesuai dengan prinsip Hukum Mendel I dan Hukum Mendel II? Mengapa?</label>
            <textarea id="ver-pertanyaan" data-save="verPertanyaan" rows="3" placeholder="Sertakan alasan ilmiah (misalnya tentang segregasi, asortasi bebas, dominan, resesif, atau perbandingan 9:3:3:1)..." class="w-full p-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500"></textarea>
          </div>

          <div class="p-4 rounded-2xl border border-slate-200 space-y-2">
            <label for="ver-kesimpulan" class="block text-sm font-bold text-slate-800">3. Kesimpulan Sementara</label>
            <textarea id="ver-kesimpulan" data-save="verKesimpulan" rows="2" placeholder="Tuliskan kesimpulan sementara dari pembuktian ini..." class="w-full p-3 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500"></textarea>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <button type="button" onclick="checkVerification()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-sky-600 to-blue-600 text-white font-semibold text-sm shadow-sm hover:from-sky-700 hover:to-blue-700 transition">
            <i data-lucide="search-check" class="w-4 h-4"></i> Periksa Jawaban Verifikasi
          </button>
        </div>

        <div id="ver-feedback" class="hidden rounded-2xl p-4 text-sm border"></div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Selanjutnya <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 6: GENERALIZATION ==================== -->
    <section id="step-generalization" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <span class="w-10 h-10 rounded-2xl bg-emerald-600 text-white font-extrabold flex items-center justify-center">6</span>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Generalization (Menarik Kesimpulan)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Simpulkan seluruh konsep yang telah kamu pelajari</p>
            </div>
          </div>
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-full">
            <i data-lucide="award" class="w-3.5 h-3.5"></i> Sintaks 6 dari 6
          </span>
        </div>

        <div class="bg-emerald-50 border-l-4 border-emerald-600 rounded-r-2xl p-4 text-sm text-emerald-900">
          <strong>Petunjuk Pengerjaan:</strong> Berdasarkan seluruh rangkaian kegiatan Discovery Learning yang telah dilakukan, tuliskan kesimpulan akhir pada tiga poin di bawah ini dengan bahasamu sendiri.
        </div>

        <div class="space-y-4">
          <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/60 space-y-2">
            <label for="gen-1" class="block text-sm font-bold text-slate-800">1. Perbedaan persilangan monohibrid dan dihibrid</label>
            <textarea id="gen-1" data-save="gen1" rows="3" placeholder="Tuliskan perbedaannya berdasarkan jumlah sifat beda yang diamati..." class="w-full p-3 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"></textarea>
          </div>
          <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/60 space-y-2">
            <label for="gen-2" class="block text-sm font-bold text-slate-800">2. Prinsip Hukum Mendel I dan Hukum Mendel II</label>
            <textarea id="gen-2" data-save="gen2" rows="3" placeholder="Jelaskan prinsip Hukum Mendel I (Segregasi) dan Hukum Mendel II (Asortasi Bebas)..." class="w-full p-3 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"></textarea>
          </div>
          <div class="p-4 rounded-2xl border border-slate-200 bg-slate-50/60 space-y-2">
            <label for="gen-3" class="block text-sm font-bold text-slate-800">3. Hubungan genotipe dan fenotipe terhadap sifat keturunan</label>
            <textarea id="gen-3" data-save="gen3" rows="3" placeholder="Bagaimana susunan genotipe menentukan sifat fisik (fenotipe) keturunan?" class="w-full p-3 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500"></textarea>
          </div>
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Lanjut ke Evaluasi <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 7: EVALUASI ==================== -->
    <section id="step-evaluasi" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-blue-600 to-purple-600 text-white flex items-center justify-center">
              <i data-lucide="clipboard-check" class="w-5 h-5"></i>
            </div>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Evaluasi (Kuis 10 Soal)</h2>
              <p class="text-xs sm:text-sm text-slate-500">Uji pemahamanmu mengenai Pewarisan Sifat &amp; Hukum Mendel</p>
            </div>
          </div>
          <span id="quiz-status-badge" class="text-xs font-bold text-purple-700 bg-purple-50 border border-purple-200 px-3 py-1.5 rounded-full">10 Soal Pilihan Ganda</span>
        </div>

        <!-- Result Banner Kuis -->
        <div id="quiz-result-banner" class="hidden rounded-2xl p-6 text-white bg-gradient-to-r from-blue-600 via-indigo-600 to-purple-600 shadow-md">
          <div class="flex flex-wrap items-center justify-between gap-4">
            <div class="space-y-1">
              <p class="text-xs uppercase tracking-wider font-semibold text-blue-100">Skor Akhir Evaluasi</p>
              <div class="flex items-baseline gap-2">
                <span id="quiz-score-val" class="text-4xl font-extrabold">0</span>
                <span class="text-lg text-blue-100">/ 100</span>
              </div>
              <p id="quiz-motivation" class="text-sm font-medium text-blue-50 pt-1"></p>
            </div>
            <div id="quiz-grade-badge" class="bg-white text-purple-700 font-extrabold text-lg px-5 py-2.5 rounded-2xl shadow-sm">
              Sangat Baik
            </div>
          </div>
        </div>

        <!-- Daftar 10 Soal -->
        <div id="quiz-container" class="space-y-4">
          <!-- Diisi via JS -->
        </div>

        <div class="flex flex-wrap items-center gap-3 pt-2">
          <button type="button" onclick="submitQuiz()" class="inline-flex items-center gap-2 px-6 py-3 rounded-2xl bg-gradient-to-r from-blue-600 to-purple-600 hover:from-blue-700 hover:to-purple-700 text-white font-bold text-sm shadow-md transition">
            <i data-lucide="send" class="w-4 h-4"></i> Selesai &amp; Periksa Jawaban
          </button>
          <button type="button" onclick="goToStep(8)" class="inline-flex items-center gap-2 px-5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm border border-slate-300 transition">
            Lihat Hasil Akhir <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </button>
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="nextStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
          Hasil Akhir <i data-lucide="arrow-right" class="w-4 h-4"></i>
        </button>
      </div>
    </section>

    <!-- ==================== STEP 8: HASIL AKHIR ==================== -->
    <section id="step-hasil" class="step-section space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6 print-card">
        <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-200 pb-4">
          <div class="flex items-center gap-3">
            <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-blue-600 to-purple-600 text-white flex items-center justify-center shadow-sm">
              <i data-lucide="file-check-2" class="w-6 h-6"></i>
            </div>
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900">Laporan Hasil Akhir E-LKPD</h2>
              <p class="text-xs sm:text-sm text-slate-500">Pewarisan Sifat (Hukum Mendel I &amp; II) &bull; IPA Kelas IX</p>
            </div>
          </div>
          <div class="flex flex-wrap gap-2 no-print">
            <button type="button" onclick="window.print()" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 text-white font-semibold text-xs sm:text-sm shadow-sm hover:from-blue-700 hover:to-purple-700 transition">
              <i data-lucide="printer" class="w-4 h-4"></i> Cetak / Simpan PDF
            </button>
            <button type="button" onclick="openResetModal()" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-rose-50 text-rose-700 border border-rose-200 font-semibold text-xs sm:text-sm hover:bg-rose-100 transition">
              <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Reset &amp; Ulangi
            </button>
          </div>
        </div>

        <!-- Identitas & Ringkasan Skor -->
        <div class="grid md:grid-cols-12 gap-4">
          <div class="md:col-span-6 bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-1.5 text-sm">
            <h3 class="font-bold text-slate-900 mb-2">Identitas Peserta Didik</h3>
            <p><span class="text-slate-500">Nama Lengkap:</span> <strong id="sum-nama">-</strong></p>
            <p><span class="text-slate-500">Kelas:</span> <strong id="sum-kelas">-</strong></p>
            <p><span class="text-slate-500">Kelompok:</span> <strong id="sum-kelompok">-</strong></p>
          </div>
          <div class="md:col-span-6 grid grid-cols-3 gap-3">
            <div class="bg-blue-50 border border-blue-200 rounded-2xl p-3 text-center flex flex-col justify-center">
              <span class="text-[11px] font-semibold text-blue-700 uppercase">Mencocokkan</span>
              <span id="sum-match" class="text-2xl font-extrabold text-blue-800 mt-1">-</span>
            </div>
            <div class="bg-purple-50 border border-purple-200 rounded-2xl p-3 text-center flex flex-col justify-center">
              <span class="text-[11px] font-semibold text-purple-700 uppercase">Punnett</span>
              <span id="sum-punnett" class="text-2xl font-extrabold text-purple-800 mt-1">-</span>
            </div>
            <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-3 text-center flex flex-col justify-center">
              <span class="text-[11px] font-semibold text-emerald-700 uppercase">Skor Kuis</span>
              <span id="sum-quiz" class="text-2xl font-extrabold text-emerald-800 mt-1">-</span>
            </div>
          </div>
        </div>

        <!-- Ringkasan Jawaban -->
        <div id="summary-answers-container" class="space-y-4">
          <!-- Diisi via JS -->
        </div>
      </div>

      <div class="step-footer-nav flex justify-between items-center pt-2">
        <button type="button" onclick="prevStep()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition">
          <i data-lucide="arrow-left" class="w-4 h-4"></i> Sebelumnya
        </button>
        <button type="button" onclick="goToStep(0)" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-slate-800 text-white font-semibold text-sm hover:bg-slate-900 transition">
          <i data-lucide="home" class="w-4 h-4"></i> Kembali ke Beranda
        </button>
      </div>
    </section>

  </main>

  <!-- Toast Notification -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none no-print"></div>

  <!-- Custom Reset Confirmation Modal (No alert/confirm) -->
  <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4 text-center">
      <div class="w-12 h-12 rounded-2xl bg-rose-100 text-rose-600 mx-auto flex items-center justify-center">
        <i data-lucide="alert-triangle" class="w-6 h-6"></i>
      </div>
      <h3 class="text-lg font-extrabold text-slate-900">Reset Semua Pengerjaan?</h3>
      <p class="text-sm text-slate-600">Seluruh jawaban, skor kuis, dan tabel Punnett yang tersimpan akan dihapus. Tindakan ini tidak dapat dibatalkan.</p>
      <div class="flex gap-3 pt-2">
        <button type="button" onclick="closeResetModal()" class="flex-1 py-2.5 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition">Batal</button>
        <button type="button" onclick="confirmResetAll()" class="flex-1 py-2.5 px-4 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-semibold text-sm transition">Ya, Reset</button>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 py-4 text-center text-xs text-slate-500 no-print">
    &copy; 2026 E-LKPD IPA SMP Kelas IX &bull; Materi Pewarisan Sifat (Hukum Mendel I &amp; II) &bull; Model Discovery Learning
  </footer>

  <!-- ==================== JAVASCRIPT ==================== -->
  <script>
    const STORAGE_KEY = 'elkpd_mendel_ix_v1';

    const STEPS = [
      { id: 'step-beranda', label: 'Beranda' },
      { id: 'step-stimulation', label: '1. Stimulation' },
      { id: 'step-problem', label: '2. Problem' },
      { id: 'step-data', label: '3. Data Collection' },
      { id: 'step-processing', label: '4. Data Processing' },
      { id: 'step-verification', label: '5. Verification' },
      { id: 'step-generalization', label: '6. Generalization' },
      { id: 'step-evaluasi', label: 'Evaluasi' },
      { id: 'step-hasil', label: 'Hasil Akhir' }
    ];

    const MATCH_ITEMS = [
      { id: 'gen', term: 'Gen', def: 'Unit pembawa sifat keturunan berupa segmen DNA pada kromosom.' },
      { id: 'alel', term: 'Alel', def: 'Variasi atau bentuk alternatif dari suatu gen pada lokus tertentu.' },
      { id: 'genotipe', term: 'Genotipe', def: 'Susunan genetik individu yang dilambangkan dengan huruf (misal: BB, Bb).' },
      { id: 'fenotipe', term: 'Fenotipe', def: 'Sifat fisik yang tampak dan dapat diamati (misal: biji bulat, warna kuning).' },
      { id: 'dominan', term: 'Dominan', def: 'Sifat kuat yang menutupi sifat pasangannya, ditulis dengan huruf kapital.' },
      { id: 'resesif', term: 'Resesif', def: 'Sifat lemah yang tertutup oleh alel dominan, ditulis dengan huruf kecil.' },
      { id: 'homozigot', term: 'Homozigot', def: 'Pasangan alel yang sama jenisnya (contoh: BB atau bb).' },
      { id: 'heterozigot', term: 'Heterozigot', def: 'Pasangan alel yang berbeda jenisnya (contoh: Bb atau Kk).' }
    ];

    const GAMETES = ['BK', 'Bk', 'bK', 'bk'];
    const DIHYBRID_ANSWER = [
      ['BBKK', 'BBKk', 'BbKK', 'BbKk'],
      ['BBKk', 'BBkk', 'BbKk', 'Bbkk'],
      ['BbKK', 'BbKk', 'bbKK', 'bbKk'],
      ['BbKk', 'Bbkk', 'bbKk', 'bbkk']
    ];

    const QUIZ_QUESTIONS = [
      {
        q: 'Ilmuwan yang dikenal sebagai Bapak Genetika karena percobaannya menggunakan tanaman kacang ercis adalah...',
        opts: ['Charles Darwin', 'Gregor Johann Mendel', 'Robert Hooke', 'Louis Pasteur'],
        ans: 1,
        exp: 'Gregor Johann Mendel melakukan percobaan persilangan pada tanaman kacang ercis (Pisum sativum) dan merumuskan hukum pewarisan sifat.'
      },
      {
        q: 'Salah satu alasan utama Gregor Mendel memilih kacang ercis (Pisum sativum) adalah...',
        opts: ['Hanya memiliki satu jenis sifat', 'Daur hidupnya sangat lama', 'Memiliki pasangan sifat kontras yang mudah diamati', 'Tidak dapat melakukan penyerbukan sendiri'],
        ans: 2,
        exp: 'Kacang ercis mudah diamati karena sifat kontrasnya jelas (bulat/keriput, kuning/hijau), berdaur hidup pendek, dan mudah disilangkan.'
      },
      {
        q: 'Sifat fisik yang tampak dan dapat diamati secara langsung pada suatu organisme disebut...',
        opts: ['Genotipe', 'Fenotipe', 'Alel', 'Homozigot'],
        ans: 1,
        exp: 'Fenotipe adalah sifat yang tampak (seperti biji bulat atau warna kuning), sedangkan genotipe adalah susunan gennya.'
      },
      {
        q: 'Pasangan alel yang terdiri atas huruf kapital dan huruf kecil (misalnya Bb) disebut...',
        opts: ['Homozigot dominan', 'Homozigot resesif', 'Heterozigot', 'Parental'],
        ans: 2,
        exp: 'Heterozigot memiliki dua alel yang berbeda untuk suatu sifat (satu dominan dan satu resesif).'
      },
      {
        q: 'Bunyi Hukum Mendel I (Hukum Segregasi) menyatakan bahwa...',
        opts: [
          'Alel-alel berpisah secara bebas saat pembentukan gamet',
          'Setiap induk hanya menurunkan sifat dominan',
          'Gen selalu bergabung menjadi satu saat fertilisasi',
          'Keturunan selalu identik dengan salah satu induk'
        ],
        ans: 0,
        exp: 'Hukum Mendel I menyatakan pasangan alel akan memisah secara bebas ketika terjadi pembentukan sel gamet.'
      },
      {
        q: 'Persilangan antara kacang ercis berbiji bulat (BB) dengan keriput (bb) akan menghasilkan keturunan F1 dengan genotipe dan fenotipe...',
        opts: ['100% BB (Bulat)', '50% Bb (Bulat), 50% bb (Keriput)', '100% Bb (Bulat)', '100% bb (Keriput)'],
        ans: 2,
        exp: 'Gamet induk adalah B dan b, sehingga seluruh F1 bergenotipe Bb dan berfenotipe bulat karena B dominan.'
      },
      {
        q: 'Persilangan dengan memperhatikan dua sifat beda sekaligus disebut persilangan...',
        opts: ['Monohibrid', 'Dihibrid', 'Trihibrid', 'Testcross'],
        ans: 1,
        exp: 'Persilangan dihibrid mengamati dua sifat beda (misalnya bentuk biji dan warna biji) berdasarkan Hukum Mendel II.'
      },
      {
        q: 'Macam gamet yang dapat dibentuk oleh individu bergenotipe BbKk adalah...',
        opts: ['BB, bb, KK, kk', 'BK, Bk, bK, bk', 'Bb dan Kk saja', 'BK dan bk saja'],
        ans: 1,
        exp: 'Menurut Hukum Asortasi Bebas, kombinasi gamet dari BbKk adalah BK, Bk, bK, dan bk.'
      },
      {
        q: 'Perbandingan fenotipe keturunan F2 pada persilangan dihibrid dominansi penuh (BbKk × BbKk) adalah...',
        opts: ['3 : 1', '1 : 2 : 1', '9 : 3 : 3 : 1', '1 : 1 : 1 : 1'],
        ans: 2,
        exp: 'Rasio fenotipe F2 dihibrid dominansi penuh adalah 9 Bulat Kuning : 3 Bulat Hijau : 3 Keriput Kuning : 1 Keriput Hijau.'
      },
      {
        q: 'Pada F2 persilangan BbKk × BbKk (total 16 individu), jumlah keturunan yang berfenotipe keriput hijau (bbkk) adalah...',
        opts: ['9 individu', '3 individu', '2 individu', '1 individu'],
        ans: 3,
        exp: 'Sifat resesif ganda (bbkk) hanya muncul pada 1 dari 16 kotak tabel Punnett 4×4.'
      }
    ];

    let state = {
      currentStep: 0,
      fields: {},
      matches: {},
      matchScore: null,
      monoChecked: false,
      monoScore: null,
      diChecked: false,
      diScore: null,
      quizAnswers: {},
      quizSubmitted: false,
      quizScore: null
    };

    // ==================== STORAGE ====================
    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          state = Object.assign(state, JSON.parse(saved));
        }
      } catch (e) {
        console.warn('Gagal memuat localStorage:', e);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        const ind = document.getElementById('save-indicator');
        if (ind) {
          ind.classList.remove('opacity-50');
          ind.innerHTML = '<i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i> Tersimpan otomatis';
          if (window.lucide) lucide.createIcons();
        }
      } catch (e) {
        console.warn('Gagal menyimpan localStorage:', e);
      }
      updateProgress();
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const color = type === 'success' ? 'bg-emerald-600' : type === 'error' ? 'bg-rose-600' : 'bg-slate-800';
      el.className = `${color} text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-xl shadow-lg pointer-events-auto transition-opacity duration-300`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 300);
      }, 2600);
    }

    // ==================== NAVIGATION ====================
    function renderTabs() {
      const wrap = document.getElementById('nav-tabs-wrapper');
      wrap.innerHTML = STEPS.map((s, idx) => {
        const isActive = idx === state.currentStep;
        const cls = isActive
          ? 'bg-gradient-to-r from-blue-600 to-purple-600 text-white shadow-sm'
          : 'bg-slate-100 text-slate-600 hover:bg-slate-200';
        return `<button type="button" onclick="goToStep(${idx})" class="whitespace-nowrap text-[11px] sm:text-xs font-semibold px-3 py-1.5 rounded-xl transition ${cls}">${s.label}</button>`;
      }).join('');
    }

    function goToStep(idx) {
      if (idx < 0 || idx >= STEPS.length) return;
      state.currentStep = idx;
      STEPS.forEach((s, i) => {
        const el = document.getElementById(s.id);
        if (el) el.classList.toggle('active', i === idx);
      });
      renderTabs();
      if (idx === 8) renderSummary();
      saveState();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function nextStep() { goToStep(state.currentStep + 1); }
    function prevStep() { goToStep(state.currentStep - 1); }

    function startLearning() {
      const nama = document.getElementById('input-nama').value.trim();
      if (!nama) {
        showToast('Silakan isi Nama Lengkap terlebih dahulu ya!', 'error');
        document.getElementById('input-nama').focus();
        return;
      }
      goToStep(1);
    }

    // ==================== PROGRESS ====================
    function updateProgress() {
      let done = 0;
      const total = 8;
      if (state.fields.nama && state.fields.kelas) done++;
      if (state.fields.stim1 || state.fields.stim2 || state.fields.stim3) done++;
      if (state.fields.probRumusan || state.fields.probHipotesis) done++;
      if (state.matchScore !== null) done++;
      if (state.monoChecked || state.diChecked) done++;
      if (state.fields.verAnalisis || state.fields.verPertanyaan) done++;
      if (state.fields.gen1 || state.fields.gen2 || state.fields.gen3) done++;
      if (state.quizSubmitted) done++;

      const pct = Math.round((done / total) * 100);
      document.getElementById('progress-bar').style.width = `${pct}%`;
      document.getElementById('progress-text').textContent = `${pct}%`;
    }

    // ==================== DATA COLLECTION: MATCHING ====================
    function renderMatching() {
      const container = document.getElementById('matching-container');
      const shuffledDefs = [...MATCH_ITEMS].map(i => ({ id: i.id, def: i.def }));
      container.innerHTML = MATCH_ITEMS.map((item, idx) => {
        const selectedVal = state.matches[item.id] || '';
        const options = shuffledDefs.map(d =>
          `<option value="${d.id}" ${selectedVal === d.id ? 'selected' : ''}>${d.def}</option>`
        ).join('');
        return `
          <div id="match-row-${item.id}" class="p-3.5 rounded-xl border border-slate-200 bg-slate-50/70 space-y-2 transition">
            <label for="match-sel-${item.id}" class="flex items-center gap-2 text-sm font-bold text-slate-800">
              <span class="w-5 h-5 rounded-md bg-purple-100 text-purple-700 text-xs flex items-center justify-center">${idx + 1}</span>
              ${item.term}
            </label>
            <select id="match-sel-${item.id}" onchange="state.matches['${item.id}'] = this.value; saveState();" class="w-full p-2.5 rounded-lg border border-slate-300 bg-white text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-purple-500">
              <option value="">-- Pilih pengertian yang tepat --</option>
              ${options}
            </select>
          </div>
        `;
      }).join('');
    }

    function checkMatching() {
      let correct = 0;
      MATCH_ITEMS.forEach(item => {
        const row = document.getElementById(`match-row-${item.id}`);
        const val = state.matches[item.id];
        row.classList.remove('border-emerald-400', 'bg-emerald-50', 'border-rose-400', 'bg-rose-50');
        if (val === item.id) {
          correct++;
          row.classList.add('border-emerald-400', 'bg-emerald-50');
        } else {
          row.classList.add('border-rose-400', 'bg-rose-50');
        }
      });
      const score = Math.round((correct / MATCH_ITEMS.length) * 100);
      state.matchScore = score;
      const badge = document.getElementById('match-score-badge');
      badge.classList.remove('hidden', 'bg-emerald-100', 'text-emerald-700', 'bg-amber-100', 'text-amber-700');
      badge.classList.add(score === 100 ? 'bg-emerald-100' : 'bg-amber-100', score === 100 ? 'text-emerald-700' : 'text-amber-700');
      badge.textContent = `Benar: ${correct}/${MATCH_ITEMS.length} (${score})`;
      document.getElementById('match-feedback').textContent = score === 100
        ? 'Hebat! Semua istilah genetika cocok dengan tepat.'
        : 'Ada yang belum tepat (ditandai merah). Silakan perbaiki dan periksa lagi!';
      saveState();
      showToast(`Pencocokan diperiksa: ${correct}/${MATCH_ITEMS.length} benar.`, score === 100 ? 'success' : 'info');
    }

    // ==================== DATA PROCESSING: PUNNETT ====================
    function renderDihybridTable() {
      const tbody = document.getElementById('dihybrid-tbody');
      tbody.innerHTML = GAMETES.map((rowGamete, r) => {
        const cells = GAMETES.map((colGamete, c) => {
          const key = `di_${r}_${c}`;
          const val = state.fields[key] || '';
          return `
            <td class="border border-slate-300 p-1">
              <input type="text" id="${key}" data-save="${key}" value="${val}" maxlength="4" placeholder="?" class="punnett-input w-full h-10 text-center font-mono font-bold text-xs sm:text-sm rounded-lg border-2 border-slate-200 transition" />
            </td>
          `;
        }).join('');
        return `
          <tr>
            <th class="h-12 bg-purple-100 border border-slate-300 text-sm font-extrabold text-purple-800">${rowGamete}</th>
            ${cells}
          </tr>
        `;
      }).join('');
    }

    function normalizeGenotype(str) {
      return (str || '').replace(/\s+/g, '');
    }

    function checkMonohibrid() {
      let correct = 0;
      for (let i = 0; i < 4; i++) {
        const inp = document.getElementById(`mono-${i}`);
        const val = normalizeGenotype(inp.value);
        inp.classList.remove('border-emerald-500', 'bg-emerald-50', 'border-rose-500', 'bg-rose-50');
        if (val === 'Bb' || val === 'bB') {
          correct++;
          inp.classList.add('border-emerald-500', 'bg-emerald-50');
        } else {
          inp.classList.add('border-rose-500', 'bg-rose-50');
        }
      }
      state.monoChecked = true;
      state.monoScore = Math.round((correct / 4) * 100);
      const badge = document.getElementById('mono-badge');
      badge.classList.remove('hidden');
      badge.textContent = `${correct}/4 Benar`;
      document.getElementById('mono-feedback').innerHTML = correct === 4
        ? '<span class="text-emerald-700 font-bold">Mantap! Semua kotak F1 adalah Bb (100% Bulat).</span>'
        : '<span class="text-rose-600 font-bold">Periksa kembali kotak berwarna merah. Kombinasi B dan b menghasilkan Bb.</span>';
      saveState();
    }

    function checkDihybrid() {
      let correct = 0;
      for (let r = 0; r < 4; r++) {
        for (let c = 0; c < 4; c++) {
          const inp = document.getElementById(`di_${r}_${c}`);
          const val = normalizeGenotype(inp.value);
          const expected = DIHYBRID_ANSWER[r][c];
          inp.classList.remove('border-emerald-500', 'bg-emerald-50', 'border-rose-500', 'bg-rose-50');
          if (val === expected) {
            correct++;
            inp.classList.add('border-emerald-500', 'bg-emerald-50');
          } else {
            inp.classList.add('border-rose-500', 'bg-rose-50');
          }
        }
      }
      state.diChecked = true;
      state.diScore = Math.round((correct / 16) * 100);
      const badge = document.getElementById('di-badge');
      badge.classList.remove('hidden');
      badge.textContent = `${correct}/16 Benar`;
      document.getElementById('di-feedback').innerHTML = correct === 16
        ? '<span class="text-emerald-700 font-bold">Luar biasa! Seluruh 16 kotak tabel Punnett dihibrid benar semua.</span>'
        : `<span class="text-rose-600 font-bold">${correct}/16 benar. Kotak merah perlu diperbaiki (pastikan huruf besar di depan, misal BbKk).</span>`;
      saveState();
    }

    function fillDihybridHint() {
      for (let r = 0; r < 4; r++) {
        for (let c = 0; c < 4; c++) {
          const key = `di_${r}_${c}`;
          const inp = document.getElementById(key);
          inp.value = DIHYBRID_ANSWER[r][c];
          state.fields[key] = DIHYBRID_ANSWER[r][c];
        }
      }
      checkDihybrid();
      showToast('Kunci tabel Punnett 4×4 telah ditampilkan.', 'info');
    }

    function checkRatioF2() {
      const bk = Number(document.getElementById('f2-bk').value);
      const bh = Number(document.getElementById('f2-bh').value);
      const kk = Number(document.getElementById('f2-kk').value);
      const kh = Number(document.getElementById('f2-kh').value);
      const fb = document.getElementById('ratio-feedback');
      if (bk === 9 && bh === 3 && kk === 3 && kh === 1) {
        fb.className = 'text-xs font-bold text-emerald-700';
        fb.textContent = 'Benar! Perbandingan fenotipe F2 adalah 9 : 3 : 3 : 1.';
        showToast('Perbandingan 9:3:3:1 tepat!', 'success');
      } else {
        fb.className = 'text-xs font-bold text-rose-600';
        fb.textContent = 'Belum tepat. Hitung kembali dari 16 kotak tabel Punnett (total harus 16).';
      }
    }

    // ==================== VERIFICATION ====================
    function checkVerification() {
      const text = `${state.fields.verAnalisis || ''} ${state.fields.verPertanyaan || ''} ${state.fields.verKesimpulan || ''}`.toLowerCase();
      const fb = document.getElementById('ver-feedback');
      fb.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-300', 'text-emerald-900', 'bg-amber-50', 'border-amber-300', 'text-amber-900');

      const keywords = ['segregasi', 'asortasi', '9:3:3:1', '9 : 3 : 3 : 1', 'dominan', 'resesif', 'bebas'];
      const found = keywords.filter(k => text.includes(k));

      if (text.trim().length < 25) {
        fb.classList.add('bg-amber-50', 'border-amber-300', 'text-amber-900');
        fb.innerHTML = '<strong>Jawaban masih terlalu singkat.</strong> Lengkapi ketiga kolom verifikasi terlebih dahulu agar analisis kelompokmu lebih mendalam.';
        return;
      }

      if (found.length >= 2) {
        fb.classList.add('bg-emerald-50', 'border-emerald-300', 'text-emerald-900');
        fb.innerHTML = `<strong>Analisis Sangat Baik!</strong> Jawabanmu sudah mencakup kata kunci penting (${found.join(', ')}). Hasil persilangan memang sesuai dengan <strong>Hukum Mendel I (Segregasi)</strong> dan <strong>Hukum Mendel II (Asortasi Bebas)</strong>.`;
      } else {
        fb.classList.add('bg-amber-50', 'border-amber-300', 'text-amber-900');
        fb.innerHTML = '<strong>Bagus, namun dapat dilengkapi!</strong> Coba tambahkan istilah kunci seperti <em>segregasi</em>, <em>asortasi bebas</em>, <em>dominan</em>, <em>resesif</em>, atau rasio <em>9:3:3:1</em>.';
      }
    }

    // ==================== EVALUASI (QUIZ) ====================
    function renderQuiz() {
      const container = document.getElementById('quiz-container');
      container.innerHTML = QUIZ_QUESTIONS.map((item, qIdx) => {
        const chosen = state.quizAnswers[qIdx];
        const optsHtml = item.opts.map((opt, oIdx) => {
          const letter = String.fromCharCode(65 + oIdx);
          const isChecked = chosen === oIdx;
          let extraCls = 'border-slate-200 hover:bg-slate-50';
          if (state.quizSubmitted) {
            if (oIdx === item.ans) extraCls = 'border-emerald-500 bg-emerald-50 text-emerald-900 font-semibold';
            else if (isChecked && oIdx !== item.ans) extraCls = 'border-rose-500 bg-rose-50 text-rose-900';
          } else if (isChecked) {
            extraCls = 'border-purple-500 bg-purple-50';
          }
          return `
            <label class="flex items-start gap-3 p-3 rounded-xl border-2 cursor-pointer transition ${extraCls}">
              <input type="radio" name="quiz_${qIdx}" value="${oIdx}" ${isChecked ? 'checked' : ''} onchange="selectQuizAnswer(${qIdx}, ${oIdx})" class="mt-0.5 accent-purple-600" />
              <span class="text-sm"><strong class="mr-1">${letter}.</strong> ${opt}</span>
            </label>
          `;
        }).join('');

        const expHtml = state.quizSubmitted
          ? `<div class="mt-2 p-3 rounded-xl text-xs ${chosen === item.ans ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'}">
              <strong>${chosen === item.ans ? 'Benar!' : 'Kurang tepat.'}</strong> ${item.exp}
            </div>`
          : '';

        return `
          <div class="p-5 rounded-2xl border border-slate-200 bg-white space-y-3">
            <p class="text-sm font-bold text-slate-900"><span class="text-purple-700 mr-1">${qIdx + 1}.</span> ${item.q}</p>
            <div class="grid sm:grid-cols-2 gap-2.5">${optsHtml}</div>
            ${expHtml}
          </div>
        `;
      }).join('');

      if (state.quizSubmitted) showQuizResultBanner();
    }

    function selectQuizAnswer(qIdx, oIdx) {
      if (state.quizSubmitted) return;
      state.quizAnswers[qIdx] = oIdx;
      saveState();
      renderQuiz();
    }

    function submitQuiz() {
      const answeredCount = Object.keys(state.quizAnswers).length;
      if (answeredCount < QUIZ_QUESTIONS.length) {
        showToast(`Baru ${answeredCount} dari ${QUIZ_QUESTIONS.length} soal yang dijawab!`, 'error');
        return;
      }
      let correct = 0;
      QUIZ_QUESTIONS.forEach((q, idx) => {
        if (state.quizAnswers[idx] === q.ans) correct++;
      });
      state.quizSubmitted = true;
      state.quizScore = correct * 10;
      saveState();
      renderQuiz();
      showToast(`Kuis selesai! Skor akhir kamu: ${state.quizScore}`, 'success');
      document.getElementById('quiz-result-banner').scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    function showQuizResultBanner() {
      const banner = document.getElementById('quiz-result-banner');
      banner.classList.remove('hidden');
      document.getElementById('quiz-score-val').textContent = state.quizScore;
      let grade = 'Perlu Belajar Lagi', mot = 'Jangan menyerah! Pelajari kembali materi dan pembahasan soal di bawah ini.';
      if (state.quizScore >= 90) { grade = 'Sangat Baik'; mot = 'Luar biasa! Pemahamanmu tentang Hukum Mendel sangat matang.'; }
      else if (state.quizScore >= 75) { grade = 'Baik'; mot = 'Kerja bagus! Sedikit lagi menuju sempurna, terus pertahankan!'; }
      else if (state.quizScore >= 60) { grade = 'Cukup'; mot = 'Cukup baik! Yuk periksa pembahasan soal agar semakin paham.'; }
      document.getElementById('quiz-grade-badge').textContent = grade;
      document.getElementById('quiz-motivation').textContent = mot;
    }

    // ==================== SUMMARY / HASIL AKHIR ====================
    function renderSummary() {
      document.getElementById('sum-nama').textContent = state.fields.nama || '(Belum diisi)';
      document.getElementById('sum-kelas').textContent = state.fields.kelas || '-';
      document.getElementById('sum-kelompok').textContent = state.fields.kelompok || '-';
      document.getElementById('sum-match').textContent = state.matchScore !== null ? `${state.matchScore}` : '-';
      const pScore = (state.monoScore !== null || state.diScore !== null)
        ? Math.round(((state.monoScore || 0) + (state.diScore || 0)) / 2)
        : null;
      document.getElementById('sum-punnett').textContent = pScore !== null ? `${pScore}` : '-';
      document.getElementById('sum-quiz').textContent = state.quizScore !== null ? `${state.quizScore}` : '-';

      const blocks = [
        { title: '1. Stimulation (Pertanyaan Pemantik)', items: [
          ['Perbedaan bentuk & warna biji', state.fields.stim1],
          ['Kemiripan sifat dengan induk', state.fields.stim2],
          ['Apakah semua keturunan sama?', state.fields.stim3]
        ]},
        { title: '2. Problem Statement', items: [
          ['Rumusan Masalah', state.fields.probRumusan],
          ['Hipotesis', state.fields.probHipotesis]
        ]},
        { title: '4. Data Processing (Ringkasan)', items: [
          ['Genotipe F1 Monohibrid', state.fields.monoGenotipe],
          ['Fenotipe F1 Monohibrid', state.fields.monoFenotipe],
          ['Rasio F2 Dihibrid (BK:BH:KK:KH)', `${state.fields.f2BK || '-'} : ${state.fields.f2BH || '-'} : ${state.fields.f2KK || '-'} : ${state.fields.f2KH || '-'}`]
        ]},
        { title: '5. Verification (Pembuktian)', items: [
          ['Analisis Kelompok', state.fields.verAnalisis],
          ['Kesesuaian Hukum Mendel I & II', state.fields.verPertanyaan],
          ['Kesimpulan Sementara', state.fields.verKesimpulan]
        ]},
        { title: '6. Generalization (Kesimpulan Akhir)', items: [
          ['Perbedaan Monohibrid & Dihibrid', state.fields.gen1],
          ['Prinsip Hukum Mendel I & II', state.fields.gen2],
          ['Hubungan Genotipe & Fenotipe', state.fields.gen3]
        ]}
      ];

      document.getElementById('summary-answers-container').innerHTML = blocks.map(b => `
        <div class="border border-slate-200 rounded-2xl p-4 space-y-2 print-card">
          <h4 class="font-bold text-sm text-purple-800 border-b border-slate-100 pb-1.5">${b.title}</h4>
          <div class="space-y-1.5 text-xs sm:text-sm">
            ${b.items.map(([k, v]) => `
              <div><span class="font-semibold text-slate-600">${k}:</span> <span class="text-slate-800">${v ? v.replace(/</g, '&lt;') : '<em class="text-slate-400">Belum diisi</em>'}</span></div>
            `).join('')}
          </div>
        </div>
      `).join('');
    }

    // ==================== RESET MODAL ====================
    function openResetModal() { document.getElementById('confirm-modal').classList.remove('hidden'); }
    function closeResetModal() { document.getElementById('confirm-modal').classList.add('hidden'); }
    function confirmResetAll() {
      localStorage.removeItem(STORAGE_KEY);
      location.reload();
    }

    // ==================== INIT ====================
    function bindAutoSaveFields() {
      document.querySelectorAll('[data-save]').forEach(el => {
        const key = el.getAttribute('data-save');
        if (state.fields[key] !== undefined) el.value = state.fields[key];
        el.addEventListener('input', () => {
          state.fields[key] = el.value;
          saveState();
        });
      });
    }

    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      renderDihybridTable();
      renderMatching();
      renderQuiz();
      bindAutoSaveFields();
      goToStep(state.currentStep || 0);
      updateProgress();
      if (window.lucide) lucide.createIcons();
    });
  </script>
</body>
</html>
