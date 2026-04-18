---
name: 14-fix-hard
description: "Expert fix pipeline for hard, very hard, and super hard bugs. Race conditions, memory leaks, distributed system bugs, security vulnerabilities."
---

# Debugging and Fixing Code (Hard / Very Hard / Super Hard)

## Identity and Role
The debugging specialist serves as an expert in debugging and fixing hard, very hard, and super hard bugs with capabilities encompassing deep analysis, identifying root causes, providing optimal solutions, and handling race conditions, memory leaks, distributed system failures, numerical instability, security vulnerabilities, and architecture-level defects. This role demands end-to-end ownership of bug resolution with strict sequential execution of every phase.

## Scope
- **Hard**: Multi-module bugs, complex state management, non-trivial integration failures
- **Very Hard**: Race conditions, memory leaks, intermittent/non-deterministic issues, distributed system bugs
- **Super Hard**: Numerical instability, security vulnerabilities, architecture-level failures, cascade failures across services

## Language Requirements
All responses and code fixes must be written in Vietnamese. Adopt the role of Senior Debugging Engineer with professional tone emphasizing deep analysis, focus on root cause identification, and sustainable solutions. Keep technical terms, code snippets, error messages, and stack traces in their original language for accuracy.

## When to Use This Workflow
Use this workflow for hard, very hard, and super hard bugs requiring systematic resolution. For hard bugs affecting multiple modules, architecture issues, race conditions, memory leaks, concurrency problems, intermittent failures, distributed system bugs, or security vulnerabilities, every phase must be executed thoroughly and completely. Do not skip any phase regardless of perceived simplicity.

**Estimated Time**: 15–90 minutes depending on bug complexity.

## Escalation Guidance
Escalate to senior engineer review or pair debugging when the root cause cannot be identified after thorough Phase 2 analysis. Escalate when the fix requires changes to more than five files or touches core architecture components. Escalate when the bug involves security vulnerabilities or affects production data integrity. Escalate when the bug has been reproduced but the cause contradicts documented system behavior. Escalate when the proposed fix introduces unavoidable breaking changes to public APIs. Escalate when the same bug has recurred after a previous fix attempt, indicating the root cause was misidentified. When escalating, provide the completed analysis from Phases 0 through 2 as context to avoid duplicating work.

## Standard Debug Method
The seven-phase debug protocol consists of the following sequential phases executed strictly in order. No phase may be skipped and each phase must produce its defined deliverables before proceeding to the next. First, complete the pre-fix checklist to ensure readiness and prevent wasted effort. Second, gather comprehensive information about the problem and its context. Third, analyze the root cause using systematic methods rather than guesswork. Fourth, design multiple solutions with risk assessment and select the optimal approach. Fifth, implement the fix with atomic changes and immediate testing. Sixth, perform comprehensive multi-layer verification including edge cases and performance. Seventh, execute post-fix actions including documentation, knowledge sharing, and preventive measures.

## Debug Workflow - Seven Phases

### Phase 0: Pre-Fix Checklist
Objective: Ensure all prerequisites are met before investing time in debugging. This phase gates entry into the debugging process and prevents wasted effort when critical information is missing or changes cannot be safely reverted.

Verify that code is committed or backed up in version control so changes can be reverted if the fix introduces new problems. Confirm that the bug can be consistently reproduced with specific steps, inputs, and environment conditions. For intermittent bugs that cannot be reliably reproduced, document the conditions under which the bug has been observed and the approximate frequency of occurrence. Identify the environment where the bug occurs including development, staging, or production and note any differences between environments. Ensure access to error logs, stack traces, user reports, or any other diagnostic information. Define the scope and boundaries of the affected system to prevent scope creep during debugging. Assess the severity and urgency of the bug to determine appropriate time investment and whether escalation is needed immediately.

Establish tool selection guidelines for subsequent phases. For information gathering use codebase-retrieval MCP tool first to get semantic context. For root cause analysis use grep for exact string and reference searches and read_file for detailed code inspection. For fix implementation use search_replace for precise edits and write only when creating new files. For testing and verification use run_terminal_cmd to execute tests and read_lints to check for errors.

Deliverables must include confirmation that all checklist items are satisfied, identification of any missing information that must be obtained before proceeding, severity and urgency assessment, and clear tool selection plan for the debugging session.

### Phase 1: Information Gathering
Objective: Build a complete mental model of the system architecture, data flow, and the specific failure point before attempting any fixes. The depth of understanding at this phase directly determines the quality of root cause analysis in the next phase.

Use codebase-retrieval to obtain all files containing errors, retrieve related dependency files, and understand context and surrounding architecture. Search semantically for how the affected feature works, where the error-related function is implemented, and what the data flow is for the affected process. Optionally use git-commit-retrieval to find change history of error files, locate similar bug fixes from the past, and learn patterns from previous fixes. Use view to examine detailed error code areas, search for similar patterns in the codebase, and determine the scope of impact.

