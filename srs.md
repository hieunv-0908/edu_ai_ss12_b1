# TÀI LIỆU ĐẶC TẢ YÊU CẦU NGHIỆP VỤ (BRD)

# Sáng kiến Ngân hàng số
## Hệ thống mở tài khoản ngân hàng trực tuyến toàn trình thông qua eKYC

---

# 1. Tác nhân (Actors)

| **Tên tác nhân** | **Mô tả** | **Trách nhiệm** | **Tương tác với hệ thống** |
|------------------|-----------|-----------------|----------------------------|
| **Khách hàng tiềm năng (Prospective Customer)** | Cá nhân đăng ký mở tài khoản ngân hàng bán lẻ mới thông qua ứng dụng di động. | Cung cấp thông tin cá nhân, chụp giấy tờ tùy thân, thực hiện xác thực sinh trắc học và ký các thỏa thuận cần thiết. | Tương tác trực tiếp với giao diện ứng dụng di động để gửi dữ liệu và nhận trạng thái xử lý. |
| **Hệ thống eKYC (eKYC Provider Engine)** | Hệ thống AI nội bộ hoặc bên thứ ba chuyên xử lý nhận dạng sinh trắc học và giấy tờ. | Thực hiện nhận dạng ký tự quang học (OCR), đối chiếu khuôn mặt, phát hiện người thật (Liveness Detection) và kiểm tra tính hợp lệ của giấy tờ. | Giao tiếp hệ thống với hệ thống thông qua RESTful API, xử lý hình ảnh và trả về dữ liệu cùng điểm đánh giá. |
| **Hệ thống Core Banking (CBS)** | Hệ thống kế toán lõi và quản lý tài khoản của ngân hàng ABC. | Tạo Hồ sơ Thông tin Khách hàng (Customer Information File - CIF), sinh số tài khoản, gán thuộc tính tài khoản và ghi nhận số dư. | Thực hiện tự động thông qua ESB hoặc API Gateway theo lệnh từ hệ thống điều phối. |
| **Cơ sở dữ liệu Dân cư Quốc gia / Hệ thống AML** | Hệ thống bên ngoài và nội bộ dùng để xác minh danh tính công dân và kiểm tra rủi ro tài chính. | Đối chiếu số CCCD với cơ sở dữ liệu chính thức, kiểm tra danh sách Chống rửa tiền (AML) và Người có ảnh hưởng chính trị (PEP). | Phản hồi yêu cầu xác minh theo thời gian thực với kết quả khớp và các cảnh báo liên quan. |
| **Quản trị viên hệ thống / Chuyên viên quản lý rủi ro** | Nhân viên ngân hàng quản lý cấu hình hệ thống và các trường hợp ngoại lệ. | Thiết lập ngưỡng xác thực, theo dõi hiệu suất hệ thống và xử lý các trường hợp cần can thiệp thủ công. | Truy cập cổng quản trị Back-office nội bộ để quản lý hệ thống. |

---

# 2. Luồng nghiệp vụ (Business Flow)

```text
[Ứng dụng Khách hàng]
        ↓
[Trích xuất OCR]
        ↓
[Xác thực Liveness & Đối chiếu khuôn mặt]
        ↓
[Kiểm tra AML & Trùng lặp]
        ↓
[Tạo tài khoản trên Core Banking]
```

| **Bước** | **Tác nhân** | **Hành động** | **Phản hồi của hệ thống** | **Ngoại lệ có thể xảy ra** |
|-----------|--------------|---------------|---------------------------|----------------------------|
| **1** | Khách hàng | Tải xuống và mở ứng dụng ABC Bank, chọn **"Mở tài khoản"**. | Hiển thị màn hình hướng dẫn ban đầu, biểu mẫu đồng ý bảo mật dữ liệu và yêu cầu quyền truy cập (Camera, Vị trí). | Không tải được ứng dụng hoặc mất kết nối mạng. |
| **2** | Khách hàng | Nhập thông tin liên hệ cơ bản (Số điện thoại, Email). | Kiểm tra định dạng và gửi mã OTP gồm 6 chữ số qua SMS hoặc OTT. | Sai định dạng số điện thoại; gửi OTP thất bại hoặc quá thời gian chờ. |
| **3** | Khách hàng | Nhập mã OTP nhận được. | Xác thực OTP và thời hạn hiệu lực, sau đó chuyển sang màn hình chụp giấy tờ. | OTP không đúng hoặc đã hết hạn. |
| **4** | Khách hàng | Chụp và gửi ảnh mặt trước và mặt sau của Căn cước công dân (CCCD). | Kiểm tra chất lượng ảnh, gửi đến hệ thống eKYC để OCR và phát hiện giấy tờ giả mạo. | Ảnh mờ, lóa sáng, CCCD hết hạn, giấy tờ giả hoặc điểm OCR dưới ngưỡng. |
| **5** | Khách hàng | Kiểm tra và xác nhận hoặc chỉnh sửa dữ liệu OCR. | Chuẩn hóa dữ liệu, lưu hồ sơ và khóa các trường không cho chỉnh sửa (ví dụ: Số CCCD, Ngày sinh). | Xác thực thất bại, ví dụ khách hàng dưới 18 tuổi. |
| **6** | Khách hàng | Thực hiện các thao tác khuôn mặt theo hướng dẫn để kiểm tra Liveness. | Hệ thống eKYC xử lý video, xác minh người thật và trích xuất đặc trưng sinh trắc học khuôn mặt. | Phát hiện giả mạo (Spoofing) hoặc điều kiện ánh sáng kém. |
| **7** | Hệ thống | Đối chiếu ảnh chân dung trên CCCD với khuôn mặt trực tiếp. | Tính toán tỷ lệ tương đồng sinh trắc học và kiểm tra ngưỡng cho phép. | Điểm tương đồng khuôn mặt thấp hơn ngưỡng quy định. |
| **8** | Hệ thống | Gửi dữ liệu khách hàng đến hệ thống AML/PEP và Core Banking để kiểm tra. | Kiểm tra trùng lặp CCCD, danh sách cấm, danh sách trừng phạt và PEP. | CCCD đã tồn tại hoặc khách hàng thuộc danh sách AML/PEP. |
| **9** | Hệ thống | Khởi tạo quy trình tạo tài khoản qua API Core Banking. | Tạo CIF, sinh số tài khoản và thiết lập quyền sử dụng ngân hàng số. | Core Banking phản hồi chậm hoặc hết dải số tài khoản. |
| **10** | Hệ thống | Gửi thông báo hoàn tất mở tài khoản qua ứng dụng, Email và SMS. | Hiển thị số tài khoản mới, thông tin chi nhánh và hướng dẫn đăng nhập. | Không gửi được thông báo đẩy hoặc SMS (tài khoản vẫn được tạo thành công). |

---

# 3. Yêu cầu chức năng (Functional Requirements)

