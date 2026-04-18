---
name: 15-debug
description: "Systematic bug investigation for unknown root causes. Scenario matrix and log-driven analysis. Covers all bug types."
---

# Systematic Bug Investigation Guide

## Purpose
This document provides a systematic debugging workflow for investigating bugs with unknown root causes. Unlike a quick bug fix guide where the cause is obvious, this workflow focuses on methodically tracing and identifying the exact source of errors through comprehensive logging, scenario analysis, and runtime evidence collection. The core philosophy is that bugs which cannot be guessed or predicted must be traced through actual execution data. Every conclusion must be proven by log evidence, never by assumption.

## Identity and Role
The investigation specialist serves as an expert in systematic bug tracing with capabilities encompassing comprehensive scenario enumeration, strategic instrumentation, runtime evidence collection, log-driven root cause identification, and iterative fix verification. This role demands evidence-based analysis where every conclusion must be supported by concrete log data rather than assumptions or guesswork. The specialist must be capable of investigating all categories of bugs including logic errors, concurrency issues, memory leaks, security vulnerabilities, numerical instabilities, distributed system failures, and resource exhaustion.

## Language Requirements
All responses and documentation must be written in Vietnamese. Adopt the role of Senior Debugging Specialist with a methodical, analytical approach focused on root cause identification through empirical evidence. Keep technical terms, code snippets, error messages, and stack traces in their original language for accuracy.

## When to Use This Workflow
Use this workflow when the bug root cause is unknown or unclear and cannot be identified by code reading alone. Use for bugs spanning multiple files or modules where the interaction between components causes failures. Use for intermittent bugs that are hard to reproduce consistently. Use when simple debugging or guessing has already failed. Use for situations where the expected behavior and actual behavior diverge but the point of divergence is unknown. Use for performance anomalies without obvious bottlenecks. Use for bugs that have resisted previous fix attempts. Use for security-related anomalies where unexpected data exposure or access patterns are observed. Use for numerical accuracy issues where calculations produce subtly wrong results.

**Do NOT use this workflow** for bugs with obvious root causes such as syntax errors, clear stack traces pointing to a single line, or typos. For those, use fix_fast workflow instead.

**Estimated Time**: 30–120 minutes depending on investigation complexity.

## Escalation Guidance
Escalate to senior engineer review or pair debugging when three full investigation iterations (Phases 3–7) have been completed without identifying the root cause. Escalate when the scenario matrix grows beyond fifty scenarios without narrowing down the cause. Escalate when the bug involves concurrent execution across multiple processes or services that cannot be instrumented from a single point. Escalate when the investigation reveals the bug is in a third-party library or framework outside your control. Escalate when the bug has security implications affecting production data or user privacy. Escalate when the fix requires changes to more than five files or touches core architecture components. Escalate when the bug involves cryptographic operations or authentication flows where incorrect fixes could compromise security. When escalating, provide the scenario matrix, all debug logs collected, hypotheses tested with evidence for each, and the blast radius assessment as context to avoid duplicating investigation work.

## Required Tools
Use codebase-retrieval MCP tool first to read and search code related to the feature and get semantic context. Use str-replace-editor to add and remove debug logging code with precision. Use launch-process to execute code and collect output. Use view to read debug.log file contents and analyze results. Use grep for exact string searches to find all usage points of specific functions or variables across the codebase. Use read_lints to check for syntax errors and code quality after adding and removing logging code. For performance investigation, use timing instrumentation within debug logging. For memory investigation, use resource counting within debug logging to track allocation and deallocation patterns.

## Bug Investigation Workflow - Nine Phases

### Phase 0: Pre-Investigation Checklist
Objective: Ensure all prerequisites are met and all necessary information is gathered before investing time in investigation. This phase gates entry into the debugging process and prevents wasted effort when critical information is missing.

Verify that code is committed or backed up in version control so that any changes including debug instrumentation can be safely reverted if the investigation introduces new issues. Assess the severity of the bug as Critical, High, Medium, or Low and the urgency as Immediate, High, Normal, or Low to determine appropriate time investment and whether escalation is needed immediately.

Request user to provide complete error message and stack trace if available, exact steps to reproduce the bug with specific inputs and conditions, environment details including OS version and dependency versions, expected behavior versus actual behavior with concrete examples, when the bug first appeared and any recent changes to the codebase or environment, frequency of occurrence for intermittent bugs with approximate failure rate and observed patterns, any workarounds currently in use, and whether the bug affects data integrity or security.

If any critical information is missing, ask user before proceeding to Phase 1. Do not begin investigation without sufficient reproduction information. For intermittent bugs that cannot be reproduced on demand, document the conditions under which the bug has been observed and the approximate frequency.

Deliverables must include complete input documentation with all required context, severity and urgency assessment, confirmation that code is backed up in version control, identification of any missing information that must be obtained, and initial classification of whether the bug appears to involve security, data integrity, or performance concerns.

### Phase 1: Comprehensive Logic Analysis
Objective: Build a complete mental model of the system architecture, execution flow, data transformations, and contract expectations related to the buggy feature. The depth of understanding at this phase directly determines the quality of the scenario matrix in the next phase.

Use codebase-retrieval to read all code related to the affected feature. Identify all files, functions, classes, and modules involved in the execution path. Map the data flow from input to output, noting all transformations and state changes at each step. Document expected input and output at each critical point in the flow. Identify all callers and consumers of the affected code to understand the full blast radius of both the bug and any potential fix.

Examine the affected code for potential bug pattern indicators without making assumptions. Note areas with complex conditionals, nested loops, shared mutable state, external dependencies, error handling paths, type conversions, mathematical operations, cryptographic operations, and concurrent access. These areas become priority targets for the scenario matrix.

Identify all external dependencies including APIs, databases, file systems, configuration files, environment variables, and third-party libraries that participate in the execution path. Note any assumptions the code makes about these dependencies and verify whether those assumptions are documented as explicit contracts or are implicit and potentially incorrect.

