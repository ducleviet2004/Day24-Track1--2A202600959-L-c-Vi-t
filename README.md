# Báo cáo Đánh giá Rủi ro AI trong Giáo dục (Education / AI Tutor)

**Học viên:** Lê Việt Đức (Mã HV: 2A202600959)
**Repository:** Day24-Track1--2A202600959-L-c-Vi-t

---

## 1. Industry Risk Snapshot (Bảng đánh giá sơ bộ ngành)

| Câu hỏi | Đánh giá (Low/Medium/High/Critical) | Vì sao? |
| :--- | :--- | :--- |
| **1. Nếu AI sai, có thể gây hại thể chất không?** | **Low** | AI tutor và phần mềm quản lý giáo dục chủ yếu xử lý thông tin học thuật, hướng dẫn giải bài tập và giám sát thi cử. Hệ thống không trực tiếp kiểm soát bất kỳ cơ cấu chấp hành vật lý nào (như xe tự hành) hoặc quyết định điều trị y tế trực tiếp, do đó xác suất gây hại thể chất trực tiếp gần như bằng không. |
| **2. AI có ảnh hưởng đến quyết định hệ trọng không?** | **High** | Các công cụ phát hiện AI (như Turnitin) và phần mềm giám sát thi (như Proctorio) trực tiếp quyết định điểm số, hồ sơ học tập và tính trung thực của học sinh. Việc AI đưa ra kết luận sai lệch có thể dẫn tới việc học sinh bị đình chỉ học, hủy kết quả thi, mất học bổng hoặc bị trục xuất đối với du học sinh. |
| **3. Hệ thống có động tới dữ liệu nhạy cảm không?** | **Critical** | Lĩnh vực giáo dục thu thập dữ liệu cực kỳ nhạy cảm của học sinh (nhiều học sinh là trẻ vị thành niên) bao gồm: hồ sơ học tập, thông tin gia đình, sinh trắc học khuôn mặt và giọng nói (qua camera giám sát trực tuyến), và hành vi tương tác thời gian thực. Bất kỳ sự rò rỉ dữ liệu hoặc phá sản của bên thứ ba quản lý hệ thống đều gây rủi ro bảo mật nghiêm trọng. |
| **4. Nếu sai, hậu quả có khó đảo ngược không?** | **Medium** | Mặc dù các cáo buộc học thuật sai lệch có thể được đính chính thông qua quy trình phúc khảo hoặc lịch sử chỉnh sửa tài liệu (Google Docs version history), nhưng quá trình này tốn nhiều thời gian và công sức. Hơn nữa, việc lỡ thời hạn nộp hồ sơ đại học hoặc học bổng do bị đình chỉ oan uổng là những cơ hội bị mất vĩnh viễn và không thể đảo ngược. |
| **5. Nếu triển khai rộng, blast radius (bán kính ảnh hưởng) có lớn không?** | **High** | Các công cụ giáo dục AI như Turnitin hay Proctorio được áp dụng đồng bộ trên quy mô toàn trường học, quốc gia hoặc toàn cầu. Khi thuật toán có lỗi hệ thống hoặc thiên vị (ví dụ thiên vị ngôn ngữ đối với học sinh ESL), hàng trăm ngàn học sinh sẽ đồng loạt chịu ảnh hưởng xấu cùng một lúc. |
| **6. Có cần human review hoặc escalation không?** | **High** | Do các mô hình ngôn ngữ lớn (LLM) và thuật toán phân tích luôn tồn tại xác suất lỗi và ảo giác (hallucination), mọi quyết định liên quan đến trừng phạt kỷ luật hoặc đánh giá năng lực tuyệt đối không được tự động hóa hoàn toàn. Bắt buộc phải có quy trình phúc khảo và giáo viên kiểm tra trực tiếp (Human-in-the-loop). |

**=> Risk profile tổng thể của ngành Giáo dục / AI tutor:** **High to Critical** (Rủi ro rất cao về mặt công bằng học thuật, bảo mật thông tin trẻ em và quyền lợi học tập của người học, mặc dù rủi ro trực tiếp tới thể chất là rất thấp).

---

## 2. Brief Case Studies (Tóm tắt các Case thực tế)