| **Mã** | **Yêu cầu** | **Mô tả** | **Mức ưu tiên** |
|--------|-------------|-----------|----------------|
| **FR-001** | Khởi tạo ứng dụng và kiểm tra thiết bị | Hệ thống phải kiểm tra thiết bị khi khởi động để đảm bảo thiết bị không bị Root/Jailbreak và có kết nối Internet ổn định. | Cao |
| **FR-002** | Thu thập sự đồng ý về quyền riêng tư | Hệ thống phải hiển thị Điều khoản sử dụng và Chính sách bảo mật; người dùng phải đồng ý trước khi thu thập dữ liệu cá nhân. | Cao |
| **FR-003** | Xác thực số điện thoại bằng OTP | Hệ thống phải kiểm tra định dạng số điện thoại và xác thực OTP 6 chữ số với thời hạn hiệu lực 120 giây. | Cao |
| **FR-004** | Giao diện hướng dẫn chụp CCCD | Hệ thống phải hiển thị khung căn chỉnh trực tiếp trên camera để hỗ trợ người dùng chụp đúng vị trí mặt trước và mặt sau CCCD. | Cao |
| **FR-005** | Đánh giá chất lượng ảnh giấy tờ | Hệ thống phải tự động kiểm tra độ sáng, độ chói, độ mờ và việc cắt xén ảnh trước khi gửi đến hệ thống eKYC. | Trung bình |
| **FR-006** | Xử lý OCR tự động | Hệ thống sử dụng OCR để trích xuất Họ tên, Số CCCD, Ngày sinh, Giới tính, Quốc tịch, Quê quán và Ngày hết hạn từ ảnh CCCD. | Cao |
| **FR-007** | Màn hình xác nhận dữ liệu OCR | Hệ thống hiển thị dữ liệu OCR để người dùng xác nhận; chỉ cho phép chỉnh sửa các trường được phép (ví dụ địa chỉ hiện tại), khóa các trường quan trọng như Số CCCD. | Cao |
| **FR-008** | Kiểm tra Liveness thời gian thực | Hệ thống yêu cầu người dùng thực hiện các hành động như chớp mắt, gật đầu hoặc mỉm cười nhằm xác minh đây là người thật. | Cao |
| **FR-009** | Đối chiếu sinh trắc học khuôn mặt | Hệ thống phải so sánh đặc trưng sinh trắc học từ khuôn mặt trực tiếp với ảnh chân dung trên CCCD. | Cao |
| **FR-010** | Xác minh danh tính với CSDL quốc gia | Hệ thống phải kết nối API với cơ sở dữ liệu định danh của Chính phủ (nếu được cấp quyền) để xác minh CCCD hợp lệ và còn hiệu lực. | Trung bình |
| **FR-011** | Kiểm tra AML tự động | Hệ thống tự động kiểm tra Họ tên và Số CCCD với các danh sách AML, PEP và danh sách trừng phạt quốc tế. | Cao |
| **FR-012** | Kiểm tra gian lận nội bộ | Hệ thống đối chiếu dữ liệu khách hàng với cơ sở dữ liệu nội bộ về nợ xấu, gian lận và khách hàng bị từ chối phục vụ. | Cao |
| **FR-013** | Ngăn chặn CCCD trùng lặp | Hệ thống kiểm tra trong cơ sở dữ liệu CIF để đảm bảo số CCCD chưa được sử dụng cho tài khoản đang hoạt động. | Cao |
| **FR-014** | Tạo CIF tự động | Sau khi xác minh thành công, hệ thống tự động gọi API Core Banking để tạo Hồ sơ Thông tin Khách hàng (CIF). | Cao |
| **FR-015** | Sinh tài khoản thanh toán | Sau khi tạo CIF, hệ thống tự động tạo tài khoản thanh toán hoặc tiết kiệm với số dư ban đầu bằng 0. | Cao |
| **FR-016** | Cấp thông tin đăng nhập ngân hàng số | Hệ thống tạo thông tin đăng nhập tạm thời có độ bảo mật cao và gửi qua SMS hoặc Email an toàn. | Cao |
| **FR-017** | Thông báo mở tài khoản | Sau khi hoàn tất, hệ thống gửi thông báo trên ứng dụng, Email và SMS kèm thông tin tài khoản mới. | Trung bình |
| **FR-018** | Khóa phiên sau nhiều lần thất bại | Hệ thống theo dõi số lần xác minh thất bại (OCR hoặc khuôn mặt); nếu thất bại 3 lần liên tiếp trong 24 giờ thì tạm khóa phiên. | Cao |
| **FR-019** | Bảng điều khiển cấu hình hệ thống | Cung cấp cổng quản trị để nhân viên quản lý rủi ro điều chỉnh các ngưỡng xác thực eKYC. | Trung bình |
| **FR-020** | Lưu và khôi phục phiên đăng ký | Hệ thống lưu tiến trình của khách hàng trong 48 giờ để có thể tiếp tục nếu bị gián đoạn. | Trung bình |
# 4. Yêu cầu phi chức năng (Non-Functional Requirements)

## 4.1. Bảo mật (Security)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-SEC-001** | Tất cả dữ liệu truyền giữa ứng dụng di động, hệ thống trung gian eKYC và Core Banking phải được mã hóa bằng **TLS 1.3** trong quá trình truyền và **AES-256** khi lưu trữ. |
| **NFR-SEC-002** | Ứng dụng di động phải triển khai cơ chế **Runtime Application Self-Protection (RASP)** nhằm phát hiện và ngăn chặn các hành vi đảo ngược mã (Reverse Engineering), gỡ lỗi (Debugging) hoặc chạy trên trình giả lập (Emulator). |

---

## 4.2. Hiệu năng (Performance)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-PER-001** | Thời gian xử lý toàn bộ quy trình OCR từ lúc nhận ảnh đến khi trả kết quả không được vượt quá **3 giây** trong điều kiện mạng bình thường. |
| **NFR-PER-002** | Quá trình tính toán độ tương đồng khuôn mặt và kiểm tra Liveness phải hoàn thành trong tối đa **4 giây** cho mỗi yêu cầu. |

---

## 4.3. Khả dụng (Availability)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-AVA-001** | Các thành phần backend của nền tảng mở tài khoản trực tuyến phải đạt **SLA tối thiểu 99,95% thời gian hoạt động** (24/7/365). |

---

## 4.4. Khả năng mở rộng (Scalability)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-SCA-001** | Kiến trúc Microservices phải hỗ trợ **tự động mở rộng theo chiều ngang (Horizontal Auto Scaling)** và xử lý đồng thời tối thiểu **5.000 phiên** mà không làm giảm hiệu năng. |

---

## 4.5. Độ tin cậy (Reliability)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-REL-001** | Thời gian khôi phục trung bình (**MTTR**) của tầng điều phối hệ thống sau sự cố hạ tầng phải nhỏ hơn **60 giây** thông qua cơ chế chuyển đổi dự phòng container tự động. |

---

## 4.6. Nhật ký kiểm toán (Audit Logging)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-AUD-001** | Mọi thay đổi trạng thái, kết quả xác thực, giao dịch API bên thứ ba và cập nhật hồ sơ khách hàng phải được ghi vào **Audit Log WORM (Write Once Read Many)**, bao gồm thời gian, UUID của yêu cầu và mã lỗi. |

