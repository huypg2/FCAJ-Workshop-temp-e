# AWS Lab Portfolio

Bộ source Hugo này có giao diện menu tương tự mẫu AWS Study Group, nhưng tên các thư mục nội dung đã được đặt lại để không trùng y nguyên với mẫu.

## Cấu trúc chính

```text
.github/workflows/        Workflow deploy GitHub Pages bằng GitHub Actions
.vscode/                  Cấu hình editor
archetypes/               Mẫu tạo bài viết mới của Hugo
content/                  Nội dung website
layouts/                  Ghi chú layout tùy biến
static/                   Ảnh và tài nguyên tĩnh
themes/aws-study-theme/   Theme local đã đổi tên
config.toml               Cấu hình website Hugo
```

## Các thư mục nội dung đã đổi tên

```text
content/01-tien-do-thuc-hien/
content/02-ke-hoach-de-xuat/
content/03-bai-viet-tham-khao/
content/04-hoat-dong-da-tham-du/
content/05-thuc-hanh-aws/
content/06-nhan-xet-ca-nhan/
content/07-gop-y-cai-thien/
```

Lưu ý: một số thư mục như `.github/workflows`, `content`, `static`, `themes`, `layouts`, `archetypes` nên giữ nguyên vì Hugo và GitHub Actions cần đúng cấu trúc này để build website.

## Cách dùng với GitHub Pages

1. Upload toàn bộ source này lên repository.
2. Vào **Settings → Pages**.
3. Ở mục **Source**, chọn **GitHub Actions**.
4. Commit/push lên nhánh `main`, workflow sẽ tự build và deploy website.

Không chọn `/ (root)` nếu dùng bộ Hugo source này, vì GitHub Pages cần build Hugo bằng Actions trước.
