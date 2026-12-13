<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
  <img src="images/logo.png" width="420" alt="Aiden Revit Tools">
</picture>

# Aiden Revit Tools

**Bộ công cụ Revit cho kỹ sư kết cấu và kiến trúc: thép, bản vẽ, khối lượng, nối CAD và ETABS, hơn 300 lệnh.**

Revit 2023 – 2027 · Một bộ cài cho mọi phiên bản · Tự cập nhật · Dùng thử 30 ngày

![Phiên bản](https://img.shields.io/github/v/release/Aiden-Phan/AidenRevitTools-Releases?label=Phi%C3%AAn%20b%E1%BA%A3n&style=for-the-badge&color=2563eb)
![Revit 2023–2027](https://img.shields.io/badge/Revit-2023%20%E2%80%93%202027-1c75bc?style=for-the-badge)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078d4?style=for-the-badge)
![Lượt tải](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAiden-Phan%2FAidenRevitTools-Releases%2Fbadges%2Fdownloads.json&style=for-the-badge&cacheSeconds=3600)

<a href="https://github.com/Aiden-Phan/AidenRevitTools-Releases/releases/latest/download/AidenRevitTools_Setup.exe"><img src="assets/download-setup.svg" height="80" alt="Tải bộ cài (AidenRevitTools_Setup.exe)"></a>

</div>

---

## Tổng quan

| | |
|---|---|
| 🔩 **Thép kết cấu** | Dầm, cột, vách, lõi, sàn, móng, cầu thang, tường chắn, biên vách, mũ cột sàn nấm: nhập thông số, dựng thép 3D. |
| 📐 **Bản vẽ** | Dim, tag, mặt cắt, bản vẽ cột và móng lên sheet, bảng thống kê thép, xuất PDF và CAD hàng loạt. |
| 🔁 **CAD và ETABS** | Dựng trục, cột, dầm, cọc, móng, tường từ bản vẽ CAD; đọc và đẩy mô hình ETABS. |
| 📊 **Khối lượng** | Bê tông, cốp pha, đào đất, hàm lượng thép, tối ưu cắt cây, dự toán BOQ, xuất Excel. |
| 🏠 **Kiến trúc** | Vữa trát, sàn và trần theo phòng, lát và ốp gạch 3D, len chân tường, lanh tô cửa. |
| 🤖 **Aiden AI** | Khung chat tra cứu TCVN và kiểm tra mô hình; máy chủ MCP cho AI bên ngoài điều khiển Revit. |
| 🔒 **Cập nhật an toàn** | Tự báo bản mới; chỉ cài bản có chữ ký số của tác giả. |

Sau khi cài, Revit có thêm ba tab ribbon: **Aiden GEN** (công cụ chung, dựng hình, bản vẽ, quản lý), **Aiden STR** (kết cấu và thép) và **Aiden ARC** (hoàn thiện kiến trúc).

## Thép kết cấu (tab Aiden STR)

Mỗi loại cấu kiện có một hộp thoại riêng: chọn cấu kiện, nhập đường kính, khoảng cách, lớp bảo vệ, rồi dựng thép 3D. Cấu hình lưu lại được để dùng cho cả dự án.

![Thép cột (Column Rebar)](images/column-rebar.png)

| Nhóm | Lệnh |
|---|---|
| **Dầm** | Beam Rebar, Thép Dầm Toàn Tuyến, Thép Dầm Cong 3D, Tối Ưu Nối Dầm 3D |
| **Cột và vách** | Column Rebar, Circular Column, Wall Rebar, Core Wall Rebar, Boundary Elements, Retaining Wall |
| **Sàn** | Slab Rebar, Floor Cap Rebar, Opening Rebar, Neo Thép Vào Dầm, Gập Thép Chênh Cốt Sàn, Thép Chân Chó và Con Kê U 3D, Sàn Phẳng Rỗng |
| **Móng và cầu thang** | Foundation Rebar, Strip Footing, Mũ Cột Sàn Nấm, Stair Rebar, Lanh Tô và Bổ Trụ, Connection Rebar |
| **Sửa thép** | Extend to Face, Stretch Rebar, Change Host, Transfer Reinforcement, Cắt và Nối Thép, Area/Path → Rebar, Sketch Rebar |
| **Kiểm tra** | Kiểm Tra As / μ, Kiểm Tra Thép Lòi Bê Tông, Kiểm Toán Cấu Tạo Sàn, Tự Sửa Nút Phân Tích |

<p align="center">
<img src="images/beam-rebar.png" width="49%" alt="Thép dầm (Beam Rebar)">
<img src="images/foundation-rebar.png" width="49%" alt="Thép móng (Foundation Rebar)">
</p>

<p align="center">
<img src="images/slab-rebar.png" width="70%" alt="Thép sàn (Slab Rebar)">
</p>

## Bản vẽ và hồ sơ

- **Bản vẽ thép:** 2D Rebar Detail, Slab Rebar 2D, Multi-Rebar Annotation, Rebar Tag, Bản Vẽ Cột Lên Sheet, Bản Vẽ Thép Móng Lên Sheet, Shop Dầm Đa Sheet.
- **Dim tự động:** mặt bằng cột, mặt tường, móng cọc, dầm, mặt cắt đứng, cao độ tầng, sàn giật cấp; gộp chuỗi, xóa dim bằng 0, giãn chữ chống đè.
- **Triển Khai MB Kết Cấu (1-Click):** dim, tag và cao độ sàn cho mặt bằng kết cấu.
- **Sheet:** Sheet Manager, Drawing List Master, tạo hàng loạt sheet và level, gắn view lên sheet, đổi khổ giấy và khung tên.
- **Xuất:** Batch Export PDF, Export CAD Master, Navisworks (.nwc) theo tầng, xuất bảng thống kê.
- **Chữ và tag:** căn tag, tự xếp tag, đánh số liên tục, Text ↔ Parameter, dịch song ngữ Việt ↔ Anh.

## Dựng hình từ CAD và ETABS

- **CAD to Revit:** dựng trục, cột, dầm, cọc, móng, tường từ bản vẽ CAD đã link.
- **AutoCAD COM Live:** đọc thẳng từ AutoCAD đang mở, lấy chữ ghi cao độ làm Level.
- **CAD → BIM Pipeline:** dựng mô hình qua 4 bước duyệt (khảo sát, trục, tầng, kết cấu), chạy thử trước khi dựng thật.
- **ETABS:** đọc file `.e2k` hoặc ETABS đang mở để dựng mô hình 3D; đẩy mô hình Revit sang ETABS (`.e2k` hoặc trực tiếp vào `.EDB`), tự khớp tiết diện.
- **Join và cắt:** Auto Join, đổi thứ tự join, chia dầm, chia vách theo trục, chia cột theo tầng, nối dầm, chỉnh cao độ đỉnh dầm, tạo sàn theo ô dầm.

## Khối lượng

- **Bê tông và cốp pha:** Concrete Volume, Formwork Area, Pick Face Formwork, Excavation, Lean Concrete.
- **Thép:** Rebar Schedule, Hàm Lượng Thép QS, Tối Ưu Cắt Cây, Rebar Image.
- **Dự toán:** QS Schedules, Dự Toán Khối Lượng BOQ, Thống Kê Category ra Excel, Phân Đoạn Thi Công 4D.

## Kiến trúc (tab Aiden ARC)

- **Hoàn thiện:** Tạo Lớp Vữa Trát, Sàn và Trần Theo Phòng, Trần Âm Giật Cấp, Cấu Tạo Lớp Sàn.
- **Gạch:** Lát Gạch 3D và Hao Hụt, Ốp Gạch Mặt Tường 3D, Len Chân Tường, Gờ Ngạch Cửa.
- **Khác:** Auto Room, Paint Pro, Tag Vật Liệu và Bảng Tra, Thư Viện Nội Thất 2D, Vách CNC 3D, Bố Trí Lanh Tô Cửa.

## Công cụ chung (tab Aiden GEN)

| Nhóm | Một vài lệnh tiêu biểu |
|---|---|
| **Chọn và lọc** | Quick Filter, Select Similar, Select from Excel, Select by View Filter, Find & Replace, Smart Renumber |
| **View** | Section Box, 3D per Level, Crop to Selection, Smart Section, Callout Pro, Hộp Mặt Cắt Cục Bộ |
| **Màu và hiển thị** | Color Override, Color Splasher theo tham số, Match Override, Halftone nhanh, Copy View Filters |
| **Trục và cao độ** | Tạo Hệ Lưới Trục, Grid Tools, Cắt Gọt Trục 2D, Save / Paste Grids 2D |
| **Quản lý mô hình** | BIM Quality Audit, Clash Detection, Warnings Browser, Purge Model, Workset Assigner, Copy from Link |
| **Tham số** | Copy Parameter, Sync Type Mark, Import from Excel, Sum Parameter |

Bấm **Command Palette** trên tab Aiden GEN để tìm lệnh theo tên.

## Aiden AI

- **Khung chat** (nút **Aiden AI** trên tab Aiden GEN): tra cứu TCVN 5574, TCVN 2737, QCVN; hỏi về mô hình đang mở; dùng khóa API của bạn, khóa được mã hóa trên máy.
- **Máy chủ MCP** (nút **MCP** trong khung chat): cho Claude Desktop, Cursor, Antigravity đọc và sửa mô hình. Cần mã truy cập, và Revit hỏi bạn trước khi AI sửa mô hình.

## Tải về và cài đặt

Bấm nút tải ở đầu trang, hoặc vào **[bản mới nhất](../../releases/latest)** và tải **`AidenRevitTools_Setup.exe`**.

1. **Đóng Revit.**
2. Chạy `AidenRevitTools_Setup.exe`. Một bộ cài dùng cho mọi Revit từ 2023 đến 2027 có trên máy.
3. Mở lại Revit: có thêm tab **Aiden GEN**, **Aiden STR** và **Aiden ARC**.

**Yêu cầu:** Windows 10 hoặc 11, 64-bit; Revit 2023 đến 2027 (bản đầy đủ, không dùng được với Revit LT).

Lần đầu mở bộ cài, Windows SmartScreen có thể hiện "Windows protected your PC": bấm **More info → Run anyway**.

## Bản quyền và dùng thử

Bấm **License** trên tab Aiden GEN để bắt đầu **dùng thử 30 ngày**. Muốn dùng tiếp, gửi **Mã máy** trong cửa sổ đó cho tác giả qua Zalo để nhận mã kích hoạt.

Sau khi kích hoạt, bấm **LƯU KHÓA...** để giữ một bản sao. Cài lại Windows trên cùng máy thì bấm **CHỌN TỆP...** để dùng lại, không cần xin mã mới.

## Cập nhật an toàn

Khi có bản mới, Revit hiện cửa sổ **Có gì mới**. Bấm **APPLY** để tải; bản mới tự cài khi bạn đóng Revit. Không muốn lên bản đó thì bấm **BỎ QUA BẢN NÀY**. Mỗi bản phát hành đều **được tác giả ký số** (tệp `.aiden-seal`): tool chỉ cài bản cập nhật có chữ ký hợp lệ và đúng mã băm. Muốn kiểm tra ngay: bấm **About** trên tab Aiden GEN.

Xem những gì mới trong từng bản tại trang **[Releases](../../releases)**.

## Gặp lỗi?

Chụp màn hình lỗi và gửi kèm tệp nhật ký mới nhất trong thư mục `%AppData%\AidenRevitTool\logs` qua Zalo. Không cần gửi file mô hình.

## Liên hệ

Phan Văn Anh Nhật (Central) · Zalo / điện thoại **0386357797**: góp ý, báo lỗi, đề xuất tính năng, mua bản quyền.

<sub>Kho này chỉ chứa các bản phát hành của Aiden Revit Tools.</sub>
