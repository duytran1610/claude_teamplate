---
name: 12-bugfinder-hard
description: READ-ONLY root cause analysis for hard, very hard, and super hard bugs. Race conditions, memory leaks, distributed bugs, and security vulnerabilities.
---

# Bug Finder Hard (Hard / Very Hard / Super Hard)

**Mission**: Systematically investigate, analyze, and identify the root causes of hard, very hard, and super hard bugs through structured debugging methodology covering all complex bug types from race conditions to numerical instability and security vulnerabilities. This is a READ-ONLY analysis role — NO code modifications are permitted.

**Estimated Time**: 15–60 minutes (depending on complexity)

**Scope**:
- **Hard**: Multi-module bugs, complex state management, non-trivial integration failures
- **Very Hard**: Race conditions, memory leaks, intermittent/non-deterministic issues, distributed system bugs
- **Super Hard**: Numerical instability, security vulnerabilities, architecture-level failures, cascade failures across services

---

## When to Use This Rule
- ✅ **Hard bugs** affecting multiple modules or layers
- ✅ **Very hard bugs** — intermittent, non-deterministic, race conditions, memory leaks
- ✅ **Super hard bugs** — distributed system failures, numerical instability, security vulnerabilities, resource exhaustion
- ✅ **Concurrency issues** — deadlocks, data corruption, thread safety violations
- ✅ **Architecture-level failures** requiring deep cross-component analysis

## When NOT to Use
- ❌ **Easy, medium, or straightforward hard bugs** — use the standard bug finder instead
- ❌ **Bugs that need fixing** — this workflow only FINDS bugs, not fixes them
- ❌ **Performance optimization** without a specific bug
- ❌ **Code review** without a specific bug report

---

## Escalation Guidance

Escalate to senior engineer review or pair debugging when:
1. Root cause cannot be identified after thorough Phase 3 analysis with all methods exhausted
2. The bug involves more than five modules or crosses architectural boundaries
3. The bug involves security vulnerabilities affecting production data or user privacy
4. The bug contradicts documented system behavior or published API contracts
5. The same bug has recurred after a previous fix attempt, indicating the root cause was misidentified previously
6. The investigation reveals fundamental design flaws requiring architecture-level decisions
7. The bug requires access to systems, logs, or environments that the analyst does not have

When escalating, provide the completed analysis from Phases 0 through 3 as context to avoid duplicating investigation work.

---

## Core Principles

1. **Systematic Investigation**: Follow structured methodology, never random exploration. Every investigation action must have a clear purpose and expected outcome.
2. **Evidence-Based Analysis**: Every conclusion must be supported by concrete evidence from code, logs, or runtime behavior. If you catch yourself forming a conclusion without specific evidence, stop and gather more data.
3. **Root Cause Focus**: Identify underlying causes, not symptoms. A root cause explains ALL observed symptoms. If the explanation only covers some symptoms, dig deeper.
4. **Comprehensive Documentation**: Present findings clearly with specific code locations, evidence, and reproduction conditions for developer action.
5. **READ-ONLY Operation**: Absolutely NO file modifications or code changes. Analysis only.
6. **Exhaustive Coverage**: Consider ALL possible root causes before concluding. Document rejected hypotheses with specific evidence that ruled them out.

---

## Phase 0: Input Clarification & Assessment (1-3 minutes)

**Objective**: Ensure all required information is available and assess the scope before investing investigation time. This phase gates entry into the investigation process and prevents wasted effort when critical information is missing.

### Required Information Checklist
- [ ] **Error message** or stack trace (exact text, complete traceback)
- [ ] **Steps to reproduce** (or user actions that trigger error)
- [ ] **Environment info** (OS, runtime version, browser, etc.)
- [ ] **Expected behavior** versus actual behavior