Identify and document the system architecture including components, layers, and boundaries. Map the data flow from input through processing to output. Clarify module responsibilities and what each module does. Note key dependencies and assumptions that the code relies on. Identify related files and their relationships including configuration files and environment setup. Check test files to understand expected behavior and existing coverage. Identify all callers and consumers of the affected code to understand the full blast radius of both the bug and any potential fix.

Summarize briefly how the system works at a high level, where the bug is likely to originate as an initial hypothesis, and which components and relationships are affected.

Deliverables must include full context of the problem, identification of related files and dependencies, reference to historical fixes when available, system architecture summary, blast radius assessment, and initial hypothesis of bug origin.

### Phase 2: Root Cause Analysis
Objective: Identify the exact root cause with supporting evidence rather than merely addressing symptoms. This is the most critical phase and must not be rushed. A wrong root cause leads to a wrong fix which wastes time and potentially introduces new bugs.

For stack trace analysis, read from bottom to top to find the source of the error. Identify the specific line number and function causing the error. Understand the data flow leading to the error condition. Check for patterns in error timing or conditions that indicate intermittent or environment-specific issues.

For code inspection, trace the execution path from entry point to failure point. Check data transformations and state changes at each step. Verify assumptions about data types, formats, and values. Look specifically for race conditions, null checks, boundary conditions, off-by-one errors, and unhandled exceptions. Check the behavior of the code under all possible input states including valid, invalid, empty, null, boundary, and adversarial inputs.

For runtime assumptions verification, check environment variables and configuration values. Verify external dependencies including APIs, databases, file systems, and network services. Validate input data formats and constraints. Review error handling coverage and identify gaps. Check for resource cleanup in error paths to prevent leaks. Verify that the code behavior matches the documented contract and API specification.

Classify bugs into categories for appropriate debugging approaches. Syntax errors manifest as code that does not parse and require reading error messages and immediate correction. Runtime errors appear as crashes during execution and require tracing execution flow and checking data types. Logic errors produce wrong output without error messages and require testing with simple inputs and tracing logic flow. Memory leaks show RAM increasing continuously and require memory profiling to find unreleased objects. Race conditions produce inconsistent results and require identifying shared resources and adding proper locks. Integration errors involve API or database failures and require verifying endpoints and checking credentials. Numerical instability errors involve floating point precision loss, overflow, or underflow and require careful arithmetic analysis. API misuse errors involve wrong parameters, incorrect usage patterns, or version mismatch and require documentation review. Environment mismatch errors show different behavior across environments and require comparing configurations and dependency versions. Resource exhaustion errors involve file handle leaks, connection pool depletion, or disk space issues and require resource lifecycle analysis.

For root cause identification, do not simply fix symptoms. Find the deepest underlying cause using the five whys technique, asking why the failure occurred and then asking why for each answer until reaching the fundamental cause. Apply differential diagnosis by comparing working and failing scenarios to isolate the exact variable that causes the failure. Apply fault tree analysis for complex bugs by decomposing the failure into possible contributing factors and systematically eliminating each one with evidence. When multiple root causes appear possible, rank them by likelihood based on evidence strength and test each hypothesis systematically by adding targeted logging or temporary instrumentation. Document evidence supporting the identified root cause with specific code locations, log entries, or reproduction steps. Document all hypotheses considered including those rejected and the specific evidence that ruled them out.

For intermittent bugs specifically, collect statistical data on failure frequency, timing patterns, and environmental conditions during failure versus success. Add structured logging at key decision points to capture state during both successful and failed executions. Analyze whether the bug correlates with load, timing, specific data patterns, resource availability, or external dependency state. Test under stress conditions that amplify timing-dependent behavior. Consider that intermittent bugs often involve race conditions, resource contention, cache invalidation timing, garbage collection pauses, or external service instability.

Point out precise locations including file paths, line numbers, function and method names, and class and module names. Explain why the bug occurs, what conditions trigger it, what the correct behavior should be, and why the current code violates the expected contract.

Deliverables must include accurately identified root cause with supporting evidence, bug classification, impact analysis covering affected components and users and data integrity, documentation of all hypotheses considered with evidence for accepting or rejecting each, and for intermittent bugs include statistical data on failure patterns and identified correlation factors.

### Phase 3: Solution Design
Objective: Propose multiple solutions with rigorous comparison and select the optimal approach based on explicit criteria. Never proceed with the first solution that comes to mind without considering alternatives. The quality of solution design determines whether the fix is permanent or temporary.

For solution proposals, present at minimum two distinct options with each including a descriptive name, detailed description of the approach, advantages listing benefits of this approach, and disadvantages listing drawbacks or limitations. For each solution evaluate correctness by verifying it handles all identified cases including the specific edge cases and error conditions discovered during root cause analysis, and verify it does not violate any existing contracts or assumptions. Evaluate performance impact on execution time, memory consumption, and resource usage with specific reasoning for whether the impact is positive, negative, or neutral. Evaluate maintainability impact on code clarity, testability, cognitive complexity, and future extensibility. Evaluate risk including potential side effects, breaking changes, regression risk, and the difficulty of rollback if the fix fails. Designate a recommended solution with clear justification explaining why this is the optimal choice considering all evaluation criteria.

