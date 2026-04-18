---
name: 25-commands-agents-skills-benchmark
description: "Benchmark for Commands/Agents/Skills system quality. Version comparison and multi-layer architecture evaluation."
---

# 📊 Commands/Agents/Skills System Benchmark Template

## Purpose
Template chuẩn hóa để đánh giá chất lượng hệ thống Commands/Agents/Skills trên **57 tiêu chí**, chia thành **8 nhóm** có trọng số. Sử dụng template này để:
- Đánh giá hệ thống sau khi viết xong hoặc cập nhật
- So sánh giữa các phiên bản (v1 → v2 → v3)
- Đo lường mức độ hoàn thiện của kiến trúc 3 lớp (Command → Agent → Skill)
- Xác định điểm yếu cần nâng cấp trong từng lớp
- Đánh giá chất lượng điều phối (Orchestrator all.md)

## Language Requirements
Báo cáo đánh giá phải viết bằng tiếng Việt. Giữ nguyên thuật ngữ kỹ thuật bằng tiếng Anh. Thang điểm 1–10 cho mỗi tiêu chí.

## Input Requirements
Phạm vi đánh giá bao gồm toàn bộ thư mục `.claude/` với các thành phần:
- `commands/` — Tất cả command files (numbered standalone + non-numbered composite)
- `agents/` — Tất cả agent files (minimal, reference skills)
- `skills/` — Tất cả skill folders (SKILL.md với full workflow)

Nếu so sánh phiên bản, cung cấp điểm số phiên bản cũ nếu đã có báo cáo trước đó.

## Required Tools
Sử dụng Glob để liệt kê files trong `.claude/`. Sử dụng Read để đọc chi tiết nội dung từng file. Sử dụng Grep để kiểm tra sự nhất quán (phases, deliverables, rules). Sử dụng Write để tạo file báo cáo kết quả.

## Evaluation Process

### Bước 1: Inventory — Đếm và Phân Loại
Liệt kê tất cả files trong mỗi lớp. Đếm số lượng commands, agents, skills. Kiểm tra mapping 1:1 giữa command↔agent↔skill. Ghi nhận bất kỳ file nào thiếu hoặc thừa. Đồng thời kiểm tra quy ước tên file:
- Numbered standalone commands: `[XX]-[kebab-case].md`
- Non-numbered composite commands: `[kebab-case].md`
- Agents: `[kebab-case]-agent.md`
- Skills: `skills/[kebab-case]/SKILL.md`

### Bước 2: Structural Consistency — Kiểm Tra Cấu Trúc
Kiểm tra mỗi lớp có tuân thủ cấu trúc chuẩn không:

**Numbered Command Structure (Standalone):**
```
YAML frontmatter (description, type: auto)
Purpose
Language Requirements
Identity and Role (if applicable)
Workflow with Phases (Objective + Execution + Deliverables)
Quality Checklist
Expected Results
Important Rules (Required/Prohibited)
Best Practices Summary
```

**Non-Numbered Command Structure (Composite Orchestrator):**
```
YAML frontmatter (description, type: auto)
Purpose
Usage examples
Agent routing logic (simple vs complex)
Plan file check (if applicable)
Agent spawning instructions
Rules
```

**Agent Structure (Minimal):**
```
YAML frontmatter (name, description, model, skills[])
Role (1-3 sentences)
Instructions (reference skill workflow)
Total: under 20 lines
```

**Skill Structure (Full Workflow):**
```
Purpose
Language Requirements
Identity and Role
Workflow with Phases (Objective + Execution + Deliverables)
Quality Checklist
Expected Results
Important Rules
Best Practices
Depth equivalent to numbered command
```

### Bước 3: Chấm Điểm 57 Tiêu Chí
Chấm điểm từng tiêu chí theo thang 1–10 với tiêu chuẩn sau:

