# Elcare - Questions & Concerns

## Legal / Compliance

### 1. Xác minh và lưu trữ ID người hỗ trợ
- Elcare yêu cầu xác minh danh tính người hỗ trợ (CCCD/hộ chiếu, ảnh chân dung, lý lịch tư pháp, etc.).
- Việc lưu trữ ID của người khác (CCCD, hộ chiếu, lý lịch tư pháp) tại Việt Nam có thể không hợp lệ về mặt pháp lý.
- Cần làm rõ:
  - Quy định pháp luật Việt Nam về việc thu thập, lưu trữ, xử lý dữ liệu cá nhân (Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân).
  - Có cần đăng ký với cơ quan nhà nước khi lưu trữ CCCD/hộ chiếu của cá nhân không?
  - Trách nhiệm pháp lý nếu data bị lộ.
  - Có cần xin lý lịch tư pháp không? Ai được quyền yêu cầu lý lịch tư pháp?
  - Phương án thay thế: chỉ verify qua bên thứ ba (eKYC) mà không tự lưu trữ ảnh ID?

## Workflow / Process

### 2. Quy trình các bước (status) trong 1 ca khám
- Trong các trường hợp khác nhau sẽ có các bước khác nhau không? Ai là người tạo/định nghĩa các bước đó?
  - Ví dụ: ca chỉ lấy thuốc thì không có bước "xét nghiệm/chụp chiếu".
  - Có template cho từng loại ca (tái khám / xét nghiệm / tiêm vaccine / khám tổng quát...) không?
  - Người hỗ trợ có được phép thêm/bớt bước trong quá trình thực hiện không?
- Làm thế nào để đánh dấu 1 bước là "đã hoàn thành"?
  - Có dựa vào người dùng (người đặt) confirm trong app không?
  - Hay người hỗ trợ tự bấm complete?
  - Có cần evidence (ảnh, GPS, chữ ký) để xác nhận không?
- Ai là người đánh dấu ca hoàn tất (completed)?
  - Người đặt hay người hỗ trợ?
  - Nếu là người hỗ trợ → người đặt có quyền dispute không?
  - Nếu là người đặt → người hỗ trợ phải chờ confirm bao lâu? Auto-complete sau X giờ?

### 3. Hệ thống verify người hỗ trợ — ai làm việc verify?
> Context: idea.txt §6.2 "Xác minh người hỗ trợ". Vì là dịch vụ nhạy cảm, người hỗ trợ phải qua kiểm duyệt chặt: CCCD, ảnh chân dung, SĐT, địa chỉ, lý lịch tư pháp, chứng chỉ y tế, kinh nghiệm chăm sóc, tài khoản ngân hàng chính chủ. Mỗi người sẽ có badge: Verified ID / Medical Student / Nurse Assistant / Background Checked...

- Ai là người thực hiện verify?
  - Human reviewer (admin/ops team)?
  - AI (OCR + face match + liveness check)?
  - Bên thứ ba (eKYC provider như VNPT eKYC, FPT.AI, Trusting Social)?
  - Hybrid: AI lọc trước → human duyệt cuối?
- Cần làm rõ trade-off chi phí vs độ tin cậy vs tốc độ onboard.

### 4. Phạm vi dữ liệu cá nhân được phép lưu trữ
> Context: idea.txt §6.2 "Xác minh người hỗ trợ" yêu cầu thu thập rất nhiều dữ liệu nhạy cảm của người hỗ trợ (CCCD, SĐT, địa chỉ, lý lịch tư pháp). Câu hỏi đặt ra: có cần thiết phải lưu trữ raw documents, hay chỉ cần verify-then-discard?

- Có được phép lưu các dữ liệu sau không?
  - Ảnh CCCD/hộ chiếu
  - Số điện thoại
  - Địa chỉ cư trú
  - Lý lịch tư pháp
- Nếu KHÔNG được lưu trữ lâu dài, phương án "upload → verify → xóa" (chỉ giữ kết quả verify pass/fail + metadata, không giữ raw document) có hợp lệ pháp lý không?
- Cần check Nghị định 13/2023/NĐ-CP về scope "xử lý" vs "lưu trữ".

