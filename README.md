# Rotating Machinery FFT Order-Tracking & Harmonic Diagnostics

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**MATLAB SIMULINK** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Identifying bearing fault frequencies, slot harmonics, and structural resonances from raw accelerometer logs requires repetitive windowing and peak picking.

## Engineering Context
Performs Hann-windowed DFT spectral estimation, computes harmonic amplitudes against shaft RPM, and flags resonance proximity.

Key integrated APIs and concepts:
- `matlab.engine`
- `pwelch`
- `ordertrack`
- `findpeaks`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/matlab-fft-vibration-diagnostics/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/analyze_vibration_fft.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (matlab.engine, pwelch)"]
    M --> O["Structured Artifacts (spectrum_peaks.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/matlab-fft-vibration-diagnostics` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/matlab-fft-vibration-diagnostics ~/.gemini/antigravity/skills/matlab-fft-vibration-diagnostics
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/matlab-fft-vibration-diagnostics .claude/skills/matlab-fft-vibration-diagnostics
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/matlab-fft-vibration-diagnostics ~/.codex/skills/matlab-fft-vibration-diagnostics
```

## Usage Example

```bash
python .agents/skills/matlab-fft-vibration-diagnostics/scripts/analyze_vibration_fft.py --input .agents/skills/matlab-fft-vibration-diagnostics/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/matlab-fft-vibration-diagnostics/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/matlab-fft-vibration-diagnostics/scripts/analyze_vibration_fft.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/matlab-fft-vibration-diagnostics/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/matlab-fft-vibration-diagnostics/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