---

## 4.7. Tuân thủ (Compliance)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-COM-001** | Quy trình hệ thống phải tuân thủ đầy đủ các quy định của **Ngân hàng Trung ương** về eKYC, hạn mức giao dịch và phân loại mức độ rủi ro khách hàng. |

---

## 4.8. Quyền riêng tư (Privacy)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-PRI-001** | Thông tin định danh cá nhân (**PII**) bao gồm ảnh CCCD gốc và dữ liệu sinh trắc học phải được lưu trữ trong các phân vùng cơ sở dữ liệu bảo mật, áp dụng kỹ thuật che giấu dữ liệu (Masking) và kiểm soát truy cập theo vai trò (RBAC), tuân thủ quy định về bảo vệ dữ liệu cá nhân. |

---

## 4.9. Khả năng bảo trì (Maintainability)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-MNT-001** | Các dịch vụ Microservices và hệ thống điều phối phải cung cấp endpoint kiểm tra tình trạng (**/health**) để phục vụ giám sát và triển khai cập nhật không gián đoạn (Zero Downtime). |

---

## 4.10. Khả năng sử dụng (Usability)

| **Mã** | **Yêu cầu** |
|--------|-------------|
| **NFR-USA-001** | Giao diện hướng dẫn mở tài khoản trên ứng dụng phải đạt điểm **System Usability Scale (SUS) trên 85**, đồng thời cung cấp hướng dẫn trực quan giúp cả người dùng không am hiểu công nghệ cũng dễ dàng thao tác. |

---

# 5. Giả định (Assumptions)

| **Mã** | **Giả định** |
|--------|--------------|
| **ASM-001** | Người dùng sử dụng điện thoại thông minh hiện đại có camera lấy nét tự động và hỗ trợ chụp ảnh độ phân giải tối thiểu **1080p**. |
| **ASM-002** | Người dùng có kết nối Internet hoặc mạng di động ổn định trong suốt quá trình tải ảnh giấy tờ và xác thực khuôn mặt. |
| **ASM-003** | Các hệ thống bên ngoài như Cơ sở dữ liệu Dân cư Quốc gia và hệ thống AML cung cấp API ổn định với thời gian phản hồi dưới **2 giây**. |
| **ASM-004** | Hệ thống Core Banking (CBS) cung cấp API thời gian thực cho phép tạo **Customer Information File (CIF)** và tài khoản ngân hàng ngay lập tức. |
| **ASM-005** | Khung pháp lý hiện hành công nhận việc mở tài khoản trực tuyến thông qua eKYC là hợp pháp mà không yêu cầu khách hàng phải đến quầy hoặc ký trực tiếp. |

---

# 6. Quy tắc nghiệp vụ (Business Rules)

| **Mã** | **Quy tắc nghiệp vụ** | **Hình thức áp dụng** |
|--------|-----------------------|-----------------------|
| **BR-001** | Khách hàng phải từ **18 tuổi trở lên**, tính theo ngày hiện tại và ngày sinh trên CCCD. | Chặn hoàn toàn (Hard Block) |
| **BR-002** | Một số CCCD chỉ được liên kết với **một tài khoản ngân hàng đang hoạt động** trong toàn hệ thống. | Chặn hoàn toàn |
| **BR-003** | CCCD phải còn thời hạn sử dụng ít nhất **3 tháng** kể từ ngày kiểm tra. | Chặn hoàn toàn |
| **BR-004** | Điểm **Liveness** do hệ thống eKYC trả về phải đạt **≥ 0,95**. | Chặn hoàn toàn |
| **BR-005** | Điểm tương đồng khuôn mặt giữa ảnh CCCD và khuôn mặt trực tiếp phải đạt **≥ 0,82**. | Chặn hoàn toàn |
| **BR-006** | Điểm tin cậy OCR của các trường quan trọng (Họ tên, Ngày sinh, Số CCCD) phải đạt **≥ 0,90**. | Xác minh bổ sung / Kiểm tra thủ công |
| **BR-007** | Một số điện thoại chỉ được dùng để đăng ký nếu chưa liên kết với tài khoản hiện có. | Chặn hoàn toàn |
| **BR-008** | Nếu khách hàng thất bại 3 lần liên tiếp trong vòng 24 giờ ở các bước OCR, Face Match hoặc Liveness thì phiên đăng ký và số CCCD sẽ bị khóa tạm thời. | Khóa tạm thời tự động |
| **BR-009** | Nếu giới tính người dùng nhập không khớp với dữ liệu trên CCCD thì quy trình xác thực sẽ bị hủy. | Chặn hoàn toàn |
| **BR-010** | Nếu vị trí địa lý (IP hoặc GPS) thuộc danh sách quốc gia có rủi ro cao thì quy trình mở tài khoản sẽ bị dừng. | Chặn hoàn toàn |
| **BR-011** | Khách hàng khớp với danh sách **AML** hoặc **PEP** sẽ không được xử lý tự động mà chuyển sang quy trình kiểm tra thủ công hoặc từ chối. | Từ chối / Tạm giữ hồ sơ |
| **BR-012** | Tài khoản mở trực tuyến qua eKYC chỉ được áp dụng hạn mức giao dịch ban đầu là **50.000.000 VNĐ/tháng** cho đến khi xác thực trực tiếp. | Cấu hình hệ thống |
| **BR-013** | Mã OTP phải được nhập trong vòng **120 giây** và chỉ được nhập sai tối đa **3 lần**. | Hủy phiên làm việc |
| **BR-014** | Hệ thống phải xác minh chữ ký cơ quan cấp và cấu trúc hình học của CCCD khớp với mẫu chuẩn do Nhà nước ban hành. | Chặn hoàn toàn |
| **BR-015** | Toàn bộ quy trình đăng ký tài khoản trực tuyến phải hoàn thành trong **15 phút**. | Hết thời gian phiên (Session Timeout) |

---

# 7. Rủi ro (Risks)

| **Mã** | **Loại** | **Mô tả** | **Mức độ ảnh hưởng** | **Biện pháp giảm thiểu** |
|--------|----------|-----------|----------------------|--------------------------|
| **RSK-001** | Kỹ thuật | Deepfake hoặc phát lại video có thể vượt qua thuật toán nhận diện khuôn mặt. | Cao | Áp dụng kiểm tra Liveness chủ động kết hợp AI phân tích kết cấu và độ sâu hình ảnh. |
| **RSK-002** | Nghiệp vụ | Tỷ lệ khách hàng bỏ quy trình cao do OCR đọc sai giấy tờ cũ hoặc hư hỏng. | Trung bình | Cung cấp phản hồi chất lượng ảnh theo thời gian thực để hướng dẫn người dùng chụp lại. |
| **RSK-003** | Kỹ thuật | Gián đoạn hoặc độ trễ cao khi kết nối API với Core Banking. | Cao | Triển khai hàng đợi bất đồng bộ (Asynchronous Queue) và cơ chế Retry đáng tin cậy. |
| **RSK-004** | Nghiệp vụ | Gian lận danh tính bằng cách kết hợp thông tin thật với ảnh giả mạo. | Cao | Đối chiếu trực tiếp dữ liệu CCCD với Cơ sở dữ liệu Dân cư Quốc gia thông qua API. |
| **RSK-005** | Kỹ thuật | Rò rỉ dữ liệu PII, ảnh giấy tờ hoặc thông tin sinh trắc học. | Cao | Mã hóa dữ liệu ở cấp cơ sở dữ liệu, Tokenization và kiểm thử bảo mật (Penetration Testing) định kỳ. |
# 8. Các trường hợp ngoại lệ (Edge Cases)

