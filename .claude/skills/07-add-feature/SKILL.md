---
name: 07-add-feature
description: Structured workflow for adding new features to an existing AI project in a maintainable way.
---
# Adding New Features to Existing AI Projects

## Purpose and Scope
This document provides structured guidance for adding new features to existing AI projects with emphasis on organized development, architectural respect, code quality maintenance, and seamless component integration.

## Language Requirements
All responses, code annotations, and documentation must be written in Vietnamese. Adopt the professional tone of a Senior AI Architect or Principal Engineer serving as an Expert AI Engineer and Technical Partner.

## Six-Phase Development Process

### Phase 1: Analysis and Planning
Thoroughly understand the current architecture and identify optimal integration points before any implementation.

Use codebase-retrieval to analyze current architecture, identify suitable integration points, and check for potential conflicts with existing code. Optionally employ git-commit-retrieval to find similar previously implemented features and learn established patterns and best practices from development history. Use view to examine detailed related files and understand existing interfaces and contracts.

Create detailed task breakdowns using add_tasks with each task requiring approximately fifteen to twenty minutes. Prioritize tasks in the following order: core logic, integration, user interface, testing, and documentation.

Deliverables must include an impact analysis report, integration architecture diagram, and detailed task list with time estimates.

### Phase 2: Structure Setup
Determine the appropriate location within the project structure based on the feature type.

For internal features, add to the corresponding module folder. For standalone features, create a new module or subpackage. For cross-cutting features that span multiple concerns, create files across multiple layers while ensuring proper separation of concerns. For utility features such as helpers or tools, add to the utils directory or create a dedicated subpackage.

Use save-file to create the basic file and folder structure.

Deliverables must include complete directory structure and file skeleton.

### Phase 3: Core Implementation
Implement core logic with high quality using an inside-out approach: begin with core logic, proceed to helper functions, then interface or API layer, and finally user interface.

Follow existing design patterns by using codebase-retrieval to identify patterns such as Factory, Strategy, or Observer, then apply similar patterns for consistency throughout the codebase.

Adhere strictly to code quality standards: all comments must be in Vietnamese, complete docstrings using Google style, type hints compatible with Python 3.10 or later, and comprehensive error handling.

Develop incrementally: use str-replace-editor to implement each small function, immediately test after each function using launch-process, and verify passing tests before continuing. Never batch multiple logic changes before testing.

Deliverables must include complete and tested core logic with unit test coverage exceeding ninety percent.

### Mandatory Test-First Rule
Before writing implementation code, establish the acceptance artifact:
- If the feature has deterministic behavior: write failing unit tests or integration tests first, then implement until they pass
- If formal tests are not feasible (e.g., generative AI output): create at minimum one of:
  - A reproducible manual validation script with expected outputs documented
  - An offline evaluation case with input/expected/actual columns
- For AI features that affect model quality: define a baseline eval set before implementation begins

This rule applies to all features. The test/eval artifact is the definition of "done" — not the code itself.

### AI Feature Eval Gate
For features that touch model behavior, prompts, retrieval, or generation quality:
- Capture baseline metrics before implementation: quality score, latency, cost, error rate
- After implementation, run the same eval and compare against baseline
- Accept the feature only if:
  - Quality does not drop below the defined threshold
  - Latency and cost impact are within acceptable range
  - Fallback behavior is defined and tested
- If baseline is not met: do not declare done — iterate or revert

---

### Phase 4: Integration
Connect the new feature with the existing system comprehensively.

Integrate the data layer by connecting data loaders and processors with the new feature and validating data flow and compatibility. Integrate the model layer by registering the model in the registry if applicable and updating model orchestration logic.

For user interface layer integration, approach varies by project type. For computer vision projects using PyQt5, create new QWidget or extend existing widgets, integrate with QThread for real-time processing, and update main window to display the feature. For web projects using Gradio or Streamlit, add new tabs or sections and update callback handlers. For API projects using FastAPI, create new routes in the appropriate directory, update API schemas, and regenerate OpenAPI documentation.

Integrate configuration by adding config parameters to the configuration YAML file and updating the config loader to parse new parameters. Integrate logging by adding appropriate log statements with proper levels for initialization, debug information, and error handling.

Use launch-process to run comprehensive integration tests.

Deliverables must include fully integrated feature with integration test coverage exceeding eighty-five percent.

