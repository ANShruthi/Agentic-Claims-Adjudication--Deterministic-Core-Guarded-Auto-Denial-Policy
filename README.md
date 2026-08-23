# Agentic-Claims-Adjudication--Deterministic-Core-Guarded-Auto-Denial-Policy
Agentic Claims Adjudication -Deterministic Core, Guarded Auto-Denial Policy
# Agentic Claims Adjudication — Deterministic Core, Guarded Auto-Denial Policy

## What this actually is

A real, running LangGraph implementation of a US health claims adjudication workflow — built to test a specific architectural question: **can you keep an AI-assisted claims pipeline safe by strictly separating deterministic logic from generative (LLM) steps, and can a policy guardrail actually be enforced rather than just documented?**

Both questions get a concrete, tested answer below.

```
[Inbound Claim Data + Clinical Facts]
                 │
                 ▼
 1. Extract & Map ─────────────► (Pure Python: validates required HIPAA/1500 fields)
                 │
                 ▼
 2. Verify Eligibility ────────► (Pure Python: simulates X12 271 clearinghouse lookup)
                 │
                 ▼
 3. RAG Policy Check ──────────► (Pure Python: TF-IDF cosine similarity against LCDs)
                 │
                 ▼
 3.5 Medical Necessity ────────► (Pure Python: evaluates clinical facts against criteria)
                 │
                 ▼
 4. Risk / Fraud ML ───────────► (Pure Python: computes score from billing variance)
                 │
                 ▼
    [route_decision Edge] ──────► Enforces ALLOW_AUTO_DENIALS & risk thresholds
         │             │
         ▼             ▼
   [HUMAN_REVIEW]   [AUTO_ADJUDICATE]
         │             │
         ▼             ▼
   5a. Structured    5b. X12 835 Remittance
       LLM Summary       (PAID output only)
```

## The core architectural decisions

**Zero-PHI LLM surface.** Nodes 1–4 (extraction, eligibility, RAG retrieval, medical necessity, fraud scoring) are 100% deterministic Python — raw claim narratives and identifiers never reach an LLM. Node 5a — the only generative step — receives *only* structured, already-synthesized fields (retrieved policy text, flags, a proposed disposition), never the raw case.

**A guardrail that's enforced, not decorative.** `ALLOW_AUTO_DENIALS = False` is checked directly inside the routing logic. When set, *any* case whose deterministic evaluation proposes a denial is forced to human review — regardless of how clean everything else looks. This is proven, not just claimed: one test case (`CLM-2002`) has zero fraud flags and active eligibility, and still gets forced to human review purely because of this flag.

## Real run results

| Claim | Meets clinical criteria? | Other flags | Route | Why |
|---|---|---|---|---|
| CLM-2001 | Yes | None | **Auto-paid** | Clean claim |
| CLM-2002 | **No** | None otherwise | **Human review** | The guardrail catch — nothing else flagged this claim; it's routed purely by policy |
| CLM-2003 | Yes | Eligibility inactive | **Human review** | Correctly escalated for eligibility, not clinical criteria |
| CLM-2004 | Yes | Billing anomaly (1.6x typical) | **Human review** | Correctly escalated for the fraud signal, not clinical criteria |
| CLM-2005 | **Unmapped** | Unrecognized procedure code | **Human review** | No criteria function configured for this LCD — pended, not defaulted to denial |
| CLM-2006 | Yes | Unrecognized procedure code | **Human review** | Explicit circuit breaker — routes correctly AND shows the correct reason to the reviewer |

## A real bug, found and fixed during the build — left in the repo history deliberately

While building this, an early version silently returned `meets_medical_necessity: False` for **every single test case**, including one explicitly designed to clearly pass. The cause: a Python lambda function was being stored inside LangGraph's graph state, but state channels only reliably persist keys declared in the `TypedDict` schema — the undeclared key silently vanished between nodes.

This is a genuinely useful data point for AI governance discussions, not just a debugging footnote: **the bug happened in the "safe," fully deterministic part of the pipeline** — not the LLM step. It was catchable specifically because deterministic failures are reproducible (same input, same wrong output, every run), which is what made it debuggable in minutes once the output looked suspicious.