## EC-001. Ảnh CCCD bị mờ (Blurry ID Image)

**Mô tả:**

Hệ thống phải phát hiện ảnh bị mờ do rung tay hoặc điều kiện ánh sáng yếu ngay trên thiết bị của người dùng.

**Xử lý của hệ thống:**

- Không gửi ảnh lên Backend để xử lý.
- Hiển thị thông báo:

> "Ảnh bị mờ. Vui lòng giữ máy ổn định và đảm bảo đủ ánh sáng trước khi chụp lại."

---

## EC-002. CCCD hết hạn (Expired ID Card)

**Mô tả:**

Nếu OCR phát hiện ngày hết hạn của CCCD trước ngày hiện tại của hệ thống.

**Xử lý của hệ thống:**

- Dừng ngay quy trình đăng ký.
- Không cho phép tiếp tục sang bước tiếp theo.
- Thông báo người dùng phải sử dụng CCCD còn hiệu lực.

---

## EC-003. OCR không nhận diện được (OCR Extraction Failure)

**Mô tả:**

Nếu CCCD bị trầy xước hoặc hư hỏng khiến các trường quan trọng (ví dụ: số CCCD) có độ tin cậy OCR dưới 90%.

**Xử lý của hệ thống:**

- Hiển thị thông báo lỗi rõ ràng.
- Yêu cầu người dùng:
  - Căn chỉnh lại CCCD.
  - Chụp dưới điều kiện ánh sáng tốt hơn.
  - Hoặc sử dụng giấy tờ còn nguyên vẹn hơn.

---

## EC-004. Không khớp khuôn mặt (Face Mismatch)

**Mô tả:**

Nếu khách hàng sử dụng CCCD hợp lệ nhưng quét khuôn mặt của người khác hoặc khuôn mặt hiện tại thay đổi quá nhiều so với ảnh trên CCCD.

**Xử lý của hệ thống:**

- Điểm Face Matching nhỏ hơn **82%**.
- Đánh dấu là vi phạm bảo mật.
- Kết thúc phiên đăng ký.
- Khóa số CCCD.

---

## EC-005. Mất kết nối mạng (Network Interruption)

**Mô tả:**

Kết nối mạng bị gián đoạn trong quá trình xử lý.

**Xử lý của hệ thống:**

- Lưu trạng thái hiện tại của phiên làm việc.
- Khi kết nối được khôi phục trong vòng **48 giờ**:
  - Người dùng xác thực lại bằng OTP.
  - Tiếp tục từ đúng bước đã hoàn thành trước đó.

---

## EC-006. Đăng ký trùng lặp (Duplicate Registration)

**Mô tả:**

Người dùng sử dụng số CCCD đã tồn tại trong Core Banking.

**Xử lý của hệ thống:**

- Dừng quy trình mở tài khoản.
- Hiển thị thông báo phù hợp.
- Chuyển người dùng sang:
  - Đăng nhập.
  - Hoặc khôi phục mật khẩu.

---

## EC-007. Giả mạo giấy tờ (Fake Identity Attempt)

**Mô tả:**

Hệ thống eKYC phát hiện dấu hiệu bất thường trên CCCD như:

- Font chữ bị chỉnh sửa.
- Mép giấy bất thường.
- Dấu hiệu photocopy.
- Sai cấu trúc bảo mật.

**Xử lý của hệ thống:**

- Từ chối hồ sơ ngay lập tức.
- Ghi nhận sự kiện vào cơ sở dữ liệu chống gian lận để phục vụ điều tra.

---

## EC-008. Từ chối quyền Camera (Camera Permission Denied)

**Mô tả:**

Người dùng từ chối cấp quyền Camera.

**Xử lý của hệ thống:**

- Vô hiệu hóa chức năng chụp CCCD và xác thực khuôn mặt.
- Hiển thị hướng dẫn từng bước để người dùng bật quyền Camera trong phần Cài đặt của thiết bị.

---

# 9. User Stories

## US-001. Đăng ký số điện thoại và xác thực OTP

**Vai trò (As a):**
Khách hàng tiềm năng.

**Mong muốn (I want):**
Đăng ký số điện thoại và xác thực bằng mã OTP qua SMS.

**Mục đích (So that):**
Tạo một phiên đăng ký được xác thực an toàn để mở tài khoản.

### Tiêu chí chấp nhận (Acceptance Criteria)

- **Given:** Người dùng đang ở màn hình nhập số điện thoại.
- **When:** Nhập số điện thoại hợp lệ gồm 10 chữ số chưa từng đăng ký và nhấn **Gửi**.
- **Then:** Hệ thống gửi OTP gồm 6 chữ số qua SMS và hiển thị màn hình đếm ngược xác thực.

- **Given:** Người dùng đã nhận được OTP.
- **When:** Nhập đúng OTP trong vòng **120 giây**.
- **Then:** Phiên làm việc được xác thực và chuyển sang bước tiếp theo.

---

## US-002. Chụp ảnh CCCD

**Vai trò (As a):**
Khách hàng tiềm năng.

**Mong muốn (I want):**
Căn chỉnh CCCD theo khung hướng dẫn trên màn hình.

**Mục đích (So that):**
Có được ảnh chất lượng cao để vượt qua bước xử lý tự động ngay lần đầu.

### Tiêu chí chấp nhận

- **Given:** Người dùng đã cấp quyền Camera.
- **When:** Màn hình chụp CCCD được mở.
- **Then:** Ứng dụng hiển thị khung căn chỉnh rõ ràng.

- **Given:** Ảnh được căn chỉnh đúng và đủ sáng.
- **When:** Người dùng giữ ổn định thiết bị.
- **Then:** Hệ thống tự động chụp ảnh và kiểm tra chất lượng.

---

## US-003. OCR mặt trước CCCD

**Vai trò (As a):**
Hệ thống xử lý OCR.

**Mong muốn (I want):**
Tự động đọc thông tin từ mặt trước của CCCD.

**Mục đích (So that):**
Trích xuất chính xác Họ tên, Số CCCD và các thông tin quan trọng mà không cần nhập thủ công.

### Tiêu chí chấp nhận

- **Given:** Có ảnh mặt trước CCCD hợp lệ.
- **When:** OCR xử lý ảnh.
- **Then:** Hệ thống trả về các trường dữ liệu cùng điểm tin cậy cho từng trường.

---

## US-004. OCR mặt sau CCCD

**Vai trò (As a):**
Hệ thống xử lý OCR.

**Mong muốn (I want):**
Đọc thông tin từ mặt sau của CCCD.

