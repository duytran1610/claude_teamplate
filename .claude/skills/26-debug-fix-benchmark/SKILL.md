---
name: 26-debug-fix-benchmark
description: "Benchmark template for debug/fix workflow quality. Version and workflow comparison with overall conclusions."
---

# 🔍 Debug/Fix Workflow Benchmark Template

## Purpose
Template chuẩn hóa để đánh giá chất lượng bất kỳ workflow debug/fix nào trên **58 tiêu chí**, chia thành **8 nhóm**. Sử dụng template này để:
- Đánh giá một workflow mới sau khi viết xong
- So sánh hai hoặc nhiều workflows với nhau
- Đo lường tiến trình cải thiện giữa các phiên bản (v1 → v2 → v3)
- Xác định điểm yếu cần nâng cấp

## Language Requirements
Báo cáo đánh giá phải viết bằng tiếng Việt. Giữ nguyên thuật ngữ kỹ thuật bằng tiếng Anh. Thang điểm 1–10 cho mỗi tiêu chí.

## Input Requirements
Người dùng cung cấp workflow file path cần đánh giá. Nếu so sánh nhiều workflows, cung cấp tất cả file paths. Nếu đánh giá phiên bản mới, cung cấp cả phiên bản cũ để so sánh hoặc điểm số phiên bản cũ nếu đã có báo cáo trước đó.

## Required Tools
Sử dụng view để đọc toàn bộ nội dung workflow cần đánh giá. Sử dụng codebase-retrieval nếu cần tìm các workflows liên quan để so sánh. Sử dụng str-replace-editor để tạo file báo cáo kết quả.

## Evaluation Process

### Bước 1: Đọc và Phân Tích Workflow
Đọc toàn bộ nội dung workflow cần đánh giá. Ghi nhận cấu trúc, số phases, bug types covered, templates, success criteria, escalation guidance, và tất cả các thành phần quan trọng.

### Bước 2: Chấm Điểm 58 Tiêu Chí
Chấm điểm từng tiêu chí theo thang 1–10 với tiêu chuẩn sau:

**Thang điểm chuẩn:**
- **10/10**: Tiêu chí được xử lý hoàn hảo, chi tiết, có ví dụ cụ thể, không thiếu bất kỳ khía cạnh nào. Đây là mức benchmark cao nhất.
- **9/10**: Rất tốt, có đề cập chi tiết nhưng thiếu một khía cạnh nhỏ hoặc thiếu ví dụ cụ thể.
- **8/10**: Tốt, có đề cập đầy đủ nhưng thiếu chiều sâu hoặc thiếu advanced techniques.
- **7/10**: Khá, có đề cập nhưng ở mức chung chung, thiếu chi tiết triển khai cụ thể.
- **6/10**: Trung bình khá, có nhắc đến nhưng không đủ để hướng dẫn thực thi.
- **5/10**: Trung bình, chỉ nhắc qua hoặc ẩn trong nội dung khác.
- **4/10**: Yếu, chỉ gián tiếp liên quan, không có hướng dẫn cụ thể.
- **3/10**: Rất yếu, gần như không đề cập.
- **2/10**: Thiếu hoàn toàn, chỉ có thể suy ra gián tiếp từ context khác.
- **1/10**: Không có bất kỳ dấu hiệu nào liên quan đến tiêu chí.

**Quy tắc chấm điểm:**
- Mỗi điểm phải có ghi chú giải thích ngắn gọn TẠI SAO cho điểm đó
- Trích dẫn cụ thể từ workflow khi cho điểm 9–10 để chứng minh
- Giải thích thiếu sót cụ thể khi cho điểm dưới 8
- Không làm tròn trung bình, tính chính xác đến 2 chữ số thập phân
- Tổng trung bình = tổng tất cả điểm ÷ 58 (không phải trung bình của trung bình nhóm)

### Bước 3: Tổng Hợp và Kết Luận
Tính trung bình từng nhóm và tổng. Đếm star rating. So sánh với phiên bản trước nếu có. Đưa ra kết luận và đề xuất cải thiện.

