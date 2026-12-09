# Phân tích lỗi: số cách đi trò chơi "Lì xì"

## 1. Liệt kê tay; giá trị đúng của cơ sở

| Số ô | Các cách đi       | Số cách |
| ---- | ----------------- | ------- |
| 2    | 1-1,2             | 2       |
| 3    | 1-1-1, 1-2, 2-1   | 3       |
| 4    | 1-1-1-1, 1-1-2,   | 5       |
|      | 1-2-1, 2-1-1, 2-2 |         |

Cơ sở đúng:
route_count(0) = 1 (đã ở đích, có đúng 1 cách là không đi lượt nào;
đồng thời giúp route_count(2) = route_count(1) + route_count(0) = 1 + 1 = 2)
route_count(1) = 1 (chỉ có 1 cách là tiến 1 ô)
route_count(cells) = 0 khi cells < 0 (số ô âm không có ý nghĩa)

## 2. Ba câu hỏi kiểm tra (mã hiện tại); cells âm

- Trường hợp cơ sở `return cells` sai khi cells <= 0

## 3. Cây lời gọi route_count(5)

Lời gọi route_count(3) xuất hiện 2 lần.
Lời gọi route_count(2) xuất hiện 3 lần.

## 4. Số lời gọi đo được

| n   | Số lời gọi |
| --- | ---------- |
| 10  | 177        |
| 20  | 21891      |
| 25  | 242785     |

Vì sao bản đồ 40 ô đứng yên:Do mỗi lần gọi hàm lại tách thành hai lời gọi con chồng lấn nhau, các bài toán con bị tính lặp lại rất nhiều lần khiến tổng số lời gọi tăng theo hàm mũ cỡ O(2ⁿ). Với n = 40, hàm phải gọi tới 331.160.281 lần (hơn 331 triệu lời gọi), làm chương trình chạy rất lâu và màn hình đứng yên

## 5. Cách cải thiện đã chọn; số lần tính với 80 ô; Big-O

Cách cải thiện đã chọn: Dùng ghi nhớ kết quả (memoization) bằng @lru_cache(maxsize=None) từ thư viện functools, kết hợp sửa trường hợp cơ sở (cells < 0 trả về 0; cells <= 1 trả về 1).
Số lần tính thật sự với 80 ô: Khi cache trống, route_count(80) chỉ cần tính thật sự 81 lần (cho từng giá trị cells từ 0 đến 80, mỗi giá trị đúng 1 lần rồi lưu vào cache).
Big-O thời gian: O(n)

## 6. Bộ dữ liệu thử

| Đầu vào         | Kết quả mong đợi | Kết quả sau khi sửa |
| --------------- | ---------------- | ------------------- |
| route_count(0)  | 1                | 1                   |
| route_count(4)  | 5                | 5                   |
| route_count(-5) | 0                | 0                   |
