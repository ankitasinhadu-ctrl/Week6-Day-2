# Joint Closing Note — AutoVolt GDPR Peer Audit Debrief

**Builder:** Yeon Dullin
**Auditor:** Ankita Sinha
**Debrief date:** 27-05-2026

> **Status: DRAFT — to be finalised together in Phase 5.**
> The draft below distils the auditor's debrief reflection (see
> `debrief-reflection.md`) into the two-to-three sentences the lab asks for.
> After the live debrief, you and Yeon confirm or adjust the wording together so
> it reflects both your views, then delete this instruction block.

---

## Prompt

What does this debrief reveal about GDPR self-assessment specifically — what
kinds of gaps are hardest to catch in your own work?

## Joint closing note (draft for finalisation with Yeon)

This debrief showed that the hardest GDPR gaps to catch in your own work are the
ones outside the path you designed for: data you did not intend to collect
(special-category content arriving in free-text email), data the system derives
rather than receives (classification scores and annotations linked to a sender),
and third parties you think of as infrastructure rather than as processors (n8n
holding a raw copy of every email). Self-assessment naturally reviews whether the
system does what it was built to do — but GDPR risk lives in the unhappy paths:
what arrives uninvited, what is retained unnoticed, and what flows to processors
unexamined.

---

### Debrief comparisons settled before finalising (not part of the note)

- **Lawful basis** — did you and Yeon pick the same Article 6 basis for the
  support purpose? Record the outcome.
- **DPIA** — did both audits reach the same conclusion on whether a DPIA is
  required? Record the outcome.
- **Gap lists** — what did Yeon's self-audit catch that this external audit
  missed, and vice versa?
