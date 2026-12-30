# ozguler-kolektif
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Özgüler Kolektif — Parfüm İstek Listesi</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Playfair Display & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            serif: ['"Playfair Display"', 'serif'],
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            obsidian: '#0b0b0d',
            charcoal: '#141418',
            gold: {
              300: '#f3d9a4',
              400: '#e2bd73',
              500: '#c9a25b',
              600: '#a6823c',
            },
          },
        },
      },
    };
  </script>

  <style>
    body {
      background-color: #0b0b0d;
      background-image:
        radial-gradient(circle at 15% 15%, rgba(201, 162, 91, 0.12), transparent 40%),
        radial-gradient(circle at 85% 80%, rgba(201, 162, 91, 0.08), transparent 45%);
      min-height: 100vh;
    }

    .glass-card {
      background: rgba(20, 20, 24, 0.78);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(201, 162, 91, 0.2);
      box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.65);
    }

    .input-luxury {
      background: rgba(11, 11, 13, 0.8);
      border: 1px solid rgba(255, 255, 255, 0.12);
      transition: all 0.2s ease;
    }

    .input-luxury:focus {
      outline: none;
      border-color: #c9a25b;
      box-shadow: 0 0 0 3px rgba(201, 162, 91, 0.18);
    }

    .btn-gold {
      background: linear-gradient(135deg, #e2bd73 0%, #c9a25b 50%, #a6823c 100%);
      color: #0b0b0d;
      transition: all 0.2s ease;
    }

    .btn-gold:hover {
      filter: brightness(1.08);
      transform: translateY(-1px);
      box-shadow: 0 10px 25px -5px rgba(201, 162, 91, 0.35);
    }

    .btn-gold:active {
      transform: translateY(0);
    }
  </style>
</head>
<body class="text-neutral-100 font-sans antialiased flex flex-col">

  <!-- Üst Menü / Header -->
  <header class="w-full max-w-6xl mx-auto px-4 sm:px-6 py-5 flex items-center justify-between gap-3">
    <button id="brandHomeBtn" type="button" class="flex items-center gap-3 group focus:outline-none cursor-pointer">
      <div class="w-10 h-10 rounded-full border border-gold-500/40 bg-gold-500/10 flex items-center justify-center group-hover:border-gold-400 transition">
        <svg class="w-5 h-5 text-gold-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
          <path d="M9 3h6v3H9z" />
          <path d="M10 6v2h4V6" />
          <rect x="6" y="8" width="12" height="13" rx="3" />
          <path d="M9 12h6" />
          <path d="M10 15h4" />
        </svg>
      </div>
      <div class="text-left">
        <span class="block font-serif text-lg sm:text-xl tracking-wide text-gold-300 leading-tight">Özgüler Kolektif</span>
        <span class="block text-[10px] sm:text-[11px] uppercase tracking-[0.2em] text-neutral-400">Parfüm İstek Listesi</span>
      </div>
    </button>

    <!-- Sağ Üst Butonlar -->
    <div class="flex items-center gap-2 sm:gap-3">
      <!-- Giriş yapılmadığında görünür -->
      <button id="openLoginModalBtn" type="button" class="px-4 py-2 rounded-full text-xs sm:text-sm font-medium border border-gold-500/40 text-gold-300 hover:bg-gold-500/15 transition flex items-center gap-2 cursor-pointer">
        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
          <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
        </svg>
        <span>Yönetici Girişi</span>
      </button>

      <!-- Yönetici giriş yaptığında görünür -->
      <div id="adminNavGroup" class="hidden items-center gap-2">
        <button id="navPanelBtn" type="button" class="px-3.5 py-2 rounded-full text-xs sm:text-sm font-medium bg-gold-500/15 border border-gold-500/40 text-gold-300 hover:bg-gold-500/25 transition cursor-pointer">
          Yönetici Paneli
        </button>
        <button id="navLogoutBtn" type="button" class="px-3.5 py-2 rounded-full text-xs sm:text-sm font-medium bg-white/5 border border-white/10 text-neutral-300 hover:text-red-300 hover:border-red-400/30 hover:bg-red-500/10 transition cursor-pointer">
          Çıkış Yap
        </button>
      </div>
    </div>
  </header>

  <!-- Bildirim Mesajı (Toast) -->
  <div id="toastBox" class="hidden fixed top-5 right-5 left-5 sm:left-auto sm:w-96 z-50 rounded-2xl p-4 glass-card border-gold-500/40 shadow-2xl">
    <div class="flex items-start gap-3">
      <div id="toastIcon" class="mt-0.5 flex-shrink-0"></div>
      <div class="flex-1">
        <p id="toastMessage" class="text-sm font-medium text-neutral-100"></p>
      </div>
      <button id="toastCloseBtn" type="button" class="text-neutral-400 hover:text-white text-lg leading-none cursor-pointer">&times;</button>
    </div>
  </div>

  <!-- Ana İçerik -->
  <main class="flex-1 w-full max-w-6xl mx-auto px-4 sm:px-6 py-6 sm:py-10 flex flex-col items-center justify-center">

    <!-- 1. GÖRÜNÜM: HERKESE AÇIK İSTEK FORMU -->
    <section id="publicView" class="w-full max-w-xl">
      <div class="glass-card rounded-3xl p-6 sm:p-10">
        <div class="text-center mb-8">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-gold-500/10 border border-gold-500/25 text-gold-300 text-xs font-medium mb-4">
            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
            </svg>
            %100 Gizli Gönderim
          </div>
          <h1 class="font-serif text-3xl sm:text-4xl text-white mb-3 tracking-tight">
            Parfüm İsteği Oluştur
          </h1>
          <p class="text-sm sm:text-base text-neutral-400 leading-relaxed">
            İstediğiniz parfümün markasını, modelini ve adınızı yazın. Gönderilen istekler gizlidir ve yalnızca yönetici tarafından görülebilir.
          </p>
        </div>

        <form id="requestForm" class="space-y-5" novalidate>
          <div>
            <label for="reqName" class="block text-xs uppercase tracking-wider text-gold-300/90 font-medium mb-2">
              Ad Soyad / İsim <span class="text-gold-400">*</span>
            </label>
            <input
              type="text"
              id="reqName"
              required
              placeholder="Örn: Ahmet Yılmaz"
              class="input-luxury w-full rounded-xl px-4 py-3.5 text-sm text-white placeholder-neutral-500"
            />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="reqBrand" class="block text-xs uppercase tracking-wider text-gold-300/90 font-medium mb-2">
                Parfüm Markası <span class="text-gold-400">*</span>
              </label>
              <input
                type="text"
                id="reqBrand"
                required
                placeholder="Örn: Dior, Creed"
                class="input-luxury w-full rounded-xl px-4 py-3.5 text-sm text-white placeholder-neutral-500"
              />
            </div>

            <div>
              <label for="reqModel" class="block text-xs uppercase tracking-wider text-gold-300/90 font-medium mb-2">
                Parfüm Modeli <span class="text-gold-400">*</span>
              </label>
              <input
                type="text"
                id="reqModel"
                required
                placeholder="Örn: Sauvage Elixir"
                class="input-luxury w-full rounded-xl px-4 py-3.5 text-sm text-white placeholder-neutral-500"
              />
            </div>
          </div>

          <p id="formError" class="hidden text-xs text-red-300 bg-red-500/10 border border-red-400/30 rounded-xl px-3.5 py-2.5 text-center"></p>

          <button
            type="submit"
            id="submitBtn"
            class="btn-gold w-full rounded-xl py-4 font-semibold text-sm tracking-wide flex items-center justify-center gap-2 cursor-pointer"
          >
            <span>İsteği Gönder</span>
            <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <line x1="22" y1="2" x2="11" y2="13"></line>
              <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
            </svg>
          </button>
        </form>

        <!-- Başarılı Gönderim Kutusu -->
        <div id="successBanner" class="hidden mt-6 p-4 rounded-2xl bg-emerald-500/10 border border-emerald-400/30 text-emerald-300 text-sm text-center">
          <p class="font-semibold">İsteğiniz başarıyla kaydedildi!</p>
          <p class="text-xs text-emerald-300/80 mt-1">Gönderiminiz yalnızca yönetici tarafından görüntülenebilir.</p>
        </div>
      </div>
    </section>

    <!-- 2. GÖRÜNÜM: GİZLİ YÖNETİCİ PANELİ -->
    <section id="adminPanelView" class="hidden w-full">
      <div class="glass-card rounded-3xl p-5 sm:p-8">
        <!-- Panel Üst Başlık -->
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 pb-6 border-b border-white/10">
          <div>
            <h2 class="font-serif text-2xl sm:text-3xl text-white">Gelen Parfüm İstekleri</h2>
            <p class="text-xs sm:text-sm text-neutral-400 mt-1">
              Bu panel gizlidir ve yalnızca size özeldir.
            </p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="viewFormBtn" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-medium border border-gold-500/35 text-gold-300 hover:bg-gold-500/15 transition cursor-pointer">
              Formu Görüntüle
            </button>
            <button id="panelLogoutBtn" type="button" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white/5 hover:bg-red-500/20 text-neutral-200 hover:text-red-300 border border-white/10 hover:border-red-400/30 transition cursor-pointer">
              Çıkış Yap
            </button>
          </div>
        </div>

        <!-- Özet İstatistik Kartları -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 my-6">
          <div class="rounded-2xl p-4 bg-obsidian/75 border border-gold-500/25">
            <span class="block text-xs text-neutral-400 uppercase tracking-wider">Toplam İstek</span>
            <span id="totalCount" class="font-serif text-3xl text-gold-300 mt-1 block">0</span>
          </div>
          <div class="rounded-2xl p-4 bg-obsidian/75 border border-white/10">
            <span class="block text-xs text-neutral-400 uppercase tracking-wider">Bekleyen</span>
            <span id="pendingCount" class="font-serif text-3xl text-white mt-1 block">0</span>
          </div>
          <div class="rounded-2xl p-4 bg-obsidian/75 border border-emerald-400/25">
            <span class="block text-xs text-neutral-400 uppercase tracking-wider">Tamamlanan</span>
            <span id="doneCount" class="font-serif text-3xl text-emerald-400 mt-1 block">0</span>
          </div>
        </div>

        <!-- Arama ve Durum Filtresi -->
        <div class="flex flex-col md:flex-row gap-3 mb-6">
          <div class="relative flex-1">
            <svg class="w-4 h-4 text-neutral-500 absolute left-3.5 top-1/2 -translate-y-1/2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="11" cy="11" r="8"></circle>
              <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
            </svg>
            <input
              type="text"
              id="searchInput"
              placeholder="İsim, marka veya model ara..."
              class="input-luxury w-full rounded-xl pl-10 pr-4 py-3 text-sm text-white placeholder-neutral-500"
            />
          </div>
          <select
            id="statusFilter"
            class="input-luxury rounded-xl px-4 py-3 text-sm text-white md:w-48 cursor-pointer"
          >
            <option value="Tümü" class="bg-charcoal">Tümü</option>
            <option value="Bekliyor" class="bg-charcoal">Bekliyor</option>
            <option value="Tamamlandı" class="bg-charcoal">Tamamlandı</option>
          </select>
        </div>

        <!-- İstek Listesi: Masaüstü Tablo & Mobil Kartlar -->
        <div id="requestsContainer" class="overflow-x-auto">
          <table class="w-full text-left border-collapse hidden md:table">
            <thead>
              <tr class="border-b border-white/10 text-xs uppercase tracking-wider text-gold-300/80">
                <th class="py-3 px-4 font-medium">İsim</th>
                <th class="py-3 px-4 font-medium">Parfüm Markası</th>
                <th class="py-3 px-4 font-medium">Parfüm Modeli</th>
                <th class="py-3 px-4 font-medium">Tarih</th>
                <th class="py-3 px-4 font-medium">Durum</th>
                <th class="py-3 px-4 font-medium text-right">İşlemler</th>
              </tr>
            </thead>
            <tbody id="requestsTableBody" class="divide-y divide-white/5 text-sm"></tbody>
          </table>

          <div id="requestsCardList" class="grid grid-cols-1 gap-3 md:hidden"></div>

          <div id="emptyState" class="hidden text-center py-12">
            <p class="text-neutral-400 text-sm">Gösterilecek parfüm isteği bulunmuyor.</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- YÖNETİCİ GİRİŞ MODALI -->
  <div id="loginModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/75 backdrop-blur-sm">
    <div class="glass-card w-full max-w-md rounded-3xl p-6 sm:p-8 relative">
      <button id="closeLoginModalBtn" type="button" class="absolute top-4 right-4 w-8 h-8 rounded-full flex items-center justify-center text-neutral-400 hover:text-white hover:bg-white/10 transition cursor-pointer text-xl leading-none">
        &times;
      </button>

      <div class="text-center mb-6">
        <div class="w-12 h-12 rounded-2xl bg-gold-500/10 border border-gold-500/35 flex items-center justify-center mx-auto mb-4">
          <svg class="w-6 h-6 text-gold-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
            <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
            <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
          </svg>
        </div>
        <h2 class="font-serif text-2xl sm:text-3xl text-white">Yönetici Girişi</h2>
        <p class="text-xs sm:text-sm text-neutral-400 mt-1.5">
          Gelen istekleri yalnızca yetkili yönetici görebilir.
        </p>
      </div>

      <form id="adminLoginForm" class="space-y-4" novalidate>
        <div>
          <label for="adminEmail" class="block text-xs uppercase tracking-wider text-gold-300/90 font-medium mb-2">
            E-posta Adresi
          </label>
          <input
            type="email"
            id="adminEmail"
            required
            autocomplete="email"
            placeholder="ornek@mail.com"
            class="input-luxury w-full rounded-xl px-4 py-3 text-sm text-white placeholder-neutral-500"
          />
        </div>

        <div>
          <label for="adminPassword" class="block text-xs uppercase tracking-wider text-gold-300/90 font-medium mb-2">
            Şifre
          </label>
          <input
            type="password"
            id="adminPassword"
            required
            autocomplete="current-password"
            placeholder="••••••••"
            class="input-luxury w-full rounded-xl px-4 py-3 text-sm text-white placeholder-neutral-500"
          />
        </div>

        <p id="loginError" class="hidden text-xs text-red-300 bg-red-500/10 border border-red-400/30 rounded-xl px-3.5 py-2.5 text-center"></p>

        <button
          type="submit"
          class="btn-gold w-full rounded-xl py-3.5 font-semibold text-sm tracking-wide cursor-pointer"
        >
          Giriş Yap
        </button>
      </form>
    </div>
  </div>

  <!-- Alt Bilgi -->
  <footer class="w-full max-w-6xl mx-auto px-4 sm:px-6 py-6 text-center text-xs text-neutral-500">
    &copy; 2026 Özgüler Kolektif &bull; Tüm gönderimler gizli tutulmaktadır.
  </footer>

  <!-- Uygulama Mantığı (localStorage & sessionStorage tabanlı, sıfır harici bağımlılık) -->
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      // Sabitler
      const STORAGE_KEY = 'parfum_istekleri_db';
      const SESSION_KEY = 'parfum_admin_session';
      const ADMIN_EMAIL = 'ozguler.sarp@gmail.com';
      const ADMIN_PASS = 'Budane2009!';

      // UI Elemanları
      const publicView = document.getElementById('publicView');
      const adminPanelView = document.getElementById('adminPanelView');
      const brandHomeBtn = document.getElementById('brandHomeBtn');

      const openLoginModalBtn = document.getElementById('openLoginModalBtn');
      const closeLoginModalBtn = document.getElementById('closeLoginModalBtn');
      const loginModal = document.getElementById('loginModal');
      const adminLoginForm = document.getElementById('adminLoginForm');
      const loginError = document.getElementById('loginError');

      const adminNavGroup = document.getElementById('adminNavGroup');
      const navPanelBtn = document.getElementById('navPanelBtn');
      const navLogoutBtn = document.getElementById('navLogoutBtn');
      const viewFormBtn = document.getElementById('viewFormBtn');
      const panelLogoutBtn = document.getElementById('panelLogoutBtn');

      const requestForm = document.getElementById('requestForm');
      const formError = document.getElementById('formError');
      const successBanner = document.getElementById('successBanner');

      const totalCountEl = document.getElementById('totalCount');
      const pendingCountEl = document.getElementById('pendingCount');
      const doneCountEl = document.getElementById('doneCount');
      const searchInput = document.getElementById('searchInput');
      const statusFilter = document.getElementById('statusFilter');
      const requestsTableBody = document.getElementById('requestsTableBody');
      const requestsCardList = document.getElementById('requestsCardList');
      const emptyState = document.getElementById('emptyState');
      const requestsContainer = document.getElementById('requestsContainer');

      const toastBox = document.getElementById('toastBox');
      const toastMessage = document.getElementById('toastMessage');
      const toastIcon = document.getElementById('toastIcon');
      const toastCloseBtn = document.getElementById('toastCloseBtn');

      let toastTimer = null;

      // Veritabanı Yardımcıları (localStorage)
      function getRequests() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          const parsed = raw ? JSON.parse(raw) : [];
          return Array.isArray(parsed) ? parsed : [];
        } catch (err) {
          console.error('Veri okuma hatası:', err);
          return [];
        }
      }

      function saveRequests(list) {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
          return true;
        } catch (err) {
          console.error('Veri kaydetme hatası:', err);
          return false;
        }
      }

      // Oturum Yardımcıları (sessionStorage)
      function isAdminLoggedIn() {
        try {
          return sessionStorage.getItem(SESSION_KEY) === 'true';
        } catch {
          return false;
        }
      }

      function setAdminSession(active) {
        try {
          if (active) {
            sessionStorage.setItem(SESSION_KEY, 'true');
          } else {
            sessionStorage.removeItem(SESSION_KEY);
          }
        } catch (err) {
          console.error('Oturum hatası:', err);
        }
      }

      // Toast Bildirimi
      function showToast(message, type = 'success') {
        toastMessage.textContent = message;
        if (type === 'success') {
          toastIcon.innerHTML = `<svg class="w-5 h-5 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>`;
        } else {
          toastIcon.innerHTML = `<svg class="w-5 h-5 text-red-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>`;
        }
        toastBox.classList.remove('hidden');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toastBox.classList.add('hidden');
        }, 4000);
      }

      toastCloseBtn.addEventListener('click', () => {
        toastBox.classList.add('hidden');
      });

      // Header ve Görünüm Senkronizasyonu
      function updateHeaderUI() {
        if (isAdminLoggedIn()) {
          openLoginModalBtn.classList.add('hidden');
          adminNavGroup.classList.remove('hidden');
          adminNavGroup.classList.add('flex');
        } else {
          openLoginModalBtn.classList.remove('hidden');
          adminNavGroup.classList.add('hidden');
          adminNavGroup.classList.remove('flex');
        }
      }

      function showPublicView() {
        publicView.classList.remove('hidden');
        adminPanelView.classList.add('hidden');
        updateHeaderUI();
      }

      function showAdminPanel() {
        if (!isAdminLoggedIn()) {
          openLoginModal();
          return;
        }
        publicView.classList.add('hidden');
        adminPanelView.classList.remove('hidden');
        updateHeaderUI();
        renderRequests();
      }

      // Modal Aç / Kapat
      function openLoginModal() {
        loginError.classList.add('hidden');
        adminLoginForm.reset();
        loginModal.classList.remove('hidden');
        setTimeout(() => document.getElementById('adminEmail').focus(), 50);
      }

      function closeLoginModal() {
        loginModal.classList.add('hidden');
        loginError.classList.add('hidden');
      }

      openLoginModalBtn.addEventListener('click', openLoginModal);
      closeLoginModalBtn.addEventListener('click', closeLoginModal);
      loginModal.addEventListener('click', (e) => {
        if (e.target === loginModal) closeLoginModal();
      });

      // Navigasyon Butonları
      brandHomeBtn.addEventListener('click', showPublicView);
      viewFormBtn.addEventListener('click', showPublicView);
      navPanelBtn.addEventListener('click', showAdminPanel);

      function handleLogout() {
        setAdminSession(false);
        showPublicView();
        showToast('Güvenli çıkış yapıldı.', 'success');
      }

      navLogoutBtn.addEventListener('click', handleLogout);
      panelLogoutBtn.addEventListener('click', handleLogout);

      // 1. ZİYARETÇİ İSTEK FORMU GÖNDERİMİ
      requestForm.addEventListener('submit', (e) => {
        e.preventDefault();
        formError.classList.add('hidden');

        const name = document.getElementById('reqName').value.trim();
        const brand = document.getElementById('reqBrand').value.trim();
        const model = document.getElementById('reqModel').value.trim();

        if (!name || !brand || !model) {
          formError.textContent = 'Lütfen Ad Soyad, Parfüm Markası ve Parfüm Modeli alanlarının tümünü doldurun.';
          formError.classList.remove('hidden');
          return;
        }

        const newRequest = {
          id: 'req_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
          name,
          brand,
          model,
          status: 'Bekliyor',
          createdAt: new Date().toISOString()
        };

        const current = getRequests();
        current.unshift(newRequest);

        if (saveRequests(current)) {
          requestForm.reset();
          successBanner.classList.remove('hidden');
          showToast('İsteğiniz başarıyla kaydedildi!', 'success');
          setTimeout(() => {
            successBanner.classList.add('hidden');
          }, 6000);
        } else {
          showToast('Kayıt sırasında bir hata oluştu. Lütfen tekrar deneyin.', 'error');
        }
      });

      // 2. YÖNETİCİ GİRİŞİ
      adminLoginForm.addEventListener('submit', (e) => {
        e.preventDefault();
        loginError.classList.add('hidden');

        const email = document.getElementById('adminEmail').value.trim().toLowerCase();
        const password = document.getElementById('adminPassword').value;

        if (email === ADMIN_EMAIL.toLowerCase() && password === ADMIN_PASS) {
          setAdminSession(true);
          closeLoginModal();
          showAdminPanel();
          showToast('Yönetici paneline giriş yapıldı.', 'success');
        } else {
          loginError.textContent = 'E-posta veya şifre hatalı. Lütfen tekrar deneyin.';
          loginError.classList.remove('hidden');
        }
      });

      // Tarih Formatlama
      function formatDate(isoString) {
        if (!isoString) return '-';
        try {
          return new Date(isoString).toLocaleDateString('tr-TR', {
            day: '2-digit',
            month: 'short',
            year: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
          });
        } catch {
          return '-';
        }
      }

      // XSS Koruması
      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#039;');
      }

      // 3. YÖNETİCİ PANELİ LİSTELEME
      function renderRequests() {
        const all = getRequests();
        const query = searchInput.value.trim().toLowerCase();
        const filter = statusFilter.value;

        // İstatistikler
        totalCountEl.textContent = all.length;
        const doneTotal = all.filter((item) => item.status === 'Tamamlandı').length;
        doneCountEl.textContent = doneTotal;
        pendingCountEl.textContent = all.length - doneTotal;

        // Filtreleme
        const filtered = all.filter((item) => {
          const matchesStatus = filter === 'Tümü' || item.status === filter;
          const matchesQuery =
            !query ||
            (item.name || '').toLowerCase().includes(query) ||
            (item.brand || '').toLowerCase().includes(query) ||
            (item.model || '').toLowerCase().includes(query);
          return matchesStatus && matchesQuery;
        });

        requestsTableBody.innerHTML = '';
        requestsCardList.innerHTML = '';

        if (filtered.length === 0) {
          emptyState.classList.remove('hidden');
          return;
        }
        emptyState.classList.add('hidden');

        filtered.forEach((item) => {
          const isDone = item.status === 'Tamamlandı';
          const statusBadge = isDone
            ? `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium bg-emerald-500/15 text-emerald-300 border border-emerald-400/25">Tamamlandı</span>`
            : `<span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-medium bg-gold-500/15 text-gold-300 border border-gold-500/25">Bekliyor</span>`;

          // Masaüstü Satır
          const tr = document.createElement('tr');
          tr.className = 'hover:bg-white/[0.02] transition';
          tr.innerHTML = `
            <td class="py-4 px-4 font-medium text-white">${escapeHtml(item.name)}</td>
            <td class="py-4 px-4 text-gold-300">${escapeHtml(item.brand)}</td>
            <td class="py-4 px-4 text-neutral-200">${escapeHtml(item.model)}</td>
            <td class="py-4 px-4 text-neutral-400 text-xs whitespace-nowrap">${formatDate(item.createdAt)}</td>
            <td class="py-4 px-4 whitespace-nowrap">${statusBadge}</td>
            <td class="py-4 px-4 text-right whitespace-nowrap">
              <div class="inline-flex items-center gap-2">
                <button type="button" data-action="toggle" data-id="${escapeHtml(item.id)}" class="px-3 py-1.5 rounded-lg text-xs border border-white/10 hover:border-emerald-400/40 hover:text-emerald-300 transition cursor-pointer">
                  ${isDone ? 'Bekliyor Yap' : 'Tamamlandı'}
                </button>
                <button type="button" data-action="delete" data-id="${escapeHtml(item.id)}" class="px-3 py-1.5 rounded-lg text-xs border border-white/10 hover:border-red-400/40 hover:text-red-300 transition cursor-pointer">
                  Sil
                </button>
              </div>
            </td>
          `;
          requestsTableBody.appendChild(tr);

          // Mobil Kart
          const card = document.createElement('div');
          card.className = 'rounded-2xl p-4 bg-obsidian/75 border border-white/10 space-y-3';
          card.innerHTML = `
            <div class="flex items-start justify-between gap-2">
              <div>
                <p class="font-medium text-white">${escapeHtml(item.name)}</p>
                <p class="text-sm text-gold-300">${escapeHtml(item.brand)} &bull; <span class="text-neutral-200">${escapeHtml(item.model)}</span></p>
              </div>
              ${statusBadge}
            </div>
            <div class="flex items-center justify-between pt-2 border-t border-white/5 gap-2">
              <span class="text-[11px] text-neutral-500">${formatDate(item.createdAt)}</span>
              <div class="flex items-center gap-2">
                <button type="button" data-action="toggle" data-id="${escapeHtml(item.id)}" class="px-3 py-1.5 rounded-lg text-xs border border-white/10 text-neutral-200 hover:border-emerald-400/40 hover:text-emerald-300 transition cursor-pointer">
                  ${isDone ? 'Bekliyor Yap' : 'Tamamlandı'}
                </button>
                <button type="button" data-action="delete" data-id="${escapeHtml(item.id)}" class="px-3 py-1.5 rounded-lg text-xs border border-white/10 text-neutral-300 hover:border-red-400/40 hover:text-red-300 transition cursor-pointer">
                  Sil
                </button>
              </div>
            </div>
          `;
          requestsCardList.appendChild(card);
        });
      }

      // Arama ve Filtre Dinleyicileri
      searchInput.addEventListener('input', renderRequests);
      statusFilter.addEventListener('change', renderRequests);

      // Durum Değiştirme ve Silme İşlemleri
      requestsContainer.addEventListener('click', (e) => {
        const btn = e.target.closest('button[data-action]');
        if (!btn || !isAdminLoggedIn()) return;

        const action = btn.dataset.action;
        const id = btn.dataset.id;
        let list = getRequests();

        if (action === 'toggle') {
          let nextStatus = 'Tamamlandı';
          list = list.map((item) => {
            if (item.id === id) {
              nextStatus = item.status === 'Tamamlandı' ? 'Bekliyor' : 'Tamamlandı';
              return { ...item, status: nextStatus };
            }
            return item;
          });
          saveRequests(list);
          renderRequests();
          showToast(
            nextStatus === 'Tamamlandı' ? 'İstek tamamlandı olarak işaretlendi.' : 'İstek tekrar beklemeye alındı.',
            'success'
          );
        } else if (action === 'delete') {
          list = list.filter((item) => item.id !== id);
          saveRequests(list);
          renderRequests();
          showToast('İstek silindi.', 'success');
        }
      });

      // Sayfa ilk yüklendiğinde oturum durumunu kontrol et
      updateHeaderUI();
      if (isAdminLoggedIn()) {
        showAdminPanel();
      } else {
        showPublicView();
      }
    });
  </script>
</body>
</html>
