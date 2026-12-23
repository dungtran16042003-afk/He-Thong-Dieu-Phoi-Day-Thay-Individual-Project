# Kế hoạch 14 ngày: Hệ thống điều phối dạy thay

Đây là bản duy nhất của kế hoạch: issue và tài liệu khác chỉ trỏ tới đây. Mỗi ngày là một heading `### Ngày N`, cắt ra làm nội dung issue #N. "SETUP" là file set up riêng của dự án, nằm ngoài repo, ở thư mục dự án.

## Tổng quan

| Ngày | Thứ, ngày | Mục tiêu | Pattern | Nhánh | Advisor |
|---|---|---|---|---|---|
| 1 | T4 23/12 | Set up hệ thống (không code) | – | commit đầu trên `main` | – |
| 2 | T5 24/12 | Yêu cầu và kiến trúc tổng thể | – | `docs/requirements-architecture` | ✓ |
| 3 | T6 25/12 | Khung code, CI, deploy thử | Singleton | `chore/walking-skeleton` | ✓ |
| 4 | T7 26/12 | Dữ liệu trường liên cấp, TKB, seed | Builder | `feat/school-timetable-data` | |
| 5 | CN 27/12 | Đăng nhập, phân quyền, khung giao diện ưu tiên điện thoại, PWA | Facade | `feat/identity-rbac-shell` | |
| 6 | T2 28/12 | Đơn xin nghỉ | State | `feat/leave-request` | |
| 7 | T3 29/12 | Duyệt, sinh tiết cần dạy thay, nhật ký, thông báo | Observer | `feat/approval-audit` | |
| 8 | T4 30/12 | Bộ gợi ý người dạy thay theo cấp | Strategy | `feat/cover-suggestions` | |
| 9 | T5 31/12 | Phân công, xác nhận, xin miễn, dạy bù → **MVP v0.1.0** | Chain of Responsibility | `feat/cover-assignment` | ✓ |
| 10 | T6 01/01 | Báo cáo fact/dimension, trang nhật ký | Factory Method | `feat/reporting` | |
| 11 | T7 02/01 | Thông báo đẩy, số trên biểu tượng | Adapter | `feat/push-notifications` | |
| 12 | CN 03/01 | App Android (APK), trợ lý chat (tùy chọn), hoàn thiện DevOps | Decorator | `feat/android-assistant-devops` | |
| 13 | T2 04/01 | Đóng băng tính năng, tài liệu, tư liệu demo | – | `docs/demo-materials` | ✓ |
| 14 | T3 05/01 | Tổng duyệt demo, phát hành **v1.0.0** | – | `chore/release-v1` | |

Issue #N = Ngày N. Mỗi ngày một PR, CI xanh mới merge. Mỗi ngày từ 3 đến 12 có thêm 1 file pattern đủ 3 output. "Đọc" là tối đa 3 file trong `Dự án tham khảo/`.

## Bảng tiến độ

Cập nhật ngay trong PR của mỗi ngày.

| Ngày | Thứ, ngày | Trạng thái | PR | Ghi chú |
|---|---|---|---|---|
| 1 | T4 23/12 | Xong | commit đầu | Set up hệ thống |
| 2 | T5 24/12 | Chưa làm |  |  |
| 3 | T6 25/12 | Chưa làm |  |  |
| 4 | T7 26/12 | Chưa làm |  |  |
| 5 | CN 27/12 | Chưa làm |  |  |
| 6 | T2 28/12 | Chưa làm |  |  |
| 7 | T3 29/12 | Chưa làm |  |  |
| 8 | T4 30/12 | Chưa làm |  |  |
| 9 | T5 31/12 | Chưa làm |  |  |
| 10 | T6 01/01 | Chưa làm |  |  |
| 11 | T7 02/01 | Chưa làm |  |  |
| 12 | CN 03/01 | Chưa làm |  |  |
| 13 | T2 04/01 | Chưa làm |  |  |
| 14 | T3 05/01 | Chưa làm |  |  |

