# Thesis Examiner Lens

[English](README.md) | **Tiếng Việt**

**Skill cho Claude để chấm thử luận văn, luận án hoặc bài báo theo cách giám khảo thực sự đọc.**

Skill dựa trên hai công trình của Clinton Golding, Đại học Otago (New Zealand):

- Golding, C., Sharmini, S., & Lazarovitch, A. (2014). What examiners do: What thesis students should know. *Assessment & Evaluation in Higher Education, 39*(5), 563–576. https://doi.org/10.1080/02602938.2013.859230. Bài tổng quan 30 nghiên cứu về khoảng 3.500 báo cáo chấm và 1.300 luận văn thạc sĩ, tiến sĩ.
- Golding, C. (2017). Advice for writing a thesis (based on what examiners do). *Open Review of Educational Research, 4*(1), 46–60. https://doi.org/10.1080/23265507.2017.1300862. Bài này chuyển kết quả trên thành lời khuyên cho người viết, giấy phép CC BY 4.0.

---

## Skill làm được gì

Bạn đưa vào bản thảo (Word, PDF, LaTeX, Markdown hoặc văn bản dán vào), cả bài hay một chương đều được. Skill đọc bản thảo theo đúng thứ tự giám khảo thường đọc rồi trả về một **báo cáo chấm thử** gồm:

- **Ấn tượng đầu của giám khảo:** người lướt tóm tắt, mục lục, mở đầu và kết luận sẽ nghĩ gì.
- **Điểm mạnh:** những gì nên giữ lại khi sửa.
- **Danh sách cần sửa** theo ba mức **Phải sửa / Nên sửa / Có thể cải thiện**. Mỗi mục có vị trí cụ thể (chương, mục, trang), một đoạn trích nguyên văn, lý do giám khảo sẽ để ý, cách sửa và câu viết lại mẫu.
- **Bảng đối chiếu sợi chỉ đỏ:** câu hỏi hay mục tiêu nghiên cứu → chương trả lời → câu trả lời ở kết luận. Bảng này cho thấy câu hỏi nào chưa được trả lời.
- **Thứ tự sửa đề xuất** và **giới hạn của báo cáo**.

Ngoài ra skill có một **chế độ phụ**. Nếu bạn đưa vào nhận xét của hội đồng hoặc của người phản biện, skill tách từng ý, phân loại ý nào **bắt buộc** và ý nào **chỉ là gợi ý**, rồi lập kế hoạch sửa.

**Phạm vi:**
- Luận văn thạc sĩ và luận án tiến sĩ: đúng với dữ liệu của Golding.
- Khóa luận cử nhân: suy rộng từ dữ liệu, có ghi chú điều này trong báo cáo.
- Bài báo khoa học: đọc với góc nhìn của người phản biện.
- Tiếng Việt và tiếng Anh. Báo cáo viết bằng ngôn ngữ bạn dùng để trò chuyện, câu viết lại mẫu viết bằng ngôn ngữ của bản thảo.

### Quy trình đọc

```mermaid
flowchart LR
    A[Bối cảnh<br/>bậc học · ngành · phạm vi] --> B[Lướt đầu<br/>tóm tắt · mục lục<br/>mở đầu · kết luận]
    B --> C[Đọc kỹ<br/>chương 1–2]
    C --> D[Sợi chỉ đỏ<br/>đầu và cuối mỗi chương]
    D --> E[Tổng quan tài liệu]
    E --> F[Phương pháp ↔<br/>kết quả]
    F --> G[Trình bày<br/>trích dẫn · bảng · thuật ngữ]
    G --> H[Báo cáo<br/>Phải sửa · Nên sửa<br/>Có thể cải thiện]
```

---

## 11 điều giám khảo làm (Golding)