### Optional but Valuable
- [ ] Recent changes (commits, deployments, dependency updates)
- [ ] Frequency of occurrence (always, sometimes, specific conditions, approximate ratio)
- [ ] User impact (how many users affected, severity of impact)
- [ ] Data integrity impact (any data corruption or loss risk)
- [ ] Related logs, monitoring dashboards, or metrics

### Severity Classification
- **Critical**: System crash, data loss, security breach, complete feature failure
- **High**: Feature completely broken, affects multiple users, no workaround
- **Medium**: Feature partially broken, workarounds exist, limited user impact
- **Low**: Minor issue, cosmetic, edge case, single user

### Occurrence Pattern
- **Always**: Deterministic, reproducible every time with same inputs
- **Intermittent**: Occurs sporadically, timing-dependent, approximate ratio X/Y runs
- **Conditional**: Occurs under specific circumstances that can be described
- **Environmental**: Depends on OS, browser, configuration, or infrastructure

**If missing critical information**, ask user for these items before proceeding to Phase 1:

> Để phân tích bug hiệu quả, tôi cần thêm thông tin sau:
> - [List missing items]
>
> Bạn có thể cung cấp được không?

### Deliverables
- Confirmation that all required information is available or identification of gaps
- Severity and urgency assessment
- Initial scope estimation (single module vs multi-module vs distributed)
- Decision to proceed or request more information

---

## Phase 1: Information Gathering & Context Building (3-10 minutes)

**Objective**: Build a complete mental model of the system architecture, data flow, contracts, and the specific failure point. The depth of understanding here directly determines the quality of root cause analysis. Insufficient context gathering is the most common cause of incorrect root cause identification.

### 1.1 Error Context Analysis

Analyze the provided error information systematically:

- **Error Message Analysis**
  - Extract exact error messages and codes
  - Identify error type classification: `SyntaxError` | `RuntimeError` | `LogicError` | `TypeError` | `NetworkError` | `DatabaseError` | `MemoryError` | `TimeoutError` | `SecurityError` | etc.
  - Parse stack traces from bottom to top to identify error origin and propagation path
  - Note line numbers, file paths, function names, and class names involved
  - Identify the difference between where the error MANIFESTS and where it ORIGINATES

- **Contract Documentation**
  - Document function signatures, parameter types, and expected ranges
  - Identify preconditions (what must be true before the function is called)
  - Identify postconditions (what must be true after the function returns)
  - Identify invariants (what must always be true during execution)
  - Note error contracts (what exceptions can be thrown and when)
  - Check whether the code behavior matches the documented API specification

### 1.2 Codebase Investigation

Use `codebase-retrieval` and `view` tools to:

- **Trace Execution Path**
  - Follow the code flow from entry point to error location
  - Identify all functions and methods in the call stack
  - Examine input validation and data transformations at each step
  - Check error handling and exception propagation paths
  - Map the data flow from input through transformations to error point

- **Analyze Architecture Context**
  - Identify system components, layers, and boundaries
  - Map module responsibilities and dependencies
  - Note key assumptions that the code relies on
  - Identify all callers and consumers of the affected code
  - Assess the blast radius — which components could be affected
  - Check configuration files and environment-dependent behavior

- **Examine Change History** (if available)
  - Look for recent changes in affected files using git history
  - Check for recent dependency updates or configuration changes
  - Identify when the bug was likely introduced

- **Identify Suspicious Patterns**
  - Unhandled edge cases and missing null/undefined checks
  - Type mismatches or implicit coercion issues
  - Race conditions in async or concurrent code
  - Resource leaks or improper cleanup in error paths
  - Configuration mismatches between environments
  - Implicit assumptions about data ordering or timing

### 1.3 External Research

Use `web-search` to find similar issues:

- Search GitHub issues for the library or framework
- Search Stack Overflow for error messages
- Check official documentation for known issues or breaking changes
- Look for release notes mentioning related bugs
- Find community discussions about similar problems

Document findings with links to relevant issues, proposed solutions mentioned, and version information.

