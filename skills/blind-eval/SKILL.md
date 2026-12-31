---
name: blind-eval
description: Generate several variants of something you are undecided about, shuffle them into one standalone HTML ballot to rate blind, then decode your ratings into what you actually prefer.
disable-model-invocation: true
allowed-tools: Read
argument-hint: "[what you want to compare]"
---

# Blind Eval

## Luật

1. **Mù hoàn toàn:** Xáo trộn ngẫu nhiên vị trí (`#01`..`#0N`, xáo trộn độc lập từng lượt nếu có nhiều bài thử). Không nút "Lật bài", không nhúng tên hướng tiếp cận, nguồn, Wildcard hay Mẫu trắng vào HTML (kể cả JS/comment). AI giữ bảng ánh xạ nội bộ, không tiết lộ trước khi người dùng chấm xong.
2. **UI tối thiểu & Tự do:** Chỉ khóa **Header** (vòng chấm, tiêu đề) và **Nút Copy kết quả gửi AI** (Markdown có cấu trúc). Dùng [ballot-template.html](./resources/ballot-template.html) làm vỏ ngoài tối giản và tự do thiết kế phần hiển thị, cách chấm trong `#beStage` — gắn `data-be-item`, `data-be-rated="true"`, `data-be-key="1..9"`, rồi gọi `window.BE.refreshFilter()` và `window.BE.toast(msg, { onUndo })` khi chấm để tự kích hoạt đầy đủ bộ lọc, phím tắt, lịch sử, hoàn tác và toàn bộ hiệu ứng.
3. **Không emoji Unicode:** Cấm emoji trong UI phiếu; chỉ dùng icon SVG nét mảnh tự vẽ.
4. **Tập phương án (nhanh, rẻ):**
   - **AI tự sinh (đề bài mở):** Bắt buộc có **1 hướng AI tự sáng tạo (Wildcard)** phá ít nhất 1 giả định ngầm và **1 Mẫu trắng / Mẫu nhiễu (Control)** chưa tinh chỉnh để hiệu chuẩn hành vi. Phần còn lại linh hoạt theo lĩnh vực (gợi ý: 2–3 hướng đã kiểm chứng + 1 **Tối giản có gu** tinh lọc có chủ đích, không xóa cho trống + 1 **Táo bạo có gu** ở lập trường/cấu trúc, không màu mè/gào thét).
   - **Người dùng chỉ định sẵn tập nguồn/phương án:** Giữ nguyên đúng tập đó, không tự chèn thêm Wildcard hay Mẫu trắng.

## Quy trình

1. **Tạo phiếu:** Xuất 1 file `.html` độc lập (`.blind-eval/round-<N>-<slug>.html`) và gửi link cho người dùng chấm.
2. **Sau khi người dùng dán kết quả về chat:**
   - **Giải mã:** Bảng ánh xạ `#01`..`#0N` -> hướng / nguồn / Wildcard / Mẫu trắng + kết quả chấm.
   - **Hiệu chuẩn & Đọc vị:** Nếu có **Mẫu trắng**, dùng phản ứng với nó để hiệu chuẩn (loại -> ranh giới gu rõ; chấm cao -> cảnh báo các hướng khác làm quá tay hoặc lệch nhu cầu lõi). Tổng hợp 3–5 nhận định gu thật, ý muốn lai tạo và dự đoán hành vi.
   - **Bước tiếp:** Hỏi muốn **(A) Chạy Vòng 2** (thu hẹp / tinh chỉnh) hay **(B) Chốt làm thật**.