**Thang điểm chuẩn:**
- **10/10**: Hoàn hảo, chi tiết, không thiếu bất kỳ khía cạnh nào. Benchmark cao nhất.
- **9/10**: Rất tốt, có đề cập chi tiết nhưng thiếu một khía cạnh nhỏ.
- **8/10**: Tốt, đầy đủ nhưng thiếu chiều sâu hoặc thiếu advanced content.
- **7/10**: Khá, có đề cập nhưng ở mức chung chung.
- **6/10**: Trung bình khá, có nhắc đến nhưng không đủ chi tiết.
- **5/10**: Trung bình, chỉ nhắc qua.
- **4/10**: Yếu, chỉ gián tiếp liên quan.
- **3/10**: Rất yếu, gần như không đề cập.
- **2/10**: Thiếu hoàn toàn.
- **1/10**: Không có bất kỳ dấu hiệu nào.

**Quy tắc chấm điểm:**
- Mỗi điểm phải có ghi chú giải thích ngắn gọn TẠI SAO cho điểm đó
- Trích dẫn cụ thể từ file khi cho điểm 9–10 để chứng minh
- Giải thích thiếu sót cụ thể khi cho điểm dưới 8
- Không làm tròn trung bình, tính chính xác đến 2 chữ số thập phân
- Tổng trung bình = weighted average theo trọng số nhóm

### Bước 4: Tổng Hợp và Kết Luận
Tính trung bình từng nhóm và tổng (có trọng số). Đếm star rating. So sánh với phiên bản trước nếu có. Đưa ra kết luận và đề xuất cải thiện.

---

## 📊 TEMPLATE BÁO CÁO ĐÁNH GIÁ

Sử dụng cấu trúc dưới đây để tạo báo cáo. Thay thế tất cả `[placeholder]` bằng giá trị thực tế. Tạo báo cáo dưới dạng file markdown riêng biệt.

<!-- BẮT ĐẦU TEMPLATE — Copy từ đây -->

# 📊 BÁO CÁO ĐÁNH GIÁ HỆ THỐNG: Commands/Agents/Skills — [Phiên bản]

> **Ngày đánh giá**: [YYYY-MM-DD]
> **Phạm vi**: [số] file ([số] command + [số] agent + [số] skill)
> **Phiên bản**: [v1/v2/v3...]
> **Tổng số tiêu chí đánh giá: 57**

---

## 📋 Tổng quan Hệ thống

| Thuộc tính | Giá trị |
|---|---|
| **Số commands** | [số] (numbered: [số], non-numbered: [số]) |
| **Số agents** | [số] |
| **Số skills** | [số] |
| **Orchestrator** | [all.md — có/không] |
| **Kiến trúc** | 3 lớp: Command → Agent → Skill |
| **Mapping 1:1** | [có/không — chi tiết nếu không] |

---

## 1. BẢNG ĐIỂM 57 TIÊU CHÍ — 8 NHÓM (CÓ TRỌNG SỐ)

### 1.1 Kiến Trúc Cấu Trúc (Architecture & Structure) — Trọng số: 15% — 5 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 1 | Phân tách 3 lớp (Command/Agent/Skill boundaries) | [1-10] | [giải thích] |
| 2 | Quy ước đặt tên (naming conventions consistency) | [1-10] | [giải thích] |
| 3 | YAML Frontmatter nhất quán | [1-10] | [giải thích] |
| 4 | Tham chiếu chéo hợp lệ (cross-references) | [1-10] | [giải thích] |
| 5 | Ranh giới module (no content leaking between layers) | [1-10] | [giải thích] |
| | **Trung bình (÷5)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 1:**
- #1: Command chỉ chứa routing + templates? Agent chứa workflow chi tiết? Skill chứa reference knowledge? Không vi phạm ranh giới?
- #2: Numbered commands có theo format `[XX]-[kebab-case].md`? Non-numbered commands có theo format `[kebab-case].md`? Tất cả agent có suffix `-agent.md`? Skill nằm trong folder riêng với SKILL.md?
- #3: Tất cả file có YAML frontmatter (description, type)? Agent có (name, description, tools, model, skills)?
- #4: 100% cross-references hợp lệ? Command tham chiếu đúng agent? Agent tham chiếu đúng skill?
- #5: Command KHÔNG chứa workflow chi tiết? Agent KHÔNG chứa routing logic? Skill KHÔNG trùng lặp nội dung agent?

