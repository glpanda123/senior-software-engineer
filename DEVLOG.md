# DEVLOG

Mỗi ngày: làm được gì, chỗ sai / agent làm hỏng và bài học, tự chấm độ sâu (1 dùng được · 2 giải thích được · 3 xử lý được khi hỏng · 4 dạy lại được).

## Ngày 1 — T4 14/10/2026

- Block 1 (DSA arrays & hashing): chưa làm, dời về cuối ngày (Longest Consecutive Sequence)
- Block 2 (P1 discovery): xong — docs/PRD.md, user flow, wireframe A/B/C → chọn B + C theo role (docs/design/wireframe-decision.md)
- Block 3 (Tell me about yourself): bản 90 s + 3 STAR story trong docs/interview/stories.md
- Sai / bài học: lần đầu viết PRD; non-goals là chỗ cắt scope có chủ đích. Tự giới thiệu phải trung thực: backend mới 3 tháng.
- Tự chấm:

## Ngày 2 — T5 15/10/2026

- Build: mockup hi-fi v1 (12 màn: tokens, login, onboarding 2 bước, new task, Today lead/viewer, project list + kéo thả, members, states gồm 409, 3 màn mobile); docs/design/ui-acceptance.md + tokens.json.
- Lý thuyết: design token, WCAG AA; Node event loop.
- Quiz event loop: câu 1 đúng thứ tự (A F E D B C), thiếu ý "B/C ở main module không đảm bảo thứ tự". Câu 2 nêu được thread pool cạn, chưa nêu nguyên nhân chính: 25% CPU trên 4 core = 1 core 100% → event loop bị chặn bởi code đồng bộ nặng CPU.
- Chưa làm: test mockup với 3 người, DSA.
- Tự chấm: Node event loop 2/4 (giải thích được, chưa debug được) → ôn lại tuần sau.

## Ngày 3 — T6 16/10/2026

- Mockup v2 sau AI persona walkthrough (7 lỗi ≥ 2/3 persona đã sửa); viewer chỉ xem project được mời → PRD v1.1.
- Học cách học với AI (docs/how-i-learn.md, CLAUDE.md); file ôn tập docs/interview/qa-review.md.
- System design: khung 7 bước, LB, scale ngang, CAP; requirements + estimate bản 1 (số liệu mâu thuẫn, estimate chưa ra số) → đang sửa.
- Dời sang Ngày 4: OpenAPI, monorepo, C4/ERD, budget alert. Dời cuối tuần: sequences, AI phản biện thiết kế, ADR-001/002.

## Ngày 4 — T7 17/10/2026