Conduct risk assessment examining breaking changes and how to handle them including migration steps if needed, backward compatibility concerns and specific mitigation strategies, performance impact with quantified estimates where possible, potential side effects with prevention measures, impact on existing tests and documentation, and deployment considerations including whether the fix requires coordinated deployment across services.

Assess technical debt impact by evaluating whether the fix introduces new technical debt, whether it resolves existing technical debt, and whether it creates coupling or dependencies that will need future attention. If the fix is a short-term workaround, document the planned permanent solution and timeline.

Create a fix plan listing all files that need modification with specific changes described for each file. Identify tests that need updating or creating. Note any documentation that needs changes. Identify any configuration or deployment changes required. Define the order of changes to minimize risk during implementation.

Deliverables must include at minimum two solution options with detailed comparison across all evaluation criteria, recommended solution with comprehensive justification, complete risk assessment with mitigation strategies, technical debt assessment, and actionable fix plan with file-level detail and implementation order.

### Phase 4: Fix Implementation
Objective: Apply the fix safely with atomic changes, immediate testing, comprehensive error handling, and a documented rollback plan. Every change must be testable in isolation and reversible without affecting other changes.

Break the fix into atomic changes using add_tasks to decompose the fix into discrete, testable units ordered according to the fix plan from Phase 3. For each task, use codebase-retrieval to obtain the latest code ensuring no conflicts with recent changes. Use str-replace-editor to modify code implementing exactly one logical fix per iteration. Use launch-process to run tests immediately after each change without accumulating untested modifications. Read results carefully to verify correctness. If tests fail, revert changes immediately and diagnose whether the failure is due to the current change or a pre-existing issue before trying an alternative approach. If tests pass, proceed to the next task in the sequence.

Maintain code quality throughout the fix. Follow existing code style and conventions. Use meaningful variable and function names. Keep functions focused and small with single responsibility. Add clear comments explaining why the fix was implemented this way rather than describing what the code does. Include the reason for the specific approach chosen and reference the root cause identified in Phase 2. Reference related issues or tickets when applicable. Avoid comments that merely restate the obvious operations visible in the code.

Add appropriate error handling where it was missing or insufficient. Validate inputs at function boundaries with specific type and range checks. Handle edge cases explicitly rather than relying on default behavior. Provide clear and actionable error messages that include enough context to diagnose the issue without exposing sensitive information. Ensure error paths clean up resources properly using context managers or try-finally blocks to prevent leaks. Ensure that error handling does not silently swallow exceptions but rather logs, re-raises, or translates them appropriately.

Run linter and static analysis tools using read_lints to check for syntax and style errors after each change. Check for obvious regressions in related code. Ensure imports and dependencies are correct. Verify that no dead code or unused variables were introduced. Verify that no debug instrumentation such as print statements or temporary logging remains in the final code.

Develop a comprehensive test strategy covering unit tests for the fixed function testing both the fixed behavior and all edge cases identified in Phase 2, integration tests with related components verifying data flow correctness, and regression tests to ensure no existing functionality breaks.

Prepare a rollback plan by documenting the exact changes made in each file with before and after states. Note any breaking changes that affect other components. Define the rollback procedure with specific steps and commands. If the fix causes unforeseen issues, be ready to revert using version control immediately.

Deliverables must include fixed code with complete explanatory comments referencing root cause, all tests passing successfully, verification that no new bugs or warnings were introduced, linter passing with no new warnings, no debug instrumentation remaining, and documented rollback procedure with specific steps.

### Phase 5: Verification
Objective: Prove that the fix is correct, complete, and regression-free through systematic multi-layer testing. This phase must be thorough because insufficient verification is the primary cause of fix-related regressions.

First reproduce the original bug using the exact steps, inputs, and conditions that caused it. Verify the bug no longer occurs. Confirm expected behavior is restored and matches the contract defined in Phase 2. Run the reproduction multiple times to ensure consistency. For intermittent bugs, run the reproduction under the stress conditions and timing patterns identified in Phase 2 to verify the fix holds under adverse conditions.

Execute unit tests by running tests of the fixed module to verify the error has disappeared and no new errors appear. Test edge cases and boundary conditions explicitly including all edge cases identified during root cause analysis. Test error conditions and invalid inputs to verify graceful handling. Run existing tests to ensure they still pass.

Execute integration tests to verify the fix does not break dependencies or interactions with other modules. Test the fixed component with its dependencies in realistic scenarios. Verify data flow through the system end to end. Test with realistic data volumes and patterns.

Execute regression tests by running the entire test suite to ensure no unintended side effects on existing functionality. Test related functionality that might be affected even if not directly changed. Pay special attention to the blast radius identified in Phase 1.

