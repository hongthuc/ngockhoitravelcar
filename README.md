<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Ngọc Khôi Travel Car - Cho Thuê Xe Tự Lái & Có Tài Đà Nẵng | ngockhoitravelcar.com</title>
  <meta name="description" content="Ngọc Khôi Travel Car Đà Nẵng chuyên cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà Hills, Huế. Hotline: 0989.817.007." />

  <!-- Thumbnail khi chia sẻ liên kết trang web (sử dụng ảnh logo chính thức) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://ngockhoitravelcar.com/" />
  <meta property="og:title" content="Ngọc Khôi Travel Car - Thuê Xe Tự Lái & Du Lịch Đà Nẵng" />
  <meta property="og:description" content="Cho thuê xe đời mới 4-5-7-16-29 chỗ, xe điện VinFast, Limousine cao cấp & đưa đón sân bay Đà Nẵng. Địa chỉ: 24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng. Hotline: 0989.817.007." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej&sz=w1200" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej=w1200" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Ngọc Khôi Travel Car - Thuê Xe Tự Lái & Du Lịch Đà Nẵng" />
  <meta name="twitter:description" content="Cho thuê xe tự lái & có tài uy tín tại Đà Nẵng - Hotline 0989.817.007" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej&sz=w1200" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej&sz=w256" />

  <!-- Fonts & Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0B3C6D',   /* Xanh dương đậm chuẩn thương hiệu du lịch / logo */
              dark: '#07284A',
              light: '#EBF4FC',
              accent: '#E67E22',    /* Cam vàng nổi bật hài hòa cùng xanh navy */
              accentDark: '#C96610',
              sale: '#D92626',      /* Đỏ giảm giá chuẩn Flatsome */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ============================================================
       BIẾN MÀU THƯƠNG HIỆU (Dễ dàng tinh chỉnh theo logo trên Flatsome)
       ============================================================ */
    :root {
      --brand-primary: #0B3C6D;
      --brand-primary-dark: #07284A;
      --brand-accent: #E67E22;
      --brand-sale: #D92626;
      --flatsome-border: #e5e7eb;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: #1f2937;
      background-color: #ffffff;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình, căn giữa chuẩn xác */
    .nk-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }
    @media (min-width: 1024px) {
      .nk-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* ============================================================
       HEADER & MENU CHUẨN FLATSOME (1 HÀNG GỌN, KHÔNG XUỐNG DÒNG TÊN MỤC)
       ============================================================ */
    .flatsome-nav-link {
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 600;
      letter-spacing: 0.01em;
      transition: color 0.2s ease, background-color 0.2s ease;
    }
    @media (min-width: 1280px) {
      .flatsome-nav-link {
        font-size: 13px;
      }
    }

    /* Dropdown menu chuẩn Flatsome */
    .nav-dropdown {
      position: relative;
    }
    .nav-dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 250px;
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 2px solid var(--brand-accent);
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(7, 40, 74, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }
    .nav-dropdown:hover .nav-dropdown-menu,
    .nav-dropdown:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* ============================================================
       BANNER SLIDER CHUYÊN NGHIỆP
       - Điện thoại: Tỉ lệ chuẩn 300 × 250 px
       - Máy tính: Tỉ lệ chuẩn 1920 × 1000 px
       ============================================================ */
    .hero-slider-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #07284A;
    }
    @media (min-width: 768px) {
      .hero-slider-frame {
        aspect-ratio: 1920 / 1000;
      }
    }
    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.7s ease-in-out, visibility 0.7s ease-in-out;
      z-index: 1;
    }
    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* ============================================================
       TIÊU ĐỀ DANH MỤC CHUẨN FLATSOME (Section Title Center/Line)
       ============================================================ */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border-bottom: 2px solid #e5e7eb;
      padding-bottom: 8px;
      margin-bottom: 18px;
    }
    .flatsome-section-title h2 {
      position: relative;
      font-size: 15px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary);
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid var(--brand-accent);
      line-height: 1.3;
    }
    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 17px;
      }
    }

    /* ============================================================
       CARD SẢN PHẨM CHUẨN FLATSOME
       ============================================================ */
    .product-card {
      background: #ffffff;
      border: 1px solid #eef0f3;
      border-radius: 8px;
      overflow: hidden;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }
    .product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(11, 60, 109, 0.1);
      border-color: #d1dfee;
    }

    /* Badge % giảm giá chuẩn Flatsome ở góc trái bên trên */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: var(--brand-sale);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(217, 38, 38, 0.35);
      line-height: 1;
    }
    @media (max-width: 639px) {
      .flatsome-sale-badge {
        width: 34px;
        height: 34px;
        font-size: 10px;
        top: 6px;
        left: 6px;
      }
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không thiếu chữ */
    .flatsome-product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 600;
      color: #1e293b;
      word-break: break-word;
      overflow-wrap: break-word;
      transition: color 0.15s ease;
    }
    @media (min-width: 640px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }
    .product-card:hover .flatsome-product-title {
      color: var(--brand-primary);
    }

    /* ============================================================
       CỤM NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       ============================================================ */
    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(230, 126, 34, 0.55); }
      70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(230, 126, 34, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(230, 126, 34, 0); }
    }
    .floating-pulse {
      animation: pulseRing 2.2s infinite;
    }

    /* Bảng giá responsive gọn gàng */
    .price-table th, .price-table td {
      padding: 10px 12px;
      font-size: 13px;
    }
  </style>
