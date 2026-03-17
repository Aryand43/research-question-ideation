# Research Question Iterations

**Base RQ:** Causally-Aware Monte Carlo Tree Search for Long-Horizon Strategy Planning in Emotional Support Conversations

---

## Epoch 0 — Base

> Causally-Aware Monte Carlo Tree Search for Long-Horizon Strategy Planning in Emotional Support Conversations

## Epoch 1- Latency Enhancement

> Latency-optimized and causally-aware Monte Carlo Tree Search for Long-Horizon Planning in Emotional Support Conversations

---

## Data Strategy

- **Base corpus:** ESConv (~1K dialogues, ~31K utterances, 8 strategy labels)
- **Causal labels:** LLM-annotate cognition-emotion-behaviour transitions on ESConv (following CausalESC methodology)
- **Planning data:** MCTS self-play expansion from seed dialogues (following CSO/ESC-Pro approach)
- **Validation:** ExTES, AnnoMI for cross-dataset generalisation

---

*Epochs will be appended below as the RQ is refined.*