## Chi tiết từng ngày

### Ngày 1: Set up hệ thống (không code)
- Làm:
  - Sơ đồ top-down của dự án, theo cách chia trong sơ đồ mẫu của mentor (repo `top-down-dieu-phoi-day-thay`).
  - Kế hoạch 14 ngày: file này.
  - File cấu hình repo: `.gitignore`, `.gitattributes`, `.gitmessage`, pre-commit, mẫu PR và issue, `CONTRIBUTING.md`, `CHANGELOG.md`, `README.md`, `CLAUDE.md`.
  - GitHub: label, 2 milestone, issue #1–#14, bảo vệ `main`, chỉ cho merge commit.
  - Tư liệu demo và bài giới thiệu (ngoài repo).
- Xong khi: repo public có commit đầu bằng email noreply; quét thông tin cá nhân sạch trước khi đẩy; đủ 14 issue; `main` được bảo vệ.

### Ngày 2: Yêu cầu và kiến trúc tổng thể (chỉ tài liệu)
- Làm:
  - `docs/research.md`: nỗi đau có bằng chứng (phỏng vấn 18/11/2026 của dự án cũ), khác biệt giữa các cấp, văn bản pháp lý đã kiểm chứng, đối thủ (vd aSc TimeTables, EduPage, kiểm chứng trước khi ghi), khoảng trống.
  - `docs/requirements.md`: mục tiêu, phạm vi, thuật ngữ, use case diagram (Mermaid), user story INVEST kèm tiêu chí Given/When/Then, FR-01..18 (MoSCoW, ngày), NFR (bảo mật, toàn vẹn, gợi ý cho 1 đơn ≤ 20 tiết dưới 1 giây, dùng tốt trên điện thoại rộng 360 px, WCAG 2.2 AA cơ bản, tiếng Việt, dd/mm/yyyy), ràng buộc, rủi ro, câu hỏi mở (ai trả lời, hạn).
  - `docs/ux/information-architecture.md`: sơ đồ theo vai trò, kiểu ảnh Wasty App.
  - `docs/ux/wireframes.md`: 6 màn, vẽ khung điện thoại trước (đăng nhập, việc của tôi, tạo đơn, duyệt, phân công, việc dạy thay trên điện thoại), mỗi màn ghi endpoint và bảng dùng tới.
  - `docs/architecture/overview.md`: C4 Context + Container (có PWA, APK Android và dịch vụ push của trình duyệt), kiểu kiến trúc, 9 module.
  - `docs/database/schema.md`: ERD 3NF, ví dụ chuẩn hóa từng bước, phác phi chuẩn hóa và star schema.
  - `docs/decisions.md`: ADR-001 modular monolith, 002 stack, 003 lõi không AI + trợ lý tùy chọn, 004 Render + Neon, 005 xếp hạng tất định theo cấp, 006 khóa lạc quan, 007 audit append-only, 008 trùng lịch theo giờ thực, 009 web app chuẩn (PWA) + APK Android thay cho app native.
  - `docs/interviews.md` phần 1, phỏng vấn người dùng thực tế: ai cần hỏi (giáo viên Tiểu học, THCS, THPT; tổ trưởng; BGH; ít nhất 6 người, mỗi cấp ít nhất 2), kịch bản 20–30 phút, mẫu ghi chép, cách ẩn danh (mã như TH-GV-01); phiếu khảo sát online (tùy chọn). Ghi chép gốc để ngoài repo.
  - Cập nhật README.
- Xong khi: mọi user story có tiêu chí chấp nhận; mọi FR có ngày; Mermaid hiện đúng trên GitHub; có kịch bản phỏng vấn và danh sách người cần hỏi.
- Đọc: `docs/brief.md`, `docs/prd.md` §2–5, `docs/ontology.md` §1–3.

