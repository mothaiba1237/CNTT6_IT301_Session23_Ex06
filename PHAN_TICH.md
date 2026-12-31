# Phân tích lỗi: công cụ thu nhỏ bộ dữ liệu sai

## 1. Chạy tay mã hiện tại

Bắt đầu với data = [120, 85, 120, 60, 85, 300]. Mã cũ dùng vòng for với range được tính theo độ dài ban đầu; khi data bị rút ngắn, chỉ số k vẫn tiếp tục tăng.

| k | data trước khi bỏ | smaller | fails(smaller) | data sau đó |
|---|---|---|---|---|
| 0 | [120, 85, 120, 60, 85, 300] | [85, 120, 60, 85, 300] | True | [85, 120, 60, 85, 300] |
| 1 | [85, 120, 60, 85, 300] | [85, 60, 85, 300] | True | [85, 60, 85, 300] |
| 2 | [85, 60, 85, 300] | [85, 60, 300] | False | [85, 60, 85, 300] |
| 3 | [85, 60, 85, 300] | [85, 60, 85] | True | [85, 60, 85] |
| 4 | [85, 60, 85] | [85, 60, 85] | True | [85, 60, 85] |
| 5 | [85, 60, 85] | [85, 60, 85] | True | [85, 60, 85] |

Lưu ý: ở k = 3, smaller được tạo từ data trước đó có bốn phần tử; biểu thức cắt list vẫn hợp lệ.

## 2. Phần tử bị bỏ sót

Sau khi data bị thay ở k = 0, phần tử 85 vốn ở vị trí 1 chuyển về vị trí 0. Vòng for tiếp tục với k = 1 nên không thử bỏ phần tử tại vị trí 0 của list mới ở lượt đó. Điều này trái B2 của đặc tả: khi giữ bản ngắn hơn phải quay lại B1 từ vị trí đầu.

## 3. Vì sao không báo lỗi chỉ số

Với k = 4 và k = 5, data chỉ còn ba phần tử. Python slicing không phát sinh IndexError khi chỉ số vượt độ dài list. Cụ thể:
- k = 4: data[:4] là toàn bộ list, data[5:] là list rỗng, nên smaller = [85, 60, 85].
- k = 5: data[:5] cũng là toàn bộ list, data[6:] là list rỗng, nên smaller = [85, 60, 85].

Do đó chương trình không báo lỗi chỉ số mà chỉ tạo lại chính list hiện tại.

## 4. Chạy tay giải thuật đúng

Thuật toán đúng thử từ trái sang và đặt lại k = 0 mỗi khi loại bỏ được một phần tử.

| Lượt | Bỏ phần tử nào | Bộ còn lại |
|---|---|---|
| 1 | 120 ở vị trí 0 | [85, 120, 60, 85, 300] |
| 2 | 120 ở vị trí 1 | [85, 60, 85, 300] |
| 3 | 60 ở vị trí 1 | [85, 85, 300] |
| 4 | 300 ở vị trí 2 | [85, 85] |

Có 4 lần loại bỏ thành công, vì vậy có 4 lần quay lại đầu. Sau đó thử bỏ từng phần tử trong [85, 85] đều làm fails trả False, nên đây là bộ nhỏ nhất.

## 5. Bộ nhỏ nhất nói gì về lỗi của revenue_fast

Bộ [85, 85] cho thấy revenue_fast dùng set nên chỉ cộng một lần giá trị 85, trong khi revenue_brute cộng cả hai hóa đơn. Vì vậy hai hàm cho kết quả khác nhau.

Ca [0, 40, 0] có hai hóa đơn trùng giá trị 0 nhưng tổng hai hàm vẫn bằng nhau: revenue_brute = 40 và revenue_fast = 40, vì loại bỏ một số 0 không làm thay đổi tổng. Do đó ca này không làm lộ lỗi.

## 6. Không sửa list của người gọi

Hàm shrink tạo bản sao ban đầu bằng data = data[:]. Các phép cắt và phép nối data[:k] + data[k + 1:] tiếp tục tạo list mới. Hàm chỉ thay biến cục bộ data, không thay đổi list ban đầu mà người gọi truyền vào.

## 7. Số lần gọi fails

Ở mỗi độ dài m, thuật toán thử bỏ tối đa m phần tử. Sau mỗi lần bỏ thành công, độ dài giảm một đơn vị và quay lại đầu. Tổng số lần thử tối đa được chặn bởi:

n + (n - 1) + ... + 1 = n(n + 1) / 2

Vì vậy số lần gọi fails là O(n²), xấp xỉ n(n+1)/2 lần trong trường hợp xấu nhất.

## 8. Bộ dữ liệu thử

| Dữ liệu và điều kiện | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bộ đã nhỏ nhất: [70, 70], dùng fails | [70, 70] | [70, 70] |
| Không lộ lỗi: [0, 40, 0], dùng fails | Giữ nguyên; shrink_report báo không làm lộ lỗi | Giữ nguyên; báo đúng thông báo |
| List rỗng: [], dùng fails | [] | [] |
| Tổng từ 10 trở lên: [9, 1, 1, 9] | [1, 9] | [1, 9] |
| Có số 7: [1, 7, 2, 7, 3] | [7] | [7] |

Các kết quả trên đã được chạy thử sau khi sửa và khớp với kết quả mong đợi.