**Mục đích (So that):**
Trích xuất cơ quan cấp và ngày cấp.

### Tiêu chí chấp nhận

- **Given:** Có ảnh mặt sau CCCD hợp lệ.
- **When:** OCR xử lý.
- **Then:** Hệ thống cập nhật thông tin vào hồ sơ khách hàng.

---

## US-005. Xác nhận dữ liệu OCR

**Vai trò (As a):**
Khách hàng tiềm năng.

**Mong muốn (I want):**
Kiểm tra lại dữ liệu OCR.

**Mục đích (So that):**
Đảm bảo thông tin chính xác trước khi gửi.

### Tiêu chí chấp nhận

- **Given:** OCR đã hoàn thành.
- **When:** Màn hình xác nhận xuất hiện.
- **Then:** Các trường quan trọng chỉ được đọc, các trường khác như địa chỉ được phép chỉnh sửa.

---

## US-006. Từ chối khách hàng chưa đủ tuổi

**Vai trò (As a):**
Hệ thống quản lý rủi ro.

**Mong muốn (I want):**
Kiểm tra tuổi của khách hàng.

**Mục đích (So that):**
Loại bỏ các khách hàng dưới 18 tuổi.

### Tiêu chí chấp nhận

- **Given:** Ngày sinh cho thấy khách hàng dưới 18 tuổi.
- **When:** Người dùng tiếp tục đăng ký.
- **Then:** Hệ thống dừng quy trình và hiển thị thông báo không đủ điều kiện.

---

## US-007. Kiểm tra hiệu lực CCCD

**Vai trò (As a):**
Hệ thống tuân thủ.

**Mong muốn (I want):**
Kiểm tra ngày hết hạn của CCCD.

**Mục đích (So that):**
Chỉ sử dụng giấy tờ còn hiệu lực.

### Tiêu chí chấp nhận

- **Given:** CCCD đã hết hạn hoặc chỉ còn hiệu lực dưới 3 tháng.
- **When:** Hệ thống kiểm tra.
- **Then:** Dừng đăng ký và thông báo giấy tờ không hợp lệ.

---

## US-008. Kiểm tra Liveness

**Vai trò (As a):**
Hệ thống bảo mật.

**Mong muốn (I want):**
Yêu cầu người dùng thực hiện các động tác khuôn mặt.

**Mục đích (So that):**
Đảm bảo người thực hiện là người thật.

### Tiêu chí chấp nhận

- **Given:** Người dùng bắt đầu xác thực khuôn mặt.
- **When:** Hệ thống yêu cầu chớp mắt hoặc quay đầu.
- **Then:** Trả về điểm Liveness.

---

## US-009. Đối chiếu khuôn mặt

**Vai trò (As a):**
Hệ thống điều phối.

**Mong muốn (I want):**
So sánh khuôn mặt trực tiếp với ảnh trên CCCD.

**Mục đích (So that):**
Xác minh người đăng ký chính là chủ sở hữu giấy tờ.

### Tiêu chí chấp nhận

- **Given:** Có dữ liệu khuôn mặt và ảnh chân dung trên CCCD.
- **When:** Face Matching được thực hiện.
- **Then:** Nếu điểm tương đồng ≥ **82%** thì xác thực thành công.

---

## US-010. Kiểm tra CCCD trùng lặp

**Vai trò (As a):**
Hệ thống quản lý rủi ro.

**Mong muốn (I want):**
Đối chiếu số CCCD với Core Banking.

**Mục đích (So that):**
Đảm bảo mỗi CCCD chỉ có một tài khoản.

### Tiêu chí chấp nhận

- **Given:** Có số CCCD hợp lệ.
- **When:** Hệ thống tra cứu Core Banking.
- **Then:** Nếu đã tồn tại tài khoản thì dừng đăng ký và cung cấp hướng dẫn khôi phục.

---

## US-011. Kiểm tra AML/PEP

**Vai trò (As a):**
Nhân viên tuân thủ.

**Mong muốn (I want):**
Kiểm tra khách hàng với danh sách AML và PEP.

**Mục đích (So that):**
Đảm bảo tuân thủ quy định chống rửa tiền.

### Tiêu chí chấp nhận

- **Given:** Hồ sơ khách hàng đã xác minh.
- **When:** Kiểm tra AML/PEP.
- **Then:** Nếu trùng khớp thì chuyển sang quy trình xem xét hoặc từ chối.

---

## US-012. Tạo CIF

**Vai trò (As a):**
Hệ thống điều phối.

**Mong muốn (I want):**
Tạo Customer Information File (CIF).

**Mục đích (So that):**
Lưu hồ sơ khách hàng chính thức trong Core Banking.

### Tiêu chí chấp nhận

- **Given:** Tất cả bước eKYC thành công.
- **When:** Gọi API Core Banking.
- **Then:** Sinh CIF mới và ghi Audit Log.

---

## US-013. Tạo tài khoản ngân hàng

**Vai trò (As a):**
Khách hàng.

**Mong muốn (I want):**
Được tạo số tài khoản ngay sau khi xác minh thành công.

**Mục đích (So that):**
Có thể sử dụng dịch vụ ngân hàng số ngay lập tức.

### Tiêu chí chấp nhận

- **Given:** CIF đã được tạo.
- **When:** Module tạo tài khoản hoạt động.
- **Then:** Sinh số tài khoản và liên kết với CIF.

---

## US-014. Gửi thông báo mở tài khoản

**Vai trò (As a):**
Khách hàng vừa mở tài khoản.

**Mong muốn (I want):**
Nhận thông báo qua App, SMS và Email.

**Mục đích (So that):**
Có đầy đủ thông tin tài khoản để sử dụng.

### Tiêu chí chấp nhận

- **Given:** Tài khoản đã tạo thành công.
- **When:** Quy trình hoàn tất.
- **Then:** Hệ thống hiển thị màn hình thành công và gửi SMS cùng Email xác nhận.

---

## US-015. Khóa phiên sau nhiều lần xác thực thất bại

**Vai trò (As a):**
Quản trị viên bảo mật.

**Mong muốn (I want):**
Khóa tạm thời các phiên xác thực thất bại nhiều lần.

**Mục đích (So that):**
Ngăn chặn tấn công Brute Force và gian lận tự động.

### Tiêu chí chấp nhận

- **Given:** Phiên làm việc ghi nhận các lần xác thực thất bại.
- **When:** Thất bại 3 lần trong vòng 24 giờ.
- **Then:** Hệ thống khóa số CCCD và số điện thoại, đồng thời ghi nhận sự kiện vào Audit Log.
# 10. Use Cases

## UC-001. Mở tài khoản ngân hàng trực tuyến thành công

**Use Case ID:** UC-001

**Tác nhân chính (Primary Actor):**
- Khách hàng tiềm năng

**Tác nhân phụ (Secondary Actors):**
- Hệ thống eKYC
- Hệ thống Core Banking (CBS)

### Điều kiện tiên quyết (Preconditions)

- Khách hàng có điện thoại thông minh tương thích.
- Có kết nối Internet ổn định.
- Có CCCD hợp lệ và còn nguyên vẹn.