---

## 📊 TEMPLATE BÁO CÁO ĐÁNH GIÁ

Sử dụng cấu trúc dưới đây để tạo báo cáo. Thay thế tất cả `[placeholder]` bằng giá trị thực tế. Tạo báo cáo dưới dạng file markdown riêng biệt.

<!-- BẮT ĐẦU TEMPLATE — Copy từ đây -->

# 📊 BÁO CÁO ĐÁNH GIÁ: [Tên Workflow] — [Phiên bản]

> **Ngày đánh giá**: [YYYY-MM-DD]
> **File**: [đường dẫn file]
> **Phiên bản**: [v1/v2/v3...]
> **Tổng số tiêu chí đánh giá: 58**

---

## 📋 Tổng quan Workflow

| Thuộc tính | Giá trị |
|---|---|
| **Số phases** | [số] |
| **Bug patterns** | [số] nhóm |
| **Success criteria** | [số] items |
| **Templates** | [số] — [liệt kê] |
| **Escalation criteria** | [số] |
| **Pitfalls** | [số] |
| **Dung lượng** | ~[số]KB |
| **Thời gian ước tính** | [range] phút |

---

## 1. BẢNG ĐIỂM 58 TIÊU CHÍ — 8 NHÓM

### 1.1 Quy trình & Cấu trúc (Process & Structure) — 6 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 1 | Cấu trúc phases rõ ràng | [1-10] | [giải thích] |
| 2 | Tính tuần tự (sequential enforcement) | [1-10] | [giải thích] |
| 3 | Objectives mỗi phase | [1-10] | [giải thích] |
| 4 | Deliverables mỗi phase | [1-10] | [giải thích] |
| 5 | Pre-fix preparation | [1-10] | [giải thích] |
| 6 | Post-fix actions | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷6)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 1:**
- #1: Phases có được đánh số rõ ràng không? Có format nhất quán (Objective → Content → Deliverables) không?
- #2: Có gate-keeping giữa các phases không? Có quy định "không được bỏ qua phase" không?
- #3: Mỗi phase có bắt đầu bằng mục tiêu cụ thể không? Có giải thích TẠI SAO phase quan trọng không?
- #4: Mỗi phase có kết thúc bằng danh sách deliverables cụ thể không?
- #5: Có thu thập đầy đủ thông tin trước khi bắt đầu không? Có đánh giá severity/urgency không? Có kiểm tra backup không?
- #6: Có bước post-fix không? Có conventional commit không? Có post-mortem không? Có cross-reference không?

### 1.2 Phân tích Root Cause (Root Cause Analysis) — 6 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 7 | Phương pháp phân tích (five whys, differential diagnosis, fault tree) | [1-10] | [giải thích] |
| 8 | Bug classification (số loại + chi tiết mỗi loại) | [1-10] | [giải thích] |
| 9 | Multiple root causes handling | [1-10] | [giải thích] |
| 10 | Depth of analysis (advanced techniques per bug type) | [1-10] | [giải thích] |
| 11 | Evidence-based analysis (yêu cầu bằng chứng cụ thể) | [1-10] | [giải thích] |
| 12 | Contract verification (preconditions, postconditions, invariants) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷6)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 2:**
- #7: Có bao nhiêu phương pháp phân tích? Five whys? Differential diagnosis? Fault tree analysis? Hay chỉ "phân tích" chung chung?
- #8: Có bao nhiêu loại bug được phân loại? Mỗi loại có dấu hiệu + nguyên nhân + kỹ thuật sửa riêng không? Benchmark: 10 loại (Logic, State, Data Flow, Concurrency, Integration, Memory, Resource, Performance, Numerical, Security)
- #9: Có xử lý trường hợp nhiều root causes không? Có ranking by evidence không? Có fault tree decomposition không?
- #10: Mỗi loại bug có advanced techniques riêng không? Ví dụ: race condition → happens-before, ABA problems; memory → resource count tracking, lifecycle analysis
- #11: Có yêu cầu bằng chứng cụ thể (log lines, code locations, reproduction steps) không? Có "do not guess" enforcement không?
- #12: Có kiểm tra contracts (function signatures, parameter ranges, preconditions, postconditions, invariants) không?

