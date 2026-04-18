---
name: 24-review-rules
description: "Review framework for AI coding artifacts (rules/commands/workflows/guidelines). Checklists, improvement suggestions, and report template."
---

# Review Rules – Hướng dẫn nhận xét & cải thiện cho AI Coding

**Mục đích**: Dùng tài liệu này khi **nhận xét ưu nhược điểm** và **đưa ra hướng giải pháp cải thiện** cho các cấu hình / hướng dẫn dùng với **mọi công cụ AI coding** (Cursor, Windsurf, Claude Code, GitHub Copilot, v.v.), nhằm đảm bảo chúng **đầy đủ, hoàn thiện, tối ưu và phù hợp nhất** cho từng loại tác vụ.

**Phạm vi áp dụng**:
- **Task instructions**: Mọi thứ dùng để giao tác vụ cụ thể cho AI (rules, commands, workflows, prompts, slash-commands, custom instructions…). Tùy từng công cụ mà tên gọi khác nhau; ở đây gọi chung là **task instructions**.
- **Guidelines**: Hướng dẫn chung, chuẩn hóa (coding style, conventions, best practices, constraints toàn dự án). **Tách riêng** vì không gắn một tác vụ cụ thể.

**Đầu vào (input) khi dùng**: User cần chỉ rõ **artifact cần review** (file path hoặc tên file + thư mục) và, nếu muốn, **công cụ AI coding** đang dùng. Nếu thiếu, AI có thể hỏi trước khi áp dụng khung.

---

## 0. Frontmatter bắt buộc (chỉ Task instructions)

**Đầu mỗi file** rules/commands/workflows **bắt buộc** có khối metadata sau (đặt ngay dòng đầu file, trước nội dung):

```yaml
---
description: mô tả về rules (tối đa 250 ký tự)
type: auto | manual | always
---
```

- **description**: Mô tả ngắn gọn mục đích và khi nào dùng artifact này; tối đa **250 ký tự**. Dùng để công cụ hoặc người dùng chọn đúng rule/command/workflow.
- **type**:
  - **auto** (mặc định): Công cụ tự quyết định khi nào áp dụng (VD: Apply Intelligently).
  - **manual**: Chỉ áp dụng khi user gọi trực tiếp (VD: slash command, chọn từ menu).
  - **always**: Luôn áp dụng mỗi khi có context phù hợp (cẩn thận với token và nhiễu).

**Lưu ý**: Yêu cầu này **không áp dụng cho Guidelines**. Chỉ áp dụng cho task instructions (rules, commands, workflows).

---

## 1. Khung đánh giá chung (dùng cho mọi artifact)

### 1.1 Checklist đánh giá nhanh

| Tiêu chí | Có? | Ghi chú |
|----------|-----|--------|
| **Mục đích rõ ràng** | ☐ | Artifact phục vụ đúng 1 (hoặc vài) tác vụ cụ thể |
| **Phạm vi xác định** | ☐ | Biết khi nào dùng / khi nào không dùng |
| **Cấu trúc có thứ tự** | ☐ | Bước / phase / section rõ ràng, không chồng chéo |
| **Đầu vào (input)** | ☐ | Yêu cầu rõ: user cần cung cấp gì (log, steps, env…) |
| **Đầu ra (output)** | ☐ | Format / deliverable rõ: report, checklist, code diff… |
| **Ràng buộc & cấm** | ☐ | Nêu rõ điều cấm (VD: không sửa code, không hardcode) |
| **Chất lượng** | ☐ | Có tiêu chí success / done / quality bar |
| **Ngôn ngữ** | ☐ | Quy định ngôn ngữ phản hồi (VD: tiếng Việt) |
| **Tool / hành động** | ☐ | Liệt kê tool/capability được dùng / không được dùng (nếu áp dụng) |

### 1.2 Nhận xét ưu điểm

- Liệt kê **điểm mạnh** của artifact (rõ ràng, đầy đủ, dễ áp dụng, phù hợp công cụ…).
- Giải thích ngắn **tại sao** đó là ưu điểm (VD: giảm ambiguity, tăng consistency).

### 1.3 Nhận xét nhược điểm / rủi ro

