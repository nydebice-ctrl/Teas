# TermApp (SyuTech)

Project SwiftUI bọc `index.html` (terminal giả lập) trong WKWebView.

## Cách build trên GitHub
1. Tạo repo mới trên GitHub (tài khoản đã bật 2FA).
2. Upload toàn bộ nội dung thư mục này lên repo, giữ nguyên `.github/workflows/build.yml`.
3. Vào tab **Actions** → **Build IPA** → **Run workflow**.
4. Khi chạy xong (khoảng 10–15 phút), tải artifact `TermApp-ipa` về, giải nén ra được `TermApp.ipa`.
5. Mở `TermApp.ipa` bằng TrollStore để cài.

## Lưu ý
- Project chưa được build thử, nên nếu workflow lỗi thì gửi log cho mình để sửa.
- Bundle id là `com.example.termapp`, đổi trong `project.yml` nếu muốn.
- Deployment target là iOS 15.0.