### 1.3 Thiết kế Giải pháp (Solution Design) — 6 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 13 | Multi-solution approach (≥2 solutions comparison) | [1-10] | [giải thích] |
| 14 | Risk assessment (breaking changes, deployment impact) | [1-10] | [giải thích] |
| 15 | Correctness verification (contract compliance, edge cases) | [1-10] | [giải thích] |
| 16 | Maintainability (cognitive complexity, extensibility, testability) | [1-10] | [giải thích] |
| 17 | Technical debt assessment (introduces/resolves debt) | [1-10] | [giải thích] |
| 18 | Fix plan (files, changes, implementation order) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷6)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 3:**
- #13: Có yêu cầu ≥2 solutions không? Có so sánh theo nhiều tiêu chí không?
- #14: Có đánh giá breaking changes không? Có migration steps không? Có deployment order không?
- #15: Có kiểm tra fix xử lý đúng tất cả scenarios không? Có verify against contracts không?
- #16: Có đánh giá tác động lên code clarity, testability, cognitive complexity, extensibility không?
- #17: Có section riêng về technical debt không? Có đánh giá fix tạo/giải quyết debt không?
- #18: Có liệt kê files cần thay đổi không? Có mô tả thay đổi cụ thể không? Có implementation order không?

### 1.4 Triển khai Fix (Implementation) — 7 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 19 | Atomic changes (testable in isolation, reversible) | [1-10] | [giải thích] |
| 20 | Test immediately after each change | [1-10] | [giải thích] |
| 21 | Error handling (input validation, resource cleanup, exception handling) | [1-10] | [giải thích] |
| 22 | Rollback plan (specific steps, commands, revert procedure) | [1-10] | [giải thích] |
| 23 | Code quality (single responsibility, no sensitive info, style) | [1-10] | [giải thích] |
| 24 | Linter/static analysis (check after changes) | [1-10] | [giải thích] |
| 25 | Debug instrumentation cleanup (remove ALL debug code) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷7)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 4:**
- #19: Có yêu cầu "one logical change at a time" không? Có "testable in isolation" không? Có "reversible" không?
- #20: Có yêu cầu test ngay sau mỗi thay đổi không? Có hướng dẫn xử lý khi test fail không?
- #21: Có hướng dẫn thêm error handling không? Input validation? Resource cleanup? Exception handling? "Does not silently swallow"?
- #22: Có rollback plan cụ thể không? Có specific file paths không? Có rollback commands không?
- #23: Có yêu cầu code quality trong fix không? Single responsibility? Không lộ sensitive info?
- #24: Có yêu cầu chạy linter sau thay đổi không? Cả khi thêm VÀ khi xóa code?
- #25: Có yêu cầu xóa TOÀN BỘ debug code không? Có liệt kê cụ thể loại debug code (print, timing, counters) không? Có verify bằng linter không?

### 1.5 Testing & Verification — 6 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 26 | Test strategy đa tầng (unit, integration, regression, edge, stress, precision) | [1-10] | [giải thích] |
| 27 | Edge case testing (boundary, variations of original trigger) | [1-10] | [giải thích] |
| 28 | Performance verification (timing, benchmark, specific metrics) | [1-10] | [giải thích] |
| 29 | Verification checklist (comprehensive per-phase checklist) | [1-10] | [giải thích] |
| 30 | Explicit confirmation (log evidence + user confirmation + multiple runs) | [1-10] | [giải thích] |
| 31 | Intermittent bug verification (multiple runs, stress, timing analysis) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷6)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 5:**
- #26: Có bao nhiêu loại test? Unit? Integration? Regression? Edge case? Stress? Precision? Hay chỉ "chạy test" chung chung?
- #27: Có yêu cầu test edge cases cụ thể không? Có "variations of original trigger" không? Có boundary testing không?
- #28: Có đo performance before/after không? Có benchmark không? Có metrics cụ thể không?
- #29: Có checklist verification toàn diện không? Có cover tất cả phases không?
- #30: Có yêu cầu cả log evidence VÀ user confirmation không? Có "multiple verification runs" không?
- #31: Có hướng dẫn verify intermittent bugs không? Có yêu cầu nhiều runs (success + failure) không? Có stress testing không?

