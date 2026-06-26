BÀI LÀM: TÌM HIỂU KIẾN THỨC LẬP TRÌNH WEB VÀ FASTAPI

Phần 1: Khái niệm cơ bản

1. Backend là gì?
   Backend (phía máy chủ - Server-side) là phần nền tảng chạy ẩn bên dưới của một ứng dụng hoặc trang web mà người dùng không thể nhìn thấy trực tiếp.

   Nhiệm vụ chính: Xử lý logic nghiệp vụ (business logic), tương tác với cơ sở dữ liệu (Database), xử lý bảo mật, xác thực người dùng và tính toán dữ liệu trước khi gửi về cho giao diện hiển thị.

2. Client – Server là gì?
   Client - Server là một mô hình kiến trúc mạng phân tán, trong đó các nhiệm vụ được phân chia giữa hai thành phần chính giao tiếp qua môi trường mạng:

   Client (Phía khách): Là bên gửi yêu cầu (Request). Ví dụ như trình duyệt web (Chrome, Safari), ứng dụng trên điện thoại di động, hoặc máy tính của người dùng.

   Server (Phía máy chủ): Là bên tiếp nhận yêu cầu, xử lý và trả về kết quả (Response). Server thường là các máy tính có cấu hình mạnh, hoạt động liên tục để phục vụ Client.

3. API là gì?
   API (Application Programming Interface - Giao diện lập trình ứng dụng) là một tập hợp các quy định, giao thức và công cụ cho phép các phần mềm hoặc hệ thống khác nhau có thể "nói chuyện" và trao đổi dữ liệu với nhau.

   Ví dụ thực tế: API giống như một người phục vụ bàn, nhận order từ khách hàng (Client), chuyển vào cho nhà bếp (Server) nấu, rồi mang món ăn ra lại cho khách.

4. JSON là gì?
   JSON (JavaScript Object Notation) là một định dạng lưu trữ và trao đổi dữ liệu tiêu chuẩn dưới dạng văn bản (text). JSON mô tả dữ liệu bằng các cặp key: value đặt trong dấu ngoặc nhọn {}.

   Ưu điểm: Dung lượng nhẹ, dễ đọc-ghi đối với con người và rất dễ phân tích (parse) cấu trúc đối với hầu hết các ngôn ngữ lập trình hiện nay.

Phần 2: Kiến thức Web cơ bản

1. HTTP là gì?
   HTTP (Hypertext Transfer Protocol - Giao thức truyền tải siêu văn bản) là giao thức nền tảng mạng dùng để truyền tải dữ liệu (văn bản, hình ảnh, video, mã nguồn...) giữa Client và Server trên Internet. HTTP hoạt động dựa trên mô hình giao tiếp Request (Yêu cầu) - Response (Phản hồi).

2. GET / POST / PUT / DELETE dùng để làm gì?
   Đây là 4 phương thức HTTP cơ bản (HTTP Methods), thường được dùng để thực hiện các thao tác CRUD (Create - Read - Update - Delete) trên cơ sở dữ liệu:

   GET: Dùng để yêu cầu lấy dữ liệu từ Server về Client (Thao tác Read). Phương thức này không làm thay đổi hay chỉnh sửa bất kỳ dữ liệu nào trên Server.

   POST: Dùng để gửi dữ liệu mới lên Server nhằm tạo ra một tài nguyên mới (Thao tác Create). Ví dụ: gửi thông tin đăng ký tài khoản mới.

   PUT: Dùng để cập nhật hoặc thay thế toàn bộ dữ liệu của một tài nguyên đã tồn tại trên Server (Thao tác Update).

   DELETE: Dùng để gỡ bỏ hoặc xóa một tài nguyên cụ thể khỏi Server (Thao tác Delete).

Phần 3: Tìm hiểu FastAPI

1. FastAPI là gì?
   FastAPI là một Web Framework hiện đại, mã nguồn mở, dùng để xây dựng các API bằng ngôn ngữ lập trình Python. Nó được thiết kế dựa trên các tiêu chuẩn công nghiệp như OpenAPI và JSON Schema nhằm tối ưu hóa hiệu năng và tốc độ viết code.

2. FastAPI dùng để làm gì?
   Xây dựng RESTful API: Cung cấp các đường dẫn (endpoints) để kết nối giao diện ứng dụng với cơ sở dữ liệu backend.

   Xử lý ứng dụng hiệu năng cao: Phù hợp cho các hệ thống đòi hỏi tính năng bất đồng bộ (Asynchronous), các dịch vụ Microservices.

   Ứng dụng AI & Machine Learning: Nhờ khả năng kiểm tra dữ liệu đầu vào cực tốt và tốc độ phản hồi nhanh, FastAPI là lựa chọn hàng đầu của các kỹ sư dữ liệu để triển khai các mô hình Trí tuệ nhân tạo lên môi trường web.

3. FastAPI khác gì so với web framework truyền thống?
   So với các framework truyền thống nổi tiếng của Python như Django hay Flask, FastAPI sở hữu những điểm khác biệt mang tính cách mạng sau:

   Hiệu năng vượt trội (Tốc độ): FastAPI cho tốc độ xử lý tương đương với Go hoặc NodeJS nhờ được xây dựng trên nền tảng Starlette và Uvicorn. Các framework truyền thống thường chậm hơn đáng kể.

   Hỗ trợ Asynchronous (Bất đồng bộ) mặc định: FastAPI hỗ trợ hoàn hảo cú pháp async và await, giúp xử lý hàng ngàn kết nối đồng thời mà không bị nghẽn (Blocking), điều mà Flask hay Django bản cũ không tối ưu bằng.

   Tự động sinh tài liệu API (Auto-generated Docs): Khi viết code xong, FastAPI tự động tạo ra giao diện tương tác trực quan (Swagger UI và ReDoc) để lập trình viên test API ngay lập tức mà không cần cài thêm công cụ bên thứ ba.

   Tự động kiểm tra kiểu dữ liệu (Data Validation): Sử dụng các Type Hint của Python kết hợp thư viện Pydantic để bắt lỗi dữ liệu đầu vào tự động. Nếu Client gửi sai định dạng, FastAPI sẽ trả về thông báo lỗi chi tiết thay vì làm sập hệ thống như web framework truyền thống.
