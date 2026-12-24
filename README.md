
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Ucchitha is a 100% free community thrift and donation platform starting in Parvathipuram Manyam district, Andhra Pradesh. Share and request books, clothes, kitchenware, and essentials." />
  <title>Ucchitha — Free Community Giving in Parvathipuram Manyam</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            cream: '#FAF8F5',
            tealbrand: {
              50: '#F0FDFA',
              100: '#CCFBF1',
              600: '#0D9488',
              700: '#0F766E',
              800: '#115E59',
              900: '#134E4A',
            },
            amberbrand: {
              50: '#FFFBEB',
              100: '#FEF3C7',
              500: '#F59E0B',
              600: '#D97706',
            }
          }
        }
      }
    };
  </script>
  <style>
    .item-card {
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .item-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 14px 28px -10px rgba(15, 118, 110, 0.16);
    }
    .modal-scroll::-webkit-scrollbar {
      width: 6px;
    }
    .modal-scroll::-webkit-scrollbar-thumb {
      background-color: #cbd5e1;
      border-radius: 9999px;
    }
  </style>
</head>
<body class="bg-cream text-slate-800 font-sans antialiased selection:bg-tealbrand-100 selection:text-tealbrand-900">

  <!-- TOAST CONTAINER -->
  <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- =====================================================================
       HEADER & NAVIGATION
  ====================================================================== -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200/80 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between py-3 gap-4">
        <!-- Logo & Tagline -->
        <a href="#home" class="flex items-center gap-3 group shrink-0">
          <div class="w-11 h-11 rounded-2xl bg-tealbrand-700 text-white flex items-center justify-center shadow-md group-hover:bg-tealbrand-800 transition">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
            </svg>
          </div>
          <div class="leading-tight">
            <span class="block text-xl font-extrabold tracking-tight text-tealbrand-900">Ucchitha</span>
            <span class="hidden sm:block text-xs font-medium text-amberbrand-600">Give Free. Help Someone. Build Community.</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden lg:flex items-center gap-5 text-sm font-medium text-slate-600">
          <a href="#home" class="hover:text-tealbrand-700 transition">Home</a>
          <a href="#browse" class="hover:text-tealbrand-700 transition">Browse Items</a>
          <a href="#how-it-works" class="hover:text-tealbrand-700 transition">How It Works</a>
          <a href="#reviews" class="hover:text-tealbrand-700 transition">Reviews</a>
          <a href="#about" class="hover:text-tealbrand-700 transition">About</a>
          <a href="#terms" class="hover:text-tealbrand-700 transition">Terms</a>
        </nav>

        <!-- Header Actions (Account + Donate) -->
        <div class="flex items-center gap-2 sm:gap-3">
          <!-- Auth Area (Signed Out) -->
          <div id="authSignedOut" class="flex items-center gap-2">
            <button type="button" onclick="openAuthModal('signin')" class="hidden sm:inline-flex items-center gap-1.5 text-sm font-semibold text-tealbrand-800 hover:text-tealbrand-900 bg-tealbrand-50 hover:bg-tealbrand-100 border border-tealbrand-100 px-3.5 py-2.5 rounded-xl transition cursor-pointer">
              Sign In
            </button>
          </div>

          <!-- Auth Area (Signed In) -->
          <div id="authSignedIn" class="hidden flex items-center gap-2">
            <button type="button" onclick="openAccountModal()" class="inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs sm:text-sm font-semibold px-3 py-2 rounded-xl transition cursor-pointer">
              <span id="headerUserAvatar" class="w-6 h-6 rounded-full bg-amberbrand-500 text-slate-900 flex items-center justify-center text-xs font-extrabold">U</span>
              <span id="headerUserName" class="max-w-[90px] truncate hidden sm:inline">Member</span>
            </button>
            <button type="button" onclick="handleSignOut()" class="text-xs font-semibold text-rose-600 hover:text-rose-700 px-2.5 py-2 rounded-xl hover:bg-rose-50 transition cursor-pointer">
              Sign Out
            </button>
          </div>

          <button type="button" onclick="openDonateModal()" class="inline-flex items-center gap-1.5 bg-tealbrand-700 hover:bg-tealbrand-800 text-white text-xs sm:text-sm font-semibold px-3.5 sm:px-4 py-2.5 rounded-xl shadow-sm transition cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
            </svg>
            <span class="hidden sm:inline">Donate an Item</span>
            <span class="sm:hidden">Donate</span>
          </button>

          <!-- Mobile Menu Toggle -->
          <button id="mobileMenuBtn" type="button" aria-label="Toggle Menu" class="lg:hidden p-2.5 rounded-xl border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div id="mobileMenu" class="hidden lg:hidden pb-4 pt-2 border-t border-slate-100 flex flex-col gap-1 text-sm font-medium text-slate-700">
        <a href="#home" class="mobile-nav-link px-3 py-2.5 rounded-xl hover:bg-tealbrand-50 hover:text-tealbrand-800">Home</a>
        <a href="#browse" class="mobile-nav-link px-3 py-2.5 rounded-xl hover:bg-tealbrand-50 hover:text-tealbrand-800">Browse Items</a>
        <a href="#how-it-works" class="mobile-nav-link px-3 py-2.5 rounded-xl hover:bg-tealbrand-50 hover:text-tealbrand-800">How It Works</a>
        <a href="#reviews" class="mobile-nav-link px-3 py-2.5 rounded-xl hover:bg-tealbrand-50 hover:text-tealbrand-800">Reviews &amp; Ratings</a>
        <a href="#about" class="mobile-nav-link px-3 py-2.5 rounded-xl hover:bg-tealbrand-50 hover:text-tealbrand-800">About</a>
        <a href="#terms" class="mobile-nav-link px-3 py-2.5 rounded-xl hover:bg-tealbrand-50 hover:text-tealbrand-800">Terms &amp; Conditions</a>
        <button id="mobileAuthBtn" type="button" onclick="openAuthModal('signin'); closeMobileMenu();" class="text-left px-3 py-2.5 rounded-xl text-tealbrand-700 font-semibold hover:bg-tealbrand-50">Sign In / Create Account</button>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       HERO SECTION (#home)
  ====================================================================== -->
  <section id="home" class="relative overflow-hidden bg-gradient-to-br from-tealbrand-900 via-tealbrand-800 to-tealbrand-700 text-white">
    <div class="absolute inset-0 opacity-10 pointer-events-none">
      <div class="absolute -top-24 -right-24 w-96 h-96 rounded-full bg-amberbrand-500 blur-3xl"></div>
      <div class="absolute -bottom-24 -left-24 w-96 h-96 rounded-full bg-teal-300 blur-3xl"></div>
    </div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-20">
      <div class="max-w-3xl mx-auto text-center space-y-6">
        <span class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 border border-white/20 text-amber-300 text-xs sm:text-sm font-semibold">
          <span>Parvathipuram Manyam</span>
          <span>•</span>
          <span>100% Free</span>
          <span>•</span>
          <span>Zero Scams</span>
        </span>

        <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight leading-tight">
          Give away what you don’t need. Help a neighbor for <span class="text-amber-300">free</span>.
        </h1>

        <p class="text-sm sm:text-lg text-teal-100 leading-relaxed max-w-2xl mx-auto">
          Starting in <strong>Parvathipuram Manyam district</strong>, <strong>Ucchitha</strong> (meaning <em>free</em> in Telugu) connects kind donors with neighbors who genuinely need books, clothes, kitchenware, toys, and everyday essentials—with no money involved.
        </p>

        <!-- Hero Search Bar -->
        <form onsubmit="handleHeroSearch(event)" class="max-w-2xl mx-auto flex flex-col sm:flex-row gap-2.5 bg-white p-2 rounded-2xl shadow-xl">
          <div class="flex-1 flex items-center gap-2 px-3">
            <svg class="w-5 h-5 text-slate-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
            </svg>
            <input id="heroSearchInput" type="text" placeholder="Search books, rice cooker, clothes, or city..." class="w-full py-2.5 text-sm text-slate-800 placeholder-slate-400 focus:outline-none" />
          </div>
          <button type="submit" class="bg-amberbrand-500 hover:bg-amberbrand-600 text-slate-900 font-bold text-sm px-6 py-3 rounded-xl transition cursor-pointer">
            Find Free Items
          </button>
        </form>

        <!-- Quick Stats -->
        <div class="grid grid-cols-3 gap-4 max-w-lg mx-auto pt-4">
          <div class="bg-white/10 border border-white/15 rounded-2xl py-3 px-2">
            <p id="statTotalItems" class="text-xl sm:text-2xl font-extrabold text-white">9</p>
            <p class="text-[11px] sm:text-xs text-teal-100">Free Listings</p>
          </div>
          <div class="bg-white/10 border border-white/15 rounded-2xl py-3 px-2">
            <p id="statAvgRating" class="text-xl sm:text-2xl font-extrabold text-amber-300">4.8 ★</p>
            <p class="text-[11px] sm:text-xs text-teal-100">Community Rating</p>
          </div>
          <div class="bg-white/10 border border-white/15 rounded-2xl py-3 px-2">
            <p class="text-xl sm:text-2xl font-extrabold text-white">₹0</p>
            <p class="text-[11px] sm:text-xs text-teal-100">Always Free</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       BROWSE ITEMS SECTION (#browse)
  ====================================================================== -->
  <section id="browse" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16">
    <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-6">
      <div>
        <span class="text-xs font-bold uppercase tracking-wider text-tealbrand-700">Available Now</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900">Browse Free Items</h2>
      </div>

      <!-- Inline Grid Search & Area Filter -->
      <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2 w-full md:w-auto">
        <select id="locationFilter" onchange="applyFilters()" class="px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white text-sm text-slate-700 focus:outline-none focus:ring-2 focus:ring-tealbrand-600">
          <option value="All">All Areas (Manyam Launch)</option>
          <option value="Parvathipuram">Parvathipuram</option>
          <option value="Salur">Salur</option>
          <option value="Palakonda">Palakonda</option>
          <option value="Kurupam">Kurupam</option>
          <option value="Other">Other Towns</option>
        </select>
        <div class="flex items-center gap-2 sm:w-64">
          <input id="gridSearchInput" oninput="applyFilters()" type="text" placeholder="Filter by item or area..." class="w-full px-4 py-2.5 rounded-xl border border-slate-200 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
          <button type="button" onclick="resetFilters()" class="px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white hover:bg-slate-50 text-xs font-semibold text-slate-600 shrink-0 cursor-pointer">
            Reset
          </button>
        </div>
      </div>
    </div>

    <!-- Category Filters -->
    <div id="categoryFilters" class="flex flex-wrap gap-2 mb-8"></div>

    <!-- Items Grid -->
    <div id="itemsGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>

    <!-- Empty State -->
    <div id="emptyState" class="hidden text-center py-14 bg-white rounded-3xl border border-slate-200">
      <p class="text-4xl mb-2">🔍</p>
      <h3 class="text-lg font-bold text-slate-800">No matching items found</h3>
      <p class="text-sm text-slate-500 mt-1 mb-4">Try another keyword or clear your filters.</p>
      <button type="button" onclick="resetFilters()" class="bg-tealbrand-700 hover:bg-tealbrand-800 text-white text-sm font-semibold px-5 py-2.5 rounded-xl cursor-pointer">
        Show All Items
      </button>
    </div>
  </section>

  <!-- =====================================================================
       HOW IT WORKS SECTION (#how-it-works)
  ====================================================================== -->
  <section id="how-it-works" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16">
    <div class="text-center max-w-2xl mx-auto mb-10">
      <span class="text-xs font-bold uppercase tracking-wider text-tealbrand-700">Simple &amp; Safe</span>
      <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">How Ucchitha Works</h2>
    </div>

    <div class="grid md:grid-cols-3 gap-6">
      <div class="bg-white rounded-3xl border border-slate-200 p-7 shadow-sm">
        <div class="w-12 h-12 rounded-2xl bg-tealbrand-50 text-tealbrand-700 font-extrabold text-xl flex items-center justify-center mb-4">1</div>
        <h3 class="text-lg font-bold text-slate-900 mb-2">List or Browse Free</h3>
        <p class="text-sm text-slate-600 leading-relaxed">Sign in to post an item you no longer need, or browse categories to find essentials shared by neighbors.</p>
      </div>
      <div class="bg-white rounded-3xl border border-slate-200 p-7 shadow-sm">
        <div class="w-12 h-12 rounded-2xl bg-amberbrand-50 text-amberbrand-600 font-extrabold text-xl flex items-center justify-center mb-4">2</div>
        <h3 class="text-lg font-bold text-slate-900 mb-2">Meet Safely in Public</h3>
        <p class="text-sm text-slate-600 leading-relaxed">Coordinate a daytime pickup in a busy public location—like a library, bus stand, or community center. Never pay any fee.</p>
      </div>
      <div class="bg-white rounded-3xl border border-slate-200 p-7 shadow-sm">
        <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-700 font-extrabold text-xl flex items-center justify-center mb-4">3</div>
        <h3 class="text-lg font-bold text-slate-900 mb-2">Leave a Review &amp; Rating</h3>
        <p class="text-sm text-slate-600 leading-relaxed">Share your experience and rate the exchange to build trust and help keep the community honest and kind.</p>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       COMMUNITY REVIEWS & RATINGS SECTION (#reviews)
  ====================================================================== -->
  <section id="reviews" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16">
    <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10">
      <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-8 border-b border-slate-100">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-tealbrand-700">Community Trust</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">Reviews &amp; Ratings</h2>
          <p class="text-sm text-slate-600 mt-1">Real feedback from donors and neighbors who exchanged items on Ucchitha.</p>
        </div>

        <div class="flex items-center gap-4">
          <div class="text-right">
            <div class="flex items-center justify-end gap-1">
              <span id="reviewsAvgScore" class="text-2xl font-extrabold text-slate-900">4.8</span>
              <span class="text-amber-500 text-xl">★</span>
            </div>
            <p id="reviewsTotalCount" class="text-xs text-slate-500">Based on 4 reviews</p>
          </div>
          <button type="button" onclick="openReviewModal()" class="bg-tealbrand-700 hover:bg-tealbrand-800 text-white text-sm font-semibold px-5 py-3 rounded-xl shadow-sm transition cursor-pointer shrink-0">
            Write a Review
          </button>
        </div>
      </div>

      <!-- Reviews List -->
      <div id="reviewsGrid" class="grid md:grid-cols-2 gap-5 pt-8"></div>
    </div>
  </section>

  <!-- =====================================================================
       ABOUT THE FOUNDER SECTION (#about)
  ====================================================================== -->
  <section id="about" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16">
    <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
      <div class="grid md:grid-cols-12 items-center">
        <div class="md:col-span-4 bg-gradient-to-br from-tealbrand-800 to-tealbrand-900 text-white p-8 sm:p-10 flex flex-col items-center justify-center text-center h-full">
          <div class="w-28 h-28 rounded-full bg-amberbrand-500 text-slate-900 flex items-center justify-center text-3xl font-extrabold shadow-lg ring-4 ring-white/20 mb-4 select-none">
            KU
          </div>
          <h3 class="text-xl font-extrabold tracking-tight">Keerthi Uriti</h3>
          <p class="text-sm font-medium text-amber-300 mt-1">Founder of Ucchitha</p>
          <span class="mt-4 inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/10 border border-white/20 text-xs text-teal-50">
            Kindness • Honesty • Community
          </span>
        </div>

        <div class="md:col-span-8 p-7 sm:p-10 space-y-4">
          <span class="text-xs font-bold uppercase tracking-wider text-tealbrand-700">About the Founder</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 leading-tight">
            A simple idea built to help others genuinely.
          </h2>
          <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
            Hi, I’m <strong>Keerthi Uriti</strong>, the founder of <strong>Ucchitha</strong>. I created this platform with a heartfelt goal: to give everyone a simple, trustworthy space to pass on useful items for free to the people who need them most.
          </p>
          <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
            In Telugu, <em>“Ucchitha”</em> means <strong>free</strong>—and that spirit guides everything here. Instead of letting good books, clothes, or everyday essentials go to waste, we can share them directly with kindness and dignity. Every rule on this site exists to keep Ucchitha honest, safe, and protected with zero tolerance for scams, reselling, or misuse.
          </p>
          <div class="pt-2 flex flex-wrap gap-3">
            <button type="button" onclick="openDonateModal()" class="inline-flex items-center gap-2 bg-tealbrand-700 hover:bg-tealbrand-800 text-white text-sm font-semibold px-5 py-2.5 rounded-xl shadow-sm transition cursor-pointer">
              Join by Donating
            </button>
            <a href="#terms" class="inline-flex items-center gap-2 bg-cream hover:bg-amberbrand-50 border border-slate-200 text-slate-800 text-sm font-semibold px-5 py-2.5 rounded-xl transition">
              Read Our Rules
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       TERMS & CONDITIONS (#terms)
  ====================================================================== -->
  <section id="terms" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
    <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden">
      <div class="bg-tealbrand-900 text-white px-6 sm:px-10 py-8 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div>
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amberbrand-500/20 text-amber-300 text-xs font-semibold mb-2">
            Zero-Tolerance Community Policy
          </span>
          <h2 class="text-2xl sm:text-3xl font-extrabold">Terms &amp; Conditions</h2>
          <p class="text-teal-100 text-sm mt-1">Rules to keep Ucchitha strictly free, honest, and safe for everyone.</p>
        </div>
        <button type="button" onclick="openReportModal('')" class="inline-flex items-center gap-2 bg-rose-600 hover:bg-rose-700 text-white font-semibold text-sm px-5 py-3 rounded-xl shadow transition cursor-pointer shrink-0">
          Report a Scam / Misuse
        </button>
      </div>

      <div class="p-6 sm:p-10 space-y-8">
        <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
          By using <strong>Ucchitha</strong> to donate or request items, you agree to abide by these strict Terms &amp; Conditions. Any violation may result in immediate removal of listings and permanent ban from the community.
        </p>

        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <div class="p-5 rounded-2xl bg-rose-50/70 border border-rose-200/80">
            <h3 class="font-bold text-rose-900 text-sm sm:text-base mb-1.5 flex items-center gap-2"><span class="text-rose-600">✕</span> No Scams or Fraud</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">Deceptive listings, bait-and-switch tactics, impersonation, or requesting advance payments/shipping fees are strictly forbidden.</p>
          </div>
          <div class="p-5 rounded-2xl bg-rose-50/70 border border-rose-200/80">
            <h3 class="font-bold text-rose-900 text-sm sm:text-base mb-1.5 flex items-center gap-2"><span class="text-rose-600">✕</span> No Selling or Demanding Money</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">Every item listed on Ucchitha must be 100% free. Users may not demand cash, UPI transfers, gift cards, or paid favors.</p>
          </div>
          <div class="p-5 rounded-2xl bg-rose-50/70 border border-rose-200/80">
            <h3 class="font-bold text-rose-900 text-sm sm:text-base mb-1.5 flex items-center gap-2"><span class="text-rose-600">✕</span> No Hoarding or Reselling</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">Claiming free donations with the intent to resell them for profit or hoard items others genuinely need is prohibited.</p>
          </div>
          <div class="p-5 rounded-2xl bg-rose-50/70 border border-rose-200/80">
            <h3 class="font-bold text-rose-900 text-sm sm:text-base mb-1.5 flex items-center gap-2"><span class="text-rose-600">✕</span> No Fake Listings or Spam</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">Do not post nonexistent items, duplicate spam, promotional ads, affiliate links, or misleading descriptions.</p>
          </div>
          <div class="p-5 rounded-2xl bg-rose-50/70 border border-rose-200/80">
            <h3 class="font-bold text-rose-900 text-sm sm:text-base mb-1.5 flex items-center gap-2"><span class="text-rose-600">✕</span> No Phishing or Data Abuse</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">Harvesting phone numbers, emails, or personal info, sending suspicious links, or asking for OTPs/passwords is banned.</p>
          </div>
          <div class="p-5 rounded-2xl bg-rose-50/70 border border-rose-200/80">
            <h3 class="font-bold text-rose-900 text-sm sm:text-base mb-1.5 flex items-center gap-2"><span class="text-rose-600">✕</span> No Unsafe or Illegal Items</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">Weapons, expired medicines, alcohol, stolen goods, hazardous chemicals, or dangerous appliances must never be listed.</p>
          </div>
        </div>

        <div class="bg-tealbrand-50 border border-tealbrand-100 rounded-2xl p-6">
          <h3 class="text-base sm:text-lg font-bold text-tealbrand-900 mb-3">Safe Meetup Guidelines</h3>
          <ul class="grid sm:grid-cols-2 gap-3 text-xs sm:text-sm text-tealbrand-900">
            <li class="flex items-start gap-2"><span class="font-bold text-tealbrand-700">•</span><span>Always meet in busy, well-lit public places (libraries, community centers, or daytime town squares).</span></li>
            <li class="flex items-start gap-2"><span class="font-bold text-tealbrand-700">•</span><span>Whenever possible, bring a friend or family member and inform someone of your pickup time and location.</span></li>
            <li class="flex items-start gap-2"><span class="font-bold text-tealbrand-700">•</span><span>Inspect the item in person before leaving, and verify electronics safely if needed.</span></li>
            <li class="flex items-start gap-2"><span class="font-bold text-tealbrand-700">•</span><span>Trust your instincts—if someone asks for money or acts suspiciously, cancel and report them immediately.</span></li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FOOTER
  ====================================================================== -->
  <footer class="bg-tealbrand-900 text-teal-100 mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
        <div class="lg:col-span-2 space-y-3">
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-amberbrand-500 text-slate-900 flex items-center justify-center font-extrabold">U</div>
            <span class="text-xl font-extrabold text-white tracking-tight">Ucchitha</span>
          </div>
          <p class="text-sm text-teal-100/80 max-w-md leading-relaxed">
            "Ucchitha" means Free in Telugu. We built this community platform to make donating useful items simple, dignified, and strictly protected from scams or misuse.
          </p>
        </div>

        <div>
          <h4 class="text-white font-bold text-sm mb-3">Quick Links</h4>
          <ul class="space-y-2 text-sm text-teal-100/80">
            <li><a href="#home" class="hover:text-amber-300 transition">Home</a></li>
            <li><a href="#browse" class="hover:text-amber-300 transition">Browse Free Items</a></li>
            <li><a href="#reviews" class="hover:text-amber-300 transition">Reviews &amp; Ratings</a></li>
            <li><a href="#how-it-works" class="hover:text-amber-300 transition">How It Works</a></li>
            <li><a href="#about" class="hover:text-amber-300 transition">About the Founder</a></li>
          </ul>
        </div>

        <div>
          <h4 class="text-white font-bold text-sm mb-3">Account &amp; Safety</h4>
          <ul class="space-y-2 text-sm text-teal-100/80">
            <li><button type="button" onclick="openAuthModal('signin')" class="hover:text-amber-300 transition cursor-pointer">Sign In / Sign Up</button></li>
            <li><a href="#terms" class="hover:text-amber-300 transition">Terms &amp; Conditions</a></li>
            <li><button type="button" onclick="openReportModal('')" class="hover:text-rose-300 transition cursor-pointer">Report a Scam / Misuse</button></li>
          </ul>
        </div>
      </div>

      <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-teal-200/75">
        <p>&copy; <span id="currentYear">2026</span> Ucchitha Community. Give Free. Help Someone. Build Community.</p>
        <p>100% Free • No Scams • No Reselling</p>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       MODAL: AUTH (SIGN IN / SIGN UP)
  ====================================================================== -->
  <div id="authModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 bg-tealbrand-900 text-white">
        <div>
          <h3 id="authModalTitle" class="text-lg font-bold">Sign In to Ucchitha</h3>
          <p class="text-xs text-teal-100">Manage your donations, requests, and reviews.</p>
        </div>
        <button type="button" onclick="closeModal('authModal')" class="p-2 rounded-xl hover:bg-white/10 transition cursor-pointer">✕</button>
      </div>

      <div class="p-6">
        <div class="flex bg-slate-100 p-1 rounded-xl mb-5">
          <button id="tabSignIn" type="button" onclick="switchAuthTab('signin')" class="flex-1 py-2 text-xs font-bold rounded-lg bg-white text-tealbrand-800 shadow-sm cursor-pointer">Sign In</button>
          <button id="tabSignUp" type="button" onclick="switchAuthTab('signup')" class="flex-1 py-2 text-xs font-bold rounded-lg text-slate-600 cursor-pointer">Create Account</button>
        </div>

        <form id="authForm" onsubmit="handleAuthSubmit(event)" class="space-y-4">
          <div id="authNameWrap" class="hidden">
            <label class="block text-xs font-semibold text-slate-700 mb-1">Full Name *</label>
            <input id="authName" type="text" placeholder="e.g., Keerthi Uriti" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Email Address *</label>
            <input id="authEmail" type="email" required placeholder="you@example.com" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Password *</label>
            <input id="authPassword" type="password" required minlength="4" placeholder="Enter your password" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
          </div>

          <button id="authSubmitBtn" type="submit" class="w-full py-3 rounded-xl text-sm font-bold bg-tealbrand-700 hover:bg-tealbrand-800 text-white shadow-sm transition cursor-pointer">
            Sign In
          </button>
          <p class="text-[11px] text-slate-500 text-center">Demo account state is saved safely in your browser (localStorage).</p>
        </form>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: USER ACCOUNT PROFILE
  ====================================================================== -->
  <div id="accountModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 bg-tealbrand-900 text-white">
        <h3 class="text-lg font-bold">My Account</h3>
        <button type="button" onclick="closeModal('accountModal')" class="p-2 rounded-xl hover:bg-white/10 transition cursor-pointer">✕</button>
      </div>
      <div class="p-6 space-y-5">
        <div class="flex items-center gap-4">
          <div id="profileAvatar" class="w-14 h-14 rounded-full bg-amberbrand-500 text-slate-900 flex items-center justify-center text-xl font-extrabold">U</div>
          <div>
            <p id="profileName" class="text-base font-extrabold text-slate-900">Member</p>
            <p id="profileEmail" class="text-xs text-slate-500">member@example.com</p>
            <span class="inline-block mt-1 px-2.5 py-0.5 rounded-full bg-tealbrand-50 text-tealbrand-800 text-[11px] font-semibold">Verified Community Member</span>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3 text-center">
          <div class="p-3 rounded-2xl bg-slate-50 border border-slate-100">
            <p id="profileDonationsCount" class="text-xl font-extrabold text-tealbrand-800">0</p>
            <p class="text-xs text-slate-500">My Donations</p>
          </div>
          <div class="p-3 rounded-2xl bg-slate-50 border border-slate-100">
            <p id="profileReviewsCount" class="text-xl font-extrabold text-amberbrand-600">0</p>
            <p class="text-xs text-slate-500">My Reviews</p>
          </div>
        </div>
        <div class="flex items-center justify-between gap-3 pt-2 border-t border-slate-100">
          <button type="button" onclick="closeModal('accountModal'); openDonateModal();" class="flex-1 bg-tealbrand-700 hover:bg-tealbrand-800 text-white text-sm font-semibold py-2.5 rounded-xl cursor-pointer">Donate Item</button>
          <button type="button" onclick="handleSignOut(); closeModal('accountModal');" class="flex-1 bg-rose-50 hover:bg-rose-100 text-rose-700 text-sm font-semibold py-2.5 rounded-xl cursor-pointer">Sign Out</button>
        </div>
      </div>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: WRITE A REVIEW & RATING
  ====================================================================== -->
  <div id="reviewModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 bg-tealbrand-900 text-white">
        <div>
          <h3 class="text-lg font-bold">Write a Community Review</h3>
          <p class="text-xs text-teal-100">Share your experience helping or receiving items.</p>
        </div>
        <button type="button" onclick="closeModal('reviewModal')" class="p-2 rounded-xl hover:bg-white/10 transition cursor-pointer">✕</button>
      </div>
      <form id="reviewForm" onsubmit="handleReviewSubmit(event)" class="p-6 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Your Rating *</label>
          <div id="starPicker" class="flex items-center gap-1.5 text-3xl select-none">
            <button type="button" onclick="setRating(1)" class="star-btn text-amber-400 cursor-pointer">★</button>
            <button type="button" onclick="setRating(2)" class="star-btn text-amber-400 cursor-pointer">★</button>
            <button type="button" onclick="setRating(3)" class="star-btn text-amber-400 cursor-pointer">★</button>
            <button type="button" onclick="setRating(4)" class="star-btn text-amber-400 cursor-pointer">★</button>
            <button type="button" onclick="setRating(5)" class="star-btn text-amber-400 cursor-pointer">★</button>
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Your Name *</label>
          <input id="reviewAuthor" type="text" required placeholder="e.g., Ramesh G." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Your Review *</label>
          <textarea id="reviewText" rows="3" required placeholder="How was your pickup or donation experience?" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600 resize-none"></textarea>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('reviewModal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 cursor-pointer">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-tealbrand-700 hover:bg-tealbrand-800 text-white cursor-pointer">Post Review</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: DONATE AN ITEM
  ====================================================================== -->
  <div id="donateModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-3xl shadow-2xl w-full max-w-lg max-h-[90vh] flex flex-col overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100 bg-tealbrand-900 text-white">
        <div>
          <h3 class="text-lg font-bold">Donate an Item for Free</h3>
          <p class="text-xs text-teal-100">List a usable item to help someone in your community.</p>
        </div>
        <button type="button" onclick="closeModal('donateModal')" class="p-2 rounded-xl hover:bg-white/10 transition cursor-pointer">✕</button>
      </div>

      <form id="donateForm" onsubmit="handleDonateSubmit(event)" class="p-6 space-y-4 overflow-y-auto modal-scroll">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Item Title *</label>
          <input id="donateTitle" type="text" required placeholder="e.g., Engineering Math Textbooks (Set of 3)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Category *</label>
            <select id="donateCategory" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-tealbrand-600">
              <option value="Books & Study">Books &amp; Study</option>
              <option value="Kids & Toys">Kids &amp; Toys</option>
              <option value="Clothes">Clothes</option>
              <option value="Kitchen & Home">Kitchen &amp; Home</option>
              <option value="Electronics">Electronics</option>
              <option value="Essentials">Essentials</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Condition *</label>
            <select id="donateCondition" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-tealbrand-600">
              <option value="Like New">Like New</option>
              <option value="Good">Good</option>
              <option value="Gently Used">Gently Used</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Your First Name / Nickname *</label>
            <input id="donateDonor" type="text" required placeholder="e.g., Ravi K." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">City / Neighborhood *</label>
            <input id="donateLocation" type="text" required value="Parvathipuram, Parvathipuram Manyam" placeholder="e.g., Parvathipuram, Parvathipuram Manyam" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">WhatsApp Number (10 digits or with 91) *</label>
          <input id="donateWhatsApp" type="tel" required placeholder="e.g., 9876543210 or 919876543210" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Short Description *</label>
          <textarea id="donateDesc" rows="3" required placeholder="Briefly describe the item, what's included, and best pickup window." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600 resize-none"></textarea>
        </div>

        <label class="flex items-start gap-2.5 p-3 rounded-xl bg-amberbrand-50 border border-amberbrand-100 cursor-pointer text-xs text-amber-900">
          <input id="donatePledge" type="checkbox" required class="mt-0.5 accent-tealbrand-700" />
          <span>I confirm this item is <strong>100% free</strong>, safe, real, and legal. I agree to Ucchitha's Terms &amp; Conditions.</span>
        </label>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('donateModal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-tealbrand-700 hover:bg-tealbrand-800 text-white shadow-sm transition cursor-pointer">Post Free Listing</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: REQUEST ITEM
  ====================================================================== -->
  <div id="requestModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md max-h-[90vh] flex flex-col overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100 bg-tealbrand-800 text-white">
        <div>
          <h3 class="text-lg font-bold">Request Free Item</h3>
          <p id="requestItemTitle" class="text-xs text-teal-100 truncate max-w-[260px]"></p>
        </div>
        <button type="button" onclick="closeModal('requestModal')" class="p-2 rounded-xl hover:bg-white/10 transition cursor-pointer">✕</button>
      </div>
      <form id="requestForm" onsubmit="handleRequestSubmit(event)" class="p-6 space-y-4 overflow-y-auto modal-scroll">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Your Name *</label>
          <input id="reqName" type="text" required placeholder="Your first name" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Safe Contact Method (Email or Phone) *</label>
          <input id="reqContact" type="text" required placeholder="e.g., name@email.com" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Message to Donor *</label>
          <textarea id="reqMessage" rows="3" required placeholder="Share why you need this item and when you can pick it up." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-tealbrand-600 resize-none"></textarea>
        </div>
        <label class="flex items-start gap-2.5 p-3 rounded-xl bg-tealbrand-50 border border-tealbrand-100 cursor-pointer text-xs text-tealbrand-900">
          <input type="checkbox" required class="mt-0.5 accent-tealbrand-700" />
          <span>I agree not to resell this item and will report any money or suspicious payment request.</span>
        </label>
        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('requestModal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-tealbrand-700 hover:bg-tealbrand-800 text-white shadow-sm transition cursor-pointer">Send Request</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       MODAL: REPORT A SCAM / MISUSE
  ====================================================================== -->
  <div id="reportModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="bg-white rounded-3xl shadow-2xl w-full max-w-md max-h-[90vh] flex flex-col overflow-hidden">
      <div class="flex items-center justify-between px-6 py-4 border-b border-slate-100 bg-rose-700 text-white">
        <div>
          <h3 class="text-lg font-bold">Report a Scam / Misuse</h3>
          <p class="text-xs text-rose-100">Help keep Ucchitha 100% honest and free.</p>
        </div>
        <button type="button" onclick="closeModal('reportModal')" class="p-2 rounded-xl hover:bg-white/10 transition cursor-pointer">✕</button>
      </div>
      <form id="reportForm" onsubmit="handleReportSubmit(event)" class="p-6 space-y-4 overflow-y-auto modal-scroll">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Listing Title or User (optional)</label>
          <input id="reportTarget" type="text" placeholder="Item title or username" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-rose-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Type of Violation *</label>
          <select id="reportReason" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-rose-500">
            <option value="Asking for Money / Fees">Asking for money or delivery fees</option>
            <option value="Scam / Fraud / Phishing">Scam, fraud, or phishing link</option>
            <option value="Reselling Free Donations">Reselling or hoarding free donations</option>
            <option value="Fake or Spam Listing">Fake or spam listing</option>
            <option value="Unsafe / Illegal Item">Unsafe or illegal item</option>
            <option value="Other Misuse">Other misuse</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Details *</label>
          <textarea id="reportDetails" rows="3" required placeholder="Briefly explain what happened so our team can review it." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-rose-500 resize-none"></textarea>
        </div>
        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('reportModal')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-rose-600 hover:bg-rose-700 text-white shadow-sm transition cursor-pointer">Submit Report</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =====================================================================
       JAVASCRIPT LOGIC
  ====================================================================== -->
  <script>
    const CATEGORIES = ['All', 'Books & Study', 'Kids & Toys', 'Clothes', 'Kitchen & Home', 'Electronics', 'Essentials'];
    const CATEGORY_META = {
      'Books & Study':  { icon: '📚', bg: 'bg-teal-50',    badge: 'bg-teal-100 text-teal-800' },
      'Kids & Toys':    { icon: '🧸', bg: 'bg-amber-50',   badge: 'bg-amber-100 text-amber-800' },
      'Clothes':        { icon: '👕', bg: 'bg-sky-50',     badge: 'bg-sky-100 text-sky-800' },
      'Kitchen & Home': { icon: '🍳', bg: 'bg-orange-50',  badge: 'bg-orange-100 text-orange-800' },
      'Electronics':    { icon: '💻', bg: 'bg-indigo-50',  badge: 'bg-indigo-100 text-indigo-800' },
      'Essentials':     { icon: '🧴', bg: 'bg-emerald-50', badge: 'bg-emerald-100 text-emerald-800' }
    };

    let items = [
      { id: 1, title: 'Engineering & Coding Study Books (Set of 4)', category: 'Books & Study', condition: 'Good', location: 'Parvathipuram, Parvathipuram Manyam', donor: 'Ananya R.', description: 'Clean textbooks on Data Structures, Python, and Calculus. Ideal for college students preparing for exams.' },
      { id: 2, title: 'Stainless Steel Electric Rice Cooker', category: 'Kitchen & Home', condition: 'Gently Used', location: 'Salur, Parvathipuram Manyam', donor: 'Suresh M.', description: 'Working perfectly, includes inner pot and power cord. Giving away after upgrading to a larger family size.' },
      { id: 3, title: 'Kids Storybooks & Wooden Puzzle Set', category: 'Kids & Toys', condition: 'Like New', location: 'Palakonda, Parvathipuram Manyam', donor: 'Kavitha D.', description: '8 colorful bedtime storybooks and a complete alphabet wooden puzzle for ages 3–6.' },
      { id: 4, title: 'Warm Winter Jackets (2 Adult Medium)', category: 'Clothes', condition: 'Like New', location: 'Kurupam, Parvathipuram Manyam', donor: 'Karthik V.', description: 'Freshly washed, clean zip-up jackets in navy and charcoal gray. Ready for pickup at a public spot.' },
      { id: 5, title: 'Working LED Desk Lamp + USB Cable', category: 'Electronics', condition: 'Good', location: 'Parvathipuram, Parvathipuram Manyam', donor: 'Meera S.', description: 'Adjustable brightness study lamp. Great for late-night studying or home office work.' },
      { id: 6, title: 'School Backpack & Unopened Notebooks Pack', category: 'Essentials', condition: 'Like New', location: 'Salur, Parvathipuram Manyam', donor: 'Prakash N.', description: 'Sturdy blue backpack with 6 brand-new ruled notebooks, pens, and a geometry box.' },
      { id: 7, title: 'Complete Dinner Plate Set (6 Steel Plates)', category: 'Kitchen & Home', condition: 'Good', location: 'Palakonda, Parvathipuram Manyam', donor: 'Lakshmi P.', description: 'Clean stainless steel plates and tumblers—ideal for students moving into a new home.' },
      { id: 8, title: 'Competitive Exam Prep Guides', category: 'Books & Study', condition: 'Gently Used', location: 'Kurupam, Parvathipuram Manyam', donor: 'Arjun T.', description: 'Minimal pencil markings, very helpful for fresh graduates preparing for exams.' },
      { id: 9, title: 'Baby Stroller (Foldable, Clean Fabric)', category: 'Kids & Toys', condition: 'Good', location: 'Parvathipuram, Parvathipuram Manyam', donor: 'Priya & Vikram', description: 'Lightweight foldable stroller with sunshade and working brakes. Smoke-free home.' }
    ];

    let reviews = [
      { id: 1, author: 'Swathi K.', rating: 5, date: 'Dec 2026', text: 'Received clean engineering textbooks right before my exams. Completely free and super polite donor!' },
      { id: 2, author: 'Mahesh B.', rating: 5, date: 'Dec 2026', text: 'Passed on our old rice cooker to a student moving into town. Felt great knowing it went to someone who needed it.' },
      { id: 3, author: 'Divya P.', rating: 4, date: 'Nov 2026', text: 'Very clean design and clear safety rules for meeting in public places. Love the Telugu name Ucchitha!' },
      { id: 4, author: 'Naveen R.', rating: 5, date: 'Nov 2026', text: 'Zero spam and genuine neighbors helping each other. Wishing this grows across every town.' }
    ];

    let activeCategory = 'All';
    let authMode = 'signin';
    let selectedRating = 5;
    let currentUser = null;

    document.addEventListener('DOMContentLoaded', () => {
      document.getElementById('currentYear').textContent = new Date().getFullYear();

      // Load saved user & reviews from localStorage
      try {
        const savedUser = localStorage.getItem('ucchitha_user');
        if (savedUser) currentUser = JSON.parse(savedUser);
        const savedReviews = localStorage.getItem('ucchitha_reviews');
        if (savedReviews) reviews = JSON.parse(savedReviews);
        const savedItems = localStorage.getItem('ucchitha_items');
        if (savedItems) items = JSON.parse(savedItems);
      } catch (e) {}

      updateAuthUI();
      renderCategoryFilters();
      applyFilters();
      renderReviews();

      document.getElementById('mobileMenuBtn').addEventListener('click', () => {
        document.getElementById('mobileMenu').classList.toggle('hidden');
      });
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });
    });

    function closeMobileMenu() {
      document.getElementById('mobileMenu').classList.add('hidden');
    }

    // ---------------- AUTH FUNCTIONS ----------------
    function openAuthModal(mode = 'signin') {
      switchAuthTab(mode);
      document.getElementById('authModal').classList.remove('hidden');
    }

    function switchAuthTab(mode) {
      authMode = mode;
      const isSignUp = mode === 'signup';
      document.getElementById('authModalTitle').textContent = isSignUp ? 'Create Free Account' : 'Sign In to Ucchitha';
      document.getElementById('authNameWrap').classList.toggle('hidden', !isSignUp);
      document.getElementById('authName').required = isSignUp;
      document.getElementById('authSubmitBtn').textContent = isSignUp ? 'Create Account' : 'Sign In';

      document.getElementById('tabSignIn').className = isSignUp
        ? 'flex-1 py-2 text-xs font-bold rounded-lg text-slate-600 cursor-pointer'
        : 'flex-1 py-2 text-xs font-bold rounded-lg bg-white text-tealbrand-800 shadow-sm cursor-pointer';
      document.getElementById('tabSignUp').className = isSignUp
        ? 'flex-1 py-2 text-xs font-bold rounded-lg bg-white text-tealbrand-800 shadow-sm cursor-pointer'
        : 'flex-1 py-2 text-xs font-bold rounded-lg text-slate-600 cursor-pointer';
    }

    function handleAuthSubmit(e) {
      e.preventDefault();
      const email = document.getElementById('authEmail').value.trim();
      const rawName = document.getElementById('authName').value.trim();
      const name = rawName || email.split('@')[0].replace(/[._-]/g, ' ');
      const displayName = name.charAt(0).toUpperCase() + name.slice(1);

      currentUser = {
        name: displayName,
        email,
        donations: currentUser?.donations || 0,
        reviews: currentUser?.reviews || 0
      };
      try { localStorage.setItem('ucchitha_user', JSON.stringify(currentUser)); } catch (err) {}

      updateAuthUI();
      document.getElementById('authForm').reset();
      closeModal('authModal');
      showToast(authMode === 'signup' ? `Welcome to Ucchitha, ${displayName}!` : `Signed in as ${displayName}.`, 'success');
      if (pendingDonateAfterAuth) {
        pendingDonateAfterAuth = false;
        openDonateModal();
      }
    }

    function handleSignOut() {
      currentUser = null;
      try { localStorage.removeItem('ucchitha_user'); } catch (err) {}
      updateAuthUI();
      showToast('You have been signed out.', 'warning');
    }

    function updateAuthUI() {
      const signedOutEl = document.getElementById('authSignedOut');
      const signedInEl = document.getElementById('authSignedIn');
      const mobileAuthBtn = document.getElementById('mobileAuthBtn');

      if (currentUser) {
        const initials = currentUser.name.split(' ').map(p => p[0]).join('').slice(0, 2).toUpperCase();
        signedOutEl.classList.add('hidden');
        signedInEl.classList.remove('hidden');
        document.getElementById('headerUserAvatar').textContent = initials;
        document.getElementById('headerUserName').textContent = currentUser.name;
        mobileAuthBtn.textContent = `Account: ${currentUser.name} (Sign Out)`;
        mobileAuthBtn.onclick = () => { handleSignOut(); closeMobileMenu(); };
      } else {
        signedOutEl.classList.remove('hidden');
        signedInEl.classList.add('hidden');
        mobileAuthBtn.textContent = 'Sign In / Create Account';
        mobileAuthBtn.onclick = () => { openAuthModal('signin'); closeMobileMenu(); };
      }
    }

    function openAccountModal() {
      if (!currentUser) { openAuthModal('signin'); return; }
      const initials = currentUser.name.split(' ').map(p => p[0]).join('').slice(0, 2).toUpperCase();
      document.getElementById('profileAvatar').textContent = initials;
      document.getElementById('profileName').textContent = currentUser.name;
      document.getElementById('profileEmail').textContent = currentUser.email;
      document.getElementById('profileDonationsCount').textContent = currentUser.donations || 0;
      document.getElementById('profileReviewsCount').textContent = currentUser.reviews || 0;
      document.getElementById('accountModal').classList.remove('hidden');
    }

    // ---------------- REVIEWS & RATINGS ----------------
    function openReviewModal() {
      if (currentUser) {
        document.getElementById('reviewAuthor').value = currentUser.name;
      }
      setRating(5);
      document.getElementById('reviewModal').classList.remove('hidden');
    }

    function setRating(val) {
      selectedRating = val;
      document.querySelectorAll('#starPicker .star-btn').forEach((btn, idx) => {
        btn.className = idx < val ? 'star-btn text-amber-400 cursor-pointer' : 'star-btn text-slate-300 cursor-pointer';
      });
    }

    function handleReviewSubmit(e) {
      e.preventDefault();
      const newRev = {
        id: Date.now(),
        author: document.getElementById('reviewAuthor').value.trim(),
        rating: selectedRating,
        date: new Date().toLocaleDateString('en-US', { month: 'short', year: 'numeric' }),
        text: document.getElementById('reviewText').value.trim()
      };
      reviews.unshift(newRev);
      try { localStorage.setItem('ucchitha_reviews', JSON.stringify(reviews)); } catch (err) {}

      if (currentUser) {
        currentUser.reviews = (currentUser.reviews || 0) + 1;
        try { localStorage.setItem('ucchitha_user', JSON.stringify(currentUser)); } catch (err) {}
      }

      renderReviews();
      document.getElementById('reviewForm').reset();
      closeModal('reviewModal');
      showToast('Thank you for sharing your review!', 'success');
    }

    function renderReviews() {
      const avg = reviews.length
        ? (reviews.reduce((sum, r) => sum + r.rating, 0) / reviews.length).toFixed(1)
        : '0.0';
      document.getElementById('reviewsAvgScore').textContent = avg;
      document.getElementById('statAvgRating').textContent = `${avg} ★`;
      document.getElementById('reviewsTotalCount').textContent = `Based on ${reviews.length} review${reviews.length === 1 ? '' : 's'}`;

      document.getElementById('reviewsGrid').innerHTML = reviews.map(r => {
        const stars = '★'.repeat(r.rating) + '☆'.repeat(5 - r.rating);
        return `
          <div class="p-5 rounded-2xl bg-cream border border-slate-200/80 flex flex-col gap-2">
            <div class="flex items-center justify-between gap-2">
              <div class="font-bold text-slate-900 text-sm">${escapeHtml(r.author)}</div>
              <span class="text-xs text-slate-500">${escapeHtml(r.date)}</span>
            </div>
            <div class="text-amber-500 text-sm tracking-wide" aria-label="${r.rating} out of 5 stars">${stars}</div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${escapeHtml(r.text)}</p>
          </div>
        `;
      }).join('');
    }

    // ---------------- ITEMS & FILTERS ----------------
    function renderCategoryFilters() {
      const container = document.getElementById('categoryFilters');
      container.innerHTML = CATEGORIES.map(cat => {
        const isActive = cat === activeCategory;
        const icon = cat === 'All' ? '✨' : (CATEGORY_META[cat]?.icon || '📦');
        return `
          <button type="button" onclick="selectCategory('${cat.replace(/'/g, "\\'")}')"
            class="inline-flex items-center gap-1.5 px-4 py-2 rounded-full text-xs sm:text-sm font-semibold border transition cursor-pointer ${
              isActive ? 'bg-tealbrand-700 text-white border-tealbrand-700 shadow-sm' : 'bg-white text-slate-700 border-slate-200 hover:border-tealbrand-600 hover:text-tealbrand-800'
            }">
            <span>${icon}</span><span>${cat}</span>
          </button>`;
      }).join('');
    }

    function selectCategory(category) {
      activeCategory = category;
      renderCategoryFilters();
      applyFilters();
    }

    function handleHeroSearch(e) {
      e.preventDefault();
      document.getElementById('gridSearchInput').value = document.getElementById('heroSearchInput').value.trim();
      applyFilters();
      document.getElementById('browse').scrollIntoView({ behavior: 'smooth' });
    }

    function resetFilters() {
      activeCategory = 'All';
      document.getElementById('locationFilter').value = 'All';
      document.getElementById('gridSearchInput').value = '';
      document.getElementById('heroSearchInput').value = '';
      renderCategoryFilters();
      applyFilters();
    }

    function applyFilters() {
      const searchText = document.getElementById('gridSearchInput').value.trim().toLowerCase();
      const locFilter = document.getElementById('locationFilter').value;
      const knownTowns = ['Parvathipuram', 'Salur', 'Palakonda', 'Kurupam'];
      const filtered = items.filter(item => {
        const matchesCat = activeCategory === 'All' || item.category === activeCategory;
        const locLower = item.location.toLowerCase();
        const matchesLoc = locFilter === 'All'
          ? true
          : locFilter === 'Other'
            ? !knownTowns.some(t => locLower.includes(t.toLowerCase()))
            : locLower.includes(locFilter.toLowerCase());
        const matchesSearch = !searchText ||
          item.title.toLowerCase().includes(searchText) ||
          item.location.toLowerCase().includes(searchText) ||
          item.category.toLowerCase().includes(searchText) ||
          item.description.toLowerCase().includes(searchText);
        return matchesCat && matchesLoc && matchesSearch;
      });
      document.getElementById('statTotalItems').textContent = items.length;
      renderItems(filtered);
    }

    function renderItems(list) {
      const grid = document.getElementById('itemsGrid');
      const emptyState = document.getElementById('emptyState');
      if (list.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }
      emptyState.classList.add('hidden');
      grid.innerHTML = list.map(item => {
        const meta = CATEGORY_META[item.category] || { icon: '🎁', bg: 'bg-slate-50', badge: 'bg-slate-100 text-slate-700' };
        return `
          <article class="item-card bg-white rounded-3xl border border-slate-200/80 overflow-hidden flex flex-col">
            <div class="relative h-40 ${meta.bg} flex items-center justify-center border-b border-slate-100">
              <span class="text-6xl select-none" aria-hidden="true">${meta.icon}</span>
              <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full text-xs font-bold bg-tealbrand-700 text-white shadow-sm">FREE</span>
              <span class="absolute top-3 right-3 px-2.5 py-1 rounded-full text-xs font-semibold bg-white/90 text-slate-700 border border-slate-200/70">${escapeHtml(item.condition)}</span>
            </div>
            <div class="p-5 flex-1 flex flex-col">
              <div class="flex items-center justify-between gap-2 mb-2">
                <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold ${meta.badge}">${escapeHtml(item.category)}</span>
                <span class="text-xs text-slate-500">by ${escapeHtml(item.donor)}</span>
              </div>
              <h3 class="text-base font-bold text-slate-900 leading-snug mb-1.5">${escapeHtml(item.title)}</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-4 flex-1">${escapeHtml(item.description)}</p>
              <div class="flex items-center justify-between gap-2 text-xs text-slate-500 mb-4">
                <div class="flex items-center gap-1.5 min-w-0">
                  <svg class="w-4 h-4 text-tealbrand-700 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                  <span class="truncate">${escapeHtml(item.location)}</span>
                </div>
                <a href="https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(item.location)}" target="_blank" rel="noopener noreferrer" class="text-tealbrand-700 hover:underline font-semibold shrink-0">Map</a>
              </div>
              <div class="pt-3 border-t border-slate-100 space-y-2">
                ${normalizeWhatsApp(item.whatsapp) ? `
                <a
                  href="${buildWhatsAppUrl(item)}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-semibold py-2.5 px-4 rounded-xl transition"
                >
                  <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.25-1.38c1.45.79 3.08 1.21 4.74 1.21 5.46 0 9.91-4.45 9.91-9.91C21.95 6.45 17.5 2 12.04 2zm5.79 14.12c-.24.68-1.4 1.3-1.93 1.38-.5.08-1.13.11-1.82-.11-.42-.13-.96-.31-1.65-.61-2.9-1.25-4.79-4.18-4.94-4.38-.15-.19-1.18-1.57-1.18-2.99 0-1.42.75-2.12 1.01-2.41.27-.29.58-.36.77-.36.19 0 .39 0 .56.01.18.01.42-.07.66.5.24.58.82 2 .89 2.14.07.15.12.32.02.51-.1.19-.15.32-.29.49-.15.17-.31.38-.44.51-.15.15-.3.31-.13.6.17.29.75 1.24 1.62 2.01 1.11.99 2.05 1.3 2.34 1.44.29.15.46.12.63-.07.17-.19.73-.85.92-1.14.19-.29.39-.24.65-.15.27.1 1.7.8 1.99.95.29.15.48.22.55.34.08.12.08.7-.16 1.38z"/>
                  </svg>
                  <span>Message on WhatsApp</span>
                </a>` : `
                <button
                  type="button"
                  onclick="showToast('This sample listing has no WhatsApp number yet. Use Request Item below!', 'warning')"
                  class="w-full inline-flex items-center justify-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-600 text-xs sm:text-sm font-semibold py-2.5 px-4 rounded-xl transition cursor-pointer"
                >
                  <span>No WhatsApp Added</span>
                </button>`}
                <div class="flex items-center gap-2">
                  <button type="button" onclick="openRequestModal('${escapeAttr(item.title)}')" class="flex-1 bg-tealbrand-700 hover:bg-tealbrand-800 text-white text-xs sm:text-sm font-semibold py-2 px-4 rounded-xl transition cursor-pointer">Request Item</button>
                  <button type="button" onclick="openReportModal('${escapeAttr(item.title)}')" title="Report this listing" class="p-2 rounded-xl border border-slate-200 text-slate-400 hover:text-rose-600 hover:border-rose-200 hover:bg-rose-50 transition cursor-pointer">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z" />
                    </svg>
                  </button>
                </div>
              </div>
            </div>
          </article>`;
      }).join('');
    }

    // ---------------- MODALS & SUBMISSIONS ----------------
    let pendingDonateAfterAuth = false;

    function openDonateModal() {
      if (!currentUser) {
        pendingDonateAfterAuth = true;
        showToast('Please create an account or sign in first to donate an item.', 'warning');
        openAuthModal('signup');
        return;
      }
      document.getElementById('donateDonor').value = currentUser.name;
      document.getElementById('donateModal').classList.remove('hidden');
    }
    function openRequestModal(title) {
      document.getElementById('requestItemTitle').textContent = title;
      if (currentUser) {
        document.getElementById('reqName').value = currentUser.name;
        document.getElementById('reqContact').value = currentUser.email;
      }
      document.getElementById('requestModal').classList.remove('hidden');
    }
    function openReportModal(targetTitle) {
      document.getElementById('reportTarget').value = targetTitle || '';
      document.getElementById('reportModal').classList.remove('hidden');
    }
    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    ['authModal', 'accountModal', 'reviewModal', 'donateModal', 'requestModal', 'reportModal'].forEach(id => {
      document.getElementById(id).addEventListener('click', (e) => {
        if (e.target.id === id) closeModal(id);
      });
    });

    function handleDonateSubmit(e) {
      e.preventDefault();
      const newItem = {
        id: Date.now(),
        title: document.getElementById('donateTitle').value.trim(),
        category: document.getElementById('donateCategory').value,
        condition: document.getElementById('donateCondition').value,
        donor: document.getElementById('donateDonor').value.trim(),
        location: document.getElementById('donateLocation').value.trim(),
        whatsapp: normalizeWhatsApp(document.getElementById('donateWhatsApp').value),
        description: document.getElementById('donateDesc').value.trim()
      };
      items.unshift(newItem);
      try { localStorage.setItem('ucchitha_items', JSON.stringify(items)); } catch (err) {}
      if (currentUser) {
        currentUser.donations = (currentUser.donations || 0) + 1;
        try { localStorage.setItem('ucchitha_user', JSON.stringify(currentUser)); } catch (err) {}
      }
      activeCategory = 'All';
      document.getElementById('gridSearchInput').value = '';
      renderCategoryFilters();
      applyFilters();
      document.getElementById('donateForm').reset();
      closeModal('donateModal');
      showToast('Thank you! Your free item "' + newItem.title + '" is now live.', 'success');
      document.getElementById('browse').scrollIntoView({ behavior: 'smooth' });
    }

    function handleRequestSubmit(e) {
      e.preventDefault();
      const itemTitle = document.getElementById('requestItemTitle').textContent;
      document.getElementById('requestForm').reset();
      closeModal('requestModal');
      showToast('Request sent for "' + itemTitle + '". Remember: never pay money for free items!', 'success');
    }

    function handleReportSubmit(e) {
      e.preventDefault();
      document.getElementById('reportForm').reset();
      closeModal('reportModal');
      showToast('Report submitted. Thank you for helping keep Ucchitha scam-free!', 'warning');
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toastContainer');
      const colors = type === 'warning'
        ? 'bg-amber-900 text-amber-50 border-amber-700'
        : 'bg-tealbrand-900 text-white border-tealbrand-700';
      const toast = document.createElement('div');
      toast.className = `pointer-events-auto border rounded-2xl px-4 py-3 shadow-xl text-xs sm:text-sm font-medium flex items-center justify-between gap-3 ${colors}`;
      toast.innerHTML = `<span>${escapeHtml(message)}</span><button type="button" class="opacity-75 hover:opacity-100 font-bold" onclick="this.parentElement.remove()">✕</button>`;
      container.appendChild(toast);
      setTimeout(() => { if (toast.parentElement) toast.remove(); }, 4500);
    }

    function normalizeWhatsApp(raw) {
      let digits = (raw || '').replace(/[^0-9]/g, '');
      if (digits.length === 10) digits = '91' + digits; // default to India country code for 10-digit numbers
      return digits;
    }

    function buildWhatsAppUrl(item) {
      const msg = `Hi ${item.donor}, I saw your free listing "${item.title}" (${item.location}) on Ucchitha. Is it still available?`;
      const encoded = encodeURIComponent(msg);
      const phone = normalizeWhatsApp(item.whatsapp);
      return phone ? `https://wa.me/${phone}?text=${encoded}` : '#';
    }

    function escapeHtml(str) {
      return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#039;');
    }
    function escapeAttr(str) {
      return String(str).replace(/\\/g, '\\\\').replace(/'/g, "\\'");
    }
  </script>
</body>
</html>
