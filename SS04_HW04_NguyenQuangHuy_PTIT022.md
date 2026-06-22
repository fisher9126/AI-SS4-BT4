# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án: **Phương án B**

## Phân tích — Phương án B tối ưu nhất

Phương án B thể hiện đúng kỹ thuật Iterative Prompting với phản hồi cực kỳ cụ thể:

1. **Chỉ rõ lỗi:** Xác định chính xác vấn đề — đệ quy có độ phức tạp O(2^N), gây treo khi n = 50. Đây là bước "Đánh giá" trong quy trình 3 bước.
2. **Chỉ dẫn thuật toán thay thế:** Yêu cầu cụ thể dùng Dynamic Programming (Tabulation hoặc Memoization) — AI biết chính xác kỹ thuật cần áp dụng, không đoán lung tung.
3. **Ràng buộc thông số kỹ thuật:** Độ phức tạp thời gian O(N), không gian O(1) hoặc O(N), giữ nguyên kiểu trả về `long` — AI không được thay đổi signature hàm hay dùng giải pháp không đạt yêu cầu hiệu năng.

Prompt này đáp ứng nguyên tắc "Thắt chặt ràng buộc" (Tighten Constraints) trong phương pháp phản hồi Iterative Prompting — chỉ rõ cái sai, chỉ rõ hướng sửa, chỉ rõ tiêu chuẩn chấp nhận.

## Nhược điểm Phương án A

Prompt A: *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."*

- **Quá mơ hồ:** "Thuật toán khác tối ưu hơn" không chỉ rõ là gì — AI có thể dùng Matrix Exponentiation (quá phức tạp), hoặc chỉ thêm cache đơn giản mà không thay đổi bản chất thuật toán.
- **Thiếu ràng buộc hiệu năng:** Không chỉ định độ phức tạp mong muốn O(N) → AI có thể trả về giải pháp O(N log N) hoặc vẫn O(N) nhưng tốn O(N) bộ nhớ khi chỉ cần O(1).
- **Thiếu ràng buộc kỹ thuật:** Không yêu cầu giữ kiểu `long` → AI có thể đổi sang `int` (tràn số) hoặc `BigInteger` (thừa).

## Nhược điểm Phương án C

Prompt C: *"Viết lại code tính Fibonacci bằng Java Stream API để chạy song song (parallel) cho nhanh hơn."*

- **Sai hướng kỹ thuật hoàn toàn:** Fibonacci là bài toán phụ thuộc tuần tự — F(n) phụ thuộc vào F(n-1) và F(n-2). Không thể song song hóa (parallelize) được vì mỗi bước phải chờ kết quả bước trước.
- **Stream API không phù hợp:** Ép dùng Stream cho bài toán đệ quy/quy hoạch động sẽ sinh code gượng ép, khó đọc, và không cải thiện hiệu năng thực tế.
- **Nguy cơ sai logic:** AI có thể tạo ra code biên dịch được nhưng cho kết quả sai vì Stream parallel chia công việc không đúng thứ tự phụ thuộc.
