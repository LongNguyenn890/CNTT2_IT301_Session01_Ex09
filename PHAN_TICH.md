# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | str| int| None |
| `count_by_hour(times)` | list[str]| tuple[list[int], int]| []|
| `peak_hour_message(times)` | list[str]| str | [] hoặc toàn dòng lỗi|

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Vì: 
- mỗi ngày có 24 khung giờ cố định
- Bài toán chỉ cần số lượng đơn theo từng khung giờ

| Giờ | Số đơn |
|---|---|
| 9| 1|
| 13| 2|
| 20| 3|
| 21| 2|

## 3. Các bước kiểm tra trong parse_hour
- Xóa khoảng trắng hai đầu. Chuỗi hợp lệ có đúng 5 ký tự: hai chữ số giờ, dấu `:`, hai chữ số phút; giờ từ 00 đến 23, phút từ 00 đến 59.
- Hợp lệ thì trả về **giờ** (số nguyên), ví dụ `"20:15"` trả về `20`. Không hợp lệ thì trả về `None`.

## 4. Mã giả của peak_hour_message
HÀM peak_hour_message(times):
    counts, invalid = count_by_hour(times)

    best_hour = 0
    best_count = counts[0]

    VỚI hour TỪ 1 ĐẾN 23:
        NẾU counts[hour] > best_count:   // Dùng dấu '>' để khi bằng nhau vẫn giữ giờ sớm hơn
            best_count = counts[hour]
            best_hour = hour

    NẾU best_count == 0:
        TRẢ VỀ "Chưa có đơn hàng hợp lệ. Bỏ qua " + invalid + " dòng lỗi."

    hh = định dạng best_hour thành 2 chữ số (thêm '0' phía trước nếu < 10)
    TRẢ VỀ "Giờ cao điểm: " + hh + ":00 - " + hh + ":59 (" + best_count + " đơn). Bỏ qua " + invalid + " dòng lỗi."


## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1)| O(1)|
| `count_by_hour` | O(n)| O(1)|
| `peak_hour_message` | O(n)| O(1)|

So với cách lưu tất cả các giờ rồi sắp xếp:
- Lưu toàn bộ giờ hợp lệ vào danh sách rồi mới sắp xếp tốn thời gian và bộ nhớ phụ hơn
- Cách dùng 24 ô đếm tốt hơn ở cả 2 mặt: nhanh hơn và tốn bộ nhớ không đổi

## 6. Thêm khung giờ vắng nhất