- Liệt kê **điểm yếu**, **thiếu sót**, **rủi ro** khi dùng (quá dài, quá ngắn, dễ hiểu nhầm, không khớp tool thực tế…).
- Phân loại:
  - **Critical**: ảnh hưởng trực tiếp đến kết quả hoặc an toàn (VD: sửa nhầm file).
  - **Important**: làm giảm hiệu quả hoặc chất lượng (VD: thiếu bước verify).
  - **Nice-to-have**: cải thiện trải nghiệm hoặc maintainability.

### 1.4 Hướng giải pháp cải thiện

- Với mỗi nhược điểm, đề xuất **1 hướng cải thiện cụ thể** (thêm bước, thêm mục, rút gọn, tách task instruction…).
- Ưu tiên: Critical → Important → Nice-to-have.
- Ghi rõ **trade-off** nếu có (VD: thêm bước = đầy đủ hơn nhưng chậm hơn).

---

## 2. Phân tách Fast vs Hard – Khi nào dùng khung nào

Nhiều tác vụ có **2 biến thể**:
- **Fast / Simple**: cho task đơn giản, scope nhỏ, thời gian ngắn.
- **Hard / Complex**: cho task phức tạp, đa bước, cần phân tích sâu.

Khi review **task instructions**, cần **xác định artifact đang là Fast hay Hard** (hoặc bản “General” sẽ tách thành hai), rồi áp dụng khung tương ứng bên dưới.  
**Guidelines** không phân Fast/Hard; chỉ áp dụng §1.

---

## 3. Khung review cho Task Instructions – phiên bản FAST / SIMPLE

**Áp dụng cho**: Task instructions dành cho tác vụ **nhanh, đơn giản, ít bước**.

### 3.1 Tiêu chí bắt buộc (Fast)

| Tiêu chí | Mô tả | Đánh giá |
|----------|--------|----------|
| **Thời gian mục tiêu** | Có ước lượng thời gian hoặc số bước (VD: &lt; 10 phút, 3–5 bước) | ☐ Đạt / ☐ Thiếu |
| **Ít bước, ít phase** | Không quá 4–5 bước/phase; không yêu cầu report dài | ☐ Đạt / ☐ Quá nặng |
| **Input tối thiểu** | Chỉ yêu cầu thông tin tối thiểu cần để bắt đầu (error, file, steps) | ☐ Đạt / ☐ Thừa |
| **Output ngắn gọn** | Deliverable ngắn: 1 root cause, vài evidence, vài bước verify | ☐ Đạt / ☐ Quá dài |
| **Không ép “deep”** | Không bắt buộc 5 Whys, multi-solution, risk assessment đầy đủ | ☐ Đạt / ☐ Quá nặng |
| **Escalate rõ ràng** | Có hướng dẫn khi nào chuyển sang bản Hard (VD: “nếu phức tạp → dùng X”) | ☐ Có / ☐ Không |

### 3.2 Ưu điểm điển hình (Fast)

- Nhanh, ít bước, dễ làm theo.
- Phù hợp task đơn giản, không tốn thời gian không cần thiết.
- Output đủ để dev/AI hành động ngay (fix nhanh, verify nhanh).

### 3.3 Nhược điểm điển hình (Fast)

- Quá ngắn → thiếu bước quan trọng (VD: không hỏi thêm thông tin).
- Không có “khi nào dừng” → dễ đi sâu không cần thiết hoặc dừng quá sớm.
- Thiếu mô tả / điều kiện áp dụng → công cụ hoặc người dùng khó chọn đúng lúc dùng.

### 3.4 Hướng cải thiện đề xuất (Fast)

- Thêm **một bước “Input check”** ngắn: thiếu gì thì hỏi user trước khi đào sâu.
- Thêm **mô tả ngắn** (một dòng hoặc vài từ) nếu công cụ hỗ trợ (metadata, description, label…) để dễ chọn đúng task.
- Thêm **1 câu “When to escalate”**: nếu phát hiện A, B, C → chuyển sang bản Hard.
- Giữ **output template ngắn** (1 trang A4 tương đương); tránh bắt buộc report dài như bản Hard.

---

## 4. Khung review cho Task Instructions – phiên bản HARD / COMPLEX

**Áp dụng cho**: Task instructions dành cho tác vụ **phức tạp, đa bước, cần phân tích sâu**.

### 4.1 Tiêu chí bắt buộc (Hard)