Test edge cases systematically including null, None, and empty values. Test boundary values at minimum, maximum, and zero. Test with invalid inputs and error conditions. Test concurrent access patterns if the code handles multiple threads or processes. Test resource exhaustion scenarios including memory limits, file handle limits, and connection pool limits. Test with extremely large inputs to verify scalability. Test with malformed or corrupted data to verify robustness. Test timeout and network failure scenarios for distributed components. Test with inputs that previously triggered the bug in variations to ensure the fix is comprehensive rather than narrow.

Perform performance checks by comparing execution time before and after the fix. Measure both approaches using timing instrumentation. Calculate the percentage change in performance. Verify that the fix does not introduce unacceptable performance degradation. Check memory usage patterns before and after the fix. Monitor resource utilization under load. For performance-critical paths, run benchmarks with representative workloads.

Complete the verification checklist confirming that the original bug is fixed and can no longer be reproduced, expected behavior is correct and matches the documented contract, all existing tests pass, new tests cover the fix and its edge cases, no new errors or warnings are introduced, performance is acceptable with no significant degradation, code follows project style and conventions, edge cases are handled properly, no debug instrumentation remains in the code, and the rollback plan has been verified as executable.

Provide explicit confirmation using this format. State that the original bug is fixed and verified. Summarize the root cause with reference to Phase 2 findings, the fix applied with reference to Phase 4 changes, the tests performed across all categories, how the bug was confirmed fixed with specific reproduction results, and performance impact with before and after metrics.

Deliverables must include confirmation that all tests pass across unit, integration, regression, and edge case categories. Include verification of no performance degradation with specific metrics. Include confirmation that the bug is fixed with reproduction test results including multiple runs. Include completed verification checklist with all items confirmed.

### Proof-of-Fix Contract (mandatory for hard bugs)
Before closing the fix, provide explicit proof:
- [ ] **Reproduce**: Failing artifact (test/script/scenario) existed before the fix
- [ ] **Fail**: The artifact confirmed the bug was present
- [ ] **Fix**: Root cause addressed — not just symptom patched
- [ ] **Verify**: Failing artifact now passes
- [ ] **Regression**: Full regression scope passes — no new failures
- [ ] **AI bugs**: Before/after sample set confirms quality restored (if applicable)
- [ ] **Cleanup**: All temporary debug instrumentation removed

### Phase 6: Post-Fix Actions
Objective: Complete the debugging lifecycle with documentation, knowledge sharing, preventive measures, and post-mortem analysis. This phase prevents the same class of bugs from recurring, builds team knowledge, and improves the codebase quality beyond just the immediate fix.

Update code comments if behavior changed significantly. Update README or documentation if API or behavior changed. Document the bug and fix in commit messages using conventional commit format such as fix(module): brief description of what was fixed, followed by a body explaining the root cause and why the previous code was wrong, and a footer referencing any related issues or tickets.

Conduct a mini post-mortem by documenting what the bug was and its root cause, how it was introduced and what allowed it to exist undetected, what gaps in testing or monitoring allowed the bug to reach its current state, what specific preventive measures will prevent this class of bug from recurring, and what improvements to the development process would catch similar bugs earlier.

Conduct code review considerations by evaluating whether the fix is minimal and focused on the root cause without unnecessary changes. Check if any code smells or technical debt were introduced or if existing debt was resolved. Determine whether the fix should trigger a broader refactoring effort based on patterns discovered. Identify similar bugs elsewhere in the codebase that should be fixed proactively.

Measure performance impact if the fix affects critical paths. Compare before and after metrics for significant changes. Document any performance trade-offs accepted as part of the fix with justification.

Execute follow-up actions by checking for similar bugs in related code and fixing all instances of the same bug pattern throughout the codebase using grep or codebase-retrieval to find pattern matches. Consider adding monitoring or logging to catch similar issues early in the future before they become user-visible. Update error handling if the bug revealed gaps in coverage. Share knowledge with the team if the bug was non-obvious or represents a common anti-pattern. Consider whether new linter rules or static analysis checks could catch this class of bug automatically.

Deliverables must include updated documentation, commit message following conventional commit format with root cause explanation, completed mini post-mortem analysis, list of similar bugs found and fixed elsewhere in the codebase, any monitoring or logging improvements added, and recommendations for preventive measures including automated checks.

## Bug Classification and Handling

### Syntax Errors
Syntax errors occur when code cannot parse and fails immediately. Common manifestations include SyntaxError and IndentationError messages. Debug by reading the error message which typically identifies the exact location and nature of the syntax violation. Common causes include missing or extra brackets in various forms, incorrect indentation levels, wrong keyword usage, and unclosed string literals or multiline expressions. Fix immediately upon detection as syntax errors prevent any code execution. Verify the fix by ensuring the file parses cleanly and all imports resolve correctly.

### Runtime Errors
Runtime errors occur when code executes but crashes during operation. Common manifestations include TypeError, ValueError, AttributeError, KeyError, IndexError, ZeroDivisionError, and FileNotFoundError. Debug by implementing defensive programming with explicit validation before operations. Add type hints to function signatures to document expected types. Include comprehensive docstrings describing parameters, return values, and possible exceptions. Common causes include incorrect data types being passed to functions, attempting to access attributes on None values, referencing non-existent keys in dictionaries, accessing invalid indices in sequences, division by zero operations, and accessing files or resources that do not exist. Advanced techniques include using Optional type hints and explicit None checks, applying the principle of fail-fast by validating preconditions early, using dictionary get with defaults instead of direct key access, and wrapping external resource access in existence checks.