### Ngày 3: Khung code, CI, deploy thử
- Làm:
  - `backend/`: pyproject (fastapi, uvicorn, sqlalchemy, alembic, psycopg, pydantic-settings, pyjwt, argon2-cffi; dev: pytest, pytest-cov, ruff, mypy, import-linter, httpx); `Settings` (Singleton); `db`; lỗi problem+json; `/health` có kiểm DB; 9 module rỗng theo tầng, mỗi module có `facade.py`; Alembic.
  - `frontend/`: Vite React TS, Tailwind, Router, TanStack Query, script `openapi-typescript`.
  - Hạ tầng: `docker-compose.yml`, `Makefile`, `Dockerfile` (build giao diện → FastAPI phục vụ file tĩnh), `render.yaml`.
  - `ci.yml` với 2 job: `backend` (ruff, mypy, lint-imports, pytest có service Postgres) và `frontend` (lint, typecheck, test, build).
  - Deploy thử lên Render + Neon. Bật Render auto-deploy từ `main` (chọn "After CI Checks Pass" nếu có, không thì "On Commit"), để Ngày 5, 9 và 11 thử được trên bản deploy. Bật required checks.
  - Tài liệu: `design-patterns/README.md`, `01-singleton.md`, `exercises/01_singleton`, `architecture/deployment.md` bản đầu.
- Xong khi: CI xanh; `/health` trên Render trả `db: ok`; có test chứng minh import-linter chặn import sai tầng.
- Đọc: `Dockerfile`, `.github/workflows/ci.yml`, `src/config.py`.

### Ngày 4: Dữ liệu trường liên cấp, TKB, seed
- Làm:
  - Module `school` và `timetable`: bảng theo phần CSDL, migration, Repository + UoW.
  - Contract test cho Repository: bản giả và bản SQL chạy chung một bộ test (nguyên tắc L).
  - `SchoolBuilder` (Builder) dùng cho test và `seed_demo.py`.
  - API đọc `/levels`, `/teachers`, `/classes`, `/timetable` có ví dụ OpenAPI.
  - Chốt `schema.md`; `02-builder.md` + bài tập.
- Xong khi: migrate up/down/up chạy được trên Postgres; seed chạy 2 lần không nhân đôi dữ liệu.
- Đọc: `src/db/models.py` (phần Campus → TimetableSlot), `docs/timetable-ranking.md` §2, `scripts/seed_local_demo.py`.

### Ngày 5: Đăng nhập, phân quyền, khung giao diện ưu tiên điện thoại, PWA
- Làm:
  - Module `identity`: users và `user_roles`, băm argon2, JWT, `/auth/login`, `/me`, `require_role` + phạm vi theo tổ/cấp.
  - Facade cho identity và school; import-linter thêm contract độc lập giữa các module.
  - Giao diện: trang đăng nhập, chọn vai trò, menu đúng IA (điện thoại: menu dưới đáy; máy tính: thanh bên), trang "Lịch dạy của tôi".
  - PWA cơ bản theo SETUP mục 13: manifest, biểu tượng, `sw.js` tối thiểu, phục vụ ở gốc.
  - `components.md` (C4 Component FE + BE); bắt đầu `solid.md`; `03-facade.md` + bài tập.
- Xong khi: có test 403/404 đúng phạm vi; 10 tài khoản demo đều thấy menu đúng vai trò; từ bản deploy, "Thêm vào màn hình chính" trên Android và iPhone mở ra toàn màn hình, không có thanh địa chỉ.
- Đọc: `src/core/auth.py`, `frontend/src/mobile/Shell.tsx` (menu dưới đáy, chuông), `frontend/src/state/nav.ts` (menu theo vai trò).

