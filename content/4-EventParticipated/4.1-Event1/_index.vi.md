---
title: "Event 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Buổi chia sẻ về Amazon Bedrock cùng các mentor FCAJ”

## Mục Đích Của Sự Kiện

- Giới thiệu Amazon Bedrock và cách xây dựng ứng dụng AI tạo sinh trên AWS.
- Hướng dẫn chọn và gọi foundation model an toàn, kiểm soát được chi phí.
- Giải thích RAG (retrieval-augmented generation) với Knowledge Bases, Guardrails và agent.
- Tạo cơ hội để các nhóm thực tập trình bày kiến trúc dự án và nhận góp ý.

## Thông tin sự kiện

| Hạng mục | Chi tiết |
| -------- | -------- |
| Sự kiện | Buổi chia sẻ kiến thức Amazon Bedrock|
| Thời gian | 14/11/2026 | 
| Địa điểm | Văn phòng AWS Việt Nam, Thành phố Hồ Chí Minh |
| Người chia sẻ | Các mentor FCAJ |
| Người tham dự | Thực tập sinh FCAJ |
| Vai trò của em | 	Người tham dự |

## Nội Dung Nổi Bật

### 1. Amazon Bedrock là gì

- Dịch vụ managed, serverless: một API để dùng nhiều foundation model của Amazon (Amazon Nova) và các nhà cung cấp khác (Anthropic, Meta, Mistral AI, Cohere…).
- Trả tiền theo token (on-demand), hoặc dùng batch inference và provisioned throughput cho khối lượng lớn, ổn định.
- Prompt và kết quả không được dùng để huấn luyện model và không chia sẻ cho nhà cung cấp model.

### 2. Chọn model

- So sánh chất lượng, độ trễ, giá mỗi 1 triệu token vào/ra, cửa sổ ngữ cảnh, loại đầu vào (văn bản, ảnh, tài liệu) và khả năng tool use.
- Đọc model card để biết Region và kiểu inference: một số model chỉ có qua cross-Region inference profile (ví dụ profile APAC), chuyển request giữa các Region trong cùng khu vực địa lý.
- Xin quyền model và kiểm tra quota ngay từ đầu dự án, không để đến cuối.

### 3. Gọi model bằng Converse API

- Một định dạng request cho mọi model: system prompt, messages, tham số suy luận (temperature, số token tối đa) và tool.
- Tool use cho phép model trả JSON mà chương trình kiểm tra được, thay vì văn bản tự do.
- Prompt caching dùng lại phần ngữ cảnh dài, lặp lại (system prompt, tài liệu) để giảm chi phí và độ trễ.
- Streaming (ConverseStream) phù hợp giao diện dạng chat.

### 4. Agent

- Amazon Bedrock Agents và Amazon Bedrock AgentCore để chạy agent trên AWS; các framework mã nguồn mở như Strands Agents để viết agent bằng code.
- Đánh đổi: agent tự trị linh hoạt hơn, còn luồng xử lý cố định (ví dụ AWS Step Functions) dễ kiểm thử, kiểm toán và kiểm soát chi phí hơn.

### 5. Các nhóm trình bày kiến trúc

- Các nhóm thực tập trình bày kiến trúc AWS của dự án. Nhiều thiết kế chạy agent viết bằng Strands Agents trên Amazon ECS với Fargate trong subnet private, image lưu ở Amazon ECR, phía trước là Application Load Balancer, kèm công cụ theo dõi như Langfuse.
- Sau mỗi phần trình bày là hỏi đáp về luồng dữ liệu, bảo mật và chi phí của thiết kế, giúp em thấy người chấm quan tâm điều gì ở một sơ đồ kiến trúc.

## Những Gì Học Được
- Hiểu được cách Amazon Bedrock hỗ trợ xây dựng ứng dụng Generative AI thông qua các foundation model mà không cần quản lý cơ sở hạ tầng.
- Biết cách lựa chọn model phù hợp với yêu cầu dự án dựa trên chất lượng, chi phí, độ trễ, khả năng xử lý dữ liệu và hỗ trợ tool use.
- Hiểu được cách sử dụng Converse API, Prompt Caching và Streaming để tối ưu hiệu suất, chi phí và trải nghiệm người dùng.
- Nắm được vai trò của Amazon Bedrock Agents, Amazon Bedrock AgentCore và Strands Agents trong việc xây dựng và triển khai AI Agent trên AWS.
- Hiểu được sự khác biệt giữa AI Agent tự trị và quy trình xử lý cố định, từ đó lựa chọn giải pháp phù hợp với yêu cầu nghiệp vụ.
- Học hỏi cách thiết kế kiến trúc AWS thông qua các phần trình bày thực tế, đặc biệt là việc kết hợp Amazon ECS, AWS Fargate, Amazon ECR và Application Load Balancer.
- Nâng cao khả năng phân tích, đánh giá và trình bày sơ đồ kiến trúc hệ thống dựa trên các yếu tố bảo mật, hiệu suất, khả năng mở rộng và tối ưu chi phí.
- Tích lũy thêm kiến thức và kinh nghiệm thực tế để áp dụng vào quá trình phát triển các ứng dụng AI trên nền tảng AWS trong tương lai.