## Two more edge-case fixes, verified by test

**1. Unmapped LCD criteria no longer defaults to a silent denial.** If retrieval returns a policy with no corresponding rule function (a realistic scenario — a coverage policy that exists but hasn't had its criteria logic configured yet), the original code would treat "no function" the same as "criteria not met" and propose a `DENIED` disposition. Fixed: an unmapped LCD now produces `meets_medical_necessity: None` and `proposed_disposition: PENDED`, which — combined with an explicit routing check — forces human review. Verified with a dedicated test case (`CLM-2005`).

**2. Unrecognized procedure codes no longer silently bypass fraud detection.** The original fraud-scoring code had `typical = TYPICAL_BILLED_AMOUNT.get(proc, billed)` — for any procedure code not in the benchmark table, this defaulted `typical` to the billed amount itself, making the deviation ratio always exactly `1.0` and silently passing every unrecognized code with zero scrutiny. Fixed: unrecognized codes now add an explicit risk flag instead of silently passing.

**An honest finding from testing this fix, not a hidden one:** the fix works — the flag now fires correctly — but in the test run, that flag alone (`+0.25`) falls just under the `0.3` escalation threshold, so a claim with a completely unrecognized procedure code can still auto-adjudicate if nothing else about it looks risky (`CLM-2006`). This isn't a flaw in the fix; it's a real, separate policy question the fix surfaced: should "we have zero benchmark data for this code" be sufficient on its own to force review, rather than being just one contributor to a composite score?

**A follow-up fix closed this — and surfaced a second instance of the exact same bug class.** An unrecognized procedure code was made an explicit, deterministic circuit breaker in the routing logic, independent of the composite score. Testing that fix caught something worth naming directly: the routing *decision* worked correctly, but the escalation *reason* attached to it silently vanished — every human-reviewed case showed "No specific flag" in its packet, regardless of the real reason. Direct state inspection confirmed `guardrail_triggered` was `None` in the final output even though it had been set during execution.

**Root cause: the same bug class as the original lambda issue, in a different location.** LangGraph conditional edge functions (used to decide which node runs next) can return a routing choice, but any state mutations performed *inside* that function are silently discarded — only real graph nodes have their state changes persisted. The routing logic had been written as a conditional edge function that both decided the route *and* tried to record the reason via a side-effecting mutation; the first half worked, the second silently didn't.

**Fix:** the reason-computation logic was moved into a dedicated real node (`determine_routing_reason`) that runs immediately before the routing decision. The routing function itself is now a pure, side-effect-free read of the value that node already persisted. Rerunning the full six-case suite after this fix confirmed every case now shows the correct, specific system flag — not just the correct route.

### Deterministic vs. probabilistic failure modes

| Probabilistic Drift (Node 5a, LLM) | Deterministic Failure (Node 3.5, code) |
|---|---|
| Hallucinations / unsupported statements | State mutation / dropped keys |
| Schema compliance drift | Unhandled edge-case logic |
| Tone / formatting variability | Silent predicate failures |

The deterministic core isn't safer because it's less likely to fail — this build proved it can fail just as silently as an LLM can hallucinate. **It's safer because when it fails, the failure is a fixed, reproducible target you can write a permanent regression test against.** A probabilistic failure is a moving target you can only bound, never fully close off. That's the real argument for keeping the LLM's blast radius as narrow as this design does.

## What's real vs. synthetic

**Real:** LangGraph `StateGraph` orchestration, TF-IDF retrieval, computed fraud scoring, rule-based medical necessity evaluation, the enforced guardrail, Pydantic schema validation.

**Synthetic:** All claim data, LCD text, and eligibility records are fabricated for this demo. No real member, provider, claims, or CMS coverage data is used anywhere. Node 5a's LLM step is simulated via a deterministic template (no API key configured in this environment) — clearly marked `# SIMULATED LLM STEP` in code, operating on the same narrow, structured input a real LLM call would receive.

## How to run this yourself

```
pip install langgraph scikit-learn pydantic
python claims_v2_guardrail.py
```

## Data disclosure

All data in this repository is synthetic and fabricated for illustration. No real PHI, member, provider, or claims data was used at any point.