### Ngày 6: Đơn xin nghỉ
- Làm:
  - Module `leave`, State: nháp, chờ duyệt, yêu cầu sửa, đã duyệt, từ chối, đã hủy (trạng thái hoàn thành tổng hợp từ tiết, làm ở Ngày 9).
  - Tạo, sửa, gửi, hủy đơn; khóa lạc quan.
  - Xem trước tiết bị ảnh hưởng: TKB còn hiệu lực × các ngày nghỉ, trừ ngày lễ và Chủ nhật, tính theo giờ thực của từng cấp.
  - Giao diện: form tạo đơn, "Đơn của tôi".
  - `states.md` (đơn nghỉ), `sequences.md` (xin nghỉ); `04-state.md` + bài tập.
  - `docs/interviews.md` phần 2: tổng hợp phỏng vấn (ẩn danh): cách làm hiện nay, khó khăn, quy tắc từng cấp; bảng giả định → đúng/sai; sửa `requirements.md` và quy tắc theo cấp trước khi làm Ngày 7–8.
- Xong khi: test đủ bảng chuyển trạng thái; chuyển sai trạng thái trả 409 kèm `invalid_transition`.
- Đọc: `src/core/fsm.py`, `docs/ontology.md` §2, `src/services/periods.py`.

### Ngày 7: Duyệt, sinh tiết cần dạy thay, nhật ký, thông báo
- Làm:
  - Duyệt, từ chối, yêu cầu sửa theo cấp. Duyệt xong thì sinh `cover_periods`.
  - Event bus trong tiến trình (Observer), các handler: audit (trigger append-only), notification, stats. Tất cả cùng giao dịch.
  - Giao diện: màn "Đơn chờ duyệt" có hệ quả (số tiết, các lớp bị ảnh hưởng), chuông thông báo có số chưa đọc (thông báo đẩy làm ở Ngày 11).
  - `sequences.md` (duyệt); `05-observer.md` + bài tập.
- Xong khi: 8 yêu cầu duyệt cùng lúc thì đúng 1 thắng (test trên Postgres); mỗi thao tác ghi đúng 1 dòng audit.
- Đọc: `src/services/audit.py`, `src/db/audit_triggers.py`, `src/services/cases.py` (chỉ phần decide).

### Ngày 8: Bộ gợi ý người dạy thay
- Làm:
  - Module `cover`: lọc cứng (không phải người nghỉ, không đang nghỉ, trống theo giờ thực, đúng vai trò).
  - Xếp hạng bằng Strategy theo cấp; thứ tự lưu ở `level_policies`; mỗi gợi ý có lý do bằng chữ.
  - Bảng phi chuẩn hóa `teacher_cover_stats`.
  - `GET /cover-periods/{id}/suggestions`; giao diện: bảng gợi ý (chỉ xem).
  - `classes.md` (C4 L4); mục phi chuẩn hóa trong `schema.md`; `06-strategy.md` + bài tập.
- Xong khi: gợi ý tất định (cùng đầu vào cho cùng kết quả); test tham số hóa cho 3 cấp không có vi phạm lọc cứng nào; 1 đơn 20 tiết dưới 1 giây.
- Đọc: `src/core/ranking.py`, `docs/timetable-ranking.md` §4, `packs/truong-thcs.yaml` (khối `substitute`).

### Ngày 9: Phân công, xác nhận, xin miễn, dạy bù → MVP
- Làm:
  - Tách lọc cứng thành chuỗi (Chain); thêm mắt xích loại người đã xin miễn tiết đó, không sửa mắt xích cũ.
  - Phân công theo tiết; chọn khác gợi ý phải có lý do.
  - Người dạy thay báo xong, hoặc xin miễn kèm lý do (tối đa 1 lần); tổ trưởng chọn giữ, đổi người hoặc dạy bù.
  - State của tiết; trạng thái đơn tổng hợp từ các tiết.
  - Giao diện: màn phân công; màn "Việc dạy thay của tôi" tối ưu cho điện thoại.
  - `states.md` (tiết), `sequences.md`; `07-chain-of-responsibility.md` + bài tập; tag v0.1.0, deploy.
- Xong khi: luồng đầu–cuối chạy trên bản deploy với 4 tài khoản (GV → PHT → tổ trưởng → người dạy thay).
- Đọc: `src/core/period_fsm.py`, `src/services/cover.py`, `docs/ontology.md` §2.