### 1.2 Chất Lượng Lớp Command (Command Layer Quality) — Trọng số: 10% — 8 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 6 | Phân loại đúng và naming đúng (Standalone vs Composite + filename pattern) | [1-10] | [giải thích] |
| 7 | Numbered: Workflow đầy đủ (phases với Objective/Execution/Deliverables) | [1-10] | [giải thích] |
| 8 | Numbered: Quality Checklist + Expected Results | [1-10] | [giải thích] |
| 9 | Non-numbered: Routing logic rõ ràng (simple vs complex) | [1-10] | [giải thích] |
| 10 | Non-numbered: Agent spawning instructions chi tiết | [1-10] | [giải thích] |
| 11 | Non-numbered: Plan file check (cho applicable commands) | [1-10] | [giải thích] |
| 12 | YAML frontmatter đầy đủ (description max 150 chars, type: auto) | [1-10] | [giải thích] |
| 13 | Rules section (Required/Prohibited practices) | [1-10] | [giải thích] |
| | **Trung bình (÷8)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 2:**
- #6: Numbered commands là standalone (self-contained workflow) và dùng format `[XX]-[kebab-case].md`? Non-numbered là composite (orchestrate agents) và dùng format `[kebab-case].md`?
- #7: Numbered commands có ≥3 phases, mỗi phase có Objective + Execution (≥3 sub-steps) + Deliverables?
- #8: Numbered commands có Quality Checklist + Expected Results sections?
- #9: Non-numbered commands có routing logic rõ ràng (if simple → agent A, if complex → planner + agent B)?
- #10: Non-numbered commands có instructions chi tiết để spawn agents (context injection, parameters)?
- #11: Commands quan trọng (feature, fix, optimize, refactor) có check for plan file logic?
- #12: Tất cả commands có YAML với description ≤150 chars + type: auto?
- #13: Có Rules section với Required và Prohibited practices?

### 1.3 Chất Lượng Lớp Agent (Agent Layer Quality) — Trọng số: 20% — 10 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 14 | YAML frontmatter đầy đủ (name, description, model, skills[]) | [1-10] | [giải thích] |
| 15 | Description max 150 chars, action-oriented | [1-10] | [giải thích] |
| 16 | Model selection phù hợp (sonnet default, opus for complex) | [1-10] | [giải thích] |
| 17 | Skills[] list chính xác (match skill directory names) | [1-10] | [giải thích] |
| 18 | Role section ngắn gọn (1-3 sentences) | [1-10] | [giải thích] |
| 19 | Instructions reference skill workflow | [1-10] | [giải thích] |
| 20 | File length under 20 lines | [1-10] | [giải thích] |
| 21 | Không chứa workflow detail (delegated to skill) | [1-10] | [giải thích] |
| 22 | Naming convention (kebab-case-agent.md) | [1-10] | [giải thích] |
| 23 | Name field matches filename (without .md) | [1-10] | [giải thích] |
| | **Trung bình (÷10)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 3:**
- #14: Tất cả agents có YAML với 4 fields: name, description, model, skills[]?
- #15: Description ≤150 chars, English, action-oriented (e.g., "Fix bugs with known root causes")?
- #16: Model = sonnet (default) hoặc opus (for complex analysis tasks)?
- #17: Skills[] list chính xác match với skill directory names (e.g., skills: [bugfinder])?
- #18: Role section 1-3 sentences mô tả scope của agent?
- #19: Instructions section reference skill workflow (e.g., "Follow the bugfinder skill workflow strictly")?
- #20: Tổng file length <20 lines (minimal agent pattern)?
- #21: Agent KHÔNG chứa workflow phases/steps (all detail in skill)?
- #22: Filename theo format `[kebab-case]-agent.md`?
- #23: YAML name field match filename (e.g., name: bugfinder-agent for bugfinder-agent.md)?