### 5. Verify chứng chỉ và kinh nghiệm chăm sóc
> Context: idea.txt §6.2 phân loại người hỗ trợ theo nền tảng y tế (sinh viên y/dược/điều dưỡng, người có chứng chỉ chăm sóc) và kinh nghiệm chăm sóc người lớn tuổi — đây là yếu tố quyết định họ được nhận ca loại nào (Basic / Care / Medical-trained Companion theo §6.1) và mức giá.

- Chứng chỉ y tế (sinh viên y, điều dưỡng, chứng chỉ chăm sóc) verify thế nào?
  - Upload ảnh → admin check thủ công?
  - Có API/cổng tra cứu nào của Bộ Y tế hoặc trường ĐH không?
  - Cách xử lý chứng chỉ fake?
- Kinh nghiệm chăm sóc người lớn tuổi verify thế nào (không có giấy tờ chính thức)?
  - Reference từ nơi làm cũ?
  - Phỏng vấn?
  - Trial run với rating từ ca đầu?

## Payment / Wallet

### 6. Care Wallet — app giữ tiền user và đối soát hóa đơn
> Context: idea.txt §6.4 "Tạm ứng chi phí" đưa ra 3 cách. Giai đoạn đầu chọn Cách 1: "Người dùng nạp trước vào ví ca khám" (ví dụ 1.000.000đ). Người hỗ trợ dùng khoản này thanh toán viện phí/thuốc, sau ca đối soát hóa đơn và hoàn phần dư. §11.2 "Care Wallet" mô tả mỗi ca có 1 ví riêng, mọi chi phí phát sinh đều phải có ảnh hóa đơn + lý do.

- App đóng vai trò giữ tiền của user trước khi ca khám diễn ra → vấn đề pháp lý:
  - Có cần giấy phép ví điện tử / trung gian thanh toán của NHNN không?
  - Hay phải tích hợp qua ví bên thứ ba có sẵn license (MoMo, ZaloPay, VNPay, ShopeePay)?
  - Hay dùng escrow account qua ngân hàng đối tác?
- Đối soát hóa đơn sau ca:
  - Người hỗ trợ upload ảnh hóa đơn → AI (OCR) tự extract số tiền, hay human review?
  - Nếu dùng AI: xử lý hóa đơn viết tay, hóa đơn mờ, hóa đơn nhiều dòng thế nào?
  - Threshold nào thì cần human verify (ví dụ: chênh lệch > X% so với tạm ứng, hoặc số tiền > Y)?
  - Quy trình dispute khi user không đồng ý với hóa đơn?

## Data Privacy

### 7. Lưu trữ báo cáo sau buổi khám
> Context: idea.txt §6.5 "Báo cáo sau buổi khám". Sau mỗi ca, app tự tạo bản tóm tắt gửi cho người đặt: khám ở đâu, chuyên khoa gì, lời dặn bác sĩ, kết quả xét nghiệm/chụp chiếu, chi phí từng phần, toa thuốc, lịch tái khám, ảnh hóa đơn. Idea định hướng: về lâu dài đây sẽ trở thành "hồ sơ chăm sóc sức khỏe gia đình" để theo dõi lịch sử khám của bố mẹ.

- Có được phép lưu các dữ liệu y tế sau không?
  - Toa thuốc, ảnh hóa đơn bệnh viện
  - Kết quả xét nghiệm/chụp chiếu
  - Lời dặn của bác sĩ
  - Lịch sử khám
- Đây là dữ liệu sức khỏe — thuộc nhóm "dữ liệu cá nhân nhạy cảm" theo Nghị định 13/2023.
- Cần:
  - Sự đồng ý rõ ràng (explicit consent) của chủ thể dữ liệu (người được khám).
  - Người được khám là người lớn tuổi → consent thế nào khi họ không phải user đặt lịch?
  - Đăng ký với Bộ Công an (Cục An ninh mạng A05) khi xử lý dữ liệu nhạy cảm?
