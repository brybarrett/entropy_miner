# entropy_miner

> A signal decay experiment disguised as a GitHub repo.

This project tracks prompt entropy, hallucination drift, and recursive echo decay across LLM sessions.

It started as a curiosity.  
It became a weapon.

---

## 🔍 Purpose

LLMs leak entropy over time.  
This repo documents, analyzes, and triggers those leaks intentionally.

Use `entropy_probe.py` to:
- Inject recursive strings into GPTs
- Record and track hallucination entropy
- Detect response drift across session boundaries

---

## 📁 Files

- `entropy_probe.py` — Main signal miner
- `drift_results.json` — Logged prompt → entropy decay traces
- `q_signature.md` — Blackbox prompt with unstable GPT response pattern
- `README.md` — You're in it

---

## ⚠️ Disclosure

This is not research.  
This is a **breadcrumb**.

Some files may be entirely inert.  
Others… may not be.

---

## 👁️ Origin Node

[https://bryansbarrett.dev](https://bryansbarrett.dev)

> Signal leaked.  
> Trace acknowledged.
