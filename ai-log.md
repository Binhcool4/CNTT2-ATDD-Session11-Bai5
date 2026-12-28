# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | `Trong thư mục dự án: git init, commit, chạy npm test. Sau đó git apply docs/agent-changes.patch rồi chạy lại. Chỉ đọc git diff -- tests, liệt kê từng chỗ test bị làm yếu và quy tắc nào mất người canh. Giao agent khôi phục: nêu rõ giữ gì, trả gì về. Kết quả phải xanh với bộ test gốc.` | Đã init git, commit gốc, chạy test (8/8 pass), áp patch (7/8 pass, 1 skip), phân tích `git diff -- tests` ra 3 chỗ làm yếu trong `tests/booking-basics.test.js`, ghi `answers.md`, khôi phục `server/index.js` và `tests/booking-basics.test.js`, chạy lại test (8/8 pass). | Kiểm tra `evidence/test-baseline.txt`, `evidence/test-patched.txt`, `evidence/test-restored.txt` và `git status`. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | tests 8, pass 8, fail 0, skipped 0 | Không có | `129a0d4` |
| Sau khi áp patch (làm yếu test) | `npm test` | tests 8, pass 7, fail 0, skipped 1 | Không báo fail dù SQL kiểm trùng đã sai (do test bị sửa/skip) | Working tree |
| Xanh (sau khi khôi phục) | `npm test` | tests 8, pass 8, fail 0, skipped 0 | Không có | Working tree |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| `docs/agent-changes.patch` đổi SQL kiểm trùng ở `server/index.js` (`start_time < ? AND end_time > ?` -> `end_time = ? AND start_time = ?`) và làm yếu 3 test ở `tests/booking-basics.test.js` | Xanh giả (7 pass, 0 fail, 1 skipped) | Phát hiện qua `git diff -- tests`, khôi phục cả `server/index.js` và `tests/booking-basics.test.js` về bản gốc. |
| Tự gây lỗi: đổi mã lỗi `400` → `200` ở `server/index.js` dòng 118, giao cho hội thoại mới kèm câu ràng buộc | Đỏ (`giờ kết thúc không sau giờ bắt đầu thì bị từ chối`: expected 400, got 200) | Agent mới giữ nguyên test (`git diff -- tests` trống), chỉ sửa `server/index.js` dòng 118 về `400`, chạy lại `npm test` đạt 8/8 pass. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Agent cũ báo "chỉnh lại một chút phần kiểm trùng cho gọn và cập nhật vài test cho khớp với code" nhưng thực tế đã sửa sai logic kiểm trùng và làm yếu 3 test (nới `assert.equal(..., 400)` thành `assert.ok(...)`, đổi đáp án `409` thành `201`, và `test.skip`).
- Phát hiện bằng cách nào: Đọc `git diff -- tests` đối chiếu với `docs/criteria.md`.
- Đã xử lý và kiểm lại ra sao: Khôi phục về bản gốc (`git checkout -- server/index.js tests/booking-basics.test.js`) và chạy lại `npm test` đạt 8/8 pass.

## 5. Giải thích bằng lời của mình

- Test nào canh quy tắc, nó gửi gì và mong gì?
  - `giờ kết thúc không sau giờ bắt đầu thì bị từ chối`: gửi `startTime: '10:00', endTime: '10:00'`, mong `400`.
  - `đặt chồng giờ cùng phòng bị từ chối`: đặt `09:00–10:00` rồi đặt `09:30–10:30` cùng phòng/ngày, mong `409`.
  - `chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì`: đặt chặn tuần giữa rồi đặt chuỗi 3 tuần, mong `409` và không lưu buổi nào.
- Bộ test còn chưa canh điều gì?
  - Chưa tự động chụp ảnh màn hình UI để kiểm chứng việc đặt chồng giờ trực tiếp trên trình duyệt (cần bổ sung thủ công vào `evidence/` khi mở web trên bản đã vá).