## Ứng Dụng Vào Công Việc

- Áp dụng Amazon Bedrock để phát triển các ứng dụng Generative AI như chatbot, trợ lý ảo và hệ thống hỗ trợ xử lý thông tin tự động.
- Lựa chọn foundation model phù hợp với yêu cầu của dự án nhằm cân bằng giữa chất lượng, hiệu suất và chi phí vận hành.
- Sử dụng Converse API, Prompt Caching và Streaming để tối ưu quá trình tích hợp AI vào ứng dụng.
- Áp dụng Amazon Bedrock AgentCore và Strands Agents để xây dựng AI Agent hỗ trợ tự động hóa các quy trình nghiệp vụ.
- Vận dụng kiến thức về Amazon ECS, AWS Fargate, Amazon ECR và Application Load Balancer để thiết kế và triển khai ứng dụng trên AWS.
- Chú trọng các yếu tố bảo mật, khả năng mở rộng, giám sát hệ thống và tối ưu chi phí trong quá trình phát triển phần mềm.
- Áp dụng kinh nghiệm từ các phần trình bày và hỏi đáp để cải thiện kỹ năng thiết kế, phân tích và trình bày kiến trúc hệ thống trong các dự án thực tế.

## Trải nghiệm trong event

Thông qua những chia sẻ của các mentor, em hiểu rõ hơn về cách sử dụng Amazon Bedrock để xây dựng các ứng dụng Generative AI. Những ví dụ thực tế giúp em nắm bắt được cách lựa chọn foundation model, tối ưu chi phí và triển khai AI Agent phù hợp với từng yêu cầu nghiệp vụ.

### Tham khảo kiến trúc của các nhóm khác

Các phần trình bày kiến trúc của những nhóm thực tập giúp em tiếp cận nhiều phương pháp thiết kế và triển khai hệ thống trên AWS. Em có cơ hội tìm hiểu cách kết hợp Strands Agents, Amazon ECS, AWS Fargate, Amazon ECR và Application Load Balancer để xây dựng hệ thống có khả năng mở rộng và đảm bảo bảo mật

### Giao lưu và trao đổi kiến thức

Sự kiện tạo cơ hội để em gặp gỡ các mentor và những thành viên khác trong chương trình thực tập. Thông qua các hoạt động trao đổi và hỏi đáp, em có thể học hỏi thêm kinh nghiệm, mở rộng kiến thức chuyên môn và cải thiện kỹ năng giao tiếp, làm việc nhóm.

### Bài học rút ra

- Kiểm tra quyền truy cập model, Region và quota trước khi triển khai ứng dụng AI.
- Lựa chọn công nghệ phù hợp với yêu cầu thực tế thay vì chỉ tập trung vào các công nghệ mới.
- Cân bằng giữa hiệu suất, bảo mật, khả năng mở rộng và chi phí khi thiết kế kiến trúc hệ thống.
- Hiểu rõ sự khác biệt giữa AI Agent tự trị và workflow cố định để lựa chọn phương án triển khai phù hợp.
- Chuẩn bị kỹ lưỡng khi trình bày kiến trúc, đặc biệt là luồng dữ liệu, cơ chế bảo mật và phương án xử lý sự cố.
- Chủ động học hỏi, tiếp nhận phản hồi và vận dụng kiến thức vào các dự án thực tế.


### Một số hình ảnh khi tham gia sự kiện

![Hình ảnh sự kiện 1](/images/event1/hinh0.jpg)

![Hình ảnh sự kiện 1](/images/event1/hinh1.jpg)

![Hình ảnh sự kiện 2](/images/event1/hinh2.jpg)

![Hình ảnh sự kiện 3](/images/event1/hinh3.jpg)

![Hình ảnh sự kiện 4](/images/event1/hinh4.jpg)

![Hình ảnh sự kiện 5](/images/event1/hinh5.jpg)

![Hình ảnh sự kiện 6](/images/event1/hinh6.jpg)
> Tổng thể, sự kiện không chỉ cung cấp kiến thức kỹ thuật mà còn giúp tôi thay đổi cách tư duy về thiết kế ứng dụng, hiện đại hóa hệ thống và phối hợp hiệu quả hơn giữa các team.