### 1.6 Xử lý Bugs Phức tạp (Complex Bug Handling) — 10 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 32 | Race condition (happens-before, ABA, lock logging, stress) | [1-10] | [giải thích] |
| 33 | Memory leak (lifecycle tracking, resource count, profiling) | [1-10] | [giải thích] |
| 34 | Multi-module (blast radius, dependency map, contracts) | [1-10] | [giải thích] |
| 35 | Intermittent (differential analysis, timing correlation, stress amplification) | [1-10] | [giải thích] |
| 36 | Concurrency (ABA, happens-before, lock logging, thread safety) | [1-10] | [giải thích] |
| 37 | Architecture (component mapping, implicit assumptions, blast radius) | [1-10] | [giải thích] |
| 38 | Distributed (cascade failures, correlation IDs, idempotency, contract logging) | [1-10] | [giải thích] |
| 39 | Numerical instability (precision logging, catastrophic cancellation, overflow) | [1-10] | [giải thích] |
| 40 | Resource exhaustion (pool exhaustion, unbounded growth, lifecycle tracking) | [1-10] | [giải thích] |
| 41 | Security vulnerabilities (injection tracing, auth flow, data masking) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷10)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 6:**
- #32: Có hướng dẫn xử lý race condition không? happens-before? ABA? Lock logging? Thread amplification? Sanitizer tools?
- #33: Có hướng dẫn tìm memory leak không? Resource count tracking? Lifecycle analysis? Profiling tools?
- #34: Có blast radius assessment không? Dependency map? Contract verification giữa modules?
- #35: Có differential analysis (success vs failure runs) không? Timing correlation? Stress amplification? Yêu cầu bao nhiêu runs?
- #36: Có xử lý deadlock, thread safety, check-then-act, incomplete publication không? Khác #32 vì #36 về concurrency tổng quát
- #37: Có component mapping không? Có identify implicit assumptions không? Có blast radius cho fix không?
- #38: Có xử lý cascade failures không? Correlation ID tracing? Idempotency verification? Contract verification giữa services?
- #39: Có section riêng cho numerical bugs không? Precision logging? Catastrophic cancellation? Overflow/underflow? Reference comparison? Benchmark: cần section riêng với investigation techniques
- #40: Có xử lý resource exhaustion không? Pool exhaustion? Unbounded growth detection? Event listener accumulation? Có resource count comparison start/end không?
- #41: Có section riêng cho security bugs không? Injection tracing? Auth flow logging? Data masking? Data exposure checks? Benchmark: cần section riêng với investigation techniques