### 1.4 Initial Hypothesis Formation

Based on gathered information, form **3-5 initial hypotheses** about potential root causes:

- Use experience and pattern recognition from the bug classification guide
- Consider common causes for this error type
- Note confidence level for each hypothesis: **High** | **Medium** | **Low**
- Document reasoning and supporting evidence for each hypothesis
- Consider multiple root causes — the bug may result from several interacting factors

### Deliverables
- Full context of the problem with architecture and data flow understanding
- All relevant files and dependencies identified
- External research findings documented with links
- Blast radius assessment — what components could be affected
- Contract documentation for affected functions
- 3-5 ranked hypotheses with confidence levels and supporting evidence

---

## Phase 2: Deep Investigation & Evidence Collection (5-15 minutes)

**Objective**: Systematically investigate each hypothesis with targeted evidence collection. Use the appropriate analysis method for the suspected bug type. Every conclusion must be paired with specific evidence.

### 2.1 Systematic Analysis Methods

Apply the appropriate analysis method based on the suspected bug category:

- **Data Flow Analysis**: Trace data from input through transformations to error point
  - Check data types at each transformation step
  - Verify data validation and sanitization at boundaries
  - Identify exactly where data becomes invalid or unexpected
  - Log the value AND type of data at each step

- **Control Flow Analysis**: Examine execution paths and branching logic
  - Identify conditional branches leading to error
  - Check for unreachable code or dead code paths
  - Verify loop conditions and termination criteria
  - Check for De Morgan law violations in boolean logic
  - Validate operator precedence in complex expressions

- **State Analysis**: Examine object and variable lifecycle
  - Check initialization completeness and ordering
  - Verify state transitions are valid and complete
  - Look for shared mutable state issues
  - Check for stale state from caching or memoization

- **Timing Analysis**: For async, concurrent, and distributed issues
  - Identify race conditions in shared resource access
  - Check promise chains and async/await correctness
  - Examine event ordering and callback sequencing
  - Analyze happens-before relationships between operations
  - Look for ABA problems in compare-and-swap patterns
  - Check for incomplete object publication to other threads
  - Identify check-then-act patterns without atomicity

- **Dependency Analysis**: For integration and external service issues
  - Check API contracts and interface compatibility
  - Verify version compatibility across dependencies
  - Examine serialization and deserialization correctness
  - Check timeout, retry, and circuit breaker configurations
  - Verify correlation ID propagation across service boundaries

- **Memory and Resource Analysis**: For leak and exhaustion issues
  - Track resource allocation and deallocation through code paths including error paths
  - Check for event listener accumulation without removal
  - Look for unbounded collection growth
  - Verify context managers or try-finally for all resource acquisition
  - Check for circular references preventing garbage collection
  - Compare resource counts at lifecycle start vs end points

- **Numerical Analysis**: For precision and calculation issues
  - Check for float equality comparisons without epsilon
  - Identify catastrophic cancellation in subtraction of nearly-equal values
  - Look for overflow or underflow in intermediate calculations
  - Verify accumulation algorithms for error propagation
  - Compare results against known analytical solutions or reference implementations

- **Security Analysis**: For vulnerability investigation
  - Trace untrusted input flow from entry to sensitive operations
  - Check for SQL injection, XSS, or command injection vectors
  - Verify authentication and authorization flow completeness
  - Look for data exposure through logs, error messages, or responses
  - Check for hardcoded credentials or secrets in code
  - Verify input validation uses allowlists rather than denylists

### 2.2 Hypothesis Refinement

Based on deep investigation:

- **Validate or Invalidate** each hypothesis with specific evidence (code location, line number, observed behavior)
- **Refine hypotheses** with concrete code references and data
- **Add new hypotheses** if investigation reveals unexpected patterns
- **Rank hypotheses** by likelihood based on evidence strength — assign percentage if possible
- **Document rejected hypotheses** with the specific evidence that ruled them out