### Ngày 10: Báo cáo và nhật ký
- Làm:
  - Module `reporting`: star schema, làm mới theo lô (nút cho quản trị).
  - `ReportFactory` (Factory Method) cho 3 báo cáo: công bằng (so trung vị tổ/cấp), tỷ lệ phủ tiết (theo tháng/cấp), tải so định mức. Xuất CSV (UTF-8 BOM) hoặc JSON.
  - Giao diện: trang báo cáo (biểu đồ cột bằng CSS/SVG, không thêm thư viện); trang nhật ký (lọc, xuất CSV).
  - `reporting.md`; `08-factory-method.md` + bài tập.
- Xong khi: số trong báo cáo khớp truy vấn trực tiếp trên bảng OLTP (có test đối chiếu).
- Đọc: `src/services/workload_stats.py`, `src/services/audit_feed.py`, `src/services/usage.py`.

### Ngày 11: Thông báo đẩy và số trên biểu tượng
- Làm (theo SETUP mục 13):
  - Backend: bảng `push_subscriptions` + migration; `GET /push/public-key`, `POST` và `DELETE /push/subscriptions`; thêm `pywebpush`.
  - Adapter: `NotificationChannel.send(user_id, message)`. `InAppChannel` ghi `notifications` trong giao dịch; `WebPushChannel` bọc `pywebpush`, chạy sau commit. Handler thông báo của Ngày 7 gọi danh sách kênh, không biết pywebpush.
  - Frontend: nút "Bật thông báo", `pushManager.subscribe`, gửi subscription; `sw.js` xử lý `push` (hiện thông báo, `setAppBadge`) và `notificationclick` (mở đúng màn); hướng dẫn cho iPhone: "Thêm vào màn hình chính trước rồi mới bật".
  - Sinh khóa VAPID vào `.env` (không in ra màn hình); người dùng chép sang Render env.
  - `sequences.md` (thông báo đẩy); mục PWA và giới hạn nền tảng trong `deployment.md`; `09-adapter.md` + bài tập.
- Xong khi:
  - Test: kênh giả nhận đúng nội dung; endpoint 404/410 thì subscription bị xóa; push lỗi thì thao tác chính vẫn thành công; thiếu khóa VAPID thì app vẫn chạy.
  - Trên điện thoại thật (Android Chrome; iPhone iOS 16.4+ đã thêm vào màn hình chính): phân công xong, vài giây sau có thông báo, biểu tượng có số (Android: chấm), bấm vào mở "Việc dạy thay của tôi".
- Đọc: `frontend/src/web/bell.ts` (đếm việc chưa đọc). Dự án tham khảo không có push (đã tìm), nên đọc thêm tài liệu: MDN "Push API", web.dev "Push notifications overview", WebKit "Web Push for Web Apps on iOS and iPadOS", README của `pywebpush`.

### Ngày 12: App Android, trợ lý (tùy chọn), DevOps
- Làm:
  - App Android (theo SETUP mục 13): phục vụ `/.well-known/assetlinks.json` từ vân tay người dùng gửi; `deployment.md` ghi cách tạo lại gói và cách cài APK; APK đính kèm GitHub Release (bản chính thức ở Ngày 14).
  - Trợ lý:
    - `LLMClient` (Protocol); `GeminiClient` gọi qua httpx (không thêm SDK), bọc bởi Decorator retry/timeout; `FakeLLMClient` cho test.
    - "Soạn đơn từ câu nói": LLM trả bản nháp JSON, kiểm bằng Pydantic, điền sẵn form; người dùng tự bấm gửi.
    - Giới hạn số lượt mỗi ngày; không có key thì ẩn ô chat.
  - DevOps:
    - chỉ thêm deploy hook nếu auto-deploy của Render (Ngày 3) chưa chờ CI xanh; chạy migration lúc container khởi động;
    - log JSON có request id;
    - `pg_dump` hằng đêm bằng Actions, **mã hóa trước khi upload** (`gpg --symmetric`, passphrase trong Actions secret), vì artifact của repo public thì ai đăng nhập GitHub cũng tải được; giữ 7 ngày, thử giải mã và khôi phục 1 lần;
    - hoàn thiện `deployment.md` (sơ đồ triển khai, biến môi trường, runbook).
  - `10-decorator.md` (thêm `CachedReportService` làm ví dụ thứ hai) + bài tập.
