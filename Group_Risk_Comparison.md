# Báo cáo Nhóm - So sánh Profile Rủi ro giữa các Ngành (Group Risk Profile Comparison)

Báo cáo này tổng hợp kết quả phân tích, so sánh rủi ro giữa 6 ngành kinh tế - xã hội tiêu biểu khi tích hợp công nghệ trí tuệ nhân tạo (AI).

---

## 1. Bảng So sánh Risk Profile giữa 6 Ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. HR / Tuyển dụng** | Opportunity loss (Mất cơ hội việc làm), Dignity loss (Thiếu tôn trọng danh dự) | Bias fairness (Thiên vị chủng tộc, giới tính, độ tuổi) | Model & Grounding | **High** | AI lọc hồ sơ tự động dựa trên dữ liệu lịch sử vốn đã thiên vị, dẫn đến loại bỏ các ứng viên tiềm năng một cách bất công trên diện rộng. |
| **2. Giáo dục / AI Tutor** | Opportunity loss (Bất công học thuật, trượt môn), Privacy loss (Lộ thông tin học sinh) | Bias fairness, Hallucination (Ảo giác dạy sai kiến thức) | Model & UX | **High** | Tác động sâu sắc đến quỹ đạo học tập lâu dài của học sinh; các quyết định kỷ luật dựa trên AI detector và proctoring thường thiếu công bằng và dễ bị thiên vị chủng tộc/ngôn ngữ. |
| **3. Y tế / Symptom Checker** | Injury (Tổn thương thể chất, tử vong), Delayed intervention (Chậm trễ điều trị) | Harmful advice (Khuyên hại), Hallucination (Chẩn đoán sai) | Grounding & Model | **Critical** | Liên quan trực tiếp đến tính mạng con người. Sai số của mô hình khi đưa ra chẩn đoán hoặc lời khuyên sai có thể dẫn tới tử vong nếu bệnh nhân tự ý làm theo hoặc trì hoãn đến bệnh viện. |
| **4. Mobility / Autonomous Driving** | Injury (Tai nạn giao thông, tử vong), Physical safety (Mất an toàn vật lý) | Escalation failure (Lỗi bàn giao vô lăng), Model failure | Model & Safety | **Critical** | Hệ thống tự hành đưa ra các quyết định phanh, đánh lái trong mili-giây ở môi trường thực tế phức tạp. Bất kỳ lỗi phần mềm hoặc cảm biến nào đều gây tai nạn nghiêm trọng ngay lập tức. |
| **5. Media / News Assistant** | Misinformation (Sai lệch thông tin), Dignity loss (Hủy hoại uy tín công chúng) | Hallucination, Sycophancy (Nịnh nọt, đồng tình bừa bãi), Misuse | Model & Grounding | **Critical / High** | Blast radius (bán kính ảnh hưởng) cực kỳ rộng lớn. Lan truyền tin giả, thao túng dư luận, can thiệp bầu cử ở quy mô quốc gia làm suy giảm lòng tin xã hội. |
| **6. Content Creator** | Copyright loss (Xâm phạm bản quyền), Misinformation (Giả mạo hình ảnh/deepfake) | Misuse (Lạm dụng tạo tin giả), Jailbreak, Hallucination | Model & Safety | **Medium to High** | AI tạo ảnh/video giả mạo làm tổn hại uy tín cá nhân và sở hữu trí tuệ, tuy nhiên tác động trực tiếp đến thể chất và cơ hội sống còn thấp hơn các ngành khác. |

---

## 2. Thảo luận Nhóm & Kết luận

### 1. Ngành nào có Severity (Mức độ nghiêm trọng) tiềm năng cao nhất?
*   **Trả lời:** **Y tế / Symptom Checker** và **Mobility / Autonomous Driving** có Severity cao nhất ở mức **Critical**.
*   **Lý do:** Đây là hai ngành duy nhất mà một lỗi sai kỹ thuật hoặc ảo giác của AI có thể ngay lập tức dẫn đến tổn hại thể chất nghiêm trọng hoặc tử vong cho người dùng (bệnh nhân, tài xế, người đi đường).

### 2. Ngành nào có Scale (Quy mô) tiềm năng lớn nhất?
*   **Trả lời:** **Media / News / Political Assistant** và **Content Creator**.
*   **Lý do:** Nội dung tin tức và phương tiện truyền thông do AI tạo ra có khả năng tiếp cận và lan truyền tới hàng triệu người dùng chỉ trong vài giây qua mạng xã hội. Blast radius của nó là ở quy mô quốc gia hoặc toàn cầu, có thể định hình nhận thức cộng đồng hoặc thao túng các sự kiện chính trị lớn.

### 3. Ngành nào có Probability (Khả năng xảy ra) hoặc Frequency (Tần suất) cao nhất?
*   **Trả lời:** **Content Creator** và **Giáo dục / AI Tutor**.
*   **Lý do:** AI trong hai ngành này được người dùng cuối (học sinh, nhà sáng tạo nội dung) sử dụng hàng ngày, hàng giờ. Do đó, các lỗi nhỏ như AI tutor giảng sai kiến thức, dịch sai từ hoặc AI tạo ảnh vi phạm bản quyền xảy ra liên tục với tần suất rất cao, mặc dù hậu quả tức thời của mỗi lần lỗi là thấp (Low/Medium Severity).

### 4. Ngành nào xử lý dữ liệu nhạy cảm rõ nhất?
*   **Trả lời:** **Y tế / Symptom Checker**, **Giáo dục / AI Tutor** và **HR / Tuyển dụng**.
*   **Lý do:** 
    *   Y tế xử lý dữ liệu bệnh án sinh học (HIPAA).
    *   Giáo dục xử lý dữ liệu cá nhân, sinh trắc học và hành vi của trẻ vị thành niên.
    *   HR xử lý thông tin cá nhân chi tiết của người lao động (thu nhập, thông tin định danh, lịch sử công việc).

### 5. Ngành nào cần Human-in-the-loop (Kiểm soát bởi con người) rõ nhất?
*   **Trả lời:** **Y tế**, **HR / Tuyển dụng** và **Giáo dục**.
*   **Lý do:** AI trong các ngành này chỉ nên đóng vai trò là "công cụ hỗ trợ đề xuất" (copilot). Các quyết định cuối cùng mang tính pháp lý và ảnh hưởng trực tiếp đến con người (bác sĩ chốt phác đồ điều trị, nhà tuyển dụng phỏng vấn trực tiếp, giáo viên duyệt điểm thi) bắt buộc phải do con người phê duyệt để tránh các lỗi thiên vị hệ thống của mô hình.

### 6. Ngành nào cần Bar "được ship" (Tiêu chuẩn an toàn xuất bản) cao nhất?
*   **Trả lời:** **Mobility / Autonomous Driving** và **Y tế**.
*   **Lý do:** Trước khi một chiếc xe tự hành được đưa ra đường hoặc một mô hình chẩn đoán y tế tự động được cấp phép sử dụng rộng rãi, chúng cần vượt qua các kiểm thử an toàn cực kỳ khắt khe (độ tin cậy > 99.999% hoặc fail-safe tuyệt đối). Sai lầm của các ngành này không thể sửa đổi hay đền bù bằng tiền.
