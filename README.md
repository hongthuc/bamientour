<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ba Miền Tour - Thuê Xe Tự Lái &amp; Du Lịch Đà Nẵng | bamientour.com</title>
  <meta name="description" content="Ba Miền Tour (bamientour.com) - Dịch vụ cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng uy tín. Hotline: 0905.446.255." />

  <!-- Favicon & Thumbnail chia sẻ liên kết (Open Graph / Zalo / Facebook) lấy trực tiếp từ Logo -->
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1FPcRgZTRNgGguRdD0siHimnVx41antG9&sz=w256" />
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Ba Miền Tour - bamientour.com" />
  <meta property="og:url" content="https://bamientour.com/" />
  <meta property="og:title" content="Ba Miền Tour - Thuê Xe Tự Lái &amp; Thuê Xe Du Lịch Uy Tín Đà Nẵng" />
  <meta property="og:description" content="Cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine cao cấp, đưa đón sân bay Đà Nẵng. 34 Dũng Sĩ Thanh Khê, Đà Nẵng. Hotline: 0905.446.255." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1FPcRgZTRNgGguRdD0siHimnVx41antG9&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1FPcRgZTRNgGguRdD0siHimnVx41antG9&sz=w1000" />

  <!-- Font Inter & Font Awesome Icons -->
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
              DEFAULT: '#0A4D8C', /* Xanh dương đậm đồng bộ logo du lịch Ba Miền */
              dark: '#073766',
              light: '#EAF2FA',
              accent: '#F07119',  /* Cam vàng nổi bật chuẩn nhận diện du lịch */
              accentDark: '#D45D0B',
              sale: '#D9381E',    /* Đỏ giá giảm chuẩn Flatsome */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* =====================================================================
       CẤU HÌNH CHUNG & CHỐNG TRÀN VIỀN (KHÔNG LỆCH PHẢI TRÊN MỌI MÀN HÌNH)
       ===================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #222222;
      background-color: #FFFFFF;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .bmt-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .bmt-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* =====================================================================
       BANNER SLIDER: MÁY TÍNH 1920x1000px | ĐIỆN THOẠI 300x250px
       ===================================================================== */
    .banner-outer {
      width: 100%;
      background: #F4F7FB;
      padding: 10px 0;
      overflow: hidden;
    }

    @media (min-width: 768px) {
      .banner-outer {
        padding: 0;
        background: #073766;
      }
    }

    .banner-slider-box {
      position: relative;
      overflow: hidden;
      margin: 0 auto;
      border-radius: 10px;
      /* Điện thoại: kích thước chuẩn 300 x 250 px, không tràn nếu màn hình siêu nhỏ */
      width: 300px;
      max-width: calc(100vw - 20px);
      height: 250px;
      background-color: #073766;
      box-shadow: 0 6px 20px rgba(7, 55, 102, 0.14);
    }

    @media (min-width: 768px) {
      .banner-slider-box {
        /* Máy tính: tỷ lệ chuẩn 1920 x 1000 px, rộng toàn khung 98% */
        width: 100%;
        max-width: 1920px;
        height: auto;
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
        border-radius: 0;
        box-shadow: none;
      }
    }

    .banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .banner-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }

    /* =====================================================================
       DROPDOWN MENU CHUẨN FLATSOME (MÁY TÍNH)
       ===================================================================== */
    .nav-item-dropdown {
      position: relative;
    }

    .nav-dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid #F07119;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.12);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .nav-item-dropdown:hover .nav-dropdown-menu,
    .nav-item-dropdown:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* =====================================================================
       TIÊU ĐỀ SECTION CHUẨN FLATSOME UX BUILDER
       ===================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      margin-bottom: 16px;
      gap: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      margin: 0;
      padding-bottom: 8px;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: #0A4D8C;
      letter-spacing: 0.01em;
      white-space: nowrap;
    }

    @media (min-width: 640px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    .flatsome-section-title h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -2px;
      width: 100%;
      height: 2px;
      background-color: #0A4D8C;
    }

    /* =====================================================================
       CARD SẢN PHẨM CHUẨN FLATSOME (CHỮ NHỎ GỌN, % GIẢM GIÁ GÓC TRÁI TRÊN)
       ===================================================================== */
    .flatsome-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: box-shadow 0.22s ease, transform 0.22s ease;
      min-width: 0;
    }

    .flatsome-card:hover {
      box-shadow: 0 8px 22px rgba(10, 77, 140, 0.12);
      transform: translateY(-2px);
    }

    .flatsome-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background: #F8FAFC;
      overflow: hidden;
    }

    .flatsome-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
      display: block;
    }

    .flatsome-card:hover .flatsome-img-wrap img {
      transform: scale(1.04);
    }

    /* % giảm giá chuẩn Flatsome nằm góc trái bên trên */
    .flatsome-sale-circle {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: #F07119;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
      line-height: 1;
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền / không thiếu chữ */
    .flatsome-product-title {
      font-size: 12.5px;
      line-height: 1.38;
      font-weight: 600;
      color: #1F2937;
      margin: 0 0 6px 0;
      word-break: break-word;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
      min-height: 34px;
    }

    @media (min-width: 640px) {
      .flatsome-product-title {
        font-size: 13.5px;
        min-height: 37px;
      }
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(217, 56, 30, 0.55); }
      70% { box-shadow: 0 0 0 11px rgba(217, 56, 30, 0); }
      100% { box-shadow: 0 0 0 0 rgba(217, 56, 30, 0); }
    }

    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn vuốt mượt khi cần */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-slate-800">

  <!-- =======================================================================
       HEADER CHUẨN FLATSOME 2 HÀNG:
       - HÀNG TRÊN: Logo (nhỏ gọn) + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       - HÀNG DƯỚI: Thanh danh mục viết liền trên 1 hàng gọn đẹp
       ======================================================================= -->
  <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- HÀNG 1: LOGO - TÌM KIẾM - GIỎ HÀNG -->
    <div class="bmt-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4 min-w-0">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand hover:bg-brand-light shrink-0"
        >
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo Ba Miền Tour (chỉnh gọn nhỏ lại) -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1FPcRgZTRNgGguRdD0siHimnVx41antG9&sz=w400"
            data-fallback="https://lh3.googleusercontent.com/d/1FPcRgZTRNgGguRdD0siHimnVx41antG9=w400"
            onerror="handleImgError(this, 'BA MIỀN TOUR')"
            alt="Logo Ba Miền Tour"
            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[155px] object-contain rounded"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm font-extrabold text-brand tracking-tight whitespace-nowrap">BA MIỀN TOUR</span>
            <span class="text-[10.5px] font-medium text-slate-500 whitespace-nowrap">bamientour.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Hiển thị máy tính & máy tính bảng) -->
        <div class="hidden md:flex flex-1 max-w-xl mx-2 min-w-0 relative">
          <form id="desktopSearchForm" class="flex w-full items-center bg-slate-50 border border-slate-300 rounded-full overflow-hidden focus-within:border-brand focus-within:ring-1 focus-within:ring-brand">
            <input
              id="desktopSearchInput"
              type="text"
              placeholder="Tìm xe tự lái, VinFast, xe 16 chỗ, đi Hội An, Bà Nà..."
              class="w-full bg-transparent px-4 py-2 text-xs sm:text-[13px] text-slate-700 focus:outline-none min-w-0"
              autocomplete="off"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="px-4 py-2 bg-brand hover:bg-brand-dark text-white text-xs font-semibold transition shrink-0"
            >
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </form>
          <!-- Gợi ý tìm kiếm nhanh -->
          <div id="searchSuggestBox" class="hidden absolute top-full left-0 right-0 mt-1.5 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Cụm nút bên phải: Nút tìm kiếm (Mobile) + Giỏ hàng -->
        <div class="flex items-center gap-1.5 sm:gap-2.5 shrink-0">
          <!-- Nút bật tìm kiếm nhanh trên điện thoại -->
          <button
            id="mobileSearchToggle"
            type="button"
            aria-label="Tìm kiếm xe"
            class="md:hidden flex items-center justify-center w-9 h-9 rounded-full border border-slate-200 text-slate-700 hover:text-brand hover:bg-brand-light"
          >
            <i class="fa-solid fa-magnifying-glass text-sm"></i>
          </button>

          <!-- Nút Giỏ hàng / Đặt xe chuẩn Flatsome -->
          <button
            id="openCartBtn"
            type="button"
            class="relative flex items-center gap-2 px-2.5 sm:px-3.5 py-2 rounded-full border border-brand/25 bg-brand-light/70 hover:bg-brand hover:text-white text-brand transition text-xs font-semibold"
          >
            <i class="fa-solid fa-cart-shopping text-sm"></i>
            <span class="hidden sm:inline whitespace-nowrap">Giỏ xe</span>
            <span
              id="cartCountBadge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 rounded-full bg-brand-accent text-white text-[11px] font-bold"
            >0</span>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm xổ xuống trên điện thoại -->
      <div id="mobileSearchWrap" class="hidden md:hidden mt-2">
        <form id="mobileSearchForm" class="flex w-full items-center bg-slate-50 border border-slate-300 rounded-full overflow-hidden">
          <input
            id="mobileSearchInput"
            type="text"
            placeholder="Tìm dòng xe hoặc tuyến điểm..."
            class="w-full bg-transparent px-3.5 py-2 text-xs text-slate-700 focus:outline-none min-w-0"
          />
          <button type="submit" class="px-3.5 py-2 bg-brand text-white text-xs shrink-0" aria-label="Tìm">
            <i class="fa-solid fa-magnifying-glass"></i>
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG 2: THANH DANH MỤC (CHỮ NHỎ GỌN, VIẾT LIỀN KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
    <nav class="hidden lg:block bg-brand text-white w-full border-t border-brand-dark/30">
      <div class="bmt-container">
        <ul class="flex flex-wrap items-center justify-center xl:justify-between gap-x-1 xl:gap-x-2 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              Giới thiệu
            </a>
          </li>

          <!-- Danh mục con: Thuê xe tự lái -->
          <li class="nav-item-dropdown">
            <a href="#thue-xe-tu-lai" class="flex items-center gap-1 px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>Thuê xe tự lái</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <ul class="nav-dropdown-menu list-none m-0">
              <li><a href="#xe-4-cho-tu-lai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 4 chỗ tự lái</a></li>
              <li><a href="#xe-5-cho-tu-lai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 5 chỗ tự lái</a></li>
              <li><a href="#xe-7-cho-tu-lai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 7 chỗ tự lái</a></li>
              <li><a href="#xe-dien-vinfast" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe điện (VinFast VF5, VF6, VF7...)</a></li>
              <li><a href="#xe-so-san-tu-dong" onclick="selectTransmissionTab('all')" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe số sàn / Số tự động</a></li>
            </ul>
          </li>

          <!-- Danh mục con: Thuê xe có tài xế -->
          <li class="nav-item-dropdown">
            <a href="#thue-xe-co-tai" class="flex items-center gap-1 px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>Thuê xe có tài xế</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <ul class="nav-dropdown-menu list-none m-0">
              <li><a href="#thue-xe-co-tai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 4 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 7 chỗ có tài</a></li>
              <li><a href="#thue-xe-co-tai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 16 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe 29 chỗ</a></li>
              <li><a href="#thue-xe-co-tai" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe Limousine cao cấp</a></li>
            </ul>
          </li>

          <!-- Danh mục con: Dịch vụ & Tuyến điểm -->
          <li class="nav-item-dropdown">
            <a href="#dich-vu-tuyen-diem" class="flex items-center gap-1 px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>Dịch vụ &amp; Tuyến điểm</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <ul class="nav-dropdown-menu list-none m-0">
              <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Đưa đón sân bay Đà Nẵng</a></li>
              <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
              <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
              <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe đi Huế – Lăng Cô</a></li>
              <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe cưới hỏi / Sự kiện</a></li>
              <li><a href="#dich-vu-tuyen-diem" class="block px-4 py-2 text-[12.5px] text-slate-700 hover:bg-brand-light hover:text-brand font-medium whitespace-nowrap">Thuê xe theo tháng</a></li>
            </ul>
          </li>

          <li>
            <a href="#bang-gia" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="block px-2.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang gọn nhẹ cho điện thoại -->
    <div class="lg:hidden bg-brand text-white border-t border-brand-dark/30">
      <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded bg-white/10">Trang chủ</a>
        <a href="#thue-xe-tu-lai" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Xe tự lái</a>
        <a href="#xe-dien-vinfast" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Xe điện VinFast</a>
        <a href="#thue-xe-co-tai" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Xe có tài xế</a>
        <a href="#dich-vu-tuyen-diem" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Tuyến điểm</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11.5px] font-semibold whitespace-nowrap rounded hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- =======================================================================
       MENU TRƯỢT ĐIỆN THOẠI (OFF-CANVAS FLATSOME)
       ======================================================================= -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside
    id="mobileDrawer"
    class="fixed top-0 left-0 bottom-0 w-[285px] max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl"
  >
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand text-white">
      <span class="font-bold text-sm uppercase">Danh mục Ba Miền Tour</span>
      <button id="closeMobileDrawer" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 text-sm">
      <ul class="space-y-1 list-none m-0 p-0">
        <li><a href="#trang-chu" onclick="closeDrawer()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">Trang chủ</a></li>
        <li><a href="#gioi-thieu" onclick="closeDrawer()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">Giới thiệu</a></li>

        <!-- Accordion: Thuê xe tự lái -->
        <li>
          <button type="button" onclick="toggleMobileSub('sub-tu-lai')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">
            <span>Thuê xe tự lái</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-500"></i>
          </button>
          <ul id="sub-tu-lai" class="hidden pl-4 mt-1 space-y-1 border-l-2 border-brand/20 ml-3 list-none">
            <li><a href="#xe-4-cho-tu-lai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#xe-5-cho-tu-lai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#xe-7-cho-tu-lai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#xe-dien-vinfast" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe điện (VinFast VF5, VF6, VF7...)</a></li>
            <li><a href="#xe-so-san-tu-dong" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </li>

        <!-- Accordion: Thuê xe có tài xế -->
        <li>
          <button type="button" onclick="toggleMobileSub('sub-co-tai')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">
            <span>Thuê xe có tài xế</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-500"></i>
          </button>
          <ul id="sub-co-tai" class="hidden pl-4 mt-1 space-y-1 border-l-2 border-brand/20 ml-3 list-none">
            <li><a href="#thue-xe-co-tai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 4 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 7 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 16 chỗ</a></li>
            <li><a href="#thue-xe-co-tai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe 29 chỗ</a></li>
            <li><a href="#thue-xe-co-tai" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe Limousine cao cấp</a></li>
          </ul>
        </li>

        <!-- Accordion: Dịch vụ & Tuyến điểm -->
        <li>
          <button type="button" onclick="toggleMobileSub('sub-tuyen-diem')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">
            <span>Dịch vụ &amp; Tuyến điểm</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-500"></i>
          </button>
          <ul id="sub-tuyen-diem" class="hidden pl-4 mt-1 space-y-1 border-l-2 border-brand/20 ml-3 list-none">
            <li><a href="#dich-vu-tuyen-diem" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe đi Huế – Lăng Cô</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe cưới hỏi / Sự kiện</a></li>
            <li><a href="#dich-vu-tuyen-diem" onclick="closeDrawer()" class="block px-2.5 py-2 text-xs text-slate-600 hover:text-brand">Thuê xe theo tháng</a></li>
          </ul>
        </li>

        <li><a href="#bang-gia" onclick="closeDrawer()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">Bảng giá</a></li>
        <li><a href="#tin-tuc" onclick="closeDrawer()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">Tin tức</a></li>
        <li><a href="#lien-he" onclick="closeDrawer()" class="block px-3 py-2.5 rounded-lg font-semibold text-slate-800 hover:bg-brand-light hover:text-brand">Liên hệ</a></li>
      </ul>
    </div>
    <div class="p-3 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
      <div class="font-bold text-brand">BA MIỀN TOUR - ĐÀ NẴNG</div>
      <div><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>34 Dũng Sĩ Thanh Khê, Thanh Khê, Đà Nẵng</div>
      <div><i class="fa-solid fa-phone text-brand-accent mr-1.5"></i>Hotline: 0905.446.255</div>
    </div>
  </aside>

  <!-- =======================================================================
       MAIN CONTENT
       ======================================================================= -->
  <main id="trang-chu" class="w-full overflow-hidden">

    <!-- =====================================================================
         2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Máy tính: tỷ lệ 1920 x 1000 px
         - Điện thoại: 300 x 250 px
         - Hình ảnh & chữ nằm trọn trong khung, cách xa viền ảnh, không mất chữ
         ===================================================================== -->
    <section class="banner-outer">
      <div class="bmt-container md:px-0">
        <div class="banner-slider-box" id="heroSlider">
          <div class="banner-track" id="bannerTrack">

            <!-- SLIDE 1: CHO THUÊ XE TỰ LÁI ĐÀ NẴNG -->
            <div class="banner-slide" style="background: linear-gradient(120deg, #062F57 0%, #0A4D8C 55%, #1269B5 100%);">
              <!-- Hình nền xe thực tế làm mờ nhẹ -->
              <img
                src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
                data-fallback="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T=w1600"
                onerror="handleImgError(this, 'Ba Miền Tour')"
                alt="Thuê xe tự lái Đà Nẵng Ba Miền Tour"
                class="absolute inset-0 w-full h-full object-cover opacity-25"
              />
              <!-- Lớp phủ tối bảo đảm độ tương phản chữ -->
              <div class="absolute inset-0 bg-gradient-to-r from-[#052647]/90 via-[#073766]/75 to-[#073766]/45"></div>

              <!-- Vùng an toàn cách xa viền ảnh trên cả Mobile (300x250) và Desktop (1920x1000) -->
              <div class="relative z-10 w-full h-full flex items-center px-5 py-4 md:px-14 lg:px-24 xl:px-32 md:py-12">
                <div class="grid grid-cols-1 md:grid-cols-12 items-center gap-3 md:gap-8 w-full">
                  <div class="md:col-span-7 text-white text-left space-y-1.5 md:space-y-4">
                    <div class="text-[10px] md:text-sm lg:text-base font-bold uppercase tracking-wider text-amber-300">
                      BA MIỀN TOUR • BAMIENTOUR.COM
                    </div>
                    <h1 class="text-[15px] sm:text-[17px] md:text-3xl lg:text-5xl font-extrabold leading-tight m-0">
                      THUÊ XE TỰ LÁI ĐÀ NẴNG
                    </h1>
                    <p class="text-[11px] md:text-base lg:text-xl text-blue-100 leading-snug m-0">
                      Xe 4 – 5 – 7 chỗ &amp; Xe điện VinFast đời mới. Giao xe tận nơi, thủ tục nhanh gọn, giá minh bạch.
                    </p>
                    <div class="pt-1 md:pt-3 flex items-center gap-2 md:gap-4">
                      <a href="#thue-xe-tu-lai" class="inline-block px-3.5 py-1.5 md:px-7 md:py-3.5 rounded-md bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] md:text-base font-bold transition shadow-md">
                        Xem xe tự lái
                      </a>
                      <a href="#bao-gia-form" class="inline-block px-3 py-1.5 md:px-6 md:py-3.5 rounded-md border border-white/70 hover:bg-white hover:text-brand text-white text-[11px] md:text-base font-semibold transition">
                        Nhận báo giá
                      </a>
                    </div>
                  </div>

                  <!-- Ảnh xe nổi bật nằm gọn bên phải trên màn hình máy tính -->
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[460px] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10">
                      <img
                        src="https://drive.google.com/thumbnail?id=1cK8uMNucSxTTQaeBliWThdlksb9C5o05&sz=w1000"
                        data-fallback="https://lh3.googleusercontent.com/d/1cK8uMNucSxTTQaeBliWThdlksb9C5o05=w1000"
                        onerror="handleImgError(this, 'Xe Tự Lái Đời Mới')"
                        alt="Xe Mazda CX5 tự lái Đà Nẵng"
                        class="w-full aspect-[16/10] object-cover block"
                      />
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- SLIDE 2: THUÊ XE CÓ TÀI XẾ & TUYẾN ĐIỂM DU LỊCH -->
            <div class="banner-slide" style="background: linear-gradient(120deg, #07325C 0%, #0D5B9E 55%, #1677C2 100%);">
              <img
                src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600"
                data-fallback="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG=w1600"
                onerror="handleImgError(this, 'Xe Du Lịch Ba Miền')"
                alt="Thuê xe du lịch có tài xế Đà Nẵng"
                class="absolute inset-0 w-full h-full object-cover opacity-25"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#06284A]/92 via-[#0A4680]/78 to-[#0A4680]/45"></div>

              <div class="relative z-10 w-full h-full flex items-center px-5 py-4 md:px-14 lg:px-24 xl:px-32 md:py-12">
                <div class="grid grid-cols-1 md:grid-cols-12 items-center gap-3 md:gap-8 w-full">
                  <div class="md:col-span-7 text-white text-left space-y-1.5 md:space-y-4">
                    <div class="text-[10px] md:text-sm lg:text-base font-bold uppercase tracking-wider text-amber-300">
                      ĐỒNG HÀNH MỌI CUNG ĐƯỜNG MIỀN TRUNG
                    </div>
                    <h2 class="text-[15px] sm:text-[17px] md:text-3xl lg:text-5xl font-extrabold leading-tight m-0">
                      XE CÓ TÀI &amp; ĐƯA ĐÓN SÂN BAY
                    </h2>
                    <p class="text-[11px] md:text-base lg:text-xl text-blue-100 leading-snug m-0">
                      Xe 4 – 7 – 16 – 29 chỗ &amp; Limousine VIP đi Hội An, Bà Nà Hills, Huế, Cù Lao Chàm giá trọn gói.
                    </p>
                    <div class="pt-1 md:pt-3 flex items-center gap-2 md:gap-4">
                      <a href="#thue-xe-co-tai" class="inline-block px-3.5 py-1.5 md:px-7 md:py-3.5 rounded-md bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] md:text-base font-bold transition shadow-md">
                        Xem xe có tài
                      </a>
                      <a href="#bang-gia" class="inline-block px-3 py-1.5 md:px-6 md:py-3.5 rounded-md border border-white/70 hover:bg-white hover:text-brand text-white text-[11px] md:text-base font-semibold transition">
                        Xem bảng giá
                      </a>
                    </div>
                  </div>

                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[460px] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10">
                      <img
                        src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w1000"
                        data-fallback="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs=w1000"
                        onerror="handleImgError(this, 'Đưa Đón Sân Bay Đà Nẵng')"
                        alt="Đưa đón sân bay Đà Nẵng Ba Miền Tour"
                        class="w-full aspect-[16/10] object-cover block"
                      />
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút điều hướng slider trái/phải -->
          <button
            id="prevSlideBtn"
            type="button"
            aria-label="Banner trước"
            class="hidden md:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left"></i>
          </button>
          <button
            id="nextSlideBtn"
            type="button"
            aria-label="Banner tiếp theo"
            class="hidden md:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-10 h-10 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right"></i>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2 md:bottom-5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" class="banner-dot w-2.5 h-2.5 rounded-full bg-white transition" aria-label="Slide 1"></button>
            <button type="button" onclick="goToSlide(1)" class="banner-dot w-2.5 h-2.5 rounded-full bg-white/45 transition" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         THANH KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM)
         ===================================================================== -->
    <section id="searchResultsSection" class="hidden py-6 bg-slate-50 border-b border-slate-200">
      <div class="bmt-container">
        <div class="flex items-center justify-between mb-4">
          <h2 id="searchResultsTitle" class="text-sm sm:text-base font-bold text-brand uppercase m-0">Kết quả tìm kiếm</h2>
          <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-slate-600 hover:text-brand underline">
            Đóng tìm kiếm
          </button>
        </div>
        <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION: THUÊ XE TỰ LÁI (CHIA RÕ 4 CHỖ, 5 CHỖ, 7 CHỖ, XE ĐIỆN, SỐ SÀN/AT)
         - Sản phẩm chia 2 cột trên điện thoại, 4 cột trên máy tính
         - Không có nhãn dán trang chủ thừa thãi
         ===================================================================== -->
    <section id="thue-xe-tu-lai" class="py-6 sm:py-8">
      <div class="bmt-container space-y-8">

        <!-- 1. THUÊ XE 4 CHỖ TỰ LÁI -->
        <div id="xe-4-cho-tu-lai" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Thuê xe 4 chỗ tự lái</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:text-brand-accent whitespace-nowrap">Đặt nhanh &rarr;</a>
          </div>
          <div id="grid-tu-lai-4" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>

        <!-- 2. THUÊ XE 5 CHỖ TỰ LÁI -->
        <div id="xe-5-cho-tu-lai" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Thuê xe 5 chỗ tự lái</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:text-brand-accent whitespace-nowrap">Đặt nhanh &rarr;</a>
          </div>
          <div id="grid-tu-lai-5" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>

        <!-- 3. THUÊ XE 7 CHỖ TỰ LÁI -->
        <div id="xe-7-cho-tu-lai" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Thuê xe 7 chỗ tự lái</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:text-brand-accent whitespace-nowrap">Đặt nhanh &rarr;</a>
          </div>
          <div id="grid-tu-lai-7" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>

        <!-- 4. THUÊ XE ĐIỆN (VINFAST VF5, VF6, VF7, VF8...) -->
        <div id="xe-dien-vinfast" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>Thuê xe điện VinFast</h2>
            <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:text-brand-accent whitespace-nowrap">Đặt nhanh &rarr;</a>
          </div>
          <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>

        <!-- 5. LỌC NHANH: THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG (ĐƠN GIẢN CHUẨN UX BUILDER TAB) -->
        <div id="xe-so-san-tu-dong" class="scroll-mt-28 bg-slate-50 border border-slate-200 rounded-lg p-3.5 sm:p-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 mb-4 border-b border-slate-200 pb-3">
            <h2 class="text-sm sm:text-base font-bold text-brand uppercase m-0">Thuê xe số sàn / Số tự động</h2>
            <div class="flex flex-wrap items-center gap-1.5">
              <button type="button" onclick="selectTransmissionTab('all')" data-tab="all" class="trans-tab-btn px-3 py-1.5 rounded text-xs font-semibold bg-brand text-white transition">Tất cả xe tự lái</button>
              <button type="button" onclick="selectTransmissionTab('AT')" data-tab="AT" class="trans-tab-btn px-3 py-1.5 rounded text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand transition">Xe Số tự động (AT)</button>
              <button type="button" onclick="selectTransmissionTab('EV')" data-tab="EV" class="trans-tab-btn px-3 py-1.5 rounded text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand transition">Xe điện VinFast</button>
              <button type="button" onclick="selectTransmissionTab('MT')" data-tab="MT" class="trans-tab-btn px-3 py-1.5 rounded text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand transition">Xe Số sàn (MT)</button>
            </div>
          </div>
          <div id="grid-transmission" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </div>

      </div>
    </section>

    <!-- =====================================================================
         SECTION: THUÊ XE CÓ TÀI XẾ
         ===================================================================== -->
    <section id="thue-xe-co-tai" class="py-6 sm:py-8 bg-slate-50/80 border-y border-slate-200 scroll-mt-24">
      <div class="bmt-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe có tài xế</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:text-brand-accent whitespace-nowrap">Tư vấn lịch trình &rarr;</a>
        </div>
        <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION: DỊCH VỤ & TUYẾN ĐIỂM
         ===================================================================== -->
    <section id="dich-vu-tuyen-diem" class="py-6 sm:py-8 scroll-mt-24">
      <div class="bmt-container">
        <div class="flatsome-section-title">
          <h2>Dịch vụ &amp; Tuyến điểm</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:text-brand-accent whitespace-nowrap">Báo giá tuyến &rarr;</a>
        </div>
        <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION: BẢNG GIÁ THAM KHẢO (ĐƠN GIẢN, DỄ DỰNG LẠI BẰNG UX BUILDER)
         ===================================================================== -->
    <section id="bang-gia" class="py-6 sm:py-8 bg-slate-50 border-y border-slate-200 scroll-mt-24">
      <div class="bmt-container">
        <div class="flatsome-section-title">
          <h2>Bảng giá thuê xe Ba Miền Tour</h2>
          <span class="text-[11px] sm:text-xs text-slate-500">Cập nhật mới nhất</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6">
          <!-- Bảng 1: Bảng giá thuê xe tự lái -->
          <div class="bg-white border border-slate-200 rounded-lg overflow-hidden">
            <div class="bg-brand text-white px-4 py-2.5 text-xs sm:text-sm font-bold uppercase">
              Bảng giá thuê xe tự lái Đà Nẵng (Theo ngày)
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-[13px]">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-3 font-semibold">Dòng xe / Phân khúc</th>
                    <th class="py-2.5 px-3 font-semibold">Giá niêm yết</th>
                    <th class="py-2.5 px-3 font-semibold text-brand-sale">Giá ưu đãi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</td>
                    <td class="py-2.5 px-3 text-slate-400 line-through">800.000đ - 950.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">700.000đ - 800.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe 5 chỗ gầm cao (Sonet, CX-3, CX-5, Peugeot 3008)</td>
                    <td class="py-2.5 px-3 text-slate-400 line-through">950.000đ - 1.350.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">800.000đ - 1.150.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe 7 chỗ tự lái (Xpander, Sorento, Sedona, Carnival)</td>
                    <td class="py-2.5 px-3 text-slate-400 line-through">1.050.000đ - 2.200.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">900.000đ - 1.900.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe điện VinFast (VF5, VF6, VF7)</td>
                    <td class="py-2.5 px-3 text-slate-400 line-through">850.000đ - 1.350.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">700.000đ - 1.150.000đ</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Bảng 2: Bảng giá xe có tài xế & tuyến điểm -->
          <div class="bg-white border border-slate-200 rounded-lg overflow-hidden">
            <div class="bg-brand text-white px-4 py-2.5 text-xs sm:text-sm font-bold uppercase">
              Bảng giá xe có tài xế &amp; Tuyến điểm phổ biến
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs sm:text-[13px]">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-3 font-semibold">Tuyến điểm / Dịch vụ</th>
                    <th class="py-2.5 px-3 font-semibold">Xe 4 - 7 chỗ</th>
                    <th class="py-2.5 px-3 font-semibold text-brand-sale">Xe 16 - 29 chỗ</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đưa đón sân bay Đà Nẵng (1 chiều)</td>
                    <td class="py-2.5 px-3 font-semibold text-slate-800">199.000đ - 250.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">400.000đ - 750.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đà Nẵng – Hội An / Cù Lao Chàm (2 chiều)</td>
                    <td class="py-2.5 px-3 font-semibold text-slate-800">550.000đ - 650.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">900.000đ - 1.500.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đà Nẵng – Bà Nà Hills / Núi Thần Tài (2 chiều)</td>
                    <td class="py-2.5 px-3 font-semibold text-slate-800">620.000đ - 750.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">1.050.000đ - 1.750.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đà Nẵng – Huế / Lăng Cô (Trọn ngày)</td>
                    <td class="py-2.5 px-3 font-semibold text-slate-800">1.290.000đ - 1.500.000đ</td>
                    <td class="py-2.5 px-3 font-bold text-brand-sale">1.900.000đ - 2.900.000đ</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION: GIỚI THIỆU BA MIỀN TOUR
         ===================================================================== -->
    <section id="gioi-thieu" class="py-6 sm:py-8 scroll-mt-24">
      <div class="bmt-container">
        <div class="flatsome-section-title">
          <h2>Giới thiệu Ba Miền Tour</h2>
        </div>
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white border border-slate-200 rounded-lg p-4 sm:p-6">
          <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed">
            <h3 class="text-base sm:text-lg font-bold text-brand m-0">CÔNG TY TNHH VẬN CHUYỂN DU LỊCH BA MIỀN (bamientour.com)</h3>
            <p class="m-0">
              Hoạt động lâu năm trong lĩnh vực vận chuyển hành khách và du lịch tại thành phố Đà Nẵng, <strong>Ba Miền Tour</strong> chuyên cung cấp đa dạng dịch vụ: <strong>cho thuê xe tự lái 4 – 5 – 7 chỗ, xe điện VinFast</strong>, cho thuê xe du lịch <strong>có tài xế từ 4 chỗ đến 29 chỗ và Limousine cao cấp</strong>, đưa đón sân bay, xe cưới hỏi và hợp đồng xe theo tháng.
            </p>
            <p class="m-0">
              Toàn bộ đội xe luôn được bảo dưỡng định kỳ, vệ sinh sạch sẽ trước khi bàn giao. Thủ tục thuê xe đơn giản, hỗ trợ giao nhận xe tận nơi tại sân bay, khách sạn và trung tâm Đà Nẵng.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="p-3 rounded-lg bg-brand-light text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">20+ Năm</div>
                <div class="text-[11px] text-slate-600">Kinh nghiệm vận tải</div>
              </div>
              <div class="p-3 rounded-lg bg-brand-light text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">100%</div>
                <div class="text-[11px] text-slate-600">Xe đời mới sạch đẹp</div>
              </div>
              <div class="p-3 rounded-lg bg-brand-light text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">24/7</div>
                <div class="text-[11px] text-slate-600">Hỗ trợ giao nhận xe</div>
              </div>
              <div class="p-3 rounded-lg bg-brand-light text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">Minh bạch</div>
                <div class="text-[11px] text-slate-600">Giá trọn gói rõ ràng</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-lg overflow-hidden border border-slate-200">
              <img
                src="https://drive.google.com/thumbnail?id=1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP&sz=w1000"
                data-fallback="https://lh3.googleusercontent.com/d/1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP=w1000"
                onerror="handleImgError(this, 'Đội Xe Ba Miền Tour')"
                alt="Đội xe du lịch Ba Miền Tour Đà Nẵng"
                class="w-full aspect-[16/10] object-cover block"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
         ===================================================================== -->
    <section id="tin-tuc" class="py-6 sm:py-8 bg-slate-50 border-t border-slate-200 scroll-mt-24">
      <div class="bmt-container">
        <div class="flatsome-section-title">
          <h2>Tin tức &amp; Cẩm nang thuê xe</h2>
        </div>
        <div id="grid-blog-posts" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =====================================================================
         SECTION: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE TRANG CHỦ
         ===================================================================== -->
    <section id="lien-he" class="py-7 sm:py-9 bg-white border-t border-slate-200 scroll-mt-24">
      <div class="bmt-container space-y-6">

        <!-- HÀNG 1: FORM YÊU CẦU & BÁO GIÁ + FANPAGE FACEBOOK -->
        <div id="bao-gia-form" class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start scroll-mt-28">
          <!-- Form Yêu cầu & Báo giá -->
          <div class="lg:col-span-7 bg-slate-50 border border-slate-200 rounded-lg p-4 sm:p-6">
            <h2 class="text-sm sm:text-base font-bold text-brand uppercase border-b-2 border-brand inline-block pb-1.5 mb-4 mt-0">
              Form yêu cầu đặt xe &amp; Báo giá nhanh
            </h2>
            <form id="quoteForm" class="space-y-3">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0905.xxx.xxx" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại hình dịch vụ</label>
                  <select id="qService" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand">
                    <option value="Thuê xe tự lái (4-5-7 chỗ)">Thuê xe tự lái (4 – 5 – 7 chỗ)</option>
                    <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7...)</option>
                    <option value="Thuê xe có tài xế (4-29 chỗ / Limousine)">Thuê xe có tài xế (4 – 29 chỗ / Limousine)</option>
                    <option value="Đưa đón sân bay Đà Nẵng">Đưa đón sân bay Đà Nẵng</option>
                    <option value="Thuê xe đi Hội An / Bà Nà / Huế">Thuê xe đi Hội An / Bà Nà / Huế</option>
                    <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Theo tháng</option>
                  </select>
                </div>
                <div>
                  <label for="qCar" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe quan tâm</label>
                  <input id="qCar" type="text" placeholder="VD: Vios 2021, CX5, Xpander, Xe 16 chỗ..." class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qStart" class="block text-xs font-semibold text-slate-700 mb-1">Ngày nhận xe</label>
                  <input id="qStart" type="date" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand" />
                </div>
                <div>
                  <label for="qEnd" class="block text-xs font-semibold text-slate-700 mb-1">Ngày trả xe</label>
                  <input id="qEnd" type="date" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Lịch trình / Yêu cầu thêm</label>
                <textarea id="qNote" rows="3" placeholder="Ghi chú địa điểm giao xe, số lượng khách hoặc lịch trình dự kiến..." class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-slate-300 rounded-md focus:outline-none focus:border-brand"></textarea>
              </div>

              <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-md bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase tracking-wide transition">
                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
              </button>

              <!-- Hộp thông báo phản hồi thay thế alert() -->
              <div id="quoteFeedback" class="hidden p-3 rounded-md bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
            </form>
          </div>

          <!-- Fanpage Facebook đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-lg p-4 sm:p-5">
            <h2 class="text-sm sm:text-base font-bold text-brand uppercase border-b-2 border-brand inline-block pb-1.5 mb-4 mt-0">
              Fanpage Ba Miền Tour
            </h2>

            <!-- Khung nhúng Facebook Page Plugin chuẩn + giao diện dự phòng tương thích mọi trình duyệt -->
            <div class="bg-white border border-slate-200 rounded-lg overflow-hidden">
              <div class="w-full overflow-hidden">
                <iframe
                  title="Fanpage Ba Miền Tour Facebook"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fbamientourist%2F&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  class="w-full h-[300px] border-0 block"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
              <div class="p-3 bg-white border-t border-slate-100 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 min-w-0">
                  <img
                    src="https://drive.google.com/thumbnail?id=1FPcRgZTRNgGguRdD0siHimnVx41antG9&sz=w200"
                    data-fallback="https://lh3.googleusercontent.com/d/1FPcRgZTRNgGguRdD0siHimnVx41antG9=w200"
                    onerror="handleImgError(this, 'BM')"
                    alt="Ba Miền Tour Facebook"
                    class="w-9 h-9 rounded-full object-contain border border-slate-200 shrink-0"
                  />
                  <div class="min-w-0">
                    <div class="text-xs font-bold text-slate-800 truncate">Ba Miền Tour - Đà Nẵng</div>
                    <div class="text-[11px] text-slate-500 truncate">facebook.com/bamientourist</div>
                  </div>
                </div>
                <a
                  href="https://www.facebook.com/bamientourist/"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="px-3 py-1.5 rounded bg-[#1877F2] hover:bg-[#1464CC] text-white text-xs font-semibold whitespace-nowrap shrink-0 transition"
                >
                  <i class="fa-brands fa-facebook-f mr-1"></i>Theo dõi
                </a>
              </div>
            </div>
          </div>
        </div>

        <!-- HÀNG 2: BẢN ĐỒ GOOGLE MAP ĐƯA RA NGOÀI TRANG CHỦ -->
        <div class="bg-slate-50 border border-slate-200 rounded-lg p-4 sm:p-5">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
            <h2 class="text-sm sm:text-base font-bold text-brand uppercase border-b-2 border-brand inline-block pb-1.5 m-0">
              Bản đồ chỉ đường – 34 Dũng Sĩ Thanh Khê, Thanh Khê, Đà Nẵng
            </h2>
            <a
              href="https://maps.google.com/?q=34+D%C5%A9ng+S%C4%A9+Thanh+Kh%C3%AA,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold text-brand hover:text-brand-accent"
            >
              <i class="fa-solid fa-diamond-turn-right mr-1"></i>Mở trên Google Maps
            </a>
          </div>
          <div class="w-full rounded-lg overflow-hidden border border-slate-300 bg-white">
            <iframe
              title="Bản đồ Ba Miền Tour - 34 Dũng Sĩ Thanh Khê, Đà Nẵng"
              src="https://maps.google.com/maps?q=34+D%C5%A9ng+S%C4%A9+Thanh+Kh%C3%AA,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-[280px] sm:h-[360px] border-0 block"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

      </div>
    </section>
  </main>

  <!-- =======================================================================
       FOOTER CHUẨN FLATSOME (3 CỘT ĐƠN GIẢN, DỄ DỰNG LẠI TRÊN UX BUILDER)
       ======================================================================= -->
  <footer class="bg-brand-dark text-blue-100 pt-8 pb-6 mt-4">
    <div class="bmt-container">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 pb-6 border-b border-white/15 text-xs sm:text-[13px]">
        <!-- Cột 1: Thông tin liên hệ -->
        <div class="space-y-2.5">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1FPcRgZTRNgGguRdD0siHimnVx41antG9&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/1FPcRgZTRNgGguRdD0siHimnVx41antG9=w300"
              onerror="handleImgError(this, 'BA MIỀN TOUR')"
              alt="Logo Ba Miền Tour"
              class="h-10 w-auto bg-white p-1 rounded object-contain"
            />
            <div>
              <div class="font-bold text-white text-sm">BA MIỀN TOUR</div>
              <div class="text-[11px] text-amber-300">bamientour.com</div>
            </div>
          </div>
          <p class="m-0 leading-relaxed text-blue-100/90">
            Công ty TNHH Vận Chuyển Du Lịch Ba Miền – Chuyên cho thuê xe tự lái, xe điện VinFast, xe du lịch có tài xế và đưa đón sân bay uy tín tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 list-none p-0 m-0">
            <li><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>34 Dũng Sĩ Thanh Khê, Thanh Khê, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 mr-2"></i>Hotline / Zalo: <a href="tel:0905446255" class="text-white font-bold hover:underline">0905.446.255</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 mr-2"></i>Website: bamientour.com</li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục dịch vụ -->
        <div>
          <h3 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 border-b border-white/20 pb-1.5 mt-0">Dịch vụ chính</h3>
          <ul class="space-y-2 list-none p-0 m-0">
            <li><a href="#xe-4-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 4 chỗ – 5 chỗ – 7 chỗ tự lái</a></li>
            <li><a href="#xe-dien-vinfast" class="hover:text-amber-300 transition">Thuê xe điện VinFast (VF5, VF6, VF7...)</a></li>
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe có tài xế 4 – 29 chỗ &amp; Limousine</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng trọn gói</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe đi Hội An – Bà Nà – Huế</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe cưới hỏi &amp; Thuê xe theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 3: Cam kết & Hỗ trợ -->
        <div>
          <h3 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 border-b border-white/20 pb-1.5 mt-0">Hỗ trợ khách hàng</h3>
          <ul class="space-y-2 list-none p-0 m-0">
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thuê xe mới nhất</a></li>
            <li><a href="#bao-gia-form" class="hover:text-amber-300 transition">Gửi yêu cầu báo giá trực tuyến</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Kinh nghiệm &amp; Thủ tục thuê xe Đà Nẵng</a></li>
            <li><a href="https://www.facebook.com/bamientourist/" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Fanpage: facebook.com/bamientourist</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-4 text-center text-[11.5px] text-blue-200/80">
        &copy; 2026 <strong>Ba Miền Tour (bamientour.com)</strong> – 34 Dũng Sĩ Thanh Khê, Thanh Khê, Đà Nẵng. Hotline: 0905.446.255.
      </div>
    </div>
  </footer>

  <!-- =======================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE
       Tương thích hoàn hảo trên máy tính & điện thoại, không che khuất nội dung
       ======================================================================= -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/bamientourist/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Ba Miền Tour"
      class="flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg transition h-11 px-3 sm:px-3.5"
    >
      <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905446255"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.446.255"
      class="flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white rounded-full shadow-lg transition h-11 px-3 sm:px-3.5"
    >
      <span class="font-extrabold text-[11px] bg-white text-[#0068FF] rounded-full w-6 h-6 flex items-center justify-center leading-none">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0905446255"
      aria-label="Gọi Hotline 0905.446.255"
      class="hotline-pulse flex items-center gap-2 bg-[#D9381E] hover:bg-[#B82C16] text-white rounded-full shadow-xl transition h-11 px-3.5"
    >
      <i class="fa-solid fa-phone-volume text-base"></i>
      <span class="text-xs font-extrabold tracking-wide whitespace-nowrap">0905.446.255</span>
    </a>
  </div>

  <!-- =======================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT (KHÔNG DÙNG ALERT)
       ======================================================================= -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button
        id="closeDetailModal"
        type="button"
        aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =======================================================================
       NGĂN KÉO GIỎ XE ĐẶT TRƯỚC (OFF-CANVAS CART FLATSOME)
       ======================================================================= -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside
    id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl"
  >
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-slate-200 bg-brand text-white">
      <span class="font-bold text-sm uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ đặt xe của bạn</span>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-3.5 space-y-3"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-600">Tạm tính:</span>
        <span id="cartTotalPrice" class="font-extrabold text-brand-sale text-base">0₫</span>
      </div>
      <button
        type="button"
        onclick="checkoutCartToForm()"
        class="w-full py-2.5 rounded-md bg-brand-accent hover:bg-brand-accentDark text-white text-xs sm:text-sm font-bold uppercase transition"
      >
        Điền vào Form nhận báo giá
      </button>
    </div>
  </aside>

  <!-- Toast thông báo gọn nhẹ -->
  <div
    id="toastBox"
    class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-full shadow-lg whitespace-nowrap"
  ></div>

  <!-- =======================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM CHUẨN ẢNH GOOGLE DRIVE, SLIDER 3S, GIỎ HÀNG
       ======================================================================= -->
  <script>
    /**
     * Tạo link ảnh Google Drive ổn định kèm link dự phòng
     */
    function driveImg(fileId) {
      return `https://drive.google.com/thumbnail?id=${fileId}&sz=w1000`;
    }

    function driveFallback(fileId) {
      return `https://lh3.googleusercontent.com/d/${fileId}=w1000`;
    }

    /**
     * Xử lý fallback nhiều tầng khi ảnh không tải được
     */
    function handleImgError(imgEl, label) {
      try {
        const step = imgEl.getAttribute('data-err-step') || '0';
        const fb = imgEl.getAttribute('data-fallback');
        if (step === '0' && fb) {
          imgEl.setAttribute('data-err-step', '1');
          imgEl.src = fb;
        } else {
          imgEl.onerror = null;
          const safeText = encodeURIComponent(label || 'Ba Mien Tour');
          imgEl.src = `https://placehold.co/600x450/0A4D8C/FFFFFF?text=${safeText}`;
        }
      } catch (err) {
        imgEl.onerror = null;
      }
    }

    /**
     * Định dạng tiền tệ VNĐ chuẩn Flatsome WooCommerce
     */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + '₫';
    }

    /**
     * Tính phần trăm giảm giá tự động
     */
    function calcDiscount(oldPrice, newPrice) {
      if (!oldPrice || oldPrice <= newPrice) return 0;
      return Math.round(((oldPrice - newPrice) / oldPrice) * 100);
    }

    /**
     * DANH SÁCH TOÀN BỘ XE & DỊCH VỤ (ĐÚNG TÊN & ĐÚNG LINK ẢNH GOOGLE DRIVE)
     */
    const PRODUCTS = [
      // --- THUÊ XE 4 CHỖ TỰ LÁI ---
      {
        id: 'vios-2021',
        name: 'XE VIOS 2021 AT',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        oldPrice: 800000,
        price: 700000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 4 chỗ • Tiết kiệm nhiên liệu • Giao xe tận nơi Đà Nẵng'
      },
      {
        id: 'cerato-2020',
        name: 'XE KIA CERATO 2020 AT',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        oldPrice: 950000,
        price: 800000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 4 chỗ • Nội thất rộng rãi • Đầy đủ cảm biến & camera lùi'
      },
      {
        id: 'mazda3-2019',
        name: 'XE MAZDA 3 2019',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        oldPrice: 950000,
        price: 800000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 4 chỗ • Thiết kế thể thao sang trọng • Vận hành êm ái'
      },
      {
        id: 'elantra-2020',
        name: 'XE ELANTRA 2020 AT',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        transmission: 'AT',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        oldPrice: 900000,
        price: 750000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 4 chỗ • Cách âm tốt • Phù hợp đi công tác & du lịch gia đình'
      },

      // --- THUÊ XE 5 CHỖ TỰ LÁI ---
      {
        id: 'peugeot-3008',
        name: 'XE PEUGEOT 3008 2020',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        oldPrice: 1350000,
        price: 1150000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 5 chỗ SUV Châu Âu • Khoang lái i-Cockpit đẳng cấp'
      },
      {
        id: 'cx5-2021',
        name: 'XE CX5 2021',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        oldPrice: 1250000,
        price: 1050000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 5 chỗ gầm cao • Cốp rộng • Lái cực kỳ đầm chắc'
      },
      {
        id: 'cx3-2023',
        name: 'XE MAZDA CX-3 2023',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        oldPrice: 1050000,
        price: 900000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 5 chỗ đời mới 2023 • Linh hoạt nội đô & đường đèo'
      },
      {
        id: 'sonet-2023',
        name: 'XE KIA SONET 2023',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        transmission: 'AT',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        oldPrice: 950000,
        price: 800000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 5 chỗ SUV đô thị đời 2023 • Gầm cao dễ quan sát'
      },

      // --- THUÊ XE 7 CHỖ TỰ LÁI ---
      {
        id: 'sedona-2019',
        name: 'XE SEDONA 2019',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        oldPrice: 1500000,
        price: 1300000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 7 chỗ MPV rộng rãi • Cửa lùa điện tiện nghi cho gia đình'
      },
      {
        id: 'xpander-2022',
        name: 'XE XPANDER 2022 AT',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        oldPrice: 1050000,
        price: 900000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 7 chỗ quốc dân • Tiết kiệm xăng • Rất được ưa chuộng'
      },
      {
        id: 'carnival-2022',
        name: 'XE CARNIVAL 2022',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        oldPrice: 2200000,
        price: 1900000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 7 chỗ hạng sang • Ghế thương gia rộng thoáng tối đa'
      },
      {
        id: 'sorento-2021',
        name: 'XE KIA SORENTO 2021',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        transmission: 'AT',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        oldPrice: 1450000,
        price: 1250000,
        unit: '/ ngày',
        specs: 'Số tự động (AT) • 7 chỗ SUV máy khỏe • Tiện nghi cao cấp, đi xa cực êm'
      },

      // --- THUÊ XE ĐIỆN VINFAST ---
      {
        id: 'vinfast-vf5',
        name: 'Vinfast VF5',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'EV',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        oldPrice: 850000,
        price: 700000,
        unit: '/ ngày',
        specs: 'Xe điện 100% • 5 chỗ nhỏ gọn • Vận hành siêu êm, tiết kiệm chi phí di chuyển'
      },
      {
        id: 'vinfast-vf6',
        name: 'Vinfast VF6',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'EV',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        oldPrice: 1100000,
        price: 950000,
        unit: '/ ngày',
        specs: 'Xe điện 100% • SUV hạng B trẻ trung • Tăng tốc mượt, nhiều công nghệ an toàn'
      },
      {
        id: 'vinfast-vf7',
        name: 'Vinfast VF7',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        transmission: 'EV',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        oldPrice: 1350000,
        price: 1150000,
        unit: '/ ngày',
        specs: 'Xe điện 100% • SUV hạng C thể thao đẳng cấp • Trải nghiệm lái hiện đại'
      },

      // --- THUÊ XE CÓ TÀI XẾ ---
      {
        id: 'co-tai-4',
        name: 'Thuê xe 4 chỗ có tài',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'DRIVER',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        oldPrice: 1100000,
        price: 950000,
        unit: '/ ngày',
        specs: 'Tài xế kinh nghiệm rành đường Đà Nẵng – Hội An – Huế • Đón đúng giờ'
      },
      {
        id: 'co-tai-7',
        name: 'Thuê xe 7 chỗ có tài',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'DRIVER',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        oldPrice: 1300000,
        price: 1150000,
        unit: '/ ngày',
        specs: 'Xe 7 chỗ đời mới máy lạnh mát sâu • Phù hợp gia đình 4 – 6 khách'
      },
      {
        id: 'co-tai-16',
        name: 'Thuê xe 16 chỗ',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'DRIVER',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        oldPrice: 1800000,
        price: 1550000,
        unit: '/ ngày',
        specs: 'Ford Transit / Hyundai Solati 16 chỗ rộng rãi • Phục vụ đoàn du lịch & công ty'
      },
      {
        id: 'co-tai-29',
        name: 'Thuê xe 29 chỗ',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'DRIVER',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        oldPrice: 3000000,
        price: 2600000,
        unit: '/ ngày',
        specs: 'Thaco / Samco 29 chỗ bầu hơi êm ái • Khoang hành lý lớn, micro karaoke đầy đủ'
      },
      {
        id: 'co-tai-limousine',
        name: 'Thuê xe Limousine cao cấp',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        transmission: 'DRIVER',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        oldPrice: 3500000,
        price: 2950000,
        unit: '/ ngày',
        specs: 'Dòng xe VIP DCar Limousine ghế massage, Wi-Fi, cổng sạc riêng từng ghế'
      },

      // --- DỊCH VỤ & TUYẾN ĐIỂM ---
      {
        id: 'dv-san-bay',
        name: 'Đưa đón sân bay Đà Nẵng',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'SERVICE',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        oldPrice: 250000,
        price: 199000,
        unit: '/ chiều',
        specs: 'Đón trả tận sảnh sân bay Đà Nẵng về khách sạn trung tâm, không phát sinh chi phí'
      },
      {
        id: 'dv-hoi-an',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'SERVICE',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        oldPrice: 650000,
        price: 550000,
        unit: '/ 2 chiều',
        specs: 'Xe đưa đón 2 chiều Đà Nẵng – Phố cổ Hội An – Cảng Cửa Đại đi Cù Lao Chàm'
      },
      {
        id: 'dv-ba-na',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'SERVICE',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        oldPrice: 750000,
        price: 620000,
        unit: '/ 2 chiều',
        specs: 'Tài xế chờ đón theo lịch trình tham quan Bà Nà Hills hoặc Suối khoáng nóng Núi Thần Tài'
      },
      {
        id: 'dv-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'SERVICE',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        oldPrice: 1500000,
        price: 1290000,
        unit: '/ ngày',
        specs: 'Hành trình qua đèo Hải Vân – vịnh Lăng Cô – Đại Nội Huế trọn gói cả ngày'
      },
      {
        id: 'dv-cuoi-hoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'SERVICE',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        oldPrice: 1800000,
        price: 1500000,
        unit: '/ gói',
        specs: 'Xe hoa sang trọng và đoàn xe rước dâu 7 – 16 – 29 chỗ đồng bộ, đúng giờ đẹp'
      },
      {
        id: 'dv-theo-thang',
        name: 'Thuê xe theo tháng',
        category: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        transmission: 'SERVICE',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        oldPrice: 18000000,
        price: 15500000,
        unit: '/ tháng',
        specs: 'Hợp đồng linh hoạt cho doanh nghiệp, chuyên gia và dự án, xuất hóa đơn VAT đầy đủ'
      }
    ];

    /**
     * DANH MỤC BÀI VIẾT TIN TỨC TRANG CHỦ
     */
    const BLOG_POSTS = [
      {
        id: 'post-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng nhanh gọn, không phát sinh phí',
        date: '10/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Hướng dẫn chuẩn bị giấy tờ (CCCD gắn chip, GPLX), cách kiểm tra xe khi bàn giao và chọn dòng xe phù hợp lịch trình.',
        content: 'Khi thuê xe tự lái tại Đà Nẵng cùng Ba Miền Tour, quý khách chỉ cần chuẩn bị CCCD gắn chip và Giấy phép lái xe hạng B1/B2 trở lên. Trước khi nhận xe, nhân viên sẽ cùng quý khách quay video tình trạng xe, đối chiếu mức nhiên liệu và ký hợp đồng minh bạch ngay tại điểm giao nhận.'
      },
      {
        id: 'post-2',
        title: 'Gợi ý lịch trình thuê xe đi Hội An – Cù Lao Chàm trọn gói 1 ngày',
        date: '06/12/2026',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        excerpt: 'Xuất phát từ trung tâm Đà Nẵng buổi sáng đi cảng Cửa Đại, chiều dạo phố cổ Hội An lung linh đèn lồng và thưởng thức đặc sản.',
        content: 'Với dịch vụ thuê xe có tài xế của Ba Miền Tour, gia đình bạn sẽ chủ động hoàn toàn thời gian: 7h30 đón tại khách sạn Đà Nẵng đi Cảng Cửa Đại, tham quan Cù Lao Chàm, 15h00 quay về Phố cổ Hội An chụp ảnh, ăn tối và 20h30 tài xế đưa về lại Đà Nẵng an toàn.'
      },
      {
        id: 'post-3',
        title: 'Có nên thuê xe điện VinFast VF5, VF6, VF7 đi du lịch miền Trung?',
        date: '02/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Hệ thống trạm sạc phủ rộng khắp Đà Nẵng, Hội An, Huế giúp hành trình bằng xe điện VinFast êm ái và tiết kiệm hơn bao giờ hết.',
        content: 'Các mẫu xe điện VinFast VF5, VF6 và VF7 tại Ba Miền Tour luôn được sạc đầy pin trước khi bàn giao. Ưu điểm lớn nhất là khoang xe yên tĩnh, không mùi xăng, tăng tốc mượt mà và chi phí vận hành cực kỳ tiết kiệm cho du khách.'
      },
      {
        id: 'post-4',
        title: 'Bí quyết đặt xe đi Bà Nà Hills & Núi Thần Tài giá tốt mùa du lịch',
        date: '28/11/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Đặt xe trọn gói 2 chiều trước 1–2 ngày giúp bạn đảm bảo có xe đời mới, tài xế đón đúng giờ và tối ưu chi phí hơn gọi xe lẻ.',
        content: 'Tuyến Đà Nẵng – Bà Nà Hills và Núi Thần Tài cách trung tâm khoảng 25–30km. Khi đặt xe 2 chiều tại bamientour.com, tài xế sẽ hỗ trợ mua vé nhanh, gửi hành lý trên xe miễn phí và đón đúng khung giờ gia đình bạn mong muốn.'
      }
    ];

    /**
     * TẠO HTML CARD SẢN PHẨM CHUẨN FLATSOME
     * - % giảm giá nằm góc trái bên trên
     * - Tên sản phẩm chữ nhỏ gọn chuẩn Flatsome
     * - Giá gốc gạch ngang + Giá giảm màu đỏ nổi bật
     */
    function createProductCardHTML(item) {
      const discount = calcDiscount(item.oldPrice, item.price);
      return `
        <article class="flatsome-card">
          <div class="flatsome-img-wrap cursor-pointer" onclick="openProductDetail('${item.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-circle">-${discount}%</span>` : ''}
            <img
              src="${driveImg(item.driveId)}"
              data-fallback="${driveFallback(item.driveId)}"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
              alt="${item.name}"
              loading="lazy"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <div class="text-[10.5px] text-slate-400 uppercase tracking-tight mb-0.5 truncate">${item.categoryLabel}</div>
              <h3 class="flatsome-product-title cursor-pointer hover:text-brand transition" onclick="openProductDetail('${item.id}')" title="${item.name}">
                ${item.name}
              </h3>
            </div>
            <div class="pt-1">
              <div class="flex flex-wrap items-baseline gap-x-1.5 mb-2">
                <del class="text-[11px] text-slate-400 font-normal">${formatVND(item.oldPrice)}</del>
                <ins class="no-underline text-[13px] sm:text-[14px] font-bold text-brand-sale">${formatVND(item.price)}</ins>
                <span class="text-[10.5px] text-slate-500">${item.unit}</span>
              </div>
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition whitespace-nowrap"
                >
                  Đặt xe
                </button>
                <button
                  type="button"
                  onclick="openProductDetail('${item.id}')"
                  class="py-1.5 px-2 rounded border border-slate-200 hover:border-brand hover:text-brand text-slate-600 text-[11px] sm:text-xs transition"
                  aria-label="Chi tiết ${item.name}"
                >
                  <i class="fa-regular fa-eye"></i>
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * RENDER CÁC DANH MỤC SẢN PHẨM & BÀI VIẾT TRANG CHỦ
     */
    function renderAllSections() {
      const renderGroup = (containerId, filterFn) => {
        const el = document.getElementById(containerId);
        if (!el) return;
        const list = PRODUCTS.filter(filterFn);
        el.innerHTML = list.map(createProductCardHTML).join('');
      };

      renderGroup('grid-tu-lai-4', p => p.category === 'tu-lai-4');
      renderGroup('grid-tu-lai-5', p => p.category === 'tu-lai-5');
      renderGroup('grid-tu-lai-7', p => p.category === 'tu-lai-7');
      renderGroup('grid-xe-dien', p => p.category === 'xe-dien');
      renderGroup('grid-co-tai', p => p.category === 'co-tai');
      renderGroup('grid-dich-vu', p => p.category === 'dich-vu');

      // Khởi tạo tab lọc Số sàn / Số tự động
      selectTransmissionTab('all');

      // Render Danh mục bài viết trang chủ
      const blogEl = document.getElementById('grid-blog-posts');
      if (blogEl) {
        blogEl.innerHTML = BLOG_POSTS.map(post => `
          <article class="bg-white border border-slate-200 rounded-lg overflow-hidden flex flex-col hover:shadow-md transition">
            <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden cursor-pointer" onclick="openPostDetail('${post.id}')">
              <img
                src="${driveImg(post.driveId)}"
                data-fallback="${driveFallback(post.driveId)}"
                onerror="handleImgError(this, 'Tin tức Ba Miền Tour')"
                alt="${post.title}"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3.5 flex flex-col flex-1 justify-between">
              <div>
                <div class="text-[11px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
                <h3 onclick="openPostDetail('${post.id}')" class="text-[13.5px] font-bold text-slate-800 hover:text-brand cursor-pointer leading-snug mb-1.5 line-clamp-2">
                  ${post.title}
                </h3>
                <p class="text-xs text-slate-600 leading-relaxed line-clamp-3 m-0">${post.excerpt}</p>
              </div>
              <button
                type="button"
                onclick="openPostDetail('${post.id}')"
                class="mt-3 text-left text-xs font-semibold text-brand hover:text-brand-accent"
              >
                Đọc tiếp &rarr;
              </button>
            </div>
          </article>
        `).join('');
      }
    }

    /**
     * LỌC XE SỐ SÀN / SỐ TỰ ĐỘNG / XE ĐIỆN
     */
    function selectTransmissionTab(tab) {
      document.querySelectorAll('.trans-tab-btn').forEach(btn => {
        const isActive = btn.getAttribute('data-tab') === tab;
        btn.className = isActive
          ? 'trans-tab-btn px-3 py-1.5 rounded text-xs font-semibold bg-brand text-white transition'
          : 'trans-tab-btn px-3 py-1.5 rounded text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand transition';
      });

      const selfDriveList = PRODUCTS.filter(p =>
        ['tu-lai-4', 'tu-lai-5', 'tu-lai-7', 'xe-dien'].includes(p.category)
      );

      let filtered = selfDriveList;
      if (tab === 'AT') filtered = selfDriveList.filter(p => p.transmission === 'AT');
      if (tab === 'EV') filtered = selfDriveList.filter(p => p.transmission === 'EV');

      const container = document.getElementById('grid-transmission');
      if (!container) return;

      if (tab === 'MT') {
        container.innerHTML = `
          <div class="col-span-2 md:col-span-3 lg:col-span-4 bg-white border border-slate-200 rounded-lg p-4 text-center space-y-2">
            <div class="text-xs sm:text-sm font-semibold text-slate-800">
              Ba Miền Tour hỗ trợ các dòng xe số sàn (MT) như Vios MT, Accent MT, Xpander MT, Innova MT theo yêu cầu.
            </div>
            <p class="text-xs text-slate-500 m-0">Giá ưu đãi chỉ từ <strong class="text-brand-sale">600.000₫ / ngày</strong>. Quý khách vui lòng liên hệ Zalo / Hotline 0905.446.255 hoặc gửi yêu cầu để nhận ảnh xe thực tế trống lịch.</p>
            <a href="#bao-gia-form" class="inline-block mt-1 px-4 py-2 rounded bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold">
              Đăng ký nhận báo giá xe số sàn
            </a>
          </div>
        `;
      } else {
        container.innerHTML = filtered.slice(0, 8).map(createProductCardHTML).join('');
      }
    }

    /**
     * =====================================================================
     * BANNER SLIDER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT CẢM ỨNG TRÊN ĐIỆN THOẠI)
     * =====================================================================
     */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideInterval = null;

    function updateSlider() {
      const track = document.getElementById('bannerTrack');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        dot.className = idx === currentSlide
          ? 'banner-dot w-5 h-2.5 rounded-full bg-brand-accent transition-all'
          : 'banner-dot w-2.5 h-2.5 rounded-full bg-white/50 transition-all';
      });
    }

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      updateSlider();
      restartSlideTimer();
    }

    function restartSlideTimer() {
      if (slideInterval) clearInterval(slideInterval);
      slideInterval = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSlider();
      }, 3000); // Tự trượt đúng 3 giây
    }

    /**
     * =====================================================================
     * GIỎ ĐẶT XE (CART DRAWER)
     * =====================================================================
     */
    let cart = [];

    function showToast(msg) {
      const toast = document.getElementById('toastBox');
      if (!toast) return;
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2400);
    }

    function addToCart(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${item.name}" vào giỏ đặt xe`);
    }

    function updateCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const listEl = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      if (badge) badge.textContent = totalCount;
      if (totalEl) totalEl.textContent = formatVND(totalPrice);

      if (!listEl) return;
      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-slate-400 text-xs space-y-2">
            <i class="fa-solid fa-car-side text-3xl text-slate-300"></i>
            <p class="m-0">Chưa có xe hoặc dịch vụ nào trong giỏ.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 bg-slate-50 border border-slate-200 rounded-lg p-2.5 items-center">
          <img
            src="${driveImg(item.driveId)}"
            data-fallback="${driveFallback(item.driveId)}"
            onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
            alt="${item.name}"
            class="w-16 h-12 object-cover rounded shrink-0"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 truncate">${item.name}</div>
            <div class="text-[11px] font-bold text-brand-sale">${formatVND(item.price)} <span class="text-slate-400 font-normal">${item.unit}</span></div>
            <div class="flex items-center gap-2 mt-1">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-5 h-5 rounded bg-white border border-slate-300 text-xs flex items-center justify-center">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-5 h-5 rounded bg-white border border-slate-300 text-xs flex items-center justify-center">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cartBackdrop').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cartBackdrop').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function checkoutCartToForm() {
      closeCart();
      if (cart.length > 0) {
        const carInput = document.getElementById('qCar');
        if (carInput) {
          carInput.value = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
        }
      }
      const formSec = document.getElementById('bao-gia-form');
      if (formSec) formSec.scrollIntoView({ behavior: 'smooth' });
    }

    /**
     * =====================================================================
     * MODAL CHI TIẾT XE & BÀI VIẾT
     * =====================================================================
     */
    function openProductDetail(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;
      const discount = calcDiscount(item.oldPrice, item.price);
      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-50">
            ${discount > 0 ? `<span class="flatsome-sale-circle">-${discount}%</span>` : ''}
            <img
              src="${driveImg(item.driveId)}"
              data-fallback="${driveFallback(item.driveId)}"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
              alt="${item.name}"
              class="w-full aspect-[4/3] object-cover block"
            />
          </div>
          <div class="space-y-2.5">
            <div class="text-[11px] uppercase font-semibold text-brand">${item.categoryLabel}</div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 m-0">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <del class="text-xs text-slate-400">${formatVND(item.oldPrice)}</del>
              <span class="text-lg font-extrabold text-brand-sale">${formatVND(item.price)}</span>
              <span class="text-xs text-slate-500">${item.unit}</span>
            </div>
            <p class="text-xs sm:text-[13px] text-slate-600 leading-relaxed m-0">${item.specs}</p>
            <ul class="text-xs text-slate-600 space-y-1 pl-4 m-0">
              <li>Giao nhận xe linh hoạt tại 34 Dũng Sĩ Thanh Khê hoặc tận nơi.</li>
              <li>Xe được vệ sinh, kiểm tra kỹ thuật kỹ lưỡng trước mỗi chuyến đi.</li>
              <li>Hỗ trợ tư vấn 24/7 qua Hotline &amp; Zalo: <strong>0905.446.255</strong>.</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-2">
              <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();" class="flex-1 py-2.5 px-3 rounded-md bg-brand hover:bg-brand-dark text-white text-xs font-bold">
                Thêm vào giỏ xe
              </button>
              <button type="button" onclick="quickQuoteProduct('${item.name.replace(/'/g, '')}')" class="flex-1 py-2.5 px-3 rounded-md bg-brand-accent hover:bg-brand-accentDark text-white text-xs font-bold">
                Báo giá ngay
              </button>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openPostDetail(postId) {
      const post = BLOG_POSTS.find(p => p.id === postId);
      if (!post) return;
      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="space-y-3">
          <div class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Ba Miền Tour</div>
          <h3 class="text-base sm:text-xl font-bold text-brand m-0">${post.title}</h3>
          <img
            src="${driveImg(post.driveId)}"
            data-fallback="${driveFallback(post.driveId)}"
            onerror="handleImgError(this, 'Tin tức Ba Miền Tour')"
            alt="${post.title}"
            class="w-full max-h-[300px] object-cover rounded-lg border border-slate-200"
          />
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed m-0">${post.excerpt}</p>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed m-0">${post.content}</p>
          <div class="pt-2 border-t border-slate-200 flex items-center justify-between">
            <span class="text-xs font-semibold text-slate-600">Cần hỗ trợ đặt xe ngay?</span>
            <a href="tel:0905446255" class="px-4 py-2 rounded bg-brand-accent text-white text-xs font-bold">Gọi 0905.446.255</a>
          </div>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function quickQuoteProduct(carName) {
      closeDetailModal();
      const carInput = document.getElementById('qCar');
      if (carInput) carInput.value = carName;
      document.getElementById('bao-gia-form').scrollIntoView({ behavior: 'smooth' });
    }

    /**
     * =====================================================================
     * TÌM KIẾM SẢN PHẨM TRỰC TIẾP
     * =====================================================================
     */
    function runSearch(keyword) {
      const q = (keyword || '').trim().toLowerCase();
      const section = document.getElementById('searchResultsSection');
      const grid = document.getElementById('searchResultsGrid');
      const title = document.getElementById('searchResultsTitle');

      if (!q) {
        clearSearch();
        return;
      }

      const matches = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.specs.toLowerCase().includes(q)
      );

      section.classList.remove('hidden');
      title.textContent = `Kết quả tìm kiếm cho "${keyword}" (${matches.length})`;

      if (matches.length === 0) {
        grid.innerHTML = `<div class="col-span-2 md:col-span-4 text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0905.446.255</strong> để được kiểm tra xe trống nhanh nhất.</div>`;
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }

      section.scrollIntoView({ behavior: 'smooth' });
    }

    function clearSearch() {
      document.getElementById('searchResultsSection').classList.add('hidden');
      const dInput = document.getElementById('desktopSearchInput');
      const mInput = document.getElementById('mobileSearchInput');
      if (dInput) dInput.value = '';
      if (mInput) mInput.value = '';
    }

    /**
     * =====================================================================
     * MENU ĐIỆN THOẠI
     * =====================================================================
     */
    function openDrawer() {
      document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    }

    function closeDrawer() {
      document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    function toggleMobileSub(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    /**
     * =====================================================================
     * KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
     * =====================================================================
     */
    window.addEventListener('DOMContentLoaded', () => {
      renderAllSections();
      renderCart();
      updateSlider();
      restartSlideTimer();

      // Nút điều khiển banner
      document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
      document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

      // Hỗ trợ vuốt cảm ứng (touch swipe) cho banner trên điện thoại
      const sliderBox = document.getElementById('heroSlider');
      let touchStartX = 0;
      sliderBox.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderBox.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 35) {
          goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
        }
      }, { passive: true });

      // Menu điện thoại & tìm kiếm điện thoại
      document.getElementById('mobileMenuBtn').addEventListener('click', openDrawer);
      document.getElementById('closeMobileDrawer').addEventListener('click', closeDrawer);
      document.getElementById('mobileDrawerBackdrop').addEventListener('click', closeDrawer);

      document.getElementById('mobileSearchToggle').addEventListener('click', () => {
        const wrap = document.getElementById('mobileSearchWrap');
        wrap.classList.toggle('hidden');
        if (!wrap.classList.contains('hidden')) {
          document.getElementById('mobileSearchInput').focus();
        }
      });

      // Sự kiện tìm kiếm
      document.getElementById('desktopSearchForm').addEventListener('submit', e => {
        e.preventDefault();
        runSearch(document.getElementById('desktopSearchInput').value);
        document.getElementById('searchSuggestBox').classList.add('hidden');
      });

      document.getElementById('mobileSearchForm').addEventListener('submit', e => {
        e.preventDefault();
        runSearch(document.getElementById('mobileSearchInput').value);
      });

      // Gợi ý tìm kiếm trực tiếp trên thanh tìm kiếm máy tính
      const desktopSearchInput = document.getElementById('desktopSearchInput');
      const suggestBox = document.getElementById('searchSuggestBox');
      desktopSearchInput.addEventListener('input', () => {
        const q = desktopSearchInput.value.trim().toLowerCase();
        if (q.length < 2) {
          suggestBox.classList.add('hidden');
          return;
        }
        const hits = PRODUCTS.filter(p =>
          p.name.toLowerCase().includes(q) || p.categoryLabel.toLowerCase().includes(q)
        ).slice(0, 6);

        if (hits.length === 0) {
          suggestBox.classList.add('hidden');
          return;
        }

        suggestBox.innerHTML = hits.map(item => `
          <div onclick="openProductDetail('${item.id}'); document.getElementById('searchSuggestBox').classList.add('hidden');" class="flex items-center gap-2.5 px-3 py-2 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-0">
            <img src="${driveImg(item.driveId)}" data-fallback="${driveFallback(item.driveId)}" onerror="handleImgError(this, 'Xe')" alt="${item.name}" class="w-11 h-8 object-cover rounded shrink-0" />
            <div class="min-w-0 flex-1">
              <div class="text-xs font-semibold text-slate-800 truncate">${item.name}</div>
              <div class="text-[11px] font-bold text-brand-sale">${formatVND(item.price)} ${item.unit}</div>
            </div>
          </div>
        `).join('');
        suggestBox.classList.remove('hidden');
      });

      document.addEventListener('click', e => {
        if (!e.target.closest('#desktopSearchForm') && !e.target.closest('#searchSuggestBox')) {
          suggestBox.classList.add('hidden');
        }
      });

      // Sự kiện Giỏ hàng & Modal
      document.getElementById('openCartBtn').addEventListener('click', openCart);
      document.getElementById('closeCartBtn').addEventListener('click', closeCart);
      document.getElementById('cartBackdrop').addEventListener('click', closeCart);
      document.getElementById('closeDetailModal').addEventListener('click', closeDetailModal);
      document.getElementById('detailModal').addEventListener('click', e => {
        if (e.target.id === 'detailModal') closeDetailModal();
      });

      // Xử lý Form yêu cầu báo giá (hiển thị phản hồi trực tiếp, không dùng alert)
      document.getElementById('quoteForm').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        const service = document.getElementById('qService').value;
        const car = document.getElementById('qCar').value.trim() || 'Tư vấn theo nhu cầu';

        const feedback = document.getElementById('quoteFeedback');
        feedback.innerHTML = `Cảm ơn <strong>${name}</strong>! Yêu cầu báo giá dịch vụ <strong>${service}</strong> (${car}) của quý khách đã được ghi nhận. Nhân viên Ba Miền Tour sẽ liên hệ số <strong>${phone}</strong> trong ít phút (Hotline hỗ trợ nhanh: <strong>0905.446.255</strong>).`;
        feedback.classList.remove('hidden');
        e.target.reset();
        showToast('Đã gửi yêu cầu báo giá thành công!');
      });
    });
  </script>
</body>
</html>