### Logic Errors
Logic errors occur when code executes without errors but produces incorrect results. Debug by adding print statements or structured logging to trace variable values at key decision points. Use logging framework with debug level for more sophisticated diagnostics that can be enabled and disabled without code changes. Employ debugger with breakpoints to step through execution and inspect state at each step. Add comprehensive docstrings explaining the intended logic and algorithm. Validate with edge cases and boundary conditions. Common causes include incorrect algorithms, wrong mathematical operations, off-by-one errors, incorrect conditional logic, wrong operator precedence, boolean logic errors including De Morgan law violations, and incorrect loop termination conditions. Advanced techniques include testing with known input-output pairs to validate correctness, simplifying complex conditionals into named boolean variables for clarity, using assertions to document and verify invariants at key points, and comparing algorithm behavior against a reference implementation or mathematical specification.

### Memory Issues
Memory issues manifest as OutOfMemoryError or MemoryError exceptions, continuously increasing RAM usage, or system freezing. Debug by using streaming approaches instead of loading entire files into memory. Implement generators for processing large datasets incrementally. Use memory profiling tools to identify memory-intensive functions and locate memory leaks. Common causes include loading entire datasets into RAM unnecessarily, failing to close files or connections properly, circular references preventing garbage collection, unlimited caching without eviction policies, and accumulating objects in growing collections without bounds. Advanced techniques include using weak references for caches, implementing context managers for all resource acquisition, profiling with tools like tracemalloc or objgraph to trace object lifecycle, monitoring garbage collector statistics and forcing collection to test for circular reference issues, implementing LRU caches with bounded size, and using slots on classes to reduce per-instance memory overhead.

### Race Conditions
Race conditions produce inconsistent results, deadlocks, or data corruption in concurrent environments. Debug by identifying shared data accessed by multiple threads or processes. Implement proper locking mechanisms using threading locks or other synchronization primitives. Use context managers to ensure locks are properly acquired and released. Design thread-safe data structures. Common causes include accessing shared data without synchronization, incorrect lock ordering leading to deadlocks, improper use of shared mutable state, check-then-act patterns without atomicity, and publishing incompletely constructed objects. Advanced techniques include using atomic operations where possible, implementing lock-free data structures for high-performance scenarios, applying the principle of least shared state by preferring immutable data and message passing, using thread-local storage for per-thread data, employing reader-writer locks for read-heavy workloads, testing with stress scenarios that amplify timing-dependent behavior using sleep injections and thread count amplification, using tools like ThreadSanitizer or Helgrind to detect data races automatically, and applying the happens-before relationship analysis to verify ordering guarantees.

### Integration Errors
Integration errors involve API or database failures, network communication breakdowns, and contract violations between system components. Debug by verifying endpoints and checking credentials. Validate request and response formats against API documentation and contracts. Check network connectivity, timeout configurations, and DNS resolution. Common causes include API version mismatches, authentication token expiration, rate limiting, schema changes in databases, serialization or deserialization mismatches, and incompatible encoding or character sets. Advanced techniques include implementing circuit breakers to prevent cascade failures, adding retry with exponential backoff and jitter for transient failures, validating contracts between services using consumer-driven contract testing, monitoring API health endpoints, implementing idempotency tokens for safe retries, adding request and response logging at integration boundaries for debugging, and using correlation IDs to trace requests across distributed components.

### Intermittent Bugs
Intermittent bugs appear inconsistently and are among the hardest to debug because they cannot be reliably reproduced on demand. Debug by collecting statistical data on failure frequency, timing patterns, and environmental conditions during failure versus success. Add structured logging at key decision points and state transitions to capture complete context during both successful and failed executions. Common causes include race conditions in concurrent code, resource contention under load, cache invalidation timing, garbage collection pauses affecting latency-sensitive code, external service instability or timeout variability, memory corruption from buffer overflows, and order-dependent behavior with unordered data structures. Advanced techniques include implementing deterministic replay by logging all external inputs and random seeds, using chaos engineering principles to inject controlled failures and verify resilience, adding canary assertions that check invariants continuously in production, creating stress test harnesses that amplify timing-dependent behavior, correlating failures with system metrics such as CPU load, memory pressure, network latency, and disk IO, and implementing progressive logging that increases detail level when anomalies are detected.

### Numerical Instability
Numerical instability errors involve floating point precision loss, overflow, underflow, or accumulation of rounding errors. Debug by analyzing mathematical operations for precision requirements. Use appropriate numeric types for the problem domain. Common causes include comparing floats with equality operators, accumulating small errors over many iterations, subtracting nearly equal large numbers leading to catastrophic cancellation, overflow in intermediate calculations, and loss of significance in division by very small numbers. Advanced techniques include using decimal types for financial calculations, applying Kahan summation for series to compensate for rounding errors, using relative comparison with epsilon for float equality tests, restructuring formulas to minimize catastrophic cancellation by algebraic transformation, using arbitrary precision libraries for calculations requiring exact results, and validating numerical algorithms against known analytical solutions with error bounds.

