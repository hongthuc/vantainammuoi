<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH TM VÀ DV NĂM MUỐI | Vận Tải Bắc Nam &amp; Hàng Hóa Đà Nẵng - vantainammuoi.com</title>
  <meta name="description" content="CÔNG TY TNHH TM VÀ DV NĂM MUỐI chuyên dịch vụ vận tải Bắc Nam, vận chuyển hàng hóa, hàng siêu trường siêu trọng, xe tải chở hàng, vận chuyển container, chuyển nhà và chuyển kho xưởng trọn gói tại Đà Nẵng và toàn quốc. Hotline: 0903.585.129." />

  <!-- Ảnh thumbnail logo hiển thị khi chia sẻ đường link website (Open Graph & Twitter Card) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="CÔNG TY TNHH TM VÀ DV NĂM MUỐI" />
  <meta property="og:title" content="CÔNG TY TNHH TM VÀ DV NĂM MUỐI - vantainammuoi.com" />
  <meta property="og:description" content="Dịch vụ vận tải Bắc Nam, xe tải chở hàng, container, hàng siêu trường siêu trọng, chuyển nhà &amp; kho xưởng trọn gói. Địa chỉ: 1074 Trường Chinh, Phường An Khê, TP Đà Nẵng. Hotline: 0903.585.129." />
  <meta property="og:url" content="https://vantainammuoi.com/" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H" />
  <meta property="og:image:alt" content="Logo Công ty TNHH TM và DV Năm Muối" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH TM VÀ DV NĂM MUỐI - vantainammuoi.com" />
  <meta name="twitter:description" content="Vận tải Bắc Nam, xe tải chở hàng, vận chuyển container, chuyển nhà và kho xưởng trọn gói tại Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H" />

  <!-- Font Inter sạch đẹp, chuẩn hiển thị tiếng Việt & Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* ==========================================================================
       BẢNG MÀU THƯƠNG HIỆU THEO LOGO VẬN TẢI NĂM MUỐI (Dễ chỉnh lại trên Flatsome)
       ========================================================================== */
    :root {
      --brand-primary: #0B3A66;       /* Xanh dương đậm vận tải tin cậy */
      --brand-primary-dark: #072645;  /* Xanh đậm nền menu & banner */
      --brand-accent: #D9381E;        /* Đỏ cam nổi bật theo logo */
      --brand-accent-hover: #B82B14;
      --brand-gold: #F5B301;          /* Vàng nhấn chữ nổi trên banner đậm */
      --surface-bg: #F6F7F9;
      --border-soft: #E5E7EB;
      --text-main: #1F2937;
      --text-muted: #52606D;
    }

    /* Chống tràn viền ngang và lệch phải tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      background-color: #FFFFFF;
      color: var(--text-main);
      -webkit-font-smoothing: antialiased;
    }

    /* Khung container chuẩn: 98% màn hình trên máy tính, 100% gọn gàng trên điện thoại */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* ==========================================================================
       HEADER & DANH MỤC CHUẨN FLATSOME (KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
       ========================================================================== */
    .nav-item-link {
      white-space: nowrap;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.02em;
      line-height: 1.2;
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    /* Menu thả xuống (Dropdown) cho máy tính */
    .desktop-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s ease;
    }

    .desktop-dropdown:hover .desktop-dropdown-menu,
    .desktop-dropdown.is-open .desktop-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* ==========================================================================
       BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY
       - Máy tính: tỷ lệ đúng 1920 x 1000 px
       - Điện thoại: tỷ lệ đúng 300 x 250 px
       - Nền đậm, chữ cách xa viền, không mất chữ trên mọi thiết bị
       ========================================================================== */
    .hero-slider-wrapper {
      width: 100%;
      position: relative;
      overflow: hidden;
      background-color: var(--brand-primary-dark);
    }

    /* Điện thoại: khung đúng tỷ lệ 300 x 250 px */
    .hero-slider-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      min-height: 250px;
      max-height: 330px;
      overflow: hidden;
      background-color: var(--brand-primary-dark);
    }

    /* Máy tính: khung đúng tỷ lệ 1920 x 1000 px */
    @media (min-width: 768px) {
      .hero-slider-stage {
        aspect-ratio: 1920 / 1000;
        min-height: 380px;
        max-height: 1000px;
      }
    }

    /* Hiệu ứng trượt sang phải mượt mà giữa 2 ảnh banner kích thước bằng nhau */
    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.75s cubic-bezier(0.25, 0.8, 0.25, 1), opacity 0.65s ease;
      will-change: transform;
    }

    .hero-slide.is-active {
      transform: translateX(0%);
      opacity: 1;
      z-index: 2;
    }

    /* Slide kế tiếp chờ sẵn bên trái để trượt sang phải */
    .hero-slide.is-waiting-left {
      transform: translateX(-100%);
      opacity: 0;
      z-index: 1;
      transition: none;
    }

    /* Slide cũ trượt hẳn sang bên phải */
    .hero-slide.is-exiting-right {
      transform: translateX(100%);
      opacity: 0.9;
      z-index: 1;
    }

    /* Lớp phủ màu đậm giúp chữ luôn nổi bật và rõ nét tuyệt đối */
    .hero-dark-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(
        105deg,
        rgba(6, 24, 46, 0.92) 0%,
        rgba(10, 42, 76, 0.86) 55%,
        rgba(7, 25, 48, 0.88) 100%
      );
      z-index: 1;
    }

    /* Vùng an toàn bên trong banner: cách xa cả 4 cạnh viền trên cả điện thoại và máy tính */
    .hero-safe-inner {
      position: relative;
      z-index: 2;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 22px 26px; /* Điện thoại 300x250: chữ cách xa viền đều 4 phía */
      gap: 12px;
    }

    @media (min-width: 768px) {
      .hero-safe-inner {
        padding: 40px 68px; /* Máy tính: khoảng đệm rộng giúp chữ cách xa viền banner */
        gap: 32px;
      }
    }

    @media (min-width: 1280px) {
      .hero-safe-inner {
        padding: 56px 96px;
        gap: 48px;
      }
    }

    /* Tiêu đề section chuẩn Flatsome (đơn giản, dễ dựng lại bằng UX Builder) */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      padding-bottom: 10px;
      margin-bottom: 20px;
      position: relative;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 16px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary);
      letter-spacing: 0.02em;
      margin: 0;
      padding-bottom: 10px;
      margin-bottom: -12px;
      border-bottom: 2px solid var(--brand-accent);
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 18px;
      }
    }

    /* Card dịch vụ & bài viết chuẩn Flatsome: chữ nhỏ gọn, không cắt chữ, không tràn viền */
    .flatsome-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-radius: 8px;
      overflow: hidden;
      transition: box-shadow 0.25s ease, border-color 0.25s ease, transform 0.25s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .flatsome-card:hover {
      border-color: #CBD5E1;
      box-shadow: 0 8px 20px rgba(11, 58, 102, 0.1);
      transform: translateY(-2px);
    }

    .flatsome-card-title {
      font-size: 13px;
      line-height: 1.45;
      font-weight: 600;
      color: #1E293B;
      word-wrap: break-word;
      overflow-wrap: break-word;
      hyphens: auto;
    }

    @media (min-width: 768px) {
      .flatsome-card-title {
        font-size: 14px;
      }
    }

    .flatsome-card:hover .flatsome-card-title {
      color: var(--brand-accent);
    }

    /* Nút liên hệ nổi bật Zalo - Facebook - Hotline */
    .floating-contact-stack {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 60;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact-stack {
        right: 18px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .float-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border-radius: 9999px;
      color: #FFFFFF;
      font-weight: 600;
      font-size: 13px;
      text-decoration: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      padding: 10px;
    }

    @media (min-width: 768px) {
      .float-btn {
        padding: 9px 14px 9px 11px;
      }
    }

    .float-btn:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.28);
    }

    @keyframes softPulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(217, 56, 30, 0.55); }
      50% { box-shadow: 0 0 0 10px rgba(217, 56, 30, 0); }
    }

    .hotline-pulse {
      animation: softPulse 2.2s infinite;
    }
  </style>
</head>

