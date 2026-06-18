# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Phương án B thể hiện đúng trách nhiệm học thuật và vai trò "kiểm duyệt viên" của người học khi sử dụng AI. Thay vì tin tưởng hoàn toàn vào mã nguồn do AI sinh ra, người học chủ động nhận diện rủi ro sai số tài chính của kiểu dữ liệu `double`, tra cứu tài liệu Java chính thức và áp dụng giải pháp phù hợp là `BigDecimal` kết hợp với `RoundingMode`.

Ngoài ra, việc thiết kế prompt mới để AI hỗ trợ tối ưu mã nguồn và tự xây dựng các trường hợp kiểm thử với dữ liệu biên cho thấy người học đã thực hiện bước xác minh (Verify) đầu ra của AI. Đây là quy trình làm việc đúng trong thực tế, giúp đảm bảo tính chính xác, độ tin cậy và chất lượng của phần mềm trước khi sử dụng hoặc nộp bài.

## Nhược điểm của các phương án còn lại

### Phương án A

Phương án này thể hiện sự phụ thuộc hoàn toàn vào AI và không thực hiện bất kỳ bước kiểm chứng nào. Mặc dù chương trình có thể vượt qua một số bộ kiểm thử đơn giản, nhưng vẫn tồn tại nguy cơ sai số khi xử lý dữ liệu tài chính thực tế. Đây là hành vi thiếu trách nhiệm học thuật vì người học không đánh giá tính đúng đắn của kết quả trước khi nộp.

### Phương án C

Việc thay đổi từ `double` sang `float` không giải quyết được vấn đề cốt lõi là sai số của số thực dấu phẩy động. Thực tế, `float` còn có độ chính xác thấp hơn `double`, khiến rủi ro sai số tăng lên. Đồng thời, phương án này không có hoạt động tra cứu tài liệu, kiểm chứng hay đánh giá kỹ thuật nên không đáp ứng yêu cầu về liêm chính học thuật và tiêu chuẩn phát triển phần mềm thực tế.

## Kết luận

Người học không nên xem AI là nguồn chân lý tuyệt đối mà cần đóng vai trò kiểm duyệt, xác minh và chịu trách nhiệm đối với kết quả cuối cùng. Vì vậy, **Phương án B** là lựa chọn đúng đắn nhất theo cả tiêu chuẩn kỹ thuật và tinh thần liêm chính học thuật.