| Tiêu chí | Mô tả | Đánh giá |
|----------|--------|----------|
| **Phases / steps rõ ràng** | Có 4–6 phase hoặc step lớn, mỗi phase có objective và deliverables | ☐ Đạt / ☐ Thiếu |
| **Input đầy đủ** | Có bước thu thập/thẩm vấn (context, log, env, reproduction, history) | ☐ Đạt / ☐ Thiếu |
| **Phân tích có phương pháp** | Có kỹ thuật rõ (VD: 5 Whys, data flow, control flow, risk assessment) | ☐ Đạt / ☐ Mơ hồ |
| **Nhiều giả thuyết / phương án** | Khuyến khích nhiều root cause hoặc nhiều solution, có ranking | ☐ Đạt / ☐ Thiếu |
| **Evidence & verification** | Mọi kết luận gắn với evidence (code, log, link); có bước verify | ☐ Đạt / ☐ Thiếu |
| **Output có cấu trúc** | Template report đầy đủ: summary, root cause(s), evidence, impact, next steps | ☐ Đạt / ☐ Thiếu |
| **Ràng buộc & cấm** | Nêu rõ tool/hành động cấm (VD: không sửa code trong bugfinder) | ☐ Đạt / ☐ Thiếu |
| **Edge cases / special** | Có mục cho multiple root causes, intermittent, inconclusive… | ☐ Có / ☐ Không |

### 4.2 Ưu điểm điển hình (Hard)

- Đầy đủ, dùng được cho task phức tạp, đa module.
- Có cấu trúc và checklist → giảm bỏ sót, tăng consistency.
- Output đủ chi tiết để handoff, document, hoặc review.

### 4.3 Nhược điểm điển hình (Hard)

- Quá dài → AI/user bỏ bớt bước hoặc làm qua loa.
- Tên tool/capability được nhắc không khớp môi trường thực tế (mỗi công cụ AI coding có bộ tool khác nhau).
- Thiếu “khi nào dùng Fast thay vì Hard” → dùng nhầm bản nặng cho task đơn giản.

### 4.4 Hướng cải thiện đề xuất (Hard)

- Thêm **Step 0 – Input clarification**: thiếu thông tin quan trọng thì hỏi user trước khi vào phase nặng.
- **Chuẩn hóa tên tool/capability** với công cụ đang dùng (đọc file, tìm kiếm code, chạy lệnh, search web…) và ghi chú nếu có alias hoặc tên khác giữa các nền tảng.
- Thêm **một đoạn “When to use Fast instead”**: nếu task đơn giản, scope nhỏ → dùng bản Fast để tiết kiệm thời gian.
- Cân nhắc **bản report rút gọn (optional)** cho trường hợp “đã chắc root cause” để tránh luôn phải viết full template.

---

## 5. Khung review cho Task Instructions (mọi công cụ)

**Áp dụng cho**: Bất kỳ task instruction nào (rule, command, workflow, prompt…), không phụ thuộc tên gọi của từng công cụ.

### 5.1 Tiêu chí chung

| Tiêu chí | Mô tả | Đánh giá |
|----------|--------|----------|
| **Frontmatter (§0)** | Có khối `---` với `description` (tối đa 250 ký tự) và `type` (auto/manual/always; mặc định auto) | ☐ Đạt / ☐ Thiếu |
| **Identity & role** | Rõ “AI đóng vai trò gì” khi làm task này (VD: Debugging specialist, Reviewer) | ☐ Có / ☐ Không |
| **Language** | Quy định ngôn ngữ phản hồi (VD: Vietnamese) | ☐ Có / ☐ Không |
| **Workflow** | Có danh sách bước/phases rõ ràng | ☐ Có / ☐ Không |
| **Deliverables** | Mỗi phase có đầu ra cụ thể | ☐ Có / ☐ Mơ hồ |
| **Tool / capability** | Nếu nhắc tool (đọc file, search, chạy test…), tên có khớp với công cụ đang dùng không | ☐ Khớp / ☐ Không / ☐ Không áp dụng |
| **Template / format** | Có template input/output (VD: bug report, summary) | ☐ Có / ☐ Không |

### 5.2 Fast vs Hard cho Task Instructions

- **Fast**: ít phase (3–4), ít deliverables, thời gian ngắn; có hướng dẫn escalate sang bản Hard.
- **Hard**: nhiều phase (5–6), deliverables đầy đủ, có risk assessment / multiple solutions; có gợi ý “dùng Fast nếu đơn giản”.

---

## 6. Khung review cho Guidelines (riêng biệt)

**Áp dụng khi** artifact là **guidelines** (coding style, conventions, best practices, constraints toàn dự án). Không phân Fast/Hard.

