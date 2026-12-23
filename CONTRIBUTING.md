# Đóng góp

Repo làm theo kế hoạch 14 ngày trong `docs/plan.md`: mỗi ngày một PR nhỏ, CI xanh mới merge.

## Cài đặt

Lệnh chạy backend, frontend và database điền ở Ngày 3. Sau khi clone, bật hook:

```bash
python -m pip install pre-commit
python -m pre_commit install   # dùng python -m: trên Windows pre-commit.exe thường không nằm trong PATH
```

## Quy trình (GitHub Flow, chỉ có `main`)

1. Issue: Ngày N là issue #N.
2. Tạo nhánh từ `main` mới nhất, tên `<type>/<mô-tả>` (tên nhánh của từng ngày có trong `docs/plan.md`).
3. Commit nhỏ, theo quy ước bên dưới.
4. Mở PR theo mẫu, có `Closes #N`; cập nhật `CHANGELOG.md` và bảng tiến độ ngay trong PR.
5. CI xanh thì merge (merge commit); nhánh tự xóa.

Không đẩy thẳng lên `main`, không mở PR chồng lên PR khác, không giữ nhánh song song nhiều ngày.

## Commit

- Dạng `<type>(<scope>): <mô tả>`. Type: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`. Scope: tên module, hoặc `frontend`, `devops`, `docs`.
- Footer: `Refs #N` hoặc `Closes #N`.
- Hook `conventional-pre-commit` kiểm tra. Không dùng `--no-verify`.

## Label và milestone

- `type:` loại thay đổi · `area:` module hoặc phần (frontend, mobile, devops, docs) · `priority:` P0, P1, P2 · `plan: daily` · `status: blocked` · `pattern`.
- Mốc 1 — MVP v0.1.0 (Ngày 1–9) · Mốc 2 — v1.0.0 (Ngày 10–14).

## Definition of Done

- CI xanh.
- Có test cho logic mới.
- `CHANGELOG.md` và bảng tiến độ đã cập nhật trong PR.
- Tài liệu khớp code: code thắng, sửa tài liệu trong cùng PR.
- Không có secret, dữ liệu thật hay thông tin cá nhân.

## Phiên bản

SemVer: `v0.1.0` khi xong MVP (Ngày 9), `v1.0.0` ở Ngày 14. Tag trên `main` và ghi vào `CHANGELOG.md`.

## Clean code

- Tên nói rõ ý định, dùng đúng thuật ngữ nghiệp vụ trong `docs/requirements.md`.
- Hàm ngắn, mỗi hàm làm một việc; không lặp lại logic.
- Không để code chết, code bị comment, hay TODO không có issue.
- Comment chỉ để giải thích vì sao.
- Lỗi ruff, mypy strict, ESLint hay `tsc --noEmit` thì không merge.