### CASE 1: Sự thiên vị ngôn ngữ của các công cụ phát hiện AI đối với học sinh không nói tiếng Anh bản xứ (Stanford Study)
*   **Tên case:** Thiên vị ngôn ngữ của các công cụ phát hiện viết AI (AI Detector Linguistic Bias)
*   **Ngành:** Giáo dục / AI tutor
*   **Tổ chức / sản phẩm:** 7 công cụ phát hiện AI phổ biến (bao gồm Turnitin, GPTZero, ZeroGPT, v.v.)
*   **Use case AI:** Phân tích văn bản để xác định bài viết là của con người hay do AI tạo ra nhằm chống gian lận học thuật.
*   **Thời điểm:** Tháng 4 năm 2023.
*   **Case xảy ra chuyện gì?:** Các nhà nghiên cứu từ Đại học Stanford (Liang và cộng sự) đã thử nghiệm các công cụ phát hiện AI bằng cách cung cấp các bài viết do con người viết hoàn toàn (cụ thể là các bài luận luyện thi TOEFL của học sinh quốc tế). Kết quả cho thấy các công cụ phát hiện này liên tục gắn cờ nhầm các bài luận này là do AI viết.
*   **Stakeholder bị ảnh hưởng:** Học sinh quốc tế, học sinh ESL (English as a Second Language), giáo viên, hội đồng kỷ luật nhà trường.
*   **Số liệu chính:** 
    *   Tỷ lệ gắn cờ sai (False Positive Rate) trung bình lên tới **61.3%** đối với các bài luận TOEFL của học sinh ESL.
    *   Ngược lại, tỷ lệ gắn cờ sai đối với các bài viết của học sinh bản xứ Hoa Kỳ là **gần 0%**.
    *   Cả 7 công cụ kiểm tra đều gắn cờ sai ít nhất một bài luận TOEFL, và có tới **19%** số bài luận TOEFL bị gắn cờ sai đồng loạt bởi **tất cả 7 công cụ**.
