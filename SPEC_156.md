
Nonce reuse is **forbidden**.

---

## 12. Rekey Protocol

- Rekey frames are AEAD-protected
- Rekey requires explicit confirmation
- Epoch mismatch **MUST fail-closed**

Rekey types:
- INIT
- ACK

---

## 13. Fail-Closed Rule (Normative)

**Fail-Closed is mandatory and global.**

At any stage, if one of the following occurs:

- Authentication failure
- AEAD decryption failure
- Epoch mismatch
- Rekey verification failure
- Protocol violation

The endpoint **MUST**:

1. Send a CLOSE frame
2. Terminate the connection immediately

No recovery is permitted.

---

## 14. Control Frames Security

The following frames **MUST be AEAD-protected**:

- REKEY
- CLOSE

This preserves:
- Control-plane integrity
- State-machine safety

---

## 15. Algorithm Agility

All cryptographic primitives are replaceable:

- Signature algorithms
- KEM algorithms
- AEAD algorithms
- QKD backends

Algorithm negotiation is external to this specification.

---

## 16. Research Grade Disclaimer

This protocol:

- Is intended for research and educational use
- Is not audited
- Does not claim post-quantum security guarantees
- Prioritizes architectural clarity

---

## 17. Version Declaration

This document defines:

> **QSP v1.0 (Research Grade)**

Stage156 marks the **formal stabilization point** of the protocol design.

---

## End of Specification