### 1.4 Chất Lượng Lớp Skill (Skill Layer Quality) — Trọng số: 10% — 5 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 24 | Workflow depth equivalent to numbered command | [1-10] | [giải thích] |
| 25 | Phases với Objective + Execution + Deliverables | [1-10] | [giải thích] |
| 26 | Language Requirements section | [1-10] | [giải thích] |
| 27 | Quality Checklist + Expected Results | [1-10] | [giải thích] |
| 28 | Important Rules (Required/Prohibited) | [1-10] | [giải thích] |
| | **Trung bình (÷5)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 4:**
- #24: SKILL.md có độ sâu tương đương numbered command? Không phải thin skill?
- #25: Mỗi phase có Objective + Execution (≥3 sub-steps) + Deliverables?
- #26: Có Language Requirements section (Vietnamese output, English internal)?
- #27: Có Quality Checklist + Expected Results sections?
- #28: Có Important Rules với Required và Prohibited practices?

### 1.5 Điều Phối Composite Commands (Composite Orchestration Quality) — Trọng số: 20% — 15 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 29 | Routing logic rõ ràng (simple vs complex paths) | [1-10] | [giải thích] |
| 30 | Agent selection chính xác (task→agent mapping) | [1-10] | [giải thích] |
| 31 | Plan file check logic (for applicable commands) | [1-10] | [giải thích] |
| 32 | Context injection (plan file path, user requirements) | [1-10] | [giải thích] |
| 33 | Sequential workflow (planner → pause → implementer) | [1-10] | [giải thích] |
| 34 | Usage examples (≥2 examples per command) | [1-10] | [giải thích] |
| 35 | Rules section (Required/Prohibited) | [1-10] | [giải thích] |
| 36 | Plan file naming convention (docs/plan_*_yyyymmdd.md) | [1-10] | [giải thích] |
| 37 | Permission to create plan files (explicit statement) | [1-10] | [giải thích] |
| 38 | No other markdown creation (only plan files allowed) | [1-10] | [giải thích] |
| 39 | Personal information section (name, email, github) | [1-10] | [giải thích] |
| 40 | Language requirements (Vietnamese response, English restatement) | [1-10] | [giải thích] |
| 41 | Note section (markdown restrictions, config rules) | [1-10] | [giải thích] |
| 42 | Error handling (what if plan missing, agent fails) | [1-10] | [giải thích] |
| 43 | Cross-command consistency (all composite follow same pattern) | [1-10] | [giải thích] |
| | **Trung bình (÷15)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 5:**
- #29: Composite commands có routing logic rõ ràng (if simple → agent, if complex → planner + agent)?
- #30: Task được map đúng agent (feature→feature-developer, fix→bugfinder+fix-bug, etc.)?
- #31: Commands quan trọng có check for existing plan file logic?
- #32: Agent spawning có inject context (plan file path, user requirements)?
- #33: Complex path có sequential workflow (planner → user approval → implementer)?
- #34: Mỗi composite command có ≥2 usage examples?
- #35: Có Rules section với Required và Prohibited practices?
- #36: Plan file naming theo format docs/plan_[type]_[name]_yyyymmdd.md?
- #37: Có explicit statement "allowed to create plan markdown without user permission"?
- #38: Có explicit statement "only plan files allowed, no other markdown"?
- #39: Có Personal Information section (Name: ntd237, Email, GitHub)?
- #40: Có Language Requirements (Vietnamese response, English restatement first)?
- #41: Có Note section (no markdown except README/plan, all params in config, follow guidelines)?
- #42: Có xử lý error cases (plan missing, agent fails, etc.)?
- #43: Tất cả composite commands follow cùng pattern nhất quán?