### Phase 5: Optimization and Validation
Ensure performance meets targets and quality standards are maintained.

Profile the application using cProfile to find bottlenecks. Apply optimization strategies including caching with LRU cache for expensive operations, batching to group operations and reduce overhead, asynchronous programming using asyncio or threading for IO-bound tasks, and GPU offloading for compute-intensive tasks.

Manage memory carefully by profiling memory usage with memory profiler, implementing lazy loading when needed, and properly cleaning up resources using context managers.

Validate against functional requirements ensuring the feature works correctly per specification and edge cases are handled properly. Validate against non-functional requirements ensuring performance targets are met for metrics such as frames per second, latency, or throughput, resource usage remains within limits for CPU, RAM, and GPU, and stability is demonstrated with no crashes after one thousand or more operations.

Ensure code quality with Pylint score exceeding nine point zero and no critical issues from static analysis tools. Verify test coverage with unit tests exceeding ninety percent, integration tests exceeding eighty-five percent, and end-to-end tests covering key workflows.

Deliverables must include performance benchmark report, optimization summary, and validation test results.

### Feature Acceptance Verification
Before declaring the feature complete, verify all acceptance criteria:
- [ ] Feature works correctly per specification
- [ ] All tests from Mandatory Test-First Rule pass
- [ ] Old behavior not broken — regression tests pass
- [ ] Logs and metrics are within acceptable range
- [ ] For AI features: AI quality baseline not degraded beyond threshold
- [ ] Fallback path exists and is tested
- [ ] No hardcoded values — all config externalized

Do not proceed to Phase 6 until all items above are checked.

### Phase 6: Documentation and Finalization
Complete documentation and prepare the feature for merge.

Update README file sections including key features with a brief description of the new feature, usage examples demonstrating how to use the feature with command examples, and performance metrics in a comparison table. Ensure inline documentation is complete with docstrings for all public functions and classes, comments explaining complex logic, and complete type hints.

Update API documentation if applicable by updating OpenAPI or Swagger specifications and adding examples for new endpoints. Create tutorials or guides when needed as markdown files with detailed usage guides and screenshots or animated images illustrating user interface features.

Complete finalization tasks including updating requirements file with new dependencies, updating Dockerfile if changes affect dependencies or setup, running the full test suite, conducting code review to ensure consistent code style with no debug code or print statements, no hardcoded values with all configuration externalized, and proper error handling throughout.

Follow git workflow by creating a feature branch, committing changes with descriptive messages, pushing to remote repository, and creating a pull request with detailed description.

Deliverables must include updated README, complete inline documentation, updated API documentation if applicable, tutorial or guide if needed, and code ready for review and merge.

## Code Quality Requirements

### Mandatory Standards
Code must be Python 3.10 or later and fully compliant with PEP 8. All code comments must be in Vietnamese. Test coverage must exceed ninety percent. Complete type hints are required. Comprehensive error handling is mandatory.

### Configuration Rules
All parameters must be loaded from YAML files in the resources configs directory. Hardcoded parameters are absolutely prohibited. New parameters must be added to the corresponding YAML file. Parameters must be loaded at runtime from YAML configuration.

## Expected Final Results
After completing all six phases, the new feature must achieve the following outcomes: properly integrated into existing architecture, clear structure adhering to separation of concerns, high code quality with Vietnamese comments and test coverage exceeding ninety percent, performance meeting targets with thorough validation, complete documentation enabling easy maintenance and extension, and production-ready status suitable for deployment or merge.

## Critical Reminders

### Practices to Avoid
Do not break existing functionality and run regression tests after each major change. Maintain backward compatibility and provide deprecation warnings when changing interfaces. Eliminate all hardcoded values and load all configuration from YAML files.

### Practices to Embrace
Implement proper security by validating inputs, sanitizing outputs, and handling sensitive data appropriately. Design for scalability with future expansion in mind. Prioritize maintainability ensuring code is easy to read, understand, and modify.

## Best Practices Summary
Test continuously after each small function rather than batching. Follow existing patterns and adhere to established design patterns. Document as you code rather than deferring documentation. Externalize everything to configuration by placing all parameters in YAML files. Integrate incrementally layer by layer and test each step before proceeding. **Test first — write the acceptance artifact before writing implementation code.** Never declare a feature done without running the acceptance verification checklist.