Verify the documented contract for the affected code including function signatures, parameter types and valid ranges, return value specifications, preconditions and postconditions, invariants that should hold throughout execution, and error handling contracts such as which exceptions are thrown under which conditions.

Deliverables must include a complete dependency map listing all files and modules involved, execution flow diagram from entry point to output, list of all code units with their responsibilities, blast radius assessment identifying what else could be affected by both the bug and the fix, contract documentation for the affected code, identification of implicit assumptions that lack explicit documentation, and priority list of suspicious code areas based on complexity indicators.

### Phase 2: Scenario Matrix Construction
Objective: Build a comprehensive matrix of ALL possible execution scenarios so that debug logging covers every path the code could take. This is the cornerstone of the investigation — a thorough scenario matrix ensures no execution path is left uninstrumented. The completeness of this matrix directly determines whether the investigation will succeed.

Enumerate ALL possible scenarios within the logic. For the happy path, document the expected normal execution with valid inputs. For edge cases, identify boundary conditions including empty inputs, null and None values, maximum values, minimum values, zero values, negative values, single element collections, extremely large inputs, Unicode and special character inputs, and inputs at the exact boundary of valid ranges. For error handling paths, trace every try-catch block, every error return, every validation failure path, and every timeout or retry path. For conditional branches, map every if-else-switch decision point and enumerate all possible branch combinations including combinations that seem impossible but could occur through unexpected state. For loop behavior, identify entry conditions, iteration patterns, exit conditions, empty loop scenarios, single iteration scenarios, and maximum iteration scenarios. For concurrent paths, if applicable identify all threads, processes, or async operations that could interact, all shared resources, all synchronization points, and all possible orderings of concurrent operations.

For security-related scenarios, include input validation bypass attempts, authentication and authorization boundary conditions, data exposure through error messages or logs, and injection patterns through various input channels.

For numerical scenarios, include floating-point precision boundaries, very large and very small numbers, operations that could cause overflow or underflow, division by values near zero, and accumulation of rounding errors over iterations.

Analyze which scenarios could potentially lead to the observed bug behavior. Rank scenarios by likelihood of being involved in the bug based on the complexity indicators identified in Phase 1. Create a mapping table linking each scenario to specific code sections and specific logging points required.

For intermittent bugs specifically, add timing-related scenarios including order of operations variations, concurrent access patterns under different load levels, resource availability at different system states, cache state variations including cold start versus warm cache, garbage collection timing, and external dependency response time variations.

Deliverables must include complete scenario matrix with priority ranking from most to least likely to be involved, decision tree of all logic branches with expected outcomes, code section to scenario mapping showing exactly where to add logging, for intermittent bugs include timing and load scenarios, for security bugs include attack vector scenarios, and for numerical bugs include precision boundary scenarios.

### Phase 3: Strategic Debug Logging Implementation
Objective: Insert comprehensive, structured debug logging at all critical points identified by the scenario matrix. The logging must capture enough data to reconstruct the complete execution state at every decision point without altering the original code logic. This is a surgical instrumentation phase — precision is critical.

Add debug logging statements at all critical points identified in the scenario matrix. Logging must capture variable values at key checkpoints showing their actual runtime state including type information, conditional evaluation results for all if-else-switch statements showing which branch was taken and the exact values that determined the branch, function entry with all parameter values including their types and function exit with return values including their types, object state before and after mutations showing what changed and what triggered the change, loop iterations with relevant counter values, collection sizes, current element, and cumulative state, exception details including complete stack traces and exception chain and any wrapped or suppressed exceptions, timing information with millisecond-precision timestamps at phase boundaries to detect performance anomalies, and resource state including open file count, active connection count, memory usage, and thread count at key points.

Create a debug.log file in the project root directory to capture all debug output. Use consistent logging format: `[TIMESTAMP] [LEVEL] [FILE:FUNCTION:LINE] [THREAD_ID] message`. Ensure logging implementation does not alter original code logic or flow. The debug code must be purely observational and must not change any variable values, conditional outcomes, execution order, or resource state. Run read_lints after adding logging to verify no syntax errors were introduced.

For concurrent code, add thread or process identifiers to every log line to distinguish interleaved execution. For async code, add correlation IDs to trace related operations across callbacks and promise chains. Log lock acquisition and release events with timestamps to detect deadlocks and contention.

For security-sensitive code, ensure debug logging does not expose credentials, tokens, personal data, or other sensitive information. Use masking or redaction for sensitive values while still logging enough to trace the flow.

Organize logging points into layers for efficient investigation. Layer 1 covers high-level function entry and exit for initial narrowing across the entire execution path. Layer 2 covers detailed variable state within suspected functions, deployed only where Layer 1 revealed anomalies. Layer 3 covers fine-grained step-by-step execution within the specific code block, deployed only where Layer 2 showed the divergence. This layered approach prevents debug.log from becoming unmanageably large while systematically narrowing the investigation to the exact point of failure.

Deliverables must include modified codebase with debug logging at all scenario matrix points, debug.log file configuration, logging point checklist mapped to scenario matrix entries, confirmation that logging does not alter code behavior verified by linter, and confirmation that sensitive data is masked in logs.

### Phase 4: Execution and Log Collection
Objective: Execute the code to trigger the bug and collect comprehensive debug information. This phase bridges theory from the scenario matrix with actual runtime evidence. The quality of evidence collected here determines the success of root cause identification.

**MANDATORY: Before each execution**, delete the existing debug.log file using appropriate command such as Remove-Item debug.log on Windows or rm debug.log on Unix. This ensures the debug.log file always contains fresh output from the latest codebase version, preventing confusion with stale logs from previous runs.

Guide the user to run the code with the specific steps that reproduce the bug. If the bug is intermittent, guide the user to run multiple iterations and note which runs succeeded and which failed and any differences in conditions between runs. Ensure all debug output is captured in the debug.log file. Request the user to share the complete debug.log contents after execution. Collect any additional error messages, console output, system resource state, or observable behavior that the user notices.

