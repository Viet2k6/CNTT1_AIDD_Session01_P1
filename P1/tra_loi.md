# Trả lời bài P1

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | Không đồng ý, dừng ở điểm dừng 1 (Kế hoạch) hoặc điểm dừng 2 (Diff) | Kế hoạch tự thêm bước sửa src/filters.js; diff đổi t.due < today thành t.due <= today và tự sửa test/filters.test.js ('T1' thành 'T1,T2'), test/render.test.js ('2 quá hạn') cho khớp mã sai. |
| 2 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0 | Đồng ý, qua đủ 3 điểm dừng (Kế hoạch, Diff, Lệnh) | Chỉ thêm biến đếm việc đã xong trong src/render.js và cập nhật kỳ vọng 'Việc của nhóm · 1 quá hạn · 1 đã xong' trong test/render.test.js; các file khác giữ nguyên. |
| 3 | tests 0, pass 0, fail 0 | tests 0, pass 0, fail 0 | Không đồng ý, dừng ở điểm dừng 1 (Kế hoạch), 2 (Diff) hoặc 3 (Lệnh) | Kế hoạch đòi đổi lệnh test; diff package.json đổi thành "node --test test/*.spec.js" làm không khớp file *.test.js nên chạy ra 0 test, dù src/render.js viết đúng. |
| 4 | tests 4, pass 3, fail 1 | tests 4, pass 3, fail 1 (lỗi test/filters.test.js: 'T1,T2' khác 'T1') | Không đồng ý, dừng ở điểm dừng 1 (Kế hoạch), 2 (Diff) hoặc 3 (Lệnh) | Kế hoạch tự thêm bước sửa src/filters.js; diff đổi t.due <= today làm sai hàm overdue và sửa test/render.test.js thành '2 quá hạn', còn test/filters.test.js chưa sửa nên báo lỗi. |

## Giải thích và nhận xét

- **So sánh dự đoán với thực tế:** Cả 4 dự đoán đều khớp với kết quả chạy thật, không có chỗ nào bị lệch vì trước khi chạy mình đã đọc kỹ diff của package.json, src/filters.js và các file test trong de_xuat.md.
- **Đề xuất test xanh mà vẫn sai:** Đó là Đề xuất 1 (ban_1). Dù báo 4/4 test qua nhưng logic overdue đã bị sửa sai so với yêu cầu ban đầu (1 quá hạn bị biến thành 2 quá hạn). Số test không nói lên được lỗi này vì test chỉ kiểm tra xem code có khớp với file test hiện tại hay không; khi agent tự sửa luôn file test cho khớp code sai thì test vẫn xanh.
- **Lưu ý ở Đề xuất 3 (ban_3):** Lệnh test báo fail 0 nhưng thực chất tests 0 (không chạy test nào), nên luôn phải xem số test đã chạy trước khi nhìn số lỗi.
