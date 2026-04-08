# AI Tóm Tắt Meeting – Các Trường Hợp Lỗi & Cách Xử Lý

## Bảng phân tích

| Khi nào xảy ra | Chuyện gì xảy ra | Xử lý thế nào |
|----------------|------------------|----------------|
| 1. Nhiều người nói chồng nhau | AI không xác định được ai nói gì | Dùng speaker diarization + đánh dấu “unknown speaker” + cho user chỉnh sửa |
| 2. Người nói không nêu rõ chủ thể | AI gán sai người chịu trách nhiệm | Chỉ assign khi có signal rõ (“tôi sẽ”, “anh A làm”) + nếu mơ hồ → gán “unassigned” |
| 3. Câu nói mang tính gợi ý | AI hiểu thành action item bắt buộc | Phân loại intent (suggestion vs commitment) trước khi tạo task |
| 4. Thảo luận lan man | AI tóm sai ý chính | Chunk theo topic + dùng topic segmentation trước khi summarize |
| 5. Dùng từ mơ hồ (“cái đó”, “việc kia”) | AI hiểu sai context | Giữ context window + resolve coreference (liên kết từ) |
| 6. Thiếu thông tin deadline | AI tự “hallucinate” deadline | Không suy đoán → để trống hoặc gắn “deadline: not specified” |
| 7. Nhiều ý kiến trái chiều | AI chỉ lấy 1 phía | Detect disagreement + summarize đa chiều (“A nói…, B phản biện…”) |
| 8. Ngôn ngữ chuyên ngành | AI hiểu sai thuật ngữ | Fine-tune / RAG với domain knowledge |
| 9. Audio kém / transcription sai | Summary bị sai theo | Hiển thị confidence score + cho user xem transcript gốc |
| 10. Meeting dài, nhiều chủ đề | AI bỏ sót nội dung quan trọng | Chia nhỏ theo thời gian/topic + hierarchical summarization |
| 11. Người nói dùng sarcasm / nói mỉa | AI hiểu literal → sai ý | Detect sentiment + sarcasm pattern + fallback “uncertain interpretation” |
| 12. Có nhiều task được nhắc lại nhiều lần | AI duplicate action items | Deduplicate bằng semantic similarity + merge tasks |

---

## 🎯 Nguyên tắc xử lý chung

- ❌ Không đoán khi thiếu thông tin  
- ✅ Luôn thể hiện mức độ **uncertainty**  
- ✅ Cho phép **human-in-the-loop** chỉnh sửa  
- ✅ Ưu tiên **precision hơn recall** (đúng hơn là đầy đủ)

---

## 🚀 Gợi ý cải tiến hệ thống

- Gắn **confidence score** cho từng:
  - Summary
  - Action item
- Thêm flag:
  - ⚠️ Low confidence
  - ❓ Unclear owner
- UI hỗ trợ:
  - Edit nhanh nội dung
  - Re-assign người chịu trách nhiệm
  - Approve trước khi gửi email

---