# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm (chị Linh), mình muốn in ra màn hình danh sách các thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau mà không phải dò sổ tay.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mức quỹ `MONTHLY_DUES` là `100.000 đ`; chỉ tính thành viên có `active: true` lúc chạy lệnh; nộp nhiều lần trong tháng cộng dồn và so tên bằng `samePerson`; khoản chi (số âm) không tính vào phần đã nộp; thứ tự và tên in theo `data/members.json`, tiền in bằng `vnd`. Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ → mã thoát.

1. Tháng có người chưa nộp đủ (Bình nộp hai lần `"bình "` + `"Bình"` đủ 100.000 đ; khoản chi `-120.000` của Linh không trừ vào phần đã nộp; An có `active: false` không tính): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ: `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ: `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng gõ sai dạng (lỗi in ra stderr bằng `console.error`): `node src/app.js unpaid 2026-13` → in `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu tham số tháng (lỗi in ra stderr bằng `console.error`): `node src/app.js unpaid` → in `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Phần cũ không đổi và dữ liệu `data/` giữ nguyên: `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `npm test` → 6/6 test qua hết → mã thoát 0; `git status --short data/` → không in gì → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động (chị Linh tự nhắn).
- Ghi hay sửa sổ quỹ trong `data/` (lệnh chỉ đọc và in ra màn hình).
- Chuyển tiền nộp dư (như Linh nộp 150.000 đ tháng 11) sang tháng sau.
- Tính theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét `active: true` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS (`require`, `module.exports`); lệnh mới tính toán trong một tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; `npm test` qua hết; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `node src/app.js unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
