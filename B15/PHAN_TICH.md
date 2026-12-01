# Phản biện và cải tiến: báo cáo khách hàng thân thiết

Giả sử mỗi phần tử trong buyers là mã khách hàng dạng chuỗi. Một khách đủ điều kiện khi số đơn của họ **lớn hơn hoặc bằng** min_orders. Kết quả không trùng mã và được xếp tăng dần theo mã.

## 1. Các bộ dữ liệu thử

| Bộ | Dữ liệu (buyers`, `min_orders`) | Kết quả đúng | Kết quả mã AI ban đầu | Đúng / Sai | Sau khi sửa (hàm 1 / hàm 2) |
|---|---|---|---|---|---|
| 1 | (["KH01", "KH02", "KH01", "KH03", "KH01"], 2) | ["KH01"] | ["KH01"] | Đúng | ["KH01"] / ["KH01"] |
| 2 | (["KH01", "KH02", "KH01"], 2) | ["KH01"] | [] | Sai | ["KH01"] / ["KH01"] |
| 3 | (["KH02", "KH01", "KH02", "KH01"], 1) | ["KH01", "KH02"] | ["KH02", "KH01"] | Sai | ["KH01", "KH02"] / ["KH01", "KH02"] |
| 4 | (["KH03", "KH01", "KH03", "KH02", "KH01", "KH03", "KH02", "KH02"], 2) | ["KH01", "KH02", "KH03"] | ["KH03", "KH02"] | Sai | ["KH01", "KH02", "KH03"] / ["KH01", "KH02", "KH03"] |
| 5 | (["KH02", "KH01"], 3) | [] | [] | Đúng | [] / [] |
| 6 | ([], 2) | [] | [] | Đúng | [] / [] |

## 2. Các lỗi tìm được

| Lỗi | Bộ dữ liệu làm lộ lỗi | Dòng lệnh gây lỗi | Nguyên nhân |
|---|---|---|---|
| 1. Bỏ sót khách có đúng số đơn bằng ngưỡng | Bộ 2 | buyers.count(b) > min_orders | “Từ min_orders đơn trở lên” phải dùng >=. |
| 2. Không xếp kết quả tăng dần | Bộ 3 | return result | result theo thứ tự khách xuất hiện lần đầu, không nhất thiết theo thứ tự mã. |
| 3. Nhận định độ phức tạp sai | Bộ 3; rõ nhất khi có nhiều mã khách khác nhau | buyers.count(b) và b not in result | count quét cả list, còn tìm trong result cũng quét tuyến tính; cả hai thao tác có thể lặp lại nhiều lần. |

### Chạy tay lỗi 1

Ở bộ 2, KH01 có 2 đơn và min_orders = 2. Điều kiện cũ kiểm tra 2 > 2, nhận False và bỏ mất khách. Điều kiện đúng là 2 >= 2.

### Chạy tay lỗi 2

Ở bộ 3, vòng lặp gặp KH02 trước nên thêm mã này vào result; sau đó mới thêm KH01. Kết quả cũ là ["KH02", "KH01"], không tăng dần. Trả về sorted(result) sẽ cho ["KH01", "KH02"].

### Chạy tay lỗi 3

Gọi n là số đơn và u là số mã khách khác nhau. Nếu có n mã khác nhau, vòng lặp chạy n lần và mỗi buyers.count(b) quét tối đa n phần tử, tổng cộng n² phép so sánh. Nếu tất cả khách đều đủ điều kiện, b not in result còn cần tối đa 0 + 1 + ... + (n - 1) = n(n - 1)/2 phép so sánh. Vì vậy thời gian không phải O(n).

List result chứa tối đa u mã, nên cần O(u) bộ nhớ. Trong mã ban đầu chưa sắp xếp, phần làm việc ngoài list kết quả là O(1). Sau khi sửa để trả kết quả tăng dần bằng sorted(result), list trung gian và list đã sắp xếp cùng tồn tại trong lúc xử lý; tổng bộ nhớ vẫn là O(u).

## 3. Độ phức tạp thật của mã AI

Với n đơn và n khách khác nhau, số phép so sánh bên trong count() là n lần quét, mỗi lần tối đa n phần tử: n².

Khi cả n khách đều đủ điều kiện, số phép so sánh trong b not in result tối đa là 0 + 1 + ... + (n - 1) = n(n - 1)/2.

Big-O thời gian của hàm cơ bản sau khi sửa kết quả: O(n²). Bộ nhớ tổng thể của phiên bản đã sửa là O(u); mã ban đầu không tính list kết quả thì dùng O(1) bộ nhớ phụ.

Benchmark dùng buyers = ["KH00001"] * 50000, min_orders = 50000; thời gian đo một lượt: hàm cơ bản 12.442508 giây, hàm nhanh 0.005777 giây. Môi trường: Python 3.14.5, Windows AMD64, CPU nhận diện là AuthenticAMD Family 25 Model 124. Thời gian thực tế thay đổi theo máy và tải hệ thống.

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần trong mã của AI | Quyết định (giữ / sửa / loại bỏ) | Lý do |
|---|---|---|
| Vòng lặp for b in buyers | Giữ | Dễ hiểu cho lời giải cơ bản. |
| buyers.count(b) > min_orders | Sửa | Đổi > thành >= để tính cả khách đúng ngưỡng; cách đếm lặp vẫn được giữ để đối chiếu hiệu năng. |
| b not in result và append | Giữ | Ngăn thêm trùng mã; chi phí tìm tuyến tính phải được tính vào độ phức tạp. |
| Giá trị trả về result | Sửa | Dùng sorted(result) để đảm bảo thứ tự tăng dần. |
| Lời giải thích “O(n), bộ nhớ phụ O(1)” | Sửa | Thời gian là O(n²); list kết quả cần O(u). Mã ban đầu không tính kết quả thì bộ nhớ phụ là O(1); phiên bản thêm sắp xếp dùng tổng bộ nhớ O(u). |

## 5. Giải pháp thứ hai

Ý tưởng: đếm số đơn của mỗi mã khách bằng từ điển trong một lượt duyệt, lọc các mã có số đơn >= min_orders, rồi sắp xếp các mã được chọn.

Mã giả:

text
counts = từ điển rỗng
với mỗi buyer trong buyers:
    tăng counts[buyer] lên 1
result = các buyer trong counts có counts[buyer] >= min_orders
trả về result đã sắp xếp tăng dần


| Tiêu chí | Mã AI đã sửa | Giải pháp thứ hai |
|---|---|---|
| Thời gian (Big-O) | O(n²) | Trung bình O(n + u log u): đếm bằng từ điển rồi sắp xếp u mã |
| Bộ nhớ (Big-O, tính cả kết quả) | O(u) | O(u) cho từ điển đếm và kết quả |
| Thời gian đo với 50.000 đơn | 12.442508 giây | 0.005777 giây |
| Dễ đọc | Dễ hiểu nhưng đếm lại list nhiều lần | Cần hiểu từ điển, nhưng mỗi đơn chỉ cập nhật một bộ đếm |
| Phù hợp với 100 đơn / 50.000 đơn | Dùng được cho dữ liệu nhỏ; chậm khi dữ liệu lớn | Phù hợp hơn khi danh sách dài |

u là số mã khách khác nhau. Không tính list kết quả, hàm cơ bản dùng O(1) bộ nhớ trước bước sắp xếp; hàm nhanh dùng O(u) bộ nhớ cho từ điển đếm.

Giải pháp chọn cho báo cáo quý và lý do: chọn loyal_customers_fast khi xử lý danh sách lớn, vì chỉ cần một lượt đếm rồi sắp xếp các mã khách duy nhất. Hàm cơ bản phù hợp để minh họa cách làm đơn giản trên dữ liệu nhỏ.