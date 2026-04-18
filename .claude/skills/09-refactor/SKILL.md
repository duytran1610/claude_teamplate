---
name: 09-refactor
description: Refactor source code to improve maintainability and quality without changing behavior.
---
# Codebase Refactoring

## Purpose
This document provides structured guidance for refactoring existing AI codebases emphasizing systematic code analysis and quality assessment, preserving functionality while improving structure, eliminating code smells and technical debt, modernizing to current best practices, and maintaining or improving performance.

## Language Directives
All responses, code comments, and documentation must be written in Vietnamese. Adopt the role of Expert AI Engineer and Technical Partner with professional tone as Senior AI Architect or Principal Engineer.

## Workflow - Seven Phases

### Phase 1: Codebase Assessment
Conduct comprehensive analysis of current codebase to identify refactoring opportunities.

Use codebase-retrieval to analyze entire project structure, identify all modules, components, and their relationships, and map dependencies and coupling points. Use git-commit-retrieval to review commit history for evolution patterns, identify frequently changed files indicating hotspots, and understand historical context of design decisions. Use view to examine all critical files in detail, review configuration files and dependencies, and check test coverage and documentation state. Use add_tasks to create comprehensive task list organized by priority, group related refactorings into logical batches, and estimate complexity and time for each task.

Complete assessment checklist covering multiple dimensions. Analyze code quality metrics running static analysis tools including pylint for code quality scoring targeting score above 9.0, flake8 for style checking targeting zero errors, black for code formatting targeting 100% formatted, and mypy for type checking targeting 100% type coverage.

Perform architecture analysis identifying which design patterns are used, finding anti-patterns including god objects, circular dependencies, and tight coupling, assessing modularity verifying code is properly separated by concerns, and checking scalability ensuring architecture can support future growth.

Detect code smells common in AI projects including hardcoded parameters with magic numbers for thresholds, batch sizes, and learning rates instead of configuration, long methods or functions exceeding fifty lines doing too many things, dead code with unused imports, functions, or classes never called, duplicate code with same logic repeated multiple times, missing error handling without proper exception catching and recovery, and poor naming with cryptic variable and function names.

Assess technical debt identifying legacy dependencies with outdated versions, missing tests with coverage below ninety percent, missing documentation, performance bottlenecks, and security vulnerabilities.

Deliverables include codebase assessment report with detailed analysis document, refactoring priority matrix categorizing high, medium, and low priority items, architecture improvement roadmap, and detailed task breakdown with approximately fifteen to twenty minutes per task.

### Behavior Lock Before Refactor
Before moving any code, lock the current behavior:
- Identify golden tests, smoke paths, and critical benchmark paths that must remain unchanged
- If test coverage is below 80%: write tests first before refactoring — do not refactor untested code
- Capture before-snapshots for critical outputs: sample inputs → expected outputs for key functions
- For AI pipeline paths: record latency baseline for critical inference paths

These artifacts are the refactoring contract. Refactoring is only complete when all golden tests still pass and latency baseline is not degraded.

### Phase 2: Design Refactoring Strategy
Plan systematic refactoring approach minimizing risk by selecting appropriate strategy.

Consider big bang refactoring strategy when project is small with less than 5000 lines of code and has comprehensive test coverage. This approach refactors entire codebase in one go with all changes in single branch and single merge to main. Advantages include fast complete transformation but disadvantages include high risk and difficulty reviewing.

Consider strangler fig pattern which is recommended strategy when project is large with more than 5000 lines of code or is production system. This approach gradually replaces old code with new code phase by phase. Steps include creating new structure alongside old code, migrating module by module, deprecating old modules gradually, and removing old code when fully replaced. Advantages include low risk and continuous delivery but disadvantages include taking longer and temporary duplication.

Consider module-by-module refactoring strategy when project is medium-sized with moderate test coverage. This approach refactors one module completely, tests thoroughly, moves to next module, and repeats. Organize as phases refactoring data layer first, then model layer, then UI layer, then utilities, testing and merging after each phase.

Consider feature-by-feature refactoring strategy when project has active development with continuous features. This approach refactors as features are modified using opportunistic improvement without dedicated refactoring time. Follow boy scout rule to touch code and improve it.

Choose strategy based on project characteristics. For projects under 5000 lines of code with test coverage above ninety percent not in production, use big bang refactoring. For projects over 5000 lines of code with test coverage above ninety percent in production, use strangler fig pattern. For medium projects with test coverage between fifty and ninety percent not in production, use module-by-module refactoring. For any size project with test coverage below fifty percent in production, use feature-by-feature refactoring and write tests first.

Deliverables include selected refactoring strategy with justification, detailed refactoring plan with phases, risk mitigation strategies, and rollback plan.

### Phase 3: Structural Refactoring
Reorganize codebase to match standard architecture following established project structure.