### 6.1 Tiêu chí cho Guidelines

| Tiêu chí | Mô tả | Đánh giá |
|----------|--------|----------|
| **Phạm vi** | Rõ áp dụng cho toàn repo / từng ngôn ngữ / từng loại file | ☐ Đạt / ☐ Thiếu |
| **Cụ thể** | Có ví dụ do/don’t, snippet, hoặc link đến tool (linter, formatter) | ☐ Đạt / ☐ Mơ hồ |
| **Có thể áp dụng tự động** | Nếu có thể (linter, formatter), có hướng dẫn cấu hình | ☐ Có / ☐ Không / ☐ N/A |
| **Ưu tiên** | Rõ điều bắt buộc vs khuyến nghị | ☐ Đạt / ☐ Thiếu |
| **Cập nhật** | Có thể bảo trì khi stack/team thay đổi | ☐ Đạt / ☐ Thiếu |

### 6.2 Nhận xét và cải thiện Guidelines

- Ưu điểm: rõ ràng, có ví dụ, dễ tra cứu, đồng bộ với linter/formatter.
- Nhược điểm: quá dài, mâu thuẫn với nhau, lỗi thời, không có ví dụ.
- Cải thiện: thêm ví dụ, tách “bắt buộc” vs “khuyến nghị”, đồng bộ với config hiện có.

---

## 7. Quy trình thực hiện review (recommended workflow)

1. **Xác định artifact**: Task instruction (rule/command/workflow/prompt…) hay Guidelines; tên file và đường dẫn (nếu có).
2. **Nếu là Task instruction**: Xác định biến thể Fast hay Hard (hoặc “General” cần tách).
3. **Áp dụng khung**: §1 cho mọi artifact; thêm §3 (Fast) hoặc §4 (Hard) cho task instructions; thêm §5 cho task instructions; nếu là Guidelines thì dùng §1 + §6.
4. **Điền checklist**: Đánh giá từng tiêu chí (đạt / thiếu / không áp dụng).
5. **Viết nhận xét**: Ưu điểm (§1.2), Nhược điểm (§1.3), phân loại Critical/Important/Nice-to-have.
6. **Đề xuất cải thiện**: Theo §1.4 và các mục “Hướng cải thiện” của Fast (§3.4) / Hard (§4.4) / Guidelines (§6.2).
7. **Tóm tắt**: 3–5 bullet “nên làm ngay” và “nên làm sau”.

---

**Ngôn ngữ báo cáo**: Báo cáo review viết bằng **tiếng Việt** (trừ khi user yêu cầu khác). Thuật ngữ kỹ thuật giữ nguyên (VD: Frontmatter, Task instruction, Fast/Hard).

## 8. Template báo cáo review (copy-paste)

```markdown
## Review: [Tên artifact]

- **Loại**: Task instruction / Guidelines
- **File/Path**: 
- **Biến thể** (chỉ task instruction): Fast / Hard / General

### 1. Checklist chung
[Điền theo §1.1; ghi Đạt/Thiếu cho từng dòng]

### 2. Ưu điểm
- 
- 

### 3. Nhược điểm
- **Critical**: 
- **Important**: 
- **Nice-to-have**: 

### 4. Hướng cải thiện
- (Critical) 
- (Important) 
- (Nice-to-have) 

### 5. Task instruction: Fast/Hard (nếu áp dụng)
- Tiêu chí Fast (§3.1) hoặc Hard (§4.1): [Đạt/Thiếu từng mục]
- Đề xuất: [Theo §3.4 hoặc §4.4]

### 6. Guidelines (nếu áp dụng)
- Tiêu chí §6.1: [Đạt/Thiếu]
- Đề xuất: [Theo §6.2]

### 7. Tóm tắt
- **Nên làm ngay**: 
- **Nên làm sau**: 
```

---

## 9. Ví dụ / Ghi chú (tùy từng repo)

Trong từng repo, bạn có thể giữ một bảng tham chiếu nhanh: tên artifact, loại (task instruction / guidelines), biến thể (Fast / Hard / -), ghi chú ngắn. Tên và cách gọi (rule, command, workflow, prompt…) **tùy theo công cụ AI coding** bạn dùng; khung review trên áp dụng chung cho mọi nền tảng.

Khi review từng artifact, dùng cột “Biến thể” để chọn khung Fast (§3) hay Hard (§4), và điền template §8.
