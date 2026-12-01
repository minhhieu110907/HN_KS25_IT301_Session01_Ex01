Phân tích lỗi: tra cứu đơn hàng theo mã
1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Điều kiện i < len(orders) - 1 tương đương i < 3.

Vì vậy, i nhận các giá trị: 0, 1, 2.

Đơn ở vị trí 3 (DH1004) không bao giờ được xét.

2. Bảng chạy tay lần tra DH0903
Lượt	i	checked	Đơn đang xét	Ghi chú
1	0	1	DH0901	Không trùng mã, i tăng lên 1
2	1	1	DH0902	Đã hủy, gặp continue
3	1	1	DH0902	Tiếp tục lặp vô hạn

Vì sao vòng lặp không dừng:

Lệnh continue bỏ qua lệnh i += 1, khiến i luôn bằng 1. Điều kiện vòng lặp luôn đúng nên chương trình không dừng.

3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng gây lỗi là continue.

Cách viết lại:

python
while i < len(orders):
    checked += 1

    if orders[i]["status"] != "Đã hủy":
        if orders[i]["code"] == code:
            return i, checked

    i += 1

4. Đơn đã hủy có được cộng vào checked không

Trong code hiện tại, đơn đã hủy không được cộng vào checked vì continue chạy trước checked += 1.

Cần cộng checked trước khi kiểm tra trạng thái đơn hàng.

5. Tra mã DH0902 phải trả về gì

Kết quả:

python
(None, 3)


Vì DH0902 đã bị hủy nên không được trả về vị trí 1. Tuy nhiên, đơn này vẫn được tính vào checked.

6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Tốt nhất: 1 đơn, khi mã cần tìm ở vị trí đầu tiên (n > 0).
Xấu nhất: n đơn, khi mã không tồn tại hoặc nằm ở cuối danh sách.
Nếu danh sách rỗng: 0 đơn.
7. Ba bộ dữ liệu thử
Bộ	Dữ liệu	Kết quả mong đợi	Kết quả sau khi sửa
Mã có	DH1001, DH1002; tìm DH1002	(1, 2)	(1, 2)
Mã không có	DH1001, DH1002; tìm DH9999	(None, 2)	(None, 2)
Danh sách rỗng	[]; tìm DH1001	(None, 0)	(None, 0)