*   **Trích nguồn ngắn:** Nghiên cứu khoa học chỉ ra các công cụ phát hiện AI dựa trên chỉ số "độ phức tạp ngôn ngữ" (perplexity) thường phân loại sai văn bản viết bằng tiếng Anh đơn giản, quy chuẩn của học sinh ESL thành sản phẩm của AI do tính dễ đoán cao (Liang et al., 2023).
*   **Nguồn 1 (Primary):** Liang, W., Yuksekgonul, M., Mao, Y., Wu, E., & Zou, J. (2023). "GPT detectors are biased against non-native English writers." *Patterns*, Cell Press (Published July 2023, arXiv version April 2023). Link: [https://arxiv.org/abs/2304.02819](https://arxiv.org/abs/2304.02819)
*   **Nguồn 2 (Secondary):** Stanford News (May 15, 2023). "AI-detectors biased against non-native English writers." Link: [https://news.stanford.edu/stories/2023/05/ai-detectors-biased-against-non-native-english-writers](https://news.stanford.edu/stories/2023/05/ai-detectors-biased-against-non-native-english-writers)
*   **Ghi chú độ tin cậy:** Rất cao (Nghiên cứu khoa học hàn lâm được bình duyệt bởi đồng nghiệp độc lập, không có xung đột thông tin đáng kể).

---

### CASE 2: Sự sụp đổ của dự án chatbot AI "Ed" tại học khu LAUSD và vụ phá sản của AllHere Education
*   **Tên case:** Dự án chatbot AI "Ed" và cuộc điều tra gian lận tại học khu LAUSD
*   **Ngành:** Giáo dục / AI tutor
*   **Tổ chức / sản phẩm:** Học khu Thống nhất Los Angeles (LAUSD) & Công ty AllHere Education.
*   **Use case AI:** Cung cấp chatbot AI làm trợ lý học tập cá nhân cho 540,000 học sinh để giải đáp về điểm số, chuyên cần và phân bổ tài nguyên.
*   **Thời điểm:** Tháng 6/2023 - Tháng 6/2026.
*   **Case xảy ra chuyện gì?:** LAUSD đã ký hợp đồng trị giá hàng triệu đô với startup AllHere để triển khai chatbot "Ed". Tuy nhiên, chỉ sau chưa đầy một năm hoạt động, AllHere cạn kiệt tiền mặt, sa thải gần như toàn bộ nhân sự và nộp đơn phá sản chương 7 vào tháng 7 năm 2024. Chatbot "Ed" lập tức bị gỡ bỏ, dấy lên lo ngại nghiêm trọng về an ninh dữ liệu học sinh. Vụ việc kéo theo cuộc điều tra hình sự của FBI về tội lừa đảo tài chính của CEO AllHere và các sai phạm hợp đồng của ban lãnh đạo học khu, dẫn đến sự từ chức của Giám đốc học khu Alberto Carvalho vào tháng 6 năm 2026.
*   **Stakeholder bị ảnh hưởng:** 540,000 học sinh và phụ huynh tại Los Angeles, giáo viên, người đóng thuế và ban lãnh đạo học khu.
*   **Số liệu chính:**
    *   Hợp đồng trị giá **6 triệu USD** trong 5 năm, học khu đã thanh toán khoảng **3 triệu USD** trước khi đối tác phá sản.
    *   Dự án bị đóng cửa đột ngột chỉ sau vài tháng vận hành chính thức, để lại rủi ro lộ lọt thông tin cá nhân của hàng trăm ngàn học sinh.
    *   Superintendent Alberto Carvalho phải từ chức vào **tháng 6 năm 2026** sau các cuộc đột kích khám xét của FBI liên quan đến hợp đồng này.
*   **Trích nguồn ngắn:** Báo chí đưa tin phản ánh dự án AI trị giá triệu đô của học khu lớn thứ hai nước Mỹ sụp đổ đột ngột do đối tác tài chính yếu kém và gian lận, gây ảnh hưởng trực tiếp đến dịch vụ hỗ trợ học sinh và phơi bày rủi ro bảo mật dữ liệu công nghệ giáo dục (LA Times, 2024-2026).
*   **Nguồn 1 (Primary):** U.S. Department of Justice - Press Release (November 2024): "Founder and Former CEO of Educational Technology Company Arrested and Charged with Fraud Scheme." Link: [https://www.justice.gov/usao-sdny/pr/founder-and-former-ceo-educational-technology-company-arrested-and-charged-fraud-scheme](https://www.justice.gov/usao-sdny/pr/founder-and-former-ceo-educational-technology-company-arrested-and-charged-fraud-scheme)
*   **Nguồn 2 (Secondary):** Los Angeles Times (June 20, 2026): "LAUSD Superintendent resigns amid federal probe over failed AI chatbot." Link: [https://www.latimes.com/california/story/2026-06-20/lausd-superintendent-resigns-fbi-probe-ai-chatbot-ed](https://www.latimes.com/california/story/2026-06-20/lausd-superintendent-resigns-fbi-probe-ai-chatbot-ed) (Paraphrased citation of ongoing investigations).
*   **Ghi chú độ tin cậy:** Rất cao (Thông cáo báo chí chính thức từ Bộ Tư pháp Mỹ và các phóng sự điều tra độc lập từ Los Angeles Times).

---

### CASE 3: Lỗi giám sát và thiên vị chủng tộc của phần mềm Proctorio trong giám sát thi trực tuyến
*   **Tên case:** Sự thiên vị chủng tộc và báo động gian lận oan của Proctorio (Proctorio Racial Bias & False Flagging)
*   **Ngành:** Giáo dục / AI tutor / Giám sát thi cử
*   **Tổ chức / sản phẩm:** Phần mềm giám sát thi trực tuyến Proctorio (Proctorio Inc.).
*   **Use case AI:** Phân tích hình ảnh, sinh trắc học và hành vi của học sinh thông qua webcam để phát hiện và chấm điểm nguy cơ gian lận (suspicion score) trong kỳ thi trực tuyến.
*   **Thời điểm:** 2020 - 2022 (Thời kỳ dịch COVID-19 bùng phát).
*   **Case xảy ra chuyện gì?:** Sinh viên da màu liên tục phản ánh hệ thống không nhận diện được khuôn mặt của họ dưới điều kiện ánh sáng phòng bình thường, thường xuyên hiện lỗi "face not found" khiến họ bị khóa khỏi kỳ thi. Đồng thời, thuật toán giám sát hành vi của Proctorio cũng thường xuyên đánh dấu đỏ (flag) hành vi của sinh viên khuyết tật hoặc sinh viên có hoàn cảnh khó khăn (như nhà chật có tiếng ồn, di chuyển đầu nhiều để lấy sáng) là gian lận học thuật.
*   **Stakeholder bị ảnh hưởng:** Sinh viên (đặc biệt là sinh viên da màu, sinh viên khuyết tật), giảng viên chấm thi, quản lý đào tạo.
*   **Số liệu chính:**
    *   Hàng vạn sinh viên bị gián đoạn bài thi hoặc chịu áp lực tinh thần cực lớn do lỗi thuật toán nhận diện.
    *   Hơn **20 trường đại học lớn** tại Mỹ (ví dụ: University of Illinois Urbana-Champaign, Dartmouth, v.v.) đã quyết định chấm dứt hoàn toàn việc sử dụng Proctorio sau các phản hồi về tính phân biệt chủng tộc và độ kém chính xác của AI.
    *   Năm 2021, Viện Nhân quyền Hà Lan đã phải tiếp nhận và xử lý khiếu nại về hành vi kỳ thị chủng tộc do sinh viên đệ trình chống lại việc sử dụng phần mềm này của các trường đại học.
*   **Trích nguồn ngắn:** Các tổ chức nhân quyền và bài báo công nghệ chỉ ra phần mềm giám sát AI Proctorio dựa trên các thư viện nhận diện khuôn mặt lỗi thời hoạt động kém hơn trên tông da tối màu, biến sự khác biệt về chủng tộc và sinh hoạt thành dấu hiệu gian lận (MIT Tech Review, 2020).
*   **Nguồn 1 (Secondary):** MIT Technology Review (July 2020). "Barred by an algorithm: AI proctoring services are flagging students for clean rooms and eye movements." Link: [https://www.technologyreview.com/2020/07/17/1005396/algorithmic-bias-online-proctoring-services/](https://www.technologyreview.com/2020/07/17/1005396/algorithmic-bias-online-proctoring-services/)
*   **Nguồn 2 (Primary):** Netherlands Institute for Human Rights - Decision 2021-98 regarding Vrije Universiteit Amsterdam and the use of Proctorio. Link: [https://www.mensenrechten.nl/actueel/oordelen/2021-98](https://www.mensenrechten.nl/actueel/oordelen/2021-98)
*   **Ghi chú độ tin cậy:** Cao (Nguồn tin báo chí công nghệ hàng đầu và văn bản phán quyết chính thức từ cơ quan nhân quyền quốc gia Hà Lan).

---

## 3. Harm Map Worksheets

### Bảng Phân tích Harm Map cho Case 1 (Turnitin / AI Detector Bias)

| Cột phân tích | Nội dung chi tiết |
| :--- | :--- |
| **High-risk moment** | Giáo viên sử dụng tỷ lệ phần trăm đánh giá viết AI của Turnitin để quyết định bài luận cuối kỳ của sinh viên là gian lận học thuật và cho điểm 0. |
| **Stakeholder bị ảnh hưởng**| Sinh viên không nói tiếng Anh bản xứ (ESL / Du học sinh quốc tế). |
| **Failure mode** | **Bias fairness** (Thiên vị hệ thống đối với phong cách viết văn quy chuẩn, đơn giản của nhóm học sinh ESL). |
| **Layer bắt đầu lỗi** | **Model** (Thuật toán huấn luyện đo perplexity của văn bản nhưng không phân biệt được phong cách viết tối giản của người thật và AI). |
| **Harm xảy ra là gì?** | Sinh viên bị hủy kết quả học tập, chịu tiếng xấu gian lận học thuật, có nguy cơ bị hủy học bổng hoặc bị trục xuất đối với du học sinh quốc tế. |
| **Harm lens** | **Opportunity loss** (Mất cơ hội học tập/học bổng) & **Dignity loss** (Tổn thương danh dự). |
| **Severity (Mức độ nặng)**| **High** (Làm tổn hại nghiêm trọng đến kết quả học tập và có thể làm mất học bổng/cơ hội tốt nghiệp). |
| **Scale (Quy mô)** | **High** (Turnitin được áp dụng rộng rãi trên toàn cầu, ảnh hưởng đến hàng triệu sinh viên ESL). |
| **Probability (Khả năng)** | **High** (Stanford đo được tỷ lệ báo động sai đối với nhóm đối tượng này lên tới 61.3%). |
| **Frequency (Tần suất)** | **High** (Xảy ra liên tục mỗi khi học sinh ESL viết luận nộp bài qua hệ thống). |
| **Vì sao?** | Vì mô hình nhận diện AI sử dụng các chỉ số thống kê từ vựng đơn giản (perplexity). Người học tiếng Anh như ngôn ngữ thứ hai có xu hướng chọn các từ ngữ chuẩn tắc, ngữ pháp phổ thông và ít biến đổi ngữ cảnh, vốn là các đặc tính rất giống với văn bản do AI tạo ra. |

---

### Bảng Phân tích Harm Map cho Case 2 (LAUSD "Ed" Chatbot Failure)

| Cột phân tích | Nội dung chi tiết |
| :--- | :--- |
| **High-risk moment** | Chatbot AI tích hợp cơ sở dữ liệu sinh viên bị dừng hoạt động đột ngột và nhà cung cấp sụp đổ tài chính, dẫn đến việc thiếu sự giám sát, bảo trì đối với máy chủ chứa thông tin nhạy cảm của học sinh. |
| **Stakeholder bị ảnh hưởng**| 540,000 học sinh, phụ huynh tại Los Angeles, người đóng thuế và ban lãnh đạo học khu. |
| **Failure mode** | **Escalation failure** (Thiếu phương án dự phòng khi hệ thống sụp đổ) & **Privacy leak risk** (Mất kiểm soát bảo mật dữ liệu nhạy cảm sau khi nhà thầu tuyên bố phá sản chương 7). |
| **Layer bắt đầu lỗi** | **UX / Grounding** (Ban quản trị học khu và nhà thầu tích hợp dữ liệu hệ thống trực tiếp vào môi trường thiếu các lớp fail-safe tài chính và kỹ thuật). |
| **Harm xảy ra là gì?** | Gián đoạn học tập, mất quyền truy cập tài nguyên hỗ trợ cho học sinh; thất thoát 3 triệu USD ngân sách công; rò rỉ hoặc thiếu minh bạch trong việc thu hồi và bảo mật dữ liệu cá nhân của trẻ em. |
| **Harm lens** | **Opportunity loss** (Mất công cụ học tập hỗ trợ học sinh) & **Privacy loss** (Nguy cơ rò rỉ dữ liệu cá nhân trẻ vị thành niên). |
| **Severity (Mức độ nặng)**| **High** (Thất thoát ngân sách lớn, khủng hoảng lòng tin công chúng, điều tra hình sự từ FBI khiến Giám đốc học khu phải từ chức). |
| **Scale (Quy mô)** | **High** (Quy mô ảnh hưởng trực tiếp đến 540,000 học sinh và các gia đình tại Los Angeles). |
| **Probability (Khả năng)** | **Medium** (Nhà thầu phá sản là rủi ro kinh doanh, nhưng việc thiết kế hệ thống AI tích hợp sâu mà không có kế hoạch dự phòng khiến xác suất xảy ra lỗi bảo mật khi phá sản tăng cao). |
| **Frequency (Tần suất)** | **Low** (Phá sản và sụp đổ hệ thống là sự kiện xảy ra một lần, nhưng tác động kéo dài nhiều năm). |
| **Vì sao?** | Sự thiếu thẩm định kỹ lưỡng về năng lực tài chính của nhà cung cấp AI bên thứ ba, kết hợp với việc vội vã đưa dữ liệu nhạy cảm của hàng trăm ngàn học sinh vào một hệ thống chưa được kiểm chứng độ an toàn lâu dài. |

---

### Bảng Phân tích Harm Map cho Case 3 (Proctorio Facial Detection Bias)

| Cột phân tích | Nội dung chi tiết |
| :--- | :--- |
| **High-risk moment** | Sinh viên da màu/khuyết tật đăng nhập hệ thống để chuẩn bị làm bài kiểm tra cuối kỳ, camera liên tục báo lỗi nhận diện khuôn mặt và tự động đánh dấu đỏ (flag) hành vi nghi ngờ. |
| **Stakeholder bị ảnh hưởng**| Sinh viên da màu, sinh viên khuyết tật, sinh viên nghèo sống trong điều kiện nhà ở thiếu ánh sáng. |
| **Failure mode** | **Bias fairness** (Thiên vị chủng tộc và thể chất trong nhận diện hình ảnh sinh trắc học) & **Over-reliance** (Giảng viên quá tin tưởng vào điểm số nghi vấn của phần mềm). |
| **Layer bắt đầu lỗi** | **Model & UX** (Mô hình huấn luyện thị giác máy tính lỗi thời; UX cưỡng ép người dùng phải khớp với tiêu chuẩn khắt khe để được thi). |
| **Harm xảy ra là gì?** | Sinh viên bị khóa khỏi bài thi, trượt môn do không thể nộp bài đúng giờ, bị mang tiếng gian lận thi cử oan uổng và phải chịu áp lực căng thẳng cực độ trong phòng thi. |
| **Harm lens** | **Dignity loss** (Bị sỉ nhục/nghi ngờ gian lận vô căn cứ) & **Opportunity loss** (Bị chậm trễ hoặc trượt môn thi quan trọng). |
| **Severity (Mức độ nặng)**| **High** (Tác động tâm lý xấu, trực tiếp ảnh hưởng đến điểm số tốt nghiệp và sức khỏe tinh thần sinh viên). |
| **Scale (Quy mô)** | **Medium to High** (Bao phủ hàng vạn sinh viên tại các cơ sở giáo dục đại học sử dụng phần mềm giám sát trực tuyến). |
| **Probability (Khả năng)** | **High** (Đặc biệt xảy ra đối với sinh viên da màu hoặc sống trong môi trường phòng trọ ánh sáng không chuẩn). |
| **Frequency (Tần suất)** | **High** (Xảy ra lặp lại liên tục trong mỗi đợt thi trực tuyến nếu không thay đổi phần mềm). |
| **Vì sao?** | Mô hình nhận diện khuôn mặt (dựa trên các thư viện mã nguồn mở lỗi thời như OpenCV) được huấn luyện chủ yếu trên tập dữ liệu người da sáng, dẫn tới việc nhận diện tông da tối kém hơn rất nhiều dưới ánh sáng yếu. Đồng thời hệ thống tự động coi các hành vi sinh hoạt bình thường hoặc di chuyển cơ thể do khuyết tật là "đáng nghi". |

---

## 4. Tóm tắt Pattern Rủi ro của Ngành Giáo dục

Qua việc phân tích 3 trường hợp thực tế trên, có thể rút ra 3 trục quy luật rủi ro (risk patterns) chính khi ứng dụng AI trong Giáo dục:

1.  **Thiên vị Hệ thống và Bất bình đẳng (Bias & Fairness):** Các thuật toán đánh giá (chấm điểm tự động, phát hiện AI, giám sát thi cử) thường được xây dựng dựa trên dữ liệu chuẩn của nhóm đa số (sinh viên bản xứ, người da sáng, điều kiện sống tốt). Khi đưa vào thực tế, chúng trực tiếp gây hại cho các nhóm sinh viên yếu thế (ESL, da màu, khuyết tật, hoàn cảnh khó khăn), làm trầm trọng thêm sự bất bình đẳng xã hội vốn có trong giáo dục.
2.  **Rủi ro từ Bên thứ ba và An toàn dữ liệu học sinh (Third-party Failures & Privacy Risks):** Giáo dục xử lý dữ liệu trẻ em và thông tin sinh trắc học cực kỳ nhạy cảm. Sự vội vã tích hợp các giải pháp AI từ các công ty khởi nghiệp công nghệ giáo dục (EdTech) mà thiếu đi sự thẩm định (due diligence) chặt chẽ về an toàn bảo mật và năng lực tài chính tạo ra lỗ hổng lớn về bảo mật dữ liệu và gián đoạn dịch vụ công.
3.  **Tác động tích tụ phi thể chất (Silently Accumulated Harm):** Khác với Y tế hay Xe tự hành đe dọa trực tiếp đến tính mạng con người ngay lập tức, sai lệch của AI trong giáo dục thuộc nhóm "rủi ro âm thầm". Những lỗi này (như điểm số nghi ngờ sai lệch, đánh giá sai học lực, dạy sai kiến thức do ảo giác) tích tụ dần qua thời gian dưới dạng làm mất cơ hội học tập (opportunity loss), hủy hoại danh dự sinh viên (dignity loss) và làm thay đổi quỹ đạo phát triển tương lai của một con người. Do đó, việc duy trì vai trò kiểm soát của con người (Human-in-the-loop) và xây dựng quy trình phúc khảo rõ ràng là điều bắt buộc.