### 1.7 Tính Chuyên nghiệp (Professionalism) — 11 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 42 | Scope definition (khi nào dùng, khi nào KHÔNG dùng) | [1-10] | [giải thích] |
| 43 | Time estimation (range phút/giờ) | [1-10] | [giải thích] |
| 44 | Input template (severity, urgency, reproduction steps, frequency) | [1-10] | [giải thích] |
| 45 | Output template (structured report with multiple sections) | [1-10] | [giải thích] |
| 46 | Pitfalls / Anti-patterns (explicit list with WHY explanation) | [1-10] | [giải thích] |
| 47 | Tool selection (mapping tools to tasks, profiling, timing) | [1-10] | [giải thích] |
| 48 | Quick reference checklist (per-phase completion check) | [1-10] | [giải thích] |
| 49 | Success criteria (numbered list of completion conditions) | [1-10] | [giải thích] |
| 50 | Escalation guidance (specific criteria for when to escalate) | [1-10] | [giải thích] |
| 51 | Commit format (conventional commit with investigation summary) | [1-10] | [giải thích] |
| 52 | Severity/Urgency assessment (classification system) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷11)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 7:**
- #42: Có "When to Use" VÀ "Do NOT use" (negative scope) không?
- #43: Có ước tính thời gian cụ thể (range) không?
- #44: Có template input yêu cầu severity, urgency, frequency, environment, expected vs actual không?
- #45: Có template output báo cáo nhiều phần (input → investigation → root cause → solution → verification → post-mortem → cleanup) không? Bao nhiêu fields?
- #46: Có danh sách pitfalls/anti-patterns explicit không? Có giải thích TẠI SAO mỗi pitfall nguy hiểm không? Benchmark: ≥7 pitfalls
- #47: Có liệt kê tools cần dùng không? Có mapping tool → task không? Có profiling, timing, resource counting guidance không?
- #48: Có checklist tham khảo nhanh cover tất cả phases không?
- #49: Có danh sách success criteria đánh số không? Benchmark: ≥12 items
- #50: Có tiêu chí escalation cụ thể không? Benchmark: ≥6 tiêu chí
- #51: Có yêu cầu conventional commit format không? Có template cụ thể không?
- #52: Có hệ thống phân loại severity (Critical/High/Medium/Low) và urgency không?

### 1.8 Documentation & Knowledge Sharing — 6 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 53 | Comment philosophy (why vs what, reference root cause) | [1-10] | [giải thích] |
| 54 | Commit message (conventional format with root cause + method) | [1-10] | [giải thích] |
| 55 | Knowledge sharing (post-mortem, cross-reference, automated checks, monitoring) | [1-10] | [giải thích] |
| 56 | Post-mortem (structured questions about root cause, gaps, prevention) | [1-10] | [giải thích] |
| 57 | Cross-reference (search for similar bugs, fix all instances) | [1-10] | [giải thích] |
| 58 | Preventive measures (linter rules, tests, monitoring, process changes) | [1-10] | [giải thích] |
| | **Tổng** | **[sum]** | |
| | **Trung bình (÷6)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 8:**
- #53: Có hướng dẫn cách comment fix code không? "explain WHY not WHAT"? Reference root cause? Phân biệt debug comments vs fix comments?
- #54: Có yêu cầu conventional commit không? Có template cụ thể `fix(module): desc` không? Có yêu cầu ghi root cause + method không?
- #55: Có đầy đủ: post-mortem + cross-reference + automated checks + monitoring + process improvement không?
- #56: Có structured post-mortem không? Bao nhiêu câu hỏi? Benchmark: ≥5 câu hỏi (what, how, why undetected, prevention, process)
- #57: Có yêu cầu tìm similar bugs trong codebase không? Có yêu cầu fix tất cả instances không?
- #58: Có đề xuất preventive measures cụ thể không? Linter rules? Unit tests? Monitoring? Alerting? Process changes?

---

## 2. BẢNG TỔNG KẾT THEO NHÓM

| # | Nhóm tiêu chí | Số TC | Tổng điểm | Trung bình |
|---|---|:---:|:---:|:---:|
| 1 | Quy trình & Cấu trúc | 6 | [sum] | [avg] |
| 2 | Phân tích Root Cause | 6 | [sum] | [avg] |
| 3 | Thiết kế Giải pháp | 6 | [sum] | [avg] |
| 4 | Triển khai Fix | 7 | [sum] | [avg] |
| 5 | Testing & Verification | 6 | [sum] | [avg] |
| 6 | Xử lý Bugs Phức tạp | 10 | [sum] | [avg] |
| 7 | Tính Chuyên nghiệp | 11 | [sum] | [avg] |
| 8 | Documentation & Knowledge | 6 | [sum] | [avg] |
| | **TỔNG** | **58** | **[grand_sum]** | **[grand_avg]** |

> **Cách tính tổng trung bình**: tổng tất cả điểm ÷ 58 (KHÔNG phải trung bình của trung bình nhóm)

---

## 3. STAR RATING