### Luồng chính (Main Flow)

1. Khách hàng mở ứng dụng và chọn **"Mở tài khoản"**.
2. Nhập số điện thoại và xác thực bằng OTP.
3. Chụp ảnh mặt trước và mặt sau của CCCD.
4. Hệ thống eKYC thực hiện OCR và xác minh tính hợp lệ của giấy tờ.
5. Khách hàng kiểm tra và xác nhận thông tin đã trích xuất.
6. Khách hàng hoàn thành bước xác thực khuôn mặt (Liveness).
7. Hệ thống thực hiện Face Matching và kiểm tra AML cũng như dữ liệu trùng lặp.
8. Gọi API Core Banking để tạo CIF và tài khoản ngân hàng.
9. Hiển thị màn hình thành công và gửi Email/SMS xác nhận.

### Luồng thay thế (Alternative Flow)

**Bước 5 - Khách hàng chỉnh sửa địa chỉ**

5a. Khách hàng chỉnh sửa địa chỉ cư trú.

5b. Hệ thống kiểm tra định dạng dữ liệu.

5c. Lưu dữ liệu và quay lại bước 6 của luồng chính.

### Luồng ngoại lệ (Exception Flow)

**Bước 7 - Phát hiện AML**

7a. Hệ thống phát hiện khách hàng thuộc danh sách trừng phạt.

7b. Dừng quy trình mở tài khoản tự động.

7c. Ghi Audit Log và hiển thị thông báo đang xử lý hồ sơ.

### Điều kiện sau (Postconditions)

- CIF được tạo thành công.
- Tài khoản ngân hàng được kích hoạt.
- Audit Log được lưu đầy đủ.

---

## UC-002. Xác thực số điện thoại bằng OTP

**Use Case ID:** UC-002

**Tác nhân chính**

- Khách hàng

**Tác nhân phụ**

- SMS Gateway

### Điều kiện tiên quyết

- Ứng dụng đã khởi động.
- Thiết bị có khả năng nhận SMS.

### Luồng chính

1. Người dùng nhập số điện thoại.
2. Hệ thống kiểm tra số điện thoại chưa tồn tại.
3. Sinh OTP gồm 6 chữ số.
4. Gửi OTP qua SMS.
5. Người dùng nhập OTP.
6. Hệ thống xác minh OTP trong vòng 120 giây.
7. Chuyển sang bước tiếp theo.

### Luồng thay thế

**Yêu cầu gửi lại OTP**

4a. OTP hết hạn.

4b. Người dùng chọn **Gửi lại OTP**.

4c. Hệ thống sinh OTP mới.

### Luồng ngoại lệ

**Nhập sai OTP**

5a. Người dùng nhập sai OTP.

5b. Hệ thống tăng bộ đếm lỗi.

5c. Sai 3 lần sẽ kết thúc phiên đăng ký.

### Điều kiện sau

- Số điện thoại được xác thực.
- Phiên đăng ký được liên kết với số điện thoại.

---

## UC-003. Chụp CCCD và xử lý OCR

**Use Case ID:** UC-003

**Tác nhân chính**

- Khách hàng

**Tác nhân phụ**

- Hệ thống eKYC

### Điều kiện tiên quyết

- Đã xác thực OTP.
- Đã cấp quyền Camera.

### Luồng chính

1. Người dùng căn chỉnh mặt trước CCCD.
2. Hệ thống kiểm tra chất lượng ảnh.
3. Chụp mặt sau CCCD.
4. Gửi hai ảnh tới eKYC.
5. OCR đọc toàn bộ dữ liệu.
6. Hiển thị kết quả cho người dùng.

### Luồng thay thế

**Ảnh không đạt chất lượng**

2a. Hệ thống phát hiện ảnh mờ.

2b. Hiển thị hướng dẫn chụp lại.

2c. Người dùng chụp lại và tiếp tục.

### Luồng ngoại lệ

**OCR thất bại**

5a. Điểm OCR dưới 90%.

5b. Hiển thị thông báo:

> Không thể đọc rõ thông tin trên giấy tờ.

5c. Yêu cầu chụp lại.

### Điều kiện sau

- Dữ liệu OCR được trích xuất.
- Người dùng xem lại thông tin.

---

## UC-004. Xác thực Liveness và Face Matching

**Use Case ID:** UC-004

**Tác nhân chính**

- Khách hàng

**Tác nhân phụ**

- Hệ thống eKYC

### Điều kiện tiên quyết

- Đã xác thực giấy tờ.
- Đã xác nhận dữ liệu OCR.

### Luồng chính

1. Khởi động camera khuôn mặt.
2. Yêu cầu người dùng thực hiện các động tác ngẫu nhiên.
3. Hệ thống kiểm tra Liveness.
4. Trích xuất Face Vector.
5. So sánh với ảnh trên CCCD.
6. Điểm Face Matching ≥ 82%.
7. Chuyển sang bước kiểm tra AML.

### Luồng thay thế

**Ánh sáng yếu**

2a. Hệ thống phát hiện ánh sáng kém.

2b. Tăng độ sáng màn hình.

2c. Tiếp tục xác thực.

### Luồng ngoại lệ

**Phát hiện giả mạo**

3a. Hệ thống phát hiện ảnh in hoặc video.

3b. Dừng quy trình.

3c. Ghi Audit Log.

### Điều kiện sau

- Khách hàng được xác thực sinh trắc học thành công.

---

## UC-005. Tạo CIF và tài khoản ngân hàng

**Use Case ID:** UC-005

**Tác nhân chính**

- Hệ thống điều phối (System Orchestrator)

**Tác nhân phụ**

- Core Banking System (CBS)

### Điều kiện tiên quyết

- Hoàn thành eKYC.
- Face Matching thành công.
- AML hợp lệ.

### Luồng chính

1. Gửi dữ liệu đã xác minh sang Core Banking.
2. CBS tạo CIF mới.
3. Tạo tài khoản thanh toán mặc định.
4. Sinh số tài khoản.
5. Thiết lập hạn mức giao dịch mặc định.
6. Trả kết quả thành công cho hệ thống điều phối.

### Luồng thay thế

**Khách hàng chọn gói tài khoản ưu đãi**

4a. Kiểm tra sản phẩm khách hàng đã chọn.

4b. Áp dụng mã sản phẩm và các quyền lợi tương ứng.

4c. Tiếp tục bước 5.

### Luồng ngoại lệ

**Core Banking Timeout**

1a. API Core Banking không phản hồi trong 10 giây.

1b. Hệ thống ghi log lỗi.

1c. Đưa yêu cầu vào Retry Queue.

1d. Thông báo người dùng đang xử lý và sẽ gửi kết quả qua SMS hoặc Email.

### Điều kiện sau

- CIF được tạo.
- Tài khoản ngân hàng hoạt động.
- Dữ liệu được lưu an toàn trong Core Banking.
## UC-006. Kiểm tra trùng lặp tài khoản

**Use Case ID:** UC-006

**Tác nhân chính (Primary Actor):**
- Hệ thống điều phối (System Orchestrator)