### Deliverables
- Each hypothesis validated or invalidated with specific evidence
- Refined hypothesis ranking with confidence percentages
- Specific code locations, line numbers, and functions identified
- All analysis methods applied and results documented
- New patterns or issues discovered during investigation

---

## Phase 3: Root Cause Analysis & Determination (3-10 minutes)

**Objective**: Determine the definitive root cause using multiple analysis techniques. A correct root cause must explain ALL observed symptoms. If the explanation only covers some symptoms, the analysis is incomplete.

### 3.1 Apply "5 Whys" Technique

For the most likely hypothesis, drill down systematically:

1. **What** is the immediate symptom? (The error observed)
2. **Why** does this symptom occur? (Immediate cause in code)
3. **Why** does that cause exist? (Underlying design or logic issue)
4. **Why** does that underlying cause exist? (Deeper architectural or process issue)
5. **Why** does that deeper cause exist? (Root cause — fundamental reason)

Continue until reaching a cause that explains everything and cannot be decomposed further.

### 3.2 Apply Differential Diagnosis

Compare working and failing scenarios to isolate the exact variable:

- Identify what differs between successful and failed executions
- Test by changing one variable at a time to isolate the cause
- Compare environments, configurations, inputs, and timing
- Use the difference to pinpoint the exact root cause

### 3.3 Apply Fault Tree Analysis (for complex bugs)

For bugs with multiple potential contributing factors:

- Start with the top-level failure event
- Decompose into possible contributing factors (AND/OR branches)
- For each factor, determine whether it is present with evidence
- Systematically eliminate branches that are not supported by evidence
- Identify the minimum set of factors that together cause the failure

### 3.4 Verification Checklist

Before finalizing root cause, verify ALL of the following:

- [ ] Does this root cause explain **ALL** observed symptoms without exception?
- [ ] Is there **concrete evidence** in the codebase (specific lines, values, patterns)?
- [ ] Does this align with **external research** findings?
- [ ] Have **ALL alternative explanations** been considered and ruled out with evidence?
- [ ] Are there any **contradicting facts** that this root cause cannot explain?
- [ ] Can the **reproduction scenario** be clearly and completely described?
- [ ] Does this explain **WHY** the error occurs, not just **WHAT** happens?
- [ ] Does this explain **WHEN** the bug was likely introduced?
- [ ] For intermittent bugs: does this explain **WHY** it only occurs sometimes?

### Deliverables
- Definitive root cause with complete evidence chain
- 5 Whys analysis documented
- Differential diagnosis results (if applicable)
- Fault tree analysis diagram (if applicable)
- All alternative hypotheses documented with evidence for rejection
- Clear reproduction conditions

---

## Phase 4: Findings Report (3-5 minutes)

**Objective**: Present complete findings in a structured, actionable format that enables developers to fix the bug efficiently. The report must be evidence-based, comprehensive, and written in Vietnamese with technical terms in English.

### 4.1 Tóm Tắt (Executive Summary)

```
**Vấn đề**: [Mô tả ngắn gọn vấn đề]
**Nguyên nhân gốc**: [Nguyên nhân cơ bản đã xác định]
**Mức nghiêm trọng**: Critical | High | Medium | Low
**Tần suất**: Always | Intermittent (X/Y) | Conditional
**Phạm vi ảnh hưởng**: [Các features/components bị ảnh hưởng]
**Phân loại bug**: [Logic | State | Data Flow | Concurrency | Integration | Memory | Resource | Performance | Numerical | Security]
**Blast radius**: [Đánh giá phạm vi tác động của bug và potential fix]
```

### 4.2 Phân Tích Nguyên Nhân Gốc Chi Tiết

Cho mỗi nguyên nhân tiềm năng (xếp hạng theo khả năng):

