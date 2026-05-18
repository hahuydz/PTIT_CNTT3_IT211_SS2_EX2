Phần 1: Phân tích logic
1. Sự khác biệt giữa POST và PUT (Tính Idempotent)
   HTTP POST
   Mục đích:
   Dùng để tạo tài nguyên mới (Create).
   Tính Idempotent:
   Không có tính idempotent.
   Nếu gửi 10 request POST giống hệt nhau thì có thể tạo ra 10 bản ghi khác nhau trong database.
   URL thường dùng:
   Thường gọi vào collection (danh sách tài nguyên).
   Ví dụ:/api/customers
2. HTTP PUT
   Mục đích:
   Dùng để cập nhật hoặc thay thế một tài nguyên đã biết trước ID (Update/Replace).
   Tính Idempotent:
   Có tính idempotent.
   Gửi 1 lần hay 10 lần cùng một request thì kết quả cuối cùng vẫn chỉ là một bản ghi duy nhất.
   URL thường dùng:
   Thường gọi vào tài nguyên cụ thể.
   Ví dụ:/api/customers/1
   3.Tại sao mã nguồn cũ gây trùng lặp dữ liệu?

Lỗi 1: Dùng chung endpoint cho Create và Update
Bạn gộp tạo mới và cập nhật vào cùng một API POST.
Điều này làm logic bị nhập nhằng.
Ví dụ lỗi:
Người dùng bấm nút “Cập nhật” quá nhanh (double click).
Request sau có thể chưa kịp mang theo ID vừa tạo.
Hệ thống . Hiểu nhầm là tạo mới → sinh thêm bản ghi.


Lỗi 2: Logic “không thấy thì tạo mới”

Trong khối else, nếu không tìm thấy customer theo ID:

customers.add(customer);
Điều này sai về mặt nghiệp vụ:
Update là sửa dữ liệu cũ.
Không phải “nếu không tồn tại thì tự tạo mới”.
Hậu quả:
Chỉ cần ID sai hoặc bị mất → hệ thống tạo thêm dữ liệu trùng.