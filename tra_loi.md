# Báo cáo xử lý thay đổi của Agent

| File | Keep/Drop | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/filters.js` | Keep | Đổi `due` thành `dueDate` trong hàm lọc theo hạn. | `git add src/filters.js` |
| `src/tasks.js` | Keep | Đổi thuộc tính `due` thành `dueDate` trong dữ liệu công việc. | `git add src/tasks.js` |
| `package.json` | Drop | Thay đổi phiên bản không thuộc yêu cầu. | `git restore package.json` |
| `src/app.js` | Drop | Thêm dòng `console.log` không liên quan đến yêu cầu. | `git restore src/app.js` |
| `src/tasks.backup.js` | Drop | File sao lưu thừa do Agent tạo, không cần thiết. | `Remove-Item src/tasks.backup.js` |

## Kết quả kiểm tra

- Commit: `e99805e`
- Nội dung commit: `Đổi tên trường ngày hạn thành dueDate`
- Chỉ có 2 file được commit: `src/filters.js`, `src/tasks.js`.
- Kiểm thử: 4/4 test thành công.
- Dữ liệu `data/tasks.json` được giữ nguyên và nằm ngoài Git.
- Trạng thái Git sau commit: chỉ còn `!! data/` khi dùng `git status --short --ignored`.