**Tác nhân phụ (Secondary Actors):**
- Hệ thống Core Banking (CBS)

### Điều kiện tiên quyết (Preconditions)

- OCR đã trích xuất thành công số CCCD từ giấy tờ.

### Luồng chính (Main Flow)

1. Hệ thống điều phối gửi yêu cầu tra cứu số CCCD tới Core Banking.
2. Core Banking kiểm tra xem số CCCD đã tồn tại hay chưa.
3. Nếu không tìm thấy hồ sơ trùng lặp, hệ thống trả về trạng thái **"Không có bản ghi trùng lặp"**.
4. Quy trình mở tài khoản tiếp tục.

### Luồng ngoại lệ (Exception Flow)

**Bước 2 - Phát hiện hồ sơ trùng**

2a. Core Banking tìm thấy CIF đang hoạt động với cùng số CCCD.

2b. Hệ thống điều phối dừng ngay quy trình mở tài khoản.

2c. Hiển thị thông báo tài khoản đã tồn tại và cung cấp các lựa chọn:

- Đăng nhập.
- Khôi phục mật khẩu.
- Liên hệ hỗ trợ.

### Điều kiện sau (Postconditions)

- Hệ thống đảm bảo mỗi số CCCD chỉ được liên kết với một tài khoản đang hoạt động.

---

## UC-007. Khóa phiên sau nhiều lần xác thực thất bại

**Use Case ID:** UC-007

**Tác nhân chính (Primary Actor):**
- Hệ thống bảo mật (System Security Guardrail)

**Tác nhân phụ (Secondary Actors):**
- Không có

### Điều kiện tiên quyết (Preconditions)

- Phiên đăng ký đang hoạt động.
- Hệ thống đang theo dõi số lần xác thực thất bại.

### Luồng chính (Main Flow)

1. Người dùng thất bại ở bước xác thực (Face Match hoặc Liveness).
2. Hệ thống tăng bộ đếm số lần thất bại tương ứng với số CCCD và số điện thoại.
3. Nếu chưa vượt quá giới hạn, hệ thống cho phép xác thực lại.

### Luồng ngoại lệ (Exception Flow)

**Đạt giới hạn thất bại**

3a. Bộ đếm đạt **3 lần thất bại liên tiếp trong vòng 24 giờ**.

3b. Hệ thống khóa việc đăng ký đối với số CCCD và số điện thoại.

3c. Áp dụng khóa tạm thời.

3d. Ghi nhận sự kiện vào Audit Log phục vụ giám sát gian lận.

### Điều kiện sau (Postconditions)

- Phiên đăng ký bị khóa để ngăn chặn tấn công Brute Force và các hành vi gian lận.

---

## UC-008. Xử lý CCCD hết hạn

**Use Case ID:** UC-008

**Tác nhân chính (Primary Actor):**
- Hệ thống bảo mật

**Tác nhân phụ (Secondary Actors):**
- Hệ thống eKYC

### Điều kiện tiên quyết (Preconditions)

- OCR đã đọc thành công thông tin trên CCCD.

### Luồng chính (Main Flow)

1. Hệ thống đọc ngày hết hạn của CCCD.
2. So sánh với ngày hiện tại.
3. Nếu CCCD còn hiệu lực, quy trình tiếp tục.

### Luồng ngoại lệ (Exception Flow)

**CCCD hết hạn**

3a. Hệ thống phát hiện CCCD đã hết hạn hoặc chỉ còn hiệu lực dưới 3 tháng.

3b. Dừng quy trình đăng ký.

3c. Hiển thị thông báo:

> CCCD đã hết hạn hoặc không còn đủ thời hạn sử dụng.

### Điều kiện sau (Postconditions)

- Chỉ các giấy tờ hợp lệ mới được phép tiếp tục quy trình eKYC.

---

## UC-009. Cập nhật tham số hệ thống từ Dashboard quản trị

**Use Case ID:** UC-009

**Tác nhân chính (Primary Actor):**
- Quản trị viên hệ thống / Chuyên viên quản lý rủi ro

**Tác nhân phụ (Secondary Actors):**
- Không có

### Điều kiện tiên quyết (Preconditions)

- Quản trị viên đã đăng nhập thành công.
- Có quyền quản trị hệ thống.

### Luồng chính (Main Flow)

1. Quản trị viên truy cập cổng Back-office.
2. Mở màn hình cấu hình ngưỡng xác thực.
3. Thay đổi ngưỡng Face Matching (ví dụ từ **82% lên 85%**).
4. Chọn **Lưu thay đổi**.
5. Hoàn thành xác thực đa yếu tố (MFA).
6. Hệ thống cập nhật cấu hình vào cơ sở dữ liệu.
7. Tham số mới được áp dụng ngay cho toàn bộ hệ thống.

### Điều kiện sau (Postconditions)

- Các ngưỡng xác thực mới được áp dụng cho tất cả các phiên đăng ký hiện tại và tương lai.

---

## UC-010. Tiếp tục phiên đăng ký bị gián đoạn

**Use Case ID:** UC-010

**Tác nhân chính (Primary Actor):**
- Khách hàng

**Tác nhân phụ (Secondary Actors):**
- SMS Gateway

### Điều kiện tiên quyết (Preconditions)

- Người dùng đã từng đăng ký trước đó.
- Tiến trình được lưu trong vòng **48 giờ**.

### Luồng chính (Main Flow)

1. Người dùng mở ứng dụng và chọn **"Tiếp tục đăng ký"**.
2. Nhập số điện thoại đã sử dụng.
3. Xác thực bằng OTP.
4. Hệ thống tìm phiên đăng ký đã lưu.
5. Kiểm tra phiên còn trong thời hạn 48 giờ.
6. Khôi phục toàn bộ dữ liệu trước đó.
7. Đưa người dùng quay lại đúng bước đã hoàn thành gần nhất.
8. Tiếp tục quy trình mở tài khoản.

### Luồng ngoại lệ (Exception Flow)

**Phiên đăng ký đã hết hạn**

3a. Hệ thống phát hiện dữ liệu đã vượt quá thời hạn lưu trữ 48 giờ.

3b. Xóa dữ liệu phiên nhằm đảm bảo quyền riêng tư.

3c. Thông báo người dùng cần bắt đầu quy trình đăng ký mới.

### Điều kiện sau (Postconditions)

- Người dùng có thể tiếp tục đăng ký mà không phải nhập lại dữ liệu nếu phiên vẫn còn hiệu lực.
# 11. Các điểm xác thực hệ thống (System Validation Points)

