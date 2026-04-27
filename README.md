# Hệ thống quản lý cửa hàng mỹ phẩm Guardian
# Giới thiệu
Hệ quản trị cơ sở dữ liệu SQL Server, xây dựng hệ thống quản lý cho cửa hàng mỹ phẩm Guardian
hệ thống giúp quản lý toàn bộ hoạt động:
- Sản phẩm
- Tồn kho
- Khách hàng
- Nhân viên
- Hóa đơn
- Khuyến mãi
# Mục tiêu
Tối ưu quản lý dữ liệu, giảm sai sót và hỗ trợ báo cáo hiệu quả
# Công nghệ sử dụng
- SQL Server
- T-SQL
- Database Design (ERD, RDM)
# Chức năng chính
1. Quản lý sản phẩm
   - Danh mục
   - Thương hiệu
   - Giá bán, Giá nhập
   - Tồn kho
2. Quản lý nhà cung cấp
   - Thông tin nhà cung cấp
   - Liên kết sản phẩm
3. Quản lý khách hàng
   - Thông tin cá nhân
   - Lịch sử mua hàng
   - Tích điểm
4. Quản lý nhân viên
   - Thông tin nhân viên
   - Theo dõi doanh thu
5. Quản lý hóa đơn
   - Lập hóa đơn
   - Chi tiết hóa đơn
   - Tính tổng tiền tự động
6. Khuyến mãi
   - Áp dụng theo thời gian
   - Tự động kiểm tra hiệu lực
7. Quản lý tồn kho
   - Cập nhật tự động sau khi bán hàng
   - Nhật kí thay đổi tồn kho
# Thiết kế cơ sở dữ liệu
Bao gồm các bảng và mối quan hệ
# Tính năng
1. Index: Tối ưu truy vấn theo tên sản phẩm, ngày hóa đơn
2. View: Danh sách sản phẩm, Chi tiết hóa đơn, Tồn kho, Doanh thu
3. Function: Tính tổng tiền hóa đơn, Tìm sản phẩm theo giá
4. Stored Procedure: Thêm/Sửa/Xóa sản phẩm, Tìm kiếm sản phẩm, Lập hóa đơn, Thống kê tồn kho
5. Trigger: Kiểm tra tồn kho trước khi bán, Cập nhật tổng tiền hóa đơn, Ghi nhật ký tồn kho
6. Phân quyền: Admin toàn quyền, Sales bán hàng và xem dữ liệu
7. Transaction: Đảm bảo tính toàn vẹn khi tạo hóa đơn