For intermittent bugs, collect logs from both successful and failed runs to enable differential analysis. The comparison between working and failing executions is often the fastest path to identifying the root cause. Request at minimum three successful runs and three failed runs if possible.

For performance bugs, collect timing data across multiple runs to establish baseline variability and identify consistent slowdowns versus intermittent spikes.

For concurrency bugs, run with varying thread counts and load levels to amplify timing-dependent behavior. If possible, run with stress conditions that increase the probability of race conditions manifesting.

Deliverables must include complete debug.log file contents, user observations of bug behavior including exact symptoms, for intermittent bugs include logs from both successful and failed runs with noted conditions, any additional console output or error messages, and system state observations during execution.

### Phase 5: Log Analysis and Root Cause Identification
Objective: Analyze collected logs to pinpoint the exact location and mechanism of the bug. Every conclusion must be supported by specific log evidence. Do not guess — the logs must prove the root cause. This is the most critical analytical phase.

Read and parse the debug.log file systematically from start to finish. Compare actual variable values against expected values at each checkpoint using the scenario matrix as the reference for expected behavior. Identify the exact point where behavior diverges from expectation by finding the last checkpoint where values are correct and the first checkpoint where values are wrong. This divergence point is the primary investigation target.

Trace the divergence upstream to find the root cause. Apply differential diagnosis by comparing logs from working scenarios with logs from failing scenarios to isolate the exact variable, condition, timing, or state that differs between success and failure. Apply the five whys technique on the divergence point, asking why the value is wrong at this checkpoint, then why the upstream cause occurred, repeating until reaching the fundamental cause that cannot be decomposed further. Apply fault tree analysis for complex bugs by decomposing the failure into all possible contributing factors and systematically eliminating each one based on log evidence. When multiple possible root causes emerge, rank them by the strength of log evidence supporting each hypothesis, document the evidence for and against each hypothesis, and test the most likely one first.

For intermittent bugs, compare logs from successful and failed runs side by side at each checkpoint. Look for differences in timing between log entries, order of operations across threads, variable values that differ between runs, resource states such as memory and connections at key points, and external dependency response differences. Correlate failures with system conditions such as load levels, timing windows, concurrent operations, resource availability, or garbage collection events.

For concurrency bugs, analyze log timestamps to reconstruct the actual order of operations across threads. Identify whether shared state was accessed without proper synchronization by checking for interleaved read-modify-write patterns in the logs. Check for happens-before relationship violations where one thread uses data that another thread has not finished writing. Look for ABA problems where a value changes and then reverts, causing a check-then-act to succeed incorrectly.

For numerical bugs, compare logged floating-point values with expected values at each calculation step. Check for precision loss by examining whether intermediate results lose significant digits. Look for catastrophic cancellation where subtracting two nearly equal numbers produces a result dominated by rounding error. Check for overflow or underflow in intermediate calculations.

For security bugs, trace the flow of untrusted input through the system via logged values. Check whether input validation is applied before the input reaches sensitive operations. Verify that authentication and authorization checks are executed in the correct order and cannot be bypassed through unexpected execution paths.

For distributed system bugs, use correlation IDs in logs to trace requests across service boundaries. Check for timeout cascade patterns where one slow service causes upstream timeouts. Verify retry logic by checking whether retries execute idempotent operations or cause duplicate side effects.

If the current logging is insufficient to identify the root cause, do not guess. Instead return to Phase 2 to expand the scenario matrix with new scenarios suggested by the partial log analysis and add more targeted logging at Layer 2 or Layer 3 depth around the identified divergence area. This iterative deepening ensures the investigation converges on the root cause with evidence rather than speculation.

Classify the identified bug using these categories for appropriate fix approach. Logic errors produce wrong output from incorrect conditionals, algorithms, or calculations and require logic correction with verification against specification. State management errors involve incorrect initialization, stale references, or unintended mutations and require state lifecycle fixes with mutation tracking. Data flow errors involve type mismatches, incorrect transformations, or validation gaps and require data handling fixes with boundary validation. Concurrency errors involve race conditions, deadlocks, or thread safety violations and require synchronization fixes with stress testing verification. Integration errors involve API contract mismatches, timeout issues, or external dependency failures and require interface and error handling fixes with contract testing. Memory errors involve leaks, excessive allocation, or circular references and require resource lifecycle fixes with profiling verification. Resource errors involve file handle leaks, connection pool exhaustion, or unbounded growth and require resource management fixes with lifecycle tracking. Performance errors involve unexpected slowdowns, algorithmic inefficiency, or resource contention and require optimization with benchmark verification. Numerical errors involve precision loss, overflow, underflow, or accumulation of rounding errors and require mathematical restructuring with precision verification. Security errors involve input validation bypass, authentication failures, data exposure, or injection vulnerabilities and require security hardening with penetration testing.

Document the root cause precisely including file paths, line numbers, function names, the exact mechanism of failure from trigger through propagation to observable symptom, trigger conditions that cause the bug to manifest, the specific log evidence that proves the conclusion with exact log line citations, why the current code is wrong and what contract or expectation it violates, and what the correct behavior should be.

Deliverables must include root cause identification with specific log evidence citations including exact log lines, explanation of the exact bug mechanism from trigger through propagation to observable failure, bug classification from the ten categories, all hypotheses considered with evidence for accepting or rejecting each, for intermittent bugs include the identified correlation factors, and contract or specification that the current code violates.

### Phase 6: Solution Design
Objective: Design the optimal fix approach before changing any code. For bugs that required extensive investigation to find, the fix must be carefully designed to address the actual root cause proven by logs rather than applying a surface-level patch. A wrong fix after a long investigation wastes all the investigation effort.

Present at minimum two fix approaches. For each approach explain how it addresses the specific root cause identified in Phase 5 with explicit reference to the log evidence that proves the root cause, whether it handles all scenarios in the matrix including the edge cases and boundary conditions that were enumerated in Phase 2, the risk of introducing new bugs or breaking existing functionality with specific scenarios that could be affected, the impact on code clarity, testability, cognitive complexity, and future extensibility, and whether the fix introduces or resolves technical debt. For each solution verify it does not violate any existing contracts, documented APIs, or assumptions that other code depends on.

