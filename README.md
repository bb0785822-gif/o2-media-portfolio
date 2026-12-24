<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>O₂ Media | إنتاج إعلامي وتسويق إبداعي — تصوير، فيديو، ومونتاج</title>

  <!-- Google Fonts: Cairo, Tajawal & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800;900&family=Plus+Jakarta+Sans:wght@500;600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            o2Dark: '#090B0E',
            o2Surface: '#11151C',
            o2Elevated: '#161C26',
            o2Light: '#F6F8FB',
            o2CardLight: '#FFFFFF',
            o2Muted: '#9BA5B4',
            o2Cyan: '#1DA1F2',
            o2CyanDeep: '#127CC2',
            o2Orange: '#F26522',
            o2OrangeBright: '#FF7A1A',
            o2Border: 'rgba(29, 161, 242, 0.14)'
          },
          fontFamily: {
            display: ['Cairo', 'Tajawal', 'sans-serif'],
            body: ['Tajawal', 'Cairo', 'sans-serif'],
            latin: ['Plus Jakarta Sans', 'sans-serif']
          },
          boxShadow: {
            cyanGlow: '0 0 36px -6px rgba(29, 161, 242, 0.32)',
            orangeGlow: '0 0 28px -6px rgba(242, 101, 34, 0.35)',
            cardDark: '0 20px 44px -16px rgba(0, 0, 0, 0.72)'
          }
        }
      }
    };
  </script>

  <style>
    body {
      background-color: #090B0E;
      color: #F6F8FB;
      font-family: 'Tajawal', 'Cairo', sans-serif;
      overflow-x: hidden;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Cairo', 'Tajawal', sans-serif;
    }

    .font-latin {
      font-family: 'Plus Jakarta Sans', 'Cairo', sans-serif;
    }

    /* Subtle studio grid & ambient grain */
    .o2-grid-bg {
      background-image:
        linear-gradient(to right, rgba(29, 161, 242, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(29, 161, 242, 0.04) 1px, transparent 1px);
      background-size: 36px 36px;
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #090B0E;
    }
    ::-webkit-scrollbar-thumb {
      background: #1E2736;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #1DA1F2;
    }

    /* Smooth modal entrance */
    @keyframes modalFadeIn {
      from {
        opacity: 0;
        transform: translateY(12px) scale(0.985);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }
    .animate-modal {
      animation: modalFadeIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Portfolio card image zoom */
    .portfolio-card img {
      transition: transform 0.65s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .portfolio-card:hover img {
      transform: scale(1.06);
    }
  </style>
</head>
<body class="bg-o2Dark text-o2Light antialiased selection:bg-o2Cyan selection:text-o2Dark">

  <!-- Reusable SVG Logo Definition Block -->
  <svg class="hidden" aria-hidden="true">
    <defs>
      <linearGradient id="o2CyanGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#38BDF8" />
        <stop offset="100%" stop-color="#127CC2" />
      </linearGradient>
      <linearGradient id="o2OrangeGrad" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stop-color="#F26522" />
        <stop offset="100%" stop-color="#FF8A3D" />
      </linearGradient>
    </defs>
  </svg>

  <!-- Helper function inside DOM via template string: Custom O2 Media Emblem SVG -->
  <template id="o2-emblem-template">
    <svg viewBox="0 0 120 120" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg">
      <!-- Outer Orbital Ring & Network Nodes -->
      <circle cx="60" cy="60" r="42" stroke="#1E3A5F" stroke-width="8" opacity="0.65" />
      <path d="M24 60 A36 36 0 1 1 86 88" stroke="url(#o2CyanGrad)" stroke-width="5" stroke-linecap="round" />

      <!-- Connector Arms -->
      <line x1="74" y1="45" x2="88" y2="30" stroke="url(#o2CyanGrad)" stroke-width="5.5" stroke-linecap="round" />
      <line x1="72" y1="76" x2="87" y2="91" stroke="url(#o2CyanGrad)" stroke-width="5.5" stroke-linecap="round" />

      <!-- Left Connected Lens Node -->
      <circle cx="28" cy="40" r="12" stroke="url(#o2CyanGrad)" stroke-width="5.5" fill="#090B0E" />
      <circle cx="28" cy="40" r="5" stroke="#38BDF8" stroke-width="2" />

      <!-- Bottom-Right Network Node -->
      <circle cx="92" cy="95" r="10" stroke="url(#o2CyanGrad)" stroke-width="5.5" fill="#090B0E" />

      <!-- Top-Right Aperture Node -->
      <circle cx="94" cy="24" r="14" fill="#090B0E" stroke="url(#o2CyanGrad)" stroke-width="5" />
      <!-- Aperture Blades -->
      <circle cx="94" cy="24" r="8.5" stroke="#38BDF8" stroke-width="1.8" />
      <path d="M90 16.5L97 19.5M99.5 21.5L96.5 29M98 31.5L91 28.5M88.5 26.5L91.5 19" stroke="#38BDF8" stroke-width="1.8" stroke-linecap="round" />

      <!-- Center Core Ring & Play Triangle -->
      <circle cx="60" cy="60" r="22" fill="#0D1520" stroke="url(#o2CyanGrad)" stroke-width="6" />
      <circle cx="60" cy="60" r="15.5" stroke="#38BDF8" stroke-opacity="0.35" stroke-width="1.5" />
      <polygon points="56,51 71,60 56,69" fill="url(#o2CyanGrad)" />

      <!-- Subtle Orange Accent Spark -->
      <circle cx="104" cy="54" r="3.5" fill="url(#o2OrangeGrad)" />
    </svg>
  </template>

  <!-- =========================================================
       1. STICKY TOP NAVIGATION BAR
  ========================================================== -->
  <header id="navbar" class="sticky top-0 z-40 w-full transition-all duration-300 bg-o2Dark/85 backdrop-blur-xl border-b border-o2Border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-18 sm:h-20 py-3">

        <!-- O2 Media Brand Logo & Tagline -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-none">
          <div id="nav-logo-mark" class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-o2Surface border border-o2Cyan/35 p-1 flex items-center justify-center shadow-cyanGlow group-hover:border-o2Cyan transition-colors"></div>
          <div class="flex flex-col text-right">
            <div class="flex items-baseline gap-1.5">
              <span id="brand-name" class="font-latin font-extrabold text-lg sm:text-xl tracking-tight text-o2Light group-hover:text-o2Cyan transition-colors" dir="ltr">
                O<sub class="text-o2Orange font-bold text-xs sm:text-sm ml-0.5">2</sub> Media
              </span>
              <span class="font-display font-bold text-xs sm:text-sm text-o2Cyan">أو تو ميديا</span>
            </div>
            <span id="brand-tagline" class="font-latin text-[10px] sm:text-[11px] tracking-wider uppercase text-o2Muted font-semibold" dir="ltr">
              MEDIA PRODUCTION &amp; MARKETING
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-6 text-sm font-medium text-o2Muted">
          <a href="#hero" class="hover:text-o2Light transition-colors py-2">الرئيسية</a>
          <a href="#portfolio" class="hover:text-o2Light transition-colors py-2">الأعمال</a>
          <a href="#services" class="hover:text-o2Light transition-colors py-2">الخدمات</a>
          <a href="#identity" class="hover:text-o2Light transition-colors py-2">الهوية والمطبوعات</a>
          <a href="#about" class="hover:text-o2Light transition-colors py-2">عن O₂ Media</a>
          <a href="#contact" class="hover:text-o2Light transition-colors py-2">تواصل معنا</a>
        </nav>

        <!-- Primary CTA + Mobile Menu Button -->
        <div class="flex items-center gap-2.5 sm:gap-3">
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 sm:px-5 sm:py-2.5 rounded-xl bg-o2Cyan hover:bg-o2CyanDeep text-o2Dark hover:text-white font-display font-extrabold text-xs sm:text-sm transition-all shadow-cyanGlow active:scale-[0.98]">
            <span>اطلب إنتاجك الآن</span>
            <svg class="w-4 h-4 rotate-180" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
              <path d="M5 12h14M12 5l7 7-7 7" />
            </svg>
          </a>

          <button id="mobile-menu-btn" type="button" aria-label="فتح القائمة" class="lg:hidden p-2.5 rounded-xl bg-o2Surface border border-o2Border text-o2Light hover:border-o2Cyan transition-colors">
            <svg id="menu-icon-open" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="3" y1="6" x2="21" y2="6"></line>
              <line x1="3" y1="12" x2="21" y2="12"></line>
              <line x1="3" y1="18" x2="21" y2="18"></line>
            </svg>
            <svg id="menu-icon-close" class="w-5 h-5 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Drawer Menu -->
      <div id="mobile-menu" class="lg:hidden hidden pb-4 pt-2 border-t border-o2Border">
        <div class="flex flex-col space-y-1 text-sm font-medium">
          <a href="#hero" class="mobile-nav-link px-3 py-2.5 rounded-xl text-o2Light hover:bg-o2Surface hover:text-o2Cyan transition-colors">الرئيسية</a>
          <a href="#portfolio" class="mobile-nav-link px-3 py-2.5 rounded-xl text-o2Light hover:bg-o2Surface hover:text-o2Cyan transition-colors">الأعمال</a>
          <a href="#services" class="mobile-nav-link px-3 py-2.5 rounded-xl text-o2Light hover:bg-o2Surface hover:text-o2Cyan transition-colors">الخدمات</a>
          <a href="#identity" class="mobile-nav-link px-3 py-2.5 rounded-xl text-o2Light hover:bg-o2Surface hover:text-o2Cyan transition-colors">الهوية والمطبوعات</a>
          <a href="#about" class="mobile-nav-link px-3 py-2.5 rounded-xl text-o2Light hover:bg-o2Surface hover:text-o2Cyan transition-colors">عن O₂ Media</a>
          <a href="#contact" class="mobile-nav-link px-3 py-2.5 rounded-xl text-o2Light hover:bg-o2Surface hover:text-o2Cyan transition-colors">تواصل معنا</a>
        </div>
      </div>
    </div>
  </header>

  <main>
    <!-- =========================================================
         2. HERO SECTION WITH SHOWREEL MODAL TRIGGER
    ========================================================== -->
    <section id="hero" class="relative pt-10 pb-16 sm:pt-14 sm:pb-24 lg:pt-20 lg:pb-28 o2-grid-bg overflow-hidden">
      <!-- Ambient Cyan & Orange Glows -->
      <div class="pointer-events-none absolute -top-24 right-1/4 w-96 h-96 rounded-full bg-o2Cyan/15 blur-[130px]"></div>
      <div class="pointer-events-none absolute bottom-0 left-1/5 w-80 h-80 rounded-full bg-o2Orange/12 blur-[120px]"></div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">

          <!-- Right Editorial Copy -->
          <div class="lg:col-span-6 space-y-6 text-right">
            <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-o2Surface border border-o2Cyan/30 text-o2Cyan text-xs sm:text-sm font-medium">
              <span class="w-2 h-2 rounded-full bg-o2Orange animate-pulse"></span>
              <span>إنتاج إعلامي وتسويق إبداعي • القاهرة، مصر</span>
            </div>

            <h1 class="font-display font-extrabold text-3xl sm:text-5xl xl:text-[3.35rem] leading-[1.2] tracking-tight text-o2Light">
              نمنح علامتك <span class="text-o2Cyan">نَفَساً بصرياً</span> ينبض بالحياة والتأثير
            </h1>

            <p class="text-o2Muted text-base sm:text-lg leading-relaxed max-w-2xl">
              في <strong class="text-o2Light font-display">O₂ Media (أو تو ميديا)</strong> نجمع بين التصوير الفوتوغرافي الاحترافي، وإنتاج الفيديوهات التجارية والإعلانية، والمونتاج والموشن جرافيك، والتسويق البصري لنصنع محتوى يرفع حضور علامتك التجارية ويحقق نتائج ملموسة.
            </p>

            <!-- Action Buttons -->
            <div class="flex flex-wrap items-center gap-3.5 sm:gap-4 pt-2">
              <button id="open-showreel-btn" type="button" class="inline-flex items-center gap-3 px-6 py-3.5 rounded-2xl bg-o2Cyan hover:bg-o2CyanDeep text-o2Dark hover:text-white font-display font-extrabold text-sm sm:text-base transition-all shadow-cyanGlow hover:-translate-y-0.5 active:translate-y-0">
                <span class="w-7 h-7 rounded-full bg-o2Dark/15 flex items-center justify-center">
                  <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24">
                    <polygon points="6 4 20 12 6 20 6 4"></polygon>
                  </svg>
                </span>
                <span>مشاهدة Showreel 2026</span>
              </button>

              <a href="#portfolio" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-2xl bg-o2Surface hover:bg-o2Elevated text-o2Light border border-o2Border hover:border-o2Orange/60 font-display font-bold text-sm sm:text-base transition-all">
                <span>استكشف الأعمال</span>
                <svg class="w-4 h-4 text-o2Orange rotate-180" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M5 12h14M12 5l7 7-7 7" />
                </svg>
              </a>
            </div>

            <!-- Quick Proof Stats -->
            <div class="grid grid-cols-3 gap-4 pt-6 border-t border-o2Border max-w-xl">
              <div>
                <div class="font-display font-extrabold text-2xl sm:text-3xl text-o2Light">+95</div>
                <div class="text-xs sm:text-sm text-o2Muted mt-0.5">إنتاج وحملة إعلامية</div>
              </div>
              <div>
                <div class="font-display font-extrabold text-2xl sm:text-3xl text-o2Cyan">+45</div>
                <div class="text-xs sm:text-sm text-o2Muted mt-0.5">علامة تجارية وشريك</div>
              </div>
              <div>
                <div class="font-display font-extrabold text-2xl sm:text-3xl text-o2Orange">360°</div>
                <div class="text-xs sm:text-sm text-o2Muted mt-0.5">إنتاج وتسويق بصري</div>
              </div>
            </div>
          </div>

          <!-- Left Showcase Reel Preview Frame -->
          <div class="lg:col-span-6">
            <div onclick="openShowreelModal()" role="button" tabindex="0" aria-label="تشغيل عرض الأعمال المختارة Showreel لـ O2 Media" onkeydown="if(event.key==='Enter'||event.key===' ')openShowreelModal()" class="group relative rounded-3xl overflow-hidden bg-o2Surface border border-o2Border hover:border-o2Cyan/60 shadow-cardDark cursor-pointer transition-all duration-300">
              <div class="aspect-video w-full relative overflow-hidden">
                <img
                  id="hero-poster-img"
                  src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&w=1400&q=85"
                  onerror="this.onerror=null;this.src='https://placehold.co/1280x720/11151C/1DA1F2?text=O2+MEDIA+SHOWREEL';"
                  alt="معاينة فيلم Showreel لشركة O2 Media"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
                />
                <!-- Cinema Vignette & Overlay -->
                <div class="absolute inset-0 bg-gradient-to-t from-o2Dark via-o2Dark/35 to-transparent"></div>

                <!-- Top Camera Telemetry Badge -->
                <div class="absolute top-4 right-4 left-4 flex items-center justify-between text-[11px] sm:text-xs font-latin text-o2Light/95">
                  <span class="px-3 py-1 rounded-full bg-o2Dark/80 backdrop-blur-md border border-o2Cyan/30 flex items-center gap-2" dir="ltr">
                    <span class="w-2 h-2 rounded-full bg-o2Orange animate-ping"></span>
                    <span class="font-bold text-o2Cyan">O₂ MEDIA</span>
                    <span>• 4K SHOWREEL</span>
                  </span>
                  <span class="px-3 py-1 rounded-full bg-o2Dark/80 backdrop-blur-md border border-white/10 text-o2Orange font-semibold" dir="ltr">
                    01:45
                  </span>
                </div>

                <!-- Center Play Button -->
                <div class="absolute inset-0 flex items-center justify-center">
                  <div class="w-16 h-16 sm:w-20 sm:h-20 rounded-full bg-o2Cyan/95 group-hover:bg-o2Orange text-o2Dark group-hover:text-white flex items-center justify-center shadow-cyanGlow group-hover:scale-110 transition-all duration-300">
                    <svg class="w-7 h-7 sm:w-8 sm:h-8 fill-current translate-x-[-1px]" viewBox="0 0 24 24">
                      <polygon points="6 4 20 12 6 20 6 4"></polygon>
                    </svg>
                  </div>
                </div>

                <!-- Bottom Caption -->
                <div class="absolute bottom-4 right-4 left-4 flex flex-col sm:flex-row sm:items-end justify-between gap-2">
                  <div>
                    <p class="font-display font-bold text-base sm:text-lg text-o2Light">O₂ Media Showreel — إنتاج إعلامي وتسويق</p>
                    <p class="text-xs sm:text-sm text-o2Muted">إعلانات تجارية • تصوير منتجات وبورتريه • مونتاج وموشن جرافيك</p>
                  </div>
                  <span class="text-xs font-display font-bold text-o2Cyan group-hover:text-o2Orange transition-colors">شاهد العرض ←</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- =========================================================
         3. FILTERABLE PORTFOLIO GRID + LIGHTBOX MODAL
    ========================================================== -->
    <section id="portfolio" class="py-16 sm:py-24 border-t border-o2Border">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

        <!-- Section Header & Category Filter Tabs -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10 sm:mb-12">
          <div class="space-y-2 text-right">
            <span class="text-o2Cyan font-display font-bold text-xs sm:text-sm tracking-wide">معرض أعمال O₂ Media</span>
            <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-o2Light">أحدث الإنتاجات والحملات البصرية</h2>
            <p class="text-o2Muted text-sm sm:text-base max-w-xl">
              استعرض أعمالنا في التصوير الفوتوغرافي، الفيديو التجاري، والمونتاج والموشن جرافيك، واضغط على أي عمل لعرض مواصفاته وملاحظات التنفيذ.
            </p>
          </div>

          <!-- Category Filter Tabs -->
          <div id="filter-tabs" role="tablist" aria-label="تصنيف الأعمال" class="flex flex-wrap items-center gap-2 bg-o2Surface p-1.5 rounded-2xl border border-o2Border self-start md:self-auto">
            <button type="button" role="tab" aria-selected="true" data-filter="all" class="filter-btn px-4 py-2 rounded-xl font-display font-bold text-xs sm:text-sm bg-o2Cyan text-o2Dark transition-all">
              الكل
            </button>
            <button type="button" role="tab" aria-selected="false" data-filter="photography" class="filter-btn px-4 py-2 rounded-xl font-display font-bold text-xs sm:text-sm text-o2Muted hover:text-o2Light transition-all">
              تصوير فوتوغرافي
            </button>
            <button type="button" role="tab" aria-selected="false" data-filter="commercial" class="filter-btn px-4 py-2 rounded-xl font-display font-bold text-xs sm:text-sm text-o2Muted hover:text-o2Light transition-all">
              فيديوهات تجارية وإعلانية
            </button>
            <button type="button" role="tab" aria-selected="false" data-filter="editing" class="filter-btn px-4 py-2 rounded-xl font-display font-bold text-xs sm:text-sm text-o2Muted hover:text-o2Light transition-all">
              مونتاج وموشن
            </button>
          </div>
        </div>

        <!-- Portfolio Grid -->
        <div id="portfolio-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-7">
          <!-- Cards rendered dynamically from PORTFOLIO_PROJECTS array -->
        </div>

      </div>
    </section>

    <!-- =========================================================
         4. SERVICES BREAKDOWN
    ========================================================== -->
    <section id="services" class="py-16 sm:py-24 bg-o2Surface/50 border-t border-o2Border">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

        <div class="max-w-2xl mb-12 sm:mb-14 space-y-2 text-right">
          <span class="text-o2Orange font-display font-bold text-xs sm:text-sm">خدمات الإنتاج والتسويق</span>
          <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-o2Light">منظومة إنتاج متكاملة لعلامتك التجارية</h2>
          <p class="text-o2Muted text-sm sm:text-base">
            نقدم في <strong class="text-o2Light">O₂ Media</strong> حلولاً متكاملة تجمع بين الجودة السينمائية والرسالة التسويقية الواضحة في كل مرحلة.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 sm:gap-7">

          <!-- Service 1: Photography -->
          <div class="rounded-3xl bg-o2Surface border border-o2Border hover:border-o2Cyan/50 p-6 sm:p-8 flex flex-col justify-between transition-all shadow-cardDark">
            <div class="space-y-5">
              <div class="w-12 h-12 rounded-2xl bg-o2Cyan/10 border border-o2Cyan/30 flex items-center justify-center text-o2Cyan">
                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                  <path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"></path>
                  <circle cx="12" cy="13" r="4"></circle>
                </svg>
              </div>
              <div>
                <h3 class="font-display font-extrabold text-xl text-o2Light mb-2">التصوير الفوتوغرافي</h3>
                <p class="text-o2Muted text-sm leading-relaxed">
                  التقاط صور عالية الدقة بإضاءة استوديو أو مواقع خارجية لإبراز هوية المنتج أو الشخصية بأسلوب تحريري حديث.
                </p>
              </div>
              <ul class="space-y-3 pt-2 border-t border-o2Border text-sm text-o2Light/90">
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Cyan font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">إعلانات:</strong> صور حملات تسويقية مصممة للطباعة والإعلانات الممولة.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Cyan font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">منتجات:</strong> تصوير منتجات للمتاجر والعلامات التجارية بإبراز خاماتها وتفاصيلها.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Cyan font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">بورتريه:</strong> جلسات بورتريه احترافية للفرق القيادية وصناع المحتوى والشخصيات العامة.</span>
                </li>
              </ul>
            </div>
            <div class="pt-6 mt-6 border-t border-o2Border">
              <button type="button" onclick="selectServiceInForm('تصوير فوتوغرافي')" class="text-sm font-display font-bold text-o2Cyan hover:text-o2Orange transition-colors inline-flex items-center gap-1.5">
                <span>احجز جلسة تصوير</span>
                <span class="rotate-180 inline-block">←</span>
              </button>
            </div>
          </div>

          <!-- Service 2: Videography -->
          <div class="rounded-3xl bg-o2Surface border border-o2Cyan/40 hover:border-o2Cyan p-6 sm:p-8 flex flex-col justify-between transition-all shadow-cardDark relative overflow-hidden">
            <div class="absolute top-0 left-0 px-3.5 py-1 bg-o2Orange text-white font-display font-extrabold text-[11px] rounded-br-2xl">
              إنتاج متكامل
            </div>
            <div class="space-y-5">
              <div class="w-12 h-12 rounded-2xl bg-o2Cyan/15 border border-o2Cyan/40 flex items-center justify-center text-o2Cyan">
                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                  <polygon points="23 7 16 12 23 17 23 7"></polygon>
                  <rect x="1" y="5" width="15" height="14" rx="2" ry="2"></rect>
                </svg>
              </div>
              <div>
                <h3 class="font-display font-extrabold text-xl text-o2Light mb-2">تصوير الفيديو والإخراج</h3>
                <p class="text-o2Muted text-sm leading-relaxed">
                  إنتاج أفلام تجارية وترويجية وتغطيات حية بمعدات سينمائية حديثة، وإخراج بصري يربط القصة بالجمهور المستهدف.
                </p>
              </div>
              <ul class="space-y-3 pt-2 border-t border-o2Border text-sm text-o2Light/90">
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Orange font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">تغطيات:</strong> تغطية المؤتمرات، المعارض، الافتتاحات، والفعاليات الكبرى بجودة بث عالية.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Orange font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">حملات:</strong> أفلام إعلانية ومقاطع سوشيال ميديا قصيرة مصممة لتحقيق الانتشار والمبيعات.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Orange font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">إخراج بصري:</strong> كتابة التصور البصري، توزيع الإضاءة، وإدارة حركة الكاميرا.</span>
                </li>
              </ul>
            </div>
            <div class="pt-6 mt-6 border-t border-o2Border">
              <button type="button" onclick="selectServiceInForm('تصوير فيديو وإخراج')" class="text-sm font-display font-bold text-o2Cyan hover:text-o2Orange transition-colors inline-flex items-center gap-1.5">
                <span>اطلب إنتاج فيديو</span>
                <span class="rotate-180 inline-block">←</span>
              </button>
            </div>
          </div>

          <!-- Service 3: Editing & Motion -->
          <div class="rounded-3xl bg-o2Surface border border-o2Border hover:border-o2Orange/50 p-6 sm:p-8 flex flex-col justify-between transition-all shadow-cardDark">
            <div class="space-y-5">
              <div class="w-12 h-12 rounded-2xl bg-o2Orange/10 border border-o2Orange/35 flex items-center justify-center text-o2Orange">
                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                  <line x1="4" y1="21" x2="4" y2="14"></line>
                  <line x1="4" y1="10" x2="4" y2="3"></line>
                  <line x1="12" y1="21" x2="12" y2="12"></line>
                  <line x1="12" y1="8" x2="12" y2="3"></line>
                  <line x1="20" y1="21" x2="20" y2="16"></line>
                  <line x1="20" y1="12" x2="20" y2="3"></line>
                  <line x1="1" y1="14" x2="7" y2="14"></line>
                  <line x1="9" y1="8" x2="15" y2="8"></line>
                  <line x1="17" y1="16" x2="23" y2="16"></line>
                </svg>
              </div>
              <div>
                <h3 class="font-display font-extrabold text-xl text-o2Light mb-2">المونتاج وما بعد الإنتاج</h3>
                <p class="text-o2Muted text-sm leading-relaxed">
                  تحويل الخامات المصورة إلى أفلام متماسكة عبر مونتاج سريع الإيقاع، تدريج لوني متقن، وموشن جرافيك وهندسة صوتية.
                </p>
              </div>
              <ul class="space-y-3 pt-2 border-t border-o2Border text-sm text-o2Light/90">
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Cyan font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">مونتاج إيقاعي:</strong> قص متناغم مع الإيقاع الموسيقي والسرد البصري لشد المشاهد.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Cyan font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">تلوين سينمائي:</strong> تصحيح وتدريج لوني يمنح المشهد عمقاً وهوية لونية مميزة.</span>
                </li>
                <li class="flex items-start gap-2.5">
                  <span class="text-o2Cyan font-bold mt-0.5">◆</span>
                  <span><strong class="font-display">هندسة صوتية وموشن:</strong> مؤثرات صوتية متقنة وعناوين ورسوم متحركة متوافقة مع الهوية.</span>
                </li>
              </ul>
            </div>
            <div class="pt-6 mt-6 border-t border-o2Border">
              <button type="button" onclick="selectServiceInForm('مونتاج وموشن جرافيك')" class="text-sm font-display font-bold text-o2Cyan hover:text-o2Orange transition-colors inline-flex items-center gap-1.5">
                <span>اطلب خدمة مونتاج</span>
                <span class="rotate-180 inline-block">←</span>
              </button>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- =========================================================
         5. VISUAL IDENTITY & BRAND STATIONERY SHOWCASE (O2 MEDIA)
    ========================================================== -->
    <section id="identity" class="py-16 sm:py-24 border-t border-o2Border">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

        <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10 sm:mb-12">
          <div class="space-y-2 text-right">
            <span class="text-o2Cyan font-display font-bold text-xs sm:text-sm">الهوية البصرية والمطبوعات</span>
            <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-o2Light">
              هوية <span class="font-latin text-o2Cyan" dir="ltr">O<sub class="text-o2Orange text-xl">2</sub> Media</span> وبطاقة الأعمال الرسمية
            </h2>
            <p class="text-o2Muted text-sm sm:text-base max-w-2xl">
              يجمع شعارنا بين العدسة الفوتوغرافية، زر التشغيل السينمائي، وشبكة الاتصال الإبداعي بلون أزرق سماوي ولمسة برتقالية تعكس الطاقة والحركة.
            </p>
          </div>
          <span class="font-latin text-xs uppercase tracking-widest text-o2Orange font-semibold" dir="ltr">
            MEDIA PRODUCTION &amp; MARKETING • CAIRO, EGYPT
          </span>
        </div>

        <!-- Business Card Front & Back + Brand Emblem Card -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-7 items-stretch">

          <!-- Left 4 Cols: Emblem & Color System -->
          <div class="lg:col-span-4 rounded-3xl bg-o2Surface border border-o2Border p-6 sm:p-7 flex flex-col justify-between shadow-cardDark">
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <span class="text-xs font-display font-bold text-o2Cyan">رمز العلامة التجارية</span>
                <span class="font-latin text-[11px] text-o2Muted" dir="ltr">BRAND MARK</span>
              </div>

              <div class="w-36 h-36 mx-auto rounded-2xl bg-o2Dark border border-o2Cyan/25 p-3 flex items-center justify-center shadow-cyanGlow" id="identity-emblem-box"></div>

              <div class="text-center space-y-1">
                <div class="font-latin font-extrabold text-2xl text-o2Light" dir="ltr">
                  O<sub class="text-o2Orange font-bold">2</sub> Media
                </div>
                <div class="font-latin text-[11px] tracking-widest text-o2Muted uppercase" dir="ltr">
                  CREATIVE MEDIA PRODUCTION &amp; MARKETING
                </div>
              </div>
            </div>

            <!-- Brand Color Swatches -->
            <div class="pt-5 mt-5 border-t border-o2Border grid grid-cols-3 gap-2.5 text-center">
              <div class="p-2 rounded-xl bg-o2Dark border border-white/10">
                <span class="block w-full h-5 rounded-lg bg-o2Cyan mb-1.5"></span>
                <span class="font-latin text-[10px] text-o2Light block" dir="ltr">#1DA1F2</span>
              </div>
              <div class="p-2 rounded-xl bg-o2Dark border border-white/10">
                <span class="block w-full h-5 rounded-lg bg-o2Orange mb-1.5"></span>
                <span class="font-latin text-[10px] text-o2Light block" dir="ltr">#F26522</span>
              </div>
              <div class="p-2 rounded-xl bg-o2Dark border border-white/10">
                <span class="block w-full h-5 rounded-lg bg-[#090B0E] border border-white/15 mb-1.5"></span>
                <span class="font-latin text-[10px] text-o2Light block" dir="ltr">#090B0E</span>
              </div>
            </div>
          </div>

          <!-- Right 8 Cols: Front (Dark) & Back (Light Editorial) Business Card Preview -->
          <div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">

            <!-- Card Front (Dark) -->
            <div class="rounded-3xl bg-gradient-to-br from-[#121720] via-[#0B0E13] to-[#080A0D] border border-o2Cyan/30 p-6 sm:p-7 flex flex-col justify-between min-h-[270px] shadow-cardDark relative overflow-hidden">
              <div class="flex items-center justify-between">
                <span class="font-latin text-[10px] tracking-widest uppercase text-o2Muted" dir="ltr">FRONT • DARK</span>
                <span class="w-2.5 h-2.5 rounded-full bg-o2Orange"></span>
              </div>

              <div class="flex flex-col items-center text-center my-auto py-3 space-y-2">
                <div class="w-16 h-16" id="card-front-emblem"></div>
                <div class="font-latin font-extrabold text-2xl sm:text-3xl text-o2Light tracking-tight" dir="ltr">
                  O<sub class="text-o2Orange font-bold text-lg">2</sub> Media
                </div>
                <p class="font-latin text-[10px] sm:text-[11px] tracking-[0.18em] text-o2Muted uppercase" dir="ltr">
                  MEDIA PRODUCTION &amp; MARKETING
                </p>
              </div>

              <div class="flex items-center justify-between text-[11px] text-o2Muted border-t border-white/10 pt-3">
                <span>أو تو ميديا للإنتاج الإعلامي</span>
                <span class="font-latin text-o2Cyan" dir="ltr">@O2MediaOfficial</span>
              </div>
            </div>

            <!-- Card Back (Crisp Light Contrast Card matching reference) -->
            <div class="rounded-3xl bg-o2Light text-[#0F172A] border border-white/20 p-6 sm:p-7 flex flex-col justify-between min-h-[270px] shadow-cardDark">
              <div class="flex items-start justify-between gap-3">
                <div class="text-right" dir="ltr">
                  <div class="font-latin font-extrabold text-xl text-[#12355B] flex items-baseline gap-1">
                    <span>O<sub class="text-o2Orange font-bold text-sm">2</sub> Media</span>
                  </div>
                  <div class="font-latin text-[9px] font-bold tracking-wider text-slate-500 uppercase">
                    MEDIA PRODUCTION &amp; MARKETING
                  </div>
                </div>

                <!-- QR Badge -->
                <div class="flex flex-col items-center">
                  <div class="w-12 h-12 rounded-lg border-2 border-o2Cyan p-1 bg-white grid grid-cols-3 gap-0.5">
                    <span class="bg-slate-900 rounded-[1px]"></span>
                    <span class="bg-slate-900/40 rounded-[1px]"></span>
                    <span class="bg-slate-900 rounded-[1px]"></span>
                    <span class="bg-slate-900/60 rounded-[1px]"></span>
                    <span class="bg-o2Orange rounded-[1px]"></span>
                    <span class="bg-slate-900/50 rounded-[1px]"></span>
                    <span class="bg-slate-900 rounded-[1px]"></span>
                    <span class="bg-slate-900/30 rounded-[1px]"></span>
                    <span class="bg-slate-900 rounded-[1px]"></span>
                  </div>
                  <span class="font-latin text-[8px] font-bold text-slate-500 mt-1" dir="ltr">SCAN TO VISIT</span>
                </div>
              </div>

              <div class="space-y-1.5 text-xs font-latin text-slate-700 my-auto py-2" dir="ltr">
                <div class="flex items-center gap-2">
                  <span class="text-o2Cyan font-bold">TEL:</span>
                  <span>+20 100 123 4567 • +20 111 234 5678</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="text-o2Cyan font-bold">ALT:</span>
                  <span>+20 122 345 6789</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="text-o2Cyan font-bold">WEB:</span>
                  <span>www.o2media.com</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="text-o2Orange font-bold">MAIL:</span>
                  <span>info@o2media.com</span>
                </div>
              </div>

              <div class="flex items-center justify-between text-[11px] font-latin text-slate-600 border-t border-slate-200 pt-2.5" dir="ltr">
                <span class="font-semibold text-[#12355B]">@O2MediaOfficial</span>
                <span class="font-semibold text-o2Orange">Cairo, Egypt</span>
              </div>
            </div>

          </div>
        </div>

      </div>
    </section>

    <!-- =========================================================
         6. ABOUT & WORKFLOW SECTION
    ========================================================== -->
    <section id="about" class="py-16 sm:py-24 bg-o2Surface/50 border-t border-o2Border">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">

          <!-- Right: O2 Media Philosophy -->
          <div class="lg:col-span-5 space-y-5 text-right">
            <span class="text-o2Cyan font-display font-bold text-xs sm:text-sm">عن O₂ Media ومنهجية العمل</span>
            <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-o2Light leading-snug">
              نربط <span class="text-o2Cyan">الإبداع البصري</span> بـ <span class="text-o2Orange">الأثر التسويقي</span>
            </h2>
            <p class="text-o2Muted text-sm sm:text-base leading-relaxed">
              تعمل <strong class="text-o2Light">O₂ Media</strong> كفريق إنتاج إعلامي وتسويقي يدمج بين التخطيط التسويقي، والتصوير السينمائي والفوتوغرافي، والمونتاج والموشن جرافيك تحت سقف واحد.
            </p>
            <p class="text-o2Muted text-sm sm:text-base leading-relaxed">
              نبدأ كل مشروع بفهم هوية العميل والرسالة المراد إيصالها، ثم ننفذ اللقطات والمونتاج بمعايير عالية تضمن جاهزية المحتوى للمنصات الرقمية والحملات الإعلانية المختلفة.
            </p>

            <!-- Core Tools Strip -->
            <div class="pt-3">
              <p class="text-xs font-display font-bold text-o2Light/85 mb-3">الأدوات والمنصات المعتمدة:</p>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1.5 rounded-xl bg-o2Dark border border-o2Border text-xs text-o2Muted font-latin" dir="ltr">Sony FX3 / A7S III</span>
                <span class="px-3 py-1.5 rounded-xl bg-o2Dark border border-o2Border text-xs text-o2Muted font-latin" dir="ltr">DaVinci Resolve Studio</span>
                <span class="px-3 py-1.5 rounded-xl bg-o2Dark border border-o2Border text-xs text-o2Muted font-latin" dir="ltr">Premiere Pro &amp; After Effects</span>
                <span class="px-3 py-1.5 rounded-xl bg-o2Dark border border-o2Border text-xs text-o2Muted font-latin" dir="ltr">Lightroom &amp; Photoshop</span>
              </div>
            </div>
          </div>

          <!-- Left: 4 Workflow Pillars -->
          <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-5">

            <div class="rounded-2xl bg-o2Dark border border-o2Border p-6 space-y-3 hover:border-o2Cyan/45 transition-colors">
              <div class="flex items-center justify-between">
                <span class="font-latin font-extrabold text-2xl text-o2Cyan">01</span>
                <span class="text-xs px-2.5 py-1 rounded-full bg-o2Surface text-o2Muted border border-o2Border">التوجيه الإبداعي</span>
              </div>
              <h3 class="font-display font-bold text-lg text-o2Light">Creative Direction</h3>
              <p class="text-sm text-o2Muted leading-relaxed">
                صياغة الفكرة الإبداعية، خطة التصوير، واللغة البصرية المتوافقة مع هوية العلامة التجارية وأهداف الحملة.
              </p>
            </div>

            <div class="rounded-2xl bg-o2Dark border border-o2Border p-6 space-y-3 hover:border-o2Orange/45 transition-colors">
              <div class="flex items-center justify-between">
                <span class="font-latin font-extrabold text-2xl text-o2Orange">02</span>
                <span class="text-xs px-2.5 py-1 rounded-full bg-o2Surface text-o2Muted border border-o2Border">الإيقاع والسرد</span>
              </div>
              <h3 class="font-display font-bold text-lg text-o2Light">Pacing &amp; Storytelling</h3>
              <p class="text-sm text-o2Muted leading-relaxed">
                بناء تسلسل بصري وإيقاع مونتاج متوازن يشد انتباه الجمهور ويبرز الرسالة الأساسية بوضوح وسلاسة.
              </p>
            </div>

            <div class="rounded-2xl bg-o2Dark border border-o2Border p-6 space-y-3 hover:border-o2Cyan/45 transition-colors">
              <div class="flex items-center justify-between">
                <span class="font-latin font-extrabold text-2xl text-o2Cyan">03</span>
                <span class="text-xs px-2.5 py-1 rounded-full bg-o2Surface text-o2Muted border border-o2Border">التدريج اللوني</span>
              </div>
              <h3 class="font-display font-bold text-lg text-o2Light">Color Grading</h3>
              <p class="text-sm text-o2Muted leading-relaxed">
                معالجة احترافية للألوان والتباين والدرجات اللونية لتوحيد مظهر الصور والفيديوهات بلمسة سينمائية متماسكة.
              </p>
            </div>

            <div class="rounded-2xl bg-o2Dark border border-o2Border p-6 space-y-3 hover:border-o2Orange/45 transition-colors">
              <div class="flex items-center justify-between">
                <span class="font-latin font-extrabold text-2xl text-o2Orange">04</span>
                <span class="text-xs px-2.5 py-1 rounded-full bg-o2Surface text-o2Muted border border-o2Border">سرعة التسليم</span>
              </div>
              <h3 class="font-display font-bold text-lg text-o2Light">Fast Turnaround</h3>
              <p class="text-sm text-o2Muted leading-relaxed">
                التزام دقيق بالمواعيد المتفق عليها مع تسليم ملفات عالية الجودة ومهيأة لمختلف المنصات والقنوات التسويقية.
              </p>
            </div>

          </div>
        </div>
      </div>
    </section>

    <!-- =========================================================
         7. INTERACTIVE CONTACT & BOOKING SECTION
    ========================================================== -->
    <section id="contact" class="py-16 sm:py-24 border-t border-o2Border">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12">

          <!-- Right: O2 Media Official Contact Channels -->
          <div class="lg:col-span-5 space-y-6 text-right">
            <span class="text-o2Cyan font-display font-bold text-xs sm:text-sm">تواصل مع O₂ Media</span>
            <h2 class="font-display font-extrabold text-2xl sm:text-4xl text-o2Light leading-snug">
              لنبدأ تنفيذ <span class="text-o2Cyan">حملتك أو مشروعك</span> القادم
            </h2>
            <p class="text-o2Muted text-sm sm:text-base leading-relaxed">
              تواصل معنا في القاهرة أو أرسل تفاصيل مشروعك عبر النموذج لتحديد خطة التصوير أو المونتاج والميزانية المناسبة.
            </p>

            <!-- Direct Contact Cards -->
            <div class="space-y-3.5 pt-2">
              <a id="whatsapp-link" href="https://wa.me/201001234567" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-4 rounded-2xl bg-o2Surface border border-o2Border hover:border-o2Cyan/60 transition-all group">
                <div class="flex items-center gap-3.5">
                  <div class="w-11 h-11 rounded-xl bg-o2Cyan/15 border border-o2Cyan/35 text-o2Cyan flex items-center justify-center font-latin font-bold text-xs">
                    WA
                  </div>
                  <div>
                    <div class="font-display font-bold text-sm sm:text-base text-o2Light group-hover:text-o2Cyan transition-colors">واتساب وهاتف مباشر</div>
                    <div id="contact-phone-display" class="text-xs text-o2Muted font-latin" dir="ltr">+20 100 123 4567 • +20 111 234 5678</div>
                  </div>
                </div>
                <span class="text-o2Muted group-hover:text-o2Cyan transition-colors">←</span>
              </a>

              <a id="email-link" href="mailto:info@o2media.com" class="flex items-center justify-between p-4 rounded-2xl bg-o2Surface border border-o2Border hover:border-o2Orange/60 transition-all group">
                <div class="flex items-center gap-3.5">
                  <div class="w-11 h-11 rounded-xl bg-o2Orange/15 border border-o2Orange/35 text-o2Orange flex items-center justify-center">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                      <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
                      <polyline points="22,6 12,13 2,6"></polyline>
                    </svg>
                  </div>
                  <div>
                    <div class="font-display font-bold text-sm sm:text-base text-o2Light group-hover:text-o2Orange transition-colors">البريد الإلكتروني والموقع</div>
                    <div id="contact-email-display" class="text-xs text-o2Muted font-latin" dir="ltr">info@o2media.com • www.o2media.com</div>
                  </div>
                </div>
                <span class="text-o2Muted group-hover:text-o2Orange transition-colors">←</span>
              </a>
            </div>

            <!-- Social & Location -->
            <div class="pt-3 space-y-3">
              <div class="text-xs text-o2Muted flex items-center justify-between bg-o2Surface/80 px-4 py-2.5 rounded-xl border border-o2Border">
                <span>المقر: القاهرة، مصر (Cairo, Egypt)</span>
                <span class="font-latin text-o2Cyan font-semibold" dir="ltr">+20 122 345 6789</span>
              </div>
              <div class="flex flex-wrap items-center gap-2.5">
                <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-xl bg-o2Surface border border-o2Border hover:border-o2Cyan/50 text-xs sm:text-sm text-o2Light hover:text-o2Cyan transition-colors font-latin" dir="ltr">
                  Instagram @O2MediaOfficial
                </a>
                <a href="https://youtube.com" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-xl bg-o2Surface border border-o2Border hover:border-o2Orange/50 text-xs sm:text-sm text-o2Light hover:text-o2Orange transition-colors font-latin" dir="ltr">
                  YouTube
                </a>
                <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-xl bg-o2Surface border border-o2Border hover:border-o2Cyan/50 text-xs sm:text-sm text-o2Light hover:text-o2Cyan transition-colors font-latin" dir="ltr">
                  LinkedIn
                </a>
              </div>
            </div>
          </div>

          <!-- Left: Working Inquiry Form -->
          <div class="lg:col-span-7">
            <form id="inquiry-form" class="rounded-3xl bg-o2Surface border border-o2Border p-6 sm:p-8 space-y-5 shadow-cardDark">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                <div>
                  <label for="client-name" class="block text-xs sm:text-sm font-display font-bold text-o2Light mb-2">الاسم الكامل أو اسم الشركة *</label>
                  <input id="client-name" name="name" type="text" required placeholder="مثال: كريم حسن — شركة الأفق" class="w-full px-4 py-3 rounded-xl bg-o2Dark border border-o2Border focus:border-o2Cyan focus:outline-none text-sm text-o2Light placeholder:text-o2Muted/50 transition-colors" />
                </div>
                <div>
                  <label for="client-contact" class="block text-xs sm:text-sm font-display font-bold text-o2Light mb-2">البريد الإلكتروني أو رقم الجوال *</label>
                  <input id="client-contact" name="contact" type="text" required placeholder="name@company.com أو +20 10..." class="w-full px-4 py-3 rounded-xl bg-o2Dark border border-o2Border focus:border-o2Cyan focus:outline-none text-sm text-o2Light placeholder:text-o2Muted/50 transition-colors" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-5">
                <div>
                  <label for="project-type" class="block text-xs sm:text-sm font-display font-bold text-o2Light mb-2">نوع الخدمة</label>
                  <select id="project-type" name="projectType" class="w-full px-4 py-3 rounded-xl bg-o2Dark border border-o2Border focus:border-o2Cyan focus:outline-none text-sm text-o2Light transition-colors">
                    <option value="تصوير فوتوغرافي">تصوير فوتوغرافي</option>
                    <option value="تصوير فيديو وإخراج">تصوير فيديو وإخراج</option>
                    <option value="مونتاج وموشن جرافيك">مونتاج وموشن جرافيك</option>
                    <option value="حملة إنتاج وتسويق متكاملة">حملة إنتاج وتسويق متكاملة</option>
                  </select>
                </div>

                <div>
                  <label for="budget-range" class="block text-xs sm:text-sm font-display font-bold text-o2Light mb-2">الميزانية التقديرية</label>
                  <select id="budget-range" name="budget" class="w-full px-4 py-3 rounded-xl bg-o2Dark border border-o2Border focus:border-o2Cyan focus:outline-none text-sm text-o2Light transition-colors">
                    <option value="اقتصادية / مشروع محدد">اقتصادية / مشروع محدد</option>
                    <option value="متوسطة ($500 - $1,500)">متوسطة ($500 - $1,500)</option>
                    <option value="حملة إعلامية ($1,500 - $4,000)">حملة إعلامية ($1,500 - $4,000)</option>
                    <option value="إنتاج ضخم (+$4,000)">إنتاج ضخم (+$4,000)</option>
                  </select>
                </div>

                <div>
                  <label for="timeline-select" class="block text-xs sm:text-sm font-display font-bold text-o2Light mb-2">الإطار الزمني</label>
                  <select id="timeline-select" name="timeline" class="w-full px-4 py-3 rounded-xl bg-o2Dark border border-o2Border focus:border-o2Cyan focus:outline-none text-sm text-o2Light transition-colors">
                    <option value="عاجل (خلال أسبوع)">عاجل (خلال أسبوع)</option>
                    <option value="خلال أسبوعين إلى 3 أسابيع">خلال أسبوعين إلى 3 أسابيع</option>
                    <option value="خلال شهر">خلال شهر</option>
                    <option value="مرن / قيد التخطيط">مرن / قيد التخطيط</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="project-message" class="block text-xs sm:text-sm font-display font-bold text-o2Light mb-2">تفاصيل المشروع والأهداف التسويقية *</label>
                <textarea id="project-message" name="message" rows="4" required placeholder="اكتب تفاصيل المشروع، عدد الصور أو الفيديوهات المطلوبة، وأي مراجع بصرية تفضلها..." class="w-full px-4 py-3 rounded-xl bg-o2Dark border border-o2Border focus:border-o2Cyan focus:outline-none text-sm text-o2Light placeholder:text-o2Muted/50 transition-colors resize-y"></textarea>
              </div>

              <!-- Status / Message Box (Never using alert()) -->
              <div id="form-feedback" class="hidden rounded-2xl p-4 text-sm border"></div>

              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pt-1">
                <span class="text-xs text-o2Muted">
                  يتم تجهيز ملخص الطلب تلقائياً مع إمكانية إرساله عبر واتساب أو نسخه.
                </span>
                <button type="submit" class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-2xl bg-o2Cyan hover:bg-o2CyanDeep text-o2Dark hover:text-white font-display font-extrabold text-sm transition-all shadow-cyanGlow active:scale-[0.98]">
                  <span>إرسال طلب المشروع</span>
                  <svg class="w-4 h-4 rotate-180" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                    <line x1="22" y1="2" x2="11" y2="13"></line>
                    <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
                  </svg>
                </button>
              </div>
            </form>
          </div>

        </div>
      </div>
    </section>
  </main>

  <!-- =========================================================
       FOOTER
  ========================================================== -->
  <footer class="py-8 border-t border-o2Border bg-o2Dark text-center sm:text-right">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs sm:text-sm text-o2Muted">
      <p id="footer-copyright">© 2026 O₂ Media — جميع الحقوق محفوظة.</p>
      <p class="font-latin text-xs" dir="ltr">MEDIA PRODUCTION &amp; MARKETING • CAIRO, EGYPT</p>
    </div>
  </footer>

  <!-- =========================================================
       PROJECT LIGHTBOX / DETAIL MODAL
  ========================================================== -->
  <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-black/85 backdrop-blur-md overflow-y-auto" role="dialog" aria-modal="true" aria-labelledby="modal-project-title">
    <div id="project-modal-card" class="animate-modal relative w-full max-w-4xl rounded-3xl bg-o2Surface border border-o2Border shadow-2xl overflow-hidden my-auto">

      <!-- Modal Top Bar -->
      <div class="flex items-center justify-between px-5 sm:px-7 py-4 border-b border-o2Border bg-o2Elevated/70">
        <div class="flex items-center gap-2.5">
          <span id="modal-category-badge" class="px-3 py-1 rounded-full bg-o2Cyan/15 border border-o2Cyan/35 text-o2Cyan font-display font-bold text-xs"></span>
          <span id="modal-client-badge" class="text-xs text-o2Muted"></span>
        </div>
        <button id="close-project-modal" type="button" aria-label="إغلاق نافذة المشروع" class="p-2 rounded-xl bg-o2Dark/80 hover:bg-o2Dark text-o2Muted hover:text-o2Light border border-o2Border transition-colors">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>

      <!-- Media Area -->
      <div id="modal-media-container" class="w-full aspect-video bg-o2Dark relative overflow-hidden"></div>

      <!-- Project Details Body -->
      <div class="p-5 sm:p-8 space-y-6 text-right max-h-[65vh] overflow-y-auto">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h3 id="modal-project-title" class="font-display font-extrabold text-xl sm:text-2xl text-o2Light"></h3>
            <p id="modal-role-text" class="text-xs sm:text-sm text-o2Orange font-medium mt-1"></p>
          </div>
          <a id="modal-external-link" href="#contact" class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-xl bg-o2Elevated hover:bg-o2Cyan hover:text-o2Dark text-o2Light border border-o2Border text-xs font-display font-bold transition-colors self-start sm:self-auto">
            <span>اطلب مشروعاً مشابهاً</span>
            <span>←</span>
          </a>
        </div>

        <p id="modal-description" class="text-sm sm:text-base text-o2Muted leading-relaxed"></p>

        <!-- Technical Specs Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="p-4 rounded-2xl bg-o2Dark/80 border border-o2Border">
            <div class="text-[11px] font-display font-bold text-o2Cyan mb-1">الكاميرا والعدسات</div>
            <div id="modal-camera-spec" class="text-xs sm:text-sm text-o2Light leading-relaxed"></div>
          </div>
          <div class="p-4 rounded-2xl bg-o2Dark/80 border border-o2Border">
            <div class="text-[11px] font-display font-bold text-o2Orange mb-1">المونتاج والتلوين</div>
            <div id="modal-edit-spec" class="text-xs sm:text-sm text-o2Light leading-relaxed"></div>
          </div>
          <div class="p-4 rounded-2xl bg-o2Dark/80 border border-o2Border">
            <div class="text-[11px] font-display font-bold text-o2Cyan mb-1">المدة / الأبعاد</div>
            <div id="modal-format-spec" class="text-xs sm:text-sm text-o2Light leading-relaxed"></div>
          </div>
        </div>

        <!-- Production & Post Notes -->
        <div class="p-4 sm:p-5 rounded-2xl bg-o2Cyan/5 border border-o2Cyan/25 space-y-2">
          <div class="font-display font-bold text-xs sm:text-sm text-o2Cyan">
            ملاحظات التنفيذ وما بعد الإنتاج (Production &amp; Post Notes)
          </div>
          <p id="modal-notes" class="text-xs sm:text-sm text-o2Light/90 leading-relaxed"></p>
        </div>
      </div>

    </div>
  </div>

  <!-- =========================================================
       SHOWREEL MODAL
  ========================================================== -->
  <div id="showreel-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-black/90 backdrop-blur-md" role="dialog" aria-modal="true" aria-labelledby="showreel-modal-title">
    <div class="animate-modal w-full max-w-4xl rounded-3xl bg-o2Surface border border-o2Border overflow-hidden shadow-2xl">
      <div class="flex items-center justify-between px-5 py-4 border-b border-o2Border bg-o2Elevated/70">
        <div>
          <h3 id="showreel-modal-title" class="font-display font-extrabold text-base sm:text-lg text-o2Light">O₂ Media Showreel 2026</h3>
          <p class="text-xs text-o2Muted">أضف رابط تضمين YouTube أو Vimeo في <span class="font-latin text-o2Cyan" dir="ltr">O2_CONFIG.showreelEmbedUrl</span> لعرض الفيديو مباشرة</p>
        </div>
        <button id="close-showreel-modal" type="button" aria-label="إغلاق Showreel" class="p-2 rounded-xl bg-o2Dark text-o2Muted hover:text-o2Light border border-o2Border transition-colors">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>

      <div id="showreel-player-container" class="aspect-video w-full bg-o2Dark"></div>
    </div>
  </div>

  <!-- =========================================================
       JAVASCRIPT: O2 MEDIA CONFIG, EMBLEM INJECTION, FILTER & FORM
  ========================================================== -->
  <script>
    /**
     * =========================================================================
     * 1. O2 MEDIA BRAND CONFIGURATION & PORTFOLIO PROJECTS
     * =========================================================================
     */
    const O2_CONFIG = {
      brandName: 'O₂ Media',
      tagline: 'MEDIA PRODUCTION & MARKETING',
      whatsappNumber: '201001234567',
      phoneDisplay: '+20 100 123 4567 • +20 111 234 5678',
      email: 'info@o2media.com',
      website: 'www.o2media.com',
      handle: '@O2MediaOfficial',
      location: 'Cairo, Egypt',
      // ضع رابط تضمين YouTube أو Vimeo هنا مثل: 'https://www.youtube.com/embed/VIDEO_ID'
      showreelEmbedUrl: '',
      showreelPoster: 'https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&w=1400&q=85',
      copyright: '© 2026 O₂ Media — جميع الحقوق محفوظة.'
    };

    const PORTFOLIO_PROJECTS = [
      {
        id: 'o2-proj-1',
        title: 'حملة إطلاق علامة تجارية بصرية متكاملة',
        category: 'commercial',
        categoryLabel: 'فيديوهات تجارية وإعلانية',
        client: 'مجموعة رؤية للتطوير',
        role: 'إنتاج فيديو تجاري، إخراج بصري، ومونتاج',
        thumbnail: 'https://images.unsplash.com/photo-1579547534892-85c1778170fd?auto=format&fit=crop&w=1000&q=80',
        videoEmbedUrl: '',
        cameraSpec: 'Sony FX3 • عدسات 24mm و 35mm GM + حركة Gimbal سينمائية',
        editSpec: 'Premiere Pro + DaVinci Resolve Studio (تلوين أزرق وبرتقالي متوازن)',
        formatSpec: '01:15 دقيقة • 4K 24fps • نسخ 16:9 و 9:16',
        notes: 'تم مزج إضاءة المشاهد بألوان تعكس حيوية الهوية البصرية مع إيقاع مونتاج متصاعد يخدم الرسالة التسويقية للحملة.'
      },
      {
        id: 'o2-proj-2',
        title: 'جلسة تصوير منتجات وحملات رقمية',
        category: 'photography',
        categoryLabel: 'تصوير فوتوغرافي',
        client: 'متجر كيان للمنتجات الحديثة',
        role: 'تصوير منتجات وتنسيق إضاءة ومعالجة لونية',
        thumbnail: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=1000&q=80',
        videoEmbedUrl: '',
        cameraSpec: 'Sony A7R V • عدسة 90mm Macro + إضاءة استوديو موجهة',
        editSpec: 'Capture One + Lightroom + Photoshop',
        formatSpec: '22 صورة عالية الدقة • 4:5 و 1:1 للمتجر والإعلانات',
        notes: 'التركيز على إبراز التفاصيل الدقيقة والخامات بوضوح عالٍ مع الحفاظ على تناسق الإضاءة عبر جميع الصور.'
      },
      {
        id: 'o2-proj-3',
        title: 'مونتاج وموشن جرافيك لحملة تسويقية',
        category: 'editing',
        categoryLabel: 'مونتاج وموشن',
        client: 'منصة نمو للأعمال',
        role: 'مونتاج إيقاعي، موشن جرافيك، وهندسة صوتية',
        thumbnail: 'https://images.unsplash.com/photo-1574717024653-61fd311305da?auto=format&fit=crop&w=1000&q=80',
        videoEmbedUrl: '',
        cameraSpec: 'لقطات إنتاجية + عناصر موشن جرافيك وتايبوغرافي متحرك 4K',
        editSpec: 'After Effects + Premiere Pro + Sound Design',
        formatSpec: '00:50 دقيقة • 4K 60fps • 16:9 و 9:16',
        notes: 'توظيف انتقالات حركية سلسة ومؤثرات صوتية دقيقة لتوضيح الفكرة التسويقية خلال ثوانٍ معدودة.'
      },
      {
        id: 'o2-proj-4',
        title: 'بورتريه مؤسسين وفرق عمل في القاهرة',
        category: 'photography',
        categoryLabel: 'تصوير فوتوغرافي',
        client: 'شركة دلتا للحلول الرقمية',
        role: 'تصوير بورتريه تحريري وتصحيح ألوان',
        thumbnail: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=1000&q=80',
        videoEmbedUrl: '',
        cameraSpec: 'Sony A7S III • عدسة 85mm f/1.4 GM + Key Light ناعم',
        editSpec: 'Lightroom Classic + معالجة بشرة طبيعية',
        formatSpec: '16 صورة بورتريه للموقع الرسمي والملفات التعريفية • 4:5',
        notes: 'تقديم صورة احترافية واثقة تحافظ على الملامح الطبيعية وتعزز الثقة المؤسسية للعلامة التجارية.'
      },
      {
        id: 'o2-proj-5',
        title: 'تغطية وإخراج فيلم فعالية ومعرض إبداعي',
        category: 'commercial',
        categoryLabel: 'فيديوهات تجارية وإعلانية',
        client: 'ملتقى القاهرة للإعلام والتسويق',
        role: 'إخراج تغطية، تصوير متعدد الكاميرات، ومونتاج',
        thumbnail: 'https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=1000&q=80',
        videoEmbedUrl: '',
        cameraSpec: '2x Sony FX3 + عدسات 24-70mm و 70-200mm f/2.8',
        editSpec: 'Premiere Pro + DaVinci Resolve (تسليم سريع للجمهور)',
        formatSpec: '01:40 دقيقة • 4K 24fps • 16:9',
        notes: 'توثيق أبرز اللحظات والكلمات والمشاركات التفاعلية في فيلم ملخص حي يعكس نجاح الفعالية.'
      },
      {
        id: 'o2-proj-6',
        title: 'تدريج لوني ومونتاج إعلان قصير',
        category: 'editing',
        categoryLabel: 'مونتاج وموشن',
        client: 'إنتاج داخلي — O₂ Media',
        role: 'Color Grading ومونتاج صوتي وبصري',
        thumbnail: 'https://images.unsplash.com/photo-1536240478700-b869070f9279?auto=format&fit=crop&w=1000&q=80',
        videoEmbedUrl: '',
        cameraSpec: 'لقطات 10-bit Log عالية النطاق الديناميكي',
        editSpec: 'DaVinci Resolve Studio (Color Pipeline + Film Emulation)',
        formatSpec: '00:40 دقيقة • 4K 24fps • 2.39:1',
        notes: 'تحسين التباين وتوازن الإضاءة في الظلال والهايلايت لإبراز العمق السينمائي قبل التسليم النهائي.'
      }
    ];

    /**
     * =========================================================================
     * 2. INJECT CUSTOM O2 MEDIA EMBLEM & APPLY CONFIG
     * =========================================================================
     */
    function injectEmblems() {
      const tpl = document.getElementById('o2-emblem-template');
      if (!tpl) return;
      const targetIds = ['nav-logo-mark', 'identity-emblem-box', 'card-front-emblem'];
      targetIds.forEach((id) => {
        const container = document.getElementById(id);
        if (container) {
          container.innerHTML = '';
          container.appendChild(tpl.content.cloneNode(true));
        }
      });
    }

    function applyConfig() {
      try {
        document.getElementById('brand-tagline').textContent = O2_CONFIG.tagline;
        document.getElementById('footer-copyright').textContent = O2_CONFIG.copyright;
        document.getElementById('contact-phone-display').textContent = O2_CONFIG.phoneDisplay;
        document.getElementById('contact-email-display').textContent = `${O2_CONFIG.email} • ${O2_CONFIG.website}`;

        const whatsappEl = document.getElementById('whatsapp-link');
        if (whatsappEl) whatsappEl.href = `https://wa.me/${O2_CONFIG.whatsappNumber}`;

        const emailEl = document.getElementById('email-link');
        if (emailEl) emailEl.href = `mailto:${O2_CONFIG.email}`;

        const heroPoster = document.getElementById('hero-poster-img');
        if (heroPoster && O2_CONFIG.showreelPoster) heroPoster.src = O2_CONFIG.showreelPoster;
      } catch (err) {
        console.error('Error applying O2 config:', err);
      }
    }

    /**
     * =========================================================================
     * 3. FILTERABLE PORTFOLIO GRID
     * =========================================================================
     */
    const portfolioGrid = document.getElementById('portfolio-grid');
    const filterButtons = document.querySelectorAll('.filter-btn');

    function renderPortfolio(filter = 'all') {
      try {
        const items = filter === 'all'
          ? PORTFOLIO_PROJECTS
          : PORTFOLIO_PROJECTS.filter((p) => p.category === filter);

        portfolioGrid.innerHTML = '';

        items.forEach((project) => {
          const card = document.createElement('article');
          card.className = 'portfolio-card group rounded-3xl bg-o2Surface border border-o2Border hover:border-o2Cyan/55 overflow-hidden shadow-cardDark flex flex-col justify-between cursor-pointer transition-all duration-300';
          card.setAttribute('tabindex', '0');
          card.setAttribute('role', 'button');
          card.setAttribute('aria-label', `عرض تفاصيل مشروع ${project.title}`);

          card.innerHTML = `
            <div>
              <div class="aspect-[16/10] w-full relative overflow-hidden bg-o2Dark">
                <img
                  src="${project.thumbnail}"
                  onerror="this.onerror=null;this.src='https://placehold.co/800x500/11151C/1DA1F2?text=O2+MEDIA';"
                  alt="${project.title}"
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-o2Surface via-transparent to-black/25 opacity-95"></div>
                <span class="absolute top-3.5 right-3.5 px-3 py-1 rounded-full bg-o2Dark/85 backdrop-blur-md border border-o2Cyan/30 text-[11px] font-display font-bold text-o2Cyan">
                  ${project.categoryLabel}
                </span>
              </div>

              <div class="p-5 sm:p-6 space-y-2.5 text-right">
                <div class="text-xs text-o2Muted flex items-center justify-between gap-2">
                  <span>العميل: ${project.client}</span>
                  <span class="text-o2Orange font-bold">التفاصيل ←</span>
                </div>
                <h3 class="font-display font-extrabold text-lg sm:text-xl text-o2Light group-hover:text-o2Cyan transition-colors leading-snug">
                  ${project.title}
                </h3>
                <p class="text-xs sm:text-sm text-o2Muted line-clamp-2 leading-relaxed">
                  ${project.role} — ${project.notes}
                </p>
              </div>
            </div>

            <div class="px-5 sm:px-6 pb-5 pt-2 flex items-center justify-between text-[11px] text-o2Muted border-t border-o2Border/70">
              <span class="truncate max-w-[65%] font-latin" dir="ltr">${project.cameraSpec.split('•')[0]}</span>
              <span class="text-o2Light/85 font-medium">${project.formatSpec.split('•')[0]}</span>
            </div>
          `;

          const openHandler = () => openProjectModal(project.id);
          card.addEventListener('click', openHandler);
          card.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              openHandler();
            }
          });

          portfolioGrid.appendChild(card);
        });
      } catch (err) {
        console.error('Error rendering portfolio:', err);
      }
    }

    filterButtons.forEach((btn) => {
      btn.addEventListener('click', () => {
        const selected = btn.getAttribute('data-filter');
        filterButtons.forEach((b) => {
          const active = b === btn;
          b.setAttribute('aria-selected', active ? 'true' : 'false');
          b.className = active
            ? 'filter-btn px-4 py-2 rounded-xl font-display font-bold text-xs sm:text-sm bg-o2Cyan text-o2Dark transition-all'
            : 'filter-btn px-4 py-2 rounded-xl font-display font-bold text-xs sm:text-sm text-o2Muted hover:text-o2Light transition-all';
        });
        renderPortfolio(selected);
      });
    });

    /**
     * =========================================================================
     * 4. PROJECT LIGHTBOX MODAL
     * =========================================================================
     */
    const projectModal = document.getElementById('project-modal');
    const closeProjectModalBtn = document.getElementById('close-project-modal');

    function openProjectModal(projectId) {
      try {
        const project = PORTFOLIO_PROJECTS.find((p) => p.id === projectId);
        if (!project) return;

        document.getElementById('modal-category-badge').textContent = project.categoryLabel;
        document.getElementById('modal-client-badge').textContent = `العميل: ${project.client}`;
        document.getElementById('modal-project-title').textContent = project.title;
        document.getElementById('modal-role-text').textContent = `الدور: ${project.role}`;
        document.getElementById('modal-description').textContent =
          `إنتاج من ${O2_CONFIG.brandName} لصالح ${project.client}، يجمع بين الجودة البصرية والرسالة التسويقية الواضحة.`;
        document.getElementById('modal-camera-spec').textContent = project.cameraSpec;
        document.getElementById('modal-edit-spec').textContent = project.editSpec;
        document.getElementById('modal-format-spec').textContent = project.formatSpec;
        document.getElementById('modal-notes').textContent = project.notes;

        const mediaContainer = document.getElementById('modal-media-container');
        if (project.videoEmbedUrl && project.videoEmbedUrl.trim() !== '') {
          mediaContainer.innerHTML = `
            <iframe src="${project.videoEmbedUrl}" class="w-full h-full" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen title="${project.title}"></iframe>
          `;
        } else {
          mediaContainer.innerHTML = `
            <img src="${project.thumbnail}" onerror="this.onerror=null;this.src='https://placehold.co/1200x675/11151C/1DA1F2?text=O2+MEDIA';" alt="${project.title}" class="w-full h-full object-cover" />
          `;
        }

        const requestBtn = document.getElementById('modal-external-link');
        requestBtn.onclick = () => {
          closeProjectModal();
          selectServiceInForm(
            project.category === 'photography'
              ? 'تصوير فوتوغرافي'
              : project.category === 'editing'
              ? 'مونتاج وموشن جرافيك'
              : 'تصوير فيديو وإخراج'
          );
        };

        projectModal.classList.remove('hidden');
        projectModal.classList.add('flex');
        document.body.style.overflow = 'hidden';
      } catch (err) {
        console.error('Error opening modal:', err);
      }
    }

    function closeProjectModal() {
      projectModal.classList.add('hidden');
      projectModal.classList.remove('flex');
      document.getElementById('modal-media-container').innerHTML = '';
      document.body.style.overflow = '';
    }

    closeProjectModalBtn.addEventListener('click', closeProjectModal);
    projectModal.addEventListener('click', (e) => {
      if (e.target === projectModal) closeProjectModal();
    });

    /**
     * =========================================================================
     * 5. SHOWREEL MODAL
     * =========================================================================
     */
    const showreelModal = document.getElementById('showreel-modal');
    const openShowreelBtn = document.getElementById('open-showreel-btn');
    const closeShowreelModalBtn = document.getElementById('close-showreel-modal');
    const showreelPlayerContainer = document.getElementById('showreel-player-container');

    function openShowreelModal() {
      try {
        if (O2_CONFIG.showreelEmbedUrl && O2_CONFIG.showreelEmbedUrl.trim() !== '') {
          showreelPlayerContainer.innerHTML = `
            <iframe src="${O2_CONFIG.showreelEmbedUrl}" class="w-full h-full" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen title="O2 Media Showreel"></iframe>
          `;
        } else {
          showreelPlayerContainer.innerHTML = `
            <div class="relative w-full h-full flex flex-col items-center justify-center p-6 text-center bg-gradient-to-br from-o2Surface via-o2Dark to-black">
              <img src="${O2_CONFIG.showreelPoster}" alt="O2 Media Showreel" class="absolute inset-0 w-full h-full object-cover opacity-20" />
              <div class="relative z-10 max-w-lg space-y-4">
                <span class="inline-block px-3.5 py-1 rounded-full bg-o2Cyan/15 border border-o2Cyan/40 text-o2Cyan font-display font-bold text-xs">
                  مشغل Showreel — O₂ Media
                </span>
                <h4 class="font-display font-extrabold text-xl sm:text-2xl text-o2Light">
                  إنتاج إعلامي وتسويق إبداعي
                </h4>
                <p class="text-xs sm:text-sm text-o2Muted leading-relaxed">
                  أضف رابط التضمين من YouTube أو Vimeo داخل <span class="font-latin text-o2Orange" dir="ltr">O2_CONFIG.showreelEmbedUrl</span> لتشغيل فيلم العرض مباشرة.
                </p>
                <div class="pt-2">
                  <button type="button" onclick="closeShowreelModal(); document.getElementById('portfolio').scrollIntoView({behavior:'smooth'});" class="px-5 py-2.5 rounded-xl bg-o2Cyan text-o2Dark font-display font-bold text-xs sm:text-sm hover:bg-o2CyanDeep hover:text-white transition-colors">
                    استعراض الأعمال التفصيلية
                  </button>
                </div>
              </div>
            </div>
          `;
        }

        showreelModal.classList.remove('hidden');
        showreelModal.classList.add('flex');
        document.body.style.overflow = 'hidden';
      } catch (err) {
        console.error('Error opening showreel:', err);
      }
    }

    function closeShowreelModal() {
      showreelModal.classList.add('hidden');
      showreelModal.classList.remove('flex');
      showreelPlayerContainer.innerHTML = '';
      document.body.style.overflow = '';
    }

    openShowreelBtn.addEventListener('click', openShowreelModal);
    closeShowreelModalBtn.addEventListener('click', closeShowreelModal);
    showreelModal.addEventListener('click', (e) => {
      if (e.target === showreelModal) closeShowreelModal();
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        if (!projectModal.classList.contains('hidden')) closeProjectModal();
        if (!showreelModal.classList.contains('hidden')) closeShowreelModal();
      }
    });

    /**
     * =========================================================================
     * 6. MOBILE NAVIGATION & INQUIRY FORM
     * =========================================================================
     */
    const mobileMenuBtn = document.getElementById('mobile-menu-btn');
    const mobileMenu = document.getElementById('mobile-menu');
    const menuIconOpen = document.getElementById('menu-icon-open');
    const menuIconClose = document.getElementById('menu-icon-close');

    mobileMenuBtn.addEventListener('click', () => {
      const hidden = mobileMenu.classList.contains('hidden');
      mobileMenu.classList.toggle('hidden', !hidden);
      menuIconOpen.classList.toggle('hidden', hidden);
      menuIconClose.classList.toggle('hidden', !hidden);
    });

    document.querySelectorAll('.mobile-nav-link').forEach((link) => {
      link.addEventListener('click', () => {
        mobileMenu.classList.add('hidden');
        menuIconOpen.classList.remove('hidden');
        menuIconClose.classList.add('hidden');
      });
    });

    function selectServiceInForm(serviceValue) {
      const selectEl = document.getElementById('project-type');
      if (selectEl) {
        const exists = Array.from(selectEl.options).some((opt) => opt.value === serviceValue);
        if (exists) selectEl.value = serviceValue;
      }
      document.getElementById('contact')?.scrollIntoView({ behavior: 'smooth' });
    }

    const inquiryForm = document.getElementById('inquiry-form');
    const formFeedback = document.getElementById('form-feedback');

    function showFeedbackBox(type, messageHtml) {
      formFeedback.classList.remove('hidden');
      formFeedback.className = type === 'success'
        ? 'rounded-2xl p-4 text-sm border bg-sky-950/50 border-o2Cyan/45 text-sky-100 space-y-3'
        : 'rounded-2xl p-4 text-sm border bg-red-950/50 border-red-500/40 text-red-200 space-y-2';
      formFeedback.innerHTML = messageHtml;
    }

    inquiryForm.addEventListener('submit', (e) => {
      e.preventDefault();
      try {
        const name = document.getElementById('client-name').value.trim();
        const contact = document.getElementById('client-contact').value.trim();
        const projectType = document.getElementById('project-type').value;
        const budget = document.getElementById('budget-range').value;
        const timeline = document.getElementById('timeline-select').value;
        const message = document.getElementById('project-message').value.trim();

        if (!name || !contact || !message) {
          showFeedbackBox('error', '<p class="font-display font-bold">يرجى تعبئة الاسم، وسيلة التواصل، وتفاصيل المشروع.</p>');
          return;
        }

        const summaryText =
          `طلب مشروع جديد — ${O2_CONFIG.brandName}\n` +
          `الاسم/الجهة: ${name}\n` +
          `التواصل: ${contact}\n` +
          `الخدمة: ${projectType}\n` +
          `الميزانية: ${budget}\n` +
          `الإطار الزمني: ${timeline}\n` +
          `التفاصيل: ${message}`;

        try {
          localStorage.setItem('o2_media_last_inquiry', JSON.stringify({
            name, contact, projectType, budget, timeline, message, date: new Date().toISOString()
          }));
        } catch (_) {}

        const whatsappUrl = `https://wa.me/${O2_CONFIG.whatsappNumber}?text=${encodeURIComponent(summaryText)}`;

        showFeedbackBox(
          'success',
          `
            <div class="font-display font-bold text-o2Cyan">تم تجهيز ملخص طلبك لدى O₂ Media بنجاح!</div>
            <p class="text-xs sm:text-sm text-o2Light/90 leading-relaxed">
              شكراً لك يا <strong>${name}</strong>. يمكنك إرسال التفاصيل مباشرة عبر واتساب أو نسخ الملخص.
            </p>
            <div class="flex flex-wrap items-center gap-2.5 pt-1">
              <a href="${whatsappUrl}" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-xl bg-o2Cyan hover:bg-o2CyanDeep text-o2Dark hover:text-white font-display font-bold text-xs transition-colors">
                إرسال عبر واتساب مباشرة
              </a>
              <button type="button" id="copy-inquiry-btn" class="px-4 py-2 rounded-xl bg-o2Dark/80 hover:bg-o2Dark text-o2Light border border-white/15 font-display font-bold text-xs transition-colors">
                نسخ نص الطلب
              </button>
            </div>
          `
        );

        const copyBtn = document.getElementById('copy-inquiry-btn');
        if (copyBtn) {
          copyBtn.addEventListener('click', () => {
            const tempArea = document.createElement('textarea');
            tempArea.value = summaryText;
            document.body.appendChild(tempArea);
            tempArea.select();
            try {
              document.execCommand('copy');
              copyBtn.textContent = 'تم النسخ ✓';
            } catch (_) {
              copyBtn.textContent = 'تعذر النسخ';
            }
            document.body.removeChild(tempArea);
          });
        }
      } catch (err) {
        console.error('Form error:', err);
        showFeedbackBox('error', '<p>حدث خطأ أثناء تجهيز الطلب. يمكنك التواصل مباشرة عبر البريد أو واتساب.</p>');
      }
    });

    // Boot
    injectEmblems();
    applyConfig();
    renderPortfolio('all');
  </script>
</body>
</html>