### 1.6 Tích Hợp Workflow & Luồng Dữ Liệu (Integration & Data Flow) — Trọng số: 10% — 5 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 44 | Composite → Agent → Skill chain hoạt động | [1-10] | [giải thích] |
| 45 | Plan file path injection vào agent | [1-10] | [giải thích] |
| 46 | Agent references skill correctly | [1-10] | [giải thích] |
| 47 | Skill workflow matches agent expectations | [1-10] | [giải thích] |
| 48 | Cross-command consistency (all follow same pattern) | [1-10] | [giải thích] |
| | **Trung bình (÷5)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 6:**
- #44: Composite command → agent → skill chain hoạt động đúng? Không bị broken references?
- #45: Composite commands inject plan file path vào agent prompt?
- #46: Agent skills[] list match với skill directory names?
- #47: Skill workflow depth match với agent expectations (không thin skills)?
- #48: Tất cả composite commands follow cùng pattern (routing, plan check, agent spawn)?

### 1.7 Chất Lượng Nội Dung & Chiều Sâu Kỹ Thuật (Content Quality) — Trọng số: 10% — 5 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 49 | Phases có Objective + Execution + Deliverables | [1-10] | [giải thích] |
| 50 | Execution có ≥3 labeled sub-steps per phase | [1-10] | [giải thích] |
| 51 | Sub-steps có action + tool + output | [1-10] | [giải thích] |
| 52 | Quality Checklist có ≥5 items | [1-10] | [giải thích] |
| 53 | Rules có Required và Prohibited sections | [1-10] | [giải thích] |
| | **Trung bình (÷5)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 7:**
- #49: Mỗi phase có Objective (1 sentence) + Execution + Deliverables (bullet list)?
- #50: Execution có ≥3 labeled sub-steps (e.g., **Step 1.1 — Name**:)?
- #51: Mỗi sub-step mô tả action + name tool + state output?
- #52: Quality Checklist có ≥5 items cụ thể, measurable?
- #53: Important Rules có Required practices + Prohibited practices?

### 1.8 Chất Lượng Ngôn Ngữ & Tài Liệu (Language & Documentation) — Trọng số: 5% — 4 tiêu chí

| # | Tiêu chí | Điểm | Ghi chú |
|---|---|:---:|---|
| 54 | YAML frontmatter đầy đủ và hợp lệ | [1-10] | [giải thích] |
| 55 | Language Requirements section (Vietnamese output, English internal) | [1-10] | [giải thích] |
| 56 | Format nhất quán (markdown structure, lists, code blocks) | [1-10] | [giải thích] |
| 57 | Tính rõ ràng văn phong (clear, unambiguous writing) | [1-10] | [giải thích] |
| | **Trung bình (÷4)** | **[avg]** | |

**Hướng dẫn chấm điểm nhóm 8:**
- #54: Tất cả files có YAML frontmatter đầy đủ và hợp lệ?
- #55: Có Language Requirements section (Vietnamese response, English restatement, English internal)?
- #56: Format nhất quán (markdown headers, bullet lists, code blocks)?
- #57: Viết rõ ràng, không mơ hồ? IF/THEN logic? Actionable instructions?

---

## 2. BẢNG TỔNG KẾT THEO NHÓM (CÓ TRỌNG SỐ)

| # | Nhóm tiêu chí | Trọng số | Số TC | Trung bình | Điểm có trọng số |
|---|---|:---:|:---:|:---:|:---:|
| 1 | Kiến Trúc Cấu Trúc | 15% | 5 | [avg] | [avg × 0.15] |
| 2 | Chất Lượng Command | 10% | 8 | [avg] | [avg × 0.10] |
| 3 | Chất Lượng Agent | 20% | 10 | [avg] | [avg × 0.20] |
| 4 | Chất Lượng Skill | 10% | 5 | [avg] | [avg × 0.10] |
| 5 | Điều Phối Composite | 20% | 15 | [avg] | [avg × 0.20] |
| 6 | Tích Hợp & Luồng dữ liệu | 10% | 5 | [avg] | [avg × 0.10] |
| 7 | Chất Lượng Kỹ thuật | 10% | 5 | [avg] | [avg × 0.10] |
| 8 | Ngôn Ngữ & Tài liệu | 5% | 4 | [avg] | [avg × 0.05] |
| | **TỔNG** | **100%** | **57** | | **[weighted_total]** |

