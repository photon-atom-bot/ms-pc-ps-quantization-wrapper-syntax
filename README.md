# Sintaxe do wrapper de benchmarks de quantização

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `ps-quantization-wrapper-syntax`
- **Purpose:** Verificar parsing do utilitário PowerShell que prepara artifacts e chama o projeto benchmark de quantização.
- **What it checks:** Detecta erros de sintaxe no wrapper; o conteúdo real chama `dotnet run` no projeto OpenClaw.Quantization.Benchmarks.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Run-QuantizationBenchmarks.ps1`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Run-QuantizationBenchmarks.ps1)
- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/benchmarks/OpenClaw.Quantization.Benchmarks/Program.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/benchmarks/OpenClaw.Quantization.Benchmarks/Program.cs)

## Test evidence

- No dedicated test file; this consumer runs the source-script syntax validator.

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: ps-quantization-wrapper-syntax` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && pwsh -NoLogo -NoProfile -Command '$t=$null;$e=$null;[System.Management.Automation.Language.Parser]::ParseFile((Resolve-Path "powershell/Run-QuantizationBenchmarks.ps1").Path,[ref]$t,[ref]$e)>$null;if($e.Count){$e;exit 1}'
```

## Limitations

- Não executa benchmark, não mede erro numérico nem cria arquivo de relatório para revisão nesta verificação estática.
- Não há teste dedicado do wrapper na árvore examinada; requer pwsh 7.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
