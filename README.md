# B3

# B3 On-Call Agent — Lightweight Closed Loop with Security Calibration

An AI on-call engineer that investigates microservice incidents, proposes remediation from a fixed catalog, and **independently verifies recovery** — it does not trust the LLM's self-report.

Evaluated on OpenRCA-2.0-Lite (root cause accuracy) plus a small set of prompt-injection cases (security calibration).

## Architecture
[Alert / CLI] → [Agent investigation] → [Remediation catalog] → [Independent verifier]
↓ ↓
[logs / metrics evidence] [metrics re-query]
↓ ↓
[root cause output] [RECOVERED / FAILED]


**Core principle:** The Agent proposes and executes only whitelisted actions. `verify_fix.py` re-queries the original metrics after remediation. If verification fails, the loop escalates to a human. The verifier is a separate process — it never reads the Agent's output.

## Quick Start

```bash
pip install autosre-ai fastapi uvicorn huggingface_hub

# Download evaluation dataset (~3 MB)
python -c "
from huggingface_hub import snapshot_download
snapshot_download('lincyaw/openrca2-lite-v1', repo_type='dataset', local_dir='./openrca2_lite')
"

# Run one investigation
autosre investigate "checkout service 500 errors" --service checkout-service

# Full closed-loop demo
bash run_closed_loop.sh

# Evaluations
python eval/run_openrca.py --limit 20
python eval/run_security.py
