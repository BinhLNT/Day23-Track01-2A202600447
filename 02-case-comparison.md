# 02-case-comparison.md

## B. Case Comparison — nhóm

| Trường                        | Case thành công / tín hiệu tốt                  | Case cảnh báo / thất bại                          |
|-------------------------------|-------------------------------------------------|---------------------------------------------------|
| Case                          | ChatGPT (OpenAI)                                | Chatbot NEO (Vietnam Airlines)                    |
| Workflow có AI                | Trò chuyện, hỗ trợ sáng tạo nội dung, trả lời câu hỏi, coding assistance | Hỗ trợ khách hàng tự động (kiểm tra hành lý, đặt vé, check-in, quy định bay…) |
| Metric chính                  | Daily Active Users (DAU), thời lượng phiên chat trung bình, tỷ lệ chuyển đổi sang gói ChatGPT Plus | Số lượng phiên chat tiếp nhận, tỷ lệ giảm tải cuộc gọi cho tổng đài |
| Metric đó chứng minh được gì? | Người dùng thực sự gắn bó, hình thành thói quen sử dụng hàng ngày và sẵn sàng trả tiền (monetization) | Hệ thống xử lý thành công rất nhiều truy vấn cơ bản, giảm tải đáng kể cho tổng đài |
| Metric đó chưa chứng minh được gì? | Chất lượng và độ chính xác tuyệt đối của câu trả lời (output quality), cũng như mức độ an toàn khi dùng cho dữ liệu nội bộ công ty | Khách hàng đã thực sự giải quyết xong vấn đề hay chỉ thoát chat vì bực tức |
| Thiếu metric nào?             | Hallucination rate, mức độ tuân thủ bảo mật dữ liệu (data compliance) | Tỷ lệ giải quyết dứt điểm (resolution rate), Customer Effort Score (CES), tỷ lệ khách hàng leo thang / nổi giận |
| Bài học cho dashboard nhóm    | Cần đo Engagement + Monetization nhưng phải kết hợp Quality & Trust để tránh rủi ro hallucination và bảo mật | Chỉ đo operational efficiency (cost reduction) mà không đo customer experience thì dễ tạo cảm giác “thành công” giả tạo |

**Câu chốt:**  
**Case thành công (ChatGPT)** dạy chúng tôi rằng: đo DAU, thời lượng phiên chat và tỷ lệ chuyển đổi sang gói trả phí giúp chứng minh người dùng thực sự gắn bó và sẵn sàng trả tiền.  
**Case cảnh báo (Chatbot NEO)** dạy chúng tôi rằng: chỉ đo số lượng phiên chat và tỷ lệ giảm tải tổng đài chưa đủ — phải đo cả resolution rate và Customer Effort Score để biết khách hàng có thực sự hài lòng không.  

**Vì vậy dashboard của IntervAI phải:** đo đầy đủ Metrics Ladder (Activation → Engagement → Productivity → Quality → Trust → Value), đặc biệt nhấn mạnh Quality (hallucination rate / self-score cải thiện) và Trust (% feedback được accept mà không override), không chỉ dừng ở usage hay cost-saving.