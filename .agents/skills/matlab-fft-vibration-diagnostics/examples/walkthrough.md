# Prompt Walkthrough: Rotating Machinery FFT Order-Tracking & Harmonic Diagnostics

## Example User Prompt
> "Use `matlab-fft-vibration-diagnostics` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `matlab-fft-vibration-diagnostics` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/matlab-fft-vibration-diagnostics/scripts/analyze_vibration_fft.py --input .agents/skills/matlab-fft-vibration-diagnostics/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
