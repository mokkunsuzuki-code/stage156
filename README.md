# MIT License © 2025 Motohiro Suzuki

# QSP v1.0 (Research Grade)
## Stage156 — Formal Handshake Specification

---

## 1. Status of This Document

This document specifies **QSP v1.0 (Research Grade)**, finalized at **Stage156**.

- This specification defines protocol structure, message order, and failure behavior.
- This is a **research-grade protocol**.
- This document **does NOT claim cryptographic security proofs** nor production readiness.
- Algorithm implementations may be stubs; **interfaces and failure boundaries are normative**.

---

## 2. Design Goals

QSP v1.0 is designed with the following priorities:

1. **Explainability over raw strength**
2. **Clear reasoning for protocol order**
3. **Fail-closed behavior at all stages**
4. **Algorithm agility**
5. **Explicit integration of QKD without dependency**

---

## 3. Threat Model (Non-Exhaustive)

The protocol assumes the following threats:

- Passive eavesdropping
- Active Man-in-the-Middle (MITM)
- Message replay
- Epoch rollback
- Partial key compromise

Out of scope:

- Side-channel attacks
- Physical compromise of endpoints
- Formal cryptographic proofs

---

## 4. High-Level Protocol Overview

QSP establishes a secure session using **three independent components**:

| Component | Purpose |
|---------|--------|
| AUTH | Peer authentication |
| KEM | Deterministic shared secret |
| QKD | Optional physical entropy |

These components are **combined, not substituted**.

---

## 5. Formal Handshake Order (Normative)

The handshake order is **strict and MUST NOT be reordered**.

### Handshake Sequence