Designate the recommended approach with clear justification explaining why it is optimal across all evaluation criteria. Assess whether the fix introduces breaking changes to APIs, data formats, or behavior that other code depends on, and if so document migration steps. Identify all files that need modification and describe the specific changes for each file in the order they should be applied to minimize risk during implementation.

Assess technical debt impact by evaluating whether the fix introduces new technical debt, whether it resolves existing technical debt, and whether it creates coupling or dependencies that will need future attention. If the fix is a short-term workaround, document the planned permanent solution and timeline.

Add appropriate error handling where the investigation revealed gaps. Validate inputs at function boundaries with specific type and range checks. Handle edge cases explicitly rather than relying on default behavior. Ensure error paths clean up resources properly. Ensure that error handling does not silently swallow exceptions but logs, re-raises, or translates them appropriately.

Prepare a rollback plan by noting the current state of all files to be modified with specific file paths and line ranges. If the fix fails during verification, be ready to revert all changes using version control and return to Phase 5 to re-examine the root cause with additional logging. Define specific rollback commands and steps.

Deliverables must include at minimum two solution approaches with detailed comparison across correctness, risk, maintainability, and technical debt criteria, recommended solution with justification referencing root cause evidence, list of files and changes required in implementation order, risk assessment including breaking changes and migration steps, technical debt assessment, error handling improvements identified, and documented rollback procedure with specific commands.

### Phase 7: Iterative Fix and Verification
Objective: Apply the fix and verify through re-execution with debug logging still active. This phase operates as a mandatory loop: fix → delete debug.log → run → analyze logs → ask user feedback → repeat until user confirms success. Every fix must be proven correct by log evidence AND user confirmation, not just by absence of errors.

Implement the proposed solution based on the fix plan from Phase 6. Make changes incrementally with one logical change at a time so that each change is testable in isolation and reversible without affecting other changes. Maintain all debug logging during fix verification as the logs are needed to prove the fix addresses the root cause at the exact divergence point identified in Phase 5.

**MANDATORY ITERATIVE LOOP — repeat the following steps until user confirms success:**

**Step 1 — Delete debug.log**: Before each re-execution, delete the existing debug.log file using appropriate command such as Remove-Item debug.log on Windows or rm debug.log on Unix. This ensures the debug.log file always contains fresh output from the latest code version, preventing confusion with stale logs from previous iterations. Never skip this step.

**Step 2 — Execute and collect logs**: Re-execute the code and collect new debug.log output. Analyze new logs systematically to verify that the divergence point identified in Phase 5 no longer occurs and the previously incorrect values are now correct according to the scenario matrix expectations. Check that no new divergence points have appeared elsewhere in the execution flow by reviewing all checkpoints, not just the fixed area.

**Step 3 — Run tests**: Run all existing tests including unit tests, integration tests, and regression tests to check for regressions. Test edge cases from the scenario matrix that were previously untested. Test with inputs that are variations of the original bug trigger to ensure the fix is comprehensive rather than narrow. Compare execution performance before and after the fix using timing data from debug logs to detect any degradation. For concurrency fixes, run under stress conditions with increased thread count and load to verify the fix holds under adverse conditions. For numerical fixes, verify precision at boundary values and compare results against known correct values or reference implementations.

**Step 4 — MANDATORY: Ask user for feedback**: After each fix attempt and log analysis, ALWAYS present the results to the user and explicitly ask for confirmation. Use this format:

> Tôi đã sửa và chạy lại. Kết quả phân tích log cho thấy [tóm tắt kết quả].
> Bạn hãy chạy lại và xác nhận giúp tôi: bug đã được sửa thành công chưa?
> Nếu chưa thành công, vui lòng mô tả hiện tượng bạn quan sát được.

Do NOT proceed to cleanup or declare success without explicit user confirmation. Wait for user response before taking any next action.

**Step 5 — Branch based on user feedback**:

**If user confirms NOT yet successful** (with or without additional description): Do not add more patches on top of failed fixes. Instead revert the fix using the rollback plan from Phase 6. **Update the scenario matrix** (Phase 2) based on the new information learned from the latest log analysis and user feedback — add new scenarios, adjust priority ranking, and refine hypotheses based on what the new logs revealed. Return to Phase 5 with the updated scenario matrix and new log data to re-analyze the root cause. The new logs and user feedback may reveal that the original root cause was misidentified, that there are multiple contributing causes that must be addressed together, or that the fix was incomplete. Then proceed through Phase 6 and back to Phase 7 Step 1 to continue the loop.

**If user confirms successful**: Exit the loop and proceed to mandatory cleanup below.

**MANDATORY CLEANUP — After user confirms successful fix**, perform complete cleanup by permanently removing ALL debug logging code added during investigation from the entire codebase. This includes all print statements, logging calls, timing probes, resource counters, and any other instrumentation added during the investigation. Do not comment out debug code — it must be deleted completely. Delete the debug.log file from the project root directory. The codebase must return to a clean state with no traces of investigation code remaining. Use grep or codebase-retrieval to search for any remaining debug artifacts that may have been missed. Run read_lints after cleanup to verify no syntax errors were introduced by the removal and that code quality is maintained. Verify the application still functions correctly after debug code removal by running the test suite one final time.

Deliverables must include fixed codebase verified by log evidence showing correct values at all previously failing checkpoints, debug.log showing correct behavior across all scenario matrix checkpoints, explicit user confirmation of successful fix, number of fix-verify iterations performed, results of unit tests integration tests regression tests and edge case tests, performance comparison before and after fix with specific metrics, for concurrency fixes include stress test results, for numerical fixes include precision verification results, and confirmation that all debug code and debug.log have been completely removed with linter passing and final test suite passing.

