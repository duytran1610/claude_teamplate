---
name: 21-code-explanation
description: Explain code structure, logic, and architecture in detail. Covers flow analysis, dependencies, and design patterns.
---

# Code Logic and Architecture Explanation Guide

## Prompt Purpose
This document enables comprehensive analysis and explanation of code logic, project architecture, workflows, pipelines, and important modules. The analysis encompasses detailed code logic explanation, overall architecture summarization, main workflow description, Mermaid diagram creation illustrating architecture and workflows, detailed module analysis, important file analysis, design pattern identification, problem and solution description, bottleneck analysis with optimization solutions, data processing pipeline analysis, module workflow explanation, and critical file detailed analysis.

## Analysis Report Structure
When analyzing code, follow a structured approach organized into ten major sections covering all aspects from project overview to testing strategy.

### Project Overview Section
Begin with basic information including project name, purpose with brief description, technology stack listing main technologies, primary programming language, and project type classification. Describe three to five main problems the project solves with detailed explanations. Describe how the project addresses these problems through its proposed solution approach.

### Overall Architecture Section
Present overall architecture diagram using Mermaid graph showing major layers and components including user interface layer, business logic layer, data layer, and external services with connections between them. Use subgraphs to group related components and show clear data flow.

Describe main components in detail. For user interface layer, explain its purpose, technology used, and main functions it provides. For business logic layer, explain its role and list main modules with descriptions. For data layer, explain its purpose and describe components including models, data processing, and storage. For external services, list APIs used, database type and purpose, and third-party services integrated.

### Overall Workflow Section
Present overall sequence diagram using Mermaid showing interaction between user, UI layer, controller, business logic, AI model, data layer, and database. Number steps sequentially to show flow of operations.

Provide detailed step-by-step description. Describe user input stage explaining how user performs actions, how UI validates input and sends requests to controller, and detail validation rules applied. Describe request processing stage explaining how controller receives and routes requests, how business logic checks conditions and processes business rules, and detail business rules enforced. Describe data processing stage explaining how data layer preprocesses data, detail preprocessing steps, and describe input preparation for AI model. Describe AI model inference stage explaining how model performs inference or prediction, detail model architecture and logic, and describe post-processing of results. Describe response handling stage explaining how results are saved to database if needed, how results return to UI, how UI updates and displays to user, and detail result display approach.

### Data Processing Pipeline Section
Present data pipeline diagram using Mermaid graph showing stages including input stage with raw input and validation, preprocessing stage with cleaning, transformation, and normalization, processing stage with feature extraction, augmentation, and encoding, model stage with AI model and prediction, and output stage with post-processing, formatting, and final output.

Detail each stage comprehensively. For input stage, describe raw input format and source, explain validation rules and criteria, and describe error handling for invalid input. For preprocessing stage, describe cleaning operations and rationale, explain transformation steps applied, and detail normalization techniques used. For processing stage, describe feature extraction methods, explain augmentation strategies if applicable, and detail encoding approaches. For model stage, describe model architecture and purpose, explain prediction process, and detail confidence scoring or uncertainty estimation. For output stage, describe post-processing operations, explain output formatting, and detail final output structure and meaning.

### Module Analysis Section
For each important module, create dedicated analysis. Present module workflow diagram using Mermaid showing internal flow of operations. Describe module purpose and responsibilities clearly. List main classes with purpose, key methods, and design rationale for each. List main functions with signature, purpose, logic explanation, and usage examples. Describe dependencies listing required modules, external libraries, and configuration requirements. Explain interactions with other modules. List configuration parameters with names, purposes, default values, and valid ranges.

### File Analysis Section
For each important file, provide comprehensive breakdown. Present file workflow diagram using Mermaid illustrating execution flow. Describe file purpose and role in project. Break down each function providing signature, purpose, algorithm or logic explanation, parameters with types and meanings, return values with types and meanings, error handling approach, and complexity analysis. Describe error handling strategy covering exception types handled, recovery mechanisms, and error propagation approach. Discuss performance considerations including time complexity, space complexity, optimization opportunities, and bottlenecks if present.

### Design Patterns Section
List all design patterns applied in the project. For each pattern, provide pattern name, implementation location pointing to specific files and classes, purpose explaining problem it solves, benefits describing advantages gained, and example illustrating usage in the project with explanation.