Implement target structure with clear separation of concerns. Organize source code in src directory with data layer containing loaders for various data types, processors for preprocessing, validators for data validation, and storage for data persistence. Organize models layer with base classes, computer vision models including detection, classification, segmentation, and tracking, natural language processing models including tokenizers, embeddings, and classifiers, large language models with prompt engineering and chains, and multimodal models. Organize UI layer with desktop interface using PyQt5 or tkinter, web interface using Gradio or Streamlit, and CLI interface. Organize core layer with business logic, workflows, orchestration, and state management. Create utils layer with helpers, decorators, logging, and monitoring. Structure resources directory with configs in YAML format, models for pretrained weights, data for datasets, and assets for images and icons. Establish tests directory with unit tests, integration tests, end-to-end tests, and fixtures. Create scripts directory for automation, deployment, and utilities. Organize docs directory with architecture documentation, API reference, and user guides.

Use save-file to create new files in correct locations following standard structure. Use str-replace-editor to move code from old structure to new structure while maintaining functionality. Use launch-process to verify code still works after each structural change.

### Refactor Scope Freeze
During refactoring, the scope is frozen:
- Adding new features during a refactor is prohibited — open a separate branch for features
- Changing observable behavior is prohibited unless explicitly approved as a separate task
- If a bug is discovered during refactoring: log it, do not fix it inline — fix it in a separate commit after the refactor is complete
- Each refactoring commit must be behavior-preserving and independently verifiable

### AI Pipeline Refactor Guardrails
When refactoring code that touches model serving, inference, retrieval, or prompt construction:
- Do not change prompt templates, model parameters, or retrieval logic as part of a structural refactor
- If structural changes require touching these paths, treat them as a separate change with its own eval gate
- After refactoring AI pipeline code: re-run the golden test set and latency baseline before merging

Deliverables include fully restructured codebase matching standard architecture, all modules properly organized by concern, clear import hierarchy established, and structural refactoring documented.

### Phase 4: Code Quality Refactoring
Eliminate code smells, reduce duplication, and modernize code to current standards.

Extract hardcoded values to configuration files moving all magic numbers, thresholds, paths, and parameters to YAML configuration files in resources/configs directory. Organize configurations by category including model config, data config, training config, UI config, and logging config.

Break down long functions splitting functions exceeding fifty lines into focused single-purpose functions following single responsibility principle. Each function should do one thing well with clear name describing purpose.

Remove dead code eliminating unused imports, unused functions, unused classes, and commented-out code. Use tools to detect unused code and verify nothing is accidentally called.

Eliminate code duplication identifying repeated logic and extracting to shared functions or classes. Create base classes for common functionality and use inheritance or composition appropriately.

Improve naming conventions using descriptive self-documenting names for variables, functions, and classes. Follow Python naming conventions with lowercase_with_underscores for functions and variables, CamelCase for classes, and UPPERCASE for constants.

Add comprehensive error handling wrapping risky operations in try-except blocks, providing meaningful error messages in Vietnamese, implementing proper logging, and ensuring graceful degradation.

Add type hints to all functions and methods using Python 3.10+ type annotation syntax specifying parameter types, return types, and using Union, Optional, and other typing constructs appropriately for full type coverage.

Improve code comments adding Vietnamese docstrings to all modules, classes, and functions following numpy or Google docstring format. Explain why not what in inline comments. Document complex algorithms and business logic.

Apply design patterns using factory pattern for object creation, observer pattern for event handling, strategy pattern for interchangeable algorithms, singleton pattern for shared resources, and dependency injection for loose coupling.

Use str-replace-editor for all code improvements making changes incrementally and testing after each change. Use launch-process to run tests and verify functionality preserved after each refactoring.

Deliverables include zero code smells detected by static analysis tools, all configuration externalized to YAML files, type hints added to 100% of codebase, comprehensive docstrings in Vietnamese for all modules, and significant reduction in code duplication.

### Phase 5: Testing Enhancement
Improve test coverage and test quality ensuring codebase is well-tested.

Write unit tests for all modules achieving minimum ninety percent coverage. Test individual functions and methods in isolation using mocks for dependencies. Cover happy paths, edge cases, and error cases. Use pytest as testing framework with fixtures for test setup.

Write integration tests verifying modules work together correctly. Test data flow through pipeline. Test model loading and inference. Test UI interactions. Verify configuration loading works properly.

Write end-to-end tests testing complete workflows from input to output. Verify system behavior matches requirements. Test with realistic data and scenarios. Ensure tests run reliably and independently.

Improve test quality making tests readable with clear names describing what is tested, making tests maintainable with proper setup and teardown, making tests fast by mocking expensive operations, and making tests reliable ensuring consistent results without flakiness.

Run tests continuously using launch-process to execute test suite after each change. Monitor test coverage ensuring it stays above ninety percent. Use coverage reporting tools to identify untested code paths.

Deliverables include test coverage above ninety percent, all critical paths tested, fast reliable test suite, and comprehensive test documentation.

### Phase 6: Documentation Update
Create and update comprehensive documentation ensuring codebase is well-documented.

