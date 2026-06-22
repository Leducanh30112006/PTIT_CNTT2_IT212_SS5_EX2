# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

---

### 1. Nội dung Prompt sau khi tối ưu (Tích hợp 3 kỹ thuật nâng cao)

> **Role:** Hãy đóng vai trò là một Chuyên gia Kiến trúc phần mềm (Software Architect) và Chuyên gia tối ưu hóa hệ thống phân tán cấp cao.
> **Context:** Tôi đang thiết kế hệ thống gửi thông báo (Notification Service) qua Email và SMS phục vụ chiến dịch khuyến mãi cho **1 triệu người dùng**. Nếu xử lý đồng bộ, hệ thống chắc chắn bị nghẽn mạch (API Timeout). Tôi cần một giải pháp xử lý bất đồng bộ (Asynchronous Processing) bằng Java Spring Boot nhưng cần đánh giá kỹ lưỡng về mặt kiến trúc trước khi viết code.
>
> **Goal & Quy trình thực hiện (Multiple Options & Trade-offs):**
> Đừng vội viết code ngay. Hãy đề xuất ít nhất **3 phương án kiến trúc bất đồng bộ** khác nhau có thể áp dụng cho bài toán này (ví dụ: dùng `@Async` nội bộ, dùng Message Queue như RabbitMQ/Kafka, hoặc công nghệ khác). Với mỗi phương án, hãy lập một **Bảng so sánh Trade-offs** chi tiết chỉ rõ các tiêu chí: Ưu điểm, Nhược điểm, Độ phức tạp triển khai, và Khả năng đảm bảo không mất tin nhắn (Message Reliability).
>
> **Constraint (Phân tích giả định - What-if Scenario):**
> Hãy phân tích thêm một kịch bản giả định: *"Nếu tại thời điểm giờ vàng (Peak Traffic), hệ thống nhà mạng SMS hoặc Mail Server của bên thứ ba bị sập đột ngột trong 30 phút, điều gì sẽ xảy ra với từng phương án?"*. Từ đó, hãy chỉ ra phương án nào có khả năng chịu lỗi (Fault Tolerance) tốt nhất và cung cấp cấu hình hoặc đoạn code khung minh họa cho giải pháp tối ưu đó.
>
> **Format:** Trình bày kết quả dưới dạng văn bản cấu trúc Markdown sạch, sử dụng bảng so sánh trực quan và khối code Java Spring Boot có chú thích tiếng Việt.

---

### 2. Phản hồi hệ thống từ AI (Phân tích kiến trúc & Giải pháp)

Chào bạn, với tư cách là một Kiến trúc sư phần mềm, tôi xin gửi báo cáo phân tích kiến trúc cho hệ thống gửi thông báo 1 triệu người dùng của SmartCheck:

#### Phần 1: Đề xuất 3 phương án kiến trúc & Bảng so sánh Trade-offs

Để giải quyết bài toán xử lý bất đồng bộ cho 1 triệu notifications, chúng ta có 3 mô hình kiến trúc từ cấp độ ứng dụng đến cấp độ hệ thống phân tán như sau:

| Tiêu chí so sánh | Phương án 1: Spring `@Async` + ThreadPool | Phương án 2: RabbitMQ (Message Broker) | Phương án 3: Apache Kafka (Event Streaming) |
| :--- | :--- | :--- | :--- |
| **Bản chất kiến trúc** | Xử lý bất đồng bộ bằng luồng (Thread) nội bộ trong bộ nhớ RAM của JVM. | Sử dụng hàng đợi tin nhắn tập trung theo mô hình AMQP (Push-based). | Nền tảng luồng sự kiện phân tán, lưu trữ log trên ổ đĩa (Pull-based). |
| **Ưu điểm** | - Cực kỳ đơn giản, không cần cài đặt thêm hạ tầng mạng bên ngoài.<br>- Triển khai nhanh bằng annotation có sẵn của Spring. | - Định tuyến tin nhắn linh hoạt (Routing Key).<br>- Hỗ trợ cơ chế xác nhận (ACK/NACK) và hàng đợi lỗi (DLQ) mạnh mẽ. | - Khả năng chịu tải siêu cao (hàng triệu msg/giây).<br>- Khả năng lưu trữ lại tin nhắn và mở rộng ngang (Scaling) cực tốt. |
| **Nhược điểm** | - Tiêu tốn RAM của Server chứa ứng dụng.<br>- Nếu Server sập hoặc Restart, toàn bộ tin nhắn đang đợi trong RAM sẽ bị **mất sạch**. | - Tốn chi phí vận hành, quản lý một cụm (Cluster) RabbitMQ riêng biệt. | - Cấu hình hệ thống phức tạp nhất.<br>- Đòi hỏi kiến trúc ứng dụng phải thiết kế theo Event-Driven. |
| **Độ phức tạp** | Rất thấp (Low) | Trung bình (Medium) | Cao (High) |
| **Độ tin cậy dữ liệu** | Kém (Không đảm bảo lưu trữ khi crash) | Rất cao (Có tính năng Persistent Messages) | Tuyệt đối (Lưu trữ log bền vững trên đĩa cứng) |

---

#### Phần 2: Phân tích kịch bản giả định (What-if Scenario) - Đối tác sập 30 phút
Nếu Mail/SMS Server bên thứ ba sập đột ngột trong 30 phút giữa giờ vàng phát tải 1 triệu tin, hệ quả của từng phương án sẽ như sau:
* **Với Phương án 1 (`@Async`):** Thảm họa xảy ra. Do hàng đợi nằm trong RAM (In-Memory Queue), số lượng Thread chờ phản hồi từ đối tác tăng vọt làm cạn kiệt tài nguyên Server (OOM - Out of Memory) dẫn đến sập ứng dụng, mất hoàn toàn dữ liệu của những người dùng chưa được gửi.
* **Với Phương án 2 (RabbitMQ):** RabbitMQ sẽ giữ lại toàn bộ tin nhắn trong Queue. Do ứng dụng Consumer gọi sang đối tác bị lỗi, ta có thể cấu hình để Consumer trả về `NACK` hoặc đẩy tin nhắn vào **Dead Letter Queue (DLQ)** để tự động kích hoạt cơ chế thử lại (Retry Mechanism) sau khi đối tác phục hồi. **Không một tin nhắn nào bị mất.**
* **Với Phương án 3 (Apache Kafka):** Tương tự RabbitMQ nhưng tối ưu hơn ở chỗ Consumer chỉ cần ngừng commit offset hoặc tạm dừng (pause) luồng đọc tin nhắn. Khi đối tác sống lại, Kafka Consumer sẽ tiếp tục kéo (Pull) dữ liệu từ vị trí cũ để xử lý tiếp mà không gây áp lực lên hệ thống.

**=> Kết luận:** **Phương án 2 (RabbitMQ)** là giải pháp cân bằng nhất cho bài toán Notification 1 triệu user: đảm bảo an toàn dữ liệu, chống mất mát khi đối tác sập, và có độ phức tạp vận hành vừa phải hơn Kafka.

---

#### Phần 3: Cấu hình minh họa giải pháp tối ưu với RabbitMQ & Retry Mechanism

Dưới đây là cấu hình Spring Boot 3.x kết hợp RabbitMQ thiết lập hàng đợi bền vững (`durable`) và cơ chế tự động thử lại (Retry) khi nhà mạng SMS/Mail bị lỗi:

```yaml
# file: application.yml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
    listener:
      simple:
        retry:
          enabled: true # 🛡️ Kích hoạt cơ chế tự động thử lại khi Consumer gặp lỗi (nhà mạng sập)
          initial-interval: 5000ms # Thời gian chờ đầu tiên trước khi thử lại (5 giây)
          max-attempts: 5 # Số lần thử lại tối đa trước khi bỏ cuộc
          multiplier: 2.0 # Hệ số nhân thời gian (5s -> 10s -> 20s -> 40s)
