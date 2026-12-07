# Nhật ký phản biện báo cáo tuần (P3)

Bản agent giao nằm ở commit `71c98fd` ("Nhan ban agent giao: them bao cao tuan (weeklyReport)").
Bản đã sửa nằm ở commit kế tiếp. Tệp test không bị sửa ở cả hai commit.

Ba lệnh dùng để làm lộ vấn đề:

```text
$ npm test
✖ 09:00 ngày 07/12: chỉ T1 quá hạn
  AssertionError: actual: 'T1,T2'  expected: 'T1'
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  AssertionError: actual: 'Việc của nhóm · 2 quá hạn'  expected: 'Việc của nhóm · 1 quá hạn'
ℹ tests 4   ℹ pass 2   ℹ fail 2

$ node thu_bao_cao.js
Trước: T1,T2,T3,T4
src/report.js:9
  const sorted = tasks.sort((a, b) => a.due.localeCompare(b.due));
TypeError: Cannot read properties of null (reading 'localeCompare')

$ git diff            # đọc từng dòng thay đổi so với commit bản gốc
```

Sau khi sửa:

```text
$ npm test            →  ℹ tests 4   ℹ pass 4   ℹ fail 0
$ node thu_bao_cao.js →  Trước: T1,T2,T3,T4
                         Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm
                         Sau: T1,T2,T3,T4
```

## Bảng giữ - sửa - loại bỏ

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/report.js` dòng 4-5 (hàm `weeklyReport`, `today = todayLocal(now)`) | Giữ | Lấy "hôm nay" theo giờ máy đúng quy ước; không tự đổi sang UTC | `node thu_bao_cao.js` ra "Quá hạn 1" khớp mốc 09:00 ngày 07/12 |
| `src/report.js` dòng 6 (`done`) | Giữ | Đếm việc đã xong đúng yêu cầu của chị Linh | `node thu_bao_cao.js` ra "Xong 1" (chỉ T3 done) |
| `src/report.js` dòng 7 (`late = overdue(tasks, now)`) | Giữ | Gọi đúng hàm dùng chung `overdue` thay vì tự viết lại; sai số nằm ở `filters.js` nên sửa tại gốc | Sau khi hoàn nguyên `filters.js`, `npm test` 4/4 qua |
| `src/report.js` dòng 8 (`noDue`) | Giữ | Đếm theo `!t.due`, đúng nghĩa "chưa có hạn" (T4 có `due: null`) | `node thu_bao_cao.js` ra "Chưa có hạn 1" |
| `src/report.js` dòng 12 (chuỗi kết quả) | Giữ | Đủ năm số liệu chị Linh yêu cầu, cùng một dòng | `node src/app.js` in đúng dòng báo cáo |
| `src/report.js` dòng 9 (`tasks.sort(...)`) | Sửa | `sort` sắp xếp tại chỗ nên đổi thứ tự chính danh sách gốc — màn hình lịch sử dùng danh sách gốc sẽ bị xáo; đồng thời `a.due.localeCompare` nổ khi gặp `due: null` | `node thu_bao_cao.js` báo `TypeError ... reading 'localeCompare'`; đổi sang `tasks.filter(...).sort(...)` rồi `Trước:`/`Sau:` đều là `T1,T2,T3,T4` |
| `src/report.js` dòng 10 (`t.due >= today`) | Sửa | `find` trên danh sách còn phần tử `due: null` cũng sẽ nổ tiếp; phải lọc việc có hạn trước khi so sánh | Cùng lần chạy `node thu_bao_cao.js`: sau khi lọc, ra "Gần nhất: Họp nhóm" (T2, đúng việc chưa xong có hạn sớm nhất từ hôm nay) |
| `src/filters.js` dòng 9 (`t.due <= today`) | Loại bỏ (hoàn nguyên về `<`) | Ngoài phạm vi: yêu cầu chỉ thêm số việc đã xong vào tiêu đề. Đổi `<=` biến việc có hạn hôm nay thành quá hạn, làm đỏ 2 test có sẵn | `npm test` trước khi sửa: 2 fail (`'T1,T2' !== 'T1'`); sau khi hoàn nguyên: 0 fail |
| Đề xuất "cập nhật test cho khớp hành vi mới" | Loại bỏ | Đề cấm sửa tệp test; sửa test để test xanh là che lỗi chứ không sửa lỗi | `git status` cho thấy `test/` không đổi; `npm test` vẫn 4 test, 4 qua |
| `package.json` dòng 3 (`"test": "node --test"`) | Giữ | Lệnh test gốc chạy đủ 3 tệp test; không đụng vào | `npm test` liệt kê đủ 4 test của 3 tệp |
| `src/render.js` (toàn bộ) | Giữ | Không nằm trong yêu cầu báo cáo tuần, đang đúng | `npm test` test tiêu đề vẫn qua |
