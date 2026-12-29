# Thẻ thành viên quán cà phê - th07-luyen-tap

## Mô tả bài toán
Giới thiệu hai hạng thẻ thành viên (Hạng A: 200.000 đồng/năm, giảm 25%; Hạng B: 100.000 đồng/năm, giảm 10%), cho phép chọn hạng thẻ, nhập tổng hóa đơn và tính tiền phải trả sau giảm giá.
- **Đầu vào:** hạng thẻ (`A` hoặc `B`); tổng hóa đơn là số nguyên không âm (đồng).
- **Đầu ra:** số tiền phải trả sau giảm giá, làm tròn đến đồng (không cộng phí thẻ vào hóa đơn).

## Sơ đồ gọi hàm
main() -> chon_hang_the() -> gioi_thieu_hang_the()
main() -> tinh_tien_sau_giam(hang, tong_tien)

## Thành viên và nhiệm vụ
Thanh-Maii (cá nhân): the_thanh_vien.py, kiem_tra.py

## Cách chạy
python3 the_thanh_vien.py
python3 kiem_tra.py