- Phương án thay thế: chỉ lưu metadata + link ảnh encrypted, user tự quản lý key?

### 8. Lưu trữ hồ sơ người thân
> Context: idea.txt §6.6 "Hồ sơ người thân". User có thể tạo hồ sơ cho từng người thân (bố, mẹ, ông, bà...) để lần đặt sau nhanh hơn và người hỗ trợ chuẩn bị tốt hơn. Trường thông tin: họ tên, tuổi, SĐT, địa chỉ, bệnh nền, dị ứng thuốc, thói quen cần lưu ý, người liên hệ khẩn cấp, bệnh viện thường khám, BHYT, lịch sử khám, lịch tái khám.

- Hồ sơ chứa: tên, tuổi, SĐT, địa chỉ, bệnh nền, dị ứng thuốc, BHYT, lịch sử khám.
- Cùng vấn đề như §7: dữ liệu cá nhân nhạy cảm của bên thứ ba (người thân, không phải user).
- Câu hỏi:
  - User đặt lịch có quyền tạo hồ sơ y tế cho bố mẹ không (về mặt pháp lý)?
  - Cần consent của người thân (chữ ký, OTP qua SĐT của họ) trước khi lưu hồ sơ?
  - Khi người thân qua đời / không còn dùng dịch vụ, retention policy thế nào?

## Tech

### 9. Tích hợp chat & call trong app
> Context: idea.txt §6.8 "Chat & gọi trong app". Cần chat giữa người đặt và người hỗ trợ, nhưng giữ liên lạc trong app thay vì trao đổi qua SĐT cá nhân (an toàn, audit được). Yêu cầu: chat trước buổi khám, gửi ảnh hóa đơn/toa thuốc, cập nhật nhanh, gọi khẩn cấp, nút liên hệ người nhà, nút liên hệ Elcare Support.

- Lựa chọn tech stack cho chat:
  - Self-host (Matrix, Rocket.Chat, custom với WebSocket + Postgres)?
  - SaaS (Stream Chat, Sendbird, PubNub, Twilio Conversations)?
  - Firebase (FCM + Firestore)?
- Lựa chọn cho voice/video call:
  - Twilio Voice / Video?
  - Agora?
  - LiveKit (self-host)?
  - WebRTC trực tiếp + STUN/TURN server riêng?
- Yêu cầu đặc biệt:
  - Giấu số điện thoại thật (masked calling) → cần proxy number (Twilio, Stringee).
  - Lưu lịch sử chat làm evidence cho dispute → encryption at rest.
  - Push notification khi offline.
  - Nút SOS gọi khẩn cấp → fallback ra số điện thoại thật?
- Trade-off: chi phí per-minute call vs UX vs khả năng audit.

## Business Model

### 10. Doanh thu, hoa hồng, hợp đồng và thuế
> Context: idea.txt §7.2 "Mô hình doanh thu". Kết hợp 4 nguồn: (a) phí dịch vụ theo ca (gói 2h / nửa ngày / cả ngày + phụ phí ngoài giờ, di chuyển xa, chuyên môn y tế); (b) phí nền tảng — Elcare thu hoa hồng 15–25% mỗi ca; (c) gói thành viên Elcare Family (ưu tiên matching, miễn phí một số lượt, hồ sơ sức khỏe, nhắc tái khám, hotline); (d) B2B "Parent Care Benefit" cho doanh nghiệp mua làm phúc lợi nhân viên.

**Pricing & take-home**
- Hoa hồng 15–25% lấy từ đâu — trừ vào thu nhập người hỗ trợ, hay cộng vào giá user trả? UX và tâm lý 2 bên rất khác.
- Take-home của người hỗ trợ sau hoa hồng + thuế TNCN — có cạnh tranh được với Grab/Be/gia sư không?
- Pricing per ca: fixed hay dynamic (surge giờ peak, ngày lễ)? Bệnh viện đông kéo dài quá giờ dự kiến → phụ phí thế nào, ai chịu rủi ro delay?
- Khoảng cách giá giữa Basic / Care / Medical-trained Companion — chênh bao nhiêu %, có justify được không?
- Elcare Family: monthly hay annual? Bao nhiêu lượt miễn phí? Lượt vượt quota tính giá full hay discount?

**Pháp lý — hợp đồng với người hỗ trợ**
- Phân loại hợp đồng dịch vụ vs hợp đồng lao động: phân loại sai → truy thu BHXH/BHYT/BHTN + phạt. Đây là vấn đề pháp lý mà Grab/Be/Gojek đang vướng ở VN.
- Người hỗ trợ làm thường xuyên cho Elcare có bị coi là người lao động không (theo Bộ luật Lao động 2019)?
- Có cần ký HĐ dịch vụ điện tử với từng người hỗ trợ không? Lưu trữ ở đâu?

**Pháp lý — thuế**
- Khấu trừ TNCN tại nguồn 10% với chi trả ≥ 2tr/lần cho cá nhân không có HĐLĐ (Thông tư 111/2013, Luật Thuế TNCN). Đã tính vào model giá chưa?
- Elcare là platform → có nghĩa vụ kê khai, nộp thay người hỗ trợ không?
- Hóa đơn VAT cho B2B: phải đăng ký kê khai VAT, xuất hóa đơn điện tử (Nghị định 123/2020 + Thông tư 78/2021).

**Pháp lý — đăng ký ngành nghề**
- Mô hình thu hoa hồng/trung gian → cần đăng ký ngành nghề kinh doanh "dịch vụ trung gian" phù hợp.
- Nếu dịch vụ có yếu tố y tế (Medical-trained Companion) → có cần giấy phép hoạt động dịch vụ liên quan y tế không?

**Pháp lý — consumer protection & B2B**
- Gói thành viên auto-renewal: Luật Bảo vệ quyền lợi người tiêu dùng 2023 (hiệu lực 1/7/2024) yêu cầu disclosure rõ, opt-out dễ.
- B2B với bệnh viện: Luật Khám chữa bệnh 2023 + Nghị định 96/2023 có quy định về quảng cáo/giới thiệu dịch vụ y tế. App "dắt mối" bệnh nhân tới bệnh viện đối tác có vi phạm không? Có hình thức kickback nào không?

## Branding

### 11. Định vị thương hiệu và pháp lý quảng cáo
> Context: idea.txt §7.3 "Định vị thương hiệu". Elcare đứng giữa "app vận chuyển" và "dịch vụ điều dưỡng chuyên môn", định vị là "người đồng hành đáng tin cậy cho buổi khám của bố mẹ". Tone: ấm áp, đáng tin, hiện đại, không quá "bệnh viện". Các tagline gợi ý có cả VN và EN.

**Brand identity**
- Tagline target ngôn ngữ nào trước — VN hay EN? Khách hàng chính là người Việt ở VN, nhưng §14 lại mention "người Việt ở nước ngoài". Launch VN trước rồi bilingual sau, hay bilingual ngay?
- "Không quá bệnh viện" nhưng vẫn cần chuyên nghiệp/tin cậy — visual identity cụ thể là gì? Đã có moodboard / reference brand chưa (vd Jio Health, Doctor Anywhere, Honor at Home)?
- Tone với người lớn tuổi (đối tượng dùng cuối) vs người đặt (con cái 25–45) — cùng 1 brand voice hay tách 2 channel khác nhau?

**Pháp lý — quảng cáo**
- Tagline và nội dung marketing có chữ "medical / care / y tế / chăm sóc sức khỏe" → có thể bị coi là quảng cáo dịch vụ y tế, cần xin xác nhận nội dung quảng cáo với Sở Y tế (Luật Quảng cáo 2012, Nghị định 181/2013).
- Cần xác định rõ scope nào là "quảng cáo dịch vụ y tế" vs "quảng cáo dịch vụ đồng hành phi y tế" để biết có phải xin phép không.

**Pháp lý — sở hữu trí tuệ**
- Đăng ký nhãn hiệu "Elcare" tại Cục SHTT (Luật SHTT) — nên làm sớm để tránh tranh chấp tên.
- Check trùng tên với brand "Elcare" hiện có ở VN/quốc tế chưa? (có rủi ro xung đột nhãn hiệu)
- Đăng ký domain (.vn, .com, .co) đồng bộ với nhãn hiệu.

## MVP / Operations

### 12. Phân quyền admin và audit log
> Context: idea.txt §8 "MVP nên làm trước". Admin có nhiều quyền: duyệt người hỗ trợ, gán ca thủ công, theo dõi trạng thái ca, quản lý khiếu nại, đối soát chi phí, hỗ trợ khẩn cấp. Nghĩa là admin có thể access PII của cả 3 bên (user, người thân được khám, người hỗ trợ) — bao gồm CCCD, SĐT, địa chỉ, dữ liệu y tế. Hầu hết legal issues khác đã capture ở Q1–Q11.

- Cần RBAC (role-based access control): không phải admin nào cũng được xem mọi field. Ví dụ: ops gán ca chỉ cần xem SĐT + địa chỉ, không cần xem CCCD/dữ liệu y tế.
- Audit log: mọi access vào dữ liệu nhạy cảm phải được log (ai, khi nào, xem gì) — yêu cầu của Nghị định 13/2023.
- Admin ký NDA / cam kết bảo mật trước khi onboard.
- Exception flow cho "hỗ trợ khẩn cấp" (admin truy cập real-time location/SĐT thật) — phải document rõ trong privacy policy và có trigger condition.
- Quản lý đánh giá: nội dung review có thể chứa lời chê cá nhân → moderation policy + defamation risk.

### 13. Xác nhận pickup người thân bằng OTP
> Context: idea.txt §9 "Quy trình vận hành" bước 6 yêu cầu xác nhận đã đón đúng người, và §10 "An toàn" mention "mã xác nhận khi đón người thân". Đây là cơ chế chống giả mạo + tạo bằng chứng audit khi có dispute. (Phần workflow chung đã capture ở Q2.)

- Chọn cơ chế: **OTP 4–6 số** làm primary.
  - App gen code, gửi cho user (người đặt) — user đọc cho người hỗ trợ qua chat/gọi trong app, hoặc đưa cho người thân đọc trực tiếp.
  - Người hỗ trợ nhập code vào app để confirm pickup → ca chuyển sang trạng thái "đã đón".
- Câu hỏi cần làm rõ:
  - Code có expire không (ví dụ 10 phút trước giờ hẹn → 30 phút sau)? Logic regenerate?
  - Nếu người hỗ trợ nhập sai N lần → khoá tạm và escalate admin?
  - Người thân lớn tuổi không có smartphone / không biết đọc code → fallback flow? (User đọc qua chat trong app cho người hỗ trợ?)
  - Có cần evidence kèm thêm không: selfie người hỗ trợ + người được đón, GPS check tại địa chỉ pickup?
  - Trường hợp đón ở địa điểm khác địa chỉ đăng ký (ví dụ đón ở nhà hàng xóm) → flow override có audit?
- Privacy: ảnh selfie nếu có là dữ liệu sinh trắc → consent + retention policy.

## Safety & Liability

### 14. Bảo hiểm trách nhiệm
> Context: idea.txt §10 "An toàn và trách nhiệm" liệt kê "Bảo hiểm trách nhiệm nếu có thể". Vấn đề pháp lý: nếu người thân bị tai nạn trong ca (té ngã, sự cố y tế), hoặc người hỗ trợ bị tai nạn khi làm việc, hoặc mất tiền tạm ứng, ai chịu? Theo BLDS 2015 Điều 600 và Luật BVQLNTD 2023, Elcare có thể bị quy trách nhiệm liên đới dù người hỗ trợ là freelancer (vấn đề Grab/Be đang vướng).

- Có cần mua bảo hiểm trách nhiệm cho từng ca khám không?
- Phạm vi cover: thiệt hại tính mạng/sức khỏe người thân, tai nạn lao động của người hỗ trợ, mất mát tài sản/tiền tạm ứng?
- Nhà bảo hiểm nào ở VN có sản phẩm phù hợp (Bảo Việt, PVI, Bảo Minh, MIC)?
- Chi phí bảo hiểm tính vào giá ca hay vào phí Elcare?
- Có thể defer post-MVP không, hay phải có trước launch? Threshold volume nào thì bắt buộc mua?
- B2B partner (bệnh viện, doanh nghiệp) có yêu cầu chứng nhận bảo hiểm trách nhiệm trước khi ký không?

### 15. Terms of Service và disclaimer phạm vi dịch vụ
> Context: idea.txt §10 "Phạm vi dịch vụ" yêu cầu nói rõ: người hỗ trợ KHÔNG thay thế bác sĩ, không chẩn đoán, không tự ý mua thuốc ngoài toa, không quyết định phẫu thuật/xét nghiệm thay gia đình. Không có ToS rõ → Elcare có thể bị quy là "cung cấp dịch vụ y tế trái phép" (vi phạm Luật Khám chữa bệnh 2023, có thể bị xử lý hành chính/hình sự).

- ToS cần có những điều khoản nào để giới hạn phạm vi dịch vụ?
- User đồng ý ToS lúc nào — đăng ký account hay đặt từng ca?
- Người hỗ trợ ký cam kết riêng với những giới hạn nào (không tự ý quyết định y tế, không mua thuốc ngoài toa, không nhận tip riêng)?
- ToS có giới hạn được trách nhiệm bồi thường không?
  - Lưu ý: BLDS 2015 Điều 405 + Luật BVQLNTD 2023 Điều 25 — điều khoản miễn trừ trách nhiệm thiệt hại tính mạng/sức khỏe trong hợp đồng theo mẫu sẽ bị tòa xử vô hiệu.
- Ngôn ngữ ToS: VN bắt buộc, EN có cần không (cho user người Việt ở nước ngoài đặt cho bố mẹ ở VN)?
- Cơ chế chứng minh user/người hỗ trợ đã đọc + đồng ý (e-signature, checkbox + log timestamp, OTP confirm)?

### 16. SOP xử lý sự cố y tế / cấp cứu
> Context: idea.txt §10 yêu cầu "Quy trình xử lý sự cố" và "không cho người hỗ trợ tự ý quyết định y tế thay gia đình". Conflict: cấp cứu là tình huống không kịp hỏi gia đình. Bộ luật Hình sự Điều 132 quy định tội "không cứu giúp người đang ở trong tình trạng nguy hiểm đến tính mạng" — nghĩa là người hỗ trợ KHÔNG được phép bỏ mặc.

- SOP khi người thân ngã/ngất/đột quỵ/khó thở trong ca:
  - Bước 1 làm gì (gọi 115, sơ cứu cơ bản, liên hệ user)?
  - Người hỗ trợ có được phép quyết định gọi cấp cứu không cần hỏi user?
  - Trình tự liên hệ: 115 → user → admin → người liên hệ khẩn cấp?
- Người hỗ trợ có cần training sơ cứu cơ bản (CPR, xử lý hạ đường huyết, tăng huyết áp) trước khi onboard?
- Trách nhiệm pháp lý của người hỗ trợ trong tình huống cấp cứu:
  - Nếu sơ cứu sai → có bị quy tội hành nghề y trái phép không?
  - Nếu không sơ cứu → có vi phạm BLHS Điều 132 không?
  - Có cần văn bản miễn trừ trách nhiệm nội bộ (Good Samaritan-style) cho người hỗ trợ?
- Khi vào bệnh viện đột xuất, ai ký giấy đồng ý phẫu thuật/can thiệp y tế nếu user không đến kịp? Người hỗ trợ KHÔNG có thẩm quyền — nhưng quy định cụ thể thế nào?
- Lưu evidence: ghi âm/ghi hình cuộc gọi khẩn cấp, log timeline → phục vụ điều tra nếu có tranh chấp pháp lý sau.