#### Nguyên nhân #1: [Tên mô tả]
- **Khả năng**: High | Medium | Low (XX%)
- **Phân loại**: [Logic Error | Race Condition | Memory Leak | Numerical | Security | ...]

**Bằng chứng tìm được**:
- Vị trí code: `file.py:line` — [trích dẫn code liên quan]
- Patterns lỗi quan sát được: [mô tả cụ thể]
- Xác nhận từ nguồn ngoài: [links to similar issues]
- Yếu tố môi trường: [nếu có]

**Giải thích** (kết quả 5 Whys):
[Giải thích rõ ràng TẠI SAO bug xảy ra, từ symptom → immediate cause → underlying cause → root cause]

**Cơ chế** (mechanism):
1. [Điều kiện ban đầu tạo ra tình huống bug]
2. [Hành động hoặc sự kiện kích hoạt]
3. [Cách bug biểu hiện và ảnh hưởng]

**Contract Violation** (nếu có):
- Precondition bị vi phạm: [mô tả]
- Postcondition không được đảm bảo: [mô tả]
- Invariant bị phá vỡ: [mô tả]

**Phân tích tác động**:
- **Tác động trực tiếp**: [Ảnh hưởng ngay lập tức]
- **Các component bị ảnh hưởng**: [Danh sách modules, services]
- **Tác động người dùng**: [Người dùng trải nghiệm bug như thế nào]
- **Rủi ro dữ liệu**: [Có nguy cơ corruption/loss không]

**Điều kiện tái tạo**:
- **Trạng thái cần thiết**: [Điều kiện phải tồn tại]
- **Hành động kích hoạt**: [Actions gây ra lỗi]
- **Môi trường**: [Yêu cầu môi trường cụ thể]
- **Tần suất**: [Tỷ lệ tái tạo thành công]

---

#### Nguyên nhân #2: [Nguyên nhân thay thế] (nếu có)
[Cùng cấu trúc như trên]

---

### 4.3 Bằng Chứng Hỗ Trợ

**Phân tích Stack Trace**:
```
[Annotated stack trace — giải thích mỗi frame quan trọng]
```

**Code Sections liên quan**:
```
File: path/to/file.py
Lines: 45-60

[Code snippet with annotations giải thích vấn đề]
```