> **Cách tính**: Điểm tổng = Σ (Trung bình nhóm × Trọng số). Trọng số phản ánh tầm quan trọng: Agent (20%) + Composite (20%) > Architecture (15%) > Others (10%) > Language (5%).

---

## 3. STAR RATING

| Mức | Số tiêu chí | % |
|---|:---:|:---:|
| ⭐⭐⭐⭐⭐ (9.5–10) | [count] | [%] |
| ⭐⭐⭐⭐ (8–9.4) | [count] | [%] |
| ⭐⭐⭐ (6–7.9) | [count] | [%] |
| ⭐⭐ (4–5.9) | [count] | [%] |
| ⭐ (1–3.9) | [count] | [%] |
| **Tổng** | **57** | **100%** |

> Kiểm chứng tổng = 57 tiêu chí.

---

## 4. SO SÁNH PHIÊN BẢN (nếu có v1 → v2 → v3)

````text
v1:   [██...░░]  [score]/10
v2:   [██...░░]  [score]/10  (+[Δ]%)
v3:   [██...░░]  [score]/10  (+[Δ]%)
````

| Nhóm | v1 | v2 | v3 | Δ tổng |
|---|:---:|:---:|:---:|:---:|
| Kiến Trúc Cấu Trúc | [avg] | [avg] | [avg] | [Δ] |
| Chất Lượng Command | [avg] | [avg] | [avg] | [Δ] |
| Chất Lượng Agent | [avg] | [avg] | [avg] | [Δ] |
| Chất Lượng Skill | [avg] | [avg] | [avg] | [Δ] |
| Điều Phối all.md | [avg] | [avg] | [avg] | [Δ] |
| Tích Hợp & Luồng dữ liệu | [avg] | [avg] | [avg] | [Δ] |
| Chất Lượng Kỹ thuật | [avg] | [avg] | [avg] | [Δ] |
| Ngôn Ngữ & Tài liệu | [avg] | [avg] | [avg] | [Δ] |

---

## 5. TIÊU CHÍ CẦN CẢI THIỆN (điểm < 9.5)

