| Thẻ HTML sử dụng | Vùng dự kiến trên trang | Vai trò đo được ở ngăn Accessibility |
| --- | --- | --- |
| `<header>` | Phần đầu trang chứa tiêu đề chính và thanh điều hướng | `banner` |
| `<nav>` | Thanh điều hướng chứa các liên kết nhảy nhanh trong trang | `navigation` |
| `<main>` | Khu vực chứa nội dung trọng tâm của trang | `main` |
| `<article>` | Bài hướng dẫn phân loại rác trọn ý | `article` |
| `<section>` | Từng mục nội dung con có tiêu đề `<h2>` trong bài hướng dẫn | `region` (hoặc `generic` nếu không đặt tên vùng) |
| `<aside>` | Khung nội dung phụ đặt độc lập ngoài bài hướng dẫn | `complementary` |
| `<footer>` | Phần chân trang chứa thông tin quản lý khu trọ | `contentinfo` |

-----
| Điều cần kiểm | Công cụ | Kết quả |
| --- | --- | --- |
| Khung nội dung phụ (đặt ngoài bài hướng dẫn) là vùng | Ngăn Accessibility của DevTools | Vai trò complementary |
| Các vùng ngữ nghĩa chính (`<header>`, `<nav>`, `<main>`, `<footer>`) hiển thị đúng vai trò | Ngăn Accessibility của DevTools | Lần lượt mang vai trò `banner`, `navigation`, `main`, `contentinfo` |
| Mã nguồn HTML5 hợp lệ, chỉ có một thẻ `<h1>`, không dùng thẻ hay thuộc tính cấm | Trình kiểm W3C (`validator.w3.org/nu/`) | Không có lỗi (Errors) và không có cảnh báo (Warnings) |
| Giao diện đọc rõ trên màn hình hẹp 390 px, bảng không tràn khung và liên kết neo nhảy đúng mục | Trình duyệt (F12 -> Device Toolbar 390 px) | Không xuất hiện thanh cuộn ngang, bấm menu di chuyển tới đúng vị trí từng mục |