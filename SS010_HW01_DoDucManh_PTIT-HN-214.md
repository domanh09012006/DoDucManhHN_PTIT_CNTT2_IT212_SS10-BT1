# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án lựa chọn

**Chọn phương án B.**

---

## Lý do lựa chọn phương án B

Phương án B là lựa chọn tối ưu nhất vì tận dụng được khả năng phân tích toàn bộ mã nguồn của Antigravity thông qua Workspace và Code Indexing.

### Ưu điểm

- Toàn bộ dự án được index nên AI có thể hiểu đầy đủ mối quan hệ giữa:
  - Controller
  - Service
  - Repository
  - Security Filter
  - Các lớp liên quan khác
- AI có khả năng lần theo toàn bộ luồng xử lý từ endpoint `/api/v1/checkout` thay vì chỉ giải thích từng đoạn code riêng lẻ.
- Có thể sinh trực tiếp tài liệu theo đúng định dạng SRS gồm:
  - Pre-conditions
  - Main Flow
  - Exception Flow
- Hạn chế tối đa việc mất ngữ cảnh (Context Loss) khi logic nằm ở nhiều file khác nhau.
- Phù hợp với bài toán phân tích nghiệp vụ của hệ thống lớn (Large Codebase).
- Đúng với mục tiêu của Session 10: sử dụng AI để hiểu toàn bộ dự án thay vì đọc từng file thủ công.

---

## Lý do không chọn phương án A

### Nhược điểm

- Chỉ phân tích từng file riêng lẻ.
- AI không hiểu được toàn bộ luồng nghiệp vụ xuyên suốt nhiều lớp.
- Người dùng phải tự ghép thông tin từ nhiều cuộc hội thoại khác nhau.
- Dễ bỏ sót các bước xử lý nằm ở Security Filter hoặc Service khác.
- Khi số lượng file lớn sẽ rất tốn thời gian.
- Mỗi lần mở file mới, AI gần như phải hiểu lại ngữ cảnh.

---

## Lý do không chọn phương án C

### Nhược điểm

- Phải copy thủ công nhiều file Java.
- Dễ vượt giới hạn số lượng token của ChatGPT/Gemini.
- Khi cắt bớt file để đủ dung lượng sẽ làm mất ngữ cảnh.
- AI không thể tự điều hướng giữa các file trong dự án.
- Việc cập nhật mã nguồn mới phải thực hiện copy lại toàn bộ.
- Khó đảm bảo tài liệu SRS phản ánh đầy đủ luồng nghiệp vụ thực tế.

---

## Kết luận

Đối với các dự án Java Spring Boot có nhiều lớp và logic xử lý phân tán, **Antigravity Workspace (Phương án B)** là giải pháp tối ưu nhất vì có khả năng phân tích toàn bộ mã nguồn theo ngữ cảnh dự án, hạn chế mất ngữ cảnh và hỗ trợ sinh tài liệu SRS chính xác, đầy đủ hơn so với việc đọc từng file hoặc sao chép mã nguồn thủ công.