</head>
<body class="bg-white text-slate-800">

  <!-- ============================================================
       HEADER 2 HÀNG CHUẨN FLATSOME
       - Hàng trên: Logo (gọn nhỏ) | Ô tìm kiếm | Giỏ hàng (KHÔNG để nút Gọi ngay)
       - Hàng dưới: Danh mục (1 hàng gọn trên máy tính, không xuống dòng tên mục)
       ============================================================ -->
  <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="nk-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobile-menu-open"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light transition shrink-0"
        >
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo thương hiệu (chỉnh gọn nhỏ sắc nét) -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
          <img
            src="https://drive.google.com/thumbnail?id=1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej&sz=w400"
            alt="Logo Ngọc Khôi Travel Car"
            data-drive-id="1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej"
            onerror="handleImgError(this, '1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej', 'NGOC KHOI')"
            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm font-extrabold tracking-tight text-brand-primary uppercase">Ngọc Khôi Travel Car</span>
            <span class="text-[11px] text-slate-500 font-medium">ngockhoitravelcar.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Desktop & Tablet) -->
        <div class="hidden md:flex flex-1 max-w-xl mx-auto">
          <form id="desktop-search-form" class="relative w-full flex">
            <input
              id="desktop-search-input"
              type="text"
              placeholder="Tìm tên xe (Vios, Cerato, CX5, VinFast VF6, Carnival, Limousine...)"
              class="w-full pl-4 pr-11 py-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
        </div>

        <!-- Cụm phải: Nút tìm kiếm (Mobile) & Giỏ hàng đặt xe -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobile-search-toggle"
            type="button"
            aria-label="Tìm kiếm xe"
            class="md:hidden flex items-center justify-center w-9 h-9 rounded-full bg-slate-100 text-brand-primary hover:bg-brand-light transition"
          >
            <i class="fa-solid fa-magnifying-glass text-sm"></i>
          </button>

          <button
            id="cart-open-btn"
            type="button"
            aria-label="Giỏ hàng đặt xe"
            class="relative flex items-center gap-1.5 px-3 py-2 rounded-full bg-brand-light hover:bg-blue-100 text-brand-primary border border-blue-200/70 transition"
          >
            <i class="fa-solid fa-cart-shopping text-sm"></i>
            <span class="hidden sm:inline text-xs font-semibold">Giỏ xe</span>
            <span
              id="cart-count-badge"
              class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 rounded-full bg-brand-accent text-white text-[10px] font-bold"
            >0</span>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm xổ xuống trên điện thoại -->
      <div id="mobile-search-bar" class="hidden md:hidden mt-2 pt-2 border-t border-slate-100">
        <form id="mobile-search-form" class="relative w-full flex">
          <input
            id="mobile-search-input"
            type="text"
            placeholder="Tìm xe 4 chỗ, 7 chỗ, VinFast, tuyến điểm..."
            class="w-full pl-3.5 pr-10 py-2 text-xs bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary"
          />
          <button
            type="submit"
            aria-label="Tìm"
            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 rounded-full bg-brand-primary text-white flex items-center justify-center"
          >
            <i class="fa-solid fa-magnifying-glass text-[11px]"></i>
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG DƯỚI: DANH MỤC TRANG WEB (MÁY TÍNH 1 HÀNG GỌN, KHÔNG XUỐNG DÒNG TÊN MỤC) -->
    <nav class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/30">
      <div class="nk-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0.5">
          <li>
            <a href="#trang-chu" class="flatsome-nav-link inline-flex items-center px-2.5 py-2.5 text-white hover:text-amber-300">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="flatsome-nav-link inline-flex items-center px-2.5 py-2.5 text-white hover:text-amber-300">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown: Thuê xe tự lái -->
          <li class="nav-dropdown">
            <a href="#thue-xe-4-cho" class="flatsome-nav-link inline-flex items-center gap-1 px-2.5 py-2.5 text-white hover:text-amber-300">
              <span>Thuê xe tự lái</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu text-slate-700">
              <li><a href="#thue-xe-4-cho" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 4 chỗ tự lái</a></li>
              <li><a href="#thue-xe-5-cho" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 5 chỗ tự lái</a></li>
              <li><a href="#thue-xe-7-cho" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 7 chỗ tự lái</a></li>
              <li><a href="#thue-xe-dien" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a></li>
              <li><a href="#loc-hop-so" onclick="setTransmissionFilter('ALL')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe số sàn / Số tự động</a></li>
            </ul>
          </li>

          <!-- Dropdown: Thuê xe có tài xế -->
          <li class="nav-dropdown">
            <a href="#thue-xe-co-tai" class="flatsome-nav-link inline-flex items-center gap-1 px-2.5 py-2.5 text-white hover:text-amber-300">
              <span>Thuê xe có tài xế</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu text-slate-700">
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-4cho')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 4 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-7cho')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 7 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-16cho')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 16 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-29cho')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe 29 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-limousine')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe Limousine cao cấp</a></li>
            </ul>
          </li>

          <!-- Dropdown: Dịch vụ & Tuyến điểm -->
          <li class="nav-dropdown">
            <a href="#dich-vu-tuyen-diem" class="flatsome-nav-link inline-flex items-center gap-1 px-2.5 py-2.5 text-white hover:text-amber-300">
              <span>Dịch vụ &amp; Tuyến điểm</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-menu text-slate-700">
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-sanbay')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Đưa đón sân bay Đà Nẵng</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hoian')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-bana')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hue')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe đi Huế – Lăng Cô</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-cuoihoi')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe cưới hỏi / Sự kiện</a></li>
              <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-theothang')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary transition">Thuê xe theo tháng</a></li>
            </ul>
          </li>

          <li>
            <a href="#bang-gia" class="flatsome-nav-link inline-flex items-center px-2.5 py-2.5 text-white hover:text-amber-300">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="flatsome-nav-link inline-flex items-center px-2.5 py-2.5 text-white hover:text-amber-300">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="flatsome-nav-link inline-flex items-center px-2.5 py-2.5 text-white hover:text-amber-300">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH GỌN TRÊN ĐIỆN THOẠI (Lướt ngang mượt, không tràn viền) -->
    <div class="lg:hidden bg-brand-primary text-white border-t border-brand-dark/30">
      <div class="flex items-center gap-1 overflow-x-auto px-2 py-1.5 no-scrollbar" style="scrollbar-width: none;">
        <a href="#thue-xe-4-cho" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Xe 4 chỗ</a>
        <a href="#thue-xe-5-cho" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Xe 5 chỗ</a>
        <a href="#thue-xe-7-cho" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Xe 7 chỗ</a>
        <a href="#thue-xe-dien" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Xe điện VinFast</a>
        <a href="#thue-xe-co-tai" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Xe có tài</a>
        <a href="#dich-vu-tuyen-diem" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Tuyến điểm</a>
        <a href="#bang-gia" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Bảng giá</a>
        <a href="#lien-he" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded text-[11px] font-semibold bg-white/10 hover:bg-white/20">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ============================================================
       MENU TRƯỢT TRÊN ĐIỆN THOẠI (FLATSOME OFF-CANVAS DRAWER)
       ============================================================ -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[70] hidden transition-opacity"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-brand-primary text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://drive.google.com/thumbnail?id=1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej&sz=w200"
          alt="Logo"
          onerror="handleImgError(this, '1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej', 'NK')"
          class="h-8 w-auto bg-white rounded px-1 object-contain"
        />
        <span class="text-xs font-bold uppercase tracking-wide">Danh Mục Xe</span>
      </div>
      <button id="mobile-menu-close" type="button" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">Giới thiệu</a>

      <!-- Accordion: Thuê xe tự lái -->
      <div>
        <button type="button" onclick="toggleMobileSub('sub-tulai', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <div id="sub-tulai" class="hidden bg-slate-50 px-5 py-1.5 space-y-2 text-xs">
          <a href="#thue-xe-4-cho" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 4 chỗ tự lái</a>
          <a href="#thue-xe-5-cho" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 5 chỗ tự lái</a>
          <a href="#thue-xe-7-cho" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 7 chỗ tự lái</a>
          <a href="#thue-xe-dien" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
          <a href="#loc-hop-so" onclick="closeMobileMenu(); setTransmissionFilter('ALL')" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion: Thuê xe có tài xế -->
      <div>
        <button type="button" onclick="toggleMobileSub('sub-cotai', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <div id="sub-cotai" class="hidden bg-slate-50 px-5 py-1.5 space-y-2 text-xs">
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion: Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" onclick="toggleMobileSub('sub-dichvu', this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <div id="sub-dichvu" class="hidden bg-slate-50 px-5 py-1.5 space-y-2 text-xs">
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5 text-slate-700 hover:text-brand-primary">• Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">Bảng giá</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-brand-light">Liên hệ</a>
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
      <p class="font-semibold text-brand-primary"><i class="fa-solid fa-location-dot mr-1.5 text-brand-accent"></i>24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng</p>
      <p class="font-semibold text-brand-primary"><i class="fa-solid fa-phone mr-1.5 text-brand-accent"></i>0989.817.007</p>
    </div>
  </aside>

  <!-- ============================================================
       MAIN CONTENT
       ============================================================ -->
  <main id="trang-chu" class="w-full">

    <!-- ============================================================
         2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY / SLIDE)
         - Máy tính: tỉ lệ 1920 × 1000 px
         - Điện thoại: tỉ lệ 300 × 250 px
         - Chữ nổi bật, cách xa viền banner, nằm trọn bên trong không bị thiếu chữ
         ============================================================ -->
    <section aria-label="Banner giới thiệu Ngọc Khôi Travel Car" class="nk-container pt-2 sm:pt-3 pb-4">
      <div id="hero-slider" class="hero-slider-frame rounded-xl shadow-md">

        <!-- SLIDE 1: CHO THUÊ XE TỰ LÁI ĐỜI MỚI & XE ĐIỆN VINFAST -->
        <div class="hero-slide active">
          <!-- Ảnh nền xe thật từ hệ thống Google Drive -->
          <img
            src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1920"
            alt="Ngọc Khôi Travel Car - Cho Thuê Xe Tự Lái Đời Mới Đà Nẵng"
            onerror="handleImgError(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'NGOC KHOI TRAVEL CAR')"
            class="absolute inset-0 w-full h-full object-cover object-center"
          />
          <!-- Lớp phủ gradient giúp chữ nổi bật hoàn hảo trên mọi màn hình -->
          <div class="absolute inset-0 bg-gradient-to-r from-[#06203d]/92 via-[#0B3C6D]/80 to-[#0B3C6D]/45"></div>

          <!-- Vùng nội dung an toàn cách xa viền banner (Safe Zone Padding) -->
          <div class="relative z-10 w-full h-full flex items-center">
            <div class="w-full px-6 py-6 sm:px-10 sm:py-10 md:px-16 md:py-14 lg:px-24 lg:py-20 flex flex-col justify-center items-start max-w-full md:max-w-[78%] lg:max-w-[68%]">
              <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-[0.12em] text-amber-300 mb-1.5 md:mb-3 drop-shadow">
                NGỌC KHÔI TRAVEL CAR • ĐÀ NẴNG
              </p>
              <h1 class="text-base sm:text-xl md:text-4xl lg:text-5xl xl:text-[54px] font-extrabold text-white leading-[1.2] md:leading-[1.16] mb-2 md:mb-4 drop-shadow-md">
                CHO THUÊ XE TỰ LÁI &amp; XE ĐIỆN VINFAST ĐỜI MỚI
              </h1>
              <p class="text-[11px] sm:text-xs md:text-base lg:text-xl text-blue-50/95 leading-snug md:leading-relaxed mb-3 md:mb-7 max-w-2xl drop-shadow">
                Đa dạng dòng xe 4 – 5 – 7 chỗ, VinFast VF5, VF6, VF7. Giao xe tận sân bay &amp; khách sạn, thủ tục nhanh gọn, giá minh bạch.
              </p>
              <div class="flex flex-wrap items-center gap-2 md:gap-3.5">
                <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] sm:text-xs md:text-sm lg:text-base font-bold shadow-lg transition">
                  <span>Đặt xe nhận ưu đãi</span>
                  <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                </a>
                <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm lg:text-base font-semibold backdrop-blur-sm transition">
                  <span>Xem bảng giá</span>
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2: THUÊ XE CÓ TÀI XẾ, LIMOUSINE & TUYẾN ĐIỂM DU LỊCH MIỀN TRUNG -->
        <div class="hero-slide">
          <img
            src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1920"
            alt="Dịch Vụ Thuê Xe Có Tài Xế & Limousine Du Lịch Đà Nẵng"
            onerror="handleImgError(this, '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', 'DU LICH MIEN TRUNG')"
            class="absolute inset-0 w-full h-full object-cover object-center"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#06203d]/92 via-[#0B3C6D]/80 to-[#0B3C6D]/45"></div>

          <!-- Vùng nội dung an toàn cách xa viền banner -->
          <div class="relative z-10 w-full h-full flex items-center">
            <div class="w-full px-6 py-6 sm:px-10 sm:py-10 md:px-16 md:py-14 lg:px-24 lg:py-20 flex flex-col justify-center items-start max-w-full md:max-w-[78%] lg:max-w-[68%]">
              <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-[0.12em] text-amber-300 mb-1.5 md:mb-3 drop-shadow">
                DỊCH VỤ DU LỊCH TRỌN GÓI 24/7
              </p>
              <h2 class="text-base sm:text-xl md:text-4xl lg:text-5xl xl:text-[54px] font-extrabold text-white leading-[1.2] md:leading-[1.16] mb-2 md:mb-4 drop-shadow-md">
                ĐƯA ĐÓN SÂN BAY • HỘI AN • BÀ NÀ HILLS • HUẾ
              </h2>
              <p class="text-[11px] sm:text-xs md:text-base lg:text-xl text-blue-50/95 leading-snug md:leading-relaxed mb-3 md:mb-7 max-w-2xl drop-shadow">
                Xe 4 – 7 – 16 – 29 chỗ &amp; Limousine hạng sang. Tài xế lịch sự, đúng giờ, am hiểu tuyến điểm du lịch Miền Trung.
              </p>
              <div class="flex flex-wrap items-center gap-2 md:gap-3.5">
                <a href="#dich-vu-tuyen-diem" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] sm:text-xs md:text-sm lg:text-base font-bold shadow-lg transition">
                  <span>Khám phá tuyến điểm</span>
                  <i class="fa-solid fa-route text-[10px] md:text-xs"></i>
                </a>
                <a href="#thue-xe-co-tai" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm lg:text-base font-semibold backdrop-blur-sm transition">
                  <span>Xe có tài xế</span>
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút chuyển slide trái / phải (Gọn nhẹ, không che chữ) -->
        <button
          id="banner-prev"
          type="button"
          aria-label="Banner trước"
          class="hidden sm:flex absolute left-3 md:left-4 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/30 hover:bg-brand-accent text-white items-center justify-center transition backdrop-blur-xs"
        >
          <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
        </button>
        <button
          id="banner-next"
          type="button"
          aria-label="Banner tiếp theo"
          class="hidden sm:flex absolute right-3 md:right-4 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-11 md:h-11 rounded-full bg-black/30 hover:bg-brand-accent text-white items-center justify-center transition backdrop-blur-xs"
        >
          <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo slide -->
        <div class="absolute bottom-2.5 md:bottom-5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" data-slide-dot="0" aria-label="Slide 1" class="banner-dot w-6 h-1.5 md:w-8 md:h-2 rounded-full bg-brand-accent transition-all"></button>
          <button type="button" data-slide-dot="1" aria-label="Slide 2" class="banner-dot w-2.5 h-1.5 md:w-3 md:h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ============================================================
         KẾT QUẢ TÌM KIẾM (Chỉ hiển thị khi người dùng tìm kiếm)
         ============================================================ -->
    <section id="search-results-section" class="hidden nk-container py-5">
      <div class="bg-brand-light/60 border border-blue-200 rounded-xl p-4 sm:p-5">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <h2 id="search-results-title" class="text-sm sm:text-base font-bold text-brand-primary">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-sale hover:underline">
            <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
          </button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </div>
    </section>

    <!-- ============================================================
         GIỚI THIỆU NGẮN GỌN (Đơn giản, cấu trúc Row/Col chuẩn UX Builder)
         ============================================================ -->
    <section id="gioi-thieu" class="nk-container py-4 sm:py-6">
      <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-4 sm:p-6">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
          <div class="lg:col-span-5">
            <h2 class="text-base sm:text-lg font-extrabold text-brand-primary uppercase mb-2">
              Về Ngọc Khôi Travel Car Đà Nẵng
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mb-3">
              <strong>Ngọc Khôi Travel Car</strong> tọa lạc tại <strong>24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng</strong> là đơn vị uy tín chuyên cung cấp dịch vụ cho thuê xe tự lái (4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast), thuê xe có tài xế du lịch 4 – 29 chỗ, Limousine cao cấp và xe đưa đón sân bay, tuyến điểm Hội An – Bà Nà Hills – Huế.
            </p>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              100% xe đời mới, nội thất sạch sẽ, bảo dưỡng định kỳ và giao nhận tận nơi nhanh chóng.
            </p>
          </div>

          <div class="lg:col-span-7 grid grid-cols-2 sm:grid-cols-4 gap-2.5 sm:gap-3">
            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
              <i class="fa-solid fa-car-side text-brand-primary text-lg mb-1.5"></i>
              <p class="text-xs font-bold text-slate-800">Xe Đời Mới</p>
              <p class="text-[11px] text-slate-500 mt-0.5">Sạch đẹp, bảo dưỡng chuẩn</p>
            </div>
            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
              <i class="fa-solid fa-file-signature text-brand-primary text-lg mb-1.5"></i>
              <p class="text-xs font-bold text-slate-800">Thủ Tục Nhanh</p>
              <p class="text-[11px] text-slate-500 mt-0.5">Giao xe tận nơi 15 phút</p>
            </div>
            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
              <i class="fa-solid fa-tags text-brand-primary text-lg mb-1.5"></i>
              <p class="text-xs font-bold text-slate-800">Giá Minh Bạch</p>
              <p class="text-[11px] text-slate-500 mt-0.5">Không phụ phí ẩn</p>
            </div>
            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
              <i class="fa-solid fa-headset text-brand-primary text-lg mb-1.5"></i>
              <p class="text-xs font-bold text-slate-800">Hỗ Trợ 24/7</p>
              <p class="text-[11px] text-slate-500 mt-0.5">Hotline 0989.817.007</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         BỘ LỌC NHANH: THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG
         ============================================================ -->
    <section id="loc-hop-so" class="nk-container pt-2 pb-1">
      <div class="flex flex-wrap items-center justify-between gap-2 bg-white border border-slate-200 rounded-lg px-3.5 py-2.5">
        <span class="text-xs font-bold text-brand-primary uppercase">
          <i class="fa-solid fa-sliders mr-1.5 text-brand-accent"></i>Thuê xe số sàn / Số tự động:
        </span>
        <div class="flex flex-wrap items-center gap-1.5">
          <button type="button" data-trans-btn="ALL" onclick="setTransmissionFilter('ALL')" class="trans-btn px-3 py-1 rounded-full text-xs font-semibold bg-brand-primary text-white transition">Tất cả xe tự lái</button>
          <button type="button" data-trans-btn="AT" onclick="setTransmissionFilter('AT')" class="trans-btn px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">Số tự động (AT)</button>
          <button type="button" data-trans-btn="MT" onclick="setTransmissionFilter('MT')" class="trans-btn px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">Hỗ trợ số sàn (MT)</button>
          <button type="button" data-trans-btn="EV" onclick="setTransmissionFilter('EV')" class="trans-btn px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition">Xe điện VinFast</button>
        </div>
      </div>
    </section>

    <!-- ============================================================
         DANH MỤC 1: THUÊ XE 4 CHỖ TỰ LÁI
         ============================================================ -->
    <section id="thue-xe-4-cho" class="nk-container py-5">
      <div class="flatsome-section-title">
        <h2>Thuê xe 4 chỗ tự lái</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt nhanh <i class="fa-solid fa-angle-right ml-0.5"></i></a>
      </div>
      <div id="grid-4cho" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         DANH MỤC 2: THUÊ XE 5 CHỖ TỰ LÁI
         ============================================================ -->
    <section id="thue-xe-5-cho" class="nk-container py-5">
      <div class="flatsome-section-title">
        <h2>Thuê xe 5 chỗ tự lái</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt nhanh <i class="fa-solid fa-angle-right ml-0.5"></i></a>
      </div>
      <div id="grid-5cho" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         DANH MỤC 3: THUÊ XE 7 CHỖ TỰ LÁI
         ============================================================ -->
    <section id="thue-xe-7-cho" class="nk-container py-5">
      <div class="flatsome-section-title">
        <h2>Thuê xe 7 chỗ tự lái</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt nhanh <i class="fa-solid fa-angle-right ml-0.5"></i></a>
      </div>
      <div id="grid-7cho" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         DANH MỤC 4: THUÊ XE ĐIỆN (VINFAST VF5, VF6, VF7, VF8...)
         ============================================================ -->
    <section id="thue-xe-dien" class="nk-container py-5">
      <div class="flatsome-section-title">
        <h2>Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt nhanh <i class="fa-solid fa-angle-right ml-0.5"></i></a>
      </div>
      <div id="grid-xedien" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         DANH MỤC 5: THUÊ XE CÓ TÀI XẾ
         ============================================================ -->
    <section id="thue-xe-co-tai" class="nk-container py-5">
      <div class="flatsome-section-title">
        <h2>Thuê xe có tài xế</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Nhận báo giá <i class="fa-solid fa-angle-right ml-0.5"></i></a>
      </div>
      <div id="grid-cotai" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         DANH MỤC 6: DỊCH VỤ & TUYẾN ĐIỂM
         ============================================================ -->
    <section id="dich-vu-tuyen-diem" class="nk-container py-5">
      <div class="flatsome-section-title">
        <h2>Dịch vụ &amp; Tuyến điểm</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt lịch xe <i class="fa-solid fa-angle-right ml-0.5"></i></a>
      </div>
      <div id="grid-dichvu" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         BẢNG GIÁ THAM KHẢO
         ============================================================ -->
    <section id="bang-gia" class="nk-container py-6">
      <div class="flatsome-section-title">
        <h2>Bảng giá thuê xe tham khảo Đà Nẵng</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Cập nhật mới nhất</span>
      </div>

      <div class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-xs">
        <div class="overflow-x-auto">
          <table class="price-table w-full text-left border-collapse">
            <thead>
              <tr class="bg-brand-primary text-white">
                <th class="font-semibold">Phân khúc / Dịch vụ</th>
                <th class="font-semibold">Dòng xe tiêu biểu</th>
                <th class="font-semibold">Giá niêm yết</th>
                <th class="font-semibold">Giá ưu đãi</th>
                <th class="font-semibold text-right">Thao tác</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100 text-slate-700">
              <tr class="hover:bg-slate-50">
                <td class="font-semibold text-brand-primary">Thuê xe 4 chỗ tự lái</td>
                <td>Vios 2021 AT, Cerato 2020 AT, Mazda 3, Elantra 2020 AT</td>
                <td class="line-through text-slate-400">850.000₫/ngày</td>
                <td class="font-bold text-brand-sale">Từ 650.000₫/ngày</td>
                <td class="text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe 4 chỗ tự lái')" class="inline-block px-3 py-1 rounded bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition">Đặt xe</a></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="font-semibold text-brand-primary">Thuê xe 5 chỗ tự lái</td>
                <td>Peugeot 3008, Mazda CX-5 2021, CX-3 2023, Kia Sonet 2023</td>
                <td class="line-through text-slate-400">1.050.000₫/ngày</td>
                <td class="font-bold text-brand-sale">Từ 800.000₫/ngày</td>
                <td class="text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe 5 chỗ tự lái')" class="inline-block px-3 py-1 rounded bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition">Đặt xe</a></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="font-semibold text-brand-primary">Thuê xe 7 chỗ tự lái</td>
                <td>Xpander 2022 AT, Sedona 2019, Kia Sorento 2021, Carnival 2022</td>
                <td class="line-through text-slate-400">1.200.000₫/ngày</td>
                <td class="font-bold text-brand-sale">Từ 900.000₫/ngày</td>
                <td class="text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe 7 chỗ tự lái')" class="inline-block px-3 py-1 rounded bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition">Đặt xe</a></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="font-semibold text-brand-primary">Thuê xe điện VinFast</td>
                <td>VinFast VF5, VinFast VF6, VinFast VF7, VF8</td>
                <td class="line-through text-slate-400">900.000₫/ngày</td>
                <td class="font-bold text-brand-sale">Từ 700.000₫/ngày</td>
                <td class="text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe điện VinFast')" class="inline-block px-3 py-1 rounded bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition">Đặt xe</a></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="font-semibold text-brand-primary">Thuê xe có tài xế</td>
                <td>Xe 4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ &amp; Limousine cao cấp</td>
                <td class="line-through text-slate-400">1.300.000₫/ngày</td>
                <td class="font-bold text-brand-sale">Từ 1.000.000₫/ngày</td>
                <td class="text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe có tài xế')" class="inline-block px-3 py-1 rounded bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition">Báo giá</a></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="font-semibold text-brand-primary">Đưa đón sân bay &amp; Tuyến điểm</td>
                <td>Sân bay Đà Nẵng, Hội An, Bà Nà Hills, Huế – Lăng Cô</td>
                <td class="line-through text-slate-400">350.000₫/chiều</td>
                <td class="font-bold text-brand-sale">Từ 200.000₫/chiều</td>
                <td class="text-right"><a href="#form-bao-gia" onclick="prefillService('Đưa đón sân bay / Tuyến điểm')" class="inline-block px-3 py-1 rounded bg-brand-light text-brand-primary hover:bg-brand-primary hover:text-white text-xs font-semibold transition">Đặt lịch</a></td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="px-4 py-2.5 bg-slate-50 border-t border-slate-200 text-[11.5px] text-slate-500">
          * Giá thuê có thể thay đổi nhẹ vào dịp Lễ/Tết. Thuê từ 3 ngày trở lên hoặc thuê theo tháng có chiết khấu hấp dẫn. Liên hệ trực tiếp <strong>0989.817.007</strong> để nhận giá tốt nhất.
        </div>
      </div>
    </section>

    <!-- ============================================================
         FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ
         ============================================================ -->
    <section id="form-bao-gia" class="nk-container py-6">
      <div class="bg-gradient-to-br from-brand-primary to-brand-dark rounded-xl p-5 sm:p-8 text-white shadow-md">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <!-- Cột trái: Thông tin tư vấn -->
          <div class="lg:col-span-5 space-y-3">
            <p class="text-xs font-bold uppercase tracking-wider text-amber-300">Tư vấn &amp; Giữ xe miễn phí</p>
            <h2 class="text-xl sm:text-2xl font-extrabold leading-tight">
              Gửi Yêu Cầu Báo Giá Thuê Xe Nhanh
            </h2>
            <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
              Để lại thông tin dòng xe và lịch trình dự kiến, đội ngũ <strong>Ngọc Khôi Travel Car</strong> sẽ gọi lại báo giá chính xác chỉ trong 5 phút.
            </p>
            <div class="pt-2 space-y-2 text-xs sm:text-sm">
              <div class="flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0"><i class="fa-solid fa-phone text-amber-300 text-xs"></i></span>
                <span>Hotline / Zalo: <strong class="text-white">0989.817.007</strong></span>
              </div>
              <div class="flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0"><i class="fa-solid fa-location-dot text-amber-300 text-xs"></i></span>
                <span>24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng</span>
              </div>
              <div class="flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-full bg-white/15 flex items-center justify-center shrink-0"><i class="fa-solid fa-globe text-amber-300 text-xs"></i></span>
                <span>ngockhoitravelcar.com</span>
              </div>
            </div>
          </div>

          <!-- Cột phải: Form báo giá -->
          <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-6 shadow-lg">
            <form id="quote-form" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="q-phone" type="tel" required placeholder="VD: 0989.xxx.xxx" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại xe / Dịch vụ cần thuê</label>
                  <select id="q-service" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                    <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7, VF8...)</option>
                    <option value="Thuê xe có tài xế">Thuê xe có tài xế (4, 7, 16, 29 chỗ, Limousine)</option>
                    <option value="Đưa đón sân bay / Tuyến điểm">Đưa đón sân bay / Hội An / Bà Nà Hills / Huế</option>
                    <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Sự kiện / Theo tháng</option>
                  </select>
                </div>
                <div>
                  <label for="q-date" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến nhận xe</label>
                  <input id="q-date" type="date" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div>
                <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Yêu cầu thêm (điểm giao xe, số ngày thuê, lịch trình...)</label>
                <textarea id="q-note" rows="2" placeholder="VD: Giao xe tại Sân bay Đà Nẵng lúc 9h sáng, thuê 3 ngày..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
              </div>

              <div class="flex flex-wrap items-center gap-3 pt-1">
                <button type="submit" class="flex-1 sm:flex-none px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold shadow transition">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                </button>
                <a href="https://zalo.me/0989817007" target="_blank" rel="noopener noreferrer" class="flex-1 sm:flex-none text-center px-5 py-2.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs sm:text-sm font-semibold transition">
                  Chat Zalo ngay
                </a>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KINH NGHIỆM)
         ============================================================ -->
    <section id="tin-tuc" class="nk-container py-6">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Kinh nghiệm thuê xe</h2>
        <span class="text-xs font-semibold text-brand-primary">Cẩm nang Đà Nẵng</span>
      </div>
      <div id="articles-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ============================================================
         GOOGLE MAPS & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
         ============================================================ -->
    <section id="lien-he" class="nk-container py-6">
      <div class="flatsome-section-title">
        <h2>Bản đồ chỉ đường &amp; Fanpage Ngọc Khôi Travel</h2>
        <a href="https://www.facebook.com/ngockhoitravel/" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
          Xem Fanpage <i class="fa-solid fa-arrow-up-right-from-square ml-1"></i>
        </a>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Cột trái: Google Map địa chỉ 24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng -->
        <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-bold text-brand-primary">Bản đồ Ngọc Khôi Travel Car</h3>
              <p class="text-xs text-slate-600">24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng</p>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=24b+Ph%E1%BA%A1m+C%E1%BB%B1+L%C6%B0%E1%BB%A3ng,+S%C6%A1n+Tr%C3%A0,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="px-3 py-1.5 rounded-lg bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark transition"
            >
              <i class="fa-solid fa-diamond-turn-right mr-1"></i>Chỉ đường
            </a>
          </div>
          <div class="w-full h-[320px] sm:h-[360px] bg-slate-100">
            <iframe
              title="Bản đồ Ngọc Khôi Travel Car - 24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng"
              src="https://maps.google.com/maps?q=24b%20Ph%E1%BA%A1m%20C%E1%BB%B1%20L%C6%B0%E1%BB%A3ng,%20S%C6%A1n%20Tr%C3%A0,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Cột phải: Fanpage Facebook chính thức -->
        <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
              <div>
                <h3 class="text-sm font-bold text-brand-primary">Fanpage Ngọc Khôi Travel</h3>
                <p class="text-[11px] text-slate-500">facebook.com/ngockhoitravel</p>
              </div>
            </div>
            <a
              href="https://www.facebook.com/ngockhoitravel/"
              target="_blank"
              rel="noopener noreferrer"
              class="px-3 py-1.5 rounded-lg bg-[#1877F2] text-white text-xs font-semibold hover:bg-blue-700 transition"
            >
              Theo dõi
            </a>
          </div>

          <div class="flex-1 p-3 flex flex-col items-center justify-between bg-slate-50/40">
            <!-- Nhúng Facebook Page Plugin trực tiếp -->
            <div class="w-full overflow-hidden rounded-lg bg-white border border-slate-200 flex justify-center">
              <iframe
                title="Fanpage Ngọc Khôi Travel Car"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fngockhoitravel%2F&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                width="100%"
                height="300"
                style="border:none; overflow:hidden; max-width:500px;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>

            <!-- Liên kết dự phòng gọn gàng -->
            <div class="w-full mt-2.5 flex items-center justify-between text-xs text-slate-600 px-1">
              <span>Cập nhật xe mới &amp; ưu đãi hàng ngày</span>
              <a href="https://www.facebook.com/ngockhoitravel/" target="_blank" rel="noopener noreferrer" class="font-bold text-[#1877F2] hover:underline">
                Nhắn tin Fanpage →
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ============================================================
       FOOTER CHUẨN FLATSOME (GỌN GÀNG, CHUYÊN NGHIỆP)
       ============================================================ -->
  <footer class="bg-[#07284A] text-blue-100 mt-6">
    <div class="nk-container py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 sm:gap-8 text-xs sm:text-sm">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej&sz=w300"
              alt="Logo Ngọc Khôi Travel Car"
              onerror="handleImgError(this, '1sc6LZZEL1qhhHfKgyffnL8Iqn8HXiQej', 'NK')"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            />
            <div>
              <h4 class="font-extrabold text-white uppercase text-sm">Ngọc Khôi Travel Car</h4>
              <p class="text-[11px] text-amber-300">ngockhoitravelcar.com</p>
            </div>
          </div>
          <p class="text-xs text-blue-100/80 leading-relaxed">
            Dịch vụ cho thuê xe tự lái, xe điện VinFast, xe du lịch có tài xế 4 – 29 chỗ và Limousine uy tín hàng đầu tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 text-xs">
            <li><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 mr-2"></i>Hotline / Zalo: <a href="tel:0989817007" class="font-bold text-white hover:text-amber-300">0989.817.007</a></li>
            <li><i class="fa-brands fa-facebook text-amber-400 mr-2"></i><a href="https://www.facebook.com/ngockhoitravel/" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300">facebook.com/ngockhoitravel</a></li>
          </ul>
        </div>

        <!-- Cột 2: Thuê xe tự lái -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Thuê xe tự lái</h4>
          <ul class="space-y-2 text-xs text-blue-100/85">
            <li><a href="#thue-xe-4-cho" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#thue-xe-5-cho" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#thue-xe-7-cho" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#thue-xe-dien" class="hover:text-amber-300 transition">Thuê xe điện VinFast VF5, VF6, VF7</a></li>
            <li><a href="#loc-hop-so" class="hover:text-amber-300 transition">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 3: Xe có tài & Tuyến điểm -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Xe có tài &amp; Tuyến điểm</h4>
          <ul class="space-y-2 text-xs text-blue-100/85">
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe 4 – 7 – 16 – 29 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe Limousine cao cấp</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đi Hội An – Bà Nà Hills – Huế</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Xe cưới hỏi / Thuê xe theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Hỗ trợ khách hàng</h4>
          <ul class="space-y-2 text-xs text-blue-100/85">
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thuê xe Đà Nẵng</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Yêu cầu báo giá trực tuyến</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Thủ tục thuê xe tự lái</a></li>
            <li><a href="#lien-he" class="hover:text-amber-300 transition">Bản đồ chỉ đường văn phòng</a></li>
          </ul>
        </div>
      </div>
    </div>

    <div class="bg-[#051d36] py-3.5 text-center text-[11px] sm:text-xs text-blue-200/75 px-3">
      © 2026 <strong>Ngọc Khôi Travel Car</strong> (ngockhoitravelcar.com) • 24b Phạm Cự Lượng, Sơn Trà, Đà Nẵng • Hotline: 0989.817.007.
    </div>
  </footer>

  <!-- ============================================================
       CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       Tương thích gọn đẹp trên cả máy tính và điện thoại
       ============================================================ -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-50 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0989817007"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0989.817.007"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/ngockhoitravel/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Ngọc Khôi Travel"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#125FCC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all"
    >
      <i class="fa-brands fa-facebook-f w-6 h-6 rounded-full bg-white/20 flex items-center justify-center text-xs shrink-0"></i>
      <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0989817007"
      aria-label="Gọi Hotline 0989.817.007"
      class="floating-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentDark text-white rounded-full shadow-xl p-2.5 sm:px-4 sm:py-2.5 transition-all"
    >
      <i class="fa-solid fa-phone-volume w-6 h-6 rounded-full bg-white/20 flex items-center justify-center text-xs shrink-0"></i>
      <span class="hidden sm:inline text-xs font-extrabold tracking-wide pr-0.5">0989.817.007</span>
    </a>
  </div>

  <!-- ============================================================
       MODAL CHI TIẾT XE / ĐẶT NHANH (FLATSOME QUICK VIEW)
       ============================================================ -->
  <div id="product-modal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[92vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="product-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ============================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
       ============================================================ -->
  <div id="article-modal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" onclick="closeArticleModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="article-modal-body" class="p-5 sm:p-7"></div>
    </div>
  </div>

  <!-- ============================================================
       NGĂN KÉO GIỎ HÀNG / DANH SÁCH XE ĐÃ CHỌN (FLATSOME CART DRAWER)
       ============================================================ -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[75] hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[88%] max-w-[380px] bg-white z-[85] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-primary text-white">
      <h3 class="text-sm font-bold uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Danh sách xe đã chọn</h3>
      <button id="cart-close-btn" type="button" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-600">Tạm tính (1 ngày/chuyến):</span>
        <span id="cart-total-price" class="font-extrabold text-brand-sale text-base">0₫</span>
      </div>
      <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold shadow transition">
        Gửi yêu cầu đặt xe ngay
      </button>
    </div>
  </aside>

  <!-- ============================================================
       THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
       ============================================================ -->
  <div id="toast-container" class="fixed top-4 right-4 z-[100] space-y-2 max-w-[90vw]"></div>

  <!-- ============================================================
       JAVASCRIPT: DỮ LIỆU XE, RENDER FLATSOME, BANNER 3S, TÌM KIẾM, GIỎ HÀNG
       ============================================================ -->
  <script>
    /**
     * Hàm chuyển đổi Google Drive File ID sang URL ảnh trực tiếp ổn định
     */
    function driveImgUrl(fileId) {
      return `https://drive.google.com/thumbnail?id=${fileId}&sz=w900`;
    }

    /**
     * Xử lý fallback nhiều tầng nếu ảnh Google Drive không phản hồi
     */
    function handleImgError(imgEl, fileId, labelText) {
      try {
        const step = Number(imgEl.dataset.errStep || 0);
        if (step === 0 && fileId) {
          imgEl.dataset.errStep = '1';
          imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}=w900`;
        } else if (step === 1) {
          imgEl.dataset.errStep = '2';
          const safeText = encodeURIComponent(labelText || 'Ngoc Khoi Travel Car');
          imgEl.src = `https://placehold.co/600x420/0B3C6D/ffffff?text=${safeText}`;
        }
      } catch (e) {
        // Bỏ qua lỗi dự phòng
      }
    }

    /**
     * Định dạng tiền tệ chuẩn VNĐ kiểu Flatsome
     */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + '₫';
    }

    /**
     * DANH SÁCH TOÀN BỘ SẢN PHẨM & DỊCH VỤ (CHÍNH XÁC THEO YÊU CẦU & ẢNH DRIVE)
     */
    const PRODUCTS = [
      // === 1. THUÊ XE 4 CHỖ TỰ LÁI ===
      {
        id: 'xe-vios-2021',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE VIOS 2021 AT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        originalPrice: 800000,
        salePrice: 680000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: true,
        specs: '4 chỗ • Số tự động (có bản số sàn) • Tiết kiệm nhiên liệu • Giao xe tận nơi Đà Nẵng'
      },
      {
        id: 'xe-cerato-2020',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE KIA CERATO 2020 AT',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        originalPrice: 900000,
        salePrice: 750000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '4 chỗ • Số tự động • Sedan hạng C rộng rãi • Màn hình giải trí & Camera lùi'
      },
      {
        id: 'xe-mazda3-2019',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE MAZDA 3 2019',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        originalPrice: 900000,
        salePrice: 780000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '4 chỗ • Số tự động • Thiết kế KODO sang trọng • Vận hành êm ái'
      },
      {
        id: 'xe-elantra-2020',
        category: '4cho',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE ELANTRA 2020 AT',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        originalPrice: 880000,
        salePrice: 750000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: true,
        specs: '4 chỗ • Số tự động (hỗ trợ bản MT) • Nội thất da cao cấp • Điều hòa mát sâu'
      },

      // === 2. THUÊ XE 5 CHỖ TỰ LÁI ===
      {
        id: 'xe-peugeot-3008',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE PEUGEOT 3008 2020',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        originalPrice: 1200000,
        salePrice: 990000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '5 chỗ gầm cao • Số tự động • SUV Châu Âu đẳng cấp • Cửa sổ trời toàn cảnh'
      },
      {
        id: 'xe-cx5-2021',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE CX5 2021',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        originalPrice: 1150000,
        salePrice: 950000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '5 chỗ gầm cao • Số tự động • Mazda CX-5 đời mới • Phù hợp gia đình đi đèo Hải Vân, Bà Nà'
      },
      {
        id: 'xe-cx3-2023',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE MAZDA CX-3 2023',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        originalPrice: 950000,
        salePrice: 820000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '5 chỗ CUV • Số tự động • Đời 2023 cực mới • Linh hoạt di chuyển phố & du lịch'
      },
      {
        id: 'xe-sonet-2023',
        category: '5cho',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE KIA SONET 2023',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        originalPrice: 900000,
        salePrice: 780000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '5 chỗ SUV đô thị • Số tự động • Gầm cao thoáng đãng • Tiết kiệm nhiên liệu'
      },

      // === 3. THUÊ XE 7 CHỖ TỰ LÁI ===
      {
        id: 'xe-sedona-2019',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE SEDONA 2019',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        originalPrice: 1450000,
        salePrice: 1200000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '7 chỗ MPV cỡ lớn • Số tự động • Cửa lùa điện tiện lợi • Cốp hành lý cực rộng'
      },
      {
        id: 'xe-xpander-2022',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE XPANDER 2022 AT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        originalPrice: 1050000,
        salePrice: 890000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: true,
        specs: '7 chỗ gia đình • Số tự động (có hỗ trợ bản số sàn MT) • Gầm cao tiết kiệm xăng'
      },
      {
        id: 'xe-carnival-2022',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE CARNIVAL 2022',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        originalPrice: 2100000,
        salePrice: 1750000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '7 chỗ hạng thương gia • Số tự động • Nội thất sang trọng • Lý tưởng đón khách VIP & gia đình'
      },
      {
        id: 'xe-sorento-2021',
        category: '7cho',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE KIA SORENTO 2021',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        originalPrice: 1400000,
        salePrice: 1180000,
        unit: '/ngày',
        transmission: 'AT',
        mtAvailable: false,
        specs: '7 chỗ SUV hiện đại • Số tự động • Động cơ mạnh mẽ • Đầy đủ tính năng an toàn'
      },

      // === 4. THUÊ XE ĐIỆN (VINFAST VF5, VF6, VF7, VF8...) ===
      {
        id: 'xe-vf5',
        category: 'xedien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF5',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        originalPrice: 800000,
        salePrice: 680000,
        unit: '/ngày',
        transmission: 'EV',
        mtAvailable: false,
        specs: 'Xe điện 5 chỗ thông minh • Vận hành êm ái không tiếng ồn • Siêu tiết kiệm chi phí di chuyển'
      },
      {
        id: 'xe-vf6',
        category: 'xedien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF6',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        originalPrice: 1050000,
        salePrice: 880000,
        unit: '/ngày',
        transmission: 'EV',
        mtAvailable: false,
        specs: 'Xe điện SUV hạng B • Thiết kế Ý hiện đại • Màn hình trung tâm lớn, hỗ trợ lái thông minh'
      },
      {
        id: 'xe-vf7',
        category: 'xedien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF7',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        originalPrice: 1350000,
        salePrice: 1150000,
        unit: '/ngày',
        transmission: 'EV',
        mtAvailable: false,
        specs: 'Xe điện SUV hạng C thể thao • Tăng tốc ấn tượng • Nội thất rộng rãi sang trọng (có hỗ trợ VF8)'
      },

      // === 5. THUÊ XE CÓ TÀI XẾ ===
      {
        id: 'cotai-4cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 4 chỗ có tài',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        originalPrice: 1200000,
        salePrice: 1000000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Xe Sedan 4 chỗ đời mới kèm tài xế chuyên nghiệp, lịch sự, am hiểu đường phố Đà Nẵng'
      },
      {
        id: 'cotai-7cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 7 chỗ có tài',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        originalPrice: 1450000,
        salePrice: 1200000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Xe 7 chỗ rộng rãi kèm tài xế kinh nghiệm • Phù hợp gia đình du lịch Đà Nẵng – Hội An – Huế'
      },
      {
        id: 'cotai-16cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 16 chỗ',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        originalPrice: 1900000,
        salePrice: 1600000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Ford Transit / Hyundai Solati 16 chỗ đời mới • Ghế ngả êm ái • Đón đoàn du lịch, công tác'
      },
      {
        id: 'cotai-29cho',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 29 chỗ',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        originalPrice: 3200000,
        salePrice: 2700000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Xe 29 chỗ bầu hơi êm ái • Điều hòa mát lạnh, âm thanh karaoke • Phục vụ tour đoàn, sự kiện'
      },
      {
        id: 'cotai-limousine',
        category: 'cotai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe Limousine cao cấp',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        originalPrice: 3500000,
        salePrice: 2950000,
        unit: '/ngày',
        transmission: 'DRIVER',
        specs: 'Limousine 9 – 11 chỗ hạng thương gia • Ghế massage, WiFi, TV LED • Trải nghiệm chuẩn 5 sao'
      },

      // === 6. DỊCH VỤ & TUYẾN ĐIỂM ===
      {
        id: 'dv-sanbay',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Đưa đón sân bay Đà Nẵng',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        originalPrice: 280000,
        salePrice: 200000,
        unit: '/chiều',
        transmission: 'SERVICE',
        specs: 'Đưa đón sân bay Quốc tế Đà Nẵng 24/7 • Đón đúng giờ, không chờ đợi • Trọn gói không phát sinh'
      },
      {
        id: 'dv-hoian',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        originalPrice: 450000,
        salePrice: 350000,
        unit: '/chiều',
        transmission: 'SERVICE',
        specs: 'Xe riêng đưa đón Đà Nẵng ⇄ Phố cổ Hội An / Cảng Cửa Đại đi Cù Lao Chàm • Giá khứ hồi siêu ưu đãi'
      },
      {
        id: 'dv-bana',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        originalPrice: 750000,
        salePrice: 600000,
        unit: '/2 chiều',
        transmission: 'SERVICE',
        specs: 'Xe đưa đón 2 chiều tận cổng Bà Nà Hills hoặc Công viên Suối Khoáng Nóng Núi Thần Tài • Đón trả tận khách sạn'
      },
      {
        id: 'dv-hue',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Huế – Lăng Cô',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        originalPrice: 1450000,
        salePrice: 1200000,
        unit: '/chuyến',
        transmission: 'SERVICE',
        specs: 'Hành trình Đà Nẵng – Đèo Hải Vân – Vịnh Lăng Cô – Cố đô Huế • Dừng check-in thoải mái theo yêu cầu'
      },
      {
        id: 'dv-cuoihoi',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        originalPrice: 1800000,
        salePrice: 1500000,
        unit: '/ca',
        transmission: 'SERVICE',
        specs: 'Xe hoa cưới đời mới sang trọng & đoàn xe 7 – 16 – 29 chỗ đón họ • Hỗ trợ trang trí hoa tươi theo yêu cầu'
      },
      {
        id: 'dv-theothang',
        category: 'dichvu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe theo tháng',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        originalPrice: 16000000,
        salePrice: 13500000,
        unit: '/tháng',
        transmission: 'SERVICE',
        specs: 'Hợp đồng thuê xe dài hạn cho cá nhân, chuyên gia & doanh nghiệp tại Đà Nẵng • Xuất hóa đơn VAT đầy đủ'
      }
    ];

    /**
     * DANH SÁCH BÀI VIẾT TRANG CHỦ
     */
    const ARTICLES = [
      {
        id: 'art-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng giá tốt, thủ tục nhanh gọn',
        date: '15/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Hướng dẫn chọn dòng xe phù hợp lịch trình gia đình và các lưu ý kiểm tra xe trước khi nhận.',
        content: `
          <p class="mb-3">Thuê xe tự lái tại Đà Nẵng giúp bạn hoàn toàn chủ động thời gian khám phá bán đảo Sơn Trà, Hội An, Bà Nà Hills hay đèo Hải Vân. Để có chuyến đi trọn vẹn, bạn nên đặt xe sớm từ 2–3 ngày trước chuyến đi.</p>
          <p class="mb-3"><strong>Giấy tờ cần chuẩn bị:</strong> CCCD gắn chip (hoặc Hộ chiếu) và Giấy phép lái xe hạng B1/B2 hợp lệ. Tại Ngọc Khôi Travel Car, thủ tục bàn giao xe chỉ mất 5–10 phút và hỗ trợ giao xe tận sân bay hoặc khách sạn.</p>
          <p>Đừng quên kiểm tra lốp, tình trạng ngoại thất và mức nhiên liệu cùng nhân viên giao xe để yên tâm tuyệt đối suốt hành trình.</p>
        `
      },
      {
        id: 'art-2',
        title: 'So sánh VinFast VF5, VF6 và VF7 khi thuê xe điện du lịch Đà Nẵng',
        date: '10/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Nên chọn VF5 gọn gàng, VF6 hiện đại hay VF7 mạnh mẽ? Xem ngay tư vấn chi tiết từ Ngọc Khôi Travel Car.',
        content: `
          <p class="mb-3">Hệ thống trạm sạc VinFast phủ dày đặc khắp Đà Nẵng – Hội An – Huế giúp việc thuê xe điện tự lái trở nên cực kỳ thuận tiện và tiết kiệm chi phí.</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>VinFast VF5:</strong> Nhỏ gọn, dễ xoay trở nội đô, chi phí thuê tiết kiệm nhất cho cặp đôi hoặc nhóm 3–4 người.</li>
            <li><strong>VinFast VF6:</strong> Cân bằng hoàn hảo giữa không gian rộng rãi, công nghệ thông minh và cảm giác lái mượt mà.</li>
            <li><strong>VinFast VF7:</strong> Thiết kế thể thao mạnh mẽ, khoang cabin rộng rãi lý tưởng cho hành trình dài đi Huế hoặc đèo Hải Vân.</li>
          </ul>
          <p>Liên hệ <strong>0989.817.007</strong> để giữ xe điện VinFast đời mới với giá ưu đãi nhất.</p>
        `
      },
      {
        id: 'art-3',
        title: 'Gợi ý lịch trình thuê xe đi Bà Nà Hills – Hội An – Huế 3 ngày 2 đêm',
        date: '04/12/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Lịch trình tối ưu cung đường và thời gian giúp gia đình đi được nhiều điểm đẹp nhất Miền Trung.',
        content: `
          <p class="mb-3"><strong>Ngày 1:</strong> Đón sân bay Đà Nẵng → Nhận phòng khách sạn → Chiều tham quan Ngũ Hành Sơn và dạo phố cổ Hội An lung linh đèn lồng về đêm.</p>
          <p class="mb-3"><strong>Ngày 2:</strong> Khởi hành sớm đi Bà Nà Hills (check-in Cầu Vàng, Làng Pháp) → Chiều về tắm biển Mỹ Khê và thưởng thức hải sản Sơn Trà.</p>
          <p><strong>Ngày 3:</strong> Chinh phục Đèo Hải Vân – Vịnh Lăng Cô – Đại Nội Huế hoặc tham quan Bán đảo Sơn Trà – Chùa Linh Ứng trước khi ra sân bay.</p>
        `
      },
      {
        id: 'art-4',
        title: 'Dịch vụ thuê xe có tài xế & Limousine cao cấp đón đoàn tại Đà Nẵng',
        date: '28/11/2026',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        excerpt: 'Giải pháp di chuyển an toàn, sang trọng cho gia đình có người lớn tuổi, trẻ nhỏ và đoàn doanh nghiệp.',
        content: `
          <p class="mb-3">Nếu bạn muốn tận hưởng trọn vẹn kỳ nghỉ mà không phải lo lắng về đường xá hay bãi đỗ xe, dịch vụ <strong>thuê xe có tài xế</strong> của Ngọc Khôi Travel Car là lựa chọn lý tưởng.</p>
          <p class="mb-3">Chúng tôi sở hữu đầy đủ đội xe từ 4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ đến Limousine hạng sang. Đội ngũ tài xế địa phương vui vẻ, lái xe an toàn và luôn sẵn sàng gợi ý quán ăn ngon, điểm check-in đẹp tại Đà Nẵng.</p>
          <p>Gọi ngay <strong>0989.817.007</strong> để nhận báo giá trọn gói không phát sinh.</p>
        `
      }
    ];

    let cart = [];
    let currentTransFilter = 'ALL';

    /**
     * Tính phần trăm giảm giá chuẩn Flatsome
     */
    function calcDiscountPercent(orig, sale) {
      if (!orig || orig <= sale) return 0;
      return Math.round(((orig - sale) / orig) * 100);
    }

    /**
     * Render 1 thẻ sản phẩm chuẩn theme Flatsome:
     * - Badge % giảm giá ở góc trái bên trên
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không thiếu chữ
     * - Giá niêm yết gạch ngang + giá ưu đãi nổi bật
     */
    function createProductCardHTML(item) {
      const discount = calcDiscountPercent(item.originalPrice, item.salePrice);
      const badgeHtml = discount > 0
        ? `<span class="flatsome-sale-badge">-${discount}%</span>`
        : '';

      return `
        <article id="card-${item.id}" class="product-card group">
          <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductModal('${item.id}')">
            ${badgeHtml}
            <img
              src="${driveImgUrl(item.driveId)}"
              alt="${item.name}"
              loading="lazy"
              onerror="handleImgError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')"
              class="w-full h-full object-cover object-center group-hover:scale-105 transition-transform duration-300"
            />
          </div>

          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[10px] uppercase tracking-wide text-slate-400 font-medium mb-0.5 truncate">${item.categoryLabel}</p>
              <h3
                onclick="openProductModal('${item.id}')"
                class="flatsome-product-title cursor-pointer mb-1.5"
              >
                ${item.name}
              </h3>
            </div>

            <div class="pt-1 border-t border-slate-100">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                <span class="text-[11px] text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                <span class="text-[13px] sm:text-sm font-bold text-brand-sale">${formatVND(item.salePrice)}<span class="text-[10px] font-medium text-slate-500">${item.unit}</span></span>
              </div>

              <div class="grid grid-cols-2 gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="py-1.5 px-2 rounded bg-brand-light hover:bg-brand-primary text-brand-primary hover:text-white text-[11px] font-semibold transition text-center"
                >
                  <i class="fa-solid fa-cart-plus mr-0.5"></i> Chọn xe
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${item.id}')"
                  class="py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center"
                >
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * Render toàn bộ các danh mục sản phẩm trên trang chủ
     */
    function renderAllCategories() {
      const filterFn = (item) => {
        if (currentTransFilter === 'ALL') return true;
        if (currentTransFilter === 'AT') return item.transmission === 'AT';
        if (currentTransFilter === 'MT') return item.mtAvailable === true;
        if (currentTransFilter === 'EV') return item.transmission === 'EV';
        return true;
      };

      const selfDriveMap = [
        { key: '4cho', gridId: 'grid-4cho', secId: 'thue-xe-4-cho' },
        { key: '5cho', gridId: 'grid-5cho', secId: 'thue-xe-5-cho' },
        { key: '7cho', gridId: 'grid-7cho', secId: 'thue-xe-7-cho' },
        { key: 'xedien', gridId: 'grid-xedien', secId: 'thue-xe-dien' }
      ];

      selfDriveMap.forEach(({ key, gridId, secId }) => {
        const items = PRODUCTS.filter(p => p.category === key && filterFn(p));
        const grid = document.getElementById(gridId);
        const sec = document.getElementById(secId);
        if (!grid || !sec) return;
        if (items.length === 0) {
          sec.classList.add('hidden');
        } else {
          sec.classList.remove('hidden');
          grid.innerHTML = items.map(createProductCardHTML).join('');
        }
      });

      // Các danh mục có tài & dịch vụ luôn hiển thị đầy đủ
      const cotaiGrid = document.getElementById('grid-cotai');
      if (cotaiGrid) {
        cotaiGrid.innerHTML = PRODUCTS.filter(p => p.category === 'cotai').map(createProductCardHTML).join('');
      }
      const dvGrid = document.getElementById('grid-dichvu');
      if (dvGrid) {
        dvGrid.innerHTML = PRODUCTS.filter(p => p.category === 'dichvu').map(createProductCardHTML).join('');
      }
    }

    /**
     * Lọc theo loại hộp số (Số sàn / Số tự động / Xe điện)
     */
    function setTransmissionFilter(mode) {
      currentTransFilter = mode;
      document.querySelectorAll('.trans-btn').forEach(btn => {
        const isActive = btn.dataset.transBtn === mode;
        btn.className = isActive
          ? 'trans-btn px-3 py-1 rounded-full text-xs font-semibold bg-brand-primary text-white transition'
          : 'trans-btn px-3 py-1 rounded-full text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-brand-light transition';
      });
      renderAllCategories();
    }

    /**
     * Làm nổi bật thẻ xe khi người dùng chọn từ menu con
     */
    function highlightProduct(productId) {
      setTimeout(() => {
        const el = document.getElementById('card-' + productId);
        if (el) {
          el.scrollIntoView({ behavior: 'smooth', block: 'center' });
          el.classList.add('ring-2', 'ring-brand-accent');
          setTimeout(() => el.classList.remove('ring-2', 'ring-brand-accent'), 1800);
        }
      }, 120);
    }

    /**
     * Render danh mục bài viết trang chủ
     */
    function renderArticles() {
      const container = document.getElementById('articles-grid');
      if (!container) return;
      container.innerHTML = ARTICLES.map(art => `
        <article onclick="openArticleModal('${art.id}')" class="bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
            <img
              src="${driveImgUrl(art.driveId)}"
              alt="${art.title}"
              loading="lazy"
              onerror="handleImgError(this, '${art.driveId}', 'TIN TUC')"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-3 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[10px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</p>
              <h3 class="text-xs sm:text-[13px] font-bold text-slate-800 leading-snug mb-1.5 hover:text-brand-primary">${art.title}</h3>
              <p class="hidden sm:block text-[11.5px] text-slate-500 leading-relaxed">${art.excerpt}</p>
            </div>
            <span class="inline-block mt-2 text-[11px] font-semibold text-brand-primary">Đọc tiếp →</span>
          </div>
        </article>
      `).join('');
    }

    /**
     * Modal đọc chi tiết bài viết
     */
    function openArticleModal(articleId) {
      const art = ARTICLES.find(a => a.id === articleId);
      if (!art) return;
      const body = document.getElementById('article-modal-body');
      body.innerHTML = `
        <p class="text-xs text-brand-accent font-semibold mb-1">${art.date} • Ngọc Khôi Travel Car</p>
        <h3 class="text-base sm:text-xl font-extrabold text-brand-primary mb-3">${art.title}</h3>
        <div class="aspect-[16/9] rounded-lg overflow-hidden bg-slate-100 mb-4">
          <img src="${driveImgUrl(art.driveId)}" alt="${art.title}" onerror="handleImgError(this, '${art.driveId}', 'TIN TUC')" class="w-full h-full object-cover" />
        </div>
        <div class="text-xs sm:text-sm text-slate-700 leading-relaxed">${art.content}</div>
        <div class="mt-5 pt-4 border-t border-slate-200 flex flex-wrap gap-2 justify-end">
          <a href="#form-bao-gia" onclick="closeArticleModal()" class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold hover:bg-brand-accentDark transition">Đặt xe ngay</a>
          <button type="button" onclick="closeArticleModal()" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold hover:bg-slate-200 transition">Đóng</button>
        </div>
      `;
      const modal = document.getElementById('article-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * Modal xem chi tiết sản phẩm (Quick View)
     */
    function openProductModal(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;
      const discount = calcDiscountPercent(item.originalPrice, item.salePrice);
      const body = document.getElementById('product-modal-body');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative aspect-[4/3] rounded-lg overflow-hidden bg-slate-100 border border-slate-200">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img src="${driveImgUrl(item.driveId)}" alt="${item.name}" onerror="handleImgError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-2.5">
            <p class="text-[11px] uppercase font-semibold text-brand-accent">${item.categoryLabel}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-brand-primary leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-lg font-extrabold text-brand-sale">${formatVND(item.salePrice)}<span class="text-xs font-medium text-slate-500">${item.unit}</span></span>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed bg-slate-50 p-2.5 rounded-lg border border-slate-100">
              ${item.specs}
            </p>
            <ul class="text-xs text-slate-600 space-y-1">
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Giao nhận tận nơi khu vực Đà Nẵng &amp; Sân bay</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe đời mới vệ sinh sạch sẽ, bảo hiểm đầy đủ</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ 24/7 qua Hotline: <strong>0989.817.007</strong></li>
            </ul>
            <div class="grid grid-cols-2 gap-2 pt-2">
              <button type="button" onclick="addToCart('${item.id}'); closeProductModal();" class="py-2.5 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs font-bold transition">
                <i class="fa-solid fa-cart-plus mr-1"></i>Thêm vào giỏ
              </button>
              <a href="#form-bao-gia" onclick="prefillService('${item.name.replace(/'/g, '')}'); closeProductModal();" class="py-2.5 px-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold text-center transition">
                Đặt xe ngay
              </a>
            </div>
          </div>
        </div>
      `;

      const modal = document.getElementById('product-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('product-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * Điền sẵn tên xe/dịch vụ vào form báo giá
     */
    function prefillService(serviceName) {
      const noteEl = document.getElementById('q-note');
      if (noteEl) {
        noteEl.value = `Tôi muốn nhận báo giá cho: ${serviceName}. `;
        noteEl.focus();
      }
    }

    /**
     * QUẢN LÝ GIỎ HÀNG / DANH SÁCH XE ĐÃ CHỌN
     */
    function addToCart(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ đặt xe.`);
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

      const badge = document.getElementById('cart-count-badge');
      if (badge) badge.textContent = totalCount;

      const totalEl = document.getElementById('cart-total-price');
      if (totalEl) totalEl.textContent = formatVND(totalPrice);

      const listEl = document.getElementById('cart-items-list');
      if (!listEl) return;

      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-slate-400">
            <i class="fa-solid fa-car-side text-3xl mb-2 opacity-50"></i>
            <p class="text-xs">Chưa có xe nào được chọn.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 bg-slate-50 border border-slate-200 rounded-lg items-center">
          <img src="${driveImgUrl(item.driveId)}" alt="${item.name}" onerror="handleImgError(this, '${item.driveId}', 'XE')" class="w-16 h-12 rounded object-cover shrink-0" />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-bold text-slate-800 truncate">${item.name}</p>
            <p class="text-xs font-semibold text-brand-sale">${formatVND(item.salePrice)}${item.unit}</p>
            <div class="flex items-center gap-2 mt-1">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-5 h-5 rounded bg-white border border-slate-300 text-xs flex items-center justify-center">-</button>
              <span class="text-xs font-bold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-5 h-5 rounded bg-white border border-slate-300 text-xs flex items-center justify-center">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 dòng xe hoặc dịch vụ trước.');
        return;
      }
      const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
      closeCartDrawer();
      prefillService(summary);
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã chuyển danh sách xe vào Form báo giá!');
    }

    /**
     * TÌM KIẾM TRỰC TIẾP TRÊN TOÀN BỘ XE & DỊCH VỤ
     */
    function performSearch(query) {
      const q = (query || '').trim().toLowerCase();
      const sec = document.getElementById('search-results-section');
      const grid = document.getElementById('search-results-grid');
      const title = document.getElementById('search-results-title');

      if (!q) {
        sec.classList.add('hidden');
        return;
      }

      const matches = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.specs.toLowerCase().includes(q)
      );

      sec.classList.remove('hidden');
      title.textContent = `Tìm thấy ${matches.length} kết quả cho "${query.trim()}"`;

      if (matches.length === 0) {
        grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-slate-600 py-4">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0989.817.007</strong> để được tư vấn trực tiếp.</p>`;
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }
      sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function clearSearch() {
      document.getElementById('search-results-section').classList.add('hidden');
      const dInput = document.getElementById('desktop-search-input');
      const mInput = document.getElementById('mobile-search-input');
      if (dInput) dInput.value = '';
      if (mInput) mInput.value = '';
    }

    /**
     * THÔNG BÁO TOAST GỌN GÀNG (THAY THẾ ALERT)
     */
    function showToast(message) {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      toast.className = 'bg-brand-primary text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-xl border-l-4 border-brand-accent flex items-center gap-2 transition-opacity duration-300';
      toast.innerHTML = `<i class="fa-solid fa-circle-check text-amber-300"></i><span>${message}</span>`;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        setTimeout(() => toast.remove(), 300);
      }, 3000);
    }

    /**
     * ĐIỀU KHIỂN MENU DI ĐỘNG
     */
    function openMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
      document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
      document.getElementById('mobile-drawer').classList.add('-translate-x-full');
    }

    function toggleMobileSub(id, btnEl) {
      const panel = document.getElementById(id);
      if (!panel) return;
      panel.classList.toggle('hidden');
      const icon = btnEl.querySelector('i');
      if (icon) icon.classList.toggle('rotate-180');
    }

    /**
     * BANNER TỰ TRƯỢT CHUYÊN NGHIỆP MỖI 3 GIÂY (3000ms)
     */
    function initHeroSlider() {
      const slides = document.querySelectorAll('#hero-slider .hero-slide');
      const dots = document.querySelectorAll('.banner-dot');
      let currentIndex = 0;
      let timer = null;

      function showSlide(index) {
        currentIndex = (index + slides.length) % slides.length;
        slides.forEach((slide, i) => {
          slide.classList.toggle('active', i === currentIndex);
        });
        dots.forEach((dot, i) => {
          if (i === currentIndex) {
            dot.classList.remove('w-2.5', 'md:w-3', 'bg-white/60');
            dot.classList.add('w-6', 'md:w-8', 'bg-brand-accent');
          } else {
            dot.classList.remove('w-6', 'md:w-8', 'bg-brand-accent');
            dot.classList.add('w-2.5', 'md:w-3', 'bg-white/60');
          }
        });
      }

      function startAutoSlide() {
        stopAutoSlide();
        timer = setInterval(() => showSlide(currentIndex + 1), 3000);
      }

      function stopAutoSlide() {
        if (timer) clearInterval(timer);
      }

      const prevBtn = document.getElementById('banner-prev');
      const nextBtn = document.getElementById('banner-next');
      if (prevBtn) prevBtn.addEventListener('click', () => { showSlide(currentIndex - 1); startAutoSlide(); });
      if (nextBtn) nextBtn.addEventListener('click', () => { showSlide(currentIndex + 1); startAutoSlide(); });

      dots.forEach((dot, i) => {
        dot.addEventListener('click', () => {
          showSlide(i);
          startAutoSlide();
        });
      });

      // Hỗ trợ vuốt cảm ứng trên điện thoại
      const sliderEl = document.getElementById('hero-slider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          showSlide(diff < 0 ? currentIndex + 1 : currentIndex - 1);
          startAutoSlide();
        }
      }, { passive: true });

      showSlide(0);
      startAutoSlide();
    }

    /**
     * KHỞI TẠO TOÀN BỘ ỨNG DỤNG
     */
    window.addEventListener('DOMContentLoaded', () => {
      renderAllCategories();
      renderArticles();
      updateCartUI();
      initHeroSlider();

      // Sự kiện Menu Mobile
      document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
      document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
      document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

      // Sự kiện Giỏ hàng
      document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
      document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
      document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);

      // Sự kiện Tìm kiếm
      document.getElementById('mobile-search-toggle').addEventListener('click', () => {
        const bar = document.getElementById('mobile-search-bar');
        bar.classList.toggle('hidden');
        if (!bar.classList.contains('hidden')) {
          document.getElementById('mobile-search-input').focus();
        }
      });

      document.getElementById('desktop-search-form').addEventListener('submit', (e) => {
        e.preventDefault();
        performSearch(document.getElementById('desktop-search-input').value);
      });

      document.getElementById('mobile-search-form').addEventListener('submit', (e) => {
        e.preventDefault();
        performSearch(document.getElementById('mobile-search-input').value);
      });

      // Đóng modal khi bấm nền ngoài
      document.getElementById('product-modal').addEventListener('click', (e) => {
        if (e.target.id === 'product-modal') closeProductModal();
      });
      document.getElementById('article-modal').addEventListener('click', (e) => {
        if (e.target.id === 'article-modal') closeArticleModal();
      });

      // Xử lý Form báo giá trang chủ
      document.getElementById('quote-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
          return;
        }
        showToast(`Cảm ơn ${name}! Ngọc Khôi Travel Car sẽ gọi số ${phone} báo giá ngay.`);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
