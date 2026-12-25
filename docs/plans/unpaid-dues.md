# Plan: Lệnh `unpaid` in người chưa nộp quỹ tháng

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); xong mỗi task thì dừng để Nam đọc diff (theo `AGENTS.md`, agent không tự lưu commit).

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in ra màn hình các thành viên đang trong nhóm (`active: true`) chưa nộp đủ quỹ tháng kèm số còn thiếu, giữ nguyên lệnh `total`, các test cũ và dữ liệu `data/`.

**Architecture:** Tách phần tính toán và định dạng dòng in vào tệp mới `src/dues.js` (dùng lại `MONTHLY_DUES`, `entriesOfMonth`, `monthLabel`, `vnd`, `samePerson`). `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả hoặc lỗi qua `console.error` và đặt mã thoát. Thêm test tự động trong `test/dues.test.js`.

**Tech Stack:** Node 22, CommonJS (`require`, `module.exports`), `node:test`, không cài thêm gói npm.

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn, không viết hàm trùng.
- Lệnh mới tính toán trong `src/dues.js`; `src/app.js` chỉ nối lệnh.
- Lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm.
- `npm test` qua hết sau mỗi task; xong mỗi task thì dừng để Nam đọc diff.

---

### Task 1: Tạo `src/dues.js` tính khoản còn thiếu và định dạng dòng in

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`); `monthLabel` (`src/month.js`); `vnd` (`src/format.js`); `samePerson` (`src/people.js`).
- Produces: `unpaidMembers(entries, members, month) -> { hasPayments: boolean, unpaid: Array<{ name: string, remaining: number }> }` và `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `unpaidMembers(entries, members, month)` trong `src/dues.js`**

Lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`, sau đó chỉ giữ các khoản nộp có `amount > 0` (bỏ qua khoản chi có `amount <= 0`). Nếu danh sách khoản nộp rỗng thì trả `{ hasPayments: false, unpaid: [] }`. Ngược lại, duyệt từng thành viên có `active === true` theo đúng thứ tự trong `members`, cộng dồn `amount` của các khoản nộp khớp tên bằng `samePerson(entry.name, member.name)`. Nếu tổng đã nộp nhỏ hơn `MONTHLY_DUES` thì thêm `{ name: member.name, remaining: MONTHLY_DUES - paid }` vào `unpaid`.

- [ ] **Step 2: Viết `unpaidLines(entries, members, month)` trong `src/dues.js`**

Gọi `unpaidMembers(entries, members, month)`:
- Nếu `!hasPayments`: trả `[` + `` `Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.` `` + `]`.
- Nếu `unpaid.length === 0`: trả `[` + `` `Tháng ${monthLabel(month)}: mọi người đã nộp đủ.` `` + `]`.
- Ngược lại: trả mảng gồm dòng tiêu đề `` `Tháng ${monthLabel(month)}: ${unpaid.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` `` và mỗi người một dòng `` `- ${u.name}: còn thiếu ${vnd(u.remaining)}` ``. Xuất `{ unpaidMembers, unpaidLines }`.

- [ ] **Step 3: Kiểm `unpaidLines` trên dữ liệu thật của ba tháng `2026-11`, `2026-10`, `2026-12` rồi dừng để Nam đọc diff**

Run: `node -e "const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); const { unpaidLines } = require('./src/dues'); for (const m of ['2026-11', '2026-10', '2026-12']) console.log(m, JSON.stringify(unpaidLines(loadEntries(), loadMembers(), parseMonth(m))));"`
Expected:
```text
2026-11 ["Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)","- Nam: còn thiếu 100.000 đ","- Hà: còn thiếu 50.000 đ"]
2026-10 ["Tháng 10/2026: mọi người đã nộp đủ."]
2026-12 ["Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ."]
```
Mã thoát: 0.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`); `loadEntries`, `loadMembers` (`src/ledger.js`); `unpaidLines` (`src/dues.js`, Task 1).
- Produces: nhánh `command === 'unpaid'` trong `src/app.js` phục vụ `node src/app.js unpaid <YYYY-MM>` cho tháng hợp lệ và cập nhật thông báo lệnh hợp lệ `Các lệnh: total, unpaid`.

- [ ] **Step 1: Cập nhật `src/app.js`**

Import `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Thêm nhánh `if (command === 'unpaid')` đọc `month = parseMonth(monthText)`, gọi `unpaidLines(loadEntries(), loadMembers(), month)` và in từng dòng bằng `console.log`, trả `0`. Cập nhật dòng báo lệnh không có ở cuối `main` thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm ba tiêu chí tháng hợp lệ theo spec rồi dừng để Nam đọc diff**

Run: `node src/app.js unpaid 2026-11`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
Mã thoát: 0.

Run: `node src/app.js unpaid 2026-10`
Expected:
```text
Tháng 10/2026: mọi người đã nộp đủ.
```
Mã thoát: 0.

Run: `node src/app.js unpaid 2026-12`
Expected:
```text
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```
Mã thoát: 0.

---

### Task 3: Bổ sung xử lý thiếu tháng và tháng sai dạng cho lệnh `unpaid`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), nhánh `unpaid` trong `src/app.js` (Task 2).
- Produces: kiểm tra đầu vào cho `unpaid` in lỗi bằng `console.error` và trả mã thoát 1 khi thiếu tháng hoặc tháng sai dạng.

- [ ] **Step 1: Thêm hai nhánh kiểm lỗi đầu vào trong `src/app.js`**

Đặt ngay đầu nhánh `if (command === 'unpaid')`:
- Nếu `monthText === undefined`: gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả `1`.
- Nếu `!month` (tức `parseMonth(monthText)` trả `null`): gọi ``console.error(`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)`)`` và trả `1`.

- [ ] **Step 2: Kiểm hai tiêu chí báo lỗi theo spec rồi dừng để Nam đọc diff**

Run: `node src/app.js unpaid 2026-13`
Expected:
```text
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
```
Mã thoát: 1 (in ra stderr).

Run: `node src/app.js unpaid`
Expected:
```text
Cách dùng: node src/app.js unpaid <YYYY-MM>
```
Mã thoát: 1 (in ra stderr).

---

### Task 4: Thêm test tự động cho `src/dues.js` và kiểm tra hồi quy

**Files:**
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines` (`src/dues.js`, Task 1), `parseMonth` (`src/month.js`), lệnh `total` và `unpaid` (`src/app.js`, Task 2 & Task 3).
- Produces: tệp `test/dues.test.js` phủ các quy tắc tính quỹ (cộng dồn nhiều lần nộp, `samePerson`, bỏ qua khoản chi số âm, bỏ qua thành viên `active: false`, tháng đủ, tháng chưa có khoản nộp).

- [ ] **Step 1: Tạo `test/dues.test.js`**

Dùng `node:test` và `node:assert/strict` viết test cho `unpaidLines` với dữ liệu mẫu độc lập (không ghi hay sửa `data/` và không sửa 4 tệp test sẵn có).

- [ ] **Step 2: Chạy bộ test, kiểm lệnh `total` cũ và xác nhận `data/` không đổi rồi dừng để Nam đọc diff**

Run: `npm test`
Expected: toàn bộ test cũ (6 test) và các test mới trong `test/dues.test.js` qua hết (`# fail 0`), mã thoát 0.

Run: `node src/app.js total 2026-11`
Expected:
```text
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```
Mã thoát: 0.

Run: `git status --short data/`
Expected: đầu ra rỗng (không in gì), mã thoát 0.
