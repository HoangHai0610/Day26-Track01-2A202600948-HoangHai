# Market Positioning Memo

## AgentCare.vn có fundable trong bối cảnh gọi vốn hiện tại không?

AgentCare.vn có thể fundable ở mức pre-seed/seed nhỏ, nhưng chưa fundable nếu chỉ pitch là "chatbot dùng AI cho shop online". Bối cảnh gọi vốn hiện tại chặt hơn: theo dữ liệu trong bài chia sẻ, Vietnam VC deal value và deal count đã giảm liên tục, còn khoảng 30% vào cuối 2025 so với đỉnh 2021; check size trung bình cũng co lại đáng kể trong giai đoạn 2023-2025. Điều này khiến nhà đầu tư khó chấp nhận các câu chuyện "AI sẽ tăng trưởng nhanh" nếu thiếu retention, unit economics và cash plan.

Điểm thuận lợi là category vẫn có tailwind. Bài chia sẻ ghi nhận AI agent funding tăng mạnh, với 162 deals và US$3.8B tới 2024, đồng thời YC Request for Startups nhấn mạnh AI-Native Service Companies và Software for Agents. AgentCare nằm đúng vùng AI agents + B2B workflow, và còn gắn với commerce, một sector có nhiều deal trong heatmap. Tuy vậy, thị trường đang phân biệt rất gắt giữa "AI demo" và "AI workflow có người trả tiền".

## Positioning nên dùng khi gọi vốn

Positioning hợp lý: `AI sales/support operator for Vietnam social-commerce SMEs`, không phải chatbot. Sản phẩm phải chứng minh nó làm được 3 việc mà merchant chịu trả tiền:

- giảm thời gian phản hồi khách trên Zalo/Facebook/TikTok Shop;
- tăng tỷ lệ trả lời đúng, tư vấn đúng sản phẩm và tạo đơn;
- tự học từ catalog, câu hỏi khách hàng và handoff của nhân viên để cải thiện workflow.

Moat ban đầu không nên claim là model tốt hơn OpenAI/Google. Moat nên là local workflow: tích hợp kênh bán hàng Việt Nam, dữ liệu hội thoại tiếng Việt theo ngành hàng, template xử lý đơn/đổi trả/COD, và feedback loop từ nhân viên thật. Nếu không có lớp dữ liệu và workflow này, AgentCare dễ rơi vào lỗi "Unclear differentiation".

## Unit economics sơ bộ

Đây là estimate cho giai đoạn MVP, chưa phải số tài chính thật.

| Chỉ số | Estimate / giả định |
| --- | --- |
| Giá bán trung bình | US$60/merchant/tháng, gồm 2,000 AI conversations/tháng |
| Revenue trên 1 khách hàng | US$60/tháng |
| Model + voice/chat inference cost | US$12/tháng/merchant |
| Hosting, logging, integrations | US$5/tháng/merchant |
| Customer support/onboarding phân bổ | US$8/tháng/merchant |
| Payment/ops/misc | US$3/tháng/merchant |
| Tổng cost phục vụ 1 khách hàng | US$28/tháng |
| Contribution margin | US$32/tháng/merchant |
| Contribution margin % | 53% |

Công thức theo lab: `Revenue trên 1 khách hàng - cost phục vụ 1 khách hàng = contribution margin`. Với giả định hiện tại: `US$60 - US$28 = US$32`. Để đủ hấp dẫn cho VC, milestone cần đẩy gross margin lên 65-75% bằng caching, routing model rẻ hơn, template hóa setup và giảm support thủ công.

## Cash needs

Round hợp lý: pre-seed US$250K cho 12 tháng runway.

| Khoản dùng tiền | Estimate |
| --- | --- |
| 3 founder/core team allowance | US$96K |
| Cloud, model inference, observability | US$30K |
| Product integrations và data/security work | US$35K |
| Sales pilot, merchant onboarding, customer success | US$45K |
| Legal, accounting, company setup | US$14K |
| Buffer | US$30K |
| Tổng | US$250K |

Mục tiêu của round này không phải scale lớn ngay. Mục tiêu là chứng minh merchant sẵn sàng trả tiền, sản phẩm giữ được khách sau onboarding, và gross margin không bị inference cost ăn hết.

## KPI cần đạt trước vòng kế tiếp

Trước khi gọi seed/seed-extension, AgentCare cần có bằng chứng rõ:

- 50 paying merchants, trong đó ít nhất 20 merchant dùng hàng tuần sau 8 tuần.
- MRR tối thiểu US$3,000-5,000 với tăng trưởng 15-20% month-over-month trong 3 tháng.
- Gross margin đạt ít nhất 60%, roadmap rõ để lên 70%.
- D60 logo retention trên 70%.
- AI resolution rate trên 60% cho FAQ/order-status/product-advice, có human handoff khi confidence thấp.
- CAC payback dưới 4 tháng cho kênh founder-led sales hoặc partnership với agency/SME software.
- Ít nhất 100,000 customer conversations/tháng để chứng minh data flywheel.

## Kết luận fundability

AgentCare fundable nếu pitch là workflow automation có số liệu, không phải "chúng tôi dùng AI". Trong thị trường VC Việt Nam đang co lại, round nên nhỏ, milestone rõ, investor nên là pre-seed/seed operator hoặc accelerator VC như Iterative/Accelerating Asia trước khi gặp các quỹ Series A. Bằng chứng cần ưu tiên là retention, contribution margin và merchant ROI: nếu một shop trả US$60/tháng nhưng tiết kiệm được 20-30 giờ support hoặc tăng thêm vài đơn hàng mỗi tháng, câu chuyện fundability sẽ cụ thể và provable hơn nhiều.