| Mức | Số tiêu chí | % |
|---|:---:|:---:|
| ⭐⭐⭐⭐⭐ (9.5–10) | [count] | [%] |
| ⭐⭐⭐⭐ (8–9.4) | [count] | [%] |
| ⭐⭐⭐ (6–7.9) | [count] | [%] |
| ⭐⭐ (4–5.9) | [count] | [%] |
| ⭐ (1–3.9) | [count] | [%] |
| **Tổng** | **58** | **100%** |

> Đếm chính xác từng tiêu chí vào đúng band. Kiểm chứng tổng = 58.

---

## 4. SO SÁNH PHIÊN BẢN (nếu có v1 → v2 → v3)

````text
v1:   [██...░░]  [score]/10
v2:   [██...░░]  [score]/10  (+[Δ%]%)
v3:   [██...░░]  [score]/10  (+[Δ%]%)
````

| Nhóm | v1 | v2 | v3 | Δ tổng |
|---|:---:|:---:|:---:|:---:|
| Quy trình & Cấu trúc | [avg] | [avg] | [avg] | [Δ] |
| Phân tích Root Cause | [avg] | [avg] | [avg] | [Δ] |
| Thiết kế Giải pháp | [avg] | [avg] | [avg] | [Δ] |
| Triển khai Fix | [avg] | [avg] | [avg] | [Δ] |
| Testing & Verification | [avg] | [avg] | [avg] | [Δ] |
| Xử lý Bugs Phức tạp | [avg] | [avg] | [avg] | [Δ] |
| Tính Chuyên nghiệp | [avg] | [avg] | [avg] | [Δ] |
| Documentation | [avg] | [avg] | [avg] | [Δ] |

---

## 5. TIÊU CHÍ CẦN CẢI THIỆN (điểm < 9.5)

