<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <meta name="color-scheme" content="dark">
  <meta name="theme-color" content="#05050a">
  <title>Cây Thông Neon</title>
  <script src="noi-dung.js"></script>
  <script>
    // Cập nhật tiêu đề tab nếu noi-dung.js có khai báo tenTab
    if (window.NOI_DUNG && typeof NOI_DUNG.tenTab === 'string') {
      document.title = NOI_DUNG.tenTab;
    }
  </script>
  <style>
    html, body {
      margin: 0;
      height: 100%;
      background: #05050a;
      overflow: hidden;
    }
    #khung {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100%;   /* dự phòng cho iPhone đời cũ chưa hiểu dvh */
      height: 100dvh;
      border: 0;
      background: #05050a;
      z-index: 1;
    }
    /* Dải trong suốt 56px trên cùng để bắt sự kiện chuột/chạm thay cho iframe */
    #dai-tren {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 56px;
      z-index: 10;
      pointer-events: auto;
    }
    .thanh-chon {
      position: fixed;
      top: max(10px, env(safe-area-inset-top));
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      display: inline-flex;
      gap: 4px;
      padding: 4px;
      border-radius: 999px;
      background: rgba(20, 20, 30, .45);
      -webkit-backdrop-filter: blur(10px);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, .18);
      transition: opacity .25s ease;
    }
    /* khi mờ: không nhận chạm/bấm, tránh bấm nhầm đổi kiểu; dải 56px phía trên sẽ làm hiện lại */
    .thanh-chon.mo {
      opacity: 0;
      pointer-events: none;
    }
    .thanh-chon:focus-within {
      opacity: 1;
      pointer-events: auto;
    }
    /* cảnh báo khi không đọc được noi-dung.js */
    #loi-chu {
      position: fixed; left: 12px; right: 12px; bottom: max(12px, env(safe-area-inset-bottom));
      z-index: 30; max-width: 560px; margin: 0 auto; padding: 10px 14px; border-radius: 14px;
      background: rgba(60, 20, 30, .92); color: #fff; border: 1px solid rgba(255, 140, 140, .5);
      font: 500 13.5px/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; cursor: pointer;
    }
    .thanh-chon button {
      min-height: 34px;
      padding: 0 16px;
      border: 0;
      border-radius: 999px;
      background: transparent;
      color: rgba(255, 255, 255, .85);
      font: 500 13.5px/1 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      cursor: pointer;
      white-space: nowrap;
      transition: background-color .2s ease, color .2s ease;
    }
    .thanh-chon button[aria-pressed="true"] {
      background: rgba(255, 255, 255, .24);
      color: #fff;
      font-weight: 600;
    }
    .thanh-chon button:focus-visible {
      outline: 2px solid #fff;
      outline-offset: 2px;
    }
    @media (prefers-reduced-motion: reduce) {
      .thanh-chon, .thanh-chon button {
        transition: none;
      }
    }
  </style>
</head>
<body>
  <noscript>
    <p style="position:fixed;left:16px;right:16px;top:30%;margin:0;text-align:center;color:#fff;font:500 16px/1.6 system-ui,-apple-system,sans-serif">
      Thiệp cần chạy JavaScript. Trên iPhone hãy mở bằng <b>Safari</b> qua đường link (https://…), đừng mở trực tiếp file hay xem trước từ ứng dụng Tệp.
    </p>
  </noscript>
  <!-- thanh chọn kiểu đặt trước iframe để phím Tab tới nó trước -->
  <div id="thanh" class="thanh-chon" role="group" aria-label="Chọn kiểu cây thông">
    <button type="button" data-kieu="1" aria-pressed="true">Kiểu 1</button>
    <button type="button" data-kieu="2" aria-pressed="false">Kiểu 2</button>
  </div>
  <div id="dai-tren" aria-hidden="true"></div>
  <iframe id="khung" title="Cây thông Giáng Sinh" allow="fullscreen; autoplay"></iframe>
  <script>
    let khung = document.getElementById('khung');
    const thanh = document.getElementById('thanh');
    const daiTren = document.getElementById('dai-tren');
    const cacNut = thanh.querySelectorAll('button[data-kieu]');
    const FILE_KIEU = { 1: 'kieu-1.html', 2: 'kieu-2.html' };

    // Xác định kiểu ban đầu từ location.hash
    const hash = location.hash.toLowerCase();
    let kieuHienTai = (hash === '#2' || hash === '#kieu-2') ? 2 : 1;
    let henGioMo;

    function capNhatNut(kieu) {
      cacNut.forEach(nut => nut.setAttribute('aria-pressed', String(Number(nut.dataset.kieu) === kieu)));
    }

    function hienThanh() {
      thanh.classList.remove('mo');
      clearTimeout(henGioMo);
      henGioMo = setTimeout(() => thanh.classList.add('mo'), 4000);
    }

    // đổi kiểu bằng cách thay hẳn iframe mới: chạy được cả khi mở trực tiếp file (file://) và không làm rác lịch sử Back
    function doiKhung(kieu) {
      const moi = khung.cloneNode(false);
      moi.src = FILE_KIEU[kieu];
      khung.replaceWith(moi);
      khung = moi;
    }

    function chonKieu(kieuMoi, capNhatHash) {
      hienThanh();
      if (kieuMoi === kieuHienTai) return;
      kieuHienTai = kieuMoi;
      doiKhung(kieuMoi);
      if (capNhatHash !== false) history.replaceState(null, '', '#' + kieuMoi);
      capNhatNut(kieuMoi);
    }

    // gõ tay #1 / #2 vào thanh địa chỉ cũng đổi kiểu
    window.addEventListener('hashchange', () => {
      const h = location.hash.toLowerCase();
      chonKieu((h === '#2' || h === '#kieu-2') ? 2 : 1, false);
    });

    // noi-dung.js thiếu hoặc gõ sai dấu ngoặc kép/dấu phẩy: báo rõ thay vì im lặng hiện chữ mặc định
    if (!window.NOI_DUNG) {
      const b = document.createElement('div');
      b.id = 'loi-chu'; b.setAttribute('role', 'alert');
      b.textContent = 'Chưa đọc được file noi-dung.js nên đang hiện chữ mặc định. Hãy kiểm tra file này nằm cùng thư mục với index.html và các dấu ngoặc kép ", dấu phẩy , còn đủ. (Bấm để ẩn)';
      b.addEventListener('click', () => b.remove());
      document.body.appendChild(b);
    }

    khung.src = FILE_KIEU[kieuHienTai];
    capNhatNut(kieuHienTai);
    hienThanh();

    cacNut.forEach(nut => {
      nut.addEventListener('click', () => chonKieu(Number(nut.dataset.kieu)));
      nut.addEventListener('focus', hienThanh);
    });
    // các sự kiện ở dải 56px phía trên tự nổi bọt lên document nên chỉ cần gắn một chỗ
    ['pointermove', 'touchstart', 'keydown'].forEach(ev => document.addEventListener(ev, hienThanh, { passive: true }));
  </script>
</body>
</html>