### Problems and Solutions Section
Describe key technical challenges faced and solutions implemented. For each challenge, explain the problem in detail, describe approaches considered with pros and cons, identify chosen solution with justification, and detail implementation approach with key considerations.

### Threading and Concurrency Section
If applicable, analyze threading strategy. Describe threading model used explaining approach and rationale. Detail synchronization mechanisms including locks, semaphores, or other primitives used. Explain data sharing approach and safety measures. Identify potential race conditions and mitigation strategies. Describe thread lifecycle management.

### Performance and Optimization Section
Analyze performance characteristics and optimizations. Identify bottlenecks providing location in code, detailed description, performance impact, and metrics before optimization including latency, memory usage, and CPU or GPU utilization. Describe optimization solutions providing method name, implementation details comparing before and after approaches with explanation, and metrics after optimization showing improvements. List best practices applied including caching, batch processing, lazy loading, and asynchronous processing with descriptions.

### Testing Strategy Section
Describe testing approach. Explain unit test strategy covering scope and coverage goals. Explain integration test strategy covering approach and critical paths. Report test coverage including overall percentage and critical paths percentage.

## Prompt Usage Guide
Use this prompt in several scenarios. For onboarding new developers, it helps quickly understand codebase, grasp overall architecture, and identify important modules. For code review, it enables architecture review, design pattern review, and performance review. For documentation creation, it supports technical documentation generation, architecture document creation, and flow diagram creation. For refactoring, it provides analysis before refactoring, dependency understanding, and change impact assessment. For bug investigation, it enables flow tracing to find bugs, logic understanding for debugging, and root cause analysis.

Sample commands demonstrate usage patterns. Request detailed project analysis according to this prompt structure covering architecture summary with Mermaid diagrams, main workflow description, data processing pipeline analysis, detailed module explanations for specified modules, detailed file analysis for specified files, design pattern enumeration, and problem and approach descriptions. Request detailed module analysis covering purpose and functions, workflow with Mermaid diagram, main classes and functions with logic explanations, dependencies and interactions, and configuration parameters. Request detailed file explanation covering file purpose, workflow with diagram, function-by-function breakdown with explanations, error handling strategy, and performance considerations.

## Analysis Checklist
When analyzing code, ensure completeness across multiple dimensions.

For Mermaid diagrams, include overall architecture diagram using graph TB or LR format, overall workflow diagram using graph TD format, data pipeline diagram using graph LR format, module workflow diagrams using graph TD format, and important file workflow diagrams using graph TD format. Position all diagrams at the top of each section with descriptions below.

For detailed descriptions, explain purpose of each component, explain why not just what, explain logic of important functions and classes, explain design decisions made, and explain trade-offs accepted.

For code examples when included, ensure examples have explanatory comments, examples are realistic not oversimplified, important parts are highlighted, and context around code is explained.

For dependencies and interactions, list dependencies of each module, explain how modules interact, highlight critical paths, and describe data flow between components.

For performance and optimization, describe bottlenecks if present, explain optimization strategies applied, and provide metrics before and after optimization.

For error handling, describe error handling strategy, list error cases covered, and explain recovery approaches from errors.

## Output Template
Structure the analysis report with title indicating detailed project analysis with project name. Include header metadata showing analyzer as Augment Code Agent, analysis date, and project version. Present content following the structure described above organized into all required sections. Conclude with summary section listing project strengths with three key strengths, areas for improvement with three improvement opportunities, and recommendations with three specific recommendations. Include author attribution with name, email, and GitHub profile link.

## Important Notes

### Mermaid Diagram Guidelines
Diagrams must appear at the top of each section as mandatory requirement. Position detailed descriptions below diagrams. Ensure diagrams are clear and not overly complex. Use subgraph to group related components. Consider using colors or styles to highlight important elements when helpful.

### Description Guidelines
Explain why design choices were made not just what they are. Provide full context for understanding. Use specific concrete examples to illustrate concepts. Highlight critical parts requiring special attention. Explain trade-offs involved in decisions made.

### Code Example Guidelines
When examples are needed, use Vietnamese comments with clear explanations. Keep examples focused on important parts without excessive length. Ensure realistic code that does not oversimplify actual implementation. Highlight design patterns demonstrated in examples.

### Structure Guidelines
Follow the defined structure consistently throughout the analysis. Maintain consistent formatting across all sections. Use clear hierarchical headings to organize content. Ensure logical flow progressing from high-level overview to low-level implementation details.
