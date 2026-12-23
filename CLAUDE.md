# CLAUDE.md

Hướng dẫn cho Claude Code trong repo này. Kế hoạch: `docs/plan.md`. Quy trình: `CONTRIBUTING.md`.

## Lệnh hay dùng

Điền ở Ngày 3: chạy backend, frontend, test, lint, migration, seed.

## Bất biến

- Code thắng tài liệu: thấy lệch thì sửa tài liệu trong cùng PR.
- Module chỉ gọi nhau qua `facade.py`. Trong module: `api → application → domain ← infrastructure`.
- `domain` thuần: không import FastAPI, SQLAlchemy hay thư viện hạ tầng.
- Mọi thao tác ghi đều qua kiểm quyền (vai trò + phạm vi) và kiểm `version` (khóa lạc quan, lệch thì trả 409).
- Audit chỉ ghi thêm, ghi cùng giao dịch với thao tác.
- Gợi ý người dạy thay là code tất định, có lý do. Trợ lý AI chỉ soạn bản nháp, không ghi dữ liệu.
- Không dữ liệu thật: dữ liệu mẫu dùng tên bịa. Không commit secret; khóa chỉ để trong `.env` hoặc biến môi trường trên Render.
- Mỗi ngày một nhánh, một PR có `Closes #N`. Xong việc của ngày thì dừng.

## Quy tắc → cái gì chặn

| Quy tắc | Cái gì chặn |
|---|---|
| Không commit thẳng vào `main` | hook `no-commit-to-branch`, bảo vệ nhánh trên GitHub |
| Commit theo quy ước | hook `conventional-pre-commit` |
| Không commit khóa bí mật | hook `detect-private-key`, `.gitignore` (`.env*`, `*.pem`, `*.keystore`, `*.jks`) |
| PR phải có CI xanh | required checks `backend`, `frontend` (từ Ngày 3) |
| Ranh giới module và tầng | import-linter trong CI (từ Ngày 3) |
| Kiểu dữ liệu, lint | mypy strict, ruff, ESLint, `tsc` trong CI (từ Ngày 3) |
| Audit không sửa, không xóa | trigger DB chặn UPDATE/DELETE, có test (từ Ngày 7) |

Một lỗi lặp lại lần thứ hai thì thêm một dòng vào bảng này, kèm thứ chặn được nó.

## Không `--no-verify`

Hook đỏ thì sửa nguyên nhân, không bỏ qua hook.