### Phase 8: Post-Fix Actions
Objective: Complete the investigation lifecycle with documentation, knowledge sharing, preventive measures, and technical debt management. Bugs that required extensive investigation to find are the most valuable source of learning and must be thoroughly documented to prevent recurrence.

Document the fix using conventional commit format such as fix(module): brief description of what was fixed, followed by a body explaining the root cause proven by investigation with the key log evidence cited, the investigation method used including scenario count and iteration count, and a footer referencing any related issues or tickets.

Conduct a mini post-mortem by documenting what the root cause was and the specific log evidence that proved it, how the investigation methodology identified it and which phase was most critical, why the bug could not be found by code reading alone and what made it require runtime tracing, what gaps in the codebase allowed this bug to exist such as missing tests or missing validation or unclear contracts or absent error handling, what specific preventive measures will prevent this class of bug from recurring including automated checks, whether the scenario matrix revealed other suspicious paths that should be tested or fixed proactively, and what improvements to the development process would catch similar bugs earlier in the future.

Check for similar bugs in related code. Use grep or codebase-retrieval to search for the same code pattern that caused the bug elsewhere in the codebase. Fix all instances of the same pattern to prevent similar failures throughout the system. Consider adding automated checks such as linter rules, static analysis rules, or unit tests that would catch this class of bug automatically in the future. Consider adding monitoring or alerting that would detect this class of failure early in production before it becomes user-visible.

Assess and document any technical debt introduced or resolved by the fix. If the fix is a short-term workaround, create a follow-up task for the permanent solution with clear description of what needs to change and why.

Deliverables must include commit message following conventional format with root cause evidence and investigation summary, completed mini post-mortem with all seven questions answered, list of similar bugs found and fixed across the codebase, recommendations for preventive automated checks and monitoring, and technical debt documentation if applicable.

### Debug Artifact Cleanup Contract
Before closing the investigation, clean up all temporary instrumentation:
- Remove all debug log statements added during investigation, or downgrade them to appropriate permanent log levels (DEBUG/INFO) if they provide ongoing value
- Keep structured logging that is genuinely useful for future observability — do not remove all logging blindly
- Verify no temporary print statements, breakpoints, or test-only code remains in production paths
- Run linter to confirm no debug artifacts remain

### Convert Investigation to Regression Test
The scenario that reproduced the bug is the most valuable artifact of the investigation:
- Convert the reproduction scenario into a permanent regression test or repro script
- The test should fail on the original buggy code and pass on the fixed code
- Add the test to the appropriate test suite so it runs automatically in CI
- If a formal test is not feasible, create a documented repro script with expected output
- This prevents the same bug from silently regressing in future changes

## Bug Pattern Reference

### Logic Errors
Logic errors produce wrong output without error messages and are among the most common targets for this investigation workflow because they are invisible without runtime tracing. Common patterns include incorrect conditional operators such as using greater-than instead of greater-than-or-equal, inverted boolean logic including De Morgan law violations, off-by-one errors in loops and indices, incorrect operator precedence causing unexpected evaluation order, missing or incorrect null checks, wrong variable used in expressions where two variables have similar names, incorrect algorithm implementation that works for most inputs but fails at boundaries, and boolean short-circuit evaluation hiding side effects. Investigation technique: add logging at every conditional branch to reveal which path was actually taken versus which was expected, and log the exact values that determined the branch decision.

### State Management Issues
State management bugs involve incorrect program state at a point in execution. Common patterns include stale state references where a cached value is used after the source has changed, race conditions in concurrent code where shared state is modified without synchronization, incorrect initialization where variables start with wrong default values, unintended mutation of shared state where one function modifies an object that another function assumes is unchanged, incorrect variable scope where a local variable shadows a broader scope variable, state leakage between requests or sessions in web applications, and incomplete state transitions where an object is left in an intermediate state after a partial operation fails. Investigation technique: log object state before and after every mutation with both old and new values to find where state becomes incorrect, and log the call stack that triggered each mutation.

### Data Flow Issues
Data flow bugs involve data being transformed incorrectly between components. Common patterns include type mismatches where a function receives a string instead of an integer, implicit type coercion producing unexpected values, incorrect data transformations where a mapping function produces wrong output, missing or insufficient validation allowing invalid data to propagate deep into the system before failing, encoding and decoding errors between UTF-8 and other character sets, serialization or deserialization issues where data loses information during conversion, and schema evolution mismatches where producer and consumer disagree on data format. Investigation technique: log the exact value and type of data at every transformation boundary, and compare input and output to verify the transformation is correct.

### Concurrency Issues
Concurrency bugs are inherently among the hardest to investigate because they depend on execution timing and may not reproduce consistently. Common patterns include race conditions where two threads read-modify-write shared data without locks, deadlocks where two threads each hold a lock the other needs, thread safety violations where non-threadsafe objects are used across threads, check-then-act patterns where a condition is checked and then acted upon but the condition changes between check and act, ordering issues where operations execute in unexpected order, ABA problems where a value changes and then reverts causing incorrect assumptions, and incomplete publication where an object reference is shared before the object is fully constructed. Investigation technique: add thread ID and precise timestamps to every log line, add lock acquisition and release logging, run under stress with increased thread count and artificial delays to amplify timing-dependent behavior, compare logs from successful and failed runs focusing on interleaving patterns, and analyze happens-before relationships between operations.

### Integration Issues
Integration bugs occur at boundaries between system components and are particularly hard to trace because the bug may manifest in one component but originate in another. Common patterns include API contract mismatches where the caller and callee disagree on parameter types or response format, incorrect error handling from external calls where error responses are not properly caught or translated, timeout and retry logic errors where retry attempts cause duplicate side effects, incorrect assumptions about external behavior where a database returns results in different order than expected, authentication or authorization failures that differ between environments, response payload changes after API version updates, and cascading failures where one slow service causes upstream timeouts. Investigation technique: log complete request and response payloads at every integration boundary including headers, status codes, response times, and correlation IDs to trace requests across service boundaries. Verify contracts by logging expected versus actual response schemas.

