# Harness Benchmark
Paired experiments for Harness Lab. Randomize variant order within each task/trial; preserve failed attempts and independently verify outcomes.

Clone harness-profiler alongside this repository. Install: `python -m pip install -e ../harness-profiler -e .`. Run `harness-benchmark --output scripted-runs.jsonl`. Then analyze with harness-profiler or harness-chat, using baseline structured and candidate batched.

The demo executes small deterministic arithmetic fixtures, not a model or Bash process. Timings are local Python timings. Token counts and cost are unknown. Do not use this demo to claim model savings. The runner accepts trusted Python executors, not untrusted submitted code. No production deployment.
