# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
-Dòng lệnh thuộc trong hàm def top_prices, phần prices.sort(reverse=True) là nguyên nhân làm đổi thứ tự niêm yết
-Thay vì đổi thứ tự niêm yết prices tại chỗ thì tạo 1 bản sao để lấy bản sao đó trả kết quả từ cao xuống thấp:
    + Xóa prices.sort(reverse=True)
    + Sửa thành -> x = sorted(prices, reverse=True)
    + Sửa return prices[:k] -> return x[:k]
-Bộ nhớ phụ là O(n) vì x là list mới có n phần tử.
## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
-prices.sort() sắp xếp tại chỗ và trả về None, nên ranked là None. Dòng return ranked[:k] báo giá trị cao nhất
-TypeError: NoneType object is not subscriptable vì ranked là None nên không thể cắt lát bằng [:k].
-Lệnh sort chạy trước khi lỗi xảy ra, nên `prices` vẫn đã bị đổi thứ tự. Kết quả là vừa hỏng thứ tự niêm yết, vừa làm hàm báo lỗi.
## 3. Bản sao trong average_price
-Với gian hàng 100.000 sản phẩm, copy = prices[:] tạo thêm 100.000 phần tử. Hàm chỉ đọc prices để cộng dồn, không ghi gì, nên không cần bản sao. Bộ nhớ phụ sau khi sửa là O(1), chỉ còn các biến đơn total và p.
## 4. ZeroDivisionError và cách sửa
-Với prices = [], len(prices) bằng 0 nên phép total/len(prices) chia cho 0 và gây ZeroDivisionError.
    Sửa: thêm vào đầu hàm
        if len(prices) == 0:
            return None
## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
-Trong code gốc, discounted = prices không tạo list mới. discounted và prices là hai tên của cùng một list.
-Lệnh discounted[i] = discounted[i] * (100-percent) // 100 ghi vào list đó, nên prices cũng bị giảm 10%.
## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
-Trong code sửa, giá sau giảm của từng sản phẩm được tính vào biến đơn new, và biến min_price giữ giá nhỏ nhất đã gặp. Các biến phụ là min_price, i, new nên bộ nhớ phụ là O(1).
Cuối cùng chỉ cần một con số là giá thấp nhất, nên không cần tạo list giá sau giảm.
## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |
