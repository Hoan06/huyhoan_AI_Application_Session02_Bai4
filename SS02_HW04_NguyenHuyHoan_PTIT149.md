1. ĐÁP ÁN LỰA CHỌN
   PHƯƠNG ÁN B

2. PHÂN TÍCH LẬP LUẬN LÝ DO CHỌN PHƯƠNG ÁN B
   Phương án B là phương án duy nhất thể hiện đúng tư duy của một lập trình viên chuyên nghiệp, trách nhiệm học thuật cao và năng lực "kiểm duyệt viên" đầu ra từ AI (theo tinh thần của Lesson 5):

Ý thức về giới hạn của công nghệ: Người học không coi AI là một "vị thần" luôn luôn đúng. Thay vào đó, bạn nhận ra điểm yếu cốt lõi của AI khi xử lý toán học tài chính (mô hình ngôn ngữ thường có xu hướng giải quyết bài toán theo cách phổ biến nhất - dùng double, thay vì cách an toàn nhất - dùng BigDecimal).

Trách nhiệm học thuật và Liêm chính: Thay vì copy-paste một cách mù quáng, người học đã chủ động tra cứu tài liệu Java chính thống (Official Documentation) để tự nâng cao kiến thức, tìm ra giải pháp chuẩn mực là lớp java.math.BigDecimal và java.math.RoundingMode.

Kỹ năng làm chủ AI (Prompt Engineering): Người học biết cách "dùng AI để sửa AI" bằng cách tái thiết kế một prompt mới có độ chính xác cao hơn, đặt ra các ràng buộc kỹ thuật chặt chẽ để ép AI sinh ra mã nguồn chất lượng tốt.

Tư duy kiểm chứng thực tế (Verification): Việc tự tay viết hàm main để chạy thử nghiệm với các bộ dữ liệu biên (số tiền cực lớn, số tháng dài) là minh chứng cho năng lực kiểm chứng độc lập. Nó đảm bảo mã nguồn không chỉ chạy đúng trên lý thuyết hay trong phạm vi bài tập nhỏ, mà còn sẵn sàng vận hành an toàn trong các hệ thống tài chính thực tế.

3. PHÂN TÍCH NHƯỢC ĐIỂM VÀ HÀNH VI VI PHẠM Ở CÁC PHƯƠNG ÁN CÒN LẠI
1. Nhược điểm và Sai phạm của Phương án A
   Vi phạm tính Liêm chính học thuật: Việc sao chép nguyên văn code lỗi từ AI mà không qua kiểm duyệt rồi nộp bài là hành vi "lười tư duy", biến người học thành cái máy copy-paste, triệt tiêu hoàn toàn bản chất của việc học lập trình.

Nguy cơ tiềm ẩn từ hệ thống Test-case ngắn hạn: Việc code vượt qua hệ thống chấm điểm tự động (Auto-grader) của trường chỉ vì bộ dữ liệu kiểm thử quá đơn giản (số nguyên) tạo ra một "ảo tưởng về sự chính xác".

Hệ quả thực tế: Nếu mang tư duy này đi làm dự án doanh nghiệp, lập trình viên sẽ gây ra các thảm họa nghiêm trọng về thất thoát tiền tệ khi hệ thống tích lũy sai số làm tròn sau hàng triệu chu kỳ tính toán lãi suất lũy tiến của khách hàng.

2. Nhược điểm và Sai phạm của Phương án C
   Sai lầm nghiêm trọng về mặt kỹ thuật: Kiểu dữ liệu float cũng là số thực dấu phẩy động (độ chính xác đơn - 32 bit), thậm chí còn dễ gây ra sai số lớn và nhanh hơn rất nhiều so với double (độ chính xác kép - 64 bit). Việc đổi từ double sang float với lý do "tiết kiệm bộ nhớ" trong bài toán tài chính là một kiến thức hoàn toàn sai lệch và phản khoa học.

Thái độ học tập đối phó: Tư duy "chỉ là bài tập trên lớp, không cần tra cứu cho mất thời gian" thể hiện sự thiếu trách nhiệm cá nhân, lười nhác trong việc tiếp cận tri thức và không có tính tự trọng nghề nghiệp.