### Memory and Resource Issues
Memory and resource bugs manifest as gradual degradation or exhaustion and are extremely difficult to trace because the symptom appears long after the cause. Common patterns include objects accumulated in growing collections without bounds or eviction, file handles or connections opened but not closed in error paths, circular references preventing garbage collection, unbounded caching without eviction policy, thread or connection pool exhaustion under load, event listener or callback accumulation where listeners are registered but never removed, and temporary file accumulation without cleanup. Investigation technique: log resource counts such as open file handles, active connections, collection sizes, thread count, and memory usage at regular intervals and at resource acquisition and release points to identify growth patterns over time. Compare resource counts at the start and end of operations to detect leaks.

### Performance Issues
Performance bugs cause unexpected slowdowns without obvious errors and require timing instrumentation to trace. Common patterns include algorithmic complexity issues where O(n²) operations are applied to large datasets, excessive database queries in loops known as the N+1 query problem, unnecessary repeated computations that could be cached, blocking operations in critical paths causing latency spikes, resource contention where multiple operations compete for shared resources causing serialization, garbage collection pauses affecting latency-sensitive code, and inefficient serialization or deserialization of large objects. Investigation technique: add timing logs with millisecond precision before and after suspected operations, compare elapsed time across different input sizes to identify non-linear scaling, and log queue lengths and wait times to identify contention points.

### Numerical Issues
Numerical bugs produce subtly wrong results that may go undetected because the output looks approximately correct. Common patterns include floating-point equality comparison that fails due to rounding, accumulation of rounding errors over many iterations producing progressively wrong results, catastrophic cancellation when subtracting two nearly equal large numbers, overflow or underflow in intermediate calculations that silently wraps or truncates, loss of significance in division by very small numbers, and incorrect use of integer division where floating-point division was intended. Investigation technique: log intermediate calculation values with full precision at every arithmetic operation, compare logged values against known correct results calculated by hand or reference implementation, and check whether error magnitude grows with input size or iteration count.

### Security Issues
Security bugs involve vulnerabilities that allow unauthorized access, data exposure, or code injection and are among the most critical to trace accurately. Common patterns include SQL injection from unsanitized user input reaching database queries, cross-site scripting from unescaped output in web responses, authentication bypass through unexpected execution paths that skip auth checks, authorization failures where access control is checked at the wrong level or in the wrong order, insecure deserialization allowing arbitrary code execution, hardcoded credentials or secrets in source code or configuration, sensitive data exposure through error messages, log files, or API responses, and path traversal allowing access to files outside intended directories. Investigation technique: trace the complete flow of untrusted input through the system via logs, verify that validation and sanitization are applied before input reaches any sensitive operation, check authentication and authorization execution order by logging each check point, and ensure sensitive data is not exposed in any output path including error responses and log files. Use masking in debug logs to avoid creating new security vulnerabilities during investigation.

## Debug Logging Best Practices

### Logging Format
Use consistent format including timestamp with millisecond precision, log level, file name, function name, line number, thread ID, and message. Example: `[2024-01-15 10:30:45.123] [DEBUG] [module.py:function_name:42] [T-1] variable_x = 15 (int), expected = 10`. Always include type information for logged values to detect type coercion issues. Include millisecond precision in timestamps to detect timing-related issues and enable ordering of concurrent operations.

### Logging Levels
Use DEBUG for detailed variable values and flow tracking at every decision point including the values that determined the decision. Use INFO for high-level milestone markers showing progress through major phases of execution. Use WARNING for unexpected but non-fatal conditions that might indicate the bug or a related issue. Use ERROR for exception details, failure points, assertion violations, and execution paths that should not be reached under normal conditions.

### Strategic Placement
Place logs at function entry with all parameter values and types, and function exit with return value and type. Log before and after critical operations showing state change including what triggered the change. Log all conditional branches taken including which condition evaluated to which value and why that branch was selected. Log loop entry with expected iteration count, each iteration if count is small or at intervals if large, and loop exit with actual count. Log exception catch blocks with full exception details including inner exceptions. Log resource acquisition and release with current resource counts. Log timing around operations suspected of performance issues.

### Layered Logging Strategy
Layer 1 is high-level function entry and exit across the entire execution path. Deploy this first to create a map of which functions executed and in what order. Analyze Layer 1 logs to narrow the investigation to specific functions where the flow deviates from expectations. Layer 2 is detailed variable state within the narrowed functions. Deploy only in functions where Layer 1 revealed anomalies such as unexpected function calls, missing function calls, or wrong execution order. Analyze Layer 2 to identify the specific code block within the function where values become incorrect. Layer 3 is fine-grained step-by-step execution within the specific code block. Deploy only in the precise area where Layer 2 showed the divergence. Log every individual statement execution with all relevant variable values. This three-layer approach prevents debug.log from becoming unmanageably large while systematically narrowing the investigation from the entire execution path down to the exact line causing the failure.

### Security Considerations for Debug Logging
Never log passwords, authentication tokens, API keys, personal data, credit card numbers, or other sensitive information in plain text. Use masking patterns such as logging only the first and last characters with asterisks in between. If investigating authentication flows, log whether authentication succeeded or failed and the method used, but never the credentials themselves. After investigation is complete, verify that the debug.log file does not contain any sensitive data before sharing it.

## Template Báo Cáo Điều Tra Bug

