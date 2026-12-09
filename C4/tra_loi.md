# C4 - Quay lui mà giữ dòng của mình

| Lệnh | Kết quả |
|---|---|
| `node starter/tao_repo.js` | Tạo `todo-c4`; commit gốc `96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)`. Ban đầu có 3 tệp thay đổi: `src/app.js`, `src/tasks.js`, `test/filters.test.js`. |
| `git status --short` | `M src/app.js`, `M src/tasks.js`, `M test/filters.test.js`. |
| `git diff` | `src/app.js` có thêm dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`; `src/tasks.js` bị đổi `due` thành `dueDate`; `test/filters.test.js` bị đổi kết quả mong đợi từ `T1` thành chuỗi rỗng. |
| `git diff --name-only && git log --oneline` | Liệt kê 3 tệp trên; lịch sử mới chỉ có commit gốc. |
| Không chạy `git restore .` | Lệnh này khôi phục mọi tệp đang sửa về commit hiện tại, nên sẽ xóa cả dòng chưa commit của Nam trong `src/app.js` cùng với phần agent sửa. Chỉ cần bỏ phần agent thay đổi, vì vậy dùng `git restore` chỉ định hai tệp agent đã sửa. |
| `git restore -- src/tasks.js test/filters.test.js` | Bỏ thay đổi agent trong hai tệp; `git diff` còn đúng thay đổi trong `src/app.js` của Nam. |
| `npm test` (lần đầu, chạy nhầm ở thư mục ngoài repo) | Báo `ENOENT` vì không tìm thấy `package.json`; chạy lại từ `todo-c4`. |
| `cd todo-c4 && npm test` | `# tests 4`, `# pass 4`, `# fail 0`. |
| `git add -- src/app.js && git commit -m 'In thời điểm cập nhật'` | Tạo commit `c987f99`; 1 tệp thay đổi, 1 dòng thêm. |
| `git log --oneline` | `c987f99 In thời điểm cập nhật`<br>`96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)` |
| `git status --short` | Không in gì; working tree sạch. |
| `cd todo-c4 && npm test` | `# tests 4`, `# pass 4`, `# fail 0`. |
| `node kiem_tra.js` (trong thư mục `C4`) | Tự kiểm: `9/9 mục đạt`. |
