# C2. Mở lại việc đã xong — trả lời

Hai yêu cầu: (1) giữ nguyên danh sách gốc; (2) mã không còn trong danh sách thì không làm hỏng trang.

## Giải thích từng dòng của bản agent

| Dòng | Làm gì | Đúng/sai |
|---|---|---|
| `function reopen(list, id) {` | Khai báo hàm nhận danh sách và mã việc. | Đúng, khớp đầu vào đề yêu cầu. |
| `const task = list.find(t => t.id === id);` | Tìm việc có mã `id`, trả về **chính đối tượng** trong danh sách gốc (không phải bản sao); không thấy thì trả `undefined`. | Tự nó không sai, nhưng là gốc của cả hai lỗi ở dòng sau. |
| `task.done = false;` | Gán `done = false` thẳng vào đối tượng đó. | Sai yêu cầu (1): sửa luôn việc trong danh sách gốc, màn hình lịch sử thấy T3 thành chưa xong. Sai yêu cầu (2): với mã `'T9'`, `task` là `undefined` nên ném `TypeError: Cannot set properties of undefined`, làm hỏng trang. |
| `return list;` | Trả lại chính mảng gốc. | Sai yêu cầu (1): không có "danh sách mới"; bản trả về và bản gốc là một mảng, đổi chỗ này thì chỗ kia đổi theo. |
| `}` | Kết thúc hàm. | Không có gì sai. |

Nam chạy thử thấy "T3 đã thành chưa xong" là đúng ở bản trả về, nhưng không kiểm danh sách gốc (cũng đã bị đổi) và không thử mã không tồn tại.

## Bản sửa

```js
function reopen(list, id) {
  return list.map(t => (t.id === id ? { ...t, done: false } : t));
}
```

- `map` luôn tạo mảng mới → danh sách gốc giữ nguyên.
- Việc cần mở lại được sao chép (`{ ...t, done: false }`) chứ không gán vào đối tượng cũ → T3 trong danh sách gốc vẫn đã xong.
- Mã không có (`'T9'`) thì không phần tử nào khớp, `map` trả mảng mới giống hệt, không lỗi. Danh sách rỗng trả `[]`.

## Kết quả

| Lời gọi | Bản trả về | Danh sách gốc sau lời gọi |
|---|---|---|
| `reopen(tasks, 'T3')` | 8 việc, T3 chưa xong | T3 vẫn đã xong |
| `reopen(tasks, 'T9')` | 8 việc như cũ, không báo lỗi | không đổi |