| # | Giám khảo… | Skill kiểm tra gì |
|---|---|---|
| 1 | **Kỳ vọng luận văn đạt.** Họ đọc với thiện chí và chỉ nghĩ đến chuyện đánh trượt khi có lỗi nghiêm trọng làm lung lay độ tin cậy của nghiên cứu. | Ghi nhận cả điểm mạnh. Chỉ xếp vào mức "Phải sửa" những gì thực sự đe dọa độ tin cậy. |
| 2 | **Nhất quán với nhau, trừ khi luận văn khác thường.** Giám khảo ở các trường, các ngành, các nước tìm những phẩm chất cốt lõi giống nhau. Họ dễ bất đồng khi luận văn đi theo cách khác thường. | Với cấu trúc hoặc cách tiếp cận lạ, kiểm tra xem người viết đã giải thích lý do chưa. |
| 3 | **Đánh giá xong ở cuối chương 1 hoặc 2.** Ấn tượng đầu có quán tính. | Vấn đề nằm ở tóm tắt, mục lục, mở đầu, chương 1–2 được nâng một mức. |
| 4 | **Đọc như học giả và như người đọc thường.** Họ cần lập luận chặt, đồng thời cần văn bản rõ ràng, dễ theo dõi. | Phát hiện câu khó hiểu, thuật ngữ chưa định nghĩa, đoạn quá dày. |
| 5 | **Khó chịu với lỗi trình bày.** Vài lỗi thì bỏ qua được, nhưng lỗi lặp lại làm họ mất niềm tin vào cả dữ liệu. | Đối chiếu trích dẫn với danh mục tài liệu, kiểm tra số bảng và hình, gộp các lỗi cùng loại. |
| 6 | **Coi trọng sự mạch lạc.** Họ đọc rải rác qua nhiều ngày nên cần một "sợi chỉ đỏ" xuyên suốt. | Lập bảng câu hỏi → chương → kết luận. Kiểm tra lời dẫn dắt, tóm tắt cuối chương, thuật ngữ thống nhất. |
| 7 | **Coi trọng việc tương tác với tài liệu.** Họ cần tài liệu được phân tích và tổng hợp chứ không chỉ liệt kê. | Phát hiện kiểu tổng quan liệt kê "Tác giả A (năm) cho rằng…", và kiểm tra khoảng trống nghiên cứu. |
| 8 | **Cần một cách tiếp cận thuyết phục.** Họ chấp nhận nhiều phương pháp, miễn người viết biện hộ được lựa chọn của mình. | Kiểm tra lý do chọn phương pháp, sự khớp giữa phương pháp mô tả và việc đã làm, và các hạn chế. Ở ngành có cách tiếp cận chuẩn, chỉ những chỗ đi lệch chuẩn mới cần biện hộ. |
| 9 | **Cần phát hiện được diễn giải.** Phát hiện phải được phân tích và gắn với câu hỏi, không chỉ được liệt kê, và không được nói quá. | Phát hiện kết luận vượt dữ liệu (ví dụ từ tương quan suy ra nhân quả) và phần kết quả chỉ lặp lại bảng số liệu. |
| 10 | **Yêu cầu đóng góp đủ để công bố.** Đây là tiêu chí then chốt. "Mới" không có nghĩa là đột phá. | Kiểm tra đóng góp đã được nêu rõ chưa và có dựa trên kết quả không. Mức yêu cầu được điều chỉnh theo bậc học. |
| 11 | **Vừa phán xét vừa góp ý.** Ngay cả luận văn xuất sắc cũng nhận được nhiều góp ý. | Chế độ phụ: phân loại nhận xét bắt buộc và nhận xét gợi ý. |

Toàn bộ tiêu chí chi tiết nằm trong [`references/golding-criteria.md`](references/golding-criteria.md).

### Giới hạn cần biết

- Đây là mô tả **giám khảo thường đọc thế nào**, không phải quy chế chấm của trường nào. Chưa có nghiên cứu nào chứng minh làm theo các điểm này giúp tăng điểm.
- **Không có trọng số bằng số cho từng phần.** Golding không đo mức quan trọng tương đối, và bài tổng quan phạm vi gần nhất (Laflamme và cộng sự, 2026) kết luận câu hỏi này vẫn chưa có lời giải. Vì thế skill không chấm điểm, chỉ xếp mức độ cần sửa.
- Báo cáo không thay thế ý kiến của người hướng dẫn hay quy định của trường. Nếu bạn có phiếu chấm của trường, hãy đưa cho skill: tiêu chí của trường được ưu tiên về hình thức, còn 11 điểm của Golding dùng cho chất lượng nội dung.

---

## Cài đặt

### Claude Code (CLI, hoặc tab Code của ứng dụng Claude)

Clone repo vào thư mục skill cá nhân:

**Windows (PowerShell):**
```powershell
git clone https://github.com/Wis-olle/thesis-examiner-lens.git "$env:USERPROFILE\.claude\skills\thesis-examiner-lens"
```

**macOS / Linux:**
```bash
git clone https://github.com/Wis-olle/thesis-examiner-lens.git ~/.claude/skills/thesis-examiner-lens
```

Mở một phiên mới rồi gõ `/thesis-examiner-lens`, hoặc chỉ cần nói "chấm thử luận văn này", "review chương 2", "phản biện thử bài báo".

Cập nhật lên bản mới: `git -C ~/.claude/skills/thesis-examiner-lens pull`

### Claude.ai / phần chat của ứng dụng Claude

1. Tải file `thesis-examiner-lens.skill` ở mục [Releases](https://github.com/Wis-olle/thesis-examiner-lens/releases), hoặc tự nén thư mục repo (gồm `SKILL.md` và `references/`) thành file `.zip`.
2. Vào **Settings → Capabilities → Skills**, tải file lên.

---

## Ví dụ sử dụng

```
/thesis-examiner-lens chấm thử chương 1 và 2, file D:\luanvan\luanvan_v3.docx
```
```
Review phần tóm tắt và mở đầu bài báo này giúp mình: D:\paper\draft.pdf
```
```
Đây là nhận xét của 2 phản biện, phân loại giúp mình ý nào bắt buộc phải sửa: [dán nhận xét]
```

---

## Cấu trúc

```
thesis-examiner-lens/
├── SKILL.md                      # Quy trình: bối cảnh → đọc → mức độ → báo cáo
└── references/
    └── golding-criteria.md       # 11 điểm: giám khảo làm gì, lời khuyên, cách kiểm tra, dấu hiệu cảnh báo
```

## Trích dẫn nguồn

Nếu bạn dùng skill trong công việc học thuật, hãy trích dẫn các công trình gốc của Golding (xem đầu trang). Skill này là một cách diễn giải và áp dụng các công trình đó, không phải sản phẩm của tác giả gốc.