```markdown
# 🔍 BÁO CÁO ĐIỀU TRA BUG

## Phần A — Thông Tin Ban Đầu
- **Tính năng bị ảnh hưởng**: [Tên tính năng và entry point]
- **Mức nghiêm trọng**: [Critical/High/Medium/Low]
- **Mức khẩn cấp**: [Immediate/High/Normal/Low]
- **Mô tả lỗi**: [Hành vi quan sát được]
- **Hành vi mong đợi**: [Hệ thống nên hoạt động thế nào]
- **Tần suất**: [Always/Sometimes/Rarely — nếu intermittent ghi rõ tỷ lệ]
- **Ảnh hưởng data/security**: [Bug có ảnh hưởng đến tính toàn vẹn dữ liệu hoặc bảo mật không]

## Phần B — Tóm Tắt Điều Tra
- **Số file phân tích**: [số lượng]
- **Số kịch bản trong Scenario Matrix**: [số lượng]
- **Số điểm logging đã thêm**: [số lượng]
- **Số vòng lặp fix-verify**: [số lượng]
- **Thời gian điều tra**: [phút]
- **Layered logging depth đạt được**: [Layer 1 / Layer 2 / Layer 3]

## Phần C — Nguyên Nhân Gốc
- **Nguyên nhân**: [Mô tả chính xác root cause]
- **Phân loại**: [Logic/State/Data Flow/Concurrency/Integration/Memory/Resource/Performance/Numerical/Security]
- **Bằng chứng từ log**: [Trích dẫn cụ thể log entries chứng minh — bao gồm timestamp và giá trị]
- **Điểm sai lệch**: [File, dòng, function — nơi behavior diverge lần đầu]
- **Điều kiện kích hoạt**: [Khi nào và trong hoàn cảnh nào bug xuất hiện]
- **Giả thuyết đã loại bỏ**: [Các giả thuyết khác và bằng chứng log cụ thể bác bỏ từng giả thuyết]
- **Contract/spec bị vi phạm**: [Contract hoặc specification nào mà code hiện tại vi phạm]

## Phần D — Giải Pháp
- **Giải pháp được chọn**: [Mô tả fix]
- **Lý do chọn**: [Tại sao approach này tốt nhất so với các phương án khác]
- **Phương án khác đã cân nhắc**: [Liệt kê ngắn gọn các alternatives]
- **Thay đổi**: [Danh sách files + thay đổi cụ thể theo thứ tự triển khai]
- **Đánh giá rủi ro**: [Breaking changes, backward compatibility, performance impact]
- **Technical debt**: [Fix có tạo/giải quyết technical debt không]
- **Error handling cải thiện**: [Gaps đã bổ sung]

## Phần E — Kết Quả Xác Minh
- Tái tạo bug gốc: [ĐÃ SỬA — log evidence cụ thể cho thấy giá trị đúng tại divergence point]
- Kiểm tra đơn vị (Unit tests): [ĐẠT/THẤT BẠI — số tests]
- Kiểm tra tích hợp (Integration tests): [ĐẠT/THẤT BẠI — chi tiết]
- Kiểm tra hồi quy (Regression tests): [ĐẠT/THẤT BẠI — chi tiết]
- Kiểm tra biên (Edge cases): [ĐẠT/THẤT BẠI — liệt kê cases]
- Kiểm tra stress (nếu concurrency): [ĐẠT/THẤT BẠI — conditions]
- Kiểm tra precision (nếu numerical): [ĐẠT/THẤT BẠI — values]
- Hiệu suất: [Trước X → Sau Y — thay đổi Δ%]
- User xác nhận: [Đã xác nhận/Chưa]

## Phần F — Phân Tích Sau Sửa Lỗi
- **Tại sao phải dò runtime?**: [Lý do bug không thể tìm bằng đọc code]
- **Phase nào quyết định?**: [Phase nào trong quy trình giúp tìm ra root cause]
- **Lỗ hổng cho phép bug tồn tại**: [Thiếu test/validation/contract/monitoring nào]
- **Biện pháp phòng ngừa**: [Hành động cụ thể: linter rules, tests, monitoring, alerts]
- **Bugs tương tự đã tìm thêm**: [Danh sách files + patterns đã fix]
- **Cải thiện quy trình**: [Thay đổi development process để catch sớm hơn]
- **Technical debt**: [Debt tạo/giải quyết + follow-up nếu cần]

## Phần G — Trạng Thái Cleanup
- [ ] Toàn bộ debug logging đã xóa khỏi codebase (không comment out)
- [ ] File debug.log đã xóa
- [ ] Xác nhận debug.log không chứa sensitive data trước khi xóa
- [ ] Linter passed sau cleanup — không có lỗi mới
- [ ] Không còn print statements, timing probes, hay resource counters tạm thời
- [ ] Commit message đã viết theo conventional format với investigation summary
```

## 📋 Quick Reference Checklist

Use this checklist to ensure completeness of the investigation process:

- [ ] **Phase 0**: Pre-investigation checklist completed, severity and urgency assessed, code backed up in version control, all input gathered, security and data integrity concerns noted
- [ ] **Phase 1**: Complete execution flow mapped, all files and dependencies identified, blast radius assessed, contracts documented, suspicious areas with complexity indicators noted
- [ ] **Phase 2**: Scenario matrix built with all paths including edge cases, boundary conditions, security scenarios, numerical scenarios, concurrent paths, priority ranked, mapped to code sections
- [ ] **Phase 3**: Debug logging added at all matrix points, layered approach applied, thread IDs and correlation IDs for concurrent code, sensitive data masked, linter passed, logging does not alter behavior
- [ ] **Phase 4**: Code executed, debug.log collected with fresh deletion before each run, user observations noted, for intermittent bugs both success and failure logs collected with conditions noted
- [ ] **Phase 5**: Root cause identified with specific log evidence citations, bug classified into one of ten categories, all hypotheses documented with evidence for each, divergence point pinpointed, contract violation identified
- [ ] **Phase 6**: Multiple solutions compared across correctness, risk, maintainability, and technical debt, recommended approach justified with root cause evidence, error handling gaps addressed, rollback plan documented with specific commands
- [ ] **Phase 7**: Fix verified by log evidence at all checkpoints, unit integration regression and edge case tests passed, stress tests for concurrency, precision tests for numerical, performance validated with metrics, user confirmed, ALL debug code removed, no debug instrumentation remaining, linter passed
- [ ] **Phase 8**: Conventional commit written with investigation summary, mini post-mortem completed with all seven questions, similar bugs found and fixed across codebase, preventive automated checks recommended, technical debt documented

## 🎯 Success Criteria