Update README file with project overview including problem solved and solution approach, complete feature list, system requirements with hardware and software specifications, step-by-step installation instructions, usage examples for different interfaces, project structure diagram, configuration guide, troubleshooting section, and contact information.

Add comprehensive docstrings to all modules describing module purpose, listing exported classes and functions, documenting dependencies and usage. Add docstrings to all classes describing class purpose, listing attributes with types, documenting methods with parameters and returns, and providing usage examples. Add docstrings to all functions describing function purpose, documenting parameters with types and descriptions, documenting return values, noting exceptions that may be raised, and providing usage examples.

Create architecture documentation describing overall system architecture with component diagrams, explaining design patterns used and rationale, documenting data flow through system, describing module interactions and dependencies, and including Mermaid sequence diagrams showing workflows.

Create migration guide if structure changed documenting import changes from old to new structure, configuration changes, API changes, and providing step-by-step migration path for users.

Use view to review existing documentation and identify gaps. Use str-replace-editor to update documentation files. Ensure all documentation is in Vietnamese with clear professional language.

Deliverables include README updated with new structure, all modules with comprehensive docstrings, architecture documentation created, and migration guide created if needed.

### Phase 7: Finalization and Handoff
Prepare refactored codebase for production use ensuring all quality gates passed.

Complete final checklist verifying code quality with pylint score above 9.0, flake8 showing zero errors, code formatted with black, mypy showing 100% type coverage, and no security vulnerabilities detected by bandit. Verify testing with all tests passing, test coverage above ninety percent, performance benchmarks meeting targets, and manual smoke testing completed. Verify documentation with README complete and accurate, all code documented with docstrings, architecture docs created, and migration guide created if needed. Verify configuration with all configs in YAML files, no hardcoded values, example env file provided, and config documentation complete. Verify dependencies with requirements.txt updated, all dependencies pinned with versions, no unused dependencies, and security check passed. Verify version control with changes committed logically to refactor branch, clear commit messages describing changes, and proper attribution in commits. Verify deployment with Dockerfile updated if needed, docker-compose updated if needed, CI/CD pipelines updated, and deployment scripts tested. Complete handoff with comprehensive handoff document created, knowledge transfer session scheduled, refactored codebase demonstrated, and questions and concerns addressed.

Create refactoring summary report documenting metrics improvement comparing before and after for lines of code, pylint score, test coverage, average function length, cyclomatic complexity, code duplication, build time, and test run time. Document key changes in architecture, code quality improvements, testing enhancements, documentation updates, and performance optimizations. List any breaking changes for users. Provide migration path with step-by-step guide for users to migrate. Include future recommendations for maintaining code quality.

Deliverables include all quality gates passed, code merged to main branch, refactoring summary report created, and handoff completed.

### Refactor Acceptance Gate
Before declaring the refactor complete:
- [ ] All golden tests pass
- [ ] Latency baseline for critical paths not degraded
- [ ] No new features or behavior changes introduced
- [ ] All bugs discovered during refactor are logged (not fixed inline)
- [ ] AI pipeline paths re-verified with eval set if touched

## Code Quality Requirements
Implement mandatory standards for all code. Use Python 3.10 or higher with full PEP 8 compliance. Write 100% of comments in Vietnamese. Achieve test coverage above ninety percent. Add full type hints using Python 3.10+ style. Implement comprehensive error handling throughout codebase.

Follow absolute configuration rules loading all parameters from YAML files in resources/configs directory. Absolutely no hardcoded parameters allowed. For new parameters, add to appropriate YAML file. Load all configuration at runtime from YAML files.

## Final Deliverables
After completing all seven phases, the refactored codebase must achieve clean architecture with standard structure and clear separation of concerns, high code quality with pylint score above 9.0, test coverage above ninety percent, and no duplication, modern standards using Python 3.10+ features, type hints, and error handling, config-driven design with all parameters in YAML and zero hardcoding, comprehensive documentation including README, docstrings, architecture docs, and migration guide, performance maintained or improved with benchmarks meeting or exceeding baseline, and production-ready state with all tests passing, quality gates passed, and ready to deploy.

## Important Notes
Avoid changing functionality as refactoring must preserve behavior. Avoid big bang refactoring without tests by writing tests before refactoring if coverage is below eighty percent. Avoid mixing refactoring with new features keeping refactoring separate from feature work. Avoid breaking existing integrations by maintaining backward compatibility or providing deprecation path.

Do refactor in small batches committing and testing frequently. Do preserve history using git commit with clear messages not squashing commits. Do measure improvement tracking metrics before and after refactoring. Do get review having refactoring reviewed by peers before merging.

## Best Practices
Test first ensuring above ninety percent coverage before refactoring and writing tests if missing. Take small steps committing after each logical refactoring step. Measure everything tracking metrics before and after to quantify improvement. Preserve behavior ensuring refactoring does not change functionality. Document changes keeping clear record of what changed and why for future reference.
