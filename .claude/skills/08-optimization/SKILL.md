---
name: 08-optimization
description: Performance and resource optimization guide for AI/ML systems. Profiling, bottleneck analysis, and validation.
---
# Performance Optimization Guide

## Purpose
This document guides comprehensive optimization of AI project performance focusing on increasing processing speed, reducing memory usage, improving frames per second for computer vision projects, reducing latency, optimizing throughput, and ensuring stability in production environments.

## Correctness Before Speed
Optimization must never compromise correctness. Before starting any optimization work:
- Lock baseline metrics: latency, throughput, quality score, cost, error rate
- Capture a correctness snapshot: a set of inputs with known-correct outputs that must remain unchanged after optimization
- Define rollback criteria upfront:
  - Performance gain must be measurable and significant (not marginal 1-2%)
  - Quality/accuracy must not drop beyond the defined threshold
  - Output semantics must not shift in ways that affect downstream behavior

After each optimization step, verify against the correctness snapshot before proceeding to the next step. If correctness is violated, revert immediately — do not attempt to patch on top.

## Language Requirements
All responses, annotations, and documentation must be written in Vietnamese. Adopt the role of Senior AI Architect or Principal Engineer with professional, confident tone focused on technical solutions.

## Optimization Process - Five Phases

### Phase 1: Profiling and Bottleneck Analysis
Accurately identify areas requiring optimization through systematic profiling and analysis.

Perform CPU profiling using cProfile to generate profile data and visualize with snakeviz to identify functions consuming excessive CPU time. Perform memory profiling using memory profiler to track memory usage over time and identify memory leaks or excessive allocations. Use mprof to run profiling and generate plots showing memory consumption patterns. Perform GPU profiling by monitoring GPU utilization in real-time using nvidia-smi and using framework-specific profilers like PyTorch profiler to analyze GPU kernel performance.

Conduct line-by-line profiling by adding profile decorator to expensive functions and running with kernprof to identify specific lines consuming most resources.

Complete analysis checklist identifying top ten bottlenecks consuming more than ten percent of runtime, memory leaks indicated by continuously increasing RAM usage, GPU utilization below seventy percent indicating suboptimal usage, input-output bottlenecks in disk or network operations, and thread blocking issues preventing concurrent execution.

Deliverables must include profiling report with flame graphs visualizing call stacks and time distribution, performance baseline metrics establishing current state, and prioritized optimization roadmap ranking improvements by impact and effort.

### Phase 2: Model Optimization
Reduce computational requirements and memory footprint of AI models while maintaining acceptable accuracy.

Apply quantization to reduce precision of model weights and activations. Dynamic quantization is easiest to implement and provides two to three times speedup with less than one percent accuracy drop. Static quantization requires calibration with representative data and provides two to four times speedup with less than two percent accuracy drop.

Apply pruning to remove less important weights from the model. Unstructured pruning removes individual weights based on magnitude, typically reducing parameters by thirty percent and providing one point five to two times speedup.

Apply model compilation to optimize execution. TorchScript JIT compilation through scripting or tracing provides ten to thirty percent speedup. ONNX Runtime export and execution provides twenty to fifty percent speedup. TensorRT compilation for NVIDIA GPUs provides two to five times speedup.

Apply mixed precision training and inference using automatic mixed precision to automatically convert operations to float16 where safe, providing two to three times speedup and fifty percent VRAM reduction.

Deliverables must include optimized models at multiple precision levels, speed versus accuracy trade-off report quantifying performance gains and accuracy impact, and deployment recommendations for different hardware configurations.

### Phase 3: Code-Level Optimization
Optimize implementation code for maximum efficiency without model changes.

Apply vectorization by replacing Python loops with NumPy vectorized operations providing ten to one hundred times speedup. Use broadcasting and array operations instead of explicit iteration.

Apply caching using functools lru_cache decorator to memoize expensive pure functions that are called repeatedly with the same arguments, providing significant speedup when cache hit rate is high.

Use efficient data structures by replacing linear search operations with constant time lookups. Replace list membership tests with set lookups reducing complexity from linear to constant time. Replace linear search with dictionary lookups for keyed access.

Apply parallel processing using ThreadPoolExecutor for IO-bound operations and ProcessPoolExecutor or multiprocessing Pool for CPU-bound operations to utilize multiple cores effectively.

Optimize memory usage by using in-place operations instead of creating copies, implementing lazy loading with generators to process data incrementally without loading entire datasets into memory, and explicitly deleting large objects followed by garbage collection when memory is constrained.

Optimize GPU operations by pinning memory in data loaders for faster host-to-device transfers, disabling gradient computation during inference with no_grad context, and setting models to eval mode to disable dropout and batch normalization training behavior.

Deliverables must include optimized codebase with comprehensive Vietnamese comments explaining optimizations, benchmark results quantifying improvements, and refactoring documentation describing changes and rationale.