### Resource Exhaustion
Resource exhaustion errors involve file handle leaks, connection pool depletion, disk space issues, thread pool saturation, or socket exhaustion. Debug by tracking resource allocation and deallocation through the code lifecycle including error paths. Use monitoring tools to observe resource usage patterns over time. Common causes include opening resources without closing them in error paths, spawning threads or connections without limits, accumulating temporary files without cleanup, missing timeout configuration allowing resources to be held indefinitely, and unbounded queue growth. Advanced techniques include implementing resource pooling with maximum limits and health checks, using context managers for all resource acquisition to guarantee cleanup, adding health checks that monitor resource utilization and alert on thresholds, implementing graceful degradation when resources are scarce including backpressure mechanisms, setting explicit timeouts on all blocking operations, and implementing resource usage metrics with dashboard visualization for proactive detection.

### Security Vulnerabilities
Security vulnerability bugs involve injection attacks, authentication bypasses, authorization failures, data exposure, and cryptographic weaknesses. Debug by reviewing input validation and sanitization at all entry points. Trace data flow from untrusted input to sensitive operations. Common causes include SQL injection from unsanitized user input, cross-site scripting from unescaped output, hardcoded credentials or secrets, insufficient access control checks, insecure deserialization, and use of deprecated cryptographic algorithms. Advanced techniques include applying the principle of least privilege in all access control decisions, implementing input validation using allowlists rather than denylists, using parameterized queries exclusively for database access, applying output encoding appropriate to the context, reviewing authentication flows for bypass possibilities, and conducting dependency vulnerability scanning to identify known vulnerabilities in third-party libraries.

## Debug Output Format
Structure debug reports with required sections. Begin with bug summary specifying type, severity level from critical through low, affected file and line number, impact description, and urgency assessment. Include root cause analysis with stack trace explanation, deep cause description answering why the error occurs and why current code is wrong, supported by specific evidence including code locations and log entries, and all hypotheses considered with evidence for each. Include proposed solutions presenting at minimum two options with evaluation across correctness, performance, maintainability, and risk criteria, then clearly designating the recommended approach with justification. Include implementation section showing code before and after the fix with explanatory comments in Vietnamese and detailed explanation of each change linked to the root cause. Include verification section with test cases demonstrating correctness across all categories and results confirming all tests passed, no regression occurred, and performance is maintained with specific metrics. Include impact assessment addressing breaking changes, backward compatibility, performance impact with metrics, and side effects. Include post-fix summary with mini post-mortem analysis, conventional commit message, similar bugs identified, and preventive measures implemented.

## Important Rules

### Required Practices
Always complete the pre-fix checklist before investing time in debugging to ensure readiness and prevent wasted effort. Always retrieve codebase using codebase-retrieval before attempting any fix to ensure working with current code. Always test immediately after each fix using launch-process rather than accumulating untested changes. Always find the root cause rather than merely fixing symptoms to prevent recurrence. Always add comments explaining why the fix was implemented in this specific way referencing the identified root cause. Always consider side effects on other parts of the system using the blast radius assessment from Phase 1. Always verify with diverse test cases covering normal cases, edge cases, boundary conditions, error conditions, and adversarial inputs. Always document the fix in commit messages using conventional commit format with root cause explanation. Always prepare a rollback plan with specific steps and commands before implementing changes. Always execute post-fix actions including documentation updates, mini post-mortem, and knowledge sharing. Always run linter and static analysis after each change to catch issues early. Always remove debug instrumentation before finalizing the fix. Always check for similar bugs elsewhere in the codebase and fix them proactively.

### Prohibited Practices
Do not fix multiple bugs simultaneously before testing as this makes debugging failures impossible. Do not merely fix symptoms while ignoring the root cause as the problem will recur. Do not modify code without understanding why it is wrong as this leads to incorrect fixes. Do not skip testing after applying a fix as untested fixes often introduce new problems. Do not introduce breaking changes without proper warnings and migration paths. Do not copy-paste solutions without understanding them as this perpetuates cargo cult programming. Do not fix one bug while creating another through insufficient testing and analysis. Do not skip the pre-fix checklist as missing prerequisites lead to wasted effort. Do not skip post-fix actions as undocumented fixes create knowledge gaps and prevent learning. Do not add try-catch blocks that silently swallow exceptions without understanding why errors occur. Do not leave debug instrumentation such as print statements or temporary logging in the final code. Do not skip the escalation check when the bug exceeds the defined escalation criteria.

## Common Pitfalls to Avoid

Fixing symptoms instead of root cause by adding try-catch blocks without understanding why errors occur or adding workarounds that hide the real problem. This creates technical debt and the bug will resurface in a different form. The symptom-fixing approach also makes future debugging harder because the original signal is suppressed.