| # | Tiêu chí | Điểm hiện tại | Thiếu gì | Cải thiện thế nào |
|---|---|:---:|---|---|
| [#] | [tên] | [điểm] | [thiếu gì cụ thể] | [đề xuất cải thiện cụ thể] |

---

## 6. KHẢ NĂNG TÌM/FIX BUGS THEO MỨC ĐỘ

| Mức bug | Điểm | Đủ dùng? |
|---|:---:|---|
| Easy (syntax, typo, single-file) | [1-10] | [Có/Quá nặng/Không đủ] |
| Medium (logic, state, multi-function) | [1-10] | [Có/Không] |
| Hard (multi-module, race condition, integration) | [1-10] | [Có/Không] |
| Super Hard (intermittent, distributed, numerical, security) | [1-10] | [Có/Không] |

---

## 7. KẾT LUẬN

| Metric | Giá trị |
|---|:---:|
| **Tổng số tiêu chí** | 58 |
| **Tổng điểm** | [grand_sum] |
| **Trung bình** | [grand_avg]/10 |
| **Tiêu chí = 10** | [count]/58 ([%]%) |
| **Tiêu chí ≥ 9.5** | [count]/58 ([%]%) |
| **Tiêu chí < 8** | [count]/58 ([%]%) |
| **Bug types covered** | [count] |
| **So với phiên bản trước** | [+Δ%] |

### Verdict

> [Kết luận tổng thể về chất lượng workflow, điểm mạnh, điểm yếu, và khuyến nghị sử dụng]

<!-- KẾT THÚC TEMPLATE -->

---

## 📊 BENCHMARK REFERENCE — Điểm chuẩn tham chiếu

Dưới đây là điểm số benchmark từ các workflows đã đánh giá, dùng làm tham chiếu khi chấm điểm workflows khác:

### Workflows đã đánh giá

| Workflow | Phiên bản | Tổng điểm | Trung bình | Tiêu chí ≥9.5 | Mục đích chính |
|---|---|:---:|:---:|:---:|---|
| `/13_fix` | v3 (final) | 579/580 | 9.98/10 | 57/58 (98%) | Fix pipeline toàn diện cho mọi loại bug |
| `/14_fix_hard` | v1 | 423/580 | 7.29/10 | 0/58 (0%) | Complex bug fix (6 steps) |
| `/15_debug` | v3 (final) | 579/580 | 9.98/10 | 57/58 (98%) | Investigation pipeline cho unknown root causes |
| `/15_debug` | v2 | 528/580 | 9.10/10 | 26/58 (45%) | (phiên bản trung gian) |
| `/15_debug` | v1 (gốc) | 284/580 | 4.90/10 | 1/58 (2%) | (phiên bản gốc) |

### Thang đánh giá tổng thể

| Mức | Trung bình | Mô tả |
|---|:---:|---|
| 🏆 Xuất sắc | 9.5–10.0 | Workflow hoàn chỉnh, gần tuyệt đối, sẵn sàng cho production |
| ⭐ Rất tốt | 8.5–9.4 | Chất lượng cao, có thể sử dụng ngay, cần polish nhỏ |
| ✅ Tốt | 7.5–8.4 | Sử dụng được, cần bổ sung một số areas |
| ⚠️ Trung bình | 6.0–7.4 | Cần cải thiện đáng kể trước khi sử dụng cho bugs phức tạp |
| ❌ Yếu | < 6.0 | Cần viết lại hoặc nâng cấp toàn diện |

### Điểm chuẩn theo nhóm (từ workflows tốt nhất)

| Nhóm | Benchmark (10/10) | Yêu cầu tối thiểu cho 10 điểm |
|---|:---:|---|
| Quy trình & Cấu trúc | 10.00 | 9 phases, Objective + Deliverables mỗi phase, gate-keeping, post-mortem |
| Phân tích Root Cause | 10.00 | ≥3 phương pháp (five whys + differential + fault tree), 10 bug types, contract verification |
| Thiết kế Giải pháp | 10.00 | ≥2 solutions comparison, risk + maintainability + tech debt assessment, rollback plan |
| Triển khai Fix | 10.00 | Atomic changes, test after each, error handling, rollback, linter, mandatory cleanup |
| Testing & Verification | 10.00 | 6+ test types, edge case variations, performance metrics, intermittent multi-run, checklist |
| Xử lý Bugs Phức tạp | 10.00 | 10 bug types with investigation techniques, section riêng cho numerical + security |
| Tính Chuyên nghiệp | 10.00 | Scope + anti-scope, time estimate, templates (input + output), ≥7 pitfalls, ≥12 success criteria, ≥6 escalation criteria, conventional commit, severity/urgency |
| Documentation | 10.00 | Comment philosophy, conventional commit, post-mortem ≥5 questions, cross-reference, preventive automated checks + monitoring |

---

## Important Rules

### Quy tắc tính toán
Tổng trung bình phải tính bằng tổng tất cả điểm chia cho 58, không phải trung bình của các trung bình nhóm vì các nhóm có số tiêu chí khác nhau (6, 6, 6, 7, 6, 10, 11, 6). Star rating phải đếm chính xác số tiêu chí trong mỗi band và kiểm chứng tổng bằng 58 trước khi đưa ra kết quả. Mọi trung bình phải tính chính xác đến 2 chữ số thập phân.

### Quy tắc đánh giá
Chấm điểm phải dựa trên nội dung thực tế trong workflow file, không dựa trên giả định hay suy luận. Mỗi điểm số phải có ghi chú giải thích. Khi cho điểm 9–10 phải trích dẫn cụ thể từ workflow để chứng minh. Khi cho điểm dưới 8 phải chỉ rõ thiếu sót cụ thể. Không được thiên vị bất kỳ workflow nào, đánh giá khách quan dựa trên tiêu chí.

### Quy tắc so sánh
Khi so sánh hai workflows, sử dụng cùng 58 tiêu chí và cùng thang điểm. Ghi rõ winner mỗi nhóm và tổng thể. Highlight tiêu chí có chênh lệch lớn nhất (Δ ≥ 3). Đưa ra bảng tình huống sử dụng (khi nào dùng workflow nào).