| **Đối tượng kiểm tra** | **Tham số/Kỹ thuật xác thực** | **Ngưỡng yêu cầu của hệ thống** | **Hành động khi không đạt** |
|-------------------------|-------------------------------|----------------------------------|-----------------------------|
| **Độ tin cậy của OCR (OCR Text Extraction Confidence)** | Điểm tin cậy của mô hình OCR dựa trên nhận dạng ký tự và cấu trúc văn bản. | **Pₒcᵣ ≥ 0.90** | Yêu cầu người dùng chụp lại giấy tờ hoặc thực hiện bước xác minh bổ sung đối với các trường dữ liệu quan trọng. |
| **Độ tương đồng khuôn mặt (Biometric Face Match Similarity)** | So sánh khoảng cách và mức độ tương đồng giữa vector đặc trưng của khuôn mặt trực tiếp và ảnh trên CCCD. | **Pₛᵢₘᵢₗₐᵣᵢₜᵧ ≥ 0.82** | Từ chối phiên đăng ký hiện tại và cập nhật bộ đếm số lần xác thực thất bại. |
| **Điểm Liveness (Liveness Probability Target)** | Phân tích chuyển động vi mô, kết cấu khuôn mặt và các hành động xác thực (chớp mắt, quay đầu, mỉm cười, …). | **Pₗᵢᵥₑₙₑₛₛ ≥ 0.95** | Kết thúc ngay phiên đăng ký để ngăn chặn giả mạo. |
| **Kiểm tra CCCD trùng lặp (Duplicate Identity Identifier Tracking)** | Tra cứu số CCCD trong cơ sở dữ liệu Core Banking. | **Số bản ghi trùng = 0** | Dừng quy trình đăng ký và chuyển người dùng sang chức năng đăng nhập hoặc khôi phục tài khoản. |
| **Kiểm tra danh sách AML/PEP (AML Watchlist Checking)** | Đối chiếu thông tin khách hàng với danh sách chống rửa tiền (AML), người có ảnh hưởng chính trị (PEP) và danh sách trừng phạt. | **Số kết quả khớp = 0** | Dừng quy trình tự động và chuyển hồ sơ sang quy trình kiểm tra thủ công. |
| **Kiểm tra danh sách đen (Blacklist Registry Verification)** | Đối chiếu với cơ sở dữ liệu nội bộ về khách hàng gian lận và danh sách đen. | **Số kết quả khớp = 0** | Từ chối hồ sơ, đồng thời ghi nhận thông tin thiết bị phục vụ điều tra bảo mật. |
| **Kiểm tra cấu trúc giấy tờ (Document Geometry Verification)** | Xác minh bố cục, kích thước, watermark và các yếu tố bảo mật của CCCD. | **Match = True** | Yêu cầu chụp lại giấy tờ và đánh dấu hồ sơ có dấu hiệu nghi ngờ giả mạo. |
| **Kiểm tra độ tuổi (Age Eligibility Matrix Validation)** | So sánh ngày sinh trên CCCD với ngày hiện tại để tính tuổi. | **Tuổi ≥ 18** | Từ chối hồ sơ và hiển thị thông báo không đủ điều kiện theo quy định pháp luật. |
# 12. Đề xuất cải tiến (Improvement Suggestions)

## IS-001. Tích hợp đọc chip NFC trên CCCD

**Mô tả:**

Nâng cấp ứng dụng di động để hỗ trợ đọc trực tiếp chip NFC được tích hợp trên Căn cước công dân thế hệ mới.

**Lợi ích:**

- Trích xuất thông tin chính xác gần như 100%.
- Lấy ảnh chân dung có độ phân giải cao từ chip.
- Loại bỏ hầu hết các lỗi phát sinh từ OCR.
- Rút ngắn thời gian xác thực.

---

## IS-002. Triển khai hệ thống AI phát hiện gian lận nâng cao

**Mô tả:**

Xây dựng hệ thống AI phân tích hành vi người dùng và nhận diện thiết bị (Device Fingerprinting) theo thời gian thực.

**Khả năng phát hiện:**

- Tự động hóa bằng script.
- Bot thao tác trên giao diện.
- Hành vi bất thường của người dùng.
- Thiết bị có dấu hiệu gian lận.

**Lợi ích:**

- Nâng cao khả năng phát hiện gian lận.
- Giảm các cuộc tấn công tự động.
- Tăng độ an toàn của hệ thống eKYC.

---

## IS-003. Kênh Video KYC dự phòng

**Mô tả:**

Tích hợp chức năng gọi video trực tiếp với nhân viên ngân hàng khi khách hàng không vượt qua bước xác thực tự động.

**Lợi ích:**

- Giảm tỷ lệ khách hàng bị từ chối.
- Cho phép xác minh thủ công trong các trường hợp đặc biệt.
- Cải thiện trải nghiệm người dùng.

---

## IS-004. Tích hợp hệ thống chấm điểm tín dụng

**Mô tả:**

Kết nối API với Trung tâm Thông tin Tín dụng (Credit Bureau) trong quá trình mở tài khoản.

**Lợi ích:**

- Đánh giá khả năng tín dụng ngay lập tức.
- Có thể cấp sẵn hạn mức tín dụng.
- Đề xuất các sản phẩm tài chính phù hợp với khách hàng.

---

## IS-005. Cấp thẻ ghi nợ ảo ngay sau khi mở tài khoản

**Mô tả:**

Sau khi tài khoản được tạo thành công, hệ thống tự động phát hành thẻ ghi nợ ảo (Virtual Debit Card).

**Lợi ích:**

- Khách hàng có thể thanh toán trực tuyến ngay.
- Không cần chờ nhận thẻ vật lý.
- Tăng trải nghiệm sử dụng dịch vụ ngân hàng số.

---

# 13. Ma trận tổng kết (Summary Matrix)

Bảng dưới đây tóm tắt các thành phần chính đã được xây dựng trong Tài liệu Đặc tả Yêu cầu Nghiệp vụ (BRD):

| **Nội dung** | **Kết quả** |
|--------------|-------------|
| **Các tác nhân (Actors)** | 05 tác nhân chính trong hệ thống |
| **Luồng nghiệp vụ (Business Flow)** | 10 bước xử lý từ đầu đến cuối |
| **Yêu cầu chức năng (Functional Requirements)** | 20 yêu cầu chức năng |
| **Yêu cầu phi chức năng (Non-Functional Requirements)** | 10 yêu cầu phi chức năng |
| **Quy tắc nghiệp vụ (Business Rules)** | 15 quy tắc nghiệp vụ |
| **User Stories** | 15 User Stories theo chuẩn Scrum |
| **Use Cases** | 10 Use Cases mô tả đầy đủ quy trình nghiệp vụ |
| **Điểm xác thực hệ thống (System Validation Points)** | 08 tiêu chí xác thực và bảo mật chính |

---

## Tổng kết

Tài liệu BRD này mô tả đầy đủ quy trình mở tài khoản ngân hàng trực tuyến thông qua eKYC, bao gồm:

- Các tác nhân tham gia trong hệ thống.
- Luồng nghiệp vụ từ đăng ký đến tạo tài khoản.
- Các yêu cầu chức năng và phi chức năng.
- Quy tắc nghiệp vụ và các trường hợp ngoại lệ.
- User Stories và Use Cases phục vụ phân tích, thiết kế và phát triển hệ thống.
- Các tiêu chí xác thực nhằm đảm bảo tính bảo mật và tuân thủ.
- Đề xuất cải tiến để nâng cao hiệu quả, trải nghiệm người dùng và khả năng mở rộng của hệ thống trong tương lai.