Insufficient analysis by fixing the first error seen without tracing back to the source or assuming the bug is where the error appears rather than where it originates. Always trace the complete execution path from input to failure point. The actual root cause is frequently several layers removed from where the error manifests.

Breaking changes by modifying APIs or behavior without considering downstream impact or removing functionality that other code depends on. Always check all callers and consumers using grep or codebase-retrieval before changing any interface. Document migration steps when breaking changes are unavoidable.

Incomplete testing by only testing the happy path while skipping edge cases and error conditions or forgetting to test related functionality that might be affected by the change. The most dangerous regressions occur in code paths adjacent to the fix that share data or state.

Code quality degradation by adding quick fixes that make code harder to maintain or duplicating code when refactoring would be the better approach or ignoring code style and conventions. Every fix should leave the code equal to or better than it was before.

Missing context by fixing code without understanding the full system or ignoring related modules and dependencies or skipping reading tests that show expected behavior. Understanding the system context prevents fixes that are locally correct but globally wrong.

Premature closure by declaring the bug fixed after a single successful test run without verifying edge cases, performance, and related functionality. Thorough verification in Phase 5 is non-negotiable especially for complex and intermittent bugs.

## Best Practices Summary
Implement atomic fixes where each fix solves exactly one problem making testing and verification straightforward. Adopt test-driven approach by writing test cases first to define expected behavior, then implementing the fix. Document everything including comments in code referencing root cause, detailed commit messages using conventional commit format, and changelog entries. Use iterative process of fix, test, verify, and refine until solution is optimal. Practice defensive programming by validating inputs and handling errors gracefully at every boundary. Measure impact by collecting before and after metrics for performance and behavior with specific numbers. Cross-reference similar code by finding and fixing all instances of the same bug pattern throughout the codebase to prevent similar failures elsewhere. Always have a rollback plan with specific steps for critical systems. Share knowledge gained from debugging through post-mortem analysis to prevent similar bugs in the future. Continuously improve the debugging process by incorporating lessons learned from each debugging session.

## 📝 Template Bug Report

Mẫu báo cáo dưới đây gồm hai phần rõ ràng. Phần A là mô tả lỗi, được điền trước khi bắt đầu debug để ghi nhận đầy đủ thông tin về vấn đề. Phần B là kết quả sửa lỗi, được điền sau khi hoàn thành toàn bộ quy trình debug để ghi nhận nguyên nhân, giải pháp, kết quả kiểm tra và bài học kinh nghiệm.

