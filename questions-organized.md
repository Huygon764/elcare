# Elcare - Open Questions (Organized)

> Tổng hợp và sắp xếp lại từ `questions.md`. Mọi câu hỏi đã được gộp theo domain, dedup, và gắn priority + owner để dễ phân công.

**Priority**
- **P0** — blocker pre-MVP, phải trả lời trước khi launch
- **P1** — quan trọng pre-MVP, nên trả lời trước launch
- **P2** — post-MVP / scale concern

**Owner**
- Legal / Tech / Product / Ops / Finance / Business / Marketing

---

> **Về các block "TRẢ LỜI" bên dưới** — cập nhật 31/5/2026
> - Đã trả lời toàn bộ 15 cụm (A1–G2).
> - Research best-effort **có dẫn nguồn, KHÔNG phải tư vấn pháp lý** — mọi mục P0 cần luật sư VN review trước khi áp dụng.
> - **Khung pháp lý hiện hành áp dụng:**
>   - Bảo vệ DLCN: **Luật 91/2025/QH15 + NĐ 356/2025/NĐ-CP** (hiệu lực 01/01/2026; thay NĐ 13/2023).
>   - Thanh toán không tiền mặt: **NĐ 52/2024** (01/7/2024). Thuế nền tảng số: **NĐ 117/2025** (01/7/2025). Hóa đơn: NĐ 123/2020 sửa bởi **NĐ 70/2025** (01/6/2025). Ngưỡng thuế hộ KD **1 tỷ đ/năm**: **NĐ 141/2026** sửa NĐ 68/2026.
>   - TMĐT: **Luật TMĐT 122/2025/QH15** (hiệu lực 01/7/2026; chuyển tiếp đến hết 30/6/2027).
>   - Quảng cáo: **Luật 75/2025** (01/01/2026) + **NĐ 342/2025** (~15/02/2026); xử phạt theo NĐ 38/2021.
>   - Lý lịch tư pháp: **Luật 107/2025/QH15** (hiệu lực 01/7/2026) cấm yêu cầu Phiếu số 2, hạn chế cả Phiếu số 1.
>   - Internet/MXH: **NĐ 147/2024** (25/12/2024).

---

## ⚖️ Tóm tắt pháp lý (index — bấm vào mục để nhảy tới chi tiết)

> **Giải nghĩa nhanh:**
> - **DPIA** = *hồ sơ đánh giá tác động xử lý dữ liệu cá nhân* — bản tự lập mô tả: thu thập dữ liệu gì, để làm gì, lưu ở đâu/bao lâu, bảo vệ thế nào, rủi ro gì; phải gửi cho A05 (Cục An ninh mạng - Bộ Công an).
> - **Phiếu lý lịch tư pháp số 1** = chỉ ghi án tích **chưa được xóa** (bản "sạch", thường dùng xin việc); **số 2** = ghi **đầy đủ mọi án tích, kể cả án đã được xóa** (chi tiết hơn, lộ nhiều hơn). Luật mới **cấm yêu cầu nộp số 2** và **hạn chế cả số 1**.

**Dữ liệu cá nhân** (Luật 91/2025 + NĐ 356/2025)
- Hầu hết PII người hỗ trợ + dữ liệu y tế = **nhạy cảm** → consent tách theo mục đích, **lập DPIA + nộp A05 trong 60 ngày**; Elcare **không được miễn trừ startup**. → [B1](#b1), [B2](#b2)
- Consent dữ liệu y tế phải từ **chính bố mẹ** (không phải con đặt lịch - Vậy là bố mẹ phải tự dùng app? Thế thì khó rồi). → [B2](#b2)

**Lý lịch tư pháp** (Luật 107/2025, từ 01/7/2026): cấm yêu cầu **Phiếu số 2**, hạn chế cả **Phiếu số 1** → cần căn cứ pháp lý cụ thể. → [A1](#a1), [B1](#b1)

**Giữ tiền** (NĐ 52/2024): Care Wallet tự giữ tiền = cần giấy phép NHNN (vốn 50 tỷ) → **KHÔNG tự giữ**, dùng đối tác có license / escrow ngân hàng. → [C1](#c1)

**Hợp đồng & thuế**: rủi ro tái phân loại HĐLĐ (BLLĐ 2019 Đ13); thuế tùy dòng tiền — NĐ 117/2025 (nền tảng có thanh toán khấu trừ 5%+2%) hoặc TT 111/2013 (10%); ngưỡng hộ KD 1 tỷ/năm; đăng ký nền tảng TMĐT trung gian (Luật 122/2025). → [C2](#c2)

**B2B y tế** (Luật KCB Đ7.9): hoa hồng gắn việc điều hướng người bệnh = rủi ro "trục lợi". → [C2](#c2)

**Người tiêu dùng** (BVQLNTD 2023): gói auto-renewal phải báo trước + cho hủy dễ (Đ41/42); điều khoản miễn trừ trách nhiệm tính mạng/sức khỏe **vô hiệu** (Đ25). → [C2](#c2), [E2](#e2), [E3](#e3)

**Trách nhiệm & an toàn**:
- Elcare có thể bị quy **trách nhiệm liên đới** dù người hỗ trợ là freelancer (BLDS Đ600/597) → mua bảo hiểm. → [E1](#e1)
- ToS phải giới hạn phạm vi **phi y tế**, tránh bị quy "KCB trái phép" (Luật KCB). → [E2](#e2)
- Cấp cứu: **bắt buộc cứu giúp** (BLHS Đ132); sơ cứu cộng đồng được miễn điều kiện hành nghề (KCB Đ19k4); cơ sở y tế quyết định can thiệp khi chưa có người đại diện (Đ61k2). → [E3](#e3)

**Quảng cáo & SHTT**:
- Quảng cáo y tế chuyển **hậu kiểm** (Luật 75/2025 + NĐ 342/2025) → định vị phi y tế để tránh. → [G2](#g2)
- Nhãn hiệu **first-to-file**; "Elcare VN" đã tồn tại → tra cứu + nộp đơn sớm. → [G2](#g2)
- Review/đánh giá: nghĩa vụ gỡ nội dung vu khống (NĐ 147/2024; BLHS Đ155/156). → [B3](#b3)

> Tất cả mục **P0 cần luật sư VN review** trước khi áp dụng.

---

## A. Identity & Verification

<a id="a1"></a>
### A1. Phương án verify người hỗ trợ — ai làm việc verify
**Priority**: P0 | **Owner**: Legal + Tech + Ops | **Source**: Q3

> Người hỗ trợ phải qua kiểm duyệt: CCCD, ảnh chân dung, SĐT, địa chỉ, lý lịch tư pháp, chứng chỉ y tế, tài khoản ngân hàng chính chủ.

- Cơ chế verify:
  - Human reviewer (admin/ops team)?
  - AI (OCR + face match + liveness check)?
  - Bên thứ ba (VNPT eKYC, FPT.AI, Trusting Social)?
  - Hybrid: AI lọc trước → human duyệt cuối?
- Trade-off chi phí vs độ tin cậy vs tốc độ onboard.

**✅ TRẢ LỜI A1** · *góc pháp lý; chi tiết lưu trữ/consent xem B1*

**Kết luận:** Thu thập trọn bộ giấy tờ trên là **hợp pháp nếu** có consent hợp lệ + đúng mục đích, nhưng **phần lớn là dữ liệu cá nhân nhạy cảm** (ảnh CCCD, sinh trắc khuôn mặt, chứng chỉ y tế/sức khỏe, tài khoản ngân hàng, dữ liệu tội phạm) → nghĩa vụ cao (xem B1). Cơ chế giảm rủi ro pháp lý nhất là **Hybrid: eKYC bên thứ ba (AI OCR + face match + liveness) → human duyệt cuối**, KHÔNG tự lưu ảnh ID gốc.

**Cơ sở pháp lý:**
- eKYC bên thứ ba đóng vai **Bên xử lý dữ liệu** (data processor); Elcare là **Bên kiểm soát** chịu trách nhiệm chính → bắt buộc ký hợp đồng xử lý dữ liệu (DPA): [vai trò Bên kiểm soát/Bên xử lý](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/chong-lua-dao/65919/08-nguyen-tac-bao-ve-du-lieu-ca-nhan-theo-nghi-dinh-13-2023-nd-cp).
- Mô hình "upload → verify → xóa, chỉ giữ pass/fail + metadata" là best practice giảm bề mặt rủi ro nhưng không miễn nghĩa vụ Bên kiểm soát. Giải pháp eKYC thương mại tự nhận tuân thủ quy định BVDLCN: [VNPT eKYC](https://vnpt.vn/doanh-nghiep/san-pham-dich-vu/nen-tang-dinh-danh-dien-tu-vnpt-ekyc/).
- Lý lịch tư pháp: **dùng Phiếu số 1, không yêu cầu Phiếu số 2**; lưu ý từ **01/7/2026** việc yêu cầu LLTP bị hạn chế theo Luật 107/2025/QH15 — cần căn cứ pháp lý cụ thể (xem B1).

**Khuyến nghị Elcare:**
- Hybrid pipeline: eKYC vendor xử lý OCR/face/liveness và **trả về kết quả + metadata, không để Elcare lưu ảnh gốc**; human ops duyệt case nghi ngờ + chứng chỉ y tế.
- Chứng chỉ y tế & kinh nghiệm: verify chi tiết xem A2.
- Ký DPA với vendor; consent form ghi rõ vendor là bên xử lý.

**Cần làm rõ / luật sư xác nhận:** Quyết định vendor là Tech/Ops; phần pháp lý cốt lõi (consent nhạy cảm, DPIA, xóa hồ sơ ứng viên trượt) nằm ở **B1**.

---

### A2. Verify chứng chỉ y tế và kinh nghiệm chăm sóc
**Priority**: P1 | **Owner**: Ops + Product | **Source**: Q5

> Phân loại Basic / Care / Medical-trained Companion phụ thuộc vào chứng chỉ + kinh nghiệm, ảnh hưởng giá ca và badge hiển thị.

- Chứng chỉ y tế:
  - Upload ảnh → admin check thủ công?
  - Có API/cổng tra cứu của Bộ Y tế hoặc trường ĐH không?
  - Xử lý chứng chỉ fake thế nào?
- Kinh nghiệm chăm sóc (không có giấy tờ chính thức):
  - Reference từ nơi làm cũ?
  - Phỏng vấn?
  - Trial run với rating từ ca đầu?

**✅ TRẢ LỜI A2**

**Kết luận:** VN đã có hệ thống tra cứu hành nghề KCB quốc gia để verify tier Medical; văn bằng tra qua VN-NARIC/trường; chứng chỉ sơ cứu do Hội Chữ thập đỏ + đơn vị được cấp phép. Với kinh nghiệm không giấy tờ → combo **reference (≥2–3) + phỏng vấn có cấu trúc + background/hạnh kiểm + trial shift + rating** (mô hình Homage/Care.com/Papa/bTaskee). Dùng/làm bằng giả bị xử lý hình sự (Điều 341 BLHS — **cả người sử dụng**).

**Phân tích & dẫn chứng:**
- **Tra cứu giấy phép hành nghề KCB** (gồm bác sĩ, **điều dưỡng, y sĩ**): Hệ thống quản lý quốc gia ~850.000 người hành nghề, có giao diện tra cứu công khai tại [qlhanhnghekcb.gov.vn](https://qlhanhnghekcb.gov.vn/) ([nguồn baochinhphu](https://baochinhphu.vn/trien-khai-he-thong-quan-ly-quoc-gia-ve-hanh-nghe-va-kham-chua-benh-102251020194037847.htm)). *Không có API công khai verify hàng loạt → tra thủ công từng hồ sơ hoặc liên hệ Cục QLKCB.*
- **Tra cứu văn bằng**: [VN-NARIC](https://truyxuatvanbang.naric.edu.vn/) (Bộ GD&ĐT) + cổng từng trường; chắc nhất là xác minh tại trường cấp bằng.
- **Chứng chỉ sơ cấp cứu/CPR**: Hội Chữ thập đỏ + cơ sở được cấp phép theo [TT 17/2014/TT-BYT](https://luatvietnam.vn/y-te/thong-tu-17-2014-tt-byt-bo-y-te-87382-d1.html) (trên cơ sở [NĐ 03/2011](https://vanban.chinhphu.vn/default.aspx?pageid=27160&docid=98602)); hoặc chứng chỉ quốc tế AHA/BLS.
- **Bằng giả — Điều 341 BLHS**: làm giả hoặc **sử dụng** giấy tờ giả → phạt tiền 30–100tr / tù tới 3 năm (tăng nặng tới 7 năm): [nguồn](https://luathoangsa.vn/toi-lam-gia-su-dung-con-dau-tai-lieu-cua-co-quan-to-chuc-dieu-341-nd60036.html).
- **Verify kinh nghiệm (case quốc tế)**: [Care.com 3 cấp background check](https://www.care.com/about/safety/background-checks/) (background ≠ verify năng lực); [phỏng vấn có cấu trúc + reference](https://activatedinsights.com/articles/75-caregiver-interview-questions-for-hiring-the-right-applicants/); [Papa: re-check hằng năm](https://www.fiercehealthcare.com/health-tech/caregiving-tech-startup-papa-rolls-out-new-safety-security-measures-following-media); [Honor: đào tạo nền tảng + tuân thủ background/E-Verify](https://www.honorcare.com/honor-careers/caregiver-jobs/); VN — [bTaskee quy trình 4 bước](https://www.btaskee.com/kinh-nghiem-hay/quy-trinh-tuyen-dung-va-cham-soc-cac-chi-ong-giup-viec-nha-cua-btaskee/) (dùng giấy xác nhận hạnh kiểm).
- **Phân tầng**: [Homage – Basic/Intermediate/Specialised](https://www.homage.sg/caregiver-training/) (theo năng lực), [Care.com – CareCheck/Enhanced/Premium](https://www.care.com/about/safety/background-checks/care-com-background-check/) (theo mức verify, gắn badge).

**Khuyến nghị Elcare:**
- **3 tier ánh xạ rõ**: *Basic Companion* (đồng hành/di chuyển; verify CCCD + phỏng vấn + ≥2 reference) → *Care Companion* (thêm chứng chỉ sơ cứu/CPR + đào tạo nội bộ) → *Medical-trained Companion* (văn bằng điều dưỡng/y sĩ + giấy phép hành nghề tra trên cổng Bộ Y tế).
- Quy trình onboarding: định danh VNeID → đối chiếu CCHN (tier Medical) → đối chiếu văn bằng tại trường → reference ≥2–3 → phỏng vấn + tình huống khẩn cấp → **trial shift có giám sát + rating ca đầu**.
- **Badge minh bạch** cho gia đình (đã xác minh giấy phép/văn bằng/sơ cứu); đưa cam kết chống bằng giả vào hợp đồng (dẫn chế tài Điều 341); re-check định kỳ hằng năm.
- LLTP: lưu ý hạn chế từ 01/7/2026 (xem B1) — ưu tiên giấy xác nhận hạnh kiểm / để ứng viên tự cung cấp khi có căn cứ.

**Điểm cần quyết định / rủi ro:** chi phí vận hành verify thủ công (không có API); độ phủ/độ trễ dữ liệu hệ thống mới; **nếu Medical-trained Companion làm thủ thuật điều dưỡng (sonde/tiêm...) có thể rơi vào hành nghề KCB cần giấy phép — cần luật sư duyệt trước khi mở tier này**; chuẩn chứng chỉ sơ cứu chấp nhận + thời hạn làm lại.

---

## B. Data Privacy & PII

<a id="b1"></a>
### B1. Lưu trữ PII của người hỗ trợ
**Priority**: P0 | **Owner**: Legal + Tech | **Source**: Q1 + Q4 (merged)

> Việc thu thập + lưu trữ CCCD/hộ chiếu, SĐT, địa chỉ, lý lịch tư pháp tại VN phải tuân pháp luật bảo vệ dữ liệu cá nhân.

**Pháp lý**
- Quy định về thu thập, xử lý, lưu trữ dữ liệu cá nhân.
- Có cần đăng ký xử lý dữ liệu cá nhân nhạy cảm với Bộ Công an (Cục A05) không?
- Có cần xin lý lịch tư pháp không? Ai được quyền yêu cầu lý lịch tư pháp của ứng viên?
- Trách nhiệm pháp lý nếu data bị lộ.

**Phương án thay thế**
- Verify qua bên thứ ba (eKYC), KHÔNG tự lưu trữ ảnh ID — khả thi pháp lý?
- "Upload → verify → xóa" (chỉ giữ kết quả pass/fail + metadata) có hợp lệ không?
- Phân biệt scope "xử lý" vs "lưu trữ".

**✅ TRẢ LỜI B1**

**Khung áp dụng:** **Luật BVDLCN 91/2025/QH15 + NĐ 356/2025/NĐ-CP** (hiệu lực 01/01/2026; thay NĐ 13/2023).

**Kết luận:** Hợp pháp để thu thập nếu consent hợp lệ + đúng mục đích, nhưng **gần như toàn bộ PII cốt lõi của người hỗ trợ là dữ liệu nhạy cảm** → bắt buộc consent tách theo mục đích, lập **DPIA và nộp A05 trong 60 ngày**, và xóa hồ sơ ứng viên không được tuyển.

**Cơ sở pháp lý:**
- Luật 91/2025 (5 chương 39 điều) hiệu lực 01/01/2026: [Bộ Công an](https://bocongan.gov.vn/chinh-sach-phap-luat/bai-viet/luat-bao-ve-du-lieu-ca-nhan-chinh-thuc-co-hieu-luc-thi-hanh-tu-ngay-01-01-2026-1767186124); toàn văn: [chinhphu.vn](https://chinhphu.vn/?pageid=27160&docid=214590&classid=1&typegroupid=3). NĐ 356/2025 (5 chương 42 điều) bãi bỏ NĐ 13 tại Điều 42: [thuvienphapluat](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/102230/nghi-dinh-13-2023-nd-cp-ve-bao-ve-du-lieu-ca-nhan-het-hieu-luc-tu-01-01-2026).
- **Định nghĩa DLCN nhạy cảm** = Luật 91/2025 Điều 2 khoản 3; **danh mục chi tiết** = NĐ 356/2025 Điều 4 (sức khỏe, sinh trắc, dữ liệu tội phạm, **tài khoản/thẻ ngân hàng**, **ảnh CCCD**, vị trí, VNeID...). Chứng chỉ/bằng cấp y tế không phải mục riêng — chỉ nhạy cảm khi tiết lộ tình trạng sức khỏe: [phân tích danh mục NĐ 356](https://thuvienphapluat.vn/phap-luat/ho-tro-phap-luat/du-lieu-ca-nhan-nhay-cam-tu-01012026-khac-gi-so-voi-quy-dinh-cu-khi-xu-ly-du-lieu-ca-nhan-can-tuan--251479.html).
- **Consent** (Điều 9): tự nguyện, theo từng mục đích; im lặng ≠ đồng ý; cấm consent gộp; không tick sẵn: [bản dịch luatvietnam](https://english.luatvietnam.vn/dan-su/law-on-personal-data-protection-law-no-91-2025-qh15-405135-d1.html).
- **Tuyển dụng/lao động** (Điều 25 k1 điểm c): phải **xóa thông tin ứng viên không được tuyển** (trừ thỏa thuận khác) và xóa khi chấm dứt hợp tác: [Bộ Công an](https://bocongan.gov.vn/chinh-sach-phap-luat/bai-viet/bao-ve-du-lieu-ca-nhan-trong-mot-so-hoat-dong-1754989261).
- **DPIA (Điều 21) + chuyển dữ liệu xuyên biên giới (Điều 20)**: nộp 1 bản chính cho cơ quan chuyên trách (**A05 - Bộ Công an**) trong **60 ngày**; A05 thẩm định 15 ngày; thông báo vi phạm trong 72 giờ (Điều 23 k1): [hướng dẫn DPIA](https://privacycompliance.vn/vi/bai-viet-sach/danh-gia-tac-dong-xu-ly-du-lieu-ca-nhan-nghia-vu-bat-buoc-doi-voi-doanh-nghiep/), [QĐ 778/QĐ-BCA-A05](https://thuvienphapluat.vn/phap-luat/toan-van-quyet-dinh-778qdbcaa05-ve-thu-tuc-hanh-chinh-moi-va-bai-bo-trong-linh-vuc-bao-ve-du-lieu-c-256278.html).
- **Chế tài** (Điều 8 Luật 91/2025): tối đa **3 tỷ đ/tổ chức**; mua bán DLCN tới 10 lần khoản thu; chuyển xuyên biên giới trái phép tới **5% doanh thu năm trước**.
- **Lý lịch tư pháp**: Phiếu số 1 (án tích chưa xóa) cấp cho cá nhân + cơ quan/tổ chức phục vụ tuyển dụng; Phiếu số 2 (đầy đủ) chỉ cấp cho cơ quan tố tụng và chính chủ — Luật LLTP 2009: [phân biệt Phiếu 1/2](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/tu-van-phap-luat/58833/phan-biet-phieu-ly-lich-tu-phap-so-1-va-phieu-ly-lich-tu-phap-so-2-moi-nhat). **Luật 107/2025/QH15** (hiệu lực 01/7/2026) **cấm yêu cầu cá nhân cung cấp Phiếu số 2**, và **hạn chế cả Phiếu số 1** trừ trường hợp luật cho phép (vị trí liên quan quốc phòng, an ninh, trật tự, **sức khỏe cộng đồng**, hoặc bảo vệ nhóm yếu thế trong giao dịch dân sự/thương mại): [xaydungchinhsach.chinhphu.vn](https://xaydungchinhsach.chinhphu.vn/noi-dung-co-ban-cua-luat-sua-doi-bo-sung-mot-so-dieu-cua-luat-ly-lich-tu-phap-119260123091128088.htm), [luatvietnam](https://luatvietnam.vn/tin-van-ban-moi/cam-yeu-cau-ca-nhan-cung-cap-phieu-ly-lich-tu-phap-so-2-tu-01-7-2026-186-106052-article.html). Cấp Phiếu qua VNeID: [Cổng TTĐT CP](https://baochinhphu.vn/tu-01-10-cap-phieu-ly-lich-tu-phap-tren-ung-dung-vneid-toan-quoc-102241001162048512.htm).

**Khuyến nghị Elcare:**
1. Consent **tách theo mục đích**, form riêng cho dữ liệu nhạy cảm; lưu bằng chứng đồng ý ở định dạng kiểm chứng được (cấm pre-checked).
2. **LLTP**: cần căn cứ pháp lý cụ thể mới được yêu cầu (từ 01/7/2026); ưu tiên để ứng viên tự lấy qua VNeID rồi tự cung cấp; cân nhắc dùng giấy xác nhận hạnh kiểm.
3. **Lập DPIA + nộp A05 trong 60 ngày**; nếu cloud/eKYC đặt ngoài VN → thêm hồ sơ chuyển dữ liệu xuyên biên giới (Điều 20). Ưu tiên lưu trữ tại VN.
4. Ký DPA với eKYC vendor; "verify → xóa, giữ pass/fail + metadata" là best practice.
5. Chỉ định nhân sự/bộ phận BVDLCN. **Miễn trừ 5 năm cho startup KHÔNG áp dụng khi trực tiếp xử lý dữ liệu nhạy cảm / ≥100.000 chủ thể** → Elcare gần như chắc chắn không được miễn.

**Cần luật sư xác nhận:** căn cứ pháp lý để Elcare yêu cầu LLTP (dịch vụ chăm sóc có thuộc "sức khỏe cộng đồng" không); chứng chỉ y tế phân loại nhạy cảm hay cơ bản; điều kiện miễn trừ startup theo NĐ 356; nghị định xử phạt chuyên ngành chi tiết.

---

<a id="b2"></a>
### B2. Lưu trữ dữ liệu y tế của người thân
**Priority**: P0 | **Owner**: Legal + Product | **Source**: Q7 + Q8 (merged)

> Dữ liệu y tế thuộc nhóm "dữ liệu cá nhân nhạy cảm". Phức tạp thêm vì chủ thể dữ liệu (người thân được khám) không phải là user đặt lịch.

**Phạm vi dữ liệu**
- Báo cáo sau buổi khám (transactional): toa thuốc, hóa đơn, kết quả xét nghiệm/chụp chiếu, lời dặn bác sĩ, lịch sử khám.
- Hồ sơ người thân (persistent): tên, tuổi, SĐT, địa chỉ, bệnh nền, dị ứng thuốc, BHYT, lịch sử khám, lịch tái khám.

**Consent**
- User đặt lịch có quyền pháp lý tạo/lưu hồ sơ y tế cho bố mẹ không?
- Cần consent của người thân (chữ ký, OTP qua SĐT của họ) trước khi lưu hồ sơ?
- Người được khám là người lớn tuổi → consent flow thế nào khi họ không dùng app trực tiếp?
- Đăng ký với Bộ Công an A05 khi xử lý dữ liệu nhạy cảm?

**Retention**
- Khi người thân qua đời / không còn dùng dịch vụ → policy xóa/lưu thế nào?
- Phương án: chỉ lưu metadata + link ảnh encrypted, user giữ key.

**✅ TRẢ LỜI B2**

**Kết luận:** Dữ liệu y tế = **dữ liệu nhạy cảm**. **Consent phải đến từ chính chủ thể (bố mẹ)** — con cái không đương nhiên có quyền tạo/lưu hồ sơ y tế cho bố mẹ chỉ vì là người đặt lịch. Đây là rủi ro lõi của mô hình Elcare.

**Cơ sở pháp lý:**
- Y tế là dữ liệu nhạy cảm theo danh mục NĐ 356/2025: [điểm mới NĐ 356](https://luatvietnam.vn/dan-su/diem-moi-cua-nghi-dinh-356-2025-so-voi-nghi-dinh-13-2023-ve-bao-ve-du-lieu-ca-nhan-568-106269-article.html).
- Consent phải từ chủ thể (Luật 91/2025 Điều 9): [so sánh consent](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/96558/so-sanh-quy-dinh-ve-su-dong-y-cua-chu-the-du-lieu-tai-luat-bao-ve-du-lieu-2025-va-nghi-dinh-13-2023).
- **Ủy quyền** khi bố mẹ còn năng lực (BLDS 2015 Điều 138): [phân tích](https://luathoangsa.vn/dai-dien-theo-uy-quyen-dieu-138-nd66869.html). **Mất năng lực hành vi** cần quyết định Tòa (Điều 22); **giám hộ đương nhiên** (Điều 53 — vợ/chồng, rồi con): [Điều 53 BLDS](https://luatminhbach.vn/dieu-53-bo-luat-dan-su-2015.html).
- DPIA cho dữ liệu nhạy cảm + nộp A05 60 ngày (như B1): [hướng dẫn DPIA](https://privacycompliance.vn/vi/bai-viet-sach/danh-gia-tac-dong-xu-ly-du-lieu-ca-nhan-nghia-vu-bat-buoc-doi-voi-doanh-nghiep/).
- **Mã hóa ≠ khử nhận dạng:** dữ liệu **mã hóa vẫn là DLCN** (Luật 91/2025 Điều 12 khoản 1, vì giải mã được); chỉ **khử nhận dạng không hồi phục** (Điều 2 khoản 1) mới ra khỏi phạm vi Luật: [mã hóa vs khử nhận dạng](https://luatvietnam.vn/linh-vuc-khac/ma-hoa-du-lieu-ca-nhan-va-khu-nhan-dang-du-lieu-ca-nhan-la-gi-883-106460-article.html).

**Khuyến nghị Elcare:**
- **Tách 2 luồng consent theo năng lực hành vi:** (a) mặc định bố mẹ còn năng lực → consent trực tiếp của bố mẹ (OTP qua SĐT của chính bố mẹ / văn bản giấy ký tay) hoặc văn bản ủy quyền cho con; (b) chỉ khi có quyết định Tòa mất năng lực → con/người giám hộ ký thay (lưu giấy giám hộ). Không cho con tự tạo hồ sơ y tế chỉ bằng tài khoản con.
- Consent form ghi rõ loại dữ liệu (sức khỏe — nhạy cảm), từng mục đích, bên kiểm soát, quyền rút lại.
- Chính sách **xóa tự động** khi: hoàn tất mục đích / rút consent / người thân qua đời / ngừng dịch vụ.
- Mô hình "user giữ key, Elcare giữ ciphertext + metadata" tốt cho an ninh nhưng **vẫn là xử lý DLCN nhạy cảm** chừng nào metadata còn định danh hoặc Elcare còn truy cập được nội dung. Muốn thực sự giảm nghĩa vụ → hướng tới **khử nhận dạng**.

**Cần luật sư xác nhận:** cơ sở y tế có chấp nhận con thay mặt bố mẹ (còn năng lực) qua ủy quyền của Elcare hay cần công chứng; giao thoa với nghĩa vụ lưu hồ sơ bệnh án theo Luật KCB nếu Elcare nhận dữ liệu từ cơ sở y tế; **duyệt toàn bộ consent flow trước go-live** (đặc biệt OTP qua SĐT bố mẹ + mẫu ủy quyền).

---

<a id="b3"></a>
### B3. Phân quyền admin và audit log
**Priority**: P0 | **Owner**: Tech + Legal | **Source**: Q12

> Admin có access PII của user, người thân, người hỗ trợ — bao gồm CCCD, SĐT, dữ liệu y tế. Cần kiểm soát chặt.

- RBAC (role-based access control): không phải admin nào cũng xem được mọi field.
- Audit log: mọi access vào dữ liệu nhạy cảm phải log (ai, khi nào, xem gì).
- Admin ký NDA / cam kết bảo mật trước onboard.
- Exception flow cho "hỗ trợ khẩn cấp" (admin truy cập real-time location/SĐT thật) — document trong privacy policy + trigger condition.
- Quản lý đánh giá: review chứa lời chê cá nhân → moderation policy + defamation risk.

**✅ TRẢ LỜI B3**

**Kết luận:** RBAC + audit log + MFA + mã hóa + NDA nhân sự là **nghĩa vụ bắt buộc**, không chỉ best practice. Truy cập "khẩn cấp" có căn cứ hợp pháp (Luật 91/2025 Điều 19) nhưng phải kèm điều kiện kích hoạt rõ + ghi log + minh bạch trong privacy policy. Review chê cá nhân là **rủi ro defamation thật**, có nghĩa vụ gỡ theo thời hạn luật định.

**Cơ sở pháp lý:**
- Biện pháp bảo vệ (phân quyền giới hạn truy cập, ghi log, MFA, mã hóa, cam kết bảo mật với nhân sự) — NĐ 356/2025: [quy định chi tiết NĐ 356](https://luatvietnam.vn/thong-tin/nghi-dinh-356-2025-nd-cp-quy-dinh-chi-tiet-luat-bao-ve-du-lieu-ca-nhan-422896-d1.html).
- **Truy cập khẩn cấp** — Luật 91/2025 Điều 19: xử lý DLCN **không cần đồng ý** "để bảo vệ tính mạng, sức khỏe... trong trường hợp cấp bách", kèm nghĩa vụ giám sát/đánh giá rủi ro: [các trường hợp xử lý không cần đồng ý](https://lsvn.vn/cac-truong-hop-xu-ly-du-lieu-ca-nhan-khong-can-su-dong-y-cua-chu-the-tu-01-01-2026-a167690.html), [PLO](https://plo.vn/truong-hop-nao-xu-ly-du-lieu-ca-nhan-khong-can-su-dong-y-cua-chu-the-post888927.html).
- **Defamation/review:** quyền danh dự nhân phẩm BLDS Điều 34 ([nguồn](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/tu-van-phap-luat/54232/quyen-duoc-bao-ve-danh-du-nhan-pham-uy-tin-theo-bo-luat-dan-su-2015)); BLHS Điều 155 làm nhục ([nguồn](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/tu-van-phap-luat/43382/toi-lam-nhuc-nguoi-khac-theo-dieu-155-bo-luat-hinh-su)), Điều 156 vu khống ([nguồn](https://luatminhkhue.vn/toi-vu-khong-nguoi-khac-theo-dieu-156-bo-luat-hinh-su.aspx)); Luật ANM 2018 Điều 16 ([chinhphu.vn](https://vanban.chinhphu.vn/?pageid=27160&docid=206114)).
- **NĐ 147/2024:** gỡ/chặn nội dung vi phạm trong **24 giờ** khi cơ quan có thẩm quyền yêu cầu, **48 giờ** khi nhận khiếu nại người dùng: [nguồn](https://thuvienphapluat.vn/hoi-dap-phap-luat/tu-25122024-facebook-phai-go-bo-noi-dung-vi-pham-trong-vong-24-gio-138039181.html).

**Khuyến nghị Elcare:**
1. RBAC least-privilege; dữ liệu nhạy cảm (CCCD, y tế, sinh trắc) chỉ mở cho role cần thiết.
2. **Audit log bất biến** mọi truy cập PII (ai / xem của ai / khi nào / lý do / IP-thiết bị); admin không tự xóa/sửa log; log riêng mọi lần kích hoạt "khẩn cấp".
3. **MFA** bắt buộc cho admin; mã hóa PII at-rest + in-transit.
4. **NDA/cam kết bảo mật** với mọi nhân sự chạm PII (admin, support, dev).
5. Tính năng **"break-glass"**: chỉ kích hoạt khi có sự kiện cấp bách thật (SOS, mất liên lạc kéo dài), bắt nhập lý do, tự ghi log + cảnh báo + review sau; nêu trong privacy policy (căn cứ Điều 19).
6. Moderation: cơ chế report; gỡ/ẩn trong **48h** khi user khiếu nại, **24h** khi cơ quan yêu cầu; lưu log nội dung gốc + quyết định; ToS buộc người đăng tự chịu trách nhiệm, cấm vu khống/làm nhục; phân biệt "đánh giá chất lượng" (được phép) vs "công kích/bịa đặt cá nhân" (gỡ).

**Cần luật sư xác nhận:** nghĩa vụ ghi log chi tiết của NĐ 356 áp dụng chung cho nền tảng như Elcare ở mức nào; ranh giới "trường hợp cấp bách" của Điều 19; mức độ trách nhiệm liên đới của nền tảng với review do user đăng.

---

## C. Payment & Finance

<a id="c1"></a>
### C1. Care Wallet và escrow
**Priority**: P0 | **Owner**: Legal + Finance + Tech | **Source**: Q6

> User nạp trước khoản dự kiến vào ví ca khám. Người hỗ trợ dùng để thanh toán viện phí/thuốc, sau ca đối soát hóa đơn và hoàn dư.

**Pháp lý giữ tiền**
- Có cần giấy phép ví điện tử / trung gian thanh toán của NHNN không?
- Tích hợp qua ví thứ ba có sẵn license (MoMo, ZaloPay, VNPay, ShopeePay)?
- Hay dùng escrow account qua ngân hàng đối tác?

**Đối soát hóa đơn**
- AI (OCR) tự extract số tiền hay human review?
- AI xử lý hóa đơn viết tay / mờ / nhiều dòng thế nào?
- Threshold nào thì cần human verify (chênh lệch > X% hoặc số tiền > Y)?
- Quy trình dispute khi user không đồng ý với hóa đơn?

**✅ TRẢ LỜI C1** · *phần pháp lý giữ tiền; OCR/đối soát là Tech/Ops*

**Kết luận:** Care Wallet giữ tiền nạp trước của user **về bản chất là tiền điện tử/ví điện tử** theo NĐ 52/2024 → nếu Elcare tự vận hành, **gần như chắc chắn phải có Giấy phép trung gian thanh toán của NHNN** (vốn điều lệ tối thiểu **50 tỷ** + điều kiện kỹ thuật/nhân sự) — không khả thi cho startup giai đoạn đầu. **Hướng đi: KHÔNG tự giữ tiền** — dùng ví/cổng bên thứ ba đã có license, hoặc escrow do ngân hàng quản lý.

**Cơ sở pháp lý:**
- **NĐ 52/2024/NĐ-CP** (hiệu lực 01/7/2024, thay NĐ 101/2012): [toàn văn](https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Nghi-dinh-52-2024-ND-CP-thanh-toan-khong-dung-tien-mat-427855.aspx).
- **Định nghĩa tiền điện tử/ví điện tử** (Điều 3): "giá trị tiền VND lưu trữ trên phương tiện điện tử... đối ứng với số tiền khách trả trước" → khớp Care Wallet: [quy định tiền điện tử NĐ 52/2024](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/64212/quy-dinh-moi-nhat-ve-tien-dien-tu-nghi-dinh-52-2024-nd-cp).
- **Điều kiện cấp phép** (Điều 22): vốn tối thiểu 50 tỷ cho ví điện tử/thu hộ-chi hộ/cổng thanh toán: [các dịch vụ TGTT & điều kiện](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/64110/cac-dich-vu-trung-gian-thanh-toan-va-dieu-kien-cung-ung-dich-vu-theo-nghi-dinh-52-2024-nd-cp), [baochinhphu.vn](https://baochinhphu.vn/dieu-kien-cung-ung-dich-vu-trung-gian-thanh-toan-102240521161931253.htm).
- **Cung ứng TGTT không phép = hành vi bị cấm** (Điều 8): [VNBA](https://vnba.org.vn/vi/mot-so-quy-dinh-moi-ve-thanh-toan-khong-dung-tien-mat-15247.htm). Chế tài: **NĐ 88/2019 (sửa bởi 143/2021) Điều 27 khoản 5**, phạt **150–250 triệu với cá nhân → tổ chức gấp đôi = 300–500 triệu** (Điều 3 k3): [toàn văn NĐ 88/2019](https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Nghi-dinh-88-2019-ND-CP-xu-phat-vi-pham-hanh-chinh-trong-linh-vuc-tien-te-va-ngan-hang-428666.aspx).
- **Escrow qua ngân hàng** có tồn tại thực tế (NĐ 52/2024 cũng cho phong tỏa tài khoản theo thỏa thuận): [BIDV Escrow](https://bidv.com.vn/vn/doanh-nghiep/san-pham-dich-vu/tai-khoan-tien-gui/quan-ly-tk-escrow), [4 trường hợp phong tỏa từ 01/7/2024](https://xaydungchinhsach.chinhphu.vn/4-truong-hop-phong-toa-tai-khoan-thanh-toan-tu-1-7-119240521063558767.htm).

**Khuyến nghị Elcare:**
1. **KHÔNG tự giữ số dư tiền khách trong "ví Elcare".**
2. **Ưu tiên: thu hộ–chi hộ qua đối tác có license** (MoMo/VNPay/ZaloPay/ShopeePay) — tiền nằm trong hệ thống đối tác được cấp phép, Elcare là merchant/nền tảng kết nối: [MoMo Developers](https://developers.momo.vn/v3/vi/docs/payment/guides/payment-with-aio/).
3. **Hoặc escrow do NGÂN HÀNG quản lý**: tiền phong tỏa tại ngân hàng, giải ngân theo điều kiện ca khám/đối soát.
4. Nguyên tắc: **Elcare không bao giờ là chủ sở hữu số dư tiền khách**.
5. Tham vấn sớm luật sư fintech + pháp chế đối tác thanh toán/ngân hàng; nếu cần, hỏi ý kiến NHNN trước go-live.

**Cần luật sư xác nhận:** ranh giới "giữ tiền hộ/escrow" vs "cung ứng dịch vụ ví/thanh toán" (chưa có quy định minh thị); ngay cả qua đối tác, nếu Elcare điều phối dòng tiền nhiều bên vẫn có thể bị xem là "hỗ trợ thu hộ/chi hộ" (cũng cần phép) → làm rõ vai trò hợp đồng; rủi ro hình sự nếu mất/chiếm dụng tiền khách (lừa đảo/lạm dụng tín nhiệm); KYC/AML.

---

<a id="c2"></a>
### C2. Doanh thu, hoa hồng, hợp đồng người hỗ trợ và thuế
**Priority**: P0 | **Owner**: Legal + Finance + Business | **Source**: Q10

> 4 nguồn doanh thu: phí dịch vụ theo ca, phí nền tảng (hoa hồng 15–25%), gói Elcare Family, B2B Parent Care Benefit.

**Pricing & take-home**
- Hoa hồng 15–25% trừ vào thu nhập người hỗ trợ hay cộng vào giá user trả?
- Take-home người hỗ trợ sau hoa hồng + thuế — có cạnh tranh được với Grab/Be/gia sư?
- Pricing fixed hay dynamic (surge giờ peak, ngày lễ)?
- Khoảng cách giá Basic / Care / Medical-trained Companion — chênh bao nhiêu %?
- Elcare Family: monthly/annual? Bao nhiêu lượt miễn phí? Vượt quota tính giá nào?

**Hợp đồng với người hỗ trợ**
- Phân loại hợp đồng dịch vụ vs hợp đồng lao động — sai → truy thu BHXH/BHYT/BHTN + phạt (vấn đề Grab/Be/Gojek đang vướng).
- Người hỗ trợ làm thường xuyên có bị coi là người lao động theo BLLĐ 2019?
- Ký HĐ dịch vụ điện tử thế nào, lưu ở đâu?

**Thuế**
- Khấu trừ TNCN 10% tại nguồn với chi trả ≥ 2tr/lần cho cá nhân không có HĐLĐ (Thông tư 111/2013).
- Elcare có nghĩa vụ kê khai/nộp thay người hỗ trợ không?
- Hóa đơn VAT cho B2B (NĐ 123/2020 + TT 78/2021).

**Đăng ký ngành nghề**
- Đăng ký ngành nghề "dịch vụ trung gian" cho mô hình hoa hồng.
- Nếu có Medical-trained Companion → cần giấy phép dịch vụ liên quan y tế?

**Consumer protection & B2B**
- Gói thành viên auto-renewal: Luật BVQLNTD 2023 yêu cầu disclosure rõ + opt-out dễ.
- B2B với bệnh viện: Luật KCB 2023 + NĐ 96/2023 có quy định về quảng cáo/giới thiệu dịch vụ y tế. App "dắt mối" có vi phạm? Có kickback?

**✅ TRẢ LỜI C2** · *(pricing/take-home là Business; dưới đây là pháp lý hợp đồng, thuế, đăng ký, B2B)*

**1) Hợp đồng người hỗ trợ — RỦI RO LỚN NHẤT.** BLLĐ 2019 **Điều 13 khoản 1**: dù gọi tên khác, nếu có "việc làm có trả công + sự quản lý, điều hành, giám sát" thì **bị coi là HĐLĐ** → truy thu BHXH/BHYT/BHTN + phạt. Người hỗ trợ làm thường xuyên, bị thuật toán điều phối/chấm điểm/phạt hủy có nguy cơ cao bị tái phân loại. Tiền lệ Grab/Be tại VN vẫn là **vùng xám chưa có bản án dứt điểm**.
- Nguồn: [Điều 13 BLLĐ 2019](https://thuvienphapluat.vn/lao-dong-tien-luong/hop-dong-lao-dong-co-ten-goi-khac-hay-khong-29394.html); [vụ tài xế công nghệ](https://nld.com.vn/tai-xe-xe-cong-nghe-doi-tac-kinh-doanh-hay-nguoi-lao-dong-19624052909435233.htm); hậu quả trốn đóng — [Luật BHXH 2024](https://pbgdpl.camau.gov.vn/luat-bao-hiem-xa-hoi-nam-2024-bo-sung-quy-dinh-xu-ly-hanh-vi-cham-dong-tron-dong-bhxh-bat-buoc.5549).
- HĐ điện tử + chữ ký số hợp lệ theo **Luật GDĐT 2023** (hiệu lực 01/7/2024): [nguồn](https://thuvienphapluat.vn/van-ban/Cong-nghe-thong-tin/Luat-Giao-dich-dien-tu-2023-20-2023-QH15-513347.aspx).
- *Khuyến nghị:* soạn HĐ dịch vụ tránh dấu hiệu HĐLĐ (không ca/giờ cố định bắt buộc, không kỷ luật theo nội quy lao động, không trả "lương" định kỳ; người hỗ trợ tự nhận/từ chối). Giảm rủi ro chứ không miễn nhiễm.

**2) Thuế.** Nghĩa vụ **phụ thuộc dòng tiền**:
- Nếu khách thanh toán **qua Elcare** (ví/cổng/Elcare giữ rồi trả) → Elcare là **nền tảng có chức năng thanh toán** → theo **NĐ 117/2025/NĐ-CP** (hiệu lực 01/7/2025) phải **khấu trừ + kê khai + nộp thay**: dịch vụ **GTGT 5% + TNCN 2%** (cá nhân cư trú, Điều 5) mỗi giao dịch: [baochinhphu.vn](https://baochinhphu.vn/quy-dinh-quan-ly-thue-doi-voi-ho-ca-nhan-kinh-doanh-tren-nen-tang-thuong-mai-dien-tu-102250611153921023.htm), [ATA Legal](https://ata-legal.com/nghi-dinh-117-2025-nd-cp-quan-ly-thue-doi-voi-ho-va-ca-nhan-hoat-dong-kinh-doanh-tren-nen-tang-thuong-mai-dien-tu-va-nen-tang-so).
- Nếu khách trả **thẳng người hỗ trợ**, Elcare chỉ thu hoa hồng → người hỗ trợ tự kê khai; nếu Elcare trả thù lao cho người hỗ trợ → khấu trừ **10% TNCN** với chi trả ≥ 2tr/lần (**TT 111/2013 điểm i khoản 1 Điều 25**): [nguồn](https://thuvienphapluat.vn/van-ban/Thue-Phi-Le-Phi/Thong-tu-111-2013-TT-BTC-Huong-dan-Luat-thue-thu-nhap-ca-nhan-va-Nghi-dinh-65-2013-ND-CP-205356.aspx).
- **Hóa đơn GTGT điện tử** cho phần hoa hồng: NĐ 123/2020 + TT 78/2021, sửa bởi **NĐ 70/2025** (hiệu lực 01/6/2025): [NĐ 70/2025](https://baochinhphu.vn/nhung-noi-dung-moi-cua-nghi-dinh-so-70-2025-nd-cp-ve-hoa-don-chung-tu-102250903091616929.htm).
- Ngưỡng doanh thu chịu thuế hộ/cá nhân kinh doanh **1 tỷ đ/năm từ 01/01/2026** (NĐ 141/2026/NĐ-CP sửa NĐ 68/2026/NĐ-CP): [baochinhphu.vn](https://baochinhphu.vn/chinh-thuc-nang-nguong-chiu-thue-voi-ho-kinh-doanh-len-01-ty-dong-nam-ap-dung-tu-1-1-2026-102260429185517215.htm).

**3) Đăng ký ngành nghề + sàn TMĐT.** Elcare gần như chắc chắn là **nền tảng TMĐT trung gian** → phải **đăng ký** (không chỉ thông báo) với Bộ Công Thương. Hiện đến 30/6/2026 theo NĐ 52/2013 + 85/2021; từ **01/7/2026** theo **Luật TMĐT 122/2025** (chủ nền tảng phải là pháp nhân, đăng ký trước khi vận hành — Điều 14; chuyển tiếp đến hết 30/6/2027).
- Nguồn: [NĐ 52/2013](https://vanban.chinhphu.vn/default.aspx?pageid=27160&docid=167457) (Điều 52 thông báo / Điều 54 đăng ký), [NĐ 85/2021](https://vanban.chinhphu.vn/default.aspx?pageid=27160&docid=204191), [Luật 122/2025](https://vanban.chinhphu.vn/?pageid=27160&docid=216503&classid=1&orggroupid=1); mã ngành theo [QĐ 27/2018](https://vanban.chinhphu.vn/?pageid=27160&docid=194154) (cân nhắc 4610 môi giới + dịch vụ hỗ trợ + chăm sóc — luật sư chốt).

**4) B2B y tế — VÙNG RỦI RO CAO.** Luật KCB 2023 **Điều 7 khoản 9** cấm "gợi ý chuyển người bệnh tới cơ sở KCB khác... **nhằm trục lợi**". Mô hình "dắt mối gia đình đến bệnh viện rồi nhận hoa hồng" có thể bị quy trục lợi nếu hoa hồng gắn với điều hướng người bệnh.
- Nguồn: [toàn văn Luật 15/2023](https://xaydungchinhsach.chinhphu.vn/toan-van-luat-15-2023-qh15-kham-benh-chua-benh-119231127164453959.htm), [NĐ 96/2023](https://vanban.chinhphu.vn/?pageid=27160&docid=209491).
- *Khuyến nghị:* tránh cấu trúc hoa hồng gắn trực tiếp với việc giới thiệu từng người bệnh đến một cơ sở; nếu hợp tác B2B thì tài liệu hóa rõ bản chất (phí nền tảng/marketing), không phải "phí giới thiệu người bệnh".

**5) Gói auto-renewal (consumer protection).** Luật BVQLNTD 2023 (hiệu lực 01/7/2024) coi gói định kỳ là "hợp đồng dịch vụ liên tục": báo trước **≥3 ngày làm việc** khi ngừng dịch vụ (Điều 41 k3) và **≥7 ngày làm việc** trước khi hết hạn về thanh toán tiếp/ngày hết hạn (Điều 42 k2); người tiêu dùng được **đơn phương chấm dứt bất kỳ lúc nào** (Điều 42 k3).
- Nguồn: [toàn văn Luật 19/2023](https://vanban.chinhphu.vn/?pageid=27160&docid=208363); kiểm soát hợp đồng mẫu (Điều 23–28) — [MoIT](https://moit.gov.vn/tin-tuc/bao-chi-voi-nguoi-dan/nhung-diem-moi-cua-luat-bao-ve-quyen-loi-nguoi-tieu-dung-2023-trong-kiem-soat-hop-dong-theo-mau-dieu-kien-giao-dich-chun.html). Kiểm tra **QĐ 07/2024/QĐ-TTg** xem dịch vụ Elcare có buộc đăng ký hợp đồng mẫu không.

**Cần luật sư xác nhận:** **mô hình dòng tiền** (quyết định nghĩa vụ thuế: NĐ 117 vs TT 111 vs tự kê khai); mức độ "giám sát/điều hành" thực tế có cấu thành HĐLĐ; mã ngành 4 số; ranh giới "giới thiệu hợp pháp" vs "trục lợi điều hướng người bệnh" (Điều 7.9 KCB) — **bắt buộc luật sư y tế review cấu trúc B2B**; QĐ 07/2024.

---

## D. Workflow & Operations

### D1. Workflow steps và status confirmation
**Priority**: P1 | **Owner**: Product + Ops | **Source**: Q2

- Template steps cho từng loại ca (tái khám / xét nghiệm / vaccine / khám tổng quát)?
- Người hỗ trợ có được thêm/bớt bước trong quá trình thực hiện?
- Cách đánh dấu 1 bước "đã hoàn thành":
  - User confirm, hay người hỗ trợ tự bấm complete?
  - Cần evidence (ảnh, GPS, chữ ký)?
- Ai đánh dấu ca hoàn tất (completed)?
  - Người hỗ trợ → user có quyền dispute không?
  - User → người hỗ trợ chờ bao lâu? Auto-complete sau X giờ?

**✅ TRẢ LỜI D1**

**Kết luận:** Pattern chuẩn = **template theo loại ca + checklist bắt buộc đóng ca** (field service); **worker tự bấm hoàn thành + auto-gắn evidence/GPS/timestamp** cho bước nhạy cảm (không bắt khách bấm từng bước); **hoàn tất ca: worker submit → khách có cửa sổ xác nhận → auto-confirm sau 24–48h nếu im lặng** (kèm reminder + nút dispute ngay tại đó). Gánh nặng audit đặt lên phía worker, không lên khách.

**Phân tích & dẫn chứng:**
- Template + checklist ép hoàn thành trước khi đóng job (tạo audit trail): [ServiceTitan best practice](https://www.servicetitan.com/guides/field-service-management/best-practice). Tách 2 log: thay đổi cấu hình/template vs thay đổi trạng thái — [Salesforce Audit Trail vs Field History](https://www.salesforceben.com/field-history-tracking-vs-setup-audit-trail-monitoring-changes-in-salesforce/).
- Home care (EVV) — case sát Elcare nhất: caregiver clock-in/out tự bấm + **tự động GPS + timestamp + geofence**, bắt buộc 6 trường mỗi visit, chống "buddy punching": [Timeero EVV](https://timeero.com/post/evv-system-what-home-care-agencies-need-to-know).
- Evidence khi nào: proof-of-delivery (ảnh, chữ ký, GPS, timestamp) hợp lệ khi có audit trail tin cậy: [Upper – POD](https://www.upperinc.com/guides/what-is-proof-of-delivery/). Giữ mọi log trên platform để làm bằng chứng dispute: [TaskRabbit ToS](https://support.taskrabbit.com/hc/en-us/articles/360008913792-Taskrabbit-Global-Terms-of-Service).
- Auto-confirm khi khách im lặng: [TaskRabbit charge thẻ trong 24h sau khi Tasker submit invoice](https://support.taskrabbit.com/hc/en-us/articles/204411560-How-Do-I-Pay-My-Tasker); [AliExpress auto-confirm khi hết hạn bảo vệ](https://alixblog.com/en/confirm-order-received-aliexpress/); nguyên tắc escrow auto-release + reminder chủ động + đường dispute rõ tại bước confirm: [Lowcode – escrow marketplace](https://www.lowcode.agency/blog/escrow-split-payment-systems-in-marketplaces).

**Khuyến nghị Elcare:**
1. **Template theo loại ca** (tái khám/xét nghiệm/vaccine/tổng quát): step bắt buộc (không xóa được, chỉ skip kèm lý do) vs step tùy chọn. Worker thêm/bớt step phụ → ghi vào **change log riêng** (ai/khi nào/gì).
2. **Hoàn thành 1 step = worker bấm + auto metadata** (GPS, timestamp); **bắt buộc evidence (ảnh/chữ ký) cho step nhạy cảm**: "đã gặp người bệnh", "đã lấy thuốc/kết quả", "đã đưa về nhà". Không bắt khách xác nhận từng step.
3. **Geofence quanh nhà/bệnh viện/nhà thuốc** cho clock-in/out; cảnh báo nếu vị trí lệch xa (ca đi nhiều điểm → cần geofence đa điểm).
4. **Hoàn tất ca**: worker bấm "hoàn tất" → trạng thái `pending_confirmation`; khách có **24–48h** xác nhận; hết hạn im lặng → **auto-confirm + release payment**. Reminder chủ động (push/Zalo/SMS); nút "Xác nhận" và "Báo cáo vấn đề" cạnh nhau.
5. **Dispute**: mở trong cửa sổ confirm (+ grace period sau release) → freeze payout, ops review dựa trên evidence sẵn có.
6. **Immutable log** cho mọi chuyển trạng thái step + ca.

**Điểm cần quyết định / rủi ro:** độ dài cửa sổ auto-confirm (24/48/72h — khách lớn tuổi phản hồi chậm → cân nhắc grace period dispute sau release); có bắt **chữ ký người nhà tại chỗ** không (bằng chứng mạnh nhất nhưng tăng ma sát); mức tự do sửa template của worker; thiết kế GPS đa điểm; tính pháp lý e-signature + lưu dữ liệu y tế theo luật VN.

---

### D2. Xác nhận pickup người thân bằng OTP
**Priority**: P1 | **Owner**: Product + Tech | **Source**: Q13

> Cơ chế chống giả mạo + audit cho bước đón người thân.

- Chọn OTP 4–6 số làm primary. App gen code → user đọc cho người hỗ trợ → nhập vào app.
- Code expire không? Logic regenerate?
- Nhập sai N lần → khóa tạm + escalate admin?
- Fallback cho người thân lớn tuổi không có smartphone / không đọc được code?
- Evidence kèm theo: selfie người hỗ trợ + người được đón, GPS check pickup location?
- Override khi đón ở địa điểm khác địa chỉ đăng ký?
- Privacy: selfie là dữ liệu sinh trắc → consent + retention.

**✅ TRẢ LỜI D2**

**Kết luận:** Dùng **OTP 6 số** (không phải 4 — theo NIST), **TTL 5–10 phút, dùng 1 lần**, **khóa sau 5 lần sai** (chặt hơn trần 100 của NIST, học Uber). Luồng "app gen → người già/người nhà đọc → người hỗ trợ nhập" là chuẩn ngành (Uber/Amazon). **Bắt buộc thiết kế fallback** cho người già không smartphone. **Selfie khuôn mặt = dữ liệu sinh trắc nhạy cảm** → mặc định KHÔNG bật; nếu cần thì consent riêng + retention ngắn + DPIA (xem B1/B2).

**Phân tích & dẫn chứng:**
- **Chuẩn OTP** — NIST 800-63B rev4: OTP ≥ **6 chữ số**; hợp lệ tối đa **10 phút**, chấp nhận **1 lần**; secret < 64 bit **bắt buộc rate-limit**, khóa sau tối đa 100 lần sai: [NIST 800-63B](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/). Account lockout + exponential backoff: [OWASP Auth](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [OWASP MFA](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html).
- **Pickup PIN thực tế**: [Uber PIN 4 số, 5 lần thử](https://www.uber.com/us/en/blog/pin-verification-drivers/); [Lyft PIN](https://help.lyft.com/hc/en-us/driver/articles/8674172880-pin-verification-for-drivers); [Amazon delivery OTP 6 số + fallback "2 số cuối SĐT"](https://www.amazon.com/gp/help/customer/display.html?nodeId=GXHYX22CS752PLE3); [NEMT — chữ ký điện tử + EVV (sát Elcare nhất)](https://www.hibambi.com/blog/automated-trip-verification-nemt-companies); [đón trẻ — authorized pickup list + photo ID](https://www.childcarelaw.org/content/know-the-law-about-who-may-pick-up-a-child-from-child-care-in-california/).
- **Fallback người già**: QR có rào cản với người già/khuyết tật → cần nhiều phương thức ([Section508](https://www.section508.gov/blog/accessibility-bytes/qr-codes/)); caregiver attestation cho người không giấy tờ ([NEMT 2026](https://elitemedfinancials.com/how-to-book-nemt-patient-guide-2026/)).
- **GPS spoofing là rủi ro thật** → GPS chỉ là tín hiệu phụ trợ, không phải bằng chứng tuyệt đối: [SHIELD](https://shield.com/blog/how-fraudsters-take-advantage-of-ride-hailing-app-how-to-protect-it).
- **Sinh trắc = nhạy cảm** (Luật 91/2025 + NĐ 356/2025): consent cụ thể theo từng mục đích, **cấm consent gộp**: [Rouse VN PDPL](https://rouse.com/insights/news/2025/vietnam-s-new-personal-data-protection-law-what-businesses-need-to-know), [Tilleke VN PDPL](https://www.tilleke.com/insights/vietnams-new-personal-data-protection-law-a-closer-look/). (Thu thập tối thiểu + xóa sớm sau đối chiếu là best practice nên áp dụng.)

**Khuyến nghị Elcare:**
- **OTP 6 số**, TTL 5–10 phút, single-use, regenerate khi quá hạn (vô hiệu mã cũ); khóa sau **5 lần sai** → buộc regenerate/fallback; sinh bằng CSPRNG, không log plaintext.
- **Chống chia sẻ code**: ràng OTP vào đúng booking + đúng người hỗ trợ được assign + cửa sổ thời gian hẹp.
- **Fallback nhiều tầng**: (1) đảo chiều — người hỗ trợ cho người nhà quét QR phía mình; (2) người nhà confirm từ xa qua app/SMS link; (3) tổng đài Elcare xác minh thủ công; (4) đối chiếu 2 số cuối SĐT. Mọi nhánh ghi audit.
- **GPS = tín hiệu phụ** (chỉ flag bất thường khi đón lệch địa chỉ đăng ký); cho phép override kèm lý do + ghi log.
- **Selfie**: mặc định KHÔNG bật; nếu cần ưu tiên selfie **người hỗ trợ** (định danh nhân viên, ít nhạy cảm hơn). Nếu thu ảnh khuôn mặt người được đón → consent riêng (không gộp ToS), retention ngắn (xóa sau X giờ/chỉ giữ hash), mã hóa + log truy cập, **làm DPIA**.
- Giáo dục người dùng: "chỉ đọc code khi người hỗ trợ đã đến tận nơi" (chống social engineering xin OTP qua điện thoại).

**Điểm cần quyết định / rủi ro:** 4 vs 6 số (chọn 6); số lần thử + cooldown cụ thể (người già dễ nhập sai); **có lưu selfie khuôn mặt không — quyết định pháp lý + rủi ro lớn nhất, khuyến nghị mặc định KHÔNG**; chi tiết NĐ 356 về retention sinh trắc.

---

## E. Safety & Liability

<a id="e1"></a>
### E1. Bảo hiểm trách nhiệm
**Priority**: P1 (defer post-MVP nếu volume thấp, nhưng phải có trước scale) | **Owner**: Legal + Business | **Source**: Q14

> BLDS 2015 Đ.600 + Luật BVQLNTD 2023: Elcare có thể bị quy trách nhiệm liên đới khi xảy ra sự cố, dù người hỗ trợ là freelancer.

- Có cần mua bảo hiểm trách nhiệm cho từng ca không?
- Phạm vi cover: thiệt hại tính mạng/sức khỏe người thân, tai nạn lao động người hỗ trợ, mất mát tài sản/tiền tạm ứng?
- Nhà bảo hiểm phù hợp ở VN (Bảo Việt, PVI, Bảo Minh, MIC)?
- Chi phí bảo hiểm tính vào giá ca hay phí Elcare?
- B2B partner có yêu cầu chứng nhận bảo hiểm trách nhiệm trước khi ký không?
- Threshold volume nào thì bắt buộc mua?

**✅ TRẢ LỜI E1**

**Kết luận:** Rủi ro liên đới là **THẬT** — dán nhãn "freelancer" KHÔNG tự loại trừ trách nhiệm; tòa xét bản chất quan hệ. Nên mua bảo hiểm **3 lớp** và đặt là điều kiện bắt buộc để người hỗ trợ nhận việc. Không hãng nào niêm yết phí công khai → phải xin báo giá.

**Cơ sở pháp lý:**
- **BLDS 2015 Điều 600** (bồi thường do người làm công gây ra **trong khi thực hiện công việc được giao**) — "người làm công" hiểu rộng, không cần HĐLĐ; mô hình Elcare matching/định giá/quản lý chất lượng dễ bị xem là "giao việc": [toàn văn BLDS](https://vanban.chinhphu.vn/default.aspx?pageid=27160&docid=183188), [phân tích Điều 600](https://thuvienphapluat.vn/phap-luat-doanh-nghiep/bai-viet/nguoi-lam-cong-nguoi-hoc-nghe-gay-ra-thiet-hai-thi-ai-phai-boi-thuong-439.html). **Điều 597** (trách nhiệm pháp nhân) khi người hỗ trợ là "người của pháp nhân".
- **Luật BVQLNTD 2023** mở rộng trách nhiệm sản phẩm/dịch vụ khuyết tật sang tổ chức trung gian + trách nhiệm trong giao dịch trên không gian mạng: [điểm mới](https://luatvietnam.vn/linh-vuc-khac/diem-moi-cua-luat-bao-ve-quyen-loi-nguoi-tieu-dung-883-94849-article.html).
- Sản phẩm bảo hiểm VN: **trách nhiệm công cộng/bên thứ ba** ([PVI](https://www.pvi.com.vn/vi/products/business/public-liability)), **tai nạn con người 24/24** cho người hỗ trợ ([Bảo Minh](https://tructuyen.baominh.vn/quy-tac-bao-hiem-tai-nan-2424.html)). Ngoài ra còn các sản phẩm trách nhiệm nghề nghiệp + trách nhiệm chủ lao động (xin báo giá từ PVI/Bảo Việt/Bảo Minh/MIC).

**Khuyến nghị Elcare:**
- Mua **3 lớp**: (a) trách nhiệm công cộng/bên thứ ba (rủi ro với người thân & gia đình); (b) tai nạn con người 24/24 (bảo vệ người hỗ trợ); (c) cân nhắc trách nhiệm nghề nghiệp.
- Xin báo giá từ PVI + Bảo Việt + Bảo Minh + MIC theo hạn mức + số người hỗ trợ; đặt bảo hiểm là **điều kiện bắt buộc** nhận việc.
- B2B partner (bệnh viện) thường yêu cầu chứng nhận bảo hiểm trước khi ký — chuẩn bị sẵn.

**Cần luật sư xác nhận:** Điều 600/597 có áp cho nền tảng gig không (chưa có án lệ VN — rủi ro cốt lõi); phí bảo hiểm thực tế (cần báo giá chính thức từ hãng). Threshold volume bắt buộc mua là quyết định Business + tư vấn bảo hiểm.

---

<a id="e2"></a>
### E2. Terms of Service và disclaimer phạm vi dịch vụ
**Priority**: P0 | **Owner**: Legal | **Source**: Q15

> Không có ToS rõ → Elcare có thể bị quy là "cung cấp dịch vụ y tế trái phép" (Luật KCB 2023). Điều khoản miễn trừ thiệt hại tính mạng/sức khỏe sẽ bị xử vô hiệu.

- Điều khoản giới hạn phạm vi dịch vụ:
  - Người hỗ trợ KHÔNG thay thế bác sĩ.
  - Không chẩn đoán, không tự ý mua thuốc ngoài toa.
  - Không quyết định phẫu thuật/xét nghiệm thay gia đình.
- User đồng ý ToS lúc nào — đăng ký account hay đặt từng ca?
- Người hỗ trợ ký cam kết riêng (không tự ý quyết định y tế, không nhận tip riêng)?
- Ngôn ngữ ToS: VN bắt buộc, EN có cần không (user người Việt ở nước ngoài)?
- Cơ chế chứng minh đồng ý (e-signature, checkbox + log timestamp, OTP confirm)?

**✅ TRẢ LỜI E2**

**Kết luận:** Điều khoản loại trừ trách nhiệm với tính mạng/sức khỏe **gần như chắc chắn vô hiệu**: Luật BVQLNTD 2023 **Điều 25 khoản 1** cấm hạn chế/loại trừ trách nhiệm luật định, kết hợp quyền an toàn tính mạng/sức khỏe tại **Điều 4** (Điều 25 không có khoản riêng ghi chữ "tính mạng/sức khỏe"). Cơ chế đồng ý **clickwrap + OTP + log bất biến** đủ giá trị pháp lý.

**Cơ sở pháp lý:**
- **BLDS 2015 Điều 405** (hợp đồng theo mẫu — điều khoản không rõ giải thích bất lợi cho bên soạn; điều khoản miễn trách nhiệm bên soạn → vô hiệu): [Luật 91/2015](https://luatvietnam.vn/dan-su/luat-91-2015-qh13-quoc-hoi-101333-d1.html).
- **Luật BVQLNTD 2023 Điều 25 khoản 1**: cấm "hạn chế, loại trừ trách nhiệm được pháp luật quy định của tổ chức/cá nhân kinh doanh đối với người tiêu dùng"; kết hợp **Điều 4** (quyền an toàn): [toàn văn Luật 19/2023](https://vanban.chinhphu.vn/?pageid=27160&docid=208363). *Điều 25 áp cho hợp đồng Elcare ↔ gia đình (user = người tiêu dùng), không trực tiếp cho văn bản Elcare ký với người hỗ trợ.*
- **Rủi ro "KCB trái phép":** Luật KCB 2023 định nghĩa "khám bệnh" = hỏi bệnh, thăm khám, chẩn đoán, chỉ định điều trị (Điều 2); hành nghề cần giấy phép; Điều 7 cấm hành nghề không phép: [21 hành vi cấm](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/54447/21-hanh-vi-bi-nghiem-cam-trong-hoat-dong-kham-benh-chua-benh-nam-2024), [toàn văn](https://vanban.chinhphu.vn/?pageid=27160&docid=207396).
- **Đồng ý điện tử:** Luật GDĐT 2023 Điều 8 (giá trị pháp lý thông điệp dữ liệu): [nguồn](https://thuvienphapluat.vn/phap-luat-doanh-nghiep/bai-viet/gia-tri-phap-ly-cua-thong-diep-du-lieu-theo-luat-giao-dich-dien-tu-2023-6097.html); chữ ký điện tử + hợp đồng điện tử cũng có giá trị pháp lý theo Luật 20/2023/QH15.

**Khuyến nghị Elcare:**
1. **KHÔNG dựa vào điều khoản miễn trừ trách nhiệm tính mạng/sức khỏe** (sẽ vô hiệu). Thay bằng: giới hạn phạm vi dịch vụ rõ + mua bảo hiểm chuyển rủi ro (xem E1).
2. ToS **giới hạn phạm vi phi-y-tế tường minh**: người hỗ trợ không phải nhân viên y tế, không chẩn đoán/kê đơn/làm thủ thuật; chỉ đưa đón, di chuyển, hỗ trợ sinh hoạt, nhắc lịch. Marketing tránh hàm ý "khám/chữa bệnh".
3. Người hỗ trợ ký **cam kết riêng** (không tự quyết định y tế, không nhận tip riêng).
4. Đồng ý: **clickwrap (checkbox + nút) + OTP xác thực danh tính + log bất biến** (version ToS, timestamp, user ID, IP). User đồng ý lúc đăng ký account; với điều khoản y tế nhạy cảm nên xác nhận lại khi đặt ca đầu.
5. ToS tiếng Việt **bắt buộc**; EN là tùy chọn (nên có nếu nhắm user Việt ở nước ngoài) nhưng bản VN là bản pháp lý gốc.

**Cần luật sư xác nhận:** nguyên văn Điều 405 BLDS + Điều 2/19 Luật KCB khi soạn ToS; đánh giá cụ thể hành vi nào của người hỗ trợ (đo huyết áp, đưa thuốc...) vượt ranh giới "KCB".

---

<a id="e3"></a>
### E3. SOP xử lý sự cố y tế / cấp cứu
**Priority**: P0 | **Owner**: Legal + Ops | **Source**: Q16

> BLHS Đ.132 "không cứu giúp người đang ở trong tình trạng nguy hiểm đến tính mạng" — người hỗ trợ không được bỏ mặc. Conflict với quy định "không tự ý quyết định y tế".

- SOP khi người thân ngã/ngất/đột quỵ/khó thở trong ca:
  - Bước 1 (gọi 115, sơ cứu, liên hệ user)?
  - Trình tự liên hệ: 115 → user → admin → người liên hệ khẩn cấp?
- Người hỗ trợ có cần training sơ cứu cơ bản (CPR, hạ đường huyết, tăng huyết áp)?
- Trách nhiệm pháp lý người hỗ trợ:
  - Sơ cứu sai → có bị quy hành nghề y trái phép?
  - Không sơ cứu → vi phạm BLHS Đ.132?
  - Cần văn bản miễn trừ trách nhiệm nội bộ (Good Samaritan-style)?
- Vào viện đột xuất, ai ký đồng ý phẫu thuật/can thiệp khi user không đến kịp?
- Lưu evidence (ghi âm, log timeline) phục vụ điều tra pháp lý.

**✅ TRẢ LỜI E3**

**Kết luận:** Người hỗ trợ **BẮT BUỘC phải cứu giúp** (BLHS Điều 132 — không cứu dẫn đến chết là tội hình sự, có thể rơi khung tăng nặng nếu được coi là "nghề nghiệp có nghĩa vụ cứu giúp"). **Sơ cứu của người không chuyên KHÔNG bị coi là hành nghề trái phép** (Luật KCB 2023 Điều 19 khoản 4 loại trừ người cấp cứu cộng đồng). VN **không có luật Good Samaritan riêng**; văn bản miễn trừ nội bộ dễ vô hiệu. **Cơ sở y tế quyết định** can thiệp cấp cứu khi chưa có người đại diện — KHÔNG phải người hỗ trợ/Elcare ký.

**Cơ sở pháp lý:**
- **BLHS Điều 132** (thấy người nguy hiểm tính mạng, có điều kiện mà không cứu → chết): cảnh cáo/cải tạo/tù 3 tháng–2 năm; **khoản 2 tù 1–5 năm** nếu "theo pháp luật/nghề nghiệp có nghĩa vụ cứu giúp"; khoản 4 cấm hành nghề 1–5 năm; cấu thành vật chất (phải có hậu quả chết): [nguồn](https://thuvienphapluat.vn/hoi-dap-phap-luat/dieu-132-bo-luat-hinh-su-2015-quy-dinh-ve-toi-gi-138040224.html).
- **Luật KCB 2023 — Điều 19 khoản 4**: người tham gia cấp cứu cộng đồng không phải cấp cứu viên ngoại viện thì **không phải đáp ứng điều kiện hành nghề** (vùng an toàn cho sơ cứu của người hỗ trợ). **Điều 61 khoản 2 ("Cấp cứu")**: cấp cứu khẩn cấp chưa có đồng ý của người đại diện thì **người chịu trách nhiệm chuyên môn/người trực lãnh đạo cơ sở KCB quyết định**: [hoạt động cấp cứu từ 01/01/2024](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/52355/quy-dinh-ve-hoat-dong-cap-cuu-nguoi-benh-tu-ngay-01-01-2024), [người bệnh không có thân nhân](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/56483/quy-dinh-moi-ve-tiep-nhan-nguoi-benh-khong-co-than-nhan-tu-01-01-2024).
- **Không có Good Samaritan riêng**; gần nhất là **BLHS Điều 23 (tình thế cấp thiết)** — gây thiệt hại nhỏ hơn để ngăn thiệt hại lớn hơn không phải tội phạm: [nguồn](https://luathoangsa.vn/dieu-23-tinh-the-cap-thiet-theo-bo-luat-hinh-su-nd76784.html). Điều khoản miễn trừ trách nhiệm với gia đình (người tiêu dùng) bị cấm bởi **BVQLNTD 2023 Điều 25**: [nguồn](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/65066/nhung-dieu-khoan-khong-duoc-quy-dinh-trong-hop-dong-giao-ket-voi-nguoi-tieu-dung-tu-01-7-2024). Bồi thường khi vượt quá tình thế cấp thiết: BLDS Điều 595.
- **Ghi âm/evidence:** BLDS Điều 38 (đời tư — cần đồng ý, "trừ trường hợp luật có quy định khác"), Điều 32 (hình ảnh): ghi âm để bảo vệ quyền lợi hợp pháp/cấp cứu có cơ sở chấp nhận, **giá trị chứng cứ do tòa quyết định, không phát tán**: [Điều 38](https://hethongphapluat.com/bo-luat-dan-su-2015/dieu-38), [ghi âm lén](https://luatkienviet.com/ghi-am-len-co-pham-luat-khong).

**Khuyến nghị Elcare:**
1. **Đào tạo sơ cứu bắt buộc + cấp chứng nhận** (CPR, ngã/ngất/khó thở, nhận biết đột quỵ FAST) — đưa hành vi sơ cứu vào đúng vùng loại trừ Điều 19 khoản 4.
2. **SOP 4 bước cứng:** (1) gọi 115 + sơ cứu ngay; (2) sơ cứu trong phạm vi đã đào tạo, KHÔNG can thiệp ngoài năng lực; (3) báo user + tổng đài Elcare; (4) bật ghi âm/log timeline. Nhấn mạnh: **tuyệt đối không bỏ mặc** (Đ132) và **tuyệt đối không tự quyết định y tế**.
3. **Ai ký đồng ý y tế:** người hỗ trợ KHÔNG ký phẫu thuật/can thiệp; khi user chưa tới → **cơ sở y tế quyết định** (Điều 61 k2). App nên có nút "ủy quyền liên hệ khẩn cấp" để user định trước người đại diện.
4. **Bỏ/viết lại "văn bản miễn trừ"**: không dùng điều khoản miễn trừ thiệt hại tính mạng/sức khỏe; thay bằng mô tả phạm vi nhiệm vụ + **bảo hiểm** (E1).
5. **Chính sách ghi âm minh bạch**: thông báo trước trong hợp đồng/điều khoản, lấy đồng ý user + người được chăm sóc khi onboard; log nội bộ, mã hóa, không phát tán.

**Cần luật sư xác nhận:** khoản 2 điểm b Điều 132 có áp cho người hỗ trợ Elcare không (nhảy khung 1–5 năm tù) — **rủi ro lớn nhất**; khung điều chỉnh & mức vô hiệu của văn bản miễn trừ Elcare↔người hỗ trợ.

---

## F. Tech

### F1. Chat và call trong app
**Priority**: P1 | **Owner**: Tech | **Source**: Q9

> Giữ liên lạc trong app thay vì SĐT cá nhân (an toàn, audit được).

- Chat tech stack:
  - Self-host (Matrix, Rocket.Chat, custom WebSocket + Postgres)?
  - SaaS (Stream Chat, Sendbird, PubNub, Twilio Conversations)?
  - Firebase (FCM + Firestore)?
- Voice/video call:
  - Twilio Voice/Video, Agora, LiveKit (self-host), WebRTC + STUN/TURN riêng?
- Yêu cầu đặc biệt:
  - Masked calling (proxy number — Twilio, Stringee) để giấu SĐT thật.
  - Lưu lịch sử chat làm evidence dispute → encryption at rest.
  - Push notification khi offline.
  - Nút SOS gọi khẩn cấp → fallback ra SĐT thật?
- Trade-off chi phí per-minute vs UX vs audit.

**✅ TRẢ LỜI F1** · *giá tại thời điểm research, cần xác minh lại trên trang vendor*

**Kết luận — đề xuất stack giai đoạn đầu (~<10k MAU):**
- **Chat:** Stream Chat (free dưới 1.000 MAU) + **mirror tin nhắn về DB tại VN (Postgres mã hóa at-rest)** để tự chủ evidence + data residency.
- **Voice/video + masked calling + SOS:** **Stringee** (CPaaS Việt Nam) — call app-to-app, **Số mặt nạ (masked number)**, **call-out PSTN** cho nút SOS ra SĐT thật. Vendor VN → giảm nghĩa vụ chuyển dữ liệu xuyên biên giới.
- **Push offline:** FCM (miễn phí).
- Self-host (Matrix/LiveKit) để dành giai đoạn sau khi cần chủ quyền dữ liệu tối đa (đắt DevOps).

**Phân tích & dẫn chứng:**
- **Chat SaaS** (mô hình MAU): [Stream Chat](https://getstream.io/chat/pricing/) (free <1k MAU; Start 10k MAU ~$399/th; HIPAA từ tier Elevate), [Sendbird](https://sendbird.com/pricing/chat), [PubNub](https://www.pubnub.com/pricing/), [Twilio Conversations ~$0.05/active user/th](https://www.twilio.com/en-us/messaging/pricing/conversations-api). **Firebase DIY** ([pricing](https://firebase.google.com/pricing)): FCM free nhưng chat realtime tốn nhiều read/write Firestore → chi phí có thể vọt + tự build moderation → không khuyến nghị làm xương sống chat. Self-host: [Matrix có E2E + tự dựng push; Rocket.Chat giới hạn push bản tự host](https://www.slant.co/versus/10600/12764/~rocket-chat_vs_matrix).
- **Voice/video**: [Twilio Voice VN ~$0.18/phút, không bán số local VN](https://www.twilio.com/en-us/voice/pricing/vn); [Agora free 10k phút/th, audio $0.99 / video HD $3.99 per 1.000 phút](https://www.agora.io/en/pricing/); [LiveKit self-host Apache 2.0 không phí license/per-minute](https://docs.livekit.io/transport/self-hosting/) ([cloud pricing](https://livekit.com/pricing)). WebRTC + STUN/TURN tự dựng = phức tạp vận hành cao nhất, tránh giai đoạn đầu.
- **Masked calling**: [Twilio Proxy đã đóng beta cho khách mới](https://www.twilio.com/docs/proxy) → phải tự build. **[Stringee Số mặt nạ](https://stringee.com/vi/use-cases/so-mat-na-masked-phone-number)** đúng use-case (số ảo trung gian, 2 bên không biết SĐT thật, có ghi âm). [Giá Stringee Call API](https://stringee.com/vi/pricing-call) (ghi âm voice miễn phí; ~104–112đ/phút; hoặc 6tr đ/kênh/năm) — giá masking riêng phải hỏi Stringee.
- **Data residency** (Luật 91/2025 + [NĐ 356/2025](https://luatvietnam.vn/thong-tin/nghi-dinh-356-2025-nd-cp-quy-dinh-chi-tiet-luat-bao-ve-du-lieu-ca-nhan-422896-d1.html)): vendor lưu data nước ngoài (Stream/Sendbird/Twilio/Agora cloud) → phát sinh **hồ sơ chuyển dữ liệu xuyên biên giới + nộp Bộ Công an trong 60 ngày**: [chi tiết hồ sơ](https://thuvienphapluat.vn/phap-luat/ho-so-danh-gia-tac-dong-chuyen-du-lieu-ca-nhan-xuyen-bien-gioi-theo-nghi-dinh-3562025ndcp-chi-tiet-260885.html). → vendor VN/self-host trong VN có ưu thế tuân thủ.

**Khuyến nghị Elcare:**
1. **MVP:** Stream Chat + FCM + Stringee (call + masked + SOS); song song build job đồng bộ tin nhắn về DB VN mã hóa at-rest.
2. Ký hợp đồng + **lập hồ sơ chuyển dữ liệu xuyên biên giới** cho phần data đi qua Stream (vendor nước ngoài).
3. SOS: bấm → bỏ qua masking → **Stringee call-out PSTN** gọi thẳng SĐT thật người nhà/hotline.
4. Khi scale/cần chủ quyền tối đa: chuyển chat sang self-host Matrix + video sang self-host LiveKit (server tại VN).

**Điểm cần quyết định / rủi ro:** vị trí datacenter Stringee chưa có nguồn chính thức (cần hỏi trực tiếp; lưu ý NĐ 53/2022 về lưu trữ dữ liệu trong nước); giá masked number không công khai (phải hỏi); **VietGuys không có masked/proxy voice** (chỉ SMS Brandname/ZNS/Voice OTP một chiều) → không thay được Stringee cho masking; vendor nước ngoài cần luật sư data VN review hồ sơ xuyên biên giới; mọi giá cần xác minh lại.

---

## G. Branding & IP

### G1. Brand identity (UX/Marketing)
**Priority**: P1 | **Owner**: Product + Marketing | **Source**: Q11 (phần brand)

- Tagline target ngôn ngữ nào trước — VN hay EN? Launch VN trước hay bilingual ngay?
- Visual identity cụ thể: moodboard / reference brand (Jio Health, Doctor Anywhere, Honor at Home)?
- Tone với người lớn tuổi (đối tượng dùng) vs người đặt (con cái 25–45) — cùng 1 brand voice hay tách 2 channel?

**✅ TRẢ LỜI G1** · *chiến lược marketing/UX, không phải pháp lý*

**Kết luận:** **Tagline VN-first** (giữ tên "Elcare" Latin nhưng thông điệp tiếng Việt); **visual lai: nền tin cậy xanh + điểm nhấn ấm (amber/cam đào)**; **1 brand voice cốt lõi, 2 tone theo kênh** (con cái vs người già) — không tách 2 brand voice; trust signals (giấy phép/đào tạo/testimonial thật) đặt ngay homepage.

**Phân tích & dẫn chứng:**
- **VN-first**: chèn tiếng Anh vào câu tiếng Việt gây "tụt cảm xúc", phải bản địa hóa văn hóa chứ không dịch chữ ([AppTweak localization VN](https://www.apptweak.com/en/aso-blog/how-to-localize-your-app-in-vietnamese)); đại từ xưng hô đúng (cô/chú/ông/bà) + nhấn lợi ích gia đình ([Hashmeta VN marketing](https://hashmeta.com/blog/vietnamese-marketing-mastering-language-and-cultural-nuances-for-market-success/)). Đối thủ VN [Jio Health](https://jiohealth.com/) bản địa hóa tagline sang tiếng Việt ("Chăm sóc tin cậy. Chi phí tốt. Mọi lúc. Mọi nơi").
- **Brand tham chiếu**: [Doctor Anywhere](https://doctoranywhere.com/) (xanh/teal "lâm sàng tin cậy" + phơi license MOH/giải thưởng/scale); [Honor Brand Manual](https://www.leslie-cheng.com/honor-brand-manual) (màu **amber**, typeface riêng cho nhóm 65+, ảnh chăm sóc thật); [Papa rebrand](https://www.papa.com/resources/blog/a-new-brand-for-a-new-kind-of-care) (palette ấm, minh họa hòa nhập, chống cô đơn); [Homage](https://www.enablingguide.sg/services-details/homage) (carer tuyển chọn + đào tạo + tech). Khung lý thuyết: [Caregiver archetype](https://www.lairedigital.com/blog/branding-archetype-deep-dive-the-caregiver) (xanh dương + ngọc + trắng; voice "nurturing, protective, trustworthy").
- **Dual-audience voice**: giữ 1 voice nói đồng thời lý trí (chứng chỉ, công nghệ) + cảm xúc (đồng cảm), chỉ đổi tone theo audience ([WG Content](https://wgcontent.com/blog/5-ways-to-create-a-strong-brand-voice-for-your-health-system/)).
- **Trust signals + UX người già**: hiển thị credentials/giải thưởng + testimonial thật (không stock) ([eHealthcare 2026](https://ehealthcaresolutions.com/healthcare-content-trust-signals-2026/)); font lớn 14–16pt+, tương phản WCAG ≥4.5:1, touch target ≥44px ([Cadabra UX for elderly](https://cadabra.studio/blog/ux-for-elderly/)).

**Khuyến nghị Elcare:**
1. **Tagline VN-first** cấu trúc 2 lớp (tin cậy + ấm áp) kiểu Jio; có thể kèm 1 dòng EN ngắn cho nhà đầu tư/đối tác. (Hướng gợi ý — cần test với người dùng.)
2. **Palette**: nền xanh dịu/ngọc + trắng + **1 màu ấm điểm nhấn (amber/cam đào)**; tránh đỏ làm màu chính (khó đọc với người già).
3. **Typography/UI**: sans-serif, cỡ lớn, tương phản cao; luồng người già 1-việc-1-màn, luồng con cái dày thông tin hơn (lịch/báo cáo/minh bạch giá).
4. **Ảnh**: khoảnh khắc chăm sóc thật, người Việt, đa thế hệ (kiểu Honor).
5. **1 voice "ân cần, đáng tin, tôn trọng"**, tone tách theo kênh: con cái → an tâm/minh bạch/kiểm soát ("thay bạn chăm sóc ba mẹ"); người già → xưng hô kính trọng, câu ngắn, không kỹ thuật.
6. **Trust signals** ngay homepage/onboarding: carer được cấp phép + quy trình tuyển chọn-đào tạo, hồ sơ carer minh bạch, testimonial thật, cam kết an toàn, minh bạch giá.

**Điểm cần quyết định:** giữ tagline thuần Việt hay kèm 1 dòng EN; nghiêng "ấm" (Papa/Honor) hay "lâm sàng" (Doctor Anywhere) — gợi ý lai nghiêng-ấm-trên-nền-xanh; chuẩn đại từ xưng hô từng nhóm; 2 luồng UI riêng hay 1 app 2 chế độ.

---

<a id="g2"></a>
### G2. Pháp lý quảng cáo và sở hữu trí tuệ
**Priority**: P1 | **Owner**: Legal | **Source**: Q11 (phần legal)

**Quảng cáo**
- Tagline + marketing có "medical / care / y tế / chăm sóc sức khỏe" → có thể bị coi là quảng cáo dịch vụ y tế.
- Xác định scope "quảng cáo dịch vụ y tế" vs "quảng cáo dịch vụ đồng hành phi y tế".

**Sở hữu trí tuệ**
- Đăng ký nhãn hiệu "Elcare" tại Cục SHTT (Luật SHTT) — làm sớm tránh tranh chấp.
- Check trùng tên với brand "Elcare" hiện có ở VN/quốc tế.
- Đăng ký domain (.vn, .com, .co) đồng bộ với nhãn hiệu.

**✅ TRẢ LỜI G2**

**Khung áp dụng:** Quảng cáo theo **Luật 75/2025/QH15** (hiệu lực 01/01/2026) + **NĐ 342/2025** (ban hành 26/12/2025, hiệu lực ~15/02/2026, thay NĐ 181/2013 + NĐ 70/2021) → chuyển từ tiền kiểm sang **hậu kiểm**; thủ tục xin giấy xác nhận nội dung quảng cáo KCB đã bãi bỏ từ 01/7/2025. Xử phạt vẫn theo NĐ 38/2021 Điều 56.

**Kết luận:** Không còn phải xin xác nhận nội dung trước, nhưng vẫn **phải tự tuân thủ + chịu hậu kiểm**. Nếu Elcare định vị **đồng hành/chăm sóc phi y tế** thì không cần giấy phép KCB. **CẢNH BÁO NHÃN HIỆU: đã tồn tại "Công ty TNHH Elcare Việt Nam"** (elcare.vn, MST 0110823567, đại diện Phạm Thị Linh Chi, lập 26/8/2024, Hà Nội) kinh doanh thiết bị chăm sóc sức khỏe người cao tuổi — xung đột tiềm tàng nghiêm trọng, cùng tệp khách.

**Cơ sở pháp lý:**
- Luật 75/2025 hiệu lực 01/01/2026: [chinhphu.vn](https://vanban.chinhphu.vn/?pageid=27160&docid=214561), [luatvietnam](https://luatvietnam.vn/tin-van-ban-moi/da-co-luat-quang-cao-sua-doi-2025-so-75-2025-qh15-186-102769-article.html). Bãi bỏ xác nhận nội dung quảng cáo KCB, chuyển hậu kiểm: [Thanh Niên](https://thanhnien.vn/bo-xin-phep-quang-cao-kham-chua-benh-hau-kiem-nghiem-ngat-the-nao-185250721092349063.htm).
- **NĐ 342/2025 — Điều 9**: nội dung bắt buộc khi quảng cáo dịch vụ KCB (tên, địa chỉ, số giấy phép, phạm vi chuyên môn). Mức phạt theo **NĐ 38/2021 Điều 56** (thiếu phạm vi chuyên môn 15-20tr; chưa có giấy phép 30-40tr; cá nhân — tổ chức x2): [nguồn NĐ 342](https://thuvienphapluat.vn/phap-luat/yeu-cau-doi-voi-noi-dung-quang-cao-dich-vu-kham-benh-chua-benh-theo-nghi-dinh-3422025ndcp-la-gi-257898.html).
- Ranh giới KCB: Luật 15/2023 — "khám/chữa bệnh" = dùng chuyên môn để đánh giá/giải quyết tình trạng bệnh, cần giấy phép; hỗ trợ/đồng hành không chẩn đoán/điều trị nằm ngoài: [toàn văn](https://xaydungchinhsach.chinhphu.vn/toan-van-luat-15-2023-qh15-kham-benh-chua-benh-119231127164453959.htm).
- **Nhãn hiệu**: quy trình Cục SHTT (thẩm định hình thức 1 tháng, công bố 2 tháng, nội dung 9 tháng; tổng thực tế ~18–24 tháng), nguyên tắc **first-to-file** (Điều 90 Luật SHTT), phân loại Nice bắt buộc: [thủ tục đăng ký nhãn hiệu](https://nacilaw.com/dang-ky-nhan-hieu/), [thủ tục nhóm 44](https://slaw.com.vn/bv/902-thutucdangkynhanhieuchonhom44.html). (Cục SHTT chính thức: ipvietnam.gov.vn — truy cập tại VN.)
- **Brand "Elcare" hiện hữu**: [elcare.vn](https://elcare.vn/) — Công ty TNHH Elcare Việt Nam; ngoài ra có **"Elcare" Ấn Độ** (startup chăm sóc người cao tuổi, từng lên Shark Tank India) trùng tên + lĩnh vực; và [Elcare'Naturals](https://elcarenaturals.com/) (mỹ phẩm nước ngoài).
- Tên miền .vn: nguyên tắc "đăng ký trước được cấp trước" (NĐ 147/2024 Điều 9), tranh chấp qua hòa giải/trọng tài/tòa (Điều 16): [quy định tên miền .vn theo NĐ 147/2024](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/75138/quy-dinh-ve-dang-ky-su-dung-ten-mien-vn-tu-25-12-2024).

**Khuyến nghị Elcare:**
1. **Định vị phi y tế rõ ràng** trong gói dịch vụ + marketing: không dùng "khám/chữa/điều trị/chẩn đoán", không hứa kết quả y khoa → tránh bị xếp vào KCB. Nếu có cấu phần y tế thật → phải có giấy phép hành nghề/hoạt động KCB trước khi quảng cáo.
2. **Tuân thủ hậu kiểm**: quảng cáo trung thực, không gây nhầm lẫn công dụng; lưu hồ sơ chứng minh.
3. **Tra cứu nhãn hiệu NGAY** trên [WIPO Global Brand DB](https://branddb.wipo.int/) + CSDL Cục SHTT (iplib.noip.gov.vn / wipopublish.ipvietnam.gov.vn — truy cập tại VN) cho "Elcare"/"El care"/"Elcare Vietnam".
4. **Nhóm Nice**: ưu tiên **44** (y tế/chăm sóc), cân nhắc **35** (nền tảng/bán lẻ), **39** (đưa đón), **42** (phần mềm), **10** (thiết bị y tế — Elcare Việt Nam đang ở nhóm này → rủi ro xung đột cao nhất).
5. **Nộp đơn sớm (first-to-file)**; nếu xung đột → thêm yếu tố phân biệt (hình/chữ) hoặc cân nhắc đổi tên thương mại.
6. **Tên miền**: elcare.vn đã bị dùng → chọn biến thể (elcare.com.vn, elcare.co, getelcare.com...); đăng ký gom nhiều đuôi.

**Cần luật sư / tra cứu thủ công:** ranh giới y tế/phi y tế của mô hình thực tế (luật sư y tế); **trạng thái đơn/văn bằng nhãn hiệu "Elcare" tại VN** — bắt buộc tra thủ công tại WIPO BrandDB + CSDL Cục SHTT trước khi đầu tư thương hiệu (đây là rủi ro cốt lõi).