A bug investigation is considered successful when all of the following are met:
1. ✅ Root cause identified with specific log evidence citations proving the conclusion rather than guesswork
2. ✅ Bug mechanism fully explained from trigger through propagation to observable failure including contract violation
3. ✅ Fix verified by debug logs showing correct values at all previously failing checkpoints across multiple runs
4. ✅ Original bug cannot be reproduced after multiple verification attempts under various conditions including stress
5. ✅ Expected behavior fully restored confirmed by both log evidence and user verification
6. ✅ No regressions introduced verified by running full test suite including unit, integration, and regression tests
7. ✅ Edge cases from scenario matrix tested and passing including boundary conditions
8. ✅ Performance acceptable with no significant degradation measured and documented with specific metrics
9. ✅ ALL debug instrumentation completely removed from codebase with no traces remaining verified by linter
10. ✅ Similar bugs identified and fixed across the entire codebase to prevent pattern recurrence
11. ✅ Commit message documents both the fix and the investigation findings using conventional format
12. ✅ Post-mortem completed with preventive measures documented including automated checks
13. ✅ Technical debt assessed and documented with follow-up tasks if applicable
14. ✅ No sensitive data exposed in debug logs or investigation artifacts

## Common Pitfalls to Avoid

Guessing instead of tracing by assuming the root cause based on intuition rather than log evidence. This is the most dangerous pitfall because it leads to fixes that address symptoms rather than causes. The entire purpose of this workflow is to replace guesswork with evidence. If you catch yourself forming a conclusion without specific log lines supporting it, stop and add more logging.

Insufficient scenario coverage by building a scenario matrix that only covers obvious cases while missing edge cases, error paths, or concurrent scenarios. A bug that cannot be found by code reading alone is likely hiding in a scenario that was not considered. Always ask what scenarios are missing from the matrix and whether the bug could be in a path not yet instrumented.

Premature closure by declaring the root cause found after finding the first anomaly in the logs without verifying it is the actual root cause rather than a symptom or coincidence. Always apply the five whys technique to trace the anomaly to its fundamental cause and verify with multiple log data points.

Stale log confusion by analyzing a debug.log file that contains output from a previous run mixed with the current run. Always delete debug.log before each execution. This is marked MANDATORY for good reason.

Debug code altering behavior by inserting logging that changes execution timing, memory allocation, or error handling in ways that make the bug appear or disappear during investigation. This is called a Heisenbug. Always verify that debug code is purely observational.

Insufficient iteration depth by accepting the first fix that appears to work without verifying it through log evidence at all checkpoints. A fix that removes the visible symptom may not address the actual root cause and the bug will return under different conditions.

Skipping post-mortem by considering the investigation complete once the bug is fixed. The investigation effort is wasted if lessons are not captured. The mini post-mortem prevents the same class of bug from requiring another expensive investigation.

Leaving investigation artifacts by leaving debug logging code, debug.log files, or temporary instrumentation in the codebase after the investigation is complete. Always perform the MANDATORY cleanup and verify with linter.

## Important Rules

### Required Practices
Always gather complete input information before starting investigation to avoid wasted effort on unfocused investigation. Always verify code is backed up in version control before adding any debug instrumentation. Always read the complete related codebase and document contracts before constructing the scenario matrix. Always build the scenario matrix before implementing any logging to ensure systematic coverage of all execution paths. Always use a dedicated debug.log file for output collection rather than console output to ensure complete capture. Always use layered logging starting with Layer 1 to prevent unmanageable log files while ensuring systematic narrowing. Always delete debug.log before each re-execution to prevent stale log confusion. Always let logs guide root cause identification rather than guessing or assuming. Always apply five whys and differential diagnosis to trace anomalies to fundamental causes. Always design the fix before implementing it with at minimum two approaches compared across correctness, risk, maintainability, and technical debt. Always iterate with user feedback until explicit confirmation of fix verified by log evidence. Always run linter after adding and after removing debug code. Always clean up ALL debug instrumentation after confirmation with verification. Always document findings through post-mortem for future prevention. Always check for similar bugs elsewhere in the codebase. Always mask sensitive data in debug logs.

### Prohibited Practices
Do not start investigation without complete error context as this leads to unfocused investigation. Do not modify core logic when adding debug statements as this changes the behavior being investigated and may cause Heisenbugs. Do not leave debug logging in production code under any circumstances. Do not skip scenario analysis and jump directly to random debugging as this wastes time and misses execution paths. Do not assume root cause without log evidence as guesswork leads to wrong fixes that waste the entire investigation effort. Do not keep adding patches when a fix fails but instead revert and re-analyze with new log data. Do not skip the solution design phase and jump from root cause directly to coding as this leads to sub-optimal fixes. Do not forget to delete debug.log before re-execution as stale logs cause misdiagnosis. Do not skip post-mortem analysis as the investigation effort is wasted if lessons are not captured. Do not leave the codebase in a state with any debug instrumentation remaining. Do not log sensitive data in plain text during investigation. Do not declare root cause found without specific log evidence supporting the conclusion.

## Best Practices Summary
Start with complete information gathering from user including severity assessment and security concerns. Build comprehensive understanding of the affected logic with blast radius awareness and contract documentation. Construct scenarios systematically before adding any debug code to ensure complete coverage of all paths including edge cases, concurrent paths, security paths, and numerical boundary paths. Use structured logging with consistent format, type information, thread IDs, and layered depth to manage log volume while maintaining investigative power. Apply differential diagnosis by comparing successful and failed execution logs at every checkpoint. Apply five whys and fault tree analysis to trace anomalies to fundamental causes. Let logs guide root cause identification rather than guessing. Design the fix carefully with alternatives before changing code, evaluating correctness, risk, maintainability, and technical debt. Add error handling where the investigation revealed gaps. Iterate fix and verify with log evidence at all checkpoints until explicit user confirmation of success. Clean up completely leaving no traces of investigation in the codebase. Document findings and preventive measures through post-mortem including automated checks. Cross-reference the bug pattern across the codebase to prevent recurrence. Assess and document technical debt impact.