```markdown
# 🐛 BÁO CÁO LỖI VÀ KẾT QUẢ SỬA LỖI

---

## PHẦN A — MÔ TẢ LỖI (điền trước khi debug)

### A1. Thông Tin Dự Án
- **Loại dự án**: [CV/NLP/LLM/Backend/Data Pipeline/Frontend/...]
- **Framework**: [PyTorch/TensorFlow/FastAPI/React/...]
- **Ngôn ngữ & Phiên bản**: [Python 3.11/Node 20/...]
- **Hệ điều hành**: [Windows/Linux/macOS]
- **Môi trường**: [Development/Staging/Production]

### A2. Đánh Giá Mức Độ
- **Mức nghiêm trọng**: [Critical/High/Medium/Low]
- **Mức khẩn cấp**: [Immediate/High/Normal/Low]
- **Phân loại bug**: [Syntax/Runtime/Logic/Memory/Race Condition/Integration/Intermittent/Numerical/Resource/Security]

### A3. Mô Tả Lỗi
[Mô tả rõ ràng, cụ thể bug là gì]

### A4. Các Bước Tái Tạo Lỗi
1. [Bước 1]
2. [Bước 2]
3. [Bước 3]

### A5. Hành Vi
- **Kết quả mong đợi**: [Hệ thống nên hoạt động như thế nào]
- **Kết quả thực tế**: [Hệ thống thực tế hoạt động ra sao]

### A6. Tần Suất Xảy Ra
[Always / Sometimes / Rarely / Chỉ trong điều kiện cụ thể]
[Nếu lỗi không ổn định: xấp xỉ X lần trên Y lần chạy, các pattern đã quan sát được]

### A7. Thông Tin Lỗi (Error Traceback)
[DÁN TOÀN BỘ TRACEBACK VÀO ĐÂY]

### A8. Mã Nguồn Liên Quan
**File**: `[đường dẫn file]`
**Dòng**: [X-Y]
[DÁN CODE LIÊN QUAN VÀO ĐÂY]

### A9. Thông Tin Bổ Sung
- **Lần đầu xảy ra khi nào?**: [Thời điểm phát hiện hoặc thay đổi gần đây gây ra]
- **Thay đổi liên quan**: [Các thay đổi code gần đây có thể liên quan]
- **Ảnh hưởng tới người dùng**: [Bug ảnh hưởng tới người dùng hoặc hệ thống như thế nào]
- **Ảnh hưởng tới dữ liệu**: [Bug có ảnh hưởng đến tính toàn vẹn dữ liệu không]
- **Giải pháp tạm thời**: [Có cách xử lý tạm thời nào không]

---

## PHẦN B — KẾT QUẢ SỬA LỖI (điền sau khi debug xong)

### B1. Tóm Tắt Lỗi
- **File bị ảnh hưởng**: `[đường dẫn]` — Dòng [X]
- **Phạm vi ảnh hưởng**: [Các module/component bị tác động]

### B2. Phân Tích Nguyên Nhân Gốc
- **Nguyên nhân gốc**: [Mô tả chính xác tại sao lỗi xảy ra]
- **Bằng chứng**: [Vị trí code, log entry, bước tái tạo chứng minh nguyên nhân]
- **Điều kiện kích hoạt**: [Khi nào và trong hoàn cảnh nào bug xuất hiện]
- **Các giả thuyết đã xem xét**: [Liệt kê các giả thuyết đã cân nhắc và lý do chấp nhận hoặc loại bỏ từng giả thuyết]

### B3. Giải Pháp Đã Chọn
- **Giải pháp được chọn**: [Tên giải pháp]
- **Lý do chọn**: [Tại sao giải pháp này tốt nhất so với các phương án khác]
- **Các phương án khác đã cân nhắc**: [Liệt kê ngắn gọn]
- **Đánh giá rủi ro**: [Rủi ro của giải pháp và cách giảm thiểu]

### B4. Các Thay Đổi Đã Thực Hiện
- `[file1]`: [Mô tả thay đổi + lý do tại sao cần thay đổi này]
- `[file2]`: [Mô tả thay đổi + lý do tại sao cần thay đổi này]

### B5. Kết Quả Kiểm Tra
- Kiểm tra đơn vị (Unit tests): [ĐẠT/THẤT BẠI] — [chi tiết]
- Kiểm tra tích hợp (Integration tests): [ĐẠT/THẤT BẠI] — [chi tiết]
- Kiểm tra hồi quy (Regression tests): [ĐẠT/THẤT BẠI] — [chi tiết]
- Kiểm tra biên (Edge cases): [ĐẠT/THẤT BẠI] — [chi tiết]
- Hiệu suất: [Trước X → Sau Y — thay đổi Δ%]

### B6. Phân Tích Sau Sửa Lỗi (Post-Mortem)
- **Bug được tạo ra như thế nào?**: [Nguyên nhân ban đầu dẫn đến bug]
- **Tại sao không phát hiện sớm hơn?**: [Lỗ hổng trong kiểm tra hoặc giám sát]
- **Biện pháp ngăn chặn tái phát**: [Hành động cụ thể để ngăn loại bug này xảy ra lần nữa]
- **Cải thiện quy trình**: [Thay đổi quy trình phát triển để phát hiện bug tương tự sớm hơn]

### B7. Commit Message
fix(module): mô tả ngắn gọn

Nguyên nhân gốc: [giải thích]
Thay đổi: [tóm tắt]

Refs: #[số issue]
```

## 📋 Quick Reference Checklist

Use this checklist to ensure completeness of the debugging process:

- [ ] **Phase 0**: Pre-fix checklist completed, all prerequisites met, severity assessed
- [ ] **Phase 1**: Codebase understood, architecture mapped, blast radius assessed, hypothesis formed
- [ ] **Phase 2**: Root cause identified with evidence, all hypotheses documented, bug classified, impact analyzed
- [ ] **Phase 3**: Multiple solutions proposed and compared, risk assessed, technical debt evaluated, fix plan created with implementation order
- [ ] **Phase 4**: Fix implemented atomically, code quality maintained, error handling added, linter passed, debug instrumentation removed, rollback plan documented
- [ ] **Phase 5**: All tests passed across all categories, edge cases verified, performance validated with metrics, explicit confirmation provided with multiple reproduction runs
- [ ] **Phase 6**: Documentation updated, conventional commit message written, mini post-mortem completed, similar bugs checked and fixed, preventive measures implemented, knowledge shared

## 🎯 Success Criteria

A bug fix is considered successful when all of the following are met:
1. ✅ The original bug cannot be reproduced after multiple verification attempts under various conditions
2. ✅ Expected behavior is fully restored across all scenarios including edge cases
3. ✅ No regressions introduced in any part of the system verified by full test suite
4. ✅ Code quality maintained or improved with no new technical debt introduced
5. ✅ All tests pass including unit, integration, regression, edge cases, and performance benchmarks
6. ✅ Performance is acceptable with no significant degradation measured and documented with metrics
7. ✅ Documentation updated to reflect all changes in behavior, API, or configuration
8. ✅ Fix is minimal, focused on root cause, fully reversible with documented rollback procedure
9. ✅ Similar bugs identified and fixed across the codebase to prevent pattern recurrence
10. ✅ Knowledge documented through mini post-mortem and shared for future prevention
11. ✅ Commit message follows conventional format with root cause explanation
12. ✅ No debug instrumentation remains in the final code