<body>
  <!-- ========================================================================
       HEADER 2 HÀNG CHUẨN FLATSOME
       - Hàng trên: Logo chỉnh gọn nhỏ + Ô tìm kiếm (Không có nút Gọi ngay)
       - Hàng dưới: Danh mục 1 hàng gọn đẹp + Dropdown Dịch vụ (PC & Mobile)
       ======================================================================== -->
  <header id="site-header" class="sticky top-0 z-50 bg-white border-b border-gray-200 shadow-sm w-full">
    <!-- HÀNG 1: LOGO & THANH TÌM KIẾM -->
    <div class="site-container py-2.5 sm:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Logo nhỏ gọn + Tên thương hiệu -->
        <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 min-w-0 group" aria-label="Trang chủ Công ty TNHH TM và DV Năm Muối">
          <img
            src="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H"
            data-drive-id="1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H"
            alt="Logo Công ty TNHH TM và DV Năm Muối"
            class="h-10 sm:h-12 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
            onerror="handleDriveImageError(this, 'LOGO')"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[13px] md:text-[15px] font-extrabold tracking-tight" style="color: var(--brand-primary);">
              CÔNG TY TNHH TM VÀ DV NĂM MUỐI
            </span>
            <span class="text-[11px] font-medium text-gray-500">
              vantainammuoi.com &bull; Vận tải hàng hóa chuyên nghiệp
            </span>
          </div>
        </a>

        <!-- Ô tìm kiếm ở hàng trên + Nút mở menu trên điện thoại -->
        <div class="flex items-center justify-end gap-2 flex-1 max-w-md">
          <form id="header-search-form" class="flex items-center w-full" onsubmit="handleSearchSubmit(event)">
            <div class="relative flex w-full">
              <input
                type="text"
                id="header-search-input"
                placeholder="Tìm dịch vụ vận tải, bài viết..."
                class="w-full text-[12px] sm:text-[13px] bg-gray-50 border border-gray-300 rounded-l-lg pl-3 pr-2 py-2 text-gray-800 placeholder-gray-400 focus:outline-none focus:border-[#0B3A66] focus:bg-white transition"
                aria-label="Tìm kiếm dịch vụ"
              />
              <button
                type="submit"
                class="px-3 sm:px-4 py-2 text-white rounded-r-lg flex items-center justify-center shrink-0 transition"
                style="background-color: var(--brand-primary);"
                aria-label="Nút tìm kiếm"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 1 1 0-15 7.5 7.5 0 0 1 0 15z" />
                </svg>
              </button>
            </div>
          </form>

          <!-- Nút menu dropdown cho giao diện điện thoại -->
          <button
            id="mobile-menu-toggle"
            type="button"
            onclick="toggleMobileMenu()"
            class="lg:hidden inline-flex items-center justify-center p-2 rounded-lg border border-gray-300 text-gray-700 hover:bg-gray-100 shrink-0"
            aria-label="Mở danh mục trang web"
            aria-expanded="false"
          >
            <svg id="icon-menu-open" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
            <svg id="icon-menu-close" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- HÀNG 2: THANH DANH MỤC (MÁY TÍNH: VIẾT LIỀN TRÊN 1 HÀNG, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
    <nav class="hidden lg:block w-full" style="background-color: var(--brand-primary);" aria-label="Danh mục chính">
      <div class="site-container">
        <ul class="flex flex-wrap items-center justify-start gap-1 py-0 m-0 list-none">
          <li>
            <a href="#trang-chu" class="nav-item-link inline-flex items-center px-3.5 py-3 text-white hover:bg-[#072645] rounded-sm">
              TRANG CHỦ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="nav-item-link inline-flex items-center px-3.5 py-3 text-white hover:bg-[#072645] rounded-sm">
              GIỚI THIỆU
            </a>
          </li>
          <!-- Danh mục DỊCH VỤ có nút Dropdown trên máy tính -->
          <li class="relative desktop-dropdown" id="desktop-service-dropdown">
            <div class="flex items-center">
              <a href="#dich-vu" class="nav-item-link inline-flex items-center gap-1.5 px-3.5 py-3 text-white hover:bg-[#072645] rounded-sm">
                <span>DỊCH VỤ</span>
              </a>
              <button
                type="button"
                onclick="toggleDesktopDropdown()"
                class="text-white px-2 py-3 -ml-2 hover:bg-[#072645] rounded-sm inline-flex items-center"
                aria-label="Mở danh sách dịch vụ"
              >
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                </svg>
              </button>
            </div>
            <!-- Danh sách 7 dịch vụ thả xuống -->
            <ul class="desktop-dropdown-menu absolute left-0 top-full w-80 bg-white border border-gray-200 rounded-b-lg shadow-xl py-1.5 z-50 list-none m-0">
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(0)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E] border-b border-gray-100">Dịch vụ Vận tải Bắc Nam</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(1)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E] border-b border-gray-100">Dịch vụ vận chuyển hàng hoá</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(2)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E] border-b border-gray-100">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(3)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E] border-b border-gray-100">Dịch vụ xe tải chở hàng</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(4)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E] border-b border-gray-100">Vận chuyển container</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(5)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E] border-b border-gray-100">Dịch vụ chuyển nhà trọn gói</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(6)" class="block px-4 py-2.5 text-[13px] font-medium text-gray-700 hover:bg-blue-50 hover:text-[#D9381E]">Dịch vụ chuyển kho xưởng trọn gói</a></li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" class="nav-item-link inline-flex items-center px-3.5 py-3 text-white hover:bg-[#072645] rounded-sm">
              BẢNG GIÁ
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="nav-item-link inline-flex items-center px-3.5 py-3 text-white hover:bg-[#072645] rounded-sm">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="nav-item-link inline-flex items-center px-3.5 py-3 text-white hover:bg-[#072645] rounded-sm">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC GỌN CHO ĐIỆN THOẠI (HIỆN SẴN HÀNG NHANH + MENU DROPDOWN) -->
    <div class="lg:hidden w-full border-t border-gray-100" style="background-color: var(--brand-primary);">
      <div class="site-container py-1.5 flex items-center justify-between gap-2">
        <span class="text-[11px] font-semibold text-white/95 truncate">CÔNG TY TNHH TM VÀ DV NĂM MUỐI</span>
        <button
          type="button"
          onclick="toggleMobileMenu()"
          class="inline-flex items-center gap-1 text-[11px] font-semibold text-white bg-white/15 hover:bg-white/25 px-2.5 py-1 rounded shrink-0"
        >
          <span>DANH MỤC</span>
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
      </div>
    </div>

    <!-- MENU THẢ XUỐNG CHO ĐIỆN THOẠI -->
    <div id="mobile-menu-panel" class="lg:hidden hidden bg-white border-t border-gray-200 shadow-lg w-full">
      <div class="site-container py-2">
        <ul class="flex flex-col divide-y divide-gray-100 m-0 p-0 list-none">
          <li>
            <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 px-2 text-[13px] font-semibold text-gray-800 hover:text-[#D9381E]">TRANG CHỦ</a>
          </li>
          <li>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 px-2 text-[13px] font-semibold text-gray-800 hover:text-[#D9381E]">GIỚI THIỆU</a>
          </li>
          <li>
            <div class="flex items-center justify-between">
              <a href="#dich-vu" onclick="closeMobileMenu()" class="py-2.5 px-2 text-[13px] font-semibold text-gray-800 hover:text-[#D9381E] flex-1">DỊCH VỤ</a>
              <button
                type="button"
                onclick="toggleMobileServiceSubmenu()"
                class="p-2.5 text-gray-600 hover:text-[#0B3A66]"
                aria-label="Mở rộng danh mục con dịch vụ"
              >
                <svg id="mobile-sub-chevron" class="w-4 h-4 transition-transform duration-200" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                </svg>
              </button>
            </div>
            <!-- Danh sách 7 dịch vụ con trên điện thoại -->
            <ul id="mobile-service-submenu" class="hidden pl-4 pb-2 space-y-1 bg-gray-50 rounded-lg list-none m-0">
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(0); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Dịch vụ Vận tải Bắc Nam</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(1); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Dịch vụ vận chuyển hàng hoá</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(2); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(3); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Dịch vụ xe tải chở hàng</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(4); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Vận chuyển container</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(5); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Dịch vụ chuyển nhà trọn gói</a></li>
              <li><a href="#dich-vu" onclick="selectServiceFromMenu(6); closeMobileMenu();" class="block py-2 px-2 text-[12.5px] text-gray-700 hover:text-[#D9381E]">• Dịch vụ chuyển kho xưởng trọn gói</a></li>
            </ul>
          </li>
          <li>
            <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2.5 px-2 text-[13px] font-semibold text-gray-800 hover:text-[#D9381E]">BẢNG GIÁ</a>
          </li>
          <li>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 px-2 text-[13px] font-semibold text-gray-800 hover:text-[#D9381E]">TIN TỨC</a>
          </li>
          <li>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 px-2 text-[13px] font-semibold text-gray-800 hover:text-[#D9381E]">LIÊN HỆ</a>
          </li>
        </ul>
      </div>
    </div>
  </header>

  <main id="trang-chu" class="w-full">
    <!-- ======================================================================
         SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT SANG PHẢI 3 GIÂY
         - Máy tính: tỷ lệ chuẩn 1920 x 1000 px
         - Điện thoại: tỷ lệ chuẩn 300 x 250 px
         - Nền đậm đọc rõ chữ, toàn bộ chữ và ảnh nằm gọn bên trong, cách xa viền
         ====================================================================== -->
    <section class="w-full bg-white py-2 sm:py-3" aria-label="Banner giới thiệu dịch vụ">
      <div class="site-container">
        <div class="hero-slider-wrapper rounded-xl shadow-md">
          <div id="hero-slider-stage" class="hero-slider-stage">

            <!-- BANNER 1: VẬN TẢI BẮC NAM & HÀNG HÓA TOÀN QUỐC -->
            <div class="hero-slide is-active" data-slide-index="0">
              <img
                src="https://lh3.googleusercontent.com/d/152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                data-drive-id="152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                alt="Banner Vận tải Bắc Nam Năm Muối"
                class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
                onerror="handleDriveImageError(this, 'VAN TAI BAC NAM')"
              />
              <div class="hero-dark-overlay"></div>

              <div class="hero-safe-inner">
                <!-- Khối chữ nổi bật, cách xa viền 4 phía -->
                <div class="w-full md:w-3/5 flex flex-col justify-center text-left space-y-2 md:space-y-4">
                  <div class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest" style="color: var(--brand-gold);">
                    CÔNG TY TNHH TM VÀ DV NĂM MUỐI
                  </div>
                  <h1 class="text-[16px] sm:text-[20px] md:text-3xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                    DỊCH VỤ VẬN TẢI BẮC NAM &amp; CHỞ HÀNG TOÀN QUỐC
                  </h1>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-2xl">
                    Đội xe tải đa tải trọng chạy tuyến cố định mỗi ngày từ Đà Nẵng đi Hà Nội, TP.HCM và 63 tỉnh thành. Giao đúng hẹn – An toàn tuyệt đối – Giá cước cạnh tranh.
                  </p>
                  <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a
                      href="#bao-gia-nhanh"
                      class="inline-flex items-center justify-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg text-[11px] sm:text-xs md:text-sm font-bold text-white shadow transition"
                      style="background-color: var(--brand-accent);"
                    >
                      NHẬN BÁO GIÁ NGAY
                    </a>
                    <a
                      href="#dich-vu"
                      class="inline-flex items-center justify-center px-3 py-2 md:px-5 md:py-3 rounded-lg text-[11px] sm:text-xs md:text-sm font-semibold text-white border border-white/60 hover:bg-white/15 transition"
                    >
                      XEM DỊCH VỤ
                    </a>
                  </div>
                </div>

                <!-- Ảnh thực tế đặt gọn bên trong banner trên màn hình lớn -->
                <div class="hidden md:flex md:w-2/5 items-center justify-end">
                  <div class="w-full max-w-lg aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-[#072645]">
                    <img
                      src="https://lh3.googleusercontent.com/d/152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                      data-drive-id="152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                      alt="Xe vận tải Bắc Nam Năm Muối"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'VAN TAI BAC NAM')"
                    />
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2: CONTAINER – SIÊU TRƯỜNG SIÊU TRỌNG – CHUYỂN KHO XƯỞNG -->
            <div class="hero-slide is-waiting-left" data-slide-index="1">
              <img
                src="https://lh3.googleusercontent.com/d/1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp"
                data-drive-id="1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp"
                alt="Banner Vận chuyển container và hàng siêu trọng Năm Muối"
                class="absolute inset-0 w-full h-full object-cover object-center opacity-35"
                onerror="handleDriveImageError(this, 'VAN CHUYEN CONTAINER')"
              />
              <div class="hero-dark-overlay"></div>

              <div class="hero-safe-inner">
                <!-- Khối chữ nổi bật, cách xa viền 4 phía -->
                <div class="w-full md:w-3/5 flex flex-col justify-center text-left space-y-2 md:space-y-4">
                  <div class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest" style="color: var(--brand-gold);">
                    VANTAINAMMUOI.COM &bull; ĐÀ NẴNG
                  </div>
                  <h2 class="text-[16px] sm:text-[20px] md:text-3xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight">
                    VẬN CHUYỂN CONTAINER &amp; HÀNG SIÊU TRƯỜNG SIÊU TRỌNG
                  </h2>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-2xl">
                    Nhận vận chuyển máy móc công trình, container 20ft – 40ft, chuyển nhà và chuyển kho xưởng trọn gói chuyên nghiệp. Tư vấn nhanh 24/7 qua Hotline 0903.585.129.
                  </p>
                  <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a
                      href="#bao-gia-nhanh"
                      class="inline-flex items-center justify-center px-3.5 py-2 md:px-6 md:py-3 rounded-lg text-[11px] sm:text-xs md:text-sm font-bold text-white shadow transition"
                      style="background-color: var(--brand-accent);"
                    >
                      GỬI YÊU CẦU BÁO GIÁ
                    </a>
                    <a
                      href="#bang-gia"
                      class="inline-flex items-center justify-center px-3 py-2 md:px-5 md:py-3 rounded-lg text-[11px] sm:text-xs md:text-sm font-semibold text-white border border-white/60 hover:bg-white/15 transition"
                    >
                      XEM BẢNG GIÁ
                    </a>
                  </div>
                </div>

                <!-- Ảnh thực tế đặt gọn bên trong banner trên màn hình lớn -->
                <div class="hidden md:flex md:w-2/5 items-center justify-end">
                  <div class="w-full max-w-lg aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-[#072645]">
                    <img
                      src="https://lh3.googleusercontent.com/d/1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp"
                      data-drive-id="1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp"
                      alt="Vận chuyển container Năm Muối"
                      class="w-full h-full object-cover"
                      onerror="handleDriveImageError(this, 'VAN CHUYEN CONTAINER')"
                    />
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển slide trái / phải (nhỏ gọn, không che chữ) -->
          <button
            type="button"
            onclick="manualSlide(-1)"
            class="hidden sm:flex absolute left-2.5 top-1/2 -translate-y-1/2 z-10 w-8 h-8 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-black/65 text-white items-center justify-center transition"
            aria-label="Banner trước"
          >
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button
            type="button"
            onclick="manualSlide(1)"
            class="hidden sm:flex absolute right-2.5 top-1/2 -translate-y-1/2 z-10 w-8 h-8 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-black/65 text-white items-center justify-center transition"
            aria-label="Banner tiếp theo"
          >
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <!-- Chấm chỉ báo 2 banner -->
          <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" id="dot-0" class="w-6 h-1.5 rounded-full bg-white transition-all" aria-label="Xem banner 1"></button>
            <button type="button" onclick="goToSlide(1)" id="dot-1" class="w-2.5 h-1.5 rounded-full bg-white/45 transition-all" aria-label="Xem banner 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 2: DỊCH VỤ VẬN TẢI (CHUẨN FLATSOME - 2 CỘT TRÊN ĐIỆN THOẠI)
         - Không có nhãn dán trên thẻ dịch vụ
         - Tên dịch vụ chữ nhỏ gọn chuẩn Flatsome, không tràn viền, không mất chữ
         ====================================================================== -->
    <section id="dich-vu" class="w-full py-7 sm:py-10 bg-white">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>DỊCH VỤ VẬN TẢI NĂM MUỐI</h2>
          <span id="search-status-text" class="text-[12px] text-gray-500 hidden sm:inline">7 dịch vụ trọng điểm</span>
        </div>

        <!-- Thanh lọc nhanh kết quả tìm kiếm nếu người dùng nhập từ khóa -->
        <div id="search-filter-notice" class="hidden mb-4 p-3 rounded-lg bg-blue-50 border border-blue-200 flex items-center justify-between gap-2 text-[13px] text-gray-700">
          <span id="search-filter-message"></span>
          <button type="button" onclick="resetSearch()" class="font-semibold text-[#D9381E] hover:underline shrink-0">Xem tất cả</button>
        </div>

        <!-- Lưới sản phẩm/dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
        <div id="services-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
          <!-- Nội dung 7 dịch vụ được render tự động từ dữ liệu chuẩn bên dưới -->
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 3: GIỚI THIỆU CÔNG TY TNHH TM VÀ DV NĂM MUỐI (LAYOUT 2 CỘT UX BUILDER)
         ====================================================================== -->
    <section id="gioi-thieu" class="w-full py-8 sm:py-10 bg-[#F6F7F9] border-y border-gray-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>GIỚI THIỆU CÔNG TY TNHH TM VÀ DV NĂM MUỐI</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <!-- Cột thông tin giới thiệu -->
          <div class="lg:col-span-7 space-y-3.5 text-[13.5px] sm:text-[14.5px] text-gray-700 leading-relaxed">
            <p>
              <strong style="color: var(--brand-primary);">CÔNG TY TNHH TM VÀ DV NĂM MUỐI</strong> (Mã số thuế: <strong>0401920854</strong>, hoạt động từ năm 2018) là đơn vị chuyên nghiệp trong lĩnh vực <strong>vận tải hàng hóa bằng đường bộ</strong>, giao nhận hàng hóa và cho thuê xe tải tại thành phố Đà Nẵng và tuyến vận chuyển Bắc – Trung – Nam.
            </p>
            <p>
              Với trụ sở đặt tại <strong>1074 Trường Chinh, Phường An Khê, TP Đà Nẵng</strong> — vị trí cửa ngõ giao thông huyết mạch kết nối Quốc lộ 1A — Vận Tải Năm Muối sở hữu đội xe đa dạng từ xe tải 1.5 tấn, 2.5 tấn, 5 tấn, 8 tấn, 15 tấn, xe đầu kéo container đến xe moóc lùn chuyên chở hàng siêu trường, siêu trọng.
            </p>

            <!-- 4 cam kết đơn giản dễ dựng lại trên UX Builder (Row 4 Col) -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                <div class="text-lg font-extrabold" style="color: var(--brand-accent);">2018</div>
                <div class="text-[12px] text-gray-600 mt-0.5">Kinh nghiệm vận tải</div>
              </div>
              <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                <div class="text-lg font-extrabold" style="color: var(--brand-primary);">63 Tỉnh</div>
                <div class="text-[12px] text-gray-600 mt-0.5">Tuyến Bắc – Nam</div>
              </div>
              <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                <div class="text-lg font-extrabold" style="color: var(--brand-primary);">100%</div>
                <div class="text-[12px] text-gray-600 mt-0.5">Bảo đảm hàng hóa</div>
              </div>
              <div class="bg-white p-3 rounded-lg border border-gray-200 text-center">
                <div class="text-lg font-extrabold" style="color: var(--brand-accent);">24/7</div>
                <div class="text-[12px] text-gray-600 mt-0.5">Hỗ trợ điều xe</div>
              </div>
            </div>
          </div>

          <!-- Cột hình ảnh thực tế đội xe -->
          <div class="lg:col-span-5">
            <div class="bg-white p-2 rounded-xl border border-gray-200 shadow-sm">
              <div class="aspect-[16/10] w-full overflow-hidden rounded-lg bg-gray-100">
                <img
                  src="https://lh3.googleusercontent.com/d/1kefuO2zkgpTuD0GblMeMJygZB127IMA9"
                  data-drive-id="1kefuO2zkgpTuD0GblMeMJygZB127IMA9"
                  alt="Đội xe vận tải Công ty TNHH TM và DV Năm Muối"
                  class="w-full h-full object-cover"
                  onerror="handleDriveImageError(this, 'VAN TAI NAM MUOI')"
                />
              </div>
              <p class="text-[12px] text-gray-500 text-center mt-2 mb-0.5">
                Đội xe vận chuyển hàng hóa tại 1074 Trường Chinh, Phường An Khê, TP Đà Nẵng
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 4: BẢNG GIÁ VẬN CHUYỂN THAM KHẢO (ĐƠN GIẢN, CHUẨN FLATSOME)
         ====================================================================== -->
    <section id="bang-gia" class="w-full py-8 sm:py-10 bg-white">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>BẢNG GIÁ DỊCH VỤ VẬN TẢI THAM KHẢO</h2>
        </div>

        <div class="overflow-x-auto rounded-lg border border-gray-200">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="text-white text-[12.5px] sm:text-[13px]" style="background-color: var(--brand-primary);">
                <th class="py-3 px-3.5 font-semibold">Nhóm dịch vụ / Tuyến vận chuyển</th>
                <th class="py-3 px-3.5 font-semibold">Loại phương tiện</th>
                <th class="py-3 px-3.5 font-semibold">Đơn giá tham khảo</th>
                <th class="py-3 px-3.5 font-semibold text-right">Đăng ký</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200 text-[13px] text-gray-700 bg-white">
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3.5 font-semibold text-gray-900">Vận tải Bắc Nam (Đà Nẵng ⇄ Hà Nội / TP.HCM)</td>
                <td class="py-3 px-3.5">Xe tải 8 tấn – 15 tấn, xe ghép hàng</td>
                <td class="py-3 px-3.5 font-semibold" style="color: var(--brand-accent);">Từ 1.200đ / kg hoặc 350.000đ / khối</td>
                <td class="py-3 px-3.5 text-right"><a href="#bao-gia-nhanh" onclick="prefillQuoteService('Dịch vụ Vận tải Bắc Nam')" class="text-[#0B3A66] font-semibold hover:underline">Báo giá</a></td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3.5 font-semibold text-gray-900">Xe tải chở hàng nội thành Đà Nẵng &amp; lân cận</td>
                <td class="py-3 px-3.5">Xe tải 1.25 tấn – 5 tấn thùng bạt/kín</td>
                <td class="py-3 px-3.5 font-semibold" style="color: var(--brand-accent);">Từ 350.000đ / chuyến</td>
                <td class="py-3 px-3.5 text-right"><a href="#bao-gia-nhanh" onclick="prefillQuoteService('Dịch vụ xe tải chở hàng')" class="text-[#0B3A66] font-semibold hover:underline">Báo giá</a></td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3.5 font-semibold text-gray-900">Vận chuyển Container (Cảng Tiên Sa – Khu CN)</td>
                <td class="py-3 px-3.5">Đầu kéo Container 20ft / 40ft</td>
                <td class="py-3 px-3.5 font-semibold" style="color: var(--brand-accent);">Liên hệ theo tuyến &amp; tải trọng</td>
                <td class="py-3 px-3.5 text-right"><a href="#bao-gia-nhanh" onclick="prefillQuoteService('Vận chuyển container')" class="text-[#0B3A66] font-semibold hover:underline">Báo giá</a></td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3.5 font-semibold text-gray-900">Vận chuyển hàng siêu trường, siêu trọng</td>
                <td class="py-3 px-3.5">Moóc lùn, rơ-moóc chuyên dụng</td>
                <td class="py-3 px-3.5 font-semibold" style="color: var(--brand-accent);">Khảo sát thực tế &amp; báo giá trọn gói</td>
                <td class="py-3 px-3.5 text-right"><a href="#bao-gia-nhanh" onclick="prefillQuoteService('Dịch vụ Vận chuyển hàng siêu trường, siêu trọng')" class="text-[#0B3A66] font-semibold hover:underline">Báo giá</a></td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3.5 font-semibold text-gray-900">Chuyển nhà trọn gói &amp; Chuyển kho xưởng trọn gói</td>
                <td class="py-3 px-3.5">Xe tải + đội bốc xếp tháo lắp</td>
                <td class="py-3 px-3.5 font-semibold" style="color: var(--brand-accent);">Khảo sát miễn phí – Trọn gói không phát sinh</td>
                <td class="py-3 px-3.5 text-right"><a href="#bao-gia-nhanh" onclick="prefillQuoteService('Dịch vụ chuyển nhà trọn gói')" class="text-[#0B3A66] font-semibold hover:underline">Báo giá</a></td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="text-[12px] text-gray-500 mt-2.5">
          * Lưu ý: Giá cước thực tế phụ thuộc vào loại hàng hóa, khối lượng, quãng đường và thời điểm giao nhận. Gọi <strong>0903.585.129</strong> để nhận báo giá chính xác nhất trong 5 phút.
        </p>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 5: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ (4 ẢNH GOOGLE DRIVE)
         ====================================================================== -->
    <section id="tin-tuc" class="w-full py-8 sm:py-10 bg-[#F6F7F9] border-t border-gray-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>TIN TỨC &amp; KINH NGHIỆM VẬN TẢI</h2>
        </div>

        <!-- Danh mục các bài viết ngay ngoài trang chủ (chữ nhỏ gọn) -->
        <div class="flex flex-wrap items-center gap-2 mb-5" role="tablist" aria-label="Danh mục bài viết">
          <button type="button" onclick="filterNews('all', this)" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold text-white transition" style="background-color: var(--brand-primary);">
            Tất cả bài viết
          </button>
          <button type="button" onclick="filterNews('bac-nam', this)" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold text-gray-700 bg-white border border-gray-300 hover:border-[#0B3A66] transition">
            Vận tải Bắc Nam
          </button>
          <button type="button" onclick="filterNews('sieu-trong', this)" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold text-gray-700 bg-white border border-gray-300 hover:border-[#0B3A66] transition">
            Hàng siêu trọng &amp; Container
          </button>
          <button type="button" onclick="filterNews('chuyen-nha', this)" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold text-gray-700 bg-white border border-gray-300 hover:border-[#0B3A66] transition">
            Chuyển nhà &amp; Kho xưởng
          </button>
        </div>

        <!-- Lưới bài viết: 2 cột trên điện thoại, 4 cột trên máy tính -->
        <div id="news-grid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
          <!-- Render tự động 4 bài viết tương ứng 4 ảnh Google Drive -->
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 6: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ
         ====================================================================== -->
    <section id="bao-gia-nhanh" class="w-full py-8 sm:py-10 bg-white border-t border-gray-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>YÊU CẦU TƯ VẤN &amp; BÁO GIÁ VẬN CHUYỂN</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- Cột thông tin hỗ trợ nhanh -->
          <div class="lg:col-span-5 rounded-xl p-5 sm:p-6 text-white space-y-4" style="background-color: var(--brand-primary);">
            <h3 class="text-base sm:text-lg font-bold uppercase leading-snug">
              NHẬN BÁO GIÁ CƯỚC VẬN TẢI NHANH CHÓNG
            </h3>
            <p class="text-[13.5px] text-blue-100 leading-relaxed">
              Quý khách vui lòng điền thông tin điểm nhận hàng, điểm giao hàng và loại hàng hóa. Đội ngũ điều vận của <strong>Vận Tải Năm Muối</strong> sẽ gọi lại tư vấn phương án xe tối ưu và báo giá chi tiết hoàn toàn miễn phí.
            </p>
            <div class="space-y-2.5 pt-2 border-t border-white/15 text-[13px]">
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-[#F5B301] shrink-0">Hotline:</span>
                <a href="tel:0903585129" class="font-bold text-white hover:underline">0903.585.129</a>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-[#F5B301] shrink-0">Địa chỉ:</span>
                <span>1074 Trường Chinh, Phường An Khê, TP Đà Nẵng</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-[#F5B301] shrink-0">Website:</span>
                <span>vantainammuoi.com</span>
              </div>
              <div class="flex items-start gap-2.5">
                <span class="font-bold text-[#F5B301] shrink-0">Giờ làm việc:</span>
                <span>Thứ 2 – Chủ Nhật (07:00 – 21:00, hỗ trợ điều xe 24/7)</span>
              </div>
            </div>
          </div>

          <!-- Cột Form yêu cầu báo giá -->
          <div class="lg:col-span-7 bg-[#F6F7F9] border border-gray-200 rounded-xl p-4 sm:p-6">
            <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="q-name" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]" />
                </div>
                <div>
                  <label for="q-phone" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="q-phone" type="tel" required placeholder="VD: 0903.585.129" class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="q-service" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Chọn dịch vụ cần báo giá *</label>
                  <select id="q-service" required class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]">
                    <option value="Dịch vụ Vận tải Bắc Nam">Dịch vụ Vận tải Bắc Nam</option>
                    <option value="Dịch vụ vận chuyển hàng hoá">Dịch vụ vận chuyển hàng hoá</option>
                    <option value="Dịch vụ Vận chuyển hàng siêu trường, siêu trọng">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</option>
                    <option value="Dịch vụ xe tải chở hàng">Dịch vụ xe tải chở hàng</option>
                    <option value="Vận chuyển container">Vận chuyển container</option>
                    <option value="Dịch vụ chuyển nhà trọn gói">Dịch vụ chuyển nhà trọn gói</option>
                    <option value="Dịch vụ chuyển kho xưởng trọn gói">Dịch vụ chuyển kho xưởng trọn gói</option>
                  </select>
                </div>
                <div>
                  <label for="q-weight" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Khối lượng / Loại hàng hóa</label>
                  <input id="q-weight" type="text" placeholder="VD: 5 tấn hàng công nghiệp, 20 khối..." class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="q-from" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Điểm nhận hàng</label>
                  <input id="q-from" type="text" placeholder="VD: Đà Nẵng" class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]" />
                </div>
                <div>
                  <label for="q-to" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Điểm giao hàng</label>
                  <input id="q-to" type="text" placeholder="VD: Hà Nội / TP.HCM" class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]" />
                </div>
              </div>

              <div>
                <label for="q-note" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Ghi chú thêm</label>
                <textarea id="q-note" rows="3" placeholder="Thời gian dự kiến vận chuyển, yêu cầu nâng hạ bốc xếp..." class="w-full px-3 py-2.5 text-[13px] bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-[#0B3A66]"></textarea>
              </div>

              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                <button
                  type="submit"
                  class="w-full sm:w-auto px-6 py-2.5 rounded-lg text-[13.5px] font-bold text-white shadow transition"
                  style="background-color: var(--brand-accent);"
                >
                  GỬI YÊU CẦU BÁO GIÁ
                </button>
                <span class="text-[12px] text-gray-500">Hoặc gọi trực tiếp: <strong class="text-gray-800">0903.585.129</strong></span>
              </div>

              <!-- Hộp thông báo phản hồi ngay trên trang (không dùng alert) -->
              <div id="quote-feedback" class="hidden p-3.5 rounded-lg bg-green-50 border border-green-300 text-green-800 text-[13px] leading-relaxed"></div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 7: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGAY NGOÀI TRANG CHỦ
         ====================================================================== -->
    <section id="lien-he" class="w-full py-8 sm:py-10 bg-[#F6F7F9] border-t border-gray-200">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE FACEBOOK</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <!-- CỘT TRÁI: GOOGLE MAP 1074 TRƯỜNG CHINH, PHƯỜNG AN KHÊ, TP ĐÀ NẴNG -->
          <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-gray-200 flex items-center justify-between gap-2">
              <div class="min-w-0">
                <h3 class="text-[14px] font-bold" style="color: var(--brand-primary);">Bản đồ Google Map – Trụ sở chính</h3>
                <p class="text-[12px] text-gray-500 truncate">1074 Trường Chinh, Phường An Khê, TP Đà Nẵng</p>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=1074+Tr%C6%B0%E1%BB%9Dng+Chinh,+Ph%C6%B0%E1%BB%9Dng+An+Kh%C3%AA,+TP+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-[12px] font-semibold text-[#0B3A66] hover:underline shrink-0"
              >
                Mở bản đồ lớn
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[340px] bg-gray-100">
              <iframe
                title="Bản đồ Công ty TNHH TM và DV Năm Muối - 1074 Trường Chinh, Phường An Khê, TP Đà Nẵng"
                src="https://maps.google.com/maps?q=1074%20Tr%C6%B0%E1%BB%9Dng%20Chinh,%20Ph%C6%B0%E1%BB%9Dng%20An%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- CỘT PHẢI: FANPAGE FACEBOOK ĐƯA RA NGOÀI TRANG CHỦ -->
          <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-gray-200 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <svg class="w-5 h-5 text-[#1877F2] shrink-0" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
                </svg>
                <h3 class="text-[14px] font-bold" style="color: var(--brand-primary);">Fanpage Vận Tải Năm Muối</h3>
              </div>
              <span class="text-[11.5px] text-gray-500">Facebook chính thức</span>
            </div>

            <!-- Khung Fanpage hiển thị trực quan (dễ thay link Facebook Page Plugin trên Flatsome) -->
            <div class="p-4 flex-1 flex flex-col justify-between gap-3.5 bg-[#F8FAFC]">
              <!-- Cover + Avatar Fanpage -->
              <div class="rounded-lg overflow-hidden border border-gray-200 bg-white">
                <div class="relative h-28 w-full bg-[#0B3A66]">
                  <img
                    src="https://lh3.googleusercontent.com/d/152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                    data-drive-id="152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj"
                    alt="Ảnh bìa Fanpage Vận Tải Năm Muối"
                    class="w-full h-full object-cover opacity-75"
                    onerror="handleDriveImageError(this, 'FANPAGE NAM MUOI')"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                  <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                    <div class="w-12 h-12 rounded-lg bg-white p-1 border border-gray-200 shadow shrink-0 flex items-center justify-center">
                      <img
                        src="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H"
                        data-drive-id="1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H"
                        alt="Avatar Fanpage Năm Muối"
                        class="w-full h-full object-contain"
                        onerror="handleDriveImageError(this, 'LOGO')"
                      />
                    </div>
                    <div class="min-w-0 text-white">
                      <div class="text-[13.5px] font-bold truncate">Vận Tải Năm Muối - Đà Nẵng</div>
                      <div class="text-[11px] text-gray-200 truncate">CÔNG TY TNHH TM VÀ DV NĂM MUỐI</div>
                    </div>
                  </div>
                </div>

                <!-- Bài cập nhật gần đây trên Fanpage -->
                <div class="p-3 text-[12.5px] text-gray-700 space-y-2">
                  <p class="leading-relaxed">
                    Nhận ghép hàng, bao nguyên xe tải Bắc – Nam, chở hàng siêu trường siêu trọng, container và chuyển nhà, chuyển kho xưởng trọn gói tại Đà Nẵng.
                  </p>
                  <div class="text-[12px] text-gray-500">
                    Địa chỉ: 1074 Trường Chinh, Phường An Khê, TP Đà Nẵng &bull; ĐT: <strong>0903.585.129</strong>
                  </div>
                </div>
              </div>

              <!-- Nút tương tác Fanpage -->
              <div class="grid grid-cols-2 gap-2.5">
                <a
                  href="https://www.facebook.com/search/top?q=C%C3%94NG%20TY%20TNHH%20TM%20V%C3%80%20DV%20N%C4%82M%20MU%E1%BB%90I"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1464CC] text-white text-[12.5px] font-semibold transition"
                >
                  <span>Thích Fanpage</span>
                </a>
                <a
                  href="https://zalo.me/0903585129"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-lg bg-white border border-gray-300 hover:bg-gray-100 text-gray-800 text-[12.5px] font-semibold transition"
                >
                  <span>Nhắn tin tư vấn</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ========================================================================
       FOOTER CHUẨN FLATSOME (3 CỘT ĐƠN GIẢN, DỄ CÀI TRONG FLATSOME WIDGETS)
       ======================================================================== -->
  <footer class="w-full text-gray-200" style="background-color: var(--brand-primary-dark);">
    <div class="site-container py-9">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-7">
        <!-- Cột 1: Thông tin doanh nghiệp -->
        <div class="space-y-3">
          <div class="inline-flex items-center gap-2.5 bg-white/95 px-2.5 py-1.5 rounded-lg">
            <img
              src="https://lh3.googleusercontent.com/d/1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H"
              data-drive-id="1FZFIHvijAhbX7D9xPJpQINTIvsQiYA7H"
              alt="Logo Công ty Năm Muối"
              class="h-9 w-auto object-contain"
              onerror="handleDriveImageError(this, 'LOGO')"
            />
          </div>
          <h3 class="text-[14px] font-bold text-white uppercase">CÔNG TY TNHH TM VÀ DV NĂM MUỐI</h3>
          <ul class="space-y-1.5 text-[13px] text-gray-300 list-none p-0 m-0">
            <li>Mã số thuế: 0401920854</li>
            <li>Địa chỉ: 1074 Trường Chinh, Phường An Khê, TP Đà Nẵng</li>
            <li>Hotline / Zalo: <a href="tel:0903585129" class="text-white font-semibold hover:underline">0903.585.129</a></li>
            <li>Website: <a href="https://vantainammuoi.com" class="text-white hover:underline">vantainammuoi.com</a></li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục dịch vụ -->
        <div class="space-y-3">
          <h3 class="text-[14px] font-bold text-white uppercase border-b border-white/15 pb-2">DỊCH VỤ CHÍNH</h3>
          <ul class="space-y-1.5 text-[13px] text-gray-300 list-none p-0 m-0">
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(0)" class="hover:text-white transition">Dịch vụ Vận tải Bắc Nam</a></li>
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(1)" class="hover:text-white transition">Dịch vụ vận chuyển hàng hoá</a></li>
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(2)" class="hover:text-white transition">Dịch vụ Vận chuyển hàng siêu trường, siêu trọng</a></li>
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(3)" class="hover:text-white transition">Dịch vụ xe tải chở hàng</a></li>
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(4)" class="hover:text-white transition">Vận chuyển container</a></li>
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(5)" class="hover:text-white transition">Dịch vụ chuyển nhà trọn gói</a></li>
            <li><a href="#dich-vu" onclick="selectServiceFromMenu(6)" class="hover:text-white transition">Dịch vụ chuyển kho xưởng trọn gói</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục nhanh & Cam kết -->
        <div class="space-y-3">
          <h3 class="text-[14px] font-bold text-white uppercase border-b border-white/15 pb-2">LIÊN KẾT NHANH</h3>
          <ul class="space-y-1.5 text-[13px] text-gray-300 list-none p-0 m-0">
            <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu công ty</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá vận chuyển</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Kinh nghiệm</a></li>
            <li><a href="#bao-gia-nhanh" class="hover:text-white transition">Gửi yêu cầu báo giá</a></li>
            <li><a href="#lien-he" class="hover:text-white transition">Bản đồ &amp; Liên hệ</a></li>
          </ul>
        </div>
      </div>
    </div>
    <div class="border-t border-white/10 py-3.5 text-center text-[12px] text-gray-400">
      <div class="site-container">
        &copy; 2027 CÔNG TY TNHH TM VÀ DV NĂM MUỐI (vantainammuoi.com). Bảo lưu mọi quyền.
      </div>
    </div>
  </footer>

  <!-- ========================================================================
       BỘ NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE)
       ======================================================================== -->
  <div class="floating-contact-stack" aria-label="Nút liên hệ nhanh">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0903585129"
      target="_blank"
      rel="noopener noreferrer"
      class="float-btn bg-[#0068FF]"
      aria-label="Chat Zalo 0903.585.129"
      title="Nhắn tin Zalo 0903.585.129"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden md:inline whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/search/top?q=C%C3%94NG%20TY%20TNHH%20TM%20V%C3%80%20DV%20N%C4%82M%20MU%E1%BB%90I"
      target="_blank"
      rel="noopener noreferrer"
      class="float-btn bg-[#1877F2]"
      aria-label="Fanpage Facebook Vận Tải Năm Muối"
      title="Facebook Vận Tải Năm Muối"
    >
      <svg class="w-6 h-6 shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
      </svg>
      <span class="hidden md:inline whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0903585129"
      class="float-btn hotline-pulse"
      style="background-color: var(--brand-accent);"
      aria-label="Gọi Hotline 0903.585.129"
      title="Gọi Hotline 0903.585.129"
    >
      <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 0 0 2.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 0 1-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 0 0-1.091-.852H4.5A2.25 2.25 0 0 0 2.25 4.5v2.25Z" />
      </svg>
      <span class="hidden md:inline whitespace-nowrap">0903.585.129</span>
    </a>
  </div>

  <!-- ========================================================================
       MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT (KHÔNG DÙNG ALERT)
       ======================================================================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5" onclick="closeDetailModal(event)">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl border border-gray-200" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-4 sm:px-5 py-3.5 border-b border-gray-200 sticky top-0 bg-white z-10">
        <h3 id="modal-title" class="text-[15px] sm:text-[16px] font-bold pr-4" style="color: var(--brand-primary);">Chi tiết dịch vụ</h3>
        <button type="button" onclick="closeDetailModal()" class="p-1.5 rounded-lg text-gray-500 hover:bg-gray-100 hover:text-gray-800" aria-label="Đóng cửa sổ">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-4 sm:p-5 space-y-4">
        <div class="w-full aspect-[16/9] rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
          <img id="modal-img" src="" alt="" class="w-full h-full object-cover" />
        </div>
        <div id="modal-body" class="text-[13.5px] sm:text-[14px] text-gray-700 leading-relaxed space-y-2.5"></div>
        <div class="pt-3 border-t border-gray-200 flex flex-wrap items-center justify-between gap-2.5">
          <a href="tel:0903585129" class="inline-flex items-center justify-center px-4 py-2 rounded-lg text-[13px] font-bold text-white" style="background-color: var(--brand-primary);">
            Gọi Hotline: 0903.585.129
          </a>
          <button type="button" id="modal-quote-btn" class="inline-flex items-center justify-center px-4 py-2 rounded-lg text-[13px] font-bold text-white" style="background-color: var(--brand-accent);">
            Nhận báo giá dịch vụ này
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ========================================================================
       JAVASCRIPT ĐIỀU KHIỂN: SLIDER 3 GIÂY, DỮ LIỆU DỊCH VỤ, TIN TỨC, TÌM KIẾM
       ======================================================================== -->
  <script>
    /**
     * Hàm dự phòng thông minh cho ảnh Google Drive:
     * Bước 1: Thử đường dẫn thumbnail độ phân giải cao của Google Drive.
     * Bước 2: Nếu vẫn lỗi (mạng chặn hoặc offline), hiển thị ảnh placeholder đẹp.
     */
    function handleDriveImageError(imgElement, fallbackLabel) {
      try {
        var step = parseInt(imgElement.getAttribute('data-err-step') || '0', 10);
        var driveId = imgElement.getAttribute('data-drive-id');

        if (step === 0 && driveId) {
          imgElement.setAttribute('data-err-step', '1');
          imgElement.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
        } else if (step === 1) {
          imgElement.setAttribute('data-err-step', '2');
          var text = encodeURIComponent(fallbackLabel || 'Van Tai Nam Muoi');
          imgElement.src = 'https://placehold.co/800x500/0B3A66/FFFFFF?text=' + text;
        }
      } catch (e) {
        // Không làm gián đoạn giao diện
      }
    }

    /**
     * DỮ LIỆU 7 DỊCH VỤ CHÍNH CỦA CÔNG TY TNHH TM VÀ DV NĂM MUỐI
     * Đúng tên dịch vụ và đúng ảnh Google Drive người dùng cung cấp
     */
    var SERVICES_DATA = [
      {
        id: 0,
        name: 'Dịch vụ Vận tải Bắc Nam',
        driveId: '152QaC9NmXNG-dPzlBgVSSfWfGUm_caBj',
        shortDesc: 'Vận chuyển hàng ghép và nguyên chuyến tuyến Đà Nẵng – Hà Nội – TP.HCM cố định hàng ngày.',
        details: [
          'Lịch xe chạy hai chiều Bắc – Trung – Nam liên tục mỗi ngày, chủ động thời gian giao nhận.',
          'Nhận đa dạng mặt hàng: hàng tiêu dùng, vật liệu xây dựng, máy móc thiết bị, hàng công nghiệp.',
          'Cam kết ký nhận biên bản đầy đủ, bồi thường 100% giá trị nếu xảy ra hư hỏng do vận chuyển.'
        ]
      },
      {
        id: 1,
        name: 'Dịch vụ vận chuyển hàng hoá',
        driveId: '1a9I5XCAquVb547LIrDsR6XMX4p57MUsq',
        shortDesc: 'Giao nhận hàng hóa tận nơi, an toàn, tối ưu chi phí cho doanh nghiệp và cá nhân.',
        details: [
          'Phục vụ giao nhận tận kho bãi, công trình, khu công nghiệp tại Đà Nẵng và các tỉnh miền Trung.',
          'Đóng gói, chằng buộc chắc chắn, hỗ trợ xe nâng và đội bốc xếp chuyên nghiệp khi khách hàng yêu cầu.',
          'Xuất hóa đơn VAT đầy đủ, hợp đồng vận chuyển minh bạch, rõ ràng.'
        ]
      },
      {
        id: 2,
        name: 'Dịch vụ Vận chuyển hàng siêu trường, siêu trọng',
        driveId: '1odnJrdEFVinkJyw3Ew5NU4B0F-TlLTJG',
        shortDesc: 'Chuyên chở máy móc quá khổ, thiết bị công trình, kết cấu thép bằng rơ-moóc chuyên dụng.',
        details: [
          'Sở hữu đội xe moóc lùn, rơ-moóc rút sàn chuyên chở hàng quá khổ, quá tải trọng lượng lớn.',
          'Khảo sát tuyến đường, lập phương án vận chuyển và hỗ trợ giấy phép lưu hành đặc biệt đúng quy định.',
          'Đội ngũ tài xế giàu kinh nghiệm xử lý an toàn trên mọi địa hình đường đèo và công trình.'
        ]
      },
      {
        id: 3,
        name: 'Dịch vụ xe tải chở hàng',
        driveId: '1kefuO2zkgpTuD0GblMeMJygZB127IMA9',
        shortDesc: 'Cho thuê xe tải đa tải trọng từ 1.25 tấn đến 15 tấn chở hàng nội thành và liên tỉnh.',
        details: [
          'Đa dạng kích thước thùng xe: thùng mui bạt, thùng kín, xe có bửng nâng tiện lợi.',
          'Điều xe nhanh chóng trong vòng 30 phút khu vực Đà Nẵng và lân cận.',
          'Giá cước tính theo chuyến hoặc hợp đồng tháng tiết kiệm tối đa cho doanh nghiệp.'
        ]
      },
      {
        id: 4,
        name: 'Vận chuyển container',
        driveId: '1IDz_tVNJelmfyd8ZRmmDxe_ckz9zQwvp',
        shortDesc: 'Kéo container 20ft, 40ft từ cảng Tiên Sa đi các khu công nghiệp và liên tỉnh Bắc Nam.',
        details: [
          'Nhận kéo container hàng xuất nhập khẩu, container lạnh, container bách hóa giao đúng giờ cắt máng.',
          'Hệ thống xe đầu kéo đời mới bảo dưỡng định kỳ, định vị GPS theo dõi lộ trình trực tuyến.',
          'Chi phí cạnh tranh, hỗ trợ linh hoạt thủ tục giao nhận tại cảng.'
        ]
      },
      {
        id: 5,
        name: 'Dịch vụ chuyển nhà trọn gói',
        driveId: '1TcbFoZZpGEPdi00neyy4SLBFirHGIaPx',
        shortDesc: 'Tháo lắp, đóng gói bọc lót đồ đạc cẩn thận và vận chuyển trọn gói nhanh gọn tại Đà Nẵng.',
        details: [
          'Khảo sát thực tế và báo giá trọn gói minh bạch, cam kết không phát sinh chi phí ngoài hợp đồng.',
          'Cung cấp thùng carton, màng PE, xốp nổ bọc lót đồ điện tử, nội thất gỗ chống trầy xước.',
          'Đội ngũ nhân viên tận tâm, sắp xếp đồ đạc đúng vị trí tại nhà mới.'
        ]
      },
      {
        id: 6,
        name: 'Dịch vụ chuyển kho xưởng trọn gói',
        driveId: '1c2rBcjvbaSavpVXHNUyqTm-wIvCgWFH7',
        shortDesc: 'Di dời dây chuyền máy móc, kệ hàng và toàn bộ kho xưởng chuyên nghiệp, đúng tiến độ.',
        details: [
          'Lập kế hoạch di dời chi tiết giúp doanh nghiệp rút ngắn thời gian gián đoạn sản xuất.',
          'Trang bị đầy đủ xe cẩu, xe nâng tay, xe nâng máy và xe tải hạng nặng đáp ứng mọi quy mô xưởng.',
          'Đảm bảo an toàn lao động và an toàn tuyệt đối cho hệ thống máy móc, hàng hóa tồn kho.'
        ]
      }
    ];

    /**
     * DỮ LIỆU 4 BÀI VIẾT TIN TỨC TRANG CHỦ (4 ẢNH GOOGLE DRIVE TƯƠNG ỨNG)
     */
    var NEWS_DATA = [
      {
        id: 0,
        category: 'bac-nam',
        categoryLabel: 'Vận tải Bắc Nam',
        date: '28/12/2026',
        title: 'Kinh nghiệm gửi hàng Bắc Nam từ Đà Nẵng tiết kiệm cước và đúng tiến độ',
        driveId: '1GIp7kdWI8m7_pEpz_Z-9tkNKOEA-L4Zr',
        excerpt: 'Hướng dẫn cách đóng kiện, lựa chọn hình thức ghép hàng hoặc bao nguyên xe giúp tối ưu chi phí vận tải đường dài.',
        content: [
          'Để gửi hàng tuyến Bắc Nam từ Đà Nẵng đi Hà Nội hoặc TP.HCM đạt hiệu quả cao, doanh nghiệp nên phân loại rõ hàng nặng gọn và hàng nhẹ cồng kềnh trước khi liên hệ điều vận.',
          'Với đơn hàng dưới 5 tấn, hình thức gửi hàng ghép tại Công ty TNHH TM và DV Năm Muối giúp giảm đến 35% chi phí so với thuê nguyên chuyến mà vẫn đảm bảo lịch xe xuất bến mỗi ngày.',
          'Khách hàng cần cung cấp chính xác kích thước kiện hàng, địa chỉ giao nhận để đội ngũ báo giá nhanh và bố trí xe phù hợp ngay từ đầu.'
        ]
      },
      {
        id: 1,
        category: 'sieu-trong',
        categoryLabel: 'Hàng siêu trọng & Container',
        date: '22/12/2026',
        title: 'Quy trình vận chuyển hàng siêu trường, siêu trọng an toàn đúng quy định',
        driveId: '1Cam_LnbPrGHyBcraIeHdJVhOUYr5bPE3',
        excerpt: 'Những lưu ý quan trọng về khảo sát tuyến đường, lựa chọn moóc lùn và giấy phép lưu hành khi chở thiết bị quá khổ.',
        content: [
          'Hàng siêu trường, siêu trọng như máy xúc, dầm cầu, lò hơi công nghiệp đòi hỏi phương tiện chuyên dụng và quy trình chằng buộc nghiêm ngặt.',
          'Vận Tải Năm Muối luôn tiến hành đo đạc kích thước thực tế, khảo sát chiều cao tĩnh không cầu cống và lập phương án hộ tống an toàn trước khi lăn bánh.',
          'Liên hệ hotline 0903.585.129 để được kỹ thuật viên vận tải tư vấn giải pháp chở hàng dự án tối ưu nhất.'
        ]
      },
      {
        id: 2,
        category: 'bac-nam',
        categoryLabel: 'Vận tải Bắc Nam',
        date: '15/12/2026',
        title: 'Cách chọn tải trọng xe tải chở hàng phù hợp cho doanh nghiệp tại Đà Nẵng',
        driveId: '1sF5m0HRc_ViwrlhQJl_P3DjMtk_3rUS9',
        excerpt: 'Phân biệt kích thước thùng xe 1.5 tấn, 2.5 tấn, 5 tấn và 8 tấn để chở hết lượng hàng trong 1 chuyến duy nhất.',
        content: [
          'Việc chọn sai tải trọng xe tải thường gây lãng phí cước phí hoặc phải tăng chuyến không cần thiết. Trong nội thành Đà Nẵng, xe tải dưới 2.5 tấn dễ dàng di chuyển vào nhiều tuyến đường nhỏ.',
          'Đối với hàng hóa cồng kềnh hoặc chuyển hàng liên tỉnh, xe tải thùng dài 6m – 9.5m giúp tối ưu thể tích chứa hàng và bảo vệ hàng hóa tốt hơn dưới thời tiết mưa nắng miền Trung.'
        ]
      },
      {
        id: 3,
        category: 'chuyen-nha',
        categoryLabel: 'Chuyển nhà & Kho xưởng',
        date: '08/12/2026',
        title: 'Lưu ý quan trọng khi chuyển kho xưởng trọn gói không gián đoạn sản xuất',
        driveId: '1yVINs1BNg7dOgWZHmMinW35y8wIBbfo3',
        excerpt: 'Lập danh mục thiết bị, đánh số thứ tự kiện hàng và sắp xếp xe nâng – xe tải đồng bộ khi di dời nhà xưởng.',
        content: [
          'Di dời kho xưởng là công việc đòi hỏi sự phối hợp nhịp nhàng giữa tháo dỡ, phân loại hàng tồn và vận chuyển lắp đặt tại địa điểm mới.',
          'Công ty TNHH TM và DV Năm Muối cung cấp trọn gói từ nhân công bốc xếp, xe nâng hạ đến đội xe tải đa trọng tải, giúp doanh nghiệp hoàn tất di dời nhanh gọn và an toàn tuyệt đối.'
        ]
      }
    ];

    /**
     * Render lưới 7 dịch vụ chuẩn Flatsome (2 cột mobile, 4 cột desktop, KHÔNG nhãn dán)
     */
    function renderServices(list) {
      var grid = document.getElementById('services-grid');
      if (!grid) return;

      if (!list || list.length === 0) {
        grid.innerHTML = '<div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-8 text-gray-500 text-[13.5px]">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</div>';
        return;
      }

      var html = list.map(function (item) {
        return (
          '<article class="flatsome-card cursor-pointer" onclick="openServiceModal(' + item.id + ')">' +
            '<div class="w-full aspect-[4/3] bg-gray-100 overflow-hidden">' +
              '<img ' +
                'src="https://lh3.googleusercontent.com/d/' + item.driveId + '" ' +
                'data-drive-id="' + item.driveId + '" ' +
                'alt="' + item.name + '" ' +
                'loading="lazy" ' +
                'class="w-full h-full object-cover transition-transform duration-300 hover:scale-105" ' +
                'onerror="handleDriveImageError(this, \'' + item.name.replace(/'/g, '') + '\')" ' +
              '/>' +
            '</div>' +
            '<div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between gap-2">' +
              '<div>' +
                '<h3 class="flatsome-card-title">' + item.name + '</h3>' +
                '<p class="hidden sm:block text-[12px] text-gray-500 mt-1.5 leading-relaxed">' + item.shortDesc + '</p>' +
              '</div>' +
              '<div class="pt-1.5 border-t border-gray-100 flex items-center justify-between gap-1">' +
                '<span class="text-[11.5px] sm:text-[12px] font-semibold" style="color: var(--brand-accent);">Liên hệ báo giá</span>' +
                '<span class="text-[11px] sm:text-[12px] font-medium text-[#0B3A66]">Chi tiết &rarr;</span>' +
              '</div>' +
            '</div>' +
          '</article>'
        );
      }).join('');

      grid.innerHTML = html;
    }

    /**
     * Render danh sách bài viết tin tức trang chủ (2 cột mobile, 4 cột desktop, KHÔNG nhãn dán)
     */
    function renderNews(list) {
      var grid = document.getElementById('news-grid');
      if (!grid) return;

      var html = list.map(function (post) {
        return (
          '<article class="flatsome-card cursor-pointer" onclick="openNewsModal(' + post.id + ')">' +
            '<div class="w-full aspect-[16/10] bg-gray-100 overflow-hidden">' +
              '<img ' +
                'src="https://lh3.googleusercontent.com/d/' + post.driveId + '" ' +
                'data-drive-id="' + post.driveId + '" ' +
                'alt="' + post.title + '" ' +
                'loading="lazy" ' +
                'class="w-full h-full object-cover transition-transform duration-300 hover:scale-105" ' +
                'onerror="handleDriveImageError(this, \'TIN TUC VAN TAI\')" ' +
              '/>' +
            '</div>' +
            '<div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between gap-2">' +
              '<div>' +
                '<div class="text-[11px] text-gray-400 mb-1">' + post.date + ' &bull; ' + post.categoryLabel + '</div>' +
                '<h3 class="flatsome-card-title">' + post.title + '</h3>' +
                '<p class="hidden sm:block text-[12px] text-gray-500 mt-1.5 leading-relaxed">' + post.excerpt + '</p>' +
              '</div>' +
              '<div class="text-[11.5px] sm:text-[12px] font-semibold text-[#0B3A66]">Đọc bài viết &rarr;</div>' +
            '</div>' +
          '</article>'
        );
      }).join('');

      grid.innerHTML = html;
    }

    /**
     * Lọc bài viết theo danh mục trên trang chủ
     */
    function filterNews(category, btnEl) {
      var buttons = document.querySelectorAll('.news-cat-btn');
      buttons.forEach(function (b) {
        b.style.backgroundColor = '#FFFFFF';
        b.classList.remove('text-white');
        b.classList.add('text-gray-700', 'border', 'border-gray-300');
      });

      if (btnEl) {
        btnEl.style.backgroundColor = 'var(--brand-primary)';
        btnEl.classList.remove('text-gray-700', 'border', 'border-gray-300');
        btnEl.classList.add('text-white');
      }

      if (category === 'all') {
        renderNews(NEWS_DATA);
      } else {
        var filtered = NEWS_DATA.filter(function (p) { return p.category === category; });
        renderNews(filtered);
      }
    }

    /**
     * ======================================================================
     * SLIDER 2 BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY (3000ms)
     * ======================================================================
     */
    var currentSlide = 0;
    var totalSlides = 2;
    var slideTimer = null;
    var isSliding = false;

    function updateSlideDots(activeIdx) {
      for (var i = 0; i < totalSlides; i++) {
        var dot = document.getElementById('dot-' + i);
        if (!dot) continue;
        if (i === activeIdx) {
          dot.className = 'w-6 h-1.5 rounded-full bg-white transition-all';
        } else {
          dot.className = 'w-2.5 h-1.5 rounded-full bg-white/45 transition-all';
        }
      }
    }

    /**
     * Chuyển slide với hiệu ứng trượt sang phải (ảnh mới đi từ trái trượt sang phải)
     */
    function transitionToSlide(nextIndex) {
      if (isSliding || nextIndex === currentSlide) return;
      isSliding = true;

      var slides = document.querySelectorAll('#hero-slider-stage .hero-slide');
      var outgoing = slides[currentSlide];
      var incoming = slides[nextIndex];

      if (!outgoing || !incoming) {
        isSliding = false;
        return;
      }

      // Đặt slide mới ở mép trái trước khi kích hoạt trượt sang phải
      incoming.classList.remove('is-active', 'is-exiting-right');
      incoming.classList.add('is-waiting-left');

      // Ép trình duyệt cập nhật vị trí ban đầu rồi mới chạy transition trượt sang phải
      void incoming.offsetWidth;

      outgoing.classList.remove('is-active');
      outgoing.classList.add('is-exiting-right');

      incoming.classList.remove('is-waiting-left');
      incoming.classList.add('is-active');

      currentSlide = nextIndex;
      updateSlideDots(currentSlide);

      setTimeout(function () {
        outgoing.classList.remove('is-exiting-right');
        outgoing.classList.add('is-waiting-left');
        isSliding = false;
      }, 780);
    }

    function startAutoSlide() {
      stopAutoSlide();
      slideTimer = setInterval(function () {
        var nextIndex = (currentSlide + 1) % totalSlides;
        transitionToSlide(nextIndex);
      }, 3000); // Tự trượt sang phải mỗi 3 giây
    }

    function stopAutoSlide() {
      if (slideTimer) {
        clearInterval(slideTimer);
        slideTimer = null;
      }
    }

    function manualSlide(step) {
      stopAutoSlide();
      var nextIndex = (currentSlide + step + totalSlides) % totalSlides;
      transitionToSlide(nextIndex);
      startAutoSlide();
    }

    function goToSlide(index) {
      stopAutoSlide();
      transitionToSlide(index);
      startAutoSlide();
    }

    /**
     * Điều khiển Menu trên điện thoại và Dropdown Dịch vụ trên máy tính
     */
    function toggleMobileMenu() {
      var panel = document.getElementById('mobile-menu-panel');
      var openIcon = document.getElementById('icon-menu-open');
      var closeIcon = document.getElementById('icon-menu-close');
      var btn = document.getElementById('mobile-menu-toggle');
      if (!panel) return;

      var isHidden = panel.classList.contains('hidden');
      if (isHidden) {
        panel.classList.remove('hidden');
        openIcon.classList.add('hidden');
        closeIcon.classList.remove('hidden');
        btn.setAttribute('aria-expanded', 'true');
      } else {
        panel.classList.add('hidden');
        openIcon.classList.remove('hidden');
        closeIcon.classList.add('hidden');
        btn.setAttribute('aria-expanded', 'false');
      }
    }

    function closeMobileMenu() {
      var panel = document.getElementById('mobile-menu-panel');
      var openIcon = document.getElementById('icon-menu-open');
      var closeIcon = document.getElementById('icon-menu-close');
      var btn = document.getElementById('mobile-menu-toggle');
      if (panel) panel.classList.add('hidden');
      if (openIcon) openIcon.classList.remove('hidden');
      if (closeIcon) closeIcon.classList.add('hidden');
      if (btn) btn.setAttribute('aria-expanded', 'false');
    }

    function toggleMobileServiceSubmenu() {
      var sub = document.getElementById('mobile-service-submenu');
      var chev = document.getElementById('mobile-sub-chevron');
      if (!sub) return;
      sub.classList.toggle('hidden');
      if (chev) chev.classList.toggle('rotate-180');
    }

    function toggleDesktopDropdown() {
      var dd = document.getElementById('desktop-service-dropdown');
      if (dd) dd.classList.toggle('is-open');
    }

    /**
     * Chọn dịch vụ từ menu dropdown -> mở chi tiết & cuộn tới khu dịch vụ
     */
    function selectServiceFromMenu(serviceId) {
      var dd = document.getElementById('desktop-service-dropdown');
      if (dd) dd.classList.remove('is-open');
      setTimeout(function () {
        openServiceModal(serviceId);
      }, 220);
    }

    /**
     * Mở modal chi tiết dịch vụ
     */
    function openServiceModal(serviceId) {
      var item = SERVICES_DATA.find(function (s) { return s.id === serviceId; });
      if (!item) return;

      var modal = document.getElementById('detail-modal');
      var title = document.getElementById('modal-title');
      var img = document.getElementById('modal-img');
      var body = document.getElementById('modal-body');
      var quoteBtn = document.getElementById('modal-quote-btn');

      title.textContent = item.name;
      img.setAttribute('data-err-step', '0');
      img.setAttribute('data-drive-id', item.driveId);
      img.src = 'https://lh3.googleusercontent.com/d/' + item.driveId;
      img.alt = item.name;
      img.onerror = function () { handleDriveImageError(img, item.name); };

      var detailsHtml = '<p class="font-medium text-gray-800">' + item.shortDesc + '</p><ul class="list-disc pl-5 space-y-1.5">';
      item.details.forEach(function (line) {
        detailsHtml += '<li>' + line + '</li>';
      });
      detailsHtml += '</ul>';
      body.innerHTML = detailsHtml;

      quoteBtn.onclick = function () {
        closeDetailModal();
        prefillQuoteService(item.name);
      };

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    /**
     * Mở modal đọc chi tiết bài viết tin tức
     */
    function openNewsModal(newsId) {
      var post = NEWS_DATA.find(function (n) { return n.id === newsId; });
      if (!post) return;

      var modal = document.getElementById('detail-modal');
      var title = document.getElementById('modal-title');
      var img = document.getElementById('modal-img');
      var body = document.getElementById('modal-body');
      var quoteBtn = document.getElementById('modal-quote-btn');

      title.textContent = post.title;
      img.setAttribute('data-err-step', '0');
      img.setAttribute('data-drive-id', post.driveId);
      img.src = 'https://lh3.googleusercontent.com/d/' + post.driveId;
      img.alt = post.title;
      img.onerror = function () { handleDriveImageError(img, 'TIN TUC NAM MUOI'); };

      var contentHtml = '<div class="text-[12px] text-gray-500">Ngày đăng: ' + post.date + ' &bull; Chuyên mục: ' + post.categoryLabel + '</div>';
      post.content.forEach(function (p) {
        contentHtml += '<p>' + p + '</p>';
      });
      body.innerHTML = contentHtml;

      quoteBtn.onclick = function () {
        closeDetailModal();
        prefillQuoteService('Dịch vụ Vận tải Bắc Nam');
      };

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      var modal = document.getElementById('detail-modal');
      if (modal) {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    /**
     * Điền sẵn tên dịch vụ vào form báo giá và cuộn xuống form
     */
    function prefillQuoteService(serviceName) {
      var select = document.getElementById('q-service');
      if (select) {
        for (var i = 0; i < select.options.length; i++) {
          if (select.options[i].value === serviceName) {
            select.selectedIndex = i;
            break;
          }
        }
      }
      var section = document.getElementById('bao-gia-nhanh');
      if (section) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    /**
     * Tìm kiếm dịch vụ từ thanh tìm kiếm hàng trên của Header
     */
    function handleSearchSubmit(event) {
      event.preventDefault();
      var input = document.getElementById('header-search-input');
      var query = (input ? input.value : '').trim().toLowerCase();
      var notice = document.getElementById('search-filter-notice');
      var msg = document.getElementById('search-filter-message');

      if (!query) {
        resetSearch();
        return;
      }

      var filtered = SERVICES_DATA.filter(function (item) {
        return (
          item.name.toLowerCase().indexOf(query) !== -1 ||
          item.shortDesc.toLowerCase().indexOf(query) !== -1
        );
      });

      renderServices(filtered);
      if (notice && msg) {
        msg.innerHTML = 'Kết quả tìm kiếm cho <strong>"' + input.value.trim() + '"</strong>: tìm thấy <strong>' + filtered.length + '</strong> dịch vụ.';
        notice.classList.remove('hidden');
      }

      var sec = document.getElementById('dich-vu');
      if (sec) sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function resetSearch() {
      var input = document.getElementById('header-search-input');
      var notice = document.getElementById('search-filter-notice');
      if (input) input.value = '';
      if (notice) notice.classList.add('hidden');
      renderServices(SERVICES_DATA);
    }

    /**
     * Xử lý gửi Form yêu cầu báo giá trang chủ
     */
    function handleQuoteSubmit(event) {
      event.preventDefault();
      var name = document.getElementById('q-name').value.trim();
      var phone = document.getElementById('q-phone').value.trim();
      var service = document.getElementById('q-service').value;
      var feedback = document.getElementById('quote-feedback');

      if (!name || !phone) return;

      feedback.innerHTML =
        '<strong>Cảm ơn ' + name + '!</strong> Yêu cầu báo giá <strong>' + service + '</strong> của bạn đã được tiếp nhận. ' +
        'Bộ phận điều vận <strong>CÔNG TY TNHH TM VÀ DV NĂM MUỐI</strong> sẽ liên hệ số <strong>' + phone + '</strong> trong ít phút (Hotline: <strong>0903.585.129</strong>).';
      feedback.classList.remove('hidden');

      document.getElementById('quote-form').reset();
    }

    /**
     * Hỗ trợ vuốt cảm ứng trên điện thoại cho Slider Banner
     */
    function initTouchSwipe() {
      var stage = document.getElementById('hero-slider-stage');
      if (!stage) return;
      var startX = 0;

      stage.addEventListener('touchstart', function (e) {
        if (e.touches && e.touches.length > 0) startX = e.touches[0].clientX;
      }, { passive: true });

      stage.addEventListener('touchend', function (e) {
        if (!e.changedTouches || e.changedTouches.length === 0) return;
        var diffX = e.changedTouches[0].clientX - startX;
        if (Math.abs(diffX) > 40) {
          manualSlide(diffX > 0 ? 1 : -1);
        }
      }, { passive: true });
    }

    // Khởi tạo toàn bộ giao diện khi trang tải xong
    window.onload = function () {
      renderServices(SERVICES_DATA);
      renderNews(NEWS_DATA);
      startAutoSlide();
      initTouchSwipe();
    };
  </script>
</body>
</html>