- **Trễ thì bỏ trợ lý**, giữ Decorator qua `CachedReportService`. App Android không cắt.
- Xong khi: APK cài trên Android thật, mở toàn màn hình, không có thanh địa chỉ, nhận thông báo dưới tên app; không có key Gemini thì app vẫn chạy đủ; có key thì ≥ 8/10 câu mẫu soạn đúng; sao lưu và khôi phục chạy được.
- Đọc: `src/services/llm.py`, `deploy/backup.sh`, `docs/llm-provider.md`.

### Ngày 13: Đóng băng tính năng, tài liệu, tư liệu demo
- Làm:
  - Test e2e Playwright cho luồng demo, chạy trong CI; màn của người dạy thay chạy thêm ở khung điện thoại (vd Pixel 7).
  - Xuất `docs/api/openapi.json`, kèm test "spec khớp code".
  - Cho 2–3 người dùng thật thử app trên điện thoại (3–5 việc, khoảng 15 phút mỗi người); ghi lỗi và góp ý vào `docs/interviews.md` phần 3.
  - Rà docs khớp code: C4 đủ 4 mức, sequence, state, ER, components, `solid.md`, 10 pattern đủ 3 output.
  - README hoàn chỉnh: ảnh, kiến trúc, pattern, cách chạy, tài khoản, link deploy.
  - Chụp ảnh màn hình (cả điện thoại nhận thông báo); dựng `demo/slides.pptx`; chốt `loi-thoai.md` và `kich-ban-demo.md`; quay video dự phòng (có cảnh điện thoại); tag `v1.0.0-rc.1`.
- Xong khi: e2e xanh; mọi dòng trong `GIAI-THICH-CAU-TRUC.md` trỏ tới file có thật; slide và video sẵn sàng.
- Đọc: `demo/slide-outline.md`, `demo/kich-ban-demo.md`, `docs/plan.md`.

### Ngày 14: Tổng duyệt và phát hành
- Làm: tổng duyệt 2 lần có bấm giờ; sửa lỗi nhỏ phát hiện khi tổng duyệt và khi người dùng thật thử; chốt `hoi-dap.md`; tập nói 5 câu; chạy checklist trước demo; CHANGELOG, tag v1.0.0, GitHub Release (đính kèm APK); cập nhật bảng tiến độ; HANDOFF cuối.
- Xong khi: v1.0.0 đã phát hành; bản deploy chạy đúng kịch bản.

## Khi trễ

**Thứ tự cắt giảm khi trễ:**
1. Trợ lý chat.
2. Biểu đồ báo cáo (giữ bảng và CSV).
3. Sao lưu tự động (giữ tài liệu).

**Không cắt:** phỏng vấn người dùng thực tế, luồng chính Ngày 4–9, tài liệu theo Cấu trúc chuẩn, 10 file pattern, app (PWA, thông báo đẩy, số trên biểu tượng, APK Android) vì user yêu cầu.

**Làm nếu dư:** nhập TKB CSV/XLSX (FR-14): Adapter đọc file → chuẩn hóa → kiểm tra → lưu phiên bản TKB mới (Template Method); còn lỗi thì không ghi gì. Đọc `scripts/import_timetable_xls.py`, `src/services/timetable_import.py`.

**Mốc advisor:** Ngày 2 (kiến trúc), 3 (spike deploy), 9 (MVP), 13 (trước phát hành).