- TaskFlow repo: scaffold monorepo pnpm + Turborepo + Next 16 (PR #1) và OpenAPI contract + types sinh tự động + Swagger UI (PR #2); CI xanh, đã merge cả hai.
- Đọc contract, trả lời 3 câu (Q9): 409 → phải cho người dùng quyết định, không tự thử lại; cursor ✅; fractional indexing là chủ đề mới (đã giải thích).
- Tự chấm:

## Ngày 5 — CN 18/10/2026

- TaskFlow: API giả bằng MSW 3 + openapi-msw, có type lấy từ contract (PR #3, đã merge): PATCH 409, move fractional index, RBAC, dev panel giả lập chậm / lỗi / sửa đồng thời; trang `/dev` để thử luồng 409.
- Theme từ `tokens.json` (Tailwind v4, tên biến theo shadcn), font IBM Plex (PR #4).
- Deploy Vercel: https://taskflow-blond-gamma.vercel.app (tự deploy khi merge master, có preview cho mỗi PR).
- Bất ngờ: MSW 3 đổi `onUnhandledRequest` thành `onUnhandledFrame`; `msw/browser` không chạy ở server → `next/dynamic({ ssr: false })`. AI viết sai logic move khi chỉ có `beforeId`, phát hiện lúc tự review → cần test ở ngày hàng rào.
- Tự chấm:

## Ngày 6 — T2 19/10/2026

- Lớp dữ liệu typed (openapi-fetch + TanStack Query) + AuthProvider (PR #5); AI dựng màn auth + onboarding (PR #6 → #7: PR xếp chồng bị merge vào branch trung gian, mở lại vào master).
- Đổi vai: AI dựng FE, mình review; học lại toàn bộ backend đã có (`docs/learning/backend-so-far.vi.md`), trả lời Q10: 404 vs 403 ✅; chưa biết race condition check-then-write; nhầm rotation với thời hạn token.
- Chốt mật khẩu tối thiểu 8 ký tự (PRD v1.2).
- Tự chấm:

## Ngày 7 — T3 20/10/2026

- AI dựng Today / Project (list + chi tiết, Move to, 409 giữ bản sửa) / Members (mời viewer theo project) + khung app, phân quyền viewer (PR #8). Playwright 13/13.
- Việc của mình: review PR #8 như senior FE.
- Tự chấm:

## Ngày 8 — T4 21/10/2026

- Nghỉ (không có buổi học).

## Ngày 9 — T5 22/10/2026 · Giai đoạn 1

- Plan: xếp hàng ưu tiên sau 03/11 + 2 điều kiện (chốt & thiết kế trọn v1; khóa UI sau GĐ2).
- Business brief bài mẫu: `docs/business/01-business-brief.md` (+ `.vi.md` hướng dẫn đọc, câu hỏi phản biện). Đề xuất v1: thêm activity log; comment/label/file/tìm kiếm sang v1.1 → chờ mình duyệt rồi nâng PRD v1.3.
- Trang /status v1 (taskflow PR #9): dữ liệu `apps/web/src/content/progress.json`; chuyển các route dùng API vào route group `(prototype)` để /status render tĩnh từ server.
- Còn lại cho gate: trả lời ≥ 2 câu phản biện, chốt phạm vi v1, nói pitch 60 giây tiếng Anh.
- Tự chấm:

## Ngày 10 — T6 23/10/2026

- Không có buổi học (chỉ scan job tự động).

## Ngày 11 — T7 24/10/2026

- Chốt phạm vi v1 như đề xuất trong brief → PRD v1.3 (comment/label/file/tìm kiếm sang v1.1; activity log theo dự án ở v1). Thêm màn activity log vào giai đoạn 2.
- Gate giai đoạn 1 chưa xong: 2 câu phản biện + pitch 60 giây, mình sẽ luyện sau. Pitch phải xong trước buổi present của giai đoạn 2.
- Giai đoạn 2, buổi 1 (taskflow PR #11): landing page ở `/` (vấn đề → 3 tính năng → cách hoạt động → giá dự kiến), `/demo` vào thẳng app bằng tài khoản demo, visual v2 (sidebar có icon + màu dự án, Today có câu tóm tắt + "Projects to watch", màn đăng nhập mới). Test: auth 6/6, app 13/13.
- Việc của mình: review PR #11 như senior FE (gợi ý: landing có nói quá điều prototype chưa làm được không? màu dự án có đủ tương phản không?).
- Giai đoạn 2, buổi 2:
  - PR #12: board Kanban kéo thả (chuột, cảm ứng, bàn phím; trình đọc màn hình đọc vị trí), thả xong thấy ngay (optimistic). Realtime qua WebSocket thật, MSW chặn trong trình duyệt; "đồng đội ảo" kéo/thêm task, có avatar online + thông báo. Test bắt được lỗi a11y: thẻ của viewer bị đọc là "disabled".
  - PR #13 (merge sau #12): AI soạn task từ brief (mock theo luật, ghi rõ trên UI) + activity log. Thêm 2 endpoint vào contract dạng nháp để giai đoạn 3 review. Test 44/44.
- Còn lại của giai đoạn 2 (25/10): dữ liệu demo, kịch bản demo, pitch deck 6–8 slide, video 2 phút, tập thuyết trình 5 phút; mentor + 2–3 người xem.
- Tự chấm:

## Ngày 12 — CN 25/10/2026 · Giai đoạn 2, buổi cuối

- Dữ liệu demo: 3 dự án ở các giai đoạn khác nhau (Website redesign, Mobile app, Brand guidelines), mô tả cho task chính; viewer tên Hana Le.
- Video demo 100 giây (Playwright quay tự động, có con trỏ + chú thích), nhúng vào landing page ("Watch the demo"); WebM + MP4.
- Pitch deck 8 slide có speaker notes: https://claude.ai/artifact/AatZ6Tk9aQ8wCEM3Q6LcDC (cần Share trước khi gửi).
- Kịch bản demo 5 phút + câu hỏi khó + tin nhắn xin góp ý: `docs/business/02-demo-script.md` (+ `.vi.md`); bảng ghi góp ý `03-feedback.md`.
- Việc của mình: luyện pitch 60 s + demo 5 phút; gửi cho anh + 2–3 người; ghi góp ý. Gate giai đoạn 2 = góp ý xong, sửa điều ≥ 2 người nói, khóa UI.
- Tự chấm:

## Ngày 13 — T2 26/10/2026 · Giai đoạn 3, buổi 1

- C4 mức 1–2 + ERD cho toàn bộ v1 (bài mẫu), công khai trong taskflow `docs/architecture/` (PR); giải thích tiếng Việt + 5 câu phản biện: `docs/architecture/02-c4-erd.vi.md`.
- Quyết định chính: modular monolith (API + worker), WebSocket trong API + Redis pub/sub, transactional outbox, AI gọi đồng bộ có timeout + rate limit, Postgres là nguồn sự thật duy nhất.
- Tài liệu yêu cầu cập nhật theo PRD v1.3.
- Việc của mình: đọc, trả lời 2–3 câu phản biện; vẫn gom góp ý prototype.
- Tự chấm:

## Ngày 14 — T3 27/10/2026

- Không có buổi học (bận).

## Ngày 15 — T4 28/10/2026 · Giai đoạn 3, buổi 2–3

- Viết lại `02-c4-erd.vi.md` theo kiểu dễ hiểu (đi từ prototype, mỗi hộp = một vấn đề) sau khi bản đầu quá nhiều thuật ngữ.
- Trả lời 2 câu kiểm tra (Q12): câu 1 đúng phần bản thật; câu 2 nhầm Redis = session, thực ra là realtime giữa các instance.
- Sequence diagram 3 luồng khó + bảng tin nhắn realtime + ADR-001 (NestJS + Prisma) + ADR-002 (AWS, cấu hình demo/production) — taskflow PR; giải thích tiếng Việt `docs/architecture/03-sequences-adr.vi.md`.
- Giữ plan: backend bắt đầu 29/10.
- Việc của mình: đồng ý/phản đối 4 quyết định + 1 câu kiểm tra; tạo AWS budget alert.
- Tự chấm:

## Ngày 16–17 — T5–T6 29–30/10/2026

- Không có buổi học (bận).

## Ngày 18 — T7 31/10/2026 · Giai đoạn 4, buổi 1

- Đọc `03-sequences-adr.vi.md` vẫn không hiểu → đổi cách dạy: **code chạy trước, giải thích sau, mỗi buổi 1 khái niệm**. Chấp nhận các lựa chọn mặc định (NestJS, Prisma, AWS); merge PR #16.
- Backend thật đầu tiên (taskflow PR #17): NestJS + Prisma + Postgres; auth đủ (register, login, refresh xoay vòng + phát hiện dùng lại, logout, /me); 15 test e2e với Postgres thật; CI chạy test backend; lint chặn quên `await`.
- Bài học thật: cố tình làm hỏng code mà 1 test vẫn xanh (test race dựa vào may rủi thời gian) → viết lại test ép đúng tình huống xấu nhất.
- Lịch còn lại trước 04/11: CN phân quyền (làm cùng), T2–T3 task + 409 (mình tự viết lõi); realtime + deploy sau 04/11.
- Tự chấm:

## Ngày 19–20 — CN–T2 01–02/11/2026

- Không có buổi học. PR #17 xanh CI (sửa: lint cần `prisma generate` trước), chờ merge.

## Ngày 21 — T3 03/11/2026 · Giai đoạn 4, buổi 2

- Merge PR #17. Trả lời Q13 (bỏ `usedAt: null` thì sao): đúng kết quả (kẻ trộm giữ được phiên), sai cơ chế (cả hai request cùng thắng → family tách 2 nhánh, không ai phát hiện).
- Phân quyền + cách ly tenant (taskflow PR #18): bảng projects/project_viewers, API tạo workspace + list/tạo project. **Mình tự viết `decide()`** (bảng quyền 4 vai trò, 403 vs 404) → 18/18 test unit xanh lần đầu; tổng 42 test.
- Khái niệm của buổi: 403 = ở trong nhưng vai trò không đủ; 404 = không được biết nó tồn tại (người ngoài, viewer chưa được mời).
- Lưu ý: commit đầu tiên của mình dùng email công ty → đổi `git config user.email` sang email cá nhân trong repo taskflow.
- Tiếp theo: tasks + 409 + kéo-thả (mình tự viết lõi), rồi realtime + deploy, song song nộp CV từ 04/11.
- Tự chấm:

## Plan mới — 03/11

- Chốt thứ tự: làm xong project (trừ AI) → phần AI = ôn CCAF bằng thực hành → ôn CCAF, **thi 12/12** → nộp CV + luyện phỏng vấn từ 14/12. Lịch: mục "Cập nhật 03/11" trong `docs/plan-4-tuan.md`.

## Ngày 22–24 — T4–T6 04–06/11/2026 · Giai đoạn A, Tasks 1

- AI dựng bảng `tasks`, API tạo + xem task (cuối cột, phân trang cursor, `COLLATE "C"`), 19 test mới. **Mình tự thêm `task:create` vào `decide()`** → 24/24 unit, 61/61 tổng xanh (taskflow PR #19).
- Khái niệm: viewer được mời → 403 (xem được, không sửa được); viewer chưa mời → 404. TypeScript bắt lỗi khi thêm action mới mà chưa viết luật.
- 05/11 không có buổi → lùi lịch 1 ngày, dùng ngày dự phòng 15/11.
- Chia sẻ prototype + tài liệu thiết kế cho anh Hải để xin góp ý.
- ⚠️ Commit vẫn dùng email công ty → đổi `git config user.email` trong repo taskflow.
- Tự chấm:

## Ngày 25–26 — T6–T7 06–07/11/2026 · Giai đoạn A, Tasks 2 (409)

- AI dựng API xem/sửa task, phản hồi 409 kèm bản mới nhất, 17 test mới. **Mình tự viết `updateIfVersion()` + `task:update`** (taskflow PR #20); 80/80 test.
- 3 lần sửa: (1) còn `throw` và chưa tăng version; (2) `catch` bắt mọi lỗi → giấu lỗi thật thành 409; (3) chỉ bắt P2025, ném tiếp lỗi khác. Bài học: chỉ bắt đúng lỗi mình hiểu.
- Thêm `TEST_DATABASE_URL` để test không bao giờ xoá nhầm DB dev. Đã đổi sang email cá nhân khi commit ✅.
- PR #19 có 2 lỗi do bot Codex tìm ra (tên toàn dấu cách, cursor giả) → đã sửa ở cả 4 chỗ cùng kiểu lỗi.
- Tự chấm:

## Ngày 27–28 — CN–T2 08–09/11/2026 · Giai đoạn A, Tasks 3 (kéo-thả)

- AI dựng API `move` + hàm `positionBetween()` (fractional indexing: chèn khoá mới giữa 2 hàng xóm, chỉ ghi 1 dòng), 19 test mới. Mình viết nhánh `beforeId` nhưng đổi chỗ 2 nhánh (afterId ↔ beforeId) → AI sửa và giải thích (chủ đề mới, theo "I do → we do") (taskflow PR #21); 99/99 test.
- Mẹo nhớ: `afterId` = thẻ nằm TRÊN → biên dưới là nó, biên trên là thẻ ngay dưới nó; `beforeId` thì ngược lại.
- ⚠️ Commit trên máy khác vẫn dùng email công ty → set `git config user.email` trên MỌI máy.
- Lịch chậm ~2 ngày (buffer đã dùng): còn nối giao diện vào API thật → deploy → realtime.
- Tự chấm:

## Ngày 28 (tối) — T2 09/11/2026 · Giai đoạn A, giao diện chạy trên API thật

- Bản dịch tiếng Việt toàn bộ comment + tên test backend: `docs/learning/backend-code.vi.md`.
- PR #21 (kéo-thả) merge; bot Codex tìm ra lỗi 2 hàng xóm không sát nhau → đã sửa.
- Giao diện chạy với API thật (taskflow PR #22): Next chuyển `/api/v1` sang API (cùng origin → cookie SameSite=Strict chạy, không cần CORS); 401 → refresh 1 lần → gửi lại request; refresh "mỗi lúc một lần".
- Bài học thật: tải lại trang bị đá ra login vì React (dev) chạy effect 2 lần → 2 lần refresh cùng cookie → server coi là trộm và thu hồi cả family. Chính cơ chế Q13 bắt được lỗi của client.
- Màn chưa có API (Today, Members, Activity, AI, realtime) hiện "Coming soon". Prototype trên Vercel vẫn dùng mock.
- Tiếp theo: deploy (AWS, cấu hình demo).
- Tự chấm:

## Ngày 29–30 — T3–T4 10–11/11/2026 · Giai đoạn A, deploy API lên AWS

- Tính giá trước: cấu hình demo của ADR-002 (ECS + ALB + RDS) ~65–70 đô/tháng → chọn phương án dự phòng 1 máy EC2 + Docker Compose (~13 đô/tháng).
- taskflow PR #23: Dockerfile, CloudFormation (`taskflow-demo.yaml`), `compose.yaml`, Caddyfile, `deploy.sh`, workflow "Deploy API". Codex tìm 3 lỗi (log boot lộ mật khẩu, `API_IMAGE` không được lưu, Caddy không nạp lại cấu hình) → đã sửa.
- Mình tự làm trên AWS: tạo stack, đặt 3 biến GitHub, chạy workflow, cập nhật stack bằng change set.
- Bài học thật: lần deploy đầu lỗi `Not authorized to perform sts:AssumeRoleWithWebIdentity`. Repo tạo sau 7/2026 gửi `sub` có kèm ID (`repo:OWNER@ID/NAME@ID:ref:...`), luật trong role chỉ so tên. Tìm giá trị thật bằng CloudTrail (`userIdentity.userName`) → PR #24 → deploy xanh.
- Kết quả: API chạy production qua HTTPS, `GET /me` trả 401.
- Trang minh hoạ: luồng deploy 10 bước (https://claude.ai/artifact/EWVjYXphY7gq7q456Kkgdr), OIDC (https://claude.ai/artifact/MP2LjgmbX5KECR1mN1pC3M).
- Mình tự tóm tắt lại được luồng deploy; 2 chỗ cần nhớ: quyền của DeployRole chỉ gồm đẩy image + gửi lệnh tới 1 máy (không phải cả stack); `deploy.sh` do máy EC2 chạy, GitHub chỉ gửi lệnh qua SSM.
- Tiếp theo: trỏ web trên Vercel vào API thật (mốc "màn chính chạy API thật trên production"), rồi realtime.
- Tự chấm:

## Ngày 31 — T5 12/11/2026 · Giai đoạn A, web chạy trên API production

- Tạo project Vercel thứ hai (`taskflow-u8sb`) với `API_URL` + `NEXT_PUBLIC_API_MOCKING=disabled`; prototype dữ liệu mẫu giữ nguyên ở địa chỉ cũ để demo.
- Bài học thật: `/api/v1/me` trả 404 dù biến đặt đúng. Turborepo chạy build ở chế độ strict, chỉ truyền biến đã khai báo; `NEXT_PUBLIC_*` được tự nhận, `API_URL` thì không → Next không tạo rewrite. Sửa: khai báo `API_URL` trong `turbo.json` (taskflow PR #26).
- Kết quả: https://taskflow-u8sb.vercel.app đăng ký, tạo project, tạo task, kéo thả, tải lại vẫn còn dữ liệu → **đạt mốc "màn chính chạy API thật trên production"**.
- Tiếp theo: Realtime 1 (WebSocket gateway, 1 instance).
- Tự chấm:

## Ngày 32–35 — T5 12/11 → T2 16/11/2026 · Giai đoạn A, Realtime phần 1

- Làm theo 4 lát, mỗi lát: mình duyệt danh sách test → AI viết test đỏ → code cho xanh. 13–14/11 không học.
- Lát 1 (12/11): gateway WebSocket tại `/api/v1/realtime`, tin `auth` đầu tiên mang access token. Lát 2 (15/11): `subscribe` dùng lại `requireProject` của REST, `presence`. Lát 3 (16/11): `task.changed` sau khi tạo/sửa/kéo task thành công. Lát 4 (16/11): web nối thẳng tới API vì Vercel không chuyển tiếp WebSocket.
- taskflow PR #28: 25 test mới (126 test API). Đã chạy trên production: kéo task ở cửa sổ này, cửa sổ kia tự đổi.
- Bài học thật (Codex bắt được): có realtime thì form sửa task gửi bản nháp cũ kèm số phiên bản mới nhất → ghi đè thay đổi của người khác mà không có 409. Sửa: form nhớ phiên bản lúc bắt đầu sửa. Khoá lạc quan chỉ đúng khi gửi phiên bản mà người dùng đã nhìn thấy.
- Câu hỏi đã trả lời: Q14 (hàng đợi promise mất `.catch`). Mình mới thấy phần "mất log"; phần chính là các tin sau bị bỏ qua và tiến trình Node có thể thoát.
- Hình minh hoạ realtime: https://claude.ai/artifact/PpdBsW9srLEo5TowyksYFL. Bản dịch comment: `docs/learning/backend-code.vi.md` mục 9.
- Giới hạn còn lại: chỉ đúng với 1 máy chủ; mất tin nếu máy sập giữa lúc ghi và lúc phát; chưa tự nối lại khi rớt mạng.
- Lịch: giai đoạn A chậm khoảng 4–5 buổi. **Chốt (16/11): làm trọn Members ngay hôm nay, AI trọn vẹn 17–22/11, ôn CCAF từ 23/11.** Realtime 2, email lời mời thật, Today/Activity dời sau 12/12. Lịch mới: mục "Cập nhật 16/11" trong `docs/plan-4-tuan.md`.
- Tự chấm:

## Ngày 35 (tiếp) — T2 16/11/2026 · Giai đoạn A, Members

- Trọn phần Members theo contract v1: xem thành viên + lời mời đang chờ, mời theo email (owner/admin; chỉ owner mời được admin; viewer phải kèm project).
- Lỗ hổng thiết kế phát hiện hôm nay: contract v1 tạo được lời mời nhưng không có cách nào nhận lời mời. Bổ sung vào contract trước rồi mới code: `GET /invitations/{token}` (xem trước, không cần đăng nhập) và `POST /invitations/{token}/accept`.
- Chưa gửi email thật: trang Members hiện link mời để copy (hiện đúng một lần). Database chỉ lưu mã băm SHA-256 của token, hạn 7 ngày.
- Hai ý đáng nhớ cho phỏng vấn: (1) có link chưa đủ, phải đăng nhập đúng email được mời (link bị chuyển tiếp không cho người khác vào); (2) "giành" lời mời bằng một câu `updateMany ... WHERE accepted_at IS NULL`, cùng kiểu với refresh token và khoá lạc quan.
- taskflow PR #30: 20 test mới (156 test API). Đã thử ở máy bằng 3 trình duyệt: mời → đăng ký qua link → vào workspace; tài khoản khác bị từ chối; link dùng rồi thì hết hiệu lực.
- Không làm (không có trong contract v1): đổi vai trò, xoá thành viên, huỷ lời mời. Email lời mời thật: sau 12/12.
- Bản dịch comment: `docs/learning/backend-code.vi.md` mục 10.
- PR #30 merge, deploy xong (migration `invitations` chạy trên production).
- Xem dữ liệu production: cân nhắc chuyển Postgres sang Neon (PR #31, đóng), mở cổng 5432 theo IP (không chọn). **Chốt: giữ Postgres trên EC2, vào bằng SSM port forwarding** (PR #32): Postgres chỉ nghe `127.0.0.1` trên server, máy mình chạy `aws ssm start-session ... AWS-StartPortForwardingSession` rồi Navicat nối `localhost:5433`. Không mở cổng nào, không SSH. Đã kết nối được.
- Bài học: Git Bash giữ nguyên dấu `\` trong nháy đơn, nên JSON viết cho PowerShell bị hỏng; dùng dạng `--parameters portNumber=5432,localPortNumber=5433` chạy được mọi shell.
- Bài học git: sau khi nhánh bị force-push, máy khác phải `git fetch` + `git reset --hard origin/<nhánh>`, không `git pull` (pull trộn lại commit cũ).
- Mai (17/11): giai đoạn B bắt đầu: gọi Claude thật, tool use, structured output.
- Tự chấm:

## Ngày 36–38 — T3 17/11 → T5 19/11/2026 · Giai đoạn B, AI tạo task nháp

- Cách làm giai đoạn B (chốt 16/11): mình viết code chính, Claude hướng dẫn, viết test (sau khi mình duyệt danh sách) và review. Thực tế: mình làm bước 1–2 (script gọi Claude, structured output, system prompt); bước 4 (endpoint) mình nhờ Claude viết mẫu.
- Bước 1: gọi Claude lần đầu (Opus 5.5). Response là mảng block (`thinking`, `text`) nên phải lọc theo `type`; token suy nghĩ cũng tính tiền.
- Bước 2: structured output (`output_config.format` + JSON Schema). Lần đầu JSON đúng hình dạng nhưng mọi `dueDate` đều null: **schema ép được hình dạng, không ép được ý nghĩa**. Sửa bằng system prompt có ngày hôm nay và luật ngày ("next Friday" = thứ Sáu tuần sau → 27/11). Khoảng 1,2 cent mỗi lần gọi.
- Bước 4 (taskflow PR #33, đã lên production): `POST /projects/{id}/task-drafts`. Kiểm tra quyền và dữ liệu trước khi gọi Claude (không tốn tiền cho request bị từ chối); kiểm tra lại từng task nháp bằng Ajv theo contract, bỏ task hỏng, tối đa 20, không lưu gì; Claude lỗi hoặc quá 20 giây → 503; thiếu key thì API vẫn chạy. 10 test e2e dùng Claude giả (166 test API xanh). Contract thêm 503.
- Đã thử trên production: đoạn mô tả Acme ra 5 task, đúng ngày 27/11, bảng giá và ra mắt là High.
- Môi trường cloud: tạo môi trường riêng "TaskFlow" cho 2 repo; key Claude không lưu được qua network secret (Anthropic chặn), chỉ đặt được bằng biến môi trường.
- Còn lại của giai đoạn B: eval trong CI (đoạn mô tả Acme là ca eval đầu tiên), MCP server, skill/hook/subagent. Rate limit cho tính năng AI vẫn dời sau 12/12; tạm dùng giới hạn chi tiêu trên Claude Console.
- Tự chấm:

## Ngày 39–42 — T6 20/11 → T2 23/11/2026 · Giai đoạn B, eval

- Eval là "test cho prompt": viết sẵn đầu vào + đáp án mong đợi **trước khi** chạy model, chạy model thật, chấm điểm. Test e2e dùng Claude giả nên không nói gì về chất lượng task nháp; eval thì có.
- 18 ca (`apps/api/evals/task-drafts/cases.json`), mỗi ca có `today` cố định, việc bắt buộc / tuỳ chọn / cấm, luật ngày, khoảng số task và một "bẫy" (prompt injection, hạn bị dời, khách đổi ý, mail chuyển tiếp, trộn Việt–Anh, nhắc trùng, brief mơ hồ, brief không có việc). Mình duyệt danh sách ca; thay 5 ca na ná nhau bằng ca "bẩn" hơn.
- Chấm 2 lớp: **code** chấm những gì chấm chính xác được (ngày, độ ưu tiên, số task, ngôn ngữ, đúng contract); **model khác (Sonnet 5.5)** chỉ chấm nghĩa (task nào ứng với việc nào, việc bịa, việc cấm, trùng). Không để model tự chấm bài của chính nó.
- Bài học lớn: lần chạy đầu fail 2 ca, và **cả 2 đều do eval sai, không phải model** (đáp án ngày của priority-words sai; luật judge cho vague-redesign không nhất quán). Phải đọc trace của ca fail trước khi tin con số.
- Kết quả (1 lần/ca): Opus 18/18 (khoảng 95%: 82–100%), Haiku 17/18 (74–99%), Haiku rẻ hơn ~4,5 lần. Hai khoảng chồng nhau → 18 ca × 1 lần chưa phân biệt được hai model; production giữ Opus. Muốn so cho chắc: `--reps 3`. Khoảng Wilson thay cho "p ± 1,96·√…" vì cái sau ra "± 0%" khi đạt 100%.
- CI (taskflow PR #35, đã merge): PR nào đụng `apps/api/src/ai/**` hoặc eval thì tự chạy eval (~0,3 $), có thể chạy tay với `reps`. Key CI riêng trong GitHub secret.
- Codex bắt 3 lỗ hổng đều cùng một kiểu: **grader làm điểm đẹp hơn thực tế** (bỏ ca bị cụt khỏi mẫu số; >20 task thì bỏ qua kiểm tra hợp lệ; request judge chạy quá trần thời gian). Thêm: key sai thì runner exit 1 thay vì xanh giả. Câu hỏi luôn phải hỏi: "ca nào bị loại khỏi mẫu số?"
- Trang /status: taskflow PR #36.
- Chưa làm của giai đoạn B: MCP server, skill/hook/subagent. Theo lịch 16/11 hôm nay (23/11) bắt đầu ôn CCAF, nên phần này **cần mình chốt**: dời sau 12/12 hay chen vào lúc ôn (MCP cũng là một mảng của đề CCAF).
- Tự chấm:

## Ngày 43–44 — T3 24/11 → T4 25/11/2026 · Giai đoạn C, CCAF

- Chuyển sang ôn CCAF (24/11). MCP còn dở để trên nhánh `feat/mcp-server` (có `list_projects` + test); `list_tasks`, `create_task`, skill/hook/subagent tạm dừng, có thể quay lại làm bài thực hành tuần 2.
- Có Exam Guide chính thức v1.1: 60 câu, 120 phút, 4/6 scenario, đậu 720/1000. Lịch ôn theo từng task statement: `docs/ccaf/README.md`; câu sai/phân vân: `docs/ccaf/practice-log.md`.
- Domain 1 (27%) xong cả 7 task statement: 12/12 câu luyện. Chỗ phân vân duy nhất: prompt caching không phải "bộ nhớ", API stateless, lịch sử hội thoại là việc của mình.
- Cách đề nghĩ (rút từ câu mẫu): luật bắt buộc + hậu quả lớn → code (hook/gate), không phải prompt; chọn cách vừa đủ sửa đúng gốc; đọc manh mối trong đề ("log không lỗi", "làm đúng phần được giao", "không phụ thuộc nhau").
- Tự chấm:

## Ngày 45–48 — T5 26/11 → T7 28/11/2026 · Giai đoạn C, CCAF

- 27/11: nhận thông báo layoff. Đăng ký thi sớm khi còn tài khoản partner: **CCAF dời lên CN 06/12** (đã đặt lịch), **Professional (CCAR-P) T5 31/12**. Lịch ôn mới: `docs/ccaf/README.md`. Việc cần làm: đổi email Credly sang email cá nhân, lưu exam guide + xác nhận đăng ký, hỏi điều khoản khi nghỉ việc ở công ty partner.
- Domain 2 (tool & MCP) 8/8, Domain 3 (Claude Code) 8/8. Tổng 28/28 câu luyện, chưa sai câu nào; đề thử 1 (T2 30/11) mới là phép thử thật.
- Ý nhớ: mô tả tool là cách model chọn tool; lỗi có phân loại (transient/validation/business/permission) + isRetryable; "0 kết quả" không phải lỗi; tool_choice ép đúng tool chạy trước; `.mcp.json` (team) vs `~/.claude.json` (cá nhân); CLAUDE.md 3 tầng, user-level không lên git; `context: fork`; rule theo glob cho file rải rác; `-p` trong CI; instance độc lập review tốt hơn session tự viết.
- Tự chấm:

## Ngày 49 — CN 29/11/2026 · Giai đoạn C, CCAF

- Học xong Domain 4 (prompt & structured output) 8/8 và Domain 5 (context & reliability) 7/8. Hết 5 domain: 43/44 câu luyện.
- Câu sai: khách **đòi gặp người** thì escalate ngay, không điều tra trước; chỉ "ghi nhận + đề nghị giải quyết" khi khách bực mà chưa đòi.
- Ý nhớ: tiêu chí cụ thể thay cho "be conservative"; few-shot cho ca mơ hồ và định dạng; schema chặn lỗi cú pháp, không chặn lỗi ngữ nghĩa; trường nullable để model khỏi bịa; retry vô ích khi thông tin không có trong input; Batch API theo độ trễ (pre-merge → sync); case facts block; lost in the middle; access failure ≠ empty result; accuracy theo từng loại/trường; giữ cả hai số liệu mâu thuẫn kèm nguồn và ngày.
- Từ hôm nay: lý thuyết tiếng Việt (giữ term tiếng Anh), câu luyện và đề thử toàn tiếng Anh theo kiểu đề thật.
- Mai (T2 30/11): đề thử 1, 60 câu / 4 scenario / 120 phút.
- Tự chấm:

## Ngày 59 — T4 09/12/2026 · Giai đoạn C, CCAF

- **Thi CCAF tại test center: ĐỖ, 845/1000** (đỗ từ 720).
- Đã thêm "Anthropic: Claude Certified Architect – Foundations, Dec 2026 (scored 845/1000)" vào mục Certifications của CV.
- Tiếp theo: CCAR-P (T5 31/12). Lên kế hoạch ôn khi có exam guide Professional.
- Tự chấm:

## Điều chỉnh plan — 17/10
- DSA tạm hoãn.
- Nộp CV + chỉnh CV/LinkedIn dời sang tuần 4 (từ 04/11). Scan job vẫn chạy hằng ngày.

## Điều chỉnh plan — 17/10 (lịch Ngày 5–8+)

Tính đến Ngày 4: còn nợ ~1,5 ngày khối lượng (nửa Ngày 3: C4, ERD, sequence, ADR-001/002, budget alert; gần trọn Ngày 4: prototype + deploy). Với nhịp ngày ngắn (ngày thường ~2 h) và "I do → we do → you do", phần nợ + hàng rào chất lượng dàn ra 7 buổi → backend bắt đầu 25/10 thay vì 19/10.

| Ngày | Mục tiêu chính | Ai viết |
| --- | --- | --- |
| CN 18/10 (4 h) | Khung prototype lên production: MSW, theme từ `tokens.json`, deploy Vercel | AI làm mẫu |
| T2 19/10 (2 h) | openapi-fetch + TanStack Query; màn Login / Signup / Onboarding | Nối dữ liệu: AI làm mẫu; màn: mình viết trước |
| T3 20/10 (2 h) | Today + Project list / task detail, UI xử lý 409 | Mình viết, AI review |
| T4 21/10 (2 h) | Members, trạng thái empty/loading/error, mobile → prototype xong | Mình viết, AI review |
| T5 22/10 (2 h) | C4 (mức 1–2) + ADR-001 (NestJS + Prisma) | AI làm mẫu |
| T6 23/10 (2 h) | Sequence "kéo thả realtime" + ADR-002 (hạ tầng) + AI phản biện thiết kế | Làm cùng |
| T7 24/10 (4 h) | Hàng rào chất lượng. **Chốt cắt scope** cho tuần 2–3 (ứng viên: thu gọn P2, bỏ đính kèm file / full-text search) | AI làm mẫu |
| CN 25/10 → | Backend TDD: auth → workspace/RBAC → task/409/move → realtime…; ERD vẽ cùng Prisma schema | AI làm mẫu → làm cùng |

Chen vào lúc nào cũng được: budget alert AWS (trước 28/10), SD URL shortener (một buổi cuối tuần). Giữ nhịp ngày ngắn; bù chậm bằng cắt scope, không kéo dài ngày học.

## Điều chỉnh plan — 19/10 (đổi vai ở phần màn hình)

Frontend là thế mạnh (7 năm), tự viết thêm màn hình không giúp lấp khoảng trống backend. Từ nay: **AI dựng các màn hình frontend, mình review như senior FE** (15–20 phút/lần, cũng là luyện review code AI). Giờ tự học dồn sang backend; backend kéo lên sớm 1 ngày.

| Ngày | Mục tiêu chính |
| --- | --- |
| T2 19/10 | AI dựng màn auth + onboarding; mình học lại toàn bộ phần backend đã có (contract, vòng đời request, authn/authz, 409, auth token) |
| T3 20/10 | AI dựng Today / Project / Members, mình review → prototype xong |
| T4 21/10 | C4 (mức 1–2) + ADR-001 |
| T5 22/10 | Sequence "kéo thả realtime" + ADR-002 + AI phản biện thiết kế |
| T6 23/10 | Hàng rào chất lượng |
| T7 24/10 | Backend TDD bắt đầu (auth). Chốt cắt scope tuần 2–3 |
| CN 25/10 → | Backend tiếp: workspace/RBAC → task/409/move → realtime… |

## Điều chỉnh plan — 22/10 (góp ý mentor: làm theo công đoạn)

Mentor: prototype còn đơn sơ; làm theo hướng business: bài toán → ý tưởng → present prototype → system design → code sau cùng; track hằng ngày, có trang status để show. Lịch mới: mục "Cập nhật 22/10" trong `docs/plan-4-tuan.md`.

Tóm tắt: GĐ1 bài toán + /status (22/10) → GĐ2 prototype "hoành tráng" + pitch (23–25/10) → GĐ3 system design (26–28/10) → GĐ4 code backend lõi (29/10–03/11) → tuần 4 phỏng vấn. Phần chưa kịp làm trước 04/11 không cắt mà xếp hàng ưu tiên (xem dòng dưới).
- Chốt (22/10): không cắt mà **xếp hàng ưu tiên** phần còn lại sau 03/11; hai điều kiện: chốt phạm vi + thiết kế trọn v1 từ đầu, khóa UI sau giai đoạn 2. Soạn tin nhắn gửi mentor xác nhận hướng.

