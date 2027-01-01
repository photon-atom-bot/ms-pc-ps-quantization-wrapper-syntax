---
name: ms-pc-ps-quantization-wrapper-syntax
description: Maintain this Microsoft PC Management consumer’s pinned upstream PowerShell syntax validation for the quantization benchmark wrapper. Use when changing its validation wiring or documentation, or reviewing wrapper syntax through this consumer.
---

# Quantization wrapper syntax consumer

This repository, packaged as `@alexandrepedrosaai/ms-pc-ps-quantization-wrapper-syntax`, is a dedicated consumer of an upstream validator; it does not contain or duplicate the wrapper implementation. Its documented purpose is to check PowerShell parsing of `Run-QuantizationBenchmarks.ps1`, the wrapper that prepares artifacts and invokes the quantization benchmark project. The check is static: it does not run benchmarks, measure numerical error, or create a benchmark report.

## Workflow

1. Read this repository’s `README.md` and `.github/workflows/validate-upstream.yml` first. Keep changes aligned with the documented validator ID `ps-quantization-wrapper-syntax` and the upstream suite revision pinned in the workflow.
2. For a change requiring upstream context, inspect only the referenced validator and wrapper at the pinned revision. Avoid broad code audits or inferring behavior beyond what the documentation and those files establish.
3. Make the smallest change in the consumer that addresses the task. When intentionally upgrading the upstream suite/source revision, update both pins together and state the revision changed. Do not silently change the validator ID or substitute a local implementation.
4. For syntax-only work, prefer static review of the workflow and documentation. If the source script is available and PowerShell 7 (`pwsh`) is installed, syntax validation may use the PowerShell parser on the wrapper file; report the exact command/result and prerequisites. Otherwise report that syntax validation was not run. Do not invoke `dotnet run` or the benchmark merely to verify syntax.
5. For a requested benchmark/performance task, first establish what execution is explicitly requested and its environment. Avoid expensive, long-running, or hardware-affecting workloads unless the user explicitly authorizes them; never present static parsing as runtime or performance evidence.

## Boundaries and reporting

- Treat `.github/workflows/validate-upstream.yml` as the consumer’s validation wiring; the upstream suite and pinned source are authoritative for validator implementation.
- This repository documents a CI invocation on pushes to `main`, pull requests to `main`, and manual dispatch. Do not claim a workflow ran unless its result is available.
- The README reports no dedicated local test file and says the upstream syntax validator requires PowerShell 7. Do not invent additional tests, APIs, or implementation behavior.
- In the final report, distinguish changes made, static checks performed, and checks not performed. Identify the pinned revision and evidence source when relevant; note tool/runtime availability or other limitations. Explicitly state that syntax-only evidence does not establish benchmark execution, numerical correctness, or hardware performance.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
