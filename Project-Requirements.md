# REQUIREMENT
  **Yêu cầu chi tiết về phần mềm cho hệ thống bán hàng qua website.**

***
# **BẢNG NỘI DUNG**
## **1.Giới Thiệu**
### 1.1 Mục Tiêu 
Mục tiêu của tài liệu này là để mô tả chi tiết về hệ thống bán hàng online. Tài liệu sẽ mô tả mục đích và các tính năng của hệ thống, những việc mà hệ thống sẽ thực hiện được. Tài liệu này được viết cho các lập trình viên của dự án, khách hàng của dự án để rõ hơn về sản phẩm.
### 1.2 Phạm Vi Của Phần Mềm
Hệ thống bán hàng online đang ngày càng trở nên phổ biến. Vậy nên các cửa hàng đều nên có một website cho mình để quảng bá các sản phẩm của cửa hàng lên trên mạng internet. Qua website, người dùng có thể tự do chọn lựa các mặt hàng mình thích và có thể đặt hàng qua hình thức online ngay tại website mà không cần phải đến cửa hàng.
### 1.3 Các Thuật Ngữ Và Viết Tắt
* **Users**: khách hàng sử dụng website cho mục đích mua sắm
* ***Users**: khách hàng có tài khoản tại website của cửa hàng
* **Use cases**: Trường hợp sử dụng tính năng.
* **User Stories**: nhu cầu của khách hàng phần mềm

### 1.4	Code/ Document Convention

***

## **2.Mô Tả Chung**	
### 2.1 Mô Tả Hệ Thống	
Hệ thống bán hàng bao gồm 3 đối tượng truy cập vào hệ thống. Gồm có Users, nhân viên và chủ cửa hàng. Về phía Users, họ sẽ truy cập vào website bán hàng với quyền mua hàng, về phía của nhân viên và chủ cửa hàng, họ sẽ truy cập vào hệ thống bán hàng với quyền quản lý.

_Hệ thống bán hàng online được chia làm hai phần cơ bản: website của cửa hàng và ứng dụng quản lý. Bên dưới sẽ là hình ảnh mô tả trực quan quyền và cách truy cập của các đối tượng:_


### 2.2 Tính Năng Của Sản Phẩm	
Phần này sẽ chỉ liệt kê những user stories được tổng hợp qua việc trao đổi với khách hàng về cách hệ thống hoạt động. 
**User stories:**

**Về website của cửa hàng dành cho khách hàng:**
> * US1: tôi muốn tạo một trang web trên mạng để bán hàng các mặt hàng điện tử online để khách hàng dễ dàng tiếp cận hơn với shop của tôi.

> * US2:  tôi muốn trang web của tôi hiển thị các mặt hàng được bán trên màn hình cho khách hàng xem để thu hút sự chú ý của khách hàng tới các sản phẩm ngay khi vào trang web.

> * US3:  Vì sản phẩm của tôi là sản phẩm công nghệ, nên có nhiều chức năng phức tạp. Tôi muốn có một trang hiển thị chi tiết các chức năng đó cho khách hàng của tôi so sánh, kiểm tra thông tin.	

> * US4: Vì tôi bán đa dạng các sản phẩm nên tôi muốn có 1 chức năng cho khách hàng tìm kiếm sản phẩm dễ hơn.

> * US5: cũng vì tôi bán đa dạng sản phẩm nên tôi muốn các mặt hàng phải được hiển thị theo nhóm để phân loại với các nhóm sản phẩm khác, mục đích chính là để khách hàng dễ dàng tìm kiếm các sản phẩm hơn.

> * US6: Vì các sản phẩm của tôi bán ra có liên quan đến nhau, nên đôi lúc khách hàng sẽ muốn mua nhiều mặt hàng cùng một lúc, Vậy nên tôi cần một tính năng lưu trữ những thông tin mặt hàng mà khách hàng có nhu cầu mua trên trang web của mình.

> * US7: Vì số lượng khách hàng không thể kiểm soát được, nên tôi muốn có một chức năng tài khoản để quản lý thông tin khách hàng của tôi.

> * US8: Vì sản phẩm của tôi là sản phẩm công nghệ, nên có thể xảy ra lỗi vặt, hoặc khách hàng có thể không biết cách sử dụng sản phẩm. Nên tôi muốn trang web của mình có một phần để trợ giúp khách hàng.

> * US13: Khi có đã có 1 số vị khách mua nhiều mặt hàng để ủng hộ web, vì vậy để cảm ơn họ vì đã mua nhiều mặt hàng bên mình, tôi muốn có 1 chức năng để giảm giá cho những người ủng hộ nhiều và lâu năm, ví dụ như làm thẻ thành viên cho họ.

> * US14: Là một chủ cửa hàng, tôi muốn biết cảm nhận của khách hàng về những món hàng mình đã mua tại cửa hàng, để tôi có thể biết và cải thiện cho sau này.

> * US18: Là một người khách, tôi muốn có thể tự do thêm bất kì sản phẩm nào vào giỏ hàng và nếu không thích nữa tôi có thể tự do gỡ bỏ món hàng đó đi.

> * US19: là chủ cửa hàng, tôi muốn khi khách đặt hàng phải điền đầy đủ thông tin giao hàng cũng như hình thức thanh toán, để tránh các sự cố hay nhầm lẫn trong quá trình giao hàng cho khách.

> * US17: là một khách hàng, tôi muốn các sản phẩm mà tôi đã chọn mua sẽ được tổng hợp lại rồi hiển thị cho cho tôi thấy, sau đó tôi có thể quyết định rằng mình sẽ mua món hàng đó hay không.


### 2.3 Môi Trường Hoạt Động	

***

## **3. Các Tính Năng Và Yêu Cầu Của Hệ Thống**
### [3.1 Trang Chủ Cửa Hàng](https://github.com/KieuAn03/ElectronicsStore/wiki/3.1-DANH-M%E1%BB%A4C-S%E1%BA%A2N-PH%E1%BA%A8M)
### [3.2 Danh Mục Sản Phẩm](https://github.com/KieuAn03/ElectronicsStore/wiki/3.1-DANH-M%E1%BB%A4C-S%E1%BA%A2N-PH%E1%BA%A8M)	
### 3.3	Đăng Nhập/ Đăng Ký	
### 3.4	Chi Tiết Sản Phẩm	
### 3.5	Tìm Kiếm	
### 3.6	Ưu Đãi	
### 3.7	Trợ Giúp/Trao Đổi	
### 3.8	FeedBack	
### 3.9	Quản Lý Sản Phẩm	
### 3.10 Quản Lý Nhân Viên	
### 3.11 Thống Kê/ Doanh Thu	
### 3.12 Theo Dõi Đơn	
### 3.13 Quản Lý Users	
### 3.14 Danh Mục Sản Phẩm

***

# **LỊCH SỬ SỬA ĐỔI**
| Tên | Ngày | Lý Do Sửa Đổi | Phiên Bản |
| :---: | --- | --- | --- |
|   |   |     |     | 
|   |   |     |     |


