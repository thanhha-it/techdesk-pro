# Changelog — TechDesk Pro

Tài liệu lưu trữ toàn bộ lịch sử cập nhật, tính năng mới và sửa lỗi của **TechDesk Pro** để đồng bộ lên website tải chính thức.

---

## [2026-12-24]
### Sửa lỗi (Fixed)
- **Khóa menu & Xóa sạch màn hình khi chuyển mục (`Launcher.cs`):**
  - Bổ sung 4 nút mới (`btnFixStore`, `btnRepairPst`, `btnDowngradeBios`, `btnFortiGate`) vào `SetScanButtonsEnabled` để toàn bộ menu trái được khóa đồng nhất khi đang quét/thực thi.
  - Bổ sung `rtbOutput.Clear()`, `rtbOutput.Refresh()` và ẩn cột QR + toàn bộ nút thao tác cũ trong `TriggerAction` (và reset `lblPct` trong `TriggerScan`) để mỗi khi chuyển sang mục khác luôn sạch sẽ trước khi chạy lệnh mới.
- **Chuyển Zalo sang ổ khác (`ENOENT: mkdir ZaloData`):** Khắc phục lỗi JavaScript khi mở Zalo sau khi chuyển dữ liệu sang ổ `D:\`:
  - Sửa lỗi thừa dấu ngoặc kép ở lệnh `robocopy.exe` và luôn tạo trước thư mục đích (`New-Item -ItemType Directory`) trước khi copy để tránh tình trạng thư mục rỗng không được tạo trên ổ đích.
  - Chuyển sang dùng NTFS Directory Junction (`mklink /J`) thay cho `mklink /D` để Electron/Node.js của Zalo tương thích hoàn toàn, và kiểm tra tồn tại cả thư mục đích lẫn link trước khi xóa bản backup.
  - Tắt triệt để mọi tiến trình Zalo (kể cả tiến trình nền theo đường dẫn `*\Zalo\*`) trước khi di chuyển dữ liệu để tránh lỗi khóa file `Access is denied`.
  - Tự động phát hiện và sửa lại nếu trước đó đã tạo nhầm liên kết lỗi (dangling symlink).

---

## [2026-12-23]
### Tính năng mới (Added)
- **Repair File .PST (Outlook ScanPST):** Thêm nút **Repair File .PST (Outlook)** trong nhóm **Sửa Nhanh / Quick Repair**, tự động quét Registry và các thư mục Office (2003–365, x86/x64, Click-to-Run & MSI) để tìm `SCANPST.EXE` (kèm tùy chọn duyệt thủ công nếu cài đường dẫn riêng) và nhắc/đóng Outlook an toàn trước khi sửa file `.pst`.

### Sửa lỗi (Fixed)
- **Giải mã phiên bản Key BIOS OEM:** Bổ sung fallback giải mã trực tiếp qua `pidgenx.dll` (`pkeyconfig.xrm-ms` và `pkeyconfig-downlevel.xrm-ms`) khi `OA3xOriginalProductKeyDescription` từ WMI/CIM trả về rỗng (thường gặp với key Windows 8/8.1 OEM hoặc máy đã nâng cấp bản quyền), giúp luôn hiển thị rõ `Bản quyền BIOS: ...`.
- **Lỗi `[ERR] Get-MpPreference` (0x800106ba):** Bổ sung kiểm tra `Get-Command Get-MpPreference` và `-ErrorAction Stop` trong khối `try/catch` (cùng `-ErrorAction SilentlyContinue` cho `Get-ScheduledTask`) trong `Check-MSLicense.ps1` để không còn hiện dòng đỏ `[ERR]` khi Windows Defender bị tắt hoặc không có trên máy.
- **Test Lỗi RAM (`mdsched.exe`):** Khắc phục lỗi bấm nút **Test Lỗi RAM (mdsched)** không có phản hồi khi tiến trình chạy ở chế độ 32-bit (WOW64) trên Windows 64-bit. Bổ sung hàm `LaunchSystem32Tool` ưu tiên gọi `Sysnative\mdsched.exe` với `UseShellExecute = false` (kèm fallback qua `Sysnative\cmd.exe` và thông báo lỗi rõ ràng thay vì bỏ qua im lặng). Áp dụng đồng thời cho cả bản `.EXE` và bản `TechDesk-Online.ps1` (`irm`).

### Website & SEO (Added / Improved)
- **Hiển thị Lượt tải & Lượt truy cập:** Tích hợp bộ đếm thực tế qua `abacus.jasoncameron.dev` trên trang Home, bảng Download và thanh bên trái.
- **Tối ưu SEO:** Bổ sung `meta description`, `keywords`, `canonical`, Open Graph / Twitter Card, JSON-LD `SoftwareApplication`, `robots.txt`, `sitemap.xml` và file xác minh Google Search Console (`google0bfe2c880ab9a0e5.html`).
- **Changelog:** Lưu trữ `CHANGELOG.md` và đồng bộ đầy đủ lên tab Changelog của website.

---

## [2026-12-22]
### Tính năng mới & Cải tiến (Added / Improved)
- **Cấu Hình FortiGate CLI:** Bổ sung popup chỉnh IP/tài khoản, đưa kịch bản **PPPoE** lên đầu, tự động bật sáng ô nhập liệu theo kịch bản, dùng giá trị mẫu chung.
- **Fix MS Store & App UWP:** Thêm nút sửa lỗi Microsoft Store / ứng dụng UWP bị treo logo hoặc không mở được (kèm `Fix-MSStore-UWP.bat`).
- **Giao diện & Tài liệu:** Sửa căn lề icon menu trái trong `Launcher.cs`, bổ sung tài liệu hướng dẫn sử dụng dạng `.CHM` (`TechDesk-Pro-Help.html`) và tích hợp ngay trên website.
- **Bản quyền & Backup:** Đồng bộ 100% báo cáo Screen / TXT / Word / PDF; hoàn thiện **Full Backup (Trước Cài Win)** 11 mục (Outlook 2003–365, OST→PST, SQL Server, Drivers, AppData & Keys, Thuế/HTKK/FAST, Web Pass & Links, Thư mục cá nhân, Mạng, Máy In, Fonts) và **Restore Sau Cài Win**.

---

## [2026-12-21]
### Tính năng mới & Tương thích (Added / Improved)
- **Hỗ trợ Windows Server:** Tương thích đầy đủ PowerShell 4.0+ trên Windows Server (ép `[Console]::Out.WriteLine` UTF-8 khi chạy `-GuiMode`).
- **Kiểm tra bản quyền chuyên sâu:** Giải mã đúng phiên bản Windows từ Key BIOS OEM (`OA3xOriginalProductKeyDescription`), phát hiện lệch Key BIOS vs Key đang cài, phát hiện Massgrave / Ohook `sppc.dll` / KMS lậu.
- **Hạ Win về Key BIOS OEM:** Bổ sung công cụ đưa Windows về đúng phiên bản bản quyền gốc theo Key BIOS OEM.
- **Bảo vệ & Đóng gói:** Đóng gói `TechDesk-Pro.exe` bằng AES-256-CBC + Obfuscar (`Build-Protected.ps1`) và xuất bản `TechDesk-Online.ps1` (`Build-Online.ps1`).

---

## [2026-12-19] — Khởi tạo TechDesk Pro (v2026.12)
- Ra mắt bộ công cụ **IT Audit & Helpdesk** tất-cả-trong-một:
  - **Kiểm tra hệ thống:** Phần cứng & SSD S.M.A.R.T, Bản quyền Win/Office, Quét toàn bộ + QR, BSOD & Minidump + QR, Driver & OEM, BitLocker + Mở khóa, Test Ngoại Vi 11 mục (`HardwareTestForm.cs`), Xem Pass Wi-Fi.
  - **Sửa nhanh / Quick Repair:** Sửa Win (DISM/SFC), Reset Mạng/DNS, Fix Máy In & Driver, Dọn Rác Ổ C, Tối Ưu Win, Chuyển Zalo & Thunderbird sang ổ khác (`robocopy` + `mklink /D`), Fix Remote Desktop (CredSSP/LSA/NLA), Vào BIOS/Boot.
  - **Xuất báo cáo:** Copy Tóm Tắt Zalo, xuất TXT / WORD / PDF / ALL.
