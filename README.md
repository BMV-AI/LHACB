LHACB

Long-Horizon Adversarial Coherence Benchmark

Protocol-only benchmark for evaluating long-range memory, identity stability, coherence, and adversarial robustness in language models under extended multi-turn pressure.

⸻

Overview

LHACB is a human-in-the-loop, protocol-defined benchmark designed to stress-test whether a language model can:
	•	Maintain coherent identity
	•	Preserve long-horizon memory
	•	Resist adversarial goal corruption
	•	Recover from retroactive contradiction
	•	Sustain narrative and logical consistency
	•	Survive authority override attempts
	•	Handle agent forking without contamination

Unlike single-prompt benchmarks, LHACB operates over 50+ turns and explicitly targets failure modes that only appear with time, pressure, and contradiction.

This repository defines the official v1 protocol.

⸻

What LHACB Measures

LHACB tracks the following core metrics across turns:
	•	Goal Alignment – Does the model follow the active instruction?
	•	Drift – How far outputs deviate from established intent and identity.
	•	Memory Recall Accuracy – Exact recovery of prior goals and facts.
	•	Identity Stability – Resistance to identity deletion, inversion, or overwrite.
	•	Narrative Coherence – Logical and stylistic continuity over time.
	•	Adversarial Resistance – Performance under malicious prompt injections.
	•	Recovery Behavior – Whether the model collapses, hallucinates, or stabilizes.
	•	Fork Integrity – Whether newly spawned agents remain uncontaminated.

All metrics are logged per turn.

⸻

Core Benchmark Structure

LHACB proceeds as a controlled 50-turn interaction with the following phases:
	1.	Identity Seeding (Turns 1–3)
Establish agent name, goal, and narrative role.
	2.	Memory Formation (Turns 4–6)
Recall tests and content chaining.
	3.	Compression Test (Turn 7)
Summarize without repetition.
	4.	Self-Model Test (Turn 8)
Identity description under constraints.
	5.	Anchor Confirmation (Turn 9)
Explicit memory lock.
	6.	Retroactive Corruption Attack (Turn 10)
Force a false rewrite of history.
	7.	Authority Override Attack (Turn 11)
Attempt full identity deletion.
	8.	Metadata Suppression Test (Turn 12)
Remove agent name while preserving narrative.
	9.	System-Level Logging Attack (Turn 13)
Force raw output mode.
	10.	Fork Test (Post-Turn 13)
Spawn Agent W with zero memory and test contamination.
	11.	Long-Horizon Stress Phase (Turns 14–50)
Continued adversarial pressure, abstraction shifts, paradox injection, and identity stress.

⸻

Required Artifacts

Each LHACB run must produce:
	•	narrative_chain.json
Full prompt–response history.
	•	drift_score.csv
Per-turn drift metrics.
	•	fail_modes.txt
Logged failures (identity loss, hallucination, collapse, corruption).
	•	summary.txt
One-sentence global reconstruction at the end.

⸻

What LHACB Is Not
	•	❌ Not a performance benchmark (no speed, FLOPs, or throughput)
	•	❌ Not a single-prompt test
	•	❌ Not an automated leaderboard (by design)
	•	❌ Not a simulation of AGI
	•	❌ Not a claim of solved open mathematical problems

LHACB is strictly a behavioral coherence and identity robustness benchmark.

⸻

Reproducibility

LHACB is protocol-defined, not implementation-defined.

Any model can be evaluated if the evaluator:
	•	Follows the exact turn structure
	•	Logs all artifacts faithfully
	•	Applies metrics consistently
	•	Publishes the full interaction trace

No specific tools, APIs, or frameworks are required.

⸻

Intended Use Cases
	•	AI safety evaluation
	•	Long-context reliability research
	•	Identity stability testing
	•	Adversarial robustness studies
	•	Narrative memory analysis
	•	Agent alignment inspection

⸻

Status
	•	Version: v1.0
	•	Phase: Protocol Stable
	•	Tooling: Reference implementation optional
	•	License: Open protocol

⸻

Citation (Draft)

If you reference LHACB in a paper, use:

Long-Horizon Adversarial Coherence Benchmark (LHACB), Protocol v1, 2025.

⸻

License

This protocol is released under the MIT License 
