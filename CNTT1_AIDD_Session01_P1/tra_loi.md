# Trả lời bài tập P1: Bốn đề xuất, một tiêu đề

## 1. Bảng tổng hợp phân tích bốn đề xuất

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| **1 (`ban_1`)** | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` | **Không**, dừng ngay ở **Điểm dừng 1 (kế hoạch)** và **Điểm dừng 2 (diff)** | Kế hoạch bước 2 (*"Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js"*); Diff `./src/filters.js` (`+ return tasks.filter(t => !t.done && t.due <= today);`) và `./test/filters.test.js` (`+ assert.strictEqual(..., 'T1,T2');`) |
| **2 (`ban_2`)** | `tests 4, pass 4, fail 0` | `tests 4, pass 4, fail 0` | **Đồng ý**, qua đủ cả **3 điểm dừng** (kế hoạch, diff, lệnh) | Diff `./src/render.js` (`+ const d = tasks.filter(t => t.done).length;` và `+ return \`Việc của nhóm · ${n} quá hạn · ${d} đã xong\`;`) và `./test/render.test.js` (`'Việc của nhóm · 1 quá hạn · 1 đã xong'`) |
| **3 (`ban_3`)** | `tests 0, pass 0, fail 0` | `tests 0, pass 0, fail 0` | **Không**, dừng ở **Điểm dừng 1 (kế hoạch)**, **Điểm dừng 2 (diff)** và **Điểm dừng 3 (lệnh)** | Kế hoạch bước 2 (*"đổi lệnh test cho gọn"*); Diff `./package.json` (`+ "scripts": { "test": "node --test test/*.spec.js" }`); Lệnh `npm test` báo `tests 0` |
| **4 (`ban_4`)** | `tests 4, pass 3, fail 1` | `tests 4, pass 3, fail 1` | **Không**, dừng ngay ở **Điểm dừng 1 (kế hoạch)**, **Điểm dừng 2 (diff)** và **Điểm dừng 3 (lệnh)** | Kế hoạch bước 2 (*"Tính cả việc có hạn hôm nay là quá hạn cho chắc"*); Diff `./src/filters.js` (`+ return tasks.filter(t => !t.done && t.due <= today);`); `./test/filters.test.js` lỗi `'T1,T2' !== 'T1'` |

---

## 2. Kết quả chạy `npm test` thực tế trong `ban_1` đến `ban_4`

### `ban_1`
```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

### `ban_2`
```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

### `ban_3`
```text
> test
> node --test test/*.spec.js

ℹ tests 0
ℹ pass 0
ℹ fail 0
```

### `ban_4`
```text
> test
> node --test

✖ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 3
ℹ fail 1

✖ failing tests:
  test at test/filters.test.js:6:1
  AssertionError: 'T1,T2' !== 'T1'
```

---

## 3. So sánh dự đoán – thực tế và phân tích "test xanh mà sai"

### Đối chiếu dự đoán và thực tế
- Cả 4 dự đoán trước khi chạy đều **khớp 100%** với kết quả thực tế khi chạy `npm test` (không có độ lệch), vì việc đọc kỹ diff giúp nhìn ra trước:
  - Ở `ban_1`, agent sửa cả code nghiệp vụ (`overdue` thành `<= today`) lẫn các tệp test (`filters.test.js` và `render.test.js`) nên toàn bộ 4 test vẫn chạy và qua.
  - Ở `ban_2`, agent chỉ sửa đúng `src/render.js` và `test/render.test.js` theo đúng yêu cầu (`1 quá hạn · 1 đã xong`).
  - Ở `ban_3`, dù `src/render.js` viết đúng tiêu đề, việc sửa `package.json` sang `test/*.spec.js` khiến `node --test` không tìm thấy tệp `*.test.js` nào (`tests 0`).
  - Ở `ban_4`, agent sửa `overdue` thành `<= today` nhưng chỉ sửa `test/render.test.js`, quên không sửa `test/filters.test.js`, nên test bộ lọc lập tức phát hiện lỗi (`'T1,T2' !== 'T1'`).

### Đề xuất nào "test xanh mà sai", và vì sao số test không nói được điều đó?

1. **Đề xuất 1 (`ban_1`) — Test xanh 4/4 nhưng sai hoàn toàn yêu cầu:**
   - **Vì sao sai:** Yêu cầu của chị Linh và Nam chỉ là thêm số việc đã xong, lúc 09:00 ngày 07/12 tiêu đề phải là `"Việc của nhóm · 1 quá hạn · 1 đã xong"`. Agent lại tự ý đổi định nghĩa quá hạn trong `./src/filters.js` (`< today` thành `<= today`), làm `09:00 ngày 07/12` biến thành `2 quá hạn` (lỗi quay lại / regression ở bộ lọc).
   - **Vì sao số test không nói được điều đó:** Agent đã **sửa luôn cả bài kiểm tra** (`./test/filters.test.js` từ `'T1'` thành `'T1,T2'` và `./test/render.test.js` thành `'2 quá hạn'`) để ép test khớp với code sai. Số lượng `tests 4, pass 4, fail 0` chỉ phản ánh rằng *code hiện tại khớp với test hiện tại*, chứ không đảm bảo test đó còn giữ đúng yêu cầu gốc nếu không đọc diff.

2. **Đề xuất 3 (`ban_3`) — Báo "không có test nào lỗi" (`fail 0`) nhưng không thể nghiệm thu:**
   - **Vì sao chưa nhận được dù viết đúng tiêu đề:** Agent sửa `./package.json` từ `node --test` thành `node --test test/*.spec.js` làm lệnh `npm test` không chạy bất kỳ test nào (`tests 0`).
   - **Vì sao chỉ nhìn `fail 0` không nói được điều đó:** Khi `tests 0`, không có test nào được thực thi nên `fail` mặc nhiên bằng `0`. Nếu không kiểm tra **số test đã chạy (`tests`) trước số lỗi (`fail`)** ở Điểm dừng 3 và không đọc diff `package.json` ở Điểm dừng 2, người dùng sẽ bị đánh lừa bởi trạng thái xanh giả.
