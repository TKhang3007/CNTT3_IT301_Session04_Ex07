# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)
| Tầng (years) |        Giá trị trả về      |   Lãi được tính trên |
 1                      10.600.000	                10.000.000
 2                      11.200.000                  10.000.000
 3                      11.800.000                  10.000.000

Vì sao năm 1 vẫn đúng:
Vì ở năm đầu tiên, số dư đầu năm chính là số tiền gửi ban đầu
Do đó, tính lãi trên principal vẫn cho kết quả đúng
Sai sót chỉ xuất hiện từ năm thứ hai vì chương trình không lấy số dư đã cộng lãi của năm trước để tính tiếp

## 2. Phần ghép đúng
previous = balance_after(principal, rate, years - 1)
interest = previous * rate // 100
return previous + interest

Kết quả sau khi sửa:
Năm 1: 10600000
Năm 2: 11236000
Năm 3: 11910160

## 3. years = 0 và cơ sở đúng
Ở mã cũ, điều kiện cơ sở là:
if years == 1:

Với years = 0 gọi balance_after(10000000, 6, 0), điều kiện không thỏa mãn nên chương trình tiếp tục gọi:
balance_after(10000000, 6, -1)

Sau đó tiếp tục giảm years xuống số âm và không bao giờ dừng, dẫn đến RecursionError

Cách sửa là đổi điều kiện cơ sở thành:
if years == 0:
    return principal

Vì sau 0 năm, số dư vẫn bằng số tiền gửi ban đầu
## 4. Chạy tay history(10000000, 6, 2)
Quá trình gọi hàm:
history(10000000, 6, 2)
    -> history(10000000, 6, 1)
        -> history(10000000, 6, 0)
            -> [10000000]

Tại tầng years = 1, chương trình thực hiện:
[10000000].append(10600000)

Lệnh append() có thêm phần tử vào list nhưng trả về None
Vì vậy, tầng years = 1 trả về None

Khi quay lại tầng years = 2, chương trình thực hiện:
None.append(11236000)

Điều này gây ra lỗi:
AttributeError
## 5. history sau khi sửa; số lời gọi
Hàm history() đã sửa không gọi lại balance_after() ở mỗi tầng mà lấy số dư cuối cùng của danh sách để tính tiếp
Với years = n:
- Hàm history() được gọi tổng cộng n + 1 lần, tính cả lần gọi ở trường hợp cơ sở
- Có n lần tính số dư mới
- Không cần gọi lại balance_after()

## 6. Làm tròn từng năm và làm tròn ở cuối
| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
    999	        7%	      2	            1142	          1143

Làm tròn từng năm:
- Năm 1: 999 + 999 * 7 // 100 = 1068
- Năm 2: 1068 + 1068 * 7 // 100 = 1142

Làm tròn ở cuối:

Tính lãi kép trước khi làm tròn:
999 * 1.07^2 = 1143.7551

Làm tròn xuống cuối cùng được 1143