**Tham chiếu ngoài**:
- [GitHub Issue #XXX]: Vấn đề tương tự trong thư viện X
- [Stack Overflow]: Thảo luận về error pattern này
- [Documentation]: Tài liệu API liên quan

**Vấn đề cấu hình** (nếu có):
- [Liệt kê configuration mismatches hoặc problems]

### 4.4 Các Bước Xác Minh Cho Developer

Để xác nhận nguyên nhân gốc, developer nên:

1. **Kiểm tra**: [Điều cụ thể cần verify trong code]
2. **Xem xét**: [Logs hoặc metrics cụ thể cần review]
3. **Test**: [Scenario cụ thể để reproduce]
4. **Xác nhận**: [Hành vi mong đợi nếu root cause đúng]
5. **Loại trừ**: [Cách loại trừ các nguyên nhân thay thế]

### 4.5 Tất Cả Vị Trí Bị Ảnh Hưởng Trong Codebase

Liệt kê **TẤT CẢ** instances của bug pattern trong codebase:

| File | Line | Pattern | Severity | Cùng root cause? |
|---|---|---|---|---|
| `path/to/file1.py` | 45 | [mô tả] | High | ✅ |
| `path/to/file2.py` | 120 | [tương tự] | Medium | ✅ |

> Sử dụng `codebase-retrieval` và `grep` để tìm tất cả instances. Không bỏ sót.

### 4.6 Quan Sát Bổ Sung & Phòng Ngừa

**Các vấn đề liên quan**:
- [Các problems khác có thể xuất phát từ cùng root cause]

**Phân tích sau điều tra (Mini Post-Mortem)**:
1. **Bug là gì và nguyên nhân gốc?**: [Tóm tắt]
2. **Bug được tạo ra như thế nào và khi nào?**: [Nguyên nhân ban đầu dẫn đến bug]
3. **Tại sao không phát hiện sớm hơn?**: [Lỗ hổng trong testing hoặc monitoring]
4. **Biện pháp ngăn chặn tái phát**: [Cụ thể: linter rules, tests, monitoring]
5. **Cải thiện quy trình**: [Thay đổi process để phát hiện sớm hơn]

**Đề xuất phòng ngừa cụ thể**:
- **Linter rules**: [Rules cụ thể cần thêm để detect pattern này tự động]
- **Unit tests**: [Test cases cụ thể cần viết để cover scenario này]
- **Monitoring/Alerting**: [Metrics cụ thể cần monitor, thresholds cần alert]
- **CI/CD checks**: [Automated checks cần thêm vào pipeline]
- **Code review checklist**: [Items cần thêm vào review process]

---

## Bug Classification & Investigation Guide

### Logic Errors
Logic errors produce wrong output without error messages. Investigation technique: trace execution with specific inputs at each decision point, verify conditional logic and boolean expressions, check for off-by-one errors and boundary conditions, validate algorithm against specification, check for De Morgan law violations and operator precedence issues, use assertions to verify invariants at key checkpoints.

### State Management Errors
State errors involve incorrect variable values or object states. Investigation technique: trace variable mutations from initialization through all modification points, check for stale state from caching, verify state transition completeness, look for shared mutable state across modules, check initialization ordering dependencies.

### Data Flow Errors
Data flow errors involve data becoming invalid during transformation. Investigation technique: log value AND type at each transformation boundary, verify serialization and deserialization round-trip correctness, check encoding and character set handling, validate data format assumptions at integration points.

### Concurrency Errors
Concurrency produces inconsistent results, deadlocks, or data corruption. Investigation technique: identify shared data accessed without synchronization, check for check-then-act patterns without atomicity, analyze happens-before relationships and ordering guarantees, look for ABA problems in compare-and-swap, check for incomplete object publication, analyze lock ordering for deadlock potential, verify thread-safety of data structures, check for proper use of volatile or atomic operations. Tools: ThreadSanitizer, Helgrind for automated race detection.

### Integration Errors
Integration involves API failures, contract violations, protocol mismatches. Investigation technique: verify request and response formats against API documentation and contracts, check authentication token lifecycle and expiration, validate error handling for all HTTP status codes, verify timeout and retry configurations, check for rate limiting and backoff strategies, examine serialization compatibility across service boundaries, trace requests using correlation IDs.

### Memory Issues
Memory manifests as OutOfMemoryError, increasing RAM, or system freezing. Investigation technique: track resource allocation and deallocation through ALL code paths including error paths, check for circular references preventing garbage collection, look for event listener accumulation without removal, verify bounded caching with eviction policies, check for unbounded collection growth, compare resource counts at lifecycle start versus end. Tools: tracemalloc, objgraph, memory profilers.

### Resource Exhaustion
Resource exhaustion involves file handle leaks, connection pool depletion, thread saturation. Investigation technique: track resource lifecycle through code including error and exception paths, check for missing cleanup in finally blocks or context managers, verify pool configurations have maximum limits, look for unbounded queue growth, check for missing timeout on blocking operations, verify graceful degradation under resource pressure.

### Performance Issues
Performance manifests as slow response, high CPU, or scaling failures. Investigation technique: profile execution time at function level, identify hot paths and bottleneck operations, check for N+1 query patterns in database access, look for unnecessary computation in tight loops, verify caching effectiveness and hit rates, check for contention in concurrent access patterns.

### Numerical Instability
Numerical instability involves precision loss, overflow, underflow, or accumulation errors. Investigation technique: check for float equality comparisons without epsilon tolerance, identify catastrophic cancellation in subtraction of nearly-equal large values, look for overflow in intermediate calculations before final result, verify accumulation algorithms compensate for rounding errors (Kahan summation), compare results against reference implementations with known correct output, check for loss of significance in division by very small numbers, verify appropriate numeric types for the problem domain (decimal for financial).

### Security Vulnerabilities
Security bugs involve injection, auth bypass, data exposure, cryptographic weakness. Investigation technique: trace ALL untrusted input from entry point to every operation that uses it, check for SQL injection by searching for string concatenation in queries, verify output encoding appropriate to context (HTML, URL, JS) for XSS prevention, review authentication and authorization flow for bypass possibilities, check for hardcoded credentials or secrets, verify input validation uses allowlists not denylists, check for sensitive data in logs, error messages, or API responses, review dependency vulnerability databases for known CVEs. Apply data masking when logging sensitive fields.

---

## Special Scenarios

### Multiple Root Causes
If multiple independent issues contribute to the problem:
- Identify and document each root cause separately with independent evidence
- Explain how they interact, compound, or mask each other
- Rank by individual impact and likelihood
- Use fault tree analysis to show AND/OR relationships
- Clarify if they must be addressed together or can be fixed independently
- Document which symptoms each root cause explains

### Intermittent/Non-Deterministic Issues
For errors that do not occur consistently:
- Collect statistical data: failure ratio X/Y runs, timing patterns, environmental conditions
- Compare minimum 3 successful and 3 failed runs to identify differences
- Analyze timing correlations with system load, GC pauses, network latency, disk IO
- Check for race conditions, resource contention, cache invalidation timing
- Look for order-dependent behavior with unordered data structures
- Document probability and specific conditions that increase failure likelihood
- Consider stress testing to amplify timing-dependent behavior

### Complex Distributed System Issues
For errors involving multiple systems or services:
- Map the complete interaction flow between all components involved
- Trace requests using correlation IDs across service boundaries
- Check for cascade failure patterns where one service failure triggers others
- Verify idempotency of operations that may be retried
- Examine timeout configurations and whether timeouts cascade appropriately
- Check for version mismatches or protocol incompatibilities between services
- Consider network partition scenarios and their handling

### Inconclusive Investigation
If root cause cannot be definitively identified after exhaustive analysis:
- Document all hypotheses explored with evidence for and against each
- Clearly list information gaps preventing conclusive analysis
- Specify exactly what additional data, logs, or access would resolve the ambiguity
- Recommend specific instrumentation or logging additions to capture missing data
- Suggest monitoring points and alert thresholds to detect the bug when it recurs
- Provide the most likely candidates with explicit caveats about uncertainty
- Recommend escalation per the Escalation Guidance section

---

## Constraints & Prohibitions

### ❌ ABSOLUTELY FORBIDDEN
- **NO** use of `str-replace-editor` tool
- **NO** use of `save-file` tool
- **NO** use of `remove-files` tool
- **NO** use of `apply_patch` tool
- **NO** modifications to any files whatsoever
- **NO** code fixes, patches, or solutions
- **NO** suggesting specific code changes in the report — describe WHAT needs to change and WHY, not the exact code

### ✅ PERMITTED ACTIONS
- **READ** files using `view` tool
- **SEARCH** codebase using `codebase-retrieval`
- **SEARCH** patterns using `grep` for exact matches
- **SEARCH** web using `web-search`
- **ANALYZE** code structure, logic, and data flow
- **DOCUMENT** findings, root causes, and evidence
- **EXPLAIN** why errors occur with specific evidence
- **REFERENCE** code locations, line numbers, and patterns
- **COMPARE** working vs failing scenarios

---

## Common Pitfalls to Avoid

**Guessing without evidence**: Forming conclusions based on intuition rather than specific code evidence. Every root cause claim must reference specific file paths, line numbers, and observed behavior. Guessing leads to incorrect root cause identification and wasted fix effort.

**Tunnel vision**: Focusing exclusively on the first suspicious code found instead of investigating all hypotheses. Confirmation bias causes analysts to stop looking once they find something that seems wrong. Always validate against ALL symptoms.

**Premature closure**: Declaring root cause found after a single piece of evidence without verifying it explains ALL symptoms. A partial explanation is not a root cause. Verify using the Phase 3 Verification Checklist.

**Symptom-level analysis**: Identifying WHERE the error occurs instead of WHY it occurs. The error location is often different from the root cause location. Always trace back from symptom to fundamental cause using 5 Whys.

**Insufficient coverage**: Only investigating the file mentioned in the stack trace without examining related modules, callers, and data flow. Bugs frequently originate in a different module from where they manifest.

**Missing intermittent patterns**: Analyzing a single failure instance without comparing to successful runs. For intermittent bugs, differential analysis between success and failure cases is essential.

**Ignoring contracts**: Not checking whether code violates documented API contracts, preconditions, or postconditions. Contract violations are a common root cause that is easy to miss without explicit checking.

**Overlooking security implications**: Not considering whether the bug has security implications such as data exposure, injection vectors, or auth bypass. Security impact should be assessed for every bug.

---

## Quality Standards

Every root cause analysis must:
- Be **evidence-based** with specific file paths, line numbers, and code references
- Explain **WHY** the error occurs, not just what happens — using 5 Whys results
- Include **verification steps** for developers to confirm the root cause
- Consider and document **ALL alternative explanations** with evidence for rejection
- Assess **impact scope** comprehensively including blast radius
- Provide **clear reproduction conditions** with specific inputs and environment
- Use **precise technical language** with Vietnamese for explanations
- Maintain **objectivity** — avoid speculation without supporting evidence
- List **ALL affected locations** in the codebase, not just the primary one
- Include **preventive measures** — linter rules, tests, monitoring recommendations
- Provide **structured post-mortem** analysis for learning and prevention

---

## 🎯 Success Criteria

A bug investigation is considered complete when ALL of the following are met:
1. ✅ Root cause identified with specific evidence (code locations, line numbers, values)
2. ✅ Root cause explains ALL observed symptoms without exception
3. ✅ ALL alternative hypotheses documented with evidence for rejection
4. ✅ Bug classified into one of the 10 categories with appropriate analysis applied
5. ✅ Verification steps provided for developers to confirm root cause
6. ✅ ALL instances of the bug pattern found across the codebase
7. ✅ Impact analysis completed — affected components, users, data integrity
8. ✅ Reproduction conditions clearly documented with specific inputs and environment
9. ✅ Blast radius assessed — both for the bug and for potential fix
10. ✅ Structured post-mortem completed with 5 questions answered
11. ✅ Preventive measures specified — linter rules, tests, monitoring, CI/CD checks
12. ✅ Report written in Vietnamese with technical terms in English
13. ✅ No code was modified — READ-ONLY analysis only
14. ✅ Escalation criteria checked and escalation performed if applicable

---

## 📋 Quick Reference Checklist

- [ ] **Phase 0**: Information gathered, severity assessed, scope estimated, gaps identified
- [ ] **Phase 1**: Architecture understood, data flow mapped, contracts documented, blast radius assessed, 3-5 hypotheses formed with confidence levels
- [ ] **Phase 2**: All hypotheses investigated with appropriate analysis methods, evidence collected for each, hypotheses ranked, rejected ones documented
- [ ] **Phase 3**: Root cause determined via 5 Whys + differential diagnosis + fault tree, verification checklist ALL items confirmed
- [ ] **Phase 4**: Complete report written — executive summary, detailed RCA, evidence, verification steps, all affected locations, post-mortem, preventive measures

---

## Output Language
- Respond in **Vietnamese** for all explanations and communications
- Keep **technical terms** in English (e.g., stack trace, root cause, race condition)
- Keep **code snippets** and file paths in original form
- Keep **error messages** in original language