| # | Tiêu chí | Nhóm | Điểm | Thiếu gì | Cải thiện thế nào |
|---|---|---|:---:|---|---|
| [#] | [tên] | [nhóm] | [điểm] | [thiếu gì cụ thể] | [đề xuất cải thiện] |

---

## 6. ĐÁNH GIÁ THEO LỚP

| Lớp | Số files | Điểm TB | Mức đạt |
|---|:---:|:---:|---|
| Numbered Command | [số] | [avg] | [Xuất sắc/Tốt/Trung bình/Yếu] |
| Non-numbered Command | [số] | [avg] | [Xuất sắc/Tốt/Trung bình/Yếu] |
| Agent | [số] | [avg] | [Xuất sắc/Tốt/Trung bình/Yếu] |
| Skill | [số] | [avg] | [Xuất sắc/Tốt/Trung bình/Yếu] |

---

## 7. KẾT LUẬN

| Metric | Giá trị |
|---|:---:|
| **Tổng số tiêu chí** | 57 |
| **Điểm tổng (có trọng số)** | [weighted_total]/10 |
| **Tiêu chí = 10** | [count]/57 ([%]%) |
| **Tiêu chí ≥ 9.5** | [count]/57 ([%]%) |
| **Tiêu chí < 8** | [count]/57 ([%]%) |
| **So với phiên bản trước** | [+Δ] |

### Verdict

> [Kết luận tổng thể về chất lượng hệ thống, điểm mạnh, điểm yếu, và khuyến nghị]

<!-- KẾT THÚC TEMPLATE -->

---

## 📊 BENCHMARK REFERENCE — Điểm chuẩn tham chiếu

Dưới đây là điểm số benchmark từ các phiên bản đã đánh giá, dùng làm tham chiếu:

### Phiên bản đã đánh giá

| Phiên bản | Ngày | Điểm tổng | Tiêu chí ≥9.5 | Thay đổi chính |
|---|---|:---:|:---:|---|
| v1 (Ban đầu) | [date] | [score]/10 | [count]/57 | Baseline |
| v2 | [date] | [score]/10 | [count]/57 | [mô tả thay đổi] |
| v3 | [date] | [score]/10 | [count]/57 | [mô tả thay đổi] |

### Thang đánh giá tổng thể

| Mức | Điểm tổng | Mô tả |
|---|:---:|---|
| 🏆 Xuất sắc | 9.5–10.0 | Hệ thống hoàn chỉnh, gần tuyệt đối, production-ready |
| ⭐ Rất tốt | 8.5–9.4 | Chất lượng cao, sử dụng được ngay, cần polish nhỏ |
| ✅ Tốt | 7.5–8.4 | Sử dụng được, cần bổ sung một số areas |
| ⚠️ Trung bình | 6.0–7.4 | Cần cải thiện đáng kể trước khi sử dụng production |
| ❌ Yếu | < 6.0 | Cần viết lại hoặc nâng cấp toàn diện |

### Điểm chuẩn theo nhóm (mức 10/10)

| Nhóm | Yêu cầu cho 10/10 |
|---|---|
| Kiến Trúc | 3 lớp phân tách hoàn hảo, 0 content leaking, 100% cross-reference hợp lệ |
| Command | Numbered: full workflow với phases và filename theo `[XX]-[kebab-case].md`. Non-numbered: routing + plan check + agent spawn với filename theo `[kebab-case].md` |
| Agent | Minimal (under 20 lines), YAML complete, references skill correctly, no workflow detail |
| Skill | Full workflow depth (equivalent to numbered command), phases với Objective/Execution/Deliverables |
| Composite | Routing logic, plan check, context injection, personal info, language requirements, note section |
| Tích Hợp | Command→Agent→Skill chain hoạt động, plan file injection, cross-references valid |
| Kỹ Thuật | Phases có Objective/Execution/Deliverables, ≥3 sub-steps, Quality Checklist ≥5 items |
| Ngôn Ngữ | YAML complete, Language Requirements section, consistent formatting, clear writing |

---

## Important Rules

### Quy tắc tính toán
Tổng điểm tính bằng weighted average: Σ (Trung bình nhóm × Trọng số). Trọng số: Architecture 15%, Command 10%, Agent 20%, Skill 10%, Orchestrator 20%, Integration 10%, Technical 10%, Language 5%. Star rating đếm chính xác số tiêu chí trong mỗi band và kiểm chứng tổng bằng 57. Mọi trung bình tính chính xác đến 2 chữ số thập phân.

### Quy tắc đánh giá
Chấm điểm dựa trên nội dung thực tế trong files, không dựa trên giả định. Mỗi điểm số phải có ghi chú giải thích. Khi cho điểm 9–10 phải trích dẫn cụ thể. Khi cho điểm dưới 8 phải chỉ rõ thiếu sót. Đánh giá khách quan, không thiên vị. Naming convention phải được chấm theo chuẩn hiện tại: numbered command dùng format `[XX]-[kebab-case].md`, không dùng `_`.

### Quy tắc so sánh phiên bản
Khi so sánh phiên bản, sử dụng cùng 57 tiêu chí và cùng trọng số. Ghi rõ tiêu chí có thay đổi lớn nhất (Δ ≥ 2). Đưa ra bảng chi tiết file nào đã thay đổi giữa các phiên bản.