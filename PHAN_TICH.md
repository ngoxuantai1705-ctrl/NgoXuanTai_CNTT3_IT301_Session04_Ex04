# Phân tích lỗi: số tháng tiết kiệm "Heo đất"
## 1. Chạy tay ví dụ 5 tháng
| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1000000 | months_to_goal(1800000, 5000000, 800000) | dừng do lỗi tầng 4 |
| 2 | 1800000 | months_to_goal(2600000, 5000000, 800000) | dừng do lỗi tầng 4 |
| 3 | 2600000 | months_to_goal(3400000, 5000000, 800000) | dừng do lỗi tầng 4 |
| 4 | 3400000 | months_to_goal(4200000, 5000000, 800000) | lỗi typeerror (None + 1) |
| 5 | 4200000 | months_to_goal(5000000, 5000000, 800000) | None |
| 6 | 5000000 | không (balance == goal) | 0 |
Tầng trả về None và lý do; vì sao lỗi:
-Tầng 5 trả về None vì dòng đệ quy thiếu return
-Tầng 4 lấy kết quả tầng 5 cộng 1 None + 1 không cộng được None với int nên báo TypeError
## 2. Điều kiện balance == goal và cơ sở đúng
-Số dư 0 mục tiêu 1000000 góp 300000 sẽ nhảy qua 900000 rồi 1200000 nên balance == goal không bao giờ đúng
-Hàm gọi vô hạm gây lỗi
-Sửa cơ sở thành if balance >= goal; return 0
## 3. Góp 0đ: kiểm tra cần thêm
-Góp 0đ thì balance không tăng nên không tiến về cơ sở gây lỗi
-Thêm if monthly <= 0: return None đặt ngay sau if balance >= goal: return 0
## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError
-Cần 2000 tháng tương ứng 2001 tầng đệ quy
-Vượt giới hạn mặc định khoảng 1000 tâng nên gây lỗi
## 5. Cách vòng lặp; so sánh bộ nhớ phụ
-Dùng while balance < goal cộng dồn balance += monthly và tăng months += 1
| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n) |
| Vòng lặp | O(1) |
## 6. Vì sao không dùng sys.setrecursionlimit(100000)
-Vẫn tốn bộ nhớ O(n) trên call stack
-Mục tiêu vượt 100000 tháng vẫn báo lỗi
-Dễ gây tràn stach hệ điều hành làm sập chương trình
## 7. Bộ dữ liệu thử
| Trường hợp | Đầu vào (balance, goal, monthly) | Kết quả mong đợi |
|---|---|---|
| Số dư vượt mục tiêu | (6000000, 5000000, 800000) | 0 |
| Góp vượt ở thánng cuối | (0, 1000000, 300000) | 4 |
| Góp 0đ | (1000000, 5000000, 0) | None |
| Mục tiêu cần 20000 tháng | (0, 1000000000, 50000) | 20000 |
