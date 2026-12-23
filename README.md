# Hệ Thống Điều Phối Dạy Thay – Individual Project

Dùng trên web và app, dành cho thầy cô trường cấp 1–3. Mục đích là giúp nhà trường tìm người dạy thay nhanh và rõ ràng khi có thầy cô xin nghỉ, thay vì xin nghỉ qua tin nhắn Zalo rồi tổ trưởng phải kiểm tra lại lịch của mọi người để điều phối người dạy thay.

**Luồng chính:** xin nghỉ → duyệt → gợi ý người trống, kèm lý do → phân công → người dạy thay nhận thông báo và xác nhận.

**Trạng thái:** đang phát triển theo kế hoạch 14 ngày (23/12/2026 → 05/01/2027). Tiến độ từng ngày ở [docs/plan.md](docs/plan.md).

## Cấu trúc dự án

Dự án được chia từ trên xuống (top-down) thành 8 nhánh; mỗi mục có mã (vd 2.2.1), và mỗi ngày trong [kế hoạch](docs/plan.md) ghi mã mục của ngày đó. Sơ đồ gốc và script vẽ ở repo `top-down-dieu-phoi-day-thay`.

![Sơ đồ top-down của dự án](docs/images/so-do-top-down.png)

## Công nghệ

| Phần | Công nghệ |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 16 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query |
| App | Web app chuẩn (PWA) có thông báo đẩy, cài được lên iPhone và Android; file APK cho Android |
| Hạ tầng | Docker, GitHub Actions, Render, Neon |

## Tài liệu

- [Kế hoạch và tiến độ](docs/plan.md)
- [Cách đóng góp: nhánh, commit, PR](CONTRIBUTING.md)
- [Nhật ký thay đổi](CHANGELOG.md)
