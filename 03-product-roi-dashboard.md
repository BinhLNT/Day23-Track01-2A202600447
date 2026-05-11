# 03-product-roi-dashboard.md

**DASHBOARD HÀNH ĐỘNG CHO ÁP DỤNG AI v2**  
**Sản phẩm:** IntervAI – AI Coach phỏng vấn cá nhân hóa theo JD  
**Nhóm:** 02 
**Ngày:** 11/05/2026

### Part A — Adoption Context (Thách thức & Phạm vi)

**Thách thức áp dụng AI:**  
HR Recruiter và ứng viên biết IntervAI mạnh nhưng chỉ dùng 1-2 lần rồi bỏ (pilot 80 users, usage thấp).

**Sản phẩm / công cụ AI:** IntervAI (GPT-4o chính + Claude 3.5 fallback)

**Người dùng chính:** HR Recruiter / Hiring Manager (3-5 buổi/tuần) và Ứng viên / sinh viên (2-4 buổi trước phỏng vấn)

**2-4 Quy trình chính:**

| # | Tên quy trình                          | Vai trò AI                          | Điểm người kiểm tra          | Khi AI sai thì xử lý thế nào? |
|---|----------------------------------------|-------------------------------------|------------------------------|-------------------------------|
| 1 | Phân tích JD → Tạo bộ câu hỏi          | Generate questions từ JD            | HR review & chỉnh sửa        | Fallback manual hoặc regenerate |
| 2 | Luyện tập mock interview + feedback    | Real-time feedback + scoring        | Ứng viên + HR review         | Human-in-the-loop + confidence score |
| 3 | Review & cải thiện câu trả lời         | Gợi ý cải thiện                    | HR / Ứng viên tự review      | Override + log chỉnh sửa      |
| 4 | Báo cáo hiệu quả tuyển dụng            | Tóm tắt time saved & offer rate     | HR Lead                      | Cross-check với ATS data      |

**Barrier ADKAR chính:** Desire (sợ AI sai, mất uy tín) + Ability (chưa integrate vào workflow tuyển dụng).

### Part B — ROI Dashboard (sau red-team)

**Toàn sản phẩm**

| Layer              | Metric                                      | Baseline | Target 90 ngày | Data source          | Owner     | Red-team risk                  | Fix ở v2                     |
|--------------------|---------------------------------------------|----------|----------------|----------------------|-----------|--------------------------------|------------------------------|
| Activation         | % users hoàn thành session đầu tiên         | 45%     | 75%           | Session log          | PM        | Chỉ đo usage                   | Thêm Quality layer           |
| Retention / Value  | % users quay lại ≥3 buổi/tháng              | 32%     | 70%           | User log + survey    | PM        | Không đo value                 | Thêm Value (offer rate)      |
| Trust / Quality    | % HR accept output không rework             | 68%     | 90%           | QA sample + CSAT     | HR Lead   | Trust thấp                     | Thêm confidence score        |

**Workflow 2 — Mock Interview (ví dụ, các workflow khác tương tự)**

| Layer        | Metric                                      | Baseline | Target 90 ngày | Data source       | Owner     | Red-team risk                  | Fix ở v2                     |
|--------------|---------------------------------------------|----------|----------------|-------------------|-----------|--------------------------------|------------------------------|
| Activation   | Hoàn thành full mock session                | 45%     | 75%           | Session log       | PM        | -                              | -                            |
| Engagement   | Quay lại ≥2 buổi/workflow                   | 32%     | 70%           | Behavior log      | PM        | -                              | -                            |
| Productivity | Thời gian chuẩn bị phỏng vấn giảm           | -12h    | -20h          | Pre/post survey   | HR Lead   | -                              | -                            |
| Quality      | Điểm self-score cải thiện                   | +68%    | +85%          | Score tracking    | HR Lead   | AI sai                         | Human-in-the-loop            |
| Trust        | % accept feedback không override            | 68%     | 90%           | Feedback log      | HR Lead   | Trust thấp                     | Confidence score             |
| Value        | Offer rate tăng                             | +25%    | +40%          | ATS data          | Talent Lead | Không đo value               | Thêm offer rate              |

### Part C — Dashboard Mock (6 ô)
┌──────────────────────┐ ┌──────────────────────┐
│ PRODUCT HEALTH       │ │ WORKFLOW 2 (Mock)    │
│ Activation: 45%→75%  │ │ Productivity: -12h   │
│ Status: AMBER        │ │ Trust: 68%→90%       │
│ Action: Add human review │ │ Action: Confidence score │
└──────────────────────┘ └──────────────────────┘
┌──────────────────────┐ ┌──────────────────────┐
│ QUALITY / TRUST      │ │ VALUE                │
│ Accept rate: 68%→90% │ │ Offer rate: +25%→40% │
│ Status: AMBER        │ │ Status: GREEN        │
│ Action: QA sample    │ │ Action: ATS integration │
└──────────────────────┘ └──────────────────────┘
┌──────────────────────┐ ┌──────────────────────┐
│ DECISION             │ │
│ Continue             │ │
│ Strongest metric: Offer rate +25% │
│ Before scale: Pilot 5 teams      │
└──────────────────────┘

### Part D — Decision Memo

1. Nhóm khuyến nghị: **Tiếp tục (Continue)** và scale IntervAI vào quy trình tuyển dụng chính thức.  
2. Chỉ số mạnh nhất: Offer rate tăng +25% (chứng minh value thật).  
3. Chỉ số đã sửa sau red-team: V1 chỉ có usage → V2 thêm Productivity + Quality + Trust + Value.  
4. Trước khi scale, nhóm phải:  
   1. Hoàn thiện Human-in-the-loop + confidence score (PM – 30 ngày)  
   2. Pilot 5 đội HR (HR Lead – 60 ngày)  
   3. Xây dashboard live + tích hợp ATS (PM – 90 ngày)

**Red-team & Sửa v2:** Đã áp dụng 2 thay đổi rõ ràng (thêm Trust/Quality layer + Human-in-the-loop).