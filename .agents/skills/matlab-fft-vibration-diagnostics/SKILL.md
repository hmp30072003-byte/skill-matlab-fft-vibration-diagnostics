---
name: matlab-fft-vibration-diagnostics
description: "Rotating Machinery FFT Order-Tracking & Harmonic Diagnostics. Use when the user asks to automate rotating machinery fft order-tracking & harmonic diagnostics, run matlab simulink workflows (matlab.engine, pwelch, ordertrack), or generate validated engineering outputs (spectrum_peaks.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: matlab_simulink
  author: hmp30072003-byte
  version: "1.0.0"
---

# Rotating Machinery FFT Order-Tracking & Harmonic Diagnostics

## Purpose
Identifying bearing fault frequencies, slot harmonics, and structural resonances from raw accelerometer logs requires repetitive windowing and peak picking.

## Engineering Context
Performs Hann-windowed DFT spectral estimation, computes harmonic amplitudes against shaft RPM, and flags resonance proximity.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `analyze_vibration_fft.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/analyze_vibration_fft.py`

| Flag | Description |
| --- | --- |
| `--input` | CLI parameter for `analyze_vibration_fft.py` |
| `--fs` | CLI parameter for `analyze_vibration_fft.py` |
| `--rpm` | CLI parameter for `analyze_vibration_fft.py` |
| `--dry-run` | CLI parameter for `analyze_vibration_fft.py` |
| `--output` | CLI parameter for `analyze_vibration_fft.py` |

Example invocation:
```bash
python .agents/skills/matlab-fft-vibration-diagnostics/scripts/analyze_vibration_fft.py --input .agents/skills/matlab-fft-vibration-diagnostics/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `spectrum_peaks.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