### Phase 4: Threading and UI Optimization
Ensure smooth user interface and responsive controls for interactive applications.

Implement separate inference thread to move heavy computation off the main UI thread preventing interface freezing. Use PyQt QThread to create worker thread handling model inference. Connect thread to main window using signal-slot mechanism ensuring thread-safe UI updates. Implement proper thread lifecycle with safe stopping mechanism.

Implement frame buffer and queue to manage incoming frames smoothly. Create buffer that drops oldest frames when processing cannot keep pace maintaining responsiveness over completeness. Use Queue with maximum size and thread locks for thread-safe access.

Implement batch processing to process multiple frames simultaneously improving GPU utilization and throughput. Accumulate frames into batches and process entire batch in single model forward pass providing significant speedup over individual frame processing.

Implement frame skipping to maintain target frames per second by intelligently skipping frames when processing falls behind. Track time between processing and skip frames as needed to maintain responsiveness and target frame rate.

Deliverables must include smooth UI without freezing during heavy processing, stable frames per second meeting target performance, and responsive controls maintaining user interaction quality.

### Phase 5: Validation and Finalization
Verify optimization meets performance targets without introducing regressions or stability issues.

Perform comprehensive testing including performance tests running system for extended duration to measure sustained performance, stress tests executing many iterations to verify stability under load, memory leak tests running for hours to detect memory accumulation, and multi-threading stability tests verifying thread safety and absence of race conditions.

Conduct benchmark comparison using performance monitoring to track CPU utilization, RAM usage, GPU utilization, and VRAM usage throughout execution. Record metrics at regular intervals and generate summary statistics comparing average and peak usage before and after optimization.

Complete validation checklist verifying performance targets achieved with frames per second meeting or exceeding target, latency at or below target, and memory usage within acceptable limits. Verify stability with no crashes after thousands of operations, no memory leaks with stable RAM usage, and no UI freezing. Verify accuracy maintained with accuracy drop less than two percent and edge cases handled correctly. Verify code quality with complete Vietnamese comments, no debug code remaining, and test coverage exceeding ninety percent.

Update documentation with comprehensive optimization summary listing all model optimizations applied including quantization with speedup and accuracy impact, compilation with performance gains, and mixed precision results. List code optimizations including vectorization improvements, caching speedup for repeated operations, and parallel processing configuration. List threading optimizations including inference thread separation, frame buffer implementation, and batch processing configuration. Present results table comparing metrics before and after optimization including frames per second, latency, RAM usage, and VRAM usage with improvement percentages.

Deliverables must include fully optimized codebase ready for deployment, performance validation report with comprehensive metrics, before and after comparison demonstrating improvements, updated README documentation, and deployment-ready package with all dependencies and configurations.

### Optimization Rollback Criteria
An optimization must be rolled back if any of the following occur:
- Accuracy or quality drops beyond the pre-defined threshold (e.g., >2% accuracy loss)
- Output semantics shift in ways that affect downstream consumers
- Stability degrades: crashes, memory leaks, or race conditions introduced
- Performance gain is marginal (<5% improvement) but code complexity increased significantly

### LLM/RAG Optimization Acceptance Contract
For LLM, RAG, or agent-based applications, optimization is only accepted when:
- Token usage benchmarked before and after — reduction must not degrade response quality
- Prompt latency benchmarked — improvement must be measurable (p50, p95, p99)
- Hallucination/error rate benchmarked — must not increase beyond baseline
- If RAG is involved: retrieval precision/recall benchmarked — must not degrade
- Cost impact calculated — cost reduction must not come at the expense of quality beyond threshold
- Fallback behavior verified — optimized path must have the same fallback guarantees as original

## Expected Results
After completing all five phases, the project must achieve the following outcomes. Performance must achieve or exceed all targets for frames per second, latency, and throughput. Stability must demonstrate reliable operation exceeding one hour without crashes or memory leaks. Smoothness must provide responsive UI without lag or freezing. Efficiency must optimize resource usage across CPU, RAM, GPU, and VRAM. Accuracy must be maintained with degradation less than two percent. Production readiness must be achieved with system ready for deployment.

## Important Notes

### Best Practices
Test after each optimization to ensure functionality remains intact and no regressions are introduced. Profile before optimizing to identify actual bottlenecks rather than optimizing blindly based on assumptions. Document all changes noting reasons for each optimization and its measured impact. Keep accuracy in check by benchmarking regularly throughout optimization process. Monitor production performance by setting up logging and monitoring after deployment to detect issues early.

### Common Pitfalls
Avoid premature optimization by profiling first to identify real bottlenecks before spending effort on optimization. Avoid over-optimization that complicates code significantly for marginal one to two percent gains. Avoid breaking changes by thoroughly testing functionality after each optimization. Avoid excessive accuracy loss by carefully monitoring and rejecting optimizations that degrade accuracy beyond acceptable thresholds.
